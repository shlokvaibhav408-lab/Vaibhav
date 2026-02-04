<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>💘 Valentine Special 💘</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      text-align: center;
      color: white;
      height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .card {
      background: rgba(0, 0, 0, 0.2);
      padding: 30px;
      border-radius: 15px;
      width: 90%;
      max-width: 400px;
    }

    button {
      padding: 12px 20px;
      font-size: 16px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin: 10px;
    }

    #yesBtn {
      background-color: #00ff9c;
    }

    #noBtn {
      background-color: #ff4d4d;
      position: absolute;
    }
  </style>
</head>
<body>

  <div class="card" id="card">
    <h2 id="question">😄 Quick Question!</h2>
    <p id="text">Do you smile when you see this message?</p>
    <button onclick="nextQuestion()">Yes 😁</button>
  </div>

  <button id="noBtn">No 😒</button>

  <script>
    const questions = [
      "Do you like chocolates? 🍫",
      "Do you enjoy annoying surprises? 😜",
      "Do you believe in cute coincidences? 💫",
      "Are you single right now? 👀",
      "Okay last one..."
    ];

    let index = 0;

    function nextQuestion() {
      if (index < questions.length) {
        document.getElementById("text").innerText = questions[index];
        index++;
      } else {
        showValentine();
      }
    }

    function showValentine() {
      document.getElementById("card").innerHTML = `
        <h2>💖 Will you be my Valentine? 💖</h2>
        <button id="yesBtn" onclick="yesClicked()">YES 💘</button>
      `;
    }

    function yesClicked() {
      document.getElementById("card").innerHTML = `
        <h2>🥰 Yayyy!</h2>
        <p>You just made my Valentine’s Day ❤️</p>
      `;
      document.getElementById("noBtn").style.display = "none";
    }

    const noBtn = document.getElementById("noBtn");

    noBtn.addEventListener("mouseover", () => {
      const x = Math.random() * (window.innerWidth - 100);
      const y = Math.random() * (window.innerHeight - 50);
      noBtn.style.left = x + "px";
      noBtn.style.top = y + "px";
    });
  </script>

</body>
</html>
