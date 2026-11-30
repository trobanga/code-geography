<script lang="ts">
  import type { CommitTotals } from '../lib/commit';
  import type { ChangedFiles } from '../lib/files';

  let {
    diff,
    totals,
    files,
    changesOnly,
    onchanges,
    together,
    ontogether,
    onopen,
    label = true,
  }: {
    diff: { base: string; head: string };
    totals: CommitTotals;
    files: ChangedFiles | null;
    changesOnly: boolean;
    onchanges: (v: boolean) => void;
    /** With changes only: the changed boxes together, the others next to them. */
    together: boolean;
    ontogether: (v: boolean) => void;
    onopen: () => void;
    /** False: the line above names the commit (a repository of a forge), so this strip holds the counts only. */
    label?: boolean;
  } = $props();

  const hiddenFiles = $derived(files?.hidden ?? 0);
  const hidden = $derived(totals.hidden.nodes + totals.hidden.edges + hiddenFiles > 0);
  /** Zero counts stay in place but recede. */
  const tint = (n: number, k: string) => (n > 0 ? `color: var(--c-${k})` : 'color: var(--muted)');
</script>

{#snippet counts(name: string, c: { added: number; removed: number; modified?: number })}
  <span class="flex items-baseline gap-1.5">
    <span class="cap">{name}</span>
    <span class="mono flex gap-1.5 font-medium">
      <span style={tint(c.added, 'added')}>+{c.added}</span>
      <span style={tint(c.removed, 'removed')}>−{c.removed}</span>
      {#if c.modified !== undefined}<span style={tint(c.modified, 'modified')}>~{c.modified}</span>{/if}
    </span>
  </span>
{/snippet}

<div class="bar tabular-nums">
  {#if label}
    <span class="cap">commit</span>
    <span class="mono">{diff.base} → {diff.head}</span>
    <span class="sep"></span>
  {/if}
  {@render counts('nodes', totals.nodes)}
  {@render counts('edges', { added: totals.edges.added, removed: totals.edges.removed })}
  {#if files}
    {@render counts('files', files.totals)}
  {/if}
  {#if hidden}
    <span class="note"
      >{totals.hidden.nodes} nodes, {totals.hidden.edges} edges{files ? `, ${hiddenFiles} files` : ''} more in test code</span
    >
  {/if}
  <span class="sep"></span>
  <label class="check" title="Draws the changed lines only and dims the boxes without a change">
    <input type="checkbox" checked={changesOnly} onchange={(e) => onchanges(e.currentTarget.checked)} />changes only
  </label>
  <label class="check" title="Lays out the changed boxes together and the others next to them. Without it, each box stays where it is.">
    <input type="checkbox" checked={together} disabled={!changesOnly} onchange={(e) => ontogether(e.currentTarget.checked)} />together
  </label>
  <button class="btn" onclick={onopen} title="Opens down to the changed types. A second click opens the changed types also.">open changed</button>
</div>
