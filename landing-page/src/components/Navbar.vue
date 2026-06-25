<template>
  <header class="navbar">

    <div class="container">

      <!-- Logo -->
      <div class="logo">

        <div class="logo-icon">
          ❤️
        </div>

        <div>
          <h2>Hope Foundation</h2>
          <span>NGO Organization</span>
        </div>

      </div>

      <!-- Navigation -->
      <nav class="nav-links">

        <a href="#home">Home</a>

        <a href="#about">About</a>

        <a href="#programs">Programs</a>

        <a href="#impact">Impact</a>

        <a href="#contact">Contact</a>

      </nav>

      <!-- Right Buttons -->
      <div class="actions">

        <button class="volunteer-btn">
          Volunteer
        </button>

        <button class="donate-btn">
          Donate Now
        </button>

      </div>

      <!-- Mobile Menu -->
      <button
        class="menu-btn"
        @click="isMenuOpen = !isMenuOpen"
      >
        ☰
      </button>

    </div>

    <!-- Mobile Navigation -->

    <div
      class="mobile-menu"
      v-if="isMenuOpen"
    >
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#programs">Programs</a>
      <a href="#impact">Impact</a>
      <a href="#contact">Contact</a>

      <button class="mobile-donate">
        Donate Now
      </button>
    </div>

  </header>
</template>

<script setup>
import { ref } from "vue"

const isMenuOpen = ref(false)
</script>

<style scoped>

.navbar {
  position: sticky;
  top: 0;
  z-index: 1000;

  background: rgba(255,255,255,.95);

  backdrop-filter: blur(10px);

  border-bottom: 1px solid #e5e7eb;
}

.container {
  max-width: 1200px;
  margin: auto;

  padding: 18px 20px;

  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  width: 50px;
  height: 50px;

  display: flex;
  align-items: center;
  justify-content: center;

  background: #dcfce7;

  border-radius: 12px;

  font-size: 22px;
}

.logo h2 {
  font-size: 20px;
  color: #111827;
}

.logo span {
  font-size: 12px;
  color: #6b7280;
}

.nav-links {
  display: flex;
  gap: 30px;
}

.nav-links a {
  text-decoration: none;
  color: #374151;
  font-weight: 500;

  transition: .3s;
}

.nav-links a:hover {
  color: #16a34a;
}

.actions {
  display: flex;
  gap: 12px;
}

.volunteer-btn {
  background: transparent;

  border: 1px solid #16a34a;

  color: #16a34a;

  padding: 10px 18px;

  border-radius: 8px;

  cursor: pointer;
}

.donate-btn {
  background: #16a34a;
  color: white;

  border: none;

  padding: 10px 18px;

  border-radius: 8px;

  cursor: pointer;
}

.donate-btn:hover {
  background: #15803d;
}

.menu-btn {
  display: none;

  background: none;
  border: none;

  font-size: 28px;

  cursor: pointer;
}

.mobile-menu {
  display: none;
}

@media (max-width: 992px) {

  .nav-links,
  .actions {
    display: none;
  }

  .menu-btn {
    display: block;
  }

  .mobile-menu {

    display: flex;
    flex-direction: column;

    gap: 15px;

    padding: 20px;

    background: white;

    border-top: 1px solid #e5e7eb;
  }

  .mobile-menu a {
    text-decoration: none;
    color: #374151;
  }

  .mobile-donate {
    background: #16a34a;
    color: white;

    border: none;

    padding: 12px;

    border-radius: 8px;
  }

}

</style>