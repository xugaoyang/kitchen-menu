<script lang="ts" setup>
definePage({
  style: {
    navigationStyle: 'default',
    navigationBarTitleText: '菜品添加',
  },
})

// 表单数据
const formData = ref({
  name: '锅包肉',
  image: [],
  category: '家常菜',
})

// 分类列表（可以从 store 或 API 获取）
const categories = ref([
  '家常菜',
  '特色菜',
  '汤羹',
  '凉菜',
  '主食',
])

// 是否显示分类选择器
const showCategoryPicker = ref(false)

// 表单引用
const formRef = ref()

// 选择图片
function handleChooseImage() {
  uni.chooseImage({
    count: 1,
    sizeType: ['compressed'],
    sourceType: ['album', 'camera'],
    success: (res) => {
      // #ifdef MP-WEIXIN
      formData.value.image = res.tempFiles[0].tempFilePath
      // #endif
      // #ifndef MP-WEIXIN
      formData.value.image = [res.tempFilePaths[0]]
      // #endif
    },
    fail: (err) => {
      console.error('选择图片失败:', err)
      uni.showToast({
        title: '选择图片失败',
        icon: 'none',
      })
    },
  })
}

// 选择分类
function handleSelectCategory(category: string) {
  formData.value.category = category
  showCategoryPicker.value = false
}

// 保存
function handleSave() {
  if (!formData.value.name.trim()) {
    uni.showToast({
      title: '请输入菜品名称',
      icon: 'none',
    })
    return
  }

  if (!formData.value.image) {
    uni.showToast({
      title: '请选择菜品图片',
      icon: 'none',
    })
    return
  }

  if (!formData.value.category) {
    uni.showToast({
      title: '请选择分类',
      icon: 'none',
    })
    return
  }

  // 这里可以调用 API 保存菜品
  console.log('保存菜品:', formData.value)
  uni.showToast({
    title: '保存成功',
    icon: 'success',
  })

  // 可以返回上一页
  setTimeout(() => {
    uni.navigateBack()
  }, 1500)
}

function handleMoreClick() {
  console.log('点击更多')
}

function handleTargetClick() {
  console.log('点击目标')
}
</script>

<template>
  <view class="min-h-screen bg-white">
    <!-- 表单内容 -->
    <view class="pt-safe" style="padding-top: calc(env(safe-area-inset-top) + 100rpx);">
      <wd-form ref="formRef" :model="formData">
        <wd-cell-group custom-class="group" title="菜品信息" border>
          <wd-input
            v-model="formData.name" label="名称" prop="name" label-width="100rpx" placeholder="请输入菜品名称"
            border="false"
          />
          <wd-picker
            v-model="formData.category" label="分类" placeholder="请选择分类" label-width="100rpx" prop="category"
            :columns="categories"
          />
          <wd-cell title="菜品图片" title-width="100rpx" prop="image">
            <wd-upload
              :file-list="formData.image" action="https://ftf.jd.com/api/uploadImg"
              @change="handleChooseImage"
            />
          </wd-cell>
        </wd-cell-group>
      </wd-form>
    </view>

    <!-- 分类选择器 -->
    <view
      v-if="showCategoryPicker" class="fixed inset-0 z-50 flex items-end bg-black bg-opacity-50"
      @click="showCategoryPicker = false"
    >
      <view class="w-full rounded-t-3xl bg-white" @click.stop>
        <view class="px-[32rpx] py-[24rpx] text-center text-[32rpx] text-gray-900 font-medium">
          选择分类
        </view>
        <view class="max-h-[600rpx] overflow-y-auto">
          <view
            v-for="category in categories" :key="category"
            class="flex items-center border-b border-gray-100 px-[32rpx] py-[32rpx]"
            @click="handleSelectCategory(category)"
          >
            <text class="flex-1 text-[28rpx] text-gray-900">{{ category }}</text>
            <view v-if="formData.category === category" class="i-carbon-checkmark text-[32rpx] text-green-500" />
          </view>
        </view>
      </view>
    </view>

    <!-- 保存按钮 -->
    <view
      class="fixed bottom-0 left-0 right-0 px-[32rpx] pb-safe"
      style="padding-bottom: calc(env(safe-area-inset-bottom) + 32rpx); padding-top: 32rpx; background: white;"
    >
      <view
        class="flex items-center justify-center rounded-lg py-[24rpx] text-white"
        style="background: linear-gradient(135deg, #4ade80 0%, #22c55e 100%);" @click="handleSave"
      >
        <text class="text-[32rpx] font-medium">保存</text>
      </view>
    </view>

    <!-- 底部占位，避免内容被保存按钮遮挡 -->
    <view style="height: 120rpx;" />
  </view>
</template>
