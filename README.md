# 📱 Smartphone Dictionary

Web kamus smartphone dengan fitur pencarian, detail spesifikasi lengkap, perbandingan perangkat (ala Apple Compare), dan asisten AI (Ollama Unismuh).

## Struktur Project

```
smartphone-dictionary/
├── server/          → Backend Express.js (API data + proxy AI)
│   ├── data/        → Dataset smartphones.json
│   ├── routes/      → Endpoint /api/phones dan /api/ai
│   └── scripts/     → Script convert CSV Kaggle → JSON
└── client/          → Frontend React (Vite)
    └── src/
        ├── components/  → SearchBar, PhoneCard, PhoneDetails, ComparisonView, AIChatAssistant
        └── services/    → api.js (komunikasi ke backend)
```

## Cara Menjalankan

### 1. Backend (terminal pertama)
```bash
cd server
npm install
npm start          # jalan di http://localhost:5001
```

### 2. Frontend (terminal kedua)
```bash
cd client
npm install
npm run dev        # jalan di http://localhost:5173
```

Buka **http://localhost:5173** di browser.

## Mengganti Dataset dengan Data Kaggle (GSMArena)

1. Taruh file CSV kamu (misal `gsm.csv`) di folder `server/scripts/`
2. Jalankan:
   ```bash
   cd server/scripts
   python3 convert_csv.py gsm.csv
   ```
3. File `server/data/smartphones.json` akan tergantikan otomatis. Restart backend.

## Menambah HP Baru (misal iPhone 16)

Edit `server/data/smartphones.json`, tambahkan objek baru dengan format yang sama seperti data lain. Restart backend — HP baru otomatis muncul di web (search, detail, compare, AI).

## Konfigurasi AI (Ollama Kampus)

Backend memakai `https://ollama.if.unismuh.ac.id` secara default.
Ganti model/URL lewat environment variable:

```bash
OLLAMA_URL=https://ollama.if.unismuh.ac.id OLLAMA_MODEL=llama3 npm start
```

Cek model yang tersedia di kampus: buka `http://localhost:5001/api/ai/models`
