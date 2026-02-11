<script lang="ts" setup>
import { useUserStore } from '@/store/user'

definePage({
  style: {
    navigationStyle: 'custom',
    navigationBarTitleText: '我的',
  },
})

const userStore = useUserStore()

// 菜单项数据
const menuItems = [
  {
    id: 1,
    icon: 'i-carbon-menu',
    name: '分类设置',
    path: '/pages/category/settings',
    bgGradient: 'linear-gradient(135deg, #ff9a56 0%, #ff6b6b 100%)',
    iconColor: 'text-white',
  },
  {
    id: 2,
    icon: 'i-carbon-add',
    name: '菜品添加',
    path: '/pages/dish/add',
    bgGradient: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)',
    iconColor: 'text-white',
  },
]

// 默认用户信息
const userInfo = computed(() => ({
  nickname: userStore.userInfo.nickname || '一见你就笑',
  avatar: userStore.userInfo.avatar || 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=200&h=200&fit=crop',
}))

function handleMenuClick(item: typeof menuItems[0]) {
  console.log('点击菜单:', item.name)
  if (item.path) {
    uni.navigateTo({ url: item.path })
  }
}

function handleSettingsClick() {
  console.log('点击设置')
}

function handleTargetClick() {
  console.log('点击目标')
}
</script>

<template>
  <view class="min-h-screen bg-white">
    <!-- 用户资料部分 -->
    <view class="px-[32rpx] pt-safe" style="padding-top: calc(env(safe-area-inset-top) + 44rpx); padding-bottom: 48rpx;">
      <view class="flex items-center">
        <!-- 头像 -->
        <view class="relative mr-[24rpx]">
          <image
            :src="userInfo.avatar"
            mode="aspectFill"
            class="h-[112rpx] w-[112rpx] rounded-lg"
          />
        </view>
        <!-- 用户名 -->
        <view class="flex-1">
          <text class="text-[32rpx] text-gray-900 font-medium">{{ userInfo.nickname }}</text>
        </view>
        <!-- 右侧图标 -->
        <view class="flex items-center gap-[32rpx]">
          <view class="i-carbon-settings text-[40rpx] text-gray-600" @click="handleSettingsClick" />
        </view>
      </view>
    </view>

    <!-- 菜单列表 -->
    <view class="px-[32rpx]">
      <view
        v-for="item in menuItems"
        :key="item.id"
        class="flex items-center border-b border-gray-100 py-[32rpx]"
        @click="handleMenuClick(item)"
      >
        <!-- 图标 -->
        <view class="mr-[24rpx]">
          <view
            class="flex items-center justify-center rounded-lg"
            :style="`width: 64rpx; height: 64rpx; background: ${item.bgGradient};`"
          >
            <view :class="[item.icon, item.iconColor]" class="text-[40rpx]" />
          </view>
        </view>
        <!-- 文字 -->
        <view class="flex-1">
          <text class="text-[28rpx] text-gray-900">{{ item.name }}</text>
        </view>
        <!-- 右箭头 -->
        <view class="i-carbon-chevron-right text-[32rpx] text-gray-400" />
      </view>
    </view>
  </view>
</template>
