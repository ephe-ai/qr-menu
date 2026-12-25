# QR Menu

A digital menu for cafes and restaurants. Guests scan a QR code and read the menu on their phone. The owner edits products, prices and photos from an admin panel.

[Türkçe README](README.tr.md)

![The menu in English](docs/menu-en.png)

## Features

- Menu in Turkish, English and Arabic, with light and dark themes
- Categories, products, prices and discounts managed from the admin panel
- Product photos resized and converted to WebP on upload
- Visit and product view statistics
- Optional two-factor login for the admin
- Backup and restore as JSON or ZIP (needs two-factor login turned on)
- One SQLite file, no separate database server

The admin panel itself is in Turkish.

## Getting started

You need Node.js 22.12 or newer.

```bash
git clone https://github.com/ephe-ai/qr-menu.git
cd qr-menu
npm ci
cp .env.example .env.local
npm run setup
npm run dev
```

`npm run setup` creates `data/menu.db` and fills it with a demo menu. The menu opens at `http://localhost:3000`, the admin panel at `http://localhost:3000/admin/login`. The demo login is in `.env.example`.

## Before you go live

1. Set `NEXTAUTH_URL` to your address and `NEXTAUTH_SECRET` to a long random value.
2. Set your own `ADMIN_USERNAME` and `ADMIN_PASSWORD` (at least 12 characters) before running `npm run setup`, or change the password later on the profile page.
3. Turn on two-factor login. Backup, restore and clearing the menu ask for it.
4. Replace the demo menu, logo and contact details.
5. Run `npm run build`, then `npm run start`.

The database lives in `data/` and photos in `public/uploads/`. Both need a disk that survives restarts, so serverless hosting will not work without changes.

## Screenshots

| Product | Dashboard | Products |
| :---: | :---: | :---: |
| ![Product details](public/screenshots/02-urun-detay.png) | ![Admin dashboard](public/screenshots/04-admin-kontrol-paneli.png) | ![Product management](public/screenshots/06-admin-urunler.png) |

## Built with

Next.js 15, TypeScript, Tailwind CSS, SQLite (better-sqlite3), NextAuth and sharp.

## License

[MIT](LICENSE)
