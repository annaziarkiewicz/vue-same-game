<template>
    <section class="az-game">
        <GameDashboard
            :moves="moves"
            :level="level"
            :paused="paused"
            :time-left="timeLeft"
        />

        <GameBoard
            :key="gameBoardKey"
            :paused="paused"
            :time-left="timeLeft"
            @move="onMove"
            @lostLife="onLostLife"
            @levelComplete="onLevelComplete"
            @togglePause="onTogglePause"
        />

        <GameScreen
            v-if="showScreen"
            :level="level"
            :time-left="timeLeft"
            :is-win="isWin"
            :level-lost="levelLost"
            :button-text="buttonText"
            @startGame="startGame"
            @nextLevel="nextLevel"
        />
    </section>
</template>

<script lang="ts" setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import GameDashboard from '@/components/GameDashboard.vue'
import GameBoard from '@/components/GameBoard.vue'
import GameScreen from '@/components/GameScreen.vue'

const moves = ref(0)
const level = ref(1)
const paused = ref(true)
const timeLeft = ref(120)

const showScreen = ref(true)
const levelLost = ref(false)
const isWin = ref(false)

const gameBoardKey = ref(0)

let timer: number | null = null
let screenTimeout: number | null = null

const buttonText = computed(() => {
    if (isWin.value) return 'Next level'
    if (levelLost.value) return 'Start Over'
    return 'Start Game'
})

const onMove = () => {
    moves.value++
}

const resetState = () => {
    moves.value = 0
    timeLeft.value = 120
    paused.value = false
    showScreen.value = false
    levelLost.value = false
    isWin.value = false
    gameBoardKey.value++
}

const startGame = () => {
    level.value = 1
    resetState()
}

const nextLevel = () => {
    level.value++
    resetState()
}

const showEndScreen = () => {
    if (screenTimeout) clearTimeout(screenTimeout)

    screenTimeout = window.setTimeout(() => {
        showScreen.value = true
    }, 500)
}

const onLostLife = () => {
    paused.value = true
    levelLost.value = true
    isWin.value = false
    showEndScreen()
}

const onLevelComplete = () => {
    paused.value = true
    isWin.value = true
    levelLost.value = false
    showEndScreen()
}

const onTogglePause = () => {
    paused.value = !paused.value
}

const startTimer = () => {
    timer = window.setInterval(() => {
        if (paused.value) return

        if (timeLeft.value > 0) {
            timeLeft.value--
        } else {
            onLostLife()
        }
    }, 1000)
}

onMounted(() => {
    startTimer()
})

onUnmounted(() => {
    if (timer) clearInterval(timer)
    if (screenTimeout) clearTimeout(screenTimeout)
})
</script>

<style lang="scss" scoped>
.az-game {
    position: relative;
}
</style>