<template>
  <footer class="footer">

    <div class="container">

      <!-- Column 1 -->
      <div class="footer-col">

        <div class="logo">
          NGO Foundation
        </div>

        <p>
          Empowering communities through education,
          healthcare and sustainable development
          initiatives.
        </p>

        <div class="social-links">
          <a href="#">Facebook</a>
          <a href="#">Instagram</a>
          <a href="#">LinkedIn</a>
        </div>

      </div>

      <!-- Column 2 -->
      <div class="footer-col">

        <h3>Quick Links</h3>

        <ul>
          <li><a href="#">Home</a></li>
          <li><a href="#">About Us</a></li>
          <li><a href="#">Programs</a></li>
          <li><a href="#">Contact</a></li>
        </ul>

      </div>

      <!-- Column 3 -->
      <div class="footer-col">

        <h3>Our Programs</h3>

        <ul>
          <li><a href="#">Education Support</a></li>
          <li><a href="#">Healthcare</a></li>
          <li><a href="#">Food & Nutrition</a></li>
          <li><a href="#">Women Empowerment</a></li>
        </ul>

      </div>

      <!-- Column 4 -->
      <div class="footer-col">

        <h3>Contact Info</h3>

        <ul>
          <li>📞 +91 98765 43210</li>
          <li>📧 info@ngofoundation.org</li>
          <li>📍 Patna, Bihar, India</li>
          <li>⏰ Mon - Sat, 9 AM - 6 PM</li>
        </ul>

      </div>

    </div>

    <div class="footer-bottom">

      <p>
        © 2026 NGO Foundation. All Rights Reserved.
      </p>

    </div>

  </footer>
</template>

<script setup>
</script>

<style scoped>

.footer {
  background: #111827;
  color: white;
  padding-top: 80px;
}

.container {
  max-width: 1200px;
  margin: auto;
  padding: 0 20px;

  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1.5fr;
  gap: 40px;
}

.logo {
  font-size: 28px;
  font-weight: 700;
  color: #22c55e;
  margin-bottom: 20px;
}

.footer-col p {
  color: #d1d5db;
  line-height: 1.8;
}

.footer-col h3 {
  margin-bottom: 20px;
  font-size: 20px;
}

.footer-col ul {
  list-style: none;
  padding: 0;
}

.footer-col ul li {
  margin-bottom: 12px;
}

.footer-col a {
  color: #d1d5db;
  text-decoration: none;
  transition: .3s;
}

.footer-col a:hover {
  color: #22c55e;
}

.social-links {
  margin-top: 25px;

  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.footer-bottom {
  margin-top: 60px;
  border-top: 1px solid rgba(255,255,255,.1);

  text-align: center;

  padding: 25px 20px;
}

.footer-bottom p {
  color: #9ca3af;
}

@media (max-width: 992px) {

  .container {
    grid-template-columns: repeat(2,1fr);
  }

}

@media (max-width: 768px) {

  .container {
    grid-template-columns: 1fr;
  }

  .footer {
    text-align: center;
  }

  .social-links {
    justify-content: center;
  }

}
</style>