<template>
  <div v-if="visible" class="dh-intro" :class="{ 'dh-intro--leaving': leaving }" role="dialog" aria-label="DeployHub 开场">
    <canvas ref="canvasRef" class="dh-intro__canvas" aria-hidden="true" />
    <div class="dh-intro__brand" aria-hidden="true">
      <div class="dh-intro__mark">D</div>
      <div class="dh-intro__word">
        <span v-for="(letter, index) in letters" :key="index" :style="{ animationDelay: `${0.55 + index * 0.09}s` }">{{ letter }}</span>
      </div>
      <p class="dh-intro__tagline">素材进入 · Agent 处理 · 变体产出</p>
    </div>
    <button type="button" class="dh-intro__skip" @click="skip">跳过开场</button>
    <div class="dh-intro__progress" aria-hidden="true"><span /></div>
  </div>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const SESSION_KEY = "deployhub-intro-seen-v3";
const TOTAL_MS = 3000;
const REVEAL_MS = 2550;
const SKIP_GUARD_MS = 700;
const MAX_DPR = 1.5;
const MAX_CANVAS_W = 1920;
const MAX_CANVAS_H = 1200;

const letters = "DeployHub".split("");
const visible = ref(true);
const leaving = ref(false);
const canvasRef = ref<HTMLCanvasElement | null>(null);

let rafId = 0;
let startAt = 0;
let revealTimer = 0;
let hideTimer = 0;
let resizeTimer = 0;
let finished = false;
let ctx: CanvasRenderingContext2D | null = null;
let bgGradient: CanvasGradient | null = null;
let coreGradient: CanvasGradient | null = null;
let viewW = 0;
let viewH = 0;

// Adaptive quality: start from viewport size, then step down if frames run
// long. Levels only cut particle count and grid density, never the story.
let particleBudget = 90;
let gridStep = 1;
let frameCount = 0;
let frameTimeTotal = 0;
let lastFrameAt = 0;

function finish() {
  if (finished) return;
  finished = true;
  try { sessionStorage.setItem(SESSION_KEY, "1"); } catch { /* private mode */ }
  leaving.value = true;
  hideTimer = window.setTimeout(() => {
    visible.value = false;
    cancelAnimationFrame(rafId);
  }, TOTAL_MS - REVEAL_MS);
}

function skip() {
  if (!startAt) return;
  if (performance.now() - startAt < SKIP_GUARD_MS) return;
  finish();
}

type Particle = { angle: number; radius: number; speed: number; size: number; orange: boolean };

// Precomputed once; drawing never allocates particle objects per frame.
const PARTICLES: Particle[] = Array.from({ length: 90 }, (_, i) => ({
  angle: (i * 137.5 * Math.PI) / 180,
  radius: 90 + ((i * 53) % 260),
  speed: 0.25 + ((i * 29) % 70) / 100,
  size: 1 + (i % 3),
  orange: i % 5 === 0,
}));

function adaptQuality(now: number) {
  if (lastFrameAt) {
    frameTimeTotal += now - lastFrameAt;
    frameCount += 1;
    if (frameCount >= 30) {
      const avg = frameTimeTotal / frameCount;
      if (avg > 24 && particleBudget > 40) {
        particleBudget = particleBudget > 60 ? 60 : 40;
        gridStep = 2;
      }
      frameCount = 0;
      frameTimeTotal = 0;
    }
  }
  lastFrameAt = now;
}

function draw(now: number) {
  const canvas = canvasRef.value;
  if (!canvas || !ctx || finished) return;
  adaptQuality(now);
  const elapsed = now - startAt;
  const t = Math.min(elapsed / REVEAL_MS, 1);
  const w = viewW;
  const h = viewH;
  const cx = w / 2;
  const cy = h * 0.42;
  const scale = Math.min(w, h) / 520;

  ctx.fillStyle = bgGradient ?? "#030816";
  ctx.fillRect(0, 0, w, h);

  // Perspective grid floor, batched into a single path/stroke.
  ctx.strokeStyle = "rgba(56,150,255,0.16)";
  ctx.lineWidth = 1;
  const horizon = h * 0.68;
  ctx.beginPath();
  for (let i = -10; i <= 10; i += gridStep) {
    ctx.moveTo(cx + i * 34 * scale, horizon);
    ctx.lineTo(cx + i * 190 * scale, h);
  }
  for (let i = 0; i < 7; i += gridStep) {
    const y = horizon + ((i / 7) ** 1.8) * (h - horizon);
    ctx.moveTo(0, y);
    ctx.lineTo(w, y);
  }
  ctx.stroke();

  // Particles converging into the core, grouped by colour to avoid
  // per-particle fillStyle string building.
  for (const orange of [false, true]) {
    ctx.fillStyle = orange ? "#ffb066" : "#6fc3ff";
    for (let i = 0; i < particleBudget; i += 1) {
      const p = PARTICLES[i];
      if (p.orange !== orange) continue;
      const progress = Math.min(t * p.speed * 1.7, 1);
      const r = p.radius * scale * (1 - progress * 0.88);
      const a = p.angle + elapsed * 0.00035 * p.speed;
      ctx.globalAlpha = 0.25 + progress * 0.75;
      ctx.beginPath();
      ctx.arc(cx + Math.cos(a) * r, cy + Math.sin(a) * r * 0.62, p.size * scale, 0, Math.PI * 2);
      ctx.fill();
    }
  }
  ctx.globalAlpha = 1;

  // Material cards flying in from the left.
  const cardIn = Math.min(t / 0.45, 1);
  for (let i = 0; i < 3; i += 1) {
    const x = cx - (330 - cardIn * 205) * scale;
    const y = cy + (i - 1) * 74 * scale;
    const cw = 86 * scale;
    const ch = 54 * scale;
    ctx.save();
    ctx.translate(x, y);
    ctx.transform(1, (i - 1) * 0.08, -0.18, 1, 0, 0);
    ctx.fillStyle = "rgba(13,42,96,0.92)";
    ctx.strokeStyle = "rgba(96,190,255,0.85)";
    ctx.lineWidth = 1.4;
    ctx.beginPath();
    ctx.roundRect(-cw / 2, -ch / 2, cw, ch, 8 * scale);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = i === 1 ? "#ff8a2a" : "#38bdf8";
    ctx.fillRect(-cw / 2 + 10 * scale, -ch / 2 + 10 * scale, cw * 0.45, 6 * scale);
    ctx.fillStyle = "rgba(191,225,255,0.75)";
    ctx.fillRect(-cw / 2 + 10 * scale, -ch / 2 + 24 * scale, cw * 0.68, 4 * scale);
    ctx.fillRect(-cw / 2 + 10 * scale, -ch / 2 + 34 * scale, cw * 0.52, 4 * scale);
    ctx.restore();
    ctx.strokeStyle = `rgba(56,189,248,${0.15 + cardIn * 0.55})`;
    ctx.beginPath();
    ctx.moveTo(x + cw / 2, y);
    ctx.quadraticCurveTo(cx - 70 * scale, y, cx - 34 * scale, cy);
    ctx.stroke();
  }

  // Agent core with orbital rings. Gradient is cached per resize; the
  // pulse only changes the drawn radius.
  const corePulse = 1 + Math.sin(elapsed * 0.006) * 0.05;
  for (let i = 0; i < 3; i += 1) {
    ctx.save();
    ctx.translate(cx, cy);
    ctx.rotate(elapsed * 0.00045 * (i % 2 ? -1 : 1) + i);
    ctx.scale(1, 0.36);
    ctx.strokeStyle = i === 1 ? "rgba(255,138,42,0.8)" : "rgba(56,189,248,0.75)";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.arc(0, 0, (58 + i * 17) * scale * corePulse, 0, Math.PI * 2);
    ctx.stroke();
    ctx.restore();
  }
  ctx.fillStyle = coreGradient ?? "#38bdf8";
  ctx.beginPath();
  ctx.arc(cx, cy, 46 * scale * corePulse, 0, Math.PI * 2);
  ctx.fill();

  // Variant panels produced on the right.
  const panelIn = Math.max(0, Math.min((t - 0.42) / 0.4, 1));
  for (let i = 0; i < 3; i += 1) {
    const x = cx + (150 + panelIn * 120) * scale;
    const y = cy + (i - 1) * 82 * scale;
    const pw = 72 * scale;
    const ph = 112 * scale;
    ctx.strokeStyle = `rgba(255,138,42,${panelIn * 0.7})`;
    ctx.beginPath();
    ctx.moveTo(cx + 36 * scale, cy);
    ctx.quadraticCurveTo(cx + 130 * scale, y, x - pw / 2, y);
    ctx.stroke();
    ctx.save();
    ctx.globalAlpha = panelIn;
    ctx.translate(x, y);
    ctx.transform(1, (1 - i) * 0.06, 0.14, 1, 0, 0);
    ctx.fillStyle = "rgba(10,32,78,0.95)";
    ctx.strokeStyle = "rgba(255,170,90,0.9)";
    ctx.beginPath();
    ctx.roundRect(-pw / 2, -ph / 2, pw, ph, 9 * scale);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "#ff8a2a";
    ctx.beginPath();
    ctx.moveTo(-8 * scale, -12 * scale);
    ctx.lineTo(14 * scale, 0);
    ctx.lineTo(-8 * scale, 12 * scale);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = "rgba(191,225,255,0.8)";
    ctx.fillRect(-pw / 2 + 10 * scale, ph / 2 - 24 * scale, pw * 0.62, 4 * scale);
    ctx.fillRect(-pw / 2 + 10 * scale, ph / 2 - 15 * scale, pw * 0.44, 4 * scale);
    ctx.restore();
  }
  ctx.globalAlpha = 1;

  // rAF timeline drives the reveal, so slow frames cannot stretch or
  // accumulate drift; the timer below is only a fallback.
  if (elapsed >= REVEAL_MS) {
    finish();
    return;
  }
  rafId = requestAnimationFrame(draw);
}

function resize() {
  const canvas = canvasRef.value;
  if (!canvas) return;
  const dpr = Math.min(window.devicePixelRatio || 1, MAX_DPR);
  let w = Math.floor(window.innerWidth * dpr);
  let h = Math.floor(window.innerHeight * dpr);
  const cap = Math.min(1, MAX_CANVAS_W / w, MAX_CANVAS_H / h);
  w = Math.max(1, Math.floor(w * cap));
  h = Math.max(1, Math.floor(h * cap));
  if (w === viewW && h === viewH && ctx) return;
  viewW = w;
  viewH = h;
  canvas.width = w;
  canvas.height = h;
  ctx = canvas.getContext("2d", { alpha: false });
  if (!ctx) return;
  const cx = w / 2;
  const cy = h * 0.42;
  const scale = Math.min(w, h) / 520;
  bgGradient = ctx.createRadialGradient(cx, cy, 0, cx, cy, Math.max(w, h) * 0.75);
  bgGradient.addColorStop(0, "#12275c");
  bgGradient.addColorStop(0.45, "#081636");
  bgGradient.addColorStop(1, "#030816");
  coreGradient = ctx.createRadialGradient(cx, cy, 0, cx, cy, 46 * scale);
  coreGradient.addColorStop(0, "#ffffff");
  coreGradient.addColorStop(0.35, "#7dd3fc");
  coreGradient.addColorStop(0.75, "#2563eb");
  coreGradient.addColorStop(1, "rgba(37,99,235,0)");
  // Initial quality from viewport area; adaptQuality steps down further
  // only if real frame times demand it.
  const area = window.innerWidth * window.innerHeight;
  particleBudget = area > 2_200_000 ? 70 : area > 900_000 ? 90 : 60;
}

function onResize() {
  window.clearTimeout(resizeTimer);
  resizeTimer = window.setTimeout(resize, 150);
}

onMounted(() => {
  let seen = false;
  try { seen = sessionStorage.getItem(SESSION_KEY) === "1"; } catch { seen = false; }
  if (seen) {
    visible.value = false;
    finished = true;
    return;
  }
  // Every first visit plays the full ~3s brand intro, including systems
  // with animations turned off (prefers-reduced-motion): Dan explicitly
  // wants the brand opening, and the skip button stays available.
  resize();
  window.addEventListener("resize", onResize);
  // Start the clock only after the overlay has actually painted.
  requestAnimationFrame(() => requestAnimationFrame(() => {
    startAt = performance.now();
    rafId = requestAnimationFrame(draw);
    revealTimer = window.setTimeout(finish, REVEAL_MS + 250);
  }));
});

onBeforeUnmount(() => {
  cancelAnimationFrame(rafId);
  window.clearTimeout(revealTimer);
  window.clearTimeout(hideTimer);
  window.clearTimeout(resizeTimer);
  window.removeEventListener("resize", onResize);
});
</script>

<style scoped>
.dh-intro {
  position: fixed;
  inset: 0;
  z-index: 100;
  overflow: hidden;
  background: #030816;
  color: #eaf4ff;
  transition: opacity 0.45s ease, transform 0.45s ease;
}
.dh-intro--leaving { opacity: 0; transform: scale(1.04); pointer-events: none; }
.dh-intro__canvas { position: absolute; inset: 0; width: 100%; height: 100%; }
.dh-intro__brand {
  position: absolute;
  left: 50%;
  bottom: 13vh;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.65rem;
  text-align: center;
  width: min(92vw, 560px);
}
.dh-intro__mark {
  display: grid;
  place-items: center;
  width: 52px;
  height: 52px;
  border-radius: 14px;
  font-size: 28px;
  font-weight: 800;
  color: #fff;
  background: linear-gradient(135deg, #2563eb, #38bdf8 55%, #ff8a2a);
  box-shadow: 0 0 42px rgba(56, 189, 248, 0.55);
  animation: dh-mark-in 0.7s cubic-bezier(0.2, 0.9, 0.25, 1.2) both;
}
.dh-intro__word { font-size: clamp(2.4rem, 8vw, 4.4rem); font-weight: 800; letter-spacing: 0.01em; line-height: 1; }
.dh-intro__word span { display: inline-block; opacity: 0; transform: translateY(26px) rotateX(70deg); animation: dh-letter-in 0.55s ease forwards; }
.dh-intro__tagline { margin: 0; color: #9fc7f5; font-size: clamp(0.85rem, 2.6vw, 1rem); letter-spacing: 0.32em; opacity: 0; animation: dh-fade-in 0.8s ease 1.55s forwards; }
.dh-intro__skip {
  position: absolute;
  top: max(1rem, env(safe-area-inset-top));
  right: 1rem;
  padding: 0.5rem 1rem;
  border: 1px solid rgba(147, 197, 253, 0.55);
  border-radius: 999px;
  background: rgba(8, 22, 54, 0.72);
  color: #dbeafe;
  font-size: 0.875rem;
  cursor: pointer;
  backdrop-filter: blur(8px);
}
.dh-intro__skip:hover { border-color: #ff8a2a; color: #fff; }
.dh-intro__progress { position: absolute; left: 0; right: 0; bottom: 0; height: 3px; background: rgba(56, 189, 248, 0.18); }
.dh-intro__progress span { display: block; height: 100%; width: 100%; transform-origin: left; background: linear-gradient(90deg, #38bdf8, #ff8a2a); animation: dh-progress 3s linear both; }
@keyframes dh-mark-in { from { opacity: 0; transform: translateY(18px) scale(0.7); } to { opacity: 1; transform: none; } }
@keyframes dh-letter-in { to { opacity: 1; transform: none; } }
@keyframes dh-fade-in { to { opacity: 1; } }
@keyframes dh-progress { from { transform: scaleX(0); } to { transform: scaleX(1); } }
</style>
