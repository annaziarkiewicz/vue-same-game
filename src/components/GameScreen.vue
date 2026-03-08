<template>
    <div
        class="az-game-screen"
        :class="{ 'az-game-screen--lost': levelLost }"
    >
        <div class="az-game-screen__box">
            <template v-if="!isWin && !levelLost">
                <div class="az-game-screen__heading">
                    Vue.js Same Game
                </div>

                <div class="az-game-screen__subtitle">
                    This is a classic puzzle game where you remove groups of matching cat tiles.
                    Clear the entire board by planning your moves carefully - one wrong decision can leave you with lonely cats that can't be matched.
                </div>
            </template>

            <template v-else-if="isWin">
                <div class="az-game-screen__heading">
                    Level {{ level + 1 }}
                </div>

                <div class="az-game-screen__subtitle">
                    Ready for the next challenge?
                </div>
            </template>

            <template v-else>
                <div class="az-game-screen__heading">
                    {{ timeLeft > 0 ? 'No more moves' : "Time's up!" }}
                </div>

                <div class="az-game-screen__subtitle">
                    You left lonely cats behind.
                </div>
            </template>

            <div class="az-game-screen__action">
                <button
                    class="az-game-screen__button"
                    :class="buttonClass"
                    @click="handleClick"
                >
                    {{ buttonText }}
                </button>
            </div>
        </div>
    </div>
</template>

<script lang="ts" setup>
import { computed } from 'vue'

const props = defineProps<{
    level: number
    timeLeft: number
    isWin: boolean
    levelLost: boolean
    buttonText: string
}>()

const emit = defineEmits<{
    (e: 'startGame'): void
    (e: 'nextLevel'): void
}>()

const buttonClass = computed(() =>
    props.levelLost
        ? 'az-game-screen__button--rose'
        : 'az-game-screen__button--mint'
)

const handleClick = (): void => {
    if (props.levelLost) {
        emit('startGame')
        return
    }

    if (props.isWin) {
        emit('nextLevel')
        return
    }

    emit('startGame')
}
</script>

<style lang="scss" scoped>
.az-game-screen {
    position: absolute;
    inset: 0;
    display: flex;

    &:after {
        content: '';
        position: absolute;
        bottom: 10px;
        right: -106px;
        transform: rotate(-15deg);
        pointer-events: none;
        width: 192px;
        height: 190px;
        background-image: url('@/assets/normal-navy.png');
        background-repeat: no-repeat;
        background-size: contain;

        @media (max-width: 400px) {
            display: none;
        }
    }

    &--lost {
        &:after {
            background-image: url('@/assets/lonely-navy.png');
        }

        .az-game-screen__box {
            &:before {
                background-image: url('@/assets/lonely-rose.png');
            }

            &:after {
                background-image: url('@/assets/lonely-mint.png');
            }
        }
    }

    &__box {
        position: relative;
        width: 100%;
        height: 100%;
        padding: 0 48px;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        gap: 16px;
        background: $color-milk-200;

        &:before,
        &:after {
            content: '';
            position: absolute;
            pointer-events: none;
            width: 192px;
            height: 190px;
            background-repeat: no-repeat;
            background-size: contain;

            @media (max-width: 400px) {
                display: none;
            }
        }

        &:before {
            top: 210px;
            left: -130px;
            transform: rotate(-15deg);
            background-image: url('@/assets/normal-rose.png');
        }

        &:after {
            top: 20px;
            right: -105px;
            transform: rotate(15deg);
            background-image: url('@/assets/normal-mint.png');
        }
    }

    &__heading {
        font-size: 32px;
        font-weight: 700;
        line-height: 1em;
        color: $color-milk-500;
        text-align: center;
    }

    &__subtitle {
        padding: 0 12px;
        font-size: 13px;
        font-weight: 200;
        line-height: 1.5em;
        color: $color-grey-400;
        text-align: center;
    }

    &__action {
        width: 100%;
        display: flex;
        flex-direction: column;
    }

    &__button {
        width: 100%;
        padding: 16px;
        border-radius: 12px;
        font-size: 18px;
        font-weight: 500;
        text-transform: uppercase;
        transition: 0.5s;

        &--rose {
            background: $color-rose-200;

            &:hover {
                background: $color-rose-300;
            }
        }

        &--mint {
            background: $color-mint-300;

            &:hover {
                background: $color-mint-400;
            }
        }
    }
}
</style>