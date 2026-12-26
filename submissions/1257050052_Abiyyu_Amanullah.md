# Submission n8n Study Jam - GDGoC Universitas Widyatama

## 👤 Informasi Peserta
- **Nama Lengkap**: Abiyyu Amanullah
- **NIM**: 1257050052
- **Program Studi**: Teknik Informatika
- **Username GitHub**: [@abiyyumnllh](https://github.com/abiyyumnllh)
- **URL Repositori Tugas**: [https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam)

---

## 📊 Matriks Progres Tugas (P1 - P5)

| Pertemuan | Topik Tugas | Tautan File Workflow (.json) | Bukti Eksekusi (Screenshot) | Status |
| :---: | :--- | :---: | :---: | :---: |
| **P1** | Pengenalan n8n & Workflow Automation Dasar | [P1_Abiyyu_Amanullah.json](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-01/P1_Abiyyu_Amanullah.json) | [P1_Abiyyu_Amanullah.png](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-01/P1_Abiyyu_Amanullah.png) | Selesai |
| **P2** | Webhook Triggers & Data Transformation | [P2_Abiyyu_Amanullah.json](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-02/P2_Abiyyu_Amanullah.json) | [P2_Abiyyu_Amanullah.png](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-02/P2_Abiyyu_Amanullah.png) | Selesai |
| **P3** | Advanced API Integration & Error Handling | [P3_1257050052_Abiyyu_Amanullah.json](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-03/P3_1257050052_Abiyyu_Amanullah.json) | [P3_Abiyyu_Amanullah_Bukti_Positif.png](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-03/P3_Abiyyu_Amanullah_Bukti_Positif.png) • [P3_Abiyyu_Amanullah_Bukti_Negatif.png](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-03/P3_Abiyyu_Amanullah_Bukti_Negatif.png) | Selesai |
| **P4** | AI Agent & LLM Chain Automation di n8n | [P4_1257050052_Abiyyu Amanullah.json](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-04/P4_1257050052_Abiyyu_Amanullah.json) | [P4_1257050052_Abiyyu Amanullah.png](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-04/P4_1257050052_Abiyyu_Amanullah.png) | Selesai |
| **P5** | Capstone Final Project: Smart Autonomous AI | [P5_1257050052_Abiyyu_Amanullah.json](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-05/P5_1257050052_Abiyyu_Amanullah.json) | [P5_Canvas_1257050052.png](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-05/P5_Canvas_1257050052.png) • [P5_Chat_1257050052.png](https://github.com/abiyyumnllh/GDGoC-n8n-StudyJam/blob/main/Pertemuan-05/P5_Chat_1257050052.png) | Selesai |

---

## 💡 Ringkasan & Solusi Otomasi (Workflow Highlights)
Seiring berjalannya Study Jam dari Pertemuan 1 hingga Pertemuan 5, alur kerja otomasi yang saya bangun berkembang secara bertahap dari pertukaran data Webhook sederhana menuju sistem *multi-agent* otonom yang terhubung ke basis data eksternal dan antarmuka percakapan interaktif:

- **Pertemuan 1 (Dasar Webhook & HTTP Response):** Membangun fondasi alur kerja *request-response* secara *real-time* menggunakan **Webhook Node**, **Edit Fields (Set)**, dan **Respond to Webhook**. Data JSON (`Nama` dan `Pesan`) yang dikirim melalui metode `POST` dari Hoppscotch diolah menggunakan ekspresi dinamis sebelum dikembalikan sebagai respons sukses.
- **Pertemuan 2 (Integrasi AI Persona Generator):** Mengembangkan alur kerja sebelumnya dengan menyisipkan node **Google Gemini** di antara proses *input* dan *output* untuk menghasilkan respons berbasis AI sesuai persona tertentu dari payload yang diterima.
- **Pertemuan 3 (Logika Flow Control & Klasifikasi Sentimen):** Membangun sistem balasan otomatis ulasan pelanggan kafe menggunakan **Switch Node** untuk mengatur percabangan logika. Payload masuk dari **Input Webhook** dan **Format Input** dinilai terlebih dahulu oleh node **Reviewer (Gemini)** ke dalam empat kategori (`POSITIF`, `NETRAL`, `NEGATIF`, dan `SPAM`), lalu diarahkan ke jalur penanganan masing-masing sebelum dikirim kembali melalui node **Respond**.
- **Pertemuan 4 (Multi-Agent AI Customer Service & Community Manager di Slack):** Merancang asisten otonom **Kopi Ruang Temu** berbasis **Slack Trigger** yang dilengkapi filter **IF** anti-loop untuk membedakan pesan pengguna dengan pesan bot. Pesan yang masuk dirutekan oleh **Switch1** berdasarkan kanal:
  - **Jalur Komentar Publik (`AI Comment` + `Gemini 2.5 Flash` + `Structured Output Parser`):** Mengklasifikasikan komentar pelanggan menjadi `POSITIF` (otomatis membuat kode voucher acak `TEMU-xxx`), `NETRAL` (menjawab pertanyaan menu & info kafe dari Google Sheets `Info_Cafe_Publik` dan `Cek_Menu_Publik`), `NEGATIF` (membuat tiket keluhan baru di sheet `Tiket_CS` dengan kode kompensasi `MAAF-xxxx` dan memicu DM proaktif), serta `SPAM` (menghapus pesan otomatis melalui HTTP Request ke `slack.com/api/chat.delete`).
  - **Jalur Customer Service DM (`AI CS` + `Simple Memory`):** Memanfaatkan memori percakapan per pengguna serta 6 *Google Sheets Tools* (`Cek_Menu`, `Info_Cafe`, `Cek_Pesanan`, `Cek_Tiket`, `Cek_Reservasi`, dan `Buat_Reservasi`) untuk memverifikasi keluhan pesanan dan mengelola pemesanan meja berdasarkan kapasitas area.
- **Pertemuan 5 (Capstone Final Project — Ruang Interogasi AI):** Mengembangkan gim simulasi detektif interaktif berbasis **n8n Public Web Chat** dengan 4 skenario kasus misteri acak (*Sabotase Server Peluncuran*, *Kebocoran Soal Ujian Akhir*, *Skandal Cheat Final E-Sports*, dan *Pencurian Resep Kopi Juara*). Sistem ini mengorkestrasi arsitektur dua agen berbasis **Cohere** tanpa Gemini:
  - **Manajemen State, Guardrails & Perintah Sistem:** Node **Validasi dan State**, **Penentu Kasus Acak**, **Router Perintah**, dan **Balasan Sistem** mengelola state sesi melalui `$getWorkflowStaticData('global')`, pembatasan laju permintaan (*rate-limit*), filter *anti-prompt injection*, serta perintah `/kasus`, `/periksa` (uji forensik bukti), `/petunjuk`, `/status`, `/riwayat`, dan `/reset`.
  - **Arsitektur Multi-Agent (`AI Agent - Tersangka` & `AI Agent - Hakim`):** Tersangka mempertahankan alibi palsu menggunakan **Memory Sesi** dan indikator `[Status Mental]` dinamis hingga 2+ alibi terpatahkan dan motifnya terungkap. Node **Catat Pengakuan** mendeteksi pengakuan secara deterministik, sementara node **Cek Sudah Mengaku** memastikan dakwaan `/tuduh` sebelum tersangka mengaku langsung ditolak oleh **Tolak Tuduhan Cepat** tanpa memboroskan kuota LLM, dan baru dievaluasi oleh **AI Agent - Hakim** serta dihitung skor akhirnya oleh **Catat Putusan** setelah tersangka mengaku.

### Pertemuan 2: Webhook Triggers & Data Transformation (AI Persona Generator)
- **Tujuan Workflow**: Menyambungkan input data dari Webhook ke model AI Gemini supaya workflow bisa membalas request dari Hoppscotch secara otomatis dengan komentar yang sesuai input.
- **Node Kunci yang Digunakan**: Webhook, Edit Fields, Google Gemini (`Message a model`), dan Respond to Webhook.
- **Alur Kerja**:
  1. **Webhook** menangkap data JSON berisi `Nama` dan `Hobi` yang dikirim lewat metode POST di Hoppscotch.
  2. **Edit Fields** menggabungkan data tersebut memakai ekspresi `{{ $json.body.Nama }}` dan `{{ $json.body.Hobi }}` menjadi satu kalimat *prompt* utuh.
  3. **Message a model (Gemini 3 Flash Preview)** membaca *prompt* tadi dan membuatkan komentar sesuai instruksi.
  4. **Respond to Webhook** meneruskan hasil teks dari `{{ $json.content.parts[0].text }}` kembali sebagai balasan di Hoppscotch.

---

## 🌟 Refleksi & Kesan Belajar
Pengalaman mengikuti rangkaian n8n Study Jam GDGoC Universitas Widyatama dari Pertemuan 1 hingga Pertemuan 5 memberikan pemahaman menyeluruh tentang perancangan otomasi *backend* berbasis AI. Dimulai dari memahami konsep dasar alur data Webhook di Pertemuan 1–2 dan percabangan logika `Switch` di Pertemuan 3, pembelajaran berkembang jauh lebih mendalam di Pertemuan 4 saat mengintegrasikan *AI Agent* dengan *tool calling* Google Sheets, memori percakapan, serta proteksi anti-loop pada Slack.

Puncaknya pada Capstone Final Project di Pertemuan 5, saya tertantang untuk merancang sistem gim detektif multi-agen menggunakan model Cohere dan Public Web Chat lengkap dengan manajemen *state* sesi, pembatasan *rate-limit*, pertahanan *prompt injection*, serta pemisahan logika deterministik dan generatif. Rangkaian praktik langsung ini membuat saya jauh lebih siap merancang sistem agen AI yang terstruktur, aman, dan andal untuk kebutuhan aplikasi nyata.


