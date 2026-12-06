# LinkShorter

**TR** · [English below](#linkshorter-1)

Uzun bağlantıları 6 karakterlik kısa kodlara çeviren küçük bir bağlantı kısaltma servisi. Kısa adrese gidildiğinde asıl adrese yönlendirir ve tıklanma sayısını tutar.

## Özellikler

- Uzun adresten kısa bağlantı üretme
- Kısa bağlantıdan asıl adrese yönlendirme
- Bağlantı başına tıklanma sayacı
- Oluşturulan bağlantıları listeleme ve silme
- Basit bir web arayüzü

## Teknolojiler

Node.js, Express, nanoid

## Kurulum

```bash
npm install
node index.js        # http://localhost:3000 (PORT ortam değişkeniyle değişir)
```

## API

| Yol | Açıklama |
|---|---|
| `POST /kisalt` | `{ "url": "..." }` gönderir, kısa adresi döner |
| `GET /api/linkler` | Tüm bağlantıları listeler |
| `DELETE /sil/:kod` | Kısa kodu siler |
| `GET /:kod` | Asıl adrese yönlendirir |

## Not

Bağlantılar bellekte tutulur, sunucu yeniden başlayınca silinir. Kalıcı depolama eklenmesi sıradaki geliştirme adımıdır.

---

# LinkShorter

A small link shortening service that turns long URLs into 6-character codes. Visiting a short link redirects to the original URL and counts the click.

## Features

- Create a short link from a long URL
- Redirect from the short link to the original URL
- Click counter per link
- List and delete created links
- Simple web interface

## Tech

Node.js, Express, nanoid

## Getting started

```bash
npm install
node index.js        # http://localhost:3000 (change with the PORT environment variable)
```

## API

| Route | Description |
|---|---|
| `POST /kisalt` | Send `{ "url": "..." }`, get the short URL back |
| `GET /api/linkler` | List all links |
| `DELETE /sil/:kod` | Delete a short code |
| `GET /:kod` | Redirect to the original URL |

## Note

Links are stored in memory and are lost when the server restarts. Persistent storage is the next planned step.
