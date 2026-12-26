# Submission n8n Study Jam - GDGoC Universitas Widyatama

## 👤 Informasi Peserta
- **Nama Lengkap**: Muhammad Rizki Prasetya Adhyarahman
- **NIM**: 10126268
- **Program Studi**: Teknik Informatika
- **Username GitHub**: [@mykito09](https://github.com/mykito09)
- **URL Repositori Tugas**: [https://github.com/mykito09/GDGoC-n8n-StudyJam](https://github.com/mykito09/GDGoC-n8n-StudyJam)

---

## 📊 Matriks Progres Tugas (P1 - P5)

| Pertemuan | Topik Tugas | Tautan File Workflow (.json) | Bukti Eksekusi (Screenshot) | Status |
| :---: | :--- | :---: | :---: | :---: |
| **P1** | Pengenalan n8n & Workflow Automation Dasar | [P1_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P1_MuhammadRizkiPrasetyaAdhyarahman.json) | [P1_MuhammadRizkiPrasetyaAdhyarahman.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P1_MuhammadRizkiPrasetyaAdhyarahman.png) | Selesai |
| **P2** | Webhook Triggers & Data Transformation | [P2_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P2_MuhammadRizkiPrasetyaAdhyarahman.json) | [P2_MuhammadRizkiPrasetyaAdhyarahman_CanvasWorkflow.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P2_MuhammadRizkiPrasetyaAdhyarahman_CanvasWorkflow.png) | Selesai |
| **P3** | Advanced API Integration & Error Handling | [P3_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P3_MuhammadRizkiPrasetyaAdhyarahman.json) | [P3_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P3_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png) | Selesai |
| **P4** | AI Agent & LLM Chain Automation di n8n | [P4_10126268_MuhammadRizkiPrasetyaAdhyarahman.json](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P4_10126268_MuhammadRizkiPrasetyaAdhyarahman.json) | [P4_10126268_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png](https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P4_10126268_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png) | Selesai |
| **P5** | Capstone Final Project: Smart Autonomous AI | [P5_MuhammadRizkiPrasetyaAdhyarahman.json(https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P5_MuhammadRizkiPrasetyaAdhyarahman.json) | [P5_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png(https://github.com/mykito09/GDGoC-n8n-StudyJam/blob/main/P5_MuhammadRizkiPrasetyaAdhyarahman_Workflow.png) | Selesai |

---

## 💡 Ringkasan & Solusi Otomasi (Workflow Highlights)
- **Tujuan Workflow**: Mengotomatiskan bantuan penyusunan jadwal prioritas, pemecahan tugas menjadi langkah kecil, serta perangkuman catatan harian melalui Direct Message (DM) Slack. Otomasi ini mencegah loop pesan bot, menjaga konteks percakapan per pengguna, serta menyajikan rencana kerja yang ringkas dan personal secara langsung di Slack.
- **Node Kunci yang Digunakan**:Slack Trigger (Input User), If (Anti-Loop Filter), Slack (Get Info User), Switch (Switch Mode), Edit Fields / Set (Set Mode Jadwal, Set Mode Tugas, Set Mode Umum, Format Balasan), AI Agent (AI Agent Jadwal) dengan Google Gemini Chat Model dan Simple Memory, serta Slack (Balas DM Slack).
- **Logika Alur Kerja**: Pesan masuk dari Slack DM (Input User) terlebih dahulu disaring oleh Anti-Loop Filter untuk memastikan pesan berasal dari pengguna asli pada kanal DM (channel_type === 'im') dan bukan dari bot atau subtype pesan sistem. Data profil pengguna kemudian diambil melalui Get Info User, lalu Switch Mode memetakan isi pesan ke Set Mode Jadwal (JADWAL_PRIORITAS), Set Mode Tugas (PECAH_TUGAS), atau Set Mode Umum (RINGKAS_UMUM). AI Agent Jadwal memproses perintah sesuai mode terpilih dengan dukungan riwayat obrolan di Simple Memory per ID pengguna, merapikan hasilnya melalui Format Balasan, dan mengirimkannya kembali ke DM pengguna lewat Balas DM Slack.

---

## 🌟 Refleksi & Kesan Belajar
Untuk patch 5 masih ide murahan, harus lebih berkembang.
