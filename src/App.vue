<script setup>
import Header from "./components/Header.vue";
import Countdown from "./components/Countdown.vue";
import Lineup from "./components/Lineup.vue";
import Schedule from "./components/Schedule.vue";
import Tickets from "./components/Tickets.vue";
import Footer from "./components/Footer.vue";
</script>

<template>
  <div class="bg-black min-h-screen font-sans antialiased">
    <Header />
    <Countdown />
    <Lineup />
    <Schedule />
    <Tickets />
    <Footer />
  </div>
</template>
