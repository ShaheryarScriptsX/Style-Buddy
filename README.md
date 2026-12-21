# 💇 Style Buddy

**A beauty booking marketplace that connects salons and beauty professionals with customers nearby.**

Customers find a salon, compare services and prices, and book an appointment. Vendors get a professional profile, a service catalog and a booking inbox. Admins approve vendors and moderate content.

> 🚧 **Status: in progress.** Authentication works end to end (mobile app → API). Vendor discovery and booking are next.

![React Native](https://img.shields.io/badge/React_Native-Expo-20232A?style=flat&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/Admin-React_+_Vite-646CFF?style=flat&logo=vite&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![Zod](https://img.shields.io/badge/Validation-Zod-3E67B1?style=flat&logo=zod&logoColor=white)

---

## ✅ What works today

- **API** (Express): register, login, forgot password and `GET /auth/me`, with JWT auth, bcrypt password hashing and Zod input validation
- **Mobile app** (Expo): login, signup and forgot-password screens, a signed-in home screen, and sessions saved with AsyncStorage
- **Admin dashboard** (React + Vite): role-protected sign-in against the same API
- **Monorepo** with npm workspaces, so one `npm install` sets up everything

## 🗺️ Roadmap

- [x] Monorepo setup and architecture docs
- [x] Authentication (API, mobile, admin)
- [ ] Vendor profiles, services and prices
- [ ] Search by city, category and price
- [ ] Appointment booking and booking history
- [ ] Reviews, offers and featured vendors
- [ ] PostgreSQL + Prisma (replacing local JSON storage)
- [ ] Play Store release

## 🧱 Project structure

```text
style-buddy/
  apps/
    mobile/     React Native app (Expo)
    api/        Node.js + Express API
    admin/      Admin dashboard (React + Vite)
  packages/
    shared/     Shared constants and validation schemas
    config/     Shared lint and format config
  docs/
    product/        Product spec, MVP scope, vendor onboarding
    architecture/   System overview, backend modules, folder structure
```

## 🚀 Run it locally

Requires Node.js 20 or newer.

```bash
git clone https://github.com/ShaheryarScriptsX/Style-Buddy.git
cd Style-Buddy
npm install

cp apps/api/.env.example apps/api/.env   # then set JWT_SECRET
npm run dev:api      # API on http://localhost:4000
npm run web          # mobile app in the browser on http://localhost:8081
npm run dev:admin    # admin dashboard
```

To open the mobile app on an Android emulator, run `npm run android` instead of `npm run web`.

## 📚 Docs

- [Full product spec](docs/product/product-spec.md): features, screens, data models, API plan and release phases
- [MVP scope](docs/product/mvp-scope.md)
- [System overview](docs/architecture/system-overview.md)
- [Backend modules](docs/architecture/backend-modules.md)

---

Built by [Syed Muhammad Shaheryar](https://github.com/ShaheryarScriptsX) · [Portfolio](https://shaheryarportfolio-delta.vercel.app)
