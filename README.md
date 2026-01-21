<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>İhracat İstihbarat Paneli | Türk Ürünleri</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
    
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #F1F5F9; color: #0F172A; }
        
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            height: 350px;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 768px) {
            .chart-container { height: 400px; }
        }

        .fade-in { animation: fadeIn 0.8s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        
        .gemini-glow {
            box-shadow: 0 0 15px rgba(79, 70, 229, 0.3);
            transition: all 0.3s ease;
        }
        .gemini-glow:hover {
            box-shadow: 0 0 25px rgba(79, 70, 229, 0.6);
        }

        .loader {
            border: 3px solid #f3f3f3;
            border-top: 3px solid #4F46E5;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        .card-shadow { box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1); }
        
        .pulse-audio {
            animation: pulse 1.5s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.05); opacity: 0.8; }
            100% { transform: scale(1); opacity: 1; }
        }

        .btn-shimmer {
            background-size: 200% auto;
            animation: shimmer 2s linear infinite;
        }
        @keyframes shimmer {
            to { background-position: 200% center; }
        }
    </style>
</head>
<body class="overflow-x-hidden">

    <!-- Navigasyon -->
    <nav class="bg-white shadow-md sticky top-0 z-50 border-b border-indigo-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex-shrink-0 flex items-center">
                    <span class="text-3xl mr-2">🚀</span>
                    <h1 class="font-bold text-2xl tracking-tight text-indigo-900">İhracat<span class="text-amber-500">Rotası</span></h1>
                </div>
                <div class="hidden md:flex space-x-8 text-sm font-medium text-gray-500">
                    <a href="#ai-analyst" class="hover:text-indigo-600 transition">Yapay Zeka</a>
                    <a href="#compare-section" class="hover:text-indigo-600 transition">Karşılaştırma</a>
                    <a href="#market-data" class="hover:text-indigo-600 transition">İstatistikler</a>
                </div>
                <div class="flex items-center gap-2">
                    <span class="w-2 h-2 rounded-full bg-indigo-500 animate-pulse"></span>
                    <span class="text-xs font-bold text-gray-400">GEMINI 2.5 FLASH PRO</span>
                </div>
            </div>
        </div>
    </nav>

    <!-- Başlık Bölümü -->
    <header class="bg-gradient-to-r from-indigo-900 via-indigo-800 to-blue-800 text-white py-20">
        <div class="max-w-5xl mx-auto px-4 text-center fade-in">
            <h2 class="text-4xl md:text-6xl font-extrabold mb-6 tracking-tight">İhracatınızda <span class="text-amber-400">Yapay Zeka</span> Devrimi</h2>
            <p class="text-lg md:text-xl text-indigo-100 max-w-3xl mx-auto mb-10 leading-relaxed">
                Gemini API ile pazar trendlerini analiz edin, e-posta taslakları hazırlayın ve görsel dünyanızı saniyeler içinde kurgulayın.
            </p>
        </div>
    </header>

    <!-- Yapay Zeka Araç Kutusu -->
    <section id="ai-analyst" class="max-w-7xl mx-auto px-4 -mt-10 mb-20 relative z-10 fade-in">
        <div class="bg-white rounded-2xl shadow-xl border border-indigo-50 overflow-hidden gemini-glow">
            <div class="bg-indigo-600 p-1"></div>
            <div class="p-8 md:p-12">
                <div class="mb-8">
                    <h3 class="text-2xl font-bold text-gray-900 flex items-center">
                        <span class="text-3xl mr-3">✨</span> Akıllı Operasyon Merkezi
                    </h3>
                    <p class="text-gray-500 mt-2">Analiz etmek veya operasyonunu kurgulamak istediğiniz ürünü yazın.</p>
                </div>

                <div class="flex flex-col gap-6">
                    <div class="relative">
                        <input type="text" id="aiPrompt" placeholder="Ürününüzü tanımlayın (Örn: Siyah zeytin, el dokuması kilim...)" 
                            class="w-full pl-6 pr-12 py-4 bg-gray-50 border border-gray-200 rounded-xl focus:ring-4 focus:ring-indigo-100 focus:border-indigo-500 text-lg transition-all outline-none">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-6 gap-3">
                        <button onclick="runAIFeature('market')" class="bg-indigo-600 hover:bg-indigo-700 text-white py-3 rounded-xl font-bold shadow-lg transition-all flex items-center justify-center gap-2">
                            <span>Pazar Analizi</span>
                        </button>
                        <button onclick="runAIFeature('naming')" class="bg-purple-600 hover:bg-purple-700 text-white py-3 rounded-xl font-bold shadow-lg transition-all flex items-center justify-center gap-2">
                            <span>İsim & Slogan</span>
                        </button>
                        <button onclick="runAIFeature('trends')" class="bg-blue-500 hover:bg-blue-600 text-white py-3 rounded-xl font-bold shadow-lg transition-all flex items-center justify-center gap-2">
                            <span>Canlı Trendler ✨</span>
                        </button>
                        <button onclick="runAIFeature('email')" class="bg-pink-600 hover:bg-pink-700 text-white py-3 rounded-xl font-bold shadow-lg transition-all flex items-center justify-center gap-2">
                            <span>E-posta Taslağı ✨</span>
                        </button>
                        <button onclick="runAIFeature('checklist')" class="bg-gray-800 hover:bg-black text-white py-3 rounded-xl font-bold shadow-lg transition-all flex items-center justify-center gap-2">
                            <span>Kontrol Listesi ✨</span>
                        </button>
                        <button onclick="runAIFeature('visual')" class="bg-emerald-600 hover:bg-emerald-700 text-white py-3 rounded-xl font-bold shadow-lg transition-all flex items-center justify-center gap-2">
                            <span>Görsel Taslak</span>
                        </button>
                    </div>
                </div>

                <!-- Yapay Zeka Yanıt Alanı -->
                <div id="aiOutput" class="hidden mt-8 bg-gradient-to-br from-indigo-50 to-white border border-indigo-100 rounded-xl p-6 md:p-8">
                    <div id="aiHeader" class="flex flex-wrap items-center justify-between mb-4 border-b border-indigo-200 pb-2 gap-4">
                        <div class="flex items-center gap-2 text-indigo-800 font-bold">
                            <span>🤖</span> <span id="aiTitle">İşlem Sonucu</span>
                        </div>
                        <div class="flex items-center gap-3">
                            <button id="ttsBtn" onclick="readAnalysis()" class="hidden bg-indigo-100 hover:bg-indigo-200 text-indigo-700 px-3 py-1 rounded-full text-xs font-bold flex items-center gap-1 transition-all">
                                <span>🔊</span> Sesli Dinle ✨
                            </button>
                            <button onclick="copyResponse()" class="text-xs text-indigo-600 hover:underline font-bold">Sonucu Kopyala</button>
                        </div>
                    </div>
                    
                    <div id="aiLoading" class="hidden flex flex-col items-center justify-center py-10">
                        <div class="loader mb-4"></div>
                        <p class="text-sm text-indigo-600 font-medium animate-pulse">Gemini canlı verileri topluyor...</p>
                    </div>

                    <div id="aiText" class="prose prose-indigo max-w-none text-gray-700 leading-relaxed whitespace-pre-line"></div>
                    
                    <div id="aiImageContainer" class="hidden mt-6 flex flex-col items-center">
                        <p class="text-xs text-gray-400 mb-2 italic">Imagen 4.0 tarafından oluşturulan pazarlama görseli:</p>
                        <img id="aiGeneratedImg" class="rounded-xl shadow-2xl max-w-full h-auto border-4 border-white" alt="Yapay Zeka Taslağı">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Pazar Karşılaştırma Modülü -->
    <section id="compare-section" class="max-w-7xl mx-auto px-4 mb-20 fade-in">
        <div class="bg-indigo-900 rounded-3xl p-8 md:p-12 text-white shadow-2xl overflow-hidden relative">
            <div class="absolute top-0 right-0 w-64 h-64 bg-indigo-800 rounded-full -mr-32 -mt-32 opacity-50 blur-3xl"></div>
            
            <div class="relative z-10">
                <h3 class="text-3xl font-bold mb-4 flex items-center gap-3">
                    <span>⚔️</span> Hedef Pazar Karşılaştırma ✨
                </h3>
                <p class="text-indigo-200 mb-8 max-w-2xl">Aynı ürün için iki ülke arasındaki rekabeti, gümrük vergilerini ve karlılığı kıyaslayın.</p>
                
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider mb-2 text-indigo-300">Ürün</label>
                        <input type="text" id="compareProduct" placeholder="Örn: Bal" class="w-full bg-indigo-800 border border-indigo-700 rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider mb-2 text-indigo-300">1. Ülke</label>
                        <input type="text" id="country1" placeholder="Örn: İngiltere" class="w-full bg-indigo-800 border border-indigo-700 rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold uppercase tracking-wider mb-2 text-indigo-300">2. Ülke</label>
                        <input type="text" id="country2" placeholder="Örn: Fransa" class="w-full bg-indigo-800 border border-indigo-700 rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                </div>
                
                <button onclick="compareMarkets()" class="bg-amber-500 hover:bg-amber-600 text-indigo-950 px-8 py-3 rounded-xl font-black transition-all flex items-center gap-2">
                    <span>STRATEJİ ÜRET ✨</span>
                </button>

                <div id="compareResult" class="hidden mt-12 grid grid-cols-1 lg:grid-cols-2 gap-8">
                    <!-- Dinamik İçerik -->
                </div>
            </div>
        </div>
    </section>

    <!-- Grafik Alanı -->
    <main class="max-w-7xl mx-auto px-4 py-12 space-y-24">
        <section id="market-data" class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5">
                <div class="inline-block bg-amber-100 text-amber-800 px-3 py-1 rounded-full text-xs font-bold mb-4">Veri Bilimi</div>
                <h3 class="text-3xl font-bold text-gray-900 mb-6">İhracat Hacminizi Tahminleyin</h3>
                <p class="text-gray-600 text-lg mb-6 leading-relaxed">
                    Yapay zeka modellerimiz, geçmiş verileri ve global ekonomik sinyalleri işleyerek kategorinizdeki büyüme potansiyelini öngörür.
                </p>
                <div class="bg-indigo-50 p-6 rounded-xl border border-indigo-100">
                    <h5 class="font-bold text-indigo-900 mb-2">Pazar Notu:</h5>
                    <p class="text-sm text-indigo-700">Canlı Trend Analizi butonunu kullanarak şu anki pazar doygunluğunu kontrol edebilirsiniz.</p>
                </div>
            </div>
            <div class="lg:col-span-7">
                <div class="bg-white p-6 rounded-2xl shadow-lg border border-gray-100">
                    <h4 class="text-center font-bold text-gray-800 mb-4">Sektörel Büyüme Projeksiyonu</h4>
                    <div class="chart-container">
                        <canvas id="marketGrowthChart"></canvas>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 flex flex-col md:flex-row justify-between items-center text-center md:text-left">
            <div class="mb-4 md:mb-0">
                <span class="font-bold text-white text-lg">İhracatRotası v2.5</span>
                <p class="text-xs mt-1">Türk İhracatçılar için Akıllı Çözümler</p>
            </div>
            <div class="text-xs">
                <p>&copy; 2026 İhracat Paneli. Tüm analizler yapay zeka tarafından desteklenmektedir.</p>
            </div>
        </div>
    </footer>

    <script>
        // --- 1. AYARLAR ---
        const apiKey = ""; // API anahtarı çalışma ortamı tarafından otomatik enjekte edilir

        function wrapLabel(str, maxLen = 16) {
            if (str.length <= maxLen) return str;
            const words = str.split(' ');
            const lines = [];
            let currentLine = words[0];
            for (let i = 1; i < words.length; i++) {
                if ((currentLine + " " + words[i]).length <= maxLen) {
                    currentLine += " " + words[i];
                } else {
                    lines.push(currentLine);
                    currentLine = words[i];
                }
            }
            lines.push(currentLine);
            return lines;
        }

        // --- 2. YAPAY ZEKA FONKSİYONLARI ---

        async function runAIFeature(type) {
            const promptInput = document.getElementById('aiPrompt').value;
            if (!promptInput) {
                alert("Lütfen bir ürün tanımı giriniz.");
                return;
            }

            const outputDiv = document.getElementById('aiOutput');
            const outputText = document.getElementById('aiText');
            const outputTitle = document.getElementById('aiTitle');
            const loader = document.getElementById('aiLoading');
            const imgContainer = document.getElementById('aiImageContainer');
            const ttsBtn = document.getElementById('ttsBtn');

            outputDiv.classList.remove('hidden');
            loader.classList.remove('hidden');
            outputText.innerText = "";
            imgContainer.classList.add('hidden');
            ttsBtn.classList.add('hidden');

            try {
                if (type === 'market') {
                    outputTitle.innerText = "Derin Pazar Analizi";
                    const sys = "Sen uzman bir ihracat danışmanısın. Kullanıcının ürünü için hedef pazar, rakip analizi ve fiyat stratejisi sun. Türkçe yanıtla.";
                    await generateText(promptInput, sys);
                    ttsBtn.classList.remove('hidden');
                } else if (type === 'naming') {
                    outputTitle.innerText = "İsim & Slogan Tasarımları ✨";
                    const sys = "Bu ürün için küresel pazara uygun 5 adet profesyonel İngilizce isim ve Türkçe anlamlı slogun üret.";
                    await generateText(promptInput, sys);
                } else if (type === 'trends') {
                    outputTitle.innerText = "Canlı Trend Analizi ✨";
                    const sys = "Google Search kullanarak bu ürünün global pazardaki son trendlerini, haberlerini ve popüler kullanım alanlarını raporla. Kaynakları belirt.";
                    await generateTextWithSearch(promptInput, sys);
                } else if (type === 'email') {
                    outputTitle.innerText = "Satış E-postası Taslağı ✨";
                    const sys = "Kullanıcının ürünü için yabancı distribütörlere gönderilecek, profesyonel bir soğuk satış e-postası taslağı oluştur (İngilizce ve Türkçe).";
                    await generateText(promptInput, sys);
                } else if (type === 'checklist') {
                    outputTitle.innerText = "Pazara Giriş Kontrol Listesi ✨";
                    const sys = "Kullanıcının ürünü için ihracata hazırlık sürecinde yapılması gereken yasal, lojistik ve pazarlama adımlarını içeren maddeli bir liste oluştur.";
                    await generateText(promptInput, sys);
                } else if (type === 'visual') {
                    outputTitle.innerText = "Ürün Fotoğrafı Taslağı";
                    await generateImage(promptInput);
                }
            } catch (error) {
                outputText.innerText = "Hata: " + error.message;
            } finally {
                loader.classList.add('hidden');
            }
        }

        async function generateText(prompt, system) {
            const outputText = document.getElementById('aiText');
            const response = await fetchWithRetry(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    contents: [{ parts: [{ text: prompt }] }],
                    systemInstruction: { parts: [{ text: system }] }
                })
            });
            const data = await response.json();
            outputText.innerText = data.candidates?.[0]?.content?.parts?.[0]?.text || "İçerik üretilemedi.";
        }

        async function generateTextWithSearch(prompt, system) {
            const outputText = document.getElementById('aiText');
            const response = await fetchWithRetry(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    contents: [{ parts: [{ text: prompt }] }],
                    systemInstruction: { parts: [{ text: system }] },
                    tools: [{ "google_search": {} }]
                })
            });
            const data = await response.json();
            const text = data.candidates?.[0]?.content?.parts?.[0]?.text || "Veri bulunamadı.";
            const sources = data.candidates?.[0]?.groundingMetadata?.groundingAttributions?.map(a => `<li><a href="${a.web?.uri}" target="_blank" class="text-blue-500 underline">${a.web?.title}</a></li>`).join('') || "";
            
            outputText.innerHTML = `<div>${text}</div>${sources ? `<div class="mt-4 border-t pt-2"><strong>Kaynaklar:</strong><ul class="text-xs list-disc pl-4">${sources}</ul></div>` : ""}`;
        }

        async function generateImage(prompt) {
            const imgContainer = document.getElementById('aiImageContainer');
            const genImg = document.getElementById('aiGeneratedImg');
            const imagePrompt = `Professional commercial photography of ${prompt}, studio lighting, premium packaging, white background, 4k, cinematic.`;
            
            const response = await fetchWithRetry(`https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    instances: { prompt: imagePrompt },
                    parameters: { sampleCount: 1 }
                })
            });
            const result = await response.json();
            const imageUrl = `data:image/png;base64,${result.predictions[0].bytesBase64Encoded}`;
            genImg.src = imageUrl;
            imgContainer.classList.remove('hidden');
        }

        async function compareMarkets() {
            const product = document.getElementById('compareProduct').value;
            const c1 = document.getElementById('country1').value;
            const c2 = document.getElementById('country2').value;
            const container = document.getElementById('compareResult');

            if (!product || !c1 || !c2) {
                alert("Lütfen ürün ve her iki ülke adını girin.");
                return;
            }

            container.classList.remove('hidden');
            container.innerHTML = `<div class="col-span-full flex flex-col items-center py-10"><div class="loader mb-4"></div><p>Gemini karşılaştırmalı strateji üretiyor...</p></div>`;

            const prompt = `${product} ürünü için ${c1} ve ${c2} pazarlarını vergiler, pazar büyüklüğü ve talep açısından kıyasla. JSON formatında yanıtla.`;

            try {
                const response = await fetchWithRetry(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: prompt }] }],
                        generationConfig: { 
                            responseMimeType: "application/json",
                            responseSchema: {
                                type: "OBJECT",
                                properties: {
                                    market1_name: { type: "STRING" },
                                    market1_analysis: { type: "STRING" },
                                    market2_name: { type: "STRING" },
                                    market2_analysis: { type: "STRING" },
                                    winner_market_name: { type: "STRING" },
                                    winner_reason: { type: "STRING" }
                                }
                            }
                        }
                    })
                });
                const data = await response.json();
                const result = JSON.parse(data.candidates[0].content.parts[0].text);

                container.innerHTML = `
                    <div class="bg-white/10 p-6 rounded-2xl border border-white/20">
                        <h4 class="text-xl font-bold mb-4 text-amber-400">📊 ${result.market1_name}</h4>
                        <p class="text-sm">${result.market1_analysis}</p>
                    </div>
                    <div class="bg-white/10 p-6 rounded-2xl border border-white/20">
                        <h4 class="text-xl font-bold mb-4 text-amber-400">📊 ${result.market2_name}</h4>
                        <p class="text-sm">${result.market2_analysis}</p>
                    </div>
                    <div class="col-span-full bg-amber-500 text-indigo-950 p-6 rounded-2xl">
                        <h4 class="text-xl font-black mb-1 italic">Tavsiye Edilen: ${result.winner_market_name} 🏆</h4>
                        <p class="text-sm font-bold">${result.winner_reason}</p>
                    </div>
                `;
            } catch (error) {
                container.innerHTML = `<p class="col-span-full text-center text-red-300">Strateji üretilemedi.</p>`;
            }
        }

        async function readAnalysis() {
            const text = document.getElementById('aiText').innerText;
            const btn = document.getElementById('ttsBtn');
            if (!text) return;
            
            btn.innerHTML = `<span>⏳</span> Seslendiriliyor...`;
            btn.classList.add('pulse-audio');

            try {
                const response = await fetchWithRetry(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: "Profesyonelce seslendir: " + text.substring(0, 800) }] }],
                        generationConfig: { 
                            responseModalities: ["AUDIO"],
                            speechConfig: { voiceConfig: { prebuiltVoiceConfig: { voiceName: "Puck" } } }
                        },
                        model: "gemini-2.5-flash-preview-tts"
                    })
                });
                const result = await response.json();
                const pcmData = result.candidates[0].content.parts[0].inlineData.data;
                const mimeType = result.candidates[0].content.parts[0].inlineData.mimeType;
                const rate = parseInt(mimeType.match(/rate=(\d+)/)?.[1] || "24000");
                playPcm(pcmData, rate);
            } finally {
                btn.innerHTML = `<span>🔊</span> Sesli Dinle ✨`;
                btn.classList.remove('pulse-audio');
            }
        }

        function playPcm(base64, rate) {
            const binary = atob(base64);
            const len = binary.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) bytes[i] = binary.charCodeAt(i);
            const header = createWavHeader(len, rate);
            const blob = new Blob([header, bytes], { type: 'audio/wav' });
            new Audio(URL.createObjectURL(blob)).play();
        }

        function createWavHeader(len, rate) {
            const buf = new ArrayBuffer(44);
            const v = new DataView(buf);
            const s = (o, str) => { for(let i=0; i<str.length; i++) v.setUint8(o+i, str.charCodeAt(i)); };
            s(0, 'RIFF'); v.setUint32(4, 36+len, true); s(8, 'WAVE'); s(12, 'fmt '); v.setUint32(16, 16, true);
            v.setUint16(20, 1, true); v.setUint16(22, 1, true); v.setUint32(24, rate, true); v.setUint32(28, rate*2, true);
            v.setUint16(32, 2, true); v.setUint16(34, 16, true); s(36, 'data'); v.setUint32(40, len, true);
            return buf;
        }

        async function fetchWithRetry(url, options, retries = 5) {
            for (let i = 0; i < retries; i++) {
                try {
                    const response = await fetch(url, options);
                    if (response.ok) return response;
                } catch (e) {}
                await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
            }
            throw new Error("API bağlantısı kurulamadı.");
        }

        function copyResponse() {
            const text = document.getElementById('aiText').innerText;
            const t = document.createElement('textarea');
            t.value = text; document.body.appendChild(t); t.select(); document.execCommand('copy'); document.body.removeChild(t);
            alert("Kopyalandı!");
        }

        // --- 3. GRAFİK ---
        document.addEventListener('DOMContentLoaded', () => {
            const growthCanvas = document.getElementById('marketGrowthChart');
            if (growthCanvas) {
                const ctx = growthCanvas.getContext('2d');
                new Chart(ctx, {
                    type: 'line',
                    data: {
                        labels: ['2023', '2024', '2025', '2026', '2027'],
                        datasets: [{
                            label: 'Potansiyel Büyüme (%)',
                            data: [5, 12, 18, 25, 32],
                            borderColor: '#4F46E5',
                            backgroundColor: 'rgba(79, 70, 229, 0.1)',
                            fill: true,
                            tension: 0.4
                        }]
                    },
                    options: { 
                        responsive: true, 
                        maintainAspectRatio: false,
                        plugins: { 
                            tooltip: {
                                callbacks: {
                                    title: (items) => items[0].label
                                }
                            }
                        }
                    }
                });
            }

            const exportCanvas = document.getElementById('exportDestinationsChart');
            if (exportCanvas) {
                const ctx = exportCanvas.getContext('2d');
                new Chart(ctx, {
                    type: 'bar',
                    data: {
                        labels: ['Almanya', 'ABD', 'İngiltere', 'Fransa'].map(l => wrapLabel(l)),
                        datasets: [{
                            label: 'Talep Skoru',
                            data: [88, 95, 76, 70],
                            backgroundColor: '#4F46E5'
                        }]
                    },
                    options: { responsive: true, maintainAspectRatio: false }
                });
            }
        });
    </script>
</body>
</html>
