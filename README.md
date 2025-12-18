<!DOCTYPE html>
<html>
<head>
  <title>ToonCraft AI</title>
  <style>
    body { font-family: Arial; background:#111; color:white; text-align:center; padding:20px; }
    textarea { width:90%; height:120px; margin-top:10px; }
    button { padding:10px 20px; margin-top:10px; cursor:pointer; }
    .box { background:#222; padding:20px; border-radius:10px; margin-top:20px; }
    #output { white-space: pre-line; text-align:left; }
  </style>
</head>
<body>

<h1>🎬 ToonCraft AI</h1>
<p>Free Cartoon Script Generator</p>

<div class="box">
  <textarea id="input" placeholder="Idea likho... jaise: Avengers funny cartoon"></textarea>
  <br>
  <button onclick="generate()">Generate Script</button>
  <p id="limit"></p>
</div>

<div class="box">
  <h3>Output:</h3>
  <p id="output"></p>
</div>

<script>
let count = localStorage.getItem("uses") || 0;
const ADMIN_ID = "admin";

function generate() {
  let user = localStorage.getItem("user") || "guest";
  let input = document.getElementById("input").value;

  if (user !== ADMIN_ID && count >= 3) {
    document.getElementById("output").innerText =
      "❌ Free limit over. Upgrade needed.";
    return;
  }

  count++;
  localStorage.setItem("uses", count);

  let script = `
🎥 3D CARTOON SCENE:
Avengers ek jungle me khade hain.

🦸 Iron Man: "Hulk, diet par ho kya?"
💚 Hulk: "HULK KHANA BHUL GAYA!"

😂 Sab hans padte hain.
🎵 Funny background music.

Lesson: Teamwork & laughter!
`;

  document.getElementById("output").innerText = script;
  document.getElementById("limit").innerText =
    user === ADMIN_ID ? "Admin Mode: Unlimited" : "Free uses: " + (3 - count);
}
</script>

</body>
</html>
