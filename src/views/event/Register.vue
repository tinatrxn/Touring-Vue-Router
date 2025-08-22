<script setup>
import { useRouter } from 'vue-router'
import { defineProps, inject } from "vue";

const props = defineProps(['event'])
const router = useRouter()
const GStore = inject('GStore')


const register = () => {
    // if registration API call is successful --> redirect to eventdetails
    GStore.flashMessage = 'You are successfully registered for ' + props.event.title
  setTimeout(() => {
    GStore.flashMessage = ''
  }, 3000)
    router.push({
        name: 'EventDetails'
    })
}
</script>

<template>
  <p>Register for event here</p>
  <button @click="register">Register Me!</button>
</template>
