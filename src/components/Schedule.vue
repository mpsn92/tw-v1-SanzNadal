<script setup>
import { ref } from "vue";

const dias = ["Viernes 15", "Sábado 16", "Domingo 17"];
const diaActivo = ref("Viernes 15");

const programacion = {
  "Viernes 15": [
    { hora: "18:00", artista: "Apertura de Puertas", escenario: "Principal" },
    { hora: "20:00", artista: "The Midnight", escenario: "Principal" },
    { hora: "22:30", artista: "Arctic Monkeys", escenario: "Principal" },
  ],
  "Sábado 16": [
    { hora: "17:00", artista: "DJ Local", escenario: "Electrónica" },
    { hora: "19:00", artista: "Daft Punk (Tribute)", escenario: "Electrónica" },
    { hora: "23:00", artista: "Rosalía", escenario: "Principal" },
  ],
  "Domingo 17": [
    { hora: "12:00", artista: "Brunch Acústico", escenario: "Vip" },
    { hora: "18:00", artista: "Sorpresa Final", escenario: "Principal" },
  ],
};
</script>

<template>
  <section id="programacion" class="py-20 bg-gray-900 text-white">
    <div class="max-w-4xl mx-auto px-4">
      <h2 class="text-4xl font-black text-center mb-12 text-purple-400">
        PROGRAMACIÓN
      </h2>

      <!-- Pestañas (Ampliación) -->
      <div class="flex flex-wrap justify-center gap-2 mb-8">
        <button
          v-for="dia in dias"
          :key="dia"
          @click="diaActivo = dia"
          :class="[
            'px-6 py-2 rounded-full font-bold transition-all duration-300',
            diaActivo === dia
              ? 'bg-pink-600 text-white shadow-lg scale-105'
              : 'bg-gray-800 text-gray-400 hover:bg-gray-700',
          ]"
        >
          {{ dia }}
        </button>
      </div>

      <!-- Lista de eventos -->
      <div class="space-y-4">
        <div
          v-for="(evento, index) in programacion[diaActivo]"
          :key="index"
          class="flex flex-col sm:flex-row items-center justify-between bg-black/50 p-6 rounded-xl border border-gray-800 hover:border-pink-500/50 transition-colors"
        >
          <div class="text-2xl font-bold text-pink-400 w-24 mb-2 sm:mb-0">
            {{ evento.hora }}
          </div>
          <div class="flex-1 text-center sm:text-left">
            <h4 class="text-xl font-bold">{{ evento.artista }}</h4>
            <p class="text-sm text-gray-400">
              Escenario {{ evento.escenario }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
