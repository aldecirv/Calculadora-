<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gatinho Calculadora</title>

<style>
body {
    margin: 0;
    background: #ffe4ec;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    font-family: Arial;
}

.container {
    text-align: center;
    position: relative;
}

.cat {
    font-size: 60px;
}

/* Balão */
.speech {
    position: absolute;
    top: -40px;
    left: 50%;
    transform: translateX(-50%);
    background: white;
    padding: 8px 12px;
    border-radius: 15px;
    display: none;
}

/* Relógio */
.clock {
    margin: 5px;
}

/* Display */
#display {
    width: 220px;
    height: 40px;
    font-size: 20px;
    text-align: right;
    margin: 10px;
}

/* Botões */
.buttons {
    display: grid;
    grid-template-columns: repeat(4, 55px);
    gap: 5px;
    justify-content: center;
}

button {
    height: 50px;
    font-size: 18px;
}
</style>
</head>

<body>

<div class="container">

    <div class="speech" id="speech">Olá, meu amigo! 😺</div>

    <div class="cat">🐱</div>

    <div class="clock" id="clock"></div>

    <input id="display" readonly>

    <div class="buttons">
        <button onclick="add('7')">7</button>
        <button onclick="add('8')">8</button>
        <button onclick="add('9')">9</button>
        <button onclick="operator('/')">÷</button>

        <button onclick="add('4')">4</button>
        <button onclick="add('5')">5</button>
        <button onclick="add('6')">6</button>
        <button onclick="operator('*')">×</button>

        <button onclick="add('1')">1</button>
        <button onclick="add('2')">2</button>
        <button onclick="add('3')">3</button>
        <button onclick="operator('-')">−</button>

        <button onclick="add('0')">0</button>
        <button onclick="add('.')">.</button>
        <button onclick="calculate()">=</button>
        <button onclick="operator('+')">+</button>

        <button onclick="clearDisplay()">C</button>
    </div>
</div>

<audio id="meow">
    <source src="https://www.soundjay.com/animal/cat-meow-1.mp3">
</audio>

<script>
let display = document.getElementById("display");
let audio = document.getElementById("meow");
let speech = document.getElementById("speech");

let current = "";
let previous = "";
let op = null;

// liberar áudio
document.body.addEventListener("click", () => {
    speech.style.display = "block";
    tocarSom();
    setTimeout(() => speech.style.display = "none", 3000);
}, { once: true });

function tocarSom() {
    audio.currentTime = 0;
    audio.play().catch(()=>{});
}

function add(num) {
    current += num;
    display.value = current;
}

function operator(o) {
    if (current === "") return;
    previous = current;
    current = "";
    op = o;
}

function calculate() {
    let result;

    let a = parseFloat(previous);
    let b = parseFloat(current);

    if (isNaN(a) || isNaN(b)) return;

    switch(op) {
        case '+': result = a + b; break;
        case '-': result = a - b; break;
        case '*': result = a * b; break;
        case '/': result = b !== 0 ? a / b : "Erro"; break;
        default: return;
    }

    display.value = result;
    current = result.toString();
    op = null;

    tocarSom();
}

function clearDisplay() {
    current = "";
    previous = "";
    op = null;
    display.value = "";
}

// relógio
setInterval(() => {
    document.getElementById("clock").innerText =
        new Date().toLocaleTimeString();
}, 1000);
</script>

</body>
</html>
