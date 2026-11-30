<script lang="ts">
  import type { Snippet } from 'svelte';
  import { linesText, type EdgeOptions } from '../lib/edgeOptions';
  import { EDGE_KINDS } from '../lib/types';

  let {
    opts,
    drawn,
    total,
    dropped,
    hideImplied,
    implied,
    busy = false,
    onchange,
    lead,
  }: {
    opts: EdgeOptions;
    drawn: number;
    total: number;
    /** Placeholder lines that lift dropped. */
    dropped: number;
    /** Whether hide implied is in effect now (by choice or by auto). */
    hideImplied: boolean;
    /** Lines hidden as implied. */
    implied: number;
    /** A layout is in progress. */
    busy?: boolean;
    onchange: (patch: Partial<EdgeOptions>) => void;
    /** Controls at the start of the bar, before those of the edges. */
    lead?: Snippet;
  } = $props();

  const flag = (key: 'onSelection' | 'lift' | 'betweenOnly') => (e: Event) =>
    onchange({ [key]: (e.currentTarget as HTMLInputElement).checked });
</script>

<!-- The second bar: what the diagram draws. -->
<div class="bar">
  {#if lead}
    {@render lead()}
    <span class="sep"></span>
  {/if}
  <span class="cap">edges</span>
  <span class="flex items-center gap-1" role="group" aria-label="edge kinds">
    {#each EDGE_KINDS as k (k)}
      <label class="chip" title="{opts.kinds[k] ? 'Hide' : 'Show'} the {k} edges">
        <input
          type="checkbox"
          checked={opts.kinds[k]}
          onchange={(e) => onchange({ kinds: { ...opts.kinds, [k]: e.currentTarget.checked } })}
        />{k}
      </label>
    {/each}
  </span>
  <label class="check" title="Draw the lines of the selected boxes and of the box under the pointer only">
    <input type="checkbox" checked={opts.onSelection} onchange={flag('onSelection')} />on selection
  </label>
  <label class="check" title="With two or more selected boxes (Shift+click): show the lines between them only. Off: the lines to other boxes stay, weaker.">
    <input type="checkbox" checked={opts.betweenOnly} onchange={flag('betweenOnly')} />between selected
  </label>
  <label class="check" title="Draws each line between the children of the lowest container that holds both of its ends">
    <input type="checkbox" checked={opts.lift} onchange={flag('lift')} />lift
  </label>
  <label class="check" title="Hides a line A→C when a path A→B→C is drawn. The side panel lists all.">
    <input type="checkbox" checked={hideImplied} onchange={(e) => onchange({ implied: e.currentTarget.checked })} />hide implied
    {#if opts.implied === null}<span class="note">(auto)</span>{/if}
  </label>
  <span class="note ml-auto tabular-nums" aria-live="polite">{busy ? 'layout… ' : ''}{linesText(drawn, total, dropped, implied)}</span>
</div>
