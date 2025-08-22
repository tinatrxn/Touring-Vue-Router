<script setup>
import EventCard from "@/components/EventCard.vue";
import EventService from "@/services/EventService.js";
import { onMounted, ref, watch, computed } from "vue";
import { useRouter } from "vue-router";

const router = useRouter()
const events = ref(null);
const props = defineProps(["page"])
const totalEvents = ref(0)

const totalPages = computed(() => Math.ceil(totalEvents.value / 2))

const hasNextPage = computed(() => {
  return props.page < totalPages.value
})

const fetchEvents = () => {
  EventService.getEvents(2, props.page)
    .then((response) => {
      events.value = response.data;
      totalEvents.value = response.headers["x-total-count"]
    })
    .catch((error) => {
      router.push({ name: 'NetworkError' })
    });
}

onMounted(() => {
  fetchEvents()
});

watch(
    () => props.page,
    () => {
      events.value = null
      fetchEvents()
    }
)
</script>

<template>
  <h1>Events for Good</h1>
  <div class="events">
    <EventCard v-for="event in events" :key="event.id" :event="event" />
    <div class="pagination">
      <router-link
        id="page-prev"
        :to="{ name: 'EventList', query: { page: page - 1 }}"
        rel="prev"
        v-if="page != 1"
        >&#60; Previous
      </router-link>

      <router-link
        v-for="page in totalPages"
        :key="page"
        :to="{ name: 'EventList', query: { page: page }}"
        >{{ page }}
      </router-link>

      <router-link
        id="page-next"
        :to="{ name: 'EventList', query: { page: page + 1 }}"
        rel="next"
        v-if="hasNextPage"
        >Next &#62;
    </router-link>
    </div>
  </div>
</template>

<style scoped>
.events {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.pagination {
  display: flex;
  width: 290px;
}
.pagination a {
  flex: 1;
  text-decoration: none;
  color: #2c3e50;
}

#page-prev {
  text-align: left;
}

#page-next {
  text-align: right;
}
</style>
