<template>
  <div class="app-layout">
    <!-- Sidebar -->
    <aside class="sidebar" :class="{ collapsed: sidebarCollapsed }">
      <div class="sidebar-header">
        <div class="sidebar-brand">
          <h1 class="sidebar-logo">{{ t('nav.companyName') }}</h1>
          <span class="sidebar-subtitle" v-show="!sidebarCollapsed">{{ t('nav.subtitle') }}</span>
        </div>
        <button class="sidebar-toggle" @click="sidebarCollapsed = !sidebarCollapsed" :title="sidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'">
          <!-- Chevron left, rotates 180deg when collapsed -->
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg" class="toggle-icon" :class="{ rotated: sidebarCollapsed }">
            <path d="M10 12L6 8L10 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>

      <nav class="sidebar-nav">
        <router-link
          v-for="link in navLinks"
          :key="link.path"
          :to="link.path"
          :class="['nav-item', { active: $route.path === link.path }]"
          :title="sidebarCollapsed ? link.label : ''"
        >
          <span class="nav-icon" v-html="link.icon"></span>
          <span class="nav-label" v-show="!sidebarCollapsed">{{ link.label }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <!-- Main area -->
    <div class="main-area" :class="{ 'sidebar-collapsed': sidebarCollapsed }">
      <header class="top-bar">
        <FilterBar />
      </header>

      <main class="content-area">
        <router-view />
      </main>
    </div>

    <!-- Modals at root level -->
    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, computed } from 'vue'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])
    const sidebarCollapsed = ref(false)

    // Nav links with inline SVG icons (20x20, stroke-based, 1.5px, currentColor)
    const navLinks = computed(() => [
      {
        path: '/',
        label: t('nav.overview'),
        icon: '<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="2" y="2" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.5"/><rect x="11" y="2" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.5"/><rect x="2" y="11" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.5"/><rect x="11" y="11" width="7" height="7" rx="1.5" stroke="currentColor" stroke-width="1.5"/></svg>'
      },
      {
        path: '/inventory',
        label: t('nav.inventory'),
        icon: '<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2.5 7L10 3L17.5 7L10 11L2.5 7Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M2.5 7V13L10 17V11" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M17.5 7V13L10 17V11" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/></svg>'
      },
      {
        path: '/orders',
        label: t('nav.orders'),
        icon: '<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7 2H5C3.89543 2 3 2.89543 3 4V16C3 17.1046 3.89543 18 5 18H15C16.1046 18 17 17.1046 17 16V4C17 2.89543 16.1046 2 15 2H13" stroke="currentColor" stroke-width="1.5"/><rect x="7" y="1" width="6" height="3" rx="1" stroke="currentColor" stroke-width="1.5"/><path d="M7 10H13M7 13H11" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>'
      },
      {
        path: '/spending',
        label: t('nav.finance'),
        icon: '<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="10" cy="10" r="8" stroke="currentColor" stroke-width="1.5"/><path d="M10 5V15M12.5 7.5C12.5 7.5 12 6.5 10 6.5C8 6.5 7 7.5 7 8.5C7 9.5 8 10.5 10 10.5C12 10.5 13 11.5 13 12.5C13 13.5 12 14.5 10 14.5C8 14.5 7.5 13.5 7.5 13.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>'
      },
      {
        path: '/demand',
        label: t('nav.demandForecast'),
        icon: '<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 14L7.5 9.5L10.5 12.5L17 6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M13 6H17V10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>'
      },
      {
        path: '/restocking',
        label: 'Restocking',
        icon: '<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.5 3.5C16.5 5 17.5 7.5 17 10.5C16.5 13.5 14 16 11 17" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M5.5 16.5C3.5 15 2.5 12.5 3 9.5C3.5 6.5 6 4 9 3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M9 1L9 5L5 3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M11 19L11 15L15 17" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>'
      },
      {
        path: '/reports',
        label: 'Reports',
        icon: '<svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 17V10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M7 17V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M11 17V11" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M15 17V4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>'
      },
    ])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(loadTasks)

    return {
      t,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask,
      sidebarCollapsed,
      navLinks
    }
  }
}
</script>

<style>
:root {
  /* Sidebar - Branded Blue */
  --sidebar-width: 240px;
  --sidebar-collapsed-width: 60px;
  --sidebar-bg: #1e3a5f;
  --sidebar-text: #93c5fd;
  --sidebar-text-hover: #bfdbfe;
  --sidebar-active-bg: rgba(255, 255, 255, 0.15);
  --sidebar-active-text: #ffffff;
  --sidebar-border: rgba(255, 255, 255, 0.1);

  /* Top bar */
  --topbar-height: 56px;
  --topbar-bg: #ffffff;
  --topbar-border: #e2e8f0;

  /* Content area */
  --content-bg: #f8fafc;
  --content-padding: 1.5rem;
  --content-max-width: 1400px;

  /* Cards */
  --card-bg: #ffffff;
  --card-border: #e2e8f0;
  --card-radius: 10px;
  --card-padding: 1.25rem;
  --card-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);

  /* Typography */
  --font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #64748b;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 0.938rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;

  /* Spacing scale */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  /* Status colors */
  --color-success: #059669;
  --color-success-bg: #d1fae5;
  --color-warning: #ea580c;
  --color-warning-bg: #fed7aa;
  --color-danger: #dc2626;
  --color-danger-bg: #fecaca;
  --color-info: #2563eb;
  --color-info-bg: #dbeafe;

  /* Interactive */
  --color-primary: #3b82f6;
  --color-primary-hover: #2563eb;
  --color-primary-light: #eff6ff;
  --transition-fast: 0.15s ease;
  --transition-normal: 0.2s ease;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-family);
  background: var(--content-bg);
  color: var(--text-primary);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* ── App Layout ──────────────────────────────────────────── */
.app-layout {
  display: flex;
  min-height: 100vh;
}

/* ── Sidebar ─────────────────────────────────────────────── */
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  bottom: 0;
  width: var(--sidebar-width);
  background: var(--sidebar-bg);
  display: flex;
  flex-direction: column;
  z-index: 100;
  transition: width var(--transition-normal);
  overflow: hidden;
}

.sidebar.collapsed {
  width: var(--sidebar-collapsed-width);
}

/* Sidebar Header */
.sidebar-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  padding: 1.5rem;
  border-bottom: 1px solid var(--sidebar-border);
  flex-shrink: 0;
  min-height: 80px;
}

.sidebar-brand {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  min-width: 0;
}

.sidebar-logo {
  font-size: 1.25rem;
  font-weight: 700;
  color: #ffffff;
  white-space: nowrap;
  letter-spacing: -0.02em;
}

.sidebar-subtitle {
  font-size: var(--text-xs);
  color: var(--sidebar-text);
  margin-top: var(--space-1);
  white-space: nowrap;
}

/* Toggle button */
.sidebar-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border: none;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 6px;
  color: var(--sidebar-text);
  cursor: pointer;
  flex-shrink: 0;
  margin-top: 2px;
  transition: background var(--transition-fast), color var(--transition-fast);
}

.sidebar-toggle:hover {
  background: rgba(255, 255, 255, 0.15);
  color: #ffffff;
}

/* Chevron rotates when collapsed */
.toggle-icon {
  transition: transform var(--transition-normal);
}

.toggle-icon.rotated {
  transform: rotate(180deg);
}

/* When collapsed, center the header content */
.sidebar.collapsed .sidebar-header {
  justify-content: center;
  padding: 1.25rem 0;
}

.sidebar.collapsed .sidebar-brand {
  display: none;
}

/* Sidebar Nav */
.sidebar-nav {
  flex: 1;
  padding: var(--space-2) var(--space-3);
  overflow-y: auto;
  overflow-x: hidden;
}

.sidebar-nav::-webkit-scrollbar {
  width: 4px;
}

.sidebar-nav::-webkit-scrollbar-track {
  background: transparent;
}

.sidebar-nav::-webkit-scrollbar-thumb {
  background: var(--sidebar-border);
  border-radius: 2px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem var(--space-4);
  border-radius: 8px;
  color: var(--sidebar-text);
  text-decoration: none;
  font-size: var(--text-sm);
  font-weight: 500;
  transition: background var(--transition-fast), color var(--transition-fast);
  white-space: nowrap;
  margin-bottom: 2px;
}

.nav-item:hover {
  color: var(--sidebar-text-hover);
  background: rgba(255, 255, 255, 0.06);
}

.nav-item.active {
  color: var(--sidebar-active-text);
  background: var(--sidebar-active-bg);
}

.nav-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.nav-label {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Collapsed nav — center icons */
.sidebar.collapsed .nav-item {
  justify-content: center;
  padding: 0.625rem;
}

/* Sidebar Footer */
.sidebar-footer {
  margin-top: auto;
  padding: var(--space-4) 1.5rem;
  border-top: 1px solid var(--sidebar-border);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  flex-shrink: 0;
}

.sidebar.collapsed .sidebar-footer {
  padding: var(--space-4) var(--space-2);
  align-items: center;
}

/* ── Main Area ───────────────────────────────────────────── */
.main-area {
  margin-left: var(--sidebar-width);
  min-height: 100vh;
  background: var(--content-bg);
  transition: margin-left var(--transition-normal);
  display: flex;
  flex-direction: column;
  flex: 1;
}

.main-area.sidebar-collapsed {
  margin-left: var(--sidebar-collapsed-width);
}

/* Top Bar */
.top-bar {
  height: var(--topbar-height);
  background: var(--topbar-bg);
  border-bottom: 1px solid var(--topbar-border);
  display: flex;
  align-items: center;
  padding: 0 var(--content-padding);
  position: sticky;
  top: 0;
  z-index: 50;
}

/* Content Area */
.content-area {
  padding: var(--content-padding);
  max-width: var(--content-max-width);
  margin: 0 auto;
  width: 100%;
}

/* ── Global Component Styles ─────────────────────────────── */
.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: var(--text-2xl);
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--text-muted);
  font-size: var(--text-sm);
  margin-top: var(--space-1);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--space-5);
  margin-bottom: var(--space-6);
}

.stat-card {
  background: white;
  padding: var(--card-padding);
  border-radius: var(--card-radius);
  border: 1px solid var(--card-border);
  transition: all var(--transition-normal);
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.stat-label {
  color: #64748b;
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.625rem;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: var(--color-warning);
}

.stat-card.success .stat-value {
  color: var(--color-success);
}

.stat-card.danger .stat-value {
  color: var(--color-danger);
}

.stat-card.info .stat-value {
  color: var(--color-info);
}

.card {
  background: var(--card-bg);
  border-radius: var(--card-radius);
  padding: var(--card-padding);
  border: 1px solid var(--card-border);
  box-shadow: var(--card-shadow);
  margin-bottom: var(--space-5);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid var(--card-border);
}

.card-title {
  font-size: var(--text-lg);
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8fafc;
  border-top: 1px solid var(--card-border);
  border-bottom: 1px solid var(--card-border);
}

th {
  text-align: left;
  padding: 0.5rem 0.75rem;
  font-weight: 600;
  color: var(--text-secondary);
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: 0.5rem 0.75rem;
  border-top: 1px solid #f1f5f9;
  color: #334155;
  font-size: var(--text-sm);
}

tbody tr {
  transition: background-color var(--transition-fast);
}

tbody tr:hover {
  background: #f8fafc;
}

.badge {
  display: inline-block;
  padding: 0.313rem 0.75rem;
  border-radius: 6px;
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: var(--color-success-bg);
  color: #065f46;
}

.badge.warning {
  background: var(--color-warning-bg);
  color: #92400e;
}

.badge.danger {
  background: var(--color-danger-bg);
  color: #991b1b;
}

.badge.info {
  background: var(--color-info-bg);
  color: #1e40af;
}

.badge.increasing {
  background: var(--color-success-bg);
  color: #065f46;
}

.badge.decreasing {
  background: var(--color-danger-bg);
  color: #991b1b;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: var(--color-danger-bg);
  color: #991b1b;
}

.badge.medium {
  background: var(--color-warning-bg);
  color: #92400e;
}

.badge.low {
  background: var(--color-info-bg);
  color: #1e40af;
}

.loading {
  text-align: center;
  padding: 3rem;
  color: var(--text-muted);
  font-size: var(--text-base);
}

.error {
  background: #fef2f2;
  border: 1px solid var(--color-danger-bg);
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: var(--text-base);
}
</style>
