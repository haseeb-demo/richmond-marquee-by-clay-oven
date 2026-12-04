<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Richmond Marquee by Clay Oven",
  category: "Wedding venue",
  address: "Marquees Complex Rd, Nawaz, Islamabad, Pakistan",
  phone: "+92 323 5189771",
  rating: 4.3,
  review_count: 466,
  reviews_per_rating: { "1": 19, "2": 13, "3": 45, "4": 98, "5": 291 },
  open_hours: {
    Friday: ["10 AM–10 PM"],
    Monday: ["10 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["10 AM–10 PM"],
    Thursday: ["10 AM–10 PM"],
    Tuesday: ["10 AM–10 PM"],
    Wednesday: ["10 AM–10 PM"]
  },
  reviews: [
    { name: "Asad Malik", rating: 4, text: "Recently attended my younger brother's Barat event at this marquee, and overall, it was a really good experience. The food was great, the crockery was well maintained, and the indoor ambience was impressive.", date: "November 2026" },
    { name: "Malik Ahtisham", rating: 5, text: "An absolutely wonderful experience, The ambiance was fantastic, the food was delicious, and the staff was highly professional and cooperative.", date: "November 2026" },
    { name: "Hassan Jamal", rating: 5, text: "Attended my czns wedding walima. The hall was very marvellous in interior design. The vibe was phenomenal, kitchen was also hygienic & clean.", date: "March 2024" }
  ],
  accessibility: ["Wheelchair accessible entrance", "Wheelchair accessible parking lot", "Wheelchair accessible restroom"],
  coords: { lat: 33.6448764, lng: 73.10623319999999 }
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Book your dream event at ${business.title}. A top-rated ${business.category.toLowerCase()} in Islamabad with professional service and elegant interiors. Rating: ${business.rating}/5.`
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: { streetAddress: business.address, addressLocality: "Islamabad", addressCountry: "PK" },
    telephone: business.phone,
    aggregateRating: { ratingValue: business.rating, reviewCount: business.review_count }
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const accent = { '--brand': '#d97706', '--brand-dark': '#b45309', '--brand-soft': '#fef3c7', '--brand-ink': '#78350f' }

const formattedHours = computed(() => Object.entries(business.open_hours).map(([day, times]) => ({ day, time: times.join(', ') })))
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="accent">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <nav class="mx-auto max-w-7xl px-4 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="font-serif font-bold text-lg truncate">{{ business.title }}</span>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a>
          <a href="#visit" class="hover:text-(--brand-ink)">Visit</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) text-white px-4 py-2 rounded-sm hover:bg-(--brand-dark)">Call Now</a>
        </div>
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden border-t border-stone-100 p-4 bg-white flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#visit" @click="isMenuOpen = false">Visit</a>
      </div>
    </header>

    <main id="main">
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24">
        <h1 class="font-serif text-5xl md:text-7xl mb-6 text-balance">{{ business.title }}</h1>
        <p class="text-xl text-stone-600 mb-8 max-w-2xl">Premium {{ business.category.toLowerCase() }} in Islamabad. Creating memorable experiences for your special occasions.</p>
        <div class="flex gap-4">
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) text-white px-8 py-3 rounded-sm hover:bg-(--brand-dark) text-lg font-medium">Call to Book</a>
          <a href="#visit" class="border border-stone-300 px-8 py-3 rounded-sm hover:bg-stone-50 text-lg font-medium">Get Directions</a>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-16">
        <div class="mx-auto max-w-7xl px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="font-serif text-3xl mb-6">Elegant Event Hosting</h2>
            <p class="text-lg leading-relaxed text-stone-700">Richmond Marquee offers a refined setting for weddings and celebrations in Islamabad. With a focus on impressive ambiance and professional event management, we ensure your gatherings are seamless and memorable.</p>
            <ul class="mt-8 space-y-2">
              <li v-for="item in business.accessibility" :key="item" class="flex items-center gap-2 text-sm text-stone-600">
                <UIcon name="i-lucide-check-circle" class="text-(--brand-ink)" /> {{ item }}
              </li>
            </ul>
          </div>
          <div class="aspect-video bg-stone-200 rounded-sm overflow-hidden shadow-sm">
            <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLe-s01MkbQH6cBd3vecLxUv3ptEPoL5qEnuXGzY1j4BgMo8K4n8TyTHPcAyHKxI3O3alUngaBHMl4u8MsWATsy2JxEkX1eOcSJDQ7s3O_nSVJ3gbAa_-rkp0rmDMHQMo7Z-CqC4=w1200-k-no" alt="Richmond Marquee Exterior" class="w-full h-full object-cover" loading="eager" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="reviews" class="mx-auto max-w-7xl px-4 py-16">
        <h2 class="font-serif text-3xl mb-12">Selected Guest Experiences</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="border border-stone-200 p-6 rounded-sm shadow-xs flex flex-col">
            <div class="flex items-center gap-1 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.rating ? 'text-(--brand-ink)' : 'text-stone-300'" class="size-4" />
            </div>
            <p class="text-stone-700 mb-6 flex-grow italic line-clamp-4">"{{ review.text }}"</p>
            <div class="font-bold text-sm">{{ review.name }}</div>
            <div class="text-xs text-stone-500">{{ review.date }}</div>
          </div>
        </div>
      </section>

      <section id="visit" class="mx-auto max-w-7xl px-4 py-16 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="font-serif text-3xl mb-8">Visit Us</h2>
          <div class="space-y-6">
            <div>
              <h3 class="font-bold text-sm uppercase tracking-wider text-stone-500">Address</h3>
              <p class="text-lg">{{ business.address }}</p>
            </div>
            <div>
              <h3 class="font-bold text-sm uppercase tracking-wider text-stone-500">Hours</h3>
              <div v-for="h in formattedHours" :key="h.day" class="flex justify-between max-w-xs text-stone-700">
                <span>{{ h.day }}</span> <span>{{ h.time }}</span>
              </div>
            </div>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.coords.lat},${business.coords.lng}`" target="_blank" rel="noopener noreferrer" class="inline-block bg-(--brand) text-white px-6 py-2 rounded-sm hover:bg-(--brand-dark)">Get Directions</a>
          </div>
        </div>
        <div class="aspect-square rounded-sm overflow-hidden border border-stone-200">
          <iframe :src="`https://www.google.com/maps?q=${business.coords.lat},${business.coords.lng}&output=embed`" width="100%" height="100%" loading="lazy" title="Location Map" referrerpolicy="no-referrer-when-downgrade" />
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 bg-stone-50 py-12">
      <div class="mx-auto max-w-7xl px-4 text-sm text-stone-500">
        <p class="font-bold text-stone-900 mb-2">{{ business.title }}</p>
        <p>© {{ new Date().getFullYear() }} All rights reserved. {{ business.address }}</p>
      </div>
    </footer>
  </div>
</template>
