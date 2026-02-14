<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Valentine 💖</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background: linear-gradient(135deg,#ff9a9e,#fecfef);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    text-align:center;
}

.container{
    background:white;
    padding:40px;
    border-radius:20px;
    box-shadow:0 10px 30px rgba(0,0,0,0.2);
}

h1{
    color:#ff4d6d;
}

button{
    padding:12px 25px;
    font-size:18px;
    border:none;
    border-radius:12px;
    margin:10px;
    cursor:pointer;
    transition:0.3s;
}

#yesBtn{
    background:#ff4d6d;
    color:white;
}

#noBtn{
    background:#ddd;
}

#result{
    margin-top:20px;
    font-size:20px;
    color:#ff4d6d;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">
    <h1>💖 will you be my valentine 💖</h1>

    <button id="yesBtn">yes</button>
    <button id="noBtn">ore you sure</button>

    <div id="result"></div>
</div>

<script>

const yesBtn = document.getElementById("yesBtn");
const noBtn = document.getElementById("noBtn");
const result = document.getElementById("result");

// klik YES
yesBtn.onclick = () => {
    result.innerHTML = "Yayyy ❤️ kamu bikin hariku bahagia!";
};

// tombol nakal (kabur saat cursor mendekat)
noBtn.addEventListener("mouseover", () => {

    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);

    noBtn.style.position = "absolute";
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
});

</script>

</body>
</html>
