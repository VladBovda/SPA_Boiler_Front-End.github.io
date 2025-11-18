<script setup>
import { computed, ref, watch } from 'vue'

const minTemp = 40
const maxTemp = 120
const connected = ref(true)
const heaterOn = ref(false)
const temperature = ref(80)

const heaterDisabled = computed(() => !connected.value)
const heaterInactive = computed(() => connected.value && !heaterOn.value)
const progressRatio = computed(() => (temperature.value - minTemp) / (maxTemp - minTemp))

const gaugeGradient = computed(() => {
  if (!connected.value) {
    return 'conic-gradient(from 225deg, #d6dde2 0deg 360deg)'
  }

  if (heaterInactive.value) {
    return 'conic-gradient(from 225deg, #ffe0d0 0deg 360deg)'
  }

  const clampedProgress = Math.min(1, Math.max(0, progressRatio.value))
  const sweep = clampedProgress * 270
  return `conic-gradient(from 225deg, var(--accent) 0deg ${sweep}deg, var(--gauge-track) ${sweep}deg 360deg)`
})

const temperatureLabel = computed(() => {
  if (temperature.value >= 95) return 'Boost heating'
  if (temperature.value >= 75) return 'Comfort mode'
  if (temperature.value >= 55) return 'Eco mode'
  return 'Frost protection'
})

const gaugeValue = computed(() => {
  if (!connected.value) return 'offline'
  if (heaterInactive.value) return 'off'
  return `${temperature.value}°C`
})

const gaugeHelper = computed(() => {
  if (!connected.value) return 'Reconnect to resume control'
  if (heaterInactive.value) return 'Heater is off'
  return temperatureLabel.value
})

const statusChipText = computed(() => {
  if (!connected.value) return 'Offline'
  if (heaterInactive.value) return 'Off'
  return 'Online'
})

const statusChipClasses = computed(() => ({
  online: connected.value && heaterOn.value,
  offline: !connected.value,
  standby: heaterInactive.value
}))

watch(connected, value => {
  if (!value) {
    heaterOn.value = false
  }
})

function toggleConnection() {
  connected.value = !connected.value
}

function toggleHeater() {
  if (heaterDisabled.value) return
  heaterOn.value = !heaterOn.value
}

function setPreset(value) {
  temperature.value = value
}
</script>

<template>
  <main class="boiler-app">
    <section class="controller-card">
      <header class="card-header">
        <div>
          <p class="eyebrow">Smart boiler</p>
          <h1>Radiant Pro</h1>
        </div>
        <span class="status-chip" :class="statusChipClasses">
          {{ statusChipText }}
        </span>
      </header>

      <div class="divider" />

      <div class="control-row">
        <div>
          <p class="control-label">Connect to broker</p>
          <p class="control-helper">MQTT – broker.local</p>
        </div>
        <button
          class="switch"
          :class="{ active: connected }"
          type="button"
          role="switch"
          :aria-checked="connected"
          @click="toggleConnection"
        >
          <span />
        </button>
      </div>

      <div class="gauge-card">
        <div
          class="gauge"
          :class="{ offline: !connected, idle: heaterInactive }"
          :style="{ background: gaugeGradient }"
        >
          <div class="gauge-inner">
            <span class="temperature-value">{{ gaugeValue }}</span>
            <small>{{ gaugeHelper }}</small>
          </div>
        </div>
        <div class="slider-wrapper">
          <input
            v-model="temperature"
            type="range"
            class="temp-slider"
            :min="minTemp"
            :max="maxTemp"
            step="1"
            :disabled="!connected"
          />
          <div class="slider-labels">
            <span>{{ minTemp }}°C</span>
            <span>Target temperature</span>
            <span>{{ maxTemp }}°C</span>
          </div>
        </div>
      </div>

      <div class="quick-presets">
        <button type="button" :disabled="!connected" @click="setPreset(55)">Eco</button>
        <button type="button" :disabled="!connected" @click="setPreset(80)">Comfort</button>
        <button type="button" :disabled="!connected" @click="setPreset(100)">Boost</button>
      </div>

      <div class="divider" />

      <div class="control-row">
        <div>
          <p class="control-label">On/Off heater</p>
          <p class="control-helper">{{ heaterDisabled ? 'Connect to control heater' : 'Relay channel 1' }}</p>
        </div>
        <button
          class="switch"
          :class="{ active: heaterOn, disabled: heaterDisabled }"
          type="button"
          role="switch"
          :aria-checked="heaterOn"
          :aria-disabled="heaterDisabled"
          @click="toggleHeater"
        >
          <span />
        </button>
      </div>
    </section>
  </main>
</template>

<style scoped>
.boiler-app {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem;
  background: linear-gradient(180deg, #f5fbf9 0%, #e4efe9 100%);
}

.controller-card {
  width: min(420px, 100%);
  background: #fff;
  border-radius: 28px;
  padding: 2rem;
  box-shadow: 0 35px 60px rgba(38, 74, 52, 0.12);
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.eyebrow {
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #a1aba6;
  margin-bottom: 0.2rem;
}

h1 {
  font-size: 1.6rem;
  color: #23302a;
  font-weight: 600;
}

.status-chip {
  padding: 0.35rem 0.9rem;
  border-radius: 999px;
  font-size: 0.85rem;
  background: #eceff3;
  color: #6b7681;
  transition: 0.3s ease;
}

.status-chip.online {
  background: #e1f8ed;
  color: #1c8b4a;
}

.status-chip.offline {
  background: #f5e9ea;
  color: #c0524f;
}

.status-chip.standby {
  background: #fff4e8;
  color: #cf6c28;
}

.divider {
  width: 100%;
  height: 1px;
  background: #edf0f3;
}

.control-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.control-label {
  font-size: 1rem;
  color: #2d3530;
  font-weight: 500;
}

.control-helper {
  font-size: 0.85rem;
  color: #99a09b;
}

.switch {
  width: 54px;
  height: 30px;
  border-radius: 999px;
  border: none;
  background: #e4e8ec;
  position: relative;
  cursor: pointer;
  transition: background 0.25s ease;
}

.switch.disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.switch span {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  transition: transform 0.25s ease;
}

.switch.active {
  background: linear-gradient(90deg, #27c477, #00b97a);
}

.switch.active span {
  transform: translateX(24px);
}

.gauge-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.gauge {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  position: relative;
  background: var(--gauge-track);
  display: flex;
  align-items: center;
  justify-content: center;
}

.gauge::after {
  content: '';
  position: absolute;
  inset: 15px;
  border-radius: 50%;
  background: linear-gradient(180deg, #ffffff, #f6f8fb);
  box-shadow: inset 0 12px 30px rgba(195, 203, 214, 0.35);
}

.gauge.offline::after {
  background: #f5f6f8;
  box-shadow: inset 0 0 0 1px #ebeef2;
}

.gauge.idle::after {
  background: #fff8f4;
  box-shadow: inset 0 0 0 1px #ffe1d3;
}

.gauge-inner {
  position: relative;
  text-align: center;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.temperature-value {
  font-size: 2.4rem;
  font-weight: 600;
  color: #2c3135;
}

.gauge small {
  color: #a0a7ac;
}

.slider-wrapper {
  width: 100%;
}

.temp-slider {
  appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 999px;
  background: #e0e5e9;
  outline: none;
}

.temp-slider:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.temp-slider::-webkit-slider-thumb {
  appearance: none;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: linear-gradient(135deg, #ff8f5a, #ff5f6d);
  box-shadow: 0 8px 18px rgba(255, 112, 88, 0.4);
  cursor: pointer;
}

.temp-slider::-moz-range-thumb {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: linear-gradient(135deg, #ff8f5a, #ff5f6d);
  border: none;
  box-shadow: 0 8px 18px rgba(255, 112, 88, 0.4);
  cursor: pointer;
}

.slider-labels {
  margin-top: 0.5rem;
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
  color: #8d9590;
}

.quick-presets {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.75rem;
}

.quick-presets button {
  border: none;
  border-radius: 16px;
  padding: 0.65rem 1rem;
  background: #f4f6f8;
  color: #5e6761;
  font-weight: 500;
  cursor: pointer;
  transition: transform 0.2s ease;
}

.quick-presets button:focus-visible,
.quick-presets button:hover {
  transform: translateY(-1px);
  background: #fff0ea;
  color: #f0604a;
}

.quick-presets button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
  background: #f4f6f8;
  color: #8f9791;
}

@media (max-width: 480px) {
  .controller-card {
    border-radius: 24px;
    padding: 1.5rem;
  }

  .gauge {
    width: 180px;
    height: 180px;
  }
}
</style>
