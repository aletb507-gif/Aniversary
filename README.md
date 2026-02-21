<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Un Año Contigo ❤️</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: linear-gradient(to bottom, #0f0c29, #302b63, #24243e);
    font-family: 'Segoe UI', sans-serif;
    color: white;
    text-align: center;
    overflow: hidden;
}

.container {
    position: relative;
    top: 20vh;
    padding: 20px;
}

h1 {
    font-size: 2.5em;
    animation: fadeIn 3s ease-in-out;
}

button {
    margin-top: 30px;
    padding: 15px 30px;
    font-size: 1.2em;
    border: none;
    border-radius: 30px;
    background-color: #ff4b8b;
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background-color: #ff1e6a;
    transform: scale(1.05);
}

.hidden {
    display: none;
}

#message {
    margin-top: 30px;
    font-size: 1.4em;
    animation: fadeIn 2s ease-in-out;
}

#counter {
    margin-top: 20px;
    font-size: 1.2em;
    color: #ffb6d9;
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}
</style>
</head>

<body>

<div class="container">
    <h1>Hace un año comenzó algo que cambió mi vida...</h1>
    <button onclick="reveal()">Haz clic si quieres saber qué pasó ese día</button>

    <div id="message" class="hidden">
        <p>El 21 de febrero de 2025 conocí a la persona que ilumina mis días.</p>
        <p>Desde entonces, cada momento contigo es mi lugar favorito.</p>
        <div id="counter"></div>
        <button onclick="finalMessage()">Siempre tú ❤️</button>
    </div>

    <div id="final" class="hidden">
        <h2>Gracias por este año increíble.</h2>
        <h2>Y que sea solo el primero de muchos más.</h2>
        <h1>Te amo ❤️</h1>
    </div>
</div>

<script>
function reveal() {
    document.getElementById("message").classList.remove("hidden");
}

function finalMessage() {
    document.getElementById("final").classList.remove("hidden");
}

function updateCounter() {
    const startDate = new Date("2025-02-21T00:00:00");
    const now = new Date();
    const diff = now - startDate;

    const days = Math.floor(diff / (1000 * 60 * 60 * 24));
    const hours = Math.floor(diff / (1000 * 60 * 60));
    const minutes = Math.floor(diff / (1000 * 60));

    document.getElementById("counter").innerHTML =
        "Han pasado " + days + " días juntos ❤️";
}

updateCounter();
setInterval(updateCounter, 60000);
</script>

</body>
</html>
