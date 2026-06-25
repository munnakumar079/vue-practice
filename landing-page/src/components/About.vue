<template>
  <section class="about">
    <div class="container">

      <div class="about-image">
        <img
          src="https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=1200"
          alt="NGO Team"
        />
      </div>

      <div class="about-content">

        <span class="tag">
          ABOUT OUR NGO
        </span>

        <h2>
          Empowering Communities Through Education & Care
        </h2>

        <p>
          We are committed to creating sustainable change by
          supporting education, healthcare, food security,
          and community development programs for underserved
          families and children.
        </p>

        <div class="features">

          <div class="feature-card">
            <h3>10K+</h3>
            <p>Children Supported</p>
          </div>

          <div class="feature-card">
            <h3>500+</h3>
            <p>Active Volunteers</p>
          </div>

          <div class="feature-card">
            <h3>50+</h3>
            <p>Communities Reached</p>
          </div>

          <div class="feature-card">
            <h3>15+</h3>
            <p>Years Experience</p>
          </div>

        </div>

        <button class="btn">
          Learn More
        </button>

      </div>

    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>

.about {
  padding: 100px 20px;
  background: #f8fafc;
}

.container {
  max-width: 1200px;
  margin: auto;

  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.about-image img {
  width: 100%;
  border-radius: 20px;
  display: block;
}

.tag {
  display: inline-block;
  background: #dcfce7;
  color: #15803d;
  padding: 8px 16px;
  border-radius: 30px;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 20px;
}

.about-content h2 {
  font-size: 42px;
  line-height: 1.3;
  margin-bottom: 20px;
  color: #111827;
}

.about-content p {
  font-size: 17px;
  color: #6b7280;
  line-height: 1.8;
  margin-bottom: 35px;
}

.features {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 20px;
  margin-bottom: 35px;
}

.feature-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow:
    0 5px 20px rgba(0,0,0,.05);
}

.feature-card h3 {
  font-size: 28px;
  color: #16a34a;
  margin-bottom: 8px;
}

.feature-card p {
  margin: 0;
  font-size: 14px;
}

.btn {
  background: #16a34a;
  color: white;
  border: none;
  padding: 14px 30px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

.btn:hover {
  background: #15803d;
}

@media (max-width: 768px) {

  .container {
    grid-template-columns: 1fr;
  }

  .about-content h2 {
    font-size: 32px;
  }

  .features {
    grid-template-columns: 1fr;
  }

}
</style>