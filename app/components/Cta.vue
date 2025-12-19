<template>
  <div
    class="relative overflow-hidden bg-[#10b481] text-white py-16 px-4 sm:px-6 lg:px-24"
  >
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
      <h2 class="text-3xl md:text-4xl font-bold mb-6" data-aos="fade-up">
        {{ t('ctaTitle') }}
      </h2>
      <p class="text-xl mb-8 max-w-3xl mx-auto" data-aos="fade-up">
        {{ t('ctaText') }}
      </p>
      <div class="flex flex-col sm:flex-row justify-center gap-4">
        <a href="https://app.smart-saha.com/"
          ><button
            class="bg-white hover:bg-gray-100 text-[#10b481] px-6 py-2 rounded-md text-lg font-medium transition duration-300 transform hover:scale-105"
            data-aos="fade-up"
          >
            {{ t('getStarted') }}
          </button></a
        >
        <a href="./contact.html"
          ><button
            class="bg-transparent hover:bg-white hover:text-[#10b481] border border-white text-white px-6 py-2 rounded-md text-lg font-medium transition duration-300 transform hover:scale-105"
            data-aos="fade-up"
          >
            {{ t('contact') }}
          </button></a
        >
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useLanguageStore } from "~/stores/language";
import { translate } from "~/utils/translate";

const languageStore = useLanguageStore();
const t = (key: string) => {
  const lang = languageStore.lang;
  return translate[lang][key] || key;
};
</script>
