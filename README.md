# SOP AI Agent with Telegram & Google Sheets (n8n)

Sistem ini adalah asisten virtual otomatis yang dirancang untuk menjawab pertanyaan seputar prosedur operasional standar (SOP) perusahaan seperti cuti, lembur, dan reimbursement secara instan melalui Telegram.

## 🚀 Fitur Utama
- **Telegram Integration:** Interaksi langsung dengan pengguna melalui bot Telegram.
- **Input Filtering:** Validasi pesan masuk menggunakan logika kata kunci untuk memastikan relevansi topik.
- **RAG-based AI Agent:** AI hanya memberikan jawaban berdasarkan basis data yang ada di Google Sheets (Data Pertanyaan).
- **Zero Hallucination:** Menggunakan "Hard Rules" pada System Prompt untuk mencegah AI mengarang informasi di luar SOP.
- **Automated Error Handling:** Memberikan panduan bantuan otomatis jika input pengguna tidak dikenali oleh sistem.

## 🛠️ Stack Teknologi
- **n8n:** Platform orkestrasi otomasi.
- **Groq (Llama 3.3):** Model bahasa besar (LLM) sebagai otak agen.
- **Google Sheets:** Sebagai database eksternal (Tool) untuk menyimpan data SOP.
- **Telegram Bot API:** Antarmuka komunikasi dengan pengguna.

## 📋 Struktur Workflow
1. **Telegram Trigger:** Menangkap pesan teks dari pengguna.
2. **Input Validation (If/Switch):** Memeriksa apakah pesan mengandung kata kunci SOP yang valid.
3. **AI Agent (Tool-calling):** Mencari jawaban di Google Sheets jika input valid.
4. **Error Handling (False Path):** Mengirimkan instruksi bantuan jika input tidak valid.
5. **Response Delivery:** Mengirimkan jawaban final kembali ke Telegram.
