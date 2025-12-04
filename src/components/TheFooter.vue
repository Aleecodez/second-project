<template>
  <footer id="contact" class="footer-container">
    
    <div class="footer-content">
      
      <div class="footer-heading">
        <h2>Get in touch</h2>
        <p>Contact Us Today and Let's Transform Your Business.</p>
      </div>

      <div class="contact-info">
        <div class="contact-item">
          <img src="@/assets/Featured icon1.png" alt="Email" />
          <div class="text-content">
            <h4>Email Address</h4>
            <p>support@logicbud.ng</p>
          </div>
        </div>
        
        <div class="contact-item">
          <img src="@/assets/Featured icon2.png" alt="Office" />
          <div class="text-content">
            <h4>Office Address</h4>
            <p>Plot 320, Aminu Babandi Street, <br> Railway quarters, Kano.</p>
          </div>
        </div>
        
        <div class="contact-item">
          <img src="@/assets/Featured icon.png" alt="Phone" />
          <div class="text-content">
            <h4>Phone Number</h4>
            <p>09024855848</p>
          </div>
        </div>
      </div>

    </div> 

    <div class="copyright">
      <p>© 2023 All rights reserved. | LogicBud Solutions Ltd.</p>
    </div>

  </footer>
</template>

<script>
export default {
  name: 'TheFooter'
}
</script>

<style scoped>

.footer-container {
  background-color: #1a233a; 
  color: #c0c4d0;
  padding: 0; 
  width: 100%;
  display: flex;
  flex-direction: column;
}

.footer-content {
  padding: 60px 5% 50px 5%; 
  max-width: 1200px; 
  margin: 0 auto;
  width: 100%;
}

.footer-heading {
  margin-bottom: 40px;
}

.footer-heading h2 {
  color: #fff;
  font-size: 2rem;
  margin-bottom: 10px;
}

.footer-heading p {
  font-size: 1rem;
}

.contact-info {
  display: grid;
  grid-template-columns: repeat(3, 1fr); 
  gap: 30px;
}

.contact-item {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  flex-direction: column;
}

.contact-item img {
  width: 30px; 
  height: 30px;
  margin-top: 5px;
}

.contact-item h4 {
  color: #fff;
  font-size: 1.1rem;
  margin: 0 0 5px 0;
}

.contact-item p {
  margin: 0;
  font-size: 0.95rem;
  line-height: 1.5;
}

.copyright {
  width: 100%; 
  background-color: #0C111D; 
  text-align: center;
  padding: 20px 5%; 
  font-size: 0.9rem;
  border-top: 1px solid #2c364c; 
  box-sizing: border-box; 
}


@media (max-width: 768px) {
  
  .contact-info {
    
    grid-template-columns: 1fr; 
    
    
    gap: 40px; 
  }

  
  .footer-heading, 
  .contact-item {
    align-items: center; 
    text-align: center;  
  }
}
</style>