# Ernandes Greike Seguro Auto - Deploy Completo na Hostinger

## Estrutura entregue

- Frontend: React + Vite + Tailwind (`src/`)
- Backend real: Node + Express + JWT + bcrypt + MySQL (`server/index.js`)
- SQL inicial: `server/sql/schema.sql`
- Variaveis de ambiente: `server/.env.example`

## 1. Requisitos

- Hostinger VPS (recomendado)
- Node.js 20+
- MySQL 8+
- PM2 (para manter API online)
- Nginx (proxy reverso)

## 2. Banco de dados (SQL inicial)

1. Crie o banco MySQL.
2. Importe o schema:

```bash
mysql -u USUARIO -p < server/sql/schema.sql
```

Isso cria:
- `users`
- `user_snapshots`
- `recovery_requests`
- admin inicial:
  - email: `ernandesgreike@gmail.com`
  - senha: `admin123`

## 3. Configurar .env da API

Copie:

```bash
cp server/.env.example server/.env
```

Edite:
- `JWT_SECRET` com valor forte
- `CLIENT_ORIGIN` com o dominio do frontend
- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`

## 4. Subir API

Na raiz do projeto:

```bash
npm install
pm2 start server/index.js --name eg-seguro-auto-api
pm2 save
```

Teste:

```bash
curl http://127.0.0.1:8080/api/health
```

## 5. Build do frontend

```bash
npm run build
```

Publicar pasta `dist/` no dominio principal.

## 6. Nginx (exemplo)

```nginx
server {
  listen 80;
  server_name seu-dominio.com;

  root /var/www/eg-seguro-auto/dist;
  index index.html;

  location / {
    try_files $uri /index.html;
  }

  location /api/ {
    proxy_pass http://127.0.0.1:8080/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

## 7. Endpoints principais prontos

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/recover-request`
- `GET /api/me`
- `PATCH /api/me`
- `PUT /api/snapshot`
- `GET /api/admin/users`
- `PATCH /api/admin/users/:id`
- `DELETE /api/admin/users/:id`
- `GET /api/admin/recoveries`
- `PATCH /api/admin/recoveries/:id`

## 8. Observacao operacional

Para ambiente de producao, use HTTPS (Let's Encrypt), backup diario do MySQL e monitoramento PM2.