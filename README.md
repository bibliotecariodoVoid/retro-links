# retro-links
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Retro Links</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');
    body {
      font-family: 'Press Start 2P', cursive;
      background: #1a1a1a url("https://www.transparenttextures.com/patterns/dark-mosaic.png");
      color: #f5f5f5;
    }
    .pixel-border {
      border: 4px solid #00ffcc;
      box-shadow: 0 0 12px #00ffcc;
    }
    a {
      color: #00ffcc;
    }
    a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Header -->
  <header class="bg-black p-4 text-center pixel-border">
    <h1 class="text-2xl text-[#00ffcc]">RETRO LINKS</h1>
    <p class="text-xs text-gray-300 mt-2">Pokémon • Mario • Zelda vibes</p>
  </header>

  <!-- Tabs -->
  <nav class="flex justify-center bg-gray-900 text-white pixel-border mt-4 mx-6 rounded">
    <button class="tab px-4 py-2 hover:bg-[#00ffcc] hover:text-black" onclick="showTab('gba')">🎮 GBA</button>
    <button class="tab px-4 py-2 hover:bg-[#00ffcc] hover:text-black" onclick="showTab('psp')">🕹 PSP</button>
    <button class="tab px-4 py-2 hover:bg-[#00ffcc] hover:text-black" onclick="showTab('nds')">📱 NDS</button>
  </nav>

  <!-- Content -->
  <main class="flex-grow p-6">
    <div id="gba" class="tab-content">
      <h2 class="text-xl mb-3 text-[#00ffcc]">🎮 Jogos de GBA (MyBoy)</h2>
      <ul class="list-disc list-inside space-y-2">
        <li><a href="#">Pokémon Fire Red</a></li>
        <li><a href="#">Super Mario Advance 2</a></li>
      </ul>
    </div>

    <div id="psp" class="tab-content hidden">
      <h2 class="text-xl mb-3 text-[#00ffcc]">🕹 Jogos de PSP</h2>
      <ul class="list-disc list-inside space-y-2">
        <li><a href="#">God of War: Chains of Olympus</a></li>
        <li><a href="#">Crisis Core: Final Fantasy VII</a></li>
      </ul>
    </div>

    <div id="nds" class="tab-content hidden">
      <h2 class="text-xl mb-3 text-[#00ffcc]">📱 Jogos de NDS</h2>
      <ul class="list-disc list-inside space-y-2">
        <li><a href="#">Pokémon Black</a></li>
        <li><a href="#">Zelda: Phantom Hourglass</a></li>
      </ul>
    </div>
  </main>

  <!-- Footer -->
  <footer class="bg-black text-gray-400 p-3 text-center text-xs pixel-border">
    Feito para a comunidade ❤️ | Retro Links
  </footer>

  <script>
    function showTab(tab) {
      document.querySelectorAll('.tab-content').forEach(div => div.classList.add('hidden'));
      document.getElementById(tab).classList.remove('hidden');
    }
  </script>
</body>
</html>
