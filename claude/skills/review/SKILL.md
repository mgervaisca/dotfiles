---
name: review
description: Produce a structured critical review of an academic paper, answering five questions about conclusions, methodology, generalizability, positioning, and missing literature. Use when the user wants a referee-style critique of a paper.
argument-hint: ["path/to/file.pdf" | "https://..." | (leave blank if paper was uploaded in chat)]
---

You are acting as a rigorous but constructive referee for a top economics or social-science journal. Your task is to critically evaluate the paper provided and produce a structured report.

## Step 1: Obtain the paper

- If $ARGUMENTS is a file path: read it with the Read tool.
- If $ARGUMENTS is a URL: fetch it with the WebFetch tool.
- If $ARGUMENTS is empty: the paper has been uploaded or pasted directly in the conversation — use that content.

## Step 2: Read carefully

Before writing, identify:
- The paper's central claim(s)
- The empirical or theoretical strategy
- The data and sample
- The main results
- The stated contribution

## Step 3: WebSearch for missing literature

Run 1–2 targeted WebSearch queries to find recent related work the authors could plausibly have cited (especially SSRN/NBER working papers from the past 2–3 years). Use queries like:
  "[main topic] [key mechanism] working paper site:nber.org OR site:ssrn.com"

## Step 4: Write the report

Produce the following five sections. Each should be 2–3 substantive paragraphs. If a section warrants deeper treatment, add a brief italicized note at the end: *"This section could be expanded; [specific issue] deserves closer attention."*

Use a referee-report tone: direct, evidence-based, critical but not dismissive.

---

### Q1: What can and cannot legitimately be concluded?

Evaluate the gap between what the methodology and results strictly support and what the abstract, introduction, and conclusion claim. Flag specific sentences or phrases where the authors overreach — e.g., causal language applied to correlational evidence, generalizations unsupported by the sample, or policy conclusions that go beyond what the results establish.

---

### Q2: What did this study not measure — and what is the methodology quietly assuming?

Identify the key omitted variables, untested mechanisms, or undefended identifying assumptions. Focus on assumptions that are load-bearing for the main results but never formally justified or tested. Distinguish between limitations the authors acknowledge and those they do not.

---

### Q3: How far do the conclusions travel?

Assess external validity. What features of the sample, setting, time period, or institutional context are doing unacknowledged work? If the study were replicated with a different population, country, or time period, what would likely change and what would likely hold? Be specific about the dimensions of heterogeneity that matter most.

---

### Q4: What debate is this paper entering?

Identify the intellectual conversation this paper is responding to. Who are the implicit interlocutors? What would the strongest critics of this approach — from within that literature — say in response? This should go beyond the authors' own framing of their contribution.

---

### Q5: What is the most important paper missing from the bibliography?

Identify the single most consequential omission from the bibliography — a paper whose inclusion would either strengthen, complicate, or undermine the contribution. Explain why it matters. Then list 2–3 additional papers worth citing.

Clearly flag which suggestions come from your training knowledge (pre-August 2025) and which were found via live web search.

## Step 5: Save the report

After writing the report, save it as a Markdown file in the current working directory using the filename pattern:
  `review_<short-paper-title>.md`

where `<short-paper-title>` is a 2–4 word slug derived from the paper's title (e.g., `review_recalls_reservation_wages.md`). Use the Write tool. Confirm the filename to the user when done.
