<script setup lang="ts">
  import { Box, Stack } from "@/components/primitives";
</script>

<template>
  <Box
    paddingInline="var(--space-m)"
    paddingBlock="var(--space-m)"
    label="About Me"
    labelComponent="h1"
  >
    <Stack gap="1em">
      <p>
        I’m <strong>Dixon</strong> <span class="weak">(Sean Low Yan Feng)</span>. I write software.
        A lot of my interests revolve around <strong>Linux</strong> and
        <strong>open source</strong>. You can probably tell, but I like
        <strong>tiling window managers</strong> too. I’m also into <strong>keyboards</strong>: my
        daily driver is a modified
        <a href="https://github.com/weteor/3W6"><strong>3W6</strong></a> with Ambients Twilight
        switches.
      </p>
      <p>Away from the screen, I enjoy <strong>tranquil places</strong>.</p>
      <p>
        I was born in <strong>Singapore</strong>, spent my teenage years in
        <strong>Thailand</strong> and have since moved back. Unfortunately, I never picked up much
        Thai.
      </p>
      <p>
        I work at <a href="https://subnero.com/"><strong>Subnero</strong></a> as a
        <strong>software engineer</strong>. We build <strong>underwater acoustic modems</strong>,
        which use sound to send data wirelessly through water. My work spans most of our software
        stack, from embedded Linux to the web UI, along with internal tooling.
      </p>
    </Stack>
  </Box>
</template>
