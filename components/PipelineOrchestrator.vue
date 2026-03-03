<script setup lang="ts">
</script>

<template>
  <div class="pipeline-orch">
    <!-- Orchestrator bar -->
    <div class="orch-bar">
      Orchestrator (ProtFlow / Ovo / Nextflow)
    </div>

    <!-- Dashed connector lines -->
    <div class="connectors">
      <div class="vline" />
      <div class="vline" />
      <div class="vline" />
    </div>

    <!-- Model row with arrows -->
    <div class="model-row">
      <div class="model-box">RFDiffusion</div>
      <span class="arrow">&#x2192;</span>
      <div class="model-box">ProteinMPNN</div>
      <span class="arrow">&#x2192;</span>
      <div class="model-box">AlphaFold2</div>
    </div>

    <!-- Warnings -->
    <div class="warnings">
      <p>&#9888; Settings complicated to track</p>
      <p>&#9888; Adding new models requires familiarity with pipeline format</p>
    </div>
  </div>
</template>

<style scoped>
.pipeline-orch {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
  margin-top: 2rem;
}

.orch-bar {
  background: #fef3c7;
  border: 1.5px solid #f59e0b;
  border-radius: 8px;
  padding: 10px 48px;
  font-size: 18px;
  font-weight: 600;
  color: #92400e;
  text-align: center;
  /* match the width of the model row */
  width: 620px;
}

.connectors {
  display: flex;
  justify-content: space-between;
  width: 460px;
  padding: 0 20px;
}

.vline {
  width: 0;
  height: 28px;
  border-left: 2px dashed #f59e0b;
}

.model-row {
  display: flex;
  align-items: center;
  gap: 0;
}

.model-box {
  background: #fff;
  border: 1.5px solid #d1d5db;
  border-radius: 8px;
  padding: 10px 28px;
  font-size: 16px;
  font-weight: 600;
  color: #374151;
  white-space: nowrap;
}

.arrow {
  font-size: 28px;
  color: #9ca3af;
  margin: 0 10px;
  line-height: 1;
}

.warnings {
  margin-top: 24px;
  width: 620px;
}

.warnings p {
  font-size: 14px;
  color: #b45309;
  font-style: italic;
  margin: 2px 0;
}
</style>
