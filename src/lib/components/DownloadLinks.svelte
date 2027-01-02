<script lang="ts">
  import StoreBadges from '#lib/components/StoreBadges.svelte';
  import { WEB_APP_URL } from '#lib/site.ts';
  import { cn } from '#lib/utils.ts';
  import { ArrowUpRight } from '@lucide/svelte';

  let { class: className }: { class?: string } = $props();
</script>

<div class={cn('flex flex-col items-center gap-4', className)}>
  <StoreBadges />
  <a
    href={WEB_APP_URL}
    class="inline-flex items-center gap-0.5 text-sm font-medium underline-offset-4 hover:underline"
  >
    Or use it in your browser
    <ArrowUpRight class="size-3.5" />
  </a>
</div>
