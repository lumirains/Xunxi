<script setup lang="ts">
// 侧栏分组导航 = 架构分层可视化（phase9-plan §2）：表达感情的心 / 系统。
// 2026-12 Stitch 重设计：柔和纸感侧栏 + 极简线性图标 + 温润琥珀激活胶囊。
interface NavItem {
  title: string
  to: string
  icon: 'sessions' | 'chat' | 'mood' | 'cards' | 'events' | 'usage' | 'settings'
}
interface NavGroup {
  name: string
  items: NavItem[]
}

const groups: NavGroup[] = [
  {
    name: '表达感情的心',
    items: [
      { title: '会话', to: '/', icon: 'sessions' },
      { title: '对话', to: '/chat', icon: 'chat' },
      { title: '心绪', to: '/mood', icon: 'mood' },
      { title: '记忆', to: '/cards', icon: 'cards' },
      { title: '事件流', to: '/events', icon: 'events' },
      { title: '用量', to: '/usage', icon: 'usage' },
    ],
  },
  {
    name: '系统',
    items: [
      { title: '设置', to: '/settings', icon: 'settings' },
    ],
  },
]
</script>

<template>
  <aside class="sidenav">
    <section v-for="g in groups" :key="g.name" class="nav-group">
      <p class="group-label">{{ g.name }}</p>
      <div class="nav-list">
        <RouterLink
          v-for="item in g.items"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          exact-active-class="is-current"
        >
          <svg class="nav-ico" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <template v-if="item.icon === 'sessions'">
              <rect x="3" y="5" width="18" height="14" rx="3" />
              <path d="M7 9h10M7 13h6" />
            </template>
            <template v-else-if="item.icon === 'chat'">
              <path d="M21 12a8 8 0 0 1-8 8H5l-2 2 1-4.5A8 8 0 1 1 21 12z" />
            </template>
            <template v-else-if="item.icon === 'mood'">
              <circle cx="12" cy="12" r="9" />
              <path d="M8.5 14.5c1 1.3 2.2 2 3.5 2s2.5-.7 3.5-2" />
              <circle cx="9" cy="10" r="0.8" fill="currentColor" stroke="none" />
              <circle cx="15" cy="10" r="0.8" fill="currentColor" stroke="none" />
            </template>
            <template v-else-if="item.icon === 'cards'">
              <path d="M4 5.5A2.5 2.5 0 0 1 6.5 3H20v16H6.5A2.5 2.5 0 0 0 4 21.5z" />
              <path d="M4 18.5V5.5" />
              <path d="M8.5 8h7M8.5 12h5" />
            </template>
            <template v-else-if="item.icon === 'events'">
              <path d="M4 12h4l2.5-6 3 12L16 12h4" />
            </template>
            <template v-else-if="item.icon === 'usage'">
              <path d="M6 4h12M6 20h12M8 4v4a4 4 0 0 0 8 0V4M8 20v-4a4 4 0 0 1 8 0v4" />
            </template>
            <template v-else>
              <circle cx="12" cy="12" r="3" />
              <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z" />
            </template>
          </svg>
          <span class="nav-label">{{ item.title }}</span>
          <span class="nav-dot" aria-hidden="true"></span>
        </RouterLink>
      </div>
    </section>
  </aside>
</template>

<style scoped>
.sidenav {
  display: flex;
  flex-direction: column;
  padding: var(--space-3) 14px;
  border-right: 1px solid var(--line);
  background: var(--paper-soft);
  overflow: auto;
}

.nav-group + .nav-group {
  margin-top: auto;
  padding-top: var(--space-2);
  border-top: 1px solid var(--line);
}

.group-label {
  margin: 0 0 10px;
  padding: 0 10px;
  color: var(--mist-3);
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.16em;
}

.nav-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 9px 12px;
  border-radius: 13px;
  border: 1px solid transparent;
  color: var(--ink-2);
  font-size: 13.5px;
  line-height: 1.4;
  transition: color 0.16s ease, background-color 0.16s ease, border-color 0.16s ease, box-shadow 0.16s ease;
}

.nav-item:hover {
  color: var(--ink);
  background: color-mix(in srgb, var(--card) 55%, transparent);
}

.nav-ico {
  width: 16px;
  height: 16px;
  flex: none;
  opacity: 0.78;
  transition: color 0.16s ease, opacity 0.16s ease;
}

.nav-label {
  flex: 1;
  min-width: 0;
}

.nav-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--accent);
  opacity: 0;
  transform: scale(0.6);
  transition: opacity 0.16s ease, transform 0.16s ease;
}

/* 当前项：暖纸高亮胶囊 + 琥珀图标与微光点 */
.nav-item.is-current {
  color: var(--ink-strong);
  font-weight: 500;
  background: var(--card);
  border-color: var(--line);
  box-shadow: 0 2px 10px -4px rgba(92, 70, 44, 0.14);
}

.nav-item.is-current .nav-ico {
  color: var(--accent);
  opacity: 1;
}

.nav-item.is-current .nav-dot {
  opacity: 1;
  transform: scale(1);
}
</style>
