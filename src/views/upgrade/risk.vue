<template>
  <div class="content">
    <div class="steps">
      <div v-for="(step, index) in steps" :key="index" class="step-item">
        <div class="step-left">
          <div class="circle" :class="step.status">
            <span v-if="step.status === 'success'">✓</span>
            <span v-else-if="step.status === 'fail'">✕</span>
            <span v-else>{{ index + 1 }}</span>
          </div>
          <div class="line" v-if="index < steps.length - 1"></div>
        </div>
        <div class="step-content">
          <span class="step-text">{{ step.text }}</span>
          <span class="step-status" :class="step.status">
            {{ statusText(step.status) }}
          </span>
        </div>
      </div>
    </div>
    <div class="log-panel">
      <div class="log-title">运行日志</div>
      <div class="log-body">
        <pre v-for="(log, i) in logs" :key="i">{{ log }}</pre>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "TabRisk",
  data() {
    return {
      steps: [
        { text: "初始化", status: "success" },
        { text: "风控规则校验", status: "success" },
        { text: "风控策略加载", status: "success" },
        { text: "风控接口连通性检测", status: "success" },
        { text: "风控升级完成", status: "success" },
      ],
      logs: [
        "#################### [INFO] 风控模块升级执行成功 ####################",
        "[2026-01-04 13:10:00] [INFO] 风控规则校验通过，共加载12条策略",
        "[2026-01-04 13:10:05] [INFO] 风控接口连通性检测正常，响应时间20ms",
        "[2026-01-04 13:10:10] [INFO] 风控模块升级完成，无异常",
      ],
    };
  },
  methods: {
    statusText(status) {
      if (status === "success") return "成功";
      if (status === "fail") return "失败";
      return "未执行";
    },
  },
};
</script>

<style scoped>
.content {
  display: flex;
  padding: 15px;
  height: calc(100vh - 90px);
}
.steps {
  width: 40%;
  background: #fff;
  padding: 20px;
  overflow-y: auto;
}
.log-panel {
  flex: 1;
  background: #fff;
  margin-left: 15px;
  display: flex;
  flex-direction: column;
}
</style>
