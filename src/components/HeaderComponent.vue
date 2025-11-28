<template>
  <header class="header">
    <div class="container">
      <div class="header-content">
        <div class="logo">
          <router-link to="/">我的網站</router-link>
        </div>
        <nav class="navigation" :class="{ active: isMenuOpen }">
          <ul class="nav-list">
            <li class="nav-item">
              <router-link to="/" class="nav-link" @click="closeMenu">首頁</router-link>
            </li>
            <li class="nav-item">
              <router-link to="/about" class="nav-link" @click="closeMenu">關於我們</router-link>
            </li>
          </ul>
        </nav>
        <button
          class="mobile-menu-toggle"
          :class="{ active: isMenuOpen }"
          @click="toggleMenu"
          aria-label="開啟選單"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'HeaderComponent',
  data() {
    return {
      isMenuOpen: false
    }
  },
  methods: {
    toggleMenu() {
      this.isMenuOpen = !this.isMenuOpen
    },
    closeMenu() {
      this.isMenuOpen = false
    }
  }
}
</script>

<style lang="scss" scoped>
@import '../styles/variables.scss';

.header {
  background-color: $background-color;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 $spacing-md;
  }

  .header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 70px;
  }

  .logo {
    font-size: 1.5rem;
    font-weight: bold;

    a {
      color: $primary-color;
      text-decoration: none;

      &:hover {
        color: $secondary-color;
      }
    }
  }

  .navigation {
    .nav-list {
      display: flex;
      list-style: none;
      margin: 0;
      padding: 0;
      gap: $spacing-lg;

      .nav-item {
        .nav-link {
          color: $text-color;
          text-decoration: none;
          padding: $spacing-sm $spacing-md;
          border-radius: 4px;
          transition: all 0.3s ease;

          &:hover,
          &.router-link-active {
            background-color: rgba($primary-color, 0.1);
            color: $primary-color;
          }
        }
      }
    }

    @media (max-width: $mobile) {
      display: none;

      &.active {
        display: block;
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        background-color: $background-color;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);

        .nav-list {
          flex-direction: column;
          padding: $spacing-md;
          gap: $spacing-sm;
        }
      }
    }
  }

  .mobile-menu-toggle {
    display: none;
    flex-direction: column;
    background: transparent;
    border: none;
    cursor: pointer;
    padding: $spacing-sm;

    span {
      width: 25px;
      height: 3px;
      background-color: $text-color;
      margin: 2px 0;
      transition: 0.3s;
      border-radius: 2px;
    }

    @media (max-width: $mobile) {
      display: flex;
    }

    &.active {
      span:nth-child(1) {
        transform: rotate(-45deg) translate(-5px, 6px);
      }

      span:nth-child(2) {
        opacity: 0;
      }

      span:nth-child(3) {
        transform: rotate(45deg) translate(-5px, -6px);
      }
    }
  }
}
</style>