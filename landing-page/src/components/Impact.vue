<template>
  <section class="impact">

    <div class="container">

      <div class="section-header">

        <span class="tag">
          OUR IMPACT
        </span>

        <h2>
          Creating Real Change In Communities
        </h2>

        <p>
          Over the years, our initiatives have positively
          impacted thousands of lives through education,
          healthcare and community support programs.
        </p>

      </div>

      <div class="stats-grid">

        <div
          class="stat-card"
          v-for="item in stats"
          :key="item.id"
        >
          <h3>{{ item.number }}</h3>
          <h4>{{ item.title }}</h4>
          <p>{{ item.description }}</p>
        </div>

      </div>

    </div>

  </section>
</template>

<script setup>
const stats = [
  {
    id: 1,
    number: "10K+",
    title: "Children Supported",
    description: "Access to education and learning resources."
  },

  {
    id: 2,
    number: "500+",
    title: "Volunteers",
    description: "Dedicated individuals driving change."
  },

  {
    id: 3,
    number: "50+",
    title: "Communities",
    description: "Rural and urban communities empowered."
  },

  {
    id: 4,
    number: "15+",
    title: "Years Experience",
    description: "Serving communities with dedication."
  }
]
</script>

<style scoped>

.impact {
  padding: 100px 20px;
  background: #f8fafc;
}

.container {
  max-width: 1200px;
  margin: auto;
}

.section-header {
  max-width: 750px;
  margin: auto;
  text-align: center;
  margin-bottom: 60px;
}

.tag {
  display: inline-block;
  padding: 8px 16px;
  background: #dcfce7;
  color: #15803d;
  border-radius: 30px;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 20px;
}

.section-header h2 {
  font-size: 42px;
  margin-bottom: 20px;
  color: #111827;
}

.section-header p {
  color: #6b7280;
  line-height: 1.8;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 25px;
}

.stat-card {
  background: white;
  padding: 35px 25px;
  border-radius: 20px;
  text-align: center;

  box-shadow:
    0 10px 30px rgba(0,0,0,.05);

  transition: .3s;
}

.stat-card:hover {
  transform: translateY(-10px);
}

.stat-card h3 {
  font-size: 48px;
  color: #16a34a;
  margin-bottom: 10px;
}

.stat-card h4 {
  margin-bottom: 10px;
  color: #111827;
}

.stat-card p {
  color: #6b7280;
  font-size: 14px;
  line-height: 1.6;
}

@media (max-width: 992px) {

  .stats-grid {
    grid-template-columns: repeat(2,1fr);
  }

}

@media (max-width: 768px) {

  .section-header h2 {
    font-size: 32px;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

}
</style>