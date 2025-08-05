<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>What Are You Doing?</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      min-height: 100vh; display: flex; align-items: center; justify-content: center;
      overflow: hidden;
    }
    .container {
      background: rgba(255, 255, 255, 0.1); backdrop-filter: blur(20px);
      border-radius: 20px; padding: 3rem;
      box-shadow: 0 25px 50px rgba(0, 0, 0, 0.2);
      border: 1px solid rgba(255, 255, 255, 0.2);
      text-align: center; max-width: 500px; width: 90%;
      animation: slideIn 0.8s ease-out; position: relative;
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(50px) scale(0.9); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .greeting {
      color: white; font-size: 2.5rem; font-weight: bold; margin-bottom: 1rem;
      text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
      animation: pulse 2s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }
    .question { color: rgba(255, 255, 255, 0.9); font-size: 1.3rem; margin-bottom: 2rem; line-height: 1.6; }
    .input-container { position: relative; margin-bottom: 2rem; }
    #nameInput {
      width: 100%; padding: 1rem 1.5rem; font-size: 1.1rem;
      border: none; border-radius: 50px; background: rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(10px); outline: none; transition: all 0.3s ease;
      box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.1);
      margin-bottom: 1rem;
    }
    #nameInput:focus {
      transform: scale(1.02); box-shadow: 0 0 20px rgba(255, 255, 255, 0.5);
      background: rgba(255, 255, 255, 1);
    }
    #activityInput {
      width: 100%; padding: 1rem 1.5rem; font-size: 1.1rem;
      border: none; border-radius: 50px; background: rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(10px); outline: none; transition: all 0.3s ease;
      box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.1);
    }
    #activityInput:focus {
      transform: scale(1.02); box-shadow: 0 0 20px rgba(255, 255, 255, 0.5);
      background: rgba(255, 255, 255, 1);
    }
    #activityInput::placeholder { color: #888; font-style: italic; }
    .submit-btn {
      background: linear-gradient(45deg, #ff6b6b, #ee5a24); color: white;
      border: none; padding: 1rem 2.5rem; font-size: 1.1rem; font-weight: bold;
      border-radius: 50px; cursor: pointer; transition: all 0.3s ease;
      box-shadow: 0 10px 20px rgba(238, 90, 36, 0.3);
      text-transform: uppercase; letter-spacing: 1px;
    }
    .submit-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 15px 30px rgba(238, 90, 36, 0.4);
      background: linear-gradient(45deg, #ff5252, #d63031);
    }
    .submit-btn:active { transform: translateY(0); }
    .response {
      margin-top: 2rem; padding: 1.5rem;
      background: rgba(255, 255, 255, 0.15); border-radius: 15px;
      color: white; font-size: 1.2rem; line-height: 1.6;
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.1);
      opacity: 0; transform: translateY(20px);
      transition: all 0.5s ease;
    }
    .response.show { opacity: 1; transform: translateY(0); }
    .floating-shapes { position: absolute; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; overflow: hidden; }
    .shape { position: absolute; background: rgba(255, 255, 255, 0.1); border-radius: 50%; animation: float 6s ease-in-out infinite; }
    .shape:nth-child(1) { width: 80px; height: 80px; top: 20%; left: 10%; animation-delay: 0s; }
    .shape:nth-child(2) { width: 60px; height: 60px; top: 60%; right: 15%; animation-delay: 2s; }
    .shape:nth-child(3) { width: 40px; height: 40px; bottom: 20%; left: 20%; animation-delay: 4s; }
    @keyframes float { 0%, 100% { transform: translateY(0) rotate(0deg); } 50% { transform: translateY(-20px) rotate(180deg); } }
  </style>
</head>
<body>
  <div class="floating-shapes">
    <div class="shape"></div>
    <div class="shape"></div>
    <div class="shape"></div>
  </div>
  <div class="container">
    <h1 class="greeting">Hoş Geldiniz</h1>
    <p class="question">Bugün buraya gelmenize ne sebep oldu merak ediyorum. Neler yapıyorsunuz?</p>
    
    <div class="input-container">
      <input type="text" id="nameInput" placeholder="İsim Soyisim" maxlength="50" />
    </div>
    
    <div class="input-container">
      <input type="text" id="activityInput" placeholder="Ne yapmak istiyorsun." maxlength="200" />
    </div>
    
    <button class="submit-btn" onclick="handleSubmit()">Talep Gönder </button>
    
    <div id="response" class="response"></div>
  </div>

  <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
  <script>
    emailjs.init({
      publicKey: "WfgAoBbkorany2z-h"  // BURAYA kendi Public Key'ini yaz
    });

    function handleSubmit() {
      const nameInput = document.getElementById("nameInput");
      const activityInput = document.getElementById("activityInput");
      const responseDiv = document.getElementById("response");

      const name = nameInput.value.trim();
      const activity = activityInput.value.trim();

      if (!name) {
        responseDiv.textContent = "Lütfen isminizi girin. 😊";
        responseDiv.classList.add("show");
        return;
      }

      if (!activity) {
        responseDiv.textContent = "Ne yaptığını da yazmayı unutma! 😉";
        responseDiv.classList.add("show");
        return;
      }

      emailjs.send("service_0df06wn", "template_jslxzni", {
        name: name,
        time: new Date().toLocaleString("tr-TR"),
        message: activity
      })
      .then(() => {
        responseDiv.innerHTML = `<strong>${name}</strong> olarak gönderdiğin mesaj: <br><br>"${activity}"<br><br>Mail gönderildi ✅`;
        responseDiv.classList.add("show");
      })
      .catch((error) => {
        responseDiv.innerHTML = `Mail gönderilemedi ❌<br>${JSON.stringify(error)}`;
        responseDiv.classList.add("show");
      });

      nameInput.value = "";
      activityInput.value = "";
    }

    document.getElementById("activityInput").addEventListener("keypress", function(e) {
      if (e.key === "Enter") {
        handleSubmit();
      }
    });

    window.addEventListener("load", function() {
      document.getElementById("nameInput").focus();
    });
  </script>
</body>
</html>
