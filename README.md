<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Minecraft Packs</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <h1>Minecraft Texture Packs</h1>
  <input type="text" id="search" placeholder="Search texture packs...">
</header>

<section id="packs">
  <div class="card" data-name="faithful">
    <img src="https://i.imgur.com/8Km9tLL.png">
    <h3>Faithful Pack</h3>
    <a href="https://example.com/pack.zip" class="btn">Download</a>
  </div>

  <div class="card" data-name="barebones">
    <img src="https://i.imgur.com/8Km9tLL.png">
    <h3>Bare Bones</h3>
    <a href="https://example.com/pack.zip" class="btn">Download</a>
  </div>

  <div class="card" data-name="vanilla">
    <img src="https://i.imgur.com/8Km9tLL.png">
    <h3>Vanilla+</h3>
    <a href="https://example.com/pack.zip" class="btn">Download</a>
  </div>
</section>

<section id="shader">
  <h2>Find Best Shader</h2>

  <select id="ram">
    <option value="2">2 GB RAM</option>
    <option value="4">4 GB RAM</option>
    <option value="6">6 GB RAM</option>
    <option value="8">8+ GB RAM</option>
  </select>

  <button onclick="findShader()">Find Shader</button>
  <p id="result"></p>
</section>

<script src="script.js"></script>
</body>
</html>
