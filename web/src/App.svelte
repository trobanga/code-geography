<script lang="ts">
  import { onMount, tick, untrack } from 'svelte';
  import CommitList from './components/CommitList.svelte';
  import BranchList from './components/BranchList.svelte';
  import CommitContext from './components/CommitContext.svelte';
  import CommitStrip from './components/CommitStrip.svelte';
  import { contextCache } from './lib/commitContext';
  import DetailPanel from './components/DetailPanel.svelte';
  import Diagram from './components/Diagram.svelte';
  import EdgeBar from './components/EdgeBar.svelte';
  import FocusBar from './components/FocusBar.svelte';
  import OpenButtons from './components/OpenButtons.svelte';
  import SourcePanel from './components/SourcePanel.svelte';
  import Survey from './components/Survey.svelte';
  import Toolbar from './components/Toolbar.svelte';
  import DepthControls from './components/DepthControls.svelte';
  import Legend from './components/Legend.svelte';
  import type { Offset } from './lib/drag';
  import { DEFAULT_EDGE_OPTIONS, edgePipeline, painted, type Drawn, type EdgeOptions } from './lib/edgeOptions';
  import { toElkGraph } from './lib/elkGraph';
  import { boxIndex } from './lib/boxSearch';
  import { activeBoxes, commitTotals, inTestCode, openChangedStep } from './lib/commit';
  import { changedFiles } from './lib/files';
  import { openOrClose, pick } from './lib/selection';
  import { focusActive, focusOn, NO_FOCUS, type Focus } from './lib/focus';
  import {
    buildTree,
    collapse,
    deeper,
    levelExpanded,
    levelUnfolded,
    mustConfirm,
    revealDepth,
    splitByLevel,
    stepBack,
    stepForward,
    type Depth,
    type DepthStep,
    type Tree,
  } from './lib/expansion';
  import { depthKey } from './lib/keys';
  import { cover } from './lib/cover';
  import { decodeHash, encodeHash, freshHash, sourceUrl, type Source } from './lib/hash';
  import { openCache, type Repo, type TextCache } from './lib/forge';
  import { commitRows } from './lib/forgeDiff';
  import { forgeSession, NO_FORGE, shaOf, shownBase, type ForgeState } from './lib/forgeSession';
  import { forgeOfRepo, parseSource } from './lib/forges';
  import { tokenStore, type TokenField } from './lib/tokenStore';
  import { diffInWorker, indexInWorker, localRepoWorker, type LocalRepoWorker } from './lib/indexProject';
  import { openLocal } from './lib/localGit';
  import { localSession, NO_LOCAL, type LocalState } from './lib/localSession';
  import { inputError, summarize, type Summary } from './lib/project';
  import { collectDir, fromEntry, type Collect, type DirEntry } from './lib/walk';
  import { runLayout, type Layout } from './lib/layout';
  import { sourceReader, textReader, type SourceTexts } from './lib/source';
  import type { Graph, GraphEdge, Level, View } from './lib/types';
  import init, { Explorer, isInput } from './lib/wasm/cg_wasm.js';

  // An import that a use covers is a duplicate, so the view never counts it (ADR 13).
  const MERGE_IMPORTS = true;
  // A container with packages and other children shows its packages and one placeholder (ADR 19).
  const FOLD_MIXED = true;

  let error = $state<string | null>(null);
  let graph = $state.raw<Graph | null>(null);
  /** null: a file, a directory or a GitHub repository. */
  let src = $state<Source | null>('graph');
  /** The repository of a forge shown (ADR 0020, 0021); `at` is null for any other source. */
  let fs = $state.raw<ForgeState>(NO_FORGE);
  let forgeCache: Promise<TextCache> | null = null;
  // Storage getters, since reading `sessionStorage` itself throws where site data is blocked.
  const tokens = tokenStore(
    () => globalThis.sessionStorage,
    () => globalThis.localStorage,
  );
  const net = { fetch: (url: string, i?: Parameters<typeof fetch>[1]) => fetch(url, i) };
  // A new forge per call, with the token of its origin as stored now (ADR 0022).
  const forgeOf = (repo: Repo) => forgeOfRepo(repo, net, repo.origin === undefined ? undefined : tokens.get(repo.origin));
  const contexts = contextCache();
  const forge = forgeSession({
    forge: forgeOf,
    parse: parseSource,
    cache: () => (forgeCache ??= openCache()),
    isInput,
    ready: init,
    index: indexInWorker,
    diff: diffInWorker,
    begin,
    phase: (p) => (phase = p),
    fail: (m) => {
      error = m;
      // Opened from the hash with nothing to show: offer the open buttons.
      if (!tree) missing = true;
    },
    show: (text, summary, hash) => loadOpened(text, summary, hash, 'forge'),
    hash: () => location.hash,
    onState: (s) => (fs = s),
  });
  /** The local repository with history shown (ADR 0040): one worker keeps its git repository for the list and the overlays. */
  let ls = $state.raw<LocalState>(NO_LOCAL);
  const local = localSession({
    begin,
    phase: (p) => (phase = p),
    fail: (m) => (error = m),
    show: (text, summary, texts) => loadOpened(text, summary, undefined, 'local', texts),
    onState: (s) => (ls = s),
  });
  /** The origin of a non-GitHub repository that the hash asks for: its token field shows also when the open failed. */
  let hashOrigin = $state<string | null>(null);
  let tokenRev = $state(0);
  const auth: TokenField = $derived({
    origin: fs.repo?.origin ?? hashOrigin,
    rev: tokenRev,
    kept: (o) => tokens.kept(o),
    save: (o, t, keep) => {
      tokens.set(o, t, keep);
      tokenRev++;
    },
    forget: (o) => {
      tokens.forget(o);
      tokenRev++;
      (forgeCache ??= openCache()).then((c) => c.clear()).catch(() => {});
    },
    retry: () => followForgeHash(location.hash, true),
  });
  /** /graph.json is missing: show the start screen. */
  let missing = $state(false);
  /** What an opened directory gave; null for any other source. */
  let project = $state.raw<Summary | null>(null);
  /** Progress of opening a directory, e.g. "reading 307 files". */
  let phase = $state<string | null>(null);
  let openSeq = 0;
  let hasCommit = $state(false);
  let explorer = $state.raw<Explorer | null>(null);
  let tree = $state.raw<Tree | null>(null);
  let expanded = $state.raw<Set<string>>(new Set());
  /** Containers that show all children in spite of the kind fold or the focus (ADR 0019, 0011). */
  let unfolded = $state.raw<Set<string>>(new Set());
  let tests = $state(false);
  let focus = $state.raw<Focus>(NO_FOCUS);
  // Deep state: each consumer tracks only the fields it reads, so O1 does not trigger a layout.
  let opts = $state<EdgeOptions>({ ...DEFAULT_EDGE_OPTIONS, kinds: { ...DEFAULT_EDGE_OPTIONS.kinds } });
  /** The selected boxes, in the order of selection; Shift+click adds or removes one. */
  let selected = $state.raw<string[]>([]);
  let hoverNode = $state<string | null>(null);
  let offsets = $state.raw<Map<string, Offset>>(new Map());
  /** A layout together with the edge list it was computed for. */
  let laid = $state.raw<{ layout: Layout; drawn: Drawn } | null>(null);
  let busy = $state(false);
  /** A step that replaces the whole picture is in progress: the diagram is covered from before its cut to its layout. */
  let stepping = $state(false);
  const stepCover = cover({
    // The frame after the next one starts: the cover is on the screen then.
    paint: () => new Promise<void>((r) => requestAnimationFrame(() => setTimeout(r))),
    show: (on) => (stepping = on),
  });
  /** Runs a step behind the cover; `run` tells whether it changed the depth. */
  function covered(run: () => boolean) {
    stepCover.step(run).catch((e) => (error = `step failed: ${e instanceof Error ? e.message : String(e)}`));
  }
  let fitNext = true;
  /** A container that the user opened or closed: its box is brought into view after the next layout. */
  let inViewNext: string | null = null;
  let seq = 0;
  let lastHash = '';
  let diagram: ReturnType<typeof Diagram> | undefined = $state();

  /**
   * Nodes that the plain cut shows with every container open: without test code it drops the
   * containers of test code only, which no level button and no "+" can make visible.
   */
  const shown = $derived.by(() => {
    if (!explorer || !tree || tests) return undefined;
    const all = JSON.parse(explorer.view([...tree.children.keys()], false, MERGE_IMPORTS)) as View;
    return new Set(all.nodes);
  });
  const boxes = $derived(tree ? boxIndex(tree) : null);
  const hashState = $derived(tree ? splitByLevel(tree, expanded, shown, unfolded) : null);
  const extra = $derived(hashState ? hashState.open.length + hashState.unfold.length : 0);
  const activeLevel = $derived(hashState && extra === 0 ? hashState.level : null);
  const partialLevel = $derived(hashState && extra > 0 ? { level: hashState.level, extra } : null);

  // O4 is part of the WASM view.
  // Always the focus cut of ADR 0011 with the kind fold of ADR 0019; with an empty focus it
  // folds by kind only.
  function cut(ex: Explorer, d: Depth): View {
    const f = focus;
    const json = ex.focusView(
      [...d.expanded],
      tests,
      MERGE_IMPORTS,
      f.nodes,
      f.changes && graph?.diff != null,
      f.neighbors,
      [...d.unfolded],
      FOLD_MIXED,
    );
    return JSON.parse(json) as View;
  }
  const depth = $derived<Depth>({ expanded, unfolded });
  /** What open / close does to the selected boxes now. */
  const selectionStep = $derived.by(() => {
    const next = tree && view ? openOrClose(tree, expanded, view.expandable, selected) : null;
    return next ? { expanded: next, step: next.size > expanded.size ? ('open' as const) : ('close' as const) } : null;
  });
  const view = $derived(explorer && tree ? cut(explorer, depth) : null);
  /** What "+" would give; equal to `depth` when nothing visible can open or unfold. */
  const deeperSet = $derived(view && tree ? deeper(tree, view, depth, shown) : depth);
  const canDeeper = $derived(deeperSet.expanded.size > expanded.size || deeperSet.unfolded.size > unfolded.size);
  /** "+" history, so that "−" right after it returns to the same set (see `stepBack`). */
  let steps: DepthStep[] = [];
  /** "+" or a level button that waits for a second click, valid only for the view it was asked in. */
  let asked = $state.raw<{ step: Level | 'deeper'; from: View; boxes: number } | null>(null);
  const pending = $derived(asked && asked.from === view ? asked : null);
  const askBoxes = $derived(pending?.step === 'deeper' ? pending.boxes : null);
  const askLevel = $derived(pending && pending.step !== 'deeper' ? { level: pending.step, boxes: pending.boxes } : null);
  const diff = $derived(graph?.diff ?? null);
  // Without a commit graph the option has no effect, even when the hash carries it.
  const changesOnly = $derived(diff !== null && opts.changesOnly);
  /** Changes together: the layout gets the changed lines only and puts the active boxes together. */
  const together = $derived(changesOnly && opts.changesTogether);
  // O2 → O3.
  const drawn = $derived(view && tree ? edgePipeline(view.edges, tree, opts, focusActive(focus), together) : null);
  const totals = $derived(graph && tree && diff ? commitTotals(graph, tree, tests) : null);
  const files = $derived(graph && tree && diff?.files ? changedFiles(graph, tree, tests) : null);
  /** Per module box: number of changed files that the test-code switch shows. */
  const fileCounts = $derived(
    new Map((files?.groups ?? []).flatMap((g) => (g.module === null ? [] : [[g.module, g.files.length] as const]))),
  );
  const active = $derived(together && view && tree && drawn ? activeBoxes(tree, view.changes, fileCounts, drawn.edges) : undefined);
  const paintedCount = $derived(
    laid
      ? laid.layout.edges.filter((le) =>
          painted(laid!.drawn.edges[le.index], opts.onSelection, selected, hoverNode, changesOnly),
        ).length
      : 0,
  );

  // The source view (ADR 0031). Three values, so that another change of `fs` makes no new reader.
  const sourceAt = $derived(fs.at);
  const sourceRepo = $derived(fs.repo);
  const sourceBase = $derived(shownBase(fs));
  /** The texts of the local directory shown, kept from its index (CG-12); null for any other graph. */
  let localTexts = $state.raw<SourceTexts | null>(null);
  /** Reads the lines of a node of the repository shown; null: the graph has no texts. */
  const readSource = $derived(
    sourceAt && sourceRepo
      ? sourceReader({
          forge: () => forgeOf(sourceRepo),
          repo: sourceRepo,
          cache: () => (forgeCache ??= openCache()),
          head: shaOf(sourceAt),
          base: sourceBase,
        })
      : localTexts
        ? textReader(localTexts)
        : null,
  );
  /** The edges behind the line from one box to another, from the graph in WASM. */
  const between = (from: string, to: string) =>
    explorer ? (JSON.parse(explorer.edgesBetween(from, to, tests, MERGE_IMPORTS)) as GraphEdge[]) : [];

  async function load(text: string, hash = location.hash) {
    if (!(await swapGraph(text))) return;
    offsets = new Map();
    // The layout of the graph before this one does not fit the new one.
    laid = null;
    error = null;
    applyHash(hash);
  }

  /**
   * Puts the graph of `text` in place of the one shown and nothing else: the open containers, the selection,
   * the offsets, the hash, the viewport and the layout (until the one of the new view lands) stay. Alone it
   * serves the overlay that follows the plain index of a local directory, which holds every node of it
   * (CG-16). null: the graph cannot load, the error is shown.
   */
  async function swapGraph(text: string): Promise<Graph | null> {
    try {
      await init();
      const g = JSON.parse(text) as Graph;
      const ex = new Explorer(text);
      explorer?.free();
      explorer = ex;
      graph = g;
      tree = buildTree(g.nodes);
      return g;
    } catch (e) {
      error = `cannot load graph: ${e instanceof Error ? e.message : String(e)}`;
      return null;
    }
  }

  function applyHash(hash: string) {
    if (!tree) return;
    const s = decodeHash(hash);
    tests = s.tests;
    Object.assign(opts, s.edges);
    expanded = new Set([...levelExpanded(tree, s.level, shown), ...s.open]);
    unfolded = new Set([...levelUnfolded(tree, s.level, shown), ...(s.unfold ?? [])]);
    focus = s.focus ?? NO_FOCUS;
    fitNext = true;
  }

  async function fetchSource(s: Source) {
    try {
      const r = await fetch(sourceUrl(s));
      // The dev and preview servers answer a missing file with index.html.
      if (s === 'graph' && !tree && (r.status === 404 || !r.headers.get('content-type')?.includes('json'))) {
        missing = true;
        return;
      }
      if (!r.ok || !r.headers.get('content-type')?.includes('json')) throw new Error(`HTTP ${r.status}`);
      const text = await r.text();
      src = s;
      forge.forget();
      local.forget();
      localTexts = null;
      selected = [];
      project = null;
      await load(text);
    } catch (e) {
      error = `cannot load /${s}.json: ${e instanceof Error ? e.message : String(e)}`;
    }
  }

  /**
   * Replaces the graph by one opened from disk or a forge: by default nothing open, no focus, no
   * selection. `keep`: the session that shows it stays, a forge repository or a local one (ADR
   * 0040); every other session ends. `texts`: those of a local directory, for the source view.
   */
  async function loadOpened(
    text: string,
    summary: Summary | null,
    hash = freshHash(location.hash),
    keep: 'forge' | 'local' | false = false,
    texts: SourceTexts | null = null,
  ) {
    if (keep !== 'local') local.forget();
    if (keep === false) forge.forget();
    localTexts = texts;
    selected = [];
    src = null;
    project = summary;
    await load(text, hash);
    if (graph) missing = false;
  }

  /** Starts an open of a directory or a repository; the result tells whether it is still the latest. */
  function begin() {
    const my = ++openSeq;
    return () => my === openSeq;
  }

  /**
   * Indexes the Java, Rust, Clojure, Elixir and TypeScript sources of a chosen directory in a worker (ADR 0015). Only inputs are read.
   * The plain diagram shows as soon as the index is there; the read of `.git` runs beside it, and the commit list and the
   * marks of the uncommitted changes follow when git is ready (CG-16, ADR 0039, 0040).
   */
  async function openDirectory(collect: Collect) {
    const current = begin();
    /** The worker that indexes and then keeps the git repository for the commit list (ADR 0040); closed unless the local session takes it. */
    let worker: LocalRepoWorker | null = null;
    let handed = false;
    try {
      await init();
      const t0 = performance.now();
      phase = 'scanning';
      const chosen = await collect(isInput, (n) => {
        if (current()) phase = `scanning: ${n} directories`;
      });
      if (!current()) return;
      console.info(`scanned ${chosen.root}: ${chosen.inputs.length} inputs ${Math.round(performance.now() - t0)} ms`);
      const err = inputError(chosen);
      if (err) {
        error = err;
        phase = null;
        return;
      }
      phase = `reading ${chosen.inputs.length} files of ${chosen.root}`;
      // Started now, it loads its WASM while the files are read.
      const mine = (worker = localRepoWorker());
      const paths = chosen.inputs.map((i) => i.path);
      const reading = Promise.all(chosen.inputs.map((i) => i.file.text()));
      // The read of .git starts now, after the reads of the sources were asked for (for an <input> its first step walks
      // every file listed), and runs beside them and the index. `openLocal` takes its failure as a note.
      const git = chosen.git();
      git.catch(() => {});
      const texts = await reading;
      if (!current()) return;
      phase = `indexing ${chosen.inputs.length} files of ${chosen.root}`;
      // The texts of the index stay for the source view: a file read again could have changed (CG-12).
      const head = new Map(paths.map((p, i) => [p, texts[i]]));
      handed = true;
      await openLocal({ paths, texts, rootName: chosen.root }, git, mine, {
        show: async (plain) => {
          if (!current()) return null;
          const g = JSON.parse(plain.graphText) as Graph;
          console.info(`indexed ${chosen.root}: ${g.nodes.length} nodes ${g.edges.length} edges ${Math.round(performance.now() - t0)} ms`);
          phase = null;
          const summary = summarize(chosen.root, paths, g, plain.report);
          await loadOpened(plain.graphText, summary, undefined, false, { head });
          // Another source shown while this one loaded: it ended the local session before `expect` below could start.
          if (project !== summary) return null;
          // No `current()` from here on: `loadOpened` ends the forge session, whose `cancel` starts a new open of its own. A later
          // open of another source ends this expectation in its own `loadOpened`.
          return local.expect();
        },
        // The overlay came from the repository: the list of its commits and their overlays are served by the same worker.
        // It takes the place of the plain graph and keeps the view (CG-16).
        attach: async (r) => {
          const g = await swapGraph(r.graphText);
          if (!g) {
            mine.close();
            local.settle();
            return;
          }
          const kept = { head, base: r.base };
          const summary = summarize(chosen.root, paths, g, r.report);
          local.start(mine, chosen.root, { text: r.graphText, summary, texts: kept });
          localTexts = kept;
          project = summary;
        },
        settle: (note) => {
          local.settle();
          if (note && project) project = { ...project, text: `${project.text} · ${note}` };
        },
      });
    } catch (e) {
      if (!current()) return;
      phase = null;
      error = `cannot index the directory: ${e instanceof Error ? e.message : String(e)}`;
    } finally {
      if (!handed) worker?.close();
    }
  }

  /**
   * A hash with `gh=` or `forge=`: the same commit (ADR 0020, 0022). False: it names what is shown.
   * `again`: after a token was given, also when the hash names what is shown.
   */
  function followForgeHash(hash: string, again = false): boolean {
    const d = decodeHash(hash);
    const spec = d.gh ?? d.forge;
    if (!spec) return false;
    const p = d.forge ? parseSource(d.forge) : null;
    hashOrigin = p?.ok ? (p.repo.origin ?? null) : null;
    if (again) error = null;
    return forge.followHash(spec, hash, d.base, d.branch);
  }

  /** The text of the repository field: a clear message for anything that is not a repository (G1). */
  function openForgeInput(input: string) {
    const e = forge.openInput(input);
    if (e) error = e;
  }

  // A directory dropped anywhere on the page opens like a chosen one. The counter follows
  // enter and leave over child elements, so the hint does not flicker.
  let dragDepth = $state(0);
  const carriesFiles = (e: DragEvent) => !!e.dataTransfer?.types.includes('Files');

  function onDrop(e: DragEvent) {
    if (!carriesFiles(e)) return;
    e.preventDefault();
    dragDepth = 0;
    // The entries must be taken during the event: the data transfer is empty afterwards.
    const entry = e.dataTransfer?.items[0]?.webkitGetAsEntry();
    if (entry?.isDirectory) openDirectory(collectDir(fromEntry(entry as unknown as DirEntry)));
    else error = 'drop a directory to index it';
  }

  /**
   * Shows `id` (ADR 0038): turns test code on when it is in it, opens and unfolds the containers
   * on its path, selects it and pans to it at the current zoom.
   */
  function reveal(id: string) {
    if (!tree) return;
    const toTests = !tests && inTestCode(tree, id);
    if (toTests) tests = true;
    // `shown` is derived from `tests`: read it after the change.
    const next = revealDepth(tree, { expanded, unfolded }, id, focusActive(focus), shown);
    const changed = toTests || next.expanded.size > expanded.size || next.unfolded.size > unfolded.size;
    if (changed) {
      expanded = new Set(next.expanded);
      unfolded = new Set(next.unfolded);
    }
    selected = [id];
    if (changed) inViewNext = id;
    else diagram?.reveal(id);
  }

  /**
   * Whether the step to `next` may go now: above the box limit only at its second click.
   * The count comes from the WASM cut of the next set, not from a copy of the cut.
   */
  function confirmed(step: Level | 'deeper', next: Depth): boolean {
    if (!explorer || !view) return false;
    const again = pending?.step === step;
    const boxes = again ? pending!.boxes : cut(explorer, next).nodes.length;
    if (mustConfirm(boxes, again)) {
      asked = { step, from: view, boxes };
      return false;
    }
    asked = null;
    return true;
  }

  // The three steps below run behind the cover: the cuts and the layout input block the main
  // thread (0.5 s for the step to types on 200 000 lines), so the cover is painted first.
  function setLevel(l: Level) {
    covered(() => {
      if (!tree) return false;
      const next = { expanded: levelExpanded(tree, l, shown), unfolded: levelUnfolded(tree, l, shown) };
      if (!confirmed(l, next)) return false;
      expanded = next.expanded;
      unfolded = next.unfolded;
      fitNext = true;
      return true;
    });
  }

  function stepDeeper() {
    if (!canDeeper) return;
    covered(() => {
      if (!canDeeper) return false;
      const next = deeperSet;
      if (!confirmed('deeper', next)) return false;
      steps = stepForward(steps, depth, next);
      expanded = new Set(next.expanded);
      unfolded = new Set(next.unfolded);
      fitNext = true;
      return true;
    });
  }

  function stepShallower() {
    if (!tree || expanded.size === 0) return;
    covered(() => {
      if (!tree || expanded.size === 0) return false;
      const r = stepBack(tree, steps, depth, shown);
      steps = r.steps;
      expanded = new Set(r.depth.expanded);
      unfolded = new Set(r.depth.unfolded);
      fitNext = true;
      return true;
    });
  }

  function onKey(e: KeyboardEvent) {
    // Escape closes the branch menu or the commit list first, also from an input field.
    if (e.key === 'Escape' && fs.branchOpen) {
      e.preventDefault();
      forge.closeBranches();
      return;
    }
    if (e.key === 'Escape' && fs.listOpen) {
      e.preventDefault();
      forge.closeList();
      return;
    }
    if (e.key === 'Escape' && ls.active && ls.listOpen) {
      e.preventDefault();
      local.closeList();
      return;
    }
    const k = depthKey(e);
    if (k === null) return;
    e.preventDefault();
    if (k === 'deeper') stepDeeper();
    else if (k === 'shallower') stepShallower();
    else asked = null;
  }

  function setFocus(f: Focus) {
    focus = f;
    fitNext = true;
  }

  function toggle(id: string) {
    if (!tree) return;
    if (expanded.has(id)) expanded = collapse(tree, expanded, id);
    else if (view?.expandable.includes(id)) expanded = new Set([...expanded, id]);
    else return;
    inViewNext = id;
  }

  /** Open / close for two or more selected boxes: one step, one layout. */
  function stepSelection() {
    if (!selectionStep) return;
    expanded = selectionStep.expanded;
    fitNext = true;
  }

  function unfold(id: string) {
    unfolded = new Set([...unfolded, id]);
    inViewNext = id;
  }

  $effect(() => {
    const v = view;
    untrack(() => {
      if (v && selected.some((id) => !v.nodes.includes(id))) selected = selected.filter((id) => v.nodes.includes(id));
    });
  });

  // Layout from ELK in a worker. Stale results are dropped.
  $effect(() => {
    if (!view || !tree || !drawn) return;
    const d = drawn;
    const v = view;
    const a = active;
    const my = ++seq;
    busy = true;
    const t0 = performance.now();
    runLayout(toElkGraph({ ...v, edges: d.edges }, tree, undefined, shown, a))
      .then(async (l) => {
        if (my !== seq) return;
        console.info(`layout ${v.nodes.length} nodes ${l.edges.length} edges ${Math.round(performance.now() - t0)} ms`);
        laid = { layout: l, drawn: d };
        busy = false;
        stepCover.landed();
        const show = inViewNext;
        inViewNext = null;
        if (fitNext) {
          fitNext = false;
          await tick();
          diagram?.fit();
        } else if (show !== null) {
          await tick();
          diagram?.reveal(show);
        }
      })
      .catch((e) => {
        if (my !== seq) return;
        busy = false;
        stepCover.landed();
        error = `layout failed: ${e instanceof Error ? e.message : String(e)}`;
      });
  });

  // Hash follows the state.
  $effect(() => {
    if (!hashState) return;
    const h = encodeHash({
      src: src ?? undefined,
      gh: fs.repo && !fs.repo.origin ? (fs.at ?? undefined) : undefined,
      forge: fs.repo?.origin ? (fs.at ?? undefined) : undefined,
      base: shownBase(fs),
      branch: fs.branch ?? undefined,
      level: hashState.level,
      tests,
      open: hashState.open,
      unfold: hashState.unfold,
      edges: opts,
      focus: focusActive(focus) ? focus : undefined,
    });
    if (h !== location.hash) history.replaceState(null, '', h);
    lastHash = h;
  });

  onMount(() => {
    const onHash = () => {
      if (location.hash === lastHash) return;
      const d = decodeHash(location.hash);
      if (d.gh || d.forge) {
        if (!followForgeHash(location.hash)) applyHash(location.hash);
        return;
      }
      const s = d.src ?? 'graph';
      if (s !== src) fetchSource(s);
      else applyHash(location.hash);
    };
    window.addEventListener('hashchange', onHash);
    // The dev and preview servers answer unknown paths with index.html, so check the type.
    fetch(sourceUrl('commit'), { method: 'HEAD' })
      .then((r) => (hasCommit = r.ok && !!r.headers.get('content-type')?.includes('json')))
      .catch(() => (hasCommit = false));
    const start = decodeHash(location.hash);
    if (start.gh || start.forge) followForgeHash(location.hash);
    else fetchSource(start.src ?? 'graph');
    return () => window.removeEventListener('hashchange', onHash);
  });
</script>

<svelte:window
  onkeydown={onKey}
  onpointerdown={(e) => {
    // A click outside the commit list closes it. Not on its control: the click that follows toggles it.
    if (fs.listOpen && !(e.target as Element | null)?.closest?.('[data-commits], [data-list-toggle]')) forge.closeList();
    if (ls.listOpen && !(e.target as Element | null)?.closest?.('[data-commits], [data-list-toggle]')) local.closeList();
    if (fs.branchOpen && !(e.target as Element | null)?.closest?.('[data-branches], [data-branch-toggle]')) forge.closeBranches();
  }}
  ondragenter={(e) => {
    if (carriesFiles(e)) dragDepth++;
  }}
  ondragleave={(e) => {
    if (carriesFiles(e)) dragDepth = Math.max(0, dragDepth - 1);
  }}
  ondragover={(e) => {
    if (carriesFiles(e)) e.preventDefault();
  }}
  ondrop={onDrop}
/>

{#if dragDepth > 0}
  <div
    class="pointer-events-none fixed inset-3 z-50 flex items-center justify-center rounded-xl border-2 border-dashed border-[var(--fg)] bg-[var(--bg)]/85 text-lg font-semibold"
    data-drop-hint
  >
    Drop a project directory to index it in this browser
  </div>
{/if}

<div class="flex h-full flex-col">
  <Toolbar
    search={boxes ? { index: boxes, onpick: reveal } : null}
    {tests}
    open={!(missing && !tree)}
    src={fs.at ? fs.mode : src}
    hasCommit={fs.at ? true : hasCommit}
    onsrc={(s) => {
      if (fs.at) forge.switchTo(s);
      else if (s !== src) fetchSource(s);
    }}
    onfile={(f) => f.text().then((t) => loadOpened(t, null))}
    ondir={openDirectory}
    onrepo={openForgeInput}
    {auth}
  />
  {#if project && !phase}
    <div class="bar !flex-nowrap" title={project.tooltip} data-project>
      {#if fs.at}
        <button
          class="btn caret shrink-0 {fs.branchOpen ? 'is-open' : ''}"
          onclick={forge.toggleBranches}
          title="switch to another branch"
          aria-haspopup="listbox"
          aria-expanded={fs.branchOpen}
          data-branch-toggle
        >
          <span class="font-normal text-[var(--muted)]">branch</span>
          {#if fs.branch}<span class="mono">{fs.branch}</span>{/if}
        </button>
        <!-- The commit shown, or the two commits of the overlay: the control of the commit list. -->
        <button
          class="btn caret shrink-0 tabular-nums {fs.listOpen ? 'is-open' : ''}"
          onclick={forge.toggleList}
          title="pick another commit"
          aria-haspopup="listbox"
          aria-expanded={fs.listOpen}
          data-list-toggle
        >
          <span class="font-normal text-[var(--muted)]">commit</span>
          <span class="mono">{diff ? `${diff.base} → ${diff.head}` : shaOf(fs.at).slice(0, 7)}</span>
        </button>
      {:else if ls.loading}
        <!-- The plain diagram of a local directory is shown; its git is still read. -->
        <span class="note shrink-0" title="the commit list and the marks of uncommitted changes follow when git is read">reading .git…</span>
      {:else if ls.active}
        <!-- A local repository: the same control for its commit list, with the uncommitted changes as one entry. -->
        <button
          class="btn caret shrink-0 tabular-nums {ls.listOpen ? 'is-open' : ''}"
          onclick={local.toggleList}
          title="pick a commit of this repository"
          aria-haspopup="listbox"
          aria-expanded={ls.listOpen}
          data-list-toggle
        >
          <span class="font-normal text-[var(--muted)]">commit</span>
          <span class="mono">{diff ? `${diff.base} → ${diff.head}` : ''}</span>
        </button>
      {/if}
      <span class="note min-w-0 truncate">{project.text}</span>
    </div>
  {/if}
  {#if fs.at && fs.branchOpen}
    <!-- A menu over the diagram, like the commit list. -->
    <div class="relative z-30">
      <div class="absolute top-1 left-3 w-[min(58rem,calc(100%-1.5rem))]">
        <BranchList
          branches={fs.branches}
          status={fs.branchStatus}
          current={fs.branch}
          head={shaOf(fs.at)}
          onpick={forge.pickBranch}
        />
      </div>
    </div>
  {/if}
  {#if fs.at && fs.listOpen}
    {@const rows = fs.commits ? commitRows(fs.commits.list, fs.overlay?.range ?? null) : null}
    <!-- A menu over the diagram: it takes no height, so that the diagram does not move when it opens. -->
    <div class="relative z-30">
      <div class="absolute top-1 left-3 w-[min(58rem,calc(100%-1.5rem))]">
        <CommitList
          {rows}
          hidden={fs.commits && rows ? fs.commits.list.length - rows.length : 0}
          status={fs.listStatus}
          more={fs.commits ? fs.commits.next !== null : false}
          onpick={forge.pick}
          onsha={forge.pickSha}
          onmore={forge.loadMore}
        />
      </div>
    </div>
  {/if}
  {#if ls.active && !fs.at && ls.listOpen}
    {@const rows = ls.commits ? commitRows(ls.commits.list, ls.shown === 'worktree' ? null : ls.shown) : null}
    <div class="relative z-30">
      <div class="absolute top-1 left-3 w-[min(58rem,calc(100%-1.5rem))]">
        <CommitList
          {rows}
          hidden={ls.commits && rows ? ls.commits.list.length - rows.length : 0}
          status={ls.listStatus}
          more={ls.commits ? ls.commits.next !== null : false}
          onpick={local.pick}
          onsha={local.pickSha}
          onmore={local.loadMore}
          worktree={{ current: ls.shown === 'worktree', onpick: local.pickWorktree }}
          onrange={local.pickRange}
          asks="reads the repository"
        />
      </div>
    </div>
  {/if}
  {#if diff && totals}
    <CommitStrip
      {diff}
      {totals}
      changesOnly={opts.changesOnly}
      onchanges={(v) => (opts.changesOnly = v)}
      together={opts.changesTogether}
      ontogether={(v) => {
        opts.changesTogether = v;
        fitNext = true;
      }}
      {files}
      onopen={() => {
        if (!tree) return;
        expanded = openChangedStep(tree, tests, expanded);
        unfolded = new Set();
        setFocus({ nodes: [], changes: true, neighbors: focus.neighbors });
      }}
      label={!fs.at && !ls.active}
    />
  {/if}
  {#if fs.at && fs.mode === 'commit' && fs.overlay && fs.repo}
    {#key `${fs.at}:${fs.overlay.range.base}`}
      <CommitContext source={forgeOf(fs.repo)} repo={fs.repo} range={fs.overlay.range} cache={contexts} />
    {/key}
  {/if}
  {#if tree}
    <EdgeBar {opts} onchange={(patch) => Object.assign(opts, patch)} drawn={paintedCount} total={drawn?.total ?? 0} dropped={drawn?.dropped ?? 0}
      hideImplied={drawn?.hideImplied ?? false}
      implied={drawn?.implied.length ?? 0}
      {busy}
    >
      {#snippet lead()}
        <label class="check" title="Also show the code of tests">
          <input type="checkbox" checked={tests} onchange={(e) => (tests = e.currentTarget.checked)} />test code
        </label>
      {/snippet}
    </EdgeBar>
  {/if}
  {#if tree && focusActive(focus)}
    <FocusBar
      {tree}
      {focus}
      rest={view?.rest}
      unfolded={unfolded.size}
      onneighbors={(v) => setFocus({ ...focus, neighbors: v })}
      onclear={() => setFocus(NO_FOCUS)}
    />
  {/if}
  {#if error}
    <div class="flex items-baseline gap-3 border-b border-[var(--line)] bg-[color-mix(in_srgb,var(--danger)_9%,var(--panel))] px-3 py-1.5 text-[var(--danger)]" role="alert" data-error>
      <span class="min-w-0 flex-1 font-medium">{error}</span>
      <button class="shrink-0 underline underline-offset-2" onclick={() => (error = null)}>dismiss</button>
    </div>
  {/if}
  <div class="relative flex min-h-0 flex-1">
    {#if phase || (tree && !laid && busy) || stepping}
      <!-- A load in progress covers the picture of the source before it; a failed load uncovers it again.
           The cover of a step shows late, so that a short step does not flash. -->
      <div
        class="absolute inset-0 z-10 flex items-center justify-center bg-[var(--bg)] {phase || !laid ? '' : 'late'}"
        data-loading
      >
        <Survey label={phase ?? 'layout'} />
      </div>
    {/if}
    {#if tree && view && laid}
      <div class="flex min-h-0 min-w-0 flex-1 flex-col">
        <div class="map relative flex min-h-0 flex-1 flex-col">
        <Diagram
          bind:this={diagram}
          bind:hoverNode
          {tree}
          {view}
          layout={laid.layout}
          drawn={laid.drawn}
          onSelection={opts.onSelection}
          betweenOnly={opts.betweenOnly}
          commit={diff !== null}
          {changesOnly}
          {offsets}
          {expanded}
          {selected}
          {fileCounts}
          onselect={(id, add) => (selected = pick(selected, id, add))}
          onunfold={unfold}
          {shown}
          focused={focusActive(focus)}
          ontoggle={toggle}
          onoffset={(id, o) => (offsets = new Map(offsets).set(id, o))}
        />
          <div class="on-map top-3 left-3">
            <DepthControls
              level={activeLevel}
              ask={askLevel}
              partial={partialLevel}
              depth={{
                canDeeper,
                canShallower: expanded.size > 0,
                ask: askBoxes,
                ondeeper: stepDeeper,
                onshallower: stepShallower,
              }}
              onlevel={setLevel}
            />
          </div>
          <Legend commit={diff !== null} />
          <!-- The controls of the map, in the corner opposite its legend. -->
          <div class="on-map right-3 bottom-3">
            {#if offsets.size > 0}
              <button class="btn" title="Puts each moved box back where the layout put it" onclick={() => (offsets = new Map())}>reset positions</button>
            {/if}
            <button class="btn" title="Fits the whole diagram into the window" onclick={() => diagram?.fit()}>fit</button>
          </div>
        </div>
        <SourcePanel {tree} selection={selected} {tests} kinds={opts.kinds} {between} read={readSource} />
      </div>
      <DetailPanel
        {tree}
        {view}
        lines={drawn ? [...drawn.edges, ...drawn.implied] : []}
        selected={selected.length === 1 ? selected[0] : null}
        selection={selected}
        step={selectionStep?.step ?? null}
        onstep={stepSelection}
        {tests}
        commit={diff !== null}
        {files}
        onselect={(id) => (selected = [id])}
        onreveal={reveal}
        onfocus={(id) => {
          if (!tree) return;
          const r = focusOn(tree, id);
          expanded = r.expanded;
          unfolded = new Set();
          setFocus(r.focus);
        }}
      />
    {:else if missing}
      <div class="flex flex-1 items-center justify-center gap-16 overflow-auto p-8">
        <div class="flex max-w-[30rem] flex-col gap-4" data-start>
          <h1 class="text-[40px] leading-none font-extrabold tracking-[-0.03em]">code-geography</h1>
          <p class="text-[17px] leading-snug">
            A map of a code base: modules, packages, types and functions as boxes, the dependencies between them as lines.
          </p>
          <p>
            Open a project directory, or drop one anywhere on this page, to index it in this browser (Java, Rust, Clojure, Elixir and
            TypeScript). Or give a repository of GitHub or of a Forgejo host (a private one with a token). Or open a graph file made by
            <code>cg index</code>.
          </p>
          <div class="flex flex-wrap items-center gap-2 py-1">
            <OpenButtons
              btn="btn"
              start
              onfile={(f) => f.text().then((t) => loadOpened(t, null))}
              ondir={openDirectory}
              onrepo={openForgeInput}
              {auth}
            />
          </div>
          <p class="note">
            No <code>graph.json</code> here. A local directory is not stored: a reload returns to this screen. A repository stays in the
            link; its token does not.
          </p>
        </div>
        <div class="hidden opacity-80 lg:block"><Survey label={null} /></div>
      </div>
    {:else}
      <div class="flex-1"></div>
    {/if}
  </div>
</div>

<style>
  /* Opacity only: the browser can run it while the cut blocks the main thread. */
  .late {
    animation: late 0.15s 0.12s both;
  }
  @keyframes late {
    from {
      opacity: 0;
    }
  }
</style>
