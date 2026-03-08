<template>
    <div
        class="az-tile"
        :style="tileStyle"
        @click="emit('click', tile)"
    />
</template>

<script lang="ts" setup>
import { computed } from 'vue'
import type { Tile } from '@/components/GameBoard.vue'

const images = Object.freeze([
    new URL('@/assets/mint.png', import.meta.url).href,
    new URL('@/assets/rose.png', import.meta.url).href,
    new URL('@/assets/navy.png', import.meta.url).href
])

const props = defineProps<{
    tile: Tile
    tileSize: number
    gapX: number
    gapY: number
}>()

const emit = defineEmits<{
    (e: 'click', tile: Tile): void
}>()

const tileStyle = computed(() => {
    const left = props.gapX + props.tile.col * (props.tileSize + props.gapX)
    const top = props.gapY + props.tile.row * (props.tileSize + props.gapY)

    return {
        transform: `translate(${left}px, ${top}px)`,
        '--tile-image': `url(${images[props.tile.color]})`
    }
})
</script>

<style lang="scss" scoped>
.az-tile {
    position: absolute;
    width: 24px;
    height: 24px;
    cursor: pointer;
    transition: transform 220ms ease;

    &:before {
        content: '';
        position: absolute;
        left: 50%;
        top: 50%;
        width: 20px;
        height: 20px;
        transform: translate(-50%, -50%);
        background-image: var(--tile-image);
        background-size: contain;
        background-repeat: no-repeat;
        background-position: center;
    }
}
</style>