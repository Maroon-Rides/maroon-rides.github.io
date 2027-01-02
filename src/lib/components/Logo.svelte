<script lang="ts">
  import { cn } from '#lib/utils.ts';

  let { class: className }: { class?: string } = $props();
</script>

<img
  src="/images/logo-light.svg"
  alt=""
  width={668}
  height={732}
  class={cn('w-auto dark:hidden', className)}
/>
<img
  src="/images/logo-dark.svg"
  alt=""
  width={668}
  height={732}
  class={cn('hidden w-auto dark:block', className)}
/>
