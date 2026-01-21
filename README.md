
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For You 🤍🥀</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@900&display=swap');

        body { margin: 0; overflow: hidden; background: #000; font-family: 'Orbitron', sans-serif; }
        canvas { display: block; }

        .ui-content {
            position: absolute;
            top: 50%; left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            z-index: 5;
            pointer-events: none;
        }

        .guild-name {
            font-size: clamp(30px, 10vw, 80px);
            color: #fff;
            letter-spacing: 5px;
            text-transform: uppercase;
            text-shadow: 0 0 20px #ff0055;
            margin-bottom: 10px;
        }

        .ayan-top {
            position: absolute;
            top: 20px; left: 20px;
            color: #00fbff;
            font-size: 11px;
            letter-spacing: 3px;
            text-transform: uppercase;
            opacity: 0.7;
        }

        .heart-status {
            font-size: 12px;
            color: #ff0055;
            letter-spacing: 5px;
            animation: blink 0.8s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }
    </style>
</head>
<body>

    <div class="ayan-top">DEV: AYAN</div>

    <div class="ui-content">
        <h1 class="guild-name" id="userName">A+A</h1>
        <div class="heart-status">I love you </div>
    </div>

    <canvas id="heartCanvas"></canvas>

    <script>
        // ইউজার থেকে নাম নেওয়ার জন্য প্রম্পট
        let personName = prompt("অনুগ্রহ করে আপনার নাম লিখুন:", "A+A");
        
        // যদি ইউজার নাম লিখে, তবে সেটা স্ক্রিনে দেখাবে
        if (personName != null && personName != "") {
            document.getElementById("userName").innerText = personName;
        }

        const canvas = document.getElementById('heartCanvas');
        const ctx = canvas.getContext('2d');

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        let particles = [];
        let time = 0;

        class Particle {
            constructor(x, y, color) {
                this.x = x;
                this.y = y;
                this.size = Math.random() * 3 + 1;
                this.color = color;
                this.alpha = 1;
                this.vx = (Math.random() - 0.5) * 2;
                this.vy = (Math.random() - 0.5) * 2;
            }
            update() {
                this.x += this.vx;
                this.y += this.vy;
                this.alpha -= 0.015;
            }
            draw() {
                ctx.globalAlpha = this.alpha;
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        function getInfinityHeartPoint(t) {
            let x = 16 * Math.pow(Math.sin(t), 3);
            let y = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t));
            
            const scale = window.innerWidth < 600 ? 12 : 20;
            return {
                x: canvas.width / 2 + x * scale,
                y: canvas.height / 2 + y * scale
            };
        }

        function animate() {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.1)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            time += 0.05;
            let p = getInfinityHeartPoint(time);
            
            let hue = (Math.sin(time) * 30) + 340; 
            let color = `hsl(${hue}, 100%, 50%)`;
            
            for(let i=0; i<3; i++) {
                particles.push(new Particle(p.x, p.y, color));
            }

            particles = particles.filter(part => part.alpha > 0);
            particles.forEach(part => {
                part.update();
                part.draw();
            });

            ctx.shadowBlur = 15;
            ctx.shadowColor = color;

            requestAnimationFrame(animate);
        }

        animate();

        window.addEventListener('resize', () => {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        });
    </script>
</body>
</ht
