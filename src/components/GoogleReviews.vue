<template>
  <div class="google-reviews" v-if="loaded">
    <div class="left">
      <img class="logo" src="@/assets/google.svg" alt="Google" />
      <div class="title">{{ t('googleReviews.title') }}</div>
    </div>

    <div class="rating">
      <div class="rating-block">
        <span class="score">{{ rating.toFixed(1) }}</span>
        <div class="stars">
          <i
              v-for="n in 5"
              :key="n"
              class="star"
              :class="{
              filled: n <= fullStars,
              half: n === fullStars + 1 && hasHalfStar
            }"
          />
        </div>
      </div>

      <span class="count">{{ reviewsCount }} {{ t('googleReviews.reviews') }}</span>
    </div>

    <div class="buttons">
      <button class="btn-outline" @click="openGoogleMaps">{{ t('googleReviews.view') }}</button>
      <button class="btn" @click="openModal">{{ t('googleReviews.write') }}</button>
    </div>
  </div>

  <div v-if="showModal" class="modal-overlay">
    <div class="modal">
      <h3>Ваш коментар</h3>

      <textarea v-model="comment" placeholder="Напишіть коментар..."></textarea>

      <div class="modal-actions">
        <button class="send" @click="sendComment">Відправити</button>
        <button class="close" @click="closeModal">Закрити</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from "vue";
import axios from "axios";
import { useI18n } from "vue-i18n";

const { t } = useI18n();

const showModal = ref(false);
const comment = ref("");

const rating = ref(0);
const reviewsCount = ref(0);
const loaded = ref(false);

const openGoogleMaps = () => {
  window.open("https://www.google.com/maps/place/%D0%92%D1%96%D0%BD%D0%BD%D0%B8%D1%86%D1%8F", "_blank");
};

const openModal = () => (showModal.value = true);
const closeModal = () => (showModal.value = false);

const sendComment = () => {
  console.log("Коментар відправлено:", comment.value);

  showModal.value = false;

  comment.value = "";
};

onMounted(async () => {
  try {
    const { data } = await axios.get(
        "https://692ffd6b778bbf9e006f536a.mockapi.io/api/v1/google-form"
    );

    reviewsCount.value = data.length;

    const avgRaw = data.reduce((sum: number, item: any) => sum + item.rate, 0) / data.length;

    rating.value = (avgRaw / 100) * 5;

    loaded.value = true;
  } catch (e) {
    console.error("Error fetching reviews:", e);
  }
});

const fullStars = computed(() => Math.floor(rating.value));
const hasHalfStar = computed(() => rating.value % 1 >= 0.3);
</script>

<style scoped lang="scss">
.google-reviews {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  background: #fff;
  padding: 24px 32px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);

  @media (min-width: 1366px) {
    .title {
      font-size: 18px;
    }
    .score {
      font-size: 22px;
    }
  }

  @media (max-width: 1199px) {
    flex-wrap: wrap;
    gap: 16px;

    .rating {
      order: 3;
      width: 100%;
      justify-content: flex-start;
    }
  }

  @media (max-width: 576px) {
    flex-direction: column;
    text-align: center;
    padding: 20px;

    .left {
      flex-direction: row;
    }

    .buttons {
      flex-direction: column;
      width: 100%;
      gap: 10px;
    }

    .btn,
    .btn-outline {
      width: 100%;
      height: 44px;
    }

    .rating {
      display: flex;
      flex-direction: column;

      .rating-block {
        flex-direction: row;
        display: flex;
        align-items: center;
        justify-content: space-between;
        width: 100%;
      }

      .count {
        justify-content: start;
        display: flex;
        width: 100%;
      }
    }
  }
}

.left {
  display: flex;
  align-items: center;
  gap: 12px;

  .logo {
    width: 32px;
    height: 32px;
  }

  .title {
    font-family: Formaular, sans-serif;
    font-weight: 500;
    font-size: 20px;
    color: #394155;
  }
}

.rating {
  display: flex;
  align-items: center;
  gap: 10px;

  .score {
    font-weight: 500;
    font-family: Greenwich, sans-serif;
    font-size: 36px;
  }

  .stars {
    display: flex;
    gap: 4px;

    .star {
      width: 20px;
      height: 20px;
      background: url('/src/assets/empty-star.svg') no-repeat center;
      background-size: contain;

      &.half {
        background-image: url('/src/assets/half-star.svg');
      }

      &.filled {
        background-image: url('/src/assets/full-star.svg');
      }
    }
  }

  .rating-block {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .count {
    font-family: Formaular, sans-serif;
    font-weight: 400;
    font-size: 14px;
    color: #798595;
  }
}

.buttons {
  display: flex;
  align-items: center;
  gap: 12px;

  .btn-outline {
    padding: 10px 20px;
    border-radius: 8px;
    border: 1px solid #bcd0df;
    background: #f6fcff;
    cursor: pointer;
    font-family: Formaular, sans-serif;
    font-weight: 500;
    font-size: 14px;
    color: #394155;
  }

  .btn {
    padding: 10px 20px;
    border-radius: 8px;
    background: linear-gradient(90deg, #3cb9a0, #1786ac);
    font-family: Formaular, sans-serif;
    font-weight: 500;
    font-size: 14px;
    color: #fff;
    border: none;
    cursor: pointer;
  }
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.45);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  width: 320px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);

  h3 {
    margin-bottom: 10px;
    font-size: 18px;
  }

  textarea {
    width: 95%;
    height: 100px;
    padding: 10px;
    resize: none;
    border-radius: 6px;
    border: 1px solid #ccc;
    margin-bottom: 15px;
  }

  .modal-actions {
    display: flex;
    justify-content: space-between;

    .send {
      background: #007dbd;
      color: white;
      padding: 6px 12px;
      border-radius: 6px;
      border: none;
      cursor: pointer;
    }

    .close {
      background: #ccc;
      padding: 6px 12px;
      border-radius: 6px;
      border: none;
      cursor: pointer;
    }
  }
}
</style>
