<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mayra - Advanced AI Voice Assistant</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;900&family=Righteous&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 50%, #7e22ce 100%);
            min-height: 100vh;
            color: white;
            overflow-x: hidden;
            position: relative;
        }

        .animated-bg {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: 0;
            background: 
                radial-gradient(circle at 20% 50%, rgba(236, 72, 153, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(139, 92, 246, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 40% 20%, rgba(59, 130, 246, 0.3) 0%, transparent 50%);
            animation: bgMove 20s ease infinite;
        }

        @keyframes bgMove {
            0%, 100% { transform: scale(1) rotate(0deg); }
            50% { transform: scale(1.1) rotate(5deg); }
        }

        .container {
            position: relative;
            z-index: 1;
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            padding: 30px 0;
            animation: fadeInDown 1s ease;
        }

        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .logo {
            font-family: 'Righteous', cursive;
            font-size: 4.5rem;
            background: linear-gradient(45deg, #ec4899, #8b5cf6, #3b82f6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 10px;
            text-shadow: 0 0 50px rgba(236, 72, 153, 0.5);
            animation: logoGlow 3s ease-in-out infinite;
        }

        @keyframes logoGlow {
            0%, 100% { filter: drop-shadow(0 0 20px rgba(236, 72, 153, 0.8)); }
            50% { filter: drop-shadow(0 0 40px rgba(139, 92, 246, 0.8)); }
        }

        .welcome {
            font-size: 1.5rem;
            font-weight: 300;
            margin: 15px 0;
            opacity: 0.95;
        }

        .king-badge {
            display: inline-block;
            background: linear-gradient(135deg, #fbbf24, #f59e0b);
            padding: 8px 20px;
            border-radius: 20px;
            font-weight: 700;
            color: #1e3c72;
            margin-top: 10px;
            box-shadow: 0 5px 20px rgba(251, 191, 36, 0.4);
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 40px;
        }

        .avatar-section {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 40px;
            border: 2px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        .avatar {
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ec4899, #8b5cf6);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 8rem;
            margin-bottom: 30px;
            box-shadow: 0 20px 60px rgba(236, 72, 153, 0.5);
            position: relative;
            animation: avatarPulse 3s ease-in-out infinite;
        }

        @keyframes avatarPulse {
            0%, 100% { transform: scale(1); box-shadow: 0 20px 60px rgba(236, 72, 153, 0.5); }
            50% { transform: scale(1.05); box-shadow: 0 25px 80px rgba(139, 92, 246, 0.7); }
        }

        .avatar.listening {
            animation: listening 0.8s ease-in-out infinite;
        }

        @keyframes listening {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .avatar.speaking {
            animation: speaking 0.5s ease-in-out infinite;
        }

        @keyframes speaking {
            0%, 100% { transform: scale(1) rotate(0deg); }
            25% { transform: scale(1.05) rotate(-2deg); }
            75% { transform: scale(1.05) rotate(2deg); }
        }

        .status-display {
            font-size: 1.8rem;
            font-weight: 600;
            text-align: center;
            margin: 20px 0;
            min-height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 15px;
        }

        .controls {
            display: flex;
            gap: 20px;
            margin-top: 30px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn {
            padding: 18px 40px;
            border: none;
            border-radius: 15px;
            font-size: 1.2rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Poppins', sans-serif;
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            position: relative;
            overflow: hidden;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.3);
            transform: translate(-50%, -50%);
            transition: width 0.6s, height 0.6s;
        }

        .btn:hover::before {
            width: 300px;
            height: 300px;
        }

        .btn span {
            position: relative;
            z-index: 1;
        }

        .btn-primary {
            background: linear-gradient(135deg, #ec4899, #be185d);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(236, 72, 153, 0.6);
        }

        .btn-secondary {
            background: linear-gradient(135deg, #8b5cf6, #6d28d9);
            color: white;
        }

        .btn-secondary:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(139, 92, 246, 0.6);
        }

        .btn-success {
            background: linear-gradient(135deg, #10b981, #059669);
            color: white;
        }

        .btn-success:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(16, 185, 129, 0.6);
        }

        .btn-danger {
            background: linear-gradient(135deg, #ef4444, #dc2626);
            color: white;
        }

        .btn-danger:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(239, 68, 68, 0.6);
        }

        .chat-section {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 40px;
            border: 2px solid rgba(255, 255, 255, 0.1);
            display: flex;
            flex-direction: column;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        .input-area {
            display: flex;
            gap: 15px;
            margin-bottom: 30px;
        }

        .text-input {
            flex: 1;
            padding: 18px 25px;
            border: 2px solid rgba(255, 255, 255, 0.2);
            border-radius: 15px;
            font-size: 1.1rem;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            font-family: 'Poppins', sans-serif;
            transition: all 0.3s ease;
        }

        .text-input::placeholder {
            color: rgba(255, 255, 255, 0.5);
        }

        .text-input:focus {
            outline: none;
            border-color: #ec4899;
            background: rgba(255, 255, 255, 0.15);
            box-shadow: 0 0 25px rgba(236, 72, 153, 0.3);
        }

        .chat-container {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 20px;
            min-height: 400px;
            max-height: 500px;
        }

        .message {
            margin: 20px 0;
            padding: 20px;
            border-radius: 20px;
            animation: messageSlide 0.4s ease;
            max-width: 85%;
        }

        @keyframes messageSlide {
            from { opacity: 0; transform: translateX(-30px); }
            to { opacity: 1; transform: translateX(0); }
        }

        .user-msg {
            background: linear-gradient(135deg, #3b82f6, #2563eb);
            margin-left: auto;
            text-align: right;
            box-shadow: 0 5px 20px rgba(59, 130, 246, 0.4);
        }

        .assistant-msg {
            background: linear-gradient(135deg, #8b5cf6, #7c3aed);
            margin-right: auto;
            box-shadow: 0 5px 20px rgba(139, 92, 246, 0.4);
        }

        .msg-label {
            font-weight: 700;
            font-size: 0.95rem;
            margin-bottom: 8px;
            opacity: 0.9;
        }

        .msg-content {
            font-size: 1.1rem;
            line-height: 1.6;
        }

        .features-grid {
            grid-column: 1 / -1;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .feature-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            transition: all 0.4s ease;
            cursor: pointer;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            border-color: #ec4899;
            box-shadow: 0 15px 40px rgba(236, 72, 153, 0.4);
            background: rgba(255, 255, 255, 0.1);
        }

        .feature-icon {
            font-size: 4rem;
            margin-bottom: 15px;
            filter: drop-shadow(0 5px 15px rgba(236, 72, 153, 0.5));
        }

        .feature-title {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: #fbbf24;
        }

        .feature-desc {
            font-size: 1rem;
            opacity: 0.9;
            line-height: 1.6;
        }

        .voice-settings {
            margin-top: 30px;
            padding: 25px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 15px;
        }

        .voice-setting {
            margin: 15px 0;
        }

        .voice-setting label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .slider {
            width: 100%;
            height: 8px;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.2);
            outline: none;
            -webkit-appearance: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ec4899, #be185d);
            cursor: pointer;
            box-shadow: 0 3px 10px rgba(236, 72, 153, 0.5);
        }

        ::-webkit-scrollbar {
            width: 12px;
        }

        ::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
        }

        ::-webkit-scrollbar-thumb {
            background: linear-gradient(135deg, #ec4899, #8b5cf6);
            border-radius: 10px;
        }

        @media (max-width: 1024px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            .logo {
                font-size: 3rem;
            }
            .avatar {
                width: 200px;
                height: 200px;
                font-size: 6rem;
            }
        }
    </style>
</head>
<body>
    <div class="animated-bg"></div>
    
    <div class="container">
        <div class="header">
            <h1 class="logo">MAYRA</h1>
            <p class="welcome">Your Advanced AI Voice Assistant 🎤</p>
            <div class="king-badge">👑 Welcome King Coder Montoo!</div>
        </div>

        <div class="main-content">
            <div class="avatar-section">
                <div class="avatar" id="avatar">👩‍💼</div>
                <div class="status-display" id="status">
                    Namaste Boss! Main ready hun aapki help ke liye... 😊
                </div>
                
                <div class="controls">
                    <button class="btn btn-primary" id="voiceBtn" onclick="toggleVoiceRecognition()">
                        <span>🎤 Voice Start</span>
                    </button>
                    <button class="btn btn-danger" onclick="stopVoice()">
                        <span>⏹️ Stop</span>
                    </button>
                    <button class="btn btn-success" onclick="clearChat()">
                        <span>🗑️ Clear</span>
                    </button>
                </div>

                <div class="voice-settings">
                    <h3 style="margin-bottom: 20px;">🔊 Voice Settings</h3>
                    
                    <div class="voice-setting">
                        <label>Voice Speed: <span id="rateValue">1.0</span></label>
                        <input type="range" min="0.5" max="2" step="0.1" value="1" class="slider" id="rateSlider">
                    </div>
                    
                    <div class="voice-setting">
                        <label>Voice Pitch: <span id="pitchValue">1.2</span></label>
                        <input type="range" min="0.5" max="2" step="0.1" value="1.2" class="slider" id="pitchSlider">
                    </div>
                    
                    <div class="voice-setting">
                        <label>Volume: <span id="volumeValue">1.0</span></label>
                        <input type="range" min="0" max="1" step="0.1" value="1" class="slider" id="volumeSlider">
                    </div>
                </div>
            </div>

            <div class="chat-section">
                <div class="input-area">
                    <input 
                        type="text" 
                        class="text-input" 
                        id="textInput" 
                        placeholder="Type your message here or use voice command..."
                        onkeypress="handleKeyPress(event)"
                    >
                    <button class="btn btn-secondary" onclick="sendMessage()">
                        <span>📤 Send</span>
                    </button>
                </div>
                
                <div class="chat-container" id="chatContainer">
                    <!-- Messages will appear here -->
                </div>
            </div>

            <div class="features-grid">
                <div class="feature-card" onclick="askFeature('coding')">
                    <div class="feature-icon">💻</div>
                    <div class="feature-title">Coding Help</div>
                    <div class="feature-desc">Python, JavaScript, C++, Java - sabhi languages me expert!</div>
                </div>

                <div class="feature-card" onclick="askFeature('problem')">
                    <div class="feature-icon">💡</div>
                    <div class="feature-title">Problem Solver</div>
                    <div class="feature-desc">Har problem ka instant solution!</div>
                </div>

                <div class="feature-card" onclick="askFeature('content')">
                    <div class="feature-icon">✍️</div>
                    <div class="feature-title">Content Creator</div>
                    <div class="feature-desc">Blogs, articles, social media posts!</div>
                </div>

                <div class="feature-card" onclick="askFeature('math')">
                    <div class="feature-icon">🧮</div>
                    <div class="feature-title">Math Calculator</div>
                    <div class="feature-desc">Complex calculations instantly!</div>
                </div>

                <div class="feature-card" onclick="askFeature('image')">
                    <div class="feature-icon">🎨</div>
                    <div class="feature-title">Image Guide</div>
                    <div class="feature-desc">AI image generation guidance!</div>
                </div>

                <div class="feature-card" onclick="askFeature('translate')">
                    <div class="feature-icon">🌐</div>
                    <div class="feature-title">Translation</div>
                    <div class="feature-desc">Hindi-English translation expert!</div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Voice Recognition Setup
        let recognition;
        let isListening = false;
        let synthesis = window.speechSynthesis;
        let currentVoice = null;

        // Voice settings
        let voiceRate = 1.0;
        let voicePitch = 1.2;
        let voiceVolume = 1.0;

        // Initialize voice settings sliders
        document.getElementById('rateSlider').addEventListener('input', function(e) {
            voiceRate = parseFloat(e.target.value);
            document.getElementById('rateValue').textContent = voiceRate.toFixed(1);
        });

        document.getElementById('pitchSlider').addEventListener('input', function(e) {
            voicePitch = parseFloat(e.target.value);
            document.getElementById('pitchValue').textContent = voicePitch.toFixed(1);
        });

        document.getElementById('volumeSlider').addEventListener('input', function(e) {
            voiceVolume = parseFloat(e.target.value);
            document.getElementById('volumeValue').textContent = voiceVolume.toFixed(1);
        });

        // Load voices
        function loadVoices() {
            const voices = synthesis.getVoices();
            // Try to find best female Hindi/English voice
            currentVoice = voices.find(v => 
                (v.lang.includes('hi') || v.lang.includes('en-IN')) && 
                (v.name.toLowerCase().includes('female') || v.name.toLowerCase().includes('woman'))
            ) || voices.find(v => v.lang.includes('en-US') && v.name.toLowerCase().includes('female'))
              || voices.find(v => v.lang.includes('en'))
              || voices[0];
        }

        // Load voices when available
        if (synthesis.onvoiceschanged !== undefined) {
            synthesis.onvoiceschanged = loadVoices;
        }
        loadVoices();

        // Initialize Speech Recognition
        if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            recognition = new SpeechRecognition();
            recognition.continuous = false;
            recognition.interimResults = false;
            recognition.lang = 'hi-IN';

            re<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mayra - Advanced AI Voice Assistant</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;900&family=Righteous&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 50%, #7e22ce 100%);
            min-height: 100vh;
            color: white;
            overflow-x: hidden;
            position: relative;
        }

        .animated-bg {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: 0;
            background: 
                radial-gradient(circle at 20% 50%, rgba(236, 72, 153, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(139, 92, 246, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 40% 20%, rgba(59, 130, 246, 0.3) 0%, transparent 50%);
            animation: bgMove 20s ease infinite;
        }

        @keyframes bgMove {
            0%, 100% { transform: scale(1) rotate(0deg); }
            50% { transform: scale(1.1) rotate(5deg); }
        }

        .container {
            position: relative;
            z-index: 1;
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            padding: 30px 0;
            animation: fadeInDown 1s ease;
        }

        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .logo {
            font-family: 'Righteous', cursive;
            font-size: 4.5rem;
            background: linear-gradient(45deg, #ec4899, #8b5cf6, #3b82f6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 10px;
            text-shadow: 0 0 50px rgba(236, 72, 153, 0.5);
            animation: logoGlow 3s ease-in-out infinite;
        }

        @keyframes logoGlow {
            0%, 100% { filter: drop-shadow(0 0 20px rgba(236, 72, 153, 0.8)); }
            50% { filter: drop-shadow(0 0 40px rgba(139, 92, 246, 0.8)); }
        }

        .welcome {
            font-size: 1.5rem;
            font-weight: 300;
            margin: 15px 0;
            opacity: 0.95;
        }

        .king-badge {
            display: inline-block;
            background: linear-gradient(135deg, #fbbf24, #f59e0b);
            padding: 8px 20px;
            border-radius: 20px;
            font-weight: 700;
            color: #1e3c72;
            margin-top: 10px;
            box-shadow: 0 5px 20px rgba(251, 191, 36, 0.4);
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 40px;
        }

        .avatar-section {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 40px;
            border: 2px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        .avatar {
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ec4899, #8b5cf6);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 8rem;
            margin-bottom: 30px;
            box-shadow: 0 20px 60px rgba(236, 72, 153, 0.5);
            position: relative;
            animation: avatarPulse 3s ease-in-out infinite;
        }

        @keyframes avatarPulse {
            0%, 100% { transform: scale(1); box-shadow: 0 20px 60px rgba(236, 72, 153, 0.5); }
            50% { transform: scale(1.05); box-shadow: 0 25px 80px rgba(139, 92, 246, 0.7); }
        }

        .avatar.listening {
            animation: listening 0.8s ease-in-out infinite;
        }

        @keyframes listening {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .avatar.speaking {
            animation: speaking 0.5s ease-in-out infinite;
        }

        @keyframes speaking {
            0%, 100% { transform: scale(1) rotate(0deg); }
            25% { transform: scale(1.05) rotate(-2deg); }
            75% { transform: scale(1.05) rotate(2deg); }
        }

        .status-display {
            font-size: 1.8rem;
            font-weight: 600;
            text-align: center;
            margin: 20px 0;
            min-height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            background: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 15px;
        }

        .controls {
            display: flex;
            gap: 20px;
            margin-top: 30px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn {
            padding: 18px 40px;
            border: none;
            border-radius: 15px;
            font-size: 1.2rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Poppins', sans-serif;
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
            position: relative;
            overflow: hidden;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.3);
            transform: translate(-50%, -50%);
            transition: width 0.6s, height 0.6s;
        }

        .btn:hover::before {
            width: 300px;
            height: 300px;
        }

        .btn span {
            position: relative;
            z-index: 1;
        }

        .btn-primary {
            background: linear-gradient(135deg, #ec4899, #be185d);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(236, 72, 153, 0.6);
        }

        .btn-secondary {
            background: linear-gradient(135deg, #8b5cf6, #6d28d9);
            color: white;
        }

        .btn-secondary:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(139, 92, 246, 0.6);
        }

        .btn-success {
            background: linear-gradient(135deg, #10b981, #059669);
            color: white;
        }

        .btn-success:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(16, 185, 129, 0.6);
        }

        .btn-danger {
            background: linear-gradient(135deg, #ef4444, #dc2626);
            color: white;
        }

        .btn-danger:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 35px rgba(239, 68, 68, 0.6);
        }

        .chat-section {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 40px;
            border: 2px solid rgba(255, 255, 255, 0.1);
            display: flex;
            flex-direction: column;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        .input-area {
            display: flex;
            gap: 15px;
            margin-bottom: 30px;
        }

        .text-input {
            flex: 1;
            padding: 18px 25px;
            border: 2px solid rgba(255, 255, 255, 0.2);
            border-radius: 15px;
            font-size: 1.1rem;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            font-family: 'Poppins', sans-serif;
            transition: all 0.3s ease;
        }

        .text-input::placeholder {
            color: rgba(255, 255, 255, 0.5);
        }

        .text-input:focus {
            outline: none;
            border-color: #ec4899;
            background: rgba(255, 255, 255, 0.15);
            box-shadow: 0 0 25px rgba(236, 72, 153, 0.3);
        }

        .chat-container {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 20px;
            min-height: 400px;
            max-height: 500px;
        }

        .message {
            margin: 20px 0;
            padding: 20px;
            border-radius: 20px;
            animation: messageSlide 0.4s ease;
            max-width: 85%;
        }

        @keyframes messageSlide {
            from { opacity: 0; transform: translateX(-30px); }
            to { opacity: 1; transform: translateX(0); }
        }

        .user-msg {
            background: linear-gradient(135deg, #3b82f6, #2563eb);
            margin-left: auto;
            text-align: right;
            box-shadow: 0 5px 20px rgba(59, 130, 246, 0.4);
        }

        .assistant-msg {
            background: linear-gradient(135deg, #8b5cf6, #7c3aed);
            margin-right: auto;
            box-shadow: 0 5px 20px rgba(139, 92, 246, 0.4);
        }

        .msg-label {
            font-weight: 700;
            font-size: 0.95rem;
            margin-bottom: 8px;
            opacity: 0.9;
        }

        .msg-content {
            font-size: 1.1rem;
            line-height: 1.6;
        }

        .features-grid {
            grid-column: 1 / -1;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }

        .feature-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            transition: all 0.4s ease;
            cursor: pointer;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            border-color: #ec4899;
            box-shadow: 0 15px 40px rgba(236, 72, 153, 0.4);
            background: rgba(255, 255, 255, 0.1);
        }

        .feature-icon {
            font-size: 4rem;
            margin-bottom: 15px;
            filter: drop-shadow(0 5px 15px rgba(236, 72, 153, 0.5));
        }

        .feature-title {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 10px;
            color: #fbbf24;
        }

        .feature-desc {
            font-size: 1rem;
            opacity: 0.9;
            line-height: 1.6;
        }

        .voice-settings {
            margin-top: 30px;
            padding: 25px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 15px;
        }

        .voice-setting {
            margin: 15px 0;
        }

        .voice-setting label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .slider {
            width: 100%;
            height: 8px;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.2);
            outline: none;
            -webkit-appearance: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ec4899, #be185d);
            cursor: pointer;
            box-shadow: 0 3px 10px rgba(236, 72, 153, 0.5);
        }

        ::-webkit-scrollbar {
            width: 12px;
        }

        ::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 10px;
        }

        ::-webkit-scrollbar-thumb {
            background: linear-gradient(135deg, #ec4899, #8b5cf6);
            border-radius: 10px;
        }

        @media (max-width: 1024px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            .logo {
                font-size: 3rem;
            }
            .avatar {
                width: 200px;
                height: 200px;
                font-size: 6rem;
            }
        }
    </style>
</head>
<body>
    <div class="animated-bg"></div>
    
    <div class="container">
        <div class="header">
            <h1 class="logo">MAYRA</h1>
            <p class="welcome">Your Advanced AI Voice Assistant 🎤</p>
            <div class="king-badge">👑 Welcome King Coder Montoo!</div>
        </div>

        <div class="main-content">
            <div class="avatar-section">
                <div class="avatar" id="avatar">👩‍💼</div>
                <div class="status-display" id="status">
                    Namaste Boss! Main ready hun aapki help ke liye... 😊
                </div>
                
                <div class="controls">
                    <button class="btn btn-primary" id="voiceBtn" onclick="toggleVoiceRecognition()">
                        <span>🎤 Voice Start</span>
                    </button>
                    <button class="btn btn-danger" onclick="stopVoice()">
                        <span>⏹️ Stop</span>
                    </button>
                    <button class="btn btn-success" onclick="clearChat()">
                        <span>🗑️ Clear</span>
                    </button>
                </div>

                <div class="voice-settings">
                    <h3 style="margin-bottom: 20px;">🔊 Voice Settings</h3>
                    
                    <div class="voice-setting">
                        <label>Voice Speed: <span id="rateValue">1.0</span></label>
                        <input type="range" min="0.5" max="2" step="0.1" value="1" class="slider" id="rateSlider">
                    </div>
                    
                    <div class="voice-setting">
                        <label>Voice Pitch: <span id="pitchValue">1.2</span></label>
                        <input type="range" min="0.5" max="2" step="0.1" value="1.2" class="slider" id="pitchSlider">
                    </div>
                    
                    <div class="voice-setting">
                        <label>Volume: <span id="volumeValue">1.0</span></label>
                        <input type="range" min="0" max="1" step="0.1" value="1" class="slider" id="volumeSlider">
                    </div>
                </div>
            </div>

            <div class="chat-section">
                <div class="input-area">
                    <input 
                        type="text" 
                        class="text-input" 
                        id="textInput" 
                        placeholder="Type your message here or use voice command..."
                        onkeypress="handleKeyPress(event)"
                    >
                    <button class="btn btn-secondary" onclick="sendMessage()">
                        <span>📤 Send</span>
                    </button>
                </div>
                
                <div class="chat-container" id="chatContainer">
                    <!-- Messages will appear here -->
                </div>
            </div>

            <div class="features-grid">
                <div class="feature-card" onclick="askFeature('coding')">
                    <div class="feature-icon">💻</div>
                    <div class="feature-title">Coding Help</div>
                    <div class="feature-desc">Python, JavaScript, C++, Java - sabhi languages me expert!</div>
                </div>

                <div class="feature-card" onclick="askFeature('problem')">
                    <div class="feature-icon">💡</div>
                    <div class="feature-title">Problem Solver</div>
                    <div class="feature-desc">Har problem ka instant solution!</div>
                </div>

                <div class="feature-card" onclick="askFeature('content')">
                    <div class="feature-icon">✍️</div>
                    <div class="feature-title">Content Creator</div>
                    <div class="feature-desc">Blogs, articles, social media posts!</div>
                </div>

                <div class="feature-card" onclick="askFeature('math')">
                    <div class="feature-icon">🧮</div>
                    <div class="feature-title">Math Calculator</div>
                    <div class="feature-desc">Complex calculations instantly!</div>
                </div>

                <div class="feature-card" onclick="askFeature('image')">
                    <div class="feature-icon">🎨</div>
                    <div class="feature-title">Image Guide</div>
                    <div class="feature-desc">AI image generation guidance!</div>
                </div>

                <div class="feature-card" onclick="askFeature('translate')">
                    <div class="feature-icon">🌐</div>
                    <div class="feature-title">Translation</div>
                    <div class="feature-desc">Hindi-English translation expert!</div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Voice Recognition Setup
        let recognition;
        let isListening = false;
        let synthesis = window.speechSynthesis;
        let currentVoice = null;

        // Voice settings
        let voiceRate = 1.0;
        let voicePitch = 1.2;
        let voiceVolume = 1.0;

        // Initialize voice settings sliders
        document.getElementById('rateSlider').addEventListener('input', function(e) {
            voiceRate = parseFloat(e.target.value);
            document.getElementById('rateValue').textContent = voiceRate.toFixed(1);
        });

        document.getElementById('pitchSlider').addEventListener('input', function(e) {
            voicePitch = parseFloat(e.target.value);
            document.getElementById('pitchValue').textContent = voicePitch.toFixed(1);
        });

        document.getElementById('volumeSlider').addEventListener('input', function(e) {
            voiceVolume = parseFloat(e.target.value);
            document.getElementById('volumeValue').textContent = voiceVolume.toFixed(1);
        });

        // Load voices
        function loadVoices() {
            const voices = synthesis.getVoices();
            // Try to find best female Hindi/English voice
            currentVoice = voices.find(v => 
                (v.lang.includes('hi') || v.lang.includes('en-IN')) && 
                (v.name.toLowerCase().includes('female') || v.name.toLowerCase().includes('woman'))
            ) || voices.find(v => v.lang.includes('en-US') && v.name.toLowerCase().includes('female'))
              || voices.find(v => v.lang.includes('en'))
              || voices[0];
        }

        // Load voices when available
        if (synthesis.onvoiceschanged !== undefined) {
            synthesis.onvoiceschanged = loadVoices;
        }
        loadVoices();

        // Initialize Speech Recognition
        if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            recognition = new SpeechRecognition();
            recognition.continuous = false;
            recognition.interimResults = false;
            recognition.lang = 'hi-IN';

            re

            <!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mayra - India's First Hindi AI Voice Assistant</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Paytone+One&family=Bebas+Neue&family=Bungee+Inline&family=Outfit:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --neon-pink: #ff006e;
            --neon-blue: #00d9ff;
            --neon-purple: #8338ec;
            --deep-purple: #3a0ca3;
            --gold: #ffd60a;
            --dark-bg: #0a0a0f;
            --card-bg: rgba(131, 56, 236, 0.1);
        }

        body {
            font-family: 'Outfit', sans-serif;
            background: var(--dark-bg);
            color: white;
            overflow-x: hidden;
            cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><circle cx="12" cy="12" r="8" fill="%23ff006e" opacity="0.5"/><circle cx="12" cy="12" r="3" fill="%23ffffff"/></svg>'), auto;
        }

        /* Animated Background */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: 
                radial-gradient(circle at 20% 50%, rgba(131, 56, 236, 0.4) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(255, 0, 110, 0.4) 0%, transparent 50%),
                radial-gradient(circle at 40% 20%, rgba(0, 217, 255, 0.3) 0%, transparent 50%);
            animation: bgPulse 15s ease-in-out infinite alternate;
        }

        @keyframes bgPulse {
            0% { opacity: 0.5; transform: scale(1); }
            100% { opacity: 0.8; transform: scale(1.1); }
        }

        .grain {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            opacity: 0.03;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="300" height="300"><filter id="noise"><feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="4"/></filter><rect width="100%" height="100%" filter="url(%23noise)"/></svg>');
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 30px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: linear-gradient(180deg, rgba(10, 10, 15, 0.95) 0%, transparent 100%);
            backdrop-filter: blur(10px);
        }

        .logo {
            font-family: 'Bungee Inline', cursive;
            font-size: 2.5rem;
            color: var(--neon-pink);
            text-shadow: 0 0 30px var(--neon-pink), 0 0 60px var(--neon-purple);
            animation: logoGlow 3s ease-in-out infinite alternate;
        }

        @keyframes logoGlow {
            0% { text-shadow: 0 0 20px var(--neon-pink), 0 0 40px var(--neon-purple); }
            100% { text-shadow: 0 0 40px var(--neon-pink), 0 0 80px var(--neon-purple); }
        }

        .nav-btn {
            padding: 15px 40px;
            background: linear-gradient(135deg, var(--neon-pink), var(--neon-purple));
            border: 3px solid var(--neon-blue);
            color: white;
            font-weight: 800;
            font-size: 1.1rem;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            text-transform: uppercase;
            letter-spacing: 2px;
            box-shadow: 0 0 30px rgba(255, 0, 110, 0.5);
            transition: all 0.3s ease;
        }

        .nav-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: left 0.5s;
        }

        .nav-btn:hover::before {
            left: 100%;
        }

        .nav-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 40px rgba(255, 0, 110, 0.8);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0 5%;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            text-align: center;
            z-index: 10;
            animation: fadeInUp 1s ease-out;
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hero-title {
            font-family: 'Bebas Neue', cursive;
            font-size: clamp(4rem, 12vw, 10rem);
            line-height: 0.9;
            margin-bottom: 20px;
            background: linear-gradient(135deg, var(--neon-pink), var(--neon-blue), var(--gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-transform: uppercase;
            letter-spacing: 5px;
            animation: titleShine 3s ease-in-out infinite;
        }

        @keyframes titleShine {
            0%, 100% { filter: brightness(1) hue-rotate(0deg); }
            50% { filter: brightness(1.3) hue-rotate(20deg); }
        }

        .hero-subtitle {
            font-family: 'Paytone One', sans-serif;
            font-size: clamp(1.5rem, 4vw, 3rem);
            color: var(--gold);
            margin-bottom: 30px;
            text-transform: uppercase;
            letter-spacing: 3px;
            animation: fadeInUp 1s ease-out 0.3s both;
        }

        .tagline {
            font-size: clamp(1rem, 2vw, 1.5rem);
            margin-bottom: 50px;
            color: var(--neon-blue);
            font-weight: 600;
            animation: fadeInUp 1s ease-out 0.6s both;
        }

        .cta-container {
            display: flex;
            gap: 30px;
            justify-content: center;
            flex-wrap: wrap;
            animation: fadeInUp 1s ease-out 0.9s both;
        }

        .cta-btn {
            padding: 25px 60px;
            font-size: 1.5rem;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 3px;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            border: none;
            transition: all 0.4s ease;
        }

        .cta-primary {
            background: linear-gradient(135deg, var(--neon-pink), var(--neon-purple));
            color: white;
            box-shadow: 0 10px 50px rgba(255, 0, 110, 0.5), 0 0 100px rgba(131, 56, 236, 0.3);
            animation: ctaPulse 2s ease-in-out infinite;
        }

        @keyframes ctaPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .cta-primary:hover {
            transform: scale(1.1);
            box-shadow: 0 15px 70px rgba(255, 0, 110, 0.8), 0 0 150px rgba(131, 56, 236, 0.5);
        }

        .cta-secondary {
            background: transparent;
            color: var(--neon-blue);
            border: 3px solid var(--neon-blue);
            box-shadow: 0 0 30px rgba(0, 217, 255, 0.3);
        }

        .cta-secondary:hover {
            background: var(--neon-blue);
            color: var(--dark-bg);
            box-shadow: 0 10px 50px rgba(0, 217, 255, 0.6);
        }

        /* Floating Elements */
        .float-icon {
            position: absolute;
            font-size: 4rem;
            opacity: 0.15;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-30px) rotate(10deg); }
        }

        .icon-1 { top: 10%; left: 10%; animation-delay: 0s; }
        .icon-2 { top: 20%; right: 15%; animation-delay: 1s; }
        .icon-3 { bottom: 20%; left: 15%; animation-delay: 2s; }
        .icon-4 { bottom: 15%; right: 10%; animation-delay: 3s; }

        /* Features Section */
        .features {
            padding: 150px 5%;
            position: relative;
        }

        .section-title {
            font-family: 'Bebas Neue', cursive;
            font-size: clamp(3rem, 8vw, 6rem);
            text-align: center;
            margin-bottom: 100px;
            background: linear-gradient(135deg, var(--gold), var(--neon-pink));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-transform: uppercase;
            letter-spacing: 5px;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
            margin-bottom: 100px;
        }

        .feature-card {
            background: var(--card-bg);
            border: 2px solid var(--neon-purple);
            padding: 50px 40px;
            position: relative;
            overflow: hidden;
            transition: all 0.5s ease;
            backdrop-filter: blur(10px);
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 0, 110, 0.2), transparent);
            transition: left 0.7s;
        }

        .feature-card:hover::before {
            left: 100%;
        }

        .feature-card:hover {
            transform: translateY(-10px);
            border-color: var(--neon-pink);
            box-shadow: 0 20px 60px rgba(255, 0, 110, 0.4);
        }

        .feature-icon {
            font-size: 5rem;
            margin-bottom: 30px;
            display: block;
            filter: drop-shadow(0 0 20px var(--neon-pink));
        }

        .feature-title {
            font-family: 'Paytone One', sans-serif;
            font-size: 2rem;
            margin-bottom: 20px;
            color: var(--gold);
            text-transform: uppercase;
        }

        .feature-desc {
            font-size: 1.2rem;
            line-height: 1.8;
            opacity: 0.9;
        }

        /* Screenshots Section */
        .screenshots {
            padding: 150px 5%;
            background: linear-gradient(180deg, transparent 0%, rgba(131, 56, 236, 0.1) 50%, transparent 100%);
        }

        .screenshot-showcase {
            max-width: 1200px;
            margin: 0 auto;
            position: relative;
            height: 600px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .screenshot-main {
            width: 100%;
            max-width: 900px;
            height: 500px;
            background: linear-gradient(135deg, var(--deep-purple), var(--neon-purple));
            border: 5px solid var(--neon-pink);
            box-shadow: 0 30px 100px rgba(255, 0, 110, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            font-family: 'Bebas Neue', cursive;
            position: relative;
            overflow: hidden;
        }

        .screenshot-main::before {
            content: '';
            position: absolute;
            width: 200%;
            height: 200%;
            background: conic-gradient(
                from 0deg,
                transparent,
                var(--neon-pink),
                transparent,
                var(--neon-blue),
                transparent
            );
            animation: rotateBorder 4s linear infinite;
        }

        @keyframes rotateBorder {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .screenshot-content {
            position: relative;
            z-index: 1;
            background: var(--dark-bg);
            width: calc(100% - 20px);
            height: calc(100% - 20px);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Download Section */
        .download {
            padding: 150px 5%;
            text-align: center;
        }

        .download-box {
            max-width: 800px;
            margin: 0 auto;
            background: linear-gradient(135deg, rgba(255, 0, 110, 0.2), rgba(131, 56, 236, 0.2));
            border: 3px solid var(--neon-blue);
            padding: 80px 60px;
            position: relative;
            overflow: hidden;
            backdrop-filter: blur(20px);
        }

        .download-title {
            font-family: 'Bebas Neue', cursive;
            font-size: 4rem;
            margin-bottom: 30px;
            color: var(--gold);
            text-transform: uppercase;
            letter-spacing: 5px;
        }

        .download-info {
            font-size: 1.5rem;
            margin-bottom: 50px;
            line-height: 1.8;
        }

        .download-btn {
            padding: 30px 80px;
            font-size: 2rem;
            font-weight: 800;
            background: linear-gradient(135deg, var(--gold), var(--neon-pink));
            color: var(--dark-bg);
            border: none;
            cursor: pointer;
            text-transform: uppercase;
            letter-spacing: 3px;
            box-shadow: 0 15px 60px rgba(255, 214, 10, 0.5);
            position: relative;
            overflow: hidden;
            transition: all 0.4s ease;
        }

        .download-btn::after {
            content: '⚡';
            position: absolute;
            right: 30px;
            font-size: 2.5rem;
            animation: lightning 2s ease-in-out infinite;
        }

        @keyframes lightning {
            0%, 100% { opacity: 1; transform: translateX(0); }
            50% { opacity: 0.5; transform: translateX(10px); }
        }

        .download-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 20px 80px rgba(255, 214, 10, 0.8);
        }

        /* Footer */
        footer {
            padding: 80px 5%;
            text-align: center;
            border-top: 2px solid var(--neon-purple);
            background: linear-gradient(180deg, transparent 0%, rgba(131, 56, 236, 0.1) 100%);
        }

        .footer-text {
            font-size: 1.2rem;
            margin-bottom: 20px;
            color: var(--neon-blue);
        }

        .creator {
            font-family: 'Paytone One', sans-serif;
            font-size: 2rem;
            color: var(--gold);
            margin-bottom: 10px;
        }

        .tagline-footer {
            font-size: 1.5rem;
            color: var(--neon-pink);
            font-weight: 600;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .logo { font-size: 1.8rem; }
            .nav-btn { padding: 12px 25px; font-size: 0.9rem; }
            .cta-btn { padding: 20px 40px; font-size: 1.2rem; }
            .feature-card { padding: 40px 30px; }
            .download-box { padding: 60px 40px; }
            .download-btn { padding: 25px 50px; font-size: 1.5rem; }
            .screenshot-main { height: 400px; }
        }
    </style>
</head>
<body>
    <div class="bg-animation"></div>
    <div class="grain"></div>

    <nav>
        <div class="logo">MAYRA</div>
        <button class="nav-btn" onclick="scrollToDownload()">Download Now</button>
    </nav>

    <section class="hero">
        <div class="float-icon icon-1">🎤</div>
        <div class="float-icon icon-2">💻</div>
        <div class="float-icon icon-3">✨</div>
        <div class="float-icon icon-4">🚀</div>
        
        <div class="hero-content">
            <h1 class="hero-title">MAYRA</h1>
            <h2 class="hero-subtitle">India's First Hindi AI Voice Assistant</h2>
            <p class="tagline">ChatGPT se bhi zyada powerful! 🔥 Hindi aur English dono me expert!</p>
            <div class="cta-container">
                <button class="cta-btn cta-primary" onclick="scrollToDownload()">Download Free ⚡</button>
                <button class="cta-btn cta-secondary" onclick="scrollToFeatures()">Explore Features</button>
            </div>
        </div>
    </section>

    <section class="features" id="features">
        <h2 class="section-title">Powerful Features</h2>
        <div class="features-grid">
            <div class="feature-card">
                <span class="feature-icon">🎤</span>
                <h3 class="feature-title">Voice Commands</h3>
                <p class="feature-desc">Hindi aur English me baat karein. Natural voice recognition jo aapko perfectly samajhti hai!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">🔊</span>
                <h3 class="feature-title">Female Voice</h3>
                <p class="feature-desc">Attractive, sweet, aur caring female voice jo har answer ko bolkar sunati hai. Human ki tarah natural!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">💻</span>
                <h3 class="feature-title">Coding Help</h3>
                <p class="feature-desc">Har programming language me expert! Python, JavaScript, C++, Java - sab kuch sikhayegi Mayra!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">💡</span>
                <h3 class="feature-title">Problem Solver</h3>
                <p class="feature-desc">Har problem ka instant solution! Technical, creative, logical - kisi bhi type ki problem ho!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">🎨</span>
                <h3 class="feature-title">Content Creator</h3>
                <p class="feature-desc">Blogs, articles, social media posts - professional content create karegi Mayra aapke liye!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">🖼️</span>
                <h3 class="feature-title">Image Generator</h3>
                <p class="feature-desc">AI-powered image generation guidance! Photo editing aur creation me expert assistance!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">🧮</span>
                <h3 class="feature-title">Math Calculator</h3>
                <p class="feature-desc">Complex calculations instantly solve karegi! Scientific calculations se lekar basic math tak!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">👑</span>
                <h3 class="feature-title">Personal Touch</h3>
                <p class="feature-desc">Aapko "Boss" ya "Montoo Sir" kehti hai! Respectful aur caring assistant jo samajhti hai aapki value!</p>
            </div>
            
            <div class="feature-card">
                <span class="feature-icon">💻</span>
                <h3 class="feature-title">Desktop Ready</h3>
                <p class="feature-desc">Kisi bhi desktop ya laptop par chalta hai! Chrome, Edge, Firefox - sab browsers me perfect!</p>
            </div>
        </div>
    </section>

    <section class="screenshots">
        <h2 class
