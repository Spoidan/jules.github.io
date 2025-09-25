<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jules Espoir Iteka - Web Developer</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(to right, #0f2027, #203a43, #2c5364);
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      text-align: center;
    }

    h1 {
      font-size: 3em;
      margin-bottom: 0.2em;
      animation: fadeIn 2s ease-in-out;
    }

    p {
     : 1.5em;
      max-width: 600px;
      animation: fadeIn 3s ease-in-out;
    }

    .highlight {
      color: #00ffcc;
      font-weight: bold;
    }

    button {
      margin-top: 2em;
      padding: 0.8em 1.5em;
      font-size: 1em;
      border: none;
      border-radius: 5px;
      background-color: #00ffcc;
      color: #2c5364;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }

    button:hover {
      background-color: #00e6b8;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <h1>Hello, I'm <span class="highlight">Jules Espoir Iteka</span></h1>
  <p>I am a <span class="highlight">good</span> and <span class="highlight">talented</span> web developer, passionate about building beautiful and functional websites that make a difference.</p>
  <button onclick="showMessage()">Say Hello</button>

  <script>
    function showMessage() {
      alert("👋 Hello Jules! Keep shining as a talented web developer!");
    }
  </script>
</body>
</html>
