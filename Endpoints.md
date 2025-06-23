# Endpoints de l'API

---

## 🔧 Schéma de la base de données

### `GET /api/v1/database/schema`

**Description**  
Retourne le schéma actuel de la base de données connectée.

**Réponse — 200 OK** :
```json
{
  "schema": { ... }
}
```

**Codes erreurs possibles** :

- `500 Internal Server Error` — en cas d'échec de récupération du schéma.

---

## 🔎 Exécution de requête SQL

### `GET /api/v1/database/query?query=<SQL>`

**Description**  
Permet d’exécuter une requête SQL directement sur la base de données.

**Paramètres**

| Paramètre | Type | Obligatoire | Description |
|-----------|------|-------------|-------------|
| query | string | Oui | Requête SQL à exécuter |

**Exemple d'appel :**

```bash
GET /api/v1/database/query?query=SELECT%20*%20FROM%20users
```

**Réponse — 200 OK** :
```json
{
  "data": [...]
}
```

**Codes erreurs possibles** :

- `400 Bad Request` — si aucun paramètre `query` fourni.
- `500 Internal Server Error` — si la requête échoue.

---

## 🤖 Génération de requête à partir d'un prompt IA

### `GET /api/v1/prompts?prompt=<text>`

**Description**  
Permet de soumettre une requête en langage naturel à l'IA qui générera la requête SQL, exécutera la requête et retournera les données formatées.

**Paramètres**

| Paramètre | Type | Obligatoire | Description |
|-----------|------|-------------|-------------|
| prompt | string | Oui | Instruction en langage naturel à transformer en requête SQL |

**Exemple d'appel :**

```bash
GET /api/v1/prompts?prompt=Montre moi tous les utilisateurs actifs
```

**Réponse — 200 OK** :

Selon le type de requête, le format des données peut varier.

### Exemple `barChart`

```json
{
  "message": "Prompt received",
  "data": "{ \"data_type\": \"barChart\", \"content\": { ... } }"
}
```

### Exemple `table`

```json
{
  "message": "Prompt received",
  "data": "{ \"data_type\": \"table\", \"content\": { ... } }"
}
```

**Codes erreurs possibles** :

- `400 Bad Request` — si aucun `prompt` n’est fourni.
- `500 Internal Server Error` — si un problème survient dans l’appel des services IA.

---

## 💡 Fonctionnement interne

- Le endpoint `/prompts` appelle d’abord `IdyieLLMService` pour transformer le prompt en SQL.
- Puis le SQL est exécuté via `MysqlConnectionService`.
- Les résultats sont ensuite formatés via `IdyieFormatterService`.
