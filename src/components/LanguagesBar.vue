<script setup lang="ts">
  import { computed, ref, type Ref } from "vue";

  import { Stack, Cluster } from "@/components/primitives";
  import { IconText, Badge } from "@/components";
  import { getLanguageIcon, getLanguageColor, contrastColor } from "@/utils/languages";
  import { useOverlayBg } from "@/composables/overlay-bg";
  import { useContrastMixColor } from "@/composables/contrast-mix-color";

  const overlayBg = useOverlayBg();
  const contrastMixColor = useContrastMixColor();

  const { languages } = defineProps<{
    languages: Record<string, number>;
  }>();

  const langsSizeTotal = computed(() =>
    Object.values(languages).reduce((prev, curr) => prev + curr),
  );

  const langsProcessed = computed(() =>
    Object.entries(languages)
      .sort(([, size1], [, size2]) => size2 - size1) // Sort by size in descending order.
      .map(([lang, size]) => ({
        language: lang,
        percentage: (100 * size) / langsSizeTotal.value,
        icon: getLanguageIcon(lang),
        color: computed(() => {
          const color = getLanguageColor(lang);
          return contrastColor(color, overlayBg.value, contrastMixColor.value);
        }),
      })),
  );

  let hoveredLang: Ref<string | null> = ref(null);
</script>

<template>
  <Stack gap="var(--space-xs)">
    <Stack
      direction="row"
      gap="0"
      :class="$style.bar"
    >
      <div
        v-for="{ language, percentage, color } in langsProcessed"
        :key="language"
        :class="[
          $style.barSection,
          {
            [$style.highlighted]: hoveredLang === language,
            [$style.dimmed]: hoveredLang && hoveredLang !== language,
          },
        ]"
        :style="`background-color: ${color.value}; width: ${percentage}%;`"
        @mouseenter="hoveredLang = language"
        @mouseleave="hoveredLang = null"
      ></div>
    </Stack>
    <Cluster
      columnGap="var(--space-2xs)"
      rowGap="var(--space-2xs)"
    >
      <template
        v-for="{ language, percentage, color, icon } in langsProcessed"
        :key="language"
      >
        <Badge
          padding="0.25em 0.6em"
          fontSize="var(--type--1-5)"
          :class="[
            $style.langBadge,
            {
              [$style.langBadgeHover]: hoveredLang === language,
            },
          ]"
        >
          <IconText
            :icon="icon"
            :iconColor="color.value"
            @mouseenter="hoveredLang = language"
            @mouseleave="hoveredLang = null"
          >
            {{ language }} {{ percentage > 0.1 ? percentage.toFixed(1) : "< 0.1" }}%
          </IconText>
        </Badge>
      </template>
    </Cluster>
  </Stack>
</template>

<style module>
  .bar {
    height: 0.5rem;
  }

  .dimmed {
    filter: brightness(70%) contrast(80%);
  }

  .barSection {
    transition: filter 0.2s ease-in-out;

    &.highlighted {
      outline: 2px solid var(--accent-sec);
      border-radius: var(--border-radius) !important;
      z-index: 50;
    }

    &:first-child {
      border-radius: var(--border-radius) 0 0 var(--border-radius);
    }

    &:last-child {
      border-radius: 0 var(--border-radius) var(--border-radius) 0;
    }
  }

  .langBadge {
    transition: transform 100ms ease-in-out;
  }

  .langBadgeHover {
    transform: scale(1.03);
    outline: 2px solid var(--accent-sec);
  }
</style>
