FROM node:24-alpine AS build

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Tag de famille, pas une version figée : comme `python:3.12-slim` côté
# backend, il continue de recevoir les correctifs Alpine. `1.27-alpine` ne
# bougeait plus (Alpine 3.21) et portait 35 vulnérabilités corrigeables.
FROM nginx:1.31-alpine

# Alpine has published these fixes but nginx:1.31-alpine has not been rebuilt
# since. Without this step the Trivy scan of the `image-frontend` job fails on
# fixable HIGH CVEs (libxml2: CVE-2026-11979 and five others, busybox:
# CVE-2026-140044, openssl: CVE-2026-107494 and CVE-2026-124709). Drop a
# package once the upstream image ships its fix.
RUN apk upgrade --no-cache libxml2 busybox busybox-binsh ssl_client libcrypto3 libssl3

# Rendu en /etc/nginx/conf.d/default.conf au démarrage, après substitution de
# BACKEND_URL. Le défaut vaut pour docker compose ; le homelab l'écrase par le
# Service Kubernetes (http://todos-backend:8000).
ENV BACKEND_URL=http://backend:8000
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 8080
