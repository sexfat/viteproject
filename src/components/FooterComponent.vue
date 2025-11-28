<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h3>聯絡我們</h3>
          <p>電話: (02) 1234-5678</p>
          <p>Email: info@mywebsite.com</p>
          <p>地址: 台北市信義區松仁路100號</p>
        </div>
        <div class="footer-section">
          <h3>快速連結</h3>
          <ul>
            <li><router-link to="/">首頁</router-link></li>
            <li><router-link to="/about">關於我們</router-link></li>
          </ul>
        </div>
        <div class="footer-section">
          <h3>關注我們</h3>
          <div class="social-links">
            <a href="#" aria-label="Facebook">FB</a>
            <a href="#" aria-label="Instagram">IG</a>
            <a href="#" aria-label="Line">Line</a>
          </div>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2024 我的網站. 版權所有.</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'FooterComponent'
}
</script>

<style lang="scss" scoped>
@import '../styles/variables.scss';

.footer {
  background-color: #1a1a1a;
  color: $text-color;
  margin-top: auto;

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: $spacing-xl $spacing-md;
  }

  .footer-content {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: $spacing-xl;
    margin-bottom: $spacing-lg;

    @media (max-width: $mobile) {
      grid-template-columns: 1fr;
      gap: $spacing-lg;
    }
  }

  .footer-section {
    h3 {
      color: $primary-color;
      margin-bottom: $spacing-md;
      font-size: 1.1rem;
    }

    p {
      margin-bottom: $spacing-sm;
      color: #ccc;
    }

    ul {
      list-style: none;
      padding: 0;
      margin: 0;

      li {
        margin-bottom: $spacing-sm;

        a {
          color: #ccc;
          text-decoration: none;
          transition: color 0.3s ease;

          &:hover {
            color: $primary-color;
          }
        }
      }
    }

    .social-links {
      display: flex;
      gap: $spacing-md;

      a {
        display: inline-block;
        padding: $spacing-sm;
        background-color: $primary-color;
        color: white;
        text-decoration: none;
        border-radius: 4px;
        transition: background-color 0.3s ease;

        &:hover {
          background-color: $secondary-color;
        }
      }
    }
  }

  .footer-bottom {
    text-align: center;
    padding-top: $spacing-lg;
    border-top: 1px solid #333;

    p {
      margin: 0;
      color: #999;
    }
  }
}
</style>