<script setup>
const artistas = [
  {
    id: 1,
    nombre: "The Midnight",
    genero: "Synthwave",
    imagen:
      "https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?w=500",
  },
  {
    id: 2,
    nombre: "Arctic Monkeys",
    genero: "Indie Rock",
    imagen:
      "https://images.unsplash.com/photo-1501386761578-eac5c94b800a?w=500",
  },
  {
    id: 3,
    nombre: "Daft Punk (Tribute)",
    genero: "Electronic",
    imagen:
      "https://images.unsplash.com/photo-1470225620780-dba8ba36b745?w=500",
  },
  {
    id: 4,
    nombre: "Rosalía",
    genero: "Pop / Flamenco",
    imagen:
      "https://images.unsplash.com/photo-1514525253161-7a46d19cd819?w=500",
  },
];
</script>

<template>
  <section id="cartel" class="py-20 bg-black text-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <h2
        class="text-4xl md:text-5xl font-black text-center mb-12 text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-500"
      >
        CARTEL 2026
      </h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div
          v-for="artista in artistas"
          :key="artista.id"
          class="group relative rounded-2xl overflow-hidden cursor-pointer"
        >
          <img
            :src="artista.imagen"
            :alt="artista.nombre"
            class="w-full h-80 object-cover transition-transform duration-500 group-hover:scale-110"
          />
          <div
            class="absolute inset-0 bg-gradient-to-t from-black via-black/50 to-transparent opacity-80 group-hover:opacity-90 transition-opacity duration-300"
          ></div>
          <div
            class="absolute bottom-0 left-0 p-6 w-full transform translate-y-4 group-hover:translate-y-0 transition-transform duration-300"
          >
            <p
              class="text-pink-400 font-bold text-sm mb-1 uppercase tracking-wider"
            >
              {{ artista.genero }}
            </p>
            <h3 class="text-2xl font-black">{{ artista.nombre }}</h3>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
