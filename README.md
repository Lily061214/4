<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎆 这是ltx单独为你绽放的烟花</title>
<style>
*{margin:0;padding:0;}
body{background:#0c0c1e;display:flex;justify-content:center;align-items:center;height:100vh;overflow:hidden;font-family:'Arial',sans-serif;}
#game{position:relative;width:400px;height:700px;background:linear-gradient(180deg,#0c0c1e,#1a0b2e);border-radius:30px;overflow:hidden;box-shadow:0 0 60px rgba(100,50,200,0.1);cursor:pointer;}
#info{position:absolute;bottom:30px;width:100%;text-align:center;color:rgba(255,255,255,0.2);font-size:14px;z-index:1;pointer-events:none;}
#count{position:absolute;top:20px;right:25px;color:rgba(255,255,255,0.15);font-size:14px;z-index:1;pointer-events:none;}
.particle{position:absolute;border-radius:50%;pointer-events:none;z-index:2;animation:burst 0.9s ease-out forwards;}
@keyframes burst{0%{opacity:1;transform:translate(0,0) scale(1);}100%{opacity:0;transform:translate(var(--tx),var(--ty)) scale(0);}}
.text-bubble{position:absolute;pointer-events:none;z-index:10;font-weight:bold;text-shadow:0 0 30px rgba(255,255,255,0.5),0 0 60px rgba(167,139,250,0.3);animation:textFloat 2s ease-out forwards;font-size:28px;white-space:nowrap;}
@keyframes textFloat{0%{opacity:0;transform:translateY(0) scale(0.5);}20%{opacity:1;transform:translateY(-20px) scale(1.1);}80%{opacity:1;transform:translateY(-60px) scale(1);}100%{opacity:0;transform:translateY(-100px) scale(0.9);}}
</style>
</head>
<body>
<div id="game" onclick="createFirework(event)">
    <div id="count">❤️ 0</div>
    <div id="info">👆 点击绽放烟花 · 每颗烟花都带着我的心意</div>
</div>
<script>
const game=document.getElementById('game');
const countDiv=document.getElementById('count');
const colors=['#ff6b8a','#ffd700','#a78bfa','#ff3b6f','#4fc3f7','#ff8a80','#b388ff','#ffd54f','#ff6b8a'];

// 💕 浪漫情话库（你可以随意修改）
const loveMessages = [
    '我喜欢你 ❤️',
    '你是我的一切 💕',
    '每天都想见你 💖',
    '你是我的全世界 🌍',
    '妈妈 💗',
    '你笑起来真好看 😊',
    '做我的宝贝吧 💘',
    '想牵你的手 🌸',
    '你比烟花还美 ✨',
    '我的心只为你跳动 💓',
    '想和你一起看日落 🌅',
    '你是我的小确幸 🍀',
    '今天也想你 💭',
    '你好可爱 🥰',
    '要一直在一起 🌹',
    '你是我的唯一 💎',
    '想每天和你说晚安 🌙',
    '遇见你是最美的意外 💫'
];

let fireworkCount = 0;

function createFirework(e){
    const rect=game.getBoundingClientRect();
    const cx=e.clientX-rect.left;
    const cy=e.clientY-rect.top;
    
    fireworkCount++;
    countDiv.textContent = '❤️ ' + fireworkCount;
    
    // 随机选一句情话
    const message = loveMessages[Math.floor(Math.random() * loveMessages.length)];
    const colors2 = ['#ff6b8a', '#ffd700', '#a78bfa', '#ff3b6f', '#4fc3f7', '#ff8a80', '#b388ff', '#ffd54f'];
    const textColor = colors2[Math.floor(Math.random() * colors2.length)];
    
    // ---- 绽放文字 ----
    const textEl = document.createElement('div');
    textEl.className = 'text-bubble';
    textEl.textContent = message;
    textEl.style.left = (cx - 80) + 'px';
    textEl.style.top = (cy - 20) + 'px';
    textEl.style.color = textColor;
    textEl.style.fontSize = (24 + Math.random() * 12) + 'px';
    // 随机偏移一点点，更自然
    textEl.style.setProperty('--tx', (Math.random() - 0.5) * 40 + 'px');
    game.appendChild(textEl);
    setTimeout(() => textEl.remove(), 2200);
    
    // ---- 爆炸核心 ----
    const core=document.createElement('div');
    const coreEmojis = ['✨', '💖', '❤️', '🌟', '💕'];
    core.textContent = coreEmojis[Math.floor(Math.random() * coreEmojis.length)];
    core.style.cssText=`position:absolute;left:${cx-18}px;top:${cy-18}px;font-size:36px;pointer-events:none;z-index:3;animation:burst 0.6s ease-out forwards;`;
    game.appendChild(core);
    setTimeout(()=>core.remove(), 700);
    
    // ---- 彩色粒子 ----
    const count = 25 + Math.floor(Math.random() * 20);
    for(let i=0;i<count;i++){
        const p=document.createElement('div');
        p.className='particle';
        const size=5+Math.random()*12;
        const angle=Math.random()*Math.PI*2;
        const dist=40+Math.random()*140;
        const color=colors[Math.floor(Math.random()*colors.length)];
        p.style.cssText=`
            position:absolute;
            left:${cx-size/2}px;
            top:${cy-size/2}px;
            width:${size}px;
            height:${size}px;
            background:${color};
            border-radius:50%;
            pointer-events:none;
            z-index:2;
            --tx:${Math.cos(angle)*dist}px;
            --ty:${Math.sin(angle)*dist}px;
            animation:burst ${0.6+Math.random()*0.5}s ease-out forwards;
            box-shadow:0 0 ${size*2}px ${color};
        `;
        game.appendChild(p);
        setTimeout(()=>p.remove(), 1300);
    }
    
    // ---- 小爱心粒子 ----
    for(let i=0;i<6;i++){
        const heart = document.createElement('div');
        const emojis = ['❤️', '💕', '💖', '💗'];
        heart.textContent = emojis[Math.floor(Math.random() * emojis.length)];
        const angle2 = Math.random() * Math.PI * 2;
        const dist2 = 30 + Math.random() * 70;
        heart.style.cssText = `
            position:absolute;
            left:${cx-12}px;
            top:${cy-12}px;
            font-size:${16+Math.random()*16}px;
            pointer-events:none;
            z-index:4;
            --tx:${Math.cos(angle2)*dist2}px;
            --ty:${Math.sin(angle2)*dist2}px;
            animation:burst 0.8s ease-out forwards;
        `;
        game.appendChild(heart);
        setTimeout(()=>heart.remove(), 1000);
    }
    
    // 轻微震动
    if(navigator.vibrate) navigator.vibrate(10);
}
</script>
</body>
</html>
