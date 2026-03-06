<template>
  <div class="container">
    <h1>Edit Event</h1>

    <form v-on:submit.prevent="updateEvent">

      <div class="mb-3">
        <label>Title</label>
        <input type="text" v-model="event.title" class="form-control">
      </div>

      <div class="mb-3">
        <label>Description</label>
        <textarea v-model="event.description" class="form-control"></textarea>
      </div>

      <div class="mb-3">
        <label>Status</label>
        <input type="text" v-model="event.status" class="form-control">
      </div>

      <p>
        <button type="submit">Update Event</button>
        <button type="button" v-on:click="navigateTo('/events')">Back</button>
      </p>

    </form>
  </div>
</template>

<script>
import EventService from '../../services/EventService'

export default {

  data () {
    return {
      event: {}
    }
  },

  async created () {

    let eventId = this.$route.params.eventId

    this.event = (await EventService.show(eventId)).data

  },

  methods: {

    async updateEvent () {

      try {

        await EventService.put(this.event)

        this.$router.push({
          name: 'events'
        })

      } catch (err) {
        console.log(err)
      }

    },

    navigateTo (route) {
      this.$router.push(route)
    }

  }
}
</script>