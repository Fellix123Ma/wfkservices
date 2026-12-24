<script setup lang="ts">
/** Business contact details (contact page only) */
const businessEmail = 'support@wfkservices.site'
const businessPhone = '020 8514 7090'

const businessPhoneHref = computed(() => {
  if (!businessPhone) return ''
  const compact = businessPhone.replace(/[\s().-]/g, '')
  if (compact.startsWith('+')) return `tel:${compact}`
  if (compact.startsWith('00')) return `tel:+${compact.slice(2)}`
  if (compact.startsWith('0')) return `tel:+44${compact.slice(1)}`
  return `tel:${compact}`
})

useSeoMeta({
  title: 'Contact',
  description: 'Call, email or message WFKservices about your cleaning requirements.'
})

const name = ref('')
const fromEmail = ref('')
const fromPhone = ref('')
const message = ref('')

function sendEnquiry() {
  const subject = encodeURIComponent(`Cleaning enquiry from ${name.value.trim()}`)
  const body = encodeURIComponent(
    [
      `Name: ${name.value.trim()}`,
      `Email: ${fromEmail.value.trim()}`,
      `Phone: ${fromPhone.value.trim() || 'Not provided'}`,
      '',
      message.value.trim()
    ].join('\n')
  )
  window.location.href = `mailto:${businessEmail}?subject=${subject}&body=${body}`
}
</script>

<template>
  <section class="page-hero">
    <div class="shell">
      <span class="eyebrow">GET IN TOUCH</span>
      <h1>Let's talk about<br><em>your space.</em></h1>
      <p>Tell us what you need, the kind of property you have and when you would like your clean.</p>
    </div>
  </section>
  <section class="section shell two-col contact-layout">
    <div class="contact-aside">
      <span class="eyebrow">START A CONVERSATION</span>
      <h2>Every clean starts<br>with a conversation.</h2>
      <p>Call or email us with your cleaning requirements, or send a message using the form. If you have an agreed invoice, you can pay online.</p>
      <div class="contact-channels">
        <a :href="`mailto:${businessEmail}`" class="contact-channel">
          <span class="contact-channel-label">Email</span>
          <strong>{{ businessEmail }}</strong>
        </a>
        <a v-if="businessPhone" :href="businessPhoneHref" class="contact-channel">
          <span class="contact-channel-label">Phone</span>
          <strong>{{ businessPhone }}</strong>
        </a>
      </div>
      <div class="address-box">
        <span class="eyebrow">BUSINESS ADDRESS</span>
        <h3>WFK Services Ltd</h3>
        <address>38 Windlass House<br>21 Schooner Road<br>London E16 2PW<br>United Kingdom</address>
      </div>
      <div class="contact-aside-actions">
        <NuxtLink to="/payments" class="btn">Make a payment ↗</NuxtLink>
      </div>
    </div>
    <div class="panel payment-form contact-form">
      <div class="form-top">
        <h3>Contact support</h3>
        <span class="secure-label">✉ We reply by email</span>
      </div>
      <p class="muted contact-form-intro">Send your enquiry and your email app will open with the details filled in.</p>
      <form class="contact-enquiry-form" @submit.prevent="sendEnquiry">
        <label for="contact-name">Your name</label>
        <input id="contact-name" v-model="name" type="text" required minlength="2" maxlength="80" autocomplete="name">
        <label for="contact-email">Your email</label>
        <input id="contact-email" v-model="fromEmail" type="email" required maxlength="120" autocomplete="email">
        <label for="contact-phone">Phone <span class="optional">(optional)</span></label>
        <input id="contact-phone" v-model="fromPhone" type="tel" maxlength="30" autocomplete="tel">
        <label for="contact-message">How can we help?</label>
        <textarea id="contact-message" v-model="message" required minlength="10" maxlength="2000" rows="3" placeholder="Service type, property, location, dates…" />
        <button class="btn pay-button" type="submit">Send enquiry ↗</button>
      </form>
    </div>
  </section>
</template>