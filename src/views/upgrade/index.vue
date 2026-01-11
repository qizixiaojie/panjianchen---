<template>
  <div class="upgrade-page">
    <!-- 顶部标题 -->
    <div class="header">
      <span class="title">应用升级</span>
    </div>

    <!-- Tabs 导航栏 -->
    <div class="tab-header">
      <div
        v-for="tab in tabs"
        :key="tab.key"
        @click="activeTab = tab.key"
        :class="{ 'tab-active': activeTab === tab.key }"
      >
        {{ tab.label }}
      </div>
    </div>

    <!-- 动态组件渲染 + keep-alive缓存状态 -->
    <keep-alive>
      <component :is="currentComponent"></component>
    </keep-alive>
  </div>
</template>

<script>
// ✅✅✅ 修正核心错误：所有import导入 必须写在 export default 外面、script最顶部
import TabTrade from "./trade.vue";
import TabRisk from "./risk.vue";
import TabBankFuture from "./bank.vue";
import TabSettle from "./settle.vue";

export default {
  name: "UpgradePage",
  // ✅ 注册子组件
  components: {
    TabTrade,
    TabRisk,
    TabBankFuture,
    TabSettle,
  },
  data() {
    return {
      // 默认选中交易tab
      activeTab: "trade",
      tabs: [
        { key: "trade", label: "交易", component: "TabTrade" },
        { key: "risk", label: "风控", component: "TabRisk" },
        { key: "bankFuture", label: "银期", component: "TabBankFuture" },
        { key: "settle", label: "结算", component: "TabSettle" },
      ],
    };
  },
  computed: {
    // 根据选中的tab匹配对应组件
    currentComponent() {
      return this.tabs.find((item) => item.key === this.activeTab).component;
    },
  },
};
</script>

<style scoped>
.upgrade-page {
  font-family: Arial, sans-serif;
  background: #f5f7fa;
  height: 100vh;
}

/* 顶部 */
.header {
  background: #1f5fbf;
  color: #fff;
  padding: 10px 20px;
}
.title {
  font-size: 16px;
}

/* Tab导航栏样式 - 匹配绑定的class名，选中高亮生效 */
.tab-header {
  display: flex;
  background: #fff;
  border-bottom: 1px solid #ddd;
}
.tab-header > div {
  padding: 10px 20px;
  cursor: pointer;
  color: #666;
}
.tab-active {
  color: #1f5fbf;
  border-bottom: 2px solid #1f5fbf;
}

/* 步骤条+日志面板 所有样式完整保留，无修改 */
.step-item {  
  display: flex;
  margin-bottom: 20px;
}
.step-left {
  width: 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.circle {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: #ccc;
  color: #fff;
  font-size: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.circle.success {
  background: #52c41a;
}
.circle.fail {
  background: #ff4d4f;
}
.circle.pending {
  background: #ccc;
}
.line {
  width: 2px;
  flex: 1;
  background: #ddd;
  margin-top: 4px;
}
.step-content {
  flex: 1;
  display: flex;
  justify-content: space-between;
  padding-left: 10px;
}
.step-status.success {
  color: #52c41a;
}
.step-status.fail {
  color: #ff4d4f;
}
.step-status.pending {
  color: #999;
}
.log-title {
  padding: 10px;
  border-bottom: 1px solid #ddd;
  font-weight: bold;
}
.log-body {
  flex: 1;
  padding: 10px;
  overflow-y: auto;
  background: #000;
  color: #f5222d;
  font-size: 12px;
}
pre {
  margin: 0 0 6px;
  white-space: pre-wrap;
}
</style>
