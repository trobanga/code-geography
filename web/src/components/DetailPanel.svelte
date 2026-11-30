<script lang="ts">
  import { changeLabel, markedByModule } from '../lib/commit';
  import { boxLines, breakdown } from '../lib/detail';
  import type { Tree } from '../lib/expansion';
  import type { ChangedFiles, FileGroup } from '../lib/files';
  import { CHANGE_SIGN, changeColor, KIND_LETTER, kindColor } from '../lib/kinds';
  import type { View, ViewEdge } from '../lib/types';

  let {
    tree,
    view,
    lines,
    selected,
    selection,
    step,
    onstep,
    tests,
    commit,
    files,
    onselect,
    onreveal,
    onfocus,
  }: {
    tree: Tree;
    view: View;
    /** The lines after lift that the diagram draws or hides as implied: the dependencies of an open container. */
    lines: readonly ViewEdge[];
    /** The one selected box; null with none or with two or more. */
    selected: string | null;
    /** All selected boxes. */
    selection: readonly string[];
    /** What open / close does to the selection now; null: nothing. */
    step: 'open' | 'close' | null;
    onstep: () => void;
    tests: boolean;
    commit: boolean;
    files: ChangedFiles | null;
    onselect: (id: string) => void;
    /** Select a node that may be hidden: open the containers on the path to it. */
    onreveal: (id: string) => void;
    /** Focus on the node and all that it touches. */
    onfocus: (id: string) => void;
  } = $props();

  const node = $derived(selected ? tree.byId.get(selected) : undefined);
  const childCount = $derived(
    selected
      ? (tree.children.get(selected) ?? []).filter((c) => tests || !tree.byId.get(c)?.test).length
      : 0,
  );
  const lists = $derived(selected ? boxLines(view, tree, lines, selected) : { outgoing: [], incoming: [], summed: false });
  const nameOf = (id: string) => tree.label.get(id) ?? id;
  const marked = $derived(commit ? markedByModule(tree, tests, selected) : []);
  /** Files of the selected module, or all files without a selection. */
  const fileGroups = $derived(
    !files ? [] : selected === null ? files.groups : files.groups.filter((g) => g.module === selected),
  );
  const fileCount = $derived(fileGroups.reduce((a, g) => a + g.files.length, 0));
  const unexplainedSource = $derived(fileGroups.some((g) => g.files.some((f) => f.source && !f.explained)));
</script>

{#snippet markedList(groups: { module: string; nodes: string[] }[])}
  {#each groups as grp (grp.module)}
    <div class="mono mt-2 px-2 text-[var(--muted)]">{nameOf(grp.module)}</div>
    {#each grp.nodes as id (id)}
      {@const n = tree.byId.get(id)!}
      <button class="row" onclick={() => onreveal(id)}>
        <span class="mono w-2 shrink-0 font-bold" style="color: {changeColor(n.change!)}" title={n.change}>{CHANGE_SIGN[n.change!]}</span>
        <span class="kind" style="--k: {kindColor(n.kind)}">{KIND_LETTER[n.kind]}</span>
        <span class="mono truncate {n.change === 'removed' ? 'line-through' : ''}" title={id}
          >{#if (n.kind === 'function' || n.kind === 'value') && n.parent}<span class="text-[var(--muted)]">{nameOf(n.parent)}.</span
            >{/if}{nameOf(id)}</span
        >
      </button>
    {/each}
  {/each}
{/snippet}

{#snippet fileList(groups: FileGroup[], heading: boolean)}
  {#each groups as grp (grp.module)}
    {#if heading}
      <div class="mono mt-2 px-2 text-[var(--muted)]">{grp.module === null ? 'outside modules' : nameOf(grp.module)}</div>
    {/if}
    {#each grp.files as f (f.path)}
      <div
        class="flex items-baseline gap-2 px-2 py-[3px]"
        title="{f.path}{f.explained
          ? ' (changed nodes below)'
          : f.source
            ? ' (change outside declarations)'
            : ''}"
      >
        <span class="mono w-2 shrink-0 font-bold" style="color: {changeColor(f.change)}">{CHANGE_SIGN[f.change]}</span>
        <span
          class="mono truncate {f.change === 'removed' ? 'line-through' : ''} {f.explained || !f.source
            ? ''
            : 'italic'}"
          style={f.explained ? '' : 'color: var(--muted)'}
          >{f.rel.slice(f.rel.lastIndexOf('/') + 1)}{#if f.rel.includes('/')}<span class="text-[var(--muted)]">{' '}{f.rel.slice(0, f.rel.lastIndexOf('/'))}</span
            >{/if}</span
        >
        {#if f.source && !f.explained}<span class="note ml-auto shrink-0">no node</span>{/if}
      </div>
    {/each}
  {/each}
  {#if unexplainedSource}
    <div class="note mt-1 px-2">
      "no node": a source file whose change no declaration shows (imports, comments, formatting outside declarations).
    </div>
  {/if}
{/snippet}

{#snippet section(title: string, count: number)}
  <h3 class="cap mt-4 mb-1 flex items-baseline gap-1.5 border-b border-[var(--line)] px-2 pb-1">
    {title}<span class="font-normal tabular-nums">{count}</span>
  </h3>
{/snippet}

{#snippet edgeList(title: string, edges: ViewEdge[], other: (e: ViewEdge) => string)}
  {@render section(title, edges.length)}
  {#each edges as e (e.from + '>' + e.to)}
    {@const id = other(e)}
    {@const k = tree.byId.get(id)?.kind}
    <button class="row flex-col !items-stretch !gap-0" onclick={() => onselect(id)}>
      <span class="flex items-baseline gap-2">
        {#if k}<span class="kind" style="--k: {kindColor(k)}">{KIND_LETTER[k]}</span>{/if}
        <span class="mono truncate" title={id}>{nameOf(id)}</span>
        {#if commit && changeLabel(e)}
          <span class="mono ml-auto font-bold tabular-nums" style="color: var(--c-{e.added >= e.removed ? 'added' : 'removed'})"
            >{changeLabel(e)}</span
          >
          <span class="mono tabular-nums">{e.count}</span>
        {:else}
          <span class="mono ml-auto tabular-nums">{e.count}</span>
        {/if}
      </span>
      <span class="note pl-[23px]">{breakdown(e.kinds)}</span>
    </button>
  {/each}
{/snippet}

<aside class="w-80 shrink-0 overflow-y-auto border-l border-[var(--line)] bg-[var(--panel)] px-2 py-3">
  {#if node}
    <div class="px-2">
      <div class="flex items-baseline gap-2">
        <span class="kind" style="--k: {kindColor(node.kind)}">{KIND_LETTER[node.kind]}</span>
        <span class="font-semibold" style="color: {kindColor(node.kind)}">{node.kind}</span>
        {#if node.test}<span class="note">test</span>{/if}
        {#if commit && node.change}
          <span class="ml-auto font-semibold" style="color: {changeColor(node.change)}">{CHANGE_SIGN[node.change]} {node.change}</span>
        {/if}
      </div>
      <h2 class="mt-1.5 font-mono text-[15px] leading-snug font-semibold break-all">{node.name}</h2>
      <dl class="mono mt-2 grid grid-cols-[auto_1fr] gap-x-3 gap-y-0.5 text-[11.5px]">
        <dt class="font-sans text-[var(--muted)]">id</dt>
        <dd class="break-all">{node.id}</dd>
        {#if node.file}
          <dt class="font-sans text-[var(--muted)]">file</dt>
          <dd class="break-all">
            {node.file}{#if node.span}:{node.span.start_line}-{node.span.end_line}{/if}
          </dd>
        {/if}
        <dt class="font-sans text-[var(--muted)]">children</dt>
        <dd>{childCount}</dd>
      </dl>
      <button class="btn mt-3" onclick={() => onfocus(node.id)}>focus on this</button>
      {#if lists.summed}
        <div class="note mt-3">open: the lines at this box, each a sum over its contents</div>
      {/if}
    </div>
    {@render edgeList('outgoing', lists.outgoing, (e) => e.to)}
    {@render edgeList('incoming', lists.incoming, (e) => e.from)}
    {#if fileCount > 0}
      {@render section('changed files', fileCount)}
      {@render fileList(fileGroups, false)}
    {/if}
    {#if marked.length > 0}
      {@render section('changes below', marked.reduce((a, g) => a + g.nodes.length, 0))}
      {@render markedList(marked)}
    {/if}
  {:else if selection.length > 1}
    <div class="px-2">
      <h2 class="text-[15px] font-semibold">{selection.length} boxes selected</h2>
      <button class="btn mt-2" disabled={step === null} onclick={onstep}>{step ?? 'open'} all</button>
    </div>
    <div class="mt-3">
      {#each selection as id (id)}
        {@const k = tree.byId.get(id)?.kind}
        <button class="row" onclick={() => onselect(id)}>
          {#if k}<span class="kind" style="--k: {kindColor(k)}">{KIND_LETTER[k]}</span>{/if}
          <span class="mono truncate" title={id}>{nameOf(id)}</span>
        </button>
      {/each}
    </div>
  {:else if commit}
    <h3 class="cap flex items-baseline gap-1.5 border-b border-[var(--line)] px-2 pb-1">
      changed<span class="font-normal tabular-nums">{marked.reduce((a, g) => a + g.nodes.length, 0)}</span>
    </h3>
    {@render markedList(marked)}
    {#if fileCount > 0}
      {@render section('changed files', fileCount)}
      {@render fileList(fileGroups, true)}
    {/if}
  {:else}
    <!-- Nothing selected: what a selection gives. -->
    <div class="px-2" data-no-selection>
      <h2 class="font-semibold">No box selected</h2>
      <dl class="mt-3 grid grid-cols-[auto_1fr] items-baseline gap-x-3 gap-y-2 text-[var(--muted)]">
        <dt class="font-medium text-[var(--fg)]">Click</dt>
        <dd>a box, to list its lines here and its source below the diagram</dd>
        <dt class="font-medium text-[var(--fg)]">Shift+click</dt>
        <dd>a second box, to list the code behind the line between the two</dd>
        <dt class="font-medium text-[var(--fg)]">Double-click</dt>
        <dd>a box, to open or close it</dd>
        <dt class="font-medium text-[var(--fg)]">+ and −</dt>
        <dd>on the keyboard, to open one layer more or less</dd>
      </dl>
    </div>
  {/if}
</aside>
