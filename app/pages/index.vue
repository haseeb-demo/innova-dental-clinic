<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  "longitude": 67.0522977,
  "input_id": "625b682d-be46-405d-aca7-ba43bc796cc9",
  "link": "https://www.google.com/maps/place/Innova+Dental+Clinic/data=!4m7!3m6!1s0x3eb33f2053720dfb:0x38ed6f7f12f40ea!8m2!3d24.8842311!4d67.0522977!16s%2Fg%2F11s0p3psjh!19sChIJ-w1yUyA_sz4R6kAv8ffWjgM?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "256378589198369002",
  "title": "Innova Dental Clinic",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "Shop#7, Innova Dental Clinic, M.L Apartment, 3 Jamshed Rd, Jamshed Quarters Fatima Jinnah Colony, Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "2–10 PM"
    ],
    "Monday": [
      "12–10 PM"
    ],
    "Saturday": [
      "12–10 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "12–10 PM"
    ],
    "Tuesday": [
      "12–10 PM"
    ],
    "Wednesday": [
      "12–10 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 334 0314960",
  "plus_code": "V3M2+MW Shikarpur Colony, Jamshed Quarters Karachi, Pakistan",
  "review_count": 166,
  "review_rating": 4.9,
  "reviews_per_rating": {
    "1": 2,
    "2": 0,
    "3": 1,
    "4": 6,
    "5": 157
  },
  "latitude": 24.884231099999997,
  "longtitude": 67.0522977,
  "status": "",
  "description": "Professional dental care clinic providing high-quality dental implants, cavity fillings, scaling, polishing, and comprehensive patient-focused treatments by expert practitioners.",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLdi2kkXVqZMRQI1_ee4NIh8KurSgh478UPeBl7hqCr8zkYN_34EMp84aEHssUJCresWJc-lrQ1OJay7jbrdx43FtixTJH6eMbIRyK-36MPXQfVL4bVNC7qwSDTnIJ0VflEXofkc3g=w408-h336-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33f2053720dfb:0x38ed6f7f12f40ea",
  "street_view_url": "",
  "place_id": "ChIJ-w1yUyA_sz4R6kAv8ffWjgM",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "106518602346347772495",
    "name": "Innova Dental Clinic (Owner)",
    "link": "https://www.google.com/maps/contrib/106518602346347772495"
  },
  "complete_address": {
    "borough": "Jamshed Quarters Fatima Jinnah Colony",
    "street": "Shop#7, M.L Apartment, 3 Jamshed Rd",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {
          "name": "Wheelchair accessible entrance",
          "enabled": true
        },
        {
          "name": "Wheelchair accessible parking lot",
          "enabled": true
        },
        {
          "name": "Wheelchair accessible restroom",
          "enabled": true
        },
        {
          "name": "Wheelchair accessible seating",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "hammad bandhani",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXJ7GGFkY5F0Oa8lta0vBxT20T7CaKDRzzj6eio24ckC-FOjP0-=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had a really good experience at Innova Dental Clinic for my dental implant & cavity fillings. Dr. Jhanzaib and the team did a great job and were very helpful throughout the whole process. They regularly followed up , answered all my questions, and properly guided me through each step of the procedure.\n\nI’m happy with the experience and would definitely recommend Innova Dental Clinic to anyone looking for great dental services.",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25GSk1ta3lNbmhpYjJodE5HSjFSMVpOWjI5VWIzYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116841843796276115977/reviews?hl=en-US",
      "posted_at_unix_micros": 1788736884737671,
      "updated_at_unix_micros": 1788737039226173,
      "language": "en",
      "translated_lang": "",
      "text_original": "I had a really good experience at Innova Dental Clinic for my dental implant & cavity fillings. Dr. Jhanzaib and the team did a great job and were very helpful throughout the whole process. They regularly followed up , answered all my questions, and properly guided me through each step of the procedure.\n\nI’m happy with the experience and would definitely recommend Innova Dental Clinic to anyone looking for great dental services.",
      "text_translated": "",
      "published_at": "2026-09-06T23:21:24.737671Z"
    },
    {
      "Name": "Junaid",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLRen4kY2jJxMGro1_W9eTBzDbgkC2oOIHWxVyFF6lRyB8OrQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had my dental treatment done by Dr. Jhanzaib at Innova Dental, and I had an excellent experience. Dr. Jhanzaib was professional, knowledgeable, and made sure I was comfortable throughout the treatment. The whole process was smooth, and I’m very happy with the results.\n\nI highly recommend Dr. Jhanzaib and the team at Innova Dental for anyone looking for quality dental care and a great patient experience!",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xVelJsbFNYMFpTUWpkMVVDMUtPRlZxTkVsdFZrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/105496687479336825489/reviews?hl=en-US",
      "posted_at_unix_micros": 1788478594489749,
      "updated_at_unix_micros": 1788478594489749,
      "language": "en",
      "translated_lang": "",
      "text_original": "I had my dental treatment done by Dr. Jhanzaib at Innova Dental, and I had an excellent experience. Dr. Jhanzaib was professional, knowledgeable, and made sure I was comfortable throughout the treatment. The whole process was smooth, and I’m very happy with the results.\n\nI highly recommend Dr. Jhanzaib and the team at Innova Dental for anyone looking for quality dental care and a great patient experience!",
      "text_translated": "",
      "published_at": "2026-09-03T23:36:34.489749Z"
    },
    {
      "Name": "Faizan Mustafa",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLLi7HhrPdgOT5-n8hJl1EoyJ2rROLw8d0Xj-pYCPARZKUfD5pN=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Dr. Jahanzaib is a very professional and excellent dentist. He is handling my mother's case wonderfully, taking great care given that she is diabetic and elderly. I always highly recommend him to all my friends and family.",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25KUExXdFRNMmx2V0hCa1NVRjBNbEZhZVZwbGFsRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/106424219602782455474/reviews?hl=en-US",
      "posted_at_unix_micros": 1788311364815806,
      "updated_at_unix_micros": 1788311364815806,
      "language": "en",
      "translated_lang": "",
      "text_original": "Dr. Jahanzaib is a very professional and excellent dentist. He is handling my mother's case wonderfully, taking great care given that she is diabetic and elderly. I always highly recommend him to all my friends and family.",
      "text_translated": "",
      "published_at": "2026-09-02T01:09:24.815806Z"
    },
    {
      "Name": "Shiza Rines",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUlnqVT6KCkTExhTvFI0UEdQ0A8Pyfc_uq9L8w5EnrX2z7v2Q=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "If I could give this clinic more than five stars, I would. This review is kind overdue due to some back to back personal events but I’m happy to finally share that I flew from the US to Pakistan for dental work, and honestly, I would do it again without hesitation. Dr. Jahanzaib and Dr. Khazina treated me with such kindness, patience, and professionalism that I instantly felt at ease. They didn’t just fix my dental concerns — they restored my confidence in what great healthcare should feel like. What makes this clinic even more special is the impact it’s had on my family. My mom, who lives in Pakistan, sees Dr. Khazina regularly now, and she never stops talking about how gentle, thorough, and caring she is. This is my forever go‑to clinic, and I’m grateful to have found a team that treats patients like family.",
      "Images": null,
      "When": "5 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2poU01FTjNNR04xT1RCTmNtOXFTSGwyWVY5VFpWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116398789094505691025/reviews?hl=en-US",
      "posted_at_unix_micros": 1781197084631628,
      "updated_at_unix_micros": 1781197084631628,
      "language": "en",
      "translated_lang": "",
      "text_original": "If I could give this clinic more than five stars, I would. This review is kind overdue due to some back to back personal events but I’m happy to finally share that I flew from the US to Pakistan for dental work, and honestly, I would do it again without hesitation. Dr. Jahanzaib and Dr. Khazina treated me with such kindness, patience, and professionalism that I instantly felt at ease. They didn’t just fix my dental concerns — they restored my confidence in what great healthcare should feel like. What makes this clinic even more special is the impact it’s had on my family. My mom, who lives in Pakistan, sees Dr. Khazina regularly now, and she never stops talking about how gentle, thorough, and caring she is. This is my forever go‑to clinic, and I’m grateful to have found a team that treats patients like family.",
      "text_translated": "",
      "published_at": "2026-06-11T16:58:04.631628Z"
    },
    {
      "Name": "Ayesha Rizwan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXEbdqc05K-_oEGZpS7wxRb1hFsFc-tDPHwHj8mOz0VcV0jtR_r=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "5/5\nI went to dr Yumna for scaling and polishing. It was an excellent experience for my first time. She was extremely professional. Thoroughly examined teeth/dental hygiene, gave me options and asked for input on how I would like to proceed. Thoroughly explained procedure with repeated check-ins throughout procedure to ensure comfort. Also provided guidance on what to expect post-procedure. Im satisfied with the level of care and my teeth look great.\nAdditionally the setup is very comfortable and welcoming especially for first time visitors. Not to mention such a reasonable cost !",
      "Images": null,
      "When": "6 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21KWllWWTFlRFZ1TFRGWFMzTnNXV2xNYVhwWmVIYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/112568068602035434366/reviews?hl=en-US",
      "posted_at_unix_micros": 1779524653711296,
      "updated_at_unix_micros": 1779524653711296,
      "language": "en",
      "translated_lang": "",
      "text_original": "5/5\nI went to dr Yumna for scaling and polishing. It was an excellent experience for my first time. She was extremely professional. Thoroughly examined teeth/dental hygiene, gave me options and asked for input on how I would like to proceed. Thoroughly explained procedure with repeated check-ins throughout procedure to ensure comfort. Also provided guidance on what to expect post-procedure. Im satisfied with the level of care and my teeth look great.\nAdditionally the setup is very comfortable and welcoming especially for first time visitors. Not to mention such a reasonable cost !",
      "text_translated": "",
      "published_at": "2026-05-23T08:24:13.711296Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => {
  const raw = live.value || fallbackData
  return raw && typeof raw === 'object' ? raw : fallbackData
})

const businessTitle = computed(() => b.value?.title || 'Innova Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')
const businessAddress = computed(() => b.value?.address || '')
const businessPhone = computed(() => b.value?.phone || '')
const businessRating = computed(() => b.value?.review_rating || 4.9)
const businessReviewCount = computed(() => b.value?.review_count || 166)
const businessDescription = computed(() => {
  if (b.value?.description && typeof b.value.description === 'string' && b.value.description.trim()) {
    return b.value.description.trim()
  }
  return 'Welcome to Innova Dental Clinic in Karachi. We provide expert dental care, including dental implants, cavity fillings, scaling, polishing, and professional patient-centric treatments in a comfortable, welcoming environment.'
})

const metaTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`)
const metaDescription = computed(() => businessDescription.value.slice(0, 155))

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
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
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: businessCity.value,
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.884231,
      longitude: b.value?.longitude || 67.0522977
    },
    priceRange: '$$',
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
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value
    }
  })
])

const mobileMenuOpen = ref(false)

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const currentDayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return {}
  return oh
})

const accessibilityOptions = computed(() => {
  const aboutArr = Array.isArray(b.value?.about) ? b.value.about : []
  const accGroup = aboutArr.find((g: any) => g?.id === 'accessibility' || g?.name?.toLowerCase() === 'accessibility')
  if (!accGroup || !Array.isArray(accGroup.options)) {
    return [
      { name: 'Wheelchair accessible entrance', enabled: true },
      { name: 'Wheelchair accessible parking lot', enabled: true },
      { name: 'Wheelchair accessible restroom', enabled: true },
      { name: 'Wheelchair accessible seating', enabled: true }
    ]
  }
  return accGroup.options.filter((o: any) => o?.enabled)
})

const reviewsList = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter((r: any) => r && typeof r === 'object' && (r.Description || r.text_original)).slice(0, 6)
})

const faqList = [
  {
    q: 'What dental treatments are available at Innova Dental Clinic?',
    a: 'We offer comprehensive dental services including dental implants, cavity fillings, professional scaling and polishing, and customized patient care.'
  },
  {
    q: 'What are your clinic operating hours?',
    a: 'We are open Monday through Thursday and Saturday from 12:00 PM to 10:00 PM, and on Friday from 2:00 PM to 10:00 PM. We are closed on Sundays.'
  },
  {
    q: 'How can I schedule an appointment?',
    a: 'You can easily book an appointment by calling us directly at ' + (businessPhone.value || '+92 334 0314960') + ' or by filling out our online contact form.'
  },
  {
    q: 'Is the clinic wheelchair accessible?',
    a: 'Yes, our clinic features a wheelchair accessible entrance, parking lot, restroom, and seating to ensure comfort for all patients.'
  },
  {
    q: 'Where is the clinic located?',
    a: 'We are located at ' + (businessAddress.value || 'Shop#7, M.L Apartment, 3 Jamshed Rd, Karachi') + '.'
  }
]

useSchemaOrg([
  {
    '@type': 'FAQPage',
    mainEntity: faqList.map(item => ({
      '@type': 'Question',
      name: item.q,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.a
      }
    }))
  }
])

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function submitContactForm() {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const phone = form.value.phone.trim()
  const message = form.value.message.trim()

  if (!name) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@') || !email.includes('.')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter your message or enquiry.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const recipient = 'info@innovadental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Unable to open email client automatically. Please contact us directly by phone or email.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdf4; --brand-ink: #134e4a;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center font-bold text-lg shadow-sm group-hover:bg-teal-800 transition-colors">
            ID
          </div>
          <div>
            <span class="font-semibold text-lg tracking-tight block text-neutral-900 leading-tight">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-neutral-500 font-medium">
              {{ businessCategory }} in {{ businessCity }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-teal-800 bg-teal-50 px-4 py-2.5 rounded-xl hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl bg-teal-700 text-white font-medium text-sm shadow-xs hover:bg-teal-800 transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-700">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-700">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-700">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-700">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-700">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-teal-700">FAQ</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 font-semibold text-teal-800 bg-teal-50 px-4 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center px-5 py-3 rounded-xl bg-teal-700 text-white font-medium text-center">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 bg-teal-100 text-teal-900 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-award" class="size-4 text-teal-700" />
                <span>{{ businessCategory }} in {{ businessCity }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                Exceptional Dental Care with <span class="text-teal-700">Compassion & Precision</span>
              </h1>
              
              <p class="text-lg text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                {{ businessDescription }}
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl bg-teal-700 text-white font-medium shadow-sm hover:bg-teal-800 transition-colors">
                  Book an Appointment
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl bg-white text-neutral-700 border border-neutral-200 font-medium hover:bg-neutral-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-teal-700" />
                  Call {{ businessPhone }}
                </a>
              </div>

              <div class="pt-6 border-t border-neutral-200/60 flex flex-wrap items-center justify-center lg:justify-start gap-8">
                <div class="flex items-center gap-3">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                  </div>
                  <div>
                    <div class="font-bold text-neutral-900">{{ businessRating }} / 5.0</div>
                    <div class="text-xs text-neutral-500">Based on {{ businessReviewCount }} verified reviews</div>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-5" />
                  </div>
                  <div>
                    <div class="font-bold text-neutral-900">Expert Care</div>
                    <div class="text-xs text-neutral-500">Professional dentists</div>
                  </div>
                </div>
              </div>

            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-1 rounded-2xl bg-gradient-to-tr from-teal-600 to-emerald-400 opacity-20 blur-xl"></div>
                <div class="relative rounded-2xl overflow-hidden bg-neutral-100 border border-neutral-200 shadow-xl aspect-4/3 sm:aspect-square">
                  <img 
                    src="https://lh3.googleusercontent.com/grass-cs/AABkmLdi2kkXVqZMRQI1_ee4NIh8KurSgh478UPeBl7hqCr8zkYN_34EMp84aEHssUJCresWJc-lrQ1OJay7jbrdx43FtixTJH6eMbIRyK-36MPXQfVL4bVNC7qwSDTnIJ0VflEXofkc3g=w408-h336-k-no" 
                    alt="Innova Dental Clinic interior and reception" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-neutral-950/60 via-transparent to-transparent flex flex-col justify-end p-6 text-white">
                    <span class="text-xs uppercase tracking-wider text-teal-300 font-semibold">State-of-the-Art Setup</span>
                    <span class="text-lg font-bold">Welcoming & Comfortable Environment</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center mx-auto mb-4">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">{{ businessRating }} Stars</div>
              <div class="text-sm text-neutral-500 mt-1">{{ businessReviewCount }} Patient Reviews</div>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center mx-auto mb-4">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">{{ businessCity }}</div>
              <div class="text-sm text-neutral-500 mt-1">Jamshed Quarters</div>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center mx-auto mb-4">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">Open 6 Days</div>
              <div class="text-sm text-neutral-500 mt-1" v-if="currentDayName">Today: {{ currentDayName }}</div>
              <div class="text-sm text-neutral-500 mt-1" v-else>Convenient hours</div>
            </div>

            <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-100">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center mx-auto mb-4">
                <UIcon name="i-lucide-check-circle" class="size-6" />
              </div>
              <div class="text-2xl font-bold text-neutral-900">Accessible</div>
              <div class="text-sm text-neutral-500 mt-1">Wheelchair Accessible</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-teal-50 text-teal-800 px-3.5 py-1 rounded-full text-xs font-semibold uppercase tracking-wider">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to Gentle, Comprehensive Dental Healthcare
              </h2>
              <p class="text-neutral-600 text-lg leading-relaxed">
                At {{ businessTitle }}, we believe that visiting the dentist should be a comfortable, reassuring experience. Located in the heart of {{ businessCity }}, our practice is led by dedicated practitioners like Dr. Jhanzaib and Dr. Khazina who prioritize patient comfort, open communication, and rigorous clinical excellence.
              </p>
              <p class="text-neutral-600 text-base leading-relaxed">
                Whether you require restorative treatments such as dental implants and cavity fillings, or routine preventive care like scaling and polishing, our team tailors every procedure to your unique needs with regular follow-ups and attentive guidance.
              </p>

              <div class="pt-4 grid sm:grid-cols-2 gap-4">
                <div v-for="item in accessibilityOptions" :key="item.name" class="flex items-center gap-3 p-3 rounded-xl bg-neutral-50 border border-neutral-100">
                  <UIcon name="i-lucide-check" class="size-5 text-teal-700 shrink-0" />
                  <span class="text-sm font-medium text-neutral-800">{{ item.name }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-100 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Why Patients Trust Us</h3>
                
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-user-check" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-semibold text-neutral-900">Patient-Centered Care</h4>
                      <p class="text-sm text-neutral-600 mt-1">Reviewers frequently mention detailed step-by-step guidance, regular follow-ups, and a welcoming, anxiety-free atmosphere.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-shield" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-semibold text-neutral-900">Experienced Practitioners</h4>
                      <p class="text-sm text-neutral-600 mt-1">Specialized care delivered with profound attention to detail, suitable for patients of all ages including elderly and diabetic care cases.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-1">
                      <UIcon name="i-lucide-sparkles" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-semibold text-neutral-900">Modern & Clean Setup</h4>
                      <p class="text-sm text-neutral-600 mt-1">Immaculate hygiene standards and comfortable seating designed specifically for first-time visitors and families.</p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-neutral-200">
                  <a href="#contact" class="inline-flex items-center justify-center w-full py-3.5 px-6 rounded-xl bg-teal-700 text-white font-medium hover:bg-teal-800 transition-colors">
                    Schedule Your Visit Today
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-teal-700 font-semibold bg-teal-100 px-3 py-1 rounded-full">Our Treatments</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Comprehensive Dental Services
            </h2>
            <p class="text-neutral-600 text-lg">
              Professional dental procedures performed with state-of-the-art equipment and meticulous patient comfort in mind.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-14 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Implants</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Permanent, natural-looking tooth replacement solutions designed to restore your full smile, chewing function, and long-term oral health.
              </p>
              <ul class="pt-2 space-y-2 text-xs font-medium text-neutral-700">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Thorough initial evaluation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Step-by-step procedural guidance</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Dedicated post-treatment support</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-14 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Cavity Fillings & Restorations</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Advanced tooth-colored restorations that repair decayed or damaged teeth, preserving your natural tooth structure and aesthetic appearance.
              </p>
              <ul class="pt-2 space-y-2 text-xs font-medium text-neutral-700">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Pain-free modern techniques</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Durable composite materials</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Complete cavity elimination</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-14 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Scaling & Polishing</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional dental hygiene cleaning to remove plaque, tartar, and surface stains, protecting your gums and keeping your smile bright.
              </p>
              <ul class="pt-2 space-y-2 text-xs font-medium text-neutral-700">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Gum health examination</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Gentle plaque & tartar removal</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-teal-700" /> Home hygiene guidance</li>
              </ul>
            </div>

          </div>

          <div class="mt-12 text-center">
            <a href="#contact" class="inline-flex items-center justify-center px-8 py-3.5 rounded-xl bg-teal-700 text-white font-medium hover:bg-teal-800 transition-colors shadow-sm">
              Book a Consultation
            </a>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready for a Healthier, Brighter Smile?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-lg text-pretty">
            Join hundreds of satisfied patients who trust {{ businessTitle }} for their dental healthcare needs in {{ businessCity }}.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a href="#contact" class="px-8 py-3.5 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 transition-colors shadow-sm">
              Schedule Appointment
            </a>
            <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="px-8 py-3.5 rounded-xl bg-teal-800 text-white font-semibold border border-teal-700 hover:bg-teal-700 transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-2xl">
              <span class="text-xs uppercase tracking-wider text-teal-700 font-semibold bg-teal-50 px-3 py-1 rounded-full">Patient Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected Reviews from Our Patients
              </h2>
              <p class="text-neutral-600 text-lg">
                Read authentic experiences shared by patients who visited us for implants, fillings, and routine dental hygiene.
              </p>
            </div>
            
            <div class="flex items-center gap-4 bg-neutral-50 p-4 rounded-2xl border border-neutral-100 shrink-0">
              <div class="text-3xl font-bold text-neutral-900">{{ businessRating }}</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <div class="text-xs text-neutral-500 mt-0.5">Based on {{ businessReviewCount }} Google reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviewsList" :key="idx" class="bg-neutral-50 p-8 rounded-3xl border border-neutral-100 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.When }}</span>
                </div>
                
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <img 
                  v-if="rev.ProfilePicture" 
                  :src="rev.ProfilePicture" 
                  :alt="rev.Name" 
                  class="size-10 rounded-full object-cover bg-neutral-200"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="size-10 rounded-full bg-teal-700 text-white flex items-center justify-center font-bold text-sm">
                  {{ (rev.Name || 'P').charAt(0).toUpperCase() }}
                </div>
                <div>
                  <div class="font-bold text-sm text-neutral-900">{{ rev.Name }}</div>
                  <div class="text-xs text-neutral-500">Verified Patient</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs uppercase tracking-wider text-teal-700 font-semibold bg-teal-100 px-3 py-1 rounded-full">Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Clinic Opening Hours
              </h2>
              <p class="text-neutral-600 text-lg leading-relaxed">
                We are open six days a week to accommodate your dental needs. Plan your visit or contact us ahead to confirm availability.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-xl bg-teal-700 text-white font-medium hover:bg-teal-800 transition-colors">
                  Book an Appointment
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl border border-neutral-200/80 shadow-xs overflow-hidden">
                <div class="p-6 sm:p-8 border-b border-neutral-100 flex items-center justify-between">
                  <span class="font-bold text-neutral-900">Day of the Week</span>
                  <span class="font-bold text-neutral-900">Operating Hours</span>
                </div>
                
                <div class="divide-y divide-neutral-100">
                  <div 
                    v-for="(times, day) in openHoursMap" 
                    :key="day" 
                    class="p-5 sm:px-8 flex items-center justify-between text-sm transition-colors"
                    :class="{'bg-teal-50/60 font-semibold text-teal-900': currentDayName === day, 'text-neutral-700': currentDayName !== day}"
                  >
                    <div class="flex items-center gap-3">
                      <span class="w-2.5 h-2.5 rounded-full" :class="currentDayName === day ? 'bg-teal-600' : 'bg-neutral-300'"></span>
                      <span>{{ day }}</span>
                      <span v-if="currentDayName === day" class="text-xs bg-teal-200 text-teal-900 px-2 py-0.5 rounded-md">Today</span>
                    </div>
                    <div>
                      <span v-if="Array.isArray(times) && times.length > 0">
                        {{ times.join(', ') }}
                      </span>
                      <span v-else class="text-neutral-400">Closed</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-teal-700 font-semibold bg-teal-50 px-3 py-1 rounded-full">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Clinic Location & Directions
            </h2>
            <p class="text-neutral-600 text-lg">
              Conveniently located in Jamshed Quarters, Karachi, with easy access and patient parking.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-stretch">
            
            <div class="lg:col-span-5 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-100 flex flex-col justify-between space-y-8">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Contact Information</h3>
                
                <div class="space-y-4 text-sm text-neutral-700">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <strong class="block text-neutral-900 mb-1">Address</strong>
                      <span>{{ businessAddress }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4" v-if="businessPhone">
                    <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <strong class="block text-neutral-900 mb-1">Phone</strong>
                      <a :href="`tel:${businessPhone}`" class="text-teal-700 hover:underline font-semibold">{{ businessPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-navigation" class="size-5" />
                    </div>
                    <div>
                      <strong class="block text-neutral-900 mb-1">Plus Code</strong>
                      <span class="text-neutral-600">V3M2+MW Shikarpur Colony, Karachi</span>
                    </div>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center w-full py-3.5 px-6 rounded-xl bg-teal-700 text-white font-medium hover:bg-teal-800 transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-map" class="size-4 mr-2" />
                  Open in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-neutral-200/80 shadow-xs min-h-[400px] bg-neutral-100">
              <iframe 
                title="Innova Dental Clinic Location Map"
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3619.2275152843516!2d67.0522977!3d24.8842311!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb33f2053720dfb%3A0x38ed6f7f12f40ea!2sInnova%20Dental%20Clinic!5e0!3m2!1sen!2s!4v1710000000000!5m2!1sen!2s" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                class="w-full h-full min-h-[400px]"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-teal-700 font-semibold bg-teal-100 px-3 py-1 rounded-full">Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-lg">
              Everything you need to know about visiting Innova Dental Clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(item, idx) in faqList" :key="idx" class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                <span>{{ item.q }}</span>
                <span class="size-8 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-500 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs uppercase tracking-wider text-teal-700 font-semibold bg-teal-50 px-3 py-1 rounded-full">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Book Your Appointment or Send an Enquiry
              </h2>
              <p class="text-neutral-600 text-lg leading-relaxed">
                Fill out our form to send a message directly via your email application, or reach out to us by phone. We look forward to taking care of your smile.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 p-4 rounded-2xl bg-neutral-50 border border-neutral-100" v-if="businessPhone">
                  <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 block">Call us directly</span>
                    <a :href="`tel:${businessPhone}`" class="font-bold text-neutral-900 text-lg hover:text-teal-700">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
                  <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 block">Visit our location</span>
                    <span class="font-medium text-neutral-900 text-sm">{{ businessAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-100">
              <form @submit.prevent="submitContactForm" class="space-y-6" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-neutral-900">
                      Your Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      placeholder="John Doe"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-neutral-900">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="contact-email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      placeholder="john@example.com"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-neutral-900">
                    Phone Number (Optional)
                  </label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    placeholder="+92 334 0000000"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-neutral-900">
                    Message or Treatment Enquiry <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="contact-message" 
                    v-model="form.message" 
                    required 
                    rows="4"
                    maxlength="2000"
                    placeholder="Please let us know how we can help you..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-neutral-300 text-neutral-900 placeholder:text-neutral-400 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm resize-y"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium">
                  Your email application should have opened with your message ready to send. If it did not, please contact us directly by phone.
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit" 
                    class="w-full py-4 px-6 rounded-xl bg-teal-700 text-white font-medium hover:bg-teal-800 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 transition-colors shadow-sm flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Open Email App to Send Message</span>
                  </button>

                  <p class="text-xs text-neutral-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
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
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-teal-700 text-white flex items-center justify-center font-bold text-sm">
                ID
              </div>
              <span class="font-bold text-white text-lg">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Providing professional dental implants, fillings, and gentle patient care in {{ businessCity }}.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Treatments</h3>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#services" class="hover:text-white transition-colors">Dental Implants</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Cavity Fillings</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Scaling & Polishing</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Consultation</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Contact</h3>
            <ul class="space-y-2.5 text-sm">
              <li v-if="businessPhone">
                <a :href="`tel:${businessPhone}`" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-teal-500" />
                  <span>{{ businessPhone }}</span>
                </a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-500 shrink-0 mt-1" />
                <span>{{ businessAddress }}</span>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Trusted Dental Healthcare in {{ businessCity }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        v-if="businessPhone" 
        :href="`tel:${businessPhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-50 text-teal-800 font-semibold text-sm border border-teal-100"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-700 text-white font-semibold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
