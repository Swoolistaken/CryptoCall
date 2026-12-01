# CryptoCall – Video Call Aman

Tugas Akhir Kriptografi. Aplikasi bertema **video call WhatsApp** yang memenuhi 7 kriteria dosen. Seluruh program ada dalam satu file: `CryptoCall.html` (HTML + CSS + JavaScript, tanpa library eksternal dan tanpa server).

## Cara menjalankan

1. Ekstrak zip ini.
2. Buka `CryptoCall.html` di Chrome atau Edge.
3. Untuk biometric asli (WebAuthn), jalankan lewat localhost:
   ```
   python -m http.server 8000
   ```
   lalu buka `http://localhost:8000/CryptoCall.html`. Jika dibuka langsung dari file, biometric memakai mode simulasi.

## Cara pakai

1. **Daftar**: isi username dan password (min. 6 karakter), klik *Daftar dan unduh dongle*. File `cryptocall-dongle.key` terunduh. Simpan file ini.
2. **Masuk**: isi username dan password, pilih file dongle, klik *Verifikasi biometric*, lalu *Masuk*.
3. Gunakan 6 tab: **Chat, File, Gambar, Panggilan, Blockchain, Basisdata**.

## Pemetaan kriteria tugas akhir

| No | Kriteria | Implementasi | Fungsi |
|----|----------|--------------|--------|
| 1 | Login biometric dan hanya hidup dengan dongle | WebAuthn (sidik jari/Windows Hello) dan file dongle berisi rahasia 256-bit. Tanpa dongle yang cocok, aplikasi tidak terbuka. | `reg`, `bio`, `login` |
| 2 | Login memakai algoritma kriptografi | PBKDF2-SHA256 (salt 128-bit, 100.000 iterasi) untuk password. SHA-256 untuk verifikasi dongle. | `hashPw`, `sha` |
| 3 | Pesan teks dengan super enkripsi | Vigenère (klasik), lalu AES-256-GCM (modern). | `vig`, `aesEnc`, `sendMsg` |
| 4 | Pesan file dengan kripto berbeda dari teks | ChaCha20 (RFC 8439), ditulis manual. Nama file ikut terenkripsi. | `cc20`, `encFile`, `decFile` |
| 5 | Data penting terenkripsi di basisdata | Riwayat chat disimpan terenkripsi AES-GCM di localStorage. Password disimpan sebagai hash. | `showDb` |
| 6 | Pesan gambar memakai steganografi | LSB pada kanal R, G, B. Pesan dienkripsi AES sebelum disisipkan. | `embedImg`, `extractImg` |
| 7 | Aset penting diamankan dengan blockchain | Log panggilan disimpan sebagai blok SHA-256 dengan proof of work (hash diawali `00`). | `addBlock`, `mine`, `validate` |

Fitur panggilan video memakai WebRTC. Media dienkripsi DTLS-SRTP, dan mulai/akhir panggilan dicatat ke blockchain.

## Isi program

### Fungsi bantu
- `hex`, `unhex`, `b64`, `unb64`: konversi byte dan teks.
- `cat`: menggabungkan array byte.
- `rnd(n)`: n byte acak aman (`crypto.getRandomValues`).
- `sha`: SHA-256.
- `store`: localStorage dengan cadangan di memori.
- `S`: kunci sesi, yaitu rahasia dari dongle. Semua kunci fitur diturunkan darinya.

### Primitif kriptografi
- **PBKDF2**: mengubah password atau rahasia menjadi hash/kunci dengan banyak iterasi agar sulit ditebak.
- **AES-256-GCM**: enkripsi modern dengan autentikasi. Setiap pesan memakai salt dan IV acak. Format: `[salt 16][iv 12][ciphertext]`.
- **Vigenère**: cipher substitusi polialfabetik klasik. Huruf digeser sesuai kata kunci, karakter lain dibiarkan.
- **ChaCha20**: stream cipher. State 16 kata 32-bit diaduk 20 putaran (10 kali double-round dengan quarter-round), lalu keystream di-XOR dengan data.

### Alur kunci
```
Dongle (rahasia S) -> login lolos -> S dipakai untuk:
  chat      : Vigenere -> AES(S)
  database  : AES(S + "db")
  file      : ChaCha20(SHA-256(S + "file"))
  gambar    : AES(S + "stego") -> LSB
  log call  : hash chain
```
Setiap fitur memakai kunci berbeda (S ditambah label), sehingga bocornya satu kunci tidak membuka yang lain.

### Alur tiap modul
- **Chat**: teks -> Vigenère -> AES-GCM -> Base64, lalu didekripsi balik untuk menampilkan buktinya.
- **File**: payload `[panjang nama][nama][isi]` dienkripsi ChaCha20 dengan nonce acak 12 byte. Keluaran: `[nonce][ciphertext]` (.enc).
- **Steganografi**: pesan -> AES -> header panjang 32-bit + data -> tiap bit ditaruh di bit paling kanan (LSB) piksel R, G, B. Kanal alpha dilewati. Gambar harus disimpan sebagai PNG (lossless).
- **Blockchain**: blok berisi `i, waktu, data, prev, nonce, hash`. `validate` menghitung ulang semua hash dan memeriksa tautan `prev`. Tombol *Simulasi manipulasi* mengubah data blok 1 sehingga rantai terdeteksi rusak.
- **Video call**: dua `RTCPeerConnection` (loopback) dalam satu halaman bertukar offer/answer. Jika kamera tidak tersedia, dipakai video jam simulasi.

## Skenario demo yang disarankan

1. Daftar, masuk dengan dongle yang benar, lalu coba masuk tanpa dongle untuk menunjukkan aplikasi terkunci.
2. Chat: kirim pesan dan tunjukkan hasil Vigenère dan AES.
3. Basisdata: tunjukkan data mentah (terenkripsi) lalu hasil dekripsi.
4. File: enkripsi sebuah file, bandingkan isinya dengan aslinya, lalu dekripsi dan cocokkan SHA-256.
5. Gambar: sisipkan pesan, unduh PNG, ekstrak kembali.
6. Panggilan: mulai dan akhiri, lalu buka tab Blockchain.
7. Blockchain: validasi, tekan *Simulasi manipulasi*, validasi lagi untuk melihat blok yang rusak.

## Keterbatasan

- Kunci sesi hanya dipakai satu pengguna di satu browser. Belum ada pertukaran kunci antar dua pengguna (ECDH atau RSA).
- Blockchain berjalan lokal tanpa jaringan peer, jadi lebih tepat disebut hash chain sederhana.
- Video call berupa loopback dalam satu halaman, bukan panggilan antar dua perangkat.
- Vigenère hanya mengubah huruf A-Z. Tahap AES tetap menutup seluruh karakter.
- Dongle berupa file kunci. Untuk USB sungguhan, simpan file tersebut di flashdisk.
- Penyimpanan memakai localStorage, bukan database server.
