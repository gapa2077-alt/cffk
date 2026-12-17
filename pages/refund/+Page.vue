<template>
  <PolicyPage title="退款政策" intro="数字产品与制作服务的退款规则如下，审核通过后原路退回，处理时间以支付渠道为准。" :sections="sections" />
</template>
<script setup lang="ts">
import PolicyPage from "@/components/storefront/PolicyPage.vue";
const sections = [
  { heading: "安装包", items: [
    "数字产品一经交付（下载链接已生成），原则上不支持无理由退款。",
    "以下情形可申请全额退款：付款后系统未交付且客服核实属实；安装包与页面描述严重不符；经客服支持仍无法在页面声明的环境中运行。",
    "退款申请请在付款后 7 天内发送至客服邮箱并附订单号。",
  ] },
  { heading: "视频制作服务", items: [
    "制作服务在开工前可全额退款。",
    "已交付成片的，按已完成比例结算；具体套餐的修改次数与交付范围以订单确认内容为准。",
  ] },
];
</script>
