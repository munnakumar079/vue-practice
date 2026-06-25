<template>
  <section class="contact">

    <div class="container">

      <!-- Left Side -->
      <div class="contact-info">

        <span class="tag">
          CONTACT US
        </span>

        <h2>
          Let's Work Together To Create Positive Change
        </h2>

        <p class="intro">
          Have questions, want to volunteer, or wish to support
          our mission? Reach out to us and our team will get
          back to you as soon as possible.
        </p>

        <div class="info-list">

          <div class="info-card">
            <div class="icon">📞</div>
            <h3>Phone</h3>
            <p>+91 98765 43210</p>
          </div>

          <div class="info-card">
            <div class="icon">📧</div>
            <h3>Email</h3>
            <p>info@ngofoundation.org</p>
          </div>

          <div class="info-card">
            <div class="icon">📍</div>
            <h3>Address</h3>
            <p>Patna, Bihar, India</p>
          </div>

          <div class="info-card">
            <div class="icon">⏰</div>
            <h3>Working Hours</h3>
            <p>Mon - Sat, 9 AM - 6 PM</p>
          </div>

        </div>

        <div class="support-box">

          <h3>
            Become A Volunteer
          </h3>

          <p>
            Join our dedicated team and help us make
            a meaningful impact in communities.
          </p>

          <button>
            Join Now
          </button>

        </div>

      </div>

      <!-- Right Side -->
      <div class="contact-form">

        <div class="form-header">
          <h3>Send Us A Message</h3>
          <p>
            Fill out the form below and we'll respond shortly.
          </p>
        </div>

        <form @submit.prevent="submitForm">

          <div class="input-group">
            <label>Full Name</label>

            <input
              type="text"
              placeholder="Enter your name"
              v-model="form.name"
            />
          </div>

          <div class="input-group">
            <label>Email Address</label>

            <input
              type="email"
              placeholder="Enter your email"
              v-model="form.email"
            />
          </div>

          <div class="input-group">
            <label>Subject</label>

            <input
              type="text"
              placeholder="Enter subject"
              v-model="form.subject"
            />
          </div>

          <div class="input-group">
            <label>Message</label>

            <textarea
              rows="6"
              placeholder="Write your message..."
              v-model="form.message"
            ></textarea>
          </div>

          <button
            type="submit"
            class="submit-btn"
          >
            Send Message
          </button>

        </form>

      </div>

    </div>

  </section>
</template>

<script setup>
import { reactive } from "vue"

const form = reactive({
  name: "",
  email: "",
  subject: "",
  message: ""
})

const submitForm = () => {
  alert("Message Sent Successfully!")

  form.name = ""
  form.email = ""
  form.subject = ""
  form.message = ""
}
</script>

<style scoped>

.contact {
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

.tag {
  display: inline-block;
  padding: 8px 16px;
  border-radius: 30px;

  background: #dcfce7;
  color: #15803d;

  font-size: 14px;
  font-weight: 600;

  margin-bottom: 20px;
}

.contact-info h2 {
  font-size: 42px;
  color: #111827;
  margin-bottom: 20px;
  line-height: 1.3;
}

.intro {
  color: #6b7280;
  line-height: 1.8;
  margin-bottom: 35px;
}

.info-list {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 20px;
}

.info-card {
  background: white;
  padding: 25px;
  border-radius: 18px;

  border: 1px solid #e5e7eb;

  transition: .3s;
}

.info-card:hover {
  transform: translateY(-5px);

  box-shadow:
    0 15px 35px rgba(0,0,0,.08);
}

.icon {
  font-size: 28px;
  margin-bottom: 15px;
}

.info-card h3 {
  margin-bottom: 8px;
  color: #111827;
}

.info-card p {
  color: #6b7280;
  font-size: 14px;
}

.support-box {
  margin-top: 25px;

  background:
    linear-gradient(
      135deg,
      #16a34a,
      #22c55e
    );

  color: white;

  padding: 30px;
  border-radius: 20px;
}

.support-box h3 {
  margin-bottom: 12px;
  font-size: 24px;
}

.support-box p {
  color: rgba(255,255,255,.9);
  margin-bottom: 20px;
}

.support-box button {
  background: white;
  color: #16a34a;

  border: none;

  padding: 12px 24px;
  border-radius: 8px;

  cursor: pointer;
  font-weight: 600;
}

.contact-form {
  background: white;

  padding: 40px;

  border-radius: 24px;

  box-shadow:
    0 20px 50px rgba(0,0,0,.08);
}

.form-header {
  margin-bottom: 25px;
}

.form-header h3 {
  font-size: 28px;
  margin-bottom: 10px;
}

.form-header p {
  color: #6b7280;
}

.input-group {
  margin-bottom: 18px;
}

.input-group label {
  display: block;
  margin-bottom: 8px;

  font-size: 14px;
  font-weight: 600;
}

input,
textarea {
  width: 100%;

  padding: 14px;

  border: 1px solid #d1d5db;
  border-radius: 10px;

  outline: none;

  font-size: 15px;
}

input:focus,
textarea:focus {
  border-color: #16a34a;
}

.submit-btn {
  width: 100%;

  background: #16a34a;
  color: white;

  border: none;

  padding: 15px;
  border-radius: 10px;

  cursor: pointer;

  font-size: 16px;
  font-weight: 600;
}

.submit-btn:hover {
  background: #15803d;
}

@media (max-width: 992px) {

  .container {
    grid-template-columns: 1fr;
  }

}

@media (max-width: 768px) {

  .contact-info h2 {
    font-size: 32px;
  }

  .info-list {
    grid-template-columns: 1fr;
  }

  .contact-form {
    padding: 25px;
  }

}
</style>