<template>
  <div class="about">
    <section class="page-hero">
      <div class="container">
        <h1>關於我們</h1>
        <p>了解我們的故事、使命與價值觀</p>
      </div>
    </section>

    <section class="story">
      <div class="container">
        <div class="story-content">
          <div class="story-text">
            <h2>我們的故事</h2>
            <p>
              自2020年成立以來，我們致力於為客戶提供最優質的服務與創新的解決方案。
              我們相信透過技術的力量，能夠讓世界變得更美好。
            </p>
            <p>
              從一個小小的團隊開始，我們逐漸成長為業界領先的服務提供者。
              每一步的成長都離不開客戶的信任與支持。
            </p>
            <div class="stats">
              <div class="stat">
                <h3>500+</h3>
                <p>滿意客戶</p>
              </div>
              <div class="stat">
                <h3>1000+</h3>
                <p>完成專案</p>
              </div>
              <div class="stat">
                <h3>24/7</h3>
                <p>客戶服務</p>
              </div>
            </div>
          </div>
          <div class="story-image">
            <img src="/vite.svg" alt="團隊照片" />
          </div>
        </div>
      </div>
    </section>

    <section class="values">
      <div class="container">
        <h2>我們的核心價值</h2>
        <div class="values-grid">
          <div class="value-item">
            <div class="value-icon">🤝</div>
            <h3>誠信</h3>
            <p>我們以誠待人，建立長期的信任關係。</p>
          </div>
          <div class="value-item">
            <div class="value-icon">🌟</div>
            <h3>創新</h3>
            <p>持續創新，為客戶帶來更好的體驗。</p>
          </div>
          <div class="value-item">
            <div class="value-icon">❤️</div>
            <h3>關懷</h3>
            <p>關心每一位客戶，用心服務每一個需求。</p>
          </div>
          <div class="value-item">
            <div class="value-icon">🎯</div>
            <h3>專業</h3>
            <p>專業的技能與態度，確保最佳的服務品質。</p>
          </div>
        </div>
      </div>
    </section>

    <section class="team">
      <div class="container">
        <h2>我們的團隊</h2>
        <p class="team-description">
          由經驗豐富的專業人士組成，我們的團隊擁有豐富的行業經驗，
          致力於為每一位客戶提供個性化的解決方案。
        </p>
        <div class="team-grid">
          <div class="team-member">
            <div class="member-avatar">👨‍💼</div>
            <h3>張經理</h3>
            <p>執行長</p>
            <p>10年以上行業經驗，致力於公司策略發展</p>
          </div>
          <div class="team-member">
            <div class="member-avatar">👩‍💼</div>
            <h3>李主任</h3>
            <p>技術總監</p>
            <p>資深技術專家，負責產品技術架構</p>
          </div>
          <div class="team-member">
            <div class="member-avatar">👨‍💻</div>
            <h3>王工程師</h3>
            <p>資深開發者</p>
            <p>全端開發專家，專精於現代化Web技術</p>
          </div>
        </div>
      </div>
    </section>

    <section class="contact-cta">
      <div class="container">
        <h2>聯繫我們</h2>
        <p>準備好開始合作了嗎？我們很樂意為您服務！</p>
        <div class="contact-info">
          <div class="contact-item">
            <strong>電話:</strong> (02) 1234-5678
          </div>
          <div class="contact-item">
            <strong>Email:</strong> info@mywebsite.com
          </div>
          <div class="contact-item">
            <strong>地址:</strong> 台北市信義區松仁路100號
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'AboutView'
}
</script>

<style lang="scss" scoped>
@import '../styles/variables.scss';

.about {
  .page-hero {
    padding: 120px 0 80px;
    background: linear-gradient(135deg, $primary-color 0%, $secondary-color 100%);
    text-align: center;
    color: white;

    h1 {
      font-size: 3rem;
      margin-bottom: $spacing-lg;

      @media (max-width: $mobile) {
        font-size: 2.5rem;
      }
    }

    p {
      font-size: 1.2rem;
      opacity: 0.9;
    }
  }

  .story {
    padding: 80px 0;

    .story-content {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: $spacing-xl * 2;
      align-items: center;

      @media (max-width: $tablet) {
        grid-template-columns: 1fr;
        gap: $spacing-xl;
      }
    }

    .story-text {
      h2 {
        font-size: 2.5rem;
        margin-bottom: $spacing-lg;
        color: $text-color;
      }

      p {
        font-size: 1.1rem;
        line-height: 1.7;
        color: #ccc;
        margin-bottom: $spacing-lg;
      }

      .stats {
        display: flex;
        gap: $spacing-xl;
        margin-top: $spacing-xl;

        @media (max-width: $mobile) {
          flex-direction: column;
          gap: $spacing-lg;
        }

        .stat {
          text-align: center;

          h3 {
            font-size: 2rem;
            color: $primary-color;
            margin-bottom: $spacing-sm;
          }

          p {
            color: #ccc;
            margin: 0;
          }
        }
      }
    }

    .story-image {
      display: flex;
      justify-content: center;

      img {
        max-width: 400px;
        height: auto;
        border-radius: 12px;
      }
    }
  }

  .values {
    padding: 80px 0;
    background-color: #1a1a1a;

    h2 {
      text-align: center;
      font-size: 2.5rem;
      margin-bottom: $spacing-xl;
      color: $text-color;
    }

    .values-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: $spacing-xl;
    }

    .value-item {
      text-align: center;
      padding: $spacing-xl;
      background-color: rgba(255, 255, 255, 0.05);
      border-radius: 12px;

      .value-icon {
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

  .team {
    padding: 80px 0;

    h2 {
      text-align: center;
      font-size: 2.5rem;
      margin-bottom: $spacing-lg;
      color: $text-color;
    }

    .team-description {
      text-align: center;
      font-size: 1.1rem;
      color: #ccc;
      margin-bottom: $spacing-xl;
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
      line-height: 1.6;
    }

    .team-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: $spacing-xl;
    }

    .team-member {
      text-align: center;
      padding: $spacing-xl;
      background-color: rgba(255, 255, 255, 0.05);
      border-radius: 12px;

      .member-avatar {
        font-size: 4rem;
        margin-bottom: $spacing-lg;
      }

      h3 {
        font-size: 1.3rem;
        margin-bottom: $spacing-sm;
        color: $text-color;
      }

      p {
        color: #ccc;
        margin-bottom: $spacing-sm;

        &:first-of-type {
          color: $primary-color;
          font-weight: 600;
        }
      }
    }
  }

  .contact-cta {
    padding: 80px 0;
    background: linear-gradient(135deg, $primary-color 0%, $secondary-color 100%);
    text-align: center;
    color: white;

    h2 {
      font-size: 2.5rem;
      margin-bottom: $spacing-lg;
    }

    p {
      font-size: 1.2rem;
      margin-bottom: $spacing-xl;
      opacity: 0.9;
    }

    .contact-info {
      display: flex;
      justify-content: center;
      gap: $spacing-xl;
      flex-wrap: wrap;

      @media (max-width: $mobile) {
        flex-direction: column;
        gap: $spacing-md;
      }

      .contact-item {
        background-color: rgba(255, 255, 255, 0.1);
        padding: $spacing-md $spacing-lg;
        border-radius: 8px;
        font-size: 1rem;

        strong {
          color: white;
        }
      }
    }
  }
}
</style>