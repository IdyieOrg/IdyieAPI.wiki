# Modèles de données

## User

- id : integer
- username : string
- email : string
- password_digest : string
- created_at / updated_at

Relations : `has_many :posts`

## Post

- id : integer
- title : string
- content : text
- user_id : integer

Relations : `belongs_to :user`
