<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>新春大禮，紅包等你！- 勞發署補助大紅包</title>
    <style>
        :root {
            --gold: #ffd700;
            --red: #d32f2f;
            --dark-red: #8b0000;
        }

        body {
            background-color: #f5f5f5;
            font-family: "Microsoft JhengHei", sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
            padding: 20px;
        }

        h1 { color: var(--red); margin-bottom: 10px; }

        /* 拉霸外框 */
        .slot-machine {
            background: linear-gradient(145deg, var(--red), var(--dark-red));
            padding: 30px;
            border-radius: 20px;
            border: 8px solid var(--gold);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            text-align: center;
            width: 320px;
        }

        .display-window {
            background: #fff;
            height: 80px;
            overflow: hidden;
            border-radius: 10px;
            margin-bottom: 20px;
            border: 4px inset #ccc;
            position: relative;
        }

        .strip {
            position: absolute;
            width: 100%;
            top: 0;
            transition: top 2s cubic-bezier(0.45, 0.05, 0.55, 0.95);
        }

        .amount-item {
            height: 80px;
            line-height: 80px;
            font-size: 2rem;
            font-weight: bold;
            color: #333;
        }

        /* 紅包樣式 */
        .red-envelope {
            width: 200px;
            height: 280px;
            background-color: var(--red);
            margin: 30px auto;
            border-radius: 15px;
            position: relative;
            perspective: 1000px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        .envelope-flap {
            position: absolute;
            top: 0;
            width: 100%;
            height: 50%;
            background-color: var(--dark-red);
            border-bottom: 2px solid var(--gold);
            z-index: 2;
            transform-origin: top;
            transition: transform 0.8s ease;
            display: flex;
            justify-content: center;
            align-items: flex-end;
        }

        .envelope-flap::after {
            content: "福";
            color: var(--gold);
            font-size: 2rem;
            margin-bottom: 10px;
        }

        .red-envelope.open .envelope-flap {
            transform: rotateX(180deg);
        }

        .content {
            padding: 20px;
            text-align: center;
            color: white;
            opacity: 0;
            transition: opacity 0.5s 0.5s;
        }

        .red-envelope.open .content { opacity: 1; }

        button {
            background: var(--gold);
            color: var(--dark-red);
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 4px 0 #b8860b;
            transition: 0.2s;
        }

        button:active {
            transform: translateY(4px);
            box-shadow: none;
        }

        button:disabled { background: #ccc; cursor: not-allowed; box-shadow: none; }

        .desc { font-size: 0.9rem; margin-top: 10px; color: #ffeb3b; }
    </style>
</head>
<body>

    <h1>🧧 新春大禮，紅包等你 🧧</h1>
    <p>勞動部勞動力發展署補助方案大賞</p>

    <div class="slot-machine">
        <div class="display-window">
            <div id="strip" class="strip">
                </div>
        </div>
        
        <button id="spinBtn" onclick="spin()">按此開始抽獎</button>

        <div id="envelope" class="red-envelope">
            <div class="envelope-flap"></div>
            <div class="content">
                <h3 id="prizeName">等待抽獎...</h3>
                <p id="prizeDetail"></p>
            </div>
        </div>
    </div>

    <script>
        const prizes = [
            { name: "青年職得好評", amount: "30,000 元", detail: "針對青年提供職涯規劃與就業獎勵金" },
            { name: "55就業獎勵", amount: "60,000 元", detail: "鼓勵壯世代重返職場，穩定就業獎勵" },
            { name: "婦女再就業獎勵", amount: "30,000 元", detail: "支持婦女重返職場，自主尋職津貼" },
            { name: "缺工就業獎勵", amount: "108,000 元", detail: "投入特定缺工產業，長期就業補助" },
            { name: "跨域津貼", amount: "最高 30,000 元", detail: "異地就業交通(3K)、租屋(5K)、搬遷(30K)補助" },
            { name: "弱勢求職面試整備", amount: "2,500 元", detail: "協助特定對象面試服裝、修容等整備費用" }
        ];

        const strip = document.getElementById('strip');
        const envelope = document.getElementById('envelope');
        const prizeName = document.getElementById('prizeName');
        const prizeDetail = document.getElementById('prizeDetail');
        const spinBtn = document.getElementById('spinBtn');

        // 初始化拉霸滾條
        function init() {
            let html = '';
            // 重複幾次讓滾動看起來更長
            for(let i=0; i<5; i++) {
                prizes.forEach(p => {
                    html += `<div class="amount-item">${p.amount}</div>`;
                });
            }
            strip.innerHTML = html;
        }

        function spin() {
            // 重置狀態
            envelope.classList.remove('open');
            spinBtn.disabled = true;
            
            const randomIndex = Math.floor(Math.random() * prizes.length);
            // 計算滾動位置 (最後一組的對應 index)
            const itemHeight = 80;
            const totalItems = prizes.length * 5;
            const targetPos = (totalItems - prizes.length + randomIndex) * itemHeight;

            strip.style.transition = 'none';
            strip.style.top = '0px';

            setTimeout(() => {
                strip.style.transition = 'top 2s cubic-bezier(0.45, 0.05, 0.55, 0.95)';
                strip.style.top = `-${targetPos}px`;
            }, 50);

            // 動畫結束後開紅包
            setTimeout(() => {
                envelope.classList.add('open');
                prizeName.innerText = prizes[randomIndex].name;
                prizeDetail.innerText = prizes[randomIndex].detail;
                spinBtn.disabled = false;
                spinBtn.innerText = "再抽一次";
            }, 2500);
        }

        init();
    </script>
</body>
</html>
