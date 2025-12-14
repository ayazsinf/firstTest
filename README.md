# Phase‑1 Auth Starter (Keycloak + Spring Boot + Angular + i18n)

## Kurulum
```bash
cp .env
docker compose up --build
```

## URL'ler
- Frontend: http://localhost:4200
- Backend: http://localhost:8080
- Keycloak admin: http://localhost:8081 (admin/admin)

## Demo kullanıcılar
- testuser / test123  (ROLE_USER)
- admin / admin123    (ROLE_ADMIN)

## Test
- Login olduktan sonra UI'da:
  - “Call secured API” → `/api/hello`
  - Admin isen “Call admin API” → `/api/admin/hello`

## Doküman
- docs/01-auth-basics.md
