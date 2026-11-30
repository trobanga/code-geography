<script lang="ts">
  import { findBoxes, type BoxEntry } from '../lib/boxSearch';
  import { KIND_LETTER, kindColor } from '../lib/kinds';

  let {
    index,
    tests,
    onpick,
  }: {
    index: BoxEntry[];
    tests: boolean;
    onpick: (id: string) => void;
  } = $props();

  let query = $state('');
  let focused = $state(false);
  let active = $state(0);
  let field: HTMLInputElement | undefined = $state();
  let list: HTMLElement | undefined = $state();

  const found = $derived(findBoxes(index, query, tests));
  const open = $derived(focused && query.trim() !== '');

  // The active row stays in view when the arrow keys move it below the edge of the list.
  $effect(() => {
    list?.querySelector(`[data-row="${active}"]`)?.scrollIntoView({ block: 'nearest' });
  });

  const pick = (id: string) => {
    onpick(id);
    query = '';
    active = 0;
  };

  function onkeydown(e: KeyboardEvent) {
    if (e.key === 'ArrowDown') {
      e.preventDefault();
      active = Math.max(0, Math.min(active + 1, found.matches.length - 1));
    } else if (e.key === 'ArrowUp') {
      e.preventDefault();
      active = Math.max(active - 1, 0);
    } else if (e.key === 'Enter') {
      const m = found.matches[active];
      if (m) pick(m.id);
    } else if (e.key === 'Escape') {
      query = '';
      field?.blur();
    }
  }
</script>

<div class="relative tabular-nums" data-box-search>
  <svg viewBox="0 0 16 16" class="pointer-events-none absolute top-1/2 left-2 h-3.5 w-3.5 -translate-y-1/2 text-[var(--muted)]" aria-hidden="true">
    <circle cx="7" cy="7" r="4.5" fill="none" stroke="currentColor" stroke-width="1.5" />
    <path d="M10.5 10.5L14 14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" />
  </svg>
  <input
    bind:this={field}
    bind:value={query}
    class="field w-64 !pl-7"
    type="text"
    spellcheck="false"
    autocomplete="off"
    placeholder="find a box"
    aria-label="find a box by name"
    role="combobox"
    aria-autocomplete="list"
    aria-expanded={open}
    aria-controls="box-list"
    aria-activedescendant={open && found.matches[active] ? `box-opt-${active}` : undefined}
    data-box-query
    onfocus={() => (focused = true)}
    onblur={() => (focused = false)}
    oninput={() => (active = 0)}
    {onkeydown}
  />
  {#if open}
    <div bind:this={list} class="menu absolute top-full right-0 z-30 mt-1 max-h-96 w-[34rem] max-w-[90vw] overflow-y-auto p-1" data-box-list>
      {#if found.matches.length === 0}
        <div class="note px-2 py-1" data-box-none>no box with that name</div>
      {:else}
        <!-- Focus stays in the field (mousedown keeps it there); the field names the active option. -->
        <ul id="box-list" role="listbox" aria-label="matching boxes">
          {#each found.matches as m, i (m.id)}
            <li
              id="box-opt-{i}"
              class="row cursor-pointer {i === active ? 'is-active' : ''}"
              role="option"
              aria-selected={i === active}
              data-box={m.id}
              data-row={i}
              title={m.path === '' ? m.name : `${m.path} › ${m.name}`}
              onmousedown={(e) => {
                e.preventDefault();
                pick(m.id);
              }}
            >
              <span class="kind" style="--k: {kindColor(m.kind)}">{KIND_LETTER[m.kind]}</span>
              <span class="mono shrink-0 font-medium">{m.name}</span>
              <span class="mono min-w-0 flex-1 truncate text-[var(--muted)]">{m.path}</span>
              {#if m.hidden}
                <span class="shrink-0 rounded-sm border border-[var(--line-strong)] px-1 text-[11px] text-[var(--muted)]" data-box-test>test</span>
              {/if}
            </li>
          {/each}
        </ul>
        {#if found.total > found.matches.length}
          <div class="note px-2 py-1" data-box-more>{found.total - found.matches.length} more, type more of the name</div>
        {/if}
      {/if}
    </div>
  {/if}
</div>
