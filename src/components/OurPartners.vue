<template>
  <section class="partners-section">
    <div class="partners-header">
      <h2>Our Partners</h2>
      <p>
        We value collaboration and strong partnerships with like-minded organizations and <br>
        industry leaders. By working together, we create a dynamic network of expertise that <br>
        drives innovation and delivers cutting-edge solutions to our clients
      </p>
    </div>

    <div class="partners-logos">
      <img src="@/assets/partners-group.png" alt="Our Partners" />
    </div>
  </section>
</template>

<script>
export default {
  name: 'OurPartners'
}
</script>

<style scoped>
.partners-section {
  padding: 50px 5%;
  background-color: #fff;
}

.partners-header {
  text-align: center;
  max-width: 700px;
  margin: 0 auto 40px auto;
}

.partners-header h2 {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 15px;
  color: #052161;
}

.partners-header p {
  font-size: 1rem;
  color: #555;
  line-height: 1.6;
}

.partners-logos {
  width: 100%;
  display: flex;
  justify-content: center; 
}

.partners-logos img {
  
  width: 100%; 
  max-width: 1200px; 
  height: auto; 
  object-fit: contain;
}
</style>