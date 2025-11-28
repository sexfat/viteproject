<template>
  <div class="home">
    <section class="hero">
      <div class="container">
        <div class="hero-content">
          <h1>歡迎來到我們的網站</h1>
          <p>這裡是您值得信賴的夥伴，為您提供最優質的服務與體驗。</p>
          <router-link to="/about" class="cta-button">了解更多</router-link>
        </div>
        <div class="hero-image">
          <img src="/vite.svg" alt="Hero Image" />
        </div>
      </div>
    </section>

    <section class="features">
      <div class="container">
        <h2>我們的特色</h2>
        <div class="features-grid">
          <div class="feature-card">
            <div class="feature-icon">🚀</div>
            <h3>快速高效</h3>
            <p>採用最新技術，提供快速響應的服務體驗。</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">🎯</div>
            <h3>精準專業</h3>
            <p>專業團隊為您量身定制最適合的解決方案。</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">💎</div>
            <h3>品質保證</h3>
            <p>嚴格品質控制，確保每一個細節都達到最高標準。</p>
          </div>
        </div>
      </div>
    </section>

    <section class="cta-section">
      <div class="container">
        <h2>開始您的旅程</h2>
        <p>立即聯繫我們，讓我們為您打造專屬的解決方案。</p>
        <router-link to="/about" class="cta-button">聯繫我們</router-link>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'HomeView'
}
</script>

<style lang="scss" scoped>
@import '../styles/variables.scss';

.home {
  .hero {
    padding: 120px 0 80px;
    background: linear-gradient(135deg, $background-color 0%, #1a1a1a 100%);

    .container {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: $spacing-xl;
      align-items: center;

      @media (max-width: $tablet) {
        grid-template-columns: 1fr;
        text-align: center;
        gap: $spacing-lg;
      }
    }

    .hero-content {
      h1 {
        font-size: 3rem;
        margin-bottom: $spacing-lg;
        color: $text-color;
        line-height: 1.2;

        @media (max-width: $mobile) {
          font-size: 2.5rem;
        }
      }

      p {
        font-size: 1.2rem;
        color: #ccc;
        margin-bottom: $spacing-xl;
        line-height: 1.6;
      }

      .cta-button {
        display: inline-block;
        padding: $spacing-md $spacing-xl;
        background-color: $primary-color;
        color: white;
        text-decoration: none;
        border-radius: 8px;
        font-weight: 600;
        transition: all 0.3s ease;

        &:hover {
          background-color: $secondary-color;
          transform: translateY(-2px);
        }
      }
    }

    .hero-image {
      display: flex;
      justify-content: center;

      img {
        max-width: 300px;
        height: auto;
        filter: drop-shadow(0 10px 30px rgba($primary-color, 0.3));
        animation: float 3s ease-in-out infinite;
      }
    }
  }

  .features {
    padding: 80px 0;
    background-color: #1a1a1a;

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 $spacing-md;
    }

    h2 {
      text-align: center;
      font-size: 2.5rem;
      margin-bottom: $spacing-xl;
      color: $text-color;
    }

    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: $spacing-xl;
    }

    .feature-card {
      text-align: center;
      padding: $spacing-xl;
      background-color: rgba(255, 255, 255, 0.05);
      border-radius: 12px;
      transition: transform 0.3s ease;

      &:hover {
        transform: translateY(-5px);
      }

      .feature-icon {
        font-size: 3rem;
        margin-bottom: $spacing-lg;
      }

      h3 {
        font-size: 1.5rem;
        margin-bottom: $spacing-md;
        color: $primary-color;
      }

      p {
        color: #ccc;
        line-height: 1.6;
      }
    }
  }

  .cta-section {
    padding: 80px 0;
    text-align: center;
    background: linear-gradient(135deg, $primary-color 0%, $secondary-color 100%);

    h2 {
      font-size: 2.5rem;
      margin-bottom: $spacing-lg;
      color: white;
    }

    p {
      font-size: 1.2rem;
      margin-bottom: $spacing-xl;
      color: rgba(255, 255, 255, 0.9);
    }

    .cta-button {
      display: inline-block;
      padding: $spacing-md $spacing-xl;
      background-color: white;
      color: $primary-color;
      text-decoration: none;
      border-radius: 8px;
      font-weight: 600;
      transition: all 0.3s ease;

      &:hover {
        transform: translateY(-2px);
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      }
    }
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}
</style>