
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Sal ♡</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500&family=Playfair+Display:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #fff8f8;
  color: #795d67;
  font-family: 'DM Sans', sans-serif;
  min-height: 100vh;
}

.page {
  min-height: 100vh;
  display: none;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 30px 24px;
  animation: fade 1s ease;
}

.page.active {
  display: flex;
}

@keyframes fade {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

.small {
  font-size: 10px;
  letter-spacing: 4px;
  color: #c69ba9;
  text-transform: uppercase;
  margin-bottom: 25px;
}

h1, h2 {
  font-family: 'Playfair Display', serif;
  font-weight: 400;
}

h1 {
  font-size: 42px;
  margin-bottom: 15px;
}

h2 {
  font-size: 30px;
  margin-bottom: 20px;
}

p {
  font-size: 13px;
  line-height: 2;
  color: #987e88;
}

button {
  border: none;
  padding: 13px 30px;
  background: #e8b9c7;
  color: white;
  border-radius: 30px;
  margin-top: 28px;
  font-family: inherit;
  font-size: 12px;
  cursor: pointer;
  transition: .3s;
}

button:hover {
  background: #d79eaf;
  transform: translateY(-3px);
}

input {
  width: 220px;
  padding: 14px;
  margin-top: 25px;
  border: 1px solid #e9cbd3;
  background: #fffdfd;
  border-radius: 12px;
  text-align: center;
  outline: none;
  color: #795d67;
  letter-spacing: 5px;
  font-size: 17px;
}

input:focus {
  border-color: #c997a8;
}

.hint {
  margin-top: 13px;
  font-size: 10px;
  color: #c39aa6;
}

.heart {
  color: #d9a5b4;
  font-size: 43px;
  margin-bottom: 20px;
}

.card {
  max-width: 390px;
  width: 100%;
  background: #fffdfd;
  padding: 35px 27px;
  border: 1px solid #f3e5e9;
  border-radius: 20px;
  box-shadow: 0 10px 35px #d9bac333;
}

.letter {
  text-align: left;
  white-space: pre-line;
  font-size: 13px;
  line-height: 2.2;
  color: #856c76;
}

.letter strong {
  color: #b47e91;
  font-weight: 500;
}

.signature {
  margin-top: 25px;
  text-align: right;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-size: 17px;
  color: #bd899a;
}

.date {
  font-size: 11px;
  letter-spacing: 3px;
  color: #b78e9c;
  margin-bottom: 25px;
}

.flower {
  width: 260px;
  max-width: 90%;
  margin: 15px auto;
  animation: appear 2s ease;
}

@keyframes appear {
  from { opacity: 0; transform: scale(.8); }
  to { opacity: 1; transform: scale(1); }
}

.end-note {
  margin-top: 15px;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-size: 18px;
  color: #ad8491;
}

#error {
  font-size: 11px;
  color: #cb8298;
  margin-top: 12px;
}
</style>
</head>

<body>

<!-- PAGE 1 : WELCOME -->
<section class="page active" id="page1">

  <div class="small">a little surprise for someone special</div>

  <div class="heart">♡</div>

  <h1>Hi, Sal.</h1>

  <p>
    Someone made a little something<br>
    just for you.
  </p>

  <p style="margin-top:12px">
    I hope you like it.
  </p>

  <button onclick="showPage('page2')">
    let's open it ♡
  </button>

</section>


<!-- PAGE 2 : SECRET CODE -->
<section class="page" id="page2">

  <div class="small">a little question</div>

  <div class="heart">୨୧</div>

  <h2>One little secret...</h2>

  <p>
    Before you continue,<br>
    enter our special date.
  </p>

  <input
    type="password"
    id="code"
    placeholder="••••"
    maxlength="4"
    inputmode="numeric"
  >

  <p class="hint">a date that means a lot to us ♡</p>

  <button onclick="checkCode()">unlock my gift</button>

  <div id="error"></div>

</section>


<!-- PAGE 3 : LETTER -->
<section class="page" id="page3">

  <div class="small">a letter for you</div>

  <div class="card">

    <div class="date">15 OCTOBER ♡</div>

    <h2>Dear, Sal.</h2>

    <div class="letter">
      makasih yaa, karena udah mau sm aku sksksk, makasii juga udah mau terbuka sama aku, jujur ak happy banget bused waktu km mau cerita cerita ke ak, kayak ak rasa, ak bakal ceritain ke satu duniaaaa

      <br><br>

      aku seneng bisa jadi salah satu orang yang kamu percaya buat berbagi cerita.

      semoga kita bisa terus saling terbuka, saling cerita, dan jadi tempat pulang satu sama lain.

      <br><br>

      thank you for being here, Sal.

      i'm really happy it's you.
    </div>

    <div class="signature">
      with love, ♡
    </div>

  </div>

  <button onclick="showPage('page4')">
    one more thing...
  </button>

</section>


<!-- PAGE 4 : FLOWER SURPRISE -->
<section class="page" id="page4">

  <div class="small">just for you</div>

  <h2>Flowers for you, Sal.</h2>

  <p>
    If I could give you something today,<br>
    it would be these little flowers.
  </p>

  <!-- Illustrated blue tulip bouquet -->
  <svg class="flower" viewBox="0 0 300 320"
       xmlns="http://www.w3.org/2000/svg">

    <!-- stems -->
    <g fill="none" stroke="#789c86" stroke-width="4"
       stroke-linecap="round">
      <path d="M150 215 Q120 150 75 72"/>
      <path d="M150 215 Q145 140 125 50"/>
      <path d="M150 215 Q160 135 175 65"/>
      <path d="M150 215 Q185 145 225 85"/>
      <path d="M150 215 Q110 155 105 105"/>
      <path d="M150 215 Q190 155 195 110"/>
    </g>

    <!-- leaves -->
    <g fill="#91b49b">
      <path d="M137 180 Q95 135 88 160 Q110 185 137 180"/>
      <path d="M160 170 Q195 130 208 150 Q190 180 160 170"/>
      <path d="M142 200 Q105 175 98 190 Q120 210 142 200"/>
    </g>

    <!-- tulips -->
    <g fill="#91b9dc" stroke="#759fc8" stroke-width="1.5">
      <path d="M60 80 Q45 52 60 35 Q70 49 75 30 Q90 48 92 75 Q80 91 60 80Z"/>
      <path d="M110 60 Q100 30 115 15 Q125 31 135 15 Q145 40 133 62Z"/>
      <path d="M160 70 Q155 39 174 25 Q183 43 194 30 Q204 55 185 78Z"/>
      <path d="M215 90 Q210 58 229 45 Q239 63 250 50 Q260 76 239 99Z"/>
      <path d="M95 115 Q82 87 100 72 Q110 90 120 76 Q130 102 112 124Z"/>
      <path d="M185 120 Q177 90 195 75 Q205 92 215 80 Q225 108 205 130Z"/>
    </g>

    <!-- pink wrapping paper -->
    <path d="M65 195 L235 195 L195 290 L105 290Z"
          fill="#eebdca"/>
    <path d="M65 195 L150 230 L105 290Z"
          fill="#f6d4dc"/>
    <path d="M235 195 L150 230 L195 290Z"
          fill="#e6aebe"/>

    <!-- ribbon -->
    <path d="M130 220 Q110 195 95 211 Q90 230 130 225"
          fill="#c77e99"/>
    <path d="M170 220 Q190 195 205 211 Q210 230 170 225"
          fill="#c77e99"/>
    <circle cx="150" cy="220" r="9" fill="#c77e99"/>

    <path d="M145 225 L130 250 L145 245Z" fill="#bd8096"/>
    <path d="M155 225 L170 250 L155 245Z" fill="#bd8096"/>

  </svg>

  <div class="end-note">
    A little bouquet, with lots of love. ♡
  </div>

  <p style="margin-top:20px">
    15.10 — our little forever date.
  </p>

  <button onclick="showPage('page1')">
    read it again ♡
  </button>

</section>


<script>

function showPage(pageId) {
  document.querySelectorAll('.page').forEach(page => {
    page.classList.remove('active');
  });

  document.getElementById(pageId).classList.add('active');
  window.scrollTo(0, 0);
}

function checkCode() {
  const code = document.getElementById('code').value;
  const error = document.getElementById('error');

  if (code === '1510') {
    error.textContent = '';
    document.getElementById('code').value = '';
    showPage('page3');
  } else {
    error.textContent = 'hmm, coba ingat-ingat lagi tanggal kita ♡';
  }
}

document.getElementById('code').addEventListener('keydown', function(e) {
  if (e.key === 'Enter') checkCode();
});

</script>

</body>
</html>
