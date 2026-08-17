<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pour Radji — Habib</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Caveat:wght@600&family=Great+Vibes&family=Poppins:ital,wght@0,300;0,400;1,300&display=swap');

    * { box-sizing: border-box; margin: 0; padding: 0; }
    
    body {
      background: radial-gradient(circle at center, #3b0726 0%, #0d0109 100%);
      color: #ffffff;
      font-family: 'Poppins', sans-serif;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px 0;
      overflow-x: hidden;
    }

    /* Étoiles scintillantes */
    .stars {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: radial-gradient(2px 2px at 30px 40px, #ffd700, transparent),
                  radial-gradient(2px 2px at 70px 120px, #ffb6c1, transparent),
                  radial-gradient(2px 2px at 150px 80px, #ffffff, transparent);
      background-repeat: repeat;
      background-size: 250px 250px;
      opacity: 0.6;
      animation: twinkle 3s infinite ease-in-out;
      z-index: 1;
    }

    /* Étape 1 : Bouton d'entrée */
    #trigger-btn {
      z-index: 10;
      font-family: 'Caveat', cursive;
      font-size: 2.3rem;
      color: #ffe6a7;
      cursor: pointer;
      padding: 20px;
      text-shadow: 0 0 15px rgba(255, 230, 167, 0.8);
      animation: float 2.5s infinite ease-in-out;
      text-align: center;
    }

    /* Étape 2 : L'interface principale */
    #secret-interface {
      display: none;
      z-index: 10;
      flex-direction: column;
      align-items: center;
      max-width: 650px;
      width: 90%;
    }

    #welcome-banner {
      font-family: 'Great Vibes', cursive;
      font-size: 3.2rem;
      color: #ffb6c1;
      text-shadow: 0 0 25px #ff0055;
      margin-bottom: 20px;
      text-align: center;
      opacity: 1;
      transition: all 1s ease;
    }

    #heart-stage {
      display: none;
      opacity: 0;
      flex-direction: column;
      align-items: center;
      transition: opacity 1.5s ease;
      width: 100%;
    }

    /* --- VRAI CŒUR ROUGE ANIMÉ --- */
    .real-heart {
      position: relative;
      width: 100px;
      height: 100px;
      margin: 40px 0 60px 0;
      background: linear-gradient(135deg, #ff0055 0%, #ff527b 50%, #990033 100%);
      transform: rotate(-45deg);
      cursor: pointer;
      box-shadow: 0 15px 35px rgba(255, 0, 85, 0.6);
      animation: heartBeat 1.2s infinite ease-in-out;
      transition: all 0.8s ease;
    }

    .real-heart::before,
    .real-heart::after {
      content: "";
      position: absolute;
      width: 100px;
      height: 100px;
      background: inherit;
      border-radius: 50%;
    }

    .real-heart::before { top: -50px; left: 0; }
    .real-heart::after { left: 50px; top: 0; }

    /* Reflet de brillance */
    .heart-shine {
      position: absolute;
      width: 25px;
      height: 40px;
      background: rgba(255, 255, 255, 0.5);
      border-radius: 50%;
      top: -25px;
      left: 10px;
      transform: rotate(30deg);
      z-index: 5;
      filter: blur(1px);
    }

    .real-heart.open {
      transform: rotate(-45deg) scale(1.4);
      opacity: 0;
    }

    /* Container de la lettre avec défilement */
    .letter-container {
      display: none;
      opacity: 0;
      flex-direction: column;
      gap: 25px;
      width: 100%;
      transition: opacity 1.5s ease;
    }

    .letter-card {
      background: rgba(255, 255, 255, 0.07);
      padding: 30px 25px;
      border-radius: 25px;
      border: 1px solid rgba(255, 182, 193, 0.3);
      backdrop-filter: blur(15px);
      box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
      text-align: center;
    }

    .letter-card h3 {
      font-family: 'Great Vibes', cursive;
      font-size: 2.2rem;
      color: #ffb6c1;
      margin-bottom: 15px;
    }

    .letter-card p {
      font-size: 1.1rem;
      line-height: 1.8;
      color: #fff0f3;
      font-style: italic;
    }

    .scroll-hint {
      font-size: 0.95rem;
      color: #ffe6a7;
      margin-top: 15px;
      font-style: normal;
      animation: float 2s infinite ease-in-out;
    }

    .signature {
      font-family: 'Great Vibes', cursive;
      font-size: 2.5rem;
      color: #ffb6c1;
      margin-top: 15px;
      text-shadow: 0 0 15px rgba(255, 182, 193, 0.8);
    }

    @keyframes twinkle { 0%, 100% { opacity: 0.3; } 50% { opacity: 0.8; } }
    @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
    @keyframes heartBeat {
      0%, 100% { transform: rotate(-45deg) scale(1); }
      50% { transform: rotate(-45deg) scale(1.18); }
    }
  </style>
</head>
<body>

  <div class="stars"></div>

  <!-- Étape 1 -->
  <div id="trigger-btn" onclick="startExperience()">✨ Touche doucement ici, Radji... ✨</div>

  <!-- Étape 2 -->
  <div id="secret-interface">
    <div id="welcome-banner">Bienvenue à la plus belle des femmes...</div>

    <div id="heart-stage">
      <div class="real-heart" id="heart" onclick="openHeart()">
        <div class="heart-shine"></div>
      </div>

      <!-- La Lettre à défiler -->
      <div class="letter-container" id="letter">
        
        <div class="letter-card">
          <h3>Radji, mon cœur...</h3>
          <p>
            Certains regards illuminent une journée, mais le tien a le pouvoir d'éclairer tout mon univers. Si ce doux instant existe aujourd'hui, c'est simplement parce que tu mérites ce qu'il y a de plus beau, de plus pur et de plus sincère.
          </p>
          <div class="scroll-hint">👇 <i>Fais défiler vers le bas pour la suite...</i></div>
        </div>

        <div class="letter-card">
          <h3>Un instant gravé</h3>
          <p>
            Tu tiens entre tes mains bien plus qu'un simple message : tu tiens une pensée qui ne s'éteint jamais, celle d'un cœur qui bat plus fort à chaque fois que ton prénom traverse mon esprit.<br><br>
            Chaque seconde à tes côtés a la valeur d'un trésor.
          </p>
          <div class="scroll-hint">👇 <i>Encore un peu plus bas...</i></div>
        </div>

        <div class="letter-card">
          <h3>Pour toujours</h3>
          <p>
            Merci d'être cette lumière si précieuse dans ma vie.
          </p>
          <div class="signature">— Ton amoureux, Habib ❤️</div>
        </div>

      </div>
    </div>
  </div>

  <script>
    function startExperience() {
      document.getElementById('trigger-btn').style.display = 'none';
      const mainInterface = document.getElementById('secret-interface');
      mainInterface.style.display = 'flex';

      setTimeout(() => {
        const banner = document.getElementById('welcome-banner');
        banner.style.opacity = '0';
        banner.style.transform = 'translateY(-20px)';

        setTimeout(() => {
          banner.style.display = 'none';
          const heartStage = document.getElementById('heart-stage');
          heartStage.style.display = 'flex';
          setTimeout(() => { heartStage.style.opacity = '1'; }, 50);
        }, 1000); // Correspond au temps de transition CSS (1s)
      }, 3000);
    }

    function openHeart() {
      const heart = document.getElementById('heart');
      heart.classList.add('open');

      setTimeout(() => {
        heart.style.display = 'none';
        const letter = document.getElementById('letter');
        letter.style.display = 'flex';
        setTimeout(() => { letter.style.opacity = '1'; }, 50);
      }, 800);
    }
  </script>
</body>
</html>
