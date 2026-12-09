// === 1. Анимация падающих снежинок на Canvas ===
const canvas = document.getElementById('snowCanvas');
const ctx = canvas.getContext('2d');

let width, height;
let snowflakes = [];

function resize() {
    width = canvas.width = window.innerWidth;
    height = canvas.height = window.innerHeight;
}

window.addEventListener('resize', resize);
resize();

class Snowflake {
    constructor() {
        this.reset(true);
    }

    reset(initial = false) {
        this.x = Math.random() * width;
        this.y = initial ? Math.random() * height : -10;
        this.radius = Math.random() * 2.5 + 0.8; // Размер снежинки
        this.speedY = Math.random() * 1.2 + 0.4; // Скорость падения
        this.speedX = Math.random() * 0.6 - 0.3; // Легкий ветер
        this.opacity = Math.random() * 0.6 + 0.2; // Прозрачность
        this.angle = Math.random() * Math.PI * 2;
    }

    update() {
        this.angle += 0.01;
        this.y += this.speedY;
        // Плавное покачивание из стороны в сторону
        this.x += this.speedX + Math.sin(this.angle) * 0.3;

        if (this.y > height + 10) {
            this.reset();
        }
        if (this.x > width + 10) this.x = -10;
        if (this.x < -10) this.x = width + 10;
    }

    draw() {
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 255, 255, ${this.opacity})`;
        // Небольшое свечение снежинок в ночной теме
        ctx.shadowBlur = 6;
        ctx.shadowColor = '#ffffff';
        ctx.fill();
        ctx.closePath();
    }
}

// Создаем 90 снежинок (оптимально для производительности телефонов и ПК)
function initSnow() {
    snowflakes = [];
    const count = window.innerWidth < 600 ? 55 : 95;
    for (let i = 0; i < count; i++) {
        snowflakes.push(new Snowflake());
    }
}

function animate() {
    ctx.clearRect(0, 0, width, height);
    snowflakes.forEach(flake => {
        flake.update();
        flake.draw();
    });
    requestAnimationFrame(animate);
}

initSnow();
animate();

// === 2. Живой счетчик онлайн для вовлечения ===
const onlineEl = document.getElementById('online-count');
let currentOnline = 418;

setInterval(() => {
    const change = Math.floor(Math.random() * 5) - 2; // от -2 до +2
    currentOnline += change;
    if (onlineEl) {
        onlineEl.textContent = currentOnline;
    }
}, 3500);
