<template>
  <DeployHubIntro />
  <div ref="viewportRef" class="dh-viewport" :class="{ 'dh-viewport--wide': widePreview }" :style="viewportStyle">
    <div ref="canvasRef" class="dh-canvas">
      <main class="dh-home">
        <header class="dh-header">
          <a href="/" class="dh-brand"><span>D</span><strong>DeployHub</strong></a>
          <nav class="dh-header__nav" aria-label="主导航">
            <a href="#business">双业务线</a>
            <a href="#delivery">交付流程</a>
            <a href="#products">产品</a>
            <a href="#faq">FAQ</a>
          </nav>
          <div class="dh-header__account"><PublicNav /></div>
        </header>

        <section class="dh-hero">
          <div class="dh-hero__copy">
            <p class="dh-eyebrow">AI VIDEO WORKFLOW · DEPLOYHUB</p>
            <h1>把爆款结构，<br />变成可批量测试的<br /><em>带货视频变体</em></h1>
            <p class="dh-hero__lead">
              自研 Agent 工作流安装包与标准化制作服务，服务美妆、饰品、日百等带货类目。
              素材进入，Agent 编排，变体产出——不搬运、不去水印、不承诺销量。
            </p>
            <div v-if="localizedNotice" class="dh-notice">
              <span>公告</span>
              <p>{{ localizedNotice }}</p>
              <button type="button" @click="noticeDetailOpen = true">查看全文</button>
            </div>
            <div class="dh-hero__entries">
              <a :href="featuredHref" class="dh-entry dh-entry--primary">
                <small>自己跑工作流</small>
                <strong>Agent 一键安装包</strong>
                <span>¥599 人民币 · 一次付费 · 自动交付</span>
                <b>查看并购买 →</b>
              </a>
              <a href="/service" class="dh-entry">
                <small>交给我们制作</small>
                <strong>视频变体制作服务</strong>
                <span>按套餐报价 · 标准化交付 · 限量接单</span>
                <b>提交制作需求 →</b>
              </a>
            </div>
          </div>
          <DeployHubHeroConsole />
        </section>

        <section class="dh-capabilities" aria-label="核心能力">
          <article><strong>结构拆解</strong><p>拆钩子、节奏、卖点顺序与转化节点</p></article>
          <article><strong>Agent 编排</strong><p>素材、脚本、画面与配音流程自动衔接</p></article>
          <article><strong>批量变体</strong><p>同一产品产出多条可测试版本</p></article>
          <article><strong>自动交付</strong><p>付款后订单页与邮箱同步交付</p></article>
        </section>

        <section id="business" class="dh-section">
          <div class="dh-section__head">
            <p class="dh-eyebrow">TWO BUSINESS LINES</p>
            <h2>两条业务线，按你的产能选</h2>
          </div>
          <div class="dh-business">
            <article class="dh-business__card">
              <p class="dh-business__tag">INSTALL PACKAGE</p>
              <h3>美妆 / 饰品 / 日百带货视频 Agent 一键安装包</h3>
              <p class="dh-price">¥599 <span>人民币 · 一次性</span></p>
              <ul>
                <li>自研带货视频工作流：素材拆解 → 脚本结构 → 批量变体生成</li>
                <li>配置教程：从环境安装到第一条视频产出的完整步骤</li>
                <li>技术支持：安装与配置问题，工作日回复</li>
                <li>付款后自动交付下载链接与安装说明</li>
              </ul>
              <p class="dh-muted">不含第三方付费软件或 API 额度，不含销量保证与定制开发。</p>
              <a :href="featuredHref" class="dh-button">购买安装包</a>
            </article>
            <article class="dh-business__card dh-business__card--service">
              <p class="dh-business__tag">DONE-FOR-YOU SERVICE</p>
              <h3>爆款结构复刻与批量变体制作服务</h3>
              <p class="dh-price">按套餐报价 <span>标准化 · 限量接单</span></p>
              <ul>
                <li>复刻结构、节奏、钩子与卖点表达，不搬运原视频</li>
                <li>固定变体数量、交付时间与修改次数，确认后开工</li>
                <li>适合需要批量测试素材的商家与投放团队</li>
                <li>开工前可全额退款，已交付按完成比例结算</li>
              </ul>
              <p class="dh-muted">不承诺销量、流量或收益；素材权利需由客户确认。</p>
              <a href="/service" class="dh-button dh-button--orange">提交制作需求</a>
            </article>
          </div>
          <div class="dh-table-wrap">
            <table class="dh-table">
              <thead><tr><th>对比</th><th>Agent 安装包</th><th>视频变体制作服务</th></tr></thead>
              <tbody>
                <tr><td>适合谁</td><td>愿意自己跑流程、长期产出的人</td><td>没时间搭建、要现成变体测试的人</td></tr>
                <tr><td>交付</td><td>付款后自动交付安装包与教程</td><td>确认套餐后按期交付成片</td></tr>
                <tr><td>费用</td><td>¥599 人民币一次性</td><td>按变体数量与套餐报价</td></tr>
                <tr><td>支持</td><td>安装与配置技术支持</td><td>固定修改次数内调整</td></tr>
              </tbody>
            </table>
          </div>
        </section>

        <section id="delivery" class="dh-section">
          <div class="dh-section__head">
            <p class="dh-eyebrow">DELIVERY FLOW</p>
            <h2>交付流程</h2>
          </div>
          <div class="dh-tabs" role="tablist" aria-label="交付流程切换">
            <button type="button" role="tab" :aria-selected="deliveryTab === 'install'" :class="{ active: deliveryTab === 'install' }" @click="deliveryTab = 'install'">安装包</button>
            <button type="button" role="tab" :aria-selected="deliveryTab === 'service'" :class="{ active: deliveryTab === 'service' }" @click="deliveryTab = 'service'">制作服务</button>
          </div>
          <ol v-if="deliveryTab === 'install'" class="dh-flow">
            <li><b>01</b><strong>下单付款</strong><p>在产品页确认价格与说明后付款</p></li>
            <li><b>02</b><strong>自动交付</strong><p>订单页与邮箱同步收到下载链接</p></li>
            <li><b>03</b><strong>按教程配置</strong><p>从环境安装到第一条视频产出</p></li>
            <li><b>04</b><strong>技术支持</strong><p>安装与配置问题工作日回复</p></li>
          </ol>
          <ol v-else class="dh-flow">
            <li><b>01</b><strong>提交需求</strong><p>参考视频、产品卖点与已有素材</p></li>
            <li><b>02</b><strong>确认套餐</strong><p>变体数量、交付时间、修改次数</p></li>
            <li><b>03</b><strong>制作变体</strong><p>结构复刻与批量变体产出</p></li>
            <li><b>04</b><strong>交付成片</strong><p>按约定渠道交付并完成修改</p></li>
          </ol>
        </section>

        <section class="dh-section dh-why">
          <div>
            <p class="dh-eyebrow">WHY DEPLOYHUB</p>
            <h2>为什么选择 DeployHub</h2>
            <p>我们卖的是自研工作流、配置教程、技术支持与标准化制作交付，不是账号、不是卡密、不是他人软件的转售。第三方开源组件按其许可证使用。</p>
          </div>
          <div class="dh-why__grid">
            <article><strong>边界清楚</strong><p>包含什么、不包含什么，付款前写明。</p></article>
            <article><strong>交付可查</strong><p>订单页、邮箱与订单查询都能找回交付。</p></article>
            <article><strong>不吹结果</strong><p>工具解决生产效率，选品和投放决定结果。</p></article>
            <article><strong>合规优先</strong><p>只做结构与表达复刻，不碰搬运去水印。</p></article>
          </div>
        </section>

        <section id="products" class="dh-section">
          <div class="dh-section__head dh-products__head">
            <div>
              <p class="dh-eyebrow">PRODUCTS</p>
              <h2>在售产品</h2>
            </div>
            <label class="dh-search">
              <SearchIcon />
              <input v-model="query" type="search" placeholder="搜索产品" aria-label="搜索产品" />
            </label>
          </div>
          <div v-if="topCategories.length" class="dh-categories" aria-label="产品分类">
            <button type="button" :class="{ active: selectedCategory === null }" @click="selectedCategory = null">全部</button>
            <button v-for="category in topCategories" :key="category.id" type="button" :class="{ active: selectedCategory === category.id }" @click="selectedCategory = category.id">
              {{ categoryLabel(category) }}
            </button>
          </div>
          <div v-if="visibleProducts.length" class="dh-products">
            <article v-for="product in visibleProducts" :key="product.id" class="dh-product">
              <a :href="`/product/${product.slug}`">
                <div class="dh-product__cover">
                  <img :src="product.coverImage || defaultProductImage" :alt="productName(product)" />
                  <span>{{ productCategoryName(product) || "产品" }}</span>
                </div>
                <div class="dh-product__body">
                  <h3>{{ productName(product) }}</h3>
                  <p v-if="productSubtitle(product)">{{ productSubtitle(product) }}</p>
                  <div>
                    <small>{{ stockLabel(product) }}</small>
                    <strong>¥{{ product.price }} <span>人民币</span></strong>
                  </div>
                </div>
              </a>
            </article>
          </div>
          <div v-else class="dh-empty">
            <PackageOpenIcon />
            <h3>暂无匹配产品</h3>
            <p>换个关键词，或查看全部产品。</p>
          </div>
        </section>

        <section id="faq" class="dh-section">
          <div class="dh-section__head">
            <p class="dh-eyebrow">FAQ</p>
            <h2>常见问题</h2>
          </div>
          <div class="dh-faq">
            <details><summary>你们卖的是什么？</summary><p>自研软件工作流安装包、配置教程、技术支持，以及标准化的带货视频变体制作服务。不是账号、不是卡密、不是他人软件的转售。</p></details>
            <details><summary>付款后怎么拿到安装包？</summary><p>付款成功后系统自动交付下载链接与安装说明至订单页面，并同步发送至购买时填写的邮箱。交付失败可凭订单号联系客服补发。</p></details>
            <details><summary>能保证卖爆吗？</summary><p>不能，也不承诺。工具与制作解决的是内容生产效率，选品、价格和投放决定最终结果。</p></details>
            <details><summary>制作服务会不会搬运原视频？</summary><p>不会。我们复刻的是结构、节奏、钩子与卖点表达方式，用客户有权使用的素材重新制作，不提供去水印服务。</p></details>
            <details><summary>退款规则是什么？</summary><p>安装包未交付、与描述严重不符或支持后仍无法在声明环境运行可申请退款；制作服务开工前可全额退款。详见<a href="/refund">退款政策</a>。</p></details>
            <details><summary>需要什么环境？</summary><p>以产品页声明为准。不确定是否适配时，先通过客服入口确认再下单。</p></details>
          </div>
        </section>

        <section class="dh-cta">
          <h2>先跑通一条工作流，再谈规模。</h2>
          <p>自己部署选安装包，要现成变体选制作服务。</p>
          <div>
            <a :href="featuredHref" class="dh-button">购买 ¥599 安装包</a>
            <a href="/service" class="dh-button dh-button--orange">提交制作需求</a>
          </div>
        </section>

        <StorefrontFooter />
      </main>
    </div>
  </div>

  <div class="dh-view-toggle" role="group" aria-label="页面版式切换">
    <button type="button" :class="{ active: !widePreview }" @click="widePreview = false">手机版</button>
    <button type="button" :class="{ active: widePreview }" @click="widePreview = true">横版预览</button>
  </div>

  <Dialog :open="noticePopupOpen" @update:open="closeNoticePopup">
    <DialogContent class="max-w-lg">
      <DialogHeader><DialogTitle>{{ messages.storefront.noticeTitle }}</DialogTitle></DialogHeader>
      <p class="whitespace-pre-wrap text-sm leading-6 text-muted-foreground">{{ localizedNotice }}</p>
      <DialogFooter><DialogClose as-child><Button type="button" class="w-full">{{ messages.common.close }}</Button></DialogClose></DialogFooter>
    </DialogContent>
  </Dialog>
  <Dialog v-model:open="noticeDetailOpen">
    <DialogContent class="max-w-lg">
      <DialogHeader><DialogTitle>{{ messages.storefront.noticeTitle }}</DialogTitle></DialogHeader>
      <p class="max-h-[60vh] overflow-y-auto whitespace-pre-wrap text-sm leading-6 text-muted-foreground">{{ localizedNotice }}</p>
      <DialogFooter><DialogClose as-child><Button type="button" class="w-full">{{ messages.common.close }}</Button></DialogClose></DialogFooter>
    </DialogContent>
  </Dialog>
</template>

<script lang="ts" setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from "vue";
import { PackageOpenIcon, SearchIcon } from "@lucide/vue";
import defaultProductImage from "@/assets/product_img.jpg?url";
import { useData } from "vike-vue/useData";
import { usePageContext } from "vike-vue/usePageContext";
import DeployHubHeroConsole from "@/components/storefront/DeployHubHeroConsole.vue";
import DeployHubIntro from "@/components/storefront/DeployHubIntro.vue";
import PublicNav from "@/components/storefront/PublicNav.vue";
import StorefrontFooter from "@/components/storefront/StorefrontFooter.vue";
import { Button } from "@/components/ui/button";
import { Dialog, DialogClose, DialogContent, DialogFooter, DialogHeader, DialogTitle } from "@/components/ui/dialog";
import type { Data } from "./+data.server";
import { useStorefrontPreferences } from "@/lib/storefront-preferences";
import { pickLocalizedOptionalText, pickLocalizedText, type LocalizedNullableText } from "@/lib/i18n/localized-text";
import { readCookieValue } from "@/lib/i18n/locale";
import { noticeVersion } from "@/lib/notice-version";
import { hasShownNoticePopupThisLoad, markNoticePopupShownThisLoad } from "@/lib/notice-popup-session";
import { categoryScopeIds } from "@/lib/category-hierarchy";

type Product = Data["products"][number];
type Category = Data["categories"][number];
type Site = {
  name: string;
  subtitle: LocalizedNullableText;
  logo: string | null;
  notice: LocalizedNullableText;
  noticePopupMode: "off" | "once" | "always";
  footerText: LocalizedNullableText;
};

const data = useData<Data>();
const pageContext = usePageContext() as unknown as { site: Site };
const site = pageContext.site;
const { messages, t, locale } = useStorefrontPreferences();
const selectedCategory = ref<number | null>(null);
const topCategories = computed(() => data.categories.filter((item) => item.parentId === null));
const categoryScope = computed<Set<number> | null>(() => (selectedCategory.value === null ? null : new Set(categoryScopeIds(data.categories, selectedCategory.value))));
const query = ref("");
const localizedNotice = computed(() => (site.notice ? pickLocalizedText(site.notice, locale.value) : ""));
const noticePopupMode = site.noticePopupMode;
const noticeCookieName = "storefront-notice-seen";
const noticePopupOpen = ref(false);
const noticeDetailOpen = ref(false);
const deliveryTab = ref<"install" | "service">("install");

function productName(product: Product) { return pickLocalizedText(product.name, locale.value); }
function productSubtitle(product: Product) { return product.subtitle ? pickLocalizedOptionalText(product.subtitle, locale.value) : null; }
function productCategoryName(product: Product) { return product.categoryName ? pickLocalizedOptionalText(product.categoryName, locale.value) : null; }
function categoryLabel(category: Category) { return pickLocalizedText(category.name, locale.value); }

const featuredProduct = computed(() => data.products.find((product) => product.priceMinor === 59900)
  ?? data.products.find((product) => /agent|带货/i.test(productName(product)))
  ?? data.products[0]
  ?? null);
const featuredHref = computed(() => (featuredProduct.value ? `/product/${featuredProduct.value.slug}` : "#products"));

const visibleProducts = computed(() => {
  const keyword = query.value.trim().toLowerCase();
  return data.products.filter((product) =>
    (categoryScope.value === null || (product.categoryId !== null && categoryScope.value.has(product.categoryId)))
    && (!keyword || productName(product).toLowerCase().includes(keyword) || (productSubtitle(product) ?? "").toLowerCase().includes(keyword)),
  );
});
function stockLabel(product: Product) {
  if (product.availableStock === null) return messages.value.storefront.stockAvailable;
  return product.availableStock > 0
    ? t(messages.value.storefront.stockCount, { count: product.availableStock })
    : messages.value.storefront.outOfStock;
}

function writeNoticeSeen() {
  const text = localizedNotice.value.trim();
  if (!text || typeof document === "undefined") return;
  const secure = window.location.protocol === "https:" ? "; secure" : "";
  document.cookie = `${noticeCookieName}=${noticeVersion(text)}; path=/; max-age=31536000; samesite=lax${secure}`;
}
function closeNoticePopup(open: boolean) {
  noticePopupOpen.value = open;
  if (!open && noticePopupMode === "once") writeNoticeSeen();
}

// Mobile wide-preview: render the 1440px desktop canvas scaled to fit.
const widePreview = ref(false);
const viewportRef = ref<HTMLElement | null>(null);
const canvasRef = ref<HTMLElement | null>(null);
const viewportHeight = ref<number | null>(null);
let resizeObserver: ResizeObserver | null = null;

const viewportStyle = computed(() => (widePreview.value && viewportHeight.value
  ? { height: `${viewportHeight.value}px` }
  : undefined));

function syncWideScale() {
  const viewport = viewportRef.value;
  const canvas = canvasRef.value;
  if (!viewport || !canvas) return;
  if (!widePreview.value || window.innerWidth > 1020) {
    canvas.style.transform = "";
    viewportHeight.value = null;
    return;
  }
  const scale = viewport.clientWidth / 1440;
  canvas.style.transform = `scale(${scale})`;
  viewportHeight.value = Math.ceil(canvas.offsetHeight * scale);
}

watch(widePreview, async () => {
  await nextTick();
  syncWideScale();
  window.scrollTo({ top: 0 });
});

onMounted(() => {
  const text = localizedNotice.value.trim();
  if (noticePopupMode !== "off" && text) {
    if (noticePopupMode === "always") {
      if (!hasShownNoticePopupThisLoad()) {
        markNoticePopupShownThisLoad();
        noticePopupOpen.value = true;
      }
    } else if (readCookieValue(document.cookie, noticeCookieName) !== noticeVersion(text)) {
      noticePopupOpen.value = true;
    }
  }
  window.addEventListener("resize", syncWideScale);
  if (canvasRef.value && typeof ResizeObserver !== "undefined") {
    resizeObserver = new ResizeObserver(() => syncWideScale());
    resizeObserver.observe(canvasRef.value);
  }
});
onBeforeUnmount(() => {
  window.removeEventListener("resize", syncWideScale);
  resizeObserver?.disconnect();
});
</script>

<style scoped>
.dh-viewport { overflow-x: clip; background: #050f2c; }
.dh-canvas { container-type: inline-size; transform-origin: top left; }
.dh-viewport--wide .dh-canvas { width: 1440px; }
.dh-home {
  min-height: 100vh; color: #eaf4ff;
  background:
    radial-gradient(circle at 12% 0%, rgba(37,99,235,.34), transparent 34rem),
    radial-gradient(circle at 88% 8%, rgba(255,138,42,.16), transparent 30rem),
    linear-gradient(180deg, #071638 0%, #050f2c 42%, #030a20 100%);
  font-family: Inter, "PingFang SC", "Microsoft YaHei", system-ui, sans-serif;
}
.dh-header {
  position: sticky; top: 0; z-index: 50;
  display: flex; align-items: center; gap: 2rem;
  width: min(1680px, calc(100% - 3rem)); margin: 0 auto; padding: 1rem 0;
  border-bottom: 1px solid rgba(96,165,250,.24);
  background: rgba(5,15,44,.88); backdrop-filter: blur(16px);
}
.dh-brand { display: inline-flex; align-items: center; gap: .7rem; color: #fff; font-size: 1.3rem; text-decoration: none; }
.dh-brand span { display: grid; place-items: center; width: 40px; height: 40px; border-radius: 12px; font-weight: 850; background: linear-gradient(135deg,#2563eb,#38bdf8 55%,#ff8a2a); box-shadow: 0 0 28px rgba(56,189,248,.45); }
.dh-header__nav { display: flex; gap: 1.6rem; margin-left: auto; }
.dh-header__nav a { color: #c9def8; text-decoration: none; font-weight: 600; }
.dh-header__nav a:hover { color: #ff8a2a; }
.dh-header__account { padding: .25rem .4rem; border-radius: 999px; background: rgba(255,255,255,.96); color: #0f172a; }
.dh-hero {
  width: min(1680px, calc(100% - 3rem)); margin: 0 auto;
  display: grid; grid-template-columns: minmax(0,1.02fr) minmax(0,.98fr); gap: clamp(2rem,4vw,4.5rem);
  align-items: center; padding: clamp(3rem,7vw,6.5rem) 0 4rem;
}
.dh-eyebrow { margin: 0 0 1rem; color: #ff8a2a; font-size: .78rem; font-weight: 800; letter-spacing: .3em; }
.dh-hero h1 { margin: 0; font-size: clamp(2.7rem,5.2vw,5.4rem); line-height: 1.08; letter-spacing: -.02em; }
.dh-hero h1 em { font-style: normal; background: linear-gradient(90deg,#38bdf8,#ff8a2a); -webkit-background-clip: text; background-clip: text; color: transparent; }
.dh-hero__lead { max-width: 680px; margin: 1.6rem 0 0; color: #b9d6f7; font-size: 1.08rem; line-height: 1.85; }
.dh-notice { display: flex; align-items: center; gap: .8rem; margin-top: 1.4rem; padding: .8rem 1rem; border: 1px solid rgba(251,191,36,.45); border-radius: 14px; background: rgba(120,72,0,.22); }
.dh-notice span { flex-shrink: 0; padding: .2rem .55rem; border-radius: 999px; background: #f59e0b; color: #111827; font-size: .75rem; font-weight: 800; }
.dh-notice p { margin: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: #fde68a; }
.dh-notice button { flex-shrink: 0; border: 0; background: transparent; color: #fff; text-decoration: underline; cursor: pointer; }
.dh-hero__entries { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 1rem; margin-top: 2rem; }
.dh-entry {
  display: grid; gap: .45rem; padding: 1.35rem; border-radius: 20px; text-decoration: none; color: #eaf4ff;
  border: 1px solid rgba(96,165,250,.42); background: rgba(13,42,96,.58);
  transition: transform .25s ease, border-color .25s ease, box-shadow .25s ease;
}
.dh-entry:hover { transform: translateY(-4px) rotateX(2deg); border-color: #ff8a2a; box-shadow: 0 24px 54px rgba(2,8,32,.5); }
.dh-entry--primary { background: linear-gradient(145deg, rgba(37,99,235,.85), rgba(8,47,120,.9)); }
.dh-entry small { color: #7dd3fc; letter-spacing: .16em; font-weight: 700; }
.dh-entry strong { font-size: 1.35rem; }
.dh-entry span { color: #b9d6f7; }
.dh-entry b { margin-top: .5rem; color: #fdba74; }
.dh-capabilities {
  width: min(1680px, calc(100% - 3rem)); margin: 0 auto;
  display: grid; grid-template-columns: repeat(4,minmax(0,1fr));
  border: 1px solid rgba(96,165,250,.3); border-radius: 22px; overflow: hidden; background: rgba(10,32,78,.5);
}
.dh-capabilities article { padding: 1.6rem; border-right: 1px solid rgba(96,165,250,.22); }
.dh-capabilities article:last-child { border-right: 0; }
.dh-capabilities strong { font-size: 1.12rem; }
.dh-capabilities p { margin: .55rem 0 0; color: #9fc7f5; line-height: 1.7; }
.dh-section { width: min(1680px, calc(100% - 3rem)); margin: 0 auto; padding: 5rem 0 0; }
.dh-section__head h2, .dh-why h2 { margin: 0; font-size: clamp(2rem,3.6vw,3.2rem); line-height: 1.15; }
.dh-business { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 1.4rem; margin-top: 2.2rem; }
.dh-business__card { padding: clamp(1.6rem,3vw,2.6rem); border-radius: 26px; border: 1px solid rgba(96,165,250,.4); background: linear-gradient(155deg, rgba(16,52,128,.82), rgba(7,24,64,.92)); }
.dh-business__card--service { border-color: rgba(255,138,42,.55); background: linear-gradient(155deg, rgba(96,48,8,.55), rgba(7,24,64,.94)); }
.dh-business__tag { margin: 0; color: #7dd3fc; font-size: .72rem; font-weight: 800; letter-spacing: .26em; }
.dh-business__card--service .dh-business__tag { color: #fdba74; }
.dh-business__card h3 { margin: 1rem 0; font-size: clamp(1.5rem,2.4vw,2.1rem); line-height: 1.3; }
.dh-price { margin: 0 0 1.4rem; font-size: 2rem; font-weight: 850; }
.dh-price span { font-size: .92rem; color: #9fc7f5; font-weight: 600; }
.dh-business__card ul { margin: 0; padding-left: 1.25rem; color: #c9def8; line-height: 1.95; }
.dh-muted { color: #8fb4dd; line-height: 1.7; }
.dh-button { display: inline-block; margin-top: 1rem; padding: .9rem 1.6rem; border-radius: 999px; background: linear-gradient(90deg,#2563eb,#38bdf8); color: #fff; font-weight: 800; text-decoration: none; box-shadow: 0 16px 36px rgba(37,99,235,.35); }
.dh-button--orange { background: linear-gradient(90deg,#f97316,#ff8a2a); box-shadow: 0 16px 36px rgba(249,115,22,.3); }
.dh-table-wrap { margin-top: 1.4rem; overflow-x: auto; border: 1px solid rgba(96,165,250,.3); border-radius: 20px; }
.dh-table { width: 100%; min-width: 760px; border-collapse: collapse; background: rgba(10,32,78,.45); }
.dh-table th, .dh-table td { padding: 1rem 1.2rem; text-align: left; border-bottom: 1px solid rgba(96,165,250,.18); color: #c9def8; }
.dh-table th { color: #fff; background: rgba(37,99,235,.28); }
.dh-table td:first-child { color: #7dd3fc; font-weight: 750; white-space: nowrap; }
.dh-tabs { display: inline-flex; gap: .4rem; margin-top: 2rem; padding: .4rem; border-radius: 999px; border: 1px solid rgba(96,165,250,.35); background: rgba(10,32,78,.6); }
.dh-tabs button { border: 0; border-radius: 999px; padding: .7rem 1.5rem; background: transparent; color: #b9d6f7; font-weight: 750; cursor: pointer; }
.dh-tabs button.active { background: linear-gradient(90deg,#2563eb,#ff8a2a); color: #fff; }
.dh-flow { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 1rem; margin: 1.4rem 0 0; padding: 0; list-style: none; }
.dh-flow li { position: relative; padding: 1.6rem; border-radius: 20px; border: 1px solid rgba(96,165,250,.3); background: rgba(10,32,78,.5); }
.dh-flow b { color: #ff8a2a; letter-spacing: .2em; }
.dh-flow strong { display: block; margin: .8rem 0 .5rem; font-size: 1.15rem; }
.dh-flow p { margin: 0; color: #9fc7f5; line-height: 1.7; }
.dh-why { display: grid; grid-template-columns: minmax(0,.9fr) minmax(0,1.1fr); gap: 3rem; align-items: start; }
.dh-why > div > p:last-child { color: #b9d6f7; line-height: 1.9; }
.dh-why__grid { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 1rem; }
.dh-why__grid article { padding: 1.4rem; border-radius: 18px; border: 1px solid rgba(96,165,250,.28); background: rgba(10,32,78,.45); }
.dh-why__grid p { color: #9fc7f5; line-height: 1.7; }
.dh-products__head { display: flex; align-items: end; justify-content: space-between; gap: 2rem; }
.dh-search { display: flex; align-items: center; gap: .6rem; width: min(380px,100%); padding: .8rem 1rem; border-radius: 999px; border: 1px solid rgba(96,165,250,.4); background: rgba(3,10,32,.65); color: #7dd3fc; }
.dh-search input { width: 100%; border: 0; outline: 0; background: transparent; color: #fff; font: inherit; }
.dh-search input::placeholder { color: #7d9cc4; }
.dh-categories { display: flex; flex-wrap: wrap; gap: .6rem; margin-top: 1.4rem; }
.dh-categories button { border: 1px solid rgba(96,165,250,.4); border-radius: 999px; padding: .55rem 1.1rem; background: transparent; color: #c9def8; cursor: pointer; font-weight: 650; }
.dh-categories button.active { background: #2563eb; color: #fff; border-color: #2563eb; }
.dh-products { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 1.2rem; margin-top: 1.6rem; }
.dh-product { overflow: hidden; border-radius: 20px; border: 1px solid rgba(96,165,250,.32); background: rgba(10,32,78,.55); transition: transform .25s ease, border-color .25s ease; }
.dh-product:hover { transform: translateY(-5px); border-color: #ff8a2a; }
.dh-product a { color: inherit; text-decoration: none; }
.dh-product__cover { position: relative; aspect-ratio: 4/3; overflow: hidden; background: #0a2050; }
.dh-product__cover img { width: 100%; height: 100%; object-fit: cover; }
.dh-product__cover span { position: absolute; left: .8rem; top: .8rem; padding: .3rem .65rem; border-radius: 999px; background: rgba(3,10,32,.78); color: #bfdbfe; font-size: .75rem; }
.dh-product__body { padding: 1.2rem; }
.dh-product__body h3 { margin: 0; line-height: 1.45; }
.dh-product__body p { color: #9fc7f5; }
.dh-product__body div { display: flex; align-items: end; justify-content: space-between; gap: 1rem; margin-top: 1rem; }
.dh-product__body small { color: #8fb4dd; }
.dh-product__body strong { font-size: 1.35rem; white-space: nowrap; }
.dh-product__body strong span { font-size: .78rem; color: #9fc7f5; }
.dh-empty { margin-top: 1.6rem; padding: 4rem 1.5rem; text-align: center; border: 1px dashed rgba(96,165,250,.45); border-radius: 20px; color: #9fc7f5; }
.dh-empty svg { width: 36px; height: 36px; margin: 0 auto; }
.dh-faq { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 1rem; margin-top: 2rem; }
.dh-faq details { padding: 1.3rem 1.5rem; border-radius: 18px; border: 1px solid rgba(96,165,250,.3); background: rgba(10,32,78,.48); }
.dh-faq summary { cursor: pointer; font-weight: 750; }
.dh-faq p { color: #b9d6f7; line-height: 1.8; }
.dh-faq a { color: #7dd3fc; }
.dh-cta { width: min(1680px, calc(100% - 3rem)); margin: 5rem auto; padding: clamp(2.2rem,5vw,4rem); text-align: center; border-radius: 28px; border: 1px solid rgba(255,138,42,.5); background: radial-gradient(circle at 50% 0%, rgba(255,138,42,.24), transparent 55%), linear-gradient(150deg, rgba(37,99,235,.75), rgba(7,24,64,.95)); }
.dh-cta h2 { margin: 0; font-size: clamp(2rem,4vw,3.4rem); }
.dh-cta p { color: #c9def8; }
.dh-cta div { display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; }
.dh-view-toggle { display: none; }
@media (max-width: 1020px) {
  .dh-view-toggle {
    position: fixed; left: 50%; bottom: max(1rem, env(safe-area-inset-bottom)); z-index: 90;
    transform: translateX(-50%); display: flex; gap: .3rem; padding: .35rem;
    border-radius: 999px; border: 1px solid rgba(147,197,253,.55);
    background: rgba(3,10,32,.92); backdrop-filter: blur(12px); box-shadow: 0 18px 44px rgba(0,0,0,.45);
  }
  .dh-view-toggle button { border: 0; border-radius: 999px; padding: .65rem 1.15rem; background: transparent; color: #b9d6f7; font-weight: 750; cursor: pointer; }
  .dh-view-toggle button.active { background: linear-gradient(90deg,#2563eb,#ff8a2a); color: #fff; }
}
@container (max-width: 1180px) {
  .dh-hero { grid-template-columns: 1fr; }
  .dh-products { grid-template-columns: repeat(3,minmax(0,1fr)); }
  .dh-flow { grid-template-columns: repeat(2,minmax(0,1fr)); }
}
@container (max-width: 820px) {
  .dh-header { width: calc(100% - 2rem); gap: 1rem; }
  .dh-header__nav { display: none; }
  .dh-header__account { margin-left: auto; }
  .dh-hero, .dh-capabilities, .dh-section, .dh-cta { width: calc(100% - 2rem); }
  .dh-hero__entries, .dh-business, .dh-why, .dh-faq { grid-template-columns: 1fr; }
  .dh-capabilities { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .dh-capabilities article { border-bottom: 1px solid rgba(96,165,250,.22); }
  .dh-products { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .dh-products__head { align-items: stretch; flex-direction: column; }
}
@container (max-width: 560px) {
  .dh-hero { padding-top: 2.4rem; }
  .dh-hero h1 { font-size: 2.55rem; }
  .dh-capabilities, .dh-flow, .dh-why__grid, .dh-products { grid-template-columns: 1fr; }
  .dh-brand strong { font-size: 1.05rem; }
}
@media (prefers-reduced-motion: reduce) {
  .dh-entry, .dh-product { transition: none; }
  .dh-entry:hover, .dh-product:hover { transform: none; }
}
</style>
