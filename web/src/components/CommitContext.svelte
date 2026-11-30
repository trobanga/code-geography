<script lang="ts">
  import { commitContext, commitView, type ContextCache, type ContextState } from '../lib/commitContext';
  import type { CommitSource, Repo } from '../lib/forge';
  import type { Range } from '../lib/forgeDiff';

  let { source, repo, range, cache }: { source: CommitSource; repo: Repo; range: Range; cache: ContextCache } = $props();

  let st = $state.raw<ContextState>({ open: false, commits: null, total: 0, status: null, failed: false, current: null, pulls: null, pullStatus: null, pullFailed: false });
  // One context per strip; App.svelte keys the strip by the commit, so the props are read once.
  // svelte-ignore state_referenced_locally
  const ctx = commitContext({ source, repo, range, cache, onState: (s) => (st = s) });
  // svelte-ignore state_referenced_locally
  const links = source.links(repo);

  const view = $derived.by(() => {
    const c = st.commits?.find((x) => x.sha === st.current);
    return c ? commitView(links, repo, c, st.pulls ?? []) : null;
  });
  const link = 'link';
</script>

<div class="border-b border-[var(--line)] bg-[var(--panel)] px-3 py-1.5">
  <button type="button" class="btn caret {st.open ? 'is-open' : ''}" aria-expanded={st.open} onclick={() => ctx.toggle()}>message</button>
  {#if st.open}
    <div class="mt-2 max-h-[40vh] max-w-[80ch] overflow-auto pb-1">
      {#if st.status}
        <div class={st.failed ? 'text-[var(--danger)]' : 'note'}>{st.status}</div>
      {/if}
      {#if st.commits && st.commits.length > 1}
        <ul class="mb-2">
          {#each st.commits as c (c.sha)}
            <li>
              <button type="button" class="row {c.sha === st.current ? 'is-current' : ''}" onclick={() => ctx.openCommit(c.sha)}>
                <code class="shrink-0 font-normal text-[var(--muted)] tabular-nums">{c.sha.slice(0, 7)}</code>
                <span class="min-w-0 truncate">{c.title}</span>
              </button>
            </li>
          {/each}
        </ul>
        {#if st.total > st.commits.length}
          <div class="note">{st.commits.length} of {st.total} commits listed</div>
        {/if}
      {/if}
      {#if view}
        <div class="mt-1 flex items-baseline gap-2">
          <a class="mono tabular-nums {link}" href={view.url} target="_blank" rel="noopener noreferrer">{view.short}</a>
          <span class="text-[14px] font-semibold">{view.title}</span>
        </div>
        {#if view.body}
          <pre class="mt-1 font-[inherit] text-[13px] whitespace-pre-wrap">{view.body}</pre>
        {/if}
        {#if st.pullStatus}
          <div class={st.pullFailed ? 'text-[var(--danger)]' : 'note'}>{st.pullStatus}</div>
        {/if}
        {#if view.pulls.length > 0}
          <div class="cap mt-2">pull requests</div>
          <ul>
            {#each view.pulls as p (p.number)}
              <li>
                <a class={link} href={p.url} target="_blank" rel="noopener noreferrer">{p.label} {p.title}</a>
                <span class="note">{p.state}</span>
              </li>
            {/each}
          </ul>
        {/if}
        {#if view.refs.length > 0}
          <div class="cap mt-2">references</div>
          <ul>
            {#each view.refs as r (r.url)}
              <li><a class={link} href={r.url} target="_blank" rel="noopener noreferrer">{r.label}</a></li>
            {/each}
          </ul>
        {/if}
      {/if}
    </div>
  {/if}
</div>
