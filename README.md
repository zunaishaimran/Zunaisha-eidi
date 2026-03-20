<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eid Eidi Zunaisha</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: system-ui, -apple-system, sans-serif;
            height: 100vh;
            overflow: hidden;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            touch-action: manipulation;
        }
        
        .music {
            position: fixed;
            top: 20px; right: 20px;
            width: 60px; height: 60px;
            border-radius: 50%;
            background: rgba(46,204,113,0.4);
            border: 2px solid rgba(255,255,255,0.4);
            color: white;
            font-size: 22px;
            cursor: pointer;
            z-index: 100;
            transition: all 0.3s ease;
            animation: pulse 2s infinite;
        }
        .music:hover { transform: scale(1.05); }
        .music.paused { 
            background: rgba(255,255,255,0.2); 
            animation: none; 
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.06); }
        }
        
        .dots {
            position: fixed;
            bottom: 30px; left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 10px;
            z-index: 100;
        }
        .dot {
            width: 10px; height: 10px;
            border-radius: 50%;
            background: rgba(255,255,255,0.5);
            cursor: pointer;
            transition: all 0.3s ease;
        }
        .dot.active { background: #f1c40f; transform: scale(1.3); }
        
        .page {
            position: absolute;
            top: 0; left: 0;
            width: 100%; height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.5s ease;
        }
        .page.active {
            opacity: 1;
            pointer-events: all;
            position: relative;
        }
        
        .page h1 {
            color: white;
            font-size: clamp(2.5rem, 7vw, 4.5rem);
            font-weight: 800;
            text-shadow: 2px 2px 6px rgba(0,0,0,0.5);
            margin-bottom: 1.5rem;
            line-height: 1.1;
        }
        
        .page img {
            max-width: 75vw;
            max-height: 35vh;
            border-radius: 15px;
            box-shadow: 0 12px 30px rgba(0,0,0,0.3);
            cursor: pointer;
            transition: transform 0.2s ease;
        }
        .page img:active { transform: scale(0.96); }
        
        .page:nth-of-type(2) { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); }
        .page:nth-of-type(3) { background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%); }
        
        .name {
            font-size: clamp(1.7rem, 4.5vw, 3rem);
            color: white;
            font-weight: 800;
            text-shadow: 2px 2px 6px rgba(0,0,0,0.5);
            margin-bottom: 1.5rem;
        }
        
        .box {
            background: rgba(255,255,255,0.95);
            padding: 2rem 2.5rem;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            max-width: 380px;
            border: 2px solid rgba(255,255,255,0.3);
        }
        .box h2 {
            color: #e74c3c;
            font-size: 2rem;
            margin-bottom: 0.7rem;
            font-weight: 800;
        }
        .sada { 
            color: #34495e;
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }
        .number {
            font-size: 2.1rem;
            font-weight: 900;
            color: #2c3e50;
            letter-spacing: 2px;
            margin: 0.8rem 0;
            background: linear-gradient(45deg, #e74c3c, #27ae60);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .copy {
            background: linear-gradient(45deg, #e74c3c, #f39c12);
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(231,76,60,0.3);
            transition: all 0.2s ease;
            text-transform: uppercase;
        }
        .copy:active {
            transform: translateY(1px);
            box-shadow: 0 4px 10px rgba(231,76,60,0.25);
        }
        
        .hint {
            position: fixed;
            bottom: 100px;
            left: 50%;
            transform: translateX(-50%);
            color: rgba(255,255,255,0.9);
            font-size: 0.95rem;
            font-weight: 600;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.4);
            z-index: 99;
        }
        .arrow {
            display: block;
            font-size: 1.6rem;
            margin-top: 2px;
            animation: bounce 1.5s infinite;
        }
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
            40% { transform: translateY(-10px); }
            60% { transform: translateY(-5px); }
        }
        
        #progress {
            position: fixed;
            top: 0;
            width: 0%; height: 3px;
            background: linear-gradient(90deg, #f1c40f, #f39c12);
            z-index: 99;
            transition: width 0.4s ease;
        }
    </style>
</head>
<body>
    <button class="music active" id="music">🎵</button>
    <div id="progress"></div>
    
    <!-- PAGE 1 -->
    <div class="page active" data-page="1">
        <h1>Eid Mubarak!</h1>
        <img src="https://i.redd.it/ca7ibfyec3va1.jpg" onclick="nextPage()" alt="Eid">
    </div>
    
    <!-- PAGE 2 -->
    <div class="page" data-page="2">
        <h1>Giving Eidi<br>is Sunnah</h1>
        <img src="https://th.bing.com/th/id/R.abb3aefab6bcc34c783c14bb7d3d63b1?rik=7MNpIo%2fS0ax0lg&riu=http%3a%2f%2fwww.quickmeme.com%2fimg%2f76%2f76660e55402cb6f25b4b8bf312bfb8b1107a81c3edc0c4fb5dc9d1108adb2927.jpg&ehk=YtbcRy%2bIs%2fQhaKzUG6yS%2bg8vttfEiKuU%2bBUi7WjV6WY%3d&risl=&pid=ImgRaw&r=0" onclick="goPage(3)" alt="Sunnah">
    </div>
    
    <!-- PAGE 3 -->
    <div class="page" data-page="3">
        <h1 class="name">Send Eidi to<br>Zunaisha Imran</h1>
        <div class="box">
            <h2>Zunaisha Imran</h2>
            <div class="sada">SADA PAY</div>
            <div class="number">03295757015</div>
            <button class="copy" onclick="copyNum()">Copy Number</button>
        </div>
    </div>
    
    <!-- CONTROLS -->
    <div class="dots" id="dots"></div>
    <div class="hint">
        <span class="arrow">👇</span>
    </div>

    <script>
        let page = 1;
        const total = 3;
        let audio;
        
        // AUTO MUSIC START
        window.addEventListener('load', function() {
            audio = new Audio('data:audio/wav;base64,UklGRnoGAABXQVZFZm10IBAAAAABAAEAQB8AAEAfAAABAAgAZGF0YQoGAACBhYqFbF1fdJivrJBhNjVgodDbq2EcBj+a2/LDciUFLIHO8tiJNwgZaLvt559NEAxQp+PwtmMcBjiR1/LMeSwFJHfH8N2QQAoUXrTp66hVFApGn+DyvmwhBjiR1/LMeSwFJHfH8N2QQAoUXrTp66hVFApGn+DyvmwhBjiR1/LMeSwFJHfH8N2QQAoUXrTp66hVFApGn+Dyvmwh');
            audio.loop = true;
            audio.volume = 0.3;
            audio.play().catch(() => {}); // Auto play on load
        });
        
        // Create dots
        for(let i=0; i<total; i++){
            let dot = document.createElement('div');
            dot.className = 'dot';
            dot.onclick = () => goPage(i+1);
            document.getElementById('dots').appendChild(dot);
        }
        updateDots();
        
        function goPage(n) {
            document.querySelectorAll('.page').forEach((p, i) => {
                p.classList.toggle('active', i+1 === n);
            });
            page = n;
            updateDots();
            updateProgress();
        }
        
        function nextPage() {
            if(page < total) goPage(page + 1);
        }
        
        function updateDots() {
            document.querySelectorAll('.dot').forEach((d, i) => {
                d.classList.toggle('active', i+1 === page);
            });
        }
        
        function updateProgress() {
            document.getElementById('progress').style.width = ((page-1)/total * 100) + '%';
        }
        
        // Copy
        function copyNum() {
            navigator.clipboard.writeText('03295757015');
            let btn = event.target;
            let text = btn.innerText;
            btn.innerText = '✅ Copied!';
            btn.style.background = 'linear-gradient(45deg, #27ae60, #2ecc71)';
            setTimeout(() => {
                btn.innerText = text;
                btn.style.background = 'linear-gradient(45deg, #e74c3c, #f39c12)';
            }, 1500);
        }
        
        // Music toggle
        document.getElementById('music').onclick = function() {
            if(audio.paused) {
                audio.play();
                this.classList.remove('paused');
                this.innerHTML = '🎵';
            } else {
                audio.pause();
                this.classList.add('paused');
                this.innerHTML = '🔇';
            }
        };
        
        // Swipe
        let startY = 0;
        document.addEventListener('touchstart', e => startY = e.touches[0].clientY);
        document.addEventListener('touchend', e => {
            if(!startY) return;
            let endY = e.changedTouches[0].clientY;
            let diff = startY - endY;
            if(Math.abs(diff) > 40) {
                if(diff > 0 && page < total) goPage(page+1);
                else if(diff < 0 && page > 1) goPage(page-1);
            }
            startY = 0;
        });
        
        // Keys
        document.addEventListener('keydown', e => {
            if(e.key === 'ArrowRight' || e.key === ' ') {
                if(page < total) goPage(page+1);
            } else if(e.key === 'ArrowLeft') {
                if(page > 1) goPage(page-1);
            }
        });
    </script>
</body>
</html>
