<template>
  <view class="help-container">
    <!-- 顶部用户信息卡片 -->
    <view class="user-card">
      <view class="avatar-box">
        <image class="avatar" src="/static/images/avatar.png" mode="aspectFill" />
      </view>

      <view class="user-info">
        <view class="identity-row">
          <text class="label">我的身份：</text>
          <view class="tag-group">
            <view class="tag tag-active">固定邻小帮</view>
            <view class="tag">临时邻小帮</view>
          </view>
        </view>

        <view class="community-row">
          <view class="community-tag">金榜园社区</view>
          <text class="name">李小邦</text>
          <text class="points">积分：<text class="points-value">8800</text></text>
        </view>
      </view>
    </view>

    <!-- 公告栏 -->
    <view class="notice-section">
      <view class="notice-header">
        <text class="notice-title">公告栏</text>
      </view>

      <view class="notice-content">
        <view class="notice-label">
          <text class="label-text">最新通知：</text>
          <view class="view-all" @tap="handleViewAllNotice">
            <text class="view-all-text">查看全部</text>
            <text class="arrow">></text>
          </view>
        </view>

        <swiper
            class="notice-swiper"
            :indicator-dots="true"
            :autoplay="true"
            :interval="4000"
            :circular="true"
            indicator-color="rgba(0,0,0,0.2)"
            indicator-active-color="#2563eb"
            vertical
        >
          <swiper-item v-for="(notice, index) in noticeList" :key="index">
            <view class="notice-item" @tap="handleNoticeClick(notice)">
              <text class="notice-text">{{ notice.title }}</text>
              <view class="notice-meta">
                <view class="meta-item">
                  <image class="meta-icon" src="/static/icons/clock.png" mode="aspectFit" />
                  <text class="meta-text">{{ notice.date }}</text>
                </view>
                <view class="meta-item">
                  <image class="meta-icon" src="/static/icons/eye.png" mode="aspectFit" />
                  <text class="meta-text">{{ notice.views }}人已阅</text>
                </view>
              </view>
            </view>
          </swiper-item>
        </swiper>
      </view>
    </view>

    <!-- 功能模块网格 -->
    <view class="function-grid">
      <view
          class="function-item"
          v-for="(item, index) in functionList"
          :key="index"
          @tap="handleFunctionClick(item)"
      >
        <view class="function-card">
          <image class="function-icon" :src="item.icon" mode="aspectFit" />
          <text class="function-name">{{ item.name }}</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 公告列表
const noticeList = ref([
  {
    id: 1,
    title: '【活动通知】2025-10-29 "重阳敬老传美德，社区治理齐参与"——社区重阳节志愿服务与治理恳谈活动',
    date: '09-26',
    views: 491
  },
  {
    id: 2,
    title: '【温馨提示】关于开展社区环境卫生整治活动的通知',
    date: '09-25',
    views: 328
  },
  {
    id: 3,
    title: '【志愿招募】社区文明宣传志愿者招募中',
    date: '09-24',
    views: 256
  }
])

// 功能模块列表
const functionList = ref([
  { id: 1, name: '每日打卡', icon: '/static/help/icon1.png', path: '/pages/help/checkin' },
  { id: 2, name: '一刻钟圈', icon: '/static/help/icon2.png', path: '/pages/help/circle' },
  { id: 3, name: '任务中心', icon: '/static/help/icon3.png', path: '/pages/help/task' },
  { id: 4, name: '社区活动', icon: '/static/help/icon4.png', path: '/pages/help/activity' },
  { id: 5, name: '培训报名', icon: '/static/help/icon5.png', path: '/pages/help/training' },
  { id: 6, name: '积分商城', icon: '/static/help/icon6.png', path: '/pages/help/shop' },
  { id: 7, name: '积分排行', icon: '/static/help/icon7.png', path: '/pages/help/rank' },
  { id: 8, name: '积分规则', icon: '/static/help/icon8.png', path: '/pages/help/rules' },
  { id: 9, name: '帮帮团', icon: '/static/help/icon9.png', path: '/pages/help/group' }
])

// 查看全部公告
const handleViewAllNotice = () => {
  uni.navigateTo({
    url: '/pages/help/notice-list'
  })
}

// 点击公告
const handleNoticeClick = (notice: any) => {
  uni.navigateTo({
    url: `/pages/help/notice-detail?id=${notice.id}`
  })
}

// 点击功能模块
const handleFunctionClick = (item: any) => {
  uni.navigateTo({
    url: item.path
  })
}
</script>

<style lang="scss" scoped>
.help-container {
  min-height: 100vh;
  background: linear-gradient(to bottom, #dbeafe, #f0f9ff);
  padding-bottom: 40rpx;
}

/* 用户信息卡片 */
.user-card {
  background: linear-gradient(135deg, rgba(255,255,255,0.95), rgba(255,255,255,0.85));
  margin: 32rpx;
  padding: 32rpx;
  border-radius: 32rpx;
  display: flex;
  gap: 24rpx;
  box-shadow: 0 8rpx 24rpx rgba(59, 130, 246, 0.15);
  backdrop-filter: blur(10rpx);
}

.avatar-box {
  width: 120rpx;
  height: 120rpx;
  border-radius: 50%;
  overflow: hidden;
  border: 6rpx solid #ffffff;
  box-shadow: 0 4rpx 12rpx rgba(59, 130, 246, 0.2);
  flex-shrink: 0;
}

.avatar {
  width: 100%;
  height: 100%;
}

.user-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.identity-row {
  display: flex;
  align-items: center;
  gap: 16rpx;
}

.label {
  font-size: 26rpx;
  color: #374151;
}

.tag-group {
  display: flex;
  gap: 16rpx;
}

.tag {
  padding: 8rpx 24rpx;
  border-radius: 32rpx;
  font-size: 24rpx;
  color: #6b7280;
  background: #f3f4f6;
  border: 2rpx solid #e5e7eb;
}

.tag-active {
  background: #1e40af;
  color: #ffffff;
  border-color: #1e40af;
  font-weight: 500;
}

.community-row {
  display: flex;
  align-items: center;
  gap: 16rpx;
  flex-wrap: wrap;
}

.community-tag {
  background: linear-gradient(135deg, #fef3c7, #fde68a);
  padding: 8rpx 20rpx;
  border-radius: 8rpx;
  font-size: 24rpx;
  color: #92400e;
  font-weight: 500;
}

.name {
  font-size: 26rpx;
  color: #374151;
  font-weight: 500;
}

.points {
  font-size: 24rpx;
  color: #6b7280;
  margin-left: auto;
}

.points-value {
  color: #ea580c;
  font-size: 28rpx;
  font-weight: bold;
}

/* 公告栏 */
.notice-section {
  margin: 0 32rpx 48rpx;
  border-radius: 32rpx;
  overflow: hidden;
  box-shadow: 0 8rpx 24rpx rgba(59, 130, 246, 0.15);
}

.notice-header {
  background: linear-gradient(135deg, #2563eb, #3b82f6);
  padding: 32rpx;
  text-align: center;
}

.notice-title {
  font-size: 36rpx;
  color: #ffffff;
  font-weight: bold;
  letter-spacing: 4rpx;
}

.notice-content {
  background: #ffffff;
  padding: 32rpx;
}

.notice-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24rpx;
}

.label-text {
  font-size: 28rpx;
  font-weight: bold;
  color: #1f2937;
}

.view-all {
  display: flex;
  align-items: center;
  gap: 8rpx;
}

.view-all-text {
  font-size: 24rpx;
  color: #6b7280;
}

.arrow {
  font-size: 24rpx;
  color: #6b7280;
}

.notice-swiper {
  height: 180rpx;
}

.notice-item {
  padding: 16rpx 0;
}

.notice-text {
  font-size: 26rpx;
  color: #1f2937;
  line-height: 1.6;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
  margin-bottom: 16rpx;
}

.notice-meta {
  display: flex;
  gap: 32rpx;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 8rpx;
}

.meta-icon {
  width: 28rpx;
  height: 28rpx;
}

.meta-text {
  font-size: 22rpx;
  color: #9ca3af;
}

/* 功能模块网格 */
.function-grid {
  padding: 0 32rpx;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32rpx;
}

.function-item {
  aspect-ratio: 1;
}

.function-card {
  height: 100%;
  background: linear-gradient(135deg, rgba(255,255,255,0.95), rgba(255,255,255,0.85));
  border-radius: 32rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16rpx;
  box-shadow: 0 4rpx 12rpx rgba(59, 130, 246, 0.1);
  backdrop-filter: blur(10rpx);
  border: 2rpx solid rgba(255,255,255,0.8);
  transition: all 0.3s;
}

.function-icon {
  width: 96rpx;
  height: 96rpx;
}

.function-name {
  font-size: 26rpx;
  color: #1f2937;
  font-weight: 500;
  text-align: center;
}
</style>
