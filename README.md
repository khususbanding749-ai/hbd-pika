
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Pika</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }
    body {
        background-image: url('https://files.catbox.moe/cy82yi.jpg');
        background-size: cover;
        background-position: center;
        background-attachment: fixed;
        font-family: 'Poppins', sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        overflow: hidden;
        perspective: 1200px;
    }
    .overlay {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: linear-gradient(135deg, rgba(255, 182, 193, 0.5), rgba(255, 105, 180, 0.3));
        z-index: 1;
    }
    .floating-tulip {
        position: absolute;
        font-size: 30px;
        animation: float-up 8s linear infinite;
        bottom: -50px;
        z-index: 2;
        filter: drop-shadow(0 0 10px rgba(255,255,255,0.8));
    }
    .scene-container {
        position: relative;
        width: 340px;
        height: 500px;
        z-index: 10;
    }
    .scene {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        opacity: 0;
        pointer-events: none;
        transition: opacity 0.5s ease, transform 0.5s ease;
        transform: scale(0.9);
    }
    .scene.active {
        opacity: 1;
        pointer-events: auto;
        transform: scale(1);
    }
    .card {
        width: 100%;
        height: 100%;
        position: relative;
        transition: transform 1s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        transform-style: preserve-3d;
        cursor: pointer;
    }
    .card.is-flipped {
        transform: rotateY(180deg);
    }
    .card-face {
        position: absolute;
        width: 100%;
        height: 100%;
        backface-visibility: hidden;
        border-radius: 25px;
        box-shadow: 0 20px 40px rgba(216, 27, 96, 0.3), 0 0 20px rgba(255, 255, 255, 0.6) inset;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        padding: 30px;
        text-align: center;
        border: 3px solid rgba(255, 255, 255, 0.8);
        backdrop-filter: blur(12px);
    }
    .card-front {
        background: linear-gradient(135deg, rgba(255, 192, 203, 0.85), rgba(255, 105, 180, 0.65));
    }
    .card-back {
        background: linear-gradient(135deg, rgba(255, 240, 245, 0.95), rgba(255, 192, 203, 0.9));
        transform: rotateY(180deg);
        overflow: hidden;
    }
    .tulip-icon {
        font-size: 60px;
        margin-bottom: 10px;
        animation: float 3s ease-in-out infinite;
        filter: drop-shadow(0 5px 10px rgba(0,0,0,0.1));
    }
    h1 {
        font-family: 'Dancing Script', cursive;
        color: #fff;
        font-size: 46px;
        text-shadow: 2px 2px 5px rgba(216, 27, 96, 0.4);
        margin-bottom: 5px;
        line-height: 1.1;
    }
    .subtitle {
        color: #fff;
        font-size: 16px;
        font-weight: 400;
        letter-spacing: 2px;
        text-shadow: 1px 1px 3px rgba(216, 27, 96, 0.4);
    }
    .click-hint {
        margin-top: 40px;
        font-size: 13px;
        color: #d81b60;
        background: rgba(255, 255, 255, 0.8);
        padding: 10px 25px;
        border-radius: 25px;
        font-weight: 600;
        animation: pulse 2s infinite;
        box-shadow: 0 4px 15px rgba(216, 27, 96, 0.2);
    }
    .photo-frame {
        width: 110px;
        height: 110px;
        border-radius: 50%;
        border: 4px solid #fff;
        box-shadow: 0 8px 20px rgba(216, 27, 96, 0.3);
        margin-bottom: 15px;
        overflow: hidden;
    }
    .photo-frame img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }
    .message {
        font-family: 'Dancing Script', cursive;
        font-size: 22px;
        color: #c2185b;
        line-height: 1.4;
        margin-bottom: 15px;
    }
    .funny-text {
        font-family: 'Poppins', sans-serif;
        font-size: 13px;
        color: #880e4f;
        line-height: 1.5;
        margin-bottom: 15px;
        font-weight: 400;
    }
    .sender {
        font-size: 14px;
        color: #880e4f;
        font-weight: 600;
        margin-top: auto;
        padding-top: 15px;
        border-top: 2px dashed rgba(216, 27, 96, 0.3);
        width: 100%;
    }
    .btn-next {
        margin-top: 15px;
        padding: 10px 20px;
        background: #d81b60;
        color: #fff;
        border: none;
        border-radius: 20px;
        font-weight: 600;
        cursor: pointer;
        box-shadow: 0 5px 15px rgba(216, 27, 96, 0.4);
        transition: 0.3s;
        font-family: 'Poppins', sans-serif;
    }
    .btn-next:hover {
        background: #ad1457;
        transform: scale(1.05);
    }
    .gallery-container {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(255, 182, 193, 0.95);
        backdrop-filter: blur(15px);
        z-index: 100;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        opacity: 0;
        pointer-events: none;
        transition: opacity 0.8s ease;
        padding: 20px;
        overflow-y: auto;
    }
    .gallery-container.active {
        opacity: 1;
        pointer-events: auto;
    }
    .gallery-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 15px;
        max-width: 600px;
        width: 100%;
        margin-bottom: 30px;
    }
    .gallery-item {
        border-radius: 15px;
        overflow: hidden;
        box-shadow: 0 10px 25px rgba(216, 27, 96, 0.3);
        border: 4px solid #fff;
        transform: scale(0.8);
        opacity: 0;
        transition: all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    .gallery-container.active .gallery-item {
        transform: scale(1);
        opacity: 1;
    }
    .gallery-item:nth-child(1) { transition-delay: 0.1s; }
    .gallery-item:nth-child(2) { transition-delay: 0.2s; }
    .gallery-item:nth-child(3) { transition-delay: 0.3s; }
    .gallery-item:nth-child(4) { transition-delay: 0.4s; }
    .gallery-item img {
        width: 100%;
        height: 200px;
        object-fit: cover;
        display: block;
    }
    .btn-close {
        padding: 12px 30px;
        background: #fff;
        color: #d81b60;
        border: 2px solid #d81b60;
        border-radius: 25px;
        font-weight: 700;
        font-size: 16px;
        cursor: pointer;
        box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        transition: 0.3s;
        font-family: 'Poppins', sans-serif;
    }
    .btn-close:hover {
        background: #d81b60;
        color: #fff;
    }
    @keyframes float {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-15px); }
    }
    @keyframes pulse {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.08); }
    }
    @keyframes float-up {
        0% { transform: translateY(0) rotate(0deg); opacity: 1; }
        100% { transform: translateY(-120vh) rotate(360deg); opacity: 0; }
    }
</style>
</head>
<body>
<div class="overlay"></div>
<div class="floating-tulip" style="left: 10%; animation-duration: 7s; animation-delay: 0s;">🌷</div>
<div class="floating-tulip" style="left: 25%; animation-duration: 9s; animation-delay: 2s;">💖</div>
<div class="floating-tulip" style="left: 50%; animation-duration: 6s; animation-delay: 1s;">🌷</div>
<div class="floating-tulip" style="left: 75%; animation-duration: 8s; animation-delay: 3s;">🌸</div>
<div class="floating-tulip" style="left: 90%; animation-duration: 10s; animation-delay: 0.5s;">💕</div>

<div class="scene-container">
    <div class="scene active" id="scene1">
        <div class="card" onclick="this.classList.toggle('is-flipped')">
            <div class="card-face card-front">
                <div class="tulip-icon">🌷</div>
                <h1>Happy Birthday</h1>
                <p class="subtitle">Pika</p>
                <div class="click-hint">Buka Kartu 1 💌</div>
            </div>
            <div class="card-face card-back">
                <div class="photo-frame">
                    <img src="https://images.unsplash.com/photo-1542779283-429940ce8336?q=80&w=500&auto=format&fit=crop" alt="Pika">
                </div>
                <div class="message">
                    Selamat ulang tahun, Pika! 🎂<br><br>
                    Semoga panjang umur, sehat selalu, dan semua impianmu tercapai. Tetap jadi Pika yang ceria dan menggemaskan! 🌷💖
                </div>
                <div class="sender">
                    Dari:<br>Agus Saputra / Putra
                </div>
                <button class="btn-next" onclick="nextScene(1, 2, event)">Lanjut ➡️</button>
            </div>
        </div>
    </div>

    <div class="scene" id="scene2">
        <div class="card" onclick="this.classList.toggle('is-flipped')">
            <div class="card-face card-front">
                <div class="tulip-icon">💌</div>
                <h1>Pesan Spesial</h1>
                <p class="subtitle">Untuk Pika</p>
                <div class="click-hint">Buka Kartu 2 💌</div>
            </div>
            <div class="card-face card-back">
                <div class="message">
                    Agar Pika gak sedih lagi ya!
                </div>
                <div class="funny-text">
                    Si Iky itu cuma lewat, Pika tetap ratu! 👑<br><br>
                    Jangan nangis, nanti cantiknya luntur lho! 😂<br><br>
                    Yang penting Pika bahagia, Iky mah nomor dua! ✌️
                </div>
                <div class="sender">
                    Dari:<br>Agus Saputra / Putra
                </div>
                <button class="btn-next" onclick="nextScene(2, 3, event)">Lanjut ➡️</button>
            </div>
        </div>
    </div>

    <div class="scene" id="scene3">
        <div class="card" onclick="this.classList.toggle('is-flipped')">
            <div class="card-face card-front">
                <div class="tulip-icon">🌷</div>
                <h1>Doa & Harapan</h1>
                <p class="subtitle">Untuk Pika</p>
                <div class="click-hint">Buka Kartu 3 💌</div>
            </div>
            <div class="card-face card-back">
                <div class="message">
                    Semoga hubungan adek kakak ini awet dan gak bertahan sebentar.
                </div>
                <div class="funny-text">
                    Selamanya jadi adek kakak yang rukun, kompak, dan selalu saling support! 👫✨
                </div>
                <div class="sender">
                    Dari:<br>Agus Saputra / Putra
                </div>
                <button class="btn-next" style="background: #880e4f;" onclick="openGallery(event)">Lihat Kenangan 📸</button>
            </div>
        </div>
    </div>
</div>

<div class="gallery-container" id="gallery">
    <h1 style="color: #d81b60; margin-bottom: 20px; text-shadow: none;">Memories of Pika</h1>
    <div class="gallery-grid">
        <div class="gallery-item"><img src="https://files.catbox.moe/xd3v4o.jpg" alt="Foto 1"></div>
        <div class="gallery-item"><img src="https://files.catbox.moe/cy82yi.jpg" alt="Foto 2"></div>
        <div class="gallery-item"><img src="https://files.catbox.moe/l0d1hk.jpg" alt="Foto 3"></div>
        <div class="gallery-item"><img src="https://files.catbox.moe/rae2wf.jpg" alt="Foto 4"></div>
    </div>
    <button class="btn-close" onclick="closeGallery(event)">Tutup Kenangan</button>
</div>

<script>
    function nextScene(current, next, event) {
        event.stopPropagation();
        document.getElementById('scene' + current).classList.remove('active');
        const nextScene = document.getElementById('scene' + next);
        nextScene.classList.add('active');
        nextScene.querySelector('.card').classList.remove('is-flipped');
    }

    function openGallery(event) {
        event.stopPropagation();
        document.getElementById('gallery').classList.add('active');
    }

    function closeGallery(event) {
        event.stopPropagation();
        document.getElementById('gallery').classList.remove('active');
        document.getElementById('scene3').classList.remove('active');
        document.getElementById('scene1').classList.add('active');
        document.querySelector('#scene1 .card').classList.remove('is-flipped');
    }
</script>
</body>
</html>
