<script lang="ts">
  import type { Snippet } from "svelte";
  import Card from "./card.svelte";

  let { children }: { children: Snippet } = $props();
</script>

<main>
  <Card radius="0">
    <div class="stack">
      <header>
        <span class="wordmark" role="img" aria-label="Artisan"></span>
      </header>
      <div class="inner">
        <Card surface="var(--card-inner)" radius="var(--inner-radius)">
          <div class="body">{@render children()}</div>
        </Card>
      </div>
    </div>
  </Card>
</main>

<style>
  main {
    --inset: var(--sp-2);
    --inner-radius: var(--radius-md);
    --field-radius: var(--radius-sm);
    display: flex;
    width: 25rem;
  }

  .stack {
    flex: 1;
    display: flex;
    flex-direction: column;
  }

  header {
    padding: var(--sp-6);
  }

  .wordmark {
    display: block;
    height: 4.5rem;
    aspect-ratio: 311 / 512;
    background-color: currentColor;
    mask-image: url("./assets/wordmark.svg");
    mask-position: center;
    mask-size: contain;
    mask-repeat: no-repeat;
  }

  .inner {
    flex: 1;
    display: flex;
    flex-direction: column;
    margin: 0 var(--inset) var(--inset);
  }

  .body {
    display: flex;
    flex-direction: column;
    gap: var(--sp-4);
    padding: var(--sp-4);
  }
</style>
