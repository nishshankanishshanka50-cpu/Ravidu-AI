# Ravidu-AI
Video ai
<!DOCTYPE html>
<html lang="si">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ROVAK 4K AI Studio</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #0f172a; color: #f8fafc; padding: 20px; text-align: center; }
        .container { max-width: 500px; margin: 0 auto; background: #1e293b; padding: 25px; border-radius: 16px; box-shadow: 0 10px 25px rgba(0,0,0,0.5); }
        h1 { color: #38bdf8; font-size: 24px; margin-bottom: 8px; }
        p.subtitle { color: #94a3b8; font-size: 14px; margin-bottom: 20px; }
        textarea { width: 100%; height: 100px; padding: 12px; border-radius: 10px; border: 1px solid #334155; background: #0f172a; color: #fff; font-size: 15px; resize: none; margin-bottom: 15px; outline: none; }
        textarea:focus { border-color: #38bdf8; }
        button { width: 100%; padding: 14px; background: linear-gradient(135deg, #0284c7, #2563eb); color: white; border: none; border-radius: 10px; font-size: 16px; font-weight: bold; cursor: pointer; transition: 0.3s; }
        button:hover { opacity: 0.9; }
        .output-box { margin-top: 25px; min-height: 200px; display: flex; align-items: center; justify-content: center; background: #0f172a; border-radius: 12px; border: 1px dashed #334155; overflow: hidden; position: relative; }
        img { width: 100%; height: auto; border-radius: 12px; display: none; }
        .loading-text { color: #94a3b8; display: none; font-size: 14px; }
        .rules { background: #0f172a; padding: 15px; border-radius: 10px; margin-top: 25px; text-align: left; font-size: 12px; color: #94a3b8; border-left: 4px solid #38bdf8; }
        .rules h3 { color: #f8fafc; margin-bottom: 5px; font-size: 13px; }
    </style>
</head>
<body>

    <div class="container">
        <h1>🚀 4K AI Studio</h1>
        <p class="subtitle">24/7 Unlimited Free Image Generation</p>
        
        <textarea id="promptInput" placeholder="Enter your prompt in English (e.g., A futuristic cyberpunk car in 4K resolution, highly detailed)..."></textarea>
        
        <button onclick="generateImage()">Generate 4K Photo</button>

        <div class="output-box">
            <span id="placeholderText" style="color: #64748b;">Generated Image එක මෙතැනින් බලන්න</span>
            <span id="loadingText" class="loading-text">⏳ 4K Photo එක Generate වෙමින් පවතී...</span>
            <img id="outputImg" src="" alt="Generated 4K Image">
        </div>

        <div class="rules">
            <h3>📜 Terms & App Rules:</h3>
            <ul>
             <li>1. Deepfakes හෝ ප්‍රසිද්ධ අයගේ ඡායාරූප අවභාවිතය තහනම්.</li>
                <li>2. ප්‍රචණ්ඩත්වය හෝ නීති විරෝධී දේ සඳහා භාවිත නොකරන්න.</li>
            </ul>
        </div>
    </div>

    <script>
        function generateImage() {
            const prompt = document.getElementById('promptInput').value.trim();
            const img = document.getElementById('outputImg');
            const placeholder = document.getElementById('placeholderText');
            const loading = document.getElementById('loadingText');

            if (!prompt) {
                alert('කරුණාකර Prompt එකක් ඇතුළත් කරන්න!');
                return;
            }

            // UI Reset
            img.style.display = 'none';
            placeholder.style.display = 'none';
            loading.style.display = 'block';

            // Pollinations Free 4K API Endpoint
            const encodedPrompt = encodeURIComponent(prompt);
            const imageUrl = `https://image.pollinations.ai/prompt/${encodedPrompt}?width=3840&height=2160&model=flux&nologo=true&seed=${Math.floor(Math.random() * 1000000)}`;

            // Load Image
            img.src = imageUrl;

            img.onload = function() {
                loading.style.display = 'none';
                img.style.display = 'block';
            };

            img.onerror = function() {
                loading.style.display = 'none';
                placeholder.style.display = 'block';
                placeholder.innerText = '⚠️ Error loading image. Try again!';
            };
        }
    </script>
</body>
</html>
