# ADR 003 - Signature et provenance des images

- **Statut :** Accepté
- **Date :** 2026-12-12
- **Contexte :** deux images publiques sur GHCR, construites ici et déployées
  par un autre dépôt (`homelab-cloud-prive`, sur GitLab)

## Contexte

Trivy répond à « l'image est-elle vulnérable ? ». Personne ne répond à « qui
l'a construite, et depuis quel commit ? ». Une image saine construite sur un
poste et poussée à la main sur GHCR passe tous les contrôles actuels.

BuildKit joint déjà une provenance (la fiche d'origine de l'image : dépôt,
commit, run de CI), mais elle n'est pas signée. Qui peut pousser sur GHCR peut
l'écrire à sa guise.

Ce dépôt joue le rôle de l'équipe de développement, qui construit. Le homelab
joue celui de l'équipe DevOps, qui déploie. Il leur faut une preuve vérifiable
entre les deux, sans secret partagé.

## Décision

La CI signe une **attestation de provenance** pour chaque image publiée, avec
l'action `actions/attest`. Le cluster vérifiera cette attestation avant de
créer un pod.

```mermaid
sequenceDiagram
    autonumber
    box Équipe dev (GitHub)
        participant D as Développeur
        participant C as CI App-todos
    end
    participant S as Sigstore
    participant R as GHCR
    box Équipe DevOps (homelab)
        participant A as ArgoCD
        participant K as API Kubernetes
        participant P as policy-controller
    end
    D->>C: merge dans main
    C->>C: teste, construit, scanne
    C->>R: pousse l'image
    C->>S: jeton OIDC « ci.yml, sur main »
    S-->>C: certificat temporaire
    C->>R: attestation signée
    A->>K: crée le pod
    K->>P: image autorisée ?
    P->>R: lit l'attestation
    alt signée par ci.yml, sur main
        P-->>K: accepté, le pod démarre
    else absente ou autre identité
        P-->>K: refusé
    end
```

Les étapes 1 à 6 tournent dans la CI depuis #151. La vérification (8 à 11) est
prouvée sur kind, elle reste à poser sur le homelab.

La version interactive, avec les refus et la panne, est dans
[signature-pas-a-pas.html](../diagrams/signature-pas-a-pas.html) (à télécharger
et ouvrir dans un navigateur, GitHub n'affiche pas le HTML).

### Choix structurants

- **Signature keyless** (sans clé longue durée) : l'identité du workflow
  remplace la clé. Rien à stocker, à faire tourner ou à se faire voler, dans la
  ligne de l'[ADR 001](001-securite-chaine-ci-cd.md).
- **Attestation dans le registre** (`push-to-registry: true`) : elle est rangée
  sur GHCR à côté de l'image. L'équipe DevOps la lit sans compte GitHub.
- **Signature du digest, jamais du tag** : un tag peut être déplacé, un digest
  (l'empreinte `sha256` du contenu) désigne une seule image.
- **Identité acceptée** : `ci.yml` de `yousskadi/App-todos`, sur
  `refs/heads/main`, émetteur `https://token.actions.githubusercontent.com`.
  Accepter le dépôt entier laisserait passer une image signée par un workflow
  modifié sur une branche.
- **Vérification côté homelab par `policy-controller`**, le contrôleur
  d'admission de Sigstore, déjà retenu par l'ADR 041 du projet EKS. Il démarre
  en `warn` (il signale), puis passe en `enforce` (il refuse).

### Options écartées

| Option | Raison |
|---|---|
| `cosign sign` et `cosign attest` dans la CI | Plus d'étapes, et le contenu de la provenance est à fournir soi-même. C'est le choix d'EKS, dont la CI est sur GitLab. |
| Clé cosign classique | Une clé privée à stocker, à protéger et à renouveler. |
| Garder la provenance de BuildKit | Non signée, donc falsifiable. |

## Plan

| Étape | Dépôt | Preuve attendue | État |
|---|---|---|---|
| 1. Cet ADR | App-todos | Relu et mergé | Fait (#150) |
| 2. Signer les deux images | App-todos | cosign valide l'image de la CI et refuse une image sans attestation | Fait (#151) |
| 3. Essayer `policy-controller` | kind, cluster jetable | Image signée acceptée, image non signée refusée | Fait, [lab rejouable](../labs/signature-kind/README.md) |
| 4. Déployer en `warn`, puis en `enforce` | homelab | Même test sur le vrai cluster | À faire |

## Conséquences

- Les jobs `image` et `image-frontend` reçoivent deux permissions de plus :
  `id-token: write` (demander le jeton OIDC) et `attestations: write`.
- Une attestation prouve l'origine de l'image, pas sa sécurité. Un commit
  malveillant mergé dans `main` sera signé. Trivy, CodeQL et la revue restent
  nécessaires.
- L'attestation correspond au niveau 2 de SLSA Build (l'échelle de confiance
  d'une chaîne de build, de 0 à 3). Le niveau 3 demanderait de déplacer le build
  dans un workflow réutilisable.
- Le dépôt, le workflow et le commit sont inscrits pour toujours dans un journal
  public. Sans effet ici, le dépôt est déjà public. Sur un dépôt privé, l'action
  exige GitHub Enterprise Cloud.
- Les images publiées avant l'étape 2 n'ont pas d'attestation. Le homelab doit
  déployer des images signées avant de passer en `enforce`.

## Résultats de l'étape 3

Essais du 2026-12-12 sur kind, commandes dans le
[lab](../labs/signature-kind/README.md).

- **Les trois contrôles marchent** : image signée acceptée, image non signée
  refusée, image signée par une autre identité refusée.
- **Postgres a besoin de sa règle.** Une image qu'aucune règle ne couvre est
  refusée. Le motif doit être `index.docker.io/library/postgres*`, le nom complet.
- **Le contrôleur remplace `tag` par `tag@digest`**, jusque dans le Deployment.
  Une image déjà écrite en `tag@digest` n'est pas modifiée. Le homelab devra donc
  épingler les digests dans Git, sinon ArgoCD risque d'y voir une dérive
  (`OutOfSync`). Ce dernier point n'est pas testé.
- **Le contrôleur modifie aussi son propre webhook.** `helm upgrade` échoue sans
  `--force-conflicts` avec Helm 4. ArgoCD peut rencontrer le même écart.

### `failurePolicy` : à décider avant l'étape 4

Ce réglage dit quoi faire quand le contrôleur est en panne.

| Contrôleur en panne | `Fail` | `Ignore` |
|---|---|---|
| Nouveau pod, image signée | Bloqué | Créé |
| Nouveau pod, image non signée | Bloqué | Créé, et il reste après la panne |
| Statut affiché par Kubernetes | Figé : un pod arrêté reste affiché `1/1` | À jour |
| Redémarrage du nœud | Se rétablit seul, en 90 s environ (mesuré) | Pas de contrôle tant que le contrôleur démarre (déduit) |

**Recommandation : `Fail`.** Le homelab s'arrête et redémarre souvent. Avec
`Ignore`, chaque démarrage ouvrirait une fenêtre sans contrôle. Avec `Fail`, le
cluster de test s'est rétabli seul. Seuls les namespaces labellisés sont touchés,
et retirer le label débloque la situation en quelques secondes.

La contrepartie est le statut figé : pendant une panne, il faut surveiller le
contrôleur lui-même, sans se fier à l'état affiché des pods.

## Références

- [Attestations d'artefacts, GitHub](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
- [Refuser les images sans attestation, GitHub](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/enforce-artifact-attestations)
- [Vérifier une attestation GitHub avec cosign, Sigstore](https://blog.sigstore.dev/cosign-verify-bundles/)
