<template>
  <div class="product-card" @click="$emit('click')">
    <div class="product-card__badge" v-if="product.discount">
      <van-tag type="danger" size="small">{{ product.discount }}</van-tag>
    </div>
    <van-image lazy-load :src="product.thumb" />
    <div class="product-card__title">{{ product.title }}</div>
    <div class="product-card__desc">{{ product.desc }}</div>
    <div class="product-card__price">
      <span class="product-card__present">{{ product.price }}</span>
      <s class="product-card__original" v-if="product.originalPrice">{{ product.originalPrice }}</s>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    product: {
      type: Object,
      default: () => ({})
    }
  }
}
</script>

<style lang="stylus" scoped>
.product-card
  cursor pointer
  position relative
  &__badge
    position absolute
    top: 8px
    left: 8px
    z-index: 10
  &__title
    height: 20px
    font-size: 14px
    font-weight: 500
    color: #333
    overflow: hidden
    text-overflow: ellipsis
    white-space: nowrap
  &__desc
    height: 36px
    font-size: 12px
    color: #666
    overflow: hidden
    text-overflow: ellipsis
    display: -webkit-box
    -webkit-line-clamp: 2
    -webkit-box-orient: vertical
  &__price
    font-size: 10px
    font-weight: 600
    color: #999
    display flex
    align-items center
  &__present
    color: #f44336
    font-size: 14px
    font-weight: 800
    margin-right: 6px
  &__original
    color: #999
    font-size: 12px
</style>
