# ADR-001 — Stack UI/UX & Frontend untuk Bakpao Kenia

Status: **Accepted**
Tanggal: 2026-07-27
Konteks input: `Extract_Data_July_27_2026.json` (hasil scraping/research IG `bakpao.kenia` + kompetitor GoFood)

---

## Keputusan singkat

**UI UX Pro Max jadi authority default. Taste Skill di-load hanya untuk permukaan marketing. Design DNA dipakai sekali di awal untuk mengekstrak style dari feed IG. GSAP, Three.js, Genjutsu tidak dipasang.**

```
Global default   : UI UX Pro Max
Landing/marketing: Taste Skill  (menggantikan UI UX Pro Max, tidak menumpuk)
Bootstrap sekali : Design DNA   -> design/tokens.json, lalu dilepas
Motion           : token durasi/easing di tokens.json, bukan skill yang di-load
Tidak dipakai    : GSAP, Three.js, Genjutsu
```

---

## Kenapa bukan "pilih satu"

Analisis stack menutup dengan "kalau cuma satu: Taste untuk web kreatif, UI UX Pro Max untuk product app". Masalahnya proyek ini **bukan salah satu** — scope-nya landing page + website + dashboard + super app. Itu dua produk dengan hukum desain yang berlawanan:

| Permukaan | Tujuan | Yang menang |
|---|---|---|
| Landing page, halaman produk, konten hampers | bikin orang lapar lalu klik order | visual impact, appetite appeal → **Taste** |
| Katalog, keranjang, checkout, dashboard outlet, stok | orang menyelesaikan tugas tanpa mikir | konsistensi, UX rules, density → **UI UX Pro Max** |

Volume kerja sebenarnya berat ke kanan. Landing page itu 3–5 halaman sekali jadi; order flow + dashboard multi-outlet itu puluhan state yang dipakai tiap hari oleh orang yang tidak sabar. Karena itu **UI UX Pro Max yang jadi default global**, dan Taste yang di-scope — bukan sebaliknya.

Aturan yang tidak boleh dilanggar: analisis kamu benar bahwa dua creative director tidak boleh jalan bareng. Load per-permukaan, per-task. Kalau sedang menyentuh file di `app/(marketing)/` → Taste. Selain itu → UI UX Pro Max. Jangan pernah dua-duanya di context yang sama.

## Kenapa Design DNA naik prioritas di proyek ini

Di ranking umum Design DNA ada di posisi 4. Di proyek ini dia **nomor 2 dari sisi ROI**, alasannya spesifik: Kenia sudah punya visual identity yang jalan di IG, tapi belum punya design system. Itu persis kasus reference-driven yang jadi kekuatan Design DNA — bukan menyalin brand orang lain, tapi mengangkat brand sendiri dari grid IG jadi token yang versionable.

Sifatnya sekali pakai. Setelah `design/tokens.json` jadi, Design DNA dilepas dari context. Dia bukan skill yang hidup terus.

## Kenapa GSAP dan Three.js tidak dipasang

Bukan karena kualitas repo — keduanya bagus di domainnya. Karena **audiens**. Pembeli bakpao di Surabaya membuka link dari bio IG atau share WhatsApp, di Android mid-range, jaringan seluler. Yang menentukan konversi di situ adalah kecepatan render gambar produk, bukan choreography scroll.

- **GSAP**: overkill untuk hover/fade — analisis kamu sendiri bilang begitu. Pakai CSS transition + View Transitions API. Buka lagi kalau nanti ada halaman scroll-story produk yang timeline-nya memang kompleks.
- **Three.js**: nol nilai untuk katalog bakpao, dan repo-nya tidak punya license di metadata GitHub. Untuk aset yang akan dipakai komersial oleh UMKM, ambiguitas license itu risiko yang tidak perlu diambil untuk fitur yang tidak dibutuhkan.
- **Motion Design Skill**: prinsipnya betul dan murah, tapi tidak perlu jadi context yang di-load terus. Hasilnya diringkas jadi 4 token durasi + 3 easing di `tokens.json`. Itu sudah menutup 95% kebutuhan dan mencegah animasi random tanpa biaya context.

## Kenapa Genjutsu tidak dipakai

Genjutsu menang kalau memang mengirim web + Android + iOS native. Untuk UMKM tahap ini, **PWA-first** yang benar: tanpa friksi install dari Play Store, update instan tanpa review, satu codebase. "Super app" di brief tidak berarti native app — berarti satu permukaan yang menyatukan order, loyalty, dan ops.

Buka lagi keputusan ini kalau sudah ada bukti retensi yang menuntut push notification native dan pembelian berulang mingguan.

---

## Catatan scope (dibaca sebelum bangun)

Data di JSON menunjukkan 4 SKU dan 5 titik lokasi. Untuk skala itu, "super app" berisiko jadi pekerjaan yang tidak dipakai. Bottleneck sebenarnya hampir pasti di **intake order** (WA/GoFood yang manual) dan **repeat purchase**, bukan di ketiadaan aplikasi.

Rekomendasi urutan build — tetap membangun semua yang diminta, tapi berurutan:

1. **Landing + katalog + order via WhatsApp deeplink.** Tanpa backend. Ini yang paling cepat menghasilkan uang.
2. **Dashboard order sederhana.** Order masuk, status, rekap harian per outlet.
3. **Loyalty + preorder hampers.** Segmen event organizer di JSON adalah margin tertinggi dan paling terprediksi.
4. **Baru bicara super app**, kalau angka dari 1–3 membenarkan.

Keputusan mengecilkan atau tetap paralel ada di tangan pemilik — ini catatan, bukan pemblokir.

---

## Dua masalah data yang mengubah desain

### 1. Palette di JSON bukan brand palette

`design_context.color_palette` berisi 5 warna jenuh: kuning, merah, hijau, putih, ungu. Empat hue jenuh sekaligus akan terlihat seperti karnaval, bukan brand makanan.

Sitasinya membocorkan sebabnya: hijau `#2ECC71` dan ungu `#8E44AD` **dua-duanya dikutip dari post yang sama** (`DXX95s3EgUA`) — post Bolu Kukus yang di JSON sendiri deskripsinya *"custom color options for events"* dengan bahan *"Food Coloring (Custom)"*. Jadi hijau dan ungu itu **warna produk, bukan warna brand**.

Resolusi: kuning + merah + netral hangat jadi brand core. Hijau/ungu/merah turun jadi token *varian produk* — dan ini justru cocok dengan insight kompetitor di JSON, yaitu Chik Yen memakai **titik warna untuk membedakan 14+ varian**. Palette custom bolu kukus Kenia sendiri langsung jadi sistem color-coding varian.

### 2. Kontras: kuning tidak bisa jadi warna teks

Dihitung terhadap putih:

| Warna | Rasio vs putih | Boleh dipakai untuk |
|---|---|---|
| `#F4D03F` kuning | **1.5:1** | surface/highlight saja — gagal semua ambang teks |
| `#E74C3C` merah | **3.8:1** | teks besar & border komponen; **gagal** AA teks isi (butuh 4.5) |
| `#C0392B` merah gelap (diturunkan) | **5.4:1** | ✅ background tombol CTA dengan teks putih |

Karena itu tombol CTA memakai `#C0392B`, bukan `#E74C3C` mentah dari ekstraksi. `#F4D03F` jadi warna surface, tidak pernah jadi teks di atas putih.

### 3. Dua harga masih estimasi

`Bakpao Keju Susu` dan `Coffee Butter Pao` ditandai `"(Estimated)"` di JSON. **Jangan di-hardcode ke daftar harga publik.** Di skema data, dua item ini harus punya flag `price_verified: false` dan tidak boleh tayang sampai dikonfirmasi ke pemilik.

---

## Konsekuensi

- Satu design system (`design/tokens.json`) jadi sumber kebenaran untuk kedua permukaan, jadi landing dan dashboard tidak pecah identitas meskipun authority skill-nya beda.
- Menambah GSAP/Three.js nanti tidak butuh refactor — keduanya aditif.
- Kalau ternyata butuh native, pindah dari PWA ke Genjutsu artinya menulis ulang shell, bukan menulis ulang token atau logika bisnis.
