# Kampüs Etkinlikleri — Backend REST API (Sprint 10: Kayıt, Giriş ve JWT)

Node.js, Express, Mongoose, `bcryptjs` ve `jsonwebtoken` kullanılarak geliştirilmiş; kullanıcı kaydı/girişi, JWT kimlik doğrulama ve etkinlik sahipliği kontrolü sunan REST API sunucusu.

## Kurulum ve Çalıştırma

Projeyi yerel ortamda çalıştırmak için `backend` klasöründe aşağıdaki komutları uygulayın:

```bash
cd backend
npm install
cp .env.example .env
# .env içine uzun ve rastgele bir JWT_SECRET değeri yazın:
# node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
npm run seed     # Örnek seed kullanıcısı ve 6 etkinliği veritabanına yükler
npm run dev      # http://localhost:3000 (dosya değişince yeniden başlar)
```

Normal başlatma için:

```bash
npm start        # node src/server.js
```

## Ortam Değişkenleri (`.env`)

Sunucu ve veritabanı bağlantı ayarları `.env` dosyasından (`dotenv/config`) okunur. Repoyu klonladıktan sonra `.env.example` dosyasını kopyalayarak `.env` oluşturun ve değerleri tanımlayın:

```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/kampus
JWT_SECRET=buraya-uzun-rastgele-bir-secret-yazin
JWT_EXPIRES_IN=1h
```

* `PORT`: API sunucusunun dinleyeceği port numarası (varsayılan: `3000`).
* `MONGODB_URI`: MongoDB yerel veya Atlas bağlantı adresi.
* `JWT_SECRET`: Token imzalama gizli anahtarı (zorunlu; tanımlı değilse sunucu başlamaz).
* `JWT_EXPIRES_IN`: Token geçerlilik süresi (ör. `1h`).
* `.env` ve `node_modules/` klasörü `.gitignore` içindedir ve GitHub'a gönderilmez.

## REST Sözleşmesi

### Sağlık ve Kimlik Doğrulama

| Method | Endpoint | Yetki | Başarılı | Hata |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/health` | Açık | 200 | — |
| POST | `/auth/register` | Açık | 201 | 400, 409 |
| POST | `/auth/login` | Açık | 200 | 401 |
| GET | `/auth/me` | Bearer Token | 200 | 401 |

### Etkinlikler

| Method | Endpoint | Yetki | Başarılı | Hata |
| :--- | :--- | :--- | :--- | :--- |
| GET | `/events` | Açık | 200 | — |
| GET | `/events/upcoming` | Açık | 200 | — |
| GET | `/events/:id` | Açık | 200 | 404 |
| POST | `/events` | Bearer Token | 201 | 400, 401 |
| PATCH | `/events/:id` | Bearer Token (Sadece sahibi) | 200 | 400, 401, 403, 404 |
| DELETE | `/events/:id` | Bearer Token (Sadece sahibi) | 204 | 401, 403, 404 |

### Standart Hata Biçimi
Bütün hatalar aynı JSON biçiminde döner:
```json
{
  "error": {
    "message": "Invalid email or password"
  }
}
```

## Klasör Yapısı

```
backend/
  src/
    config/
      database.js
    controllers/
      auth-controller.js
      event-controller.js
    data/
      seed-events.js
    middleware/
      auth.js
    models/
      event-model.js
      user-model.js
    routes/
      auth-routes.js
      event-routes.js
    utils/
      date.js
    app.js
    seed.js
    server.js
  .env.example
  .gitignore
  package.json
  README.md
```

## Geliştirici
**Tarık Başkan** (`2416501012`)  
Süleyman Demirel Üniversitesi, Bilgisayar Mühendisliği
