# ResumeTailor

**Compare a job posting with your résumé and review suggested edits one bullet at a time.**

I built a Next.js and TypeScript app for job seekers who want to know which parts of their experience matter for a particular role. It separates what the employer explicitly asks for from what the model infers, then shows each suggested rewrite alongside the original.

[Try ResumeTailor](https://resumetailor.teamvince.com/) · [Read the case study](https://teamvince.com/resumetailor) · [Inspect the API tests](src/app/api/optimize/__tests__/route.test.ts)

## What a candidate sees

Enter a current role, a target role, a job description and résumé text. Use fictional or redacted material for a demo.

1. **Understand the job.** Review stated requirements, inferred expectations and the problems the employer wants someone to solve.
2. **Compare edits.** Each bullet gets a relevance score from 1 to 5, a suggested rewrite and the original wording. Check the facts before using a suggestion.
3. **Choose what to keep.** Compare three LinkedIn headlines and an About draft. Copy individual suggestions or download the results as text.

The scores are model estimates. They do not predict how an employer’s screening system will rank an application.

## How I built it

The main design choice was to give each part of the answer a defined shape. That lets the interface render useful sections as they arrive and keep each rewrite connected to its source.

| Engineering decision | Implementation |
| --- | --- |
| Stream partial results | The [Next.js page](src/app/page.tsx) passes incremental updates to the [React dashboard](src/components/ResultsDashboard.tsx). |
| Keep the response predictable | [Zod schemas](src/lib/schemas.ts) define the inputs, three headline variants, original bullets, suggested edits and score range. |
| Limit expensive requests | The [API route](src/app/api/optimize/route.ts) checks a signed session, applies [rate limits](src/lib/rate-limit.ts) and validates the submission before calling the model. |
| Separate instructions from pasted text | A [prompt utility](src/lib/prompt-utils.ts) escapes the text before the route places it inside labeled sections. |

## Architecture

```mermaid
flowchart TD
    A["Job posting and résumé"] --> B["Next.js page and signed session"]
    B --> C["POST /api/optimize"]
    C --> D{"Rate limit, session and input checks"}
    D -->|Reject| E["Structured API error"]
    D -->|Accept| F["OpenAI via the AI SDK"]
    F --> G["Stream structured output"]
    G --> H["Job analysis, LinkedIn drafts and résumé edits"]
    H --> I["Review, copy or download"]
```

The [proxy](src/proxy.ts) sets a signed, HTTP-only session cookie. The route applies a limit of four requests per minute per [rate-limit key](src/lib/rate-limit.ts). API clients can also use [GET /api/session](src/app/api/session/route.ts). The client records product events with PostHog. See the [privacy notice](https://resumetailor.teamvince.com/privacy) and [terms](https://resumetailor.teamvince.com/terms) before submitting personal information.

## Getting started

From the repository root, install dependencies and copy the [environment template](.env.example).

```bash
npm ci
cp .env.example .env.local
```

Set `OPENAI_API_KEY` in `.env.local` to generate suggestions. Model requests can incur charges. Start the development server with `npm run dev` and open [localhost:3000](http://localhost:3000).

## Tests

```bash
npm test
npm run lint
```

For local tests, leave both Upstash variables unset so the rate-limit tests use the in-memory store. The [route tests](src/app/api/optimize/__tests__/route.test.ts) use mocked dependencies to exercise the successful stream, malformed input, missing or invalid sessions, suspicious submissions and rate limiting. [Library tests](src/lib/__tests__) cover the session, prompt, schema and rate-limit helpers.

## Required environment variables

| Variable | When needed | Purpose |
| --- | --- | --- |
| `OPENAI_API_KEY` | Generating suggestions | Server-side model access |
| `UPSTASH_REDIS_REST_URL` | Production | Shared rate-limit store |
| `UPSTASH_REDIS_REST_TOKEN` | Production | Authorizes requests to that store |
| `SESSION_SECRET` | Production | Signs session cookies, minimum 16 characters |

Local development uses an in-memory rate limiter and a development signing secret when the corresponding settings are absent. If the first visit returns a session error, check the signing secret in the deployment environment.

## Deployment

Set the production variables in the host environment before building. To serve a production build locally, run the following commands.

```bash
npm run build
npm start
```

See the [Next.js deployment guide](https://nextjs.org/docs/app/getting-started/deploying).
