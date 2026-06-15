<script setup lang="ts">
import {ref,computed} from "vue"

const brand = ref("Apple")
const product = ref("Iphone")
const title = computed(()=>{
 return brand.value + product.value
})
</script>

<template>
 <div>
  {{ title }}
 </div>
</template>