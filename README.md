# Kampüs Etkinlikleri — Sprint 10 (Kayıt, Giriş ve JWT)

Aynı repoda iki uygulama:
* **`frontend/`**: React + Vite (port `5173`) — Etkinlikleri gösteren arayüz uygulaması
* **`backend/`**: Node.js + Express + Mongoose + JWT (port `3000`) — Kullanıcı kaydı/girişi, Bearer token kimlik doğrulama ve etkinlik sahipliği kontrolü sunan REST API sunucusu

## Canlı Vercel Adresi (Frontend)
* **Canlı Adres:** [https://tarikbaskan-frontend.vercel.app](https://www.google.com/search?q=https://tarikbaskan-frontend.vercel.app)

## Backend Kurulum ve Çalıştırma (`backend/`)

```bash
cd backend
npm install
cp .env.example .env
# .env içine uzun ve rastgele bir JWT_SECRET değeri yazın:
# node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
npm run seed     # Veritabanını temizler, hash'li seed kullanıcısı ve 6 örnek etkinlik ekler
npm run dev      # http://localhost:3000
```

### REST Sözleşmesi (`backend/`)

| Method | Endpoint | Yetki | Amaç | Başarılı | Hata |
| :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/health` | Açık | Sunucu sağlık kontrolü | 200 | — |
| POST | `/auth/register` | Açık | Yeni kullanıcı kaydı (bcrypt hash) | 201 | 400, 409 |
| POST | `/auth/login` | Açık | Giriş yapıp JWT alma (`{ token, user }`) | 200 | 401 |
| GET | `/auth/me` | Bearer Token | Token sahibini döndürür | 200 | 401 |
| GET | `/events` | Açık | Listeyi getir (`?search=` & `?category=`) | 200 | — |
| GET | `/events/upcoming` | Açık | Yaklaşan etkinlikler (tarihe göre sıralı) | 200 | — |
| GET | `/events/:id` | Açık | Tek etkinlik (`_id`) | 200 | 404 |
| POST | `/events` | Bearer Token | Yeni etkinlik (`owner` token'dan gelir) | 201 | 400, 401 |
| PATCH | `/events/:id` | Bearer Token (Sadece sahibi) | Güncelle | 200 | 400, 401, 403, 404 |
| DELETE | `/events/:id` | Bearer Token (Sadece sahibi) | Sil | 204 | 401, 403, 404 |

## Frontend Kurulum ve Çalıştırma (`frontend/`)

```bash
cd frontend
npm install
npm run dev      # http://localhost:5173
```

Üretim derlemesi ve önizleme için:
```bash
npm run build    # tsc -b && vite build
npm run preview
```

## Repo Yapısı

```
web_design/
  frontend/
  backend/
    src/
      config/database.js
      utils/date.js
      middleware/auth.js
      models/
        user-model.js
        event-model.js
      controllers/
        auth-controller.js
        event-controller.js
      routes/
        auth-routes.js
        event-routes.js
      data/seed-events.js
      seed.js
      app.js
      server.js
    requests/
      kampus-api.json
      run-results.json
    .env.example
    .gitignore
    package.json
    README.md
  README.md
```

## Geliştirici
**Tarık Başkan** (`2416501012`)  
Süleyman Demirel Üniversitesi, Bilgisayar Mühendisliği
