<script lang="ts">
  import type { Branch } from '../lib/forge';
  import { filterBranches } from '../lib/menuSearch';

  let {
    branches,
    status,
    current,
    head,
    onpick,
  }: {
    /** null: not listed yet. */
    branches: Branch[] | null;
    /** A message above the list, e.g. while it loads or after it failed. */
    status: string | null;
    /** The branch picked from this menu; null when the commit shown came another way. */
    current: string | null;
    /** The full sha of the commit shown; marks each branch at it when `current` is null. */
    head: string | null;
    onpick: (name: string) => void;
  } = $props();

  let query = $state('');
  let field: HTMLInputElement | undefined = $state();
  const found = $derived(branches ? filterBranches(branches, query) : []);

  $effect(() => field?.focus());

  const marked = (b: Branch) => (current !== null ? b.name === current : b.sha === head);
</script>

<div class="menu overflow-hidden tabular-nums" data-branches>
  <div class="flex items-center gap-3 border-b border-[var(--line)] p-2">
    <input
      bind:this={field}
      bind:value={query}
      class="field min-w-0 flex-1"
      type="text"
      spellcheck="false"
      autocomplete="off"
      placeholder="filter by parts of the name"
      aria-label="filter the branches"
      data-branch-query
      onkeydown={(e) => {
        // Enter: the first branch of the list, which is the best match.
        if (e.key === 'Enter' && query.trim() !== '' && found.length > 0) onpick(found[0].name);
      }}
    />
    {#if branches && query.trim() !== ''}
      <span class="note shrink-0" data-branch-count>{found.length} of {branches.length}</span>
    {/if}
  </div>
  <div class="max-h-[50vh] overflow-y-auto p-1" role="listbox" aria-label="branches">
    {#if status}
      <div class="note px-2 py-1">{status}</div>
    {/if}
    {#if branches}
      {#if found.length === 0}
        <div class="note px-2 py-1">{branches.length === 0 ? 'no branches' : `no match among the ${branches.length} branches`}</div>
      {:else}
        <ul>
          {#each found as b (b.name)}
            <li>
              <button
                class="row {marked(b) ? 'is-current' : ''}"
                role="option"
                aria-selected={marked(b)}
                data-branch={b.name}
                title={b.sha}
                onclick={() => onpick(b.name)}
              >
                <span class="w-3 shrink-0 text-[var(--accent)]" aria-hidden="true">{marked(b) ? '●' : ''}</span>
                <span class="mono min-w-0 flex-1 truncate">{b.name}</span>
                <code class="shrink-0 font-normal text-[var(--muted)]">{b.sha.slice(0, 7)}</code>
              </button>
            </li>
          {/each}
        </ul>
      {/if}
    {/if}
  </div>
</div>
