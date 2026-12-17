<template>
  <div ref="rootRef" class="dh-console" @pointermove="onPointerMove" @pointerleave="resetTilt">
    <div class="dh-console__bar">
      <span class="dh-dot dh-dot--red" /><span class="dh-dot dh-dot--amber" /><span class="dh-dot dh-dot--green" />
      <span class="dh-console__title">DeployHub Workflow Console</span>
      <span class="dh-console__live">● PIPELINE READY</span>
    </div>
    <div class="dh-console__stage">
      <canvas ref="canvasRef" class="dh-console__canvas" aria-hidden="true" />
      <div class="dh-node dh-node--input">
        <p>INPUT</p><strong>参考素材</strong><span>视频 · 图片 · 卖点</span>
      </div>
      <div class="dh-core" aria-hidden="true">
        <span class="dh-ring dh-ring--a" /><span class="dh-ring dh-ring--b" /><span class="dh-ring dh-ring--c" />
        <span class="dh-core__ball">AI</span>
      </div>
      <div class="dh-variants" aria-hidden="true">
        <div v-for="n in 3" :key="n" class="dh-variant" :style="{ animationDelay: `${n * 0.35}s` }">
          <span class="dh-variant__play">▶</span>
          <span class="dh-variant__line dh-variant__line--wide" />
          <span class="dh-variant__line" />
          <em>VARIANT 0{{ n }}</em>
        </div>
      </div>
      <div class="dh-console__labels" aria-hidden="true">
        <span>素材拆解</span><span>Agent 编排</span><span>批量变体</span>
      </div>
    </div>
    <div class="dh-console__foot">
      <span>结构复刻</span><span>脚本重组</span><span>画面变体</span><span>自动交付</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const rootRef = ref<HTMLElement | null>(null);
const canvasRef = ref<HTMLCanvasElement | null>(null);
let rafId = 0;
let running = false;
let observer: IntersectionObserver | null = null;

function onPointerMove(event: PointerEvent) {
  const root = rootRef.value;
  if (!root || window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  const rect = root.getBoundingClientRect();
  const x = (event.clientX - rect.left) / rect.width - 0.5;
  const y = (event.clientY - rect.top) / rect.height - 0.5;
  root.style.setProperty("--tilt-x", `${(-y * 7).toFixed(2)}deg`);
  root.style.setProperty("--tilt-y", `${(x * 9).toFixed(2)}deg`);
  root.style.setProperty("--glow-x", `${((x + 0.5) * 100).toFixed(1)}%`);
  root.style.setProperty("--glow-y", `${((y + 0.5) * 100).toFixed(1)}%`);
}
function resetTilt() {
  const root = rootRef.value;
  if (!root) return;
  root.style.setProperty("--tilt-x", "0deg");
  root.style.setProperty("--tilt-y", "0deg");
}

function draw(now: number) {
  const canvas = canvasRef.value;
  if (!canvas || !running) return;
  const ctx = canvas.getContext("2d");
  if (!ctx) return;
  const w = canvas.width;
  const h = canvas.height;
  ctx.clearRect(0, 0, w, h);
  // Data packets flowing left -> core -> right.
  for (let i = 0; i < 26; i += 1) {
    const speed = 0.00006 + (i % 5) * 0.000012;
    const p = (now * speed + i / 26) % 1;
    const lane = (i % 3) - 1;
    const x = w * (0.16 + p * 0.68);
    const bend = Math.sin(p * Math.PI) * lane * h * 0.16;
    const y = h * 0.5 + lane * h * 0.2 * Math.abs(p - 0.5) * 2 - bend * 0.35;
    ctx.beginPath();
    ctx.fillStyle = i % 4 === 0 ? "rgba(255,138,42,0.95)" : "rgba(56,189,248,0.9)";
    ctx.arc(x, y, 2.2, 0, Math.PI * 2);
    ctx.fill();
  }
  rafId = requestAnimationFrame(draw);
}

function resize() {
  const canvas = canvasRef.value;
  const root = rootRef.value;
  if (!canvas || !root) return;
  const rect = root.getBoundingClientRect();
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  canvas.width = Math.max(320, Math.floor(rect.width * dpr));
  canvas.height = Math.max(240, Math.floor(rect.height * 0.72 * dpr));
}

onMounted(() => {
  resize();
  window.addEventListener("resize", resize);
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  observer = new IntersectionObserver((entries) => {
    const visibleNow = entries.some((entry) => entry.isIntersecting);
    if (visibleNow && !running) {
      running = true;
      rafId = requestAnimationFrame(draw);
    } else if (!visibleNow && running) {
      running = false;
      cancelAnimationFrame(rafId);
    }
  }, { threshold: 0.08 });
  if (rootRef.value) observer.observe(rootRef.value);
});

onBeforeUnmount(() => {
  running = false;
  cancelAnimationFrame(rafId);
  observer?.disconnect();
  window.removeEventListener("resize", resize);
});
</script>

<style scoped>
.dh-console {
  --tilt-x: 0deg;
  --tilt-y: 0deg;
  --glow-x: 50%;
  --glow-y: 40%;
  position: relative;
  border: 1px solid rgba(96, 165, 250, 0.42);
  border-radius: 22px;
  background:
    radial-gradient(circle at var(--glow-x) var(--glow-y), rgba(56, 189, 248, 0.2), transparent 42%),
    linear-gradient(155deg, rgba(16, 42, 102, 0.96), rgba(5, 15, 42, 0.98));
  box-shadow: 0 34px 90px rgba(2, 8, 32, 0.55), inset 0 1px 0 rgba(191, 225, 255, 0.22);
  transform: perspective(1100px) rotateX(var(--tilt-x)) rotateY(var(--tilt-y));
  transition: transform 0.25s ease;
  overflow: hidden;
  color: #eaf4ff;
}
.dh-console__bar {
  display: flex; align-items: center; gap: 0.45rem;
  padding: 0.8rem 1rem; border-bottom: 1px solid rgba(96, 165, 250, 0.24);
  font-size: 0.78rem; letter-spacing: 0.08em;
}
.dh-dot { width: 10px; height: 10px; border-radius: 50%; }
.dh-dot--red { background: #fb7185; } .dh-dot--amber { background: #fbbf24; } .dh-dot--green { background: #34d399; }
.dh-console__title { margin-left: 0.5rem; color: #bfdbfe; font-weight: 650; }
.dh-console__live { margin-left: auto; color: #6ee7b7; font-size: 0.68rem; }
.dh-console__stage { position: relative; min-height: 360px; padding: 2rem 1.4rem 3.2rem; }
.dh-console__canvas { position: absolute; inset: 0; width: 100%; height: 100%; }
.dh-node {
  position: absolute; left: 4%; top: 50%; transform: translateY(-50%) rotateY(14deg);
  width: 128px; padding: 1rem; border-radius: 16px;
  border: 1px solid rgba(96, 190, 255, 0.65);
  background: rgba(10, 34, 86, 0.92);
  box-shadow: 0 18px 44px rgba(2, 8, 32, 0.5);
}
.dh-node p { margin: 0 0 0.35rem; color: #38bdf8; font-size: 0.66rem; letter-spacing: 0.22em; }
.dh-node strong { display: block; font-size: 1.05rem; }
.dh-node span { color: #9fc7f5; font-size: 0.76rem; }
.dh-core { position: absolute; left: 50%; top: 47%; width: 150px; height: 150px; transform: translate(-50%, -50%); }
.dh-core__ball {
  position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%);
  display: grid; place-items: center; width: 76px; height: 76px; border-radius: 50%;
  font-weight: 850; letter-spacing: 0.08em; color: #fff;
  background: radial-gradient(circle at 34% 28%, #fff, #7dd3fc 34%, #2563eb 72%, #1e3a8a);
  box-shadow: 0 0 54px rgba(56, 189, 248, 0.75);
}
.dh-ring { position: absolute; inset: 0; border-radius: 50%; border: 2px solid rgba(56, 189, 248, 0.65); }
.dh-ring--a { transform: rotateX(68deg); animation: dh-spin-a 7s linear infinite; }
.dh-ring--b { inset: 14px; border-color: rgba(255, 138, 42, 0.75); transform: rotateY(66deg); animation: dh-spin-b 9s linear infinite; }
.dh-ring--c { inset: 28px; border-style: dashed; animation: dh-spin-c 12s linear infinite; }
.dh-variants { position: absolute; right: 4%; top: 50%; transform: translateY(-50%); display: flex; gap: 0.65rem; }
.dh-variant {
  width: 74px; height: 122px; padding: 0.7rem 0.6rem; border-radius: 14px;
  border: 1px solid rgba(255, 170, 90, 0.8);
  background: linear-gradient(170deg, rgba(30, 58, 138, 0.96), rgba(8, 22, 54, 0.98));
  box-shadow: 0 18px 40px rgba(2, 8, 32, 0.52);
  transform: rotateY(-13deg);
  animation: dh-float 3.6s ease-in-out infinite;
}
.dh-variant__play { display: grid; place-items: center; width: 34px; height: 34px; margin: 0.4rem auto 0.8rem; border-radius: 50%; background: #ff8a2a; color: #fff; font-size: 0.78rem; }
.dh-variant__line { display: block; height: 5px; margin-top: 0.45rem; border-radius: 99px; background: rgba(191, 225, 255, 0.72); }
.dh-variant__line--wide { width: 82%; }
.dh-variant em { display: block; margin-top: 0.65rem; color: #fdba74; font-size: 0.58rem; font-style: normal; letter-spacing: 0.12em; text-align: center; }
.dh-console__labels {
  position: absolute; left: 6%; right: 6%; bottom: 1rem;
  display: flex; justify-content: space-between; color: #9fc7f5; font-size: 0.76rem; letter-spacing: 0.18em;
}
.dh-console__foot {
  display: flex; flex-wrap: wrap; gap: 0.5rem; padding: 0.9rem 1rem;
  border-top: 1px solid rgba(96, 165, 250, 0.24);
}
.dh-console__foot span { padding: 0.32rem 0.7rem; border-radius: 999px; background: rgba(56, 189, 248, 0.12); color: #bfdbfe; font-size: 0.76rem; }
@keyframes dh-spin-a { to { transform: rotateX(68deg) rotateZ(360deg); } }
@keyframes dh-spin-b { to { transform: rotateY(66deg) rotateZ(-360deg); } }
@keyframes dh-spin-c { to { transform: rotateZ(360deg); } }
@keyframes dh-float { 0%, 100% { translate: 0 0; } 50% { translate: 0 -9px; } }
@media (max-width: 640px) {
  .dh-console__stage { min-height: 310px; padding-inline: 0.8rem; }
  .dh-node { width: 96px; padding: 0.75rem; left: 2%; }
  .dh-core { width: 116px; height: 116px; }
  .dh-core__ball { width: 60px; height: 60px; }
  .dh-variants { right: 2%; gap: 0.4rem; }
  .dh-variant { width: 56px; height: 98px; }
  .dh-console__live { display: none; }
}
@media (prefers-reduced-motion: reduce) {
  .dh-console { transform: none; transition: none; }
  .dh-ring, .dh-variant { animation: none; }
}
</style>
