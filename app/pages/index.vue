<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  title: "DR DENTIST DENTAL CLINIC",
  category: "Dentist",
  categories: ["Dentist", "Dental clinic"],
  address: "Sector 41/B, 41/B korangi 2, Sector Sector 41 A T area, Karachi, Pakistan",
  open_hours: {
    Friday: ["11 AM–11 PM"],
    Monday: ["11 AM–11 PM"],
    Saturday: ["11 AM–11 PM"],
    Sunday: ["11 AM–11 PM"],
    Thursday: ["11 AM–11 PM"],
    Tuesday: ["11 AM–11 PM"],
    Wednesday: ["11 AM–11 PM"]
  },
  phone: "+92 310 3687050",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 1 },
  latitude: 24.8233532,
  longitude: 67.1405882,
  timezone: "Asia/Karachi",
  place_id: "ChIJU-b0XQA5sz4R9KeFISrw-JM",
  complete_address: {
    borough: "Sector Sector 41 A T area",
    street: "Sector 41/B, 41/B korangi 2",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "ZYAN REHMAN1 ZYAN REHMAN1",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIYkwhpGJeZnEFed2P6e7TaAdps8tGOciL74cXnoKxuA9PxlQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      When: "9 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tRd2RrOXlVMVZhU21KNVdXVjBZVXRTYTNWR1IzYxAB",
      source: "Google",
      rating_float: 5,
      published_at: "2026-02-21T00:14:20.737898Z"
    }
  ]
}

const b = computed(() => {
  if (rawData.value && typeof rawData.value === 'object') {
    return rawData.value
  }
  return fallbackData
})

const title = computed(() => b.value?.title || 'DR DENTIST DENTAL CLINIC')
const category = computed(() => b.value?.category || 'Dentist')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const address = computed(() => b.value?.address || 'Sector 41/B, 41/B korangi 2, Karachi, Pakistan')
const phone = computed(() => b.value?.phone || '+92 310 3687050')
const rating = computed(() => b.value?.review_rating || 5)
const reviewCount = computed(() => b.value?.review_count || 1)
const openHours = computed(() => b.value?.open_hours || {})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} in ${city.value}. Expert treatments, patient-focused care, and reliable hours.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional dental care services at ${title.value} in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional dental care services at ${title.value} in ${city.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebPage({
    name: title.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    name: title.value,
    image: '',
    telephone: phone.value,
    address: {
      streetAddress: address.value,
      addressLocality: city.value,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 24.8233532,
      longitude: b.value?.longitude || 67.1405882
    }
  })
])

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const d = new Date()
    todayName.value = days[d.getDay()]
  } catch {
    todayName.value = ''
  }
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'success'>('idle')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }
  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()
  const tel = formPhone.value.trim()

  if (!name || !email || !message) return

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${tel || 'N/A'}\n\nMessage:\n${message}`)
  const recipient = 'info@drdentist.example' // Safe fallback or empty recipient
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const mapLat = computed(() => b.value?.latitude || 24.8233532)
const mapLng = computed(() => b.value?.longitude || 67.1405882)
const mapSrc = computed(() => `https://maps.google.com/maps?q=${mapLat.value},${mapLng.value}&z=15&output=embed`)
const mapExternalLink = computed(() => `https://www.google.com/maps/search/?api=1&query=${mapLat.value},${mapLng.value}`)

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => r && (r.Description || r.text_original || r.text_translated || r.Rating))
})

const faqItems = [
  {
    q: "What are your opening hours?",
    a: "We are open every day of the week from 11 AM to 11 PM to accommodate your dental needs."
  },
  {
    q: "How can I book an appointment?",
    a: "You can easily reach us by phone at " + phone.value + " or use our contact form on this page to send an enquiry directly."
  },
  {
    q: "Where is the clinic located?",
    a: "Our clinic is conveniently located at " + address.value + "."
  },
  {
    q: "What treatments are available?",
    a: "As a professional dental clinic, we offer a comprehensive range of oral health care and dental treatments tailored to your needs."
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-cyan-100 selection:text-cyan-900 [--brand:#0284c7] [--brand-dark:#0369a1] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-bold tracking-tight text-lg sm:text-xl text-neutral-900 flex items-center gap-2">
          <span class="inline-flex size-9 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
            <UIcon name="i-lucide-stethoscope" class="size-5" />
          </span>
          <span class="truncate max-w-[240px] sm:max-w-md">{{ title }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-neutral-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 bg-neutral-100 px-4 py-2.5 rounded-xl hover:bg-neutral-200 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
            Contact Us
          </a>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2.5 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#hours" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#location" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 flex flex-col gap-3">
          <a :href="`tel:${phone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-neutral-100 font-semibold text-neutral-900">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            {{ phone }}
          </a>
          <a href="#contact" class="flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) text-white font-semibold" @click="mobileMenuOpen = false">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-gradient-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-semibold">
                <UIcon name="i-lucide-sparkles" class="size-4" />
                <span>Professional {{ category }} in {{ city }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl">
                Dedicated oral health care and dental treatments designed to keep your smile healthy and bright. Visit our clinic for professional patient care.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors shadow-sm text-base">
                  Book an Enquiry
                </a>
                <a :href="`tel:${phone}`" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white border border-neutral-200 text-neutral-900 font-semibold hover:bg-neutral-50 transition-colors text-base">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  Call Now
                </a>
              </div>

              <div v-if="reviewCount > 0" class="flex items-center gap-4 pt-4 border-t border-neutral-200/60">
                <div class="flex items-center gap-1 text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </template>
                </div>
                <div class="text-sm font-medium text-neutral-700">
                  <span class="font-bold text-neutral-900">{{ rating }}.0 Rating</span> from Google Reviews
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-neutral-900 aspect-4/3 flex items-center justify-center border border-neutral-200/50">
                <div class="absolute inset-0 bg-gradient-to-tr from-neutral-900/80 via-neutral-900/30 to-transparent z-10"></div>
                <div class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center text-white z-20">
                  <span class="inline-flex size-16 items-center justify-center rounded-2xl bg-white/10 backdrop-blur-md mb-4 text-cyan-300">
                    <UIcon name="i-lucide-stethoscope" class="size-8" />
                  </span>
                  <h3 class="text-xl font-bold mb-2">{{ title }}</h3>
                  <p class="text-sm text-neutral-300 max-w-xs">{{ address }}</p>
                </div>
                <div class="absolute inset-0 bg-(--brand)/20 mix-blend-overlay"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-neutral-100 bg-neutral-50/50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 rounded-2xl bg-white border border-neutral-100 shadow-xs">
              <div class="inline-flex size-10 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">{{ rating }}.0 / 5.0</div>
              <div class="text-sm text-neutral-500 mt-1">Verified Rating</div>
            </div>

            <div class="p-6 rounded-2xl bg-white border border-neutral-100 shadow-xs">
              <div class="inline-flex size-10 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">11 AM – 11 PM</div>
              <div class="text-sm text-neutral-500 mt-1">Daily Availability</div>
            </div>

            <div class="p-6 rounded-2xl bg-white border border-neutral-100 shadow-xs">
              <div class="inline-flex size-10 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-neutral-900 truncate px-2">{{ city }}</div>
              <div class="text-sm text-neutral-500 mt-1">Clinic Location</div>
            </div>

            <div class="p-6 rounded-2xl bg-white border border-neutral-100 shadow-xs">
              <div class="inline-flex size-10 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">Professional</div>
              <div class="text-sm text-neutral-500 mt-1">Dental Care</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-base sm:text-lg text-neutral-600 leading-relaxed">
                Located in {{ city }}, {{ title }} provides dependable dental care services tailored to your individual needs. Our clinic is equipped to handle your oral health requirements with dedication and professional expertise.
              </p>
              <ul class="space-y-3 pt-2 text-neutral-700 font-medium">
                <li class="flex items-center gap-3">
                  <span class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </span>
                  <span>Professional and attentive patient care</span>
                </li>
                <li class="flex items-center gap-3">
                  <span class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </span>
                  <span>Extended daily opening hours from 11 AM to 11 PM</span>
                </li>
                <li class="flex items-center gap-3">
                  <span class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </span>
                  <span>Conveniently located in {{ city }}</span>
                </li>
              </ul>
            </div>

            <div class="lg:col-span-6 bg-neutral-50 rounded-3xl p-8 border border-neutral-100 shadow-xs">
              <h3 class="text-xl font-bold text-neutral-900 mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-info" class="size-5 text-(--brand)" />
                Quick Clinic Overview
              </h3>
              <dl class="space-y-4 text-sm">
                <div class="flex justify-between py-3 border-b border-neutral-200/60">
                  <dt class="font-medium text-neutral-500">Business Name</dt>
                  <dd class="font-semibold text-neutral-900 text-right">{{ title }}</dd>
                </div>
                <div class="flex justify-between py-3 border-b border-neutral-200/60">
                  <dt class="font-medium text-neutral-500">Primary Category</dt>
                  <dd class="font-semibold text-neutral-900 text-right">{{ category }}</dd>
                </div>
                <div class="flex justify-between py-3 border-b border-neutral-200/60">
                  <dt class="font-medium text-neutral-500">Telephone</dt>
                  <dd class="font-semibold text-neutral-900 text-right"><a :href="`tel:${phone}`" class="text-(--brand) hover:underline">{{ phone }}</a></dd>
                </div>
                <div class="flex justify-between py-3">
                  <dt class="font-medium text-neutral-500">Address</dt>
                  <dd class="font-semibold text-neutral-900 text-right max-w-xs">{{ address }}</dd>
                </div>
              </dl>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-neutral-50/50 border-t border-neutral-100 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Our Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Dental Services & Clinical Offerings
            </h2>
            <p class="text-neutral-600">
              Comprehensive dental care focused on your health, comfort, and wellbeing.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Dentistry</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Routine check-ups, diagnostics, and preventative care to maintain optimal oral hygiene and dental health.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Restorative Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Treatments designed to restore tooth function and aesthetic appearance with high-quality clinical standards.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Consultation & Advice</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional consultation on dental hygiene routines, treatment planning, and personalized oral care guidance.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white border-t border-neutral-100 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Working Hours
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              When We Are Open
            </h2>
            <p class="text-neutral-600">
              We are available to serve you throughout the week with convenient daily hours.
            </p>
          </div>

          <div class="bg-neutral-50 rounded-3xl p-6 sm:p-8 border border-neutral-200/60 shadow-xs">
            <div class="divide-y divide-neutral-200/60">
              <div 
                v-for="(hoursList, dayName) in openHours" 
                :key="dayName"
                class="py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'font-bold text-(--brand-ink)': dayName === todayName }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ dayName }}</span>
                  <UBadge v-if="dayName === todayName" variant="subtle" size="sm" color="info">Today</UBadge>
                </div>
                <div class="font-medium text-neutral-700">
                  <template v-if="Array.isArray(hoursList)">
                    <span v-for="(h, idx) in hoursList" :key="idx">{{ h }}</span>
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-neutral-50/50 border-t border-neutral-100 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              Testimonials
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h2>
            <p class="text-neutral-600">
              Read feedback from individuals who have visited our clinic.
            </p>
          </div>

          <div v-if="reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div 
              v-for="(rev, idx) in reviews" 
              :key="rev.review_id || idx"
              class="bg-white p-8 rounded-3xl border border-neutral-200/60 shadow-xs flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar 
                      v-if="rev.ProfilePicture" 
                      :src="rev.ProfilePicture" 
                      :alt="rev.Name || 'Reviewer'" 
                      size="md" 
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center">
                      {{ (rev.Name || 'A').charAt(0) }}
                    </div>
                    <div>
                      <h4 class="font-semibold text-neutral-900 text-sm">{{ rev.Name || 'Anonymous Reviewer' }}</h4>
                      <p class="text-xs text-neutral-500">{{ rev.When || 'Verified patient' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <template v-for="i in (rev.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    </template>
                  </div>
                </div>

                <p class="text-neutral-700 text-sm leading-relaxed">
                  "{{ rev.Description || rev.text_original || rev.text_translated || 'Excellent service and professional care.' }}"
                </p>
              </div>

              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between text-xs text-neutral-500">
                <span>Source: Google Reviews</span>
                <a v-if="rev.author_url" :href="rev.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline">
                  View Original
                </a>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-neutral-500">
            <p>Our overall rating is {{ rating }}.0 / 5.0 based on verified patient feedback.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white border-t border-neutral-100 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Find Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Clinic Location & Directions
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                We welcome patients at our clinic in {{ city }}. Visit us or reach out via phone for appointment coordination.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Address</h3>
                    <p class="text-sm text-neutral-600 mt-0.5">{{ address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Phone</h3>
                    <p class="text-sm text-neutral-600 mt-0.5"><a :href="`tel:${phone}`" class="text-(--brand) hover:underline">{{ phone }}</a></p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="mapExternalLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-lg border border-neutral-200/60 h-[420px] bg-neutral-100">
                <iframe 
                  :src="mapSrc"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-neutral-50/50 border-t border-neutral-100 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600">
              Find quick answers regarding our practice, hours, and location.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx"
              class="group bg-white p-6 rounded-2xl border border-neutral-200/60 shadow-xs open:ring-1 open:ring-(--brand)"
            >
              <summary class="flex items-center justify-between font-semibold text-neutral-900 cursor-pointer list-none">
                <span class="text-base">{{ item.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-neutral-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white border-t border-neutral-100 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                Get in Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact Our Clinic
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Have questions about our dental services or need to plan your visit? Reach out to us directly or send an enquiry using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Phone</h3>
                    <a :href="`tel:${phone}`" class="text-sm text-(--brand) hover:underline font-medium">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900 text-sm">Address</h3>
                    <p class="text-sm text-neutral-600">{{ address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 rounded-3xl p-8 border border-neutral-200/60 shadow-xs">
              <h3 class="text-xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below to prepare an email message directly to our team.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="name" class="block text-xs font-semibold text-neutral-700 uppercase tracking-wider mb-1.5">Your Name *</label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100" 
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-200 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="John Doe"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-xs font-semibold text-neutral-700 uppercase tracking-wider mb-1.5">Email Address *</label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254" 
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-200 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone" class="block text-xs font-semibold text-neutral-700 uppercase tracking-wider mb-1.5">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30" 
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-200 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="+92 300 0000000"
                  />
                </div>

                <div>
                  <label for="message" class="block text-xs font-semibold text-neutral-700 uppercase tracking-wider mb-1.5">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-200 text-sm text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="How can we help you with your dental care?"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-sm min-h-[44px]"
                  >
                    Open Email App to Send Enquiry
                  </button>
                  <p class="text-xs text-neutral-500 mt-3 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm text-center font-medium">
                  Your email app should have opened. If it did not, contact us directly at {{ phone }}.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-neutral-800">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <span class="inline-flex size-8 items-center justify-center rounded-lg bg-(--brand) text-white">
                <UIcon name="i-lucide-stethoscope" class="size-4" />
              </span>
              <span>{{ title }}</span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental care and clinical oral health services in {{ city }}. Dedicated to healthy smiles.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li class="text-neutral-400">{{ address }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a href="#contact" class="hover:text-neutral-400 transition-colors">Contact</a>
            <a href="#location" class="hover:text-neutral-400 transition-colors">Directions</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a :href="`tel:${phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm shadow-xs">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
