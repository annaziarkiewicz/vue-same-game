<template>
    <div class="az-board">
        <GameTile
            v-for="tile in tiles"
            :key="tile.id"
            :tile="tile"
            :tile-size="tileSize"
            :gap-x="gapX"
            :gap-y="gapY"
            @click="onTileClick"
        />
    </div>
</template>

<script lang="ts" setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import GameTile from '@/components/GameTile.vue'

export type Tile = {
    id: number
    row: number
    col: number
    color: number
}

const props = defineProps<{
    paused: boolean
    timeLeft: number
}>()

const emit = defineEmits<{
    (e: 'move'): void
    (e: 'togglePause'): void
    (e: 'lostLife'): void
    (e: 'levelComplete'): void
}>()

const tileSize = 24
const cols = 15
const rows = 25
const centerCol = 7

const boardWidth = 400
const boardHeight = 616

const gapX = (boardWidth - cols * tileSize) / (cols + 1)
const gapY = (boardHeight - rows * tileSize) / (rows + 1)

let nextId = 1
let isAnimating = false

const createTiles = (): Tile[] => {
    const arr: Tile[] = []

    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            arr.push({
                id: nextId++,
                row: r,
                col: c,
                color: Math.floor(Math.random() * 3)
            })
        }
    }

    return arr
}

const tiles = ref<Tile[]>([])

const tileMap = computed(() => {
    const map = new Map<string, Tile>()
    tiles.value.forEach(tile => {
        map.set(`${tile.row}-${tile.col}`, tile)
    })
    return map
})

const getTile = (row: number, col: number) =>
    tileMap.value.get(`${row}-${col}`)

const getGroup = (row: number, col: number, color: number): Tile[] => {
    const visited = new Set<string>()
    const queue: [number, number][] = [[row, col]]
    const group: Tile[] = []

    while (queue.length) {
        const [r, c] = queue.shift()!
        const key = `${r}-${c}`

        if (visited.has(key)) continue

        const tile = getTile(r, c)
        if (!tile || tile.color !== color) continue

        visited.add(key)
        group.push(tile)

        queue.push([r - 1, c])
        queue.push([r + 1, c])
        queue.push([r, c - 1])
        queue.push([r, c + 1])
    }

    return group
}

const hasPossibleMove = () => {
    const visited = new Set<string>()

    for (const tile of tiles.value) {
        const key = `${tile.row}-${tile.col}`
        if (visited.has(key)) continue

        const group = getGroup(tile.row, tile.col, tile.color)
        group.forEach(t => visited.add(`${t.row}-${t.col}`))

        if (group.length >= 2) return true
    }

    return false
}

const generateBoard = () => {
    let board: Tile[]

    do {
        board = createTiles()
        tiles.value = board
    } while (!hasPossibleMove())
}

const applyGravity = () => {
    for (let c = 0; c < cols; c++) {
        const column = tiles.value
            .filter(tile => tile.col === c)
            .sort((a, b) => b.row - a.row)

        column.forEach((tile, index) => {
            tile.row = rows - 1 - index
        })
    }
}

const isColumnEmpty = (col: number) =>
    !tiles.value.some(tile => tile.col === col)

const collapseTowardCenter = () => {
    const columns: number[] = []

    for (let c = 0; c < cols; c++) {
        if (!isColumnEmpty(c)) columns.push(c)
    }

    if (!columns.length) return

    let centerSource = centerCol

    if (isColumnEmpty(centerCol)) {
        const left = columns.filter(c => c < centerCol).pop()
        const right = columns.find(c => c > centerCol)

        if (left !== undefined) centerSource = left
        else if (right !== undefined) centerSource = right
    }

    const ordered: number[] = [centerSource]

    const leftCols = columns.filter(c => c < centerSource).reverse()
    const rightCols = columns.filter(c => c > centerSource)

    ordered.unshift(...leftCols)
    ordered.push(...rightCols)

    const mapping = new Map<number, number>()

    let writeLeft = centerCol - 1
    let writeRight = centerCol + 1

    ordered.forEach(col => {
        if (col === centerSource) mapping.set(col, centerCol)
        else if (col < centerSource) {
            mapping.set(col, writeLeft)
            writeLeft--
        } else {
            mapping.set(col, writeRight)
            writeRight++
        }
    })

    tiles.value.forEach(tile => {
        const newCol = mapping.get(tile.col)
        if (newCol !== undefined) tile.col = newCol
    })
}

const delay = (ms: number) =>
    new Promise(resolve => setTimeout(resolve, ms))

const onTileClick = async (tile: Tile) => {
    if (props.paused || isAnimating) return

    const group = getGroup(tile.row, tile.col, tile.color)
    if (group.length < 2) return

    isAnimating = true

    const ids = new Set(group.map(t => t.id))
    tiles.value = tiles.value.filter(tile => !ids.has(tile.id))

    emit('move')

    await delay(180)
    if (props.paused) {
        isAnimating = false
        return
    }

    applyGravity()

    await delay(220)
    if (props.paused) {
        isAnimating = false
        return
    }

    collapseTowardCenter()

    if (tiles.value.length === 0) {
        emit('levelComplete')
        isAnimating = false
        return
    }

    if (!hasPossibleMove()) {
        emit('lostLife')
    }

    isAnimating = false
}

const handleKey = (e: KeyboardEvent) => {
    if (e.code === 'Space') {
        if (e.repeat) return
        e.preventDefault()
        emit('togglePause')
    }
}

watch(
    () => props.timeLeft,
    value => {
        if (value === 0) emit('lostLife')
    }
)

onMounted(() => {
    generateBoard()
    window.addEventListener('keydown', handleKey)
})

onUnmounted(() => {
    window.removeEventListener('keydown', handleKey)
})
</script>

<style lang="scss" scoped>
.az-board {
    position: relative;
    overflow: hidden;
    width: 400px;
    height: 616px;
    background: $color-milk-200;
}
</style>