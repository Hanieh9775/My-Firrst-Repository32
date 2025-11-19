<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>3D Floating Card</title>
<style>
    body {
        margin: 0;
        height: 100vh;
        display: flex;
        justify-content: center;
        align-items: center;
        background: #0a0f24;
        font-family: "Poppins", sans-serif;
        overflow: hidden;
    }

    .card {
        width: 330px;
        height: 430px;
        background: linear-gradient(135deg, #1a2340, #0c1226);
        border-radius: 25px;
        box-shadow: 0 25px 50px rgba(0, 0, 0, 0.4);
        position: relative;
        transition: transform 0.15s ease-out;
        transform-style: preserve-3d;
    }

    .glow {
        position: absolute;
        inset: 0;
        border-radius: 25px;
        background: radial-gradient(circle at var(--x) var(--y), #00eaff55, transparent 50%);
        pointer-events: none;
        transition: .1s;
    }

    .content {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        text-align: center;
        color: #fff;
        width: 90%;
    }

    .title {
        font-size: 25px;
        margin-bottom: 10px;
        font-weight: 600;
        color: #00eaff;
        text-shadow: 0 0 10px #00eaff;
    }

    .desc {
        font-size: 15px;
        line-height: 1.6;
        opacity: 0.8;
    }
</style>
</head>
<body>

<div class="card" id="card">
    <div class="glow" id="glow"></div>
    <div class="content">
        <div class="title">3D Floating Card</div>
        <div class="desc">
            Move your mouse over the card to see the 3D parallax effect with dynamic glow lighting.
        </div>
    </div>
</div>

<script>
const card = document.getElementById("card");
const glow = document.getElementById("glow");

card.addEventListener("mousemove", (e) => {
    const rect = card.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;

    const rotateY = ((x / rect.width) - 0.5) * 30;
    const rotateX = ((y / rect.height) - 0.5) * -30;

    card.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
    glow.style.setProperty("--x", x + "px");
    glow.style.setProperty("--y", y + "px");
});

card.addEventListener("mouseleave", () => {
    card.style.transform = "rotateX(0deg) rotateY(0deg)";
});
</script>

</body>
</html>
