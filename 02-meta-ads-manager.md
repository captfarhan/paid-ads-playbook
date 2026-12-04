# 02. Meta Ads Manager

## Edit draft campaign

1. Tab Campaigns → centang **cuma 1** campaign → Edit.
   - Kalau ada campaign lain ikut kecentang (filter "1 selected" suka nempel antar tab), editor kebuka di mode multi ("Your edits will apply to 2 campaigns"). Klik campaign-nya di tree kiri dulu sebelum ngubah apa-apa.
2. **Level campaign:** nama, objective, budget. Dengan 1 ad set, campaign budget aman.
3. **Level ad set** (buat KPI views):
   - Conversion location: **On your ad**
   - Engagement type: **Video plays**
   - Performance goal: **Maximise ThruPlay views**
   - Lalu cek Budget & schedule, Audience, Placements.
4. **Level ad:** 1 iklan per kreatif.
   - Ad setup → **Use existing post**. Meta otomatis ngisi post terbaru, jadi selalu klik **Change post**.
   - Modal **Select post** punya tab Facebook / Instagram / Partner content, range tanggal (default 90 hari), kolom Views, Likes, Comments, Shares yang bisa di-sort. Ini sekalian jadi ranking views organik.
   - Cek **Destination**. Di draft Engagement sering default ke Messaging apps.
5. Edit otomatis kesimpen jadi draft ("All edits saved"). Review dulu sebelum Publish.

## Collab post = partnership ad

- Kalau post-nya collab, muncul modal **Select identities**. Identitas kedua (Page + IG kolaborator) udah keisi.
- Hasilnya: "<partner> hasn't shared permission". Pas publish, partner dapet DM dan iklan **pending** sampai mereka approve.
- **Biar ga nunggu:** kartu Identities → **Edit** → ganti identitas kedua ke Page + IG milik lu sendiri. Di Review bakal tampil "Partnership ad: On" tanpa warning permission.
- **Alternatif: partnership ad code.** Kodenya harus dari akun pemilik post, bukan dari partner. Dibikin di app Instagram: post → ⋯ → Partnership label and ads → Get partnership ad code. Di editor iklan, pakai "Enter ad code or post info".

## Matiin Advantage+ creative enhancements

Buat konten branded/cerita, matiin. Kalau ga, Meta bisa ngerubah caption dan ngedit video lu.

1. Pastiin editor di tab **Edit** (tab Review cuma baca). Toggle Edit/Review ada di tengah atas.
2. Scroll form kiri di margin, jangan di atas kotak Primary text (scroll-nya ketahan di situ).
3. Di bawah Call to action: "Advantage+ creative enhancements (n/4)" → **Edit**.
4. Matiin toggle **All optimisations** → muncul dialog "may improve performance" → **Turn off**.
5. Untick Essential enhancements: Enhance CTA, Add video effects (Show spotlights biasanya udah off) → **Save**.
6. Verifikasi: kartu nunjukin **0/4** dan **0/3**, footer "All edits saved".

Cek **tiap iklan** di ad set. Iklan duplikat ikut bawa setting dari iklan asalnya.

### Audit iklan live tanpa ngubah apa-apa

Tab Ads → centang iklannya → Edit → modal bulk ("...for N ads") → menu kiri **Advantage+ creative** → klik pensil buat liat checkbox tiap iklan. Baca, lalu **Cancel**. Save edit di iklan live = balik ke review + reset learning.

## Gotcha UI

- **Ketik angka:** kadang select-all ga jalan, angka baru nempel di belakang angka lama. Hapus manual, klik di luar field, baca ulang.
- **Draft orang lain:** buka "Review and publish" sebelum publish. Draft yang bukan buatan lu, cancel dan biarin. Toggle on/off langsung berlaku tanpa publish draft.
- **Duplikat "- Copy":** di tab Ads (campaign dipilih) keliatan semua iklan + Delivery, spend, results, "Video plays at 50%". Duplikat di ad set yang sama saling rebutan lelang.
- **Data basi:** sebelum laporan, buka ulang tab Campaigns. Status bisa udah berubah.
- **Objective kunjungan profil/Page** ngirim orang ke FB/IG. Kalau konten utama lu ada di platform lain, pause atau pindah ke Traffic dengan link langsung (tes dulu di HP).

## Error "You don't have permission to access..." (identitas IG)

Diagnosa di Business Settings dulu:

1. Instagram accounts → handle yang error → **Connected assets**: ad account-nya ada? Koneksi ke Facebook Page tertulis "connection isn't complete"?
2. People → baris "(you)" → Business assets: akses lu ke Page, ad account, dan IG.
3. Ngasih akses Page ke diri sendiri cuma bisa kalau Page itu **dimiliki portfolio tersebut**. Kalau ga, muncul "You can't update access for this asset" dan cuma pemegang Page yang bisa nambahin.

Fix tanpa login akun lain: Settings → Pages → Add → **Request shared access** → cari nama Page → nyalain Ads (+ Insights) → Confirm. Pemegang full control Page harus approve.

Paling cepet: pakai partnership ad code (lihat atas).

## Spending limit ("Update your spending limit to finish boosting")

Ada 3 limit beda. Tentuin dulu yang mana yang ngeblok:

| Limit | Di mana | Bisa diubah? |
|---|---|---|
| **Account spending limit** (lifetime, "spent / limit") | Header **Account Overview** di Ads Manager | Postpaid: Payment settings → Account spending limit → Reset/Change/Remove (~15 menit). **Prepaid: ga bisa**, kecuali nyalain automatic billing |
| **Daily spending limit (dari Meta)** | Billing | Ga bisa. Naik otomatis seiring histori bayar. Aman selama tertulis "projected spend today is within this limit" |
| **Campaign spending limit** | Level campaign | Bisa, di setting campaign |

Catatan penting:

- Di akun **prepaid** (Available funds), halaman billing **ga nampilin** account spending limit. Jadi "di billing ga ada limit" belum tentu bener. Cek header Account Overview.
- Tombol Reset di app IG abu-abu? Kemungkinan besar akunnya prepaid. Satu-satunya cara: Turn on automatic billing (masukin kartu), baru limit bisa diubah. Kalau ga mau, hitung sisa ruang (limit - spent) dan saldo.
- **Boost dari app IG sering nagih ke ad account yang beda** sama yang di Ads Manager. Cocokin angka di screenshot HP sama header Account Overview tiap ad account di dropdown business sebelum nyimpulin akun mana yang kena limit.
- Solusi hari itu juga: jalanin iklan dari ad account yang masih ada ruang (pakai partnership ad code kalau identitasnya error).
