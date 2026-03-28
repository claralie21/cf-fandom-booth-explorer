<template>
    <div class="catalog-container">
        <catalog-item v-for="booth in data" :key="booth.id" :item="booth" />
    </div>
</template>

<script>
import CatalogItem from './CatalogItem.vue'
export default {
    props: {
        data: {
            type: Array,
            required: true,
        }
    },
    components: {
        CatalogItem,
    },
}
</script>


<style lang="scss" scoped>
.catalog-container {
    width: 100%;
    display: flex;
    gap: 16px;
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: flex-start;
}
</style>