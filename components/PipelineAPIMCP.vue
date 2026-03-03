<script setup lang="ts">
const models = [
  { name: 'RFDiffusion' },
  { name: 'ProteinMPNN' },
  { name: 'AlphaFold2' },
]
</script>

<template>
  <div class="pipeline-api">
    <div v-for="m in models" :key="m.name" class="col">
      <!-- Docker container -->
      <div class="docker">
        <span class="docker-label">Docker</span>
        <div class="api-bar">API + MCP</div>
        <div class="model-box">{{ m.name }}</div>
        <div class="gradiobio-bar">GradioBio <span class="gradiobio-sub">I/O validation</span></div>
      </div>

      <!-- Vertical connector -->
      <div class="vconnector">
        <div class="vdot" />
        <div class="vdot" />
      </div>

      <!-- Access methods -->
      <div class="access-row">
        <div class="access-box scripts">Scripts</div>
        <div class="access-box ui">UI</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.pipeline-api {
  display: flex;
  justify-content: center;
  gap: 48px;
  margin-top: 1.5rem;
}

.col {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
}

.docker {
  position: relative;
  border: 2px dashed #93c5fd;
  border-radius: 10px;
  background: #eff6ff;
  padding: 28px 16px 14px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  min-width: 180px;
}

.docker-label {
  position: absolute;
  top: 6px;
  right: 10px;
  font-family: monospace;
  font-size: 11px;
  color: #60a5fa;
}

.api-bar {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 6px;
  padding: 5px 24px;
  font-size: 13px;
  font-weight: 500;
  color: #047857;
  text-align: center;
  width: 100%;
}

.gradiobio-bar {
  background: #d1fae5;
  border: 1.5px solid #34d399;
  border-radius: 6px;
  padding: 5px 12px;
  font-size: 12px;
  font-weight: 600;
  color: #065f46;
  text-align: center;
  width: 100%;
}

.gradiobio-sub {
  font-weight: 400;
  font-size: 11px;
  opacity: 0.75;
}

.model-box {
  background: #fff;
  border: 1.5px solid #d1d5db;
  border-radius: 6px;
  padding: 8px 24px;
  font-size: 15px;
  font-weight: 600;
  color: #374151;
  text-align: center;
  width: 100%;
  white-space: nowrap;
}

.vconnector {
  display: flex;
  justify-content: space-between;
  width: 120px;
  height: 20px;
  padding-top: 4px;
}

.vdot {
  width: 0;
  height: 16px;
  border-left: 1.5px solid #94a3b8;
}

.access-row {
  display: flex;
  gap: 6px;
}

.access-box {
  border-radius: 6px;
  padding: 5px 12px;
  font-size: 12px;
  font-weight: 500;
  text-align: center;
  white-space: nowrap;
}

.access-box.scripts {
  background: #f1f5f9;
  border: 1px solid #cbd5e1;
  color: #475569;
}

.access-box.ui {
  background: #f5f3ff;
  border: 1px solid #c4b5fd;
  color: #6d28d9;
}

</style>
