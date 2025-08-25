<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Foreign Language Club • Digital Escape Room</title>
  <style>
    :root{
      --bg:#0b1220; --card:#121a2b; --muted:#9fb0d3; --accent:#5eead4; --good:#22c55e; --warn:#f59e0b; --bad:#ef4444; --ink:#e6edf7;
    }
    *{box-sizing:border-box}
    body{margin:0; font-family:ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Inter, "Noto Sans", Arial; background:linear-gradient(160deg,#0b1220,#0f1b33 60%, #0b1220); color:var(--ink)}
    .wrap{max-width:1000px; margin:32px auto; padding:0 16px}
    .hero{background:linear-gradient(135deg,#172243,#0f1b33); border:1px solid #22325d; padding:28px; border-radius:18px; box-shadow:0 20px 60px rgba(0,0,0,.25)}
    h1{margin:0 0 6px; font-size:clamp(22px,3vw,34px)}
    p.lead{margin:6px 0 0; color:var(--muted)}
    .grid{display:grid; gap:18px}
    @media(min-width:860px){.grid{grid-template-columns:1fr 1fr}}
    .card{background:var(--card); border:1px solid #22325d; padding:18px; border-radius:16px; box-shadow:0 10px 30px rgba(0,0,0,.2)}
    h2{margin:0 0 12px; font-size:20px}
    details{background:#0f1730; border:1px dashed #2a3b72; padding:12px 14px; border-radius:12px; color:#b9c7e9}
    code.k{background:#0c1428; padding:2px 6px; border-radius:8px; border:1px solid #1b2a52}
    input[type=text], input[type=number]{width:100%; background:#0e1630; border:1px solid #2a3b72; color:#dbe7ff; padding:10px 12px; border-radius:10px; outline:none}
    input:focus{border-color:var(--accent); box-shadow:0 0 0 3px rgba(94,234,212,.15)}
    .row{display:grid; gap:10px; grid-template-columns: 1fr auto}
    .btn{cursor:pointer; background:linear-gradient(135deg,#1f9c8f,#2dd4bf); color:#07241f; border:none; padding:10px 14px; border-radius:12px; font-weight:700}
    .btn.ghost{background:transparent; border:1px solid #2a3b72; color:#cfe7ff}
    .badge{display:inline-block; padding:4px 10px; border-radius:999px; font-size:12px; border:1px solid #2a3b72; color:#c6d4f6}
    .ok{color:var(--good)} .no{color:var(--bad)} .hint{color:var(--warn)}
    .lock{font-size:28px; letter-spacing:.15em; font-weight:800; color:#cde8ff}
    .footer{margin:22px 0 0; color:#91a6d8; font-size:14px}
  </style>
</head>
<body>
  <div class="wrap">
    <section class="hero">
      <h1>🌍 Foreign Language Club — Digital Escape Room</h1>
      <p class="lead">Crack the locks by completing three language rooms: <strong>Tagalog 🇵🇭</strong>, <strong>Japanese 🇯🇵</strong>, and <strong>Spanish 🇪🇸</strong>. Each room reveals <em>one secret digit</em>. Combine all 3 digits to open the final door.</p>
      <p class="lead"><span class="badge">Tip</span> Answers ignore capitalization and accents. You can use romaji for Japanese (e.g., <em>arigatou</em>).</p>
    </section>

    <div class="grid" id="rooms">
      <!-- TAGALOG ROOM -->
      <div class="card" id="room-tagalog">
        <h2>🔐 Room 1 — Tagalog 🇵🇭</h2>
        <ol>
          <li>
            <p><strong>Q1.</strong> What does <em>“Kumusta?”</em> mean in English?</p>
            <div class="row">
              <input id="tg-q1" type="text" placeholder="your answer" />
              <button class="btn ghost" onclick="check('tg')">Check</button>
            </div>
          </li>
          <li>
            <p><strong>Q2.</strong> Solve the number puzzle: <em>dalawa</em> + <em>tatlo</em> = ?</p>
            <div class="row">
              <input id="tg-q2" type="number" placeholder="number" />
              <button class="btn ghost" onclick="check('tg')">Check</button>
            </div>
          </li>
          <li>
            <p><strong>Q3.</strong> What color is <em>“berde”</em>?</p>
            <div class="row">
              <input id="tg-q3" type="text" placeholder="color" />
              <button class="btn ghost" onclick="check('tg')">Check</button>
            </div>
          </li>
        </ol>
        <details style="margin-top:8px"><summary>Need a hint?</summary>
          <ul>
            <li><em>Kumusta</em> is what you say when you first meet someone.</li>
            <li><em>dalawa</em>=2, <em>tatlo</em>=3.</li>
            <li><em>berde</em> is a common color of plants.</li>
          </ul>
        </details>
        <p id="tg-status" class="hint"></p>
        <p id="tg-key" class="lock" style="display:none"></p>
      </div>

      <!-- JAPANESE ROOM -->
      <div class="card" id="room-jp">
        <h2>🔐 Room 2 — Japanese 🇯🇵</h2>
        <ol>
          <li>
            <p><strong>Q1.</strong> What does <em>“arigatou”</em> mean?</p>
            <div class="row">
              <input id="jp-q1" type="text" placeholder="your answer" />
              <button class="btn ghost" onclick="check('jp')">Check</button>
            </div>
          </li>
          <li>
            <p><strong>Q2.</strong> What number is this kanji: <span style="font-size:22px">三</span> ?</p>
            <div class="row">
              <input id="jp-q2" type="number" placeholder="number" />
              <button class="btn ghost" onclick="check('jp')">Check</button>
            </div>
          </li>
          <li>
            <p><strong>Q3.</strong> Type the first hiragana vowel for “a” (you may answer <em>あ</em> or <em>a</em>).</p>
            <div class="row">
              <input id="jp-q3" type="text" placeholder="あ or a" />
              <button class="btn ghost" onclick="check('jp')">Check</button>
            </div>
          </li>
        </ol>
        <details style="margin-top:8px"><summary>Need a hint?</summary>
          <ul>
            <li>People say this after receiving help.</li>
            <li>Kanji shown is a count of lines (1,2,3...).</li>
            <li>Hiragana vowels are あ・い・う・え・お.</li>
          </ul>
        </details>
        <p id="jp-status" class="hint"></p>
        <p id="jp-key" class="lock" style="display:none"></p>
      </div>

      <!-- SPANISH ROOM -->
      <div class="card" id="room-es">
        <h2>🔐 Room 3 — Spanish 🇪🇸</h2>
        <ol>
          <li>
            <p><strong>Q1.</strong> What does <em>“Buenos días”</em> mean?</p>
            <div class="row">
              <input id="es-q1" type="text" placeholder="your answer" />
              <button class="btn ghost" onclick="check('es')">Check</button>
            </div>
          </li>
          <li>
            <p><strong>Q2.</strong> Solve: <em>siete</em> − <em>dos</em> = ?</p>
            <div class="row">
              <input id="es-q2" type="number" placeholder="number" />
              <button class="btn ghost" onclick="check('es')">Check</button>
            </div>
          </li>
          <li>
            <p><strong>Q3.</strong> What color is <em>“rojo”</em>?</p>
            <div class="row">
              <input id="es-q3" type="text" placeholder="color" />
              <button class="btn ghost" onclick="check('es')">Check</button>
            </div>
          </li>
        </ol>
        <details style="margin-top:8px"><summary>Need a hint?</summary>
          <ul>
            <li>It’s a polite morning greeting.</li>
            <li><em>siete</em>=7, <em>dos</em>=2.</li>
            <li>It’s the color of many flags and apples.</li>
          </ul>
        </details>
        <p id="es-status" class="hint"></p>
        <p id="es-key" class="lock" style="display:none"></p>
      </div>
    </div>

    <!-- FINAL DOOR -->
    <div class="card" style="margin-top:18px">
      <h2>🚪 Final Door</h2>
      <p>When you’ve solved all rooms, you’ll see a <strong>digit</strong> for each one. Combine them in order (Tagalog → Japanese → Spanish) to form a 3-digit code.</p>
      <div class="row">
        <input id="final-code" type="text" placeholder="enter 3-digit code" maxlength="3" />
        <button class="btn" onclick="openDoor()">Unlock</button>
      </div>
      <p id="final-status" class="hint" style="margin-top:10px"></p>
      <div id="victory" style="display:none; margin-top:14px">
        <p class="ok" style="font-size:18px; font-weight:800">🎉 You escaped! Great job, world traveler!</p>
        <p class="footer">Teacher tip: refresh the page to reset, or click <button class="btn ghost" onclick="location.reload()">Reset</button>.</p>
      </div>
    </div>

    <p class="footer">Made for Foreign Language Club — works offline in any modern browser. Save as a single HTML file and share with students.</p>
  </div>

  <script>
    // Utility: normalize input (lowercase, strip spaces, remove accents)
    const strip = s => (s||"")
      .toString()
      .toLowerCase()
      .normalize('NFD')
      .replace(/[\u0300-\u036f]/g, '')
      .replace(/\s+/g,' ') // collapse spaces
      .trim();

    // Answer keys and room keyword (used to compute digit)
    const rooms = {
      tg: {
        checks: [
          v => ['hello','hi','how are you','how are you?'].includes(strip(v)),
          v => String(strip(v)) === '5',
          v => ['green'].includes(strip(v))
        ],
        keyword:'MABUHAY'
      },
      jp: {
        checks: [
          v => ['thank you','thanks','thankyou'].includes(strip(v)),
          v => String(strip(v)) === '3',
          v => ['a','あ'].includes(strip(v))
        ],
        keyword:'SAYONARA'
      },
      es: {
        checks: [
          v => ['good morning','morning','goodmorning','buenos dias'].includes(strip(v)),
          v => String(strip(v)) === '5',
          v => ['red'].includes(strip(v))
        ],
        keyword:'GRACIAS'
      }
    };

    // Convert keyword to a digit 1-9 using A1Z26 sum mod 9 (0 => 9)
    function keywordDigit(word){
      let sum = 0;
      for(const ch of strip(word)){
        const code = ch.charCodeAt(0);
        if(code>=97 && code<=122){ sum += (code-96); }
      }
      const d = sum % 9; return d===0?9:d;
    }

    // Cache DOM elements
    const el = id => document.getElementById(id);

    function check(room){
      const cfg = rooms[room];
      const answers = {
        tg: [el('tg-q1').value, el('tg-q2').value, el('tg-q3').value],
        jp: [el('jp-q1').value, el('jp-q2').value, el('jp-q3').value],
        es: [el('es-q1').value, el('es-q2').value, el('es-q3').value]
      }[room];

      // Evaluate
      const results = cfg.checks.map((fn,i)=> fn(answers[i]));
      const allGood = results.every(Boolean);

      // Update status text
      const statusId = room+"-status";
      const keyId = room+"-key";
      const wrongCount = results.filter(x=>!x).length;
      if(allGood){
        const digit = keywordDigit(cfg.keyword);
        el(statusId).innerHTML = `<span class="ok">All correct!</span> Your room keyword is <code class="k">${cfg.keyword}</code>. Room digit: <strong>${digit}</strong>`;
        el(keyId).style.display='block';
        el(keyId).textContent = `ROOM DIGIT ➜ ${digit}`;
        updateFinalExpected();
      }else{
        el(statusId).innerHTML = `<span class="no">${wrongCount}</span> answer(s) still need fixing. Keep going!`;
        el(keyId).style.display='none';
        el(keyId).textContent='';
        updateFinalExpected();
      }
    }

    // Track expected final code from revealed room digits
    const expected = {tg:null, jp:null, es:null};
    function updateFinalExpected(){
      expected.tg = el('tg-key').style.display==='block' ? el('tg-key').textContent.match(/(\d+)/)?.[1] : null;
      expected.jp = el('jp-key').style.display==='block' ? el('jp-key').textContent.match(/(\d+)/)?.[1] : null;
      expected.es = el('es-key').style.display==='block' ? el('es-key').textContent.match(/(\d+)/)?.[1] : null;
    }

    function openDoor(){
      updateFinalExpected();
      const code = strip(el('final-code').value);
      if(!(expected.tg && expected.jp && expected.es)){
        el('final-status').innerHTML = 'Unlock all three rooms to learn the code digits (Tagalog → Japanese → Spanish).';
        return;
      }
      const real = `${expected.tg}${expected.jp}${expected.es}`;
      if(code === real){
        el('final-status').innerHTML = `<span class="ok">Code correct (${real}).</span>`;
        el('victory').style.display='block';
      }else{
        el('final-status').innerHTML = `<span class="no">That code isn\'t right. Try again.</span>`;
      }
    }
  </script>
</body>
</html>
