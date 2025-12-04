<template>
  <view class="container">
    <!-- 顶部导航栏 -->
    <view class="header">
      <view class="header-left">
        <image class="icon-location" src="/static/icons/location.png" mode="aspectFit" />
        <text class="location-text">社区定位</text>
      </view>
      <view class="header-right">
        <view class="points-box">
          <image class="icon-user" src="/static/icons/user.png" mode="aspectFit" />
          <text class="points-text">积分值：{{ points }}</text>
        </view>
        <view class="badge-box">
          <image class="icon-badge" src="/static/icons/badge.png" mode="aspectFit" />
        </view>
      </view>
    </view>

    <!-- 轮播图 -->
    <view class="banner-section">
      <swiper
          class="banner-swiper"
          :indicator-dots="true"
          :autoplay="true"
          :interval="3000"
          :circular="true"
          indicator-color="rgba(255,255,255,0.4)"
          indicator-active-color="#ffffff"
      >
        <swiper-item v-for="(banner, index) in banners" :key="index">
          <view class="banner-item">
            <view class="banner-content">
              <image class="banner-image" src="/static/images/game-controller.png" mode="aspectFit" />
              <view class="banner-text">
                <text class="banner-title">{{ banner.title }}</text>
                <text class="banner-subtitle">{{ banner.subtitle }}</text>
                <view class="banner-btn" @tap="handleBannerClick(banner)">
                  <text class="btn-text">立即报名</text>
                </view>
              </view>
            </view>
          </view>
        </swiper-item>
      </swiper>
    </view>

    <!-- 功能模块 -->
    <view class="function-section">
      <text class="section-title">功能模块</text>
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
            <view v-if="item.badge" class="function-badge"></view>
          </view>
        </view>
      </view>
    </view>

    <!-- 地图区域 -->
    <view class="map-section">
      <view class="map-card" @tap="handleMapClick">
        <view class="map-info">
          <view class="map-icon-box">
            <image class="map-icon" src="/static/icons/map-pin.png" mode="aspectFit" />
          </view>
          <view class="map-text">
            <text class="map-title">回龙观街道办事处</text>
            <text class="map-desc">点击查看社区地图详情</text>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 积分
const points = ref(1800)

// 轮播数据
const banners = ref([
  {
    title: '第二届回龙观街道"回+健身"',
    subtitle: '龙争虎斗电子竞技争霸赛',
    link: '/pages/activity/detail'
  }
])

// 功能模块数据
const functionList = ref([
  { name: '智慧地图', icon: '/static/icons/map.png', path: '/pages/map/index' },
  { name: '邻小帮', icon: '/static/icons/help.png', path: '/pages/help/index' },
  { name: '养老服务', icon: '/static/icons/elder.png', path: '/pages/elder/index' },
  { name: '重点企业', icon: '/static/icons/company.png', path: '/pages/company/index', badge: true },
  { name: '社会组织', icon: '/static/icons/organization.png', path: '/pages/organization/index' },
  { name: '文明创城', icon: '/static/icons/civilization.png', path: '/pages/civilization/index' },
  { name: '社区学院', icon: '/static/icons/education.png', path: '/pages/education/index' },
  { name: '全部分类', icon: '/static/icons/category.png', path: '/pages/category/index' }
])

// 点击轮播图
const handleBannerClick = (banner: any) => {
  uni.navigateTo({
    url: banner.link
  })
}

// 点击功能模块
const handleFunctionClick = (item: any) => {
  uni.navigateTo({
    url: item.path
  })
}

// 点击地图
const handleMapClick = () => {
  uni.navigateTo({
    url: '/pages/map/index'
  })
}
</script>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  background: linear-gradient(to bottom, #f3f4f6, #ffffff);
  padding-bottom: 20rpx;
}

/* 顶部导航 */
.header {
  background: linear-gradient(to right, #7c3aed, #6366f1);
  padding: 24rpx 32rpx;
  border-radius: 0 0 48rpx 48rpx;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4rpx 12rpx rgba(99, 102, 241, 0.3);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.icon-location {
  width: 40rpx;
  height: 40rpx;
}

.location-text {
  color: #ffffff;
  font-size: 28rpx;
  font-weight: 500;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 24rpx;
}

.points-box {
  display: flex;
  align-items: center;
  gap: 8rpx;
}

.icon-user {
  width: 32rpx;
  height: 32rpx;
}

.points-text {
  color: #ffffff;
  font-size: 24rpx;
}

.badge-box {
  background: #fbbf24;
  padding: 16rpx;
  border-radius: 16rpx;
}

.icon-badge {
  width: 40rpx;
  height: 40rpx;
}

/* 轮播图 */
.banner-section {
  margin: 48rpx 32rpx;
}

.banner-swiper {
  height: 360rpx;
  border-radius: 32rpx;
  overflow: hidden;
}

.banner-item {
  height: 100%;
  background: linear-gradient(135deg, #7c3aed, #3b82f6);
  border-radius: 32rpx;
  box-shadow: 0 8rpx 24rpx rgba(99, 102, 241, 0.4);
}

.banner-content {
  height: 100%;
  display: flex;
  align-items: center;
  padding: 48rpx;
}

.banner-image {
  width: 200rpx;
  height: 200rpx;
  flex-shrink: 0;
}

.banner-text {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 16rpx;
  margin-left: 24rpx;
}

.banner-title {
  color: #ffffff;
  font-size: 32rpx;
  font-weight: bold;
  line-height: 1.4;
}

.banner-subtitle {
  color: rgba(255, 255, 255, 0.9);
  font-size: 26rpx;
}

.banner-btn {
  background: linear-gradient(to right, #fbbf24, #f59e0b);
  padding: 16rpx 48rpx;
  border-radius: 48rpx;
  align-self: flex-start;
  margin-top: 16rpx;
  box-shadow: 0 4rpx 12rpx rgba(251, 191, 36, 0.4);
}

.btn-text {
  color: #7c3aed;
  font-size: 28rpx;
  font-weight: bold;
}

/* 功能模块 */
.function-section {
  padding: 0 32rpx;
  margin-bottom: 48rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #1f2937;
  margin-bottom: 32rpx;
  display: block;
}

.function-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24rpx;
}

.function-item {
  position: relative;
}

.function-card {
  background: linear-gradient(135deg, #7c3aed, #6366f1);
  border-radius: 32rpx;
  padding: 32rpx 16rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  box-shadow: 0 4rpx 12rpx rgba(99, 102, 241, 0.3);
  transition: all 0.3s;
}

.function-icon {
  width: 64rpx;
  height: 64rpx;
  margin-bottom: 16rpx;
}

.function-name {
  color: #ffffff;
  font-size: 22rpx;
  text-align: center;
  line-height: 1.4;
  font-weight: 500;
}

.function-badge {
  position: absolute;
  top: -8rpx;
  right: -8rpx;
  width: 32rpx;
  height: 32rpx;
  background: #fbbf24;
  border-radius: 50%;
  border: 4rpx solid #ffffff;
}

/* 地图区域 */
.map-section {
  padding: 0 32rpx;
  margin-bottom: 48rpx;
}

.map-card {
  background: linear-gradient(135deg, #ede9fe, #ddd6fe);
  border-radius: 32rpx;
  padding: 32rpx;
  box-shadow: 0 4rpx 12rpx rgba(139, 92, 246, 0.2);
}

.map-info {
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10rpx);
  border-radius: 24rpx;
  padding: 24rpx;
  display: flex;
  align-items: center;
  gap: 24rpx;
}

.map-icon-box {
  background: #fbbf24;
  padding: 16rpx;
  border-radius: 50%;
}

.map-icon {
  width: 48rpx;
  height: 48rpx;
}

.map-text {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.map-title {
  font-size: 28rpx;
  font-weight: 500;
  color: #1f2937;
}

.map-desc {
  font-size: 24rpx;
  color: #6b7280;
}
</style>
