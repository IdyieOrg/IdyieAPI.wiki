# Endpoints de l'API

## Utilisateurs

### `GET /api/users`

Récupérer la liste des utilisateurs.

**Paramètres optionnels** :
- `page`, `limit`

**Réponse** :
```json
{ "users": [...] }
```

---

### `POST /api/users`

Créer un nouvel utilisateur.

**Body** :
```json
{ "username": "john", "email": "john@example.com", "password": "secret" }
```

**Réponse** :
```json
{ "id": 1, "username": "john", ... }
```
