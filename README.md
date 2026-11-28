# 🧶 Puf Örgü

El yapımı örgü ürünleri (puf, sepet, makrome, dekoratif ürünler) satan bir işletme için ürün kataloğu ve yönetim paneli. Müşteriler ürünleri kategoriye göre inceler ve WhatsApp üzerinden sipariş verir; işletme sahibi ürünleri admin panelinden yönetir.

**Canlı:** https://puf-orgu-web.vercel.app

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Storage-3FCF8E?logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## Özellikler

**Vitrin**
- Ana sayfa, öne çıkan ürünler, kategori bazlı ürün listesi
- Ürün detay sayfası (malzeme, ölçü, renk seçenekleri, görsel galerisi, stok durumu)
- Hakkımızda ve iletişim sayfaları
- WhatsApp ile tek dokunuşla sipariş / soru butonu
- SEO ve Open Graph meta verileri

**Admin paneli** (`/admin`)
- Parola ile giriş; Ayarlar sayfasından parola değiştirme (bcrypt)
- Ürün ekleme, düzenleme, silme; öne çıkan ürün sıralaması
- Supabase Storage'a görsel yükleme (JPG / PNG / WebP)

## Teknolojiler

| Katman | Teknoloji |
|---|---|
| Uygulama | Next.js 16 (App Router), React 19 |
| Veritabanı | PostgreSQL + Prisma ORM |
| Dosya depolama | Supabase Storage |
| Kimlik doğrulama | bcryptjs |
| Yayın | Vercel |

## Proje Yapısı

```
src/
├── app/
│   ├── page.js              # Ana sayfa
│   ├── urunler/             # Ürün listesi ve [slug] detay
│   ├── hakkimizda/, iletisim/
│   ├── admin/               # Giriş, ürünler, ayarlar
│   └── api/                 # products, categories, upload, auth
├── components/              # Header, Footer, ProductCard, WhatsApp butonları
└── lib/prisma.js
prisma/
├── schema.prisma            # Category, Product, Admin
└── seed.js
```

## Kurulum

Gereksinim: Node.js 20+, PostgreSQL veritabanı, Supabase projesi (görsel depolama için).

```bash
git clone https://github.com/ugurboz/Puf-Orgu_web.git
cd Puf-Orgu_web
npm install
```

Kök dizinde `.env` oluşturun:

```env
DATABASE_URL="postgresql://..."
NEXT_PUBLIC_SUPABASE_URL="https://<proje>.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="..."
SUPABASE_SERVICE_ROLE_KEY="..."
ADMIN_PASSWORD="..."
```

Veritabanını hazırlayıp geliştirme sunucusunu başlatın:

```bash
npx prisma db push
node prisma/seed.js
npm run dev
```

Uygulama http://localhost:3000 adresinde açılır.

## Lisans

[MIT](LICENSE)
