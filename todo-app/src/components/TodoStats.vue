<template>
  <div class="stats">
    <div class="card">
      <h3>{{ total }}</h3>
      <p>Total</p>
    </div>

    <div class="card">
      <h3>{{ completed }}</h3>
      <p>Completed</p>
    </div>

    <div class="card">
      <h3>{{ remaining }}</h3>
      <p>Remaining</p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  total:Number,
  completed:Number,
  remaining:Number
})
</script>

<style scoped>
.stats{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:20px;
  margin-top:25px;
}

.card{
  background:white;
  padding:20px;
  border-radius:20px;
  text-align:center;
}

.card h3{
  font-size:30px;
}

@media(max-width:768px){
  .stats{
    grid-template-columns:1fr;
  }
}
</style>