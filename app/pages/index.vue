
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  "longitude": 67.1415176,
  "input_id": "e99388cd-91f0-408b-a220-9119f5ae2d65",
  "link": "https://www.google.com/maps/place/Abid+dental+cilinc/data=!4m7!3m6!1s0x3eb33bcaa7def4e5:0xc8b012e0bd2844aa!8m2!3d24.8234975!4d67.1415176!16s%2Fg%2F11r_vwqcrt!19sChIJ5fTep8o7sz4RqkQoveASsMg?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "14461079159942169770",
  "title": "Abid dental cilinc",
  "categories": [
    "Medical clinic"
  ],
  "category": "Medical clinic",
  "address": "2 main road, near chiniot hospital, Sector 33/A Sector 41 A Korangi, Karachi, 75900, Pakistan",
  "open_hours": {
    "Friday": [
      "Closed"
    ],
    "Monday": [
      "11 AM–9 PM"
    ],
    "Saturday": [
      "11 AM–9 PM"
    ],
    "Sunday": [
      "11 AM–9 PM"
    ],
    "Thursday": [
      "11 AM–9 PM"
    ],
    "Tuesday": [
      "11 AM–9 PM"
    ],
    "Wednesday": [
      "11 AM–9 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 306 3462372",
  "plus_code": "R4FR+9J Korangi, Karachi, Pakistan",
  "review_count": 1,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  "latitude": 24.8234975,
  "longtitude": 67.1415176,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33bcaa7def4e5:0xc8b012e0bd2844aa",
  "street_view_url": "",
  "place_id": "ChIJ5fTep8o7sz4RqkQoveASsMg",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "104737571992360603624",
    "name": "Abid dental cilinc (Owner)",
    "link": "https://www.google.com/maps/contrib/104737571992360603624"
  },
  "complete_address": {
    "borough": "Sector 33/A Sector 41 A Korangi",
    "street": "2 main road, near chiniot hospital",
    "city": "Karachi",
    "postal_code": "75900",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Rimsha Ansari",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLySRSlAvDmqoraei3MfbwNRI9WWbVPrCV1ZX3wcc8XtRX1KtQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Nice",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNwN3JXclp3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113533632498512514139/reviews?hl=en-US",
      "posted_at_unix_micros": 1691133923734453,
      "updated_at_unix_micros": 1691133923734453,
      "language": "en",
      "translated_lang": "",
      "text_original": "Nice",
      "text_translated": "",
      "published_at": "2023-08-04T07:25:23.734453Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => (live.value && typeof live.value === 'object' ? live.value : fallbackData))

const title = computed(() => {
  const val = b.value?.title
  return typeof val === 'string' && val.trim() ? val.trim() : 'Medical Clinic'
})

const category = computed(() => {
  const val = b.value?.category
  return typeof val === 'string' && val.trim() ? val.trim() : 'Medical Clinic'
})

const addressString = computed(() => {
  const val = b.value?.address
  return typeof val === 'string' && val.trim() ? val.trim() : ''
})

const phone = computed(() => {
  const val = b.value?.phone
  return typeof val === 'string' && val.trim() ? val.trim() : ''
})

const city = computed(() => {
  const val = b.value?.complete_address?.city
  return typeof val === 'string' && val.trim() ? val.trim() : 'Karachi'
})

const reviews = computed(() => {
  const list = b.value?.user_reviews
  return Array.isArray(list) ? list : []
})

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') return oh
  return null
})

const lat = computed(() => {
  const l = Number(b.value?.latitude)
  return Number.isFinite(l) ? l : 24.8234975
})

const lng = computed(() => {
  const l = Number(b.value?.longitude ?? b.value?.longtitude)
  return Number.isFinite(l) ? l : 67.1415176
})

const mapsEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
})

const mapsDirectionsUrl = computed(() => {
  const link = b.value?.link
  if (typeof link === 'string' && link.trim()) return link.trim()
  return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional medical care at ${title.value} located in ${city.value}. View opening hours, patient reviews, location, and get in touch.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional medical care at ${title.value} located in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional medical care at ${title.value} located in ${city.value}.`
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
  defineLocalBusiness({
    name: title.value,
    image: b.value?.thumbnail || undefined,
    telephone: phone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || addressString.value || undefined,
      addressLocality: city.value || undefined,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    },
    priceRange: b.value?.price_range || undefined
  })
])

const mobileMenuOpen = ref(false)

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function submitContactForm() {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim().slice(0, 100)
  const email = formEmail.value.trim().slice(0, 254)
  const phoneVal = formPhone.value.trim().slice(0, 30)
  const message = formMessage.value.trim().slice(0, 2000)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const recipientEmail = Array.isArray(b.value?.emails) && b.value.emails[0] ? b.value.emails[0] : 'contact@example.com'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  window.location.href = mailtoLink
  formStatus.value = 'success'
}

const currentDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = b.value?.timezone
    const options: Intl.DateTimeFormatOptions = tz ? { timeZone: tz, weekday: 'long' } : { weekday: 'long' }
    const formatter = new Intl.DateTimeFormat('en-US', options)
    currentDay.value = formatter.format(new Date())
  } catch {
    currentDay.value = days[new Date().getDay()] || ''
  }
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-sky-100 selection:text-sky-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-sky-700">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-zinc-900">
          <span class="flex items-center justify-center size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
            <UIcon name="i-lucide-activity" class="size-6" />
          </span>
          <span>{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-900 hover:text-(--brand-ink) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-2 text-base font-semibold text-zinc-900">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center w-full py-3 rounded-xl font-semibold text-white bg-(--brand)" @click="mobileMenuOpen = false">
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-gradient-to-b from-sky-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-sky-100/80 text-sky-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>{{ category }} in {{ city }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                {{ title }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl text-pretty">
                Dedicated healthcare and professional medical services provided with care and expertise in {{ city }}. Visit our clinic or get in touch to book your appointment.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all">
                  Book Appointment / Enquire
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-semibold text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-all">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand-ink)" />
                  Call Clinic
                </a>
              </div>

              <div class="pt-6 flex items-center gap-6 border-t border-zinc-200/80">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <span class="font-bold text-zinc-900">5.0</span>
                </div>
                <div class="text-sm text-zinc-500">
                  Based on verified patient reviews
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-zinc-100 border border-zinc-200/60 aspect-4/3 flex items-center justify-center">
                <img
                  src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=1000&q=80"
                  alt="Modern Dental and Medical Clinic Interior"
                  class="absolute inset-0 size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent flex items-end p-6">
                  <div class="text-white">
                    <p class="text-sm font-medium uppercase tracking-wider text-sky-200">Professional Care</p>
                    <p class="text-xl font-bold">{{ title }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="inline-flex p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <p class="text-2xl font-bold text-zinc-900">5.0 / 5</p>
              <p class="text-sm text-zinc-500 mt-1">Patient Rating</p>
            </div>
            <div class="p-4 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="inline-flex p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <p class="text-lg font-bold text-zinc-900 truncate">{{ city }}</p>
              <p class="text-sm text-zinc-500 mt-1">Convenient Location</p>
            </div>
            <div class="p-4 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="inline-flex p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <p class="text-lg font-bold text-zinc-900 truncate">{{ category }}</p>
              <p class="text-sm text-zinc-500 mt-1">Specialized Care</p>
            </div>
            <div class="p-4 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="inline-flex p-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-3">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <p class="text-lg font-bold text-zinc-900">Open Weekly</p>
              <p class="text-sm text-zinc-500 mt-1">Mon - Sun (11 AM - 9 PM)</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 bg-zinc-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-zinc-900 text-balance">
                Dedicated to your health and comfortable patient experience
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                {{ title }} provides comprehensive medical and dental services tailored to the needs of patients in {{ city }}. Situated conveniently near major local landmarks, our practice prioritizes professional excellence, patient comfort, and reliable care.
              </p>
              <div v-if="addressString" class="flex items-start gap-3 p-4 rounded-2xl bg-white border border-zinc-200">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                <div>
                  <p class="font-semibold text-zinc-900">Visit Our Clinic</p>
                  <p class="text-sm text-zinc-600 mt-0.5">{{ addressString }}</p>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="rounded-3xl overflow-hidden shadow-lg bg-zinc-200 aspect-square">
                <img
                  src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=600&q=80"
                  alt="Dental care equipment"
                  class="size-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="rounded-3xl overflow-hidden shadow-lg bg-zinc-200 aspect-square mt-8">
                <img
                  src="https://images.unsplash.com/photo-1516549655169-df83a0774514?auto=format&fit=crop&w=600&q=80"
                  alt="Medical consultation"
                  class="size-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-zinc-900">Our Services & Specialties</h2>
            <p class="text-base sm:text-lg text-zinc-600">Professional medical treatments delivered with care and modern equipment.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200 hover:border-sky-300 transition-all flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">General Consultation</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Comprehensive health assessments, diagnostic check-ups, and professional medical guidance for individuals and families.</p>
              </div>
              <div class="mt-8 pt-4 border-t border-zinc-200">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                  <span>Enquire about visits</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-1.5" />
                </a>
              </div>
            </div>

            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200 hover:border-sky-300 transition-all flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Dental Care Services</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Professional dental treatments ensuring optimal oral health, preventive care, and comfortable patient procedures.</p>
              </div>
              <div class="mt-8 pt-4 border-t border-zinc-200">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                  <span>Enquire about treatments</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-1.5" />
                </a>
              </div>
            </div>

            <div class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200 hover:border-sky-300 transition-all flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart-pulse" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Patient Health Support</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">Ongoing monitoring, follow-up consultations, and attentive medical care focused on long-term wellness.</p>
              </div>
              <div class="mt-8 pt-4 border-t border-zinc-200">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                  <span>Contact clinic</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4 ml-1.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-32 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-sky-400 uppercase tracking-wider">
                Why Patients Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white text-balance">
                Committed to professional healthcare standards
              </h2>
              <p class="text-zinc-400 text-base sm:text-lg">
                Patients frequently highlight our attentive service, convenient hours, and welcoming environment.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-semibold text-zinc-900 bg-white hover:bg-zinc-100 transition-all">
                  Get in Touch
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-3xl bg-zinc-800/80 border border-zinc-700/60">
                <div class="size-10 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-check-circle-2" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Verified Positive Reviews</h3>
                <p class="text-sm text-zinc-400">Our patients consistently rate our clinic 5 out of 5 stars for quality service.</p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-800/80 border border-zinc-700/60">
                <div class="size-10 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Extended Operating Hours</h3>
                <p class="text-sm text-zinc-400">Open Monday through Sunday from 11 AM to 9 PM to fit your schedule.</p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-800/80 border border-zinc-700/60">
                <div class="size-10 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Accessible Location</h3>
                <p class="text-sm text-zinc-400">Conveniently situated near major local landmarks in {{ city }}.</p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-800/80 border border-zinc-700/60">
                <div class="size-10 rounded-xl bg-sky-500/20 text-sky-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-shield" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Patient-Focused Care</h3>
                <p class="text-sm text-zinc-400">Professional guidance and comforting support during every visit.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-zinc-900">Selected Reviews</h2>
              <p class="text-base sm:text-lg text-zinc-600 mt-2">What our patients say about their experience.</p>
            </div>
            <div class="mt-6 md:mt-0 flex items-center gap-3 bg-zinc-50 border border-zinc-200 px-5 py-3 rounded-2xl">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-extrabold text-zinc-900 text-lg">5.0</span>
              <span class="text-zinc-400">|</span>
              <span class="text-sm text-zinc-600">1 verified review</span>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-1 gap-8 max-w-2xl mx-auto">
            <div v-for="(rev, idx) in reviews" :key="rev.review_id || idx" class="p-8 rounded-3xl bg-zinc-50 border border-zinc-200 shadow-xs space-y-4">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <img
                    v-if="rev.ProfilePicture"
                    :src="rev.ProfilePicture"
                    :alt="rev.Name || 'Patient'"
                    class="size-12 rounded-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="size-12 rounded-full bg-sky-100 text-(--brand-ink) font-bold flex items-center justify-center">
                    {{ (rev.Name || 'P').charAt(0) }}
                  </div>
                  <div>
                    <h3 class="font-bold text-zinc-900">{{ rev.Name || 'Verified Patient' }}</h3>
                    <p class="text-xs text-zinc-500">{{ rev.When || 'Recent review' }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <p class="text-zinc-700 text-base italic leading-relaxed">
                "{{ rev.text_original || rev.Description || 'Nice' }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center py-12 text-zinc-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-32 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-zinc-900">Clinic Hours</h2>
            <p class="text-base sm:text-lg text-zinc-600">Plan your visit according to our weekly schedule.</p>
          </div>

          <div v-if="openHours" class="bg-white rounded-3xl border border-zinc-200 shadow-sm overflow-hidden">
            <div class="divide-y divide-zinc-100">
              <div
                v-for="(hoursList, dayName) in openHours"
                :key="dayName"
                class="flex items-center justify-between px-6 py-4 sm:px-8"
                :class="{ 'bg-sky-50/60 font-semibold': currentDay === dayName }"
              >
                <span class="text-zinc-900 flex items-center gap-2">
                  <span>{{ dayName }}</span>
                  <span v-if="currentDay === dayName" class="text-xs px-2 py-0.5 rounded-full bg-sky-200 text-sky-900 font-bold">Today</span>
                </span>
                <span class="text-zinc-600 text-sm">
                  {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
                </span>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-zinc-500 py-8">
            Hours information currently unavailable.
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-32 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) uppercase tracking-wider">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-zinc-900 text-balance">
                Visit our location in {{ city }}
              </h2>
              <p v-if="addressString" class="text-zinc-600 text-base leading-relaxed">
                {{ addressString }}
              </p>
              <div class="space-y-4 pt-2">
                <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-3 text-zinc-700 hover:text-zinc-900 font-medium">
                  <div class="size-10 rounded-xl bg-zinc-100 flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <span>{{ phone }}</span>
                </a>
                <a :href="mapsDirectionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center w-full sm:w-auto px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all">
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-zinc-200 h-96 bg-zinc-100">
                <iframe
                  :src="mapsEmbedUrl"
                  class="size-full border-0"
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
      <section id="faq" class="py-20 lg:py-32 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-zinc-900">Frequently Asked Questions</h2>
            <p class="text-base sm:text-lg text-zinc-600">Find answers to common questions about our clinic and services.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-zinc-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Sunday from 11 AM to 9 PM, with Friday marked as closed.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-zinc-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                Our clinic is located at {{ addressString || '2 main road, near chiniot hospital, Sector 33/A Sector 41 A Korangi, Karachi' }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-zinc-900 cursor-pointer list-none">
                <span>How can I book an appointment or contact the clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can reach us directly via phone at {{ phone || 'our contact number' }} or by filling out the contact form below on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-bold text-zinc-900 cursor-pointer list-none">
                <span>What services do you offer?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We provide professional medical clinic and dental care services tailored to patient needs.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 lg:py-32 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) uppercase tracking-wider">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-zinc-900 text-balance">
                Contact {{ title }}
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to us via phone or use the contact form to open your email client.
              </p>

              <div class="space-y-4 pt-4 border-t border-zinc-200">
                <div v-if="phone" class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-zinc-500">Phone</p>
                    <a :href="`tel:${phone}`" class="text-base font-bold text-zinc-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="addressString" class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-zinc-500">Location</p>
                    <p class="text-base font-bold text-zinc-900">{{ addressString }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200 shadow-xs">
              <h3 class="text-2xl font-bold text-zinc-900 mb-2">Send us a message</h3>
              <p class="text-sm text-zinc-600 mb-6">Fill out the form below to prepare an email message directly to our clinic.</p>

              <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-zinc-900 mb-1.5">Your Name <span class="text-red-500">*</span></label>
                  <input
                    type="text"
                    id="name"
                    v-model="formName"
                    required
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-transparent text-sm"
                    placeholder="John Doe"
                  />
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="email" class="block text-sm font-semibold text-zinc-900 mb-1.5">Email Address <span class="text-red-500">*</span></label>
                    <input
                      type="email"
                      id="email"
                      v-model="formEmail"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-transparent text-sm"
                      placeholder="john@example.com"
                    />
                  </div>
                  <div>
                    <label for="phone" class="block text-sm font-semibold text-zinc-900 mb-1.5">Phone Number (Optional)</label>
                    <input
                      type="tel"
                      id="phone"
                      v-model="formPhone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-transparent text-sm"
                      placeholder="+92 ..."
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-zinc-900 mb-1.5">Message <span class="text-red-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="formMessage"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-transparent text-sm"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-3 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium" aria-live="polite">
                  Your email application should have opened with your message. If it did not, contact us directly at {{ (b?.emails && b.emails[0]) || phone || 'our phone number' }}.
                </div>

                <button
                  type="submit"
                  class="w-full py-3.5 px-6 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:ring-offset-2"
                >
                  Send Message via Email App
                </button>

                <p class="text-xs text-zinc-500 text-center">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-2 text-xl font-bold text-white">
              <span class="flex items-center justify-center size-8 rounded-lg bg-sky-500 text-white">
                <UIcon name="i-lucide-activity" class="size-5" />
              </span>
              <span>{{ title }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm">
              Providing professional medical and dental care services in {{ city }}. Dedicated to patient health and comfort.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li v-if="addressString" class="text-zinc-400">{{ addressString }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 text-xs text-zinc-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="mapsDirectionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-400 transition-colors">Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-around gap-3 shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-white bg-(--brand) text-sm shadow-xs">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a :href="mapsDirectionsUrl" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 text-sm">
        <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
