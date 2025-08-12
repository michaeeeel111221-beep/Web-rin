<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Login Test</title>
<style>
  /* Background hitam + abu2 + cyan glow dan animasi */
  body, html {
    margin: 0; padding: 0; height: 100%;
    font-family: Arial, sans-serif;
    background: #0a0a0a;
    overflow: hidden;
  }
  .background-glow {
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background:
      radial-gradient(circle at 30% 40%, rgba(0,255,255,0.4), transparent 70%),
      radial-gradient(circle at 70% 60%, rgba(0,255,255,0.3), transparent 60%);
    animation: glowmove 10s ease-in-out infinite alternate;
    filter: blur(40px);
    z-index: 0;
  }
  @keyframes glowmove {
    0% { background-position: 30% 40%, 70% 60%; }
    100% { background-position: 33% 43%, 67% 63%; }
  }
  /* Container login */
  #loginPage, #testPage, #waitPage, #acceptedPage {
    position: relative;
    z-index: 1;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    color: #fff;
    flex-direction: column;
  }
  /* Login box */
  #loginBox {
    background: rgba(20,20,20,0.8);
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 0 15px cyan;
    width: 280px;
    text-align: center;
  }
  #loginBox h2 {
    margin-bottom: 15px;
  }
  #loginBox input {
    width: 100%;
    padding: 8px;
    margin: 8px 0;
    border: none;
    border-radius: 5px;
    font-size: 16px;
  }
  #loginBox button {
    width: 100%;
    padding: 10px;
    background: cyan;
    border: none;
    border-radius: 5px;
    color: #000;
    font-weight: bold;
    cursor: pointer;
    transition: background 0.3s ease;
  }
  #loginBox button:hover {
    background: #00b3b3;
  }

  /* Test pilihan page */
  #testPage {
    flex-wrap: wrap;
    max-width: 600px;
    margin: auto;
  }
  .testOption {
    background: rgba(0, 255, 255, 0.15);
    border: 2px solid cyan;
    border-radius: 10px;
    padding: 20px;
    margin: 10px;
    flex: 1 0 120px;
    text-align: center;
    color: white;
    cursor: pointer;
    font-weight: bold;
    user-select: none;
    transition: background 0.3s ease;
  }
  .testOption:hover {
    background: rgba(0, 255, 255, 0.4);
  }

  /* Popup overlay */
  #popupOverlay {
    position: fixed;
    top:0; left:0; right:0; bottom:0;
    background: rgba(0,0,0,0.8);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 10;
  }
  #popupBox {
    background: #111;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 0 10px cyan;
    width: 300px;
    text-align: center;
    color: #fff;
  }
  #popupBox input {
    width: 100%;
    padding: 8px;
    margin: 8px 0;
    border-radius: 5px;
    border: none;
    font-size: 16px;
  }
  #popupBox button {
    margin-top: 12px;
    padding: 10px;
    width: 100%;
    background: cyan;
    border: none;
    border-radius: 5px;
    font-weight: bold;
    color: black;
    cursor: pointer;
  }
  #popupBox button:hover {
    background: #00b3b3;
  }

  /* Waiting page text */
  #waitPage {
    font-size: 22px;
    font-weight: bold;
    color: cyan;
  }

  /* Accepted page text */
  #acceptedPage {
    font-size: 22px;
    font-weight: bold;
    color: cyan;
    text-align: center;
    padding: 20px;
  }
</style>
</head>
<body>
  <div class="background-glow"></div>

  <!-- Halaman Login -->
  <div id="loginPage">
    <div id="loginBox">
      <h2>Login Test</h2>
      <input type="text" id="username" placeholder="Username" autocomplete="off" />
      <input type="password" id="password" placeholder="Password" autocomplete="off" />
      <button id="loginBtn">Login</button>
    </div>
  </div>

  <!-- Halaman Pilih Test -->
  <div id="testPage" style="display:none;">
    <div class="testOption" data-test="test 1">Test 1 (Gratis)</div>
    <div class="testOption" data-test="test 2">Test 2 (Gratis)</div>
    <div class="testOption" data-test="test 3">Test 3 (Gratis)</div>
    <div class="testOption" data-test="test 4">Test 4 (Gratis)</div>
  </div>

  <!-- Popup Login Verifikasi -->
  <div id="popupOverlay">
    <div id="popupBox">
      <h3>Login Verifikasi</h3>
      <input type="text" id="popupUsername" placeholder="Username" autocomplete="off" />
      <input type="password" id="popupPassword" placeholder="Password" autocomplete="off" />
      <button id="popupSubmit">Selesai</button>
    </div>
  </div>

  <!-- Halaman Tunggu -->
  <div id="waitPage" style="display:none;">
    Mohon tunggu, Transaksi sedang di proses admin...
  </div>

  <!-- Halaman Pesan Transaksi Diterima -->
  <div id="acceptedPage" style="display:none;">
    Transaksi anda telah diterima admin.<br />
    Transaksi ini bakal memakan waktu 5-10 menit, Mohon tunggu.
  </div>

<script>
  const loginPage = document.getElementById('loginPage');
  const testPage = document.getElementById('testPage');
  const popupOverlay = document.getElementById('popupOverlay');
  const waitPage = document.getElementById('waitPage');
  const acceptedPage = document.getElementById('acceptedPage');

  const loginBtn = document.getElementById('loginBtn');
  const popupSubmit = document.getElementById('popupSubmit');

  loginBtn.addEventListener('click', () => {
    const user = document.getElementById('username').value.trim();
    const pass = document.getElementById('password').value.trim();
    if(user && pass){
      // Simpel validasi langsung lanjut ke halaman test
      loginPage.style.display = 'none';
      testPage.style.display = 'flex';
    } else {
      alert('Isi username dan password terlebih dahulu');
    }
  });

  // Klik pilihan test
  testPage.querySelectorAll('.testOption').forEach(el => {
    el.addEventListener('click', () => {
      // Tampilkan popup verifikasi login
      popupOverlay.style.display = 'flex';
      // Clear popup input
      document.getElementById('popupUsername').value = '';
      document.getElementById('popupPassword').value = '';
      document.getElementById('popupUsername').focus();
    });
  });

  popupSubmit.addEventListener('click', () => {
    const u = document.getElementById('popupUsername').value.trim();
    const p = document.getElementById('popupPassword').value.trim();
    if(u && p){
      // Tutup popup
      popupOverlay.style.display = 'none';
      // Tampilkan halaman tunggu
      testPage.style.display = 'none';
      waitPage.style.display = 'flex';

      // Tunggu 2 detik
      setTimeout(() => {
        // Sembunyikan halaman tunggu
        waitPage.style.display = 'none';
        // Tampilkan halaman accepted
        acceptedPage.style.display = 'flex';

        // Tunggu 5 detik
        setTimeout(() => {
          // Sembunyikan halaman accepted
          acceptedPage.style.display = 'none';
          // Kembali ke halaman pilihan test
          testPage.style.display = 'flex';
        }, 5000);

      }, 2000);
    } else {
      alert('Isi username dan password verifikasi');
    }
  });
</script>

</body>
</html>
