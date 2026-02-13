# index.html
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<title>For You 💖</title>

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:#000;
    overflow:hidden;
    flex-direction:column;
    color:white;
    font-family:Arial;
}

/* ข้อความ */
.text{
    position:absolute;
    top:70%;
    font-size:40px;
    animation:fade 2s infinite alternate;
}
@keyframes fade{
    from{opacity:.5}
    to{opacity:1}
}

/* หัวใจ */
svg{
    width:300px;
    height:300px;
}

/* เส้นหัวใจ */
.path{
    fill:none;
    stroke:#ff2a6d;
    stroke-width:5;
    stroke-linecap:round;
    stroke-linejoin:round;
    stroke-dasharray:1500;
    stroke-dashoffset:1500;
    animation:
        draw 4s ease forwards,
        glow 1.2s infinite alternate,
        beat 1s infinite 4s;
}

/* วาดเส้น */
@keyframes draw{
    to{stroke-dashoffset:0;}
}

/* ไฟเรือง */
@keyframes glow{
    from{filter: drop-shadow(0 0 5px #ff2a6d);}
    to{filter: drop-shadow(0 0 25px #ff2a6d);}
}

/* เต้น */
@keyframes beat{
    0%{transform:scale(1);}
    50%{transform:scale(1.1);}
    100%{transform:scale(1);}
}
</style>
</head>

<body>

<svg viewBox="0 0 512 512">
<path class="path"
d="M256 464s-192-112-192-240c0-88 72-160 160-160 48 0 88 24 112 64
24-40 64-64 112-64 88 0 160 72 160 160 0 128-192 240-192 240z"/>
</svg>

<div class="text">Happy Valentine's Day 💕</div>

</body>
</html>
