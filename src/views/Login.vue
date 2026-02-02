<template>
  <div
    class="container vh-100 d-flex justify-content-center align-items-center"
  >
    <div class="card shadow-m border-0 w-100" style="max-width: 420px">
      <div class="rounded card-body bg-light">
        <img src="/gold-1.png" alt="gold" class="img-fluid mx-0" />
        <h3 class="text-warning text-center mb-4">
          Gold Price Calculator Login
        </h3>

        <input v-model="email" class="form-control mb-3" placeholder="Email" />
        <input
          v-model="password"
          type="password"
          class="form-control mb-3"
          placeholder="Password"
        />

        <button class="btn btn-warning w-100" @click="login">Login</button>

        <p class="text-center mt-3">
          No account?
          <span
            class="text-warning fw-bold"
            style="cursor: pointer"
            @click="$router.push('/register')"
            >Register</span
          >
        </p>
      </div>
    </div>

    <AppToast v-if="toast" :message="toast" />
  </div>
</template>

<script>
import AppToast from "./AppToast.vue";

export default {
  components: { AppToast },
  data() {
    return {
      email: "",
      password: "",
      toast: "",
    };
  },
  methods: {
    login() {
      const user = JSON.parse(localStorage.getItem("user"));

      if (!user) {
        this.toast = "No account found. Please register.";
        return;
      }

      if (user.email !== this.email || user.password !== this.password) {
        this.toast = "Invalid email or password.";
        return;
      }

      this.$router.push("/calculator");
    },
  },
};
</script>

<style></style>
