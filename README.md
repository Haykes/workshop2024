# Galerie de peintures

Dans cet atelier, une application Symfony regroupe les œuvres d’une galerie, ses clients et ses ventes.

## Ce que j’ai appris

J’ai appris à configurer les écrans de gestion avec EasyAdmin et à confier la conversion du HTML en PDF à un service dédié.

## Deux points d’entrée

- Le [contrôleur des peintures](workshop2024/src/Controller/Admin/PeintureCrudController.php) définit les champs de l’administration.
- [PdfService](workshop2024/src/Service/PdfService.php) transforme le HTML avec Dompdf et peut enregistrer le document ou renvoyer son contenu.

## Essai local

Depuis `workshop2024/`, copier `.env.example` dans `.env`. Générer séparément `APP_SECRET`, `MYSQL_PASSWORD` et `MYSQL_ROOT_PASSWORD` avec des valeurs hexadécimales aléatoires. Les deux variables `DEMO_*` ne servent qu’aux comptes de démonstration. Si elles sont vides, leurs mots de passe sont aléatoires.

```sh
docker compose up -d mysql
composer install
php bin/console doctrine:schema:create
symfony server:start
```

Le dépôt ne fournit pas de migration. Attendre que MySQL soit prêt et créer le schéma uniquement sur une base locale vide dédiée à cet exercice.
