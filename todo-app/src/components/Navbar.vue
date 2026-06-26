<template>
  <header class="navbar">
    <div class="logo-section">
      <div class="logo">
        ✓
      </div>

      <div>
        <h1>TodoMaster</h1>
        <p>Manage your daily tasks efficiently</p>
      </div>
    </div>

    <div class="right-section">
      <span class="badge">
        Productivity App
      </span>
    </div>
  </header>
</template>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;

  padding: 20px 30px;
  border-radius: 20px;

  background: rgba(255,255,255,0.8);
  backdrop-filter: blur(20px);

  box-shadow:
    0 10px 30px rgba(0,0,0,0.08);

  margin-bottom: 25px;
}

.logo-section {
  display: flex;
  gap: 15px;
  align-items: center;
}

.logo {
  width: 55px;
  height: 55px;

  border-radius: 16px;

  display: flex;
  align-items: center;
  justify-content: center;

  font-size: 24px;
  font-weight: bold;

  background: linear-gradient(
    135deg,
    #6366f1,
    #8b5cf6
  );

  color: white;
}

.logo-section h1 {
  font-size: 22px;
  margin: 0;
}

.logo-section p {
  margin: 4px 0 0;
  color: #6b7280;
  font-size: 13px;
}

.badge {
  padding: 10px 18px;
  border-radius: 999px;

  background: #eef2ff;
  color: #4338ca;

  font-size: 14px;
  font-weight: 600;
}

@media(max-width:768px) {
  .navbar {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
}
</style>