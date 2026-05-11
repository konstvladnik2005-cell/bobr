<template>
  <div class="game">
    <h1>поймай героя</h1>

    <div class="stats">
      <div class="stat-hit">✔️ {{ hits }}</div>
      <div class="stat-miss">⭕ {{ misses }}</div>
      <div class="stat-time">⏱️ {{ timeLeft.toFixed(1) }}с</div>
      <div class="stat-points">⭐ Очки: {{ totalPoints }}</div>
    </div>

    <div class="skins">
      <button
        v-for="s in skins"
        :key="s.id"
        @click="trySelectSkin(s)"
        :class="{ active: currentSkin.id === s.id, locked: !s.unlocked }"
        :disabled="!s.unlocked"
      >
        <img v-if="s.image" :src="s.image" class="skin-image" alt="skin">
        <span v-else class="skin-emoji">{{ s.emoji }}</span>
        <span class="skin-name">{{ s.name }}</span>
        <span v-if="!s.unlocked" class="lock-info">🔒 {{ s.unlockScore }}⭐</span>
        <span v-else class="unlock-info">✔️</span>
      </button>
    </div>

    <div class="difficulty-info">
      <span>📊 Сложность меняется со скином:</span>
      <span class="difficulty-easy">🐱 кисик — noob</span>
      <span class="difficulty-medium">🍉 арбуз — pro</span>
      <span class="difficulty-hard">🧙 инвокок — cheater</span>
      <span class="difficulty-extreme">😎 димка — got</span>
    </div>

    <div class="grid">
      <div
        v-for="i in 9"
        :key="i"
        class="cell"
        :class="{ active: activeIndex === i - 1 }"
        @click="hit(i - 1)"
      >
        <img
          v-if="activeIndex === i - 1 && currentSkin.image"
          :src="currentSkin.image"
          class="cell-image"
          alt="character"
        >
        <span v-else-if="activeIndex === i - 1" class="cell-emoji">{{ currentSkin.emoji }}</span>
      </div>
    </div>

    <button class="reset-btn" @click="resetGame"> искать игру</button>

    <div class="leaderboard">
      <h3>🏆 чемпионы</h3>
      <div v-for="(p, i) in topPlayers" :key="i" class="leaderboard-item">
        {{ i + 1 }}. {{ p.name }} - {{ p.score }} 🎯 (сложность: {{ p.difficulty }})
      </div>

      <div v-if="gameOver" class="save">
        <input v-model="playerName" placeholder="Ваше имя" maxlength="10">
        <button @click="saveRecord">📝 доска почета</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
const difficulties = {
  1: { name: 'лёгкая', spawnMin: 700, spawnMax: 1000, timeLeft: 1.2, color: '#22c55e' },
  2: { name: 'средняя', spawnMin: 500, spawnMax: 800, timeLeft: 0.9, color: '#f97316' },
  3: { name: 'сложная', spawnMin: 350, spawnMax: 600, timeLeft: 0.7, color: '#ef4444' },
  4: { name: 'экстрим', spawnMin: 200, spawnMax: 400, timeLeft: 0.5, color: '#aa3bff' }
}
const skins = ref([
  { 
    id: 1, name: 'кисик', emoji: '🐱', image: '/pudge.png', 
    unlocked: true, unlockScore: 0, difficultyId: 1 
  },
  { 
    id: 2, name: 'арбуз', emoji: '🍉', image: '/arbyz.png', 
    unlocked: false, unlockScore: 5, difficultyId: 2 
  },
  { 
    id: 3, name: 'инвокок', emoji: '🧙', image: '/invoker.png', 
    unlocked: false, unlockScore: 10, difficultyId: 3 
  },
  { 
    id: 4, name: 'димка', emoji: '😎', image: '/dimka.png', 
    unlocked: false, unlockScore: 100, difficultyId: 4 
  }
])
const currentSkin = ref(skins.value[0])
const totalPoints = ref(0)
const currentDifficulty = computed(() => {
  return difficulties[currentSkin.value.difficultyId] || difficulties[1]
})
function loadSkins() {
  const savedSkins = localStorage.getItem('game_skins')
  if (savedSkins) {
    const parsed = JSON.parse(savedSkins)
    skins.value = skins.value.map(skin => {
      const saved = parsed.find(s => s.id === skin.id)
      return saved || skin
    })
  }
  const savedCurrentSkin = localStorage.getItem('game_current_skin')
  if (savedCurrentSkin) {
    const found = skins.value.find(s => s.id === JSON.parse(savedCurrentSkin).id)
    if (found && found.unlocked) {
      currentSkin.value = found
    }
  }
}
function saveSkins() {
  localStorage.setItem('game_skins', JSON.stringify(skins.value))
  localStorage.setItem('game_current_skin', JSON.stringify(currentSkin.value))
  localStorage.setItem('game_total_points', totalPoints.value)
}
function trySelectSkin(skin) {
  if (skin.unlocked) {
    currentSkin.value = skin
    saveSkins()
    // Перезапускаем игру с новой сложностью
    if (gameActive && !gameOver.value) {
      restartGameWithNewDifficulty()
    }
  } else {
    alert(`🔒 Скин "${skin.name}" разблокируется после ${skin.unlockScore} попаданий! Сейчас у тебя ${totalPoints.value}⭐`)
  }
}
function restartGameWithNewDifficulty() {
  const wasGameActive = gameActive
  gameActive = false
  clearTimeout(spawnTimer)
  clearInterval(reactionTimer)
  
  activeIndex.value = null
  timeLeft.value = currentDifficulty.value.timeLeft
  
  gameActive = true
  if (!gameOver.value) {
    startLoop()
  }
}

function checkUnlocks() {
  let newUnlock = false
  skins.value.forEach(skin => {
    if (!skin.unlocked && totalPoints.value >= skin.unlockScore) {
      skin.unlocked = true
      newUnlock = true
      alert(`🎉 ПОЗДРАВЛЯЮ! Ты разблокировал скин "${skin.name}" (сложность: ${difficulties[skin.difficultyId].name})!`)
    }
  })
  if (newUnlock) {
    saveSkins()
  }
}
const activeIndex = ref(null)
const hits = ref(0)
const misses = ref(0)
const timeLeft = ref(1)
const gameOver = ref(false)

let spawnTimer = null
let reactionTimer = null
let gameActive = true

function spawn() {
  if (!gameActive) return
  
  if (activeIndex.value !== null) {
    clearInterval(reactionTimer)
  }
  
  activeIndex.value = Math.floor(Math.random() * 9)
  timeLeft.value = currentDifficulty.value.timeLeft
  
  reactionTimer = setInterval(() => {
    if (!gameActive || activeIndex.value === null) {
      clearInterval(reactionTimer)
      return
    }
    
    timeLeft.value -= 0.05
    if (timeLeft.value <= 0) {
      clearInterval(reactionTimer)
      misses.value++
      activeIndex.value = null
      checkGameOver()
    }
  }, 50)
}

function hit(index) {
  if (!gameActive || gameOver.value) return
  
  if (activeIndex.value === index) {
    hits.value++
    totalPoints.value++
    clearInterval(reactionTimer)
    activeIndex.value = null
    checkUnlocks()
    saveSkins()
    checkGameOver()
  } else if (activeIndex.value !== null) {
    misses.value++
    clearInterval(reactionTimer)
    activeIndex.value = null
    checkGameOver()
  }
}

function checkGameOver() {
  if (hits.value >= 10 || misses.value >= 3) {
    gameActive = false
    gameOver.value = true
    clearTimeout(spawnTimer)
    clearInterval(reactionTimer)
    activeIndex.value = null
  }
}

function startLoop() {
  function loop() {
    if (!gameActive || gameOver.value) return
    spawn()
    const min = currentDifficulty.value.spawnMin
    const max = currentDifficulty.value.spawnMax
    const delay = Math.random() * (max - min) + min
    spawnTimer = setTimeout(loop, delay)
  }
  loop()
}
const topPlayers = ref([])
const playerName = ref('')

function loadScores() {
  const saved = localStorage.getItem('game_scores')
  if (saved) {
    topPlayers.value = JSON.parse(saved)
  }
}

function saveRecord() {
  if (!playerName.value.trim()) playerName.value = 'Аноним'
  
  const newScore = {
    name: playerName.value.slice(0, 10),
    score: hits.value,
    totalPoints: totalPoints.value,
    difficulty: currentDifficulty.value.name,
    skin: currentSkin.value.name
  }
  
  topPlayers.value.push(newScore)
  topPlayers.value.sort((a, b) => b.score - a.score)
  topPlayers.value = topPlayers.value.slice(0, 5)
  
  localStorage.setItem('game_scores', JSON.stringify(topPlayers.value))
  gameOver.value = false
  resetGame()
}

function resetGame() {
  gameActive = false
  clearTimeout(spawnTimer)
  clearInterval(reactionTimer)
  
  hits.value = 0
  misses.value = 0
  activeIndex.value = null
  timeLeft.value = currentDifficulty.value.timeLeft
  gameOver.value = false
  playerName.value = ''
  
  gameActive = true
  startLoop()
}

function loadTotalPoints() {
  const saved = localStorage.getItem('game_total_points')
  if (saved) {
    totalPoints.value = parseInt(saved)
    checkUnlocks()
  }
}
onMounted(() => {
  loadScores()
  loadSkins()
  loadTotalPoints()
  startLoop()
})

onUnmounted(() => {
  gameActive = false
  clearTimeout(spawnTimer)
  clearInterval(reactionTimer)
})
</script>

<style scoped>
@import './style.css';
</style>