<template>
  <footer class="dh-footer">
    <div class="dh-footer__inner">
      <div class="dh-footer__brand">
        <a href="/" class="dh-footer__logo"><span>D</span>DeployHub</a>
        <p>自研带货视频工作流安装包、配置教程、技术支持与标准化视频变体制作服务。</p>
        <p class="dh-footer__legal">
          运营主体：[新香港公司法定名称待填]<br />
          注册地址：[香港注册地址待填]<br />
          客服邮箱：<template v-if="supportEmail"><a :href="`mailto:${supportEmail}`">{{ supportEmail }}</a></template><template v-else>[客服邮箱待配置]</template>
          · 所有价格均为人民币（CNY）
        </p>
        <p v-if="footerText" class="dh-footer__note">{{ footerText }}</p>
      </div>
      <nav class="dh-footer__col" aria-label="业务">
        <h3>业务</h3>
        <a href="/#products">Agent 安装包</a>
        <a href="/service">视频变体制作服务</a>
        <a href="/order">订单查询</a>
        <a href="/login">登录</a>
      </nav>
      <nav class="dh-footer__col" aria-label="政策">
        <h3>政策</h3>
        <a href="/terms">服务条款</a>
        <a href="/privacy">隐私政策</a>
        <a href="/refund">退款政策</a>
        <a href="/delivery">交付说明</a>
      </nav>
      <div class="dh-footer__col">
        <h3>客服</h3>
        <template v-if="supportContacts.length">
          <a v-for="contact in supportContacts" :key="`${contact.label}-${contact.href}`" :href="contact.href" target="_blank" rel="noopener noreferrer">{{ contact.label }}</a>
        </template>
        <span v-else>客服入口待配置</span>
      </div>
    </div>
  </footer>
</template>

<script lang="ts" setup>
import { computed } from "vue";
import { usePageContext } from "vike-vue/usePageContext";
import { useStorefrontPreferences } from "@/lib/storefront-preferences";
import { pickLocalizedText, type LocalizedText } from "@/lib/i18n/localized-text";

type Site = { supportContact: LocalizedText; footerText: LocalizedText };
type SupportContact = { label: string; href: string };

const pageContext = usePageContext() as unknown as { site: Site };
const site = pageContext.site;
const { locale } = useStorefrontPreferences();
const footerText = computed(() => pickLocalizedText(site.footerText, locale.value)
  .replace(/©\s*(\d{4})\s*CFFK\s*基于\s*GitHub\s*开源/g, "© $1 DeployHub"));
const supportEmail = computed(() => pickLocalizedText(site.supportContact, locale.value)
  .match(/[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/i)?.[0] ?? null);
const supportContacts = computed<SupportContact[]>(() => pickLocalizedText(site.supportContact, locale.value)
  .split("\n")
  .map((line) => line.trim())
  .filter(Boolean)
  .map((line) => {
    const separatorIndex = line.indexOf("|");
    const label = separatorIndex >= 0 ? line.slice(0, separatorIndex).trim() : line;
    const address = separatorIndex >= 0 ? line.slice(separatorIndex + 1).trim() : line;
    if (!label || !address) return null;
    return { label, href: address.includes(":") ? address : `mailto:${address}` };
  })
  .filter((contact): contact is SupportContact => contact !== null));
</script>

<style scoped>
.dh-footer { border-top: 1px solid rgba(96,165,250,.28); background: #030a20; color: #b9d6f7; }
.dh-footer__inner {
  width: min(1680px, calc(100% - 3rem)); margin: 0 auto; padding: 3.5rem 0;
  display: grid; grid-template-columns: minmax(280px,2fr) repeat(3,minmax(140px,1fr)); gap: 2.5rem;
}
.dh-footer__logo { display: inline-flex; align-items: center; gap: .65rem; color: #fff; font-size: 1.25rem; font-weight: 850; text-decoration: none; }
.dh-footer__logo span { display: grid; place-items: center; width: 36px; height: 36px; border-radius: 11px; background: linear-gradient(135deg,#2563eb,#38bdf8 55%,#ff8a2a); }
.dh-footer p { line-height: 1.75; }
.dh-footer__legal { color: #8fb4dd; font-size: .9rem; }
.dh-footer__note { color: #7d9cc4; font-size: .86rem; white-space: pre-wrap; }
.dh-footer__col { display: flex; flex-direction: column; gap: .75rem; }
.dh-footer__col h3 { margin: 0 0 .35rem; color: #fff; font-size: .95rem; letter-spacing: .12em; }
.dh-footer a { color: #b9d6f7; text-decoration: none; }
.dh-footer a:hover { color: #ff8a2a; }
@media (max-width: 900px) { .dh-footer__inner { grid-template-columns: 1fr 1fr; } }
@media (max-width: 560px) { .dh-footer__inner { grid-template-columns: 1fr; width: calc(100% - 2.5rem); } }
</style>
