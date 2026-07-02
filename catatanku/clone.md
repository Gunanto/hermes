Bisa, tinggal kasih nama folder tujuan di akhir command git clone:
bashcd /home/pgun/dev
git clone https://github.com/NousResearch/hermes-agent.git hermes
Jadi hasilnya langsung kebuat di /home/pgun/dev/hermes (bukan /home/pgun/dev/hermes-agent).
Setelah itu kalau mau langsung coba jalanin pakai installer resminya:
bashcd /home/pgun/dev/hermes
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
Installer ini otomatis nangani Python, Node.js, dan semua dependency, terus nyediain command hermes. Kalau udah selesai, tinggal:
bashhermes setup
buat mulai wizard konfigurasi (pilih model, channel, dll).
