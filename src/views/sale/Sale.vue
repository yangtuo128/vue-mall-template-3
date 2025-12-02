<template>
  <div class="sale-page">
    <!-- 搜索框 -->
    <div class="search-bar">
      <van-search
        v-model="searchValue"
        placeholder="搜索商品"
        show-action
        @search="onSearch"
        @cancel="onCancel"
      >
        <template #action>
          <div @click="onSearch">搜索</div>
        </template>
      </van-search>
    </div>

    <!-- 天天低价 -->
    <div class="daily-deals">
      <div class="header">
        <h2 class="title">天天低价</h2>
        <van-button size="small" type="primary" @click="viewAllDeals">查看全部</van-button>
      </div>
      <van-swipe :autoplay="3000" indicator-color="white">
        <van-swipe-item v-for="(item, index) in dailyProducts" :key="index">
          <van-card
            :price="item.price"
            :title="item.title"
            :desc="item.desc"
            :thumb="item.thumb"
            @click="goToProduct(item.id)"
          />
        </van-swipe-item>
      </van-swipe>
    </div>

    <!-- 分类标签 -->
    <van-tabs v-model="activeTab" sticky @change="onTabChange">
      <van-tab title="精选" name="selected">
        <div class="product-list">
          <product-card
            v-for="item in selectedProducts"
            :key="item.id"
            :product="item"
            @click="goToProduct(item.id)"
          />
        </div>
      </van-tab>
      <van-tab title="24h最热" name="hot24">
        <div class="product-list">
          <product-card
            v-for="item in hot24Products"
            :key="item.id"
            :product="item"
            @click="goToProduct(item.id)"
          />
        </div>
      </van-tab>
      <van-tab title="3h最热" name="hot3">
        <div class="product-list">
          <product-card
            v-for="item in hot3Products"
            :key="item.id"
            :product="item"
            @click="goToProduct(item.id)"
          />
        </div>
      </van-tab>
      <van-tab title="好价活动" name="activity">
        <div class="product-list">
          <product-card
            v-for="item in activityProducts"
            :key="item.id"
            :product="item"
            @click="goToProduct(item.id)"
          />
        </div>
      </van-tab>
      <van-tab title="食品" name="food">
        <div class="product-list">
          <product-card
            v-for="item in foodProducts"
            :key="item.id"
            :product="item"
            @click="goToProduct(item.id)"
          />
        </div>
      </van-tab>
      <van-tab title="居家" name="home">
        <div class="product-list">
          <product-card
            v-for="item in homeProducts"
            :key="item.id"
            :product="item"
            @click="goToProduct(item.id)"
          />
        </div>
      </van-tab>
    </van-tabs>

    <!-- 我的爆料 -->
    <div class="my-report">
      <div class="header">
        <h2 class="title">我的爆料</h2>
        <van-button size="small" type="success" @click="showReportDialog = true">发布爆料</van-button>
      </div>
      <van-cell-group>
        <van-cell
          v-for="(report, index) in myReports"
          :key="index"
          :title="report.title"
          :value="report.desc"
          is-link
        />
      </van-cell-group>
    </div>

    <!-- 发布爆料弹窗 -->
    <van-dialog
      v-model="showReportDialog"
      title="发布爆料"
      show-cancel-button
      @confirm="onReportConfirm"
    >
      <van-field
        v-model="reportForm.title"
        placeholder="商品名称"
        rows="1"
      />
      <van-field
        v-model="reportForm.desc"
        placeholder="爆料描述"
        rows="3"
        type="textarea"
      />
      <van-field
        v-model="reportForm.price"
        placeholder="爆料价格"
        type="digit"
      />
    </van-dialog>
  </div>
</template>

<script>
import ProductCard from '@/components/ProductCard.vue'
export default {
  name: 'Sale',
  components: {
    ProductCard
  },
  data() {
    return {
      searchValue: '',
      activeTab: 'selected',
      showReportDialog: false,
      reportForm: {
        title: '',
        desc: '',
        price: ''
      },
      myReports: [
        {
          title: '超值卫生纸',
          desc: '原价29.9元，现价9.9元'
        },
        {
          title: '美味零食大礼包',
          desc: '原价49.9元，现价19.9元'
        }
      ],
      dailyProducts: [
        {
          id: 1,
          title: '限时特惠 品牌洗衣液',
          desc: '深层洁净 持久留香',
          price: '￥19.9',
          originalPrice: '￥39.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/cat.jpeg'
        },
        {
          id: 2,
          title: '爆款推荐 纯棉毛巾',
          desc: '柔软亲肤 吸水透气',
          price: '￥9.9',
          originalPrice: '￥29.9',
          discount: '3.3折',
          thumb: 'https://img.yzcdn.cn/vant/dog.jpeg'
        },
        {
          id: 3,
          title: '特价秒杀 保温杯',
          desc: '长效保温 便携随行',
          price: '￥29.9',
          originalPrice: '￥59.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/bird.jpeg'
        }
      ],
      selectedProducts: [
        {
          id: 4,
          title: '精选 懒人沙发',
          desc: '舒适柔软 小户型必备',
          price: '￥89.9',
          originalPrice: '￥159.9',
          discount: '5.6折',
          thumb: 'https://img.yzcdn.cn/vant/cat.jpeg'
        },
        {
          id: 5,
          title: '精选 电动牙刷',
          desc: '高频振动 美白洁齿',
          price: '￥59.9',
          originalPrice: '￥129.9',
          discount: '4.6折',
          thumb: 'https://img.yzcdn.cn/vant/dog.jpeg'
        },
        {
          id: 6,
          title: '精选 网红收纳箱',
          desc: '大容量 多功能收纳',
          price: '￥39.9',
          originalPrice: '￥79.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/bird.jpeg'
        },
        {
          id: 7,
          title: '精选 香薰蜡烛',
          desc: '安神助眠 浪漫氛围',
          price: '￥19.9',
          originalPrice: '￥39.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/cat.jpeg'
        }
      ],
      hot24Products: [
        {
          id: 8,
          title: '24h最热 螺蛳粉',
          desc: '正宗柳州风味',
          price: '￥12.9',
          originalPrice: '￥24.9',
          discount: '5.2折',
          thumb: 'https://img.yzcdn.cn/vant/dog.jpeg'
        },
        {
          id: 9,
          title: '24h最热 自热火锅',
          desc: '懒人必备 麻辣鲜香',
          price: '￥14.9',
          originalPrice: '￥29.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/bird.jpeg'
        }
      ],
      hot3Products: [
        {
          id: 10,
          title: '3h最热 冰丝短袖',
          desc: '夏季新款 清凉透气',
          price: '￥29.9',
          originalPrice: '￥59.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/cat.jpeg'
        },
        {
          id: 11,
          title: '3h最热 遮阳帽',
          desc: '防晒紫外线 时尚百搭',
          price: '￥19.9',
          originalPrice: '￥39.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/dog.jpeg'
        }
      ],
      activityProducts: [
        {
          id: 12,
          title: '好价活动 面膜套装',
          desc: '补水保湿 提亮肤色',
          price: '￥59.9',
          originalPrice: '￥129.9',
          discount: '4.6折',
          thumb: 'https://img.yzcdn.cn/vant/bird.jpeg'
        },
        {
          id: 13,
          title: '好价活动 坚果礼盒',
          desc: '健康零食 送礼佳品',
          price: '￥69.9',
          originalPrice: '￥139.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/cat.jpeg'
        }
      ],
      foodProducts: [
        {
          id: 14,
          title: '食品 进口牛奶',
          desc: '原装进口 营养丰富',
          price: '￥39.9',
          originalPrice: '￥69.9',
          discount: '5.7折',
          thumb: 'https://img.yzcdn.cn/vant/dog.jpeg'
        },
        {
          id: 15,
          title: '食品 网红薯片',
          desc: '多种口味 酥脆可口',
          price: '￥9.9',
          originalPrice: '￥19.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/bird.jpeg'
        },
        {
          id: 16,
          title: '食品 蜂蜜柚子茶',
          desc: '冲饮饮品 酸甜可口',
          price: '￥29.9',
          originalPrice: '￥59.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/cat.jpeg'
        }
      ],
      homeProducts: [
        {
          id: 17,
          title: '居家 多功能拖把',
          desc: '免手洗 懒人必备',
          price: '￥49.9',
          originalPrice: '￥99.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/dog.jpeg'
        },
        {
          id: 18,
          title: '居家 厨房置物架',
          desc: '节省空间 收纳神器',
          price: '￥59.9',
          originalPrice: '￥119.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/bird.jpeg'
        },
        {
          id: 19,
          title: '居家 床上四件套',
          desc: '亲肤面料 柔软舒适',
          price: '￥89.9',
          originalPrice: '￥179.9',
          discount: '5折',
          thumb: 'https://img.yzcdn.cn/vant/cat.jpeg'
        }
      ]
    }
  },
  methods: {
    onSearch() {
      this.$toast(`搜索: ${this.searchValue}`)
    },
    onCancel() {
      this.searchValue = ''
    },
    viewAllDeals() {
      this.$toast('查看全部低价商品')
    },
    onTabChange(name) {
      console.log(`切换到标签: ${name}`)
    },
    goToProduct(id) {
      this.$router.push(`/product/${id}`)
    },
    onReportConfirm() {
      if (this.reportForm.title && this.reportForm.desc) {
        this.myReports.unshift({
          title: this.reportForm.title,
          desc: `${this.reportForm.desc} 价格: ${this.reportForm.price || '面议'}`
        })
        this.$toast('爆料发布成功')
        this.reportForm = {
          title: '',
          desc: '',
          price: ''
        }
        this.showReportDialog = false
      } else {
        this.$toast('请填写完整信息')
      }
    }
  }
}
</script>

<style lang="stylus" scoped>
.sale-page
  background #f5f5f5
  min-height 100vh

.search-bar
  background white
  padding 10px 0

.daily-deals
  background white
  margin 10px
  border-radius 8px
  padding 10px
  box-shadow 0 2px 8px rgba(0,0,0,0.08)

  .header
    display flex
    justify-content space-between
    align-items center
    margin-bottom 10px

  .title
    font-size 18px
    font-weight bold
    background linear-gradient(135deg, #ff6b6b 0%, #ee5a24 100%)
    -webkit-background-clip text
    -webkit-text-fill-color transparent

  >>> .van-swipe
    border-radius 8px
    overflow hidden

  >>> .van-swipe__indicator
    background rgba(255,255,255,0.5)
    &--active
      background #ffffff

.product-list
  display flex
  flex-wrap wrap
  padding 10px
  justify-content space-around

.product-list >>> .van-card
  width 48%
  margin-bottom 10px
  border-radius 8px
  overflow hidden
  transition all 0.3s ease
  &:hover
    transform translateY(-4px)
    box-shadow 0 4px 12px rgba(0,0,0,0.12)

.my-report
  background white
  margin 10px
  border-radius 8px
  padding 10px
  margin-bottom 20px
  box-shadow 0 2px 8px rgba(0,0,0,0.08)

  .header
    display flex
    justify-content space-between
    align-items center
    margin-bottom 10px

  .title
    font-size 18px
    font-weight bold
    color #333

  >>> .van-cell
    border-radius 8px
    margin-bottom 8px
    transition all 0.3s ease
    &:last-child
      margin-bottom 0
    &:hover
      background #f8f9fa
</style>