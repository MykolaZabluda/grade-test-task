<template>
  <div class="home">
    <div class="lang-switcher">
      <button :class="{ active: lang === 'ua' }" @click="changeLang('ua')">UA</button>
      <button :class="{ active: lang === 'en' }" @click="changeLang('en')">EN</button>
    </div>

    <GoogleReviews />
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import { useI18n } from "vue-i18n";
import GoogleReviews from "@/components/GoogleReviews.vue";

const { locale } = useI18n();

const lang = ref("ua");

const changeLang = (l: "ua" | "en") => {
  lang.value = l;
  locale.value = l;
  localStorage.setItem("lang", l);
};

onMounted(() => {
  const saved = localStorage.getItem("lang");
  if (saved) {
    lang.value = saved;
    locale.value = saved;
  }
});
</script>

<style scoped lang="scss">
.lang-switcher {
  margin-bottom: 20px;
  display: flex;
  gap: 10px;

  button {
    padding: 6px 12px;
    border-radius: 6px;
    border: 1px solid #ccc;
    cursor: pointer;
    background: #f7f7f7;

    &.active {
      background: #007dbd;
      color: #fff;
      border-color: #007dbd;
    }
  }
}
</style>