<script lang="ts">
  import { LEVELS, type Level } from '../lib/types';

  let {
    level,
    ask,
    partial,
    depth,
    onlevel,
  }: {
    level: Level | null;
    /** A level button waits for a second click: the number of boxes it gives. */
    ask: { level: Level; boxes: number } | null;
    /** Between two levels: the deeper one whose containers are all open; extra containers are open too. */
    partial: { level: Level; extra: number } | null;
    depth: {
      canDeeper: boolean;
      canShallower: boolean;
      /** "+" waits for a second click: the number of boxes it gives. */
      ask: number | null;
      ondeeper: () => void;
      onshallower: () => void;
    };
    onlevel: (l: Level) => void;
  } = $props();
</script>

<!-- How deep the diagram is open: a level for all containers, or one layer more or less. On the diagram, as the zoom control of a map (ADR 0006). -->
<div class="seg" role="group" aria-label="depth of the diagram">
  {#each LEVELS as l (l)}
    <button
      class="{level === l ? 'is-on' : partial?.level === l ? 'is-partial' : ''} {ask?.level === l ? 'is-ask' : ''}"
      aria-pressed={level === l}
      title={ask?.level === l
        ? `click again to show ${ask.boxes} boxes, Escape to cancel`
        : partial?.level === l
          ? `${l} and ${partial.extra} more open containers`
          : `open all containers down to the ${l}`}
      onclick={() => onlevel(l)}>{ask?.level === l ? `${l} ${ask.boxes.toLocaleString('en')} boxes?` : l}</button
    >
  {/each}
</div>
<div class="flex items-center gap-1">
  <button class="btn is-icon" title="one layer less (-)" aria-label="one layer less" disabled={!depth.canShallower} onclick={depth.onshallower}
    >−</button
  >
  <button
    class="btn {depth.ask !== null ? 'is-ask' : 'is-icon'}"
    title={depth.ask !== null ? `click again to show ${depth.ask} boxes, Escape to cancel` : 'one layer more (+)'}
    aria-label={depth.ask === null ? 'one layer more' : undefined}
    disabled={!depth.canDeeper}
    onclick={depth.ondeeper}>{depth.ask !== null ? `+ ${depth.ask.toLocaleString('en')} boxes?` : '+'}</button
  >
</div>
