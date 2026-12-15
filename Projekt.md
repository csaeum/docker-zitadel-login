<!-- Projekt.md - Zitadel Login - START -->
# Docker Stack: Zitadel (zentraler Login / IdP)

Selbst gehostete, zentrale Identity-Plattform (OIDC) fuer die Content-Factory und
zugehoerige Tools. Laeuft auf dem **Hetzner-Server** (oeffentlich), damit interne
**und** externe Mandanten (IHR_PROJEKT, MANDANT_2) denselben Login nutzen.

- **zitadel**: IdP / OIDC-Provider, Traefik-Einstieg (TLS macht das zentrale Traefik)
- **db**: Postgres 16 (eigener, isolierter DB-Container nur fuer Zitadel)

## Architektur-Einordnung
- **Issuer:** `https://login.example.com` (fuer alle Clients identisch)
- **Clients (OIDC):** cf-review, Metabase (oeffentlich via frp) sowie interne Tools
  (NocoDB, n8n, ...) im Heimnetz/LXC 500 -> alle authentifizieren gegen diesen Issuer
- **Mandanten = Organisationen** in Zitadel (IHR_PROJEKT, MANDANT_2, ...)

## Integrationen (zentrale Stacks)
- **Traefik**: Routing/TLS via `traefik_proxy_network`, Backend per **h2c** (gRPC!)
- **Autoheal**: `autoheal=true` (DB mit Healthcheck)
- **shyim/docker-backup**: DB-Backup (Label auf `db`)

## Image-Basis
- ghcr.io/zitadel/zitadel (gepinnt), postgres:16-alpine

## Doku (Zitadel)
<https://zitadel.com/docs>
<!-- Projekt.md - Zitadel Login - ENDE -->
