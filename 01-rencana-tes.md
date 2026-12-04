# 01. Rencana Tes Kreatif

Tujuan tes: nemuin 1-2 kreatif pemenang secepat dan semurah mungkin. Bukan buat langsung scale.

## 1. Diagnosa dulu dari report, bukan dari UI

Sebelum bikin tes baru, export report iklan yang lagi jalan (xlsx) dan liat per iklan:

- Spend, CPM, CTR
- 6s view rate (TikTok) atau ThruPlay rate (Meta)
- Cost per follow / cost per result

Temuan yang sering muncul:

- Objective **Reach** beli impresi murah tapi orangnya ga nonton.
- Iklan duplikat ("- Copy") saling rebutan di lelang yang sama.
- Ga ada sinyal yang dikirim ke tujuan bisnis yang sebenarnya (sales, follow, views).

## 2. Struktur tes

- **1 campaign, 1 ad group.** Budget di level ad group, **CBO off**.
- CBO baru berguna nanti, kalau udah ada 2-3 ad group pemenang yang mau diadu.
- **5 kreatif yang beda beneran.** Beda hook, beda angle. Jangan duplikat.
- Kalau budget besar (misal Rp500rb/hari buat 5 iklan), pastiin minimal 3 kreatif tetap hidup biar delivery ga numpuk di 1 iklan.

### Objective sesuai KPI

| KPI | TikTok | Meta |
|---|---|---|
| Views / viral | Video Views, optimasi **6s focused view** | Engagement → Video views, optimasi **ThruPlay** (kualitas) atau **2-second continuous views** (volume) |

- TikTok: pakai **Spark Ads** (boost post organik) biar engagement & follow masuk ke akun asli.
- Meta: pakai **"Use existing post"** Reels. Like, komen, share numpuk di post organiknya. Ini versi Meta dari Spark Ads.
- Placement Meta buat views: IG Reels + FB Reels (+ Stories).
- **Jangan campur** Spark dan non-Spark di 1 ad group. Perbandingannya jadi ga kebaca.

## 3. Milih post: pakai data views organik

- Ambil post yang views organiknya paling tinggi dari insight akun yang posting.
- Paling cepet di Meta: picker **"Select post"** di Ads Manager udah ada kolom Views/Likes 90 hari terakhir, bisa di-sort.
- Di TikTok: buka TikTok Studio → Content, sort kolom views.
- **Cocokin pakai judul/caption lengkap**, bukan singkatan nama campaign. Nama campaign sering disingkat, jadi kalau lu nyari pakai singkatan, post-nya ga ketemu dan lu salah ngira "post-nya ga ada".
- Kalau post organiknya beneran ga ada, ranking video upload-an iklan pakai "Video plays at 50%" per impresi. Tulis jujur kalau itu cara milihnya.
- Kalau milih tanpa data organik, bilang aja. Jangan ngaku dipilih dari views.

### Cek dulu: ini collab post atau bukan?

Meta maksa collab post jadi **partnership ad**. Iklannya bakal **pending** sampai identitas kedua approve DM dari Meta.

Solusi:

1. Ganti identitas kedua ke akun yang lu pegang sendiri (Page + IG milik lu). Ga perlu nunggu approval.
2. Kalau ga bisa, pasangin minimal 1 kreatif non-collab di ad set yang sama biar tetap bisa delivery selama nunggu.

## 4. Aturan kill / scale

### Kalau optimasi 6s focused view (TikTok Video Views)

6s rate di sini biasanya ~60%, jadi angka ala Reach (3%/5%) ga relevan. Pakai ini:

- **Kill** kalau cost per 6s view > **2x** iklan terbaik.
- **Kill** kalau 6s rate < **45%** atau 2s rate < **65%**.
- Liat juga share dan follow.

### Kalau objective Reach / lainnya

- **Kill** kalau 6s rate < **3%**.
- **Scale** kalau 6s rate > **5%**: naikin budget **+20-30% tiap 2 hari**.
- **Early kill** di 24 jam kalau < **2%** setelah >= 10rb impresi.

### Meta (ThruPlay)

- **Kill** kalau cost per ThruPlay > **2x** rata-rata ad set, setelah sekitar 10rb impresi.

### Soal learning phase

- Pause 1 iklan **ga** reset learning ad group.
- Edit budget, targeting, atau kreatif **reset** learning.

## 5. Metrik harian

Preset kolom yang enak buat TikTok (simpan sebagai custom column):

Spend, CPM, Impressions, Results, Cost per result, Result rate, Reach, Frequency, 6s focused views, Focused view 6s rate, Avg play time per video view, 2s / 25% / 50% / 75% / 100% view rate, Paid follows / likes / comments / shares / kunjungan profil.

Buat Meta: Spend, CPM, Impressions, ThruPlays, Cost per ThruPlay, Video plays at 50%, CTR, follow/kunjungan profil.

Jadwal cek: **24 jam** (early kill), lalu **48-72 jam** (keputusan kill/scale).

## 6. Checklist sebelum Publish

- [ ] Baca ulang semua angka yang diketik (terutama budget) setelah klik keluar field. Kadang angka baru nempel di belakang angka lama, bukan ngeganti.
- [ ] Cost cap vs suggested bid dan histori cost per result. Cap yang jauh dari saran = delivery mampet.
- [ ] Frequency cap.
- [ ] Placement: di TikTok, Global App Bundle/Pangle ga nambah views akun TikTok lu. Untick kalau KPI-nya views akun.
- [ ] Umur dan lokasi.
- [ ] Advantage+ creative enhancements **off** (Meta, buat konten branded/cerita).
- [ ] Destination di Meta (Engagement draft sering default ke Messaging apps).
- [ ] Cek "Review and publish": draft yang bukan buatan lu jangan ikut ke-publish.

## 7. Setelah Publish

- Catat tiap iklan yang live, settingnya, risikonya, dan jadwal cek berikutnya.
- Kalau campaign baru gantiin yang lama, **biarin yang lama tetap jalan** sampai yang baru beneran delivery. Biar ga ada jeda (misal pas partnership ad masih pending).
- Sebelum bilang "campaign jalan", cek kolom **Delivery** dan toggle on/off. Spend di range tanggal cuma bukti pernah jalan, bisa aja sekarang udah off.
- Update dokumen rencana tes tiap ada keputusan baru.
