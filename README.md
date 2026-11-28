## Vipul Raj Jha

AI Data Engineer. I build evaluation environments and tooling for coding agents: containers that build and verify reproducibly, tasks hard enough to defeat frontier models, and the pipelines that gate all of it.

CS from IIIT Delhi, 2025. Based in Delhi.

### Work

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

Tools for building and checking the data that trains and evaluates models, mostly for coding agents. The newer ones report their results on public data such as SWE-bench, MT-Bench and HumanEval, with the commands that reproduce them.

**Evaluation statistics and judges**

- [calibcheck](https://github.com/vipul21435/calibcheck): measures how well a model's stated confidence matches how often it is right, with intervals and held-out recalibration checks.
- [evalstats](https://github.com/vipul21435/evalstats): error bars, paired comparisons, pass@k and sample-size planning for per-item evaluation results.
- [evalstop](https://github.com/vipul21435/evalstop): monitors a running evaluation with intervals and tests that stay valid however often you look, so a run can stop once the answer is settled.
- [irtbench](https://github.com/vipul21435/irtbench): fits item response models to benchmark results to find which items separate models and how small a subset of items predicts the full score.
- [judgebias](https://github.com/vipul21435/judgebias): audits an LLM judge for position bias, length bias, self-preference and agreement with human labels.
- [mcqaudit](https://github.com/vipul21435/mcqaudit): measures what a multiple-choice benchmark gives away before any model reads the question.
- [metaeval](https://github.com/vipul21435/metaeval): correlates automatic metric or grader scores with human ratings, with the grouping stated and an interval on every number.
- [ppieval](https://github.com/vipul21435/ppieval): estimates a human-judged quantity from a few human labels plus an automatic judge's scores, with an interval that stays valid when the judge is biased.
- [prefpairs](https://github.com/vipul21435/prefpairs): pairwise preference data with Bradley-Terry and Elo rankings and cluster-bootstrap intervals.
- [rankstable](https://github.com/vipul21435/rankstable): aggregates model scores over several benchmarks under different rules and measures how stable the ranking is.
- [retrievalstats](https://github.com/vipul21435/retrievalstats): scores retrieval runs against relevance judgments, with paired tests and control for multiple comparisons.
- [rubricops](https://github.com/vipul21435/rubricops): versioned weighted rubrics and inter-rater agreement (Cohen, Fleiss, Krippendorff) with bootstrap intervals.

**Coding-agent evaluation**

- [agentenv](https://github.com/vipul21435/agentenv): a gym-style environment for tool-using LLM agents with seeded, verifiable tasks (fork of mini-swe-agent).
- [awesome-coding-agent-evals](https://github.com/vipul21435/awesome-coding-agent-evals): a curated list of benchmarks, harnesses, datasets and papers, each checked at its source with its year and licence.
- [callmatch](https://github.com/vipul21435/callmatch): compares the function calls a model produced with the calls that were acceptable and classifies every miss.
- [evaltable](https://github.com/vipul21435/evaltable): reads the result files of public evaluation harnesses into one per-item table and checks runs for differences that make their scores incomparable.
- [graderguard](https://github.com/vipul21435/graderguard): audits benchmark graders for reward-hacking holes, weak tests (by mutation testing) and flakiness.
- [hunkfix](https://github.com/vipul21435/hunkfix): parses a unified diff strictly, reports every way it is malformed, and repairs what can be repaired without touching the added and removed lines.
- [patchsim](https://github.com/vipul21435/patchsim): measures how far similarity to the gold patch goes as a proxy for correctness, checked against test outcomes.
- [polluterfind](https://github.com/vipul21435/polluterfind): finds a minimal set of tests whose earlier execution makes another pytest test fail, by delta debugging over the test order.
- [trajlens](https://github.com/vipul21435/trajlens): reads agent trajectories from open formats, measures behaviour and labels failures with the steps that show them.
- [trapforge](https://github.com/vipul21435/trapforge): verifiable adversarial data tasks with exact integer arithmetic and re-checkable certificates.
- [verifybench](https://github.com/vipul21435/verifybench): an evaluation harness for LLM-generated code with sandboxed pass@k scoring (fork of openai/human-eval).

**Benchmark tasks from real repositories**

- [cargorewind](https://github.com/vipul21435/cargorewind): rebuilds a Rust crate at a historical commit and verifies that a fix flips its tests from failing to passing.
- [commitminer](https://github.com/vipul21435/commitminer): mines and ranks candidate fail-to-pass tasks from repository history.
- [issuelint](https://github.com/vipul21435/issuelint): checks issue-to-fix tasks for solution leaks, test leaks, location hints, underspecification and scope gaps.
- [patchmin](https://github.com/vipul21435/patchmin): delta debugging over the hunks and lines of a fix, down to the minimal subset that still turns the target tests green.
- [reporewind](https://github.com/vipul21435/reporewind): resolves Python fix commits and pull requests into exact source and test patches.
- [taskgate](https://github.com/vipul21435/taskgate): a CLI and GitHub Action that checks pull requests adding benchmark tasks.
- [taskledger](https://github.com/vipul21435/taskledger): schema validation and lint rules for benchmark task definitions.
- [testlogs](https://github.com/vipul21435/testlogs): parses pytest, unittest, jest, vitest, mocha, node:test, TAP, JUnit XML, go test and cargo test output into per-test results, and diffs two runs.

**Training data quality**

- [chatconv](https://github.com/vipul21435/chatconv): converts conversations between common chat-data formats and reports which parts the target format could not carry.
- [contamscan](https://github.com/vipul21435/contamscan): measures how much of an evaluation set appears in a training corpus with published n-gram overlap methods.
- [datadelta](https://github.com/vipul21435/datadelta): aligns the records of two versions of a dataset and reports what was added, removed and edited, field by field.
- [datasieve](https://github.com/vipul21435/datasieve): validates and deduplicates SFT and preference records (fork of text-dedup).
- [divscore](https://github.com/vipul21435/divscore): measures the diversity of a text dataset at a fixed budget of tokens or texts, so datasets of different sizes can be compared.
- [labelfuse](https://github.com/vipul21435/labelfuse): turns several annotators' labels into one label with a probability, and reports which annotators and items not to trust.
- [sftlint](https://github.com/vipul21435/sftlint): lints chat, SFT and tool-calling datasets: turn structure, tool calls against their schemas, PII and secrets, lengths and duplicates.
- [snippetcheck](https://github.com/vipul21435/snippetcheck): checks the code inside instruction and chat datasets statically (syntax, undefined names, truncation) without running it.
- [trajdistill](https://github.com/vipul21435/trajdistill): selects, cleans and converts coding-agent trajectories into chat-format training samples and reports what each filter removed.

**Other**

- [recallmcp](https://github.com/vipul21435/recallmcp): a local-first RAG service with hybrid FAISS and BM25 retrieval.
- [shotproof](https://github.com/vipul21435/shotproof): records a screen interaction as a GIF and checks it against explicit limits.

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
