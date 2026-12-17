<template>
  <main class="dh-policy">
    <header class="dh-policy__header">
      <a href="/" class="dh-policy__brand"><span>D</span>DeployHub</a>
      <nav>
        <a href="/order">订单查询</a>
        <a href="/login">登录</a>
      </nav>
    </header>
    <article class="dh-policy__body">
      <p class="dh-policy__eyebrow">DEPLOYHUB POLICY</p>
      <h1>{{ title }}</h1>
      <p class="dh-policy__intro">{{ intro }}</p>
      <section v-for="section in sections" :key="section.heading">
        <h2>{{ section.heading }}</h2>
        <ul>
          <li v-for="item in section.items" :key="item">{{ item }}</li>
        </ul>
      </section>
      <aside class="dh-policy__contact">
        <h2>联系与主体信息</h2>
        <p>运营主体：[新香港公司法定名称待填]</p>
        <p>注册地址：[香港注册地址待填]</p>
        <p v-if="supportEmail">客服邮箱：<a :href="`mailto:${supportEmail}`">{{ supportEmail }}</a>（工作日回复）</p>
        <p v-else>客服邮箱：[客服邮箱待配置]。配置完成前，请通过站内客服入口联系。</p>
        <p>本站所有价格均为人民币（CNY）。</p>
      </aside>
      <nav class="dh-policy__links" aria-label="政策页面">
        <a href="/terms">服务条款</a>
        <a href="/privacy">隐私政策</a>
        <a href="/refund">退款政策</a>
        <a href="/delivery">交付说明</a>
        <a href="/">返回首页</a>
      </nav>
    </article>
    <StorefrontFooter />
  </main>
</template>

<script setup lang="ts">
import { computed } from "vue";
import { usePageContext } from "vike-vue/usePageContext";
import StorefrontFooter from "@/components/storefront/StorefrontFooter.vue";
import { useStorefrontPreferences } from "@/lib/storefront-preferences";
import { pickLocalizedText, type LocalizedText } from "@/lib/i18n/localized-text";

defineProps<{
  title: string;
  intro: string;
  sections: Array<{ heading: string; items: string[] }>;
}>();

const pageContext = usePageContext() as unknown as { site: { supportContact: LocalizedText } };
const { locale } = useStorefrontPreferences();
const supportEmail = computed(() => {
  const text = pickLocalizedText(pageContext.site.supportContact, locale.value);
  return text.match(/[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/i)?.[0] ?? null;
});
</script>

<style scoped>
.dh-policy { min-height: 100vh; background: #050f2c; color: #eaf4ff; }
.dh-policy__header {
  position: sticky; top: 0; z-index: 20;
  display: flex; align-items: center; justify-content: space-between;
  padding: 1rem clamp(1.25rem, 5vw, 4rem);
  border-bottom: 1px solid rgba(96, 165, 250, 0.28);
  background: rgba(5, 15, 44, 0.92); backdrop-filter: blur(14px);
}
.dh-policy__brand { display: inline-flex; align-items: center; gap: 0.65rem; color: #fff; font-weight: 800; text-decoration: none; }
.dh-policy__brand span { display: grid; place-items: center; width: 34px; height: 34px; border-radius: 10px; background: linear-gradient(135deg, #2563eb, #38bdf8 55%, #ff8a2a); }
.dh-policy__header nav { display: flex; gap: 1.25rem; }
.dh-policy a { color: #7dd3fc; }
.dh-policy__header nav a { color: #dbeafe; text-decoration: none; }
.dh-policy__body { width: min(880px, calc(100% - 2.5rem)); margin: 0 auto; padding: 4rem 0 5rem; }
.dh-policy__eyebrow { color: #ff8a2a; letter-spacing: 0.28em; font-size: 0.75rem; font-weight: 700; }
.dh-policy h1 { margin: 0.7rem 0 1rem; font-size: clamp(2.2rem, 6vw, 3.6rem); line-height: 1.08; }
.dh-policy__intro { color: #b9d6f7; font-size: 1.05rem; line-height: 1.8; }
.dh-policy section, .dh-policy__contact {
  margin-top: 1.4rem; padding: 1.5rem;
  border: 1px solid rgba(96, 165, 250, 0.3); border-radius: 18px;
  background: rgba(13, 42, 96, 0.55);
}
.dh-policy h2 { margin: 0 0 0.9rem; font-size: 1.2rem; }
.dh-policy ul { margin: 0; padding-left: 1.25rem; color: #c9def8; line-height: 1.85; }
.dh-policy__contact p { margin: 0.45rem 0; color: #c9def8; line-height: 1.7; }
.dh-policy__links { display: flex; flex-wrap: wrap; gap: 1rem; margin-top: 2rem; }
</style>
