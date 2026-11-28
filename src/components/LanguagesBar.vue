<script setup lang="ts">
  import { computed, ref, type Ref } from "vue";

  import { Stack, Cluster } from "@/components/primitives";
  import { IconText, Badge } from "@/components";
  import {
    getLanguageIcon,
    getLanguageColor,
    contrastColor,
    FALLBACK_LANG_COLOR,
  } from "@/utils/languages";
  import { useOverlayBg } from "@/composables/overlay-bg";
  import { useContrastMixColor } from "@/composables/contrast-mix-color";

  const overlayBg = useOverlayBg();
  const contrastMixColor = useContrastMixColor();

  const {
    languages,
    otherThreshold = 0,
    otherMaxPercentage = 100,
    maxNamed = Infinity,
  } = defineProps<{
    /** Map of language name to size. */
    languages: Record<string, number>;
    /** Languages below this percentage are grouped into "Other". */
    otherThreshold?: number;
    /** If "Other" exceeds this percentage, the next largest languages are named until it doesn't. */
    otherMaxPercentage?: number;
    /** Maximum number of named languages. Takes priority over `otherMaxPercentage`. */
    maxNamed?: number;
  }>();

  const OTHER_KEY = "__other";

  const langsSizeTotal = computed(() =>
    Object.values(languages).reduce((prev, curr) => prev + curr, 0),
  );

  const langsSorted = computed(() =>
    Object.entries(languages)
      .sort(([, size1], [, size2]) => size2 - size1) // Sort by size in descending order.
      .map(([lang, size]) => ({
        key: lang,
        language: lang,
        percentage: (100 * size) / langsSizeTotal.value,
        icon: getLanguageIcon(lang),
        baseColor: getLanguageColor(lang),
        title: undefined as string | undefined,
      })),
  );

  // Collapse the smaller languages into a single "Other" entry so that every bar segment has a badge.
  // The largest language is always shown, even if it is below the threshold.
  const langsGrouped = computed(() => {
    const sorted = langsSorted.value;
    let shownCount = Math.min(
      maxNamed,
      Math.max(1, sorted.filter(({ percentage }) => percentage >= otherThreshold).length),
    );

    let otherPercentage = sorted
      .slice(shownCount)
      .reduce((prev, { percentage }) => prev + percentage, 0);
    while (shownCount < Math.min(maxNamed, sorted.length) && otherPercentage > otherMaxPercentage) {
      otherPercentage -= sorted[shownCount].percentage;
      shownCount++;
    }

    // Collapsing only one language saves no space, so we show it instead.
    if (sorted.length <= shownCount + 1) {
      return sorted;
    }

    const rest = sorted.slice(shownCount);
    return [
      ...sorted.slice(0, shownCount),
      {
        key: OTHER_KEY,
        language: "Other",
        percentage: otherPercentage,
        icon: "lucide:ellipsis",
        baseColor: FALLBACK_LANG_COLOR,
        title: rest
          .map(({ language, percentage }) => `${language} ${formatPercentage(percentage)}`)
          .join(", "),
      },
    ];
  });

  const langsProcessed = computed(() =>
    langsGrouped.value.map((lang) => ({
      ...lang,
      color: computed(() => contrastColor(lang.baseColor, overlayBg.value, contrastMixColor.value)),
    })),
  );

  function formatPercentage(percentage: number): string {
    return `${percentage > 0.1 ? percentage.toFixed(1) : "< 0.1"}%`;
  }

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
        v-for="{ key, percentage, color } in langsProcessed"
        :key="key"
        :class="[
          $style.barSection,
          {
            [$style.highlighted]: hoveredLang === key,
            [$style.dimmed]: hoveredLang && hoveredLang !== key,
          },
        ]"
        :style="`background-color: ${color.value}; width: ${percentage}%;`"
        @mouseenter="hoveredLang = key"
        @mouseleave="hoveredLang = null"
      ></div>
    </Stack>
    <Cluster
      columnGap="var(--space-2xs)"
      rowGap="var(--space-2xs)"
    >
      <template
        v-for="{ key, language, percentage, color, icon, title } in langsProcessed"
        :key="key"
      >
        <Badge
          padding="0.25em 0.6em"
          fontSize="var(--type--1-5)"
          :class="[
            $style.langBadge,
            {
              [$style.langBadgeHover]: hoveredLang === key,
            },
          ]"
          :title="title"
        >
          <IconText
            :icon="icon"
            :iconColor="color.value"
            @mouseenter="hoveredLang = key"
            @mouseleave="hoveredLang = null"
          >
            {{ language }} {{ formatPercentage(percentage) }}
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
