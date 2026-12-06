<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1000&color=6DB33F&center=true&vCenter=true&width=620&lines=Hi%2C+I'm+Taieb+%F0%9F%91%8B;Backend+%C2%B7+DevOps+%C2%B7+AI;Spring+Boot+at+CGI%2C+side+projects+at+night;Building+things+that+boot+on+the+first+try+(mostly)" alt="Typing intro" />

<a href="https://portfolio-site.taieb-bourbia.workers.dev"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=cloudflare&logoColor=F38020" /></a>
<a href="mailto:taieb.bourbia@gmail.com"><img src="https://img.shields.io/badge/Email-6DB33F?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/taiebbourbia/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<img src="https://komarev.com/ghpvc/?username=taiebexe&style=for-the-badge&color=6DB33F&label=PROFILE+HITS" />

</div>

```text
 ████████╗ █████╗ ██╗███████╗██████╗
 ╚══██╔══╝██╔══██╗██║██╔════╝██╔══██╗
    ██║   ███████║██║█████╗  ██████╔╝
    ██║   ██╔══██║██║██╔══╝  ██╔══██╗
    ██║   ██║  ██║██║███████╗██████╔╝
    ╚═╝   ╚═╝  ╚═╝╚═╝╚══════╝╚═════╝
 :: taieb.dev ::                        (v2026.12 · Köln, DE)

 INFO  [main] TaiebApplication  : Starting TaiebApplication using Java 25
 INFO  [main] ModuleLoader      : Loaded [technische-informatik@th-koeln, werkstudent@cgi, tutor@th-koeln]
 INFO  [main] DataSource        : PostgreSQL connection established ✓
 INFO  [main] SecurityConfig    : Keycloak realm loaded ✓
 INFO  [main] DockerRuntime     : All containers healthy ✓
 WARN  [main] SemesterService   : 5th semester, 9 modules in parallel — sleep pool exhausted
 WARN  [main] CoffeeService     : Caffeine level low — fetching refill ☕
 INFO  [main] TaiebApplication  : Started in 0.42s (curious=true, learning=always)
```

---

## 🍃 `GET /whoami`

```yaml
taieb:
  location: Köln, Germany
  studies:
    degree: B.Sc. Technische Informatik
    university: TH Köln
    semester: 5
  work:
    current:
      - Werkstudent, Software Development @ CGI   # Jun 2026 – now (incl. Praxisphase)
      - Student tutor, GUI programming @ TH Köln
    previously:
      - Research assistant (HiWi), MLOps @ TH Köln
      - Werkstudent, IT support & infrastructure @ talentsconnect
  focus: [backend-engineering, devops, cloud, software-architecture, security, applied-ai]
  philosophy: "make it work → make it right → make it fast"
```

## 📡 `GET /now`

```bash
$ curl -s localhost:8080/api/v1/taieb/now | jq
```

```json
{
  "at_work":     "Spring Boot (Java 25) on a large enterprise app — PostgreSQL, Keycloak, Docker, AWS",
  "at_uni":      ["P2P LAN chat in C++/Qt", "SmartData: Excel analysis web app (FastAPI + React)"],
  "side_quest":  "RepIQ — AI workout analytics for Hevy",
  "practicing":  "DSA on NeetCode (synced to GitHub)",
  "open_to":     ["internships", "student projects", "backend & DevOps talks", "good coffee in Köln"]
}
```

---

## 🚀 `GET /projects`

| Project | What it does | Stack |
|:--|:--|:--|
| **[RepIQ](https://github.com/taiebexe/RepIQ)** · [live](https://rep-iq-ecru.vercel.app) | Sign in with Hevy, get your full training history as charts (volume, 1RM trends, stalled lifts) plus AI coaching notes. Stateless, no database. | Next.js · TypeScript · Tailwind · Gemini |
| **[WohnSwipe](https://github.com/taiebexe/WohnSwipe)** | Swipe through apartments, build a shortlist, get a German inquiry draft from your renter profile. | React · Spring Boot · PostgreSQL · Flyway · Docker |
| **[Plant Inspector AI](https://github.com/taiebexe/picture_classification-and-filtering-)** | Sorts plant photos into usable vs. empty/debris with a LLaVA vision model, explains each call, outputs a PDF report and a confusion matrix. | Python · LLaVA · scikit-learn |
| **[EDA P2P](https://github.com/taiebexe/eda-p2p)** | Serverless LAN chat: UDP peer discovery, broadcast messages, TCP direct messages with acks. Team project at TH Köln. | C++17 · Qt 6 · QML · Qt Test |
| **[Wallet Tracker](https://github.com/taiebexe/Wallet-Tracker)** | Expense tracker with categories and a small ML service that forecasts spending. | Spring Boot · PostgreSQL · Flask |
| **[Portfolio](https://github.com/taiebexe/Portfolio)** | My personal site, one page, runs as a Cloudflare Worker. | Next.js · TypeScript · Cloudflare |

---

## 🧰 `GET /stack`

<div align="center">

| Layer | Tools |
|:--|:--|
| **Backend** | <img src="https://skillicons.dev/icons?i=java,spring,gradle,maven,python,fastapi,flask" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind" /> |
| **Systems** | <img src="https://skillicons.dev/icons?i=cpp,qt" /> |
| **Data & ML** | <img src="https://skillicons.dev/icons?i=postgres,sklearn" /> |
| **Ops & Cloud** | <img src="https://skillicons.dev/icons?i=docker,linux,bash,aws,gcp,cloudflare,vercel" /> |
| **Workflow** | <img src="https://skillicons.dev/icons?i=git,github,gitlab,idea,vscode" /> |

`Keycloak` · `Flyway` · `WSL` · `REST APIs` · `GitLab CI/CD` · `LLMs (Gemini, LLaVA)`

</div>

---

## 📊 `GET /metrics`

<div align="center">

<img height="120" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=taiebexe&theme=github_dark" />
<img height="120" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=taiebexe&theme=github_dark" />
<img height="120" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=taiebexe&theme=github_dark" />

<img height="200" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=taiebexe&theme=github_dark" />

</div>

---

## 🤝 `POST /connect`

```http
POST /connect HTTP/1.1
Host: github.com/taiebexe
Content-Type: application/json

{ "message": "Let's build something together." }

HTTP/1.1 201 Created
```

<div align="center">

<sub>⚙️ Graceful shutdown disabled — always building something.</sub>

</div>
