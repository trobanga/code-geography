<script lang="ts">
  import { CHANGE_SIGN, changeColor, KIND_LETTER, kindColor } from '../lib/kinds';
  import { NODE_KINDS } from '../lib/types';

  /** `commit`: the diagram shows an overlay, so the marks of a change are part of the legend. */
  let { commit }: { commit: boolean } = $props();
</script>

<!-- The legend of the map, in a corner of the diagram: what a letter and a mark stand for. -->
<div
  class="on-map pointer-events-none bottom-3 left-3 !flex-col !items-start !gap-1 border border-[var(--line)] bg-[var(--panel)] px-2.5 py-1.5 text-[12px] text-[var(--muted)]"
  data-legend
>
  <div class="flex items-center gap-3">
    {#each NODE_KINDS as k (k)}
      <span class="flex items-baseline gap-1.5"><span class="kind" style="--k: {kindColor(k)}">{KIND_LETTER[k]}</span>{k}</span>
    {/each}
  </div>
  {#if commit}
    <div class="flex items-center gap-3">
      {#each ['added', 'removed', 'modified'] as const as c (c)}
        <span class="flex items-baseline gap-1.5"
          ><span class="mono w-[15px] text-center font-bold" style="color: {changeColor(c)}">{CHANGE_SIGN[c]}</span>{c}</span
        >
      {/each}
    </div>
  {/if}
</div>
