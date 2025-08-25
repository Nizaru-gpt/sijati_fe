🌸 Sijati Frontend (sijati_fe)

Frontend web untuk aplikasi Sijati — sistem manajemen florist & order.
Dibangun menggunakan React + Vite + TypeScript + TailwindCSS, dengan
integrasi API dari backend sijati_be.

------------------------------------------------------------------------

🚀 Tech Stack

-   React + Vite → framework & bundler
-   TypeScript → static typing
-   TailwindCSS → styling
-   Framer Motion → animasi
-   Axios → HTTP client
-   React Router → routing
-   ESLint + Prettier → code quality

------------------------------------------------------------------------

📂 Struktur Folder

    sijati_fe/
    ├── public/                # asset statis
    ├── src/
    │   ├── assets/            # gambar/icon
    │   ├── components/        # komponen UI reusable
    │   ├── pages/             # halaman utama
    │   ├── routes/            # konfigurasi route
    │   ├── services/          # API service (axios)
    │   ├── utils/             # helper/utility
    │   ├── App.tsx            # root app
    │   └── main.tsx           # entrypoint React
    ├── .env.example           # contoh environment variables
    ├── index.html
    ├── package.json
    └── README.md

------------------------------------------------------------------------

⚙️ Setup & Instalasi

1. Clone repository

    git clone https://github.com/Nizaru-gpt/sijati_fe.git
    cd sijati_fe

2. Install dependencies

    npm install

3. Setup environment variables

Buat file .env dari template .env.example:

    cp .env.example .env

Isi dengan konfigurasi sesuai environment:

    VITE_API_URL=http://localhost:3000   # URL backend API
    VITE_FIREBASE_API_KEY=your_firebase_key
    VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
    VITE_FIREBASE_PROJECT_ID=your_project_id
    VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
    VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
    VITE_FIREBASE_APP_ID=1:123456789:web:abcdef

  ⚠️ Jangan commit .env, gunakan .env.example sebagai template.

------------------------------------------------------------------------

🖥️ Development

Jalankan project di mode development:

    npm run dev

Akses di: http://localhost:5173

------------------------------------------------------------------------

🏗️ Build

Build untuk production:

    npm run build

Preview hasil build:

    npm run preview

Folder hasil build: dist/

------------------------------------------------------------------------

📜 Scripts

-   npm run dev → start development server
-   npm run build → build untuk production
-   npm run preview → preview hasil build
-   npm run lint → jalankan ESLint

------------------------------------------------------------------------

🚀 Deployment

Vercel

1.  Hubungkan repo ke Vercel
2.  Atur environment variables sesuai .env
3.  Deploy otomatis dari branch main

Netlify

1.  Hubungkan repo ke Netlify
2.  Tambahkan environment variables
3.  Build command: npm run build
    Publish directory: dist/

Static Hosting

Hasil build ada di folder dist/, bisa diupload ke server statis (Nginx,
Apache, dll).

------------------------------------------------------------------------

🤝 Kontribusi

1.  Fork repo ini
2.  Buat branch baru (git checkout -b feature/fitur-baru)
3.  Commit perubahan (git commit -m 'Tambah fitur baru')
4.  Push ke branch (git push origin feature/fitur-baru)
5.  Buat Pull Request

------------------------------------------------------------------------

📜 License

MIT © 2025 Nizaru-gpt
