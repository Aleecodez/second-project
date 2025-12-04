<template>
  <nav class="navbar">
    <div class="logo">
      <img src="@/assets/logo.svg" alt="LogicBud Logo" />
    </div>

    <button class="hamburger" @click="toggleMenu">
      <svg width="30" height="30" viewBox="0 0 24 24" fill="none" stroke="#333" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <line x1="3" y1="12" x2="21" y2="12"></line>
        <line x1="3" y1="6" x2="21" y2="6"></line>
        <line x1="3" y1="18" x2="21" y2="18"></line>
      </svg>
    </button>

    <ul class="nav-links" :class="{ 'active': isOpen }">
      <li v-for="link in links" :key="link.id">
        <a :href="link.href" @click="closeMenu">
          {{ link.text }}
        </a>
      </li>
    </ul>
  </nav>
</template>

<script>
import { ref } from 'vue';

export default {
  name: 'TheNavbar',
  setup() {
    
    const isOpen = ref(false);

   
    const links = [
      { id: 'about-us', text: 'About Us', href: '#about-us' },
      { id: 'services', text: 'Services', href: '#services' },
      { id: 'contact', text: 'Contact Us', href: '#contact' }
    ];

    
    const toggleMenu = () => {
      isOpen.value = !isOpen.value;
    };

    const closeMenu = () => {
      isOpen.value = false;
    };

    return { 
      isOpen, 
      toggleMenu, 
      closeMenu, 
      links 
    };
  }
}
</script>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 5%;
  background-color: #fff;
  /* border-bottom: 1px solid #eee; */
  position: sticky; 
  top: 0;
  z-index: 1000; 
  font-family:'Inter';
}

.logo img {
  height: 40px;
}

.hamburger {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 30px;
}

.nav-links a {
  text-decoration: none;
  color: #475467;
  font-weight: 500;
  font-size: 1rem;
  transition: color 0.3s ease;
}

.nav-links a:hover {
  color: #333;
}


@media (max-width: 768px) {
  .hamburger {
    display: block;
  }

  .nav-links {
    display: none; 
    flex-direction: column;
    position: absolute;
    top: 100%; 
    left: 0;
    width: 100%; 
    background-color: #fff;
    padding: 20px;
    border-bottom: 1px solid #eee;
    text-align: center;
    gap: 20px;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  }

  
  .nav-links.active {
    display: flex;
  }
}
</style>