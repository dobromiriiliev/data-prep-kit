# Data Prep Kit

This is my fork of [Data Prep Kit](https://github.com/data-prep-kit/data-prep-kit), an LF AI & Data project started at IBM Research. I wrote this guide to trace the upstream PDF example from **six input files to two documents** using the Python and Ray notebooks.

[**Python notebook**](examples/pdf-processing-1/pdf_processing_1_python.ipynb) · [Ray notebook](examples/pdf-processing-1/pdf_processing_1_ray.ipynb) · [Transform catalog](#table) · [Upstream documentation](https://data-prep-kit.github.io/data-prep-kit/) · [Portfolio](https://dobromiriiliev.github.io/#project-prep-kit)

[![Six PDFs enter the example. Duplicate checks combine three Earth documents. Quality filters remove spam and placeholder text, leaving Earth and Mars.](doc/visuals/pdf-workflow.svg)](examples/pdf-processing-1/README.md)

The [sample folder](examples/data-files/pdf-processing-1) includes three versions of an Earth document. One is an exact copy and a third differs by a single word. The two duplicate checks leave four records. Filtering spam and placeholder text leaves **Earth and Mars**.

## Getting started <a name="gettingstarted"></a>

Open the [PDF example](examples/pdf-processing-1) and compare the intermediate Parquet records in the [Python walkthrough](examples/pdf-processing-1/pdf_processing_1_python.ipynb) with the [Ray version](examples/pdf-processing-1/pdf_processing_1_ray.ipynb).

| Stage | What changes |
| --- | --- |
| [Extract](transforms/language/docling2parquet/README.md) | Docling reads the PDFs into Parquet records with text and file metadata. |
| [Identify](transforms/universal/doc_id/README.md) | Document IDs let later stages refer to each record. |
| [Exact](transforms/universal/ededup/README.md) and [fuzzy](transforms/universal/fdedup/README.md) matching | Identical copies are removed first. A similarity check then catches near copies. |
| [Score quality](transforms/language/doc_quality/README.md) | The notebook uses quality columns to filter out spam and placeholder text. |

## Installation

For a first transform, open the [Colab notebook](examples/notebooks/Run_your_first_transform_colab.ipynb) or [run it in Colab](https://colab.research.google.com/github/dobromiriiliev/data-prep-kit/blob/dev/examples/notebooks/Run_your_first_transform_colab.ipynb). See the [Colab guide](doc/google-colab.md) for runtime setup.

Install the published transforms in a fresh Python environment.

```bash
python -m pip install 'data-prep-toolkit-transforms[all]'
```

This installs the published package. For the notebook in this checkout, see its [environment instructions](examples/pdf-processing-1/README.md) and [pinned dependencies](examples/pdf-processing-1/requirements.txt).

## Features

The [examples](examples) combine transforms into pipelines for tasks such as [retrieval over HTML](examples/rag-html-1/README.md). Runtimes include Python, Ray and Spark. Some examples use [Kubeflow Pipelines](kfp/doc/simple_transform_pipeline.md) for orchestration.

[Quick start](doc/quick-start/quick-start.md) · [Build a transform](doc/quick-start/contribute-your-own-transform.md) · [Advanced usage](ADVANCED.md) · [Hugging Face datasets](ADVANCED.md#huggingface) · [Repository guide](doc/repo.md)

## Supported data transforms <a name="table"></a>

<details>
<summary>Compare runtime support for each transform in this fork</summary>

| Modules | Python-only | Ray | Spark | KFP on Ray |
| :------------------------------------------------------------------------------------- | :------------------: | :------------------: | :------------------: | :------------------: |
| **Data Ingestion** |  |  |  |  |
| [Code (from zip) to Parquet](transforms/code/code2parquet/README.md) | ✓ | ✓ |  | ✓ |
| [Docling to Parquet](transforms/language/docling2parquet/README.md) | ✓ | ✓ |  | ✓ |
| [HTML to Parquet](transforms/language/html2parquet/README.md) | ✓ | ✓ |  | ✓ |
| [Web to Parquet](transforms/universal/web2parquet/README.md) | ✓ |  |  |  |
| **Universal (Code & Language)** |  |  |  |  |
| [Exact dedup filter](transforms/universal/ededup/README.md) | ✓ | ✓ |  | ✓ |
| [Fuzzy dedup filter](transforms/universal/fdedup/README.md) | ✓ | ✓ | ✓ | ✓ |
| [Unique ID annotation](transforms/universal/doc_id/README.md) | ✓ | ✓ | ✓ | ✓ |
| [Filter on annotations](transforms/universal/filter/README.md) | ✓ | ✓ | ✓ | ✓ |
| [Profiler](transforms/universal/profiler/README.md) | ✓ | ✓ | ✓ | ✓ |
| [Resize](transforms/universal/resize/README.md) | ✓ | ✓ | ✓ | ✓ |
| [Hate, Abuse, Profanity (HAP)](transforms/universal/hap/README.md) | ✓ | ✓ |  | ✓ |
| [Tokenizer](transforms/universal/tokenization/README.md) | ✓ | ✓ |  | ✓ |
| [Tokenization2Arrow](transforms/universal/tokenization2arrow/README.md) | ✓ | ✓ |  |  |
| [Repetition removal](transforms/universal/rep_removal/README.md) | ✓ | ✓ |  |  |
| [Bloom filter](transforms/universal/bloom/README.md) | ✓ |  |  |  |
| [Collapse(column concatenation)](transforms/universal/collapse/README.md) | ✓ | ✓ |  | ✓ |
| [Blocklist](transforms/universal/blocklist/README.md) | ✓ | ✓ |  | ✓ |
| **Language-only** |  |  |  |  |
| [Language identification](transforms/language/lang_id/README.md) | ✓ | ✓ |  | ✓ |
| [Document quality](transforms/language/doc_quality/README.md) | ✓ | ✓ |  | ✓ |
| [Document chunking for RAG](transforms/language/doc_chunk/README.md) | ✓ | ✓ |  | ✓ |
| [Text encoder](transforms/language/text_encoder/README.md) | ✓ | ✓ |  | ✓ |
| [PII Annotator/Redactor](transforms/language/pii_redactor/README.md) | ✓ | ✓ |  | ✓ |
| [Similarity](transforms/language/similarity/README.md) | ✓ |  |  |  |
| [GneissWeb classification](transforms/language/gneissweb_classification/README.md) | ✓ | ✓ |  |  |
| [Readability scores](transforms/language/readability/README.md) | ✓ | ✓ |  |  |
| [Extreme tokenized annotation](transforms/language/extreme_tokenized/README.md) | ✓ | ✓ |  |  |
| [ML Filter](transforms/language/ml_filter/README.md) | ✓ | ✓ |  | ✓ |
| [ML Enrichment(quality annotation)](transforms/language/enrichment/README.md) | ✓ | ✓ |  | ✓ |
| **Code-only** |  |  |  |  |
| [Programming language annotation](transforms/code/proglang_select/README.md) | ✓ | ✓ |  | ✓ |
| [Code quality annotation](transforms/code/code_quality/README.md) | ✓ | ✓ |  | ✓ |
| [Malware annotation](transforms/code/malware/README.md) | ✓ | ✓ |  | ✓ |
| [Header cleanser](transforms/code/header_cleanser/README.md) | ✓ | ✓ |  | ✓ |
| [Semantic file ordering](transforms/code/repo_level_order/README.md) |  | ✓ |  |  |
| [License Select Annotation](transforms/code/license_select/README.md) | ✓ | ✓ |  | ✓ |
| [Code profiler](transforms/code/code_profiler/README.md) | ✓ | ✓ |  |  |

</details>

## Contributing

See the [contribution guide](CONTRIBUTING.md) and [maintainers](MAINTAINERS.md). For the upstream project, visit [discussions](https://github.com/data-prep-kit/data-prep-kit/discussions), [issues](https://github.com/data-prep-kit/data-prep-kit/issues) or [pull requests](https://github.com/data-prep-kit/data-prep-kit/pulls).

[Release notes](release-notes.md) · [Papers and tutorials](resources.md) · [Granite models](https://huggingface.co/ibm-granite) · [GneissWeb](https://research.ibm.com/blog/gneissweb-for-granite-training)

## Citation <a name="citations"></a>

If you use the toolkit in research, cite the [Data Prep Kit paper](https://arxiv.org/abs/2409.18164).

<details>
<summary>BibTeX</summary>

```bibtex
@misc{wood2024dataprepkitgettingdataready,
      title={Data-Prep-Kit: getting your data ready for LLM application development},
      author={David Wood and Boris Lublinsky and Alexy Roytman and Shivdeep Singh
      and Constantin Adam and Abdulhamid Adebayo and Sungeun An and Yuan Chi Chang
      and Xuan-Hong Dang and Nirmit Desai and Michele Dolfi and Hajar Emami-Gohari
      and Revital Eres and Takuya Goto and Dhiraj Joshi and Yan Koyfman
      and Mohammad Nassar and Hima Patel and Paramesvaran Selvam and Yousaf Shah
      and Saptha Surendran and Daiki Tsuzuku and Petros Zerfos and Shahrokh Daijavad},
      year={2024},
      eprint={2409.18164},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2409.18164},
}
```

</details>

## License

[Apache License 2.0](LICENSE). All source files must include a copyright and license header.

## LF AI & Data

The Data for AI Models team at IBM Research started Data Prep Kit. The [LF AI & Data Foundation](https://lfaidata.foundation/projects/) hosts the project.

Copyright © Data Prep Kit Framework - a Series of LF Projects, LLC.

[Upstream repository](https://github.com/data-prep-kit/data-prep-kit) · [Fork maintained by Dobromir Iliev](https://github.com/dobromiriiliev) · [My IBM internship](https://dobromiriiliev.github.io/#project-ibm)

<!-- dobi-readme:v2 0df8024bd8ad8b5cd82e599e9d2b85790b288a82 89740ffb829925fc7d3658fc80030baab328819443b2ef74d8b0165d55154ed4 -->

## Feature walkthrough

What makes two PDFs duplicates? This example from Data Prep Kit checks identical text first, then looks for near matches.

[Python notebook](examples/pdf-processing-1/pdf_processing_1_python.ipynb) · [Ray notebook](examples/pdf-processing-1/pdf_processing_1_ray.ipynb) · [Portfolio](https://dobromiriiliev.github.io/)

[![Six PDFs become five after exact deduplication, four after fuzzy deduplication and two after quality checks.](docs/visuals/feature-guide.svg)](examples/pdf-processing-1/pdf_processing_1_python.ipynb)

The notebook writes the two surviving records to clean_docs.parquet.

### How it works

**Keep one Earth document** · The Earth file and its exact copy share a document hash. The fuzzy pass catches a third version with a one-word change.

**Filter on content** · The quality checks flag spam and placeholder text separately. After both filters, Earth and Mars remain.

<!-- /dobi-readme -->
