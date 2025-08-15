<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>爆弾解除ゲーム</title>
<style>
  body { font-family: Arial, sans-serif; background:#111; color:#eee; text-align:center; margin:0; padding:20px; }
  h1 { color:#f55; margin:10px 0 20px; }
  .module { border:2px solid #555; padding:16px; margin:12px auto; width:90%; max-width:520px; background:#1b1b1b; border-radius:8px; }
  .module h2 { margin:0 0 8px; font-size:18px; }
  .hint { font-size:14px; opacity:0.85; margin-bottom:8px; }
  input[type="text"] { width:120px; padding:8px; text-align:center; font-size:18px; border-radius:6px; border:1px solid #444; background:#000; color:#eee; }
  label { user-select:none; }
  button { padding:8px 14px; font-size:16px; border-radius:6px; border:1px solid #666; background:#333; color:#eee; cursor:pointer; }
  button:disabled { opacity:0.5; cursor:not-allowed; }
  .log { height:140px; overflow-y:auto; border:1px solid #555; padding:8px; margin-top:10px; background:#222; text-align:left; border-radius:6px; }
  .success { color:#6ef56e; font-weight:bold; }
  .fail { color:#ff6e6e; font-weight:bold; }
  #timer { font-size:18px; margin:10px 0; }
</style>
</head>
<body>

<h1>爆弾解除ゲーム🔥</h1>

<div class="module" id="digitModule">
  <h2>数字ロック（ヒット＆ブロー・3桁）</h2>
  <div class="hint">※重複なし。例: 123</div>
  <input type="text" id="digitInput" maxlength="3" placeholder="123">
  <button onclick="checkDigit()">確認</button>
  <div class="log" id="digitLog"></div>
</div>

<div class="module" id="cipherModule">
  <h2>暗号パネル（A/B/C・3文字）</h2>
  <div class="hint" id="cipherHint">数字→文字対応：1,4,7,0→A／2,5,8→B／3,6,9→C</div>
  <input type="text" id="cipherInput" maxlength="3" placeholder="例: ABA">
  <button onclick="checkCipher()">確認</button>
  <div class="log" id="cipherLog"></div>
</div>

<div class="module" id="switchModule">
  <h2>スイッチ回路（4つ）</h2>
  <div class="hint">ヒント：①と②は同時にON不可／③をONにするなら①もON</div>
  <label><input type="checkbox" id="sw1"> スイッチ1</label><br>
  <label><input type="checkbox" id="sw2"> スイッチ2</label><br>
  <label><input type="checkbox" id="sw3"> スイッチ3</label><br>
  <label><input type="checkbox" id="sw4"> スイッチ4</label><br>
  <button onclick="checkSwitch()">確認</button>
  <div class="log" id="switchLog"></div>
</div>

<p id="timer">残り時間: 180 秒</p>
<p id="result"></p>
<button id="resetBtn" style="display:none;" onclick="resetGame()">やり直す</button>

<script>
/* ====== 状態 ====== */
let digitAnswer = "";     // 例: "427"
let cipherAnswer = "";    // 例: "ABA"（427→A B A）
let switchAnswer = [];    // 例: [true,false,true,false]
let digitCleared = false, cipherCleared = false, switchCleared = false;
let timer = 180, interval;

/* ====== 生成系 ====== */
// 3桁・重複なし
function generateDigitAnswer() {
  const pool = ['0','1','2','3','4','5','6','7','8','9'];
  const arr = [];
  while (arr.length < 3) {
    const i = Math.floor(Math.random() * pool.length);
    const pick = pool.splice(i, 1)[0];
    // 先頭が0でもOKにする（嫌なら if(arr.length===0 && pick==='0') continue;）
    arr.push(pick);
  }
  return arr.join('');
}

// 数字→A/B/C（1,4,7,0→A／2,5,8→B／3,6,9→C）
function digitsToCipher(digits) {
  const map = { '1':'A','2':'B','3':'C','4':'A','5':'B','6':'C','7':'A','8':'B','9':'C','0':'A' };
  return digits.split('').map(d => map[d]).join('');
}

// 4スイッチの正解生成（①②同時ON不可 / ③ONなら①もON）
function generateSwitchAnswer() {
  const rand = () => Math.random() < 0.5;
  let s1 = rand();
  let s2 = rand() && !s1;      // ①と②は同時にしない
  let s3 = rand();
  if (s3) { s1 = true; s2 = false; } // ③ONなら①もON、②はOFFに矯正
  let s4 = rand();
  return [s1, s2, s3, s4];
}

/* ====== タイマー ====== */
function startTimer() {
  clearInterval(interval);
  document.getElementById("timer").innerText = "残り時間: " + timer + " 秒";
  interval = setInterval(() => {
    timer--;
    document.getElementById("timer").innerText = "残り時間: " + timer + " 秒";
    if (timer <= 0) {
      clearInterval(interval);
      document.getElementById("result").innerHTML = '<span class="fail">爆発した！💥</span>';
      disableAll();
      document.getElementById("resetBtn").style.display = "inline-block";
    }
  }, 1000);
}

/* ====== 共通 ====== */
function disableAll() {
  // リセットボタン以外を無効化
  document.querySelectorAll('input, button:not(#resetBtn)').forEach(el => el.disabled = true);
}

function enableAll() {
  document.querySelectorAll('input, button').forEach(el => el.disabled = false);
}

/* ====== 判定：数字ロック（厳密ヒット＆ブロー） ====== */
function checkDigit() {
  const input = document.getElementById("digitInput").value;
  const log = document.getElementById("digitLog");
  if (input.length !== 3 || !/^\d{3}$/.test(input)) {
    alert("3桁の数字を入力してね");
    return;
  }

  let hit = 0, blow = 0;
  const ansUsed = [false, false, false];
  const inUsed  = [false, false, false];

  // ヒット判定
  for (let i = 0; i < 3; i++) {
    if (input[i] === digitAnswer[i]) {
      hit++; ansUsed[i] = true; inUsed[i] = true;
    }
  }
  // ブロー判定
  for (let i = 0; i < 3; i++) {
    if (inUsed[i]) continue;
    for (let j = 0; j < 3; j++) {
      if (ansUsed[j]) continue;
      if (input[i] === digitAnswer[j]) {
        blow++; ansUsed[j] = true; break;
      }
    }
  }

  log.innerHTML += `入力: ${input} → ヒット: ${hit}, ブロー: ${blow}<br>`;
  log.scrollTop = log.scrollHeight;

  if (hit === 3) {
    log.innerHTML += '<span class="success">数字ロック解除！🎉</span><br>';
    digitCleared = true;
    checkAllCleared();
  }
}

/* ====== 判定：暗号パネル（A/B/Cを3文字） ====== */
function checkCipher() {
  const input = document.getElementById("cipherInput").value.toUpperCase();
  const log = document.getElementById("cipherLog");
  if (!/^[ABC]{3}$/.test(input)) {
    log.innerHTML += `入力: ${input} → A/B/Cの3文字で入力してね<br>`;
    return;
  }
  if (input === cipherAnswer) {
    log.innerHTML += '<span class="success">暗号パネル解除！🎉</span><br>';
    cipherCleared = true;
    checkAllCleared();
  } else {
    log.innerHTML += `入力: ${input} → 間違い<br>`;
  }
}

/* ====== 判定：スイッチ回路 ====== */
function checkSwitch() {
  const states = [
    document.getElementById("sw1").checked,
    document.getElementById("sw2").checked,
    document.getElementById("sw3").checked,
    document.getElementById("sw4").checked
  ];
  const log = document.getElementById("switchLog");

  // ヒント条件チェック（プレイヤーの操作にも適用）
  if (states[0] && states[1]) {
    log.innerHTML += "スイッチ1と2は同時にONにできない！<br>";
    return;
  }
  if (states[2] && !states[0]) {
    log.innerHTML += "スイッチ3をONにするにはスイッチ1もONにする必要があります<br>";
    return;
  }

  // 正解比較
  const ok = states.every((v,i) => v === switchAnswer[i]);
  if (ok) {
    log.innerHTML += '<span class="success">スイッチ回路解除！🎉</span><br>';
    switchCleared = true;
    checkAllCleared();
  } else {
    log.innerHTML += "スイッチの組み合わせが違う！<br>";
  }
}

/* ====== クリア判定 ====== */
function checkAllCleared() {
  if (digitCleared && cipherCleared && switchCleared) {
    clearInterval(interval);
    document.getElementById("result").innerHTML = '<span class="success">全モジュール解除成功！💥解除！</span>';
    disableAll();
    document.getElementById("resetBtn").style.display = "inline-block";
  }
}

/* ====== リセット＆初期化 ====== */
function resetGame() {
  clearInterval(interval);
  digitCleared = cipherCleared = switchCleared = false;
  timer = 180;

  // 答えの再生成（暗号は“数字ロックの答え”に対応）
  digitAnswer = generateDigitAnswer();
  cipherAnswer = digitsToCipher(digitAnswer);
  switchAnswer = generateSwitchAnswer();

  // 表示リセット
  document.getElementById("digitInput").value = "";
  document.getElementById("cipherInput").value = "";
  document.getElementById("sw1").checked = false;
  document.getElementById("sw2").checked = false;
  document.getElementById("sw3").checked = false;
  document.getElementById("sw4").checked = false;

  document.getElementById("digitLog").innerHTML = "";
  document.getElementById("cipherLog").innerHTML = "";
  document.getElementById("switchLog").innerHTML = "";
  document.getElementById("result").innerHTML = "";
  document.getElementById("resetBtn").style.display = "none";

  enableAll();
  startTimer();

  // デバッグ表示（必要なら見てね）
  console.log("数字ロック答え:", digitAnswer);
  console.log("暗号パネル答え(ABC):", cipherAnswer);
  console.log("スイッチ答え:", switchAnswer);
}

/* 起動時 */
resetGame();
</script>

</body>
</html>