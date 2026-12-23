# Comic-to-Video AI Generator

Sistem berbasis Web untuk mengonversi gambar komik/manga menjadi video animasi pendek secara otomatis menggunakan AI generative (Image-to-Video models).

Aplikasi ini dirancang dengan arsitektur **Asynchronous Job Queue** untuk menangani pemrosesan AI yang intensif tanpa memblokir antarmuka pengguna (*non-blocking UI*).

---

## 🏗️ Tech Stack

* **Frontend:** Vue.js 3 (Composition API), Pinia (State Management), TailwindCSS, Vue Router.
* **Backend:** FastAPI (Python 3.11+), Celery + Redis (Task Worker), WebSockets.
* **Database:** NeonDB (Serverless PostgreSQL).
* **Storage:** Cloudflare R2 / AWS S3 (penyimpan file gambar & video).
* **AI Processing:** griphubrouter (OpenAI-compatible: chat + image generation) / Higgsfield Seedance (Image-to-Video).

---

## 🚀 Quick Start

### Prerequisites

* Docker Desktop dengan Docker Compose
* Node.js 18+
* Database PostgreSQL / account NeonDB

### 1. Backend development stack

Salin `backend/.env.example` menjadi `backend/.env.local`, lalu isi setidaknya
`DATABASE_URL` dan `SECRET_KEY`. Konfigurasi development MinIO sudah tersedia
di file contoh tersebut. Jalankan dari root repository:

```bash
task dev
```

Perintah ini membangun image backend lalu menjalankan FastAPI dengan reload,
Celery worker, Celery Beat, Redis, dan MinIO. API tersedia di
`http://localhost:8000`, dokumentasi di `http://localhost:8000/docs`, MinIO API
di `http://localhost:9100`, dan MinIO Console di `http://localhost:9101`.
Bucket `comic-videos` dibuat otomatis. Database tetap memakai PostgreSQL/NeonDB
yang ditentukan di `backend/.env.local`.

Untuk menghentikan stack gunakan `task dev:stop` atau `Ctrl+C` pada terminal
yang menjalankan task. Jika Task belum terpasang, padanan Compose-nya adalah
`docker compose up --build`.

### 2. Frontend

Di terminal kedua:

```bash
cd frontend
npm install
npm run dev
```

Aplikasi tersedia di `http://localhost:5173`. Proxy Vite meneruskan API dan
WebSocket ke backend di port 8000.

---

## ⚙️ Environment Variables (.env)

### Backend (`backend/.env`)

```env
DATABASE_URL=postgresql://user:password@ep-cool-site-123456.us-east-2.aws.neon.tech/neondb?sslmode=require
REDIS_URL=redis://localhost:6380/0

SECRET_KEY=your_super_secret_jwt_key
ALGORITHM=HS256

# Storage (S3 / Cloudflare R2)
STORAGE_ENDPOINT_URL=https://<account_id>.r2.cloudflarestorage.com
STORAGE_ACCESS_KEY=your_access_key
STORAGE_SECRET_KEY=your_secret_key
STORAGE_BUCKET_NAME=comic-videos

# AI Services (chat + image via griphubrouter)
AI_PROVIDER_API_KEY=your_griphubrouter_key
AI_PROVIDER_BASE_URL=https://griphubrouter.web.id/v1
AI_PROVIDER_MODEL=gemini-3.8-flash
AI_IMAGE_MODEL=gpt-image

# AI Video (Higgsfield image-to-video)
VIDEO_PROVIDER=higgsfield
VIDEO_API_BASE_URL=https://api.higgsfield.ai
VIDEO_API_KEY_ID=
VIDEO_API_KEY_SECRET=your_higgsfield_key_secret
VIDEO_MODEL=alibaba/wan-3.0-prime/image-to-video
```

### Frontend (`frontend/.env`)

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
VITE_WS_BASE_URL=ws://localhost:8000/ws
```

---

## 📁 Struktur Repositori

```text
comic-to-video-ai/
├── architecture_documentation.md  # Arsitektur, antrean, WebSocket, dan polling provider
├── database_schema.md             # Skema, enum, indeks, dan constraint database
├── backend/                   # FastAPI Backend
│   ├── app/
│   │   ├── api/               # Endpoint Routers (REST & WS)
│   │   ├── core/              # Config, Security, DB session
│   │   ├── models/            # SQLAlchemy Data Models
│   │   ├── schemas/           # Pydantic Data Schemas
│   │   ├── services/          # Integrasi AI & S3
│   │   └── workers/           # Celery Async Tasks
│   ├── alembic/               # Migration scripts
│   ├── main.py
│   └── requirements.txt
├── frontend/                  # Vue.js 3 Frontend
│   ├── src/
│   │   ├── assets/
│   │   ├── components/        # UI Components (Uploader, Canvas, Player)
│   │   ├── router/            # Vue Router Config
│   │   ├── stores/            # Pinia Stores (Auth, Jobs, Canvas)
│   │   ├── views/             # Page Views
│   │   └── App.vue
│   └── package.json
└── README.md
```

Status proyek memakai nilai lowercase `draft`, `processing`, dan `completed`. Status render job memakai nilai uppercase `PENDING`, `PROCESSING`, `COMPLETED`, dan `FAILED`. Detail alur Celery serta keputusan polling tanpa webhook dijelaskan di `architecture_documentation.md`.

---

## Import arsip (ZIP / RAR)

Endpoint `POST /api/v1/panels/import-archive` (`multipart/form-data`: `project_id` + `archive`) mengekstrak gambar dari arsip lalu membuat satu `ComicPanel` per gambar. ZIP didukung native via `zipfile`; RAR via `rarfile` + binary eksternal.

Batas aman: arsip maks 200 MB, maks 100 gambar, 20 MB per gambar, total hasil ekstrak 500 MB. Arsip bersarang (nested archive), arsip terenkripsi, path traversal (`../`, absolute path), dan file yang magic bytes-nya bukan PNG/JPEG/WebP ditolak. Panel diurutkan natural berdasarkan nama file.

Kebutuhan binary RAR: di Windows, `C:\Program Files\WinRAR\UnRAR.exe` terdeteksi otomatis. Di production (Linux), install `unrar` (mis. `apt-get install unrar`) sehingga tersedia di `PATH`, atau set `UNRAR_TOOL=/usr/bin/unrar`.

---

## 🛠️ Troubleshooting

### Job macet di `PENDING`, antrean Redis kosong

Urutan yang benar adalah `db.commit()` **sebelum** `send_task`
(`backend/app/api/generations.py`). Versi lama mengirim task sebelum commit,
sehingga worker yang cepat tidak menemukan job di DB, menganggapnya orphan,
dan job tertinggal di `PENDING` permanen. Worker sekarang retry 3x bila job
belum terlihat, dan hanya menandai `orphan` setelah retry habis.

Pulihkan job `PENDING` yang macet (hanya `PENDING` yang `updated_at`-nya
lebih dari 120 detik yang di-requeue; job `FAILED` harus di-render ulang):

```bash
celery -A app.core.celery_app.celery_app call comic_video.requeue_pending_jobs
```

### `Received unregistered task of type 'comic_to_video.render_panel'`

Nama task yang dikirim API harus sama dengan yang didaftarkan worker
(`comic_video.render_panel`, lihat `RENDER_PANEL_TASK` di
`backend/app/core/celery_app.py`). Bila error ini muncul setelah update kode,
**restart API dan worker** — proses Python yang sudah berjalan tidak membaca
kode baru. Cek kolom `origin` di header pesan untuk tahu proses pengirim yang
masih memakai kode lama, lalu `taskkill /PID <pid> /F`.

### Perubahan `.env` tidak berpengaruh

`get_settings()` di-cache (`lru_cache`), jadi restart API dan worker setiap
kali mengubah `backend/.env`.

### `video provider is not configured`

Isi `VIDEO_API_KEY_ID` dan `VIDEO_API_KEY_SECRET` di `backend/.env` dengan
kredensial dari https://console.higgsfield.ai, lalu restart API dan worker.
Uji kredensial dulu tanpa antrean lewat script contoh (baca `HF_KEY` dari
`backend/.env.local` dengan format `key-id:key-secret`):

```bash
python examples\higgsfield_seedance.py
```

`invalid credentials` = key salah; `not_enough_credits` = key valid tapi
kuota habis, top up di console yang sama. Jangan render dari UI sebelum script
contoh berhasil — job yang gagal ikut menandai `FAILED`.

### `missed heartbeat` / `mingle: sync with N nodes`

Ada worker ganda yang hidup dan berebut antrean. Matikan proses Celery yang
tidak dipakai (`Get-Process python` lalu `taskkill`).

---

## 📄 Lisensi

[MIT License](LICENSE)
