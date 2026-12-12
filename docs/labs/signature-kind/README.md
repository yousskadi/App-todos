# Lab : vérifier la signature des images dans un cluster

Ce lab rejoue l'étape 3 de l'[ADR 003](../../adr/003-signature-provenance-images.md)
sur kind (un cluster Kubernetes jetable dans Docker). Compter 10 minutes.

Résultats relevés le 2026-12-12 : Kubernetes v1.31.2, chart `policy-controller`
0.10.8 (application 0.13.1), Helm 4.

## Qui vérifie la signature ?

`policy-controller`, un contrôleur d'admission : un programme que l'API
Kubernetes consulte avant d'accepter un objet. Il fait dans le cluster, à chaque
création de pod, ce que `cosign verify-attestation` fait à la main.

```mermaid
sequenceDiagram
    autonumber
    participant U as kubectl ou ArgoCD
    participant K as API Kubernetes
    participant P as policy-controller
    participant R as GHCR
    U->>K: crée ce pod
    K->>P: image autorisée ?
    P->>R: lit le digest et l'attestation
    R-->>P: attestation signée, ou rien
    P->>P: signature valide ? (Sigstore)
    P->>P: signée par ci.yml, sur main ?
    alt oui aux deux
        P-->>K: accepté, tag remplacé par tag@digest
    else non
        P-->>K: refusé, rien n'est créé
    end
```

| Fichier | Rôle |
|---|---|
| `00-namespace.yaml` | Namespace avec le label qui active le contrôle. Sans ce label, aucune image n'est vérifiée. |
| `10-policy-app-todos.yaml` | La règle : images de App-todos, signées par `ci.yml`, sur `main`. |
| `20-policy-postgres.yaml` | L'exception : Postgres est accepté sans preuve. |
| `30-front.yaml` | Le frontend signé, pour les essais. |

## Vérifier une image à la main, sans cluster

Docker suffit, sans compte GitHub. `verifier` prend un tag et l'identité attendue.

```bash
IMAGE=ghcr.io/yousskadi/app-todos-frontend
CI=https://github.com/yousskadi/App-todos/.github/workflows/ci.yml

verifier() {
  docker run --rm ghcr.io/sigstore/cosign/cosign:v3.1.6 verify-attestation \
    --type slsaprovenance1 \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    --certificate-identity "$2" "$IMAGE:$1" > /dev/null
  echo "code retour : $?"
}

verifier sha-57cfbba "$CI@refs/heads/main"   # A. signée par la CI
verifier sha-57cfbba "$CI@refs/heads/test"   # B. même image, autre identité exigée
verifier sha-3e0c3c1 "$CI@refs/heads/main"   # C. image d'avant la signature
```

| Essai | Code attendu | Signification |
|---|---|---|
| A | 0 | Signature valide, identité attendue |
| B | 1 | Signature valide, mais pas par l'identité exigée |
| C | 1 | Aucune attestation |

Pour contrôler une autre image, changer `IMAGE` et le tag. Les images publiées
avant `sha-57cfbba` ne sont pas signées.

## 1. Préparer le cluster

Les commandes se lancent depuis ce dossier. Le kubeconfig séparé évite de
toucher à un vrai cluster.

```bash
export KUBECONFIG=/tmp/signature-lab.kubeconfig
kind create cluster --name signature-lab --wait 120s
helm install policy-controller policy-controller \
  --repo https://sigstore.github.io/helm-charts --version 0.10.8 \
  -n cosign-system --create-namespace --wait
kubectl apply -f 00-namespace.yaml -f 10-policy-app-todos.yaml -f 20-policy-postgres.yaml
```

Attendre une dizaine de secondes, le temps que le contrôleur lise les règles.

## 2. Accepter et refuser

**Image signée : acceptée.**

```bash
kubectl apply -f 30-front.yaml
kubectl -n todos-demo rollout status deploy/front
kubectl -n todos-demo get deploy front -o jsonpath='{.spec.template.spec.containers[0].image}'
```

La dernière commande affiche `…:sha-57cfbba@sha256:b5944df8…`. Le contrôleur a
ajouté le digest : le cluster lance exactement le contenu vérifié.

**Image non signée : refusée.** `sha-3e0c3c1` date d'avant la signature.

```bash
kubectl -n todos-demo run nonsignee --image=ghcr.io/yousskadi/app-todos-frontend:sha-3e0c3c1
# denied the request: […] no valid bundles exist in registry
```

**Image signée par une autre identité : refusée.** L'image ne change pas, c'est
la règle qui exige ici une branche `test`.

```bash
sed 's#refs/heads/main#refs/heads/test#' 10-policy-app-todos.yaml | kubectl apply -f -
sleep 10
kubectl -n todos-demo run mauvaise-identite --image=ghcr.io/yousskadi/app-todos-frontend:sha-57cfbba
# expected […]@refs/heads/test, got […]@refs/heads/main
kubectl apply -f 10-policy-app-todos.yaml
```

**Image sans règle : refusée.** Postgres passe grâce à son exception, pas Redis.

```bash
kubectl -n todos-demo run inconnue --image=redis:7-alpine
# no matching policies
```

## 3. Panne du contrôleur

`failurePolicy` dit à l'API quoi faire quand `policy-controller` ne répond pas.
Le réglage ne joue que pendant la panne : contrôleur en marche, une image non
signée est refusée dans les deux cas.

```mermaid
flowchart TD
    A[Un pod doit être créé] --> B{policy-controller répond ?}
    B -->|oui| C{Image signée par ci.yml, sur main ?}
    C -->|oui| D[Pod créé]
    C -->|non| E[Pod refusé]
    B -->|non| F{failurePolicy}
    F -->|Fail| G[Aucun nouveau pod, signé ou non]
    F -->|Ignore| H[Tout pod est créé, sans contrôle]
    G --> I[Retour du contrôleur ou sortie de secours]
    H --> J[Le pod non signé reste en place après la panne]
```

**Avec `Fail`, le réglage par défaut :**

```bash
kubectl -n cosign-system scale deploy/policy-controller-webhook --replicas=0
kubectl -n todos-demo delete pod -l app=front --wait=false
sleep 45
kubectl -n todos-demo get deploy,pods
```

- Aucun pod de remplacement : `failed calling webhook "policy.sigstore.dev"`.
- **Le statut affiché est faux.** Le conteneur est arrêté, mais le Deployment
  annonce `1/1` et le pod reste en `Terminating`. Le contrôleur intercepte aussi
  les mises à jour de statut (`pods/status`, `deployments/status`…), donc plus
  rien ne les rafraîchit.

**Sortie de secours** : retirer le label du namespace.

```bash
kubectl label ns todos-demo policy.sigstore.dev/include-
```

Le nouveau pod est prêt en quelques secondes, contrôleur toujours éteint (4 s et
12 s sur deux essais). Le namespace n'est alors plus contrôlé. Remettre en état :

```bash
kubectl -n cosign-system scale deploy/policy-controller-webhook --replicas=1
kubectl -n cosign-system rollout status deploy/policy-controller-webhook
kubectl label ns todos-demo policy.sigstore.dev/include=true
```

**Redémarrage complet du nœud, avec `Fail` :**

```bash
docker restart signature-lab-control-plane
```

Le cluster se rétablit seul. Le contrôleur est prêt au bout de 80 s environ, et
le statut du frontend se met à jour 10 s plus tard. Entre-temps, il est périmé.

**Avec `Ignore` :**

```bash
helm upgrade policy-controller policy-controller \
  --repo https://sigstore.github.io/helm-charts --version 0.10.8 \
  -n cosign-system --reuse-values --set webhook.failurePolicy=Ignore \
  --force-conflicts --wait
```

`--force-conflicts` est nécessaire avec Helm 4 : le contrôleur modifie son propre
webhook, et Helm refuse sinon de l'écraser. En rejouant la panne, le frontend
redémarre en 2 s, mais l'image non signée démarre aussi. Elle tourne encore après
le retour du contrôleur, qui n'examine que les créations et les modifications.

## 4. Détruire le cluster

```bash
kind delete cluster --name signature-lab
rm -f /tmp/signature-lab.kubeconfig
unset KUBECONFIG
```

## Ce que ce lab ne prouve pas

- **ArgoCD** : il n'est pas installé ici. L'effet de la réécriture `tag@digest`
  sur l'état `OutOfSync` reste à observer sur le homelab.
- **La sortie de secours en GitOps** : si le label est dans Git, ArgoCD peut le
  remettre aussitôt. Il faudra passer par Git ou suspendre la synchronisation.
- **Un cluster à plusieurs nœuds**, ou un redémarrage sans accès à Internet.
