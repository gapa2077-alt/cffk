<template>
  <main class="dh-service">
    <header class="dh-service__header">
      <a href="/" class="dh-service__brand"><span>D</span>DeployHub</a>
      <nav><a href="/order">订单查询</a><a href="/login">登录</a></nav>
    </header>
    <section class="dh-service__body">
      <p class="dh-service__eyebrow">VIDEO VARIANT SERVICE</p>
      <h1>爆款结构复刻与批量变体制作</h1>
      <p class="dh-service__intro">
        按标准化套餐接单：拆解参考视频的结构、节奏、钩子与卖点表达，再用你的产品素材批量产出可测试的变体。
        不搬运原视频、不去水印、不承诺销量。填写需求后发送给客服，确认套餐、交付时间与修改次数再开工。
      </p>
      <form class="dh-service__form" @submit.prevent="submitRequest">
        <label>你的称呼<input v-model.trim="form.name" required autocomplete="name" placeholder="例如：王先生" /></label>
        <label>联系方式<input v-model.trim="form.contact" required placeholder="邮箱 / 微信 / Telegram" /></label>
        <label>产品类目<input v-model.trim="form.category" required placeholder="例如：美妆 / 饰品 / 日百" /></label>
        <label>期望变体数量
          <select v-model="form.variants">
            <option>先咨询套餐</option><option>3 条</option><option>5 条</option><option>10 条</option><option>10 条以上</option>
          </select>
        </label>
        <label class="dh-service__wide">需求说明
          <textarea v-model.trim="form.detail" rows="6" required placeholder="参考视频链接、产品卖点、已有素材、期望交付时间等" />
        </label>
        <div class="dh-service__actions">
          <button type="submit">{{ supportEmail ? "发送需求到客服邮箱" : "生成需求文本" }}</button>
          <button type="button" class="dh-service__ghost" @click="copyRequest">复制需求文本</button>
        </div>
        <p v-if="message" class="dh-service__message" role="status">{{ message }}</p>
        <p v-if="!supportEmail" class="dh-service__hint">
          客服邮箱尚未配置。生成需求文本后，请通过页脚的客服入口发送；客服邮箱配置完成后，本页会自动改为邮件发送。
        </p>
      </form>
      <div class="dh-service__grid">
        <article><h2>标准化套餐</h2><p>固定变体数量、交付时间与修改次数，确认后再开工，避免无限改稿。</p></article>
        <article><h2>限量接单</h2><p>按当期产能排单，超出产能时先排队确认，不接无法按时交付的单。</p></article>
        <article><h2>合规边界</h2><p>只复刻结构与表达方式，素材需由客户确认有权使用。</p></article>
      </div>
    </section>
    <StorefrontFooter />
  </main>
</template>

<script setup lang="ts">
import { computed, reactive, ref } from "vue";
import { usePageContext } from "vike-vue/usePageContext";
import StorefrontFooter from "@/components/storefront/StorefrontFooter.vue";
import { useStorefrontPreferences } from "@/lib/storefront-preferences";
import { pickLocalizedText, type LocalizedText } from "@/lib/i18n/localized-text";

const pageContext = usePageContext() as unknown as { site: { supportContact: LocalizedText } };
const { locale } = useStorefrontPreferences();
const supportEmail = computed(() => {
  const text = pickLocalizedText(pageContext.site.supportContact, locale.value);
  return text.match(/[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/i)?.[0] ?? null;
});
const form = reactive({ name: "", contact: "", category: "", variants: "先咨询套餐", detail: "" });
const message = ref("");

function requestText() {
  return [
    "DeployHub 带货视频变体制作需求",
    `称呼：${form.name}`,
    `联系方式：${form.contact}`,
    `产品类目：${form.category}`,
    `期望变体数量：${form.variants}`,
    `需求说明：${form.detail}`,
  ].join("\n");
}
function submitRequest() {
  if (supportEmail.value) {
    const subject = encodeURIComponent("DeployHub 带货视频变体制作需求");
    const body = encodeURIComponent(requestText());
    window.location.href = `mailto:${supportEmail.value}?subject=${subject}&body=${body}`;
    message.value = "已打开邮件应用，请确认内容后发送。";
  } else {
    void copyRequest();
  }
}
async function copyRequest() {
  try {
    await navigator.clipboard.writeText(requestText());
    message.value = "需求文本已复制，请通过页脚客服入口发送。";
  } catch {
    message.value = "复制失败，请手动选中表单内容发送给客服。";
  }
}
</script>

<style scoped>
.dh-service { min-height: 100vh; background: radial-gradient(circle at 80% 0%, rgba(255,138,42,.18), transparent 34%), #050f2c; color: #eaf4ff; }
.dh-service__header { position: sticky; top: 0; z-index: 20; display: flex; justify-content: space-between; align-items: center; padding: 1rem clamp(1.25rem,5vw,4rem); border-bottom: 1px solid rgba(96,165,250,.28); background: rgba(5,15,44,.92); backdrop-filter: blur(14px); }
.dh-service__brand { display: inline-flex; align-items: center; gap: .65rem; color: #fff; font-weight: 800; text-decoration: none; }
.dh-service__brand span { display: grid; place-items: center; width: 34px; height: 34px; border-radius: 10px; background: linear-gradient(135deg,#2563eb,#38bdf8 55%,#ff8a2a); }
.dh-service__header nav { display: flex; gap: 1.25rem; }
.dh-service__header nav a { color: #dbeafe; text-decoration: none; }
.dh-service__body { width: min(980px, calc(100% - 2.5rem)); margin: 0 auto; padding: 4rem 0 5rem; }
.dh-service__eyebrow { color: #ff8a2a; letter-spacing: .28em; font-size: .75rem; font-weight: 700; }
.dh-service h1 { margin: .7rem 0 1rem; font-size: clamp(2.2rem,6vw,3.8rem); line-height: 1.1; }
.dh-service__intro { color: #b9d6f7; line-height: 1.85; max-width: 760px; }
.dh-service__form { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 1rem; margin-top: 2rem; padding: 1.5rem; border: 1px solid rgba(96,165,250,.32); border-radius: 20px; background: rgba(13,42,96,.55); }
.dh-service__form label { display: grid; gap: .5rem; color: #dbeafe; font-size: .92rem; font-weight: 650; }
.dh-service__wide, .dh-service__actions, .dh-service__message, .dh-service__hint { grid-column: 1 / -1; }
.dh-service input, .dh-service select, .dh-service textarea { width: 100%; box-sizing: border-box; border: 1px solid rgba(147,197,253,.4); border-radius: 12px; background: rgba(3,10,32,.72); color: #fff; padding: .8rem .9rem; font: inherit; }
.dh-service__actions { display: flex; flex-wrap: wrap; gap: .8rem; }
.dh-service button { border: 0; border-radius: 999px; padding: .85rem 1.4rem; background: linear-gradient(90deg,#2563eb,#ff8a2a); color: #fff; font-weight: 750; cursor: pointer; }
.dh-service__ghost { background: transparent !important; border: 1px solid rgba(147,197,253,.55) !important; color: #dbeafe !important; }
.dh-service__message { margin: 0; color: #6ee7b7; }
.dh-service__hint { margin: 0; color: #fbbf24; line-height: 1.7; }
.dh-service__grid { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 1rem; margin-top: 1.2rem; }
.dh-service__grid article { padding: 1.3rem; border: 1px solid rgba(96,165,250,.28); border-radius: 18px; background: rgba(10,32,78,.5); }
.dh-service__grid p { color: #b9d6f7; line-height: 1.75; }
@media (max-width: 720px) { .dh-service__form, .dh-service__grid { grid-template-columns: 1fr; } }
</style>
