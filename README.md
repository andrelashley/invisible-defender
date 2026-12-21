# Invisible Defender

**Explainable football intelligence for the defensive actions that conventional event statistics overlook.**

Built for the Microsoft Inside the Game Hackathon. Invisible Defender turns synthetic football events and player positions into an interactive, evidence-backed defensive analysis. Instead of asking a language model to calculate football statistics, the application computes spatial measurements in C# and uses AI only to explain the resulting evidence.

![Live match intelligence with defensive positioning and ranked moments](docs/screenshots/live-match.png)

## The problem

A defender can deny a forward passing option without touching the ball. Tackle and interception counts alone do not capture that contribution. Invisible Defender makes this positioning visible: inspect a defensive moment, see the underlying geometry, and move a defender to explore how available passing lanes would change.

The project is a portfolio and hackathon prototype using entirely synthetic data, not a production scouting system or a calibrated player-rating model.

## What it does

- **Live playback and replay:** SignalR delivers synthetic match updates; start, pause, resume or replay, or browse the complete recorded synthetic timeline.
- **Defensive insight detection:** identifies passing-lane denial, attacking redirection and defensive recovery, with evidence references and explainable heuristic ranking. Lane reopening is shown as context, not defensive success.
- **Evidence inspection:** select a ranked moment to freeze its positional evidence and review the relevant events and measurements.
- **Interactive counterfactuals:** drag a defending player on the SVG pitch to compare before/after coverage without altering the source observation or live match.
- **Grounded explanations:** request Casual Fan or Analyst commentary explicitly. Analyst mode separates model-written commentary from server-owned facts and measurements. Generated, cached, mock and deterministic fallback outputs are labeled.

![Dragging a defender to compare actual and hypothetical passing-lane coverage](docs/screenshots/counterfactual.png)

![Evidence-grounded explanation and analyst information](docs/screenshots/ai-explanation.png)

## Architecture

```mermaid
flowchart LR
    Data["SyntheticMatchGenerator"] --> Domain["C# domain analysis"]
    Domain --> API["ASP.NET Core API"]
    API --> Hub["SignalR playback groups"]
    Hub --> UI["React / SVG pitch"]
    UI -->|"Replay / counterfactual / explanation requests"| API
    API --> Evidence["Server-owned evidence"]
    Evidence --> Narration["ExplanationService"]
    Narration --> Foundry["Optional Microsoft Foundry"]
    Foundry --> Validator["Narrative / claim validation"]
    Validator --> Narration
    Narration -->|"Validated explanation or fallback"| API
```

The same application serves HTTP APIs, SignalR and the production frontend from one origin. The container build compiles the web assets and publishes them into the ASP.NET application. There is no database or separate inference microservice.

| Layer | Technology |
| --- | --- |
| Domain & API | C#, .NET 10, ASP.NET Core minimal APIs |
| Real-time transport | SignalR |
| Frontend | React 19, TypeScript 5.9, Vite 7, SVG |
| Optional AI | Microsoft Foundry / Azure OpenAI GPT-4.1 mini; structured HTTP responses and Azure.Identity |
| Packaging & deployment | Multi-stage Docker build; Azure Container Apps deployment script |
| Testing | Executable C# assertion harness, Node test runner, HTTP and SignalR integration scripts |

### Engineering decisions

**Deterministic analytics first.** The synthetic generator supplies five scripted situations, 120 frames at half-second intervals and six players per team. The passing-lane analyzer considers receiver segments from 5 to 40 metres and detects defenders within a two-metre corridor between the ball and receiver. The insight engine groups temporal observations, associates them with recorded events and ranks moments using explicit heuristic factors. It does not infer future events during live playback.

**Separate observed and hypothetical state.** Counterfactual analysis copies the selected frame, replaces one defender's position, and reruns the same lane analyzer. The frontend reducer preserves a frozen observation while live revisions continue arriving; returning to live discards the override. Before/after coverage describes geometry, not pass completion probability or goals prevented.

**Treat AI as narration, not a source of truth.** The server builds evidence from the selected insight, requests structured model output, and applies narrative and claim validation. Analyst commentary cites semantic facts; exact measurements remain separate and server-owned. The service coalesces concurrent identical requests, caches accepted generated responses using evidence and configuration fingerprints, bounds inference time, and falls back to deterministic text when generation fails or is rejected. Playback does not trigger inference.

**Keep the prototype operationally small.** Cookie-scoped, bounded in-memory sessions isolate visitors; same-session tabs share controls. The application uses same-origin checks, server-side inference rate limits and bounded cache storage. Foundry credentials stay on the backend through Azure Identity. No authentication is provided by this MVP.

## Run locally

Requirements: .NET 10 SDK, Node.js 22.12+ or 24, and npm. No Azure account, model deployment or API key is required for the default local experience.

Clone the repository:

```bash
git clone https://github.com/andrelashley/invisible-defender.git
cd invisible-defender
```

Start the API in one terminal. Vite is configured to proxy to **127.0.0.1:5057**. Use Development mode for local HTTP cookies and the Vite origin.

**Windows (PowerShell)**

```powershell
$env:ASPNETCORE_ENVIRONMENT = 'Development'
$env:Narration__Provider = 'Disabled'
dotnet run --project src/api/InvisibleDefender.Api.csproj --no-launch-profile --urls http://127.0.0.1:5057
```

**macOS / Linux (Bash)**

```bash
ASPNETCORE_ENVIRONMENT=Development Narration__Provider=Disabled \
  dotnet run --project src/api/InvisibleDefender.Api.csproj --no-launch-profile --urls http://127.0.0.1:5057
```

In another terminal, install the locked frontend dependencies and start Vite:

```bash
npm --prefix src/web ci
npm --prefix src/web run dev
```

On Windows, use `npm.cmd` if PowerShell blocks npm's script shim.

Open [http://127.0.0.1:5173](http://127.0.0.1:5173). API health: [http://127.0.0.1:5057/api/health](http://127.0.0.1:5057/api/health).

### Try the application

1. Start a match or choose **Browse complete synthetic replay**.
2. Select a **Key Defensive Moment** and inspect its supporting observations.
3. Drag a defending player on the pitch. Compare the actual and hypothetical positions and the corresponding lane coverage.
4. Choose Casual Fan or Analyst, then click **Generate AI Explanation**. With the default Disabled provider, the explanation is explicitly labeled deterministic fallback.
5. Reset to actual positions / return to live, then resume playback.

### Optional Microsoft Foundry

The application supports three narrator providers:

| Provider | Behavior |
| --- | --- |
| `Disabled` (default) | Deterministic fallback; no cloud calls |
| `Mock` | Labeled local explanation templates; no inference tokens |
| `Foundry` | Requests structured commentary from an existing Azure OpenAI deployment |

For Foundry, configure the API with `Narration__Provider=Foundry`, `Narration__Endpoint` (HTTPS inference endpoint ending in `/openai/v1/`), and `Narration__Deployment` (the existing deployment name). Local development uses DefaultAzureCredential, for example an authorized Azure CLI session. In Azure, set `Narration__ManagedIdentity=true` and grant the app identity the required inference role. Never put credentials in frontend configuration or Git. Live inference incurs costs.

See [Foundry configuration and safeguards](docs/FOUNDRY_EXPLANATIONS.md).

## Testing

Run the backend executable assertion suite (it is **not** an xUnit/MSTest project, so use `dotnet run`, not `dotnet test`):

```bash
dotnet build src/api/InvisibleDefender.slnx
dotnet run --project tests/Analytics.Tests --no-build --no-restore
```

Build the frontend and run its automated tests:

```bash
npm --prefix src/web ci
npm --prefix src/web run build
npm --prefix src/web test
```

With the local Development API running on port 5057 and narration Disabled, run API/SignalR and fallback integration checks:

```powershell
# PowerShell
$env:API_URL = 'http://127.0.0.1:5057'
node tests/Integration/smoke.mjs
node tests/Integration/explanations.mjs
$env:PITCH_API_URL = $env:API_URL
npm --prefix src/web test
Remove-Item Env:API_URL, Env:PITCH_API_URL
```

```bash
# Bash
API_URL=http://127.0.0.1:5057 node tests/Integration/smoke.mjs
API_URL=http://127.0.0.1:5057 node tests/Integration/explanations.mjs
PITCH_API_URL=http://127.0.0.1:5057 npm --prefix src/web test
```

The suite covers geometry boundaries, deterministic playback, temporal insight grouping, counterfactual isolation, evidence validation, recorded narration regressions, caching and timeouts. Frontend lifecycle tests execute the actual JSX handlers with simulated hooks/SignalR; the optional API-backed run uses real backend responses. Separate production checks cover static assets, origin rejection and visitor isolation. Live Foundry probes are opt-in and are not required for offline tests.

### Continuous integration

[GitHub Actions CI](.github/workflows/ci.yml) runs on pull requests targeting main, pushes to main, and manual dispatch. It builds the .NET solution and frontend, runs the offline assertion and frontend suites, starts a local Disabled-provider API, and runs HTTP, SignalR, fallback and API-backed lifecycle checks. The workflow does not invoke Foundry, require Azure credentials, or deploy cloud resources.

See the [historical validation record](docs/VALIDATION.md) and [publication audit](docs/PUBLICATION_AUDIT.md). Their test results describe earlier revisions, not a continuously verified CI status.

## Container and deployment

Build the single application image and run it without cloud credentials:

```bash
docker build -t invisible-defender .
docker run --rm -p 127.0.0.1:8080:8080 -e Narration__Provider=Disabled invisible-defender
```

Open [http://localhost:8080](http://localhost:8080).

The repository includes a PowerShell Azure Container Apps deployment script and a [deployment runbook](docs/DEPLOYMENT.md), including managed identity and local verification. These describe the hackathon hosting configuration, not a guarantee that a public deployment is currently available. Provision paid resources only when you intend to use them.

## Repository guide

| Path | Purpose |
| --- | --- |
| [src/api/Domain](src/api/Domain) | Synthetic events, geometry, temporal insights and counterfactual calculations |
| [src/api/Program.cs](src/api/Program.cs) | API routes, SignalR, visitor sessions and hosting |
| [src/api/Narration.cs](src/api/Narration.cs) | Evidence, narrator providers, response validation and explanation cache |
| [src/api/AnalystClaimValidator.cs](src/api/AnalystClaimValidator.cs) | Additional analyst-claim checks |
| [src/web/src](src/web/src) | Interactive pitch, replay UI and state reducer |
| [tests/Analytics.Tests](tests/Analytics.Tests) | Backend checks, offline narration fixtures and opt-in model probes |
| [tests/Integration](tests/Integration) | Frontend lifecycle, HTTP, SignalR and production verification |
| [docs](docs) | Design decisions, validation and operational notes |

## Limitations

- Synthetic scenarios are authored demonstration inputs, not real match tracking data. The geometry uses simplified corridors and fixed attack directions; it does not model physics, offside, intent, pass probabilities or causal attribution.
- Insight rankings are explainable heuristic scores, not model confidence or player-performance ratings.
- The counterfactual is a comparison of positional geometry, not a prediction of match outcomes.
- AI validation is conservative and lexical. Accepted responses are not guaranteed to be semantically correct; rejected or unavailable responses fall back to deterministic text.
- Visitor sessions and the inference cache are process-local and disappear on restart. No authentication, database or multi-replica coordination is included.
- Native browser layout and pointer capture require separate browser QA.

## License

[MIT](LICENSE) — Copyright (c) 2026 André Lashley.
