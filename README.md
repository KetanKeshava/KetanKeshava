<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Ketan Keshava, machine learning and software engineer" src="./assets/header-light.svg" width="100%">
</picture>

<p>
  <a href="https://ketankeshav.in">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ketan-keshav/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://medium.com/@ketan.keshav7">Medium</a> &nbsp;·&nbsp;
  <a href="https://substack.com/@ketankeshava">Substack</a> &nbsp;·&nbsp;
  <a href="mailto:keshava.ke@northeastern.edu">Email</a>
</p>

I build machine learning systems that have to keep working after the demo.

I'm a Senior ML Engineer at **EY** in Dallas, where I work on the platform our teams use to fine-tune and align small language models. Before that I spent a year and a half at **Apnimed**, turning raw overnight sensor data into sleep stages for a clinical product. The chart above is a hypnogram. My models there produced about 34,000 of them.

Before ML took over, I spent four years shipping product: conversational AI at Gupshup, lending tools at KreditBee, and a lot of React along the way. I have an M.S. in Software Engineering from Northeastern.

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

## Where I've been

| | Role | When |
|:--|:--|:--|
| **EY** | Senior Machine Learning Engineer | 2026 – now |
| **Apnimed** | Full-Stack Software & ML Engineer | 2025 – 2026 |
| **Northeastern University** | M.S. Computer Software Engineering | Dec 2025 |
| **Gupshup** | Software Engineer | 2022 – 2023 |
| **KreditBee** | Software Engineer | 2020 – 2022 |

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

## Writing

I write about engineering, and about why big software projects fail.

- [The $630 Million Lesson: How Organizational Failure Sank Healthcare.gov](https://medium.com/@ketan.keshav7/the-630-million-lesson-how-organizational-failure-sank-healthcare-gov-b73c2ce0ce06)
- [The £10 Billion Question: How the World's Biggest IT Project Imploded](https://medium.com/@ketan.keshav7/the-10-billion-question-how-the-worlds-biggest-it-project-imploded-0bb0235cd122)
- [The Enterprise UI Playbook: Building an In-House Component System](https://medium.com/@ketan.keshav7/the-enterprise-ui-playbook-building-an-in-house-component-system-for-accelerated-client-delivery-850460596c66)

<br>

## Off the clock

I wrote my first app at 14 and have won 25+ hackathons since. I also spent years volunteering with **IEEE Bangalore**, building sites and tools for its conferences. A lot of the older repos here come from that work.

<br>

<sub>If you're working on ML infrastructure, applied AI in healthcare, or anything that sits between models and real users, I'd like to hear about it.</sub>
