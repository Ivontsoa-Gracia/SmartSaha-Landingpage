<template>
    <section class="relative bg-gray-50 bg-center py-16 px-4 sm:px-6 lg:px-24">
      <div
        class="relative max-w-7xl mx-auto flex flex-col lg:flex-row items-start gap-6"
      >
        <div class="flex-1 flex flex-col gap-6">
          <h5
            class="uppercase text-sm tracking-widest text-[#10b481] font-medium -mb-6"
          >
            {{ t('aboutUs') }}
          </h5>
  
          <h1
            class="text-2xl sm:text-3xl lg:text-4xl font-bold text-gray-800 leading-tight mb-2"
          >
            {{ t('aboutTitle') }}
          </h1>
  
          <div
            class="relative min-h-[260px] sm:min-h-[320px] lg:min-h-[330px] rounded overflow-hidden shadow-md group cursor-pointer p-6 sm:p-8 flex flex-col justify-end"
            style="
              background-image: url('/Agribio.gif');
              background-size: cover;
              background-position: center;
            "
          >
            <div
              class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/50 to-black/40"
            ></div>
  
            <div class="relative z-10 text-white">
              <h3 class="text-xl sm:text-2xl lg:text-3xl font-bold mb-4">
                {{ t('aboutObject') }}
              </h3>
              <p class="text-sm sm:text-base text-gray-200">
                {{ t('objectText') }}
              </p>
            </div>
          </div>
        </div>
  
        <div class="flex-1 flex flex-col gap-8">
          <p class="text-gray-600 max-w-xl mt-6">
            {{ t('aboutText') }}
          </p>
  
          <div class="flex flex-col gap-6">
            <div
              class="rounded shadow-md p-6 sm:p-8 bg-[#10b481]/15"
            >
              <h3 class="text-xl sm:text-2xl font-bold mb-3 text-[#112830] ">
                {{ t('aboutProblem') }}
              </h3>
              <p class="text-sm sm:text-base text-[#112830]">
                {{ t('problemText') }}
              </p>
            </div>
  
            <div
              class="rounded shadow-md p-6 sm:p-8 bg-[#10b481] text-white"
            >
              <h3 class="text-xl sm:text-2xl font-bold mb-3">
                {{ t('aboutSolution') }}
              </h3>
              <p class="text-sm sm:text-base text-white/90">
                {{ t('solutionText') }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>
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

<style scoped>
section {
  position: relative;
  overflow: hidden;
}
</style>
