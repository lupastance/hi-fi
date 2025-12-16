<script setup>
import { ref } from 'vue'

const bottom = ref(0)
const MAX = 100
const STEP = 10
const MIN = 0

const subir = () => {
    if (bottom.value < MAX) {
        bottom.value += STEP
    }
}

const bajar = () => {
    if (bottom.value > MIN) {
        bottom.value -= STEP
    }
}
</script>

<template>
    <div id="pletina">
        <button
            @click="subir"
            :disabled="bottom >= 100"
        >
            Push me ☀️
        </button>

        <div
            id="medidor"

        >

        </div>

        <p 
            class="prueba"
            :style="{ bottom: bottom + '%' }"
        >
            Hola
        </p>

        <button
            @click="bajar"
            :disabled="bottom <= 0"
        >
            Push me 🌙
        </button>
    </div>
</template>

<style>
#medidor {
    background-color: black;
    width: 20px;
    height: 20px;
}
#pletina {
    border: solid 2px red;
    height: 200px;
    position: relative;
}

.prueba {
    position: absolute;
    transition: bottom 0.3s ease;
}

button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}
</style>
