# Sakura-hub

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bloxgen Games</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #f3f3f3;
        text-align: center;
    }

    h1 {
        color: #ff66b2;
        margin-top: 50px;
        font-size: 40px;
    }

    h2 {
        color: #ff66b2;
        margin-top: 10px;
    }

    .subtitle {
        color: #ff66b2;
        margin: 20px;
        font-size: 14px;
    }

    .container {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 20px;
        padding: 20px;
    }

    .btn {
        background: #f7d6e6;
        border-radius: 20px;
        padding: 25px;
        font-size: 18px;
        color: #ff66b2;
        border: none;
        cursor: pointer;
        box-shadow: 0 5px 15px rgba(255, 105, 180, 0.2);
        transition: 0.2s;
    }

    .btn:hover {
        transform: scale(1.05);
    }

    .discord {
        margin: 30px;
        padding: 20px;
        border-radius: 20px;
        background: #f7d6e6;
        color: #ff66b2;
        cursor: pointer;
        font-size: 18px;
    }
</style>
</head>

<body>

<h1>BLOXGEN GAMES ||</h1>
<h2>CONDO 18+</h2>

<div class="subtitle">SELECT GAME BELOW</div>

<div class="container">
    <button class="btn" onclick="goTo('neko')">Play with neko</button>
    <button class="btn" onclick="goTo('sus')">SUS NEKO</button>
    <button class="btn" onclick="goTo('combat')">Fun Combat</button>
    <button class="btn" onclick="goTo('war')">WHARBATTLE</button>
</div>

<div class="discord" onclick="goTo('discord')">
    Join Discord Server
</div>

<script>
function goTo(type) {
    if (type === "neko") {
        window.location.href = "https://www.robiox.com.py/games/76106209840076/Weird-Neko-Untitled-Game?privateServerLinkCode=182354806532958532891803416275";
    }
    else if (type === "sus") {
        window.location.href = "https://www.robiox.com.py/games/79317680046738/Tad-Vibe-II-NewPoses-2026?privateServerLinkCode=182354806532958532891803416275";
    }
    else if (type === "combat") {
        window.location.href = "https://www.robiox.com.py/games/98206011134520/TAD-VIBES-1s-NEW-POSES?privateServerLinkCode=182354806532958532891803416275";
    }
    else if (type === "war") {
        window.location.href = "https://www.robiox.com.py/games/10728864466/Yander-simulator-demo-grabbing-added?privateServerLinkCode=182354806532958532891803416275";
    }
    else if (type === "discord") {
        window.location.href = "https://discord.gg/xymaCUZeK";
    }
}
</script>

</body>
</html>
