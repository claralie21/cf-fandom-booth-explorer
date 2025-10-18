<script>
import dummyData from "@/assets/data/dummy_cf_booths_1400.json"
import CatalogComponent from '@/components/CatalogComponent/CatalogComponent.vue'

export default {
  components: {
    CatalogComponent
  },
  mounted() {
    this.data = dummyData; 
  },
  computed: {
    filteredData() {
      if(!this.data || !this.data.length) {
        return [];
      }
      return this.data.slice(0, 20);
    }
  },
  data() {
    return {
      inputQuery: '',
      data: [],
    }
  }
}
</script>

<template src="./HomePage.html"/>

<style lang="scss" src="./HomePage.scss"></style>
