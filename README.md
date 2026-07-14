# AI Travel Planner

Ứng dụng lập kế hoạch du lịch thông minh sử dụng AI để tự động tạo lịch trình du lịch cá nhân hóa theo ngân sách, sở thích và thời tiết thực tế.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, TypeScript, Tailwind CSS, Zustand |
| Backend | Laravel 12, PHP 8.2 |
| Database | MySQL |
| Queue | Laravel Queue (database driver) |
| Maps | Leaflet + OpenStreetMap, OpenRouteService |
| AI | Groq API (LLaMA 3.3-70B) |
| Auth | JWT (tymon/jwt-auth) |
| Deploy (BE) | Docker + Supervisor on Render |
| Deploy (FE) | Vercel |

---

## Project Structure

```
travel/
├── backend/     # Laravel 12 REST API
└── frontend/    # Next.js 14 App Router
```

---

## Features

- 🤖 **AI Trip Generation** — Tự động sinh lịch trình theo ngày dựa trên điểm đến, ngân sách, số người, loại chuyến đi
- 💬 **AI Chat Editing** — Chỉnh sửa lịch trình bằng ngôn ngữ tự nhiên (thêm/sửa/xóa/dời hoạt động)
- 🌤️ **Weather Integration** — Tích hợp OpenWeather API, dự báo thời tiết theo ngày
- 🗺️ **Interactive Map** — Hiển thị lịch trình trên bản đồ Leaflet với chỉ đường OpenRouteService
- 👥 **Collaborative Trips** — Chia sẻ lịch trình, mời thành viên qua Qr code/link
- 📸 **Check-in** — Check-in tại địa điểm với ảnh và ghi chú
- 💰 **Budget & Expenses** — Theo dõi chi tiêu, phân tích ngân sách theo danh mục, chia tiền theo người
- 🎒 **Packing List** — AI tự động tạo danh sách đồ cần mang theo thời tiết và lịch trình
- 🌍 **Community** — Khám phá và clone lịch trình từ cộng đồng
- 🔔 **Notifications** — Thông báo khi lịch trình hoàn thành

---

## Backend Setup

### Yêu cầu
- PHP 8.2+
- Composer
- MySQL

### Cài đặt

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
```

Cấu hình `.env`:

```env
DB_DATABASE=tripai
DB_USERNAME=root
DB_PASSWORD=

QUEUE_CONNECTION=database
CACHE_STORE=file

AI_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key

OPENWEATHER_API_KEY=your_openweather_key
UNSPLASH_ACCESS_KEY=your_unsplash_key
GOOGLE_MAPS_API_KEY=your_google_maps_key
```

### Chạy migration 

```bash
php artisan migrate
```

### Chạy server

```bash
# Terminal 1 — API server
php artisan serve

# Terminal 2 — Queue worker (bắt buộc để generate trip)
php artisan queue:work --timeout=300
```

### Docker (production)

```bash
docker build -t tripai-backend .
docker run -p 10000:10000 --env-file .env tripai-backend
```

> Dockerfile sử dụng Supervisor để chạy đồng thời web server và queue worker trong 1 container.

---

## Frontend Setup

### Yêu cầu
- Node.js 18+
- npm

### Cài đặt

```bash
cd frontend
npm install
cp .env.local.example .env.local
```

Cấu hình `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
NEXT_PUBLIC_MAP_TILE_URL=https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png
NEXT_PUBLIC_UNSPLASH_ACCESS_KEY=your_unsplash_key
NEXT_PUBLIC_OPENROUTESERVICE_API_KEY=your_openrouteservice_key
```

### Chạy dev server

```bash
npm run dev
```

Truy cập: [http://localhost:3000](http://localhost:3000)

### Build production

```bash
npm run build
npm run start
```

---

## API Overview

Base URL: `/api`

| Group | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` |
| Trips | `GET/POST /trips`, `GET/DELETE /trips/{id}`, `GET /trips/{id}/status` |
| AI Chat | `POST /trips/{id}/chat` |
| Places | `POST/PUT/DELETE /trips/{tripId}/days/{dayId}/places/{placeId}` |
| Check-in | `POST /trips/{tripId}/places/{placeId}/checkin` |
| Expenses | `GET/POST/PUT/DELETE /trips/{tripId}/expenses` |
| Members | `GET/POST /trips/{tripId}/members`, `POST /trips/{tripId}/members/invite` |
| Community | `GET /community`, `POST /community/{id}/clone` |
| Notifications | `GET /notifications`, `PUT /notifications/{id}/read` |
---

## Deployment

### Backend — Render

- Push folder `backend/` lên repository
- Render tự build Docker image từ `Dockerfile`
- Supervisor quản lý 2 process: `php artisan serve` + `php artisan queue:work`
- Set environment variables trên Render dashboard

### Frontend — Vercel

- Push folder `frontend/` lên repository
- Connect Vercel, framework auto-detected là Next.js
- Set `NEXT_PUBLIC_API_URL` trỏ đến backend Render URL

---

## External APIs

| Service | Usage |
|---|---|
| [Groq](https://groq.com) | AI trip generation & chat |
| [OpenWeather](https://openweathermap.org) | Weather forecast 5 ngày |
| [Unsplash](https://unsplash.com/developers) | Ảnh bìa tự động cho trip |
| [OpenRouteService](https://openrouteservice.org) | Chỉ đường trên bản đồ |
