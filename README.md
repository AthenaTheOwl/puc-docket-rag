# puc-docket-rag

Two customers might use the same new transmission facility. Who pays the construction contribution? In Virginia case PUR-2026-00131, Dominion proposed splitting it equally among the large-load customers served. The SCC's November 24, 2026 order opened notice and comment. The proposal concerns the contribution in aid of construction (CIAC), a narrower amount than the whole transmission project or a household bill. [Virginia SCC order, p. 2](https://www.scc.virginia.gov/docketsearch/DOCS/8fy601%21.PDF#page=2)

## What it does

Regulatory dockets are where the cost of the buildout gets assigned to somebody's
bill, and the rule that does the assigning is buried in a PDF on a state commission's
website, on a page, on a line. puc-docket-rag indexes those filings full-text and
pulls the structured rules out — cost-allocation methods, load forecasts — with a
page-and-line citation hanging off every one.

The citation is not decoration; it is the gate. Every extracted rule has to point at
a passage that retrieval actually returned. A rule whose citation isn't in the
retrieved set is dropped, never emitted unsourced. CI tests that gate; the eval that
would check whether the passage actually supports the rule is still planned (see
Citation faithfulness below). The extraction pattern is borrowed from
[supplier-risk-rag-agent](https://github.com/AthenaTheOwl/supplier-risk-rag-agent);
the rest is deliberately thin — ingest, chunk, embed, search, two extraction passes.

The offline demo indexes the cited two-line excerpt from the public order and returns it when a matching passage is retrieved. Its deterministic adapter recognizes the curated sentence. It does not search the SCC archive or generalize the cost rule to other dockets. The source record includes the original PDF hash and its page and text-line positions.

## Try it

```bash
pdr demo
```

The output identifies the order for notice and comment and returns `CAR-VA-00131` at page 2, lines 16–17. A search that matches no passage returns no rule. To replay the earlier synthetic GS-4 example and its deliberately invalid candidate, run:

```bash
pdr demo --fixture tests/fixtures/va/PUR-2024-00001 --query "data-center cost allocation methodology"
```

## Live demo

An interactive Streamlit page wraps the same `pdr demo` result: the ranked TF-IDF
passages with page/line citations and the citation-gated extraction (kept vs
dropped). Select the public proposal or synthetic example to inspect its passages and citations offline.

<!-- live url: https://<your-app>.streamlit.app (fill in after deploy) -->

local:

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

streamlit community cloud: new app -> repo `AthenaTheOwl/puc-docket-rag`,
branch `main`, main file `streamlit_app.py`.

## How it connects

puc-docket-rag is the evidence layer the energy-line repos read from — the place
where a claim about who pays gets a docket page behind it:

- [ratepayer-exposure](https://github.com/AthenaTheOwl/ratepayer-exposure) — turns
  these cost-allocation rules into the number on one household's power bill.
- [site-atlas](https://github.com/AthenaTheOwl/site-atlas) — the civic-data front end
  that points at the same dockets from the queue side.
- [supplier-risk-rag-agent](https://github.com/AthenaTheOwl/supplier-risk-rag-agent)
  — the citation-faithful extraction pattern this repo borrows wholesale.

## How to run

```bash
# v0.1 has no third-party dependencies; pytest is the only dev extra.
pip install -e ".[dev]"

FIXTURE=tests/fixtures/va/PUR-2024-00001

pdr chunk --fixture "$FIXTURE"
pdr index --fixture "$FIXTURE"
pdr index --fixture "$FIXTURE"   # second call prints "no changes"

pdr search \
  --query "data-center cost allocation" \
  --k 5 \
  --index faiss_index/va/PUR-2024-00001

pdr extract \
  --schema cost_allocation_rule \
  --fixture "$FIXTURE"

pytest
```

Outputs land at the spec 0002 paths:
`data/dockets/chunks/va/PUR-2024-00001.jsonl`,
`faiss_index/va/PUR-2024-00001.{faiss,meta.jsonl,index.json}`, and
`data/extracted/va/PUR-2024-00001/cost_allocation_rule.jsonl`.

## Layout

v0.1 ships flat modules under `src/pdr/`; the sub-package layout from the original
scaffold (with `ingest/`, `index/`, `extraction/`, `api/`, `src/pages/`, and `eval/`)
lands with spec 0003+ when HTTP, the Astro page, and the eval suite arrive.

```
puc-docket-rag/
  src/pdr/
    __init__.py
    ingest.py        # fixture loader (pages.jsonl / pages.txt)
    chunk.py         # paragraph chunker + chunk_id normalization
    index.py         # stdlib TF-IDF + idempotency sidecar
    search.py        # top-K search over the v0.1 engine
    extract.py       # FakeAdapter + citation validation
    config.py        # pdr.toml loader
    cli.py           # `pdr` console script
  schemas/
    cost_allocation_rule.schema.json
  scripts/
    voice_lint.py
    validate_schemas.py
  tests/
    test_chunk.py
    test_search.py
    fixtures/va/PUR-2024-00001/
      pages.jsonl
      fixture.meta.json
  data/                  # gitignored output (chunks/, extracted/)
  faiss_index/           # gitignored index payloads
  decisions/
  specs/0001-foundation/
  specs/0002-design/
  AGENTS.md
  LICENSE
  pdr.toml
  pyproject.toml
  README.md
```

## Citation faithfulness

The faithfulness eval is planned for spec 0003 (see
[DEC-001](decisions/DEC-001-citation-faithfulness-contract.md) and
[specs/0002-design/requirements.md](specs/0002-design/requirements.md), Deferred).
The plan is a hand-labeled set of (question, answer, expected-citation) tuples, scored on two
things:

- **Recall@5**: does the expected citation appear in the top-5 cited passages?
- **Citation faithfulness**: does the produced answer's claim appear verbatim or as a
  paraphrase within the cited passage?

The planned bar is recall@5 >= 90% and faithfulness >= 95%. Nothing measures either
number yet, so neither can fail CI.

CI checks passage membership and citation coordinates. pytest runs extraction over the VA fixture and
asserts that a rule whose cited `chunk_id` is not among the retrieved top-k chunks
gets dropped, both for a fabricated id and for a real chunk that retrieval ranked
outside the top k. A matching ID with the wrong docket, page or line bounds also fails. That proves the citation names a passage retrieval returned. Whether the
passage supports the rule goes unchecked until the eval lands.

## Method update

[October method update: Citation membership and claim support are separate checks](docs/citation-review-protocol.md).

## License

MIT. See LICENSE.
