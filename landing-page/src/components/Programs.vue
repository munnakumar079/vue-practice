<template>
  <section class="programs">

    <div class="heading">

      <span class="tag">
        OUR PROGRAMS
      </span>

      <h2>
        Transforming Lives Through Meaningful Initiatives
      </h2>

      <p>
        Our programs focus on education, healthcare,
        nutrition and community empowerment to create
        long-lasting impact.
      </p>

    </div>

    <div class="program-grid">

      <div
        class="program-card"
        v-for="program in programs"
        :key="program.id"
      >
        <div class="icon">
          {{ program.icon }}
        </div>

        <h3>
          {{ program.title }}
        </h3>

        <p>
          {{ program.description }}
        </p>

        <a href="#">
          Learn More →
        </a>
      </div>

    </div>

  </section>
</template>

<script setup>
const programs = [
  {
    id: 1,
    icon: "📚",
    title: "Education Support",
    description:
      "Providing quality education, scholarships and learning resources for underprivileged children."
  },

  {
    id: 2,
    icon: "🏥",
    title: "Healthcare Programs",
    description:
      "Free medical camps, health awareness drives and healthcare access for families."
  },

  {
    id: 3,
    icon: "🍲",
    title: "Food & Nutrition",
    description:
      "Nutrition support and food distribution programs for vulnerable communities."
  },

  {
    id: 4,
    icon: "👩‍🎓",
    title: "Women Empowerment",
    description:
      "Skill development, vocational training and financial independence initiatives."
  },

  {
    id: 5,
    icon: "🌱",
    title: "Environmental Care",
    description:
      "Tree plantation, sustainability awareness and environmental conservation activities."
  },

  {
    id: 6,
    icon: "🤝",
    title: "Community Development",
    description:
      "Building stronger communities through support programs and local engagement."
  }
]
</script>

<style scoped>

.programs {
  padding: 100px 20px;
  background: #ffffff;
}

.heading {
  max-width: 750px;
  margin: auto;
  text-align: center;
  margin-bottom: 60px;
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

.heading h2 {
  font-size: 42px;
  margin-bottom: 20px;
  color: #111827;
}

.heading p {
  color: #6b7280;
  line-height: 1.8;
}

.program-grid {
  max-width: 1200px;
  margin: auto;

  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.program-card {
  background: #ffffff;
  padding: 35px;
  border-radius: 20px;
  border: 1px solid #e5e7eb;

  transition: 0.3s ease;
}

.program-card:hover {
  transform: translateY(-10px);

  box-shadow:
    0 15px 40px rgba(0,0,0,0.08);
}

.icon {
  width: 70px;
  height: 70px;

  display: flex;
  align-items: center;
  justify-content: center;

  font-size: 32px;

  background: #f0fdf4;

  border-radius: 16px;

  margin-bottom: 25px;
}

.program-card h3 {
  margin-bottom: 15px;
  color: #111827;
}

.program-card p {
  color: #6b7280;
  line-height: 1.7;
  margin-bottom: 20px;
}

.program-card a {
  color: #16a34a;
  text-decoration: none;
  font-weight: 600;
}

.program-card a:hover {
  text-decoration: underline;
}

@media (max-width: 992px) {

  .program-grid {
    grid-template-columns: repeat(2, 1fr);
  }

}

@media (max-width: 768px) {

  .heading h2 {
    font-size: 32px;
  }

  .program-grid {
    grid-template-columns: 1fr;
  }

}
</style>