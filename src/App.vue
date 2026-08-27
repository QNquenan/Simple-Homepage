<template>
  <Transition name="fade" appear>
    <Loading v-if="showLoading" />
  </Transition>
  <main>
    <main-card></main-card>
  </main>
  <div class="reThemeBtn" @click="changeTheme">
    {{ { light: "☀️", dark: "🌙", system: "💻" }[theme] }}
  </div>
</template>

<script setup>
import MainCard from "./views/MainCard.vue";
import Loading from "./components/Loading.vue";
import { onMounted, ref } from "vue";

const media = window.matchMedia("(prefers-color-scheme: dark)");

let theme = ref(localStorage.getItem("theme") || "system");
let showLoading = ref(true);
document.body.style.overflow = "hidden";

const applyTheme = (mode) => {
  let effective = mode === "system" ? (media.matches ? "dark" : "light") : mode;
  document.documentElement.setAttribute("theme", effective);
};

onMounted(() => {
  applyTheme(theme.value);
  showLoading.value = false;
  media.addEventListener("change", () => {
    if (theme.value === "system") applyTheme("system");
  });
  setTimeout(() => {
    document.body.style.overflow = "";
  }, 300);
});

const changeTheme = () => {
  const next = { light: "dark", dark: "system", system: "light" }[theme.value];
  theme.value = next;
  applyTheme(next);
  localStorage.setItem("theme", next);
};
</script>

<style>
@import url(assets/css/App.css);

/* 添加渐隐效果的CSS */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
