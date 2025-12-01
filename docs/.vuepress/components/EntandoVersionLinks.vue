<template>
  <div class="entando-version-links" v-if="ready">
    <span class="version-wrapper" v-if="version">Version {{ version }}</span>
    <div
      v-for="item in links"
      :key="item.link"
      class="nav-item"
    >
      <DropdownLink
        v-if="item.type === 'links'"
        :item="item"
      />
      <NavLink
        v-else
        :item="item"
      />
    </div>
  </div>
</template>

<script>
import DropdownLink from '@theme/components/DropdownLink.vue'
import NavLink from '@theme/components/NavLink.vue'

export default {
  name: 'EntandoVersionLinks',

  components: {
    NavLink,
    DropdownLink
  },

  data() {
    return {
      ready: false
    }
  },

  mounted() {
    // assicurati di mostrare il componente solo dopo il primo paint
    this.$nextTick(() => {
      this.ready = true
    })
  },

  watch: {
    // quando cambia la route, ricalcola in sicurezza dopo che Vue ha aggiornato il DOM
    '$route'() {
      this.ready = false
      this.$nextTick(() => {
        this.ready = true
      })
      // forziamo un update come ulteriore garanzia
      this.$forceUpdate()
    }
  },

  computed: {
    isDocs () {
      const currentPath = (this.$page && this.$page.path) || ''
      // Check for tutorials so the default is docs
      return !currentPath.includes('/tutorials')
    },

    // Non modifichiamo il themeConfig: calcoliamo una versione locale in modo sicuro
    version () {
      const entando = (this.$site && this.$site.themeConfig && this.$site.themeConfig.entando) || {}
      const currentPath = (this.$page && this.$page.path) || ''

      // default candidate: entando.version se presente
      let localVersion = entando.version || ''

      if (!currentPath) return localVersion

      // Extract top-level path segment (es. '/1.2/...' -> '1.2')
      let newVersion = currentPath
      const index = newVersion.indexOf('/')
      if (index >= 0) {
        newVersion = newVersion.split('/')[0]
      }

      // Se non termina con la versione corrente, proviamo a trovare l'item corrispondente nelle nav
      if (localVersion && !newVersion.endsWith(localVersion)) {
        // safe access a this.nav[0] e items
        const firstNav = (this.nav && this.nav[0]) || null
        if (firstNav && Array.isArray(firstNav.items)) {
          const match = firstNav.items.find(it => {
            return currentPath.startsWith(it.link)
          })
          if (match && match.text) {
            // preferiamo il testo dell'item trovato
            localVersion = match.text
          } else {
            // altrimenti manteniamo quello del config (o vuoto)
            localVersion = entando.version || ''
          }
        } else {
          // fallback: mantieni entando.version o vuoto
          localVersion = entando.version || ''
        }
      }

      return localVersion
    },

    nav () {
      const entando = (this.$site && this.$site.themeConfig && this.$site.themeConfig.entando) || {}
      return this.isDocs ? (entando.docs || []) : (entando.tutorials || [])
    },

    links () {
      return (this.nav || []).map(link => {
        return Object.assign(resolveNavLinkItem(link), {
          items: (link.items || []).map(resolveNavLinkItem)
        })
      })
    }
  }
}

// helper (come in theme util)
function resolveNavLinkItem (linkItem) {
  return Object.assign({}, linkItem, {
    type: linkItem.items && linkItem.items.length ? 'links' : 'link'
  })
}
</script>

<style lang="stylus">
.entando-version-links
  color grey !important
  font-style italic
  font-weight 500
  padding-left: 1.5rem
  padding-top: 1.0rem
  a
    line-height 1.4rem
    color inherit
    &:hover, &.router-link-active
      color $accentColor

  .nav-item
    position relative
    display inline-block
    line-height 2rem

    &:first-child
      margin-left 0

  .version-wrapper
    font-size 0.9rem
    font-variant small-caps

  .dropdown-wrapper
    .nav-dropdown
      z-index 100

    .dropdown-title span
      color grey
      font-style italic
      font-variant small-caps

  @media (max-width: $MQMobile)
    .nav-links
      .nav-item, .repo-link
        margin-left 0

  @media (min-width: $MQMobile)
    .nav-links a
      &:hover, &.router-link-active
        color $textColor
    .nav-item > a:not(.external)
      &:hover, &.router-link-active
        margin-bottom -2px
        border-bottom 2px solid lighten($accentColor, 8%)
</style>
