<script setup>
const entradas = [
  {
    id: 1,
    tipo: "Abono General",
    precio: 85,
    caracteristicas: [
      "3 días de festival",
      "Acceso a escenario principal",
      "Zona de restauración",
    ],
    destacado: false,
  },
  {
    id: 2,
    tipo: "Abono VIP",
    precio: 150,
    caracteristicas: [
      "Todo lo del General",
      "Acceso a zona VIP",
      "Baños exclusivos",
      "Entrada rápida",
    ],
    destacado: true,
  },
  {
    id: 3,
    tipo: "Abono Premium",
    precio: 250,
    caracteristicas: [
      "Todo lo del VIP",
      "Meet & Greet con artistas",
      "Barra libre (hasta 23:00)",
    ],
    destacado: false,
  },
];
</script>

<template>
  <section id="tickets" class="py-20 bg-black text-white relative">
    <div class="max-w-6xl mx-auto px-4">
      <h2
        class="text-4xl md:text-5xl font-black text-center mb-16 text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-500"
      >
        CONSIGUE TU ENTRADA
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-center">
        <div
          v-for="entrada in entradas"
          :key="entrada.id"
          :class="[
            'rounded-3xl p-8 transition-all duration-300 hover:scale-105',
            entrada.destacado
              ? 'bg-gradient-to-b from-purple-800 to-indigo-900 border-2 border-pink-500 shadow-[0_0_30px_rgba(219,39,119,0.3)] md:-translate-y-4'
              : 'bg-gray-900 border border-gray-800',
          ]"
        >
          <!-- Etiqueta Recomendada -->
          <div
            v-if="entrada.destacado"
            class="bg-pink-500 text-white text-xs font-bold uppercase tracking-wider py-1 px-3 rounded-full inline-block mb-4"
          >
            Recomendado
          </div>

          <h3 class="text-2xl font-bold mb-2">{{ entrada.tipo }}</h3>
          <div class="text-5xl font-black mb-6">
            {{ entrada.precio }}<span class="text-2xl text-gray-400">€</span>
          </div>

          <ul class="space-y-3 mb-8">
            <li
              v-for="(carac, index) in entrada.caracteristicas"
              :key="index"
              class="flex items-center text-sm"
            >
              <svg
                class="w-5 h-5 text-pink-500 mr-2 flex-shrink-0"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M5 13l4 4L19 7"
                ></path>
              </svg>
              {{ carac }}
            </li>
          </ul>

          <button
            :class="[
              'w-full py-3 rounded-xl font-bold transition-colors duration-300',
              entrada.destacado
                ? 'bg-pink-500 hover:bg-pink-600 text-white'
                : 'bg-gray-800 hover:bg-gray-700 text-white',
            ]"
          >
            Comprar
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
