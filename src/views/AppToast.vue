<template>
  <div class="toast-container position-fixed top-0 end-0 p-3">
    <div
      v-if="show"
      class="toast show border-0 shadow text-dark"
      style="background-color: #fff3cd"
    >
      <div class="d-flex">
        <div class="toast-body fw-semibold">
          {{ message }}
        </div>
        <button class="btn-close me-2 m-auto" @click="close"></button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: ["message"],
  data() {
    return {
      show: true,
    };
  },
  watch: {
    message() {
      this.show = true;
      setTimeout(() => (this.show = false), 3000);
    },
  },
  methods: {
    close() {
      this.show = false;
    },
  },
};
</script>
