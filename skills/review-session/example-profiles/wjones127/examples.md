# Example comments

Comments Will wrote or substantially edited during `review-session`, kept as
voice and substance exemplars. Each entry has the label, one line of context,
and the comment text. Repo-specific nouns are generalized where that keeps
the point.

## suggestion(blocking) — format change gated as experimental/unstable

> I don't think this needs to be experimental. I think we can just make it a
> feature flag from the start and not label it unstable. Usually we do that for
> something that's really complex. But this is merely changing the file path
> for a file where the semantics are already well established and well tested.

## question — persisted field that is both a free string and a rigid format

> We both give a string path and also specify a required format
> `{uuid}.{extension}`. Have you considered either:
> 1. Just allow a path, allow arbitrary format. (Most flexible)
> 2. Just take a UUID here as 16 bytes, and stick to the exact format
>    `{uuid}.{extension}`. Extension can be derived from the type field.
>    (Most compact)

## question — option combination that silently does nothing

Context: a maintenance task scoped to one kind of work plans nothing unless a
threshold is also set. Rather than demand an error, ask what other triggers the
author intends, and ask for them to be documented.

> With `scope="repack_columns"` and no `max_data_files_per_fragment`, this run
> plans nothing. As it stands, that looks like a trap for someone who asked
> only for repacks and forgot the limit.
>
> But I can see it making sense if there are other triggers. For example,
> after an in-place column rewrite, a fragment's files carry tombstoned columns
> that are dead in the latest version. That's dead weight in columnar form,
> much like a lot of deletions, and it could be worth repacking even when no
> file-count limit is set.
>
> What triggers do you have in mind for planning a repack, now or later?
> Whatever they are, could the docs list the conditions that cause one to be
> planned? Then a run that plans nothing is explainable.

## suggestion — error classifier matching specific cases on generated input

> I wonder if this is too narrow. The client generates this whole statement
> (quoted identifiers, numeric options), so any parse error from the server
> means it doesn't understand syntax we send, not bad user input. What if we
> treated every parse error on this path as a client/server version mismatch,
> rather than matching specific messages? Then adding a new option won't need
> a classifier change.

## thought — new public options type with pub fields, validated only at use

> Since this options type is new public API, I wonder if it should be an
> immutable value type: private fields, a constructor (or builder) that
> validates and returns `Result`, and getters. Right now its invariants are
> only checked when the request is built, so an invalid value can be built
> and mutated freely and fails far from where it was made. With
> `#[serde(try_from = ...)]` the JSON path would go through the same
> validation. I know the sibling options type uses pub fields, so this is just
> a thought, but it's cheaper to do before anyone depends on the fields.

## question(blocking) — new format restriction that may be avoidable

Context: a PR adds a rule that a record must not mix two kinds of reference,
and documents it only in code.

> question(blocking): Why must a segment not mix these two reference kinds? It
> isn't in the spec. I'm guessing it's because both share one id space, so a
> stored id would be ambiguous. If so, could the ids be allocated from disjoint
> ranges instead? Then the rule goes away rather than having to be written into
> the spec. Done when the restriction is either dropped, or stated as a
> must-not rule in the spec.

## issue(blocking) — new user-facing text uses retired product vocabulary

> issue(blocking): New user-facing text should say \<current terms\>, not
> \<old terms\>. We've moved away from the old terms in user-facing text, but
> new lines here still use them, across the docstrings and error messages in
> every binding. Done when the docs, docstrings, and error messages this PR
> adds use the current terms.

## issue(blocking) — ask for unit coverage, not an integration test

> The address-domain switch hinges on the version ↔ `results_are_row_addresses`
> mapping: it's stamped at train/merge time and read back at load. As far as I
> can tell nothing pins that. Could we add a unit test (in-memory, like the
> existing ones) that checks a v1 segment loads with `true`, a v0 one with
> `false`, and that merging keeps the domain? The query-time translation is
> shared with other index types, so I don't think we need a full dataset-level
> test.

## suggestion — spec text that describes behavior instead of stating rules

> Same voice point here: state what a restore must do rather than what it does.
>
> ```suggestion
> A restored manifest must use the target snapshot's `Manifest.clustering` list
> unchanged. Definitions created in later snapshots must not be merged into it, so
> restored fragments and index segments keep the definitions they reference.
> ```

## thought — metadata that may legally disagree with storage

Context: a spec let maintenance drop stored values while keeping the metadata
that declares them, so every reader must re-verify storage.

> thought: Not something for this PR to fix, but I think "declared but not
> held" being a legal state is the wrong behavior. It came from an earlier
> change, when no builder could carry the values yet, and was described as
> transitional. I'd rather a withdrawal also drop the field from the
> declaration, so a mismatch between what a segment declares and what it holds
> is corruption rather than something every reader has to check for.
