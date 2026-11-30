<script lang="ts">
  import type { Tree } from '../lib/expansion';
  import type { Focus } from '../lib/focus';

  let {
    tree,
    focus,
    rest,
    unfolded,
    onneighbors,
    onclear,
  }: {
    tree: Tree;
    focus: Focus;
    /** Folded children per container, from the view. */
    rest: Record<string, number> | undefined;
    /** Number of containers that show all children. */
    unfolded: number;
    onneighbors: (v: boolean) => void;
    onclear: () => void;
  } = $props();

  const what = $derived(
    [...(focus.changes ? ['changes'] : []), ...focus.nodes.map((id) => tree.label.get(id) ?? id)].join(', '),
  );
  const folded = $derived(Object.values(rest ?? {}).reduce((a, n) => a + n, 0));
  const boxes = $derived(Object.keys(rest ?? {}).length);
</script>

<div class="bar tabular-nums">
  <span class="cap">focus</span>
  <span class="mono min-w-0 truncate font-medium" title={focus.nodes.join(', ')}>{what}</span>
  <span class="note"
    >{folded} folded in {boxes} {boxes === 1 ? 'box' : 'boxes'}{unfolded > 0
      ? `, ${unfolded} unfolded`
      : ''}</span
  >
  <span class="sep"></span>
  <label class="check" title="Also keep the nodes that are one edge away from the focus">
    <input type="checkbox" checked={focus.neighbors} onchange={(e) => onneighbors(e.currentTarget.checked)} />neighbors
  </label>
  <button class="btn" onclick={onclear}>show all</button>
</div>
