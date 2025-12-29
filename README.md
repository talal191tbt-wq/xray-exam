[dd.html](https://github.com/user-attachments/files/24370002/dd.html)
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SHARJAH X-RAY V24 (FINAL EXAM)</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Roboto:wght@700&display=swap');

        body {
            background-color: #0d0d0d;
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Share Tech Mono', monospace;
            overflow: hidden;
            user-select: none;
        }

        #console-wrapper {
            width: 100vw; height: 100vh;
            display: flex; flex-direction: column;
            background: #1a1a1a;
        }

        /* شريط التوقيت */
        #timer-bar-container { width: 100%; height: 10px; background: #333; }
        #timer-bar { width: 100%; height: 100%; background: lime; transition: width 0.1s linear; }

        /* منطقة العرض */
        #display-area {
            flex: 1; position: relative; background: #000;
            border-bottom: 5px solid #333; overflow: hidden;
        }
        canvas { display: block; width: 100%; height: 100%; cursor: crosshair; }

        .osd-overlay {
            position: absolute; top: 10px; left: 10px;
            color: #0f0; font-size: 16px; pointer-events: none;
            text-shadow: 1px 1px 0 #000; background: rgba(0,0,0,0.5); padding: 5px;
        }
        .osd-user {
            position: absolute; top: 10px; right: 10px;
            color: #fff; font-size: 16px; text-align: right;
            background: rgba(0,0,0,0.5); padding: 5px;
        }

        #msg-overlay {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            font-size: 5vw; font-weight: bold; padding: 20px 40px;
            border: 4px solid white; background: rgba(0,0,0,0.85);
            border-radius: 10px; display: none; z-index: 100;
        }

        /* لوحة المفاتيح */
        #keyboard-panel {
            height: 260px; background-color: #c4c4c4;
            border-top: 2px solid #fff; display: flex;
            padding: 10px; box-sizing: border-box; gap: 10px;
            box-shadow: inset 0 0 20px rgba(0,0,0,0.5);
        }
        .key-section {
            background: #dcdcdc; border: 1px solid #999; border-radius: 6px;
            padding: 5px; display: flex; flex-direction: column; 
            align-items: center; justify-content: center;
            box-shadow: 1px 1px 5px rgba(0,0,0,0.1);
        }
        .section-label {
            font-family: 'Roboto', sans-serif; font-size: 9px; color: #555; 
            margin-bottom: 5px; text-transform: uppercase; letter-spacing: 1px;
            width: 100%; text-align: center; border-bottom: 1px solid #ccc;
        }
        .hw-btn {
            width: 50px; height: 40px;
            background: linear-gradient(to bottom, #f0f0f0, #b0b0b0);
            border: 1px solid #666; border-radius: 4px;
            box-shadow: 0 3px 0 #444; cursor: pointer;
            font-family: 'Roboto', sans-serif; font-weight: bold; font-size: 10px; color: #222;
            display: flex; align-items: center; justify-content: center; margin: 2px;
        }
        .hw-btn:active { transform: translateY(3px); box-shadow: none; background: #a0a0a0; }
        .hw-btn.blue { background: linear-gradient(to bottom, #88ccff, #4488cc); color: #002244; }
        .hw-btn.yellow { background: linear-gradient(to bottom, #ffee88, #ccaa44); }
        .hw-btn.pass { background: linear-gradient(to bottom, #44cc44, #008800); color: white; width: 90px; height: 60px; font-size: 14px; }
        .hw-btn.reject { background: linear-gradient(to bottom, #ff8844, #cc4400); color: white; width: 90px; height: 60px; font-size: 14px; }
        
        #exam-lcd {
            width: 80px; height: 25px; background: #222; border: 2px solid #555;
            color: yellow; font-size: 12px; display: flex; align-items: center; justify-content: center;
            margin-bottom: 5px;
        }
        .nav-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 2px; }

        /* Login */
        #login-screen {
            position: fixed; top:0; left:0; width:100%; height:100%;
            background: rgba(0,0,0,0.95); z-index: 999;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
        }
        .login-box {
            background: #ddd; padding: 40px; border-radius: 10px; text-align: center;
            border: 5px solid #fff; width: 400px;
        }
        input, select { width: 100%; padding: 10px; margin-bottom: 10px; background: #333; color: white; border: 1px solid #555; font-family: monospace; }

        /* --- لوحة الأدمن (النسخة البسيطة V19 style) --- */
        #admin-panel-overlay {
            position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
            background: #ccc; padding: 20px; border: 4px solid #f00;
            display: none; flex-direction: column; gap: 10px; width: 500px; max-height: 85vh;
            z-index: 2000; box-shadow: 0 0 50px #000; overflow-y: auto; border-radius: 8px;
        }
        
        /* أزرار التبويب */
        .admin-tabs { display: flex; gap: 5px; border-bottom: 2px solid #555; padding-bottom: 10px; }
        .tab-btn { flex: 1; padding: 10px; cursor: pointer; background: #999; border: 1px solid #555; font-weight: bold; }
        .tab-btn.active { background: #333; color: white; }

        /* محتوى التبويبات */
        .tab-content { display: none; padding-top: 10px; }
        .tab-content.active { display: block; }

        /* جدول النتائج */
        table { width: 100%; border-collapse: collapse; background: #fff; font-size: 12px; }
        th, td { border: 1px solid #999; padding: 5px; text-align: center; color: #000; }
        th { background: #444; color: #fff; }

    </style>
</head>
<body>

<div id="login-screen">
    <div class="login-box">
        <h2 style="margin:0; color:#333;">X-RAY EXAM V24</h2>
        <p style="color:#555;">نظام الامتحانات (30 ثانية)</p>
        
        <label style="display:block; text-align:left; font-size:12px;">Employee ID (الرقم الوظيفي):</label>
        <input type="text" id="user-id-input" placeholder="e.g. 1024">
        
        <label style="display:block; text-align:left; font-size:12px;">Level (المستوى):</label>
        <select id="user-difficulty">
            <option value="easy">Easy (سهل)</option>
            <option value="medium">Medium (متوسط)</option>
            <option value="hard">Hard (صعب)</option>
        </select>
        
        <button onclick="startUserSession()" style="width:100%; padding:15px; margin-bottom:15px; background:#004400; color:white; font-weight:bold; cursor:pointer;">START EXAM (ابدأ الامتحان)</button>
        <hr>
        <button onclick="openAdmin()" style="width:100%; padding:10px; background:#444; color:white; cursor:pointer;">دخول الأدمن</button>
    </div>
</div>

<div id="console-wrapper">
    <div id="timer-bar-container"><div id="timer-bar"></div></div>
    
    <div id="display-area">
        <div class="osd-overlay">LEVEL: <span id="osd-mode">---</span> | ZOOM: <span id="osd-zoom">100%</span></div>
        <div class="osd-user">ID: <span id="osd-id">---</span> | SCORE: <span id="osd-score">0</span></div>
        <div id="msg-overlay"></div>
        <canvas id="mainCanvas"></canvas>
    </div>

    <div id="keyboard-panel">
        <div class="key-section" style="border-color: goldenrod;">
            <div class="section-label" style="color:goldenrod;">STATUS</div>
            <div id="exam-lcd">BAG: -/-</div>
            <div style="font-size:10px; color:#555; text-align:center;">TIME: 30s</div>
        </div>

        <div class="key-section">
            <div class="section-label">ZOOM / NAV</div>
            <div class="nav-grid">
                <button class="hw-btn yellow" onclick="changeZoom(1)">Z+</button>
                <button class="hw-btn" onclick="pan(0, -50)">▲</button>
                <button class="hw-btn yellow" onclick="changeZoom(-1)">Z-</button>
                <button class="hw-btn" onclick="pan(-50, 0)">◀</button>
                <button class="hw-btn" onclick="resetView()">RST</button>
                <button class="hw-btn" onclick="pan(50, 0)">▶</button>
                <div style="width:50px;"></div>
                <button class="hw-btn" onclick="pan(0, 50)">▼</button>
                <div style="width:50px;"></div>
            </div>
        </div>

        <div class="key-section">
            <div class="section-label">IMAGE</div>
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap:2px;">
                <button class="hw-btn blue" onclick="setFilter('bw')">BW</button>
                <button class="hw-btn blue" onclick="setFilter('neg')">NEG</button>
                <button class="hw-btn blue" onclick="setFilter('high')">SEN</button>
                <button class="hw-btn blue" onclick="setFilter('os')">OS</button>
            </div>
        </div>

        <div class="key-section" style="flex-grow:1; flex-direction:row; gap:15px;">
            <button class="hw-btn pass" onclick="decide(false)">PASS<br>(سماح)</button>
            <button class="hw-btn reject" onclick="decide(true)">REJECT<br>(حظر)</button>
        </div>
        
        </div>
</div>

<div id="admin-panel-overlay">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
        <h3 style="margin:0; color:#b00;">لوحة التحكم (Admin)</h3>
        <button onclick="closeAdmin()" style="background:red; color:white; border:none; padding:5px 10px; cursor:pointer;">X</button>
    </div>

    <div class="admin-tabs">
        <button class="tab-btn active" onclick="showTab('upload')">إضافة صور</button>
        <button class="tab-btn" onclick="showTab('scores')">سجل الدرجات</button>
        <button class="tab-btn" onclick="showTab('library')">إدارة المكتبة</button>
    </div>

    <div id="tab-upload" class="tab-content active">
        <label>1. اختر الصورة:</label>
        <input type="file" id="up-file" accept="image/*">
        
        <label>2. هل هي تهديد؟</label>
        <select id="up-threat">
            <option value="yes">⛔ نعم (تهديد)</option>
            <option value="no">✅ لا (آمن)</option>
        </select>
        
        <label>3. المستوى:</label>
        <select id="up-diff">
            <option value="easy">سهل (Easy)</option>
            <option value="medium">متوسط (Medium)</option>
            <option value="hard">صعب (Hard)</option>
        </select>
        
        <button onclick="handleUpload()" style="width:100%; padding:10px; background:green; color:white; border:none; font-weight:bold; cursor:pointer;">حفظ في المكتبة</button>
        <div id="upload-msg" style="color:#b00; margin-top:5px; text-align:center;"></div>
    </div>

    <div id="tab-scores" class="tab-content">
        <button onclick="clearScores()" style="background:#500; color:white; border:none; padding:5px; float:right; margin-bottom:5px; cursor:pointer;">مسح السجل</button>
        <table id="scores-table">
            <thead><tr><th>الوقت</th><th>ID</th><th>المستوى</th><th>الدرجة</th></tr></thead>
            <tbody></tbody>
        </table>
    </div>

    <div id="tab-library" class="tab-content">
        <div style="text-align:center; margin-bottom:10px;">
            <p>عدد الصور في مكتبة السهل: <b id="cnt-easy">0</b></p>
            <p>عدد الصور في مكتبة المتوسط: <b id="cnt-medium">0</b></p>
            <p>عدد الصور في مكتبة الصعب: <b id="cnt-hard">0</b></p>
        </div>
        <button onclick="clearAllDB()" style="width:100%; padding:10px; background:red; color:white; border:none; font-weight:bold; cursor:pointer;">مسح جميع الصور (Reset)</button>
    </div>
</div>

<script>
    // --- Config ---
    const DB_KEY = 'shj_v24_db';
    const SCORES_KEY = 'shj_v24_scores';
    const EXAM_LENGTH = 10; 
    const TIME_PER_BAG = 30;

    // --- State ---
    let database = [];
    let examPool = [];
    let currentBagIndex = 0;
    let currentBag = null;
    let currentUser = { id: '', score: 0, level: '' };
    
    let zoomLevel = 1.0, panX = 0, panY = 0, filter = 'none';
    let timeLeft = TIME_PER_BAG, timerInt = null;

    const canvas = document.getElementById('mainCanvas');
    const ctx = canvas.getContext('2d');

    // --- Init ---
    function resize() {
        const p = canvas.parentElement;
        canvas.width = p.clientWidth; canvas.height = p.clientHeight;
        if(currentBag) drawFrame(); else drawEmpty();
    }
    window.addEventListener('resize', resize);
    loadDB();

    // --- Admin Logic ---
    function openAdmin() {
        if(prompt("Admin Password:") !== 'admin') return;
        document.getElementById('login-screen').style.display = 'none';
        document.getElementById('admin-panel-overlay').style.display = 'flex';
        updateAdminUI();
    }
    function closeAdmin() { location.reload(); }
    
    function showTab(t) {
        document.querySelectorAll('.tab-content').forEach(d => d.classList.remove('active'));
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        document.getElementById('tab-'+t).classList.add('active');
        // Hacky way to highlight button, assuming order matches
        updateAdminUI();
    }

    function updateAdminUI() {
        // Update counts
        document.getElementById('cnt-easy').innerText = database.filter(i=>i.diff==='easy').length;
        document.getElementById('cnt-medium').innerText = database.filter(i=>i.diff==='medium').length;
        document.getElementById('cnt-hard').innerText = database.filter(i=>i.diff==='hard').length;
        
        // Update Scores
        const scores = JSON.parse(localStorage.getItem(SCORES_KEY)||'[]').reverse();
        const tbody = document.querySelector('#scores-table tbody');
        tbody.innerHTML = "";
        scores.forEach(s => {
            const tr = document.createElement('tr');
            tr.innerHTML = `<td>${s.date}</td><td>${s.id}</td><td>${s.level}</td><td style="color:${s.score>=0?'green':'red'}">${s.score}</td>`;
            tbody.appendChild(tr);
        });
    }

    // --- Upload Logic (Compressed) ---
    function handleUpload() {
        const file = document.getElementById('up-file').files[0];
        if(!file) return;
        const threatVal = document.getElementById('up-threat').value === 'yes';
        const diffVal = document.getElementById('up-diff').value;
        const msg = document.getElementById('upload-msg');
        msg.innerText = "جاري الحفظ...";
        
        const reader = new FileReader();
        reader.onload = e => {
            const img = new Image();
            img.onload = () => {
                const c = document.createElement('canvas');
                const max = 500; 
                let w=img.width, h=img.height;
                if(w>h){if(w>max){h*=max/w;w=max}}else{if(h>max){w*=max/h;h=max}}
                c.width=w; c.height=h;
                c.getContext('2d').drawImage(img,0,0,w,h);
                
                const compressed = c.toDataURL('image/jpeg', 0.6);
                const item = { src:compressed, threat:threatVal, diff:diffVal };
                
                const arr = JSON.parse(localStorage.getItem(DB_KEY)||'[]');
                arr.push(item);
                try {
                    localStorage.setItem(DB_KEY, JSON.stringify(arr));
                    msg.innerText = "تم الحفظ بنجاح!";
                    loadDB(); updateAdminUI();
                    document.getElementById('up-file').value="";
                } catch(e) {
                    msg.innerText = "الذاكرة ممتلئة!";
                }
            };
            img.src = e.target.result;
        };
        reader.readAsDataURL(file);
    }

    function clearAllDB() { if(confirm("مسح الكل؟")) { localStorage.removeItem(DB_KEY); location.reload(); } }
    function clearScores() { if(confirm("مسح السجل؟")) { localStorage.removeItem(SCORES_KEY); updateAdminUI(); } }
    function loadDB() { try { const d=localStorage.getItem(DB_KEY); if(d) database=JSON.parse(d).map(i=>{const m=new Image();m.src=i.src;return{img:m, threat:i.threat, diff:i.diff}}); } catch(e){ database=[]; } }

    // --- Exam Logic ---
    function startUserSession() {
        const id = document.getElementById('user-id-input').value;
        if(!id) { alert("أدخل الرقم الوظيفي"); return; }
        const diff = document.getElementById('user-difficulty').value;
        const pool = database.filter(i => i.diff === diff);
        
        if(pool.length === 0) { alert("المكتبة فارغة لهذا المستوى"); return; }

        currentUser = { id: id, score: 0, level: diff };
        
        // Prepare Exam Pool
        examPool = [];
        for(let i=0; i<EXAM_LENGTH; i++) {
            examPool.push(pool[Math.floor(Math.random()*pool.length)]);
        }
        currentBagIndex = 0;

        document.getElementById('login-screen').style.display = 'none';
        document.getElementById('osd-id').innerText = id;
        document.getElementById('osd-mode').innerText = diff.toUpperCase();
        
        setTimeout(() => { resize(); loadBag(0); }, 200);
    }

    function loadBag(idx) {
        if(idx >= EXAM_LENGTH) { finishExam(); return; }
        
        resetView();
        const item = examPool[idx];
        currentBag = { img: item.img, threat: item.threat, rot: 0 };
        document.getElementById('exam-lcd').innerText = `BAG: ${idx+1}/${EXAM_LENGTH}`;
        
        drawFrame();
        startTimer();
    }

    function startTimer() {
        clearInterval(timerInt);
        timeLeft = TIME_PER_BAG;
        updateTimerBar();
        timerInt = setInterval(() => {
            timeLeft -= 0.1;
            updateTimerBar();
            if(timeLeft <= 0) decide('timeout');
        }, 100);
    }

    function updateTimerBar() {
        const pct = (timeLeft/TIME_PER_BAG)*100;
        const bar = document.getElementById('timer-bar');
        bar.style.width = pct + "%";
        bar.style.background = pct>50?"lime":pct>20?"orange":"red";
    }

    function decide(choice) {
        clearInterval(timerInt);
        const ov = document.getElementById('msg-overlay');
        ov.style.display = 'block';
        
        let msg = "", col = "";
        
        if(choice === 'timeout') {
            msg = "⌛ انتهى الوقت"; col = "orange";
            // No penalty or small penalty? Let's say 0
        } else {
            const ok = (choice === currentBag.threat);
            if(ok) {
                msg = "✅ إجابة صحيحة"; col = "lime";
                currentUser.score += 10;
            } else {
                msg = "❌ إجابة خاطئة"; col = "red";
                // currentUser.score -= 5; // Optional penalty
            }
        }
        
        ov.innerText = msg; ov.style.color = col; ov.style.borderColor = col;
        document.getElementById('osd-score').innerText = currentUser.score;

        setTimeout(() => {
            ov.style.display = 'none';
            currentBagIndex++;
            loadBag(currentBagIndex);
        }, 1000);
    }

    function finishExam() {
        const scores = JSON.parse(localStorage.getItem(SCORES_KEY)||'[]');
        const now = new Date();
        scores.push({
            date: now.toLocaleDateString()+' '+now.toLocaleTimeString(),
            id: currentUser.id, level: currentUser.level, score: currentUser.score
        });
        localStorage.setItem(SCORES_KEY, JSON.stringify(scores));
        
        alert(`انتهى الامتحان!\nالدرجة: ${currentUser.score} / ${EXAM_LENGTH*10}`);
        location.reload();
    }

    // --- Graphics ---
    function drawFrame() {
        if(!currentBag) return;
        const w=canvas.width, h=canvas.height;
        let css='none';
        if(filter==='bw') css='grayscale(100%) contrast(1.5)';
        if(filter==='neg') css='invert(100%)';
        if(filter==='high') css='contrast(200%) brightness(0.8) sepia(30%)';
        if(filter==='os') css='saturate(200%) brightness(1.1)';
        ctx.filter = css;

        ctx.fillStyle="#e0e0e0"; ctx.fillRect(0,0,w,h);
        ctx.save();
        ctx.translate(w/2, h/2); ctx.translate(panX, panY);
        const fit = (Math.min(w,h)*0.85) / Math.max(currentBag.img.width, currentBag.img.height);
        const s = fit * zoomLevel;
        ctx.scale(s,s);
        ctx.drawImage(currentBag.img, -currentBag.img.width/2, -currentBag.img.height/2);
        ctx.restore();
        document.getElementById('osd-zoom').innerText = Math.round(zoomLevel*100)+"%";
    }
    
    function drawEmpty() {
        ctx.clearRect(0,0,canvas.width,canvas.height);
        ctx.fillStyle="#333"; ctx.fillRect(0,0,canvas.width,canvas.height);
    }

    // --- Controls ---
    function changeZoom(d) { zoomLevel += d*0.2; if(zoomLevel<0.5)zoomLevel=0.5; if(zoomLevel>4)zoomLevel=4; drawFrame(); }
    function pan(x,y) { panX+=x; panY+=y; drawFrame(); }
    function resetView() { zoomLevel=1; panX=0; panY=0; filter='none'; drawFrame(); }
    function setFilter(f) { filter=f; drawFrame(); }

</script>
</body>
</html>
