<template>
    <div class="az-dashboard">
        <div class="az-dashboard__moves">
            Moves: {{ moves }}
        </div>

        <div
            v-if="paused"
            class="az-dashboard__paused"
        >
            Paused
        </div>

        <div
            v-else
            class="az-dashboard__level"
        >
            Level {{ level }}
        </div>

        <div class="az-dashboard__time">
            Time left: {{ formattedTime }}
        </div>
    </div>
</template>

<script lang="ts" setup>
import { computed } from 'vue'

const props = defineProps<{
    moves: number
    level: number
    paused: boolean
    timeLeft: number
}>()

const formattedTime = computed((): string => {
    const minutes = Math.floor(props.timeLeft / 60)
    const seconds = props.timeLeft % 60
    return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
})
</script>

<style lang="scss" scoped>
.az-dashboard {
    width: 100%;
    height: 24px;
    padding: 0 8px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: $color-grey-200;
    font-size: 13px;
    font-weight: 400;
    color: $color-grey-400;

    & > div {
        width: 120px;
    }

    &__paused {
        font-weight: 700;
        text-align: center;
        text-transform: uppercase;
    }

    &__level {
        text-align: center;
    }

    &__time {
        text-align: right;
    }
}
</style>