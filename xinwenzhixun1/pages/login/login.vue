<template>
  <view class="login-page">
    <!-- 背景装饰 -->
    <view class="background-shape shape-one"></view>
    <view class="background-shape shape-two"></view>

    <!-- 登录主体 -->
    <view class="login-shell">
      <!-- Logo 和标题区域 -->
      <view class="header">
        <image class="logo" src="/static/logo.png" />
        <text class="app-name">今日要闻·资讯管理</text>
        <text class="app-title">新闻资讯</text>
        <text class="app-subtitle">登录后查看推荐资讯，收藏和个人中心</text>
      </view>

      <!-- 登录表单卡片 -->
      <view class="form-card">
        <view class="form-title">
          <text class="form-heading">欢迎回来</text>
          <text class="form-desc">使用测试账号继续访问</text>
        </view>

        <!-- 账号输入框 -->
        <view class="input-group" :class="{ active: focusedField === 'username' }">
          <text class="input-label">账号</text>
          <input
            class="input"
            v-model="username"
            type="text"
            placeholder="请输入账号"
            @focus="focusedField = 'username'"
            @blur="focusedField = ''"
          />
        </view>

        <!-- 密码输入框 -->
        <view class="input-group" :class="{ active: focusedField === 'password' }">
          <text class="input-label">密码</text>
          <input
            class="input"
            v-model="password"
            type="password"
            placeholder="请输入密码"
            @focus="focusedField = 'password'"
            @blur="focusedField = ''"
          />
        </view>

        <!-- 错误提示 -->
        <text v-if="errorMessage" class="error-text">{{ errorMessage }}</text>

        <!-- 登录按钮 -->
        <button
          class="btn-login"
          :disabled="!canSubmit"
          @click="handleLogin"
        >
          登录
        </button>

        <!-- 测试账号提示 -->
        <text class="tip-text">测试账号: admin / 123456</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      username: "",
      password: "",
      // 当前聚焦字段，用于切换输入框状态
      focusedField: "",
      // 表单内的错误提示
      errorMessage: ""
    };
  },
  computed: {
    // 控制按钮是否可点击（必须放在computed里）
    canSubmit() {
      const user = this.username.trim();
      const pwd = this.password.trim();
      return !!user && !!pwd;
    }
  },
  methods: {
    handleLogin() {
      // 校验输入，不满足条件直接返回
      if (!this.canSubmit) return;

      // 测试账号校验
      if (
        this.username.trim() === "admin" &&
        this.password.trim() === "123456"
      ) {
        // 存储用户信息并跳转首页
        uni.setStorageSync("username", this.username.trim());
        uni.reLaunch({ url: "/pages/index/index" });
      } else {
        // 账号错误提示
        this.errorMessage = "账号或密码错误";
        uni.showToast({
          title: "登录失败，账户错误",
          icon: "none"
        });
      }
    }
  }
};
</script>

<style scoped>
/* 页面整体样式 */
.login-page {
  min-height: 100vh;
  background: radial-gradient(circle at top left, #e0edff, #ffffff);
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40rpx;
  box-sizing: border-box;
}

/* 背景装饰圆 */
.background-shape {
  position: absolute;
  border-radius: 50%;
  opacity: 0.6;
}
.shape-one {
  width: 200rpx;
  height: 200rpx;
  background: #e6f0ff;
  top: 10%;
  right: 15%;
}
.shape-two {
  width: 150rpx;
  height: 150rpx;
  background: #ffe6cc;
  bottom: 15%;
  left: 10%;
}

/* 主体容器 */
.login-shell {
  width: 100%;
  max-width: 600rpx;
  position: relative;
  z-index: 1;
}

/* Logo和标题区域 */
.header {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 40rpx;
}
.logo {
  width: 80rpx;
  height: 80rpx;
  margin-bottom: 20rpx;
}
.app-name {
  font-size: 24rpx;
  color: #666;
  margin-bottom: 10rpx;
}
.app-title {
  font-size: 36rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 10rpx;
}
.app-subtitle {
  font-size: 24rpx;
  color: #666;
  text-align: center;
}

/* 登录表单卡片 */
.form-card {
  background: #ffffff;
  border-radius: 16rpx;
  padding: 40rpx;
  box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
}

.form-title {
  margin-bottom: 30rpx;
}
.form-heading {
  display: block;
  font-size: 30rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 10rpx;
}
.form-desc {
  font-size: 24rpx;
  color: #666;
}

/* 输入框组 */
.input-group {
  margin-bottom: 24rpx;
  border-radius: 12rpx;
  background: #f8f9fa;
  padding: 20rpx;
  border: 2rpx solid transparent;
  transition: border-color 0.3s;
}
.input-group.active {
  border-color: #007aff;
}
.input-label {
  display: block;
  font-size: 24rpx;
  color: #666;
  margin-bottom: 10rpx;
}
.input {
  width: 100%;
  font-size: 28rpx;
  color: #333;
  background: transparent;
  border: none;
  outline: none;
}

/* 错误提示 */
.error-text {
  display: block;
  color: #ff4d4f;
  font-size: 24rpx;
  margin-bottom: 20rpx;
}

/* 登录按钮 */
.btn-login {
  width: 100%;
  height: 88rpx;
  line-height: 88rpx;
  text-align: center;
  background: #ccc;
  color: #fff;
  border-radius: 12rpx;
  font-size: 30rpx;
  border: none;
  transition: background 0.3s;
}
.btn-login:not([disabled]) {
  background: #007aff;
}
.btn-login[disabled] {
  background: #ccc;
  color: #fff;
}

/* 测试账号提示 */
.tip-text {
  display: block;
  text-align: center;
  font-size: 22rpx;
  color: #999;
  margin-top: 20rpx;
}
</style>