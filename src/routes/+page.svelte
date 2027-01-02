<script lang="ts">
  import DownloadLinks from '#lib/components/DownloadLinks.svelte';
  import FeatureTabs from '#lib/components/FeatureTabs.svelte';
  import Logo from '#lib/components/Logo.svelte';
  import PhoneMockup from '#lib/components/PhoneMockup.svelte';
  import Seo from '#lib/components/Seo.svelte';
  import { Bell, Star } from '@lucide/svelte';

  const ROUTE_BADGES = [
    { number: '05', color: '#2d2e73' },
    { number: '06', color: '#a84e9e' },
    { number: '12', color: '#2c5fa5' },
    { number: '15', color: '#7a7b31' },
    { number: '31', color: '#e42327' },
    { number: '36', color: '#088192' },
  ];
</script>

<Seo />

<section class="overflow-hidden border-b bg-tint-hero">
  <div class="mx-auto flex max-w-6xl flex-col items-center px-4 pt-10 text-center sm:px-6 sm:pt-12">
    <Logo class="h-14 sm:h-16" />
    <h1
      class="mt-5 text-4xl leading-[1.05] font-semibold tracking-[-0.03em] text-balance sm:text-6xl"
    >
      Know when your bus is coming.
    </h1>
    <p class="mt-4 max-w-md text-pretty text-muted-foreground sm:max-w-none sm:text-lg">
      Live maps, arrival times and service alerts for every Texas A&amp;M bus route.
    </p>
    <DownloadLinks class="mt-6" />

    <div class="mt-10 flex w-full items-center justify-center pb-10 sm:mt-14 sm:gap-[2%] sm:pb-20">
      <PhoneMockup
        lightSrc="/images/stop-light.webp"
        darkSrc="/images/stop-dark.webp"
        alt="Departure times for a stop on the map"
        loading="eager"
        class="-mr-[13%] w-[36%] -rotate-7 sm:mr-0 sm:w-[28%]"
      />
      <PhoneMockup
        lightSrc="/images/app-light.webp"
        darkSrc="/images/app-dark.webp"
        alt="All campus bus routes on a map with a list of routes below"
        loading="eager"
        class="z-10 w-[52%] sm:w-[32%]"
      />
      <div class="dark contents">
        <PhoneMockup
          lightSrc="/images/route-dark.webp"
          darkSrc="/images/route-dark.webp"
          alt="Live buses on one route in dark mode"
          loading="eager"
          class="-ml-[13%] w-[36%] rotate-7 sm:ml-0 sm:w-[28%]"
        />
      </div>
    </div>
  </div>
</section>

<section id="features" class="scroll-mt-14">
  <div class="mx-auto max-w-6xl px-4 py-14 sm:px-6 sm:py-20">
    <FeatureTabs />

    <div class="mt-4 grid gap-4 sm:grid-cols-2 lg:mt-16">
      <div class="rounded-3xl border p-7 sm:p-9">
        <div class="flex gap-2" aria-hidden="true">
          {#each ROUTE_BADGES as route (route.number)}
            <span
              class="flex size-10 items-center justify-center rounded-lg text-sm font-bold text-white"
              style:background={route.color}
            >
              {route.number}
            </span>
          {/each}
        </div>
        <h3 class="mt-6 flex items-center gap-2 text-xl font-semibold">
          <Star class="size-5 text-brand-text" />
          Favorites
        </h3>
        <p class="mt-1.5 text-muted-foreground">
          Pin the routes you ride most so they are the first thing you see.
        </p>
      </div>

      <div class="rounded-3xl border p-7 sm:p-9">
        <div
          class="flex h-10 items-center rounded-lg bg-tint-notice px-4 text-sm font-semibold text-neutral-950"
          aria-hidden="true"
        >
          Route 06 is on detour
        </div>
        <h3 class="mt-6 flex items-center gap-2 text-xl font-semibold">
          <Bell class="size-5 text-brand-text" />
          Service alerts
        </h3>
        <p class="mt-1.5 text-muted-foreground">
          Detours and disruptions show up on the routes and stops they affect.
        </p>
      </div>
    </div>
  </div>
</section>

<section id="download" class="scroll-mt-14 bg-brand-deep text-white">
  <div class="mx-auto flex max-w-6xl flex-col items-center px-4 py-16 text-center sm:px-6 sm:py-20">
    <h2 class="text-4xl font-semibold tracking-tight sm:text-6xl">Catch the next one.</h2>
    <p class="mt-4 text-white/75 sm:text-lg">
      Free on iPhone, Apple Watch, Android and the web. No account.
    </p>
    <DownloadLinks class="mt-8" />
  </div>
</section>
