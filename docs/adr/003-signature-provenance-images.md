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

Les étapes 1 à 3 et 7 existent. Les autres restent à construire.

La version interactive, avec deux scénarios de refus, est dans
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
| `cosign sign` et `cosign attest` dans la CI | Plus d'étapes, et le contenu de la provenance est à fournir soi-même. C'est le choix d'EKS, dont la CI est sur GitLab. Solution de repli si l'étape 2 du plan échoue. |
| Clé cosign classique | Une clé privée à stocker, à protéger et à renouveler. |
| Garder la provenance de BuildKit | Non signée, donc falsifiable. |

## Plan

| Étape | Dépôt | Preuve attendue |
|---|---|---|
| 1. Cet ADR | App-todos | Relu et mergé |
| 2. Signer les deux images | App-todos | cosign valide l'image de la CI et refuse une image poussée à la main |
| 3. Essayer `policy-controller` | kind, cluster jetable | Image signée acceptée, image non signée refusée |
| 4. Déployer en `warn`, puis en `enforce` | homelab | Même test sur le vrai cluster |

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

## À vérifier pendant l'étape 3

- `policy-controller` refuse par défaut une image qu'aucune règle ne couvre.
  Postgres, dans le même namespace, aura besoin de sa propre règle.
- Il peut remplacer les tags par des digests, ce qu'ArgoCD risque de voir comme
  une dérive (`OutOfSync`). Parade envisagée : épingler les digests dans Git.
- `failurePolicy` (ce que fait le cluster quand le contrôleur est en panne) reste
  à décider : `Fail` bloque les nouveaux pods, `Ignore` les laisse passer.

## Références

- [Attestations d'artefacts, GitHub](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
- [Refuser les images sans attestation, GitHub](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/enforce-artifact-attestations)
- [Vérifier une attestation GitHub avec cosign, Sigstore](https://blog.sigstore.dev/cosign-verify-bundles/)
