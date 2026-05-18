<template>
  <div id="app">
    <a-layout style="min-height: 100vh">
      <a-layout-sider v-model="collapsed" collapsible>
        <div class="logo" />
        <a-menu theme="dark" :selected-keys="['1']" mode="inline">
          <a-menu-item key="1">
            <a-icon type="home" />
            <span>首页</span>
          </a-menu-item>
          <a-menu-item key="2">
            <a-icon type="setting" />
            <span>设置</span>
          </a-menu-item>
        </a-menu>
      </a-layout-sider>
      <a-layout>
        <a-layout-header style="background: #fff; padding: 0 16px">
          <h2>Vue 2.6 + Ant Design Vue</h2>
        </a-layout-header>
        <a-layout-content style="margin: 16px">
          <div style="padding: 24px; background: #fff; min-height: 360px">
            <a-button type="primary" @click="showMessage">
              点击问候
            </a-button>
            <p style="margin-top: 16px">{{ message }}</p>
          </div>
        </a-layout-content>
      </a-layout>
    </a-layout>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      collapsed: false,
      message: ''
    }
  },
  methods: {
    showMessage() {
      this.message = '你好，欢迎使用 Ant Design Vue！'
    }
  }
}
</script>

<style>
#app {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}
.logo {
  height: 32px;
  margin: 16px;
  background: rgba(255, 255, 255, 0.2);
}
</style>
