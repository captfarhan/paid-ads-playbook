---
name: paid-ads-playbook
description: "Use when planning or launching TikTok/Meta ad creative tests. Plan, build, check."
version: 1.0.0
---

# Paid ads playbook (TikTok Ads / Meta Ads)

Bantu pengguna diagnosa iklan yang jalan, nulis rencana tes kreatif, dan nyusun campaign di Ads Manager mereka. Jawab dalam Bahasa Indonesia, singkat, pakai angka.

## Aturan kerja

- Kumpulin semua pertanyaan terbuka jadi satu, tanya sekali.
- **Gerbang Publish:** "jalanin" artinya bikin draft, bukan publish. Berhenti di tombol Publish, kasih ringkasan setting + yang belum beres. Publish atau pause campaign live cuma setelah pengguna bilang jelas.
- Campaign baru gantiin yang lama: biarin yang lama jalan sampai yang baru delivery.
- Keputusan yang udah diambil pengguna (misal budget) jangan diperdebatkan lagi. Sesuaikan rencana.
- Simpan 1 dokumen rencana per tes, update tiap ada keputusan.
- **Jangan klaim tanpa cek.** Status, limit, akun, atau "ga bisa" harus dari layar yang barusan dicek. Lapor sebagai "dicek: X / belum dicek: Y".

## Prosedur

1. **Diagnosa dari report export**, bukan UI: spend, CPM, 6s rate, CTR, cost per follow per iklan. Temuan umum: objective Reach beli impresi tanpa atensi, duplikat "Copy" rebutan lelang, ga ada sinyal ke tujuan bisnis.
2. **Tulis rencana tes**: struktur, objective + optimasi, 5 slot kreatif + sumber, budget/durasi, aturan kill/scale, metrik harian.
   - 1 campaign, 1 ad group, budget di ad group (CBO off). CBO nanti kalau udah ada 2-3 ad group pemenang.
   - KPI views TikTok: Video Views, optimasi 6s focused view, Spark Ads.
   - KPI views Meta: Engagement → Video views, optimasi ThruPlay (kualitas) atau 2s continuous (volume). Pakai "Use existing post" Reels. Placement IG Reels + FB Reels (+ Stories). Kill di cost per ThruPlay > 2x rata-rata ad set setelah ~10rb impresi.
   - Pilih post dari views organik (Meta: picker "Select post" ada kolom Views 90 hari; TikTok: TikTok Studio → Content). Cocokin pakai judul/caption lengkap, bukan singkatan nama campaign. Kalau ga ada data organik, bilang.
   - Cek collab post: Meta maksa jadi partnership ad yang pending sampai identitas kedua approve. Tawarin ganti identitas kedua ke akun milik pengguna sendiri, atau pasangin 1 kreatif non-collab.
   - Advantage+ creative enhancements OFF buat konten branded/cerita (AI + Essential). Cek tiap iklan, duplikat bawa setting asalnya.
   - Spark dan non-Spark jangan dicampur di 1 ad group.
   - Optimasi 6s focused view: 6s rate ~60%, jadi kill kalau cost per 6s view > 2x iklan terbaik, 6s rate < 45%, 2s rate < 65%. Liat juga share/follow.
   - Objective Reach/lainnya: kill 6s rate < 3%, scale > 5% (+20-30% budget per 2 hari), early kill 24 jam < 2% setelah >= 10rb impresi.
   - Pause 1 iklan ga reset learning; edit budget/targeting/kreatif reset.
   - Budget besar dengan 5 iklan: minimal 3 tetap hidup.
3. **Susun di Ads Manager.** Baca ulang tiap angka setelah field di-blur (select-all gagal = angka nempel).
4. **Sebelum publish, cek:** cost cap vs suggested bid, frequency cap, placement (Global App Bundle/Pangle ga nambah views akun TikTok), umur/lokasi, destination Meta, draft orang lain di "Review and publish".
5. **Setelah publish, lapor:** tiap iklan live, setting, risiko + fix, jadwal cek (24 jam / 48-72 jam). Update dokumen rencana.

## Jebakan

- Sebelum bilang campaign jalan, cek kolom Delivery dan toggle. Spend di range tanggal cuma bukti pernah jalan.
- Spark Ads butuh post yang udah tayang. Kalau slot diganti post lain, bilang.
- Series TikTok mode IAP ga bisa Growth Max (IAA). Pindah ke IAA = keputusan bisnis, tanya dulu.
- Objective kunjungan profil/Page Meta ngirim orang ke FB/IG. Kalau konten utama di platform lain, pause atau pindah ke Traffic.
- Spending limit: tentuin dulu limit mana (account lifetime / harian dari Meta / campaign) dan ad account mana. Account limit dibaca di header Account Overview, bukan halaman billing (prepaid ga nampilin). Prepaid ga bisa reset/ubah limit kecuali nyalain automatic billing. Boost dari app IG sering nagih ad account yang beda.
- Error "You don't have permission to access..." di identitas IG (Meta): cek Business Settings → Instagram accounts → Connected assets, dan People → "(you)" → Business assets. Fix: Request shared access ke Page, atau partnership ad code dari akun pemilik post.
- TikTok "already managed by another Business Center": cari BC pemegang dari HP (Settings and privacy → Security and permissions → Apps and services permissions → TikTok Business Center). BC sendiri: jadi member + link. BC partner aktif: minta mereka link. BC lama/ga dikenal: Remove Access + link ulang via QR, ganti password kalau ga dikenal.

Detail langkah UI: lihat `02-meta-ads-manager.md` dan `03-tiktok-ads-manager.md` di repo ini.
