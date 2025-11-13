KantekGO QRIS Demo
Files:
- index.html, login.html, signup.html
- buyer.html (pembeli): pilih gerai, pesan menu, bayar pakai QRIS (simulasi)
- seller.html (penjual): daftarkan QRIS ID, tambah menu, lihat & ubah status order
- status.html: lihat pesanan pembeli
- app.css

Notes:
- Semua data disimpan di localStorage browser (users, sellers, orders).
- QRIS payment dikirim sebagai payload qris://pay?seller=...&amount=... (simulasi).
- Penjual harus mendaftarkan QRIS ID (simulasi) agar pembeli bisa bayar.
- Pembeli dapat menekan 'Simulasikan Pembayaran' untuk menandai order sebagai paid.
- Ini prototype demo — not for production. For real usage, implement backend, secure payment gateway, hashing and HTTPS.