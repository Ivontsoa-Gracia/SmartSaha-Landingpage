<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<script setup lang="ts">
useHead({
  title: "SmartSaha - Precision Agriculture Solutions",
  titleTemplate: "%s | SmartSaha",
  htmlAttrs: { lang: "en" },
  meta: [
    // Meta général
    { name: "description", content: "SmartSaha offers innovative solutions in precision agriculture and agroclimatology, connecting farmers, cooperatives, and stakeholders with cutting-edge technology." },
    { name: "keywords", content: "SmartSaha, precision agriculture, agroclimatology, farmers, cooperatives, agricultural solutions, technology" },
    { name: "robots", content: "index, follow" },
    { name: "viewport", content: "width=device-width, initial-scale=1" },

    // Open Graph
    { property: "og:title", content: "SmartSaha - Precision Agriculture Solutions" },
    { property: "og:description", content: "Innovative solutions connecting farmers and cooperatives with modern agricultural technologies." },
    { property: "og:type", content: "website" },
    { property: "og:url", content: "https://www.smart-saha.com" },
    { property: "og:image", content: "/og-image.png" },

    // Twitter Cards
    { name: "twitter:card", content: "summary_large_image" },
    { name: "twitter:title", content: "SmartSaha - Precision Agriculture Solutions" },
    { name: "twitter:description", content: "Innovative solutions connecting farmers and cooperatives with modern agricultural technologies." },
    { name: "twitter:image", content: "/og-image.png" },

    // Structured hints
    { name: "author", content: "SmartSaha Team" },
    { name: "publisher", content: "SmartSaha" }
  ],
  link: [
    { rel: "stylesheet", href: "https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css" },
    { rel: "stylesheet", href: "https://cdn.boxicons.com/fonts/basic/boxicons.min.css" },
    { rel: "stylesheet", href: "https://fonts.googleapis.com/css2?family=Readex+Pro:wght@400;500;700;800&display=swap" },
    { rel: "stylesheet", href: "https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" }
  ],
  script: [
    { type: "module", src: "https://cdn.jsdelivr.net/npm/emoji-picker-element@1/index.js" }
  ]
});
</script>
