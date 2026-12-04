# 03. TikTok Ads Manager

## Bikin banyak Spark Ads cepat dalam 1 ad group

1. Buka draft campaign. Tree kiri: Campaign > Ad group > Ads.
2. Di iklan yang udah bener, klik ikon **Duplicate ad** di tree. Set angka di stepper jadi N-1, konfirmasi. Semua copy ikut bawa identitas, teks, dan setting.
3. Tiap copy: pilih di tree → hover kartu kreatif → ikon **trash** → **Add** → panel "Add creatives" → tab **TikTok posts** (tab "Recommended" cuma nampilin 1 post) → centang 1 post → **Save**.
4. Ganti **Ad name** biar report gampang dibaca, misal `T1 <kata hook>`. Iklan aslinya juga diganti namanya.
5. Kotak search post di panel sering kosong hasilnya. Pilih dari grid aja (urut tanggal post, caption/durasi/resolusi ada di bawah tiap tile).
6. **Publish all** (kanan bawah). Berhasil kalau muncul "Congratulations! Ad created and in review". Iklan masuk review dulu sebelum delivery.

Catatan Spark Ads:

- Butuh post yang **udah tayang** di akun TikTok yang terhubung. Video mp4 lokal ga bisa dipakai sebelum di-posting.
- Semua Spark Ads di 1 ad group, jangan dicampur non-Spark.

## Setting ad group yang wajib dicek

- **Optimization goal:** "6-second views (Focused view)" buat objective Video Views.
- **Frequency cap.**
- **Target cost per result (cost cap):** TikTok nampilin suggested bid. Cap yang jauh dari situ bikin delivery seret.
- **Budget harian:** TikTok bisa spend sampai 125% di hari tertentu.
- **Placements:** TikTok + Global App Bundle kecentang default. Views dari Global App Bundle/Pangle ga nambah views akun TikTok lu. Untick kalau KPI-nya views akun.

## Milih post: TikTok Studio

TikTok Studio → Content nampilin semua post dengan views/likes/comments. Klik header kolom buat sort. Baca statnya dulu sebelum milih post buat Spark.

## Drama Series / Growth Max abu-abu

Series mode IAP (in-app purchase) ga bisa dipakai buat objective "Drama Series" Growth Max (yang optimasi ad revenue/IAA). Buat buka, series-nya harus pindah ke IAA. Itu keputusan bisnis, tanyain ke pemilik akun dulu.

## Error "Already being managed by another Business Center"

Artinya ada Business Center (BC) lain yang pegang akun TikTok itu dengan izin "Manage account". Satu akun cuma bisa dikelola 1 BC.

**Langkah 1: cari siapa yang pegang.** Di HP yang login akun TikTok itu:

Profil → ☰ → Settings and privacy → Security and permissions → Apps and services permissions → **TikTok Business Center**.

Di situ ada nama BC, ID, tanggal approve, dan scope. Minta screenshot-nya, baca nama BC-nya dulu sebelum ngasih saran.

**Langkah 2: tentuin dari siapa pemilik BC itu.**

| BC pemegang | Yang dilakuin |
|---|---|
| BC perusahaan sendiri | Jangan hapus apa-apa. Minta ditambahin jadi member, lalu link akun ke ad account di BC itu: Accounts → TikTok accounts → akunnya → View → Linked accounts → Link accounts → Advertiser accounts |
| BC partner/agency yang masih aktif | Minta admin mereka link akun ke ad account ID lu buat Deliver ads, lewat jalur yang sama |
| BC lama / ga dikenal | **Remove Access** dari menu HP, lalu link ulang dari BC lu (Add a TikTok account → Link existing → QR code). Gagal kalau BC itu masih jalanin iklan aktif pakai akun ini. Kalau BC-nya ga dikenal, **ganti password**, karena scope penuh termasuk DM, info kontak, dan posting |
