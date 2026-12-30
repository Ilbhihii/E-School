# Smart School Academy (E-School)

Plateforme d'apprentissage de l'arabe et du Coran : une application web Laravel, une API REST et une application mobile Flutter.

## Fonctionnalités

| Espace | Fonctions principales |
|---|---|
| Administrateur | Utilisateurs, classes, niveaux, cours, plannings, offres et suivi des paiements |
| Professeur | Cours, devoirs, tests, séances en direct, disponibilités et notes de comportement |
| Étudiant | Cours, vidéos, devoirs, tests écrits et vocaux, planning et progression |
| Parent | Compte relié à celui des enfants |

La plateforme comprend aussi une messagerie, des notifications push, des rappels avant les séances en direct, un assistant pour les visiteurs et le paiement en ligne.

## Technologies

- **Back-end :** PHP 8.3, Laravel 8, Sanctum, Spatie Permission
- **Front-end :** Blade, Tailwind CSS, Alpine.js, Laravel Mix
- **Mobile :** Flutter, Provider, Dio
- **Services :** Stripe, PayPal, Pusher, Firebase, OpenAI
- **Base de données :** MySQL

## Installation

Prérequis : PHP 8.3, Composer, Node.js et MySQL.

```bash
git clone https://github.com/Ilbhihii/E-School.git
cd E-School
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Renseignez la base de données dans `.env`, puis lancez :

```bash
php artisan migrate --seed
npm run dev
php artisan serve
```

Le site est alors disponible sur `http://localhost:8000`. Les paiements, les notifications et l'assistant demandent les clés des services correspondants.

## Application mobile

Indiquez l'adresse de votre API dans `flutter_app/lib/config/api_config.dart`, puis :

```bash
cd flutter_app
flutter pub get
flutter run
```

## Tests

```bash
php artisan test
```

## Documentation

- [API REST](docs/api.md)
- [Notifications push](docs/V11_PUSH_NOTIFICATIONS.md)
- [Sécurité en production](docs/V10_PRODUCTION_HARDENING.md)
