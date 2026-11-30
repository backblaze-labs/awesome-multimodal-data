# Awesome Multimodal Data [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

![Abstract illustration of multimodal data systems](assets/readme-hero.png)

A curated list of multimodal datasets and data tooling — image-text, video, audio, and document corpora, plus streaming, curation, labeling, and embedding libraries that operate on them.

Maintained by [Backblaze](https://www.backblaze.com).

### Related Lists

- [Awesome ML Data Pipelines](https://github.com/backblaze-labs/awesome-ml-data-pipelines)
- [Awesome Agent Infrastructure](https://github.com/backblaze-labs/awesome-agent-infrastructure)
- [Awesome Physical AI](https://github.com/backblaze-labs/awesome-physical-ai)
- [Awesome Image Generation](https://github.com/backblaze-labs/awesome-image-generation)
- [Awesome Video Generation](https://github.com/backblaze-labs/awesome-video-generation)
- [Awesome Audio Generation](https://github.com/backblaze-labs/awesome-audio-generation)

## Contents

- [Image-Text Datasets](#image-text-datasets)
- [Video Datasets](#video-datasets)
- [Audio and Speech Datasets](#audio-and-speech-datasets)
- [Document and Text Datasets](#document-and-text-datasets)
- [Data Loading and Streaming](#data-loading-and-streaming)
- [Data Curation and Labeling](#data-curation-and-labeling)
- [Embedding and Indexing Models](#embedding-and-indexing-models)
- [Templates and Example Projects](#templates-and-example-projects)

---

## Image-Text Datasets

> Large-scale image-caption corpora for contrastive and generative training.

- **[COYO-700M](https://github.com/kakaobrain/coyo-dataset)** – 747M curated image-alt-text pairs from Kakao Brain. Alternative to LAION for pretraining multimodal models.
- **[DataComp](https://www.datacomp.ai)** – Benchmark and toolkit for building image-text datasets. DataComp-1B is the reference filtered training set. [Docs](https://github.com/mlfoundations/datacomp)
- **[Conceptual Captions 12M](https://github.com/google-research-datasets/conceptual-12m)** – 12M image-text pairs from Google, harvested from alt-text with automated cleaning. Widely used as a CLIP baseline.
- **[Aria-UI Data](https://huggingface.co/datasets/Aria-UI/Aria-UI_Data)** – 4.2M GUI grounding instruction-image pairs across web (173K images), mobile (104K), and desktop (7.8K) interfaces. Covers versatile and context-aware element grounding for GUI agent training. Apache-2.0. [Docs](https://github.com/AriaUI/Aria-UI)
- **[BLIP3-KALE](https://huggingface.co/datasets/Salesforce/blip3-kale)** – 218M image-text pairs with knowledge-augmented dense captions from Salesforce. Bridges synthetic caption quality and web-scale alt-text factuality. Apache-2.0. [Docs](https://arxiv.org/abs/2411.07461)
- **[Cambrian-10M](https://huggingface.co/datasets/nyu-visionx/Cambrian-10M)** – 10M multimodal instruction-tuning samples from NYU VisionX. Combines VQA, OCR, knowledge-based, and GPT-generated data. Backbone for Cambrian-1 VLM training. Apache-2.0. [Docs](https://cambrian-mllm.github.io/)
- **[FineVision](https://huggingface.co/datasets/HuggingFaceM4/FineVision)** – 24M-sample multimodal instruction-tuning corpus from 200+ sources unified into 185 subsets. Covers general VQA, OCR, chart and table reasoning, science, captioning, grounding, and GUI tasks. Decontaminated against 66 public benchmarks. CC-BY-4.0. [Docs](https://arxiv.org/abs/2510.17269)
- **[LAION-5B](https://laion.ai/blog/laion-5b/)** – 5.85B image-text pairs scraped from Common Crawl. Foundation dataset for Stable Diffusion and many open CLIP models. [Docs](https://huggingface.co/datasets/laion/laion2B-en)
- **[LLaVA-OneVision-Data](https://huggingface.co/datasets/lmms-lab/LLaVA-OneVision-Data)** – 3.9M multimodal instruction-tuning samples across 89 subsets (VQA, OCR, math reasoning, captioning). Training data for the LLaVA-OneVision model family. Apache-2.0. [Docs](https://llava-vl.github.io/blog/2024-08-05-llava-onevision/)
- **[MINT-1T](https://github.com/mlfoundations/MINT-1T)** – One-trillion-token multimodal interleaved corpus of HTML, PDF, and ArXiv documents, released as WebDataset shards on Hugging Face.
- **[Multimodal Textbook](https://huggingface.co/datasets/DAMO-NLP-SG/multimodal_textbook)** – 6.5M keyframes interleaved with 0.8B ASR/OCR tokens from 75K instructional videos (22K class hours). Knowledge-rich pretraining corpus covering math, physics, chemistry. ICCV 2025 Highlight. Apache-2.0. [Docs](https://github.com/DAMO-NLP-SG/multimodal_textbook)
- **[Nemotron-VLM-Dataset-v2](https://huggingface.co/datasets/nvidia/Nemotron-VLM-Dataset-v2)** – NVIDIA's 8M-sample VLM training set spanning image QA, OCR (10 languages), video QA, and chain-of-thought reasoning. Used to train Nemotron Nano 2 VL. CC-BY-4.0. [Docs](https://huggingface.co/blog/nvidia/nemotron-vlm-dataset-v2)
- **[OBELICS](https://huggingface.co/datasets/HuggingFaceM4/OBELICS)** – 141M interleaved image-text web documents, 353M images, 115B tokens, extracted from Common Crawl. Training data for IDEFICS. CC-BY-4.0. [Docs](https://github.com/huggingface/OBELICS)
- **[OmniCorpus](https://huggingface.co/collections/OpenGVLab/omnicorpus)** – 8.6B images interleaved with 1.7T text tokens from Common Crawl, Chinese web, and YouTube. Unified multimodal pretraining corpus. ICLR 2025 Spotlight. CC-BY-4.0. [Docs](https://github.com/OpenGVLab/OmniCorpus)
- **[PangeaInstruct](https://huggingface.co/datasets/neulab/PangeaInstruct)** – 6.45M multilingual multimodal instruction-tuning samples spanning 39 languages and 29 source datasets. Covers VQA, OCR, captioning, and cultural tasks. Training data for the Pangea-7B MLLM. Apache-2.0. [Docs](https://github.com/neulab/Pangea)
- **[PixelProse / Docmatix](https://huggingface.co/datasets/HuggingFaceM4/Docmatix)** – Large-scale document-image instruction dataset from HuggingFace. Useful for training multimodal document-QA models.
- **[PixMo-Cap](https://huggingface.co/datasets/allenai/pixmo-cap)** – 717K dense image captions averaging ~200 words, recorded by human annotators and transcribed via LLM. Pretraining data for the Molmo VLM family. ODC-By-1.0. [Docs](https://molmo.allenai.org/blog)
- **[ReCap-DataComp-1B](https://huggingface.co/datasets/UCSC-VLAA/Recap-DataComp-1B)** – 1.3B DataComp-1B images recaptioned with LLaVA-1.5-LLaMA3-8B. Longer, more detailed captions improve CLIP and text-to-image training. ICML 2025. [Docs](https://github.com/UCSC-VLAA/Recap-DataComp-1B)
- **[ShareGPT4V](https://huggingface.co/datasets/Lin-Chen/ShareGPT4V)** – 1.2M high-detail image captions generated by GPT-4 Vision (100K) and a trained ShareCaptioner (1.1M). Long, world-knowledge-rich descriptions used for VLM pretraining and SFT. ECCV 2024. CC-BY-NC-4.0. [Docs](https://github.com/ShareGPT4Omni/ShareGPT4V)
- **[TextAtlas5M](https://huggingface.co/datasets/CSU-JPG/TextAtlas5M)** – 5.4M image-text pairs for dense text image generation, spanning synthetic and real-world text-rich images (slides, book covers, papers, styled text). Benchmark included. MIT. [Docs](https://github.com/CSU-JPG/TextAtlas)
- **[The Cauldron](https://huggingface.co/datasets/HuggingFaceM4/the_cauldron)** – 50 curated vision-language datasets in a unified instruction-tuning format, covering VQA, OCR, chart/table reasoning, and screenshot-to-code. 7.8M QA pairs, 2.3M images. Training data for IDEFICS2 and SmolVLM. CC-BY-4.0 prompts.
- **[WAON](https://huggingface.co/datasets/llm-jp/WAON)** – 155M Japanese image-text pairs from Common Crawl, filtered with SigLIP scores and pHash deduplication. Largest Japanese VLM pretraining corpus; improves Japanese cultural benchmarks. Apache-2.0 (Japanese copyright law "information analysis" use). [Docs](https://github.com/llm-jp/WAON)

## Video Datasets

> Public video datasets with captions, action labels, or instruction annotations.

- **[Panda-70M](https://snap-research.github.io/Panda-70M/)** – 70M high-quality short video clips with automatically generated captions. Used in several video LLM pretraining runs. [Docs](https://github.com/snap-research/Panda-70M)
- **[WebVid-10M](https://github.com/m-bain/webvid)** – 10M weakly-captioned web videos. Common pretraining corpus for text-to-video and video-language models.
- **[Ego4D](https://ego4d-data.org)** – 3,670 hours of first-person video from 931 participants across 9 countries. Benchmarks for social, hands, memory, forecasting. [Docs](https://ego4d-data.org/docs/)
- **[FineVideo](https://huggingface.co/datasets/HuggingFaceFV/finevideo)** – 43,751 CC-BY YouTube videos (3,425 hours) across 122 categories with rich per-scene annotations including mood, narrative, speech transcripts, and QA pairs. Used to train SmolVLM and InternVL. CC-BY. [Docs](https://huggingface.co/blog/fine-video)
- **[HowTo100M](https://www.di.ens.fr/willow/research/howto100m/)** – 136M narrated instructional video clips from 1.22M YouTube videos. A staple for video-language pretraining. [Docs](https://github.com/antoine77340/howto100m)
- **[InternVid](https://huggingface.co/datasets/OpenGVLab/InternVid)** – 7M videos (~234M clips) with rich captions. Part of the InternVideo foundation-model release. [Docs](https://github.com/OpenGVLab/InternVideo)
- **[OpenVid-1M](https://huggingface.co/datasets/nkp37/OpenVid-1M)** – 1M curated text-video pairs with aesthetic/motion/consistency scores. Includes OpenVidHD-0.4M subset at 1080p. ICLR 2025. [Docs](https://github.com/NJU-PCALab/OpenVid-1M)
- **[PE-Video](https://huggingface.co/datasets/facebook/PE-Video)** – Meta's 1M diverse short videos with text descriptions and 120K human-verified captions. Released with Perception Encoder (2025). CC BY NC 4.0. [Docs](https://github.com/facebookresearch/perception_models)
- **[VideoUFO](https://huggingface.co/datasets/WenhaoWang/VideoUFO)** – 1.09M Creative Commons video clips paired with brief and detailed captions, covering 1,291 user-focused topics derived from real text-to-video prompts. NeurIPS 2025. CC-BY-4.0. [Docs](https://arxiv.org/abs/2503.01739)
- **[ViMix-14M](https://huggingface.co/datasets/TimingYang/ViMix-14M)** – 14M crawl-free, download-ready video-text pairs from merged open sources, with multi-granularity captions (brief, finer, detailed). Validated on retrieval, text-to-video generation, and VQA tasks. Apache-2.0. [Docs](https://arxiv.org/abs/2511.18382)

## Audio and Speech Datasets

> Public speech, music, and sound-event corpora for training and evaluation.

- **[Mozilla Common Voice](https://commonvoice.mozilla.org)** – Open speech corpus built from community contributions. 100+ languages and growing. [Docs](https://commonvoice.mozilla.org/en/datasets)
- **[AudioSet](https://research.google.com/audioset/)** – Google's 2M+ human-labelled 10-second sound clips across 632 classes. Standard corpus for sound-event classification.
- **[CapSpeech](https://huggingface.co/datasets/OpenSound/CapSpeech)** – 10M+ machine-annotated and 360k human-annotated audio-caption pairs for style-captioned TTS. Covers accent, emotion, sound effects, and agent speech tasks. CC-BY-NC-4.0. [Docs](https://github.com/WangHelin1997/CapSpeech)
- **[DAVE](https://huggingface.co/datasets/gorjanradevski/dave)** – Diagnostic benchmark for audio-visual evaluation with 2,426 samples from EPIC-KITCHENS and Ego4D. Requires both modalities to answer; covers 7 task types including temporal ordering and audio-visual alignment. NeurIPS 2025. MIT. [Docs](https://github.com/gorjanradevski/dave)
- **[Emilia](https://huggingface.co/datasets/amphion/Emilia-Dataset)** – 100k+ hours of multilingual, in-the-wild speech data from the Amphion team. Backbone for modern open TTS training. [Docs](https://github.com/open-mmlab/Amphion)
- **[Granary-v2](https://huggingface.co/datasets/nvidia/Granary-v2)** – NVIDIA label manifests and instruction pairs for ASR, translation, and speech QA in 48 languages over 16 public source corpora; audio is obtained separately. OpenMDW-1.1, except the People's Speech subset (CC-BY-SA-4.0).
- **[LibriSpeech](https://www.openslr.org/12)** – 1,000-hour English speech corpus derived from LibriVox. The long-running default ASR benchmark.
- **[MuAViC](https://github.com/facebookresearch/muavic)** – 1,200-hour multilingual audio-visual corpus from TED/TEDx talks in 9 languages with transcriptions and speech-to-text translation labels. First open benchmark for audio-visual speech translation. CC-BY-NC-4.0. [Docs](https://ai.meta.com/blog/muavic-audio-visual-speech-translation-benchmark/)
- **[WavCaps](https://huggingface.co/datasets/cvssp/WavCaps)** – 400k weakly-labelled audio clips with ChatGPT-generated captions from FreeSound, BBC Sound Effects, and AudioSet. Academic use only. [Docs](https://github.com/XinhaoMei/WavCaps)
- **[WAXAL](https://huggingface.co/datasets/google/WaxalNLP)** – Google speech corpus for African languages: ASR data in 19 languages and TTS data in 17. CC-BY-SA-4.0 or CC-BY-4.0, varying by language.
- **[YODAS2](https://huggingface.co/datasets/espnet/yodas2)** – Long-form multilingual YouTube speech corpus (24 kHz): one record per full video, with timestamped utterance transcripts. CC-BY-3.0.

## Document and Text Datasets

> Large-scale web, code, and document corpora used to pretrain multimodal models.

- **[Dolma](https://github.com/allenai/dolma)** – AI2's 3T-token open pretraining corpus with a transparent pipeline. Backbone for OLMo training.
- **[BigDocs-7.5M](https://huggingface.co/datasets/ServiceNow/BigDocs-7.5M)** – 7.5M permissively licensed document image-text pairs from ServiceNow. Covers OCR, structured parsing, captioning, and QA across scientific papers, tables, and UI screenshots. ICLR 2025. CC-BY-4.0. [Docs](https://bigdocs.github.io/)
- **[Common Corpus](https://huggingface.co/blog/Pclanglais/common-corpus)** – 2T-token fully open text corpus from PleIAs. Public-domain and permissive text only — usable for commercial training. [Docs](https://huggingface.co/collections/PleIAs/common-corpus-65d46e3ea3980fdcd66a5613)
- **[DCLM-Baseline](https://huggingface.co/datasets/mlfoundations/dclm-baseline-1.0)** – 4T-token filtered web corpus from 240T-token Common Crawl pool. Trains 7B models to 64% MMLU at 2.6T tokens. NeurIPS 2024. [Docs](https://github.com/mlfoundations/dclm)
- **[FinePDFs](https://huggingface.co/datasets/HuggingFaceFW/finepdfs)** – Text extracted from about 475M PDFs in 1,733 languages (~3T tokens), sourced from Common Crawl by the HuggingFace FineWeb team. ODC-By-1.0.
- **[FineWeb / FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb)** – 15T high-quality English tokens filtered from 96 Common Crawl dumps. Edu variant is ~1.3T educational-content tokens. [Docs](https://huggingface.co/blog/fineweb)
- **[PDFA-eng-wds](https://huggingface.co/datasets/pixparse/pdfa-eng-wds)** – 18M English PDF pages (~9.7B tokens) in WebDataset shards with per-word bounding boxes, line-level OCR, and embedded-image annotations. Pretraining corpus for OCR-free document VLMs; used by IDEFICS2. Common Crawl terms. [Docs](https://github.com/huggingface/pixparse)
- **[The Stack v2](https://huggingface.co/datasets/bigcode/the-stack-v2)** – 3TB of permissively licensed source code across 600+ programming languages. Training data for StarCoder/StarCoder2. [Docs](https://huggingface.co/blog/bigcode-the-stack)

## Data Loading and Streaming

> Formats and libraries for streaming multimodal data from object storage into training jobs.

- **[HuggingFace Datasets](https://huggingface.co/docs/datasets)** – Unified loading, streaming, and processing of thousands of datasets. Native Arrow/Parquet with memory-mapped access. [Docs](https://github.com/huggingface/datasets) | SDK: Python
- **[Lance](https://lancedb.github.io/lance/)** – Columnar format designed for ML. 100x faster random access than Parquet, versioned, zero-copy from object storage. [Docs](https://github.com/lancedb/lance) | SDK: Python, Rust
- **[WebDataset](https://github.com/webdataset/webdataset)** – PyTorch dataset format packaging samples as tar shards. Streams directly from S3-compatible object storage. [Docs](https://webdataset.github.io/webdataset/) | SDK: Python
- **[MosaicML Streaming](https://docs.mosaicml.com/projects/streaming/en/stable/)** – Deterministic, shuffled, resumable streaming of datasets from cloud storage. Shard format: MDS. [Docs](https://github.com/mosaicml/streaming) | SDK: Python
- **[Lhotse](https://github.com/lhotse-speech/lhotse)** – Speech and audio data preparation and loading toolkit with cut manifests, sharded and streaming IO, and dynamic batching. SDK: Python
- **[LitData](https://github.com/Lightning-AI/litData)** – Optimize datasets into chunked shards and stream them from S3-compatible object storage into PyTorch training jobs. SDK: Python
- **[Megatron Energon](https://github.com/NVIDIA/Megatron-Energon)** – Multimodal data loader for Megatron built on WebDataset, with a metadata layer, dataset blending, sequence packing, and mid-epoch resume. SDK: Python
- **[Ray Data](https://docs.ray.io/en/latest/data/data.html)** – Distributed data loading and preprocessing inside Ray. Native connectors for Parquet on S3-compatible stores. SDK: Python

## Data Curation and Labeling

> Tools for deduplication, cleaning, filtering, and annotating multimodal datasets.

- **[Label Studio](https://labelstud.io)** – Open-source labeling platform supporting text, image, audio, video, and time-series. [Docs](https://labelstud.io/guide/) | SDK: Python
- **[CVAT](https://www.cvat.ai)** – Computer vision annotation tool with strong video and 3D support. Originally from Intel, now community-maintained. [Docs](https://docs.cvat.ai)
- **[cleanlab](https://cleanlab.ai)** – Finds label errors, outliers, and dataset issues automatically with confident-learning methods. [Docs](https://docs.cleanlab.ai) | SDK: Python
- **[FiftyOne](https://voxel51.com/fiftyone)** – Open-source dataset curation and model-evaluation toolkit for CV. Rich UI for exploring image/video datasets. [Docs](https://docs.voxel51.com) | SDK: Python
- **[Datatrove](https://github.com/huggingface/datatrove)** – HuggingFace's data-processing library for LLM pretraining. Parallel filters, deduplication, tokenization pipelines. SDK: Python
- **[fastdup](https://www.visual-layer.com)** – Unsupervised analysis of large visual datasets. Detects duplicates, outliers, mislabels, and leakage in minutes. [Docs](https://github.com/visual-layer/fastdup) | SDK: Python
- **[Cosmos-Curate](https://github.com/nvidia-cosmos/cosmos-curate)** – NVIDIA's distributed video curation pipeline for world foundation model training. Splits, annotates, filters, and deduplicates video at scale using Ray. Apache-2.0.
- **[Data-Juicer](https://github.com/modelscope/data-juicer)** – Composable data-processing toolkit with 200+ operators spanning text, image, audio, and video. Scales from a laptop to 1000-node Ray clusters. NeurIPS 2025 Spotlight. Apache-2.0. [Docs](https://github.com/modelscope/data-juicer/blob/main/docs/Operators.md) | SDK: Python
- **[Docling](https://github.com/docling-project/docling)** – Document-to-AI-format conversion pipeline supporting PDF, DOCX, PPTX, images, and audio. Extracts layout, tables, charts, and text into Markdown/JSON for multimodal training pipelines. MIT. [Docs](https://docling-project.github.io/docling/) | SDK: Python
- **[marker](https://github.com/datalab-to/marker)** – Converts PDFs and other documents to Markdown or JSON with layout and table handling, for building document datasets. Code Apache-2.0; model weights under a modified OpenRAIL-M license (commercial use limited above $5M funding/revenue). SDK: Python
- **[NeMo Curator](https://github.com/NVIDIA-NeMo/Curator)** – GPU-accelerated curation toolkit from NVIDIA. Handles text, image, video, and audio at scale using RAPIDS and Ray. Apache-2.0. [Docs](https://docs.nvidia.com/nemo-framework/user-guide/latest/datacuration/index.html) | SDK: Python
- **[olmOCR](https://github.com/allenai/olmocr)** – Toolkit that converts PDFs and page images into clean text with a vision-language model, for building document training corpora. SDK: Python
- **[SemHash](https://github.com/MinishLab/semhash)** – Lightweight multimodal library for semantic deduplication, outlier filtering, and representative sample selection across text, images, and audio. SDK: Python

## Embedding and Indexing Models

> Multimodal embedding models and frameworks for building searchable indices.

- **[FAISS](https://github.com/facebookresearch/faiss)** – Meta's library for efficient similarity search of dense vectors. The reference ANN library for research-scale indexing. [Docs](https://faiss.ai) | SDK: Python, C++
- **[sentence-transformers](https://www.sbert.net)** – PyTorch framework for training and using dense embedding models. De-facto library for semantic search. [Docs](https://github.com/UKPLab/sentence-transformers) | SDK: Python
- **[OpenCLIP](https://github.com/mlfoundations/open_clip)** – Open-source reproduction of CLIP with many trained checkpoints (including SigLIP and EVA-CLIP variants). SDK: Python
- **[BGE (BAAI General Embedding)](https://github.com/FlagOpen/FlagEmbedding)** – Family of multilingual text embeddings from BAAI. Top performers on MTEB; extended to visual and multimodal variants.
- **[Nomic Embed](https://www.nomic.ai/embed)** – Open multimodal embedding family from Nomic. Nomic Embed Vision pairs with Nomic Embed Text for unified image/text search. [Docs](https://docs.nomic.ai)
- **[ColPali](https://github.com/illuin-tech/colpali)** – Training and inference code for ColPali-family late-interaction models that embed document page images for visual retrieval. SDK: Python
- **[jina-embeddings-v4](https://huggingface.co/jinaai/jina-embeddings-v4)** – 3.8B-parameter multimodal embedding model for text, images, and visual documents (charts, tables). Supports dense and late-interaction retrieval across 30+ languages. Non-commercial (Qwen Research License). [Docs](https://jina.ai/news/jina-embeddings-v4-universal-embeddings-for-multimodal-multilingual-retrieval/) | SDK: Python
- **[MMEB-train](https://huggingface.co/datasets/TIGER-Lab/MMEB-train)** – 2.1M training samples for the Massive Multimodal Embedding Benchmark. Covers visual QA, image retrieval, classification, and grounding across 20 datasets. Apache-2.0.
- **[Qwen3-VL-Embedding](https://github.com/QwenLM/Qwen3-VL-Embedding)** – Multimodal embedding (2B, 8B) and reranker models for text, image, screenshot, and video retrieval, built on Qwen3-VL. SDK: Python
- **[SigLIP 2](https://huggingface.co/collections/google/siglip2-67b5dcef38c175486e240107)** – Google's sigmoid loss for contrastive image-text pretraining. SigLIP 2 adds multilingual and dense-caption training. [Docs](https://github.com/google-research/big_vision)
- **[vdr-multilingual-train](https://huggingface.co/datasets/llamaindex/vdr-multilingual-train)** – 500K multilingual query-image pairs collected from public internet PDFs with VLM-generated queries. Training set for visual document retrieval models; spans English, German, French, Spanish, and Italian. Apache-2.0. [Docs](https://huggingface.co/blog/vdr-2b-multilingual)
- **[VLM2Vec](https://github.com/TIGER-AI-Lab/VLM2Vec)** – Framework for training VLMs as dense embedding models. Ships MMEB-V2 benchmark with 78 tasks across images, videos, and visual documents. [Docs](https://tiger-ai-lab.github.io/VLM2Vec/) | SDK: Python

## Templates and Example Projects

> Reference implementations, demos, and starter projects.

- **[img2dataset](https://github.com/rom1504/img2dataset)** – Fast, resumable tool to turn image-URL lists into WebDataset shards. Routinely used to download LAION-scale datasets. SDK: Python
- **[video2dataset](https://github.com/iejMac/video2dataset)** – Download, trim, and package large video datasets into WebDataset shards.
- **[DataComp Quickstart](https://github.com/mlfoundations/datacomp#quickstart)** – Reference workflow for downloading, filtering, and training on DataComp. Good starting point for custom filters.

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). One entry per PR — edit `entries.yaml` only and let the maintainers regenerate `README.md`.

## Start building with Genblaze

Save on tokens by using the [Genblaze](https://github.com/backblaze-labs/genblaze) SDK — Backblaze's open-source Python SDK for AI-generated video, audio, and images. It orchestrates multi-provider generation pipelines with built-in, tamper-evident provenance and native Backblaze B2 storage.

## License

Released under [CC0 1.0 Universal](LICENSE). You may copy, modify, and redistribute without attribution.

## About Backblaze B2

[Backblaze B2 Cloud Storage](https://www.backblaze.com/cloud-storage) is S3-compatible object storage designed for AI and media workloads. This list is maintained as part of our work making B2 a convenient storage layer for AI workflows.
