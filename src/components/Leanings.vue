<script setup lang="ts">
  import { Box } from "@/components/primitives";
</script>

<template>
  <Box
    paddingInline="var(--space-m)"
    paddingBlock="var(--space-m)"
    label="Leanings"
    labelComponent="h2"
  >
    <ul>
      <li>
        <strong>Abstraction.</strong> Good abstractions make complex systems easier to understand
        and change.
      </li>
      <li>
        <strong>Reproducibility.</strong> Software should build and behave the same way on every
        machine. (Nix is fantastic for this.)
      </li>
      <li>
        <strong>Functional-first.</strong> I mix paradigms, but I lean towards functional
        programming. I wish every language had good support for monads.
      </li>
      <li>
        <strong>Using AI as a tool.</strong> LLMs are powerful, but a tool nonetheless. Use them as
        such.
      </li>
      <li>
        <strong>Staying on the keyboard.</strong> Using the mouse breaks my flow. I prefer tools I
        can drive entirely from the keyboard.
      </li>
    </ul>
  </Box>
</template>
