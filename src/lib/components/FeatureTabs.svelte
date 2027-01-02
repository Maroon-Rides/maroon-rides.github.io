<script lang="ts">
  import PhoneMockup from '#lib/components/PhoneMockup.svelte';
  import { Tabs } from 'bits-ui';

  const FEATURES = [
    {
      title: 'Live bus tracking',
      description: 'See where every bus is on the map as it moves, updated in real time.',
      lightSrc: '/images/route-light.webp',
      darkSrc: '/images/live-dark.webp',
      alt: 'Buses on a route map with the next departures below',
      tint: 'bg-tint-brand',
    },
    {
      title: 'Departure times',
      description: 'Full timetables for every stop, with live estimates.',
      lightSrc: '/images/timetable-light.webp',
      darkSrc: '/images/timetable-dark.webp',
      alt: 'The timetable of a stop',
      tint: 'bg-tint-sky',
    },
    {
      title: 'Route planning',
      description: 'Walking and bus directions across campus.',
      lightSrc: '/images/plan-light.webp',
      darkSrc: '/images/plan-dark.webp',
      alt: 'A trip plan with walks and one bus',
      tint: 'bg-tint-rose',
    },
    {
      title: 'Works offline',
      description: 'The map, routes and timetables are on your phone, so they load without signal.',
      lightSrc: '/images/offline-light.webp',
      darkSrc: '/images/offline-dark.webp',
      alt: 'A route and its scheduled times with no connection',
      tint: 'bg-tint-slate text-white',
    },
  ];
</script>

<Tabs.Root
  value={FEATURES[0].title}
  orientation="vertical"
  class="grid gap-4 lg:grid-cols-2 lg:items-center lg:gap-16"
>
  <div>
    <h2 class="text-3xl font-semibold tracking-tight text-balance sm:text-5xl">
      Built for getting around campus
    </h2>
    <Tabs.List class="mt-6 grid grid-cols-2 gap-2 lg:mt-8 lg:grid-cols-1">
      {#each FEATURES as feature (feature.title)}
        <Tabs.Trigger
          value={feature.title}
          class="rounded-2xl border border-transparent px-3 py-3 outline-none hover:bg-muted focus-visible:ring-[3px] focus-visible:ring-ring/50 data-[state=active]:border-brand-text data-[state=active]:bg-muted lg:px-6 lg:py-5 lg:text-left"
        >
          <span class="font-semibold lg:text-2xl lg:tracking-tight">{feature.title}</span>
          <span class="mt-1 hidden text-muted-foreground lg:block">{feature.description}</span>
        </Tabs.Trigger>
      {/each}
    </Tabs.List>
  </div>

  <div class="grid">
    {#each FEATURES as feature (feature.title)}
      <Tabs.Content value={feature.title}>
        {#snippet child({ props })}
          <div
            {...props}
            hidden={false}
            class={[
              'col-start-1 row-start-1 flex flex-col items-center justify-between gap-6 rounded-3xl px-6 py-8 outline-none focus-visible:ring-[3px] focus-visible:ring-ring/50 data-[state=inactive]:invisible sm:py-12',
              feature.tint,
            ]}
          >
            <p class="max-w-xs text-center text-pretty lg:hidden">{feature.description}</p>
            <PhoneMockup
              lightSrc={feature.lightSrc}
              darkSrc={feature.darkSrc}
              alt={feature.alt}
              class="w-full max-w-[300px] sm:max-w-[350px]"
            />
          </div>
        {/snippet}
      </Tabs.Content>
    {/each}
  </div>
</Tabs.Root>
