# Valentine-
Will you be my valentine 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Will You Be My Valentine?</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0;
    }
    .card {
      background: white;
      padding: 40px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      max-width: 350px;
    }
    h1 {
      color: #ff4d6d;
    }
    button {
      padding: 12px 25px;
      font-size: 16px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      margin: 10px;
    }
    #yes {
      background: #ff4d6d;
      color: white;
    }
    #no {
      background: #ddd;
      position: relative;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>Hey Love 💕</h1>
    <p>I have one very important question…</p>
    <h2>Will you be my Valentine? 🌹</h2>

    <button id="yes" onclick="yesClick()">Yes 💖</button>
    <button id="no" onmouseover="moveButton()">No 😅</button>
  </div>

  <script>
    function yesClick() {
      document.body.innerHTML = `
        <div style="
          height:100vh;
          display:flex;
          align-items:center;
          justify-content:center;
          flex-direction:column;
          background: linear-gradient(135deg, #ff9a9e, #fad0c4);
          font-family: Arial;
          text-align:center;
        ">
          <h1 style="color:#ff4d6d;">YAY!! 💕🎉</h1>
          <h2>You just made me the happiest person ever 😍</h2>
          <p>Happy Valentine’s Day, my love 🌹</p>
        </div>
      `;
    }

    function moveButton() {
      const button = document.getElementById('no');
      const x = Math.random() * 200 - 100;
      const y = Math.random() * 200 - 100;
      button.style.transform = `translate(${x}px, ${y}px)`;
    }
  </script>

</body>
</html>
