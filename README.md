<!DOCTYPE html> 
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Carta Secreta de Fetuchini142</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      margin: 0;
      padding: 0;
      background-color: #dcedc1;
    }
    .screen {
      display: none;
      justify-content: center;
      align-items: center;
      height: 100vh;
      text-align: center;
    }
    .active {
      display: flex;
    }
    .password-screen {
      flex-direction: column;
    }
    .keypad {
      display: grid;
      grid-template-columns: repeat(3, 60px);
      gap: 10px;
      margin-top: 20px;
      justify-content: center;
    }
    .key {
      background-color: #b5ead7;
      border: none;
      border-radius: 10px;
      font-size: 20px;
      padding: 15px;
      cursor: pointer;
      transition: background 0.2s;
    }
    .key:hover {
      background-color: #ffdfba;
    }
    .input-display {
      font-size: 24px;
      margin-top: 20px;
      letter-spacing: 8px;
    }
    .notepad {
      background-color: #b5ead7;
      border: 4px solid #fff1e6;
      padding: 20px;
      border-radius: 20px;
      width: 90%;
      max-width: 500px;
      text-align: left;
      font-family: 'Comic Sans MS', cursive, sans-serif;
      line-height: 1.6;
    }
    .notepad h3 {
      margin-top: 0;
    }
  </style>
</head>
<body>
<div id="passwordScreen" class="screen password-screen active">
  <h2>🔒 Pon contraseña amor 
  </h2>
  <div class="input-display" id="inputDisplay">••••</div>
  <div class="keypad">
    <button class="key" onclick="enterDigit('1')">1</button>
    <button class="key" onclick="enterDigit('2')">2</button>
    <button class="key" onclick="enterDigit('3')">3</button>
    <button class="key" onclick="enterDigit('4')">4</button>
    <button class="key" onclick="enterDigit('5')">5</button>
    <button class="key" onclick="enterDigit('6')">6</button>
    <button class="key" onclick="enterDigit('7')">7</button>
    <button class="key" onclick="enterDigit('9')">9</button>
    <button class="key" onclick="enterDigit('8')">8</button>
    <div></div>
    <button class="key" onclick="enterDigit('0')">0</button>
    <div></div>
  </div>
</div>
<div id="notepadScreen" class="screen">
  <div class="notepad">
    <h3> 12 de diciembre de 2026 </h3>
    <h4> Mi Amada Genesis </h4>
    <p>
      Hola amor,hoy dia cumplimos 7 meses y la verdad esque me siento completamente amado, me comprendes muy bien y PESE A LOS PROBLEMAS
      todo va a pasar y te quiero decir esto
    </p>
    <p>
      Jamas pense que llegariamos a este punto, cada abrazo, cada beso, cada accion que hemos hecho el uno por el otro, eres de las razones
      por las cuales voy al colegio todos los dias, te amo, te adoro y muchas veces me he reprimido a decirlo, pero enserio
      eres el amor de mi vida en todos los sentidos, espero que duremos mucho más.
    </p>
    <p>
      RARA VEZ me encuentro con una persona como tu, y tu te ganaste mi corazon entero, cada parte de el
      y de lo que soy yo
    </p>
    <p>
      Te amo profundamente. ♡
      
    </p>
  </div>
</div>
<script>
  const correctPassword = '0512';
  let input = '';
  function enterDigit(digit) {
    if (input.length < 4) {
      input += digit;
    }
    const display = document.getElementById('inputDisplay');
    display.textContent = input.padEnd(4, '•');
    if (input.length === 4) {
      if (input === correctPassword) {
        document.getElementById('passwordScreen').classList.remove('active');
        document.getElementById('notepadScreen').classList.add('active');
      } else {
        alert('Contraseña incorecta, intenta de nuevo');
        input = '';
        display.textContent = '••••';
      }
    }
  }
</script>
</body>
</html>
