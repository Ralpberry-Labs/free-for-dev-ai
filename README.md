# Free for Dev AI: Free Tiers and Credits for AI Developers (Model APIs, GPUs, Vector Databases, Hosting, Observability)

**Free for Dev AI** is a checked list of free tiers, free credits and startup programs for people building AI applications: LLM APIs, free GPUs and notebooks, cloud credits, vector databases, app hosting, LLM observability and evaluation tools, AI gateways, auth and AI coding assistants. Each entry states the free offer as the provider describes it, the main limits, whether a card is needed, and links to the official pricing page. It is for indie hackers, students, hackathon teams and startups who want to build and ship an AI product for as close to $0 as possible.

Last reviewed: December 2026. Facts were checked on each provider's official pricing or docs page on 2026-12-01. Free tiers change often, so confirm on the linked page before you depend on one.

## Table of contents

- [How to read this list](#how-to-read-this-list)
- [The $0 AI stack](#the-0-ai-stack)
- [LLM and AI model APIs](#llm-and-ai-model-apis)
- [Free GPUs and notebooks](#free-gpus-and-notebooks)
- [Cloud free tiers and trial credits](#cloud-free-tiers-and-trial-credits)
- [Startup credit programs](#startup-credit-programs)
- [Vector databases and Postgres](#vector-databases-and-postgres)
- [Hosting and deployment](#hosting-and-deployment)
- [LLM observability, tracing and evals](#llm-observability-tracing-and-evals)
- [AI gateways](#ai-gateways)
- [Auth for AI apps](#auth-for-ai-apps)
- [AI coding assistants](#ai-coding-assistants)
- [Free forever: self-host the open source version](#free-forever-self-host-the-open-source-version)
- [Free for students](#free-for-students)
- [Free model and data hubs](#free-model-and-data-hubs)
- [Code: fall back across free LLM APIs](#code-fall-back-across-free-llm-apis)
- [Monthly free allowance calendar](#monthly-free-allowance-calendar)
- [Ended, closed or changed](#ended-closed-or-changed)
- [Comparison: free vector database tiers](#comparison-free-vector-database-tiers)
- [Comparison: free hosting for AI apps](#comparison-free-hosting-for-ai-apps)
- [How to stretch free tiers and credits](#how-to-stretch-free-tiers-and-credits)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)
- [More free resources](#more-free-resources)

## How to read this list

| Label | Meaning |
| --- | --- |
| **Free tier** | Ongoing free usage with limits |
| **Monthly credit** | A dollar or credit allowance that refreshes each month |
| **Trial** | One-time credit or time-limited trial for new accounts |
| **Program** | Credits you apply for (startups, researchers) |

"Card: no" means the official page says no payment method is needed. "Not stated" means the page does not say. Limits are copied from the provider's page; where the page gives no number, the entry says so rather than guessing.

## The $0 AI stack

A complete AI side project using only free tiers listed below:

| Layer | Free option | What you get |
| --- | --- | --- |
| LLM | Gemini API free tier or Groq free plan | Ongoing free requests with rate limits |
| Embeddings | Gemini embeddings or Cloudflare Workers AI | Free embedding calls |
| Vector store | Supabase (pgvector) or Qdrant Cloud free cluster | A small production-ready index |
| Backend | Cloudflare Workers or Vercel Hobby | Serverless functions with generous free requests |
| Demo UI | Hugging Face Spaces or Streamlit Community Cloud | Free public hosting for Gradio or Streamlit apps |
| Auth | Clerk Hobby or Supabase Auth | Tens of thousands of monthly users |
| Tracing | Langfuse Hobby | 50,000 units per month |
| Errors | Sentry Developer | 5,000 errors per month |
| Experiments | Google Colab or Kaggle notebooks | Free GPU sessions |

Watch two things: some free LLM tiers allow the provider to use your data, and free hosting tiers are often for non-commercial or hobby use only.

## LLM and AI model APIs

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Google Gemini API](https://aistudio.google.com/docs/pricing) | Free tier | Several Flash and Flash-Lite models and Gemini embeddings are free with per-model rate limits; free-tier content may be used to improve Google products | Not stated |
| [Groq](https://console.groq.com/docs/rate-limits) | Free tier | Free plan on open-weight models (about 30 RPM and 1,000 requests per day for popular models) plus Whisper transcription | No |
| [OpenRouter](https://openrouter.ai/docs/api-reference/limits) | Free models | `:free` models at 20 requests per minute and 50 per day, or 1,000 per day after buying $10 of credits | No |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) | Free tier | 10,000 Neurons per day on Free and Paid Workers plans | No |
| [Cerebras Inference](https://inference-docs.cerebras.ai/support/rate-limits) | Trial | $5 credit that expires after 30 days | Not stated |
| [SambaNova Cloud](https://docs.sambanova.ai/docs/en/models/rate-limits) | Free tier | 20 RPM and 20 requests per day per model while no payment method is linked | No |
| [Cohere](https://docs.cohere.com/docs/rate-limits) | Free tier | Trial key with 1,000 API calls per month (chat, embed, rerank) | Not stated |
| [NVIDIA API Catalog](https://docs.api.nvidia.com/nim/docs/product) | Free tier | Free hosted NIM endpoints for prototyping through the NVIDIA Developer Program; not for production | Not stated |
| [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/pricing) | Monthly credit (paid plans) | No monthly credits on free accounts; PRO includes $2 per month | n/a |

The companion Ralpberry Labs list "Public APIs for AI" covers model, speech, image, embedding and search APIs in more detail.

## Free GPUs and notebooks

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Google Colab](https://research.google.com/colaboratory/faq.html) | Free tier | Free notebooks with access to GPUs when available; limits are not published and vary over time; sessions last at most 12 hours | No |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Free tier | Free notebooks with a weekly GPU and TPU quota shown in your account settings | No |
| [Lightning AI](https://lightning.ai/pricing) | Trial + free tier | Signup credits (more if you add a card) that expire after 12 months and can run interruptible GPUs, plus one free CPU Studio and persistent storage | No (phone verification) |
| [Modal](https://modal.com/pricing) | Monthly credit | Starter plan includes $30 of compute per month for serverless GPUs and CPUs | Not stated |
| [Hugging Face Spaces](https://huggingface.co/pricing) | Free tier | Free CPU Basic hardware (2 vCPU, 16 GB RAM) for demos | No |
| [Hugging Face ZeroGPU](https://huggingface.co/docs/hub/spaces-zerogpu) | Free tier | Shared GPUs for Spaces; free accounts get a few minutes of GPU per day as users and can host a limited number of ZeroGPU Spaces | No |

## Cloud free tiers and trial credits

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Google Cloud](https://docs.cloud.google.com/free/docs/free-cloud-features) | Trial + free tier | $300 credit for 90 days; Always Free includes an e2-micro VM and Cloud Run requests; GPUs and TPUs are not free | Yes |
| [AWS Free Tier](https://aws.amazon.com/free/) | Trial | Up to $200 in credits ($100 at signup plus up to $100 for exploring services) on the Free plan for 6 months; Bedrock is available on the Free plan | Check the page |
| [Microsoft Azure](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account) | Trial + free tier | $200 credit for 30 days, 12 months of selected free services, 65+ always-free services | Yes |
| [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/) | Free tier | Always Free Ampere A1 Arm compute (currently equivalent to 2 OCPUs and 12 GB RAM in total) plus a $300 30-day trial | Usually yes |

## Startup credit programs

You apply for these; approval and amounts depend on your startup's stage and backers.

| Program | Offer as stated | Who can apply |
| --- | --- | --- |
| [Google for Startups Cloud Program](https://cloud.google.com/startup/ai) | Up to $200,000 in credits, or up to $350,000 for AI-first startups over two years | Funded startups under five years old |
| [Microsoft for Startups](https://www.microsoft.com/en-us/startups) | Azure credits starting around $5,000 after verification, rising to $150,000 | Startups building on Azure |
| [AWS Activate](https://aws.amazon.com/startups/credits) | $1,000 to $5,000 for self-funded founders; up to $200,000 through partner investors | Pre-Series B startups under 10 years old |
| [NVIDIA Inception](https://www.nvidia.com/en-us/startups/) | Free to join; partner cloud credits, training and go-to-market support (amounts not stated) | AI startups |

Anthropic's Claude for Startups program stated that its current cohort was full when this list was reviewed, and OpenAI offers startup credits mainly through partner investors.

## Vector databases and Postgres

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Pinecone](https://www.pinecone.io/pricing/) | Free tier | Starter: 2 GB storage, 1M read units and 2M write units per month, 5 indexes, one region | Not stated |
| [Qdrant Cloud](https://qdrant.tech/pricing/) | Free tier | One free cluster (0.5 vCPU, 1 GB RAM, 4 GB disk, about 1M 768-dimension vectors); suspended after a week unused | No |
| [Weaviate Cloud](https://weaviate.io/pricing) | Free tier | One free cluster with 100,000 objects | No |
| [Zilliz Cloud](https://zilliz.com/pricing) | Free tier | 5 GB storage, monthly compute units, 5 collections (managed Milvus) | Not stated |
| [Upstash Vector](https://upstash.com/pricing/vector) | Free tier | 10,000 queries or updates per day, up to 1,536 dimensions | Not stated |
| [Cloudflare Vectorize](https://developers.cloudflare.com/vectorize/platform/pricing/) | Free tier | 30M queried and 5M stored vector dimensions per month on the free plan | No |
| [Chroma Cloud](https://www.trychroma.com/pricing) | Monthly credit | $0 Starter plan with $5 in free credits | Not stated |
| [Supabase](https://supabase.com/pricing) | Free tier | 500 MB Postgres database (pgvector available as an extension), 50,000 monthly active users, 2 projects; pauses after a week of inactivity | No |
| [Neon](https://neon.com/pricing) | Free tier | Serverless Postgres: up to 100 projects, 100 compute-hours and 1 GB storage per project | No |
| [MongoDB Atlas](https://www.mongodb.com/pricing) | Free tier | Free cluster with 512 MB storage | Not stated |
| [Redis Cloud](https://redis.io/pricing/) | Free tier | One 30 MB database | Not stated |
| [Elastic Cloud](https://www.elastic.co/cloud/cloud-trial-overview) | Trial | 14-day free trial | No |

## Hosting and deployment

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Cloudflare Workers and Pages](https://developers.cloudflare.com/workers/platform/pricing/) | Free tier | 100,000 Worker requests per day; free KV, D1 and R2 allowances; unlimited static asset requests on Pages | No |
| [Vercel Hobby](https://vercel.com/docs/plans/hobby) | Free tier | Monthly allowances for data transfer, function invocations and CPU time; for personal, non-commercial projects | No |
| [Netlify](https://www.netlify.com/pricing/) | Free tier | Monthly credit allowance with a hard limit, so you are not charged | No |
| [Render](https://render.com/docs/free) | Free tier | 750 free instance hours per month; free services sleep after 15 minutes idle; free Postgres expires after 30 days | No |
| [Railway](https://railway.com/pricing) | Trial + free tier | $5 trial credit for 30 days, then a small monthly free allowance | No |
| [Fly.io](https://fly.io/docs/about/pricing/) | Trial | Small usage credit; check the page for current terms | Card unlocks more |
| [Deno Deploy](https://deno.com/deploy/pricing) | Free tier | 1M requests per month and monthly egress and CPU allowances | Not stated |
| [Hugging Face Spaces](https://huggingface.co/pricing) | Free tier | Free hosting for Gradio, Streamlit and Docker demo apps on CPU Basic | No |
| [Streamlit Community Cloud](https://streamlit.io/cloud) | Free tier | Free hosting for public Streamlit apps; apps sleep after 12 hours without traffic | No |
| [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) | Free tier | Static sites up to 1 GB with a soft 100 GB monthly bandwidth limit; not for commercial SaaS | No |

## LLM observability, tracing and evals

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Langfuse Cloud](https://langfuse.com/pricing) | Free tier | Hobby: 50,000 units per month, 30 days of data access, 2 users | No |
| [LangSmith](https://www.langchain.com/pricing) | Free tier | Developer: 5,000 base traces per month, 1 seat, 14-day retention | Not stated |
| [Helicone](https://www.helicone.ai/pricing) | Free tier | Hobby: 10,000 requests per month, 7-day retention | Not stated |
| [Arize AX](https://arize.com/pricing/) | Free tier | 25,000 spans per month, 15-day retention, unlimited users | Not stated |
| [Comet Opik](https://www.comet.com/site/pricing/) | Free tier | Free cloud plan with 25,000 spans per month and 60-day retention | Not stated |
| [Braintrust](https://www.braintrust.dev/pricing) | Free tier | Starter: 1 GB processed data and 10,000 scores per month, 14-day retention | No |
| [Laminar](https://www.laminar.sh/pricing) | Free tier | 1 GB per month, 7-day retention, 1 seat | Not stated |
| [PostHog](https://posthog.com/pricing) | Free tier | Large monthly free allowances for product analytics, session replay, feature flags and LLM analytics events | Not stated |
| [Sentry](https://sentry.io/pricing/) | Free tier | Developer: 5,000 errors per month, 1 user | Not stated |

## AI gateways

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/reference/pricing/) | Free tier | Core features (analytics, caching, rate limiting) are free on all plans | No |
| [Vercel AI Gateway](https://vercel.com/docs/ai-gateway/pricing) | Monthly credit | A monthly free credit on a subset of models; buying credits ends it. The amount is not stated on the docs page | Not stated |

## Auth for AI apps

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [Clerk](https://clerk.com/pricing) | Free tier | Hobby: 50,000 monthly retained users per app | No |
| [Supabase Auth](https://supabase.com/pricing) | Free tier | 50,000 monthly active users on the Free plan | No |

## AI coding assistants

| Service | Type | Free offer as stated | Card |
| --- | --- | --- | --- |
| [GitHub Copilot Free](https://docs.github.com/en/copilot/get-started/plans) | Free tier | 2,000 code completions per month plus a limited chat allowance | No |
| [Devin Desktop (formerly Windsurf)](https://devin.ai/pricing) | Free tier | Free plan with unlimited tab completions and a light agent quota | Not stated |
| Open source coding agents | Free software | Agents such as opencode, Cline, Continue and Aider are free and work with the free model APIs above or local models | No |

## Free forever: self-host the open source version

Several paid services above have open source editions you can run yourself at no license cost:

| Need | Open source option |
| --- | --- |
| LLM tracing | [Langfuse](https://github.com/langfuse/langfuse), [Arize Phoenix](https://github.com/Arize-ai/phoenix), [Opik](https://github.com/comet-ml/opik) |
| Vector database | [Qdrant](https://github.com/qdrant/qdrant), [Weaviate](https://github.com/weaviate/weaviate), [Milvus](https://github.com/milvus-io/milvus), [Chroma](https://github.com/chroma-core/chroma), [pgvector](https://github.com/pgvector/pgvector) |
| Backend and auth | [Supabase](https://github.com/supabase/supabase) |
| LLM gateway | [ai-panel](https://github.com/ai-dashboad/ai-panel), [LiteLLM](https://github.com/BerriAI/litellm) |
| Model serving | [Ollama](https://github.com/ollama/ollama), [vLLM](https://github.com/vllm-project/vllm), [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| Error tracking | [Sentry self-hosted](https://github.com/getsentry/self-hosted) |
| Product analytics | [PostHog](https://github.com/PostHog/posthog) |

Combine these with an always-free VM (for example Oracle Cloud's Arm instances) for a small but real AI backend.

## Free for students

| Offer | What students get (as stated) | Card |
| --- | --- | --- |
| [Azure for Students](https://azure.microsoft.com/en-us/free/students) | $100 Azure credit usable within 12 months, renewable each year while you are a student | No |
| [GitHub Student Developer Pack](https://education.github.com/pack) | GitHub Copilot Student for verified students, plus partner offers such as Azure credit, MongoDB Atlas credit and Heroku credit | No |

## Free model and data hubs

| Service | Free offer |
| --- | --- |
| [Hugging Face Hub](https://huggingface.co/pricing) | Free public model, dataset and Space repositories |
| [Kaggle Datasets](https://www.kaggle.com/datasets) | Free public datasets you can use directly in Kaggle notebooks |
| [Ollama library](https://ollama.com/library) | Free open-weight models packaged for local use |

## Code: fall back across free LLM APIs

When you rely on free tiers, expect rate limits. This standard-library-only helper tries several OpenAI-compatible providers in order and moves on when one returns a rate-limit or server error. Fill in model IDs from each provider's current model list.

```python
import json
import os
import urllib.error
import urllib.request

PROVIDERS = [
    # (name, base URL, environment variable with the key, model ID)
    ("gemini", "https://generativelanguage.googleapis.com/v1beta/openai", "GEMINI_API_KEY", "<gemini-model-id>"),
    ("groq", "https://api.groq.com/openai/v1", "GROQ_API_KEY", "<groq-model-id>"),
    ("openrouter", "https://openrouter.ai/api/v1", "OPENROUTER_API_KEY", "<model-id>:free"),
]


def chat(prompt):
    errors = []
    for name, base, key_var, model in PROVIDERS:
        key = os.environ.get(key_var)
        if not key:
            continue
        body = json.dumps({"model": model, "messages": [{"role": "user", "content": prompt}]}).encode()
        req = urllib.request.Request(
            f"{base}/chat/completions",
            data=body,
            headers={"Authorization": f"Bearer {key}", "Content-Type": "application/json"},
        )
        try:
            with urllib.request.urlopen(req, timeout=60) as resp:
                data = json.load(resp)
                return name, data["choices"][0]["message"]["content"]
        except urllib.error.HTTPError as err:
            if err.code in (429, 500, 502, 503):
                errors.append(f"{name}: HTTP {err.code}")
                continue
            raise
    raise RuntimeError("All providers failed or no keys set: " + "; ".join(errors))


if __name__ == "__main__":
    provider, answer = chat("Give me one tip for staying within API rate limits.")
    print(f"[{provider}] {answer}")
```

## Monthly free allowance calendar

Some free offers reset daily or monthly, others are one-time. Plan around it:

| Resets daily | Resets monthly | One-time |
| --- | --- | --- |
| Groq free plan, OpenRouter free models, Cloudflare Workers AI Neurons, Cloudflare Workers requests, Upstash Vector, SambaNova | Langfuse, LangSmith, Helicone, Sentry, Modal, Pinecone read and write units, Cloudflare Vectorize, Netlify credits, GitHub Copilot Free | Cerebras $5, Lightning AI credits, Google Cloud $300, AWS signup credits, Azure $200, Railway trial, Elastic trial |

## Ended, closed or changed

Older lists still mention these. As of December 2026:

- **GitHub Models** was fully retired on July 30, 2026 ([GitHub Docs](https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models)).
- **Amazon SageMaker Studio Lab** no longer accepts new customers ([AWS docs](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-lab-availability-change.html)).
- **Mistral La Plateforme** free mode no longer includes API usage ([Mistral docs](https://docs.mistral.ai/deployment/laplateforme/tier/)).
- **Hugging Face** free accounts no longer get monthly Inference Providers credits.
- **Oracle Always Free Arm compute** is smaller than older guides say (now 2 OCPUs and 12 GB RAM in total).
- **AWS Free Tier** for new accounts changed in 2025 from 12 months of service-specific free usage to a credit-based Free plan.
- **Together AI, Replicate, RunPod and Turbopuffer** showed no free tier or free credits on their pricing pages at review time.

## Comparison: free vector database tiers

| Service | Free capacity (as stated) | Hosted where | Sleeps or deletes when idle |
| --- | --- | --- | --- |
| Pinecone Starter | 2 GB, 5 indexes | One AWS region | Check the page |
| Qdrant Cloud | 1 GB RAM, 4 GB disk (about 1M 768-dim vectors) | Your choice of supported clouds | Suspended after 1 week unused, deleted after 4 weeks |
| Weaviate Cloud | 100,000 objects | Managed | Check the page |
| Zilliz Cloud | 5 GB | Managed Milvus | Check the page |
| Upstash Vector | 10,000 queries or updates per day | Serverless | No |
| Cloudflare Vectorize | 5M stored dimensions | Cloudflare edge | No |
| Supabase pgvector | 500 MB database | Managed Postgres | Pauses after 1 week inactive |
| Neon pgvector | 1 GB per project | Serverless Postgres | Scales to zero |

Rule of thumb: 1M embeddings at 768 dimensions in float32 take about 3 GB before index overhead, so most free tiers fit tens or hundreds of thousands of chunks, not millions.

## Comparison: free hosting for AI apps

| Service | Best for | Long-running Python | Sleeps when idle | Commercial use on free plan |
| --- | --- | --- | --- | --- |
| Cloudflare Workers | APIs and edge functions in JS/TS (Python Workers available) | No | No | Yes |
| Vercel Hobby | Next.js front ends and serverless functions | No | No | Personal, non-commercial only |
| Netlify | Static sites and functions | No | No | Check the page |
| Render | Web services and background workers | Yes | Yes (15 minutes) | Check the page |
| Railway | Full apps with databases | Yes | Check the page | Check the page |
| Hugging Face Spaces | Gradio, Streamlit and Docker ML demos | Yes | Yes when unused | Check the page |
| Streamlit Community Cloud | Public Streamlit apps | Yes | Yes (12 hours) | Public apps |
| Deno Deploy | TypeScript APIs | No | No | Check the page |

## How to stretch free tiers and credits

- **Cache everything you can**: identical prompts, embeddings of unchanged documents and search results. A gateway with caching (Cloudflare AI Gateway, LiteLLM) helps.
- **Use small models for easy steps** (classification, routing, extraction) and save larger models for the hard ones.
- **Batch embeddings** and only re-embed documents that changed.
- **Combine providers** behind an OpenAI-compatible client so you can fall back when one free tier hits its limit.
- **Set billing alerts and hard caps** on every account with a card on file.
- **Watch expiry dates**: trial credits often expire in 30 to 90 days, so time them for when you actually build.
- **Apply to startup programs** once you have an incorporated company; their credits dwarf free tiers.
- **Self-host the cheap parts** (tracing, vector search) on an always-free VM, and spend free API quota only on model calls.

## FAQ

**Where can I get free GPUs for AI?**
Google Colab and Kaggle notebooks offer free GPU sessions with quotas; Modal includes a monthly credit and Lightning AI gives signup credits that can run GPUs; Hugging Face ZeroGPU gives demo Spaces shared GPU time. For anything sustained, cloud trial credits or startup programs are the realistic path.

**What is the best free LLM API for developers?**
For ongoing free use, Google's Gemini API and Groq are the most generous; OpenRouter's free models are best for trying many models with one key. Check data-use terms before sending real user data.

**Is there a free vector database?**
Yes. Qdrant Cloud, Pinecone Starter, Weaviate Cloud, Zilliz, Upstash Vector and Cloudflare Vectorize all have free tiers, and Supabase or Neon give you Postgres with pgvector for free. Open source options like Qdrant, Chroma and pgvector are free to self-host.

**Can I host an AI app for free?**
Yes, for demos and small projects: Hugging Face Spaces and Streamlit Community Cloud for Python UIs, Cloudflare Workers or Vercel Hobby for APIs and front ends, Render for long-running services that may sleep. Read the commercial-use rules before launching a paid product.

**How do I get AWS, Google Cloud or Azure credits for an AI startup?**
Apply to AWS Activate, Google for Startups Cloud Program or Microsoft for Startups. Larger tiers usually require backing from a partner investor or accelerator; self-funded founders can still get smaller credit packages.

**Do free tiers require a credit card?**
Many do not (Groq, OpenRouter, Qdrant, Supabase, Neon, Langfuse, Cloudflare). The big cloud providers' trials generally do. Each table has a Card column with what the provider states.

**Are free tiers safe for production?**
They are fine for small apps if you accept the limits, but plan for sleeping instances, rate limits, data-retention limits and terms that can change. Keep an exit plan: open source equivalents and OpenAI-compatible clients make switching easier.

## Where to go next

- Compare model quality, speed and price on [Artificial Analysis](https://artificialanalysis.ai/).
- Learn to build with LLM APIs from the [Gemini API quickstart](https://ai.google.dev/gemini-api/docs/quickstart) and [Hugging Face Learn](https://huggingface.co/learn).
- Read [Supabase's AI and vectors guide](https://supabase.com/docs/guides/ai) for pgvector-based RAG.
- Set up tracing with the [Langfuse docs](https://langfuse.com/docs).
- Deploy a demo with the [Hugging Face Spaces docs](https://huggingface.co/docs/hub/spaces).

## Contributing

PRs are welcome. For each new or updated entry:

- Link the provider's official pricing or docs page that states the free offer.
- Copy limits as written there; if the page gives no number, say so.
- Fill in the Card column only from what the provider states.
- Move offers that end to [Ended, closed or changed](#ended-closed-or-changed).
- Keep entries accurate and neutral; no referral links.

## License

Content is licensed under [CC BY 4.0](LICENSE).

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
