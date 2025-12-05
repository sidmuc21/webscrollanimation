<script>
  import { onMount } from "svelte";

  let active = 1;

  const next = () => {
    active = active === 3 ? 1 : active + 1;
    window.scrollTo(0, 0); // reset scroll
  };

  onMount(() => {
    const handleScroll = () => {
      const max = 600;
      const scroll = Math.min(max, window.scrollY);
      const progress = scroll / max;

      // PLANETS
      document.querySelectorAll(".planet").forEach(el => {
        el.style.animationDelay = `-${progress}s`;
      });

      // SHOOTING STARS
      document.querySelectorAll(".shooting").forEach(el => {
        el.style.animationDelay = `-${progress}s`;
      });

      // UFO GROUND RISE
      const ground = document.querySelector(".ground");
      if (ground) {
        ground.style.animationDelay = `-${progress}s`;
      }
    };

    window.addEventListener("scroll", handleScroll);

    return () => window.removeEventListener("scroll", handleScroll);
  });
</script>

<button
  class="fixed top-4 right-4 z-50 px-4 py-2 bg-purple-700 rounded hover:bg-purple-600"
  on:click={next}
>
  Next
</button>

<!--CONTAINER 1 — PLANETS-->
{#if active === 1}
<div class="section bg-[url('/background.jpg')] bg-cover absolute">
  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/spaceship.png" class="spaceship" />
  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/planet1.png" class="planet planet1" />
  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/planet2.png" class="planet planet2" />

</div>
{/if}

<!--CONTAINER 2 — SHOOTING STARS-->
{#if active === 2}
<div class="section bg-[url('/background2.jpg')] bg-cover absolute">

  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/star.png" class="shooting s1" />
  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/star.png" class="shooting s2" />
  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/star.png" class="shooting s3" />

</div>
{/if}

<!--CONTAINER 3 — UFO + GROUND-->
{#if active === 3}
<div class="section bg-linear-to-t from-white from-30% via-indigo-500 to-black relative">

  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/ufo.png" class="ufo" />

  <!-- svelte-ignore a11y_missing_attribute -->
  <img src="/ground.png" class="ground" />

</div>
{/if}

<style>

/*GLOBAL SECTION CONTAINER*/
.section {
  width: 100%;
  height: 200vh;
  position: relative;
  overflow: hidden;
}

/*CONTAINER 1*/
.spaceship {
  position: fixed;
  bottom: 40px;
  left: 40px;
  width: 160px;
  z-index: 10;
}

.planet {
  position: absolute;
  animation: planetMove 1s linear paused;
}

/* start positions */
.planet1 { top: 40px; right: 800px; width: 190px;}
.planet2 { top: 600px; right: 40px; width: 150px; animation-duration: 1.2s; }

/* planet animation */
@keyframes planetMove {
  0%   { transform: translate(0, 0); }
  100% { transform: translate(-900px, 1000px); }
}

/*           CONTAINER 2           */

.shooting {
  position: absolute;
  top: 200px;
  right: 200px;
  width: 100px;
  animation: shoot 1s linear paused;
  transform-origin: center;
}

/* different speeds */
.s1 { animation-duration: 1s; filter: drop-shadow(5px 5px 10px rgba(255, 238, 0));}
.s2 { animation-duration: 1.2s; opacity: 0.6; filter: drop-shadow(5px 5px 5px rgba(255, 238, 0));}
.s3 { animation-duration: 1.4s; opacity: 0.4; filter: drop-shadow(5px 5px 5px rgba(255, 238, 0));}

/* shooting star */
@keyframes shoot {
  0%   { transform: translate(0,0) rotate(0deg); }
  100% { transform: translate(-1800px, 1200px) rotate(360deg); }
}

/*           CONTAINER 3           */

.ufo {
  position: fixed;
  top: 200px;
  left: 50%;
  transform: translateX(-50%);
  width: 220px;
  z-index: 20;
  filter: drop-shadow(5px 5px 10px rgba(0, 0, 0, 0.5));
}

.ground {
  position: absolute;
  bottom: 0px;
  width: 100%;
  animation: rise 1s linear paused;
  z-index: 5;
}

/* ground animation */
@keyframes rise {
  0%   { transform: translateY(0); }
  100% { transform: translateY(-100px); }
}

</style>
