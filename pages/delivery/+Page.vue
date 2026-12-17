<template>
  <PolicyPage title="交付说明" intro="本站为数字产品与线上服务，无实物发货。付款成功后按以下方式交付。" :sections="sections" />
</template>
<script setup lang="ts">
import PolicyPage from "@/components/storefront/PolicyPage.vue";
const sections = [
  { heading: "安装包交付", items: [
    "付款成功后，系统自动交付下载链接与安装说明至订单页面，并同步发送至购买时填写的邮箱。",
    "如自动交付失败，请凭订单号联系客服，我们将在工作日内核实并补发。",
    "第三方付费软件或 API 额度不包含在安装包内；如需使用，教程中会列明官方渠道与大致成本。",
  ] },
  { heading: "制作服务交付", items: [
    "制作服务按确认的套餐范围、素材要求与交付时间执行，成片通过订单约定渠道交付。",
    "客户需确保提交素材有权使用；因素材权利问题产生的后果由提交方承担。",
  ] },
];
</script>
