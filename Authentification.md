# Authentification & Sécurité

L'API utilise un système d'authentification JWT.

## Flux d'authentification

- Connexion avec identifiants (email + mot de passe)
- Récupération d'un token JWT
- Utilisation du token dans le header Authorization: Bearer <token>

## Sécurité

- CORS configuré
- CSRF désactivé côté API (stateless)
- Expiration des tokens : 1h

## Exemple

### Connexion

`POST /api/login`

**Body** :
```json
{ "email": "user@example.com", "password": "your_password" }
```

**Réponse** :
```json
{ "token": "<jwt_token>" }
```
