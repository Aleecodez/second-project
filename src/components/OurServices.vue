<template>
  <section id="services" class="services-section">
    <div class="services-header">
      <h2>Our Services</h2>
      <p>With extensive expertise in the field, we specialize in designing and developing <br> top-notch websites, custom software applications, frameworks, mobile <br>applications, and tools that help solve problems or accomplish particular results.</p>
    </div>

    <div class="services-content">
      
      <div class="services-list">
        <div 
          v-for="service in services" 
          :key="service.id"
          class="service-item"
          :class="{ 'active': activeServiceId === service.id }"
          @click="setActiveService(service.id)"
        >
          <h3>{{ service.title }}</h3>
          <p>{{ service.description }}</p>
          <p v-if="service.subDescription" class="sub-desc">{{ service.subDescription }}</p>
        </div>

      </div>
      
      <div class="services-image">
        <transition name="fade" mode="out-in">
          <img 
            :key="activeService.id" 
            :src="activeService.image" 
            :alt="activeService.title" 
          />
        </transition>
      </div>

    </div>
  </section>
</template>

<script>
// Imports needed for the assets
import imgSoftware from '@/assets/content.png'; 
import imgWebApp from '@/assets/ourservices2.png';

export default {
  name: 'OurServices',
  data() {
    return {
      // 1. DATA: These are now properly exposed to the template via the data() block
      activeServiceId: 1, 
      
      services: [
        {
          id: 1,
          title: 'Software Development',
          description: 'Our Software development services offer tailored solutions to streamline your business processes and enhance productivity. We work closely with you to understand your specific requirements.',
          subDescription: 'Our team utilizes the latest technologies and industry best practices to create scalable and secure web applications.',
          image: imgSoftware
        },
        {
          id: 2,
          title: 'Web Application Development',
          description: 'We specialize in Web Application Development, offering bespoke solutions that cater to businesses unique needs. Our team of skilled developers collaborates closely with clients.',
          subDescription: 'With a focus on cutting-edge technologies and user-centric design, we ensure seamless functionality.',
          image: imgWebApp
        }
      ]
    };
  },
  computed: {
    // 2. COMPUTED: This property is used by the template to determine the image source
    activeService() {
      return this.services.find(s => s.id === this.activeServiceId);
    }
  },
  methods: {
    // 3. METHODS: This action updates the state
    setActiveService(id) {
      this.activeServiceId = id;
    }
  }
};
</script>

<style scoped>
/* --- DESKTOP STYLES --- */
.services-section {
  padding: 50px 5%;
  background-color: #f7f9fb; 
}

.services-header {
  text-align: left;
  max-width: 800px;
  margin-bottom: 40px; 
}

.services-header h2 {
  font-size: 2rem;
  margin-bottom: 15px;
  color:#052161;
}

.services-header p {
  font-size: 1rem;
  color: #555;
  line-height: 1.6;
}

.services-content {
  display: grid;
  grid-template-columns: 1fr 1fr; 
  gap: 50px; 
  align-items: start; 
}

.services-list {
  position: relative;
}

.service-item {
  padding: 0 0 40px 30px; 
  cursor: pointer;
  position: relative;
  border-left: 4px solid #E0E0E0; 
  transition: all 0.3s ease;
  margin-bottom: 0; 
}

.service-item:last-child {
  padding-bottom: 0;
}

.service-item.active {
  border-left-color: #052161; 
}

.service-item h3 {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 15px;
  color: #052161;
  opacity: 0.6;
  transition: opacity 0.3s;
}

.service-item.active h3 {
  opacity: 1; 
  font-weight: 700;
}

.service-item p {
  font-size: 0.95rem;
  color: #555;
  line-height: 1.6;
  display: block;
  margin-bottom: 10px;
}

.services-image img {
  width: 100%;
  border-radius: 8px; 
  height: 450px; 
  object-fit: cover;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

/* --- MOBILE RESPONSIVE STYLES --- */
@media (max-width: 768px) {
  
  .services-content {
    grid-template-columns: 1fr; 
  }
  .services-image {
    display: none; 
  }
  .service-item {
    border-left: none;
    border-bottom: 1px solid #eee;
    padding: 20px 0;
  }
  .service-item.active {
    border-bottom: 4px solid #052161;
  }
}
</style>