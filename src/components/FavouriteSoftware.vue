<script setup lang="ts">
  import { Box } from "@/components/primitives";
</script>

<template>
  <Box
    paddingInline="var(--space-m)"
    paddingBlock="var(--space-m)"
    label="Favourite Software"
    labelComponent="h2"
  >
    <ul :class="$style.list">
      <li>
        <a href="https://neovim.io/"><strong>Neovim</strong></a>
      </li>
      <li>
        <a href="https://nixos.org/"><strong>Nix</strong></a>
      </li>
      <li>
        <a href="https://ghostty.org/"><strong>Ghostty</strong></a>
      </li>
      <li>
        <a href="https://github.com/ajeetdsouza/zoxide"><strong>zoxide</strong></a>
      </li>
      <li>
        <a href="https://catppuccin.com/"><strong>Catppuccin</strong></a>
      </li>
      <li>
        <a href="https://typeof.net/Iosevka/"><strong>Iosevka</strong></a>
      </li>
    </ul>
  </Box>
</template>

<style module>
  .list {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1em;
  }

  /* Three columns get too narrow for the longer names on phones. */
  @media (max-width: 30rem) {
    .list {
      grid-template-columns: repeat(2, 1fr);
    }
  }
</style>
