<template>
  <div class="container">
    <Home />
  </div>
</template>

<script setup>
import Home from "./pages/Home.vue"
</script>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

body{
  font-family:
    Inter,
    sans-serif;

  background:
    linear-gradient(
      135deg,
      #eef2ff,
      #f8fafc
    );

  min-height:100vh;
}

.container{
  max-width:1100px;
  margin:auto;
  padding:30px 20px;
}
</style>