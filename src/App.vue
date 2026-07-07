<script setup lang="ts">
import { computed, ref } from 'vue'

type DrawRecord = {
  name: string
  number: number
  time: string
}

const setupCount = ref<number>(5)
const isInitialized = ref(false)

const availableSticks = ref<number[]>([])
const records = ref<DrawRecord[]>([])

const showNameDialog = ref(false)
const drawerName = ref('')
const currentDrawerName = ref('')
const latestResult = ref<DrawRecord | null>(null)

const snackbarMsg = ref('')
const snackbarVisible = ref(false)
let snackbarTimer: ReturnType<typeof setTimeout> | null = null

function showSnackbar(msg: string) {
  snackbarMsg.value = msg
  snackbarVisible.value = true
  if (snackbarTimer) clearTimeout(snackbarTimer)
  snackbarTimer = setTimeout(() => {
    snackbarVisible.value = false
  }, 3000)
}

const totalCount = computed(() => availableSticks.value.length + records.value.length)

const remainingRatio = computed(() => {
  if (totalCount.value === 0) return 0
  return Math.round((availableSticks.value.length / totalCount.value) * 100)
})

const tubeWidth = computed(() => {
  const count = availableSticks.value.length
  const space = count > 30 ? 4 : count > 15 ? 8 : 12
  return Math.min(300, Math.max(100, count * space + 40))
})

function getStickStyle(index: number) {
  const seed = ((index + 1) * 7 + 13) % 31
  const rotate = (seed % 15) - 7
  const height = 280 + (seed % 40)
  const margin = availableSticks.value.length > 30 ? -2 : availableSticks.value.length > 15 ? 0 : 2
  return {
    '--rotate': `${rotate}deg`,
    height: `${height}px`,
    margin: `0 ${margin}px`,
  }
}

function initializeTube() {
  const count = Math.floor(Number(setupCount.value))
  if (!Number.isFinite(count) || count < 1) {
    showSnackbar('請輸入大於 0 的籤筒數量')
    return
  }

  const sticks = Array.from({ length: count }, (_, i) => i + 1)
  for (let i = sticks.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    const tmp = sticks[i]!
    sticks[i] = sticks[j]!
    sticks[j] = tmp
  }
  availableSticks.value = sticks
  records.value = []
  currentDrawerName.value = ''
  drawerName.value = ''
  isInitialized.value = true
}

function openNameDialog() {
  if (availableSticks.value.length === 0) return
  drawerName.value = ''
  showNameDialog.value = true
}

function confirmName() {
  const name = drawerName.value.trim()
  if (!name) {
    showSnackbar('請先輸入姓名')
    return
  }

  currentDrawerName.value = name
  showNameDialog.value = false
}

function drawStick(stickNumber: number) {
  if (!currentDrawerName.value) {
    showSnackbar('請先點擊「我要抽籤」並輸入姓名')
    return
  }

  const index = availableSticks.value.indexOf(stickNumber)
  if (index === -1) return

  availableSticks.value.splice(index, 1)
  const drawnRecord: DrawRecord = {
    name: currentDrawerName.value,
    number: stickNumber,
    time: new Date().toLocaleTimeString('zh-TW', { hour12: false }),
  }
  records.value.unshift(drawnRecord)
  latestResult.value = drawnRecord
  currentDrawerName.value = ''
}

function resetAll() {
  isInitialized.value = false
  availableSticks.value = []
  records.value = []
  currentDrawerName.value = ''
  drawerName.value = ''
  latestResult.value = null
}
</script>

<template>
  <main class="page">
    <section v-if="!isInitialized" class="setup-card">
      <h1>Modern 線上抽籤系統</h1>
      <p>先設定籤筒要有幾支籤，籤號會自動從 1 開始編號。</p>

      <label for="stick-count">籤筒支數</label>
      <input id="stick-count" v-model.number="setupCount" type="number" min="1" />

      <button type="button" class="primary" @click="initializeTube">建立籤筒</button>
    </section>

    <section v-else class="draw-layout">
      <div class="left-panel">
        <header class="tube-header">
          <div>
            <h1>抽籤現場</h1>
            <p>
              剩餘 {{ availableSticks.length }} / {{ totalCount }} 支 ({{ remainingRatio }}%)
            </p>
            <p class="hint">籤號已隱藏，請手動抽取後揭曉</p>
          </div>

          <div class="actions">
            <button type="button" class="ghost" @click="resetAll">重新設定</button>
          </div>
        </header>

        <div class="current-drawer" :class="{ active: !!currentDrawerName }">
          <template v-if="currentDrawerName">
            {{ currentDrawerName }}，請從籤筒點選一支籤
          </template>
          <template v-else>請先點擊「我要抽籤」輸入姓名，再手動抽一支籤</template>
        </div>

        <div class="tube-scene">
          <button v-if="!currentDrawerName" type="button" class="draw-btn primary" @click="openNameDialog">我要抽籤</button>
          <div class="bamboo-tube" :style="{ width: tubeWidth + 'px' }">
            <div class="sticks-layer" role="list" aria-label="籤筒">
              <button
                v-for="(number, idx) in availableSticks"
                :key="number"
                type="button"
                class="stick"
                role="listitem"
                :style="getStickStyle(idx)"
                @click="drawStick(number)"
              >
                <span class="stick-fork"></span>
              </button>
            </div>
            <div class="tube-layer">
              <div class="tube-rim"></div>
              <div class="tube-body"></div>
            </div>
          </div>
          <p v-if="availableSticks.length === 0" class="empty">所有籤已抽完</p>
        </div>
      </div>

      <aside class="right-panel">
        <h2>抽籤紀錄</h2>
        <p class="record-total">已完成 {{ records.length }} 人</p>

        <ol v-if="records.length > 0" class="record-list">
          <li v-for="record in records" :key="`${record.time}-${record.name}-${record.number}`">
            <span class="name">{{ record.name }}</span>
            <span class="number">#{{ record.number }}</span>
            <span class="time">{{ record.time }}</span>
          </li>
        </ol>
        <p v-else class="empty-record">尚未有人抽籤</p>
      </aside>
    </section>

    <div v-if="latestResult" class="result-toast" role="status" aria-live="polite">
      {{ latestResult.name }} 抽到 {{ latestResult.number }} 號籤
      <button type="button" class="ghost" @click="latestResult = null">關閉</button>
    </div>

    <div v-if="showNameDialog" class="dialog-mask" @click.self="showNameDialog = false">
      <div class="dialog" role="dialog" aria-modal="true" aria-label="輸入抽籤姓名">
        <h3>請輸入抽籤姓名</h3>
        <input
          v-model="drawerName"
          type="text"
          maxlength="20"
          placeholder="例如：王小明"
          @keyup.enter="confirmName"
        />
        <div class="dialog-actions">
          <button type="button" class="ghost" @click="showNameDialog = false">取消</button>
          <button type="button" class="primary" @click="confirmName">開始抽籤</button>
        </div>
      </div>
    </div>
    <Transition name="snackbar">
      <div v-if="snackbarVisible" class="snackbar" role="alert">
        {{ snackbarMsg }}
      </div>
    </Transition>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Lexend:wght@400;600;800&family=Noto+Sans+TC:wght@400;500;700&display=swap');

:global(body) {
  margin: 0;
}

.page {
  --bg-1: #f4f8ff;
  --bg-2: #fff6ec;
  --brand: #0f4c81;
  --brand-soft: #d6e9ff;
  --ink: #182334;
  --line: #dbe3ef;
  --warning: #ff7b00;

  min-height: 100vh;
  padding: 24px;
  color: var(--ink);
  font-family: 'Noto Sans TC', sans-serif;
  background:
    radial-gradient(circle at 10% 15%, rgba(15, 76, 129, 0.12), transparent 35%),
    radial-gradient(circle at 90% 85%, rgba(255, 123, 0, 0.15), transparent 35%),
    linear-gradient(135deg, var(--bg-1), var(--bg-2));
}

h1,
h2,
h3 {
  margin: 0;
  font-family: 'Lexend', sans-serif;
  letter-spacing: 0.02em;
}

.setup-card {
  max-width: 460px;
  margin: 8vh auto;
  padding: 28px;
  border: 1px solid var(--line);
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.88);
  backdrop-filter: blur(6px);
  box-shadow: 0 16px 50px rgba(11, 38, 64, 0.14);
}

.setup-card p {
  margin: 12px 0 18px;
  line-height: 1.6;
}

label {
  display: block;
  margin-bottom: 6px;
  font-weight: 700;
}

input {
  width: 100%;
  box-sizing: border-box;
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: 12px 14px;
  font-size: 1rem;
  margin-bottom: 14px;
}

button {
  border: 0;
  border-radius: 12px;
  padding: 10px 16px;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

button:hover {
  filter: brightness(1.15);
}

.primary {
  color: #fff;
  background: linear-gradient(135deg, #0f4c81, #2978b5);
  box-shadow: 0 10px 25px rgba(15, 76, 129, 0.24);
}

.ghost {
  color: var(--brand);
  background: var(--brand-soft);
}

.draw-layout {
  display: grid;
  grid-template-columns: minmax(0, 2.4fr) minmax(280px, 1fr);
  gap: 18px;
  max-width: 1280px;
  margin: 0 auto;
}

.left-panel,
.right-panel {
  border: 1px solid var(--line);
  border-radius: 22px;
  padding: 18px;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(5px);
}

.tube-header {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  align-items: center;
  margin-bottom: 14px;
}

.hint {
  margin: 6px 0 0;
  color: #4c5f7a;
  font-size: 0.92rem;
}

.actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.current-drawer {
  padding: 10px 12px;
  margin-bottom: 14px;
  color: #4c5f7a;
}

.current-drawer.active {
  color: #5c3900;
  background: rgba(255, 123, 0, 0.09);
  border-radius: 12px;
}

.tube-scene {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 10px 10px;
  position: relative;
}

.draw-btn {
  position: absolute;
  z-index: 20;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 1.1rem;
  padding: 14px 28px;
  border-radius: 16px;
  white-space: nowrap;
}

.bamboo-tube {
  position: relative;
  min-width: 100px;
  height: 320px;
  transition: width 0.3s ease;
}

.sticks-layer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: center;
  align-items: flex-end;
  padding: 0 20px;
  height: 100%;
  z-index: 1;
}

.tube-layer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 2;
  pointer-events: none;
}

.stick {
  --rotate: 0deg;
  width: 10px;
  min-width: 10px;
  border: none;
  border-radius: 3px 3px 1px 1px;
  padding: 0;
  cursor: pointer;
  position: relative;
  transform: rotate(var(--rotate));
  transform-origin: bottom center;
  background: linear-gradient(
    90deg,
    #c4943a 0%,
    #dbb86a 20%,
    #e8cc82 40%,
    #d4a84e 60%,
    #c49038 80%,
    #b07e2c 100%
  );
  box-shadow: inset -1px 0 2px rgba(0, 0, 0, 0.15), 1px 0 2px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s ease, filter 0.2s ease;
}

.stick:hover {
  transform: rotate(var(--rotate)) translateY(-24px);
  filter: brightness(1.12);
}

.stick:active {
  transform: rotate(var(--rotate)) translateY(-40px);
}

.stick-fork {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 14px;
  height: 18px;
  display: block;
}

.stick-fork::before,
.stick-fork::after {
  content: '';
  position: absolute;
  bottom: 0;
  width: 5px;
  height: 16px;
  border-radius: 2px 2px 0 0;
  background: linear-gradient(90deg, #c4943a, #dbb86a, #c49038);
}

.stick-fork::before {
  left: 0;
  transform: rotate(-6deg);
}

.stick-fork::after {
  right: 0;
  transform: rotate(6deg);
}

.tube-rim {
  height: 18px;
  border-radius: 50%;
  background: linear-gradient(
    180deg,
    #b07830 0%,
    #c99545 30%,
    #a06e28 70%,
    #8a5e20 100%
  );
  box-shadow:
    0 2px 6px rgba(0, 0, 0, 0.3),
    inset 0 -3px 6px rgba(0, 0, 0, 0.2),
    inset 0 2px 4px rgba(255, 220, 130, 0.3);
}

.tube-body {
  height: 220px;
  margin: -4px 8px 0;
  border-radius: 0 0 8px 8px;
  background: linear-gradient(
    90deg,
    #8a5e20 0%,
    #a57330 8%,
    #c99545 20%,
    #dbb06a 35%,
    #e0be78 50%,
    #d4a44e 65%,
    #c08e38 80%,
    #a57330 92%,
    #8a5e20 100%
  );
  box-shadow:
    inset 4px 0 12px rgba(0, 0, 0, 0.15),
    inset -4px 0 12px rgba(0, 0, 0, 0.15),
    0 8px 20px rgba(0, 0, 0, 0.2);
}

.tube-body::before {
  content: '';
  position: absolute;
  top: 30%;
  left: 8%;
  right: 8%;
  height: 2px;
  background: rgba(0, 0, 0, 0.08);
  border-radius: 1px;
  box-shadow: 0 40px 0 rgba(0, 0, 0, 0.06), 0 80px 0 rgba(0, 0, 0, 0.04);
}

.empty {
  text-align: center;
  color: #6a7890;
  margin: 20px 0;
}

.record-total {
  margin-top: 8px;
  color: #4d5c72;
}

.record-list {
  list-style: none;
  margin: 14px 0 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.record-list li {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 2px 12px;
  border: 1px solid #e3eaf4;
  border-radius: 12px;
  padding: 10px;
  background: #fff;
}

.name {
  font-weight: 700;
}

.number {
  font-family: 'Lexend', sans-serif;
  color: var(--brand);
}

.time {
  grid-column: 1 / -1;
  color: #70819b;
  font-size: 0.86rem;
}

.empty-record {
  margin-top: 14px;
  color: #70819b;
}

.dialog-mask {
  position: fixed;
  inset: 0;
  background: rgba(6, 19, 31, 0.36);
  display: grid;
  place-items: center;
  padding: 16px;
  animation: fade-in 0.18s ease;
}

.dialog {
  width: min(420px, 100%);
  border-radius: 18px;
  padding: 20px;
  background: #fff;
  box-shadow: 0 20px 55px rgba(5, 21, 36, 0.27);
}

.dialog h3 {
  margin-bottom: 10px;
}

.dialog-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.result-toast {
  position: fixed;
  right: 18px;
  bottom: 18px;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border: 1px solid #d7e2f0;
  border-radius: 12px;
  background: #ffffff;
  box-shadow: 0 12px 30px rgba(12, 37, 59, 0.2);
}

.snackbar {
  position: fixed;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  padding: 12px 24px;
  border-radius: 12px;
  background: #182334;
  color: #fff;
  font-weight: 500;
  font-size: 0.95rem;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  z-index: 1000;
  white-space: nowrap;
}

.snackbar-enter-active,
.snackbar-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.snackbar-enter-from,
.snackbar-leave-to {
  opacity: 0;
  transform: translateX(-50%) translateY(12px);
}

@keyframes fade-in {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

@media (max-width: 980px) {
  .page {
    padding: 14px;
  }

  .draw-layout {
    grid-template-columns: 1fr;
  }

  .tube {
    max-height: 52vh;
  }
}
</style>
