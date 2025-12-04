<template>
  <section class="hero-container">
    <div class="hero-text">
      <h1>With Extensive Expertise In The World Of Software  Development</h1>
      <p>
        We Specialize In Designing And Developing Customized <br>Software Solutions 
        That Help Businesses Automate And <br>Simplify Their Processes.
      </p>
      <a href="#about-us" class="cta-button">More About Us</a>
    </div>
    <div class="hero-image">
      <img src="@/assets/image 12.png" alt="Software Development" />
    </div>
  </section>
</template>

<script>
export default {
  name: 'HeroSection'
}
</script>

<style scoped>

.hero-container {
  display: grid;
  grid-template-columns: 1fr 1fr; 
  align-items: flex-start; 
  gap: 40px; 
  /* padding: 50px ; */
  background-color: #F7F9FE;
  max-width: 1440px; 
  margin: 0 auto;
 
}

.hero-text {
  display: flex;
  flex-direction: column;
  justify-content: center; 
  min-height: 480px;
  padding:50px;
 
}

.hero-text h1 {
  font-size: 36px;
  font-weight: 800;
  line-height: 1.2;
  margin-bottom: 20px;
  color: #052161;
  font-family: 'Inter',
}

.hero-text p {
  font-size: 1rem;
  color: #4B5563;
  margin-bottom: 30px;
  font-family:'Inter';
}

.cta-button {
  background-color: #160347;
  color: #fff;
  border: none;
  padding: 15px 30px;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 50px;
  cursor: pointer;
  text-decoration: none;
  display: inline-block;
  align-self: flex-start; 
}

/* .hero-image {
  width: 100%;  
  height: 100%; 
  min-height: 400px; 
  border-radius: 10px;
  overflow: hidden; 
  margin-right:calc(-1 * 5);
}  */

.hero-image img {
  width: 120%;
  height: 400%;
  min-height: 400px;
  object-fit: cover;
  /* object-position: 80% center; */
  border-radius:10px;
  margin-top:-50px;
  
  
  
}


@media (max-width: 768px) {
  
  .hero-container {
    
    grid-template-columns: 1fr; 
    text-align: center; 
    padding: 40px 20px; 
  }

 
  .hero-image {
    display: none;
  }

  
  .cta-button {
    align-self: center;
  }
  
  
  .hero-text h1 {
    font-size: 28px; 
  }
}
</style>