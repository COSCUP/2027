<script setup lang="ts">
import { useI18n } from 'vue-i18n'

const { t, locales } = useI18n()
const switchLocalePath = useSwitchLocalePath()

definePageMeta({
  layout: 'empty',
})
</script>

<template>
  <div class="pa-4 text-center flex flex-col gap-4 min-h-screen items-center justify-center">
    <section class="prose">
      <h1 class="text-5xl text-cp-green">
        COSCUP 2027
      </h1>
    </section>
    <section class="prose">
      <h3 class="text-center">
        {{ t('call_for_sponsor.title') }}
      </h3>
      <p>
        {{ t('call_for_sponsor.desc') }}
      </p>
      <p>
        <NuxtLink
          class="not-prose text-white px-4 py-2 rounded bg-cp-green shadow hover:shadow-lg"
          :to="t('call_for_sponsor.link')"
        >
          {{ t('call_for_sponsor.link_text') }}
        </NuxtLink>
      </p>
    </section>
    <section class="prose">
      <h3 class="text-center">
        {{ t('call_for_volunteer.title') }}
      </h3>
      <p>
        {{ t('call_for_volunteer.desc') }}
      </p>
      <p>
        <NuxtLink
          class="not-prose text-white px-4 py-2 rounded bg-cp-green shadow hover:shadow-lg"
          target="_blank"
          to="https://hackmd.io/yJ-Ws8ZvSXyMpHrFJdP9kA"
        >
          {{ t('call_for_volunteer.link_text') }}
        </NuxtLink>
      </p>
    </section>
    <section class="prose *:text-gray-500">
      <template
        v-for="(l, index) in locales"
        :key="l.code"
      >
        <span v-if="index !== 0"> · </span>
        <NuxtLink
          :to="switchLocalePath(l.code)"
        >
          {{ l.name }}
        </NuxtLink>
      </template>
    </section>
  </div>
</template>

<i18n lang="yaml">
en:
  call_for_sponsor:
    title: "Support COSCUP"
    desc: "If you are interested in sponsoring COSCUP 2027, please refer to our sponsorship package or contact us directly via email."
    link: "/en/sponsorship"
    link_text: "I want to sponsor"
  call_for_volunteer:
    title: "Support COSCUP"
    desc: "If you are interested in volunteering for COSCUP 2027, please check out which teams are recruiting."
    link_text: "Be a volunteer"
zh:
  call_for_sponsor:
    title: "贊助 COSCUP"
    desc: "若您對贊助 COSCUP 2027 有興趣，歡迎參考贊助方案，或直接透過電子郵件與我們聯繫。"
    link: "/sponsorship"
    link_text: "我要贊助"
  call_for_volunteer:
    title: "參與 COSCUP"
    desc: "若您對參與 COSCUP 2027 有興趣，可以看看還有哪些組別正在招募。"
    link_text: "成為工人"
</i18n>
