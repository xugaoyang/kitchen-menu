<script lang="ts" setup>
definePage({
  style: {
    navigationStyle: 'default',
    navigationBarTitleText: '分类设置',
  },
})

// 分类列表
const categories = ref([
  { id: 1, name: '家常菜', order: 1 },
  { id: 2, name: '特色菜', order: 2 },
  { id: 3, name: '汤羹', order: 3 },
  { id: 4, name: '凉菜', order: 4 },
  { id: 5, name: '主食', order: 5 },
])

// 输入框内容
const categoryName = ref('')

// 添加分类
function handleAddCategory() {
  if (!categoryName.value.trim()) {
    uni.showToast({
      title: '请输入分类名称',
      icon: 'none',
    })
    return
  }

  const newCategory = {
    id: Date.now(),
    name: categoryName.value.trim(),
    order: categories.value.length + 1,
  }

  categories.value.push(newCategory)
  categoryName.value = ''

  uni.showToast({
    title: '添加成功',
    icon: 'success',
  })
}

// 删除分类
function handleDeleteCategory(index: number) {
  uni.showModal({
    title: '提示',
    content: `确定要删除"${categories.value[index].name}"吗？`,
    success: (res) => {
      if (res.confirm) {
        categories.value.splice(index, 1)
        // 重新排序
        categories.value.forEach((item, idx) => {
          item.order = idx + 1
        })
        uni.showToast({
          title: '删除成功',
          icon: 'success',
        })
      }
    },
  })
}

// 上移
function handleMoveUp(index: number) {
  if (index === 0)
    return
  const temp = categories.value[index]
  categories.value[index] = categories.value[index - 1]
  categories.value[index - 1] = temp
  // 更新排序
  categories.value.forEach((item, idx) => {
    item.order = idx + 1
  })
}

// 下移
function handleMoveDown(index: number) {
  if (index === categories.value.length - 1)
    return
  const temp = categories.value[index]
  categories.value[index] = categories.value[index + 1]
  categories.value[index + 1] = temp
  // 更新排序
  categories.value.forEach((item, idx) => {
    item.order = idx + 1
  })
}

// 保存
function handleSave() {
  // 这里可以调用 API 保存分类数据
  console.log('保存分类:', categories.value)
  uni.showToast({
    title: '保存成功',
    icon: 'success',
  })
  // 可以返回上一页
  setTimeout(() => {
    uni.navigateBack()
  }, 1500)
}
</script>

<template>
  <view class="min-h-screen bg-white">
    <!-- 输入框和添加按钮 -->
    <view class="px-[32rpx] pt-safe" style="padding-top: calc(env(safe-area-inset-top) + 44rpx); padding-bottom: 32rpx;">
      <view class="flex items-center gap-[16rpx]">
        <input
          v-model="categoryName"
          type="text"
          placeholder="请输入分类名称"
          class="flex-1 border border-gray-200 rounded-lg bg-gray-50 px-[24rpx] py-[20rpx] text-[28rpx] outline-none"
          @confirm="handleAddCategory"
        >
        <view
          class="flex items-center justify-center rounded-lg px-[32rpx] py-[20rpx] text-white"
          style="background: linear-gradient(135deg, #ff9a56 0%, #ff6b6b 100%);"
          @click="handleAddCategory"
        >
          <text class="text-[28rpx] font-medium">添加分类</text>
        </view>
      </view>
    </view>

    <!-- 分类列表 -->
    <view class="px-[32rpx]">
      <view
        v-for="(category, index) in categories"
        :key="category.id"
        class="flex items-center border-b border-gray-100 py-[32rpx]"
      >
        <!-- 拖拽图标 -->
        <view class="mr-[24rpx]">
          <view class="i-carbon-drag-horizontal text-[40rpx] text-gray-400" />
        </view>
        <!-- 分类名称 -->
        <view class="flex-1">
          <text class="text-[28rpx] text-gray-900">{{ category.name }}</text>
        </view>
        <!-- 排序按钮 -->
        <view class="flex items-center gap-[16rpx]">
          <view
            v-if="index > 0"
            class="i-carbon-chevron-up text-[32rpx] text-gray-400"
            @click="handleMoveUp(index)"
          />
          <view
            v-if="index < categories.length - 1"
            class="i-carbon-chevron-down text-[32rpx] text-gray-400"
            @click="handleMoveDown(index)"
          />
        </view>
      </view>
    </view>

    <!-- 保存按钮 -->
    <view class="fixed bottom-0 left-0 right-0 z-50 px-[32rpx] pb-safe" style="padding-bottom: calc(env(safe-area-inset-bottom) + 32rpx); padding-top: 32rpx; background: white;">
      <view
        class="flex items-center justify-center rounded-lg py-[24rpx] text-white"
        style="background: linear-gradient(135deg, #4ade80 0%, #22c55e 100%);"
        @click="handleSave"
      >
        <text class="text-[32rpx] font-medium">保存</text>
      </view>
    </view>

    <!-- 底部占位，避免内容被保存按钮遮挡 -->
    <view style="height: 120rpx;" />
  </view>
</template>
