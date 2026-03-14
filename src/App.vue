<script setup>
import { ref, computed, onMounted, onUpdated, onUnmounted } from 'vue'

const isOn = ref(false)
const brightness = ref(50)
const showComponent = ref(true)

const increaseBrightness = () => {
  if (brightness.value < 100) brightness.value += 10
}

const decreaseBrightness = () => {
  if (brightness.value > 0) brightness.value -= 10
}

const removeComponent = () => {
  showComponent.value = false
}

const restoreComponent = () => {
  showComponent.value = true
}

/* Dynamic Light Style */
const lightStyle = computed(() => {
  if (!isOn.value) {
    return {
      background: "#9ca3af",
      boxShadow: "none"
    }
  }

  const glow = brightness.value / 2

  return {
    background: `rgba(255, 220, 100, ${brightness.value / 100})`,
    boxShadow: `0 0 ${glow}px rgba(255, 200, 0, 0.9),
                0 0 ${glow*2}px rgba(255, 200, 0, 0.7)`
  }
})

onMounted(() => {
  console.log('Light controller initialized.')
})

onUpdated(() => {
  console.log('Brightness updated:', brightness.value)
})

onUnmounted(() => {
  console.log('Light controller removed.')
})
</script>

<template>

<div class="page">

  <div v-if="showComponent" class="panel">

    <h1>Smart Light Control Panel</h1>

    <div class="light-wrapper">
      <div class="light" :style="lightStyle"></div>
    </div>

    <p class="status">
      Status: <strong>{{ isOn ? 'ON' : 'OFF' }}</strong>
    </p>

    <p class="status">
      Brightness: <strong>{{ brightness }}%</strong>
    </p>

    <div class="brightness-bar">
      <div class="fill" :style="{ width: brightness + '%' }"></div>
    </div>

    <div class="controls">
      <button class="power" @click="isOn = !isOn">
        {{ isOn ? 'Turn OFF' : 'Turn ON' }}
      </button>

      <button @click="increaseBrightness" :disabled="!isOn">
        Increase
      </button>

      <button @click="decreaseBrightness" :disabled="!isOn">
        Decrease
      </button>
    </div>

    <button class="remove" @click="removeComponent">
      Remove Controller
    </button>

  </div>

  <div v-else class="removed">
    <h2>Controller Removed</h2>
    <button @click="restoreComponent">Restore Controller</button>
  </div>

</div>

</template>

<style scoped>

.page{
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:linear-gradient(135deg,#0f172a,#1e293b);
  font-family:Segoe UI;
}

.panel{
  width:400px;
  background:white;
  padding:30px;
  border-radius:14px;
  text-align:center;
  box-shadow:0 10px 30px rgba(0,0,0,0.3);
}

.light-wrapper{
  display:flex;
  justify-content:center;
  margin:25px 0;
}

.light{
  width:90px;
  height:90px;
  border-radius:50%;
  transition:all 0.3s ease;
}

.status{
  margin:8px 0;
}

.brightness-bar{
  height:10px;
  background:#e5e7eb;
  border-radius:10px;
  margin:20px 0;
  overflow:hidden;
}

.fill{
  height:100%;
  background:linear-gradient(90deg,#facc15,#f59e0b);
}

.controls{
  display:flex;
  justify-content:center;
  gap:10px;
  margin-bottom:15px;
}

button{
  padding:10px 15px;
  border:none;
  border-radius:6px;
  cursor:pointer;
}

.power{
  background:#22c55e;
  color:white;
}

button:disabled{
  background:#9ca3af;
}

.remove{
  width:100%;
  background:#ef4444;
  color:white;
}

.removed{
  background:white;
  padding:40px;
  border-radius:12px;
  text-align:center;
}

</style>
