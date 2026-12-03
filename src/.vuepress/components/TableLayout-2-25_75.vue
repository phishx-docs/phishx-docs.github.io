<template>
  <div
    class="theme-container"
    :class="pageClasses"
    @touchstart="onTouchStart"
    @touchend="onTouchEnd"
  >
    <Navbar
      v-if="shouldShowNavbar"
      @toggle-sidebar="toggleSidebar"
    />

    <div
      class="sidebar-mask"
      @click="toggleSidebar(false)"
    />

    <Sidebar
      :items="sidebarItems"
      @toggle-sidebar="toggleSidebar"
    >
      <template #top>
        <slot name="sidebar-top" />
      </template>
      <template #bottom>
        <slot name="sidebar-bottom" />
      </template>
    </Sidebar>

    <Home v-if="$page.frontmatter.home" />

    <Page
      v-else
      :sidebar-items="sidebarItems"
    >
      <template #top>
        <!-- EXTRA LAYOUT BEGIN -->
        <style>
          /* 2-column tables */
          tr td:nth-child(1):nth-last-child(2), tr th:nth-child(1):nth-last-child(2) {
            width: 25%;
          }
          tr td:nth-child(2):nth-last-child(1), tr th:nth-child(2):nth-last-child(1) {
            width: 75%;
          }
          /* 3-column tables (e.g. Ordem das Principais Ações, Principais Objetivos das Ações) */
          tr td:nth-child(1):nth-last-child(3), tr th:nth-child(1):nth-last-child(3) {
            width: 40%;
          }
          tr td:nth-child(2):nth-last-child(2), tr th:nth-child(2):nth-last-child(2) {
            width: 26%;
          }
          tr td:nth-child(3):nth-last-child(1), tr th:nth-child(3):nth-last-child(1) {
            width: 34%;
          }
          /* 4-column tables (e.g. Principais Exemplos de Modelos de Campanhas) */
          tr td:nth-child(1):nth-last-child(4), tr th:nth-child(1):nth-last-child(4) {
            width: 22%;
          }
          tr td:nth-child(2):nth-last-child(3), tr th:nth-child(2):nth-last-child(3) {
            width: 20%;
          }
          tr td:nth-child(3):nth-last-child(2), tr th:nth-child(3):nth-last-child(2) {
            width: 25%;
          }
          tr td:nth-child(4):nth-last-child(1), tr th:nth-child(4):nth-last-child(1) {
            width: 33%;
          }
        </style>
        <!-- EXTRA LAYOUT END -->
        <slot name="page-top" />
      </template>
      <template #bottom>
        <slot name="page-bottom" />
      </template>
    </Page>
  </div>
</template>

<script>
import Home from '@theme/components/Home.vue'
import Navbar from '@theme/components/Navbar.vue'
import Page from '@theme/components/Page.vue'
import Sidebar from '@theme/components/Sidebar.vue'
import { resolveSidebarItems } from '@theme/util'

export default {
  name: 'TableLayout-2-25_75',

  components: {
    Home,
    Page,
    Sidebar,
    Navbar
  },

  data () {
    return {
      isSidebarOpen: false
    }
  },

  computed: {
    shouldShowNavbar () {
      const { themeConfig } = this.$site
      const { frontmatter } = this.$page
      if (
        frontmatter.navbar === false
        || themeConfig.navbar === false) {
        return false
      }
      return (
        this.$title
        || themeConfig.logo
        || themeConfig.repo
        || themeConfig.nav
        || this.$themeLocaleConfig.nav
      )
    },

    shouldShowSidebar () {
      const { frontmatter } = this.$page
      return (
        !frontmatter.home
        && frontmatter.sidebar !== false
        && this.sidebarItems.length
      )
    },

    sidebarItems () {
      return resolveSidebarItems(
        this.$page,
        this.$page.regularPath,
        this.$site,
        this.$localePath
      )
    },

    pageClasses () {
      const userPageClass = this.$page.frontmatter.pageClass
      return [
        {
          'no-navbar': !this.shouldShowNavbar,
          'sidebar-open': this.isSidebarOpen,
          'no-sidebar': !this.shouldShowSidebar
        },
        userPageClass
      ]
    }
  },

  mounted () {
    this.$router.afterEach(() => {
      this.isSidebarOpen = false
    })
  },

  methods: {
    toggleSidebar (to) {
      this.isSidebarOpen = typeof to === 'boolean' ? to : !this.isSidebarOpen
      this.$emit('toggle-sidebar', this.isSidebarOpen)
    },

    // side swipe
    onTouchStart (e) {
      this.touchStart = {
        x: e.changedTouches[0].clientX,
        y: e.changedTouches[0].clientY
      }
    },

    onTouchEnd (e) {
      const dx = e.changedTouches[0].clientX - this.touchStart.x
      const dy = e.changedTouches[0].clientY - this.touchStart.y
      if (Math.abs(dx) > Math.abs(dy) && Math.abs(dx) > 40) {
        if (dx > 0 && this.touchStart.x <= 80) {
          this.toggleSidebar(true)
        } else {
          this.toggleSidebar(false)
        }
      }
    }
  }
}
</script>
