<script lang="ts" setup>
defineOptions({
  name: 'Home',
})
definePage({
  // 使用 type: "home" 属性设置首页，其他页面不需要设置，默认为page
  type: 'home',
  style: {
    // 'custom' 表示开启自定义导航栏，默认 'default'
    navigationStyle: 'custom',
    navigationBarTitleText: '首页',
  },
})

// 分类数据
const categories = [
  { id: 1, name: '家常菜', icon: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=200&h=200&fit=crop' },
  { id: 2, name: '特色菜', icon: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=200&h=200&fit=crop' },
  { id: 3, name: '汤羹', icon: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=200&h=200&fit=crop' },
  { id: 4, name: '凉菜', icon: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=200&h=200&fit=crop' },
]

// 推荐菜品数据
const recommendedDishes = [
  { id: 1, name: '排骨炖豆角', image: 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=300&h=300&fit=crop' },
  { id: 2, name: '锅包肉', image: 'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=300&h=300&fit=crop' },
  { id: 3, name: '红烧肉', image: 'https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=300&h=300&fit=crop' },
]

// 最佳Top10菜品数据
const top10Dishes = [
  { id: 1, name: '芝士焗龙虾', image: 'https://images.unsplash.com/photo-1529692236671-f1f6cf9683ba?w=300&h=300&fit=crop' },
  { id: 2, name: '红烧肉', image: 'https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=300&h=300&fit=crop' },
  { id: 3, name: '五指毛桃焗鸡', image: 'https://images.unsplash.com/photo-1604503468506-a8da13d82791?w=300&h=300&fit=crop' },
]

// 背景图片
const bgImage = 'https://images.unsplash.com/photo-1556910103-1c02745aae4d?w=750&h=300&fit=crop'

const searchKeyword = ref('锅包肉')
const scrollTop = ref(0)
// 小程序胶囊高度约32px（64rpx），转换为px约为32px
const capsuleHeight = 32

// 监听页面滚动
onPageScroll((e) => {
  scrollTop.value = e.scrollTop
})

// 判断是否显示固定搜索框（滚动超过胶囊高度时显示）
const showFixedSearch = computed(() => {
  return scrollTop.value > capsuleHeight
})

function handleSearch() {
  console.log('搜索:', searchKeyword.value)
}

function handleScan() {
  console.log('扫描')
}

function handleCategoryClick(category: typeof categories[0]) {
  console.log('点击分类:', category.name)
}

function handleDishClick(dish: typeof recommendedDishes[0]) {
  console.log('点击菜品:', dish.name)
}
</script>

<template>
  <view class="min-h-screen bg-white">
    <!-- 固定搜索栏（滚动时显示，白色背景覆盖到胶囊下方20rpx） -->
    <view
      v-show="showFixedSearch"
      class="fixed left-0 right-0 top-0 z-50 bg-white transition-all duration-300"
      style="height: calc(env(safe-area-inset-top) + 200rpx);"
    >
      <!-- 搜索框容器，与胶囊对齐 -->
      <view class="absolute left-0 right-0 flex items-center px-[32rpx]" style="top: calc(env(safe-area-inset-top) + 100rpx); height: 32px;">
        <view class="flex items-center rounded-full bg-gray-50 px-[24rpx] py-[8rpx] shadow-sm" style="width: calc(100% - 220rpx); margin-right: 32rpx; height: 32px;">
          <view class="i-carbon-search mr-[12rpx] text-[28rpx] text-gray-400" />
          <input
            v-model="searchKeyword"
            type="text"
            placeholder="锅包肉"
            class="flex-1 bg-transparent text-[24rpx] outline-none"
            style="line-height: 32px;"
            @confirm="handleSearch"
          >
          <view class="scan-icon ml-[12rpx] h-[32rpx] w-[32rpx] flex items-center justify-center rounded-full bg-white" @click="handleScan">
            <view class="i-carbon-camera text-[24rpx] text-gray-500" />
          </view>
        </view>
      </view>
    </view>

    <!-- 背景图片区域 -->
    <view class="relative h-[400rpx]">
      <view class="h-full w-full overflow-hidden">
        <image
          :src="bgImage"
          mode="aspectFill"
          class="h-full w-full object-cover"
        />
      </view>
      <!-- 搜索栏（初始状态在背景图片上） -->
      <view
        v-show="!showFixedSearch"
        class="absolute left-0 right-0 top-0 z-10 flex items-center justify-center px-[32rpx] transition-all duration-300 pt-safe"
        style="padding-top: calc(env(safe-area-inset-top) + 200rpx);"
      >
        <view class="flex items-center rounded-full bg-white px-[32rpx] py-[24rpx] shadow-lg backdrop-blur" style="width: 85%;">
          <view class="i-carbon-search mr-[16rpx] text-[40rpx] text-gray-400" />
          <input
            v-model="searchKeyword"
            type="text"
            placeholder="锅包肉"
            class="flex-1 text-[28rpx] outline-none"
            @confirm="handleSearch"
          >
          <view class="scan-icon ml-[16rpx] h-[64rpx] w-[64rpx] flex items-center justify-center rounded-full bg-gray-100" @click="handleScan">
            <view class="i-carbon-camera text-[36rpx] text-gray-600" />
          </view>
        </view>
      </view>
    </view>

    <!-- 分类部分 -->
    <view class="bg-white px-[32rpx] py-[48rpx]">
      <view class="flex justify-between">
        <view
          v-for="category in categories"
          :key="category.id"
          class="flex flex-col items-center"
          @click="handleCategoryClick(category)"
        >
          <view class="mb-[16rpx] h-[128rpx] w-[128rpx] flex items-center justify-center overflow-hidden rounded-lg bg-gray-100">
            <image
              :src="category.icon"
              mode="aspectFill"
              class="h-full w-full"
            />
          </view>
          <text class="text-[24rpx] text-gray-700">{{ category.name }}</text>
        </view>
      </view>
      <!-- 分类指示器 -->
      <view class="mt-[32rpx] flex justify-center">
        <view class="indicator-dot mx-[8rpx] h-[16rpx] w-[16rpx] rounded-full bg-gray-300" />
        <view class="indicator-dot mx-[8rpx] h-[16rpx] w-[32rpx] rounded-full bg-green-500" />
        <view class="indicator-dot mx-[8rpx] h-[16rpx] w-[16rpx] rounded-full bg-gray-300" />
        <view class="indicator-dot mx-[8rpx] h-[16rpx] w-[16rpx] rounded-full bg-gray-300" />
      </view>
    </view>

    <!-- 推荐部分 -->
    <view class="px-[32rpx] pb-[48rpx]">
      <view class="mb-[32rpx] text-[36rpx] font-bold">
        推荐
      </view>
      <scroll-view scroll-x class="w-full whitespace-nowrap">
        <view class="inline-flex">
          <view
            v-for="dish in recommendedDishes"
            :key="dish.id"
            class="mr-[32rpx] flex-shrink-0"
            @click="handleDishClick(dish)"
          >
            <view class="mb-[16rpx] h-[256rpx] w-[256rpx] overflow-hidden rounded-lg">
              <image
                :src="dish.image"
                mode="aspectFill"
                class="h-full w-full"
              />
            </view>
            <text class="block text-center text-[28rpx] text-gray-800">{{ dish.name }}</text>
          </view>
        </view>
      </scroll-view>
    </view>

    <!-- 最佳Top10部分 -->
    <view class="px-[32rpx] pb-[48rpx]">
      <view class="mb-[32rpx] text-[36rpx] font-bold">
        最佳Top10
      </view>
      <view class="grid grid-cols-3 gap-[32rpx]">
        <view
          v-for="dish in top10Dishes"
          :key="dish.id"
          class="flex flex-col items-center"
          @click="handleDishClick(dish)"
        >
          <view class="relative mb-[16rpx] w-full overflow-hidden rounded-lg" style="padding-bottom: 100%;">
            <image
              :src="dish.image"
              mode="aspectFill"
              class="absolute left-0 top-0 h-full w-full"
            />
          </view>
          <text class="text-center text-[28rpx] text-gray-800">{{ dish.name }}</text>
        </view>
      </view>
    </view>
  </view>
</template>
