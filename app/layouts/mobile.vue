<script setup lang="ts">
/**
 * Replaces the `mobile` layout of @frigear-nu/mobile: the same header and tab bar, but no side padding, since Konsta's
 * inset lists and blocks bring their own. On an iPhone both bars are native and only the insets remain. From 1024px wide
 * with web chrome, MobileSidebar takes the place of the tab bar and the page lines up with the centred header.
 */
const { state } = useMobileChrome()
const { scanAndPresent } = useScanFlow()
const actions = useNavbarActionsState()

// Scan from any tab but Scan itself; it goes with the tab bar while a sheet or dialog is open.
const showFab = computed(() => state.value.tabBar.visible && state.value.activeTab?.id !== 'scan')
</script>

<template>
  <div
    class="flex min-h-dvh flex-col bg-default ps-(--mobile-sidebar-width)"
    data-mobile-shell
  >
    <MobileSidebar />
    <MobileHeader>
      <template #trailing>
        <UButton
          v-for="action in actions"
          :key="action.id"
          :icon="action.icon"
          :aria-label="action.label"
          color="neutral"
          variant="ghost"
          class="-me-2"
          @click="action.onSelect"
        />
      </template>
    </MobileHeader>
    <main
      class="mx-auto flex w-full max-w-5xl flex-1 flex-col pb-[calc(var(--mobile-inset-bottom)+6rem)]"
      :class="{ 'pt-(--mobile-inset-top)': state.mode === 'native' || !state.header.visible }"
    >
      <slot />
    </main>
    <MobileFab
      v-if="showFab"
      label="Scan a code"
      icon="i-lucide-scan-barcode"
      @click="scanAndPresent"
    />
    <MobileTabBar />
  </div>
</template>
