# San-diego
An invite to San diego
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>San Diego Trip?</title>

<style>
body {
font-family: Arial, sans-serif;
text-align: center;
margin: 0;
padding-top: 120px;
background-image: url("https://images.unsplash.com/photo-1507525428034-b723cf961d3e");
background-size: cover;
background-position: center;
height: 100vh;
color: white;
overflow: hidden;
}

.overlay {
position: absolute;
top: 0;
left: 0;
width: 100%;
height: 100%;
background: rgba(0,0,0,0.45);
z-index: 0;
}

.content {
position: relative;
z-index: 1;
}

h1 {
font-size: 32px;
text-shadow: 2px 2px 10px black;
}

button {
padding: 12px 25px;
font-size: 18px;
margin: 10px;
border: none;
border-radius: 8px;
cursor: pointer;
position: relative;
}

#yesBtn {
background-color: #ff4d6d;
color: white;
}

#noBtn {
background-color: #ddd;
position: absolute;
}

img {
width: 220px;
margin-top: 20px;
border-radius: 12px;
}
</style>
</head>

<body>

<!-- Romantic music -->
<audio autoplay loop>
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_c8c8a0b7a7.mp3?filename=romantic-piano-ambient-110397.mp3" type="audio/mpeg">
</audio>

<div class="overlay"></div>

<div class="content">

<h1>Lele, will you go with me to San Diego? 🌴💙</h1>

<img src="https://media.giphy.com/media/MDJ9IbxxvDUQM/giphy.gif">

<br>

<button id="yesBtn">Yes</button>
<button id="noBtn">No</button>

</div>

<script>

let noBtn = document.getElementById("noBtn");
let yesBtn = document.getElementById("yesBtn");

let noTexts = [
"Are you sure Lele?",
"Think about sunsets 🌅",
"Beach walks together 🏝️",
"I'll plan everything 🥺",
"Please Lele?",
"Last chance 😭"
];

let noCount = 0;

// Make button run away when mouse gets close
noBtn.addEventListener("mouseover", function () {
let x = Math.random() * window.innerWidth * 0.8;
let y = Math.random() * window.innerHeight * 0.7;

noBtn.style.left = x + "px";
noBtn.style.top = y + "px";

if(noCount < noTexts.length){
noBtn.innerText = noTexts[noCount];
noCount++;
}

yesBtn.style.transform = `scale(${1 + noCount * 0.2})`;
});

yesBtn.addEventListener("click", function(){

document.body.innerHTML = `
<div style="text-align:center; color:white; padding-top:120px;">
<h1>Yay Lele!!! 🌴💙 San Diego here we come!</h1>
<img src="https://media.giphy.com/media/111ebonMs90YLu/giphy.gif">
</div>
`;

});

</script>

</body>
</html>
