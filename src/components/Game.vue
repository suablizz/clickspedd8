i<template>
  <div class="game-container">
    <h1>Click Speed Test</h1>
    
    <div class="timer-display" v-if="!isPlaying && !gameOver">
      <div class="setup-column">
        <label class="time-label">Choose Time:</label>
        <select v-model="selectedDuration" class="time-select">
          <option v-for="dur in availableDurations" :key="dur" :value="dur">{{ dur }}s</option>
        </select>
      </div>
      <p class="start-prompt">Click START to begin!</p>
      <button @click="startGame" class="control-btn start-btn wide-btn">
        <span>▶</span> START
      </button>
      <div class="current-high">Current Best ({{ selectedDuration }}s): {{ currentHighScore.toFixed(2) }} CPS</div>
    </div>

    <div v-else-if="isPlaying" class="playing-display">
      <div class="timer">Time: {{ formatTime(remainingTime) }}</div>
      <div class="click-area" @click="handleClick" @mousedown="startPulse" @mouseup="stopPulse">
        <span class="click-text">Click me as fast as you can!</span>
        <div class="click-count">Clicks: {{ clicks }}</div>
      </div>
    </div>

    <div v-else class="results">
      <div class="cps">CPS: {{ cps.toFixed(2) }}</div>
      <div class="score">Total Clicks: {{ clicks }}</div>
      <div class="high-score">Best ({{ selectedDuration }}s): {{ currentHighScore.toFixed(2) }} CPS</div>
      <div class="level">Level: {{ level }}</div>
      <button @click="startGame" class="control-btn wide-btn">
        <span>🔄</span> Play Again
      </button>
    </div>

    <div class="instructions">
      <p>Click the area as many times as possible in {{ selectedDuration }} seconds!</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const clicks = ref(0)
const isPlaying = ref(false)
const gameOver = ref(false)
const remainingTime = ref(10)
const cps = ref(0)
const currentHighScore = ref(0)
const selectedDuration = ref(10)
const level = ref('')
const availableDurations = [5, 10, 15, 30]
const timerInterval = ref(null)
const pulseScale = ref(1)

const getHighScoreKey = (dur) => `clickSpeedHighScore_${dur}`

const getLevel = (cpsValue) => {
  if (cpsValue < 2) return 'Bronze 🥉'
  if (cpsValue < 4) return 'Silver 🥈'
  if (cpsValue < 6) return 'Gold 🥇'
  return 'Platinum 💎'
}

const loadHighScore = () => {
  const key = getHighScoreKey(selectedDuration.value)
  const saved = localStorage.getItem(key)
  currentHighScore.value = saved ? parseFloat(saved) : 0
}

const saveHighScore = () => {
  const key = getHighScoreKey(selectedDuration.value)
  if (cps.value > currentHighScore.value) {
    currentHighScore.value = cps.value
    localStorage.setItem(key, cps.value.toString())
  }
}

const startGame = () => {
  // Clear interval if exists
  if (timerInterval.value) {
    clearInterval(timerInterval.value)
  }
  clicks.value = 0
  // clickTimes.value = []  // unused
  remainingTime.value = selectedDuration.value
  isPlaying.value = true
  gameOver.value = false
  cps.value = 0
  pulseScale.value = 1
  loadHighScore()

  timerInterval.value = setInterval(() => {
    remainingTime.value -= 0.1
    if (remainingTime.value <= 0) {
      clearInterval(timerInterval.value)
      endGame()
      timerInterval.value = null
    }
  }, 100)
}

const handleClick = () => {
  if (!isPlaying.value) return
  clicks.value++
  // clickTimes.value.push(Date.now())  // unused
  pulseScale.value = 0.95  // Visual feedback
}

const startPulse = () => {
  pulseScale.value = 0.95
}
const stopPulse = () => {
  pulseScale.value = 1
}

const endGame = () => {
  isPlaying.value = false
  gameOver.value = true
  // Calculate CPS (last 10s clicks)
  cps.value = clicks.value / selectedDuration.value
  level.value = getLevel(cps.value)
  saveHighScore()
}

const formatTime = (time) => {
  const mins = Math.floor(time / 60)
  const secs = Math.floor(time % 60)
  const ms = Math.floor((time % 1) * 10)
  return `${secs}.${ms.toString().padStart(1, '0')}s`
}

onMounted(() => {
  loadHighScore()
})
</script>

<style scoped>
.game-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
  padding: 40px 20px;
  max-width: 500px;
}

h1 {
  font-size: 3rem;
  width: 100%;
  text-align: center;
  margin-bottom: 10px;
  background: linear-gradient(90deg, var(--accent), #9333ea);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.05em;
}

.timer-display, .playing-display, .results {
  text-align: center;
}

.setup-column {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  margin-bottom: 20px;
}

.time-label {
  font-size: 1.3rem;
  font-weight: bold;
  color: var(--text-h);
}

.time-select {
  padding: 12px 20px;
  font-size: 1.3rem;
  border: 2px solid var(--border);
  border-radius: 12px;
  background: var(--bg);
  color: var(--text-h);
  font-family: var(--mono);
  min-width: 100px;
}

.time-select:focus {
  outline: none;
  border-color: var(--accent);
}

.time-select:focus {
  outline: none;
  border-color: var(--accent);
}

.current-high {
  margin-top: 15px;
  font-size: 1.2rem;
  color: var(--accent);
  font-weight: bold;
}

.level {
  font-size: 2.5rem;
  font-weight: bold;
  margin: 15px 0;
  padding: 10px;
  background: rgba(255, 215, 0, 0.2);
  border-radius: 10px;
  border: 2px solid gold;
}

.timer {
  font-size: 3rem;
  font-weight: bold;
  color: #ef4444;
  font-family: var(--mono);
  margin-bottom: 20px;
}

.click-area {
  width: 300px;
  height: 200px;
  background: linear-gradient(45deg, var(--accent), #9333ea);
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: transform 0.1s, box-shadow 0.2s;
  transform: scale(var(--pulse-scale, 1));
  box-shadow: var(--shadow), 0 0 30px rgba(170, 59, 255, 0.3);
  user-select: none;
  position: relative;
  overflow: hidden;
}

.click-area:hover {
  transform: scale(1.02);
}

.click-area:active {
  transform: scale(0.98);
}

.click-text {
  font-size: 1.4rem;
  font-weight: bold;
  color: white;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
  margin-bottom: 10px;
}

.click-count {
  font-size: 2rem;
  color: white;
  font-weight: bold;
  font-family: var(--mono);
}

.cps {
  font-size: 3.5rem;
  font-weight: bold;
  color: var(--accent);
  font-family: var(--mono);
  margin-bottom: 10px;
}

.score, .high-score {
  font-size: 1.8rem;
  color: var(--text-h);
  margin-bottom: 8px;
}

.high-score {
  color: gold;
}

.control-btn {
  padding: 18px 60px;
  font-size: 1.4rem;
  font-weight: bold;
  background: var(--accent);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s;
  box-shadow: var(--shadow);
  font-family: var(--mono);
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

.wide-btn {
  padding-left: 80px;
  padding-right: 80px;
  min-width: 200px;
}

.control-btn:hover {
  background: #9333ea;
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(170, 59, 255, 0.4);
}

.start-btn {
  background: #10b981;
}

.start-btn:hover {
  background: #059669;
}

.instructions {
  color: var(--text);
  text-align: center;
  font-size: 1.1rem;
  max-width: 400px;
  margin-top: 20px;
}

@media (max-width: 768px) {
  .click-area {
    width: 250px;
    height: 160px;
  }
  
  h1 {
    font-size: 2rem;
  }
}
</style>

