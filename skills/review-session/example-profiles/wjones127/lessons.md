# Review lessons

Repo-agnostic retro guidance; provenance in `log/`.

## Do more

- For changes to a persisted format or public contract, check that the
  stability label and rollout path fit the size of the change. An experimental
  label on a small, low-risk change is a smell. Also check that the docs say
  what readers must support (e.g. which flags each option requires). (2026-11)
- When a design needs compensating machinery (cleanup passes, workarounds,
  special-cased failures), ask whether the root cause can be designed away.
  Premise before details; a premise comment supersedes detail comments. When a
  PR adds a restriction to a format or contract, ask why it's needed and
  whether it can be removed before asking to document it. (2026-11/12)
- Question state that's persisted only to verify something at a handoff; the
  check usually belongs in the handoff itself. Prefer APIs that make the
  mistake impossible over after-the-fact detection. Check capabilities before
  expensive work (training, writing), not after; better, plan so the invalid
  input can't be built. (2026-11/12)
- When a PR adds a field to a persisted or wire type, check it round-trips
  through every serialization layer and binding (JSON helpers, converters,
  FFI/JNI). A dropped field corrupts data on write-back: blocking. Same for a
  writer setting a format field independently of the governing version.
  (2026-11)
- For format specs, write suggestions as "must"/"must not" rules for
  implementations, based on the invariant verified in code. Check
  "always/never" claims against data older versions wrote. Each rule names
  the concrete wrong result it prevents. (2026-11)
- A deleted or missing safety contract on a public or `unsafe` API (buffer
  capacity requirements, trust assumptions) is blocking. (2026-11)
- Suggest moving self-contained new types into a tested submodule (follow-up
  OK). (2026-11)
- For paired PRs, carry Will's decisions across: drop points he rejected on
  the twin, draft shared points on both. Don't ask how paired PRs will land;
  at most a one-line FYI. (2026-11)
- On a re-review, compare the change to the *intent* of Will's earlier
  comment, not its wording. If "I tried X as you suggested" isn't what Will
  meant, draft a clarification; the point isn't addressed. (2026-11)
- Flag two ways to do the same thing: overlapping knobs, parallel code paths,
  or several parsers of the same config or metadata. Propose collapsing to one
  path or one canonical type with a single parse, and object to a PR adding
  another parser. (2026-11)
- When a PR adds a type or parser, prefer config types validated at
  construction over pub-field structs validated at use (a thought if siblings
  use pub fields), and typed kwargs over JSON strings in bindings. (2026-11)
- Check layering: does an outer layer now depend on an inner layer's details,
  or does an outer contract bake in an inner layer's current limits? Prefer
  outer contracts where the inner layer verifies and falls back, so limits can
  be relaxed later without a contract change. (2026-12)
- Compare a new feature with how sibling components or well-known systems
  handle it, and cite them. Say whether a restriction is pre-existing or new;
  same-area pre-existing problems are worth surfacing, labeled. (2026-12)
- When code is adapted from another project, check license headers, the
  NOTICE, and that the NOTICE ships in the published package (crate, wheel,
  jar), not only the repo root. (2026-12)
- For an API whose shape is still unsettled, prefer reusing existing,
  imperfect vocabulary over inventing new names. (2026-12)

## Do less

- Ask for unit or contract tests (pure functions, in-memory fixtures), not
  end-to-end tests with expensive fixtures. Flag added tests that build an
  index on a dataset when a unit test would do. Suggest extracting logic from
  I/O code into pure functions. Don't ask for exhaustive option- combination
  matrices; one representative case per behavior. (2026-11/12)
- Prefer making an operation cheap over adding a cache; if needed, reuse the
  existing size-tracked caches. (2026-11)
- Don't polish docs for transitional or compatibility behavior; ask whether
  they're needed at all. (2026-11)
- Don't pull in pre-existing concerns from an adjacent area the PR doesn't
  touch. (2026-12)
- Before questioning a choice that mirrors an upstream or vendored API, read
  upstream's docs for its reason. If the author keeps the upstream shape on
  purpose (sync, backend neutrality), drop it. (2026-12)
- In OTHERS, list only other reviewers' comments that are still open and worth
  a +1. Leave out ones already fixed or answered. (2026-11)

## Calibration

- Encourage follow-up PRs for non-blocking issues. When the author already
  plans a follow-up, phrase the comment as a short reminder for it, not a
  request to pull the work into this PR. (2026-11)
- Ask for a breaking-change marker only when the public API changes, not for
  a `pub` item documented as internal. (2026-11)
- Rank rare edge cases low. A gap that fails safe, with a workaround named in
  the error, is non-blocking. (2026-11)
- If nothing blocks, approve and call the rest "encouraged". Rank design and
  premise questions first and push minor nits below the nit cutoff. Use
  COMMENT when Will doesn't endorse the PR's direction (e.g. it optimizes a
  path being phased out); on format-spec PRs request-changes is a vote veto.
  (2026-12)
- If Will's earlier blocking request (benchmarks, a design answer) is still
  unaddressed, don't draft a full review. Recommend a one-line COMMENT
  reminder instead. When picking a queue, list such PRs separately with that
  nudge. (2026-11)
- For very large PRs, lead with structure: separate mechanical renames from
  substantive changes, and draft only findings that hold however it's split.
  Use COMMENT; never block on splitting. (2026-12)
- Internal implementation detail placed at the top of user-facing docs (pages
  other-language users read) is blocking; ask to move it below or into API
  docs. (2026-12)
- For transaction, staging, or commit APIs, check the multi-process workflow:
  can open state be handed to another worker, and can results produced
  elsewhere (data files, index segments) be added? Prefer a primitive that
  accepts outside results, with in-process conveniences built on it. (2026-12)
