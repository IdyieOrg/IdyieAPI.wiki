# Déploiement & Installation

## Lancement local

```bash
git clone git@github.com:IdyieOrg/idyie-api.git
cd idyie-api
bundle install
rails db:create db:migrate
rails s
```

## Docker

```bash
docker-compose up --build
```

## Variables d’environnement

- `DATABASE_URL`
- `JWT_SECRET_KEY`
