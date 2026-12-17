<template>
  <PolicyPage title="隐私政策" intro="我们只收集完成订单、交付与售后支持所必需的信息。" :sections="sections" />
</template>
<script setup lang="ts">
import PolicyPage from "@/components/storefront/PolicyPage.vue";
const sections = [
  { heading: "收集的信息", items: [
    "完成订单所必需的信息，包括邮箱、订单信息与支付状态。",
    "支付由支付机构处理，本站不存储银行卡号等支付凭证。",
  ] },
  { heading: "使用方式", items: [
    "邮箱仅用于数字产品交付、订单通知与售后支持，不出售给第三方。",
    "制作服务提交的素材仅用于完成对应订单的制作与交付。",
  ] },
  { heading: "你的权利", items: [
    "你可通过客服邮箱申请查询、更正或删除个人信息，法律法规另有规定的除外。",
  ] },
];
</script>
