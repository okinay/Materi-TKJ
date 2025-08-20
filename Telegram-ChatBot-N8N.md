---
Tutorial ini dibuat agar mudah dipahami oleh siswa SMK kelas XII. Ikuti setiap langkah secara berurutan dan jangan ragu untuk bertanya jika ada yang kurang jelas!
---

## Tutorial Membuat Telegram Chatbot dengan N8N dan Gemini

### 1. Instalasi Node.js

#### Windows
1. Kunjungi [nodejs.org](https://nodejs.org/).
2. Download versi LTS (Long Term Support).
3. Jalankan installer dan ikuti instruksi hingga selesai.
4. Verifikasi instalasi dengan membuka Command Prompt dan ketik:
   ```
   node -v
   npm -v
   ```
Penjelasan:
- Node.js adalah aplikasi yang dibutuhkan agar N8N bisa berjalan. Pastikan versi Node.js dan npm sudah muncul di terminal setelah instalasi.

#### macOS
1. Buka Terminal.
2. Install Homebrew (jika belum ada):
   ```
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
3. Install Node.js:
   ```
   brew install node
   ```
4. Verifikasi instalasi:
   ```
   node -v
   npm -v
   ```
Penjelasan:
- Homebrew adalah aplikasi untuk memudahkan instalasi software di Mac. Setelah install Node.js, cek versi seperti di atas.

### 2. Instalasi N8N

1. Buka Terminal/Command Prompt.
2. Install N8N secara global:
   ```
   npm install n8n -g
   ```
3. Verifikasi instalasi:
   ```
   n8n --version
   ```
Penjelasan:
- N8N adalah aplikasi untuk membuat automasi dan bot. Setelah instalasi, pastikan perintah `n8n --version` menampilkan versi N8N.

### 3. Menjalankan N8N

1. Jalankan N8N dengan perintah:
   ```
   n8n
   ```
2. N8N akan berjalan di browser pada alamat: [http://localhost:5678](http://localhost:5678)
Penjelasan:
- Pastikan N8N sudah aktif sebelum membuat workflow. Jika ada error, cek instalasi Node.js dan N8N.

### 4. Membuat Bot Sederhana di N8N (Tanpa Telegram)

Sebelum menghubungkan ke Telegram, Anda bisa mencoba membuat bot sederhana di N8N untuk mengirim dan menerima pesan secara lokal:

#### 1. Buat Workflow Baru
1. Buka N8N di browser dengan mengetik alamat `http://localhost:5678` di Google Chrome atau browser lain.
2. Klik tombol "Create Workflow" di pojok kanan atas.

#### 2. Tambahkan Node "Chat Trigger"
1. Klik tombol "+" untuk menambah node baru.
2. Cari dan pilih node "Chat Trigger".
3. Node ini akan memulai workflow saat ada pesan masuk di chat (misal: chat internal N8N atau ekstensi chat yang didukung).

#### 3. Tambahkan Node "Set"
1. Klik tombol "+" lagi untuk menambah node baru.
2. Cari dan pilih node "Set".
3. Pada node "Set", klik "Add Field" dan buat field baru bernama `message` dengan value: `Halo, ini bot sederhana dari N8N!`

#### 4. Tambahkan Node "Chat Message"
1. Tambahkan node "Chat Message" dengan klik "+" dan cari "Chat Message".
2. Hubungkan node "Set" ke node "Chat Message" dengan drag garis dari output ke input.
3. Node ini akan mengirim balasan ke chat.

#### 5. Simpan dan Aktifkan Workflow
1. Klik tombol "Save" di atas.
2. Klik tombol "Activate" agar workflow bisa berjalan.

#### 6. Testing
1. Kirim pesan ke bot melalui platform chat yang terhubung dengan N8N (misal: chat internal N8N atau ekstensi chat).
2. Jika berhasil, Anda akan menerima balasan:
   ```json
   {
     "message": "Halo, ini bot sederhana dari N8N!"
   }
   ```
Penjelasan:
- Workflow ini hanya untuk latihan. Setelah paham, lanjut ke langkah berikutnya.

### 5. Membuat AI Agent dengan Model Chat Gemini di N8N

Setelah bot sederhana berjalan, Anda bisa menambahkan kemampuan AI dengan model chat Gemini:

#### 1. Siapkan API Key Gemini
1. Buka Google AI Studio di browser.
2. Daftar/login menggunakan akun Google.
3. Buat project baru dan dapatkan API Key Gemini.
4. Simpan API Key dengan aman (jangan dibagikan ke orang lain).

#### 2. Tambahkan Node "AI Agent"
1. Di workflow yang sudah dibuat, klik "+" untuk menambah node baru.
2. Cari dan pilih node "AI Agent".
3. Pada konfigurasi node, pilih model Gemini.
4. Masukkan API Key Gemini pada kolom yang tersedia.
5. Hubungkan node "Chat Trigger" ke node "AI Agent" agar pesan dari chat masuk ke AI.

#### 3. Proses Respons dari Gemini
1. Setelah node "AI Agent" menerima pesan, AI akan memproses dan memberikan balasan.
2. Output dari node ini biasanya berupa teks balasan dari Gemini.

#### 4. Kirim Balasan ke Chat
1. Hubungkan output dari node "AI Agent" ke node "Chat Message".
2. Node "Chat Message" akan mengirim balasan AI ke user di chat.

#### 5. Testing
1. Kirim pesan ke bot melalui chat.
2. Bot akan membalas menggunakan model AI Gemini.
Penjelasan:
- Dengan langkah ini, bot Anda sudah bisa membalas pesan dengan kecerdasan buatan dari Gemini sebelum diintegrasikan ke Telegram.

### 6. Membuat Chatbot Telegram di N8N

#### A. Persiapan Bot Telegram
1. Buka aplikasi Telegram di HP atau komputer.
2. Cari dan mulai chat dengan BotFather (resmi dari Telegram).
3. Buat bot baru dengan perintah `/newbot`, ikuti instruksi, dan simpan token API yang diberikan.
Penjelasan:
- BotFather adalah akun resmi Telegram untuk membuat bot. Token API adalah kunci rahasia untuk menghubungkan bot ke aplikasi lain.

#### B. Integrasi Telegram di N8N
1. Di N8N, buat workflow baru.
2. Tambahkan node “Telegram Trigger”:
   - Masukkan token API bot Telegram.
   - Pilih event yang diinginkan (misal: menerima pesan).
3. Tambahkan node “HTTP Request” untuk menghubungkan ke API Gemini:
   - Siapkan API Key Gemini (dapatkan dari Google AI Studio).
   - Konfigurasikan endpoint Gemini untuk menerima pesan dari Telegram dan mengirim respons.
4. Tambahkan node “Telegram” untuk mengirim balasan ke user:
   - Masukkan token API bot Telegram.
   - Konfigurasikan agar pesan dari Gemini dikirim ke user Telegram.
Penjelasan:
- Node Telegram Trigger akan menerima pesan dari user Telegram. Node HTTP Request/AI Agent akan memproses pesan dengan AI Gemini. Node Telegram akan mengirim balasan ke user.

#### C. Contoh Alur Workflow
1. Telegram Trigger menerima pesan dari user.
2. Pesan dikirim ke Gemini melalui HTTP Request.
3. Respons dari Gemini dikirim kembali ke user Telegram melalui node Telegram.
Penjelasan:
- Alur ini mirip dengan workflow chat sederhana, hanya saja trigger dan balasan menggunakan Telegram.

### 7. Testing
- Kirim pesan ke bot Telegram Anda.
- Bot akan membalas menggunakan model AI Gemini.
Penjelasan:
- Pastikan workflow sudah aktif dan semua node terhubung dengan benar. Jika ada error, cek konfigurasi dan API Key.

### 8. Tips Tambahan
- Simpan workflow secara berkala.
- Gunakan environment variable untuk menyimpan token API dengan aman.
- Dokumentasikan setiap node dan alur kerja.
Penjelasan:
- Jangan lupa backup workflow dan rahasiakan token API. Dokumentasi akan membantu jika workflow perlu diperbaiki atau dikembangkan.

---
Selamat mencoba! Jika ada pertanyaan, diskusikan bersama guru atau teman.

Jika butuh contoh workflow atau script, silakan minta detail lebih lanjut!
