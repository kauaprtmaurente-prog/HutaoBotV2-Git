<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>HutaoBot • Arena Virtual</title>
<style>
  :root {
    --bg: #0b0e14;
    --panel: #141923;
    --border: #242d3d;
    --text: #f1f5f9;
    --muted: #94a3b8;
    --accent: #ef4444;
    --c1: #f59e0b;
    --c2: #3b82f6;
    --c3: #ef4444;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-tap-highlight-color: transparent; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
    min-height: 100dvh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    overflow: hidden;
  }
  header {
    width: 100%;
    max-width: 520px;
    padding: 10px 14px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--panel);
    border-bottom: 1px solid var(--border);
  }
  .brand { font-weight: 800; font-size: 15px; letter-spacing: 0.4px; display: flex; align-items: center; gap: 6px; }
  .controls { display: flex; gap: 8px; }
  button {
    background: #1e2636;
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 7px 11px;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
  }
  button.primary { background: var(--accent); border-color: #f87171; color: #fff; }
  button:active { transform: scale(0.96); }

  #arena-wrap {
    position: relative;
    width: 100%;
    max-width: 520px;
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 8px;
  }
  canvas {
    width: 100%;
    height: 100%;
    max-height: 70dvh;
    background: radial-gradient(circle at center, #141a24 0%, #090c10 100%);
    border: 2px solid var(--border);
    border-radius: 16px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.55);
  }

  /* HUD inferior igual ao vídeo */
  .hud {
    width: 100%;
    max-width: 520px;
    background: var(--panel);
    border-top: 1px solid var(--border);
    padding: 10px 14px 14px;
  }
  .bar {
    width: 100%;
    height: 10px;
    border-radius: 999px;
    overflow: hidden;
    display: flex;
    background: #1f2937;
    margin-bottom: 10px;
  }
  .seg1 { background: var(--c1); transition: width 0.12s linear; }
  .seg2 { background: var(--c2); transition: width 0.12s linear; }
  .seg3 { background: var(--c3); transition: width 0.12s linear; }

  .scores {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    text-align: center;
  }
  .score-box {
    background: #0f141d;
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 6px 4px;
  }
  .score-top { font-size: 20px; font-weight: 900; display: flex; align-items: center; justify-content: center; gap: 6px; }
  .score-name { font-size: 11px; color: var(--muted); margin-top: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

  /* Modal de Configuração / Criador Custom */
  .modal {
    position: fixed;
    inset: 0;
    background: rgba(5, 8, 13, 0.88);
    display: none;
    align-items: center;
    justify-content: center;
    padding: 16px;
    z-index: 20;
  }
  .modal.open { display: flex; }
  .card {
    width: 100%;
    max-width: 440px;
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 16px;
  }
  .card h2 { font-size: 17px; margin-bottom: 10px; }
  .presets { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-bottom: 12px; }
  .row { display: grid; grid-template-columns: 56px 1fr; gap: 8px; margin-bottom: 8px; }
  input {
    width: 100%;
    background: #0b0e14;
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 8px 10px;
    color: var(--text);
    font-size: 14px;
    text-align: center;
  }
  input.left { text-align: left; }
  .hint { font-size: 12px; color: var(--muted); margin: 8px 0 12px; line-height: 1.4; }
  .winner-banner {
    position: absolute;
    inset: 0;
    display: none;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(9, 12, 16, 0.78);
    border-radius: 16px;
    text-align: center;
    padding: 20px;
  }
  .winner-banner.show { display: flex; }
  .winner-emoji { font-size: 64px; margin-bottom: 8px; }
</style>
</head>
<body>

<header>
  <div class="brand">⚔️ ARENA VIRTUAL • HUTAOBOT</div>
  <div class="controls">
    <button id="btnSound">🔊 Som</button>
    <button id="btnConfig">⚙️ Times</button>
    <button id="btnRestart" class="primary">↻ Reiniciar</button>
  </div>
</header>

<div id="arena-wrap">
  <canvas id="canvas"></canvas>
  <div id="winnerBanner" class="winner-banner">
    <div id="winEmoji" class="winner-emoji">🏆</div>
    <h2 id="winTitle">Vitória!</h2>
    <p style="color: var(--muted); font-size: 13px; margin: 6px 0 14px;">Dominou 100% da arena!</p>
    <button class="primary" onclick="iniciarPartida()">Jogar Novamente</button>
  </div>
</div>

<div class="hud">
  <div class="bar">
    <div id="seg1" class="seg1" style="width: 33.3%"></div>
    <div id="seg2" class="seg2" style="width: 33.3%"></div>
    <div id="seg3" class="seg3" style="width: 33.4%"></div>
  </div>
  <div class="scores">
    <div class="score-box">
      <div class="score-top"><span id="hudE0">🪨</span> <span id="hudC0">25</span></div>
      <div id="hudN0" class="score-name">Pedra</div>
    </div>
    <div class="score-box">
      <div class="score-top"><span id="hudE1">📄</span> <span id="hudC1">25</span></div>
      <div id="hudN1" class="score-name">Papel</div>
    </div>
    <div class="score-box">
      <div class="score-top"><span id="hudE2">✂️</span> <span id="hudC2">25</span></div>
      <div id="hudN2" class="score-name">Tesoura</div>
    </div>
  </div>
</div>

<div id="modalConfig" class="modal">
  <div class="card">
    <h2>⚔️ Personalizar Arena</h2>
    <div class="presets">
      <button onclick="aplicarPreset('ppt')">🪨📄✂️ PPT</button>
      <button onclick="aplicarPreset('jurassico')">🦖🐊🦅 Selva</button>
      <button onclick="aplicarPreset('elementos')">🔥💧🌿 Elem.</button>
    </div>

    <div class="row">
      <input id="e0" maxlength="4" value="🪨" />
      <input id="n0" class="left" maxlength="16" value="Pedra" />
    </div>
    <div class="row">
      <input id="e1" maxlength="4" value="📄" />
      <input id="n1" class="left" maxlength="16" value="Papel" />
    </div>
    <div class="row">
      <input id="e2" maxlength="4" value="✂️" />
      <input id="n2" class="left" maxlength="16" value="Tesoura" />
    </div>

    <div class="row" style="grid-template-columns: 1fr 110px; align-items: center;">
      <span style="font-size: 13px; color: var(--muted);">Lutadores por time (5 a 45):</span>
      <input id="qtdPorTime" type="number" min="5" max="45" value="25" />
    </div>

    <div class="hint">
      Regra circular: <b>Time 1</b> vence <b>Time 3</b>, <b>Time 2</b> vence <b>Time 1</b>, <b>Time 3</b> vence <b>Time 2</b>.
    </div>

    <div style="display:flex; gap:8px; justify-content:flex-end;">
      <button onclick="fecharModal()">Cancelar</button>
      <button class="primary" onclick="salvarEIniciar()">Iniciar Batalha</button>
    </div>
  </div>
</div>

<script>
const canvas = document.getElementById("canvas")
const ctx = canvas.getContext("2d")

let somAtivo = true
let audioCtx = null

function tocarSom(freq, tipo = "sine", duracao = 0.06, vol = 0.06) {
  if (!somAtivo) return
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)()
    const osc = audioCtx.createOscillator()
    const gain = audioCtx.createGain()
    osc.type = tipo
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime)
    gain.gain.setValueAtTime(vol, audioCtx.currentTime)
    gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duracao)
    osc.connect(gain)
    gain.connect(audioCtx.destination)
    osc.start()
    osc.stop(audioCtx.currentTime + duracao)
  } catch {}
}

let times = [
  { emoji: "🪨", nome: "Pedra" },
  { emoji: "📄", nome: "Papel" },
  { emoji: "✂️", nome: "Tesoura" }
]
let porTime = 25
let entidades = []
let particulas = []
let encerrado = false

// Lê parâmetros da URL se vieram do comando do bot (?t1=🦖:Dino&t2=🐊:Crocodilo&t3=🦅:Passaro&qtd=25)
const params = new URLSearchParams(window.location.search)
if (params.get("t1") && params.get("t2") && params.get("t3")) {
  [params.get("t1"), params.get("t2"), params.get("t3")].forEach((item, idx) => {
    const [em, nm] = item.split(":")
    if (em) times[idx].emoji = em.trim().slice(0, 4)
    if (nm) times[idx].nome = nm.trim().slice(0, 16)
  })
}
if (params.get("qtd")) {
  const q = parseInt(params.get("qtd"), 10)
  if (q >= 5 && q <= 45) porTime = q
}

function aplicarPreset(tipo) {
  const mapa = {
    ppt: [
      { emoji: "🪨", nome: "Pedra" },
      { emoji: "📄", nome: "Papel" },
      { emoji: "✂️", nome: "Tesoura" }
    ],
    jurassico: [
      { emoji: "🦖", nome: "Dinossauro" },
      { emoji: "🦅", nome: "Pássaro" },
      { emoji: "🐊", nome: "Crocodilo" }
    ],
    elementos: [
      { emoji: "🔥", nome: "Fogo" },
      { emoji: "💧", nome: "Água" },
      { emoji: "🌿", nome: "Planta" }
    ]
  }
  const sel = mapa[tipo] || mapa.ppt
  sel.forEach((t, i) => {
    document.getElementById(`e${i}`).value = t.emoji
    document.getElementById(`n${i}`).value = t.nome
  })
}

function salvarEIniciar() {
  for (let i = 0; i < 3; i++) {
    const e = document.getElementById(`e${i}`).value.trim() || times[i].emoji
    const n = document.getElementById(`n${i}`).value.trim() || times[i].nome
    times[i] = { emoji: e, nome: n }
  }
  const q = parseInt(document.getElementById("qtdPorTime").value, 10)
  porTime = (q >= 5 && q <= 45) ? q : 25
  fecharModal()
  iniciarPartida()
}

function fecharModal() {
  document.getElementById("modalConfig").classList.remove("open")
}

document.getElementById("btnConfig").onclick = () => {
  for (let i = 0; i < 3; i++) {
    document.getElementById(`e${i}`).value = times[i].emoji
    document.getElementById(`n${i}`).value = times[i].nome
  }
  document.getElementById("qtdPorTime").value = porTime
  document.getElementById("modalConfig").classList.add("open")
}

document.getElementById("btnSound").onclick = () => {
  somAtivo = !somAtivo
  document.getElementById("btnSound").textContent = somAtivo ? "🔊 Som" : "🔇 Mudo"
}

document.getElementById("btnRestart").onclick = iniciarPartida

function ajustarCanvas() {
  const rect = canvas.getBoundingClientRect()
  canvas.width = Math.max(300, Math.floor(rect.width))
  canvas.height = Math.max(360, Math.floor(rect.height))
}

// Regra circular: 0 vence 2, 1 vence 0, 2 vence 1
function quemVence(tA, tB) {
  if (tA === tB) return -1
  if ((tA === 0 && tB === 2) || (tA === 1 && tB === 0) || (tA === 2 && tB === 1)) return tA
  return tB
}

function criarExplosao(x, y, cor) {
  for (let i = 0; i < 6; i++) {
    const ang = (Math.PI * 2 * i) / 6
    particulas.push({
      x, y,
      vx: Math.cos(ang) * (1.5 + Math.random() * 2),
      vy: Math.sin(ang) * (1.5 + Math.random() * 2),
      vida: 18,
      cor
    })
  }
}

function iniciarPartida() {
  ajustarCanvas()
  encerrado = false
  document.getElementById("winnerBanner").classList.remove("show")
  particulas = []
  entidades = []

  for (let i = 0; i < 3; i++) {
    document.getElementById(`hudE${i}`).textContent = times[i].emoji
    document.getElementById(`hudN${i}`).textContent = times[i].nome
  }

  const centros = [
    { x: canvas.width * 0.28, y: canvas.height * 0.25 },
    { x: canvas.width * 0.72, y: canvas.height * 0.25 },
    { x: canvas.width * 0.50, y: canvas.height * 0.75 }
  ]

  const raio = porTime > 30 ? 11 : 13
  for (let t = 0; t < 3; t++) {
    for (let i = 0; i < porTime; i++) {
      const ang = Math.random() * Math.PI * 2
      const vel = 1.6 + Math.random() * 1.1
      entidades.push({
        time: t,
        x: centros[t].x + (Math.random() - 0.5) * 70,
        y: centros[t].y + (Math.random() - 0.5) * 70,
        vx: Math.cos(ang) * vel,
        vy: Math.sin(ang) * vel,
        r: raio
      })
    }
  }
}

function atualizar() {
  const W = canvas.width
  const H = canvas.height

  for (let i = 0; i < entidades.length; i++) {
    const a = entidades[i]
    a.x += a.vx
    a.y += a.vy

    if (a.x - a.r < 0) { a.x = a.r; a.vx = Math.abs(a.vx) }
    if (a.x + a.r > W) { a.x = W - a.r; a.vx = -Math.abs(a.vx) }
    if (a.y - a.r < 0) { a.y = a.r; a.vy = Math.abs(a.vy) }
    if (a.y + a.r > H) { a.y = H - a.r; a.vy = -Math.abs(a.vy) }
  }

  const cores = ["#f59e0b", "#3b82f6", "#ef4444"]

  for (let i = 0; i < entidades.length; i++) {
    for (let j = i + 1; j < entidades.length; j++) {
      const a = entidades[i]
      const b = entidades[j]
      const dx = b.x - a.x
      const dy = b.y - a.y
      const dist = Math.hypot(dx, dy)
      const minDist = a.r + b.r

      if (dist > 0 && dist < minDist) {
        // Rebate elástico
        const nx = dx / dist
        const ny = dy / dist
        const overlap = (minDist - dist) * 0.5
        a.x -= nx * overlap
        a.y -= ny * overlap
        b.x += nx * overlap
        b.y += ny * overlap

        const tx = a.vx
        const ty = a.vy
        a.vx = b.vx
        a.vy = b.vy
        b.vx = tx
        b.vy = ty

        // Disputa entre times diferentes
        if (a.time !== b.time) {
          const vencedor = quemVence(a.time, b.time)
          if (vencedor === a.time) {
            b.time = a.time
            criarExplosao(b.x, b.y, cores[a.time])
            tocarSom(320 + a.time * 110, "triangle", 0.05, 0.04)
          } else {
            a.time = b.time
            criarExplosao(a.x, a.y, cores[b.time])
            tocarSom(320 + b.time * 110, "triangle", 0.05, 0.04)
          }
        }
      }
    }
  }

  for (let i = particulas.length - 1; i >= 0; i--) {
    const p = particulas[i]
    p.x += p.vx
    p.y += p.vy
    p.vida--
    if (p.vida <= 0) particulas.splice(i, 1)
  }

  const cont = [0, 0, 0]
  for (const e of entidades) cont[e.time]++
  const total = entidades.length || 1

  for (let i = 0; i < 3; i++) {
    document.getElementById(`hudC${i}`).textContent = cont[i]
    document.getElementById(`seg${i + 1}`).style.width = `${(cont[i] / total) * 100}%`
  }

  if (!encerrado) {
    const vivos = cont.filter(c => c > 0).length
    if (vivos === 1) {
      encerrado = true
      const idxWin = cont.findIndex(c => c > 0)
      document.getElementById("winEmoji").textContent = times[idxWin].emoji
      document.getElementById("winTitle").textContent = `${times[idxWin].nome} Venceu!`
      document.getElementById("winnerBanner").classList.add("show")
      tocarSom(523, "sine", 0.14, 0.08)
      setTimeout(() => tocarSom(659, "sine", 0.2, 0.08), 110)
    }
  }
}

function desenhar() {
  ctx.clearRect(0, 0, canvas.width, canvas.height)

  // Grade sutil estilo arena
  ctx.strokeStyle = "rgba(255,255,255,0.03)"
  ctx.lineWidth = 1
  const step = 48
  for (let x = 0; x < canvas.width; x += step) {
    ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, canvas.height); ctx.stroke()
  }
  for (let y = 0; y < canvas.height; y += step) {
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(canvas.width, y); ctx.stroke()
  }

  for (const p of particulas) {
    ctx.fillStyle = p.cor
    ctx.globalAlpha = Math.max(0, p.vida / 18)
    ctx.beginPath()
    ctx.arc(p.x, p.y, 3, 0, Math.PI * 2)
    ctx.fill()
  }
  ctx.globalAlpha = 1

  ctx.textAlign = "center"
  ctx.textBaseline = "middle"
  for (const e of entidades) {
    ctx.font = `${e.r * 1.7}px "Apple Color Emoji", "Segoe UI Emoji", sans-serif`
    ctx.fillText(times[e.time].emoji, e.x, e.y + 1)
  }
}

function loop() {
  atualizar()
  desenhar()
  requestAnimationFrame(loop)
}

window.addEventListener("resize", ajustarCanvas)
iniciarPartida()
loop()
</script>
</body>
</html>
