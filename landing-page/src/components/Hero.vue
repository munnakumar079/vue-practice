<template>
  <section class="hero">

    <div class="hero-container" id="about">

      <!-- Left Content -->
      <div class="hero-content">

        <div class="badge">
          ❤️ Trusted NGO Since 2010
        </div>

        <h1>
          Building A Better Future
          For Every Child &
          Community
        </h1>

        <p>
          Together we can create meaningful change through
          education, healthcare, nutrition, and community
          empowerment programs. Join us in transforming lives.
        </p>

        <div class="hero-buttons">

          <button class="primary-btn">
            Donate Now
          </button>

          <button class="secondary-btn">
            Become Volunteer
          </button>

        </div>

      

        <div class="trust-bar">

          <div>⭐ 4.9 Rating</div>

          <div>🏆 Excellence Award</div>

          <div>🤝 500+ Volunteers</div>

        </div>

      </div>

      <!-- Right Image -->
      <div class="hero-image">

        <img
          src="https://images.unsplash.com/photo-1488521787991-ed7bbaae773c?w=1200"
          alt="NGO"
        >

        <!-- Donation Card -->

        <div class="donation-card">

          <h4>Donation Goal</h4>

          <h3>₹8,50,000</h3>

          <div class="progress-bar">
            <div class="progress-fill"></div>
          </div>

          <p>85% of ₹10,00,000 Target</p>

        </div>

        <!-- Volunteer Card -->

        <div class="volunteer-card">

          <h4>🎉 New Volunteers</h4>

          <p>
            +120 Joined This Month
          </p>

        </div>

      </div>

    </div>

  </section>
</template>

<script setup>
</script>

<style scoped>

.hero {
  position: relative;
  overflow: hidden;

  background:
    linear-gradient(
      135deg,
      #f0fdf4,
      #ffffff,
      #ecfeff
    );

  padding: 100px 20px;
}

.hero::before {
  content: "";

  position: absolute;

  width: 450px;
  height: 450px;

  background: #dcfce7;

  border-radius: 50%;

  filter: blur(120px);

  top: -150px;
  right: -150px;

  z-index: 0;
}

.hero-container {
  position: relative;
  z-index: 1;

  max-width: 1200px;
  margin: auto;

  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;

  align-items: center;
}

.badge {
  display: inline-block;

  background: #dcfce7;
  color: #15803d;

  padding: 10px 18px;

  border-radius: 999px;

  font-size: 14px;
  font-weight: 600;

  margin-bottom: 25px;
}

.hero-content h1 {
  font-size: 64px;
  line-height: 1.1;

  color: #111827;

  margin-bottom: 25px;
}

.hero-content p {
  font-size: 18px;
  line-height: 1.8;

  color: #6b7280;

  margin-bottom: 35px;
}

.hero-buttons {
  display: flex;
  gap: 15px;

  margin-bottom: 40px;
}

.primary-btn {
  background: #16a34a;
  color: white;

  border: none;

  padding: 15px 30px;

  border-radius: 10px;

  cursor: pointer;

  font-size: 16px;
  font-weight: 600;
}

.primary-btn:hover {
  background: #15803d;
}

.secondary-btn {
  background: transparent;

  border: 2px solid #16a34a;

  color: #16a34a;

  padding: 15px 30px;

  border-radius: 10px;

  cursor: pointer;

  font-size: 16px;
  font-weight: 600;
}

.stats {
  display: flex;
  gap: 50px;

  margin-bottom: 35px;
}

.stat-item h3 {
  color: #16a34a;
  font-size: 34px;
}

.stat-item span {
  color: #6b7280;
}

.trust-bar {
  display: flex;
  gap: 25px;
  flex-wrap: wrap;

  color: #374151;
  font-weight: 500;
}

.hero-image {
  position: relative;
}

.hero-image img {
  width: 100%;
  height: 650px;

  object-fit: cover;

  border-radius: 24px;

  box-shadow:
    0 30px 70px rgba(0,0,0,.12);
}

.donation-card {
  position: absolute;

  left: -40px;
  bottom: 60px;

  background: white;

  padding: 25px;

  width: 260px;

  border-radius: 20px;

  box-shadow:
    0 20px 50px rgba(0,0,0,.12);
}

.donation-card h4 {
  margin-bottom: 10px;
}

.donation-card h3 {
  color: #16a34a;
  margin-bottom: 15px;
}

.progress-bar {
  width: 100%;
  height: 10px;

  background: #e5e7eb;

  border-radius: 999px;

  overflow: hidden;

  margin-bottom: 10px;
}

.progress-fill {
  width: 85%;
  height: 100%;

  background: #16a34a;
}

.donation-card p {
  font-size: 14px;
  color: #6b7280;
}

.volunteer-card {
  position: absolute;

  top: 50px;
  right: -30px;

  background: white;

  padding: 20px;

  border-radius: 16px;

  box-shadow:
    0 20px 50px rgba(0,0,0,.12);
}

.volunteer-card h4 {
  margin-bottom: 8px;
}

.volunteer-card p {
  color: #16a34a;
  font-weight: 600;
}

@media (max-width: 992px) {

  .hero-container {
    grid-template-columns: 1fr;
  }

  .hero-content {
    text-align: center;
  }

  .hero-buttons,
  .stats,
  .trust-bar {
    justify-content: center;
  }

  .hero-content h1 {
    font-size: 48px;
  }

}

@media (max-width: 768px) {

  .hero-content h1 {
    font-size: 36px;
  }

  .hero-image img {
    height: 420px;
  }

  .stats {
    flex-direction: column;
    gap: 20px;
  }

  .donation-card,
  .volunteer-card {
    position: static;
    width: 100%;
    margin-top: 20px;
  }

}
</style>