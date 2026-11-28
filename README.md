
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080808">
<title>CreatorPro - Program Kreator</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
html{scroll-behavior:smooth}
body{background:#080808;color:white;line-height:1.6}
:root{--red:#ff3155;--muted:#aaa;--panel:#151515}

header{
 position:sticky;top:0;z-index:10;
 padding:17px 7%;background:#0b0b0bf5;
 border-bottom:1px solid #292929;
 display:flex;justify-content:space-between;
 align-items:center;gap:15px;
}
.logo{font-size:23px;font-weight:900;white-space:nowrap}
.logo span,footer span{color:var(--red)}
nav{display:flex;gap:18px}
nav a,.official a{
 color:#ddd;text-decoration:none;font-size:12px
}
nav a:hover,.official a:hover{color:var(--red)}
.official{display:flex;gap:13px;flex-wrap:wrap}
.header-btn{
 background:var(--red);color:white;padding:10px 15px;
 border-radius:8px;text-decoration:none;font-weight:bold;
 font-size:12px;white-space:nowrap
}

.hero{
 padding:95px 7%;text-align:center;
 background:radial-gradient(ellipse at 50% 0%,#4b1020,#16080c 40%,#080808 75%)
}
.tag{
 display:inline-block;border:1px solid #793044;
 background:#281019;color:#ff8297;border-radius:30px;
 padding:7px 17px;font-size:12px;margin-bottom:25px
}
.hero h1{font-size:clamp(38px,7vw,68px);line-height:1.12;margin-bottom:22px}
.hero h1 span,.highlight{color:var(--red)}
.hero p{max-width:680px;margin:auto;color:var(--muted)}
.buttons{display:flex;justify-content:center;gap:13px;flex-wrap:wrap;margin-top:32px}
.btn{
 display:inline-block;padding:14px 23px;border-radius:9px;
 text-decoration:none;font-weight:bold;transition:.2s
}
.primary{background:var(--red);color:white}
.primary:hover{background:#d91d40;transform:translateY(-3px)}
.outline{border:1px solid #555;color:white}
.outline:hover{border-color:var(--red)}
.note{margin-top:25px;color:#777;font-size:12px}

section{padding:75px 7%}
.heading{text-align:center;max-width:650px;margin:0 auto 42px}
.heading h2{font-size:clamp(27px,4vw,37px);margin-bottom:10px}
.heading p{color:var(--muted)}

.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:15px;max-width:850px;margin:auto}
.stat{text-align:center;background:#151515;border:1px solid #292929;border-radius:13px;padding:23px 12px}
.stat strong{display:block;color:var(--red);font-size:25px}
.stat span{color:#999;font-size:13px}

.dark{background:#101010}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.card{background:#191919;border:1px solid #303030;padding:27px;border-radius:15px;transition:.2s}
.card:hover{border-color:var(--red);transform:translateY(-3px)}
.icon{font-size:32px;margin-bottom:13px}
.card p,.step p,.benefit p{color:#999;font-size:14px;margin-top:8px}
.label{display:inline-block;margin-top:17px;padding:6px 10px;border-radius:6px;background:#32111b;color:#ff8297;font-size:12px}

.steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:20px}
.step{padding:25px;background:var(--panel);border-radius:13px;border:1px solid #292929}
.number{width:40px;height:40px;display:grid;place-items:center;border-radius:50%;background:var(--red);font-weight:bold;margin-bottom:17px}

.benefit{background:#191919;border-radius:12px;padding:25px}

.join{text-align:center;background:radial-gradient(circle at center,#39101c,#080808 70%)}
.join-box{max-width:680px;margin:auto;padding:42px 25px;background:#171717;border:1px solid #4b1b29;border-radius:18px}
.join-box h2{font-size:32px;margin-bottom:12px}
.join-box p{color:#aaa;margin-bottom:25px}

.faq{max-width:760px;margin:auto}
details{background:#171717;border:1px solid #292929;padding:19px;border-radius:10px;margin-bottom:12px}
summary{cursor:pointer;font-weight:bold}
details p{color:#999;font-size:14px;margin-top:13px}

/* LINK RESMI */
.official-section{
 background:#101010;
 border-top:1px solid #292929;
}
.official-grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(190px,1fr));
 gap:13px;
 max-width:850px;
 margin:auto;
}
.official-card{
 display:block;
 padding:17px;
 background:#191919;
 border:1px solid #333;
 border-radius:10px;
 text-decoration:none;
 color:white;
 transition:.2s;
}
.official-card:hover{
 border-color:var(--red);
 transform:translateY(-3px);
}
.official-card span{
 display:block;
 color:#999;
 font-size:12px;
 margin-top:5px;
}

/* TOMBOL VERIFIKASI */
.verify-button{
 display:inline-block;
 margin-top:18px;
 padding:14px 24px;
 background:#171717;
 border:1px solid var(--red);
 color:white;
 text-decoration:none;
 border-radius:9px;
 font-weight:bold;
}
.verify-button:hover{
 background:var(--red);
}

footer{text-align:center;padding:35px 7%;border-top:1px solid #292929;color:#777;font-size:13px}
.footer-links{
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 gap:18px;
 margin:20px 0;
}
.footer-links a{
 color:#aaa;
 text-decoration:none;
 font-size:12px;
}
.footer-links a:hover{color:var(--red)}

@media(max-width:1000px){
 .official{display:none}
}
@media(max-width:700px){
 header{padding:15px 5%}
 nav{display:none}
 .hero{padding:75px 6%}
 section{padding:60px 6%}
 .stats{gap:8px}
 .stat strong{font-size:20px}
 .stat span{font-size:11px}
 .join-box h2{font-size:27px}
}
</style>
</head>

<body>

<header>
 <div class="logo">CREATOR<span>PRO.</span></div>

 <nav>
  <a href="#program">Program</a>
  <a href="#komisi">Komisi</a>
  <a href="#cara-kerja">Cara Kerja</a>
  <a href="#faq">FAQ</a>
 </nav>

 <div class="official">
  <a href="https://www.tiktok.com/" target="_blank" rel="noopener">TikTok Resmi ↗</a>
  <a href="https://www.tiktok.com/creator-center" target="_blank" rel="noopener">Creator Center ↗</a>
  <a href="https://www.tiktok.com/shop" target="_blank" rel="noopener">TikTok Shop ↗</a>
  <a href="https://support.tiktok.com/" target="_blank" rel="noopener">Bantuan ↗</a>
 </div>

 <a href="daftar.html" class="header-btn">Daftar Kreator</a>
</header>

<!-- HERO -->
<section class="hero">
 <div class="tag">✦ CREATOR PARTNER PROGRAM</div>

 <h1>
  Buat Konten.<br>
  Dapatkan <span>Komisi.</span>
 </h1>

 <p>
  Bergabung dalam program kreator untuk mempromosikan
  produk melalui konten video. Pelajari peluang komisi
  berdasarkan ketentuan program dan performa penjualan.
 </p>

 <div class="buttons">
  <a href="daftar.html" class="btn primary">Gabung Jadi Kreator →</a>
   <a href="login.html" class="verify-button">
   🎵 daftar creators →
   </a>
  <a href="#program" class="btn outline">Pelajari Program</a>
 </div>

 <div class="note">
  Program independen • Penghasilan tidak dijamin
 </div>
  
  
<!-- PROGRAM -->
<section id="program">
 <div class="heading">
  <h2>Program <span class="highlight">Creator Partner</span></h2>
  <p>Kesempatan mengembangkan konten dan pemasaran produk.</p>
 </div>

 <div class="stats">
  <div class="stat"><strong>Video</strong><span>Konten promosi</span></div>
  <div class="stat"><strong>Komisi</strong><span>Sesuai ketentuan</span></div>
  <div class="stat"><strong>Fleksibel</strong><span>Waktu berkarya</span></div>
 </div>

<!-- KOMISI -->
<section class="dark" id="komisi">
 <div class="heading">
  <h2>Komisi Kreator <span class="highlight">Per Postingan</span></h2>
  <p>Kenali aktivitas konten yang dapat menghasilkan komisi sesuai persyaratan.</p>
 </div>
</div>

 <class="cards">
  <div class="card">
   <div class="icon">🎬</div>
   <h3>Video Produk</h3>
   <p>Buat video yang memperkenalkan produk dan sertakan tautan affiliate.</p>
   <div class="label">Komisi sesuai penjualan</div>
  </div>

  <div class="card">
   <div class="icon">🛍️</div>
   <h3>Konten Review</h3>
   <p>Berikan ulasan produk yang informatif, jujur, dan menarik.</p>
   <div class="label">Sesuai ketentuan program</div>
  </div>

  <div class="card">
   <div class="icon">📱</div>
   <h3>Konten Promosi</h3>
   <p>Kembangkan konten kreatif untuk memperkenalkan produk kepada audiens.</p>
   <div class="label">Performa bervariasi</div>
  </div>

 <p style="text-align:center;color:#777;font-size:12px;margin-top:25px">
  Tayangan video tidak otomatis menjamin pembayaran.
  Skema komisi mengikuti ketentuan program yang berlaku.
 </p>
</section>

<!-- CARA KERJA -->
<section id="cara-kerja">
 <div class="heading">
  <h2>Bagaimana Cara <span class="highlight">Kerjanya?</span></h2>
  <p>Ikuti langkah untuk memulai perjalanan kreator.</p>
 </div>

 <div class="steps">
  <div class="step"><div class="number">1</div><h3>Daftar Kreator</h3><p>Isi formulir minat dengan informasi yang benar.</p></div>
  <div class="step"><div class="number">2</div><h3>Pelajari Program</h3><p>Pahami panduan konten, produk, dan komisi.</p></div>
  <div class="step"><div class="number">3</div><h3>Buat Postingan</h3><p>Buat konten promosi yang menarik dan sesuai aturan.</p></div>
  <div class="step"><div class="number">4</div><h3>Pantau Performa</h3><p>Evaluasi hasil konten dan komisi melalui sistem yang tersedia.</p></div>
 </div>
</section>

<!-- KEUNTUNGAN -->
<section class="dark">
 <div class="heading">
  <h2>Keuntungan Bergabung</h2>
  <p>Dukungan untuk mengembangkan kemampuan sebagai kreator.</p>
 </div>

 <div class="cards">
  <div class="benefit"><h3>📚 Materi Kreator</h3><p>Panduan membuat konten dan mempromosikan produk.</p></div>
  <div class="benefit"><h3>🎯 Strategi Konten</h3><p>Belajar memahami audiens dan mengembangkan ide video.</p></div>
  <div class="benefit"><h3>📊 Evaluasi Performa</h3><p>Pelajari statistik dan evaluasi hasil postingan.</p></div>
  <div class="benefit"><h3>🤝 Komunitas</h3><p>Berbagi pengalaman dan belajar bersama kreator lainnya.</p></div>
 </div>
</section>

<!-- DAFTAR -->
<section class="join" id="daftar">
 <div class="join-box">
  <div class="tag">CREATOR PARTNER</div>
  <h2>Siap Memulai?</h2>
  <p>Daftarkan diri sebagai kreator dan pelajari peluang komisi dari konten yang kamu buat.</p>
  <a href="daftar.html" class="btn primary">KIRIM FORMULIR →</a>
  <br>
 </div>
</section>

<!-- LINK TIKTOK RESMI -->
<section class="official-section">
 <div class="heading">
  <h2>Akses <span class="highlight">TikTok Resmi</span></h2>
  <p>Kunjungi layanan dan informasi melalui situs resmi TikTok.</p>
 </div>

 <div class="official-grid">
  <a class="official-card" href="https://www.tiktok.com/" target="_blank" rel="noopener">
   🎵 TikTok Resmi
   <span>Website utama TikTok ↗</span>
  </a>

  <a class="official-card" href="https://www.tiktok.com/creator-center" target="_blank" rel="noopener">
   👨‍🎤 Creator Center
   <span>Informasi dan fitur kreator ↗</span>
  </a>

  <a class="official-card" href="https://www.tiktok.com/creators/" target="_blank" rel="noopener">
   ⭐ TikTok for Creators
   <span>Informasi untuk kreator ↗</span>
  </a>

  <a class="official-card" href="https://shop.tiktok.com/" target="_blank" rel="noopener">
   🛍️ TikTok Shop
   <span>Layanan belanja TikTok ↗</span>
  </a>

  <a class="official-card" href="https://support.tiktok.com/" target="_blank" rel="noopener">
   ❓ Pusat Bantuan
   <span>Bantuan dan panduan resmi ↗</span>
  </a>

  <a class="official-card" href="https://www.tiktok.com/community-guidelines" target="_blank" rel="noopener">
   📋 Panduan Komunitas
   <span>Aturan komunitas TikTok ↗</span>
  </a>
 </div>
</section>

<!-- FAQ -->
<section id="faq">
 <div class="heading">
  <h2>Pertanyaan Umum</h2>
  <p>Informasi dasar tentang program kreator.</p>
 </div>

 <div class="faq">
  <details>
   <summary>Apakah komisi dibayar untuk setiap postingan?</summary>
   <p>Tidak selalu. Komisi mengikuti mekanisme program yang berlaku.</p>
  </details>
  <details>
   <summary>Apakah jumlah tayangan menjamin komisi?</summary>
   <p>Tidak. Jumlah tayangan saja tidak menjamin pembayaran.</p>
  </details>
  <details>
   <summary>Apakah pemula boleh mendaftar?</summary>
   <p>Pemula dapat menyatakan minat. Kelayakan mengikuti persyaratan program.</p>
  </details>
  <details>
   <summary>Apakah harus memberikan password TikTok?</summary>
   <p>Tidak. Jangan memberikan password atau OTP kepada pihak lain.</p>
  </details>
 </div>
</section>


<footer>
  <h3>CREATOR<span>PRO.</span></h3>

  <p style="margin:12px 0">
    Program edukasi dan komunitas kreator independen.
  </p>

  <div class="footer-links">
    <a href="https://www.tiktok.com/"
       target="_blank" rel="noopener">
      TikTok
    </a>

    <a href="https://www.tiktok.com/creator-center"
       target="_blank" rel="noopener">
      Creator Center
    </a>

    <a href="https://support.tiktok.com/"
       target="_blank" rel="noopener">
      Pusat Bantuan
    </a>

    <a href="https://www.tiktok.com/community-guidelines"
       target="_blank" rel="noopener">
      Panduan Komunitas
    </a>

    <a href="https://support.tiktok.com/"
       target="_blank" rel="noopener">
      Keamanan Akun
    </a>
  </div>

  <p>© 2026 CreatorPro. All Rights Reserved.</p>

  <p style="margin-top:10px">
    CreatorPro merupakan portal independen dan
    tidak berafiliasi atau disponsori secara resmi oleh TikTok.
  </p>
</footer>

</body>
</html>
