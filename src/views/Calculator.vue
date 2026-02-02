<template>
  <div class="container py-5">
    <div class="d-flex justify-content-between align-items-center mb-4">
      <img src="/gold-1.png" alt="gold" class="img-fluid" />
      <b><h1 class="p-3 text-dark">Gold Price Calculator</h1></b>
      <button class="btn btn-outline-danger" @click="logout">Logout</button>
    </div>

    <div class="row g-4">
      <div class="col-md-6 col-lg-3" v-for="p in purities" :key="p.label">
        <div class="card shadow-sm border-0 h-100">
          <div class="rounded card-body bg-light">
            <h5 class="text-secondary mb-3">{{ p.label }}</h5>

            <label class="form-label">Weight (grams)</label>
            <input
              class="form-control mb-3"
              type="number"
              v-model.number="grams"
            />

            <hr />
            <p class="mb-1">Gold Value: PHP {{ baseGold(p).toFixed(2) }}</p>
            <p class="mb-1">
              Making Charge ({{ makingRate * 100 }}%): PHP
              {{ makingCharge(p).toFixed(2) }}
            </p>
            <p class="mb-1">Tax (12%): PHP {{ tax(p).toFixed(2) }}</p>
            <h6 class="text-warning">
              Final Price: PHP {{ finalPrice(p).toFixed(2) }}
            </h6>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      grams: 0,
      makingRate: 0.15, // 15%
      purities: [
        { label: "10K (41.7%)", value: 0.417, rate: 2000 },
        { label: "14K (58.5%)", value: 0.585, rate: 2800 },
        { label: "18K (75%)", value: 0.75, rate: 3600 },
        { label: "22K (91.6%)", value: 0.916, rate: 4400 },
        { label: "24K (99.9%)", value: 0.999, rate: 4800 },
      ],
    };
  },
  methods: {
    baseGold(p) {
      return p.rate * this.grams;
    },
    makingCharge(p) {
      return this.baseGold(p) * this.makingRate;
    },
    tax(p) {
      return (this.baseGold(p) + this.makingCharge(p)) * 0.12;
    },
    finalPrice(p) {
      return this.baseGold(p) + this.makingCharge(p) + this.tax(p);
    },
    logout() {
      localStorage.removeItem("user");
      this.$router.push("/login");
    },
  },
};
</script>
<style>
.img-fluid {
  width: 10%;
  height: 10%;
  float: right;
}
</style>
