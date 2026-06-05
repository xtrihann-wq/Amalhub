<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SyariaHub - Platform Jual Beli & Sewa Syariah</title>
    <style>
        :root {
            --primary: #0f5132; /* Hijau Syariah Elegan */
            --secondary: #b5832a; /* Emas/Premium */
            --bg-light: #f8fafc;
            --dark: #1e293b;
            --shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--bg-light);
            color: var(--dark);
            line-height: 1.6;
        }

        /* Hero / Pengenalan Platform */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, #1e4620 100%);
            color: white;
            text-align: center;
            padding: 3.5rem 1.5rem;
        }

        .hero h1 {
            margin: 0 0 15px 0;
            font-size: 2.5rem;
            letter-spacing: 1px;
        }

        .hero p {
            max-width: 800px;
            margin: 0 auto 25px auto;
            font-size: 1.1rem;
            opacity: 0.9;
        }

        /* Informasi Layanan & Pencetus */
        .platform-info {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: var(--shadow);
            max-width: 900px;
            margin: -30px auto 30px auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
            position: relative;
            z-index: 10;
        }

        @media (max-width: 768px) {
            .platform-info {
                grid-template-columns: 1fr;
                margin: 15px;
            }
        }

        .info-box h3 {
            color: var(--primary);
            margin-top: 0;
            border-bottom: 2px solid var(--secondary);
            padding-bottom: 8px;
        }

        .team-list {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            padding: 0;
            list-style: none;
        }

        .team-badge {
            background: #f1f5f9;
            color: var(--primary);
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
            border: 1px solid #cbd5e1;
        }

        /* Filter Konten */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
        }

        .filters {
            display: flex;
            gap: 12px;
            margin-bottom: 30px;
            justify-content: center;
        }

        .filter-btn {
            background: white;
            border: 2px solid var(--primary);
            color: var(--primary);
            padding: 10px 24px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .filter-btn:hover, .filter-btn.active {
            background: var(--primary);
            color: white;
            box-shadow: 0 4px 10px rgba(15, 81, 50, 0.2);
        }

        /* Grid Produk & Jasa */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
        }

        .card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: var(--shadow);
            border: 1px solid #e2e8f0;
            display: flex;
            flex-direction: column;
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card-img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .card-body {
            padding: 20px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .akad-badge {
            align-self: flex-start;
            background: #e0f2fe;
            color: #0369a1;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 0.8rem;
            font-weight: bold;
            margin-bottom: 12px;
        }

        .card h4 {
            margin: 0 0 10px 0;
            font-size: 1.2rem;
            color: var(--dark);
        }

        .card p {
            font-size: 0.9rem;
            color: #64748b;
            margin: 0 0 15px 0;
            flex-grow: 1;
        }

        /* Kontrol Kuantitas & Harga */
        .calc-box {
            background: #f8fafc;
            padding: 12px;
            border-radius: 8px;
            margin-bottom: 15px;
            border: 1px dashed #cbd5e1;
        }

        .qty-wrapper {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 8px;
        }

        .qty-input {
            width: 60px;
            padding: 6px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            text-align: center;
            font-weight: bold;
        }

        .price-row {
            display: flex;
            justify-content: space-between;
            font-weight: bold;
            font-size: 1.05rem;
        }

        .total-price {
            color: var(--primary);
        }

        /* Tombol Transaksi */
        .btn-order {
            display: block;
            text-align: center;
            background-color: #25D366;
            color: white;
            text-decoration: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: bold;
            transition: background 0.2s;
        }

        .btn-order:hover {
            background-color: #1ebc59;
        }

        footer {
            text-align: center;
            padding: 40px 20px;
            color: #64748b;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <div class="hero">
        <h1>SyariaHub</h1>
        <p>Platform Digital Terintegrasi yang Menyediakan Jasa Sewa dan Jual Beli Berdasarkan Kaidah Ekonomi Islam. Menghadirkan Solusi Transaksi yang Transparan, Adil, Bersih dari Unsur Riba, Gharar (Ketidakjelasan), dan Masyir (Perjudian).</p>
    </div>

    <div class="platform-info">
        <div class="info-box">
            <h3>Layanan Utama Kami</h3>
            <p style="margin: 0; font-size: 0.95rem; color: #475569;">
                • <strong>Jasa Sewa (Akad Ijarah):</strong> Penyewaan aset dan jasa keahlian dengan tarif pasti di awal.<br>
                • <strong>Jual Beli (Akad Murabahah):</strong> Transaksi barang dengan keterbukaan harga perolehan dan margin keuntungan.<br>
                • <strong>Syariah Pembiayaan:</strong> Dukungan modal produktif bebas riba untuk penguatan ekosistem UMKM.
            </p>
        </div>
        <div class="info-box">
            <h3>Tim Pencetus</h3>
            <ul class="team-list">
                <li class="team-badge">Ihsan</li>
                <li class="team-badge">Dava</li>
                <li class="team-badge">Royan</li>
                <li class="team-badge">Niara</li>
                <li class="team-badge">Cindy</li>
            </ul>
            <p style="margin: 5px 0 0 0; font-size: 0.85rem; color: #64748b;">Berkomitmen membangun ekonomi digital yang berkah dan inklusif.</p>
        </div>
    </div>

    <div class="container">
        <div class="filters">
            <button class="filter-btn active" onclick="filterLayanan('semua')">Semua Layanan</button>
            <button class="filter-btn" onclick="filterLayanan('jual-beli')">Jual Beli</button>
            <button class="filter-btn" onclick="filterLayanan('sewa')">Jasa Sewa</button>
        </div>

        <div class="grid" id="katalogGrid">
            </div>
    </div>

    <footer>
        <p>&copy; 2026 SyariaHub. Dikembangkan oleh Tim KKN/Kelompok Kerja SyariaHub.</p>
    </footer>

    <script>
        // Data Produk & Jasa Lengkap dengan Gambar Representatif dari Unsplash
        const daftarProduk = [
            {
                id: 1,
                nama: "Sewa Laptop Spek Tinggi (Harian)",
                kategori: "sewa",
                akad: "Akad Ijarah (Sewa Barang)",
                hargaSatuan: 150000,
                satuan: "Hari",
                deskripsi: "Sewa laptop core i7 untuk kebutuhan kuliah, kerja kelompok, atau multimedia. Unit terawat, tanpa denda akumulatif.",
                gambar: "https://images.unsplash.com/photo-1588872657578-7efd1f1555ed?auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 2,
                nama: "Jasa Desain Presentasi & Poster",
                kategori: "sewa",
                akad: "Akad Ijarah (Sewa Jasa)",
                hargaSatuan: 45000,
                satuan: "Halaman/Desain",
                deskripsi: "Jasa pembuatan slide presentasi edukatif atau poster kegiatan menggunakan Canva/PPT. Revisi transparan sesuai kesepakatan.",
                gambar: "https://images.unsplash.com/photo-1542744095-291d1f67b221?auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 3,
                nama: "Bahan Baku Bubuk Matcha Premium",
                kategori: "jual-beli",
                akad: "Akad Murabahah (Jual Beli)",
                hargaSatuan: 85000,
                satuan: "Pack (250g)",
                deskripsi: "Bubuk matcha murni kualitas terbaik untuk keperluan usaha minuman atau konsumsi pribadi. Margin keuntungan toko dibuka secara jujur.",
                gambar: "https://images.unsplash.com/photo-1576092768241-dec231879fc3?auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 4,
                nama: "Sewa Kamera Mirrorless + Lensa Kit",
                kategori: "sewa",
                akad: "Akad Ijarah (Sewa Barang)",
                hargaSatuan: 120000,
                satuan: "Hari",
                deskripsi: "Penyewaan kamera mirrorless untuk dokumentasi project, video kreatif, atau acara formal. Syarat sewa mudah dan amanah.",
                gambar: "https://images.unsplash.com/photo-1516035069371-29a1b244cc32?auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 5,
                nama: "Buku Paket Akuntansi & Keuangan Syariah",
                kategori: "jual-beli",
                akad: "Akad Murabahah (Jual Beli)",
                hargaSatuan: 65000,
                satuan: "Buku",
                deskripsi: "Buku referensi lengkap mengenai sistem akuntansi syariah dan implementasinya pada lembaga keuangan kontemporer.",
                gambar: "https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?auto=format&fit=crop&w=500&q=80"
            },
            {
                id: 6,
                nama: "Jasa Pembukuan & Laporan Pajak UMKM",
                kategori: "sewa",
                akad: "Akad Ju'alah (Sewa Jasa Berbasis Hasil)",
                hargaSatuan: 350000,
                satuan: "Bulan",
                deskripsi: "Membantu perapian laporan keuangan usaha kecil agar sesuai standar akuntansi yang berlaku dan perhitungan pajak yang tepat.",
                gambar: "https://images.unsplash.com/photo-1554224155-8d04cb21cd6c?auto=format&fit=crop&w=500&q=80"
            }
        ];

        // Format angka ke Rupiah
        function formatRupiah(angka) {
            return 'Rp ' + angka.toLocaleString('id-ID');
        }

        // Fungsi merender katalog ke halaman
        function renderKatalog(kategoriTerpilih) {
            const grid = document.getElementById('katalogGrid');
            grid.innerHTML = ''; 

            daftarProduk.forEach(item => {
                if (kategoriTerpilih === 'semua' || item.kategori === kategoriTerpilih) {
                    const card = document.createElement('div');
                    card.className = 'card';

                    card.innerHTML = `
                        <img src="${item.gambar}" alt="${item.nama}" class="card-img">
                        <div class="card-body">
                            <span class="akad-badge">${item.akad}</span>
                            <h4>${item.nama}</h4>
                            <p>${item.deskripsi}</p>
                            
                            <div class="calc-box">
                                <div class="qty-wrapper">
                                    <label style="font-size: 0.85rem; color:#475569;">Jumlah (${item.satuan}):</label>
                                    <input type="number" class="qty-input" id="qty-${item.id}" value="1" min="1" oninput="hitungTotal(${item.id}, ${item.hargaSatuan})">
                                </div>
                                <div class="price-row">
                                    <span>Total:</span>
                                    <span class="total-price" id="total-${item.id}">${formatRupiah(item.hargaSatuan)}</span>
                                </div>
                            </div>

                            <a href="#" id="wa-${item.id}" target="_blank" class="btn-order" onclick="bukaWhatsApp(event, ${item.id}, '${item.nama}')">Konfirmasi via WhatsApp</a>
                        </div>
                    `;
                    grid.appendChild(card);
                    // Inisialisasi link WA pertama kali
                    updateWALink(item.id, item.nama, 1, item.hargaSatuan);
                }
            });
        }

        // Fungsi hitung nominal otomatis (perkalian jumlah harga)
        function hitungTotal(id, hargaSatuan) {
            const qtyInput = document.getElementById(`qty-${id}`);
            let qty = parseInt(qtyInput.value);

            // Proteksi input jika kosong atau minus
            if (isNaN(qty) || qty < 1) {
                qty = 1;
            }

            const total = hargaSatuan * qty;
            document.getElementById(`total-${id}`).innerText = formatRupiah(total);
            
            // Dapatkan nama produk untuk update pesan WA
            const produk = daftarProduk.find(p => p.id === id);
            updateWALink(id, produk.nama, qty, total);
        }

        // Fungsi memperbarui link WhatsApp secara dinamis
        function updateWALink(id, namaProduk, jumlah, totalHarga) {
            const nomorAdmin = "6281234567890"; // GANTI DENGAN NOMOR HANDPHONE KAMU
            const teksPesan = `Assalamu'alaikum Admin SyariaHub, saya tertarik untuk memesan:\n\n` +
                              `• Produk/Jasa: ${namaProduk}\n` +
                              `• Jumlah: ${jumlah}\n` +
                              `• Total Biaya: ${formatRupiah(totalHarga)}\n\n` +
                              `Mohon informasikan kelanjutan proses akad transaksinya. Terima kasih.`;
            
            const linkAkses = `https://wa.me/${nomorAdmin}?text=${encodeURIComponent(teksPesan)}`;
            document.getElementById(`wa-${id}`).href = linkAkses;
        }

        function bukaWhatsApp(e, id, namaProduk) {
            // Memastikan data kuantitas valid saat tombol diklik
            const qtyInput = document.getElementById(`qty-${id}`);
            if(qtyInput.value === "" || qtyInput.value < 1) {
                qtyInput.value = 1;
                hitungTotal(id, daftarProduk.find(p => p.id === id).hargaSatuan);
            }
        }

        // Fungsi filter navigasi (Semua / Jual Beli / Sewa)
        function filterLayanan(kategori) {
            document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            renderKatalog(kategori);
        }

        // Tampilkan semua produk saat website pertama kali dibuka
        renderKatalog('semua');
    </script>
</body>
</html>
