<template>
  <div
    class="container vh-100 d-flex justify-content-center align-items-center"
  >
    <div class="card shadow-sm border-0 w-100" style="max-width: 420px">
      <div class="rounded card-body bg-light">
        <h3 class="text-center text-warning mb-4">Create Account</h3>

        <input
          v-model="email"
          type="email"
          class="form-control mb-3"
          placeholder="Email"
        />
        <input
          v-model="password"
          type="password"
          class="form-control mb-3"
          placeholder="Password"
        />

        <button class="btn btn-warning w-100" @click="register">
          Register
        </button>

        <p class="text-center mt-3 text-secondary">
          Already have an account?
          <span
            class="text-warning fw-bold"
            style="cursor: pointer"
            @click="$router.push('/login')"
            >Login</span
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
    register() {
      if (!this.email || !this.password) {
        this.toast = "All fields are required.";
        return;
      }

      localStorage.setItem(
        "user",
        JSON.stringify({
          email: this.email,
          password: this.password,
        }),
      );

      this.toast = "Registration successful! Redirecting to login...";

      setTimeout(() => {
        this.$router.push("/login");
      }, 1500);
    },
  },
};
</script>
