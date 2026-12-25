# Esercizi Laravel

Esercizi e progetti didattici in Laravel. Ogni cartella era un repository separato: qui c'è tutta la sua cronologia.

| Progetto | Ultima modifica | Commit | Originale |
|---|---|---|---|
| [laravel-api](./laravel-api) | 2023-12-13 | 5 | [archiviato](https://github.com/Manu199/laravel-api) |
| [boolpress-auth](./boolpress-auth) | 2023-12-06 | 1 | [archiviato](https://github.com/Manu199/boolpress-auth) |
| [laravel-one-to-many](./laravel-one-to-many) | 2023-12-04 | 1 | [archiviato](https://github.com/Manu199/laravel-one-to-many) |
| [laravel-many-to-many](./laravel-many-to-many) | 2023-12-04 | 1 | [archiviato](https://github.com/Manu199/laravel-many-to-many) |
| [laravel-auth](./laravel-auth) | 2023-11-28 | 2 | [archiviato](https://github.com/Manu199/laravel-auth) |
| [laravel-dc-comics](./laravel-dc-comics) | 2023-11-23 | 1 | [archiviato](https://github.com/Manu199/laravel-dc-comics) |
| [laravel-migration-seeder](./laravel-migration-seeder) | 2023-11-21 | 1 | [archiviato](https://github.com/Manu199/laravel-migration-seeder) |
| [laravel-model-controller](./laravel-model-controller) | 2023-11-20 | 1 | [archiviato](https://github.com/Manu199/laravel-model-controller) |
| [laravel-boolando](./laravel-boolando) | 2023-11-20 | 2 | [archiviato](https://github.com/Manu199/laravel-boolando) |
| [laravel-primi-passi](./laravel-primi-passi) | 2023-11-16 | 2 | [archiviato](https://github.com/Manu199/laravel-primi-passi) |

## Come avviarli

Entra nella cartella del progetto, poi:

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm run dev
php artisan serve
```

Prima di `migrate` imposta il database nel file `.env`.
