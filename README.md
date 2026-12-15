# Studi-Kasus-Membangun-Log-Audit
Sebuah sistem berbasis Thread, Process, dan Async dilengkapi analisis pada sistem yang dibangun dan pengaruhnya pada kecepatan pemrosesan data pada komputer

# Direktori ini menampilkan paket-paket snap yang telah terinstal.

# Strukturnya adalah sebagai berikut:

 /snap/bin                   - Tautan simbolis (symlink) ke aplikasi-aplikasi snap.
 /snap/<snapname>/<revision> - Titik kait (mountpoint) untuk konten snap.
 /snap/<snapname>/current    - Tautan simbolis ke revisi saat ini, jika diaktifkan.

# PENGGUNAAN RUANG DISK

Ruang disk yang digunakan oleh konten di dalam direktori ini sangat minim karena konten snap yang sebenarnya tidak pernah keluar dari berkas .snap.
Snap *dikaitkan* (mounted), bukan diekstrak.
