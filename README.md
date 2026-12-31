
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BETY Gaming Hub</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#101522;
 color:white;
 font-family:Arial,sans-serif;
}
header{
 padding:22px;
 background:#192238;
 display:flex;
 justify-content:space-between;
 align-items:center;
}
.logo{font-size:27px;font-weight:bold;color:#35e6b0}
.points{
 background:#293750;
 padding:10px 15px;
 border-radius:20px;
}
.hero{
 margin:18px;
 padding:25px;
 border-radius:18px;
 background:linear-gradient(135deg,#174d59,#263b75);
}
.hero h1{font-size:30px;margin:0 0 10px}
.hero p{color:#d4e7f5}
h2{padding:0 18px}
.categories{
 display:flex;
 overflow-x:auto;
 gap:10px;
 padding:0 18px 15px;
}
.category{
 background:#253149;
 padding:12px 18px;
 border-radius:20px;
 white-space:nowrap;
}
.games{
 display:grid;
 grid-template-columns:repeat(2,1fr);
 gap:14px;
 padding:15px 18px;
}
.game{
 background:#1c273b;
 padding:15px;
 border-radius:15px;
 text-align:center;
}
.game .emoji{font-size:40px}
.game h3{margin:10px 0}
.game button{
 background:#35e6b0;
 border:0;
 padding:10px 22px;
 border-radius:20px;
 font-weight:bold;
}
footer{
 text-align:center;
 padding:25px;
 color:#8b9bb5;
}
</style>
</head>
<body>

<header>
 <div class="logo">BETY</div>
 <div class="points">⭐ 0 Points</div>
</header>

<section class="hero">
 <h1>Welcome to BETY!</h1>
 <p>Play Games. Enjoy Every Moment.</p>
 <strong>200 Games Coming Soon</strong>
</section>

<h2>Categories</h2>
<div class="categories">
 <div class="category">🔥 Action</div>
 <div class="category">🏎 Racing</div>
 <div class="category">🧩 Puzzle</div>
 <div class="category">⚽ Sports</div>
 <div class="category">🎯 Arcade</div>
 <div class="category">🌍 Adventure</div>
</div>

<h2>Popular Games</h2>
<div class="games" id="games"></div>

<footer>BETY Gaming Hub © 2027</footer>

<script>
const games=[
 ["🏎️","Speed Racing"],
 ["🧩","Puzzle Master"],
 ["🏀","Basketball"],
 ["🎯","Target Challenge"],
 ["🚀","Space Adventure"],
 ["🐍","Snake Game"],
 ["♟️","Chess"],
 ["🧠","Brain Test"],
 ["⚽","Football"],
 ["🏃","Runner Game"]
];

const container=document.getElementById("games");

games.forEach(game=>{
 const card=document.createElement("div");
 card.className="game";
 card.innerHTML=`
 <div class="emoji">${game[0]}</div>
 <h3>${game[1]}</h3>
 <button onclick="alert('${game[1]} Coming Soon!')">
 PLAY
 </button>`;
 container.appendChild(card);
});
</script>

</body>
</html>
