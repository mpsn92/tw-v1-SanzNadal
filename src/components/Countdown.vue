<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const days = ref("00");
const hours = ref("00");
const minutes = ref("00");
const seconds = ref("00");
let timer = null;

// Fecha objetivo: 15 de Julio de 2026 a las 20:00
const targetDate = new Date("2026-07-15T20:00:00").getTime();

const updateTimer = () => {
  const now = new Date().getTime();
  const distance = targetDate - now;

  if (distance < 0) {
    clearInterval(timer);
    return;
  }

  days.value = Math.floor(distance / (1000 * 60 * 60 * 24))
    .toString()
    .padStart(2, "0");
  hours.value = Math.floor(
    (distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60),
  )
    .toString()
    .padStart(2, "0");
  minutes.value = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60))
    .toString()
    .padStart(2, "0");
  seconds.value = Math.floor((distance % (1000 * 60)) / 1000)
    .toString()
    .padStart(2, "0");
};

onMounted(() => {
  updateTimer();
  timer = setInterval(updateTimer, 1000);
});

onUnmounted(() => {
  if (timer) clearInterval(timer);
});
</script>

<template>
  <div class="bg-black text-white py-12 border-y border-purple-900/50">
    <div class="max-w-4xl mx-auto text-center px-4">
      <h3
        class="text-2xl md:text-3xl font-bold mb-8 text-purple-400 uppercase tracking-widest"
      >
        Faltan para el festival
      </h3>
      <div class="grid grid-cols-4 gap-2 md:gap-8">
        <div
          class="bg-gray-900 rounded-xl p-4 md:p-6 shadow-lg border border-gray-800"
        >
          <div class="text-3xl md:text-5xl font-black text-pink-500">
            {{ days }}
          </div>
          <div class="text-xs md:text-sm text-gray-400 mt-2 uppercase">
            Días
          </div>
        </div>
        <div
          class="bg-gray-900 rounded-xl p-4 md:p-6 shadow-lg border border-gray-800"
        >
          <div class="text-3xl md:text-5xl font-black text-pink-500">
            {{ hours }}
          </div>
          <div class="text-xs md:text-sm text-gray-400 mt-2 uppercase">
            Horas
          </div>
        </div>
        <div
          class="bg-gray-900 rounded-xl p-4 md:p-6 shadow-lg border border-gray-800"
        >
          <div class="text-3xl md:text-5xl font-black text-pink-500">
            {{ minutes }}
          </div>
          <div class="text-xs md:text-sm text-gray-400 mt-2 uppercase">
            Minutos
          </div>
        </div>
        <div
          class="bg-gray-900 rounded-xl p-4 md:p-6 shadow-lg border border-gray-800"
        >
          <div class="text-3xl md:text-5xl font-black text-pink-500">
            {{ seconds }}
          </div>
          <div class="text-xs md:text-sm text-gray-400 mt-2 uppercase">
            Segundos
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
