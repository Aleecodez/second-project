<template>
  <main>
    <HeroSection />
    <AboutUs />
    <OurServices />
    <OurPartners />
    <TheFooter /> </main>
    
</template>

<script>

import HeroSection from '@/components/HeroSection.vue';
import AboutUs from '@/components/AboutUs.vue';
import OurServices from '@/components/OurServices.vue';
import OurPartners from '@/components/OurPartners.vue'; 
import TheFooter from '@/components/TheFooter.vue';


export default {
  name: 'HomeView',
  
  components: {
    HeroSection,
    AboutUs,
    OurServices,
    OurPartners ,
    TheFooter
  }
}
</script>