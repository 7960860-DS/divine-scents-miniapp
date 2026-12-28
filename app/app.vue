<script setup lang="ts">
import { onMounted, watch } from 'vue'

// Кнопка «Назад»: в шапке Telegram и на самой странице. Видна везде, кроме каталога.
const tg = useTelegram()
const route = useRoute()
const router = useRouter()

function goBack() {
  if (window.history.state?.back) router.back()
  else navigateTo('/')
}
function syncBack() {
  const bb = tg.inTelegram ? tg.wa?.BackButton : null
  if (!bb) return
  if (route.path === '/') bb.hide()
  else bb.show()
}

onMounted(() => {
  if (tg.inTelegram) tg.wa?.BackButton?.onClick(goBack)
  syncBack()
})
watch(() => route.path, syncBack)
</script>

<template>
  <div v-if="route.path !== '/'" class="back-bar">
    <button type="button" class="back-btn" @click="goBack">← Назад</button>
  </div>
  <NuxtPage />
</template>

<style>
.back-bar {
  position: sticky; top: 0; z-index: 50;
  padding: calc(6px + env(safe-area-inset-top) + var(--tg-safe-area-inset-top, 0px) + var(--tg-content-safe-area-inset-top, 0px)) max(16px, env(safe-area-inset-left)) 6px;
  background: var(--bg);
  border-bottom: 1px solid var(--sep);
}
.back-btn {
  display: block; max-width: 640px; margin: 0 auto; width: 100%;
  height: 36px; padding: 0; border: 0; background: none; text-align: left;
  color: var(--gold); font-size: 16px; font-weight: 500;
}
</style>
