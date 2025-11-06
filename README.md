## style.css
```
/* Reset & Base */
* { margin:0; padding:0; box-sizing:border-box; }
body { font-family: 'Segoe UI', sans-serif; background: #f4f6f9; color: #333; line-height: 1.6; }
a { text-decoration: none; color: #007bff; }
button { cursor: pointer; }

/* Layout */
header { background: #007bff; color: white; padding: 1rem; text-align: center; position: relative; }
.btn-back { position: absolute; left: 1rem; top: 1rem; color: white; }
.btn-logout { position: absolute; right: 1rem; top: 1rem; background: #dc3545; color: white; border: none; padding: .5rem 1rem; border-radius: 4px; }

/* Cards */
.card { background: white; padding: 2rem; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); text-align: center; transition: 0.3s; }
.card:hover { transform: translateY(-5px); box-shadow: 0 8px 20px rgba(0,0,0,0.15); }

/* Dashboard */
.dashboard-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem; padding: 2rem; }
#greeting { font-size: 1.2rem; margin: 0.5rem 0; }

/* Login */
.login-page { display: flex; justify-content: center; align-items: center; min-height: 100vh; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
.login-card { background: white; padding: 2.5rem; border-radius: 16px; width: 100%; max-width: 400px; box-shadow: 0 15px 35px rgba(0,0,0,0.2); text-align: center; }
.logo { width: 80px; margin-bottom: 1rem; }
.input-group { margin: 1rem 0; text-align: left; }
.input-group label { display: block; margin-bottom: .5rem; font-weight: 600; }
.input-group input { width: 100%; padding: .8rem; border: 1px solid #ddd; border-radius: 8px; }
.btn-primary { background: #007bff; color: white; border: none; padding: .8rem; width: 100%; border-radius: 8px; font-size: 1.1rem; margin-top: 1rem; }
.links { margin-top: 1rem; display: flex; justify-content: space-between; font-size: 0.9rem; }

/* Modal */
.modal { display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); justify-content: center; align-items: center; }
.modal-content { background: white; padding: 2rem; border-radius: 12px; width: 90%; max-width: 400px; position: relative; }
.close { position: absolute; top: 10px; right: 15px; font-size: 1.5rem; cursor: pointer; }

/* Table */
table { width: 100%; border-collapse: collapse; margin: 1rem 0; background: white; border-radius: 8px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
th, td { padding: 1rem; text-align: left; border-bottom: 1px solid #eee; }
th { background: #007bff; color: white; }
img { width: 50px; height: 70px; object-fit: cover; border-radius: 4px; }
.btn-add { background: #28a745; color: white; border: none; padding: .6rem 1rem; border-radius: 6px; }

/* Tracking */
.tracking-container { padding: 2rem; max-width: 800px; margin: auto; }
.search-box { display: flex; gap: 1rem; margin-bottom: 2rem; }
.search-box input { flex: 1; padding: .8rem; border: 1px solid #ddd; border-radius: 8px; }
.status-bar { height: 10px; background: #eee; border-radius: 5px; overflow: hidden; margin: 1rem 0; }
#progress { height: 100%; background: #28a745; width: 0%; transition: width 0.5s; }
#riwayat { padding-left: 1.5rem; }
.hidden { display: none; }

.checkout-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  padding: 2rem;
  max-width: 1200px;
  margin: auto;
}

.cart-section, .form-section {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.cart-section h2, .form-section h2 {
  margin-bottom: 1rem;
  color: #007bff;
}

#keranjangTable {
  width: 100%;
  margin: 1rem 0;
  border-collapse: collapse;
}

#keranjangTable th, #keranjangTable td {
  padding: .8rem;
  text-align: left;
  border-bottom: 1px solid #eee;
}

#keranjangTable th {
  background: #f8f9fa;
}

.btn-add {
  background: #28a745;
  color: white;
  border: none;
  padding: .6rem 1rem;
  border-radius: 6px;
  margin-bottom: 1rem;
}

.btn-hapus {
  background: #dc3545;
  color: white;
  border: none;
  padding: .3rem .6rem;
  border-radius: 4px;
  font-size: .8rem;
}

.total-section {
  text-align: right;
  font-size: 1.2rem;
  margin-top: 1rem;
  padding: .5rem 0;
  border-top: 2px solid #007bff;
}

.input-group {
  margin-bottom: 1rem;
}

.input-group label {
  display: block;
  margin-bottom: .5rem;
  font-weight: 600;
}

.input-group input,
.input-group textarea,
.input-group select {
  width: 100%;
  padding: .8rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
}

.btn-primary {
  background: #007bff;
  color: white;
  border: none;
  padding: .8rem 1.5rem;
  width: 100%;
  border-radius: 8px;
  font-size: 1.1rem;
  margin-top: 1rem;
}

/* Responsif */
@media (max-width: 768px) {
  .checkout-container {
    grid-template-columns: 1fr;
  }
}

/* History Page */
.history-container { padding: 2rem; max-width: 1000px; margin: auto; }
.search-filter { margin-bottom: 1.5rem; }
#searchInput { width: 100%; padding: .8rem; border: 1px solid #ddd; border-radius: 8px; font-size: 1rem; }
.empty-state { text-align: center; padding: 3rem; color: #666; }
.hidden { display: none; }
.status-sukses { background: #d4edda; color: #155724; padding: .2rem .6rem; border-radius: 4px; font-size: .8rem; }

/* Modal Detail */
#detailContent { line-height: 1.8; }
#detailContent table { width: 100%; margin-top: 1rem; }
#detailContent th { text-align: left; background: #f8f9fa; }

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #666;
  background: #f8f9fa;
  border-radius: 12px;
  margin: 2rem auto;
  max-width: 600px;
}

#tabelHistory {
  width: 100%;
  border-collapse: collapse;
  margin-top: 1rem;
}

#tabelHistory th, #tabelHistory td {
  padding: 1rem;
  border-bottom: 1px solid #eee;
  text-align: left;
}

#tabelHistory th {
  background: #007bff;
  color: white;
}

.btn-small {
  background: #28a745;
  color: white;
  border: none;
  padding: .4rem .8rem;
  border-radius: 6px;
  font-size: .9rem;
  cursor: pointer;
}

.hidden { display: none; }
```

## data.js
```
var dataPengguna = [
    {
        id: 1,
        nama: "Rina Wulandari",
        email: "rina@gmail.com",
        password: "rina123",
        role: "User",
    },
    {
        id: 2,
        nama: "Agus Pranoto",
        email: "agus@gmail.com",
        password: "agus123",
        role: "User",
    },
    {
        id: 3,
        nama: "Siti Marlina",
        email: "siti@gmail.com",
        password: "siti123",
        role: "Admin",
    }
];

var dataKatalogBuku = [
    {
        kodeBarang: "ASIP4301",
        namaBarang: "Pengantar Ilmu Komunikasi",
        jenisBarang: "Buku Ajar",
        edisi: "2",
        stok: 548,
        harga: "Rp 180.000",
        cover: "asset/pengantar_komunikasi.jpg"
    },
    {
        kodeBarang: "EKMA4002",
        namaBarang: "Manajemen Keuangan",
        jenisBarang: "Buku Ajar",
        edisi: "3",
        stok: 392,
        harga: "Rp 220.000",
        cover: 'asset/manajemen_keuangan.jpg'
    },
    {
        kodeBarang: "EKMA4310",
        namaBarang: "Kepemimpinan",
        jenisBarang: "Buku Ajar",
        edisi: "1",
        stok: 278,
        harga: "Rp 150.000",
        cover: "asset/kepemimpinan.jpg"
    },
    {
        kodeBarang: "BIOL4211",
        namaBarang: "Mikrobiologi Dasar",
        jenisBarang: "Buku Ajar",
        edisi: "2",
        stok: 165,
        harga: "Rp 200.000",
        cover: "asset/mikrobiologi.jpg"
    },
    {
        kodeBarang: "PAUD4401",
        namaBarang: "Perkembangan Anak Usia Dini",
        jenisBarang: "Buku Ajar",
        edisi: "4",
        stok: 204,
        harga: "Rp 250.000",
        cover: "asset/paud_perkembangan.jpg"
    }
];

var dataTracking = {
    "20230012": {
        nomorDO: "20230012",
        nama: "Rina Wulandari",
        status: "Dalam Perjalanan",
        ekspedisi: "JNE",
        tanggalKirim: "2025-08-25",
        paket: "0JKT01",
        total: "Rp 180.000",
        perjalanan: [
            {
                waktu: "2025-08-25 10:12:20",
                keterangan: "Penerimaan di Loket: TANGERANG SELATAN. Pengirim: Universitas Terbuka"
            },
            {
                waktu: "2025-08 25 14:07:56",
                keterangan: "Tiba di Hub: TANGERANG SELATAN"
            },
            {
                waktu: "2025-08-25 10:12:20",
                keterangan: "Diteruskan ke Kantor Jakarta Selatan"
            }
        ]
    },
    "20230013": {
        nomorDO: "20230013",
        nama: "Agus Pranoto",
        status: "Dikirim",
        ekspedisi: "Pos Indonesia",
        tanggalKirim: "2025-08-25",
        paket: "0UPBJJBDG",
        total: "Rp 220.000",
        perjalanan: [
            {
                waktu: "2025-08-25 10:12:20",
                keterangan: "Penerimaan di Loket: TANGERANG SELATAN. Pengirim: Universitas Terbuka"
            },
            {
                waktu: "2025-08-25 14:07:56",
                keterangan: "Tiba di Hub: TANGERANG SELATAN"
            },      
            {
                waktu: "2025-08-25 16:30:10",
                keterangan: "Diteruskan ke Kantor Kota Bandung"
            },
            {
                waktu: "2025-08-26 12:15:33",
                keterangan: "Tiba di Hub: Kota BANDUNG"
            },
            {
                waktu: "2025-08-26 15:06:12",
                keterangan: "Proses antar ke Cimahi"
            },
            {
                waktu: "2025-08-26 20:00:00",
                keterangan: "Selesai Antar. Penerima: Agus Pranoto"
            }
        ]
    }
};

// === DATA LAPORAN PEMESANAN (MANUAL - SESUAI SOAL UTS) ===
var dataLaporanPemesanan = [
  {
    id: "PO1730921000001",
    tanggal: "07/11/2025",
    waktu: "01:15:00",
    pemesan: {
      nama: "Budi Santoso",
      email: "budi@gmail.com",
      hp: "08111222333",
      alamat: "Jl. Merdeka No. 45, Yogyakarta",
      pembayaran: "Transfer Bank"
    },
    items: [
      { kode: "EKMA4310", nama: "Kepemimpinan", jumlah: "1", subtotal: "Rp 150.000" },
      { kode: "PAUD4401", nama: "Perkembangan Anak Usia Dini", jumlah: "1", subtotal: "Rp 250.000" }
    ],
    total: 400000
  },
  {
    id: "PO1730921000002",
    tanggal: "07/11/2025",
    waktu: "00:30:00",
    pemesan: {
      nama: "Ani Lestari",
      email: "ani@gmail.com",
      hp: "08555666777",
      alamat: "Jl. Diponegoro No. 12, Semarang",
      pembayaran: "E-Wallet"
    },
    items: [
      { kode: "EKMA4310", nama: "Kepemimpinan", jumlah: "2", subtotal: "Rp 300.000" }
    ],
    total: 300000
  },
  {
    id: "PO1730921000003",
    tanggal: "07/11/2025",
    waktu: "00:40:00",
    pemesan: {
      nama: "Rina",
      email: "rina@gmail.com",
      hp: "08555534777",
      alamat: "paviliun",
      pembayaran: "COD"
    },
    items: [
      { kode: "ASIP4301", nama: "Pengantar Ilmu Komunikasi", jumlah: "1", subtotal: "Rp 180.000" }
    ],
    total: 180000
  }
];
```

## script.js
```
// === UTILS ===
const getGreeting = () => {
  const hour = new Date().getHours();
  if (hour < 12) return "🌅 Selamat Pagi!";
  if (hour < 15) return "☀️ Selamat Siang!";
  if (hour < 18) return "🌇 Selamat Sore!";
  return "🌙 Selamat Malam!";
};

const logout = () => {
  localStorage.removeItem('user');
  window.location.href = 'login.html';
};

// === LOGIN ===
if (document.getElementById('loginForm')) {
  document.getElementById('loginForm').addEventListener('submit', e => {
    e.preventDefault();
    const email = document.getElementById('email').value;
    const password = document.getElementById('password').value;

    const user = dataPengguna.find(u => u.email === email && u.password === password);
    if (user) {
      localStorage.setItem('user', JSON.stringify(user));
      window.location.href = 'dashboard.html';
    } else {
      alert('Email/password yang anda masukkan salah');
    }
  });

  // Modal
  document.getElementById('lupaPassword').onclick = () => openModal('modalLupa');
  document.getElementById('daftar').onclick = () => openModal('modalDaftar');
  document.querySelectorAll('.close').forEach(el => el.onclick = closeModal);
  window.onclick = e => { if (e.target.classList.contains('modal')) closeModal(); };
}

const openModal = id => document.getElementById(id).style.display = 'flex';
const closeModal = () => document.querySelectorAll('.modal').forEach(m => m.style.display = 'none');

// === KATALOG ===
function renderKatalog() {
  const tbody = document.getElementById('dataBody');
  if (!tbody) return;
  tbody.innerHTML = dataKatalogBuku.map(b => `
    <tr>
      <td><img src="${b.cover}" alt="${b.namaBarang}"></td>
      <td>${b.kodeBarang}</td>
      <td>${b.namaBarang}</td>
      <td>${b.jenisBarang}</td>
      <td>${b.edisi}</td>
      <td>${b.stok}</td>
      <td>${b.harga}</td>
    </tr>
  `).join('');
}

function tambahBaris() {
  const kode = prompt("Kode Barang:");
  const nama = prompt("Nama Buku:");
  const jenis = prompt("Jenis:");
  const edisi = prompt("Edisi:");
  const stok = prompt("Stok:");
  const harga = prompt("Harga:");
  const cover = prompt("Path Cover (img/xxx.jpg):");

  if (kode && nama) {
    dataKatalogBuku.push({ kodeBarang: kode, namaBarang: nama, jenisBarang: jenis, edisi, stok: +stok, harga, cover });
    renderKatalog();
  }
}

// === TRACKING ===
function cariTracking() {
  const nomor = document.getElementById('nomorDO').value.trim();
  const data = dataTracking[nomor];
  const hasil = document.getElementById('hasilTracking');

  if (!data) {
    alert("Nomor DO tidak ditemukan!");
    return;
  }

  document.getElementById('namaPemesan').textContent = data.nama;
  document.getElementById('status').textContent = data.status;
  document.getElementById('ekspedisi').textContent = data.ekspedisi;
  document.getElementById('tanggal').textContent = data.tanggalKirim;
  document.getElementById('paket').textContent = data.paket;
  document.getElementById('total').textContent = data.total;

  const progress = data.status === "Dikirim" ? 100 : data.status === "Dalam Perjalanan" ? 60 : 30;
  document.getElementById('progress').style.width = progress + '%';

  const riwayat = document.getElementById('riwayat');
  riwayat.innerHTML = data.perjalanan.map(p => `<li><strong>${p.waktu}</strong><br>${p.keterangan}</li>`).join('');

  hasil.classList.remove('hidden');
}

// === CHECKOUT ===
if (document.getElementById('formCheckout')) {
  document.getElementById('formCheckout').onsubmit = e => {
    e.preventDefault();
    alert("Pesanan berhasil diproses! Nomor DO: 2023001" + Math.floor(Math.random()*100));
    window.location.href = 'dashboard.html';
  };
}

function tambahKeKeranjang() {
  const tbody = document.querySelector('#keranjangTable tbody');
  const row = document.createElement('tr');
  row.innerHTML = `
    <td><select>${dataKatalogBuku.map(b => `<option>${b.namaBarang}</option>`).join('')}</select></td>
    <td><input type="number" value="1" min="1" style="width:60px"></td>
    <td>Rp 180.000</td>
    <td><button onclick="this.parentElement.parentElement.remove()" style="background:#dc3545;color:white;border:none;padding:.3rem .6rem;border-radius:4px;">Hapus</button></td>
  `;
  tbody.appendChild(row);
}

function lihatLaporan() {
  if (!dataLaporanPemesanan || dataLaporanPemesanan.length === 0) {
    alert("Belum ada data pemesanan.");
    return;
  }

  let report = "LAPORAN PEMESANAN\n\n";
  dataLaporanPemesanan.forEach(p => {
    report += `ID: ${p.id}\n`;
    report += `Tanggal: ${p.tanggal}\n`;
    report += `Nama: ${p.pemesan.nama}\n`;
    report += `Total Item: ${p.items.length}\n`;
    report += `Total Harga: Rp ${p.total.toLocaleString('id-ID')}\n\n`;
  });

  alert(report);
}

// === HISTORY TRANSAKSI ===
function renderHistory() {
  const tbody = document.querySelector('#tabelHistory tbody');
  const empty = document.getElementById('emptyState');
  const table = document.getElementById('tabelHistory');

  if (!dataLaporanPemesanan || dataLaporanPemesanan.length === 0) {
    empty.classList.remove('hidden');
    table.classList.add('hidden');
    return;
  }

  empty.classList.add('hidden');
  table.classList.remove('hidden');

  // Urutkan dari terbaru
  const sorted = [...dataLaporanPemesanan].sort((a, b) => new Date(b.tanggal) - new Date(a.tanggal));

  tbody.innerHTML = sorted.map((p, i) => `
    <tr>
      <td><strong>${p.id}</strong></td>
      <td>${p.tanggal}</td>
      <td>${p.pemesan.nama}<br><small>${p.pemesan.email}</small></td>
      <td>${p.items.length} item</td>
      <td><strong>Rp ${p.total.toLocaleString('id-ID')}</strong></td>
      <td>
        <button onclick="lihatDetail(${i})" class="btn-small">Lihat</button>
      </td>
    </tr>
  `).join('');
}

function lihatDetail(index) {
  const p = [...dataLaporanPemesanan].sort((a, b) => new Date(b.tanggal) - new Date(a.tanggal))[index];
  const items = p.items.map(item => `
    <tr>
      <td>${item.nama}</td>
      <td>${item.jumlah}</td>
      <td>${item.subtotal}</td>
    </tr>
  `).join('');

  document.getElementById('detailContent').innerHTML = `
    <p><strong>ID:</strong> ${p.id}</p>
    <p><strong>Tanggal:</strong> ${p.tanggal}</p>
    <p><strong>Pemesan:</strong> ${p.pemesan.nama}</p>
    <p><strong>Email:</strong> ${p.pemesan.email}</p>
    <p><strong>HP:</strong> ${p.pemesan.hp}</p>
    <p><strong>Alamat:</strong> ${p.pemesan.alamat}</p>
    <p><strong>Pembayaran:</strong> ${p.pemesan.pembayaran}</p>
    <hr>
    <h3>Daftar Buku:</h3>
    <table>
      <thead><tr><th>Buku</th><th>Jumlah</th><th>Subtotal</th></tr></thead>
      <tbody>${items}</tbody>
    </table>
    <p style="margin-top:1rem"><strong>Total: Rp ${p.total.toLocaleString('id-ID')}</strong></p>
  `;

  openModal('modalDetail');
}

function filterHistory() {
  const query = document.getElementById('searchInput').value.toLowerCase();
  const rows = document.querySelectorAll('#tabelHistory tbody tr');
  rows.forEach(row => {
    const text = row.textContent.toLowerCase();
    row.style.display = text.includes(query) ? '' : 'none';
  });
}
```

## checkout.html
```
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Checkout - Toko Buku Online</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header>
    <h1>Checkout Pemesanan</h1>
    <a href="dashboard.html" class="btn-back">Kembali</a>
  </header>

  <main class="checkout-container">
    <!-- KERANJANG -->
    <section class="cart-section">
      <h2>Keranjang Belanja</h2>
      <button onclick="tambahKeKeranjang()" class="btn-add">+ Tambah Buku</button>
      <table id="keranjangTable">
        <thead>
          <tr>
            <th>Buku</th>
            <th>Jumlah</th>
            <th>Harga</th>
            <th>Subtotal</th>
            <th>Aksi</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
      <div class="total-section">
        <strong>Total: <span id="totalHarga">Rp 0</span></strong>
      </div>
    </section>

    <!-- FORM PEMESAN -->
    <section class="form-section">
      <h2>Informasi Pemesan</h2>
      <form id="formCheckout">
        <div class="input-group">
          <label>Nama Lengkap</label>
          <input type="text" name="nama" required />
        </div>
        <div class="input-group">
          <label>Email</label>
          <input type="email" name="email" required />
        </div>
        <div class="input-group">
          <label>No. HP</label>
          <input type="tel" name="hp" required />
        </div>
        <div class="input-group">
          <label>Alamat Lengkap</label>
          <textarea name="alamat" rows="3" required></textarea>
        </div>
        <div class="input-group">
          <label>Metode Pembayaran</label>
          <select name="pembayaran" required>
            <option value="">Pilih Metode</option>
            <option>Transfer Bank</option>
            <option>E-Wallet</option>
            <option>COD</option>
          </select>
        </div>
        <button type="submit" class="btn-primary">Proses Pesanan</button>
      </form>
    </section>
  </main>

  <script src="js/data.js"></script>
  <script src="js/script.js"></script>
  <script>
    // Tambah item ke keranjang
    function tambahKeKeranjang() {
      const tbody = document.querySelector('#keranjangTable tbody');
      const row = document.createElement('tr');
      row.innerHTML = `
        <td>
          <select class="buku-select" onchange="hitungSubtotal(this)">
            ${dataKatalogBuku.map(b => 
              `<option value="${b.kodeBarang}" data-harga="${b.harga.replace(/[^0-9]/g, '')}">
                ${b.namaBarang}
              </option>`
            ).join('')}
          </select>
        </td>
        <td><input type="number" class="jumlah" value="1" min="1" onchange="hitungSubtotal(this)" style="width:60px"></td>
        <td class="harga-satuan">Rp 0</td>
        <td class="subtotal">Rp 0</td>
        <td>
          <button type="button" onclick="hapusItem(this)" class="btn-hapus">Hapus</button>
        </td>
      `;
      tbody.appendChild(row);
      const select = row.querySelector('.buku-select');
      select.dispatchEvent(new Event('change'));
    }

    function hitungSubtotal(el) {
      const row = el.closest('tr');
      const harga = parseInt(row.querySelector('.buku-select').selectedOptions[0].dataset.harga);
      const jumlah = parseInt(row.querySelector('.jumlah').value) || 0;
      const subtotal = harga * jumlah;

      row.querySelector('.harga-satuan').textContent = `Rp ${harga.toLocaleString('id-ID')}`;
      row.querySelector('.subtotal').textContent = `Rp ${subtotal.toLocaleString('id-ID')}`;
      hitungTotal();
    }

    function hapusItem(btn) {
      btn.closest('tr').remove();
      hitungTotal();
    }

    function hitungTotal() {
      let total = 0;
      document.querySelectorAll('.subtotal').forEach(el => {
        total += parseInt(el.textContent.replace(/[^0-9]/g, '')) || 0;
      });
      document.getElementById('totalHarga').textContent = `Rp ${total.toLocaleString('id-ID')}`;
    }

    // Proses pesanan → OTOMATIS MASUK data.js
    document.getElementById('formCheckout').onsubmit = function(e) {
      e.preventDefault();

      const pemesan = {
        nama: this.nama.value,
        email: this.email.value,
        hp: this.hp.value,
        alamat: this.alamat.value,
        pembayaran: this.pembayaran.value
      };

      const items = [];
      let total = 0;
      document.querySelectorAll('#keranjangTable tbody tr').forEach(row => {
        const select = row.querySelector('.buku-select');
        const jumlah = row.querySelector('.jumlah').value;
        const subtotal = parseInt(row.querySelector('.subtotal').textContent.replace(/[^0-9]/g, ''));
        items.push({
          kode: select.value,
          nama: select.selectedOptions[0].text,
          jumlah: jumlah,
          subtotal: `Rp ${subtotal.toLocaleString('id-ID')}`
        });
        total += subtotal;
      });

      if (items.length === 0) {
        alert("Keranjang kosong! Tambahkan buku terlebih dahulu.");
        return;
      }

      const id = "PO" + Date.now();
      dataLaporanPemesanan.push({
        id: id,
        tanggal: new Date().toLocaleDateString('id-ID'),
        waktu: new Date().toLocaleTimeString('id-ID'),
        pemesan: pemesan,
        items: items,
        total: total
      });

      alert(`Pesanan berhasil!\nID: ${id}\nTotal: Rp ${total.toLocaleString('id-ID')}\n\nLihat di History Transaksi!`);
      this.reset();
      document.querySelector('#keranjangTable tbody').innerHTML = '';
      document.getElementById('totalHarga').textContent = 'Rp 0';
    };
  </script>
</body>
</html>
```

## dashboard.html
```
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Checkout - Toko Buku Online</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header>
    <h1>Checkout Pemesanan</h1>
    <a href="dashboard.html" class="btn-back">Kembali</a>
  </header>

  <main class="checkout-container">
    <!-- KERANJANG -->
    <section class="cart-section">
      <h2>Keranjang Belanja</h2>
      <button onclick="tambahKeKeranjang()" class="btn-add">+ Tambah Buku</button>
      <table id="keranjangTable">
        <thead>
          <tr>
            <th>Buku</th>
            <th>Jumlah</th>
            <th>Harga</th>
            <th>Subtotal</th>
            <th>Aksi</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
      <div class="total-section">
        <strong>Total: <span id="totalHarga">Rp 0</span></strong>
      </div>
    </section>

    <!-- FORM PEMESAN -->
    <section class="form-section">
      <h2>Informasi Pemesan</h2>
      <form id="formCheckout">
        <div class="input-group">
          <label>Nama Lengkap</label>
          <input type="text" name="nama" required />
        </div>
        <div class="input-group">
          <label>Email</label>
          <input type="email" name="email" required />
        </div>
        <div class="input-group">
          <label>No. HP</label>
          <input type="tel" name="hp" required />
        </div>
        <div class="input-group">
          <label>Alamat Lengkap</label>
          <textarea name="alamat" rows="3" required></textarea>
        </div>
        <div class="input-group">
          <label>Metode Pembayaran</label>
          <select name="pembayaran" required>
            <option value="">Pilih Metode</option>
            <option>Transfer Bank</option>
            <option>E-Wallet</option>
            <option>COD</option>
          </select>
        </div>
        <button type="submit" class="btn-primary">Proses Pesanan</button>
      </form>
    </section>
  </main>

  <script src="js/data.js"></script>
  <script src="js/script.js"></script>
  <script>
    // Tambah item ke keranjang
    function tambahKeKeranjang() {
      const tbody = document.querySelector('#keranjangTable tbody');
      const row = document.createElement('tr');
      row.innerHTML = `
        <td>
          <select class="buku-select" onchange="hitungSubtotal(this)">
            ${dataKatalogBuku.map(b => 
              `<option value="${b.kodeBarang}" data-harga="${b.harga.replace(/[^0-9]/g, '')}">
                ${b.namaBarang}
              </option>`
            ).join('')}
          </select>
        </td>
        <td><input type="number" class="jumlah" value="1" min="1" onchange="hitungSubtotal(this)" style="width:60px"></td>
        <td class="harga-satuan">Rp 0</td>
        <td class="subtotal">Rp 0</td>
        <td>
          <button type="button" onclick="hapusItem(this)" class="btn-hapus">Hapus</button>
        </td>
      `;
      tbody.appendChild(row);
      const select = row.querySelector('.buku-select');
      select.dispatchEvent(new Event('change'));
    }

    function hitungSubtotal(el) {
      const row = el.closest('tr');
      const harga = parseInt(row.querySelector('.buku-select').selectedOptions[0].dataset.harga);
      const jumlah = parseInt(row.querySelector('.jumlah').value) || 0;
      const subtotal = harga * jumlah;

      row.querySelector('.harga-satuan').textContent = `Rp ${harga.toLocaleString('id-ID')}`;
      row.querySelector('.subtotal').textContent = `Rp ${subtotal.toLocaleString('id-ID')}`;
      hitungTotal();
    }

    function hapusItem(btn) {
      btn.closest('tr').remove();
      hitungTotal();
    }

    function hitungTotal() {
      let total = 0;
      document.querySelectorAll('.subtotal').forEach(el => {
        total += parseInt(el.textContent.replace(/[^0-9]/g, '')) || 0;
      });
      document.getElementById('totalHarga').textContent = `Rp ${total.toLocaleString('id-ID')}`;
    }

    // Proses pesanan → OTOMATIS MASUK data.js
    document.getElementById('formCheckout').onsubmit = function(e) {
      e.preventDefault();

      const pemesan = {
        nama: this.nama.value,
        email: this.email.value,
        hp: this.hp.value,
        alamat: this.alamat.value,
        pembayaran: this.pembayaran.value
      };

      const items = [];
      let total = 0;
      document.querySelectorAll('#keranjangTable tbody tr').forEach(row => {
        const select = row.querySelector('.buku-select');
        const jumlah = row.querySelector('.jumlah').value;
        const subtotal = parseInt(row.querySelector('.subtotal').textContent.replace(/[^0-9]/g, ''));
        items.push({
          kode: select.value,
          nama: select.selectedOptions[0].text,
          jumlah: jumlah,
          subtotal: `Rp ${subtotal.toLocaleString('id-ID')}`
        });
        total += subtotal;
      });

      if (items.length === 0) {
        alert("Keranjang kosong! Tambahkan buku terlebih dahulu.");
        return;
      }

      const id = "PO" + Date.now();
      dataLaporanPemesanan.push({
        id: id,
        tanggal: new Date().toLocaleDateString('id-ID'),
        waktu: new Date().toLocaleTimeString('id-ID'),
        pemesan: pemesan,
        items: items,
        total: total
      });

      alert(`Pesanan berhasil!\nID: ${id}\nTotal: Rp ${total.toLocaleString('id-ID')}\n\nLihat di History Transaksi!`);
      this.reset();
      document.querySelector('#keranjangTable tbody').innerHTML = '';
      document.getElementById('totalHarga').textContent = 'Rp 0';
    };
  </script>
</body>
</html>
```

## history.html
```
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>History Transaksi</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header>
    <h1>History Transaksi</h1>
    <a href="dashboard.html" class="btn-back">Kembali</a>
  </header>

  <main class="history-container">
    <div id="emptyState" class="empty-state">
      <p>Belum ada transaksi. <a href="checkout.html">Buat pesanan baru</a>.</p>
    </div>

    <table id="tabelHistory" class="hidden">
      <thead>
        <tr>
          <th>ID Pesanan</th>
          <th>Tanggal & Waktu</th>
          <th>Pemesan</th>
          <th>Jumlah Item</th>
          <th>Total</th>
          <th>Aksi</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </main>

  <!-- LOAD DATA DULU! -->
  <script src="js/data.js"></script>
  <script>
    // Render history
    function renderHistory() {
      const tbody = document.querySelector('#tabelHistory tbody');
      const empty = document.getElementById('emptyState');
      const table = document.getElementById('tabelHistory');

      if (!dataLaporanPemesanan || dataLaporanPemesanan.length === 0) {
        empty.classList.remove('hidden');
        table.classList.add('hidden');
        return;
      }

      empty.classList.add('hidden');
      table.classList.remove('hidden');

      // Urutkan dari terbaru
      const sorted = [...dataLaporanPemesanan].sort((a, b) => 
        new Date(b.tanggal + ' ' + b.waktu) - new Date(a.tanggal + ' ' + a.waktu)
      );

      tbody.innerHTML = sorted.map(p => `
        <tr>
          <td><strong>${p.id}</strong></td>
          <td>${p.tanggal}<br><small>${p.waktu}</small></td>
          <td>${p.pemesan.nama}<br><small>${p.pemesan.email}</small></td>
          <td>${p.items.length} item</td>
          <td><strong>Rp ${p.total.toLocaleString('id-ID')}</strong></td>
          <td><button onclick="lihatDetail('${p.id}')" class="btn-small">Lihat</button></td>
        </tr>
      `).join('');
    }

    function lihatDetail(id) {
      const p = dataLaporanPemesanan.find(x => x.id === id);
      if (!p) return;
      let items = p.items.map(i => `${i.nama} × ${i.jumlah} = ${i.subtotal}`).join('\n');
      alert(`DETAIL PESANAN\n\nID: ${p.id}\nTanggal: ${p.tanggal} ${p.waktu}\nPemesan: ${p.pemesan.nama}\nEmail: ${p.pemesan.email}\nHP: ${p.pemesan.hp}\nAlamat: ${p.pemesan.alamat}\nPembayaran: ${p.pemesan.pembayaran}\n\nDAFTAR BUKU:\n${items}\n\nTOTAL: Rp ${p.total.toLocaleString('id-ID')}`);
    }

    // JALANKAN OTOMATIS
    renderHistory();
  </script>
</body>
</html>
```

## index.html
```
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Redirecting...</title>
  <script>window.location.href = 'login.html';</script>
</head>
<body></body>
</html>
```

## login.html
```
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Login - Toko Buku Online</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body class="login-page">
  <main class="login-container">
    <section class="login-card">
      <img src="asset/logo.jpg" alt="Logo" class="logo" />
      <h1>Masuk ke Akun</h1>
      <form id="loginForm">
        <div class="input-group">
          <label for="email">Email</label>
          <input type="email" id="email" required placeholder="contoh@gmail.com" />
        </div>
        <div class="input-group">
          <label for="password">Password</label>
          <input type="password" id="password" required placeholder="••••••••" />
        </div>
        <button type="submit" class="btn-primary">Login</button>
      </form>
      <div class="links">
        <a href="#" id="lupaPassword">Lupa Password?</a>
        <a href="#" id="daftar">Daftar</a>
      </div>
    </section>
  </main>

  <!-- Modal Lupa Password -->
  <div id="modalLupa" class="modal">
    <div class="modal-content">
      <span class="close">×</span>
      <h2>Lupa Password</h2>
      <p>Masukkan email Anda untuk reset password.</p>
      <input type="email" placeholder="email@contoh.com" id="resetEmail" />
      <button class="btn-primary" onclick="alert('Link reset telah dikirim ke email!')">Kirim</button>
    </div>
  </div>

  <!-- Modal Daftar -->
  <div id="modalDaftar" class="modal">
    <div class="modal-content">
      <span class="close">×</span>
      <h2>Daftar Akun Baru</h2>
      <input type="text" placeholder="Nama Lengkap" />
      <input type="email" placeholder="Email" />
      <input type="password" placeholder="Password" />
      <button class="btn-primary" onclick="alert('Pendaftaran berhasil! Silakan login.')">Daftar</button>
    </div>
  </div>

  <script src="js/data.js"></script>
  <script src="js/script.js"></script>
</body>
</html>
```

## stock.html
```
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Katalog Buku</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header>
    <h1>Katalog Buku</h1>
    <a href="dashboard.html" class="btn-back">Kembali</a>
  </header>

  <main>
    <button onclick="tambahBaris()" class="btn-add">+ Tambah Buku Baru</button>
    <table id="tabelKatalog">
      <thead>
        <tr>
          <th>Cover</th>
          <th>Kode</th>
          <th>Nama Buku</th>
          <th>Jenis</th>
          <th>Edisi</th>
          <th>Stok</th>
          <th>Harga</th>
        </tr>
      </thead>
      <tbody id="dataBody"></tbody>
    </table>
  </main>

  <script src="js/data.js"></script>
  <script src="js/script.js"></script>
  <script>
    renderKatalog();
  </script>
</body>
</html>
```

## tracking.html
```
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Tracking Pengiriman</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header>
    <h1>Tracking Pengiriman</h1>
    <a href="dashboard.html" class="btn-back">Kembali</a>
  </header>

  <main class="tracking-container">
    <div class="search-box">
      <input type="text" id="nomorDO" placeholder="Masukkan Nomor Delivery Order" />
      <button onclick="cariTracking()" class="btn-primary">Cari</button>
    </div>

    <div id="hasilTracking" class="hidden">
      <h2>Status Pengiriman</h2>
      <div class="status-bar">
        <div id="progress"></div>
      </div>
      <p><strong>Nama:</strong> <span id="namaPemesan"></span></p>
      <p><strong>Status:</strong> <span id="status"></span></p>
      <p><strong>Ekspedisi:</strong> <span id="ekspedisi"></span> | <strong>Tanggal Kirim:</strong> <span id="tanggal"></span></p>
      <p><strong>Paket:</strong> <span id="paket"></span> | <strong>Total:</strong> <span id="total"></span></p>

      <h3>Riwayat Perjalanan</h3>
      <ol id="riwayat"></ol>
    </div>
  </main>

  <script src="js/data.js"></script>
  <script src="js/script.js"></script>
</body>
</html>
```

## asset
![kepemimpinan](https://github.com/user-attachments/assets/317e1f6c-802b-4849-9b72-1b71ef8a804f)

![logo](https://github.com/user-attachments/assets/ad29c63d-4c89-4a7a-99ad-b32cc37841a5)

![manajemen_keuangan](https://github.com/user-attachments/assets/a4425101-c494-4f4d-9e99-b73aaf140677)

![mikrobiologi](https://github.com/user-attachments/assets/7e4df256-765c-4ff4-a5cf-e2ad9ea436c6)

![paud_perkembangan](https://github.com/user-attachments/assets/43f0ad84-c9b2-4c30-8a52-64fbb915b40e)

![pengantar_komunikasi](https://github.com/user-attachments/assets/fda33d2f-6251-4bb9-8b69-3072dbf95ac6)


