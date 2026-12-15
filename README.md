# VEXARO
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>VEXARO</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#10191C;color:#D5E8E4;font-family:Arial,sans-serif}
header{text-align:center;padding:25px;border-bottom:1px solid #29413F}
h1{color:#45D6C5;letter-spacing:6px;font-size:32px}
header p{font-size:11px;letter-spacing:3px}
main{max-width:500px;margin:auto;padding:18px}
.card{background:#192629;border:1px solid #29413F;border-radius:16px;padding:20px;margin:16px 0}
input,textarea{width:100%;padding:13px;margin:8px 0;background:#10191C;color:white;border:1px solid #45605D;border-radius:9px}
button{background:#45D6C5;color:#10191C;border:0;border-radius:10px;padding:13px 20px;font-weight:bold}
small{color:#A5F0DF}
</style>
</head>
<body>
<header>
<h1>VEXARO</h1>
<p>YOUR WORLD. YOUR IDENTITY.</p>
</header>
<main>
<div class="card">
<h2>Welcome to VEXARO ✦</h2>
<p>Your world. Your people. Your identity.</p>
<small>A new social world begins here.</small>
</div>
<div class="card">
<h3>Create your first post</h3>
<input id="username" placeholder="Your username">
<textarea id="message" placeholder="What's on your mind?"></textarea>
<button onclick="publish()">Publish Post</button>
</div>
<div id="feed"></div>
</main>
<script>
function publish(){
let user=document.getElementById('username').value.trim();
let msg=document.getElementById('message').value.trim();
if(!user||!msg){alert('Enter username and post');return}
let card=document.createElement('div');
card.className='card';
let title=document.createElement('h3');
title.textContent='@'+user;
let content=document.createElement('p');
content.textContent=msg;
card.append(title,content);
document.getElementById('feed').prepend(card);
document.getElementById('message').value='';
}
</script>
</body>
</html>
