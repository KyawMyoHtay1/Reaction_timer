<template>
  <div class="block" v-if="showBlock">Click here</div>
</template>

<script>
export default {
  props: ["delay"],
  data() {
    return {
      showBlock: false,
    };
  },
  mounted() {
    setTimeout(() => {
      this.showBlock = true; //update
    }, this.delay);
  },
  updated() {
    console.log("data is updated");
  },
  unmounted() {
    console.log("component is unmounted");
  },
};
</script>

<style>
.block {
  background-color: aqua;
  width: 400px;
  height: 300px;
  margin: 20px auto;
  padding-top: 30px;
}
</style>
