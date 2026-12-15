<script setup lang="ts">
const year = new Date().getFullYear()

const links = [
  { name: 'Source code (AGPL-3.0)', href: 'https://github.com/akb0702/sigmamail-prod' },
  { name: 'Original MySigMail', href: 'https://github.com/antonreshetov/mysigmail' },
]
</script>

<template>
  <div
    data-footer
    class="text-xs text-muted-foreground text-right space-y-1"
  >
    <div>
      <span
        v-for="i in links"
        :key="i.name"
        class="not-last:after:content-['•'] not-last:after:px-1"
      >
        <UiButton
          variant="link"
          size="link-xs"
        >
          <a
            :href="i.href"
            target="_blank"
            rel="noopener"
          >
            {{ i.name }}
          </a>
        </UiButton>
      </span>
    </div>
    <div>Based on MySigMail ©{{ year }} • Anton Reshetov</div>
    <div>Modifications ©{{ year }} • Aadrila Technologies</div>
    <div>Licensed under the GNU AGPL-3.0</div>
  </div>
</template>
