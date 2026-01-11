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
  name: "TabBankFuture",
  data() {
    return {
      steps: [
        { text: "初始化", status: "success" },
        { text: "银期通道校验", status: "success" },
        { text: "银期协议同步", status: "pending" },
        { text: "银期数据迁移", status: "pending" },
        { text: "银期升级完成", status: "pending" },
      ],
      logs: [
        "#################### [INFO] 银期模块升级中 ####################",
        "[2026-01-04 13:15:00] [INFO] 银期通道校验通过，连接正常",
        "[2026-01-04 13:15:05] [INFO] 开始同步银期协议数据，预计耗时30s",
        "[2026-01-04 13:15:10] [INFO] 协议同步中，请等待...",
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
