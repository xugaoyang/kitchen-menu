<script lang="ts" setup>
const bgImage = 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=800&h=400&fit=crop'

definePage({
  style: {
    navigationStyle: 'custom',
    navigationBarTitleText: '分类',
  },
})

interface CategoryTab {
  id: number
  name: string
}

interface DishItem {
  id: number
  name: string
  score: number
  orderedCount: number
  desc: string
  likes: number
  image: string
  categoryId: number
}

const keyword = ref('')

const categoryTabs: CategoryTab[] = [
  { id: 0, name: '家常菜' },
  { id: 1, name: '特色菜' },
  { id: 2, name: '汤羹' },
  { id: 3, name: '凉菜' },
  { id: 4, name: '主食' },
  { id: 5, name: '饮品' },
]

const activeTab = ref(0)

const allDishes = ref<DishItem[]>([
  {
    id: 1,
    name: '排骨炖豆角',
    score: 4.7,
    orderedCount: 66,
    desc: '非常香，家乡的味道！',
    likes: 100,
    image: 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=600&h=400&fit=crop',
    categoryId: 1,
  },
  {
    id: 2,
    name: '排骨炖豆角',
    score: 4.7,
    orderedCount: 66,
    desc: '非常香，家乡的味道！',
    likes: 100,
    image: 'https://images.unsplash.com/photo-1551218808-94e220e084d2?w=600&h=400&fit=crop',
    categoryId: 1,
  },
  {
    id: 3,
    name: '排骨炖豆角',
    score: 4.7,
    orderedCount: 66,
    desc: '非常香，家乡的味道！',
    likes: 100,
    image: 'https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=600&h=400&fit=crop',
    categoryId: 1,
  },
  {
    id: 4,
    name: '排骨炖豆角',
    score: 4.7,
    orderedCount: 66,
    desc: '非常香，家乡的味道！',
    likes: 100,
    image: 'https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=600&h=400&fit=crop',
    categoryId: 2,
  },
])

const currentDishes = computed(() => {
  const list = allDishes.value.filter(item => item.categoryId === activeTab.value)
  console.log('list', list)
  if (!keyword.value.trim())
    return list
  return list.filter(item => item.name.includes(keyword.value.trim()))
})

function handleEdit(dish: DishItem) {
  console.log('编辑菜品', dish)
  uni.navigateTo({
    url: '/pages/dish/add',
  })
}

function handleDelete(dish: DishItem) {
  uni.showModal({
    title: '提示',
    content: `确定要删除"${dish.name}"吗？`,
    success: (res) => {
      if (res.confirm) {
        allDishes.value = allDishes.value.filter(item => item.id !== dish.id)
        uni.showToast({
          title: '删除成功',
          icon: 'success',
        })
      }
    },
  })
}

function handleAdd(dish: DishItem) {
  console.log('加菜', dish)
}
</script>

<template>
  <view class="min-h-screen bg-white">
    <!-- 顶部封面 + 搜索（参考首页悬浮样式） -->
    <view class="relative h-[400rpx]">
      <image
        :src="bgImage"
        mode="aspectFill"
        class="h-full w-full object-cover"
      />
      <view
        class="absolute left-0 right-0 top-100rpx z-10 w-500rpx px-[32rpx]"
      >
        <wd-search
          v-model="keyword"
          placeholder="请输入菜品名称"
          shape="round"
          :hide-cancel="true"
          placeholder-left
        />
      </view>
    </view>

    <!-- 分类 tabs -->
    <view class="px-[32rpx] pt-[16rpx]">
      <wd-tabs v-model="activeTab">
        <block v-for="item in categoryTabs" :key="item.id">
          <wd-tab
            :title="item.name"
          />
        </block>
      </wd-tabs>
    </view>

    <!-- 菜品列表 -->
    <scroll-view scroll-y class="mt-[16rpx]" style="height: calc(100vh - 260rpx - 120rpx);">
      <view class="px-[32rpx] pb-[120rpx]">
        <wd-swipe-action
          v-for="dish in currentDishes"
          :key="dish.id"
          class="mb-[24rpx] rounded-lg bg-white shadow-sm"
        >
          <view class="flex">
            <image
              :src="dish.image"
              mode="aspectFill"
              class="h-[200rpx] w-[260rpx] rounded-lg"
            />
            <view class="flex-1 px-[24rpx] py-[16rpx]">
              <text class="mb-[8rpx] block text-[30rpx] text-gray-900 font-bold">
                {{ dish.name }}
              </text>
              <view class="mb-[4rpx] text-[24rpx] text-orange-500">
                <text>{{ dish.score }}分</text>
                <text class="ml-[16rpx] text-gray-700">已点{{ dish.orderedCount }}次</text>
              </view>
              <view class="mb-[4rpx] text-[24rpx] text-orange-500">
                {{ dish.desc }}
              </view>
              <view class="mt-[8rpx] flex items-center text-[24rpx] text-gray-800">
                <text class="mr-[8rpx]">{{ dish.likes }}</text>
                <view class="i-carbon-thumbs-up mr-[24rpx] text-[28rpx] text-gray-800" />
                <view
                  class="i-carbon-add text-[32rpx] text-green-500"
                  @click.stop="handleAdd(dish)"
                />
              </view>
            </view>
          </view>

          <template #right>
            <view class="h-full flex">
              <view
                class="h-full w-[140rpx] flex items-center justify-center bg-orange-500 text-[28rpx] text-white"
                @click.stop="handleEdit(dish)"
              >
                编辑
              </view>
              <view
                class="h-full w-[140rpx] flex items-center justify-center bg-red-500 text-[28rpx] text-white"
                @click.stop="handleDelete(dish)"
              >
                删除
              </view>
            </view>
          </template>
        </wd-swipe-action>
      </view>
    </scroll-view>
  </view>
</template>

<style scoped lang="scss">
:deep(.wd-search) {
  background: transparent !important;
  padding: 0 !important;
}
</style>
