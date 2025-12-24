<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bitter Sweet by Najla</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Poppins', sans-serif;
      background: #fff7fb;
      color: #4a2c3a;
      line-height: 1.6;
    }
    header {
      background: linear-gradient(135deg, #f6c1d1, #f9dbe6);
      padding: 30px 20px;
      text-align: center;
    }
    header h1 { font-size: 2.5rem; }
    header p { font-size: 1.1rem; margin-top: 10px; }

    nav {
      background: #f3a9c0;
      display: flex;
      justify-content: center;
      gap: 25px;
      padding: 12px;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: 600;
    }
    nav a:hover { text-decoration: underline; }

    section { padding: 50px 20px; max-width: 1200px; margin: auto; }
    section h2 {
      text-align: center;
      margin-bottom: 30px;
      font-size: 2rem;
      color: #b63b6a;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }
    .card {
      background: #ffffff;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.08);
      overflow: hidden;
      transition: transform 0.3s;
    }
    .card:hover { transform: translateY(-5px); }
    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }
    .card-body { padding: 20px; }
    .card-body h3 { margin-bottom: 8px; }
    .price { color: #d14c7b; font-weight: 700; }
    .rating { color: #f5a623; margin: 5px 0; }

    .btn {
      display: inline-block;
      background: #d14c7b;
      color: white;
      padding: 10px 18px;
      border-radius: 25px;
      text-decoration: none;
      margin-top: 10px;
    }
    .btn:hover { background: #b63b6a; }

    .review-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }
    .review {
      background: white;
      padding: 20px;
      border-radius: 18px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.08);
    }
    .review img {
      width: 50px;
      height: 50px;
      border-radius: 50%;
      object-fit: cover;
      margin-bottom: 10px;
    }

    .order-box {
      background: #fde7ef;
      padding: 30px;
      border-radius: 25px;
      text-align: center;
    }
    .order-box input, .order-box select {
      width: 100%;
      max-width: 400px;
      padding: 12px;
      margin: 10px auto;
      border-radius: 12px;
      border: 1px solid #f3a9c0;
    }

    footer {
      background: #f3a9c0;
      color: white;
      text-align: center;
      padding: 25px 15px;
      margin-top: 50px;
    }

    footer a { color: white; text-decoration: underline; }
  </style>
</head>
<body>

<header>
  <h1>Bitter Sweet by Najla</h1>
  <p>Dessert Premium dengan Cita Rasa Manis & Elegan</p>
</header>

<nav>
  <a href="#menu">Menu</a>
  <a href="#ulasan">Ulasan</a>
  <a href="#order">Order</a>
  <a href="#kontak">Kontak</a>
</nav>

<section id="menu">
  <h2>Menu Dessert</h2>
  <div class="menu-grid">

  <!-- MENU 1 -->
  <div class="card">
    <img src="https://picsum.photos/seed/belgium-dessert/800/600" alt="Dessert Box Belgium" loading="lazy">
    <div class="card-body">
      <h3>Dessert Box Belgium</h3>
      <div class="rating">★★★★★</div>
      <p class="price">Rp 75.000</p>
      <a href="#order" class="btn" onclick="setMenu('Dessert Box Belgium')">Order</a>
    </div>
  </div>

  <!-- MENU 2 -->
  <div class="card">
    <img src="https://picsum.photos/seed/turkish-dessert/800/600" alt="Dessert Box Turkish" loading="lazy">
    <div class="card-body">
      <h3>Dessert Box Turkish</h3>
      <div class="rating">★★★★★</div>
      <p class="price">Rp 75.000</p>
      <a href="#order" class="btn" onclick="setMenu('Dessert Box Turkish')">Order</a>
    </div>
  </div>

  <!-- MENU 3 -->
  <div class="card">
    <img src="https://picsum.photos/seed/choco-heaven/800/600" alt="Choco Heaven" loading="lazy">
    <div class="card-body">
      <h3>Choco Heaven</h3>
      <div class="rating">★★★★★</div>
      <p class="price">Rp 75.000</p>
      <a href="#order" class="btn" onclick="setMenu('Choco Heaven')">Order</a>
    </div>
  </div>

  <!-- MENU 4 -->
  <div class="card">
    <img src="https://picsum.photos/seed/choco-cheese-caramel/800/600" alt="Choco Cheese Salted Caramel" loading="lazy">
    <div class="card-body">
      <h3>Choco Cheese Salted Caramel</h3>
      <div class="rating">★★★★★</div>
      <p class="price">Rp 75.000</p>
      <a href="#order" class="btn" onclick="setMenu('Choco Cheese Salted Caramel')">Order</a>
    </div>
  </div>

  <!-- MENU 5 -->
  <div class="card">
    <img src="https://picsum.photos/seed/lotus-dessert/800/600" alt="Lotus Dessert" loading="lazy">
    <div class="card-body">
      <h3>Lotus</h3>
      <div class="rating">★★★★☆</div>
      <p class="price">Rp 75.000</p>
      <a href="#order" class="btn" onclick="setMenu('Lotus')">Order</a>
    </div>
  </div>

  <!-- MENU 6 -->
  <div class="card">
    <img src="https://picsum.photos/seed/red-velvet/800/600" alt="Red Velvet" loading="lazy">
    <div class="card-body">
      <h3>Red Velvet</h3>
      <div class="rating">★★★★★ Chef Recommendation</div>
      <p class="price">Rp 75.000</p>
      <a href="#order" class="btn" onclick="setMenu('Red Velvet')">Order</a>
    </div>
  </div>

</div>
</section>

<script>
function setMenu(menu) {
  document.getElementById('menuSelect').value = menu;
}

function submitOrder() {
  const inputs = document.querySelectorAll('.order-box input, .order-box select');
  const nama = inputs[0].value;
  const menu = document.getElementById('menuSelect').value;
  const jumlah = inputs[2].value;

  if (!nama || !menu || !jumlah) {
    alert('Mohon lengkapi semua data pesanan 🙏');
    return;
  }

  const harga = 75000;
  const total = harga * jumlah;

  alert(
    'Pesanan Berhasil! 🎉

' +
    'Nama: ' + nama + '
' +
    'Menu: ' + menu + '
' +
    'Jumlah: ' + jumlah + '
' +
    'Total: Rp ' + total.toLocaleString('id-ID') + '

' +
    'Terima kasih sudah order di Bitter Sweet by Najla 💖'
  );
}
</script>

<section id="ulasan">
  <h2>Ulasan Pelanggan</h2>
  <div class="review-grid">
    <div class="review">
      <img src="https://randomuser.me/api/portraits/women/45.jpg" alt="Ulasan Pelanggan">
      <div class="rating">★★★★★</div>
      <p>Dessert box-nya enak banget, cokelatnya kerasa premium dan nggak eneg.</p>
    </div>

    <div class="review">
      <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Ulasan Pelanggan">
      <div class="rating">★★★★★</div>
      <p>Packaging cantik, rasanya konsisten. Cocok buat hadiah.</p>
    </div>

    <div class="review">
      <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Ulasan Pelanggan">
      <div class="rating">★★★★☆</div>
      <p>Manisnya pas dan teksturnya lembut. Pasti order lagi.</p>
    </div>
  </div>
</section>

<section id="order">
  <h2>Order via Website</h2>
  <div class="order-box">
    <p>Isi form di bawah untuk melakukan pemesanan</p>
    <input type="text" id="nama" placeholder="Nama Lengkap" />
    <input type="text" id="wa" placeholder="Nomor WhatsApp" />

    <select id="menuSelect">
      <option value="">Pilih Menu</option>
      <option>Dessert Box Belgium</option>
      <option>Dessert Box Turkish</option>
      <option>Choco Cheese Salted Caramel</option>
      <option>Choco Heaven</option>
      <option>Lotus</option>
      <option>Red Velvet</option>
    </select>

    <input type="number" id="jumlah" placeholder="Jumlah" />
    <input type="text" id="alamat" placeholder="Alamat Pengiriman" />
    <textarea id="catatan" placeholder="Catatan (opsional)" style="width:100%;max-width:400px;padding:12px;border-radius:12px;border:1px solid #f3a9c0;margin-top:10px;"></textarea>
    <br><br>
    <button class="btn" onclick="submitOrder()">Kirim Pesanan</button>
  </div>
</section>

<section id="kontak">
  <h2>Kontak Kami</h2>
  <p style="text-align:center;">
    WhatsApp: <strong>08xxxxxxxxxx</strong><br>
    Instagram: <a href="#">@bittersweetbynajla</a><br>
    Email: bittersweet@email.com
  </p>
</section>

<footer>
  <p>© 2025 Bitter Sweet by Najla | Dessert Premium Indonesia</p>
</footer>

</body>
</html>

