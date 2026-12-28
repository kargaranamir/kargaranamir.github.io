---
layout: post
title: On Impactful Research
date: 2026-10-26 00:00:00-0400
description: "Writing papers is easy; making an impact is not. An overview of my research and open-source work: the Glot tools from CIS NLP at LMU Munich, the CommonGlot and SIGIranic communities I lead, my answers to Graham Neubig's questions on impact, and what I want to do next."
categories: personal-posts
giscus_comments: false
comments: false
related_posts: false
related_publications: kargaran-2023-glotlid, imanigooghari-2023-glot, kargaran-2024-glotcc, penedo-2025-fineweb2, penedo-2026-finetranslations, mokhtarabadi-2026-iranic
---

I am Amir Hossein Kargaran. Most of my research is about one question: how do we make language technology work for the thousands of languages that are still left behind? This post is a short map of what I have worked on, the communities I lead, and the kind of research I want to do next.

### Papers are easy; impact is hard

Writing a paper has never been easier. There are more venues, more workshops, and language models that can help draft, plot, and polish in an afternoon. A small benchmark gain or a new dataset split can each become a paper. The number of papers keeps growing, but the number of ideas that change how people work does not grow at the same pace.

So the question I try to ask is not "can this be published?" but "will this matter to anyone after it is published?" Peyman Milanfar put it better than I can:

> Most papers are never cited. Most cited papers are never read. Most citations don't matter.
>
> Nobody remembers a tiny benchmark gain. They remember the idea that makes a hard concept clear.
>
> Write to teach, not to be cited, and you will be cited.
>
> — Peyman Milanfar, LinkedIn, 2026

At EMNLP 2026, Graham Neubig gave a keynote on [the value of open research in language modeling](https://underline.io/events/535/schedule/sessions/23298/lecture/169662-on-the-value-of-open-research-in-languag) and ended with questions every researcher should be able to answer:

> What impact do you want to achieve with your research?
> Specifically, who do you want to pay attention to your work?
> How should they change their behavior after your work?
> How can you convince them to change their behavior?
> If you don't know the answers, ask!

In the same talk, he listed what makes a good language model system: accuracy on one axis (on what task, with what metric, in what setting, and in **what language**), and cost, size, safety, privacy, and adaptability on the other. That small line, "what language," is where most of my work lives. I am looking for that kind of impact: work that someone else picks up, uses, and builds on.

### CIS NLP and the Glot tools

During my PhD at the [Center for Information and Language Processing (CIS)](https://cis.lmu.de) at LMU Munich, I built most of my open tools under [cisnlp](https://github.com/cisnlp), the group's GitHub organization. Together they form what I call [GlotSuite]({{ '/glotsuite/' | relative_url }}):

- **GlotLID**, a language identifier built for noisy web text {% cite kargaran-2023-glotlid %}. I am now building GlotLID v4, which covers more than 2,500 languages.
- **Glot500**, a corpus and language model for 500+ languages {% cite imanigooghari-2023-glot %}.
- **GlotScript**, for identifying the writing systems of thousands of languages {% cite kargaran-2024-glotscript %}.
- **MaskLID**, for language identification in code-switched text {% cite kargaran-2024-masklid %}.
- **GlotCC**, an open CommonCrawl corpus and pipeline for 1,000+ languages {% cite kargaran-2024-glotcc %}.
- **GlotWeb**, a web index for 400+ minority languages {% cite sefat-2026-glotweb %}.
- **GlotOCR Bench**, which shows that OCR models still struggle beyond a handful of scripts {% cite kargaran-2026-glotocr %}.

The part I am proudest of is that these tools are used beyond our own papers:

- GlotLID is the language identifier behind [FineWeb2](https://arxiv.org/abs/2506.20920), Hugging Face's multilingual pre-training dataset, and behind [FinePDFs](https://huggingface.co/datasets/HuggingFaceFW/finepdfs) and Meta's [Omnilingual MT](https://arxiv.org/abs/2603.16309).
- GlotScript is used in [EMMA-500](https://arxiv.org/abs/2409.17892).
- GlotStoryBook is used in [BabyBabelLM](https://arxiv.org/abs/2510.10159).

With Hugging Face, I also co-authored two large multilingual datasets:

- **FineWeb2**, pre-training data for 1,000+ languages, with one pipeline adapted to every language {% cite penedo-2025-fineweb2 %}.
- **FineTranslations**, a parallel dataset of over one trillion tokens between English and 500+ languages, built by translating FineWeb2 documents into English, to improve machine translation into lower-resource languages {% cite penedo-2026-finetranslations %}.

I have also worked on understanding what multilingual and code models learn inside: evaluating English-centric LLMs through cross-lingual alignment {% cite kargaran-2025-mexa %}, how programming concepts and neurons are shared in code models {% cite kargaran-2025-programming %}, relation-specific neurons {% cite liu-2025-relation %}, how multilingual factual knowledge is acquired during pretraining {% cite liu-2025-tracing %}, and how transliteration improves cross-lingual alignment {% cite liu-2025-transliterations %}.

### CommonGlot

[CommonGlot](https://github.com/CommonGlot) is the non-profit, open-source initiative I lead for all languages. Its rule is simple: **we do impact.** Most language technology serves a few dozen languages; CommonGlot builds and documents the open tools, corpora, and benchmarks that reach the rest. It is now the open home of GlotSuite, and what I am working on there right now includes:

- **A booklet for every language and script.** The [CommonGlot website](https://commonglot.github.io) is a directory, like Glottolog or Ethnologue but focused on technology, covering 7,000+ languages and 170+ scripts. Each language and writing system gets a page showing where it is spoken, how it is written, how endangered it is, and which language identifiers, corpora, language models, and OCR systems support it today. It makes the coverage gaps visible, which is the first step to closing them.
- **[UDHR+](https://github.com/CommonGlot/udhr)**, the most complete collection of the Universal Declaration of Human Rights: 580 translations in 490 languages and 43 scripts, combining the Unicode UDHR collection with translations from the UN's own PDFs. The UDHR is one of the few texts that exists in hundreds of languages, which makes it a common starting point for parallel data and evaluation.
- **[fastText-turbo](https://github.com/CommonGlot/fastText-turbo)**, a drop-in replacement for fastText (`pip install fasttext-turbo`) that makes language identifiers like GlotLID, and any other fastText model, much faster: the same models and predictions, about 4x faster on a single CPU core, multi-threaded batch prediction, and GPU prediction that roughly triples throughput, which matters when you filter web-scale data.

Most of the world's languages are still computationally invisible, and closing that gap will not come from another 0.3-point gain on English. It comes from open resources, from a public record of what exists, and from people who care about their languages working together.

### SIGIranic

For Iranian languages, I lead [SIGIranic](https://github.com/sigiranic). Persian and its sister languages are close to my heart (I wrote about that [here]({% post_url 2025-11-01-iranic %})). Our survey of 495 papers mapped where Iranic NLP stands and where the gaps are, and comes with a website of language maps and resources {% cite mokhtarabadi-2026-iranic %}. Earlier, I worked on temporal tagging for Persian {% cite kargaran-2022-hengam %}.

### Other contributions

- **Evaluation and benchmarks:** the community-built Last Translation Benchmark {% cite zouhar-2026-ltb %}, and studies of how LLMs behave under pressure, such as answer instability under counterarguments {% cite nikeghbal-2026-whoflips %} and hidden societal biases {% cite nikeghbal-2025-cobia %}.
- **The research process itself:** an analysis of ICLR peer review and rebuttals {% cite kargaran-2025-iclr %}.
- **Software engineering:** GitHub issue report templates {% cite nikeghbal-2023-girtdata %} {% cite nikeghbal-2024-girtmodel %} and LLM-based menu design {% cite kargaran-2023-menucraft %}.
- **Before NLP:** detecting ad trackers on the web {% cite kargaran-2021-wideadgraph %} and alarm similarity measures in process control {% cite kargaran-2021-alarmsimilarity %}.
- **Service:** co-organizing the MELT workshop at COLM 2025, reviewing for ACL, EMNLP, ICLR and others, and an Outstanding Reviewer award at EMNLP 2026 (more on the [service page]({{ '/service/' | relative_url }})).

### Seeing myself in Neubig's questions

I tried answering his questions honestly for my own work.

**What impact do I want?** I want language technology to stop treating most of the world's languages as an afterthought. Concretely: more languages in the data models are trained on, better quality for that data, and evaluation that always asks "in what language?"

**Who should pay attention?** Two audiences. First, the people who build pre-training datasets and models, in open labs and in industry, because they decide which languages make it in. Second, the language communities themselves, who know their languages best and need tools that respect them.

**How should they change their behavior?** Model builders should cover more languages and filter them carefully instead of dropping what a weak language identifier cannot recognize. Evaluators should report results beyond a few high-resource languages. Communities should be able to collect and release their own data openly, with tools that make this easy.

**How can I convince them?** Neubig's own example helped me here: if you want a company to adopt your method, you need a different argument than if you want scientists to use your model. For dataset builders, the argument is a tool that drops into their pipeline and works at scale, which is how GlotLID ended up in FineWeb2, FinePDFs, and Omnilingual MT. For communities, the argument is something they can use today: a corpus, a demo, a benchmark that shows their language. Papers alone rarely convince anyone; working, open tools do.

**If I don't know, ask.** This is the part I want to do much more of.

### What I want to do next

- **Fewer, bigger projects.** Choose problems by who will use the result, not by how quickly they turn into a paper.
- **Ask before building.** Talk to dataset builders, model developers, and speakers of under-served languages about what actually blocks them, and let that set the agenda for CommonGlot and SIGIranic.
- **Measure impact by use.** Downloads, pipelines that adopt a tool, communities that release data with it: these matter more to me than citation counts.
- **Teach.** Write papers, docs, and tutorials that make hard ideas clear, so others can build on them, as Milanfar suggests.

### Let's talk

If you care about a language that technology has left behind, or about research that is used rather than only cited, I would be happy to hear from you, whether to collaborate, to join CommonGlot or SIGIranic, or just to ask a question.
