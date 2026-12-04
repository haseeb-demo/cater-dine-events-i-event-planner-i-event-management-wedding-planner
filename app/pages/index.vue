<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const brand = {
  main: '#0284c7',
  dark: '#0369a1',
  soft: '#f0f9ff',
  ink: '#0369a1'
}

const business = {
  title: 'Cater Dine Events I Event Planner I Event Management ! Wedding Planner',
  category: 'Caterer',
  categories: [
    'Caterer',
    'Event management company',
    'Event planner',
    'Event venue',
    'Wedding planner',
    'Wedding venue'
  ],
  address: 'Sumbal Rd, F-10 Markaz F 10/4 F-10, Islamabad, Pakistan',
  complete_address: {
    borough: 'F-10 Markaz F 10/4 F-10',
    street: 'Sumbal Rd',
    city: 'Islamabad',
    postal_code: '',
    state: '',
    country: 'PK'
  },
  latitude: 33.6948151,
  longitude: 73.0139069,
  phone: '+92 300 5054045',
  review_count: 33,
  review_rating: 4.9,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 4,
    '5': 29
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfW5PQ9Zv12EnwCpuWRVofLDrCcKpjKF5yWrz60au6EcV8YK3_-xnTkLtC31iRR_9wOYzIBdQAbNzTUM7haosWmYqUiZLL_UENsDsOC-dmYMVarZy6RrVDuRVlIv5l8ikJpDlU=w1200-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/Cater+Dine+Events+I+Event+Planner+I+Event+Management+!+Wedding+Planner/data=!4m7!3m6!1s0x38dfbfd4a4707803:0x16e9c868bd70e58b!8m2!3d33.6948151!4d73.0139069!16s%2Fg%2F11gy9y16t_!19sChIJA3hwpNS_3zgRi-VwvWjI6RY?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Friday: ['11 AM–8 PM'],
    Monday: ['11 AM–8 PM'],
    Saturday: ['11 AM–8 PM'],
    Sunday: ['11 AM–8 PM'],
    Thursday: ['11 AM–8 PM'],
    Tuesday: ['11 AM–8 PM'],
    Wednesday: ['11 AM–8 PM']
  },
  user_reviews: [
    {
      Name: 'Mahroof Ahmed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXPh18XPEmNNRPKgCGsJ3scL6A9blpMZ3pz-rJgICH9U5G65qM=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Cater Dine Caterers exceeded our expectations! The food was delicious, presentation was impressive, and service was top-notch. Their team was professional, courteous, and attentive to every detail.',
      published_at: '2025-04-13T06:02:23.962219Z'
    },
    {
      Name: 'Bilal Hottaq',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocL53PCuB4Q9WbHV6c50_m3uwqqAOLDZox54zNMXa3Y17qkP=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'We had an amazing experience with cater dine events we entrusted them with decor for my brother event thanx',
      published_at: '2025-09-13T16:37:45.409035Z'
    },
    {
      Name: 'Zahid usman',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIpmStruHNVdC5V9zwtzoRDvmwinOWta0UejdgQJg8nQWw1bA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Thank you very much for providing a nice setup, nice decor, and good food for my event.',
      published_at: '2025-09-11T16:16:07.49939Z'
    },
    {
      Name: 'Muhammad Javed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocL8hQ-Jxb0ulPm_XhV50zLjVS6zpGhW93Krjo6nOYESb1etBA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'my best experience event best deceo best food and satap',
      published_at: '2026-04-20T15:10:17.912851Z'
    },
    {
      Name: 'Zeenat Ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJYSjuSAh42VuONes1LQyV50lJJ_7vrXHx54XIj2mnTN-B8dg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'You provided a great setup and great food for my event.',
      published_at: '2025-09-11T16:11:56.273971Z'
    }
  ]
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: 'Cater Dine Events | Top Caterer & Wedding Planner in Islamabad',
  description: 'Professional event management, wedding planning, and catering services in F-10 Markaz, Islamabad. Rated 4.9 by satisfied clients.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Cater Dine Events | Top Caterer & Wedding Planner in Islamabad',
  twitterDescription: 'Professional event management, wedding planning, and catering services in F-10 Markaz, Islamabad. Rated 4.9 by satisfied clients.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const mobileMenuOpen = ref(false)
const todayDayName = ref('')
const thumbnailLoaded = ref(true)

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const phoneTelUrl = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const formattedHours = computed(() => {
  return Object.entries(business.open_hours).map(([day, times]) => ({
    day,
    time: times.join(', ')
  }))
})

const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return {
    '5': Math.round(((per['5'] || 0) / total) * 100),
    '4': Math.round(((per['4'] || 0) / total) * 100),
    '3': Math.round(((per['3'] || 0) / total) * 100),
    '2': Math.round(((per['2'] || 0) / total) * 100),
    '1': Math.round(((per['1'] || 0) / total) * 100)
  }
})

onMounted(() => {
  if (business.timezone) {
    try {
      todayDayName.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.timezone
      }).format(new Date())
    } catch (e) {
      todayDayName.value = ''
    }
  }
})

function formatDate(dateStr: string) {
  try {
    const d = new Date(dateStr)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    openingHoursSpecification: formattedHours.value.map(h => ({
      dayOfWeek: h.day,
      opens: h.time.split('–')[0]?.trim() || '11:00',
      closes: h.time.split('–')[1]?.trim() || '20:00'
    })),
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{ '--brand': brand.main, '--brand-dark': brand.dark, '--brand-soft': brand.soft, '--brand-ink': brand.ink }">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-bold tracking-tight text-zinc-900 max-w-xs sm:max-w-md truncate">
          Cater Dine Events
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="phoneTelUrl" class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus-visible:ring-2 focus-visible:ring-(--brand)"
          aria-label="Toggle navigation menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-nav"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-nav" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900">Contact</a>
        <div class="pt-2">
          <a :href="phoneTelUrl" class="flex items-center justify-center w-full px-4 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative py-20 lg:py-32 overflow-hidden bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                <span>{{ business.review_rating }} on Google · {{ business.review_count }} Verified Reviews</span>
              </div>
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                Professional Event Management & Catering in Islamabad
              </h1>
              <p class="text-lg text-zinc-600 text-pretty max-w-2xl">
                Elevating weddings, private parties, and corporate gatherings across F-10 Markaz and beyond with exquisite food presentation, immaculate decor, and attentive professional service.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a :href="phoneTelUrl" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-zinc-700 bg-white hover:bg-zinc-100 border border-zinc-300 transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>
              <div class="pt-4 flex items-center gap-6 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-zinc-400" />
                  <span>{{ cleanAddress }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-white aspect-4/3">
                <img 
                  v-if="thumbnailLoaded"
                  :src="business.thumbnail" 
                  alt="Cater Dine Events – Caterer in Islamabad" 
                  width="1200" 
                  height="630"
                  decoding="async" 
                  fetchpriority="high"
                  class="w-full h-full object-cover"
                  @error="thumbnailLoaded = false"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-zinc-100 p-6 text-zinc-400">
                  <UIcon name="i-lucide-calendar" class="w-12 h-12 mb-2" />
                  <span class="text-sm font-medium">Cater Dine Events Setup</span>
                </div>
                <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent pointer-events-none"></div>
                <div class="absolute bottom-4 left-4 right-4 text-white">
                  <p class="text-xs font-medium tracking-wide uppercase text-zinc-200">F-10 Markaz, Islamabad</p>
                  <p class="text-lg font-serif font-semibold">Exceptional Food & Decor Setup</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-zinc-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div class="p-2">
            <p class="text-2xl sm:text-3xl font-serif font-bold text-zinc-900">{{ business.review_rating }}/5.0</p>
            <p class="text-xs sm:text-sm text-zinc-500 mt-1">Google Rating</p>
          </div>
          <div class="p-2">
            <p class="text-2xl sm:text-3xl font-serif font-bold text-zinc-900">{{ business.review_count }}+</p>
            <p class="text-xs sm:text-sm text-zinc-500 mt-1">Satisfied Clients</p>
          </div>
          <div class="p-2">
            <p class="text-2xl sm:text-3xl font-serif font-bold text-zinc-900">7 Days</p>
            <p class="text-xs sm:text-sm text-zinc-500 mt-1">Open Weekly (11 AM - 8 PM)</p>
          </div>
          <div class="p-2">
            <p class="text-2xl sm:text-3xl font-serif font-bold text-zinc-900">F-10</p>
            <p class="text-xs sm:text-sm text-zinc-500 mt-1">Islamabad Location</p>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">About Cater Dine Events</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Dedicated to memorable occasions and flawless execution</h3>
            <p class="text-base sm:text-lg text-zinc-600 leading-relaxed pt-2">
              Located on Sumbal Road in F-10 Markaz, Islamabad, Cater Dine Events specializes in professional catering, comprehensive event management, wedding planning, and stunning venue decor. Reviewers consistently praise our attentive team, delicious food, and sophisticated presentation.
            </p>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Our Specialities</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Comprehensive Event & Catering Services</h3>
            <p class="text-zinc-600">Tailored solutions for weddings, private celebrations, and corporate functions.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="category in business.categories" :key="category" class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check" class="w-6 h-6" />
                </div>
                <h4 class="font-serif text-xl font-bold text-zinc-900 mb-2">{{ category }}</h4>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Professional expertise and dedicated management for your {{ category.toLowerCase() }} needs in Islamabad.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-zinc-100">
                <a :href="phoneTelUrl" class="text-sm font-semibold text-(--brand-ink) hover:underline inline-flex items-center">
                  Inquire via phone <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Reviews Highlights -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Client Feedback</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Why Guests Recommend Us</h3>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <p class="text-zinc-700 italic text-sm leading-relaxed">
                  "The food was delicious, presentation was impressive, and service was top-notch. Their team was professional, courteous, and attentive to every detail."
                </p>
              </div>
              <p class="text-xs font-semibold text-zinc-900">— Mahroof Ahmed</p>
            </div>

            <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <p class="text-zinc-700 italic text-sm leading-relaxed">
                  "We had an amazing experience with cater dine events we entrusted them with decor for my brother event thanx"
                </p>
              </div>
              <p class="text-xs font-semibold text-zinc-900">— Bilal Hottaq</p>
            </div>

            <div class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <p class="text-zinc-700 italic text-sm leading-relaxed">
                  "Thank you very much for providing a nice setup, nice decor, and good food for my event."
                </p>
              </div>
              <p class="text-xs font-semibold text-zinc-900">— Zahid usman</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-4 space-y-6">
              <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Ratings & Reviews</h2>
              <h3 class="font-serif text-3xl font-bold text-zinc-900">Client Testimonials</h3>
              <div class="flex items-center gap-4">
                <span class="text-5xl font-bold font-serif text-zinc-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex text-amber-400 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <p class="text-sm text-zinc-500">Based on {{ business.review_count }} Google reviews</p>
                </div>
              </div>

              <!-- Distribution bars -->
              <div class="space-y-2 pt-4">
                <div v-for="(pct, stars) in ratingPercentages" :key="stars" class="flex items-center gap-3 text-sm">
                  <span class="w-8 text-right font-medium text-zinc-600">{{ stars }} star</span>
                  <div class="flex-1 h-2.5 bg-zinc-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${pct}%` }"></div>
                  </div>
                  <span class="w-10 text-right text-xs text-zinc-500">{{ pct }}%</span>
                </div>
              </div>

              <div class="pt-4">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                  Read all reviews on Google <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-8 space-y-6">
              <div v-for="(review, index) in business.user_reviews" :key="index" class="bg-white p-6 sm:p-8 rounded-2xl border border-zinc-200 shadow-xs space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img :src="review.ProfilePicture" :alt="review.Name" width="48" height="48" class="w-12 h-12 rounded-full object-cover" loading="lazy" />
                    <div>
                      <h4 class="font-semibold text-zinc-900">{{ review.Name }}</h4>
                      <p class="text-xs text-zinc-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>
                <p class="text-zinc-700 text-sm sm:text-base leading-relaxed whitespace-pre-line">
                  "{{ review.Description }}"
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Schedule</h2>
            <h3 class="font-serif text-3xl font-bold text-zinc-900">Opening Hours</h3>
            <p class="text-zinc-600">Available throughout the week for event consultations and bookings.</p>
          </div>

          <div class="bg-zinc-50 rounded-2xl border border-zinc-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-zinc-200">
              <div 
                v-for="item in formattedHours" 
                :key="item.day" 
                class="px-6 py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'bg-(--brand-soft) font-semibold': todayDayName === item.day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-zinc-900">{{ item.day }}</span>
                  <UBadge v-if="todayDayName === item.day" color="neutral" variant="subtle" size="xs">Today</UBadge>
                </div>
                <span class="text-zinc-600 font-medium">{{ item.time }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section class="py-20 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Location</h2>
              <h3 class="font-serif text-3xl font-bold text-zinc-900">Visit Our Office</h3>
              <p class="text-zinc-600 leading-relaxed">
                Drop by our office in F-10 Markaz to discuss your upcoming event, wedding planning details, or custom catering menu.
              </p>
              <div class="space-y-4 text-zinc-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <span>{{ cleanAddress }}</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand-ink) shrink-0" />
                  <a :href="phoneTelUrl" class="hover:underline font-medium">{{ business.phone }}</a>
                </div>
              </div>
              <div class="pt-2">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <UIcon name="i-lucide-navigation" class="w-5 h-5 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-zinc-200 aspect-16/9 bg-white">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  title="Map showing Cater Dine Events location"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA Section -->
      <section id="contact" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Get In Touch</h2>
          <h3 class="font-serif text-3xl sm:text-4xl font-bold text-zinc-900">Ready to Plan Your Next Event?</h3>
          <p class="text-zinc-600 max-w-xl mx-auto">
            Contact us today via phone or visit our office in F-10 Markaz, Islamabad to discuss dates, decor, and catering arrangements.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-4">
            <a :href="phoneTelUrl" class="inline-flex items-center justify-center px-8 py-4 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
              <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
              Call {{ business.phone }}
            </a>
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 rounded-xl text-base font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors">
              <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
              Visit Location
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-3 gap-12">
        <div class="space-y-4">
          <h4 class="font-serif text-lg font-bold text-white">Cater Dine Events</h4>
          <p class="text-sm text-zinc-400 leading-relaxed">
            Professional catering, event management, and wedding planning services in Islamabad, Pakistan.
          </p>
          <p class="text-xs text-zinc-500">&copy; {{ new Date().getFullYear() }} Cater Dine Events. All rights reserved.</p>
        </div>

        <div class="space-y-4">
          <h5 class="text-sm font-semibold uppercase tracking-wider text-zinc-200">Quick Links</h5>
          <ul class="space-y-2 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
          </ul>
        </div>

        <div class="space-y-4">
          <h5 class="text-sm font-semibold uppercase tracking-wider text-zinc-200">Contact & Location</h5>
          <div class="space-y-2 text-sm text-zinc-400">
            <p>{{ cleanAddress }}</p>
            <p><a :href="phoneTelUrl" class="hover:text-white">{{ business.phone }}</a></p>
            <p class="pt-2">
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-xs font-medium text-zinc-300 hover:text-white">
                View on Google Maps <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5 ml-1" />
              </a>
            </p>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
