<template>
  <router-view />
</template>

<style>
html,
body {
  height: 100%;
  background-color:rgb(205, 205, 205) !important; /* forces antiquewhite globally */
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

/* make cards stand out but blend nicely */
.card {
  background-color: antiquewhite !important;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}
.form-control {
  background-color: #fff8e1; /* light antiquewhite tint */
  border: 1px solid #ddd;
}
</style>
