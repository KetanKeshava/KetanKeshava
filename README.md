<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Ketan Keshava, machine learning and software engineer" src="./assets/header-light.svg" width="100%">
</picture>

<p>
  <a href="https://ketankeshav.in">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ketan-keshav/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://medium.com/@ketan.keshav7">Medium</a> &nbsp;·&nbsp;
  <a href="https://ketanbuilds.substack.com">Substack</a> &nbsp;·&nbsp;
  <a href="https://www.credential.net/profile/ketank598082/wallet">Certifications</a> &nbsp;·&nbsp;
  <a href="mailto:keshava.ke@northeastern.edu">Email</a>
</p>

I build machine learning systems that have to keep working after the demo.

I'm a Senior ML Engineer at **EY** in Dallas, where I work on the platform our teams use to fine-tune and align small language models. Before that I spent a year and a half at **Apnimed**, turning raw overnight sensor data into sleep stages for a clinical product. The chart above is a hypnogram. My models there produced about 34,000 of them.

Before ML took over, I spent four years shipping product: conversational AI at Gupshup, lending tools at KreditBee, and a lot of React along the way. I have an M.S. in Software Engineering from Northeastern.

Outside work, I send fixes to open source projects like Uber's NilAway, curl, Istio and Quarkus, and I write a short post every day about what I'm testing with LLMs.

<br>

## Numbers I'm proud of

<table>
  <tr>
    <td align="center" width="25%"><font size="6"><b>8</b></font><br><sub>models behind one stable API</sub></td>
    <td align="center" width="25%"><font size="6"><b>&lt;2s</b></font><br><sub>to score an 8-hour night on CPU</sub></td>
    <td align="center" width="25%"><font size="6"><b>34,335</b></font><br><sub>recordings batch-scored</sub></td>
    <td align="center" width="25%"><font size="6"><b>10M+</b></font><br><sub>daily users at Gupshup</sub></td>
  </tr>
</table>

- **Sleep-staging inference service.** Built and owned it end to end at Apnimed: FastAPI + PyTorch, CNN-BiLSTM models, and the evaluation harness (Cohen's kappa, ROC-AUC, Bland–Altman) that every release had to pass.
- **Noisy data, handled per epoch.** Rewrote preprocessing so one sensor dropout no longer threw away a whole night. Bad epochs get masked and the rest of the recording survives.
- **SLM training platform at EY.** Config-driven SFT and PEFT (LoRA/QLoRA) pipelines, versioned training recipes, and DPO post-training alignment.
- **An agent with a human in the loop.** Reads Teams meeting recaps and proposes RAID log entries. A person approves each one before anything is written.
- **Advising bot at Northeastern.** Designed it in-house after vendor pilots fell short. It now answers questions for 10K+ graduate students.

<br>

## Open source

Outside my day job, I fix bugs in tools other engineers depend on. So far that's **34 pull requests across 23 projects, 11 of them merged**, from Uber and Google to curl, Istio and Quarkus. I like the small, sharp ones: reproduce the bug, write the failing test, fix it, and explain it well enough that a maintainer can merge it in five minutes.

<table>
  <tr><th align="left">Project</th><th align="left">What I fixed</th><th align="left">Status</th></tr>
  <tr><td><a href="https://github.com/uber-go/nilaway"><b>uber-go/nilaway</b></a><br><sub>Uber's nil-panic checker for Go</sub></td><td>Taught the analyzer that slicing guarded by a <code>len</code>/<code>cap</code> check can't panic. Net 86 fewer reports on the Go standard library.</td><td><a href="https://github.com/uber-go/nilaway/pull/610"><img src="https://img.shields.io/github/pulls/detail/state/uber-go/nilaway/610?label=%23610&style=flat-square" alt="uber-go/nilaway #610 status"></a></td></tr>
  <tr><td><a href="https://github.com/curl/curl"><b>curl/curl</b></a><br><sub>curl</sub></td><td>After a failed <code>--etag-save</code>, the next <code>--next</code> request went to the previous URL with its credentials. Fixed the state reset and added two tests. Also fixed <code>Curl_bufq_reset()</code> so it releases buffer chunks the same way a read does.</td><td><a href="https://github.com/curl/curl/commit/8c2ce186a6430b83c8cc8e62a85a97204418c7d4"><img src="https://img.shields.io/badge/%2324697-merged-blueviolet?style=flat-square" alt="curl/curl #24697 merged"></a><br><a href="https://github.com/curl/curl/pull/24716"><img src="https://img.shields.io/badge/curl%20%2324716-merged-8957e5?logo=curl&logoColor=white" alt="curl #24716"></a></td></tr>
  <tr><td><a href="https://github.com/istio/istio"><b>istio/istio</b></a><br><sub>Service mesh</sub></td><td>Stopped istio-cni from logging an expected pod-deletion race as a warning.</td><td><a href="https://github.com/istio/istio/pull/63613"><img src="https://img.shields.io/github/pulls/detail/state/istio/istio/63613?label=%2363613&style=flat-square" alt="istio/istio #63613 status"></a></td></tr>
  <tr><td><a href="https://github.com/quarkusio/quarkus"><b>quarkusio/quarkus</b></a><br><sub>Java framework</sub></td><td>An exception with no message caused an NPE, so clients got a 500 even with a custom exception mapper.</td><td><a href="https://github.com/quarkusio/quarkus/pull/59632"><img src="https://img.shields.io/github/pulls/detail/state/quarkusio/quarkus/59632?label=%2359632&style=flat-square" alt="quarkusio/quarkus #59632 status"></a></td></tr>
  <tr><td><a href="https://github.com/googleapis/release-please"><b>googleapis/release-please</b></a><br><sub>Google's release automation</sub></td><td>Unescaped HTML in a breaking-change note broke the release PR, so some packages never shipped.</td><td><a href="https://github.com/googleapis/release-please/pull/3017"><img src="https://img.shields.io/github/pulls/detail/state/googleapis/release-please/3017?label=%233017&style=flat-square" alt="googleapis/release-please #3017 status"></a></td></tr>
  <tr><td><a href="https://github.com/OWASP/DockSec"><b>OWASP/DockSec</b></a><br><sub>OWASP Docker security scanner</sub></td><td>Versioned JSON Schema for the scanner's output, so CI pipelines can tell when the format changes. 619 tests pass.</td><td><a href="https://github.com/OWASP/DockSec/pull/305"><img src="https://img.shields.io/github/pulls/detail/state/OWASP/DockSec/305?label=%23305&style=flat-square" alt="OWASP/DockSec #305 status"></a></td></tr>
  <tr><td><a href="https://github.com/neomjs/neo"><b>neomjs/neo</b></a><br><sub>JavaScript UI framework</sub></td><td><code>setValues()</code> left unlisted checkboxes checked, and they were sent on the next submit.</td><td><a href="https://github.com/neomjs/neo/pull/24853"><img src="https://img.shields.io/github/pulls/detail/state/neomjs/neo/24853?label=%2324853&style=flat-square" alt="neomjs/neo #24853 status"></a></td></tr>
  <tr><td><a href="https://github.com/LearningCircuit/local-deep-research"><b>LearningCircuit/local-deep-research</b></a><br><sub>Local AI research assistant</sub></td><td>Rewrote a broken 320px mobile Playwright test so it actually checks the PDF storage dialog.</td><td><a href="https://github.com/LearningCircuit/local-deep-research/pull/11686"><img src="https://img.shields.io/github/pulls/detail/state/LearningCircuit/local-deep-research/11686?label=%2311686&style=flat-square" alt="LearningCircuit/local-deep-research #11686 status"></a></td></tr>
  <tr><td><a href="https://github.com/Django-CRM/Django-CRM"><b>Django-CRM/Django-CRM</b></a><br><sub>Open-source CRM</sub></td><td>Unit tests for three untested frontend helpers. Full suite: 2,527 tests passing.</td><td><a href="https://github.com/Django-CRM/Django-CRM/pull/1096"><img src="https://img.shields.io/github/pulls/detail/state/Django-CRM/Django-CRM/1096?label=%231096&style=flat-square" alt="Django-CRM/Django-CRM #1096 status"></a></td></tr>
  <tr><td><a href="https://github.com/graphistry/pygraphistry"><b>graphistry/pygraphistry</b></a><br><sub>GPU graph analytics</sub></td><td>Native regex matching in the Polars engine, which used to refuse it. 16 ms on 200k nodes.</td><td><a href="https://github.com/graphistry/pygraphistry/pull/2992"><img src="https://img.shields.io/github/pulls/detail/state/graphistry/pygraphistry/2992?label=%232992&style=flat-square" alt="graphistry/pygraphistry #2992 status"></a></td></tr>
  <tr><td><a href="https://github.com/zellij-org/zellij"><b>zellij-org/zellij</b></a><br><sub>Rust terminal workspace</sub></td><td>Kitty-protocol images from <code>chafa</code> failed with "invalid base64 payload". Now they render.</td><td><a href="https://github.com/zellij-org/zellij/pull/6220"><img src="https://img.shields.io/github/pulls/detail/state/zellij-org/zellij/6220?label=%236220&style=flat-square" alt="zellij-org/zellij #6220 status"></a></td></tr>
  <tr><td><a href="https://github.com/RustPython/RustPython"><b>RustPython/RustPython</b></a><br><sub>Python interpreter written in Rust</sub></td><td>Made the <code>re</code> module raise the same errors as CPython when it gets a subject of the wrong type.</td><td><a href="https://github.com/RustPython/RustPython/pull/10586"><img src="https://img.shields.io/github/pulls/detail/state/RustPython/RustPython/10586?label=%2310586&style=flat-square" alt="RustPython/RustPython #10586 status"></a></td></tr>
  <tr><td><a href="https://github.com/mxsm/rocketmq-rust"><b>mxsm/rocketmq-rust</b></a><br><sub>Rust port of Apache RocketMQ</sub></td><td>Corrected the docs on when the schedule service records offsets.</td><td><a href="https://github.com/mxsm/rocketmq-rust/pull/15939"><img src="https://img.shields.io/github/pulls/detail/state/mxsm/rocketmq-rust/15939?label=%2315939&style=flat-square" alt="mxsm/rocketmq-rust #15939 status"></a></td></tr>
</table>

<sub>Most status badges update live. Also in review: three more PRs to <a href="https://github.com/uutils/coreutils/pulls?q=is%3Apr+author%3AKetanKeshava">uutils/coreutils</a> (GNU coreutils in Rust), where one is already merged, and three to <a href="https://github.com/maziyarpanahi/openmed/pulls?q=is%3Apr+author%3AKetanKeshava">openmed</a>, plus fixes to <a href="https://github.com/openssl/openssl/pull/34782">OpenSSL</a>, <a href="https://github.com/erlang/otp/pulls?q=is%3Apr+author%3AKetanKeshava">Erlang/OTP</a>, <a href="https://github.com/TryGhost/Ghost/pull/34416">Ghost</a>, <a href="https://github.com/matomo-org/matomo/pull/26120">Matomo</a> and <a href="https://github.com/crystal-lang/crystal/pull/18239">Crystal</a>. <a href="https://github.com/search?q=author%3AKetanKeshava+is%3Apr+-user%3AKetanKeshava&type=pullrequests">See every PR →</a></sub>

<br>

## Where I've been

| | Role | When |
|:--|:--|:--|
| **EY** | Senior Machine Learning Engineer | 2026 – now |
| **Apnimed** | Full-Stack Software & ML Engineer | 2025 – 2026 |
| **Northeastern University** | M.S. Computer Software Engineering | Dec 2025 |
| **Gupshup** | Software Engineer | 2022 – 2023 |
| **KreditBee** | Software Engineer | 2020 – 2022 |

<br>

## Certifications

Five Databricks certifications in under two months, covering the full path from data to deployed models, plus Microsoft's Azure AI Fundamentals.

| Certification | Issued | |
|:--|:--|:--|
| **Databricks Certified Machine Learning Professional** | Nov 2026 | [Verify](https://credentials.databricks.com/201965608) |
| **Databricks Certified Generative AI Engineer Associate** | Nov 2026 | [Verify](https://credentials.databricks.com/201238266) |
| **Databricks Certified Machine Learning Engineer Associate** | Oct 2026 | [Verify](https://credentials.databricks.com/198149820) |
| **Databricks Certified Data Engineer Associate** | Dec 2026 | [Verify](https://credentials.databricks.com/203741312) |
| **Databricks Certified Data Analyst Associate** | Dec 2026 | [Verify](https://credentials.databricks.com/202113133) |
| **Microsoft Certified: Azure AI Fundamentals** | Dec 2026 | [Verify](https://learn.microsoft.com/en-us/users/ketankeshava-3340/credentials/8f3ead39fe6dd2cb) |

<br>

## Some things I've built

| Project | What it is | Built with |
|:--|:--|:--|
| **[AnimaGo](https://github.com/Tetraslam/AnimaGo)**<br><sub>[Devpost](https://devpost.com/software/animago) · [BU Spark recap](https://www.bu.edu/spark/2025/03/05/civichacks-2025-recap-a-weekend-of-innovation-collaboration-and-impact/)</sub> | AR wildlife game where you spot and catalog animals with your phone camera. Won the Civic Tech Hackathon 2025. | PyTorch · YOLOv8 · SAM · FastAPI |
| **[Ticketdude](https://www.ticketdude.app)**<br><sub>[ticketdude.app](https://www.ticketdude.app)</sub> | Event management platform with a LLaMA-based assistant. Live on Google Play. | Flutter · Django · Redis |
| **[COE Advising Bot](https://coehusky.vercel.app/)**<br><sub>[Live demo](https://coehusky.vercel.app/)</sub> | The Northeastern advising assistant mentioned above. | React · Flask · OpenAI |
| **[Cloud infra on GCP](https://github.com/Ketan-Keshava-CSYE6225/tf-gcp-infra)**<br><sub>[webapp](https://github.com/Ketan-Keshava-CSYE6225/webapp) · [tf-gcp-infra](https://github.com/Ketan-Keshava-CSYE6225/tf-gcp-infra) · [serverless](https://github.com/Ketan-Keshava-CSYE6225/serverless)</sub> | Terraform-built VPCs, load balancers, Cloud SQL and KMS, with Packer images and event-driven Cloud Functions. | Terraform · Packer · GitHub Actions |
| **Travel chatbot**<br><sub>Internal, not public</sub> | Plans an itinerary from your budget and interests. Top 3 of 20+ teams at a company-wide AI hackathon. | Hugging Face · Node · React |

<br>

## Ketan Builds, my daily notebook

I publish a short post every day on <a href="https://ketanbuilds.substack.com"><b>Ketan Builds</b></a>. Each one is a small experiment on how language models actually behave, run on my own laptop, with real numbers and the parts that didn't work. Usually it's ChatGPT against a small local model. On Saturdays I ship something.

**Good places to start**

- [I Built a 22-Line Search Engine for My Notes. It Beat Keyword Search 6 to 1.](https://ketanbuilds.substack.com/p/i-built-a-22-line-search-engine-for)
- ["Think Step by Step" Took a Small AI From 1 Right Answer to 14. ChatGPT Didn't Need It at All.](https://ketanbuilds.substack.com/p/think-step-by-step-took-a-small-ai)
- [I Asked an AI for Clean Data 20 Times. It Was Perfect Every Time, and Wrong 19 Times.](https://ketanbuilds.substack.com/p/i-asked-an-ai-for-clean-data-20-times)
- [I Asked an Untrained AI the Capital of France. It Said Indianapolis.](https://ketanbuilds.substack.com/p/i-asked-an-untrained-ai-the-capital)

**Latest**

<!-- SUBSTACK-POST-LIST:START -->
- [I Gave a Small AI a Calculator. It Used It to Write a Haiku.](https://ketanbuilds.substack.com/p/i-gave-a-small-ai-a-calculator-it)
- [I Made My First Real API Call to an AI. The Answer Was the Least Interesting Part.](https://ketanbuilds.substack.com/p/i-made-my-first-real-api-call-to)
- [I Told My AI &quot;Say I Don&#39;t Know If It&#39;s Not in the Notes.&quot; It Said &quot;I Don&#39;t Know&quot; to Everything.](https://ketanbuilds.substack.com/p/i-told-my-ai-say-i-dont-know-if-its)
<!-- SUBSTACK-POST-LIST:END -->

<sub><a href="https://ketanbuilds.substack.com/subscribe">Subscribe</a> · <a href="https://ketanbuilds.substack.com/archive">All posts</a></sub>

<br>

## What I work with

<p>
  <img src="https://skillicons.dev/icons?i=python,go,ts,java,pytorch,sklearn,opencv,fastapi,django,flask&perline=10" alt="Python, Go, TypeScript, Java, PyTorch, scikit-learn, OpenCV, FastAPI, Django, Flask" />
  <br>
  <img src="https://skillicons.dev/icons?i=react,nextjs,flutter,swift,postgres,mongodb,redis,docker,kubernetes,kafka&perline=10" alt="React, Next.js, Flutter, Swift, PostgreSQL, MongoDB, Redis, Docker, Kubernetes, Kafka" />
  <br>
  <img src="https://skillicons.dev/icons?i=aws,gcp,terraform,githubactions&perline=10" alt="AWS, GCP, Terraform, GitHub Actions" />
</p>

On the ML side: Hugging Face Transformers, PEFT (LoRA, QLoRA), SFT and DPO, NVIDIA NeMo, LLaMA, and RAG.

<br>

## Older essays

Before the daily notebook, I wrote longer pieces on Medium about why big software projects fail. Two favorites: [How Organizational Failure Sank Healthcare.gov](https://medium.com/@ketan.keshav7/the-630-million-lesson-how-organizational-failure-sank-healthcare-gov-b73c2ce0ce06) and [How the World's Biggest IT Project Imploded](https://medium.com/@ketan.keshav7/the-10-billion-question-how-the-worlds-biggest-it-project-imploded-0bb0235cd122).

<br>

## Off the clock

I wrote my first app at 14 and have won 25+ hackathons since. I also spent years volunteering with **IEEE Bangalore**, building sites and tools for its conferences. A lot of the older repos here come from that work.

<br>

**Let's talk.** If you're hiring for ML infrastructure, applied AI, or anything that sits between models and real users, I'd like to hear about it. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/ketan-keshav/) or [email](mailto:keshava.ke@northeastern.edu).
