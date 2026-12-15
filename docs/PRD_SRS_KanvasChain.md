# Product Requirements Document (PRD) & Software Requirements Specification (SRS) — KanvasChain

| Atribut Dokumen | Detail |
| :--- | :--- |
| **Nama Produk** | **KanvasChain** — Decentralized Artwork Copyright & Proof of Existence dApp |
| **Versi Dokumen** | `1.0` — MVP Specification |
| **Tanggal** | `2026-12-15` |
| **Status** | `Draft for Review` |
| **Target Jaringan** | Hardhat Localhost (`Chain ID: 31337`) & Ethereum Sepolia Testnet (`Chain ID: 11155111`) |
| **Tech Stack Utama** | Solidity `^0.8.20`, Hardhat, React.js (Vite), Tailwind CSS, Ethers.js v6, Web Crypto API, Pinata IPFS REST API |

---

## Ringkasan Eksekutif

**KanvasChain** adalah aplikasi terdesentralisasi (*decentralized application* / dApp) Web3 yang dirancang khusus untuk **registrasi hak cipta awal (*Copyright Registration*)** dan **pembuktian keberadaan (*Proof of Existence*)** bagi karya seni lukisan dan karya seni visual digital. Sistem ini menggabungkan arsitektur *hybrid*:

1. **Client-Side Cryptographic Hashing:** File gambar asli di-hash secara lokal di browser menggunakan `crypto.subtle.digest('SHA-256', arrayBuffer)` untuk menghasilkan sidik jari digital unik (`bytes32`) tanpa membocorkan atau mengunggah file saat proses verifikasi.
2. **Off-Chain Decentralized Storage (IPFS via Pinata):** File gambar diunggah ke jaringan IPFS melalui Pinata REST API (`https://api.pinata.cloud/pinning/pinFileToIPFS`) saat registrasi untuk memperoleh `IpfsHash` (CID) sebagai media pratinjau (*preview*) yang terdesentralisasi.
3. **On-Chain Immutable Registry (Ethereum Smart Contract):** Hash SHA-256, `ipfsCid`, metadata karya, alamat wallet pendaftar (`msg.sender`), dan stempel waktu blok (`block.timestamp`) dicatat secara permanen dan tahan manipulasi di dalam smart contract `KanvasChain.sol`.

Dokumen ini menyatukan **PRD** (fokus pada masalah, pengguna, nilai bisnis, dan ruang lingkup) serta **SRS** (mengacu pada standar IEEE 830 / ISO/IEC/IEEE 29148 untuk spesifikasi arsitektur, kebutuhan fungsional, kontrak pintar, antarmuka, kebutuhan non-fungsional, risiko, dan rencana pengujian).

---

# BAGIAN I — PRODUCT REQUIREMENTS DOCUMENT (PRD)

## 1.1 Latar Belakang & Pernyataan Masalah (Problem Statement)

Seniman lukis tradisional (yang mendigitalisasi karyanya) maupun seniman lukis digital menghadapi tiga tantangan utama terkait perlindungan karya:

1. **Risiko Plagiarisme & Klaim Kepemilikan Sepihak:** Karya seni yang dipublikasikan secara daring mudah diduplikasi dan diklaim ulang oleh pihak lain tanpa bukti kriptografis yang kuat mengenai siapa yang pertama kali memiliki file asli tersebut pada waktu tertentu.
2. **Proses Registrasi Konvensional yang Lambat dan Terpusat:** Lembaga hak cipta konvensional membutuhkan proses administratif yang memakan waktu, biaya berulang, dan bergantung pada otoritas terpusat (*single point of failure*).
3. **Keterbatasan Biaya Penyimpanan On-Chain:** Menyimpan file gambar beresolusi tinggi langsung di jaringan Ethereum sangat tidak ekonomis (*gas fee* sangat mahal). Oleh karena itu, diperlukan mekanisme yang menyimpan **bukti kriptografis (hash SHA-256)** secara *on-chain* dan **media gambar** secara *off-chain* terdesentralisasi (IPFS).

## 1.2 Visi Produk & Solusi yang Diusulkan

**Visi Produk:** Menyediakan platform galeri dan registri Web3 yang minimalis, cepat, dan transparan bagi seniman untuk mencatat bukti eksistensi karya lukis mereka di blockchain dalam hitungan detik, serta memungkinkan siapa pun memverifikasi keaslian file lukisan secara mandiri tanpa biaya gas.

**Solusi Teknis Inti:**
- **Proof of Existence yang Deterministik:** Setiap file karya menghasilkan hash SHA-256 sepanjang 32 byte (`bytes32`) secara lokal di browser. Smart contract menolak registrasi jika hash tersebut sudah terdaftar sebelumnya.
- **Alur Registrasi 2-Langkah:** Media diunggah ke Pinata IPFS untuk mendapatkan `ipfsCid`, lalu hash + `ipfsCid` + metadata dicatat ke `KanvasChain.sol`.
- **Verifikasi Tanpa Upload & Tanpa Gas:** Pada tab **Verify Authenticity**, pengguna cukup men-*drag-and-drop* file gambar untuk dihitung hash-nya di browser dan mencocokkannya dengan state smart contract secara *read-only* (`verifyArtwork`).

## 1.3 Target Pengguna & Persona

| Persona | Peran | Tujuan Utama | Kebutuhan Kunci |
| :--- | :--- | :--- | :--- |
| **Seniman / Pelukis** (*Artist / Creator*) | Pembuat & pendaftar karya | Membuktikan bahwa dirinya adalah pemilik/pendaftar pertama suatu karya pada waktu tertentu. | Antarmuka unggah yang mudah, transparansi hash SHA-256, status transaksi Web3 yang jelas. |
| **Kolektor / Galeri / Kurator** (*Collector / Verifier*) | Pembeli atau penilai keaslian | Memastikan file lukisan digital atau hasil scan resmi cocok dengan catatan asli di blockchain. | Verifikasi instan tanpa perlu menghubungkan wallet berbayar, tampilan `"Verified Original"` beserta metadata & `owner`. |
| **Publik / Auditor** (*Public Registry Viewer*) | Pengunjung & pemerhati seni | Menjelajahi katalog karya yang telah terdaftar secara terbuka dan transparan. | Galeri visual responsif (*card grid*) yang memuat pratinjau IPFS, detail karya, dan hash terpotong. |

## 1.4 User Stories & Kriteria Penerimaan Ringkas

| ID | Sebagai... | Saya ingin... | Agar... | Kriteria Penerimaan Ringkas |
| :--- | :--- | :--- | :--- | :--- |
| **US-01** | Seniman | Menghubungkan dan memutuskan wallet MetaMask saya | Saya dapat menandatangani transaksi registrasi menggunakan identitas blockchain saya. | Alamat wallet (terpotong) dan jaringan aktif tampil di header; tombol disconnect berfungsi bersih. |
| **US-02** | Seniman | Mengunggah gambar lukisan dan melihat pratinjau serta hash SHA-256 secara real-time | Saya yakin file yang benar telah dipilih sebelum dikirim ke IPFS dan blockchain. | Drag-and-drop menerima `.jpg`, `.png`, `.webp`; hash 64-karakter hex (`0x...`) muncul otomatis. |
| **US-03** | Seniman | Mendaftarkan karya dengan judul, nama seniman, medium, dan tahun pembuatan dalam alur 2-langkah | File tersimpan di Pinata IPFS dan bukti hak ciptanya tercatat permanen di Ethereum. | Step 1 mengembalikan `ipfsCid`; Step 2 mengeksekusi `registerArtwork` dan menampilkan konfirmasi sukses. |
| **US-04** | Seniman / Sistem | Sistem menolak pendaftaran jika file yang sama persis sudah pernah terdaftar | Tidak ada klaim hak cipta duplikat atas karya yang sama. | Smart contract melakukan *revert* untuk `_imageHash` yang sudah ada; UI menampilkan pesan duplikat yang jelas. |
| **US-05** | Kolektor / Kurator | Memverifikasi keaslian file gambar tanpa mengunggahnya ke IPFS dan tanpa membayar gas | Privasi file terjaga dan proses pengecekan berlangsung instan serta gratis. | Tab **Verify Authenticity** menghitung SHA-256 lokal, memanggil `verifyArtwork`, dan menampilkan `"Verified Original"` atau `"Not Registered"`. |
| **US-06** | Publik | Melihat seluruh daftar karya yang telah terdaftar dalam tampilan galeri | Saya dapat meninjau rekam jejak karya secara terbuka. | Tab **Public Registry** memanggil `getAllArtworks()` dan merender grid kartu berisi gambar IPFS, metadata, hash, dan timestamp. |

## 1.5 Ruang Lingkup Produk (Scope & Out-of-Scope)

### In-Scope (MVP v1.0)
- Struktur monorepo terpisah: `/contracts` (Hardhat + Solidity) dan `/frontend` (React + Vite + Tailwind CSS + Ethers.js v6).
- Konfigurasi jaringan Hardhat lokal (`localhost`) dan Ethereum Sepolia testnet.
- Smart contract `KanvasChain.sol` dengan struct `Artwork`, mapping `artworks`, array `artworkHashes`, event `ArtworkRegistered`, serta fungsi `registerArtwork`, `verifyArtwork`, dan `getAllArtworks`.
- Skrip deployment `contracts/scripts/deploy.js` yang otomatis mengekspor ABI dan alamat kontrak ke `/frontend/src/contracts/`.
- Integrasi Pinata IPFS client-side melalui `src/utils/pinata.js` dengan variabel lingkungan `VITE_PINATA_JWT` dan `VITE_PINATA_GATEWAY`.
- Tiga tab/halaman utama: **Register Artwork**, **Verify Authenticity**, dan **Public Registry**.
- Unit test Hardhat untuk registrasi, pencegahan duplikat, dan verifikasi.
- Dokumentasi konfigurasi dan panduan menjalankan proyek di `README.md`.

### Out-of-Scope (Future Roadmap)
- Minting NFT standar ERC-721 / ERC-1155, royalti, dan fitur jual-beli (*marketplace*).
- Transfer kepemilikan karya atau pembatalan/penghapusan (*revocation*) catatan registrasi.
- *Perceptual hashing* (pHash / dHash) untuk mendeteksi gambar yang telah di-crop, di-resize, atau dikompresi ulang.
- Backend server/proxy khusus untuk menyembunyikan JWT Pinata atau melakukan *indexing* off-chain (The Graph).
- Integrasi hukum/sertifikasi otomatis dengan lembaga HAKI resmi (mis. DJKI / WIPO).
- Pagination atau pencarian kompleks sisi server untuk puluhan ribu data.

## 1.6 Metrik Keberhasilan (Success Metrics / KPIs)

| Kategori | Metrik | Target Keberhasilan (MVP) |
| :--- | :--- | :--- |
| **Integritas Smart Contract** | Pencegahan duplikat `_imageHash` | `100%` percobaan registrasi ulang hash yang sama di-*revert* oleh `KanvasChain.sol`. |
| **Determinisme Kriptografi** | Konsistensi SHA-256 lintas browser | `100%` identik dengan tool SHA-256 standar (`sha256sum` / PowerShell `Get-FileHash`) untuk file biner yang sama. |
| **Efisiensi Verifikasi** | Biaya gas & unggahan jaringan saat verifikasi | `0` gas fee dan `0` permintaan upload ke Pinata pada alur **Verify Authenticity**. |
| **Kualitas Pengujian** | Kelulusan unit test Hardhat | `100%` test case kontrak (`registerArtwork`, duplicate revert, `verifyArtwork`, `getAllArtworks`) lulus. |
| **Kejelasan UX** | Kejelasan status alur 2-langkah | Pengguna selalu melihat indikator tahap aktif (Step 1 IPFS Upload → Step 2 Blockchain Tx) dan pesan error yang dapat ditindaklanjuti. |

---

# BAGIAN II — SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

## 2.1 Gambaran Umum Sistem & Arsitektur Teknis

**KanvasChain** mengadopsi arsitektur terdesentralisasi tanpa server backend (*serverless / client-to-protocol*). Frontend React berkomunikasi langsung dengan dua layanan eksternal:
1. **Pinata IPFS (REST API & Public Gateway)** untuk penyimpanan dan pengambilan file gambar.
2. **Ethereum Node / Provider (via MetaMask & Ethers.js v6)** untuk membaca state kontrak secara gratis dan menulis transaksi registrasi yang ditandatangani oleh pengguna.

### Diagram Arsitektur Sistem

```mermaid
flowchart LR
    U["Pengguna (Seniman / Verifier / Publik)"] --> UI["Frontend React + Vite + Tailwind CSS"]
    subgraph Browser["Client Browser (Secure Context)"]
        UI --> WC["Web Crypto API (SHA-256 Local Hashing)"]
        UI --> PN["Pinata Service (src/utils/pinata.js)"]
        UI --> ETH["Ethers.js v6 + MetaMask Provider"]
    end
    PN -- "POST pinFileToIPFS (Bearer JWT)" --> PAPI["Pinata IPFS Pinning API"]
    UI -- "GET Image Preview" --> PGW["Pinata IPFS Gateway"]
    ETH -- "JSON-RPC (Read / Signed Tx)" --> NET["Ethereum Network (Hardhat 31337 / Sepolia 11155111)"]
    NET --> SC["Smart Contract (KanvasChain.sol)"]
```

### Struktur Monorepo yang Direncanakan

```text
ProjectAkhir/
├── contracts/                      # Workspace Hardhat & Solidity
│   ├── contracts/
│   │   └── KanvasChain.sol         # Smart contract utama
│   ├── scripts/
│   │   └── deploy.js               # Deploy script + auto-export ABI & address
│   ├── test/
│   │   └── KanvasChain.test.js     # Unit tests (Hardhat/Chai)
│   ├── hardhat.config.js           # Konfigurasi jaringan localhost & Sepolia
│   ├── .env.example                # Template RPC URL & Private Key
│   └── package.json
├── frontend/                       # Workspace React + Vite + Tailwind
│   ├── src/
│   │   ├── contracts/              # Target auto-export ABI & address dari deploy.js
│   │   │   └── KanvasChain.json
│   │   ├── utils/
│   │   │   ├── pinata.js           # Integrasi Pinata REST API
│   │   │   └── hash.js             # Helper SHA-256 berbasis crypto.subtle
│   │   ├── components/             # Header/Wallet, RegisterArtwork, VerifyAuthenticity, PublicRegistry
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example                # Template VITE_PINATA_JWT & VITE_PINATA_GATEWAY
│   └── package.json
├── docs/
│   └── PRD_SRS_KanvasChain.md      # Dokumen PRD & SRS ini
└── README.md                       # Panduan setup & menjalankan proyek
```

### Tabel Tech Stack & Spesifikasi Lingkungan

| Komponen | Teknologi / Standar | Versi / Detail |
| :--- | :--- | :--- |
| **Bahasa Smart Contract** | Solidity | `^0.8.20` |
| **Framework & Testing Blockchain** | Hardhat (`@nomicfoundation/hardhat-toolbox`) | Node.js LTS (v18+ / v20+) |
| **Jaringan Target** | Hardhat Localhost & Ethereum Sepolia | Chain ID `31337` & `11155111` |
| **Frontend Framework** | React.js + Vite | React `^18.x` / `^19.x`, Vite `^5.x` / `^6.x` |
| **Styling** | Tailwind CSS | Aesthetic dark mode + aksen gold/amber |
| **Web3 Client Library** | Ethers.js | `v6` (`BrowserProvider`, `Contract`) |
| **Hashing Engine** | Browser Web Crypto API | `window.crypto.subtle.digest('SHA-256', arrayBuffer)` |
| **IPFS Storage API** | Pinata REST API | `POST https://api.pinata.cloud/pinning/pinFileToIPFS` |
| **IPFS Gateway Default** | Pinata Dedicated/Public Gateway | `https://gateway.pinata.cloud/ipfs/` |

---

## 2.2 Alur Kerja Sistem (Sequence Diagrams)

### Alur 1: Register Artwork (2-Step Flow dengan Pre-Check Duplikat)

Untuk mencegah unggahan file yang sia-sia ke Pinata apabila karya sudah terdaftar di blockchain, frontend disarankan melakukan *read-only pre-check* (`verifyArtwork`) sebelum memulai Step 1.

```mermaid
sequenceDiagram
    actor Artist as "Seniman"
    participant UI as "Frontend (Register Artwork)"
    participant Crypto as "Web Crypto API"
    participant Pinata as "Pinata API (pinFileToIPFS)"
    participant MM as "MetaMask & Ethers.js v6"
    participant SC as "KanvasChain.sol"

    Artist->>UI: "Drag-and-drop file gambar (.jpg/.png/.webp)"
    UI->>Crypto: "crypto.subtle.digest('SHA-256', arrayBuffer)"
    Crypto-->>UI: "bytes32 imageHash (0x...)"
    UI-->>Artist: "Tampilkan preview gambar & SHA-256 real-time"

    Artist->>UI: "Isi Title, Artist Name, Medium, Year & klik Register"
    UI->>SC: "Pre-check read-only: verifyArtwork(imageHash)"
    alt "exists == true (Duplikat)"
        SC-->>UI: "(true, Artwork)"
        UI-->>Artist: "Tolak proses & tampilkan peringatan duplikat"
    else "exists == false (Belum terdaftar)"
        SC-->>UI: "(false, empty)"
        Note over UI,Pinata: "Step 1: Upload ke IPFS"
        UI->>Pinata: "POST pinFileToIPFS (FormData + Bearer VITE_PINATA_JWT)"
        Pinata-->>UI: "200 OK { IpfsHash: cid }"
        Note over UI,SC: "Step 2: Catat On-Chain"
        UI->>MM: "Minta tanda tangan transaksi registerArtwork(...)"
        MM->>Artist: "Popup konfirmasi MetaMask"
        Artist-->>MM: "Approve transaksi"
        MM->>SC: "Eksekusi registerArtwork(imageHash, cid, title, artist, medium, year)"
        SC-->>MM: "Tx Receipt + Event ArtworkRegistered"
        MM-->>UI: "Transaksi terkonfirmasi"
        UI-->>Artist: "Tampilkan konfirmasi sukses, txHash, & ipfsCid"
    end
```

### Alur 2: Verify Authenticity (Zero-Upload, Zero-Gas)

```mermaid
sequenceDiagram
    actor Verifier as "Kolektor / Verifier"
    participant UI as "Frontend (Verify Authenticity)"
    participant Crypto as "Web Crypto API"
    participant SC as "KanvasChain.sol (Read-Only)"
    participant GW as "IPFS Gateway"

    Verifier->>UI: "Drag-and-drop file gambar untuk dicek"
    UI->>Crypto: "crypto.subtle.digest('SHA-256', arrayBuffer)"
    Crypto-->>UI: "bytes32 imageHash"
    UI->>SC: "Panggil verifyArtwork(imageHash) [tanpa gas, tanpa IPFS upload]"
    alt "exists == true"
        SC-->>UI: "(true, Artwork)"
        UI->>GW: "Fetch gambar dari VITE_PINATA_GATEWAY + artwork.ipfsCid"
        GW-->>UI: "Stream gambar asli"
        UI-->>Verifier: "Tampilkan badge 'Verified Original', gambar IPFS, metadata, owner, timestamp"
    else "exists == false"
        SC-->>UI: "(false, empty)"
        UI-->>Verifier: "Tampilkan status 'Not Registered'"
    end
```

### Alur 3: Public Registry

```mermaid
sequenceDiagram
    actor Visitor as "Pengunjung / Publik"
    participant UI as "Frontend (Public Registry)"
    participant SC as "KanvasChain.sol (Read-Only)"
    participant GW as "IPFS Gateway"

    Visitor->>UI: "Buka tab Public Registry"
    UI->>SC: "Panggil getAllArtworks()"
    SC-->>UI: "Artwork[] array"
    UI->>GW: "Muat thumbnail dari VITE_PINATA_GATEWAY + artwork.ipfsCid"
    GW-->>UI: "Render gambar pada art-gallery card grid"
    UI-->>Visitor: "Tampilkan judul, seniman, medium, tahun, truncated hash, & timestamp"
```

---

## 2.3 Spesifikasi Kebutuhan Fungsional (Functional Requirements)

### `FR-01` — Manajemen Koneksi Wallet & Jaringan
- **Deskripsi:** Sistem harus memungkinkan pengguna menghubungkan dan memutuskan wallet MetaMask menggunakan Ethers.js v6 (`BrowserProvider`).
- **Detail Fungsional:**
  - `FR-01.1`: Menampilkan tombol `"Connect Wallet"` saat belum terhubung.
  - `FR-01.2`: Jika ekstensi MetaMask (`window.ethereum`) tidak terdeteksi, sistem menampilkan pesan informatif yang mengarahkan pengguna untuk memasang MetaMask.
  - `FR-01.3`: Setelah terhubung, header menampilkan alamat wallet yang dipersingkat (mis. `0x1234...abcd`) dan nama/Chain ID jaringan aktif (mis. `Hardhat Local (31337)` atau `Sepolia (11155111)`).
  - `FR-01.4`: Menyediakan tombol `"Disconnect"` untuk membersihkan state koneksi wallet di sisi frontend.
  - `FR-01.5`: Mendengarkan event `accountsChanged` dan `chainChanged` dari `window.ethereum` untuk memperbarui UI secara otomatis.
  - `FR-01.6`: Menampilkan peringatan yang jelas apabila pengguna berada di jaringan yang tidak didukung (selain Hardhat Local `31337` atau Sepolia `11155111`, atau jaringan tempat kontrak belum di-deploy).

### `FR-02` — Client-Side SHA-256 Hashing
- **Deskripsi:** Sistem harus menghitung hash SHA-256 dari file gambar secara lokal di browser sebelum melakukan operasi apa pun.
- **Detail Fungsional:**
  - `FR-02.1`: Mendukung format file gambar `.jpg`/`.jpeg`, `.png`, dan `.webp`. File di luar format tersebut harus ditolak dengan pesan validasi.
  - `FR-02.2`: Membaca file sebagai `ArrayBuffer` dan menghitung digest menggunakan `window.crypto.subtle.digest('SHA-256', arrayBuffer)`.
  - `FR-02.3`: Mengonversi hasil digest 32-byte menjadi string heksadesimal berawalan `0x` sepanjang 66 karakter (sesuai tipe `bytes32` Solidity).
  - `FR-02.4`: Menampilkan pratinjau gambar secara instan di UI menggunakan `URL.createObjectURL(file)` dan membersihkan memory (`URL.revokeObjectURL`) saat file diganti atau komponen di-*unmount*.
  - `FR-02.5`: Menetapkan batas ukuran file sisi klien yang wajar (disarankan maksimal `10 MB`) untuk menjaga performa browser dan batas unggahan gateway/IPFS.

### `FR-03` — Integrasi Pinata IPFS (`src/utils/pinata.js`)
- **Deskripsi:** Sistem harus menyediakan modul utilitas terisolasi untuk mengunggah gambar ke Pinata IPFS.
- **Detail Fungsional:**
  - `FR-03.1`: Menggunakan variabel lingkungan `VITE_PINATA_JWT` untuk autentikasi `Authorization: Bearer <token>` dan `VITE_PINATA_GATEWAY` (default: `https://gateway.pinata.cloud/ipfs/`).
  - `FR-03.2`: Menyediakan file `frontend/.env.example` sebagai template konfigurasi tanpa nilai rahasia.
  - `FR-03.3`: Mengirimkan `FormData` berisi file gambar ke endpoint `https://api.pinata.cloud/pinning/pinFileToIPFS` dan mengembalikan properti `IpfsHash` (CID).
  - `FR-03.4`: Menangani kegagalan API secara eksplisit (JWT kosong/tidak valid `401`/`403`, rate limit `429`, atau kegagalan jaringan) dan meneruskan pesan error yang jelas ke UI.

### `FR-04` — Halaman / Tab **Register Artwork**
- **Deskripsi:** Halaman bagi seniman untuk mendaftarkan lukisan ke IPFS dan blockchain.
- **Detail Fungsional:**
  - `FR-04.1`: Area drag-and-drop gambar dengan pratinjau instan dan tampilan hash SHA-256 secara real-time.
  - `FR-04.2`: Form input metadata:
    - `Title` (string, wajib diisi)
    - `Artist Name` (string, wajib diisi)
    - `Medium` (string, mis. `"Oil on Canvas"`, `"Acrylic"`, `"Digital Painting"`, wajib diisi)
    - `Year Created` (angka bulat positif, mis. `2026`, wajib diisi)
  - `FR-04.3`: Tombol submit tidak aktif (*disabled*) apabila wallet belum terhubung, file belum dipilih, atau ada field wajib yang kosong/tidak valid.
  - `FR-04.4`: Menjalankan alur 2-langkah dengan indikator progres visual:
    - **Step 1:** Mengunggah file ke Pinata IPFS via `src/utils/pinata.js` untuk memperoleh `ipfsCid`.
    - **Step 2:** Memanggil `registerArtwork(_imageHash, _ipfsCid, _title, _artistName, _medium, _yearCreated)` pada kontrak `KanvasChain.sol`.
  - `FR-04.5`: Menangani penolakan transaksi oleh pengguna di MetaMask (`ACTION_REJECTED`) serta *revert* duplikat dari smart contract tanpa membuat aplikasi crash.

### `FR-05` — Halaman / Tab **Verify Authenticity**
- **Deskripsi:** Halaman untuk memeriksa apakah suatu file lukisan sudah terdaftar dan asli.
- **Detail Fungsional:**
  - `FR-05.1`: Area drag-and-drop gambar yang menghitung hash SHA-256 secara lokal **tanpa** melakukan upload ke Pinata IPFS.
  - `FR-05.2`: Memanggil fungsi *read-only* `verifyArtwork(_imageHash)` pada smart contract. (Dapat menggunakan provider JSON-RPC publik/MetaMask tanpa memerlukan tanda tangan transaksi).
  - `FR-05.3`: Jika `exists == true`, tampilkan:
    - Badge status **`"Verified Original"`** yang menonjol
    - Gambar lukisan yang dimuat dari `${VITE_PINATA_GATEWAY}${artwork.ipfsCid}`
    - Metadata lengkap (`Title`, `Artist Name`, `Medium`, `Year Created`)
    - Alamat wallet pemilik/pendaftar (`owner`)
    - Stempel waktu registrasi (`timestamp`) yang diformat ke tanggal/waktu terbaca manusia
  - `FR-05.4`: Jika `exists == false`, tampilkan status **`"Not Registered"`** secara jelas.

### `FR-06` — Halaman / Tab **Public Registry**
- **Deskripsi:** Halaman galeri publik yang menampilkan seluruh lukisan terdaftar.
- **Detail Fungsional:**
  - `FR-06.1`: Memanggil `getAllArtworks()` saat halaman dimuat (dan menyediakan tombol refresh manual atau sinkronisasi setelah registrasi baru).
  - `FR-06.2`: Menampilkan hasil dalam tata letak *responsive art-gallery card grid* (1 kolom di mobile, 2 kolom di tablet, 3–4 kolom di desktop).
  - `FR-06.3`: Setiap kartu menampilkan:
    - Thumbnail gambar dari `${VITE_PINATA_GATEWAY}${artwork.ipfsCid}` (dilengkapi *loading skeleton* dan *fallback placeholder* jika gambar gagal dimuat)
    - `Title`, `Artist Name`, `Medium`, `Year Created`
    - SHA-256 hash terpotong (mis. `0x9f8a...31c4`) dengan tombol salin (*copy to clipboard*)
    - Tanggal/waktu registrasi (`timestamp`)
  - `FR-06.4`: Menampilkan *empty state* yang informatif apabila belum ada karya yang terdaftar di smart contract.

### `FR-07` — Deployment & Ekspor Artefak Kontrak
- **Deskripsi:** Skrip deployment Hardhat harus menjamin frontend selalu menggunakan ABI dan alamat kontrak terbaru.
- **Detail Fungsional:**
  - `FR-07.1`: `contracts/scripts/deploy.js` men-deploy `KanvasChain` ke jaringan target (`localhost` atau `sepolia`).
  - `FR-07.2`: Setelah deploy berhasil, skrip secara otomatis membuat direktori `/frontend/src/contracts/` (jika belum ada) dan menulis file JSON (mis. `KanvasChain.json`) berisi `address`, `network`/`chainId`, dan `abi`.

---

## 2.4 Spesifikasi Smart Contract (`KanvasChain.sol`)

- **Lisensi & Compiler:** `// SPDX-License-Identifier: MIT` dan `pragma solidity ^0.8.20;`

### Struktur Data (`struct Artwork`)

| Field | Tipe Solidity | Deskripsi |
| :--- | :--- | :--- |
| `imageHash` | `bytes32` | Hash SHA-256 dari file lukisan asli. |
| `ipfsCid` | `string` | Content Identifier (CID) dari Pinata IPFS untuk pratinjau karya. |
| `title` | `string` | Judul karya seni. |
| `artistName` | `string` | Nama seniman/pelukis. |
| `medium` | `string` | Media karya (mis. `"Oil on Canvas"`, `"Acrylic"`, `"Digital Painting"`). |
| `yearCreated` | `uint256` | Tahun pembuatan karya. |
| `owner` | `address` | Alamat wallet pendaftar (`msg.sender`). |
| `timestamp` | `uint256` | Waktu blok saat registrasi dicatat (`block.timestamp`). |

### State Variables & Events

- `mapping(bytes32 => Artwork) public artworks;` — Menyimpan record `Artwork` berdasarkan kunci `imageHash`.
- `bytes32[] public artworkHashes;` — Menyimpan daftar berurutan seluruh `imageHash` yang terdaftar untuk iterasi `getAllArtworks()`.
- `event ArtworkRegistered(bytes32 indexed imageHash, string ipfsCid, string title, string artistName, address indexed owner, uint256 timestamp);`

### Spesifikasi Fungsi

| Nama Fungsi | Parameter | Visibility & Mutability | Return Type | Kondisi Revert / Validasi |
| :--- | :--- | :--- | :--- | :--- |
| `registerArtwork` | `bytes32 _imageHash, string memory _ipfsCid, string memory _title, string memory _artistName, string memory _medium, uint256 _yearCreated` | `external` (state-changing) | `-` | 1. Revert jika `_imageHash == bytes32(0)`<br>2. Revert jika `artworks[_imageHash].timestamp != 0` (duplikat hash)<br>3. Revert jika `_ipfsCid`, `_title`, `_artistName`, atau `_medium` kosong (`bytes(...).length == 0`)<br>4. Revert jika `_yearCreated == 0` |
| `verifyArtwork` | `bytes32 _imageHash` | `external view` | `(bool exists, Artwork memory artwork)` | Mengembalikan `(false, empty Artwork)` jika `artworks[_imageHash].timestamp == 0`; mengembalikan `(true, artworks[_imageHash])` jika ditemukan. |
| `getAllArtworks` | `-` | `external view` | `Artwork[] memory` | Mengiterasi `artworkHashes` dan mengembalikan seluruh struct `Artwork` yang tersimpan. |

---

## 2.5 Spesifikasi Antarmuka Pengguna & Pengalaman Pengguna (UI/UX)

### Arahan Estetika
**Minimalist, Modern Art-Gallery Aesthetic:** Antarmuka mengusung mode gelap (*clean dark mode*) yang elegan layaknya galeri seni kontemporer, memfokuskan perhatian pada warna asli lukisan dengan aksen emas/amber (*gold/amber*) yang subtil untuk elemen interaktif utama dan badge keaslian.

### Design Tokens (Palet & Tipografi)

| Kategori | Token / Peran | Nilai / Spesifikasi |
| :--- | :--- | :--- |
| **Background Utama** | Canvas Dark | `#0B0B0F` |
| **Surface / Card** | Gallery Charcoal | `#14141B` |
| **Border / Divider** | Subtle Slate | `#262633` |
| **Aksen Utama** | Museum Gold / Amber | `#D4AF37` / `#F59E0B` (hover: `#FBBF24`) |
| **Teks Utama** | Warm Ivory | `#F5F5F4` |
| **Teks Sekunder** | Muted Stone | `#9CA3AF` |
| **Semantic: Verified** | Emerald | `#10B981` (background tint transparan) |
| **Semantic: Not Registered / Error** | Crimson | `#EF4444` (background tint transparan) |
| **Tipografi Judul** | Editorial Serif | `Playfair Display` / `Cormorant Garamond` (fallback `serif`) |
| **Tipografi UI & Form** | Clean Sans-Serif | `Inter` / `Plus Jakarta Sans` (fallback `sans-serif`) |
| **Tipografi Hash & Address** | Monospace | `JetBrains Mono` / `ui-monospace` |

### Struktur Navigasi & Responsivitas
- **Header:** Logo/brand **KanvasChain**, navigasi 3 tab (**Register Artwork**, **Verify Authenticity**, **Public Registry**), serta status/tombol **Connect Wallet** di sisi kanan.
- **Responsivitas:** Layout adaptif untuk layar mobile (`< 640px`), tablet (`640px–1024px`), dan desktop (`> 1024px`). Di layar mobile, navigasi tab tetap mudah diakses tanpa horizontal overflow.

---

## 2.6 Kebutuhan Non-Fungsional (Non-Functional Requirements)

| ID | Kategori | Spesifikasi Kebutuhan |
| :--- | :--- | :--- |
| **NFR-01** | **Keamanan & Integritas Kriptografis** | - Smart contract menjadi *single source of truth* untuk kepemilikan dan pencegahan duplikat.<br>- Hash SHA-256 menjamin *collision resistance* untuk deteksi perubahan file hingga level 1 bit.<br>- File `.env` pada `/contracts` dan `/frontend` wajib masuk `.gitignore`.<br>- **Security Advisory (Pinata JWT):** Karena `VITE_PINATA_JWT` disematkan pada bundle frontend client-side, nilai JWT di sisi klien dapat diinspeksi melalui DevTools. Untuk tahap MVP/akademik, gunakan **Scoped API Key** Pinata yang hanya memiliki izin `pinFileToIPFS` dan batasi kuota/penggunaannya. Untuk lingkungan produksi komersial, disarankan memindahkan proses pinning ke backend proxy atau *signed upload endpoint*. |
| **NFR-02** | **Kinerja & Efisiensi Gas** | - Komputasi SHA-256 lokal di browser harus selesai dalam `< 500 ms` untuk file gambar berukuran `<= 10 MB`.<br>- `verifyArtwork` dan `getAllArtworks` bersifat `view` (0 gas saat dipanggil dari client).<br>- Catatan skalabilitas: `getAllArtworks()` efisien untuk skala MVP/demo (puluhan hingga ratusan karya); untuk skala produksi ribuan karya diperlukan pagination atau off-chain indexer. |
| **NFR-03** | **Reliabilitas & Ketersediaan** | - Gambar dipin secara persisten melalui Pinata IPFS sehingga tidak hilang oleh *garbage collection* node IPFS.<br>- UI harus menyediakan fallback visual jika gateway IPFS lambat atau timeout saat memuat thumbnail. |
| **NFR-04** | **Usabilitas & Aksesibilitas** | - Rasio kontras teks terhadap latar gelap memenuhi standar keterbacaan WCAG AA.<br>- Setiap aksi Web3 menampilkan status progres yang jelas (*Uploading to IPFS*, *Waiting for MetaMask Signature*, *Confirming on Blockchain*, *Confirmed* / *Failed*). |
| **NFR-05** | **Kompatibilitas & Maintainabilitas** | - Mendukung browser modern (Chrome, Edge, Firefox, Brave) dengan ekstensi MetaMask.<br>- **Catatan Secure Context:** `window.crypto.subtle` hanya tersedia di *Secure Context* (`https://` atau `http://localhost` / `http://127.0.0.1`).<br>- Pemisahan bersih antara `/contracts` dan `/frontend` memudahkan pengujian dan deployment independen. |

---

## 2.7 Batasan Sistem, Asumsi, & Risiko

### Asumsi & Batasan
1. Pengguna memiliki ekstensi MetaMask dan saldo ETH (ETH lokal dari node Hardhat atau Sepolia testnet ETH) untuk menjalankan transaksi `registerArtwork`.
2. Pengguna telah memiliki akun Pinata dan mengisi `VITE_PINATA_JWT` pada `frontend/.env`.
3. Pengujian lokal dijalankan melalui `http://localhost` agar Web Crypto API (`crypto.subtle`) aktif.

### Matriks Risiko & Mitigasi

| Risiko | Dampak | Probabilitas | Strategi Mitigasi |
| :--- | :--- | :--- | :--- |
| **Sensitivitas Exact-Byte SHA-256** (kompresi, resize, atau strip EXIF mengubah hash) | File yang sama secara visual namun terkompresi ulang akan terbaca `"Not Registered"`. | Tinggi | Edukasi eksplisit di UI bahwa verifikasi hanya berlaku untuk **file asli (*exact original file*)** yang belum dimodifikasi/dikompresi oleh aplikasi pihak ketiga (seperti WhatsApp/Instagram). |
| **Orphaned File di IPFS** (Step 1 upload Pinata sukses, lalu user menolak transaksi MetaMask di Step 2) | File tersimpan di Pinata tanpa catatan di blockchain. | Sedang | Lakukan *pre-check* `verifyArtwork` sebelum Step 1 untuk kasus duplikat, dan tampilkan peringatan agar user tidak menutup tab sebelum Step 2 selesai. |
| **Eksposur `VITE_PINATA_JWT` di Client Bundle** | Token berpotensi disalahgunakan jika aplikasi dipublikasikan ke internet terbuka. | Sedang | Gunakan *Scoped JWT* khusus `pinFileToIPFS` dengan batas kuota untuk demo/kuliah; rencanakan backend proxy untuk versi produksi. |
| **Pertumbuhan Payload `getAllArtworks()`** | Waktu muat Public Registry melambat jika jumlah karya sangat besar. | Rendah (di MVP) | Gunakan lazy loading pada gambar kartu; pada fase lanjutan tambahkan pagination (`offset`, `limit`) di kontrak atau gunakan The Graph. |

---

## 2.8 Rencana Pengujian & Verifikasi (Test Plan & Acceptance Matrix)

### Pengujian Smart Contract (`contracts/test/KanvasChain.test.js`)

| ID Test Case | Skenario Pengujian | Input / Aksi | Ekspektasi Hasil |
| :--- | :--- | :--- | :--- |
| **TC-SC-01** | Deployment awal kontrak | Deploy `KanvasChain.sol` | Kontrak ter-deploy sukses; `getAllArtworks()` mengembalikan array kosong (`length == 0`). |
| **TC-SC-02** | Registrasi karya valid | Panggil `registerArtwork` dengan `imageHash`, `ipfsCid`, metadata valid, dan `yearCreated > 0` | Transaksi berhasil; event `ArtworkRegistered` ter-emit dengan parameter sesuai; `owner == msg.sender` dan `timestamp > 0`. |
| **TC-SC-03** | Pencegahan duplikat hash | Panggil `registerArtwork` lagi menggunakan `imageHash` yang sudah terdaftar (baik oleh akun sama atau berbeda) | Transaksi di-*revert* dengan pesan error duplikat yang jelas. |
| **TC-SC-04** | Validasi input tidak valid | Panggil `registerArtwork` dengan `bytes32(0)`, string metadata/CID kosong, atau `yearCreated == 0` | Transaksi di-*revert* sesuai kondisi validasi masing-masing. |
| **TC-SC-05** | Verifikasi karya terdaftar vs tidak terdaftar | Panggil `verifyArtwork(registeredHash)` dan `verifyArtwork(unknownHash)` | Hash terdaftar mengembalikan `(true, Artwork)` lengkap; hash tak terdaftar mengembalikan `(false, empty)`. |
| **TC-SC-06** | Pengambilan seluruh daftar karya | Daftarkan 2+ karya berbeda lalu panggil `getAllArtworks()` | Mengembalikan array berisi seluruh `Artwork` sesuai urutan registrasi. |

### Pengujian Frontend & Integrasi End-to-End

| ID Test Case | Skenario Pengujian | Langkah Pengujian | Ekspektasi Hasil |
| :--- | :--- | :--- | :--- |
| **TC-FE-01** | Koneksi & putus wallet MetaMask | Klik `Connect Wallet`, setujui di MetaMask, ubah akun/jaringan, lalu klik `Disconnect` | Alamat terpotong & jaringan aktif tampil akurat; perubahan akun/jaringan terdeteksi; disconnect membersihkan state UI. |
| **TC-FE-02** | Determinisme SHA-256 lokal | Upload file `.png` di UI, bandingkan output hash dengan `Get-FileHash -Algorithm SHA256` (PowerShell) / `sha256sum` | Nilai hex SHA-256 di UI `100%` identik dengan hasil hash sistem operasi. |
| **TC-FE-03** | Alur 2-langkah Register Artwork | Isi seluruh form, upload file valid, klik Register, setujui MetaMask | Step 1 mengembalikan `IpfsHash` dari Pinata; Step 2 mengeksekusi transaksi on-chain; karya muncul di **Public Registry**. |
| **TC-FE-04** | Blokir registrasi duplikat di UI | Unggah file yang sama persis dan coba daftarkan ulang | Sistem mendeteksi duplikat (via pre-check / revert) dan menampilkan pesan error tanpa menimpa data lama. |
| **TC-FE-05** | Verify Authenticity (Asli vs Diubah) | Cek file asli di tab **Verify Authenticity**, lalu cek file yang diubah 1 piksel / belum terdaftar | File asli menampilkan `"Verified Original"` + gambar IPFS + metadata + `owner` + `timestamp`; file lain menampilkan `"Not Registered"` tanpa ada request ke `pinFileToIPFS`. |
| **TC-FE-06** | Penanganan error operasional | Tolak tanda tangan di MetaMask / gunakan JWT Pinata invalid / pindah ke jaringan salah | Aplikasi menampilkan notifikasi error yang informatif dan dapat pulih (*recoverable*) tanpa layar putih (*crash*). |

---

## 2.9 Roadmap Implementasi (Tahap Berikutnya Saat Mulai Coding)

Apabila dokumen PRD & SRS ini telah disetujui, implementasi akan dieksekusi dalam 4 fase berurutan:

1. **Fase 1 — Inisialisasi `/contracts` & Smart Contract:** Setup proyek Hardhat, implementasi `KanvasChain.sol`, penulisan unit test `KanvasChain.test.js`, dan verifikasi seluruh test lulus.
2. **Fase 2 — Deployment Script & Konfigurasi Jaringan:** Implementasi `scripts/deploy.js` (termasuk auto-export ABI & address ke `/frontend/src/contracts/`) serta konfigurasi `hardhat.config.js` untuk `localhost` dan `sepolia`.
3. **Fase 3 — Inisialisasi `/frontend` & Integrasi Inti:** Setup Vite + React + Tailwind CSS (dark mode gallery aesthetic), Ethers.js v6 wallet context, `crypto.subtle` hashing helper, `src/utils/pinata.js`, `.env.example`, dan 3 halaman utama (**Register Artwork**, **Verify Authenticity**, **Public Registry**).
4. **Fase 4 — Pengujian E2E Lokal & Dokumentasi `README.md`:** Menjalankan Hardhat node lokal, deploy kontrak, uji alur penuh dengan MetaMask & Pinata, serta menyusun panduan lengkap di `README.md`.
