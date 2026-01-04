<script setup>
import guitarImg from './assets/guitar1.jpg'
</script>

<template>
  <div class="app">
    
    <div class="top-bar">
      <p>Welcome to The Guitar Hub!</p>
      <span>chetmengheang6@gmail.com | + (855) 97 588 0315</span>
    </div>

    
    <header class="navbar">
      <h2 class="logo">The Guitar Hub</h2>
      <nav>
        <a href="#">New Arrivals</a>
        <a href="#">Best Selling</a>
        <a href="#">Guitars</a>
        <a href="#">Drums</a>
        <a href="#">Contact</a>
      </nav>
    </header>

    
    <section class="hero">
      <div class="hero-text">
        <small>MUSICAL INSTRUMENTS STORE</small>
        <h1>
          ពួកយើងមាន <span>ឧបករណ៍តន្ត្រី</span><br />
          គ្រប់ប្រភេទសម្រាប់អ្នក<br />
          ត្រូវការ
        </h1>
        <p class="price">
          Instruments, equipment & supplies from <strong>$50.00</strong>
        </p>
        <button class="btn">ទិញ ភ្លាម</button>
      </div>

      <div class="hero-image">
  <img src="/src/assets/111.png" alt="Instruments" />
</div>

    </section>
  </div>
</template>

<style scoped>
.app {
  font-family: 'Segoe UI', sans-serif;
  color: #222;
}


.top-bar {
  display: flex;
  justify-content: space-between;
  padding: 8px 40px;
  font-size: 13px;
  background: #f5f5f5;
}


.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px 40px;
  background: #ffc107;
}

.logo {
  font-weight: 800;
}

nav a {
  margin-left: 20px;
  color: #000;
  text-decoration: none;
  font-size: 14px;
}

nav a:hover {
  text-decoration: underline;
}


.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 80px 40px;
  background: #fafafa;
}

.hero-text {
  max-width: 45%;
}

.hero-text small {
  color: #ffc107;
  font-weight: 700;
  letter-spacing: 1px;
}

.hero-text h1 {
  font-size: 48px;
  margin: 15px 0;
  line-height: 1.2;
}

.hero-text span {
  color: #ffc107;
}

.price {
  margin: 20px 0;
  color: #555;
}

.btn {
  background: #ffc107;
  border: none;
  padding: 14px 32px;
  font-size: 14px;
  cursor: pointer;
  border-radius: 4px;
}

.btn:hover {
  background: #e0aa00;
}


.hero-image img {
  max-width: 420px;
  width: 100%;
}
</style>
