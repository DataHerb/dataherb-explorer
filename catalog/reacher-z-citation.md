---
id: reacher-z-citation
repo: reacher-z/citation
ref: main
inline: true
name: AI research bibliography curated by Yuxuan Zhang
description: >-
  Bibliographic records for selected papers on AI agents, evaluation benchmarks,
  multimodal learning and retrieval. Each record includes a BibTeX key, author
  list, abstract, topic labels and links to the paper.
owner:
  name: Yuxuan Zhang
  url: https://yuxuan.world/citation/
tags: [bibliography, artificial-intelligence, research, bibtex]
domain: research
license: CC0-1.0
classification: public
update_frequency: irregular
datapackage:
  resources:
    - name: papers
      path: exports/papers.csv
      format: csv
      description: One row per bibliography entry, including separate records for some preprints and conference versions.
      schema:
        primaryKey: citekey
        fields:
          - {name: index, type: integer, description: Row number in this export.}
          - {name: citekey, type: string, description: Unique key in CITEME.bib.}
          - {name: entry_type, type: string, description: BibTeX entry type.}
          - {name: title, type: string, description: Paper title.}
          - {name: authors, type: string, description: Author names in order separated by semicolons.}
          - {name: author_count, type: integer, description: Number of authors listed.}
          - {name: year, type: integer, description: Bibliographic year.}
          - {name: published, type: string, description: Publication or posting date as reported by the source.}
          - {name: venue, type: string, description: Publication venue or preprint reference.}
          - {name: arxiv_id, type: string, description: arXiv identifier with leading and trailing zeros preserved.}
          - {name: doi, type: string, description: DOI of the paper or preprint.}
          - {name: primary_category, type: string, description: Primary arXiv subject category.}
          - {name: categories, type: string, description: arXiv subject categories separated by semicolons.}
          - {name: primary_topic, type: string, description: Main topic assigned by the curator.}
          - {name: topics, type: string, description: Catalog topic labels separated by semicolons.}
          - {name: keywords, type: string, description: Descriptive keywords separated by semicolons.}
          - {name: abs_url, type: string, description: Link to the paper record.}
          - {name: pdf_url, type: string, description: Link to the paper PDF.}
          - {name: code_url, type: string, description: Link to the code repository when available.}
          - {name: project_url, type: string, description: Link to the project website when available.}
          - {name: page_url, type: string, description: Link to the bibliography entry.}
          - {name: citation_count, type: integer, description: Citation count checked on 2026-12-26 UTC.}
          - {name: openalex_id, type: string, description: OpenAlex work URL when available.}
          - {name: tldr, type: string, description: Short summary of the paper.}
          - {name: abstract, type: string, description: Paper abstract.}
---

## Dataset citation

Yuxuan Zhang (2026). *agentic-ai-citations*. Hugging Face.
[DOI 10.57967/hf/12847](https://doi.org/10.57967/hf/12847) ·
[Archived revision 602eb9a](https://huggingface.co/datasets/AgPerry/agentic-ai-citations/tree/602eb9a606b7a42a2923718038871436e4b14f54)

The [catalog Data Package](https://yuxuan.world/citation/datapackage.json)
lists the downloadable files, checksums and CSV schema. Citation counts
were checked on 2026-12-26 UTC and can change over time.

## Using the bibliography

Use `citekey` to match a row to its [BibTeX entry](https://github.com/reacher-z/citation/blob/main/CITEME.bib).
When counting distinct studies, check for multiple versions of the same work.
The [collection](https://yuxuan.world/citation/) includes work by collaborators.
Use the `authors` column to identify who wrote each paper.

CSV readers can treat arXiv identifiers as decimal numbers and drop trailing
zeros. In pandas, pass `dtype={"arxiv_id": "string"}` to `read_csv`.
