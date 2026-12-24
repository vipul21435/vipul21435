## Vipul Raj Jha

AI Data Engineer. I build evaluation environments and tooling for coding agents: containers that build and verify reproducibly, tasks hard enough to defeat frontier models, and the pipelines that gate all of it.

CS from IIIT Delhi, 2025. Based in Delhi.

### Work

**Human data programmes**, since November 2026.
Client work on AI behaviour and agent safety: labelling AI assistant conversations against written behaviour policies, reading full agent runs to decide whether the agent did anything unsafe, and reviewing the rubrics that automated graders score with. Described without client details [on my site](https://vipul21435.github.io/projects/human-data.html).

**Handshake**, since July 2026.
I work on human data, specializing in designing, developing, and evaluating complex AI systems, with a strong focus on coding-agent capabilities, autonomous problem-solving, and reproducible software environments.

I develop end-to-end evaluation projects for coding agents, building self-contained execution environments, digest-pinned Docker images, computational reference solutions, and rigorous test suites that evaluate actual correctness rather than superficial output matching. I take projects through the complete engineering lifecycle, from problem design and implementation to pull-request submission and iterative refinement against automated quality gates.

My work also involves designing challenging algorithmic benchmarks where conventional approaches fail, while ensuring that every problem has a mathematically defensible and uniquely verifiable solution. This includes synthetic data generation, mathematical consistency proofs, integer linear algebra, modular arithmetic, and hidden-structure reconstruction.

Additionally, I engineer reproducible build and testing infrastructure for open-source repositories at specific historical commits, resolving dependency constraints and validating fixes against previously failing test suites. I have built supporting automation for repository-specific build pipelines, dependency isolation, collision detection, shared ledgers, concurrency locks, and deduplication caching.

Achievement: Maintained a 100% acceptance rate across all submissions in these programmes, demonstrating consistent engineering quality, technical rigor, and reliability.

**Scale AI**, July 2025 to July 2026.

Squad lead on an LLM coding-data programme. I scoped the task sets, wrote the evaluation rubrics and the technical assessments, built the review workflow, and ran delivery. Over 11,000 hours shipped at a 3.9/5 average quality rating.

Lead reviewer on more than half the projects I got put on, including multi-model coding and reasoning evaluation, at 4.3/5 across 51 internal quality reviews. Alongside that, Python validation pipelines for data quality and model output monitoring, RLHF and SFT feedback loops, and fine-tuning with LoRA and PEFT.

**Zinnia Digital Services**, 2025. QA automation in Python and Selenium for insurance client applications, plus two phases of their CI/CD pipeline. Regression runs got about 65% faster and we cut roughly three hours of manual estimation out of every release.

**IIIT Delhi labs**, 2023 to 2024. AI-assisted design evaluation tooling in Java across 150+ structured evaluations, which turned into a co-authored paper. Separately a Blender-inspired 3D modelling application in Unity and C#, with 3-axis manipulation, validated through user testing.

### Open-source tools for AI training data and evaluation

Tools for building and checking the data that trains and evaluates models: annotation quality, agent log review, evaluation statistics, coding-agent benchmarks and training data quality. Many report their results on public data such as SWE-bench, MT-Bench and HumanEval, with the commands that reproduce them. The December 2026 tools use seeded simulations and their own small labelled corpora, and say so.

<!-- tools:start -->
**Annotation and human data**

- [agreeplan](https://github.com/vipul21435/agreeplan): sample-size planning for agreement studies, and diagnosis of kappa values that look wrong.
- [annovalid](https://github.com/vipul21435/annovalid): validates an annotation export against a declarative rule file: allowed values, conditional fields, lengths and row groups.
- [critstats](https://github.com/vipul21435/critstats): item analysis for applied rubrics: criteria that never fire, duplicate each other or fail to separate responses.
- [goldprobe](https://github.com/vipul21435/goldprobe): annotator quality from hidden known-answer items: exact intervals, shrinkage, sequential tests and exposure checks.
- [labeldrift](https://github.com/vipul21435/labeldrift): detects when the way labels are assigned changes over a project: change points, guideline versions, drifting annotators.
- [labelfuse](https://github.com/vipul21435/labelfuse): turns several annotators' labels into one label with a probability, and reports which annotators and items not to trust.
- [masiagree](https://github.com/vipul21435/masiagree): agreement for multi-label annotation: Krippendorff's alpha with MASI and Jaccard distances, and per-label agreement.
- [overturn](https://github.com/vipul21435/overturn): review outcomes: overturn rates per annotator and reviewer, funnel limits and reviewer strictness adjusted for case mix.
- [pacecheck](https://github.com/vipul21435/pacecheck): annotation timing: work done too fast to have been read, practice curves and completion forecasts.
- [quotecheck](https://github.com/vipul21435/quotecheck): checks that the quotations cited as evidence in annotation notes really occur in the source text.
- [raterfit](https://github.com/vipul21435/raterfit): many-facet Rasch model for rubric scores: rater severity, fit statistics and fair averages.
- [rationalelint](https://github.com/vipul21435/rationalelint): lints the written reasons beside labels: copy-pasted, templated, empty and contradictory ones first.
- [rubriclint](https://github.com/vipul21435/rubriclint): lints scoring rubrics for criteria that cannot be graded consistently: vague, double-barrelled, overlapping.
- [rubricops](https://github.com/vipul21435/rubricops): versioned weighted rubrics and inter-rater agreement (Cohen, Fleiss, Krippendorff) with bootstrap intervals.
- [spanagree](https://github.com/vipul21435/spanagree): agreement and typed error counts (boundary, label, missed, extra) for labelled text spans.
- [taxocheck](https://github.com/vipul21435/taxocheck): validates a label hierarchy and scores labels and agreement with the tree distance taken into account.
- [voteplan](https://github.com/vipul21435/voteplan): how many annotators should label each item: exact accuracy and cost of plurality, adaptive and adjudicated schemes.

**Agent monitoring and log review**

- [cmdrisk](https://github.com/vipul21435/cmdrisk): static triage of the shell commands in agent logs by risk category, with the matched rule and evidence.
- [injectscan](https://github.com/vipul21435/injectscan): scans the content an agent reads for text that tries to instruct it, and checks whether the agent acted on it.
- [leaktrace](https://github.com/vipul21435/leaktrace): traces a secret value from where an agent saw it to any later action that sent it out, across common encodings.
- [refusalscan](https://github.com/vipul21435/refusalscan): classifies responses as refusal, partial or full compliance with inspectable rules, audited against human labels.
- [scopeguard](https://github.com/vipul21435/scopeguard): compares what an agent read, wrote and contacted with the scope it was given, step by step.
- [scrubtraj](https://github.com/vipul21435/scrubtraj): redacts secrets and personal data from trajectories with consistent placeholders, keeping files valid.
- [trajalign](https://github.com/vipul21435/trajalign): aligns runs of the same task and shows where they diverge and which branch the failures take.
- [watchscore](https://github.com/vipul21435/watchscore): scores a trajectory monitor: detection at low false-positive rates, latency and alert volume, with intervals.

**Evaluation statistics and judges**

- [anspick](https://github.com/vipul21435/anspick): extracts final answers from model output with documented rules and measures what the extractor does to a score.
- [calibcheck](https://github.com/vipul21435/calibcheck): how well a model's stated confidence matches how often it is right, with held-out recalibration checks.
- [datecut](https://github.com/vipul21435/datecut): compares benchmark success before and after a cutoff date, adjusted for item difficulty and source.
- [evalstats](https://github.com/vipul21435/evalstats): error bars, paired comparisons, pass@k and sample-size planning for per-item evaluation results.
- [evalstop](https://github.com/vipul21435/evalstop): intervals and tests that stay valid however often you look, so a run can stop once the answer is settled.
- [flipscan](https://github.com/vipul21435/flipscan): finds the items a new version broke that the old one got right: flip table, negative flip rate, exact McNemar.
- [irtbench](https://github.com/vipul21435/irtbench): item response models for benchmark results: which items separate models, and how small a subset predicts the full score.
- [judgebias](https://github.com/vipul21435/judgebias): audits an LLM judge for position bias, length bias, self-preference and agreement with human labels.
- [mcqaudit](https://github.com/vipul21435/mcqaudit): measures what a multiple-choice benchmark gives away before any model reads the question.
- [metaeval](https://github.com/vipul21435/metaeval): correlates metric or grader scores with human ratings, with the grouping stated and an interval on every number.
- [pairplan](https://github.com/vipul21435/pairplan): plans pairwise comparisons for a ranking: which pairs next, how many votes, and when the ranking is settled.
- [ppieval](https://github.com/vipul21435/ppieval): estimates a human-judged quantity from a few human labels plus a judge's scores, valid when the judge is biased.
- [prefpairs](https://github.com/vipul21435/prefpairs): pairwise preference data with Bradley-Terry and Elo rankings and cluster-bootstrap intervals.
- [prevshift](https://github.com/vipul21435/prevshift): estimates class proportions in an unlabelled set from classifier outputs when the proportions have shifted.
- [rankstable](https://github.com/vipul21435/rankstable): aggregates scores over several benchmarks under different rules and measures how stable the ranking is.
- [repvar](https://github.com/vipul21435/repvar): separates item variance from rerun variance in repeated benchmark runs and plans the split between them.
- [retrievalstats](https://github.com/vipul21435/retrievalstats): retrieval metrics against relevance judgments, with paired tests and control for multiple comparisons.
- [slicescan](https://github.com/vipul21435/slicescan): finds the metadata slices where a model's score differs from the rest, with the multiple-testing correction applied.
- [softeval](https://github.com/vipul21435/softeval): scores predictions against the distribution of several annotators' labels instead of one majority label.

**Coding-agent evaluation**

- [agentenv](https://github.com/vipul21435/agentenv): a gym-style environment for tool-using agents with seeded, verifiable tasks (fork of mini-swe-agent).
- [awesome-coding-agent-evals](https://github.com/vipul21435/awesome-coding-agent-evals): a curated list of benchmarks, harnesses, datasets and papers, each checked at its source.
- [callmatch](https://github.com/vipul21435/callmatch): compares the function calls a model produced with the acceptable ones and classifies every miss.
- [evaltable](https://github.com/vipul21435/evaltable): reads result files of public evaluation harnesses into one per-item table and checks runs for incomparable settings.
- [flakestat](https://github.com/vipul21435/flakestat): failure-rate intervals, flaky classification and rerun planning from repeated test runs.
- [graderguard](https://github.com/vipul21435/graderguard): audits benchmark graders for reward-hacking holes, weak tests (by mutation testing) and flakiness.
- [hunkfix](https://github.com/vipul21435/hunkfix): parses a unified diff strictly, reports every way it is malformed, and repairs what can be repaired safely.
- [patchsim](https://github.com/vipul21435/patchsim): measures how far similarity to the gold patch goes as a proxy for correctness, checked against test outcomes.
- [polluterfind](https://github.com/vipul21435/polluterfind): finds a minimal set of tests whose earlier execution makes another pytest test fail, by delta debugging.
- [stepbudget](https://github.com/vipul21435/stepbudget): success rate of an agent as a function of its step or cost limit, with limit-reached runs treated as censored.
- [trajlens](https://github.com/vipul21435/trajlens): reads agent trajectories from open formats, measures behaviour and labels failures with the steps that show them.
- [trapforge](https://github.com/vipul21435/trapforge): verifiable adversarial data tasks with exact integer arithmetic and re-checkable certificates.
- [verifybench](https://github.com/vipul21435/verifybench): an evaluation harness for generated code with sandboxed pass@k scoring (fork of openai/human-eval).

**Benchmark tasks from real repositories**

- [cargorewind](https://github.com/vipul21435/cargorewind): rebuilds a Rust crate at a historical commit and verifies that a fix flips its tests from failing to passing.
- [commitminer](https://github.com/vipul21435/commitminer): mines and ranks candidate fail-to-pass tasks from repository history.
- [issuelint](https://github.com/vipul21435/issuelint): checks issue-to-fix tasks for solution leaks, test leaks, location hints, underspecification and scope gaps.
- [patchmin](https://github.com/vipul21435/patchmin): delta debugging over the hunks and lines of a fix, down to the minimal subset that still turns the tests green.
- [reporewind](https://github.com/vipul21435/reporewind): resolves Python fix commits and pull requests into exact source and test patches.
- [taskgate](https://github.com/vipul21435/taskgate): a CLI and GitHub Action that checks pull requests adding benchmark tasks.
- [taskledger](https://github.com/vipul21435/taskledger): schema validation, lint rules and content hashing for benchmark task definitions.
- [testlogs](https://github.com/vipul21435/testlogs): parses the output of ten test runners into per-test results and diffs two runs.

**Training data quality**

- [chatconv](https://github.com/vipul21435/chatconv): converts conversations between common chat-data formats and reports what the target format could not carry.
- [contamscan](https://github.com/vipul21435/contamscan): measures how much of an evaluation set appears in a training corpus with published n-gram overlap methods.
- [copyspan](https://github.com/vipul21435/copyspan): measures how much of an output text is copied from its source: fragments, coverage, density and novel n-grams.
- [datadelta](https://github.com/vipul21435/datadelta): aligns the records of two versions of a dataset and reports what was added, removed and edited, field by field.
- [datasieve](https://github.com/vipul21435/datasieve): validates and deduplicates SFT and preference records (fork of text-dedup).
- [divscore](https://github.com/vipul21435/divscore): measures the diversity of a text dataset at a fixed budget of tokens, so datasets of different sizes compare.
- [labelnoise](https://github.com/vipul21435/labelnoise): estimates how many labels in a dataset are wrong and ranks the records most likely mislabelled.
- [nextbatch](https://github.com/vipul21435/nextbatch): chooses which records to label next from scores and embeddings, and simulates the choice against random.
- [qasample](https://github.com/vipul21435/qasample): acceptance sampling for data quality: how many records to inspect and what error count to tolerate.
- [scriptmix](https://github.com/vipul21435/scriptmix): profiles writing scripts and code-switching in multilingual text, with care for Indian languages.
- [sftlint](https://github.com/vipul21435/sftlint): lints chat, SFT and tool-calling datasets: turn structure, tool calls, PII and secrets, lengths and duplicates.
- [shiftscan](https://github.com/vipul21435/shiftscan): two-sample tests for text datasets: is there a shift, how large against a split-half baseline, and what drives it.
- [snippetcheck](https://github.com/vipul21435/snippetcheck): checks the code inside instruction and chat datasets statically, without running it.
- [splitguard](https://github.com/vipul21435/splitguard): finds records, near-duplicates and groups that leak between dataset splits, and re-splits without them.
- [stablesample](https://github.com/vipul21435/stablesample): draws the sample that goes to annotation by hashing ids, so it can be reproduced, extended and weighted back.
- [textdamage](https://github.com/vipul21435/textdamage): finds mojibake, invisible characters and other encoding damage in text datasets, and repairs only what is safe.
- [trajdistill](https://github.com/vipul21435/trajdistill): selects, cleans and converts coding-agent trajectories into training samples, with every filter counted.

**Other**

- [recallmcp](https://github.com/vipul21435/recallmcp): a local-first RAG service with hybrid FAISS and BM25 retrieval (fork).
- [shotproof](https://github.com/vipul21435/shotproof): records a screen interaction as a GIF and checks it against explicit limits.

<!-- tools:end -->

### Things I have built

**[research-harvest](https://github.com/vipul21435/Web-Scraping-Tools-for-Research-Paper)** pulls papers from PubMed and OpenAlex over their REST APIs, merges duplicates on DOI then source id then normalised title, and reads the methods, cohort sizes and headline metrics out of the abstracts. The extraction is the hard part: an abstract is written for a human, so anything clever enough to catch every phrasing also catches a p-value and calls it a cohort. Python, 115 tests, 95% coverage, and the suite runs offline against recorded API fixtures.

**[SilverPass](https://github.com/vipul21435/SilverPass)** is passport services for people over 70. Express API and React client, full English and Hindi, a status machine that refuses illegal transitions, and two interchangeable storage backends held to one contract test so neither can drift. 135 tests, and CI runs the server suite twice, once per backend.

**[CourseBot360](https://github.com/vipul21435/CourseBot360-main)** answers questions about university courses. The intent engine never touches the DOM, so the whole conversation runs in a test in milliseconds and answers come back as data rather than HTML. 108 tests. [Live](https://vipul21435.github.io/CourseBot360-main/).

**[Cab Booking System](https://github.com/vipul21435/CabBooking-PHP)** is fleet and booking management in PHP and MySQL. It started from a template carrying a hardcoded admin backdoor, MD5 passwords and 60 injectable queries. Fixing it meant binding every query, moving to bcrypt with an in-place migration so nobody got locked out, and CI that proves it by booting the stack and signing in.

### Stack

Python, C++, JavaScript, Java, SQL, PHP, C#, Bash. Docker, GitHub Actions, pytest, vitest, node:test. PyTorch, Hugging Face, LoRA and PEFT, RAG, embeddings and vector search. Node, React, Express, MySQL, MongoDB, Selenium.

### Other

Codeforces Specialist, 1485. World rank 979 in Round 994 out of 35,000-odd. Over 1000 DSA problems. Dean's List 2023-24.

[LinkedIn](https://www.linkedin.com/in/vipul-raj-jha-491b2023a/) | [vipul21435@iiitd.ac.in](mailto:vipul21435@iiitd.ac.in) | [Codeforces](https://codeforces.com/profile/Vipul21435)
