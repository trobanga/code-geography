<script lang="ts">
  import type { Source } from '../lib/hash';
  import OpenButtons from './OpenButtons.svelte';
  import BoxSearch from './BoxSearch.svelte';
  import type { BoxEntry } from '../lib/boxSearch';
  import type { Collect } from '../lib/walk';
  import type { TokenField } from '../lib/tokenStore';

  let {
    src,
    hasCommit,
    onsrc,
    tests,
    open = true,
    onfile,
    ondir,
    onrepo,
    auth,
    search,
  }: {
    /** null: a file opened from disk. */
    src: Source | null;
    hasCommit: boolean;
    onsrc: (s: Source) => void;
    tests: boolean;
    /** False on the start screen, which holds these controls itself. */
    open?: boolean;
    onfile: (f: File) => void;
    ondir: (collect: Collect) => void;
    onrepo: (input: string) => void;
    auth: TokenField;
    /** The box search; null while there is no graph. */
    search: { index: BoxEntry[]; onpick: (id: string) => void } | null;
  } = $props();
</script>

<!-- The first bar: what is shown (the sources), and the way to a box by its name. -->
<header class="bar">
  <div class="flex items-center gap-2 pr-1">
    <!-- The mark of the favicon: an open container with a child, a closed one, the edge between them. -->
    <svg viewBox="0 0 32 32" class="h-5 w-5" aria-hidden="true">
      <rect x="3" y="4" width="16" height="15" rx="2" fill="color-mix(in srgb, var(--k-module) 12%, transparent)" stroke="var(--k-module)" stroke-width="2" />
      <rect x="7" y="9" width="8" height="6" rx="1" fill="var(--k-type)" />
      <rect x="19" y="21" width="10" height="8" rx="2" fill="color-mix(in srgb, var(--k-module) 12%, transparent)" stroke="var(--k-module)" stroke-width="2" />
      <path d="M11 15v10h5" fill="none" stroke="var(--accent)" stroke-width="2.5" />
      <path d="M15 21.5l4.5 3.5-4.5 3.5z" fill="var(--accent)" />
    </svg>
    <!-- The start screen has the name as its heading. -->
    {#if open}<span class="text-[14px] font-bold tracking-tight">code-geography</span>{/if}
  </div>
  <div class="seg" role="group" aria-label="what the diagram shows">
    {#each ['graph', 'commit'] as const as s (s)}
      <button
        class={src === s ? 'is-on' : ''}
        aria-pressed={src === s}
        disabled={s === 'commit' && !hasCommit}
        title={s === 'graph' ? 'The code base as it is' : hasCommit ? 'The code base with the changes of a commit marked' : 'No commit to show for this source'}
        onclick={() => onsrc(s)}>{s}</button
      >
    {/each}
  </div>
  {#if open}
    <span class="sep"></span>
    <OpenButtons btn="btn" {onfile} {ondir} {onrepo} {auth} />
  {/if}
  {#if search}
    <div class="ml-auto">
      <BoxSearch index={search.index} {tests} onpick={search.onpick} />
    </div>
  {/if}
</header>
