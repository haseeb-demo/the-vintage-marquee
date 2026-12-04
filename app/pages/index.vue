<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "The Vintage Marquee",
  category: "Wedding venue",
  address: "Before Burki PSO station Marquees complex Road, Islamabad Expy, Nawaz, Islamabad, Pakistan",
  phone: "+92 301 1229333",
  rating: 4.6,
  review_count: 533,
  reviews_per_rating: { "1": 9, "2": 11, "3": 34, "4": 95, "5": 384 },
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["9 AM–11:30 PM"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["9 AM–11:30 PM"],
    Tuesday: ["9 AM–11:30 PM"],
    Wednesday: ["9 AM–11:30 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdAoYq6bpDUACsukueHnuDnDqXcmlv6rwGPLEvFQ79P80YH9uIo_Q1C3aLDnZG0TXRc-nDm5GR28V0ZI_e1sXSTaVQ4rMZW6xKMyQoAA0MTR1Dnj80F_0tqn7Ci4Cb3Wa6JAeXcjxCtu2W3=w1200-k-no",
  timezone: "Asia/Karachi",
  lat: 33.6466838,
  lng: 73.1069077,
  place_id: "ChIJUa-sI7_r3zgRg8MPPQNvRQs",
  link: "https://www.google.com/maps/place/The+Vintage+Marquee/data=!4m7!3m6!1s0x38dfebbf23acaf51:0xb456f033d0fc383!8m2!3d33.6466838!4d73.1069077!16s%2Fg%2F11scznnqcs!19sChIJUa-sI7_r3zgRg8MPPQNvRQs?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  reviews: [
    { name: "Whitehat Reviewer", rating: 3, text: "We had an average experience at Vintage Marquee. The venue itself is okay, and the event went smoothly enough, but a few key details fell short.", date: "2026-11-25" },
    { name: "Muhammad Ehtesham Sudozai", rating: 5, text: "The Vintage Marquee Islamabad offers a beautiful and elegant atmosphere with impressive décor and a well-maintained setup.", date: "2026-11-16" },
    { name: "Haris Saleem", rating: 5, text: "I had the pleasure of arranging our event at The Vintage Marquee, and honestly, the experience was amazing!", date: "2026-11-22" },
    { name: "Dr.Zafar Iqbal", rating: 5, text: "I had my son's reception function at \"The Vintage Marquee \" and my event was an absolute hit.", date: "2026-11-20" },
    { name: "Sheikh Aftab Ahmed", rating: 5, text: "Our Walima reception was made truly unforgettable once again, thanks to this wonderful team.", date: "2026-04-12" }
  ],
  accessibility: ["Wheelchair accessible entrance", "Wheelchair accessible parking lot", "Wheelchair accessible restroom"]
}

const theme = {
  '--brand': '#9a7b4f',
  '--brand-dark': '#7d633f',
  '--brand-soft': '#f7f4ef',
  '--brand-ink': '#5e4c32'
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Elegant ${business.category.toLowerCase()} in Islamabad. ${business.review_count} reviews rate us ${business.rating} stars.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const today = ref('')
onMounted(() => {
  today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="theme">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-stone-100">
      <nav class="mx-auto max-w-7xl px-6 py-4 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-serif text-xl font-bold">{{ business.title }}</span>
        
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink)">Contact</a>
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="px-5 py-2.5 bg-(--brand) text-white text-sm font-semibold rounded-sm hover:bg-(--brand-dark) motion-reduce:transition-none transition">Call Now</a>
        </div>
        
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMenuOpen" class="md:hidden p-6 border-t border-stone-100 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip">
      <section class="mx-auto max-w-7xl px-6 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-5xl md:text-6xl font-serif font-bold text-stone-950 mb-6 leading-tight">Your Unforgettable Celebration at {{ business.title }}</h1>
          <p class="text-xl text-stone-600 mb-8">An elegant {{ business.category.toLowerCase() }} in Islamabad, dedicated to creating memorable moments for your special occasions.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="px-8 py-4 bg-(--brand) text-white font-semibold rounded-sm hover:bg-(--brand-dark) transition">Call Now</a>
            <a :href="business.link" target="_blank" class="px-8 py-4 bg-stone-100 text-stone-900 font-semibold rounded-sm hover:bg-stone-200 transition">Get Directions</a>
          </div>
          <p class="mt-6 flex items-center gap-2 text-sm font-medium">
            <UIcon name="i-lucide-star" class="text-(--brand)" />
            {{ business.rating }} on Google ({{ business.review_count }} reviews)
          </p>
        </div>
        <img :src="business.thumbnail" alt="The Vintage Marquee exterior" class="w-full aspect-video object-cover rounded-sm" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" @error.once="$event.target.style.display='none'" />
      </section>

      <section id="about" class="mx-auto max-w-7xl px-6 py-16 scroll-mt-24">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-serif font-bold mb-6">Experience Elegance</h2>
            <p class="text-stone-600 mb-6 leading-relaxed">The Vintage Marquee offers a beautiful and elegant atmosphere with impressive décor and a well-maintained setup. Our venue is welcoming, making it the perfect setting for weddings and special events in Islamabad.</p>
            <ul class="grid grid-cols-1 gap-3">
              <li v-for="attr in business.accessibility" :key="attr" class="flex items-center gap-2 text-sm text-stone-700">
                <UIcon name="i-lucide-check" class="text-(--brand)" /> {{ attr }}
              </li>
            </ul>
          </div>
        </div>
      </section>

      <section id="reviews" class="bg-(--brand-soft) py-16 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-6">
          <h2 class="text-3xl font-serif font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="rev in business.reviews.slice(0, 6)" :key="rev.name" class="bg-white p-6 rounded-sm shadow-xs">
              <div class="flex items-center gap-1 mb-3">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= rev.rating ? 'text-(--brand)' : 'text-stone-300'" class="size-4" />
              </div>
              <p class="text-stone-700 italic mb-4 line-clamp-3">"{{ rev.text }}"</p>
              <div class="text-sm font-semibold text-stone-900">{{ rev.name }}</div>
              <div class="text-xs text-stone-500">{{ new Date(rev.date).toLocaleDateString('en-US', { month: 'long', year: 'numeric' }) }}</div>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="mx-auto max-w-7xl px-6 py-16 scroll-mt-24">
        <h2 class="text-3xl font-serif font-bold mb-12">Visit Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <p class="mb-4 font-medium">{{ business.address }}</p>
            <a :href="business.link" target="_blank" class="inline-block text-(--brand-ink) font-semibold hover:underline mb-8">View on Google Maps</a>
            <div class="flex items-center gap-4 mb-4">
              <UIcon name="i-lucide-phone" class="text-(--brand)" />
              <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="hover:underline">{{ business.phone }}</a>
            </div>
          </div>
          <iframe 
            :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`" 
            class="w-full h-80 rounded-sm border-0" 
            loading="lazy" 
            title="Map showing The Vintage Marquee"
            referrerpolicy="no-referrer-when-downgrade"
          />
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-100 mt-16 bg-stone-50">
      <div class="mx-auto max-w-7xl px-6 py-8 text-center text-sm text-stone-600">
        &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
      </div>
    </footer>
  </div>
</template>
