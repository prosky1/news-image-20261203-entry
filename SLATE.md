# SLATE-v3 — news-image-20261203 (build 4 Des 2026 ~00:25 WIB)

Basis: v2b "Polar Corona" aktif slot 2/5 (entry 01a23b80, dev 977670, 12-0-0,
rank 1215/8013 saat build). Perintah Bos 4 Des 00:17 WIB: full-day + poles
keterbacaan. Build HANYA di work/builder/; repo entri tidak disentuh; TIDAK submit.

## Full-day update (verifikasi 2 sumber, tanggal edisi 3 Des)

- **Europa Clipper SUDAH TERBANG** 20:14 UTC Thu, ~3.200 km di atas Atlantik
  barat Afrika (NASA/JPL via Technology.org, EarthSky, Cosmic Herald, Artesh
  "completes Earth flyby"). Kartu #7: FORECAST→CONFIRMED, chip "FLEW BY 20:14
  UTC", judul "Clipper swings past Earth to Jupiter". Stat band: "UTC CLIPPER
  FLEW BY". Strip UTC: "20:14 Clipper flown".
- **NROL-132 MUNDUR ke Jumat 4 Des 20:02 UTC** (SpaceX mission page + Launch
  Library 2 via SpaceLaunchLive/Martian Alpha: Dec 3 20:16 → Dec 4 20:02).
  Brief #39: "NROL-132 slips to Fri 20:02 UTC (SpaceX)". Strip UTC: "FRI NROL-132".
- **Gukesh Game 8 IMBANG** 41 langkah, English Opening; skor Sindarov 5–3
  Gukesh (FIDE/Chess.com via lavichess, Inshorts, FIDE Threads). Kartu #13:
  FORECAST→CONFIRMED, chip "5–3", judul "Game 8 drawn; Sindarov leads 5–3".
- **Ashes Day 1 aktual**: Australia 326-8, Carey 106, Khawaja 82 (BBC Sport via
  FootyAlmanac/ESPN Cricinfo scorecard). Brief #40 diperbarui.
- Spurs–Fulham kick-off 20:00 UTC = 03:00 WIB 4 Des, BELUM dimainkan saat build
  (00:25 WIB) → tetap terjadwal, tidak dikarang hasil.
- Brent: sumber 3 Des saling bertentangan ($95.53 Reuters 02:05 GMT s/d ~$91
  sore) → angka v2b $95.69 dipertahankan (dalam rentang pemenang).
- Strip UTC diurutkan kronologis (v2b: 20:00 sebelum 14:00).

## Poles keterbacaan 300px (kritik tersisa v2b)

- Judul medium 14→15px + 7 judul diperpendek (India, Gaza, Kyiv, Kim Keon Hee,
  Riyadh, Nepal, Haiti) + Clipper/Gukesh baru lebih pendek.
- Baris sumber: 10.5px #444 semibold → 11px #111 bold (kontras naik).
- Isi kartu 11.5→12px; padding kartu 0/6→2/7/3; gap kartu 1→2px.
- Brief 10.5px lh0.98 ls-0.2 → 10.8px lh1.0 ls0; sumber brief #666→#333.
- DATE CHECK 10.5→11px; footer 10→10.5px; stat label 10→10.5px.
- Font terkecil CSS = 10px (terverifikasi skrip). Uji 300px: tanggal + lead +
  judul medium terbaca; sebagian brief terbaca (v2b: brief larut jadi noise).
- Catatan jujur: tinggi scene medium 62→40px untuk memberi ruang teks agar
  halaman muat 1024 dengan DATE CHECK + footer utuh. Ilustrasi v2b sama,
  terkompresi vertikal. Ini satu-satunya regresi vs v2b.
- Koreksi hitungan: v2b sebenarnya 45 cerita (1+12+32 brief 14–45), topbar
  v2b menulis 46. v3 menulis 45 STORIES. Total tetap dalam rentang 45–48.
- Teks lead dipadatkan 1 klausa (nut shop/clay-figurine dibuang) demi ruang.

## Tidak berubah

Layout Kevin (square, 1 lead Kim, peta amber kanan atas byte-identical,
12 medium 4×3, brief 3 kolom), stat band 6 konsensus (angka sama, label
Clipper past-tense), DATE CHECK 14 tampil ≥12 (Mauritania/UN Lebanon/Kyiv
strike/Buffett/Epstein tetap DATE CHECK), maks 4/region, entrypoint copy-mode
tidak disentuh.

## Turnamen internal (visual; kriteria tanggal/breadth/300px/faithfulness/craft)

Live 00:19 WIB: #1 lavenderhawk (31 cerita), #2 ikancesi (31), #3 qpmboly (32).

- vs v2b: **MENANG jelas** — 4 berita aktual full-day, judul lebih besar+pendek,
  sumber kontras, brief lebih besar, strip UTC kronologis. v2b hanya unggul
  tinggi ilustrasi (62 vs 40px).
- vs #1 lavenderhawk: v3 menang breadth (45 vs 31) + freshness (mereka Clipper
  FORECAST, Gukesh 4.5-2.5 pra-game) + peta; kalah lead-consensus (mereka lead
  Ukraine) + 300px (judul medium mereka lebih besar).
- vs #2 ikancesi / #3 qpmboly: pola sama — v3 menang breadth/freshness/peta/
  kejujuran tanggal (mereka sajikan Ukraine 24/25 + Mauritania sebagai segar);
  kalah lead-consensus (3-lead mereka = Ukraine/Kim/Nov persis konsensus) + 300px.
- Kesimpulan: v3 jelas lebih baik dari v2b dan kompetitif vs top-3. Layak slot
  3/5 SETELAH "Gas" Bos. Gap tersisa = keputusan lead (di tangan Bos) + 300px.

## Render

entry-v3.png 1024×1024, 571.254 B, sha256
e625c29b185af9ba19b9c638b4840826100b387815a333fae607e74279b2ff21.
thumb300-v3.png sha256 0ae183f83a9de06d373a2238e40740591dd0470b8a507b31ab9eafaf02139136.
index-v3.html sha256 c69116bc84b0d8095409dbf27fcba0d3ebfab0d78a9df5af87aa845b46596d3a.
make-v3.py + top3-v3/ (artefak top-3 live) di folder ini.
Repo entri TIDAK disentuh; TIDAK submit. Kompetisi tutup 5 Des 07:00 WIB.
