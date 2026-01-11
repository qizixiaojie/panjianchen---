<template>
  <div class="content">
    <!-- 左侧步骤 -->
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
    <!-- 右侧日志 -->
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
  name: "TabTrade",
  data() {
    return {
      steps: [
        { text: "初始化", status: "success" },
        { text: "升级前检查", status: "success" },
        { text: "升级前文件校验", status: "fail" },
        { text: "发布目录备份", status: "pending" },
        { text: "拷贝应用文件到发布目录", status: "pending" },
        { text: "拷贝配置文件到发布目录", status: "pending" },
        { text: "重新构建发布目录", status: "pending" },
        { text: "文件发布", status: "pending" },
        { text: "文件发布后审核", status: "pending" },
        { text: "升级完成确认", status: "pending" },
      ],
      logs: [
        "#################### [ERROR] 该步骤执行存在以下错误，请检查 ####################",
        "[2026-01-04 13:06:24] [ERROR] 抛出异常：File: deploybase.py, Function: compare_file, Line: 457",
        "异常信息：[Errno 2] No such file",
        "[2026-01-04 13:06:24] [ERROR] 抛出异常：File: deploybase.py, Function: files_check_worker, Line: 590",
        "异常信息：md5文件校验失败，请检查本地md5文件是否正确拷贝到远端",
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
/* 子组件样式继承主页面，只保留必要的布局，无冲突 */
.content { display: flex; padding: 15px; height: calc(100vh - 90px); }
.steps { width: 40%; background: #fff; padding: 20px; overflow-y: auto; }
.log-panel { flex: 1; background: #fff; margin-left: 15px; display: flex; flex-direction: column; }
</style>
