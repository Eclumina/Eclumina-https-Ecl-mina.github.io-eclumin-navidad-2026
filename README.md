
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Eclúmin | Una Navidad entre dos mundos</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,500;1,400&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
:root {
  --blue: #91caff;
  --purple: #a58bff;
  --gold: #e9cf91;
  --dark: #090b19;
  --panel: rgba(19, 20, 43, .90);
  --light: #eeeaff;
  --muted: #c6c0df;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  color: var(--light);
  font-family: 'Poppins', sans-serif;
  background:
    radial-gradient(ellipse at 20% 0%, #29234d 0%, transparent 45%),
    radial-gradient(ellipse at 85% 25%, #172d50 0%, transparent 42%),
    linear-gradient(145deg, #090b19, #17152e 55%, #080b1b);
  overflow-x: hidden;
}

button, input, select {
  font-family: inherit;
}

button {
  cursor: pointer;
}

#stars {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  background-image:
    radial-gradient(1px 1px at 10% 20%, #fff 99%, transparent),
    radial-gradient(1px 1px at 80% 30%, #fff 99%, transparent),
    radial-gradient(2px 2px at 40% 70%, #c8c4ff 99%, transparent),
    radial-gradient(1px 1px at 65% 85%, #fff 99%, transparent),
    radial-gradient(1px 1px at 90% 75%, #fff 99%, transparent);
  background-size: 230px 230px;
  opacity: .55;
}

#snow {
  position: fixed;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  z-index: 30;
}

.snowflake {
  position: absolute;
  top: -20px;
  color: white;
  opacity: .65;
  animation: snowfall linear infinite;
}

@keyframes snowfall {
  to {
    transform: translateY(110vh) translateX(35px);
  }
}

.screen {
  display: none;
  min-height: 100vh;
  width: 100%;
  position: relative;
  z-index: 1;
  padding: 35px 20px;
  align-items: center;
  justify-content: center;
  text-align: center;
  animation: appear .7s ease;
}

.screen.active {
  display: flex;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.content {
  width: min(100%, 1000px);
  margin: auto;
  position: relative;
  z-index: 2;
}

.eyebrow {
  color: var(--gold);
  font-family: 'Cinzel', serif;
  letter-spacing: 4px;
  font-size: 12px;
  margin-bottom: 20px;
}

h1, h2, h3 {
  font-family: 'Cinzel', serif;
  font-weight: 500;
}

.main-title {
  font-size: clamp(40px, 8vw, 78px);
  letter-spacing: 7px;
  color: #eeeaff;
  text-shadow: 0 0 35px #a58bff66;
}

.subtitle {
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-size: clamp(18px, 3vw, 25px);
  color: #c6b8e8;
  margin: 16px 0 20px;
}

.description {
  max-width: 620px;
  margin: 0 auto 30px;
  line-height: 1.9;
  color: var(--muted);
  font-size: 14px;
}

.ornament {
  color: var(--gold);
  letter-spacing: 10px;
  margin: 22px 0;
}

.btn {
  border: 1px solid rgba(233,207,145,.6);
  color: #f5f0ff;
  background: linear-gradient(135deg, #40336b, #20294c);
  padding: 13px 25px;
  margin: 7px;
  border-radius: 12px;
  letter-spacing: .8px;
  transition: .3s;
  box-shadow: 0 0 20px #8d7cbd18;
}

.btn:hover {
  background: linear-gradient(135deg, #65518f, #344b76);
  box-shadow: 0 0 25px #a998e755;
  transform: translateY(-3px);
}

.btn.secondary {
  border-color: #827ba9;
  background: rgba(15,18,42,.75);
}

.panel {
  background: var(--panel);
  border: 1px solid #a58bff55;
  border-radius: 22px;
  padding: 28px;
  backdrop-filter: blur(15px);
  box-shadow: 0 15px 55px #0005;
}

.panel-title {
  font-family: 'Cinzel', serif;
  color: var(--gold);
  font-size: 20px;
  margin-bottom: 10px;
}

.small-text {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.8;
}

/* BIENVENIDA */

.menu-scene {
  background:
    radial-gradient(ellipse at center, #39345f 0%, #171a35 50%, #090b19 100%);
}

.menu-emblem {
  font-size: 75px;
  color: var(--gold);
  text-shadow: 0 0 30px #c9a9ff;
  margin-bottom: 10px;
}

/* REGISTRO */

.creator-screen {
  background:
    radial-gradient(ellipse at center, #25284d 0%, #11152c 65%, #090b19);
}

.creator-panel {
  width: min(100%, 570px);
  margin: 25px auto 0;
  text-align: left;
}

.creator-form {
  display: grid;
  gap: 20px;
  margin-top: 25px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.field label {
  color: var(--gold);
  font-family: 'Cinzel', serif;
  font-size: 13px;
  letter-spacing: 1px;
}

.field input,
.field select {
  width: 100%;
  padding: 14px;
  color: #f0eaff;
  background: #10152d;
  border: 1px solid #a58bff66;
  border-radius: 10px;
  outline: none;
  font-size: 14px;
}

.field input:focus,
.field select:focus {
  border-color: var(--blue);
  box-shadow: 0 0 12px #91caff33;
}

.field select option {
  background: #171a35;
}

.creator-note {
  margin-top: 20px;
  color: var(--muted);
  font-size: 12px;
  line-height: 1.8;
}

/* PRESENTACIÓN DE ECLÚMINA */

.presentation {
  background:
    radial-gradient(ellipse at center, #342b5b 0%, #11142c 55%, #080916 100%);
}

.character-frame {
  width: min(100%, 390px);
  height: min(55vh, 480px);
  min-height: 280px;
  margin: 0 auto 20px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.character-frame::before {
  content: "";
  position: absolute;
  width: 85%;
  height: 85%;
  border-radius: 50%;
  background: radial-gradient(circle, #a58bff42, transparent 70%);
  filter: blur(20px);
  animation: auraPulse 4s ease-in-out infinite;
}

.character-image {
  position: relative;
  z-index: 1;
  width: auto;
  height: 100%;
  max-width: 100%;
  object-fit: contain;
  filter: drop-shadow(0 0 25px #b4a1ff44);
  animation: characterEnter 1.5s ease, floating 5s ease-in-out infinite;
  transform-origin: center bottom;
}

.image-error {
  position: absolute;
  z-index: 5;
  max-width: 90%;
  padding: 12px;
  color: #ffe0e0;
  background: rgba(70, 15, 30, .9);
  border: 1px solid #ff9baf;
  border-radius: 10px;
  font-size: 12px;
}

@keyframes characterEnter {
  from {
    opacity: 0;
    transform: translateY(35px) scale(.94);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@keyframes floating {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

@keyframes auraPulse {
  0%, 100% {
    opacity: .55;
    transform: scale(.95);
  }
  50% {
    opacity: 1;
    transform: scale(1.08);
  }
}

.character-name {
  font-size: clamp(30px, 6vw, 48px);
  letter-spacing: 5px;
  color: #f0eaff;
  text-shadow: 0 0 25px #b29cff88;
}

.character-title {
  font-family: 'Playfair Display', serif;
  font-size: 18px;
  color: var(--gold);
  margin-top: 10px;
}

.character-quote {
  margin: 22px auto;
  max-width: 520px;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  color: #c9c2df;
  font-size: 17px;
}

/* HISTORIA */

.story-screen {
  background:
    linear-gradient(to bottom, rgba(7,9,26,.15), rgba(7,9,26,.9)),
    radial-gradient(ellipse at 50% 10%, #50507e, #202447 48%, #080916 100%);
}

.story-content {
  width: min(100%, 950px);
}

.scene {
  min-height: 78vh;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  position: relative;
  border: 1px solid #c5b1ed66;
  border-radius: 18px;
  overflow: hidden;
  padding: 25px;
  background:
    radial-gradient(circle at 80% 15%, #e9e5ff 0 2px, transparent 3px),
    radial-gradient(circle at 20% 30%, #ffffff 0 1px, transparent 2px),
    radial-gradient(ellipse at 50% 0%, #7375a8, transparent 45%),
    linear-gradient(to bottom, #171d43, #273456 55%, #11172d);
  box-shadow: 0 0 40px #7e6bbd22;
}

/* PALACIO */

.castle-image {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center center;
  z-index: 0;
  filter: brightness(.82) saturate(1.08);
}

.castle-fallback {
  position: absolute;
  inset: 0;
  z-index: 1;
  display: none;
  align-items: center;
  justify-content: center;
  padding: 25px;
  color: #ffe0e0;
  background: rgba(30, 10, 30, .85);
  text-align: center;
  font-size: 13px;
}

.scene::after {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
  background: linear-gradient(
    to bottom,
    rgba(8, 10, 28, .08) 0%,
    rgba(8, 10, 28, .04) 38%,
    rgba(8, 10, 28, .38) 70%,
    rgba(8, 10, 28, .78) 100%
  );
}

.moon {
  position: absolute;
  right: 12%;
  top: 9%;
  width: 75px;
  height: 75px;
  background: #e9e4d5;
  border-radius: 50%;
  box-shadow: 0 0 40px #eee8ce88;
  z-index: 2;
}

.trees {
  position: absolute;
  bottom: 30%;
  left: 0;
  right: 0;
  font-size: clamp(28px, 5vw, 48px);
  display: flex;
  justify-content: space-around;
  opacity: .85;
  z-index: 2;
  pointer-events: none;
}

/* ECLÚMINA EN LA HISTORIA */

.story-character {
  position: relative;
  z-index: 3;
  width: 100%;
  height: clamp(280px, 46vh, 440px);
  display: flex;
  align-items: flex-end;
  justify-content: center;
  pointer-events: none;
  margin-bottom: 8px;
}

.story-character::before {
  content: "";
  position: absolute;
  bottom: 0;
  width: 300px;
  height: 300px;
  max-width: 80%;
  border-radius: 50%;
  background: radial-gradient(circle, #a58bff40, transparent 70%);
  filter: blur(18px);
  animation: auraPulse 4s ease-in-out infinite;
}

.story-character-image {
  position: relative;
  z-index: 2;
  display: block;
  height: 100%;
  width: auto;
  max-width: 90%;
  object-fit: contain;
  object-position: bottom center;
  filter: drop-shadow(0 0 22px #b4a1ff66);
  transform-origin: center bottom;
}

/* MOVIMIENTOS */

.story-character.expression-neutral .story-character-image {
  animation: characterBreathing 4s ease-in-out infinite;
}

.story-character.expression-happy .story-character-image {
  animation: happyMovement 1.5s ease-in-out infinite;
}

.story-character.expression-surprised .story-character-image {
  animation: surprisedMovement .65s ease-in-out 2;
}

.story-character.expression-serious .story-character-image {
  animation: seriousMovement 3s ease-in-out infinite;
}

.story-character.expression-sad .story-character-image {
  animation: sadMovement 3s ease-in-out infinite;
}

.story-character.expression-warm .story-character-image {
  animation: warmMovement 3s ease-in-out infinite;
}

@keyframes characterBreathing {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-4px) scale(1.008); }
}

@keyframes happyMovement {
  0%, 100% { transform: translateY(0) rotate(0); }
  50% { transform: translateY(-8px) rotate(1deg); }
}

@keyframes surprisedMovement {
  0%, 100% { transform: scale(1) translateY(0); }
  50% { transform: scale(1.035) translateY(-7px); }
}

@keyframes seriousMovement {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(2px); }
}

@keyframes sadMovement {
  0%, 100% { transform: translateY(2px) rotate(0); }
  50% { transform: translateY(7px) rotate(-1deg); }
}

@keyframes warmMovement {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-5px) scale(1.015); }
}

/* DIÁLOGOS */

.scene-label {
  position: relative;
  z-index: 4;
  font-family: 'Cinzel', serif;
  color: var(--gold);
  letter-spacing: 3px;
  margin-bottom: 15px;
}

.dialogue-box {
  position: relative;
  z-index: 5;
  text-align: left;
  background: rgba(9, 11, 31, .95);
  border: 1px solid #c6b2e477;
  border-radius: 15px;
  padding: 22px;
  backdrop-filter: blur(12px);
  box-shadow: 0 0 25px #0005;
}

.speaker {
  font-family: 'Cinzel', serif;
  color: var(--gold);
  font-size: 15px;
  margin-bottom: 10px;
  letter-spacing: 2px;
}

.dialogue {
  line-height: 1.9;
  color: #eeeaff;
  font-size: 14px;
  white-space: pre-line;
  min-height: 65px;
}

.choices {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
  margin-top: 12px;
}

.choices .btn {
  font-size: 12px;
}

.expression-caption {
  position: relative;
  z-index: 4;
  text-align: center;
  color: #c9c2df;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-size: 12px;
  margin: 5px 0 12px;
  opacity: .8;
}

/* FINAL */

.final-screen {
  background:
    radial-gradient(ellipse at center, #3b315f, #11132c 60%, #080916);
}

.final-message {
  max-width: 680px;
  margin: 25px auto;
  line-height: 2;
  color: #e4dff2;
  font-family: 'Playfair Display', serif;
  font-size: 17px;
}

.signature {
  color: var(--gold);
  font-family: 'Cinzel', serif;
  font-size: 20px;
  margin-top: 30px;
}

/* CRÉDITOS */

.credits-screen {
  background:
    radial-gradient(ellipse at center, #302a52, #11132c 60%, #080916);
}

/* RESPONSIVE */

@media (max-width: 750px) {
  .scene {
    min-height: 82vh;
    padding: 13px;
  }

  .dialogue-box {
    padding: 16px;
  }

  .character-frame {
    height: 42vh;
  }

  .panel {
    padding: 20px;
  }

  .story-character {
    height: 34vh;
    min-height: 230px;
  }

  .moon {
    width: 55px;
    height: 55px;
  }
}

@media (max-width: 420px) {
  .main-title {
    letter-spacing: 4px;
  }

  .btn {
    padding: 12px 18px;
  }

  .eyebrow {
    letter-spacing: 2px;
  }

  .story-character {
    min-height: 205px;
  }

  .dialogue {
    font-size: 13px;
  }
}
</style>
</head>

<body>

<div id="stars"></div>
<div id="snow"></div>

<!-- 01. BIENVENIDA -->

<section id="menu" class="screen menu-scene active">
  <div class="content">
    <div class="menu-emblem">✧</div>

    <p class="eyebrow">UN UNIVERSO, INFINITOS DESTINOS</p>

    <h1 class="main-title">ECLÚMIN</h1>

    <p class="subtitle">Una Navidad entre dos mundos</p>

    <div class="ornament">✦ ───── ✧ ───── ✦</div>

    <p class="description">
      Dos mundos, una celebración y una puerta que espera
      ser descubierta. ¿Te atreves a cruzarla?
    </p>

    <button class="btn" onclick="showScreen('creator')">
      Cruzar el portal
    </button>

    <br>

    <button class="btn secondary" onclick="showScreen('credits')">
      Créditos
    </button>
  </div>
</section>

<!-- 02. REGISTRO -->

<section id="creator" class="screen creator-screen">
  <div class="content">

    <p class="eyebrow">✧ ANTES DE ENTRAR A ECLÚMIN ✧</p>

    <h2 class="main-title" style="font-size:clamp(28px,5vw,48px)">
      Identifícate, viajero
    </h2>

    <p class="description">
      Antes de cruzar el portal, me gustaría saber
      cómo debo llamarte y qué especie te representa.
    </p>

    <div class="panel creator-panel">

      <h3 class="panel-title">Tu llegada a Eclúmin</h3>

      <p class="small-text">
        No necesitas crear un personaje. Tu presencia
        será suficiente para formar parte de esta historia.
      </p>

      <div class="creator-form">

        <div class="field">
          <label for="characterName">¿Cómo te llamas?</label>

          <input
            id="characterName"
            type="text"
            maxlength="20"
            placeholder="Escribe tu nombre"
            autocomplete="off"
          >
        </div>

        <div class="field">
          <label for="characterSpecies">¿Qué especie eres?</label>

          <select id="characterSpecies">
            <option value="wolf">Lobo / Loba</option>
            <option value="cat">Gato / Gata</option>
            <option value="angel">Ángel</option>
            <option value="demon">Demonio</option>
            <option value="human">Humano / Humana</option>
            <option value="dragon">Dragón / Dragona</option>
            <option value="snake">Serpiente / Víbora</option>
            <option value="puma">Puma</option>
            <option value="lynx">Lince</option>
            <option value="deer">Ciervo / Cierva</option>
            <option value="merfolk">Tritón / Sirena</option>
          </select>
        </div>

      </div>

      <p class="creator-note">
        ✧ Tu especie y tu nombre serán utilizados durante
        la conversación. No aparecerá ningún avatar de visitante.
      </p>

    </div>

    <div style="margin-top:25px">

      <button class="btn secondary" onclick="showScreen('menu')">
        Volver
      </button>

      <button class="btn" onclick="saveCharacter()">
        Continuar
      </button>

    </div>

  </div>
</section>

<!-- 03. PRESENTACIÓN DE ECLÚMINA -->

<section id="presentation" class="screen presentation">
  <div class="content">

    <p class="eyebrow">✧ ANTES DE COMENZAR ✧</p>

    <div class="character-frame">

      <img
        class="character-image"
        src="./assets/eclumina-presentacion.png"
        alt="Eclúmina, Emperatriz y Soberana Suprema de Eclúmin"
        onerror="showImageError(this, 'imageError', 'eclumina-presentacion.png')"
      >

      <p id="imageError" class="image-error" hidden></p>

    </div>

    <h2 class="character-name">ECLÚMINA</h2>

    <p class="character-title">
      Emperatriz y Soberana Suprema de este universo
    </p>

    <div class="ornament">✦ ✧ ✦</div>

    <p class="character-quote">
      «Todo universo tiene una esencia.
      Este es el mío».
    </p>

    <button class="btn" onclick="beginStory()">
      Conocer Eclúmin
    </button>

  </div>
</section>

<!-- 04. HISTORIA -->

<section id="story" class="screen story-screen">
  <div class="content story-content">

    <p class="eyebrow">✧ UNA NAVIDAD EN ECLÚMIN ✧</p>

    <div class="scene">

      <div class="moon"></div>

      <img
        class="castle-image"
        src="./assets/palacio-imperial.png"
        alt="Palacio Imperial de Eclúmin"
        onerror="showImageError(this, 'castleFallback', 'palacio-imperial.png')"
      >

      <div class="castle-fallback" id="castleFallback" hidden></div>

      <div class="trees">
        <span>🌲</span>
        <span>🎄</span>
        <span>🌲</span>
        <span>🌲</span>
      </div>

      <div class="story-character expression-neutral" id="storyCharacter">

        <img
          class="story-character-image"
          id="storyCharacterImage"
          src="./assets/eclumina-historia.png"
          alt="Eclúmina conversando con el visitante"
          onerror="showImageError(this, 'storyImageError', 'eclumina-historia.png')"
        >

        <div
          class="image-error"
          id="storyImageError"
          hidden
        ></div>

      </div>

      <p class="expression-caption" id="expressionCaption">
        Eclúmina te observa con curiosidad.
      </p>

      <p class="scene-label" id="sceneLabel">
        El reino de Eclúmin
      </p>

      <div class="dialogue-box">

        <p class="speaker" id="speaker">Eclúmina</p>

        <p class="dialogue" id="dialogue"></p>

        <div class="choices" id="choices"></div>

      </div>

    </div>
  </div>
</section>

<!-- 05. FINAL NAVIDEÑO -->

<section id="final" class="screen final-screen">
  <div class="content">

    <p class="eyebrow">✧ UN MENSAJE PARA TI ✧</p>

    <h2 class="main-title" style="font-size:clamp(30px,6vw,52px)">
      Feliz Navidad
    </h2>

    <div class="ornament">✦ ─── ✧ ─── ✦</div>

    <div class="final-message">
      No todas las Navidades son iguales.

      Algunas están llenas de risas, otras de recuerdos
      y algunas se sienten un poco más silenciosas.

      <br><br>

      No tienes que fingir estar feliz solamente porque
      es Navidad. Tampoco necesitas tenerlo todo resuelto
      ni demostrar que tu año fue perfecto.

      <br><br>

      Si este año fue difícil, si extrañas a alguien
      o si todavía estás intentando seguir adelante,
      recuerda que tu historia aún no termina.

      <br><br>

      Sobrevivir a un año complicado también es
      una forma de valentía.

      <br><br>

      Gracias por cruzar este portal y formar parte
      de Eclúmin.

      <br><br>

      Siempre tendrás un lugar al que volver.
    </div>

    <p class="signature">Con cariño, Eclúmina.</p>

    <p class="character-title">💙 Feliz Navidad, Lumíblis 💙</p>

    <button class="btn" onclick="showScreen('menu')">
      Volver al inicio
    </button>

  </div>
</section>

<!-- 06. CRÉDITOS -->

<section id="credits" class="screen credits-screen">
  <div class="content panel">

    <p class="eyebrow">✧ DETRÁS DE ESTE UNIVERSO ✧</p>

    <h2 class="main-title" style="font-size:clamp(30px,6vw,50px)">
      ECLÚMIN
    </h2>

    <div class="ornament">✦ ─── ✧ ─── ✦</div>

    <p class="description">
      Una Navidad entre dos mundos.
      <br>
      Una experiencia creada con cariño para todos los Lumíblis.
      <br><br>
      Gracias por cruzar el portal y formar parte de esta historia.
    </p>

    <p class="signature">Con cariño, Eclúmina.</p>

    <button class="btn" onclick="showScreen('menu')">
      Volver al inicio
    </button>

  </div>
</section>

<script>

/* NIEVE */

const snow = document.getElementById('snow');

for (let i = 0; i < 65; i++) {
  const flake = document.createElement('span');

  flake.className = 'snowflake';
  flake.textContent = '❄';

  flake.style.left = Math.random() * 100 + '%';
  flake.style.fontSize = (7 + Math.random() * 12) + 'px';
  flake.style.animationDuration = (6 + Math.random() * 12) + 's';
  flake.style.animationDelay = (Math.random() * 10) + 's';

  snow.appendChild(flake);
}

/* AVISOS DE IMÁGENES */

function showImageError(image, errorId, fileName) {
  image.style.display = 'none';

  const error = document.getElementById(errorId);

  if (!error) return;

  error.hidden = false;

  if (errorId === 'castleFallback') {
    error.style.display = 'flex';
  }

  error.textContent =
    'No se pudo cargar "' + fileName +
    '". Comprueba que esté dentro de la carpeta assets y que el nombre y la extensión sean correctos.';
}

/* CAMBIO DE PANTALLAS */

function showScreen(id) {
  document.querySelectorAll('.screen').forEach(screen => {
    screen.classList.remove('active');
  });

  const target = document.getElementById(id);

  if (target) {
    target.classList.add('active');
  }

  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  });
}

/* DATOS DEL VISITANTE */

let visitor = {
  name: 'Viajero',
  species: 'human',
  speciesName: 'Humano / Humana'
};

/* ESPECIES */

function getSpeciesName(species) {
  const names = {
    wolf: 'Lobo / Loba',
    cat: 'Gato / Gata',
    angel: 'Ángel',
    demon: 'Demonio',
    human: 'Humano / Humana',
    dragon: 'Dragón / Dragona',
    snake: 'Serpiente / Víbora',
    puma: 'Puma',
    lynx: 'Lince',
    deer: 'Ciervo / Cierva',
    merfolk: 'Tritón / Sirena'
  };

  return names[species] || 'Viajero';
}

/* GUARDAR DATOS */

function saveCharacter() {
  const nameInput = document.getElementById('characterName');
  const species = document.getElementById('characterSpecies').value;
  const name = nameInput.value.trim();

  if (!name) {
    nameInput.focus();
    nameInput.placeholder = 'Primero escribe tu nombre';
    return;
  }

  visitor = {
    name: name,
    species: species,
    speciesName: getSpeciesName(species)
  };

  showScreen('presentation');
}

/* PERSONALIZAR TEXTO */

function personalizeText(text) {
  return text
    .replaceAll('{nombre}', visitor.name)
    .replaceAll('{especie}', visitor.speciesName);
}

/* EXPRESIONES */

const expressions = {
  neutral: {
    className: 'expression-neutral',
    caption: 'Eclúmina te observa con curiosidad.'
  },

  happy: {
    className: 'expression-happy',
    caption: 'Eclúmina sonríe con entusiasmo.'
  },

  surprised: {
    className: 'expression-surprised',
    caption: 'Eclúmina parece sorprendida.'
  },

  serious: {
    className: 'expression-serious',
    caption: 'Eclúmina adopta una expresión serena.'
  },

  sad: {
    className: 'expression-sad',
    caption: 'Su mirada se vuelve más delicada.'
  },

  warm: {
    className: 'expression-warm',
    caption: 'Eclúmina te mira con calidez.'
  }
};

/* CAMBIAR EXPRESIÓN */

function setExpression(expressionName) {
  const character = document.getElementById('storyCharacter');

  const expression =
    expressions[expressionName] || expressions.neutral;

  character.classList.remove(
    'expression-neutral',
    'expression-happy',
    'expression-surprised',
    'expression-serious',
    'expression-sad',
    'expression-warm'
  );

  character.classList.add(expression.className);

  document.getElementById('expressionCaption').textContent =
    expression.caption;
}

/* INICIAR HISTORIA */

function beginStory() {
  showScreen('story');
  renderScene('arrival');
}

/* ESCENAS */

const scenes = {

  arrival: {
    label: 'El reino de Eclúmin',
    expression: 'surprised',
    speaker: 'Eclúmina',
    text: 'Vaya... parece que tenemos una visita inesperada.\n\nBienvenido a Eclúmin, {nombre}. Has llegado en una noche bastante especial.',
    choices: [
      { text: '¡Es un lugar precioso!', next: 'beautiful' },
      { text: '¿Dónde estoy exactamente?', next: 'where' }
    ]
  },

  beautiful: {
    label: 'El reino de Eclúmin',
    expression: 'happy',
    speaker: 'Eclúmina',
    text: 'Me alegra que te guste, {nombre}. Este lugar guarda innumerables historias, y cada rincón tiene algo que contar.',
    choices: [
      { text: '¿Qué clase de historias?', next: 'universe' },
      { text: '¿Tú eres la encargada de este lugar?', next: 'sovereign' }
    ]
  },

  where: {
    label: 'El reino de Eclúmin',
    expression: 'neutral',
    speaker: 'Eclúmina',
    text: 'Te encuentras en Eclúmin, un universo donde distintos mundos, seres e historias coexisten. Un lugar que nunca deja de transformarse.\n\nY por lo que veo, tú eres {especie}, ¿verdad?',
    choices: [
      { text: '¿Y tú eres la encargada de todo esto?', next: 'sovereign' },
      { text: 'Me gustaría conocer esos mundos.', next: 'worlds' }
    ]
  },

  universe: {
    label: 'Un universo de posibilidades',
    expression: 'warm',
    speaker: 'Eclúmina',
    text: 'Existen mundos distintos, personajes con sus propias historias y lugares que quizá todavía no has descubierto.\n\nY aunque cada uno tiene su propia esencia, todos forman parte de algo mucho más grande.',
    choices: [
      { text: '¿Y tú eres la encargada de todo esto?', next: 'sovereign' },
      { text: 'Me gustaría conocer esos mundos.', next: 'worlds' }
    ]
  },

  sovereign: {
    label: 'La soberana de Eclúmin',
    expression: 'serious',
    speaker: 'Eclúmina',
    text: 'Soy Eclúmina, Emperatriz y Soberana Suprema de este universo. Eclúmin es mi esencia, y su existencia está ligada a la mía.',
    choices: [
      { text: 'Es un honor conocerte.', next: 'christmas' },
      { text: 'Me gustaría conocer más de Eclúmin.', next: 'worlds' }
    ]
  },

  worlds: {
    label: 'Un universo de posibilidades',
    expression: 'happy',
    speaker: 'Eclúmina',
    text: 'Entonces espero que tengas curiosidad, {nombre}. Aquí siempre habrá algo nuevo por descubrir. Después de todo, una historia nunca termina cuando aparece una nueva puerta.',
    choices: [
      { text: 'Quiero seguir descubriendo.', next: 'christmas' }
    ]
  },

  christmas: {
    label: 'La Navidad en Eclúmin',
    expression: 'warm',
    speaker: 'Eclúmina',
    text: 'Pero dejemos las presentaciones por un momento. Hoy no es una noche cualquiera.\n\nLa Navidad ha llegado a Eclúmin, y nuestros habitantes llevan días preparando esta celebración.\n\nHay luces por todas partes, adornos, regalos y, por supuesto, algunas sorpresas.',
    choices: [
      { text: '¡Quiero verlo todo!', next: 'celebrate' },
      { text: '¿Todos celebran la Navidad aquí?', next: 'traditions' }
    ]
  },

  celebrate: {
    label: 'Preparativos navideños',
    expression: 'happy',
    speaker: 'Eclúmina',
    text: '¡Ja, ja! Veo que tienes entusiasmo, {nombre}. Entonces no perdamos más tiempo. Hay mucho que mostrarte.',
    choices: [
      { text: '¡Vamos!', next: 'meaning' }
    ]
  },

  traditions: {
    label: 'Preparativos navideños',
    expression: 'warm',
    speaker: 'Eclúmina',
    text: 'Cada habitante tiene su propia manera de vivir estas fechas. Algunos disfrutan de las reuniones, otros de los pequeños detalles y otros simplemente encuentran alegría en compartir un momento con los demás.',
    choices: [
      { text: 'Eso suena muy bonito.', next: 'meaning' }
    ]
  },

  meaning: {
    label: 'Antes de la celebración',
    expression: 'serious',
    speaker: 'Eclúmina',
    text: '¿Sabes? Hay algo que siempre me ha parecido especial de estas fechas.\n\nNo son solamente los regalos, las decoraciones o las celebraciones. Son los momentos que compartimos, las personas que encontramos y los recuerdos que construimos.',
    choices: [
      { text: '¿Y qué significa la Navidad para ti?', next: 'answer' }
    ]
  },

  answer: {
    label: 'Antes de la celebración',
    expression: 'warm',
    speaker: 'Eclúmina',
    text: 'Para mí, significa recordar que incluso en medio de la oscuridad puede existir luz. Que las diferencias no tienen por qué separarnos y que siempre podemos encontrar motivos para compartir algo bueno.',
    choices: [
      { text: 'Me gustaría recordar eso.', next: 'farewell' }
    ]
  },

  farewell: {
    label: 'Un deseo para ti',
    expression: 'sad',
    speaker: 'Eclúmina',
    text: 'Me alegra que hayas compartido esta noche conmigo, {nombre}.\n\nAntes de despedirnos, quisiera regalarte unas palabras. No son un hechizo ni una promesa... simplemente un deseo sincero para ti.',
    choices: [
      { text: 'Quiero escucharlas.', next: 'final' }
    ]
  }

};

/* MOSTRAR ESCENA */

function renderScene(sceneId) {

  if (sceneId === 'final') {
    showScreen('final');
    return;
  }

  const scene = scenes[sceneId];

  if (!scene) return;

  document.getElementById('sceneLabel').textContent =
    scene.label;

  document.getElementById('speaker').textContent =
    scene.speaker;

  document.getElementById('dialogue').textContent =
    personalizeText(scene.text);

  setExpression(scene.expression);

  const choices = document.getElementById('choices');

  choices.innerHTML = '';

  scene.choices.forEach(choice => {

    const button = document.createElement('button');

    button.className = 'btn';
    button.textContent = choice.text;

    button.onclick = () => {
      renderScene(choice.next);
    };

    choices.appendChild(button);

  });

}

</script>

</body>
</html>
