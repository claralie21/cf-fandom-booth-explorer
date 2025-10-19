<template>
    <div class="catalog-item">
        <header>
          <img class="catalog-item__thumbnails" :src="thumbnails"/>
        </header>
        <div class="info-container">
          <h3>{{ boothname }}</h3>
          <h5> {{ descriptions }}</h5>
          <div class="container-split">
            <img class="thumbnail-image" src="@/assets/icon/icon_location.svg"/>
            <span v-for="location in locations" :key="location"> {{ location }}</span>
            <img class="thumbnail-image" src="@/assets/icon/icon_day.svg" />
            <span>{{ boothdays.length == 2 ? 'Both Days' : boothdays.includes('Sat') ? 'Sat' : 'Sun' }}</span>
          </div>
          <div class="container-tags">
            <div class="custom-tag">
              <span class="split-tags" v-for="tag in tags" :key="tag">#{{ tag }}&nbsp;</span>
            </div>
          </div>
        </div>
    </div>
</template>

<script>
export default {
  computed: {
    thumbnails() {
      return this.item?.thumbnails?.header || ''
    },
    boothname() {
      return this.item?.name || ''
    },
    descriptions() {
      return this.item?.info || ''
    },
    locations(){
      return this.item?.booth_locations || ''
    },
    boothdays(){
      return this.item?.event_days || ''
    },
    tags(){
      return this.item?.tags || ''
    }
  },
  mounted() {
    // console.log(JSON.stringify(this.item))
  },
  props: {
    item: {
      type: Object,
      required: true
    }
  }
}
</script>

<style lang="scss" scoped>
.catalog-item {
  overflow: hidden; 
  width: 30%;
  border-radius: 16px;
  &__thumbnails { 
    width: 100%;
    object-fit: cover;
    aspect-ratio: 3/2;
    margin-top: 0.75rem; 
  }
  .container-split {
    display: flex;
    width: 100%;
    align-items: center;
    gap: 0.375rem; 
    margin-bottom: 0.5rem; 
    .thumbnail-image {
      height:16px;
      object-fit: cover;
    }
  }
  .container-tags {
    width: 100%;
    object-fit: cover;
    .custom-tag {
      display: flex;
      flex-wrap: wrap;
      gap: 0.375rem; 
      .split-tags {
        font-size: 0.75rem;
        background-color: #f3f4f6;
        color: #374151;          
        padding: 0.25rem 0.5rem;   
        border-radius: 0.25rem;   
      }
    }
  }
}
</style>