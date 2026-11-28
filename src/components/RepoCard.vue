<script setup lang="ts">
  import type { RepoInfo } from "@/utils/projects";

  import { Icon } from "@iconify/vue";

  import { Box, Stack, Cluster } from "@/components/primitives";
  import { IconText, Badge, LanguagesBar } from "@/components";

  const { repo } = defineProps<{
    repo: RepoInfo;
  }>();

  const smallStats = [
    {
      icon: "lucide:star",
      label: (repo.stargazers_count ?? 0).toString(),
    },
    // Most of my repos have no forks, so only show the count when there are some.
    ...(repo.forks_count
      ? [
          {
            icon: "lucide:git-fork",
            label: repo.forks_count.toString(),
          },
        ]
      : []),
    {
      icon: "lucide:scale",
      label: licenseLabel(repo.license),
    },
  ];

  function licenseLabel(license: RepoInfo["license"]): string {
    if (!license) {
      return "Unlicensed";
    }

    // GitHub uses "NOASSERTION" for licenses it can't identify, so fall back to the name.
    return license.spdx_id && license.spdx_id !== "NOASSERTION"
      ? license.spdx_id
      : (license.name ?? "Unknown license");
  }
</script>

<template>
  <Box
    paddingInline="var(--space-s)"
    paddingBlock="var(--space-s)"
  >
    <Stack
      gap="var(--space-s)"
      :class="$style.cardContent"
    >
      <Stack gap="var(--space-xs)">
        <a
          :class="$style.repoTitle"
          :href="repo.html_url"
          target="_blank"
        >
          <IconText
            :class="$style.repoTitleContent"
            icon="simple-icons:github"
            iconSize="1.25em"
          >
            <span :class="$style.repoTitleLabel">
              <span :class="$style.repoTitleText">{{ repo.owner.login }}/{{ repo.name }}</span>
              <span :class="$style.repoTitleExternalLinkWrapper">
                <Icon
                  icon="lucide:external-link"
                  :class="$style.repoTitleExternalLink"
                />
              </span>
            </span>
          </IconText>
        </a>

        <Cluster
          v-if="repo.owner.login !== 'dixslyf' || repo.archived"
          :class="$style.repoStatusCluster"
          columnGap="var(--space-xs)"
          rowGap="var(--space-2xs)"
        >
          <Badge
            v-if="repo.owner.login !== 'dixslyf'"
            fg="var(--repo-collaborator-fg)"
            bg="var(--repo-collaborator-bg)"
            padding="0.25em 0.6em"
            fontSize="var(--type--1-5)"
            >Collaborator</Badge
          >
          <Badge
            v-if="repo.archived"
            fg="var(--repo-archived-fg)"
            bg="var(--repo-archived-bg)"
            padding="0.25em 0.6em"
            fontSize="var(--type--1-5)"
            >Archived</Badge
          >
        </Cluster>
      </Stack>

      <p :class="$style.cardMiddle">
        <template v-if="repo.description">{{ repo.description }}</template>
        <em v-else>No description.</em>
      </p>

      <Stack gap="var(--space-xs)">
        <Cluster
          :class="$style.repoSmallStats"
          columnGap="var(--space-xs)"
          rowGap="var(--space-2xs)"
        >
          <IconText
            icon="lucide:link"
            v-if="repo.homepage"
          >
            <a
              :href="repo.homepage"
              target="_blank"
            >
              Website
            </a>
          </IconText>
          <template v-for="{ icon, label } in smallStats">
            <IconText :icon="icon">
              {{ label }}
            </IconText>
          </template>
        </Cluster>
        <LanguagesBar
          :class="$style.repoLanguages"
          :languages="repo.languages"
          :otherThreshold="10"
          :otherMaxPercentage="20"
          :maxNamed="5"
        />
      </Stack>
    </Stack>
  </Box>
</template>

<style module>
  .cardContent {
    height: 100%;
  }

  .repoTitle {
    font-weight: 600;
    font-size: var(--type-0);
  }

  .repoTitleContent {
    width: 100%;
    align-items: flex-start;
  }

  .repoTitleContent > svg {
    flex-shrink: 0;
  }

  .repoTitleLabel {
    min-width: 0;
    overflow-wrap: anywhere;
  }

  .repoTitleText {
    text-decoration: underline;
  }

  .repoTitleExternalLinkWrapper {
    white-space: nowrap;
  }

  .repoTitleExternalLink {
    font-size: 0.8em;
    margin-inline-start: 0.25em;
  }

  .repoStatusCluster {
    align-items: center;
  }

  .cardMiddle {
    flex: 1;
    overflow-wrap: anywhere;
    font-size: var(--type--0-5);
  }

  .repoSmallStats {
    flex: 1;
    color: var(--fg-dim-0);
  }

  .repoSmallStats,
  .repoLanguages {
    font-size: var(--type--1);
  }
</style>
