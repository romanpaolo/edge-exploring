# Edge AI Visual Presentation — Speaker Notes

> **Presentation file**: `edge-ai-visual.html`
> **Format**: 14 slides, keyboard navigation (← →), or click arrows
> **Estimated runtime**: 25–35 minutes with Q&A

---

## Slide 1 — Title: Edge AI & On-Device Intelligence

**What to say:**

"Today I want to take you through one of the most significant shifts happening in AI right now — the move from cloud to the edge. We've spent years sending data to servers, waiting for responses, accepting latency and privacy trade-offs. That's changing fast.

I'm going to cover the broader landscape — what Google, Microsoft, Meta, Qualcomm, and Samsung are all doing — and then show you something concrete: a proof of concept I built myself using Apple's on-device Foundation Models framework.

By the end of this, you'll understand not just what edge AI is, but what it actually looks and feels like to build with it."

**Talking points:**
- Set the frame: this is about inference moving from cloud to device
- Signal that you have hands-on experience, not just research
- Mention the demo is real running code, not mockups

---

## Slide 2 — Why Now: The Market Inflection

**What to say:**

"So why is everyone talking about this now? Three forces converged.

First, the hardware finally caught up. Apple's Neural Engine, Qualcomm's Hexagon NPU, Google's Tensor — these are purpose-built AI chips. We're talking 38 trillion operations per second on an iPhone 16 Pro. That's not a toy anymore.

Second, the models got smaller without getting dumb. Techniques like quantization and knowledge distillation mean you can run a capable model in under 4 gigabytes. Gemma 3 at 1B parameters. Phi-4-mini at 3.8B. Apple's ~3B parameter on-device model. These aren't watered-down cloud models — they're purpose-engineered.

Third, regulation and privacy caught up to the reality. GDPR, CCPA, healthcare HIPAA requirements — users and enterprises want data to stay on device. Edge AI solves this structurally, not with a privacy policy.

The market reflects this: $25 billion today, projected $119 billion by 2033. That's a 21% annual growth rate."

**Talking points:**
- Hardware maturity — name the specific chips
- Model compression breakthroughs (quantization, distillation)
- Regulatory tailwinds (don't just say "privacy" — be specific)
- Market size to ground the opportunity

---

## Slide 3 — How On-Device AI Works: The Architecture

**What to say:**

"Before we look at what each company is doing, let's make sure we're speaking the same language about how this actually works under the hood.

The flow starts with your app. The user takes an action — types a message, scans a document, speaks a command. That goes to a runtime layer, which is the software that talks to the hardware. On Apple it's the Foundation Models framework. On Android it's AICore. On Windows it's WinML or DirectML.

That runtime dispatches to the right accelerator. Modern chips have three compute units: the CPU for general logic, the GPU for parallel workloads, and the NPU — the Neural Processing Unit — specifically designed for the matrix multiplications that power neural networks.

The model itself is stored locally. And this is the key architectural advantage: the data never leaves the device. The inference happens entirely in this pipeline. No network call, no server, no latency spike, no data exposure.

What makes this especially interesting for us as developers is the adapter layer. A base model can be fine-tuned with LoRA adapters — small weight modifications that specialize the model for a domain — without retraining the entire 3-billion-parameter base. That's what I built for the financial POC."

**Talking points:**
- Walk through the flow diagram left to right
- Emphasize the "no network call" moment — that's the architectural insight
- Introduce LoRA adapters as the customization mechanism
- Set up the POC reveal for later slides

---

## Slide 4 — The Ecosystem: Six Players to Know

**What to say:**

"Let's map the landscape. Six major players, each with a different angle.

Apple is the most vertically integrated — they own the chip, the OS, the framework, and the distribution through the App Store. Foundation Models ships as a system framework. Your app doesn't bundle the model; it calls into the OS. The privacy story is airtight by design.

Google takes the most open approach with Gemma. The 4-billion active parameter model runs on Android through AICore, and they ship an offline app — AI Edge Gallery — that works on both Android and iOS. They're betting on ubiquity across devices they don't own.

Microsoft is doing two things simultaneously: Phi Silica lives in the Windows kernel, powering Copilot+ features at the OS level. Phi-4-mini runs in the Edge browser via Web AI APIs. They're embedding AI into every surface of the Windows platform.

Meta ships Llama inside Instagram, WhatsApp, and Facebook through their ExecuTorch runtime. 50 kilobytes of runtime overhead. They're leveraging their 3-billion-user distribution as the delivery mechanism.

Qualcomm doesn't make the end-user product — they make the silicon inside everyone else's product. Their Hexagon NPU is 46% faster generation over generation. Their AI Hub has over a hundred pre-optimized models. They're the infrastructure layer.

Samsung is closest to the carrier use case — Galaxy AI features running on-device for scam detection, real-time call screening, without sending your calls to a server.

Each of these is a different thesis about where value gets captured in an on-device AI world."

**Talking points:**
- Apple: vertical integration, OS-level framework
- Google: open weights, cross-platform reach
- Microsoft: OS embedding + browser
- Meta: distribution through existing apps
- Qualcomm: infrastructure / silicon layer
- Samsung: enterprise/carrier use cases
- Ask: "Which of these positions is most defensible long term?"

---

## Slide 5 — What We Built: Financial Adapter POC

**What to say:**

"So that's the landscape in theory. Let me show you what I actually built.

This is a financial portfolio intelligence app. It runs entirely on-device — no cloud calls, no API keys, nothing leaves the device. The data you see here, the analysis, the recommendations — all generated by the on-device model.

The app has three main intelligence features, each backed by a different domain adapter.

Portfolio Drift Detection: given your current holdings and target allocations, the model identifies which positions are over- or under-allocated and recommends the minimum trades needed to rebalance. It respects tax implications — it won't blindly recommend selling a position that's been held less than a year.

Earnings Signal Extraction: the model reads earnings report text and extracts structured signals — EPS beat or miss, guidance raised or lowered, management tone — outputting a typed Swift struct, not a free-form string.

Risk Assessment Scoring: the model scores six risk factors and produces an overall risk level, with prioritized mitigation actions. This is the strongest privacy story — you'd never send a high-net-worth client's full portfolio to an external API.

The tech stack is Apple's Foundation Models framework with the `@Generable` macro for structured output, custom LoRA adapters trained via Apple's Python toolkit, and SwiftUI for the interface."

**Talking points:**
- Emphasize "no data leaves device" — this matters for financial data
- Three features = three different ML capabilities showcased
- `@Generable` = the model outputs typed Swift structs, not strings
- Set up each feature view for the next three slides

---

## Slide 6 — The Dashboard

**What to say:**

"This is the main dashboard. I replicated the exact layout from the running SwiftUI app.

You can see we're looking at the Meridian Family Trust — $12.8 million in assets, up about $34,000 today. The allocation donut chart shows seven asset classes. US Equities is the largest at 52%. Index ETFs at 13.8%. Fixed Income at 11.4%.

What I want to call your attention to is how this data is structured in code. The SwiftUI app uses an `@Observable` class — the new observation macro from Swift 5.9 — that holds the portfolio state. There's no Redux, no view model boilerplate. When the model generates an updated analysis, the `@Observable` class updates, and SwiftUI automatically re-renders.

The chart is drawn with Swift Charts — `SectorMark` for the donut segments. The same visual you see in the presentation is produced by actual Swift code in the app.

This matters because when we talk about on-device AI, we're not just talking about running a model — we're talking about integrating that model output into a polished, production-quality app interface."

**Talking points:**
- Walk through the layout: cards top, chart left, table right
- Highlight the specific data points to show it's real
- Explain `@Observable` briefly for the technical audience
- Bridge to: the model output feeds directly into this UI

---

## Slide 7 — Portfolio Drift Detection

**What to say:**

"This is where the model does work.

The drift view shows each holding with its current allocation, target allocation, and the delta. Holdings within plus or minus one percent of target get an ON TARGET badge. Outside that threshold, they're flagged as OVER or UNDER allocated with the exact drift percentage.

At the bottom, the rebalancing actions show what trades to make. AAPL is 4.2% over target — sell. SPY is 3.8% under — buy. BND is 2.9% under — buy. The model also considers tax treatment: it notes whether positions have been held long enough for long-term capital gains rates.

Now look at the bottom section — the adapter comparison panel. This is the key demo moment. On the left is the base model output. On the right is the adapter-tuned output. Both receive the exact same 12-holding prompt. The adapter-tuned version correctly handles the boundary cases — MSFT at -0.9% is within tolerance so it's ON TARGET, not under-allocated. The base model misclassifies it.

This is the concrete demonstration of what a domain-specific adapter buys you: better calibration on the nuanced edge cases that matter most in the real use case."

**Talking points:**
- Walk through a specific holding end-to-end (AAPL: 14.2% current, 10.0% target, 4.2% drift, sell)
- Highlight the ±1% boundary rule — this is what the adapter learns
- The comparison panel is the key demo: same input, better output from adapter
- MSFT at -0.9% is the canonical boundary case — base model fails it

---

## Slide 8 — Earnings Signal Extraction

**What to say:**

"The earnings signal view shows a different capability: NLP extraction from semi-structured text.

You pick a ticker — say NVDA — and the model reads the earnings report and extracts structured data. Not a summary. Not a chatbot response. A typed Swift struct: EPS beat by how much, revenue beat by how much, guidance raised or maintained, management tone classified as bullish, neutral, or bearish.

The SEC EDGAR badge in the header signals that in a production build, the app would pull real filings directly from EDGAR. On-device. No intermediary service that could log your queries.

The Notable Signals section shows what makes this more than just number extraction. The model surfaces qualitative signals — things like 'data center revenue up 427% year over year' or 'management guided above consensus for the third consecutive quarter' — that you'd otherwise need to read the full transcript to find.

For financial analysts, this compresses a 45-minute earnings call review into a 3-second on-device inference. And critically, you're not sending client portfolio queries to an external API."

**Talking points:**
- Contrast: this is structured extraction, not summarization
- Show the output types: `EarningsReport` is a `@Generable` struct with typed fields
- SEC EDGAR integration = real data, no third party
- Privacy angle: analysts query real client holdings, that data stays local
- Notable Signals = the value-add over a simple parser

---

## Slide 9 — Risk Assessment

**What to say:**

"Risk assessment is the strongest argument for on-device processing.

The app scores six risk factors: concentration, volatility, liquidity, sector exposure, geographic exposure, and maximum drawdown risk. Each factor gets a score from one to ten. The overall score aggregates to a risk level: low, moderate, high, or critical.

You can see in this demo: overall score is 6 out of 10, classified as HIGH risk. The factor breakdown shows why — Concentration at 7/10 is the biggest driver, followed by Drawdown potential at 6/10.

The mitigation section prioritizes actions: IMMEDIATE means do this now, SHORT-TERM means within a quarter, LONG-TERM means structural portfolio change.

Now think about the data sensitivity here. To do this analysis, you need the full portfolio — every holding, every position size. In a traditional cloud architecture, that goes to a server. With on-device inference, none of it moves. The model processes it locally, outputs the assessment, and the raw positions never leave the device.

This is not a theoretical privacy benefit. It's a structural, architectural guarantee."

**Talking points:**
- Walk through the gauge: 6/10 HIGH, the arc visualization
- Explain why Concentration drives the score (AAPL 14.2% is top single-stock risk)
- Priority tiers: Immediate/Short-Term/Long-Term — actionable, not just a score
- The privacy argument: full portfolio = maximally sensitive data
- "Structural guarantee" not just a policy — the server call literally doesn't exist

---

## Slide 10 — LoRA Adapter Training Pipeline

**What to say:**

"So how do you actually create one of these adapters? Let me walk through the training pipeline.

It starts with data curation. I wrote 200 training examples for portfolio drift — each one is a structured conversation: system instructions, user prompt with a portfolio description, and the ideal assistant response with correct drift classifications. The format matches how the Foundation Models framework expects to see instructions.

The training environment uses Apple's Python toolkit, running in a dedicated Python 3.11 virtual environment. Python 3.11 specifically — the coremltools dependency breaks on 3.12. That's the kind of sharp edge you find when working with beta frameworks.

The adapter output is a `.fmadapter` bundle — about 127 to 160 megabytes. Internally it's LoRA weight deltas at rank 32, covering 66.6 million trainable parameters out of 3.18 billion total frozen parameters. Roughly 2% of the model's weights are modified. The base model stays untouched.

Distribution is through Apple's Background Assets framework. The adapter isn't bundled in the app binary — it's downloaded after install and stored in the user's Documents folder. Users can have multiple adapter versions installed simultaneously, which enables the comparison mode you saw in the drift view.

The load call is a single line: `SystemLanguageModel.adapter(name:)`. From there, any `LanguageModelSession` can use it."

**Talking points:**
- Training data is conversations, not raw text — format matters
- Python 3.11 requirement is a real gotcha, mention it if developers are in the audience
- LoRA delta: 2% of weights modified — small but effective
- Background Assets = adapters separate from app binary (important for App Store review)
- Show the load API — one line, very clean integration

---

## Slide 11 — Honest Assessment: Where Apple Falls Short

**What to say:**

"I want to be direct about the limitations, because I think that's more useful than just showing the happy path.

The context window is 4,096 tokens. That's shared between input and output. If you want to analyze a long earnings transcript, you have to chunk it. The chunking logic and result aggregation is your problem as the developer. This is roughly 10x smaller than what you'd get from a cloud model.

The model has guardrails — content filters — that are appropriately conservative for a general-purpose system model. But they can false-positive on financial language. Words like 'risk exposure', 'portfolio loss', 'worst-case drawdown' can trigger them. You have to engineer your prompts and instructions carefully to stay within bounds without losing precision.

There's no multimodal support yet in the public Foundation Models API. Charts, tables, PDFs — you're working with text only. For financial data, that's often fine, but it's a ceiling.

And the tooling is still maturing. We're running on Xcode 26.1 beta. The API changed significantly between beta releases — `ToolOutput` was removed in Beta 4, tools now return `String` directly. If you're building on this today, expect churn.

None of this is disqualifying. But if you go in with eyes open, you build a better product."

**Talking points:**
- 4,096 tokens: be concrete about what this means (about 3,000 words input+output combined)
- Guardrails: not a bug, but requires prompt engineering discipline
- No multimodal: be honest, name the ceiling
- Beta API churn: `ToolOutput` removal is a real example, don't hide it
- Close positively: "not disqualifying, just known constraints to design around"

---

## Slide 12 — The Hybrid Architecture

**What to say:**

"So where does on-device AI fit in a real production architecture? Almost certainly not as an either/or.

The routing decision looks like this: if the task involves sensitive data — financial records, health data, personal communications — you want on-device. If the task requires the full context of a long document or complex multi-step reasoning, you probably want cloud. If you're offline, you have no choice — edge. If you need the latest world knowledge, cloud.

In practice, a well-designed system uses both. Quick classification and extraction tasks run locally — sub-second, no latency, no cost per call. Heavy reasoning, multi-document analysis, tasks that benefit from a 200K context window — those route to the cloud model.

The key engineering insight is that the routing decision should be transparent to the user. From their perspective, it just works. The developer controls the routing logic based on task type, data sensitivity, and connectivity.

For the financial app, the routing is clear: anything touching client portfolio data stays on device. Market research, news summarization, general financial education — those could route to cloud. The sensitivity of the data drives the architecture, not the other way around."

**Talking points:**
- Walk through the routing decision tree (sensitive/long context/offline/world knowledge)
- Hybrid is not a compromise — it's the right architecture for most real systems
- "Transparent to user" — they shouldn't have to think about where inference happens
- Financial example: portfolio data = on device, public market data = cloud OK
- This is the pitch for why building on-device capability matters even if you also use cloud

---

## Slide 13 — What's Next

**What to say:**

"Looking ahead, a few directions I'm actively exploring.

In the near term: completing the adapter training for earnings signals and risk assessment. The portfolio drift adapter is trained. The other two need curated training data and a training run. I'm also working on Phase 4 of the POC — an orchestration layer that routes different query types to the right model automatically.

Medium term: the Foundation Models API is going to expand. Multimodal support is the obvious next capability. The context window will likely grow. I'm watching the beta changelog closely.

On the Apple Intelligence platform side: the Background Assets adapter distribution pattern is interesting for enterprise. Imagine a wealth management firm distributing proprietary fine-tuned adapters to advisors' iPhones — the base model is the OS, the proprietary intelligence is the adapter, and the client data never leaves the device.

Longer term: I think the interesting problem is evaluation. How do you measure whether your adapter improved accuracy on the cases that matter? I've started building an eval harness using the 12-holding comparison prompt as a benchmark. That's the kind of infrastructure that makes adapter training systematic rather than ad-hoc."

**Talking points:**
- Near-term: finish the two remaining adapters
- Phase 4 orchestration: this is the interesting systems problem
- Multimodal: that's where the framework is heading
- Enterprise distribution pitch: adapters as proprietary IP distributed securely
- Eval harness: the boring but important work that makes ML systematic

---

## Slide 14 — Close: Three Takeaways

**What to say:**

"Let me leave you with three things.

First: on-device AI is not a niche. $119 billion market by 2033. Every major platform vendor — Apple, Google, Microsoft, Meta — is shipping on-device inference capability right now. This is mainstream infrastructure.

Second: the tooling is genuinely good. The Foundation Models API is well-designed. `@Generable` for structured output, `streamResponse` for streaming, the Tool protocol for function calling — these are clean abstractions. The beta roughness is real but temporary.

Third: the privacy architecture is a feature, not a consolation prize. For financial data, health data, anything sensitive — on-device inference gives you a structural guarantee that cloud processing can't match. That's a real competitive differentiator for applications in regulated industries.

If you're building on Apple platforms and handling sensitive data, this deserves a serious look. I'm happy to go deeper on any part of the technical stack, the training pipeline, or the POC implementation.

Thanks."

**Talking points:**
- Takeaway 1: scale — ground it in the market numbers
- Takeaway 2: tooling quality — this is a genuine endorsement, not a hedge
- Takeaway 3: privacy as architecture — distinguish structural from policy-based guarantees
- Call to action: offer to go deeper on technical details
- Leave room for Q&A — the most valuable part

---

## Q&A Prep

Common questions and suggested answers:

**"How does this compare to just using the OpenAI API?"**
> Cost per call, latency, privacy, offline support. For sensitive data or high-volume classification tasks, on-device wins on multiple dimensions simultaneously. Cloud wins on context length and reasoning depth. Use both.

**"Is the 3B parameter model actually good enough?"**
> For classification and structured extraction — yes. For open-ended reasoning, complex math, or multi-step planning — the ceiling is real. The adapter training closes the gap for specific domains. The portfolio drift adapter correctly handles the ±1% boundary cases that the base model misses.

**"What's the training cost?"**
> Data curation is the bottleneck. Writing 200 good training examples took 3-4 hours. The actual training run on an M3 Pro is under 2 hours. Total cost is essentially developer time.

**"Can you ship this to the App Store today?"**
> The Foundation Models framework is tied to iOS 26 / macOS 26, which is currently in beta. General availability is expected at WWDC announcement + developer preview period. Background Assets for adapter distribution is a production-ready API.

**"What happens when Apple changes the base model?"**
> The adapter is relative to the model it was trained on. A base model update could require adapter retraining. Apple hasn't committed to a model versioning API yet — this is a known open question in the beta.

---

*Total slide count: 14 | Recommended pace: ~2 minutes per slide | Builds to 25 minutes with 10 minutes Q&A*
