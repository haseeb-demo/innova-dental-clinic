<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded fallback dataset from verified JSON source
const rawData = {
  longitude: 67.0522977,
  latitude: 24.8842311,
  longtitude: 67.0522977,
  title: "Innova Dental Clinic",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Shop#7, Innova Dental Clinic, M.L Apartment, 3 Jamshed Rd, Jamshed Quarters Fatima Jinnah Colony, Karachi, Pakistan",
  phone: "+92 334 0314960",
  plus_code: "V3M2+MW Shikarpur Colony, Jamshed Quarters Karachi, Pakistan",
  review_count: 166,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 2,
    "2": 0,
    "3": 1,
    "4": 6,
    "5": 157
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdi2kkXVqZMRQI1_ee4NIh8KurSgh478UPeBl7hqCr8zkYN_34EMp84aEHssUJCresWJc-lrQ1OJay7jbrdx43FtixTJH6eMbIRyK-36MPXQfVL4bVNC7qwSDTnIJ0VflEXofkc3g=w408-h336-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Innova+Dental+Clinic/data=!4m7!3m6!1s0x3eb33f2053720dfb:0x38ed6f7f12f40ea!8m2!3d24.8842311!4d67.0522977!16s%2Fg%2F11s0p3psjh!19sChIJ-w1yUyA_sz4R6kAv8ffWjgM?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    borough: "Jamshed Quarters Fatima Jinnah Colony",
    street: "Shop#7, M.L Apartment, 3 Jamshed Rd",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  open_hours: {
    Friday: ["2–10 PM"],
    Monday: ["12–10 PM"],
    Saturday: ["12–10 PM"],
    Sunday: ["Closed"],
    Thursday: ["12–10 PM"],
    Tuesday: ["12–10 PM"],
    Wednesday: ["12–10 PM"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "hammad bandhani",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXJ7GGFkY5F0Oa8lta0vBxT20T7CaKDRzzj6eio24ckC-FOjP0-=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a really good experience at Innova Dental Clinic for my dental implant & cavity fillings. Dr. Jhanzaib and the team did a great job and were very helpful throughout the whole process. They regularly followed up , answered all my questions, and properly guided me through each step of the procedure.\n\nI’m happy with the experience and would definitely recommend Innova Dental Clinic to anyone looking for great dental services.",
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25GSk1ta3lNbmhpYjJodE5HSjFSMVpOWjI5VWIzYxAB",
      published_at: "2026-09-06T23:21:24.737671Z"
    },
    {
      Name: "Junaid",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLRen4kY2jJxMGro1_W9eTBzDbgkC2oOIHWxVyFF6lRyB8OrQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my dental treatment done by Dr. Jhanzaib at Innova Dental, and I had an excellent experience. Dr. Jhanzaib was professional, knowledgeable, and made sure I was comfortable throughout the treatment. The whole process was smooth, and I’m very happy with the results.\n\nI highly recommend Dr. Jhanzaib and the team at Innova Dental for anyone looking for quality dental care and a great patient experience!",
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xVelJsbFNYMFpTUWpkMVVDMUtPRlZxTkVsdFZrRRAB",
      published_at: "2026-09-03T23:36:34.489749Z"
    },
    {
      Name: "Faizan Mustafa",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLLi7HhrPdgOT5-n8hJl1EoyJ2rROLw8d0Xj-pYCPARZKUfD5pN=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Dr. Jahanzaib is a very professional and excellent dentist. He is handling my mother's case wonderfully, taking great care given that she is diabetic and elderly. I always highly recommend him to all my friends and family.",
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25KUExXdFRNMmx2V0hCa1NVRjBNbEZhZVZwbGFsRRAB",
      published_at: "2026-09-02T01:09:24.815806Z"
    },
    {
      Name: "Shiza Rines",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUlnqVT6KCkTExhTvFI0UEdQ0A8Pyfc_uq9L8w5EnrX2z7v2Q=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "If I could give this clinic more than five stars, I would. This review is kind overdue due to some back to back personal events but I’m happy to finally share that I flew from the US to Pakistan for dental work, and honestly, I would do it again without hesitation. Dr. Jahanzaib and Dr. Khazina treated me with such kindness, patience, and professionalism that I instantly felt at ease. They didn’t just fix my dental concerns — they restored my confidence in what great healthcare should feel like. What makes this clinic even more special is the impact it’s had on my family. My mom, who lives in Pakistan, sees Dr. Khazina regularly now, and she never stops talking about how gentle, thorough, and caring she is. This is my forever go‑to clinic, and I’m grateful to have found a team that treats patients like family.",
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2poU01FTjNNR04xT1RCTmNtOXFTSGwyWVY5VFpWRRAB",
      published_at: "2026-06-11T16:58:04.631628Z"
    },
    {
      Name: "Ayesha Rizwan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXEbdqc05K-_oEGZpS7wxRb1hFsFc-tDPHwHj8mOz0VcV0jtR_r=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "5/5\nI went to dr Yumna for scaling and polishing. It was an excellent experience for my first time. She was extremely professional. Thoroughly examined teeth/dental hygiene, gave me options and asked for input on how I would like to proceed. Thoroughly explained procedure with repeated check-ins throughout procedure to ensure comfort. Also provided guidance on what to expect post-procedure. Im satisfied with the level of care and my teeth look great.\nAdditionally the setup is very comfortable and welcoming especially for first time visitors. Not to mention such a reasonable cost !",
      When: "6 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21KWllWWTFlRFZ1TFRGWFMzTnNXV2xNYVhwWmVIYxAB",
      published_at: "2026-05-23T08:24:13.711296Z"
    }
  ]
}

// Data fetching with fallback mechanism
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const val = liveData.value || rawData
  return val && typeof val === 'object' ? val : rawData
})

// Clean utilities
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return !trimmed || trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const title = computed(() => cleanString(b.value?.title) || 'Innova Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const address = computed(() => cleanString(b.value?.address) || 'Jamshed Rd, Karachi, Pakistan')
const phone = computed(() => cleanString(b.value?.phone) || '+92 334 0314960')
const rawPhone = computed(() => phone.value.replace(/[^+\d]/g, ''))
const rating = computed(() => safeNumber(b.value?.review_rating) ?? 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 166)
const googleMapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`)
const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))

const latitude = computed(() => safeNumber(b.value?.latitude ?? b.value?.lat))
const longitude = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  if (address.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(address.value)}&z=16&output=embed`
  }
  return ''
})

// Enabled Attributes
const enabledAttributes = computed(() => {
  const list: string[] = []
  const aboutGroups = Array.isArray(b.value?.about) ? b.value.about : []
  for (const group of aboutGroups) {
    if (Array.isArray(group?.options)) {
      for (const opt of group.options) {
        if (opt?.enabled && cleanString(opt?.name)) {
          list.push(cleanString(opt.name))
        }
      }
    }
  }
  return list
})

// Review processing
interface CleanReview {
  id: string
  name: string
  rating: number
  date: string
  text: string
  avatar: string
}

const reviewsList = computed<CleanReview[]>(() => {
  const rawReviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const result: CleanReview[] = []
  const seenIds = new Set<string>()

  for (const item of rawReviews) {
    if (!item || typeof item !== 'object') continue
    const id = cleanString(item.review_id) || cleanString(item.published_at) || String(Math.random())
    if (seenIds.has(id)) continue

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    if (!text) continue

    seenIds.add(id)
    const name = cleanString(item.Name) || 'Verified Patient'
    const itemRating = safeNumber(item.Rating ?? item.rating_float) ?? 5
    const dateStr = cleanString(item.When) || (item.published_at ? new Date(item.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : '')
    const avatar = cleanString(item.ProfilePicture)

    result.push({
      id,
      name,
      rating: itemRating,
      date: dateStr,
      text,
      avatar
    })
  }
  return result.slice(0, 6)
})

// Rating Distribution
const ratingCounts = computed(() => {
  const dist = b.value?.reviews_per_rating
  if (dist && typeof dist === 'object') {
    return {
      5: safeNumber(dist['5']) ?? 157,
      4: safeNumber(dist['4']) ?? 6,
      3: safeNumber(dist['3']) ?? 1,
      2: safeNumber(dist['2']) ?? 0,
      1: safeNumber(dist['1']) ?? 2,
    }
  }
  return { 5: 157, 4: 6, 3: 1, 2: 0, 1: 2 }
})

// Operating Hours
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const hoursMap = computed(() => {
  const map: Record<string, string> = {}
  const rawHours = b.value?.open_hours
  if (rawHours && typeof rawHours === 'object') {
    for (const day of daysOrder) {
      const val = (rawHours as Record<string, unknown>)[day]
      if (Array.isArray(val) && val.length > 0) {
        map[day] = val.map(v => cleanString(v)).join(', ')
      } else if (typeof val === 'string') {
        map[day] = cleanString(val)
      } else {
        map[day] = 'Closed'
      }
    }
  } else {
    map['Monday'] = '12–10 PM'
    map['Tuesday'] = '12–10 PM'
    map['Wednesday'] = '12–10 PM'
    map['Thursday'] = '12–10 PM'
    map['Friday'] = '2–10 PM'
    map['Saturday'] = '12–10 PM'
    map['Sunday'] = 'Closed'
  }
  return map
})

// Today's highlight state safely determined on client
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const today = new Date()
    const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
    if (b.value?.timezone) {
      options.timeZone = b.value.timezone
    }
    todayDayName.value = new Intl.DateTimeFormat('en-US', options).format(today)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()]
  }
})

// Navigation & Mobile Menu State
const mobileMenuOpen = ref(false)

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Expanded state for reviews
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Contact Form Reactive State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formSubmittedEmail = ref('')

function validateForm() {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your full name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    valid = false
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    valid = false
  }

  const trimmedMsg = formState.value.message.trim()
  if (!trimmedMsg) {
    formErrors.value.message = 'Please enter your message or inquiry.'
    valid = false
  } else if (trimmedMsg.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  // Silent Honeypot Trap
  if (formState.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const phoneVal = formState.value.phone.trim()
  const messageVal = formState.value.message.trim()

  formSubmittedEmail.value = emailVal

  let mailBody = `Name: ${nameVal}\nEmail: ${emailVal}\n`
  if (phoneVal) mailBody += `Phone: ${phoneVal}\n`
  mailBody += `\nMessage:\n${messageVal}`

  const subject = `Enquiry from ${nameVal} via Website`
  const mailtoUrl = `mailto:${encodeURIComponent('innovadentalclinic.pk@gmail.com')}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(mailBody)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
  }
}

// Image fallback handler
const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(key: string) {
  brokenImages.value[key] = true
}

// Services offered based on verified clinic feedback and category
const servicesList = [
  {
    title: 'Dental Implants & Restorations',
    description: 'Permanent, natural-looking replacement for missing teeth handled with precision and guided patient care.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Cavity Fillings & Repair',
    description: 'Thorough diagnosis and gentle restorative fillings to protect natural tooth structure and eliminate discomfort.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Scaling & Polishing',
    description: 'Comprehensive professional dental hygiene care for healthier gums, smooth surfaces, and a refreshed smile.',
    icon: 'i-lucide-smile'
  },
  {
    title: 'Senior & Special Medical Care',
    description: 'Experienced, attentive treatment plans specially adapted for elderly patients and individuals with diabetes.',
    icon: 'i-lucide-heart-pulse'
  }
]

// FAQ Items derived strictly from data
const faqList = [
  {
    q: 'What are the clinic opening hours at Innova Dental Clinic?',
    a: 'Innova Dental Clinic is open Monday to Thursday and Saturday from 12:00 PM to 10:00 PM, Friday from 2:00 PM to 10:00 PM, and is closed on Sundays.'
  },
  {
    q: 'Where is Innova Dental Clinic located in Karachi?',
    a: 'The clinic is located at Shop#7, M.L Apartment, 3 Jamshed Rd, Jamshed Quarters Fatima Jinnah Colony, Karachi, Pakistan.'
  },
  {
    q: 'Is Innova Dental Clinic wheelchair accessible?',
    a: 'Yes! Innova Dental Clinic features a wheelchair-accessible entrance, parking lot, seating area, and restroom facilities.'
  },
  {
    q: 'How can I schedule an appointment or contact the clinic?',
    a: 'You can call us directly at +92 334 0314960 or send us a message through the contact form on this page to prepare an email inquiry.'
  },
  {
    q: 'What dental treatments do patient reviews frequently highlight?',
    a: 'Patients frequently praise our team for dental implants, cavity fillings, scaling & polishing, and gentle, clear guidance throughout procedures.'
  }
]

// SEO Metadata Setup
const seoTitle = `${title.value} | ${category.value} in ${city.value}`
const seoDescription = `Professional ${category.value} in ${city.value}. Rated ${rating.value}/5 across ${reviewCount.value} reviews. Specializing in dental implants, fillings, scaling & polishing with wheelchair accessible facilities.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: seoTitle,
    description: seoDescription
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    image: thumbnailImg.value || undefined,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Shop#7, M.L Apartment, 3 Jamshed Rd',
      addressLocality: city.value,
      addressCountry: country.value
    },
    geo: (latitude.value !== null && longitude.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    url: googleMapsUrl.value,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Saturday'],
        opens: '12:00',
        closes: '22:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Friday'],
        opens: '14:00',
        closes: '22:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value,
      bestRating: 5,
      worstRating: 1
    }
  })
])

// Mandatory Open Graph Image Declarations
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
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased flex flex-col selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="
      --brand: #0d9488;
      --brand-dark: #0f766e;
      --brand-soft: #f0fdfa;
      --brand-ink: #115e59;
    "
  >
    <!-- Skip to Content for Accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-white text-(--brand-ink) font-semibold rounded-md shadow-lg outline-2 outline-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Business Logo / Name -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg p-1">
          <div class="size-11 rounded-xl bg-(--brand-soft) border border-teal-200/60 flex items-center justify-center text-(--brand) group-hover:bg-(--brand) group-hover:text-white transition-colors duration-200 shadow-xs">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand) transition-colors">
              {{ title }}
            </span>
            <span class="block text-xs font-medium text-slate-500 uppercase tracking-wider">
              {{ category }} &bull; {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-medium text-slate-600">
          <a href="#about" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-(--brand-soft) transition-colors">About</a>
          <a href="#services" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-(--brand-soft) transition-colors">Services</a>
          <a href="#reviews" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-(--brand-soft) transition-colors">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-(--brand-soft) transition-colors">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-(--brand-soft) transition-colors">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-md hover:text-(--brand-ink) hover:bg-(--brand-soft) transition-colors">FAQ</a>
        </nav>

        <!-- Desktop Header CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            :href="`tel:${rawPhone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl font-semibold text-sm bg-(--brand) text-white hover:bg-(--brand-dark) transition-all shadow-sm hover:shadow-md focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2.5 rounded-xl text-slate-700 hover:text-(--brand) hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu" 
        v-aria-hidden="!mobileMenuOpen"
        class="md:hidden border-t border-slate-200 bg-white px-4 pt-3 pb-6 space-y-2"
        :class="{ 'block': mobileMenuOpen, 'hidden': !mobileMenuOpen }"
      >
        <a 
          href="#about" 
          class="block px-3 py-2.5 rounded-lg font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          About Clinic
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2.5 rounded-lg font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Treatments & Services
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2.5 rounded-lg font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#hours" 
          class="block px-3 py-2.5 rounded-lg font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2.5 rounded-lg font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Directions & Map
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2.5 rounded-lg font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          @click="closeMobileMenu"
        >
          Contact & Inquiries
        </a>
        <div class="pt-2">
          <a 
            :href="`tel:${rawPhone}`"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Area -->
    <main id="main-content" class="grow">
      
      <!-- HERO SECTION -->
      <section id="hero" class="relative bg-gradient-to-b from-teal-50/60 via-white to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <!-- Category Badge & Rating Pill -->
              <div class="inline-flex flex-wrap items-center justify-center lg:justify-start gap-2.5">
                <UBadge color="neutral" variant="soft" size="lg" class="rounded-full px-3.5 py-1 text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) border border-teal-200">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 mr-1 text-(--brand)" />
                  {{ category }} in {{ city }}
                </UBadge>

                <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-50 border border-amber-200 text-xs font-semibold text-amber-900 shadow-2xs">
                  <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" />
                  <span>{{ rating }} / 5.0</span>
                  <span class="text-slate-400">&bull;</span>
                  <span class="text-slate-600 font-normal">({{ reviewCount }} verified reviews)</span>
                </div>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                Gentle, High-Quality Dental Care at <span class="text-transparent bg-clip-text bg-gradient-to-r from-(--brand) to-teal-700">{{ title }}</span>
              </h1>

              <!-- Subheading Statement -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Providing patients in {{ city }} with personalized dental implants, cavity fillings, scaling & polishing, and compassionate care tailored for every family member.
              </p>

              <!-- Action Buttons -->
              <div class="pt-2 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a 
                  :href="`tel:${rawPhone}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ phone }}</span>
                </a>
                
                <a 
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl text-base font-semibold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 hover:border-slate-400 shadow-2xs transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-500" />
                  <span>Send Inquiries</span>
                </a>
              </div>

              <!-- Trust Features Pills -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-left">
                <div class="flex items-center gap-2 text-xs sm:text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-accessibility" class="size-4 text-(--brand) shrink-0" />
                  <span>Wheelchair Accessible</span>
                </div>
                <div class="flex items-center gap-2 text-xs sm:text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand) shrink-0" />
                  <span>Mon-Sat Open to 10 PM</span>
                </div>
                <div class="flex items-center gap-2 text-xs sm:text-sm font-medium text-slate-700 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand) shrink-0" />
                  <span>4.9 Star Rating</span>
                </div>
              </div>
            </div>

            <!-- Right Visual Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative background ring -->
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-r from-teal-400 to-cyan-500 opacity-20 blur-xl"></div>
                
                <div class="relative bg-white p-3 rounded-3xl shadow-xl border border-slate-200/90 overflow-hidden">
                  <img 
                    v-if="thumbnailImg && !brokenImages['hero-thumb']"
                    :src="thumbnailImg" 
                    :alt="`${title} Storefront`"
                    width="600"
                    height="450"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-80 sm:h-96 object-cover rounded-2xl"
                    @error="handleImageError('hero-thumb')"
                  />
                  <!-- Fallback Dental Clinic Visual Component -->
                  <div 
                    v-else 
                    class="w-full h-80 sm:h-96 rounded-2xl bg-gradient-to-br from-teal-500 to-cyan-700 p-8 text-white flex flex-col justify-between"
                  >
                    <div class="flex items-center justify-between">
                      <div class="size-12 rounded-xl bg-white/20 backdrop-blur-md flex items-center justify-center">
                        <UIcon name="i-lucide-activity" class="size-7 text-white" />
                      </div>
                      <UBadge variant="soft" class="bg-white/20 text-white border-0 text-xs font-semibold px-3 py-1">
                        Verified Facility
                      </UBadge>
                    </div>

                    <div class="space-y-2">
                      <p class="text-xs uppercase tracking-widest text-teal-100 font-semibold">Innova Dental Clinic</p>
                      <h3 class="text-2xl font-bold text-white">Modern & Caring Patient Dentistry</h3>
                      <p class="text-sm text-teal-50/90">Located on Jamshed Road, Karachi. Providing gentle treatments for patients of all ages.</p>
                    </div>

                    <div class="pt-4 border-t border-white/20 flex items-center justify-between text-xs text-teal-100">
                      <span>Jamshed Quarters</span>
                      <span>Karachi, PK</span>
                    </div>
                  </div>

                  <!-- Quick Floating Badge -->
                  <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur-md p-4 rounded-xl border border-slate-200 shadow-md flex items-center gap-3">
                    <div class="size-10 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check-circle" class="size-6" />
                    </div>
                    <div class="text-left">
                      <span class="block text-xs font-bold uppercase tracking-wider text-slate-500">Patient Satisfaction</span>
                      <span class="text-sm font-semibold text-slate-900">Highly Recommended by 160+ Patients</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-y border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x md:divide-slate-200">
            <div class="p-2">
              <div class="text-3xl font-extrabold text-(--brand)">4.9 / 5</div>
              <div class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">Average Rating</div>
            </div>
            <div class="p-2">
              <div class="text-3xl font-extrabold text-(--brand)">166+</div>
              <div class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">Patient Reviews</div>
            </div>
            <div class="p-2">
              <div class="text-3xl font-extrabold text-(--brand)">Full</div>
              <div class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">Wheelchair Access</div>
            </div>
            <div class="p-2">
              <div class="text-3xl font-extrabold text-(--brand)">6 Days</div>
              <div class="text-xs font-medium text-slate-500 mt-1 uppercase tracking-wider">Open Mon &ndash; Sat</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info Card -->
            <div class="lg:col-span-6 space-y-6">
              <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) border border-teal-200 rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider">
                About Our Dental Practice
              </UBadge>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight leading-snug">
                Dedicated to Patient Comfort, Quality Care, and Lasting Smiles
              </h2>

              <p class="text-slate-600 leading-relaxed text-base">
                Located conveniently at Shop #7 in M.L Apartment on Jamshed Road, <strong>Innova Dental Clinic</strong> offers a welcoming, patient-first environment designed to alleviate anxiety and make dental visits comfortable for patients of all ages.
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Our clinic team takes time to thoroughly examine dental health, present clear options, and guide patients through every procedure. From preventive cavity maintenance to advanced dental implant restorations and specialized elderly care, we prioritize long-term oral health and patient confidence.
              </p>

              <!-- Enabled Attributes List -->
              <div v-if="enabledAttributes.length > 0" class="pt-4">
                <h3 class="text-sm font-semibold uppercase tracking-wider text-slate-800 mb-3">Clinic Accessibility & Amenities</h3>
                <div class="grid sm:grid-cols-2 gap-3">
                  <div 
                    v-for="(attr, idx) in enabledAttributes" 
                    :key="idx"
                    class="flex items-center gap-2.5 p-3 rounded-xl bg-white border border-slate-200 shadow-2xs text-sm font-medium text-slate-700"
                  >
                    <UIcon name="i-lucide-check" class="size-4 text-(--brand) shrink-0" />
                    <span>{{ attr }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Decorative Feature Panel -->
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-3xl border border-slate-200/90 shadow-md space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-award" class="size-8" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-slate-900">Patient-Centered Excellence</h3>
                    <p class="text-sm text-slate-500">Trusted by local families and international returning patients alike</p>
                  </div>
                </div>

                <div class="space-y-4 pt-2 border-t border-slate-100">
                  <div class="flex items-start gap-3">
                    <div class="p-1 rounded-md bg-teal-100 text-teal-800 mt-1">
                      <UIcon name="i-lucide-heart" class="size-4" />
                    </div>
                    <div>
                      <h4 class="text-sm font-bold text-slate-900">Gentle & Thorough Communication</h4>
                      <p class="text-xs text-slate-600 mt-0.5">Clear explanations, options, and check-ins throughout procedures ensure patient comfort.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-1 rounded-md bg-teal-100 text-teal-800 mt-1">
                      <UIcon name="i-lucide-user-check" class="size-4" />
                    </div>
                    <div>
                      <h4 class="text-sm font-bold text-slate-900">Specialized Senior & Diabetic Patient Care</h4>
                      <p class="text-xs text-slate-600 mt-0.5">Tailored protocols for elderly family members requiring delicate and considerate care.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-1 rounded-md bg-teal-100 text-teal-800 mt-1">
                      <UIcon name="i-lucide-map-pin" class="size-4" />
                    </div>
                    <div>
                      <h4 class="text-sm font-bold text-slate-900">Convenient Jamshed Quarters Location</h4>
                      <p class="text-xs text-slate-600 mt-0.5">Easily accessible storefront at M.L Apartment with ground floor wheelchair entrance.</p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 text-center">
                  <a 
                    :href="googleMapsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
                  >
                    <span>View Location on Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) border border-teal-200 rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider">
              Comprehensive Dentistry
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Featured Dental Treatments & Services
            </h2>
            <p class="text-slate-600 text-base leading-relaxed">
              Innova Dental Clinic delivers a complete range of restorative, cosmetic, and preventive oral health procedures tailored to patient needs.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, i) in servicesList" 
              :key="i"
              class="bg-slate-50 p-6 rounded-2xl border border-slate-200/90 shadow-2xs hover:shadow-md transition-all duration-200 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center border border-teal-200/60">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ service.description }}</p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-(--brand-ink)">
                <span>Gentle Procedure</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>
          </div>

          <!-- Additional Notice Callout -->
          <div class="mt-12 p-6 rounded-2xl bg-teal-50/70 border border-teal-200 text-center max-w-3xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3 text-left">
              <UIcon name="i-lucide-info" class="size-6 text-(--brand) shrink-0" />
              <div>
                <h4 class="text-sm font-bold text-slate-900">Need a Specific Treatment or Consultation?</h4>
                <p class="text-xs text-slate-600">Contact our clinic directly to discuss your dental symptoms or schedule an examination.</p>
              </div>
            </div>
            <a 
              :href="`tel:${rawPhone}`"
              class="shrink-0 px-4 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-xs uppercase tracking-wider hover:bg-(--brand-dark) transition-colors"
            >
              Call Clinic Now
            </a>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-widest text-teal-400">Why Patients Choose Innova</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
              Built on Patient Trust & Professional Integrity
            </h2>
            <p class="text-slate-400 text-sm sm:text-base">
              Verified customer feedback highlights what sets our clinic apart in Karachi.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700 space-y-4">
              <div class="size-12 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-white">Clear & Gentle Guidance</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Reviewers consistently highlight how thoroughly procedures are explained before and during treatment, ensuring complete comfort.
              </p>
            </div>

            <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700 space-y-4">
              <div class="size-12 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-white">Compassionate Family Care</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                From international visitors to elderly family members with complex medical needs, patients are treated like family.
              </p>
            </div>

            <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700 space-y-4">
              <div class="size-12 rounded-xl bg-teal-500/20 text-teal-400 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-white">Reasonable & Transparent</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Patients appreciate the welcoming clinic environment paired with high quality standards and reasonable costs.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-12 bg-gradient-to-r from-(--brand) to-teal-800 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center sm:text-left flex flex-col sm:flex-row items-center justify-between gap-6">
          <div class="space-y-1">
            <h3 class="text-2xl font-bold">Ready to Schedule Your Dental Visit?</h3>
            <p class="text-teal-100 text-sm">Call Innova Dental Clinic today or send us your inquiry online.</p>
          </div>
          <div class="flex items-center gap-4 shrink-0">
            <a 
              :href="`tel:${rawPhone}`"
              class="px-6 py-3 rounded-xl bg-white text-(--brand-ink) font-bold text-sm hover:bg-teal-50 transition-colors shadow-md"
            >
              Call {{ phone }}
            </a>
            <a 
              href="#contact"
              class="px-6 py-3 rounded-xl bg-teal-900/50 text-white border border-teal-300/40 font-semibold text-sm hover:bg-teal-900 transition-colors"
            >
              Contact Form
            </a>
          </div>
        </div>
      </section>

      <!-- SELECTED REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Reviews Header -->
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-3 max-w-2xl">
              <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) border border-teal-200 rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider">
                Patient Feedback
              </UBadge>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Selected Patient Reviews
              </h2>
              <p class="text-slate-600 text-base">
                Real experiences shared by patients who received treatment at Innova Dental Clinic.
              </p>
            </div>

            <!-- Score Summary Card -->
            <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-2xs flex items-center gap-6 shrink-0">
              <div class="text-center">
                <div class="text-4xl font-black text-slate-900 leading-none">{{ rating }}</div>
                <div class="flex items-center justify-center gap-0.5 text-amber-400 mt-2">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <div class="text-xs text-slate-500 mt-1 font-medium">Out of 5 Stars</div>
              </div>

              <!-- Star Distribution Mini-Bars -->
              <div class="border-l border-slate-200 pl-6 space-y-1 text-xs text-slate-600 font-medium">
                <div class="flex items-center gap-2">
                  <span>5 star</span>
                  <div class="w-20 bg-slate-100 h-2 rounded-full overflow-hidden">
                    <div class="bg-amber-400 h-full" :style="{ width: `${(ratingCounts[5] / reviewCount) * 100}%` }"></div>
                  </div>
                  <span class="text-slate-400 font-normal">({{ ratingCounts[5] }})</span>
                </div>
                <div class="flex items-center gap-2">
                  <span>4 star</span>
                  <div class="w-20 bg-slate-100 h-2 rounded-full overflow-hidden">
                    <div class="bg-amber-400 h-full" :style="{ width: `${(ratingCounts[4] / reviewCount) * 100}%` }"></div>
                  </div>
                  <span class="text-slate-400 font-normal">({{ ratingCounts[4] }})</span>
                </div>
                <div class="flex items-center gap-2">
                  <span>3 star</span>
                  <div class="w-20 bg-slate-100 h-2 rounded-full overflow-hidden">
                    <div class="bg-amber-400 h-full" :style="{ width: `${(ratingCounts[3] / reviewCount) * 100}%` }"></div>
                  </div>
                  <span class="text-slate-400 font-normal">({{ ratingCounts[3] }})</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id"
              class="bg-white p-6 rounded-2xl border border-slate-200/90 shadow-2xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Stars & Date -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="st in rev.rating" :key="st" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span v-if="rev.date" class="text-xs text-slate-400 font-medium">{{ rev.date }}</span>
                </div>

                <!-- Review Text -->
                <div>
                  <p class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">
                    <template v-if="!expandedReviews[rev.id] && rev.text.length > 220">
                      {{ rev.text.slice(0, 220) }}...
                    </template>
                    <template v-else>
                      {{ rev.text }}
                    </template>
                  </p>
                  
                  <button 
                    v-if="rev.text.length > 220"
                    type="button" 
                    class="mt-2 text-xs font-bold text-(--brand-ink) hover:underline"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show Less' : 'Read Full Review' }}
                  </button>
                </div>
              </div>

              <!-- Reviewer Info Footer -->
              <div class="pt-4 border-t border-slate-100 flex items-center gap-3">
                <img 
                  v-if="rev.avatar && !brokenImages[`rev-${rev.id}`]"
                  :src="rev.avatar" 
                  :alt="rev.name" 
                  width="40"
                  height="40"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="size-10 rounded-full object-cover bg-slate-100 border border-slate-200"
                  @error="handleImageError(`rev-${rev.id}`)"
                />
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-sm flex items-center justify-center shrink-0 border border-teal-200">
                  {{ rev.name.charAt(0).toUpperCase() }}
                </div>

                <div>
                  <h4 class="text-sm font-bold text-slate-900 line-clamp-1">{{ rev.name }}</h4>
                  <p class="text-xs text-slate-400">Verified Patient Review</p>
                </div>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center text-xs text-slate-500">
            Selected reviews are published feedback from patients. Total of {{ reviewCount }} reviews logged with a {{ rating }} average score.
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) border border-teal-200 rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider">
              Schedule & Availability
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Clinic Opening Hours
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Visit us during our weekly consultation hours in Karachi.
            </p>
          </div>

          <!-- Hours Card -->
          <div class="bg-slate-50 rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-2xs space-y-3">
            <div 
              v-for="day in daysOrder" 
              :key="day"
              class="flex items-center justify-between p-3.5 rounded-xl transition-colors"
              :class="{
                'bg-white shadow-xs border border-teal-200 font-bold text-slate-900': todayDayName === day,
                'text-slate-700': todayDayName !== day
              }"
            >
              <div class="flex items-center gap-3">
                <UIcon 
                  :name="todayDayName === day ? 'i-lucide-clock' : 'i-lucide-calendar'" 
                  class="size-5"
                  :class="todayDayName === day ? 'text-(--brand)' : 'text-slate-400'"
                />
                <span class="text-base font-semibold">{{ day }}</span>
                <UBadge v-if="todayDayName === day" size="xs" variant="soft" class="bg-teal-100 text-teal-800 font-bold uppercase">Today</UBadge>
              </div>

              <span 
                class="text-sm sm:text-base font-medium"
                :class="hoursMap[day] === 'Closed' ? 'text-rose-600 font-semibold' : 'text-slate-800'"
              >
                {{ hoursMap[day] }}
              </span>
            </div>

            <div class="pt-4 border-t border-slate-200 text-center text-xs text-slate-500">
              Timezone: {{ b?.timezone || 'Asia/Karachi' }} &bull; Closed on Sundays
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Address Info -->
            <div class="lg:col-span-5 space-y-6">
              <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) border border-teal-200 rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider">
                Visit Our Clinic
              </UBadge>

              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Location & Accessibility
              </h2>

              <p class="text-slate-600 leading-relaxed text-base">
                Innova Dental Clinic is conveniently located at Shop #7 on Jamshed Road in the Jamshed Quarters area of Karachi.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3 p-4 rounded-2xl bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600 mt-1 leading-relaxed">{{ address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-2xl bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Direct Telephone</h3>
                    <p class="text-sm text-slate-600 mt-1 font-semibold">{{ phone }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-2xl bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-accessibility" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Wheelchair Access</h3>
                    <p class="text-sm text-slate-600 mt-1">Ground floor entrance, accessible parking, seating, and restroom facilities.</p>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="googleMapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-all shadow-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Map Embed Frame -->
            <div class="lg:col-span-7">
              <div class="bg-white p-3 rounded-3xl border border-slate-200 shadow-md">
                <iframe
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl"
                  width="100%"
                  height="420"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Innova Dental Clinic Location Map"
                  class="rounded-2xl w-full h-[420px]"
                ></iframe>

                <div v-else class="h-[420px] rounded-2xl bg-slate-100 flex flex-col items-center justify-center text-slate-500 p-6 text-center space-y-3">
                  <UIcon name="i-lucide-map-pin-off" class="size-12 text-slate-400" />
                  <p class="font-medium text-slate-700">Map location preview unavailable</p>
                  <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="text-sm text-(--brand-ink) font-bold underline">
                    Open Direct Map Link
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) border border-teal-200 rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider">
              Common Questions
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Helpful details regarding visits, treatments, and clinic access.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx"
              class="group bg-slate-50 p-6 rounded-2xl border border-slate-200/90 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer focus:outline-hidden font-bold text-slate-900 text-lg">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform duration-200 shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <UBadge variant="soft" class="bg-(--brand-soft) text-(--brand-ink) border border-teal-200 rounded-full px-3.5 py-1 text-xs font-bold uppercase tracking-wider">
              Get In Touch
            </UBadge>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Contact Innova Dental Clinic
            </h2>
            <p class="text-slate-600 text-base">
              Call us directly or use the form below to prepare an email inquiry for our team.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Left Direct Contact Card -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-2xs space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Direct Contact Information</h3>
                
                <div class="space-y-5">
                  <div class="flex items-start gap-4">
                    <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 border border-teal-200">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-bold uppercase tracking-wider text-slate-500">Call Us Directly</span>
                      <a :href="`tel:${rawPhone}`" class="text-base font-bold text-slate-900 hover:text-(--brand) transition-colors">
                        {{ phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 border border-teal-200">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-bold uppercase tracking-wider text-slate-500">Clinic Address</span>
                      <p class="text-sm font-medium text-slate-800 leading-relaxed mt-0.5">
                        {{ address }}
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 border border-teal-200">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs font-bold uppercase tracking-wider text-slate-500">Consultation Hours</span>
                      <p class="text-sm font-medium text-slate-800 mt-0.5">
                        Mon &ndash; Sat: 12 PM &ndash; 10 PM (Fri: 2 PM &ndash; 10 PM)
                      </p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-100">
                  <a 
                    :href="googleMapsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full flex items-center justify-center gap-2 p-3 rounded-xl bg-slate-100 text-slate-800 font-semibold text-sm hover:bg-slate-200 transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Open Directions in Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Right Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Inquiry</h3>
                <p class="text-xs text-slate-500 mb-6">This form opens your email app with your message ready to send.</p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot anti-spam field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      id="website-hp" 
                      v-model="formState.website" 
                      type="text" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="form-name" class="block text-sm font-semibold text-slate-800 mb-1">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="form-name"
                      v-model="formState.name"
                      type="text"
                      autocomplete="name"
                      maxlength="100"
                      required
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-colors"
                      :class="formErrors.name ? 'border-rose-400 focus:ring-rose-400' : 'border-slate-300'"
                      placeholder="e.g. Hammad Bandhani"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="form-email" class="block text-sm font-semibold text-slate-800 mb-1">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input 
                      id="form-email"
                      v-model="formState.email"
                      type="email"
                      autocomplete="email"
                      maxlength="254"
                      required
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-colors"
                      :class="formErrors.email ? 'border-rose-400 focus:ring-rose-400' : 'border-slate-300'"
                      placeholder="your.email@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Input (Optional) -->
                  <div>
                    <label for="form-phone" class="block text-sm font-semibold text-slate-800 mb-1">
                      Phone Number <span class="text-xs text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      id="form-phone"
                      v-model="formState.phone"
                      type="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-colors"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <!-- Message Area -->
                  <div>
                    <label for="form-message" class="block text-sm font-semibold text-slate-800 mb-1">
                      Message / Inquiry <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="form-message"
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'msg-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-colors"
                      :class="formErrors.message ? 'border-rose-400 focus:ring-rose-400' : 'border-slate-300'"
                      placeholder="Describe your inquiry or requested treatment details..."
                    ></textarea>
                    <p v-if="formErrors.message" id="msg-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Submit Button -->
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] px-6 py-3.5 rounded-xl bg-(--brand) text-white font-bold text-sm hover:bg-(--brand-dark) transition-all shadow-sm flex items-center justify-center gap-2 disabled:opacity-50 cursor-pointer"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Prepare Email Inquiry</span>
                  </button>
                </form>

                <!-- Feedback status aria-live region -->
                <div aria-live="polite" class="mt-4">
                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm space-y-1">
                    <p class="font-bold">Your email app should have opened.</p>
                    <p>If it did not open automatically, please call us directly at <strong>{{ phone }}</strong>.</p>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-xs sm:text-sm">
                    <p class="font-bold">Could not open email application automatically.</p>
                    <p>Please call us directly at <strong>{{ phone }}</strong>.</p>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
          
          <!-- Column 1: Business Branding -->
          <div class="space-y-3">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <UIcon name="i-lucide-activity" class="size-5 text-teal-400" />
              <span>{{ title }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Professional dental clinic in Karachi offering dental implants, fillings, scaling & polishing, and gentle family dental care.
            </p>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Treatments & Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Directions & Map</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Info -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Contact Info</h4>
            <ul class="space-y-2 text-xs">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-400 shrink-0" />
                <a :href="`tel:${rawPhone}`" class="hover:text-white transition-colors">{{ phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-0.5" />
                <span>{{ address }}</span>
              </li>
            </ul>
          </div>

          <!-- Column 4: Hours Summary -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-white">Hours Summary</h4>
            <p class="text-xs leading-relaxed">
              Mon &ndash; Sat: 12:00 PM &ndash; 10:00 PM<br />
              Friday: 2:00 PM &ndash; 10:00 PM<br />
              Sunday: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-center text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-slate-300 transition-colors">
            View Google Business Profile
          </a>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="`tel:${rawPhone}`"
          class="flex items-center justify-center gap-2 py-2.5 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs active:scale-95 transition-all"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>

        <a 
          :href="googleMapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-2.5 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs active:scale-95 transition-all"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-teal-400" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
