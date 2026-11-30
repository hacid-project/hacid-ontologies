# hacid-ontologies

The top-level and core ontologies of the [HACID project](https://www.hacid-project.eu/) (Hybrid Human Artificial
Collective Intelligence in Open-Ended Domains), developed by the
[Institute of Cognitive Sciences and Technologies](https://www.istc.cnr.it/en) of the National Research Council of
Italy (CNR-ISTC). They are the foundation of the HACID knowledge graphs, such as the
[medical diagnostics knowledge graph](https://github.com/hacid-project/medical-knowledge-graph).

> **Status (2026-11-30): prepared, not yet in use.** These ontologies are still published, at the same IRIs, from
> [`hacid-project/knowledge-graph`](https://github.com/hacid-project/knowledge-graph). The w3id.org rules of
> `https://w3id.org/hacid/onto/` will point here once this repository is public and the pull request that moves them
> is merged.

## Contents

| Path | Ontology IRI | Content |
|:--|:--|:--|
| [`top-level/`](top-level/) | `https://w3id.org/hacid/onto/top-level` | The top-level ontology: a profile of DOLCE+DnS Ultralite (DUL), with the alignment to DUL (`top-level/alignment/`), reviews (`top-level/doc/`) and OWLUnit test cases (`top-level/test/`) |
| [`core/`](core/) | `https://w3id.org/hacid/onto/core/{agentrole,evidence,judgement,naming}` | The core modules: agent roles, evidence, judgements, naming; examples and OWLUnit test cases |
| [`integrate/`](integrate/) | | Scripts that loaded the ontology network into a triple store to consolidate its annotations (they still list the data module and CCSO, which have moved: see below) |
| [`w3id/hacid/`](w3id/hacid/) | | A copy of the w3id.org rules of `https://w3id.org/hacid/` |
| [`ontology-network.graphml`](ontology-network.graphml), [`diagrams-review.md`](diagrams-review.md) | | The diagram of the network, and a review of the diagrams against the ontologies (2026-11-27) |

## Moved out of this network

Two modules that were part of the HACID network now continue on their own, based directly on DUL, and are used by
the [Climate Change Knowledge Graph](https://w3id.org/climate-change-kg):

- the **data module** (`https://w3id.org/hacid/onto/data`) is
  [VDS: Variables and Dimensional Spaces](https://github.com/hacid-project/vds), `https://w3id.org/vds`;
- **CCSO** (`https://w3id.org/hacid/onto/ccso`) is
  [CliSO: Climate Services Ontology](https://github.com/hacid-project/cliso), `https://w3id.org/cliso`;
- the workflow pattern of the top-level is also published, on DUL, as
  [DnS Workflows](https://github.com/hacid-project/dnswf), `https://w3id.org/dnswf`; the top-level keeps its
  terms.

The old IRIs of the data module and CCSO keep resolving, to bridges that declare their terms deprecated and
equivalent to the new ones.

## History

This repository was split from [`hacid-project/knowledge-graph`](https://github.com/hacid-project/knowledge-graph)
with `git filter-repo`, keeping the history of these folders (formerly under `ontologies/`). Pull request numbers in
the old commit messages refer to that repository.

## Contacts

- Andrea Giovanni Nuzzolese (CNR-ISTC), GitHub [@anuzzolese](https://github.com/anuzzolese)
- Alessandro Russo (CNR-ISTC), GitHub [@alessandro-russo](https://github.com/alessandro-russo)
- Miguel Ceriani (CNR-ISTC), GitHub [@miguel76](https://github.com/miguel76)

## Licence

[CC BY 4.0](LICENSE).
