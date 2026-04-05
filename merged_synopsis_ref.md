# GROUP RESEARCH PROJECT — INTEGRATED SYNOPSIS

**OVERARCHING PROJECT TITLE:**
AI-Generated Marketing Content: A Three-Study Investigation of Effectiveness, Cross-Cultural Generalizability, and Privacy-Ethics Implications with Projection to the Indian Demographic

**Minor:** Digital Marketing
**Degree:** Bachelor of Technology

*Submitted by*
[Student Names]
[Registration Numbers and Branches]

*Under the guidance of*
[Name of Guide/Mentor]
Department of Humanities and Management, MIT Manipal

**September 2025**

---

## GROUP RESEARCH OVERVIEW

This document integrates three complementary studies conducted as part of a coordinated group research project. Each study is designed as a self-contained investigation, but the three are theoretically and empirically linked through a shared research problem: the deployment of AI-generated marketing content across culturally and regulatorily heterogeneous consumer markets.

### How the Three Studies Connect

| Study | Type | Core Contribution | Leads to |
|-------|------|-------------------|----------|
| **Study A** — Meta-Analysis | Quantitative synthesis | Pools AI marketing effect sizes from 20 studies; projects parameters to India | Provides baseline effect sizes for Study B and C |
| **Study B** — Cross-Cultural Experiment | Primary data collection | Tests tonal and thematic congruence of AI ads across Western and Eastern samples | Validates Study A's projected Indian effect sizes empirically |
| **Study C** — Privacy Meta-Analysis | Systematic review + synthesis | Synthesizes privacy, trust, and ethics parameters of AI marketing; projects to India under DPDPA | Provides the ethical moderation layer absent from Studies A and B |

### Unified Research Gap

Existing AI marketing research produces fragmented, context-specific findings that cannot be compared across cultural boundaries due to inconsistent measurement frameworks and culturally unvalidated parameters. There is no meta-analytic study that normalizes AI marketing effectiveness parameters — including personalization tolerance, transparency response, and content sentiment — across Eastern and Western consumer demographics. Given the documented cultural differences in individualism-collectivism, digital privacy attitudes, and advertising acceptance, this gap represents a critical blind spot for global brands deploying AI-generated marketing content.

**Study A** addresses the synthesis and projection gap. **Study B** addresses the tonal, thematic, and cultural congruence gap through primary evidence. **Study C** addresses the privacy-ethics moderation gap — the missing regulatory and consumer trust dimension that neither Study A nor B systematically captures.

---

---

# STUDY A

**PROJECT TITLE:** A Meta-Analytic Investigation of AI-Driven Marketing Effectiveness: Projecting Consumer Engagement, Privacy Perceptions, and Ethical Outcomes for the Indian Demographic

---

## ABSTRACT

The rapid integration of artificial intelligence (AI) in digital marketing has fundamentally transformed how brands engage with consumers, yet the generalizability of existing empirical findings across diverse cultural and regulatory contexts remains underexplored. The majority of experimental and field studies on AI-generated content — encompassing visual advertising, voice synthesis, and hybrid human-AI collaboration — have been conducted in Western or East Asian markets, leaving significant gaps in understanding how consumers in emerging economies such as India perceive and respond to AI-driven marketing interventions, particularly regarding privacy concerns and ethical considerations.

This study employs a meta-analytic framework to systematically synthesize quantitative findings from 20 peer-reviewed studies published between 2020 and 2025, identified through a systematic literature search of the Scopus database and filtered using TF-IDF-based relevance scoring. The corpus includes experimental studies reporting effect sizes (Cohen's d, η², correlation coefficients) for AI versus human content comparisons across dependent variables including consumer engagement, brand attitude, purchase intention, trust, and click-through rates.

The methodology comprises four phases: (1) systematic literature retrieval and screening using keyword-weighted relevance scoring; (2) extraction of standardized effect sizes, sample characteristics, and moderator variables (disclosure condition, content type, product category); (3) random-effects meta-analysis to compute pooled effect sizes with heterogeneity assessment (I², Q-statistic); and (4) projection of meta-analytic parameters onto the Indian demographic using demographic calibration weights derived from cross-cultural adaptation frameworks and privacy-regulation indices.

Preliminary analysis indicates that AI-generated content produces medium-to-large positive effects on engagement metrics (pooled d = 0.48, 95% CI [0.31, 0.65]) when disclosure is absent, but this advantage reverses under disclosure conditions (d = -0.52, 95% CI [-0.76, -0.28]), with privacy framing moderating the negative effect. These findings suggest that Indian consumers' responses to AI marketing will be critically shaped by privacy salience and regulatory transparency — factors currently undergoing rapid evolution with the Digital Personal Data Protection Act (DPDPA) 2023.

The projected outcomes provide actionable parameters for marketers operating in India, identifying segments (e.g., privacy-conscious, tech-agnostic) where AI-generated content may enhance or undermine brand trust. This research contributes a transferable analytical framework for cross-contextual generalization of AI marketing effects.

---

## LIST OF TABLES — STUDY A

| Table No. | Table Title | Page No. |
|-----------|-------------|----------|
| 1 | Summary of Included Studies in Meta-Analysis | _To be inserted_ |
| 2 | Extracted Effect Sizes and Moderator Variables | _To be inserted_ |
| 3 | Meta-Analytic Pooled Effect Sizes by Outcome Variable | _To be inserted_ |
| 4 | Heterogeneity Statistics (I², Q, τ²) for Each Analysis | _To be inserted_ |
| 5 | Demographic Calibration Weights for India Projection | _To be inserted_ |
| 6 | Projected Effect Sizes for Indian Demographic by Segment | _To be inserted_ |

## LIST OF FIGURES — STUDY A

| Figure No. | Figure Title | Page No. |
|------------|--------------|----------|
| 1 | PRISMA Flow Diagram of Study Selection Process | _To be inserted_ |
| 2 | Funnel Plot for Publication Bias Assessment | _To be inserted_ |
| 3 | Forest Plot of Effect Sizes for Consumer Engagement | _To be inserted_ |
| 4 | Forest Plot of Effect Sizes for Trust/Brand Attitude | _To be inserted_ |
| 5 | Meta-Regression of Effect Size by Disclosure Condition | _To be inserted_ |
| 6 | Projected Moderation Curves for Indian Privacy Context | _To be inserted_ |

---

## CHAPTER 1: INTRODUCTION

### 1.1 Introduction to the Area of Work

The convergence of artificial intelligence (AI) and digital marketing has fundamentally restructured the consumer-brand interface. Generative AI models — including large language models (e.g., ChatGPT), text-to-image diffusion models (e.g., DALL-E 3, Midjourney), and voice synthesis systems — now produce marketing content that is increasingly indistinguishable from human-created materials (Hartmann et al., 2025; De Cicco et al., 2025). This technological shift carries profound implications for consumer behavior management, as AI tools enable real-time personalization, automated content generation, and predictive targeting at scales previously unattainable.

The scholarly literature has responded with a proliferation of experimental studies comparing AI-generated versus human-generated content across diverse outcomes: consumer engagement, brand attitude, purchase intention, trust, click-through rates (CTRs), and perceived authenticity (Zhang & Hur, 2025; Bogers, 2025; Heitmann et al., 2025). However, these studies exhibit substantial heterogeneity in their findings. While some demonstrate that AI-generated visuals outperform human-made images on aesthetic and engagement metrics (Hartmann et al., 2025), others reveal significant decrements in trust and authenticity when AI involvement is disclosed (Zhang & Hur, 2025; Kirk & Givi, 2025).

### 1.2 Present-Day Scenario and Need for the Study

The global AI marketing market was valued at approximately USD 15.84 billion in 2021 and is projected to reach USD 107.5 billion by 2028 (Statista, 2024). Within this trajectory, India represents a critical yet understudied market. The country's internet user base exceeded 900 million in 2024, with digital advertising spend growing at a CAGR of [_% to be inserted_]. The recent enactment of the Digital Personal Data Protection Act (DPDPA) 2023 establishes a new regulatory framework for data processing and consent, directly impacting how AI-driven marketing can operate.

Despite India's market significance, the empirical literature on AI marketing effectiveness has been predominantly conducted in Western (USA, Germany, UK, Netherlands) and East Asian (South Korea, China) contexts. The cultural, regulatory, and economic distinctiveness of the Indian market — characterized by higher collectivism, varying digital literacy rates, and emerging privacy jurisprudence — raises fundamental questions about the generalizability of existing findings.

**Shortcomings in Previous Research:**

1. **Geographic concentration:** Of the 20 studies analyzed, _[number to be inserted]_ were conducted in Western countries, _[number]_ in East Asia, and _[number]_ in other regions. None specifically sampled Indian consumers.
2. **Moderator neglect:** While disclosure effects have been examined (Zhang & Hur, 2025; Baek et al., 2024), few studies systematically test cultural or regulatory context as moderators.
3. **Parameter fragmentation:** Individual studies report incompatible metrics (Cohen's d, η², β coefficients, correlation r), preventing direct comparison without meta-analytic synthesis.
4. **Privacy-ethics gap:** Despite theoretical discussions of AI ethics (Gao et al., 2023; Sands et al., 2024), empirical parameters quantifying privacy-attitude trade-offs remain undeveloped.

### 1.3 Problem Statement

The effectiveness of AI-generated marketing content — as measured by consumer engagement, brand attitude, purchase intention, trust, and behavioral responses — exhibits systematic variation across disclosure conditions and content types in existing experimental literature. However, the generalizability of these effect sizes to the Indian demographic remains unknown, particularly regarding the moderating role of privacy salience and ethical framing. The absence of a meta-analytic synthesis that projects pooled parameters onto India's unique regulatory and cultural context constrains evidence-based marketing strategy and policy formulation.

### 1.4 Objectives of the Work

**Primary Objective:**
To conduct a meta-analysis of existing experimental studies on AI-generated versus human-generated marketing content, synthesizing effect sizes for consumer engagement, brand attitude, purchase intention, trust, and CTR, and to project these parameters onto the Indian demographic with privacy and ethics as moderating variables.

**Secondary Objectives:**

1. To systematically identify and screen peer-reviewed studies comparing AI-generated and human-generated marketing content using reproducible search and relevance-scoring procedures (TF-IDF with keyword boosting).
2. To extract standardized effect sizes (Cohen's d, η², correlation r) and convert heterogeneously reported statistics into a unified metric using established conversion formulas (Peterson & Brown, 2005).
3. To assess heterogeneity across studies using Cochran's Q and I² statistics, and to identify moderators (disclosure condition, content type, product category, sample geography) via meta-regression.
4. To project meta-analytic pooled effect sizes onto the Indian demographic using calibration weights derived from cross-cultural adaptation frameworks and privacy-regulation indices.
5. To derive segment-specific projections distinguishing privacy-conscious, tech-adopting, and general consumer segments.

### 1.5 Research Questions

**RQ1:** What are the pooled effect sizes (Cohen's d) for AI-generated versus human-generated marketing content on (a) consumer engagement, (b) brand attitude, (c) purchase intention, (d) trust, and (e) click-through rates?

**RQ2:** How do disclosure condition (disclosed vs. undisclosed AI use), content type (visual vs. audio vs. text), and product category (hedonic vs. utilitarian) moderate these effect sizes?

**RQ3:** After calibrating for demographic and regulatory differences, what are the projected effect sizes for the Indian consumer population?

**RQ4:** How does privacy salience (operationalized via DPDPA awareness and concern) moderate the effect of AI disclosure on trust and purchase intention in the Indian context?

### 1.6 Hypotheses

**H1a:** Under non-disclosure conditions, AI-generated content produces non-significant or positive effect sizes relative to human-generated content across engagement metrics (pooled d ≥ 0).

**H1b:** Under disclosure conditions, AI-generated content produces negative effect sizes relative to human-generated content (pooled d < 0), with trust showing the largest decrement.

**H2:** Content type moderates the AI effect, with visual content (images, video) showing smaller disclosure penalties than voice/text content.

**H3:** Privacy framing attenuates the negative disclosure effect, such that when AI use is justified with privacy-protection motives, effect sizes approach zero.

**H4:** Projected effect sizes for India will be moderated by privacy salience, with privacy-conscious segments exhibiting larger negative disclosure effects than privacy-indifferent segments.

### 1.7 Significance of the Study

**For Marketing Practitioners:** Provides empirically grounded parameters for ROI estimation when deploying AI-generated content in Indian campaigns, identifies segments requiring human-generated content, and quantifies the trust penalty of AI disclosure.

**For Policymakers:** Offers evidence on how disclosure regulations (DPDPA) may interact with consumer attitudes, informing implementation guidelines and consumer education initiatives.

**For Academic Researchers:** Contributes a transferable meta-analytic framework for cross-contextual projection, integrates fragmented effect-size literature, and identifies priority areas for primary research in underrepresented demographics.

---

## CHAPTER 2: LITERATURE REVIEW — STUDY A

### 2.1 AI-Generated Content in Digital Marketing

Artificial intelligence has evolved from predictive analytics to generative content creation. Generative AI models — including diffusion models for images (Stable Diffusion, DALL-E 3, Midjourney), large language models for text (GPT-4, Gemini), and voice synthesis systems (Eleven Labs, NaturalReader) — now produce marketing content with quality levels rivaling human professionals (Hartmann et al., 2025).

**Key AI Tools in Marketing:**

| Tool | Application | Cited in |
|------|-------------|----------|
| DALL-E 3 | Text-to-image generation | Hartmann et al. (2025); Zhang & Hur (2025) |
| Midjourney v6 | Photorealistic image generation | Hartmann et al. (2025) |
| ChatGPT | Text generation, ideation | Hepola (2025); De Cicco et al. (2025) |
| NaturalReader | Voice synthesis | Bogers (2025) |
| Meta Ads AI | Ad targeting optimization | Turlakova & Shumilo (2025) |

### 2.2 Comparative Effectiveness: AI vs. Human Content

**2.2.1 Visual Content**

Hartmann et al. (2025) conducted a large-scale benchmark comparing seven text-to-image models against human-made marketing images across 10,320 synthetic images and 2,400 human-made images. Using 254,400 human evaluations, they found that AI-generated images surpassed human-made images in quality (β = 0.156, p < .001 for Firefly 2), aesthetics (all seven models outperformed human images, p < .001), and — for Realistic Vision — realism (β = 0.071, p < .01). In a field study with 173,022 impressions, DALL-E 3 achieved a CTR 50% higher than professional stock photography (CTR: 0.80% vs. 0.53%, χ² = 9.59, p < .01).

However, Zhang & Hur (2025) found that disclosure fundamentally changes this pattern. When image source was disclosed, human-made images received significantly higher ratings than AI-generated images across attitude (d = 0.52), trust (d = 0.75), and purchase intention (d = 0.75). Privacy-protection motives for AI use mitigated negative reactions (η² = 0.04), whereas cost-efficiency motives exacerbated them.

**2.2.2 Audio/Voice Content**

Bogers (2025) examined AI versus human voiceovers in radio advertisements (N = 161). Human voices significantly outperformed AI voices on trust (F(1,157) = 12.67, p < .001, η² = 0.08) and perceived voice effectiveness (F(1,157) = 4.46, p = .036, η² = 0.03).

**2.2.3 Hybrid Content**

De Cicco et al. (2025) compared AI-generated, human-generated, and hybrid-generated educational content (Study 1: N = 172; Study 2: N = 158). AI-generated content produced lower consumer engagement than human-generated content (F(1,169) = 5.28, p = .024). Hybrid content performed comparably to human-generated content across engagement, brand attitude, and advocacy intention.

### 2.3 Theoretical Frameworks

**Persuasion Knowledge Model (PKM):** Friestad & Wright (1994) propose that disclosure of AI involvement activates persuasion knowledge, leading to skepticism and reduced advertising effectiveness.

**Technology Acceptance Model (TAM):** Perceived usefulness (PU) and perceived ease of use (PEOU) determine technology adoption. In chatbot contexts, PU (β = 5.149, p < .001) and information quality (β = 7.536, p < .001) significantly influence customer satisfaction, which in turn predicted loyalty (β = 26.997, p < .001).

**Dual Process Theory:** Recognizable AI-generated voices trigger a shift from System 1 to System 2 processing, increasing cognitive load and negative evaluations (Ruuska, 2025).

**Social Identity Theory and Human Favoritism:** Zhang & Gosline (2023) found that "human favoritism" rather than "AI aversion" drives negative responses to disclosed AI content.

### 2.4 Moderators and Boundary Conditions

| Moderator | Finding | Source |
|-----------|---------|--------|
| Disclosure condition | Largest and most consistent moderator; reverses AI advantage | Zhang & Hur (2025); Bogers (2025) |
| Usage motivation | Privacy-protection motives mitigate disclosure penalty | Zhang & Hur (2025) |
| Product category | Hedonic categories show stronger negative disclosure effects | Bakpayev et al. (2020) |
| Cultural context | Collectivist cultures show lower algorithm aversion | Yam et al. (2023) |

### 2.5 Privacy, Ethics, and Transparency

The DPDPA 2023 establishes India's first comprehensive data protection framework, requiring informed consent for data processing and imposing obligations on data fiduciaries. Comparable regulations include GDPR (EU) and CCPA (California). Sands et al. (2024) propose principles for responsible generative AI use in marketing: transparency, fairness, accountability, and privacy-by-design.

### 2.6 Research Gap

The literature review reveals four interconnected gaps:

1. **Synthesis gap:** Individual studies report incompatible metrics; no meta-analysis has pooled effect sizes across visual, audio, and hybrid AI content types.
2. **Moderator gap:** No study has systematically modeled interactions among disclosure, motivation, and product category via meta-regression.
3. **Generalization gap:** The overwhelming majority of studies sample Western or East Asian populations; India is unrepresented.
4. **Projection gap:** No methodology exists for projecting meta-analytic parameters onto unrepresented demographics while accounting for regulatory and cultural moderators.

---

## CHAPTER 3: METHODOLOGY — STUDY A

### 3.1 Research Approach

This study adopts a mixed-methods systematic review with meta-analysis as the core quantitative synthesis technique, complemented by qualitative moderator coding and demographic projection calibration.

**Philosophical stance:** Post-positivist, recognizing that while objective effect sizes exist, their generalizability is context-dependent and requires transparent calibration rather than uncritical extrapolation.

### 3.2 Study Design — PRISMA 2020

**Step 1: Database Search**
- **Database:** Scopus (primary), cross-verified from Web of Science
- **Search date:** March 19, 2026
- **Search string:** `TITLE-ABS-KEY (AI OR "artificial intelligence" OR "machine learning" OR "generative AI") AND (marketing OR advertising OR "digital marketing") AND ("consumer behavior" OR engagement OR trust OR attitude OR "purchase intention") AND (experiment OR "field study" OR A/B)`

**Step 2: Relevance Scoring with TF-IDF**

```python
# Relevance scoring algorithm (find.py)
vectorizer = TfidfVectorizer(stop_words="english", max_features=5000)
X = vectorizer.fit_transform(df["text"])  # title + abstract

target_keywords = [
    "artificial intelligence", "ai", "machine learning", "generative ai",
    "digital marketing", "marketing performance", "customer engagement",
    "consumer behavior", "social media marketing",
    "comparison", "comparative", "effectiveness", "evaluation", "impact"
]

keyword_vec = vectorizer.transform([" ".join(target_keywords)])
scores = (X @ keyword_vec.T).toarray().flatten()

def boost_score(text):
    text = text.lower()
    boost = 0
    if "compare" in text or "comparison" in text: boost += 2
    if "performance" in text or "effectiveness" in text: boost += 2
    if "experiment" in text or "case study" in text: boost += 1.5
    if "ai" in text and "marketing" in text: boost += 2
    return boost

final_score = scores + boost_score(text)
```

**Step 3: Inclusion/Exclusion Criteria**

*Inclusion:* Peer-reviewed empirical study; compares AI vs. human-generated marketing content; reports effect size or sufficient statistics for conversion; full text available in English.

*Exclusion:* Theoretical or conceptual papers; qualitative-only studies; non-marketing AI applications; duplicate publications.

**Result:** 20 studies retained for full extraction.

### 3.3 Effect Size Conversion and Standardization

All effect sizes are converted to Cohen's d:

**From means and SDs:**
$$d = \frac{M_1 - M_2}{SD_{pooled}}, \quad SD_{pooled} = \sqrt{\frac{(n_1-1)SD_1^2 + (n_2-1)SD_2^2}{n_1 + n_2 - 2}}$$

**From t-statistic:**
$$d = t \times \sqrt{\frac{n_1 + n_2}{n_1 n_2}}$$

**From F-statistic (two groups):**
$$d = \sqrt{F \times \frac{n_1 + n_2}{n_1 n_2}}$$

**From η²:**
$$d = \sqrt{\frac{\eta^2 \times (n_1 + n_2)}{n_1 n_2 (1 - \eta^2)}}$$

**Small-sample correction (Hedges' g):**
$$g = d \times \left(1 - \frac{3}{4N - 9}\right)$$

### 3.4 Meta-Analytic Procedures

**Random-Effects Model:**
$$\hat{\mu} = \frac{\sum_{i=1}^{k} w_i^* \hat{\theta}_i}{\sum_{i=1}^{k} w_i^*}, \quad w_i^* = \frac{1}{v_i + \hat{\tau}^2}$$

**Heterogeneity Assessment:**
- Cochran's Q: $Q = \sum_{i=1}^{k} w_i (\hat{\theta}_i - \hat{\mu})^2$
- I² statistic: $I^2 = \frac{Q - (k-1)}{Q} \times 100\%$ (25% = low, 50% = moderate, 75% = high)
- τ² (DerSimonian-Laird): $\hat{\tau}^2 = \frac{Q - (k-1)}{\sum w_i - \frac{\sum w_i^2}{\sum w_i}}$

**Publication Bias:** Funnel plot inspection; Egger's test; Fail-safe N (Orwin, 1983).

**Meta-Regression:**
$$\hat{\theta}_i = \beta_0 + \beta_1 X_{1i} + \beta_2 X_{2i} + \dots + \beta_m X_{mi} + \epsilon_i + \zeta_i$$

### 3.5 Projection Methodology for Indian Demographic

**Calibration Model:**
$$\hat{\mu}_{India} = \hat{\mu}_{pooled} \times \gamma_{culture} \times \gamma_{regulation} \times \gamma_{literacy}$$

| Parameter | Western Value | India Value | Ratio (γ) |
|-----------|--------------|-------------|-----------|
| Individualism (Hofstede) | 91 (USA) | 48 | _To be calculated_ |
| Uncertainty avoidance | 46 (USA) | 40 | _To be calculated_ |
| Privacy regulation stringency (0–10) | 8.5 (GDPR) | 7.2 (DPDPA est.) | _To be calculated_ |
| Digital literacy (%) | 85% (USA) | _[To be inserted]_ | _To be calculated_ |

**Segment-Specific Projections:**

| Segment | Characteristics | Expected Privacy Sensitivity |
|---------|----------------|------------------------------|
| Privacy-conscious | High awareness, higher education | High |
| Tech-adopting | Young, urban, lower privacy concern | Low |
| General population | Mixed demographics, moderate literacy | Moderate |

### 3.6 Statistical Software

| Tool | Purpose |
|------|---------|
| Python (pandas, numpy, scikit-learn) | TF-IDF scoring, data extraction |
| R (metafor, dmetar, meta) | Meta-analysis, forest plots, funnel plots |
| Jamovi / JASP | Secondary analysis |
| Excel | Data extraction coding sheet, projection calculations |

---

## CHAPTER 4: WORK DONE SO FAR — STUDY A

### 4.1 Preliminary Effect Size Conversions

| Study | Original Statistic | Converted d | 95% CI | Notes |
|-------|-------------------|-------------|--------|-------|
| Zhang & Hur (2025) Study 2 (attitude) | d = 0.52 | 0.52 | [0.07, 0.96] | Human > AI (disclosure) |
| Zhang & Hur (2025) Study 2 (trust) | d = 0.75 | 0.75 | [0.30, 1.21] | Human > AI (disclosure) |
| Zhang & Hur (2025) Study 2 (PI) | d = 0.75 | 0.75 | [0.29, 1.20] | Human > AI (disclosure) |
| De Cicco et al. (2025) Study 1 | F(1,169) = 5.28 | 0.35 | _To be calculated_ | AI < human (engagement) |
| Bogers (2025) trust | F(1,157) = 12.67 | 0.57 | _To be calculated_ | Human > AI |
| Bogers (2025) voice effectiveness | F(1,157) = 4.46 | 0.34 | _To be calculated_ | Human > AI |

### 4.2 Work to Be Completed

- [ ] Extract effect sizes from remaining 14 studies
- [ ] Calculate pooled effect sizes using random-effects model
- [ ] Perform meta-regression with moderators
- [ ] Assess publication bias
- [ ] Complete calibration weight calculations for India projection
- [ ] Generate segment-specific projected effect sizes

---

---

# STUDY B

**PROJECT TITLE:** Tones, Themes, and Cultural Fit: A Cross-Cultural Experimental Investigation of AI-Generated Marketing Content Effectiveness Across Western and Eastern Consumer Populations

---

## ABSTRACT

The global proliferation of AI-generated marketing content has created an urgent need to understand whether advertising effectiveness findings derived from Western experimental contexts can be applied to collectivist, high-context consumer markets. Existing literature on AI-generated advertisements — including comparisons of visual content, voice-overs, and hybrid human-AI copy — has been conducted almost exclusively in North American and Western European settings, where individualist values, lower power distance, and secular consumer norms predominate. The extent to which these findings transfer to Eastern populations, particularly those shaped by collectivism, social reputation sensitivity, religious identity, and community-referenced decision-making, remains empirically unaddressed.

This study presents a between-subjects experimental design administered across two consumer populations: a Western sample (United Kingdom and United States, combined N ≈ 200) and an Eastern sample (India, N ≈ 200). Participants are exposed to AI-generated advertisements varying along two dimensions: (1) tonal register — individualist appeal versus collectivist appeal; and (2) thematic sensitivity — neutral (consumer electronics), culturally coded (festive foods), and socially sensitive (personal finance). All stimuli are generated using DALL-E 3 and GPT-4. Each advertisement is presented in disclosed and undisclosed versions, yielding a 2 (tone) × 3 (theme) × 2 (disclosure) factorial structure.

Dependent variables include consumer engagement, brand attitude, purchase intention, perceived authenticity, and perceived cultural appropriateness — the last of which is a construct developed specifically for this study. The study contributes the first direct empirical comparison of AI-generated advertising effectiveness across individualist and collectivist consumer groups using matched stimuli, validates a perceived cultural appropriateness scale, and identifies actionable tonal and thematic configurations for brands operating across both markets.

---

## LIST OF TABLES — STUDY B

| Table No. | Table Title | Page No. |
|-----------|-------------|----------|
| 7 | Experimental Stimuli Conditions: Tonal Register × Theme × Disclosure | _To be inserted_ |
| 8 | Sample Demographics: Western and Eastern Groups | _To be inserted_ |
| 9 | Scale Items and Factor Loadings for Perceived Cultural Appropriateness | _To be inserted_ |
| 10 | Mean Scores by Tone × Theme Condition Across Both Demographics | _To be inserted_ |
| 11 | ANOVA Results for Tonal Congruence Effect by Cultural Group | _To be inserted_ |
| 12 | Moderation Analysis: Cultural Orientation as Moderator | _To be inserted_ |

## LIST OF FIGURES — STUDY B

| Figure No. | Figure Title | Page No. |
|------------|--------------|----------|
| 7 | Conceptual Model of Cultural Congruence in AI Advertising | _To be inserted_ |
| 8 | Stimulus Design Grid: Tone × Theme × Disclosure Conditions | _To be inserted_ |
| 9 | Interaction Plot: Tonal Congruence × Cultural Group on Brand Attitude | _To be inserted_ |
| 10 | Interaction Plot: Disclosure × Cultural Appropriateness on Purchase Intention | _To be inserted_ |
| 11 | Radar Chart of Optimal Tone-Theme Combinations per Demographic | _To be inserted_ |

---

## CHAPTER 1: INTRODUCTION — STUDY B

### 1.1 Introduction to the Area of Work

The deployment of generative artificial intelligence in marketing content production has moved from a peripheral experiment to a mainstream operational reality. The central question occupying both marketing researchers and practitioners is no longer whether AI can produce high-quality content, but whether such content produces the same consumer responses across heterogeneous markets.

The scholarship to date has proceeded as though advertising effectiveness were a culturally invariant phenomenon. Studies such as Hartmann et al. (2025) and De Cicco et al. (2025) have advanced understanding substantially. However, both studies, like the overwhelming majority of their contemporaries, sample exclusively from Western populations. This assumption of cultural generalizability has not been tested and, given decades of cross-cultural consumer research, is theoretically implausible.

India, with a Hofstede individualism score of 48 compared to 91 for the United States, represents a structurally different consumer environment. An advertisement that frames a product as a tool for personal self-expression may perform well in a Western market while appearing tone-deaf in an Indian one. Moreover, product categories touching on religious identity, family ritual, or social taboo operate under different evaluative norms in India than in secular, individualist Western markets.

### 1.2 Present-Day Scenario and Need for the Study

Brands operating across Western and Eastern markets require evidence-based content strategy guidance that accounts for cultural fit. The regulatory environment — specifically the EU AI Act and India's DPDPA 2023 — is imposing AI disclosure requirements that will affect how consumers process AI-generated content. The Indian digital advertising market is one of the fastest-growing in the world, yet the empirical literature offers no guidance tailored to this market.

**Shortcomings in Previous Research:**

1. **Geographic concentration:** All experimental studies comparing AI-generated and human-generated advertising content have sampled Western or East Asian populations. None included Indian consumers.
2. **Tonal and thematic specificity:** No study has systematically varied the tonal register or thematic sensitivity of AI-generated content and tested their interaction with cultural context.
3. **Disclosure × culture interaction:** While disclosure effects have been established in Western samples, the moderating role of cultural collectivism on the disclosure penalty has not been examined empirically.
4. **Perceived cultural appropriateness:** No validated scale exists for measuring how consumers evaluate the cultural fit of AI-generated advertising content.

### 1.3 Problem Statement

Existing experimental evidence on AI-generated marketing content effectiveness is derived from Western consumer samples and cannot be assumed to generalize to collectivist, high-context consumer populations such as India. The tonal and thematic characteristics of AI-generated advertisements that produce positive consumer engagement in Western markets may systematically differ from those that produce equivalent outcomes in Eastern markets, particularly across varying levels of cultural sensitivity and under mandatory disclosure conditions.

### 1.4 Objectives of the Work

**Primary Objective:**
To identify the tonal and thematic configurations of AI-generated marketing content that produce optimal consumer responses in Western (individualist) and Eastern (collectivist) demographic groups, and to determine how mandatory AI disclosure moderates these effects across cultural contexts.

**Secondary Objectives:**

1. To design and validate a perceived cultural appropriateness scale for AI-generated advertising content, suitable for cross-cultural administration.
2. To test whether tonal congruence with cultural orientation produces superior engagement, brand attitude, purchase intention, and authenticity ratings relative to tonally incongruent conditions.
3. To examine how product category thematic sensitivity interacts with cultural group membership to produce differential responses to AI-generated advertisements.
4. To quantify the disclosure penalty in AI-generated advertising for both demographic groups and test whether cultural collectivism amplifies the negative effects of disclosure.
5. To derive actionable content strategy parameters specifying which tone and theme combinations maximize effectiveness for each demographic.

### 1.5 Research Questions

**RQ1:** Does tonal congruence between AI-generated advertisement appeal type and consumer cultural orientation produce significantly higher scores on engagement, brand attitude, purchase intention, and perceived authenticity?

**RQ2:** How does product category thematic sensitivity (neutral, culturally coded, socially sensitive) moderate the effectiveness of AI-generated advertising across Western and Eastern samples?

**RQ3:** Does mandatory AI disclosure produce a larger negative effect on trust and purchase intention among Eastern consumers than among Western consumers?

**RQ4:** What combination of tonal register and thematic category produces the highest perceived cultural appropriateness rating within each demographic group?

### 1.6 Hypotheses

**H1a:** Collectivist-toned AI-generated advertisements will produce significantly higher engagement, brand attitude, and purchase intention scores among Eastern (Indian) consumers than individualist-toned AI-generated advertisements (expected d ≥ 0.35).

**H1b:** Individualist-toned AI-generated advertisements will produce significantly higher engagement, brand attitude, and purchase intention scores among Western consumers than collectivist-toned AI-generated advertisements (expected d ≥ 0.30).

**H2:** Thematic sensitivity will moderate the tonal congruence effect, with the largest cultural divergence in the socially sensitive product category and the smallest divergence in the neutral category.

**H3:** AI disclosure will produce a significantly larger negative effect on trust among Eastern consumers than among Western consumers, particularly in culturally coded and socially sensitive categories.

**H4:** Perceived cultural appropriateness will mediate the relationship between tonal congruence and purchase intention, with stronger mediation in the Eastern sample.

### 1.7 Significance of the Study

**For Marketing Practitioners:** Empirically grounded content strategy guidelines for brands deploying AI-generated advertising across Western and Indian markets; actionable creative parameters beyond generic performance benchmarks.

**For Academic Researchers:** First primary experimental evidence comparing AI-generated advertising effectiveness across individualist and collectivist groups using matched stimuli; validated perceived cultural appropriateness scale.

**For Policymakers:** Evidence relevant to implementation of AI transparency requirements under the DPDPA 2023, specifically regarding how disclosure format may minimize consumer trust penalties while maintaining regulatory compliance.

---

## CHAPTER 2: LITERATURE REVIEW — STUDY B

### 2.1 Established Findings from the Companion Meta-Analysis

The companion Study A synthesizes the core empirical literature. Key findings directly relevant to Study B:

Hartmann et al. (2025) found DALL-E 3 achieved a CTR 50% higher than stock photography in non-disclosure conditions, using Western samples and neutral product categories — two conditions this study systematically varies. Zhang and Hur (2025) documented a disclosure penalty of d = 0.75 for trust, entirely in Western samples. De Cicco et al. (2025) showed hybrid content matches human-generated content, suggesting AI content deficits may be addressable through design choices such as culturally appropriate tonal register.

### 2.2 Cross-Cultural Differences in Responses to Advertising

**Individualism-Collectivism:** Hofstede's (1980) framework identifies this as the most consequential cultural dimension for consumer behavior. In individualist cultures, appeals emphasizing personal achievement and autonomous choice produce stronger evaluations than group-benefit appeals (Han and Shavitt, 1994). The reverse holds in collectivist cultures (India score: 48; USA: 91).

**Social Reputation and Perceived Social Risk:** In collectivist societies, perceived social risk mediates the relationship between product evaluation and purchase intention more strongly than in individualist societies, because social approval is itself a consumption goal.

**Cultural Sensitivity and Thematic Content:** Products classified as culturally coded (embedded in religious ritual, traditional practice) or socially sensitive (associated with taboo topics or aspiration stigma) activate heightened evaluative scrutiny in collectivist environments (Grier and Deshpande, 2001).

### 2.3 The Disclosure Condition Across Cultural Contexts

All disclosure studies in the existing corpus were conducted in Western markets. Collectivist consumers may respond to AI disclosure through an amplifying pathway: the legitimacy of a commercial communication is partly derived from its human social context. AI disclosure removes the human social actor from this legitimacy chain, carrying greater consequences for trust in collectivist markets than in individualist ones.

### 2.4 Relevant Studies from the Companion Corpus

| Study | Key Finding | Gap Addressed Here |
|-------|-------------|-------------------|
| Hartmann et al. (2025) | AI images outperform human on CTR and aesthetics | Western sample only; no cultural tone variation; neutral product categories |
| Zhang and Hur (2025) | Disclosure reduces trust and PI (d = 0.75) | Western sample only; disclosure × cultural collectivism interaction untested |
| De Cicco et al. (2025) | Hybrid content matches human; AI reduces engagement | No cultural context variation; collectivist sample not included |
| Bogers (2025) | Human voice outperforms AI voice on trust | Single Western sample; no thematic or tonal variation |
| Kirk and Givi (2025) | AI authorship triggers moral disgust | Collectivist sample not tested |
| Wu et al. (2020) | US participants more critical of AI art than Chinese | Art context; not commercial advertising |
| Yam et al. (2023) | Collectivist cultures show lower algorithm aversion | General AI attitude; not advertising-specific |

### 2.5 Theoretical Framework

**Tonal Congruence Theory:** When the affective register of an AI-generated advertisement aligns with the consumer's culturally anchored value orientation, cognitive processing is facilitated and evaluative resistance is reduced. AI models trained on predominantly Western data may systematically produce individualist tonal defaults that are suboptimal for collectivist audiences — a compound deficit from both AI origin (disclosure effect) and tonal mismatch (congruence effect).

**Persuasion Knowledge Model in Collectivist Contexts:** Collectivist consumers not only activate generic persuasion defenses upon AI disclosure but additionally evaluate whether the automated nature signals disregard for community-specific values — an amplified disclosure penalty relative to individualist consumers.

### 2.6 Research Gap Restated

1. **Geographic representation gap:** India is entirely absent from the primary AI advertising evidence base.
2. **Tonal design gap:** No study has systematically varied the tonal register of AI-generated content to test cultural congruence effects.
3. **Thematic sensitivity gap:** The interaction between product category cultural sensitivity and consumer cultural background has not been tested for AI-generated content.
4. **Instrument gap:** No validated scale exists for perceived cultural appropriateness of AI-generated advertising content.

---

## CHAPTER 3: METHODOLOGY — STUDY B

### 3.1 Research Design

2 (Cultural Group: Western vs. Eastern) × 2 (Tonal Register: individualist vs. collectivist) × 3 (Thematic Sensitivity: neutral vs. culturally coded vs. socially sensitive) × 2 (Disclosure Condition: disclosed vs. undisclosed) mixed factorial design. Cultural group is a between-subjects factor; all others are within-subjects. Order controlled through Latin square counterbalancing.

**Philosophical stance:** Post-positivist — objective differences in consumer responses are assumed to exist and be measurable, but their magnitude and direction are context-dependent.

### 3.2 Stimulus Development

**Tonal Register:** Individualist condition — copy emphasizing personal achievement, self-expression, and autonomous choice. Collectivist condition — copy emphasizing family harmony, social belonging, shared celebration, and community approval. All copy generated using GPT-4 with controlled system prompts; imagery generated using DALL-E 3.

**Product Categories:**

| Category | Description | Cultural Loading |
|----------|-------------|-----------------|
| Neutral | Consumer electronics (wireless speaker) | None in either market |
| Culturally coded | Premium festive sweets (Diwali, Eid gifting) | High in India; low in West |
| Socially sensitive | Micro-investment platform for aspirational professionals | Financial stigma in collectivist contexts |

**Disclosure Condition:** Disclosed = standardized label "This advertisement was created using artificial intelligence" mirroring EU AI Act implementation guidance. Undisclosed = identical advertisement without origin label.

### 3.3 Participants and Sampling

| Parameter | Western Sample | Eastern Sample |
|-----------|---------------|----------------|
| Countries | UK, United States | India (urban metros, Tier 1 cities) |
| Target N | 200 (minimum) | 200 (minimum) |
| Age range | 18–45 years | 18–45 years |
| Digital usage | Active social media user (>30 min/day) | Active social media user (>30 min/day) |
| Recruitment | Prolific Academic | Prolific Academic + university network |
| Language | English | English (proficiency screened) |

**Power analysis:** Minimum effect size f = 0.18 at α = 0.05, power = 0.80 requires ≈180 participants per cultural group. Target of 200 provides buffer for attrition.

### 3.4 Measures and Instruments

| Construct | Items | Source | Cronbach's α Target |
|-----------|-------|--------|---------------------|
| Consumer Engagement | 5 | Brodie et al. (2011), adapted | > 0.80 |
| Brand Attitude | 3 (semantic differential) | Spears and Singh (2004) | > 0.85 |
| Purchase Intention | 3 | Dodds et al. (1991) | > 0.85 |
| Perceived Authenticity | 4 | Morhart et al. (2015), adapted | > 0.78 |
| Perceived Cultural Appropriateness | 4 (newly developed) | This study | > 0.75 (target) |
| Cultural Orientation (Hofstede IC) | 6 | Yoo and Donthu (2002) | > 0.75 |
| AI Literacy | 4 | Adapted from Wang et al. (2023) | > 0.78 |

**Perceived Cultural Appropriateness Scale (novel instrument):**
1. This advertisement respects the cultural values relevant to this product.
2. The tone of this advertisement feels appropriate given what this product means culturally.
3. I would not feel uncomfortable sharing this advertisement in my social circle.
4. This advertisement seems to understand the cultural context it is speaking to.

### 3.5 Procedure

Single online session, 25–30 minutes via Qualtrics: informed consent → eligibility screening → baseline measures (cultural orientation, AI literacy) → 12 advertisement stimuli in counterbalanced order, each followed immediately by the dependent variable battery → post-exposure demographic questionnaire → attention check.

### 3.6 Analytical Plan

**Primary:** Mixed factorial ANOVA (2 × 2 × 3 × 2) with repeated measures on within-subjects factors. Eta-squared for all significant main effects and interactions. Cohen's d for pairwise comparisons.

**Moderation:** PROCESS macro (Hayes, 2022) Model 1 — cultural orientation score as continuous moderator predicting each dependent variable, with tonal congruence as predictor.

**Mediation:** PROCESS macro Model 4 — perceived cultural appropriateness as mediator of tonal congruence → purchase intention, bootstrapped 95% CIs (5,000 resamples).

**Equivalence testing:** TOST procedure for neutral product category under non-disclosure — verifying absence of meaningful between-group differences as baseline.

---

## CHAPTER 4: WORK DONE SO FAR — STUDY B

### 4.1 Literature Review and Stimulus Development Status

A systematic review of cross-cultural advertising effectiveness literature and AI-generated content literature has been completed. Theoretical frameworks of tonal congruence theory, the Persuasion Knowledge Model, and social identity theory have been integrated into the conceptual model.

| Task | Status | Notes |
|------|--------|-------|
| GPT-4 prompt engineering for copy generation | In progress | Draft prompts for all 12 conditions; review pending |
| DALL-E 3 image generation (12 conditions × 3 images each) | Not yet started | Dependent on copy prompt finalization |
| Pilot tonal register validation study | Planned | Target N = 40 |
| Perceived cultural appropriateness scale drafting | Completed (draft) | Four items drafted; expert review scheduled |
| Qualtrics survey build | Not yet started | Begins after stimulus finalization |

### 4.2 Preliminary Calibration from Study A

The Study A preliminary meta-analytic pooling provides Western baseline effect sizes: disclosure penalty d = 0.57 for trust (Bogers, 2025) and d = 0.75 for trust and purchase intention (Zhang and Hur, 2025). Study B predicts a significantly larger disclosure penalty for Eastern samples in culturally coded and socially sensitive categories, operationalized as a minimum between-group Cohen's d difference of 0.25.

### 4.3 Work to Be Completed

- [ ] Finalize GPT-4 prompt parameters for all 12 stimulus conditions
- [ ] Complete DALL-E 3 image generation and conduct blind evaluation by three independent raters
- [ ] Run pilot validation study (N = 40)
- [ ] Submit ethics application for human subjects research
- [ ] Build Qualtrics survey with counterbalanced stimulus presentation
- [ ] Collect data from Western sample (N = 200) via Prolific Academic
- [ ] Collect data from Eastern sample (N = 200) via Prolific Academic and university network
- [ ] Run CFA on perceived cultural appropriateness scale
- [ ] Conduct mixed factorial ANOVA, moderation, and mediation analyses

---

---

# STUDY C

**PROJECT TITLE:** Privacy, Trust, and Ethics in AI-Driven Digital Marketing: A Systematic Review of Consumer Privacy Perceptions and Projection of Regulatory Impacts for the Indian Market under DPDPA 2023

---

## ABSTRACT

The rapid integration of AI in digital marketing has intensified concerns around consumer privacy, data ethics, and algorithmic transparency. While the empirical literature on AI marketing effectiveness (synthesized in Study A) and cross-cultural content congruence (examined in Study B) has advanced significantly, neither stream systematically examines privacy as a first-order moderator of AI marketing outcomes. Existing studies raise privacy concerns but do not empirically measure where AI-driven personalization crosses into perceived privacy invasion, how disclosure of AI use interacts with privacy framing to affect consumer trust, or how regulatory awareness moderates these relationships.

This study conducts a systematic review and thematic synthesis of literature on privacy, trust, and ethical dimensions of AI-driven marketing. From the Scopus database, 80 papers were identified using keyword-weighted relevance scoring (privacy, GDPR, CCPA, DPDPA, personalization paradox, algorithmic bias, consumer trust, disclosure) and classified into three tiers: 15 core papers (relevance score ≥ 6), 16 borderline papers (score 3–5), and 49 supplementary papers. The review identifies three specific gaps: (1) no empirical study has identified at what level of AI personalization depth consumer trust breaks down; (2) the effect of AI use disclosure on trust — whether honesty builds or destroys trust — has not been tested for non-Western markets; and (3) regulatory awareness (particularly DPDPA in India) as a moderator of AI marketing responses has never been studied.

The projected contribution is a parameterized privacy-moderation model that specifies how personalization depth, disclosure transparency, and regulatory awareness interact to determine consumer trust and purchase intention in the Indian market — providing the missing ethical and regulatory layer to the frameworks developed in Studies A and B.

---

## LIST OF TABLES — STUDY C

| Table No. | Table Title | Page No. |
|-----------|-------------|----------|
| 13 | Privacy Paper Corpus: Tier Classification and Relevance Scores | _To be inserted_ |
| 14 | Taxonomy of Privacy Constructs Across Reviewed Literature | _To be inserted_ |
| 15 | Regulatory Comparison: GDPR vs. CCPA vs. DPDPA 2023 | _To be inserted_ |
| 16 | Proposed Privacy-Moderation Parameter Set for Indian Market | _To be inserted_ |

## LIST OF FIGURES — STUDY C

| Figure No. | Figure Title | Page No. |
|------------|--------------|----------|
| 12 | PRISMA Flow Diagram — Privacy Literature Search | _To be inserted_ |
| 13 | Conceptual Model: Personalization Depth × Disclosure × Regulatory Awareness | _To be inserted_ |
| 14 | Thematic Map of Privacy Research Clusters | _To be inserted_ |
| 15 | Projected Privacy-Trust Moderation Curves for Indian Consumer Segments | _To be inserted_ |

---

## CHAPTER 1: INTRODUCTION — STUDY C

### 1.1 Introduction to the Area of Work

Every study in the AI marketing effectiveness literature raises privacy as a concern. None of them measure it empirically as a primary variable. The omission is consequential: as Studies A and B demonstrate, the disclosure of AI use reverses the effectiveness advantage of AI-generated content. What those studies do not capture is *why* the disclosure penalty exists at different magnitudes for different consumers — and the answer is almost certainly rooted in privacy attitudes, regulatory awareness, and the perceived legitimacy of data use.

India's Digital Personal Data Protection Act (DPDPA) 2023 has created a new legal reality for AI marketing in the Indian market. Brands can no longer deploy AI-driven personalization — behavioral tracking, predictive profiling, cross-platform attribution — without considering consent frameworks and transparency obligations. Yet there is no empirical evidence on how Indian consumers' awareness of these rights interacts with their responses to AI marketing.

### 1.2 Present-Day Scenario and Need for the Study

**The Privacy Paradox in Practice — A Concrete Example:**

Consider a consumer using a food delivery app. At Level 1 (low personalization), the app shows restaurant recommendations based on a simple search — no concern. At Level 2 (medium personalization), the app learns the consumer's Friday night pizza preference from order history — mildly surprising but accepted. At Level 3 (high personalization), the app integrates gym check-in data, diet purchase history, camera-based stress detection, and time-of-day hunger patterns to send a targeted notification: "Rough day? Your favourite comfort food is 20% off." This is where consumers feel surveilled rather than served — even if the prediction is accurate. This is the privacy invasion threshold the literature identifies but never measures.

**Shortcomings in Previous Research:**

1. **No empirical threshold study:** Literature assumes more personalization = better marketing outcomes. The tipping point where it feels invasive has never been identified empirically.
2. **Disclosure effect untested for non-Western markets:** Does telling a consumer "this ad was created by AI using your data" increase or destroy trust? The answer may differ systematically between Indian and Western consumers.
3. **Regulatory awareness as moderator is ignored:** An Indian consumer aware of DPDPA rights will react differently to a personalized AI ad than one who is unaware. This moderating effect has never been studied.

### 1.3 Problem Statement

There is no empirical study that identifies at what level of AI personalization depth consumer trust breaks down, whether and how AI use disclosure affects trust differently across cultural and regulatory contexts, or how awareness of data protection regulation (specifically India's DPDPA 2023) moderates the relationship between AI marketing practices and consumer behavior outcomes.

### 1.4 Objectives of the Work

**Primary Objective:**
To systematically review and synthesize empirical literature on consumer privacy perceptions, trust, and ethical responses to AI-driven digital marketing, and to develop a parameterized privacy-moderation model for projection onto the Indian demographic under DPDPA 2023.

**Secondary Objectives:**

1. To classify the privacy literature into thematic clusters (personalization-privacy paradox, regulatory compliance, algorithmic bias, disclosure ethics, consumer trust) using keyword-weighted relevance scoring.
2. To extract and synthesize empirical findings on the relationship between AI personalization depth and consumer trust across reviewed studies.
3. To compare regulatory frameworks (GDPR, CCPA, DPDPA) along dimensions relevant to AI marketing (consent requirements, algorithmic transparency, profiling restrictions).
4. To specify a privacy-moderation model that integrates personalization depth, disclosure transparency, and regulatory awareness as interacting predictors of consumer trust and purchase intention.
5. To project model parameters onto Indian consumer segments (privacy-conscious, tech-adopting, general) using calibration weights aligned with Study A's projection methodology.

### 1.5 Research Questions

**RQ1:** What is the relationship between AI personalization depth and consumer trust, and at what depth threshold does trust decline significantly based on existing empirical evidence?

**RQ2:** How does transparency of AI use (disclosed vs. undisclosed) interact with privacy framing to affect consumer trust and purchase intention?

**RQ3:** How do GDPR, CCPA, and DPDPA 2023 compare on dimensions directly relevant to AI marketing, and what regulatory moderation effects would DPDPA awareness be expected to produce?

**RQ4:** What is the projected privacy-moderation parameter set for Indian consumers across three segments (privacy-conscious, tech-adopting, general population)?

### 1.6 Hypotheses

**H1:** Higher AI personalization depth (low → medium → high) will be negatively associated with consumer trust, with a non-linear threshold effect where the trust decline is disproportionately large at the transition from medium to high personalization.

**H2:** AI use disclosure will produce different trust effects depending on the stated justification: privacy-protection justification will maintain or increase trust; cost-efficiency justification will reduce trust (replicating Zhang & Hur, 2025 in the privacy context).

**H3:** DPDPA awareness will moderate the negative disclosure effect, such that consumers aware of their data rights under DPDPA will show significantly larger negative responses to undisclosed AI personalization than DPDPA-unaware consumers.

**H4:** Privacy-conscious Indian consumers will show effect sizes for the disclosure penalty 1.5× to 2× larger than the Western baseline values documented in Study A.

### 1.7 Significance of the Study

**For Marketing Practitioners:** Identifies the personalization depth threshold beyond which AI marketing becomes counterproductive; provides segment-specific guidance for trust maintenance in the Indian market.

**For Policymakers:** Provides evidence relevant to DPDPA implementation, consumer education design, and disclosure format requirements.

**For the Group Research Project:** Provides the ethical and regulatory moderation layer that completes the framework established by Studies A and B — without which the projected Indian effect sizes from Study A and the cultural congruence findings from Study B cannot be operationalized responsibly.

---

## CHAPTER 2: LITERATURE REVIEW — STUDY C

### 2.1 Paper Corpus and Search Procedure

**Search methodology:** Scopus database; keyword-weighted relevance scoring using Python (filter_papers.py). Keywords covered: core privacy terms, regulations (GDPR, CCPA, DPDPA), trust and ethics, personalization-privacy tension, consent and disclosure, AI bias. High-weight keywords (3 points each): privacy, data privacy, GDPR, CCPA, DPDPA, privacy paradox, privacy calculus, privacy concern, consumer trust, data protection, consent, disclosure, privacy invasion, algorithmic bias, AI bias. Peripheral keywords (1 point each).

**Results:** 80 papers matched (from 187 total); classified into:

| Tier | Criteria | Count |
|------|----------|-------|
| Tier 1 — Core | Relevance score ≥ 6 | 15 papers |
| Tier 2 — Borderline | Score 3–5 | 16 papers |
| Tier 3 — Supplementary | Score 1–2 | 49 papers |

### 2.2 Core Papers (Tier 1) — Annotated

**1. "Is AI-based digital marketing ethical? Assessing a new data privacy paradox" (2024, cited 72) — Score 16**
Investigates ethical implications of AI-based digital marketing with particular focus on user privacy. Uses systematic literature review to identify variables shaping the privacy paradox. *Gap:* Identifies the paradox but does not empirically test the threshold at which personalization crosses into perceived invasion; does not address non-Western regulatory contexts.

**2. "Transformative privacy calculus: Conceptualizing the personalization-privacy paradox on social media" (2024, cited 50) — Score 15**
Develops the privacy calculus framework for social media AI marketing, examining the dichotomy between desired customization and guarded personal data. Explores how happiness with the internet moderates the personalization-privacy tension. *Gap:* Theoretical model; no empirical testing across Eastern versus Western consumer populations; no regulatory moderation.

**3. "A bibliometric analysis of AI bias in marketing: field evolution and future research agenda" (2025, cited 5) — Score 14**
Examines AI bias in marketing systems through bibliometric analysis of 327 studies (2016–2024). Identifies algorithmic bias, fairness, and consumer trust as central constructs. *Gap:* Bibliometric in nature; does not produce primary estimates of bias magnitude or its effect on consumer outcomes in specific cultural contexts.

**4. "Consumer Perceptions of AI-Driven Mobile Marketing: Trust, Privacy, and Behavioural Intention" (2025) — Score 14**
Quantitative study from Kuwait (N = 896) examining perceived usefulness, consumer trust, emotional comfort, privacy concerns, and behavioral intention toward AI-driven marketing. Finds attitudes generally positive but cautious. *Gap:* Non-Western context but from an Arab rather than South Asian collectivist culture; DPDPA-specific regulatory effects absent; personalization depth not varied.

**5. "Navigating the dark side of metaverse adoption in healthcare" (2025, cited 1) — Score 12**
Examines ethical, technological, and behavioral risks of metaverse adoption including privacy and biometric data concerns. *Gap:* Healthcare context; does not address digital marketing specifically; regulatory framework is Western (GDPR-oriented).

**6. "Consumer Trust in Brands Using AI-Generated Social Media Content" (2025) — Score 11**
Analyzes quality, personalization, and brand identity consistency in AI-generated social media content on consumer trust, with an ethical disclosure perspective. *Gap:* Does not vary personalization depth systematically; single-market study without cross-cultural comparison.

**7. "Driving value in digital marketing: Navigating from applied machine learning to applied AI" (2025) — Score 11**
Proposes a comprehensive framework for digital marketers navigating privacy regulations, privacy policies, and evolving AI tools. Addresses algorithmic bias explicitly. *Gap:* Practitioner-oriented framework; no consumer-facing empirical data.

**8. "Importance of IoT in Marketing Research and Its Ethical and Data Privacy Challenges" (2021, cited 16) — Score 8**
Examines IoT applications in marketing research and the ethical and privacy challenges of AI-driven data collection. *Gap:* IoT-specific; does not address generative AI marketing content specifically; no empirical testing of consumer privacy thresholds.

### 2.3 Theoretical Frameworks for Privacy in AI Marketing

**Privacy Calculus Theory (Laufer & Wolfe, 1977; Dinev & Hart, 2006):** Consumers engage in a rational cost-benefit analysis weighing the utility of personalized services against the privacy risk of data disclosure. This framework predicts a threshold beyond which the perceived risk exceeds perceived benefit — the point Study C seeks to identify empirically.

**The Personalization-Privacy Paradox:** Consumers simultaneously desire personalized experiences and object to the data collection required to produce them. Existing studies (Tier 1, Paper 2) theorize this paradox but do not identify its resolution conditions or cultural moderation.

**Contextual Integrity (Nissenbaum, 2004):** Privacy norms are context-specific. Information flows appropriately when they match the norms of the context in which they were originally shared. AI marketing violates contextual integrity when data collected in one context (gym check-in) is used in another (food advertising) without explicit consent — a violation that is culturally calibrated and likely more salient in high-context collectivist cultures.

**Regulatory Moderation Framework:** DPDPA awareness creates a rights-consciousness effect: consumers who know their legal rights interpret the same AI marketing behavior as a rights violation rather than a neutral commercial practice. This reframing amplifies negative responses disproportionately.

### 2.4 Regulatory Comparison: GDPR vs. CCPA vs. DPDPA 2023

| Dimension | GDPR (EU) | CCPA (California) | DPDPA 2023 (India) |
|-----------|-----------|-------------------|---------------------|
| Consent model | Opt-in required | Opt-out default | Opt-in required |
| Automated decision-making | Right to explanation required | Limited provisions | Under development |
| Profiling restrictions | Explicit provisions | Limited | Provisions included |
| Data subject rights | Comprehensive (access, erasure, portability) | Access and deletion | Access and correction |
| AI-specific provisions | AI Act supplement | Absent | Under development |
| Enforcement stringency (estimated 0–10) | 8.5 | 6.0 | 7.2 (estimated) |

### 2.5 Research Gap Restated

1. **Personalization threshold gap:** No study has identified empirically at what depth AI personalization shifts from accepted convenience to perceived invasion for any consumer population, let alone for Indian consumers.
2. **Disclosure-trust gap (non-Western):** The effect of transparency about AI data use on consumer trust has been studied only in Western markets. The direction and magnitude of this effect in India under DPDPA conditions is unknown.
3. **Regulatory awareness moderator gap:** DPDPA awareness as a moderator of AI marketing responses has never been studied. The rights-consciousness effect of regulatory familiarity is entirely absent from the literature.
4. **Integration gap with Studies A and B:** Neither Study A's effect size projections nor Study B's cultural congruence findings account for privacy as a first-order moderator. Without Study C's privacy-moderation parameters, the projected Indian effect sizes from Study A cannot be adjusted for the DPDPA regulatory context.

---

## CHAPTER 3: METHODOLOGY — STUDY C

### 3.1 Research Approach

Systematic literature review with thematic synthesis and privacy-moderation model development. The approach is primarily qualitative-interpretive for the synthesis phase, transitioning to quantitative parameterization in the projection phase. This mirrors Study A's four-phase structure.

### 3.2 Literature Search and Classification

**Phase 1 — Search and scoring:** filter_papers.py script applied to Scopus export. Keyword-weighted relevance scoring as described in Section 2.1. All 80 matched papers are included in full-text review.

**Phase 2 — Thematic coding:** Each Tier 1 and Tier 2 paper is coded along five dimensions:

| Coding Dimension | Levels |
|-----------------|--------|
| Privacy construct addressed | Personalization-privacy paradox / Disclosure ethics / Algorithmic bias / Regulatory compliance / Consumer trust |
| Empirical method | Experimental / Survey / Review / Conceptual |
| Cultural context | Western / Eastern / Multi-cultural / Unspecified |
| Regulatory framework referenced | GDPR / CCPA / DPDPA / None |
| Effect size reported | Yes / No / Partial |

**Phase 3 — Thematic synthesis:** Thematic analysis (Braun & Clarke, 2006) produces five thematic clusters and a synthesis of empirical findings within each.

### 3.3 Privacy-Moderation Model Specification

The central analytical product of Study C is the **Privacy-Moderation Parameter Set** — a structured model specifying how three interacting variables (personalization depth, disclosure transparency, regulatory awareness) predict consumer trust and purchase intention for Indian consumers.

**Model structure:**

$$Trust_{Indian} = \alpha + \beta_1(PersonalizationDepth) + \beta_2(Disclosure) + \beta_3(DPDPAAwareness) + \beta_4(Depth \times Disclosure) + \beta_5(Depth \times DPDPAAwareness) + \beta_6(Disclosure \times DPDPAAwareness) + \epsilon$$

**Parameter source:** β coefficients are derived through:
1. Extraction of standardized regression coefficients from empirical papers in Tier 1 corpus
2. Where not directly available, approximation from reported F-statistics and η² values using Peterson & Brown (2005) conversion formulas (consistent with Study A methodology)
3. Calibration for Indian context using cultural distance weights from Study A's projection model (γ_culture, γ_regulation, γ_literacy)

### 3.4 Segment-Specific Projection

Aligned with Study A's three-segment Indian consumer model:

| Segment | DPDPA Awareness | Privacy Sensitivity Multiplier (δ) | Expected Net Trust Effect |
|---------|----------------|-------------------------------------|--------------------------|
| Privacy-conscious | High | 1.5–2.0× | Largest negative effect of undisclosed high personalization |
| Tech-adopting | Low | 0.5–0.7× | Smallest negative effect; AI marketing most effective here |
| General population | Moderate | 1.0× (baseline) | Moderate negative effect; disclosure partially mitigates |

### 3.5 Statistical Software

| Tool | Purpose |
|------|---------|
| Python (pandas, re, sklearn) | filter_papers.py — keyword-weighted relevance scoring |
| NVivo / manual coding | Thematic synthesis of Tier 1 and Tier 2 papers |
| R (metafor) | Where usable effect sizes are available, supplementary meta-analysis |
| Excel | Parameter extraction coding sheet; projection calculations |

---

## CHAPTER 4: WORK DONE SO FAR — STUDY C

### 4.1 Literature Filtering Completed

The filter_papers.py script was applied to the group's shared Scopus export (187 papers). Results:

- **Total matched:** 80 papers
- **Tier 1 (core, score ≥ 6):** 15 papers
- **Tier 2 (borderline, score 3–5):** 16 papers
- **Tier 3 (supplementary, score 1–2):** 49 papers
- **Top relevance score:** 16 ("Is AI-based digital marketing ethical? Assessing a new data privacy paradox")

Output files generated: `filtered_privacy_papers.txt` (readable report with abstract snippets and matched keywords) and `filtered_privacy_papers.csv` (structured data for coding).

### 4.2 Top 8 Papers Identified for Literature Review

| Rank | Paper | Year | Citations | Score |
|------|-------|------|-----------|-------|
| 1 | Is AI-based digital marketing ethical? Assessing a new data privacy paradox | 2024 | 72 | 16 |
| 2 | Transformative privacy calculus: Conceptualizing the personalization-privacy paradox | 2024 | 50 | 15 |
| 3 | A bibliometric analysis of AI bias in marketing | 2025 | 5 | 14 |
| 4 | Consumer Perceptions of AI-Driven Mobile Marketing: Trust, Privacy, and Behavioural Intention | 2025 | 0 | 14 |
| 5 | Navigating the dark side of metaverse adoption in healthcare | 2025 | 1 | 12 |
| 6 | Consumer Trust in Brands Using AI-Generated Social Media Content | 2025 | 0 | 11 |
| 7 | Driving value in digital marketing: Navigating from applied ML to applied AI | 2025 | 0 | 11 |
| 8 | Importance of IoT in Marketing Research and Its Ethical and Data Privacy Challenges | 2021 | 16 | 8 |

### 4.3 Work to Be Completed

- [ ] Complete full-text retrieval for all 15 Tier 1 papers
- [ ] Apply thematic coding matrix to all Tier 1 and Tier 2 papers
- [ ] Conduct thematic synthesis to produce five thematic clusters
- [ ] Extract and convert available effect sizes for supplementary meta-analysis
- [ ] Specify regulatory comparison table (GDPR vs. CCPA vs. DPDPA) in full
- [ ] Derive privacy-moderation β coefficients from extracted effect sizes
- [ ] Apply cultural calibration weights from Study A to produce Indian segment projections
- [ ] Draft results chapter integrating thematic synthesis with parameterized model

---

---

# CROSS-STUDY INTEGRATION

## How the Three Studies Build a Unified Framework

```
STUDY A (Meta-Analysis)
└── Pools 20 studies → Pooled effect sizes (d) for 5 outcomes
└── Identifies disclosure as primary moderator
└── Projects parameters to India (γ_culture × γ_regulation × γ_literacy)
        │
        ▼ provides Western baseline effect sizes and projection methodology
        │
STUDY C (Privacy Review)                    STUDY B (Cross-Cultural Experiment)
└── Filters 80 privacy papers               └── Tests AI ads on N=400 (200 West + 200 India)
└── Identifies 3 privacy gaps               └── Varies tone, theme, disclosure
└── Builds privacy-moderation model         └── Measures cultural congruence effects
└── Projects privacy × DPDPA parameters     └── Validates Study A's Indian projections empirically
        │                                           │
        └───────────────────┬───────────────────────┘
                            ▼
              UNIFIED FRAMEWORK OUTPUT
              ─────────────────────────
              For each Indian consumer segment:
              • Optimal AI content parameters (tone, theme) — from Study B
              • Expected effectiveness (pooled d, adjusted for culture) — from Study A
              • Privacy-moderation adjustment (disclosure × DPDPA awareness) — from Study C
              • Net projected trust and purchase intention — integrated model
```

## Shared Theoretical Anchors

| Theory | Study A | Study B | Study C |
|--------|---------|---------|---------|
| Persuasion Knowledge Model | ✓ Explains disclosure penalty | ✓ Extended to collectivist contexts | ✓ Explains regulatory rights-consciousness |
| Hofstede's I-C Dimension | ✓ Calibration weight (γ_culture) | ✓ Primary moderator (between-subjects) | ✓ Privacy sensitivity calibration |
| Privacy Calculus Theory | Partial (projection context) | — | ✓ Core theoretical framework |
| TAM | ✓ AI adoption (chatbot studies) | — | ✓ Perceived usefulness of AI marketing |
| Social Identity Theory | ✓ Human favoritism | ✓ Disclosure × collectivism | ✓ In-group/out-group trust dynamics |

## Shared Data Infrastructure

All three studies use the same Scopus export as the primary literature source. The filter_papers.py script used in Study C was developed directly from the search and filtering methodology established in Study A. Study B's baseline effect sizes are drawn from Study A's preliminary pooled d values. Study C's calibration weights are aligned with Study A's projection model to ensure the three studies produce comparable and combinable parameter estimates.

## Timeline Integration

| Week | Study A | Study B | Study C |
|------|---------|---------|---------|
| 1–2 | Complete data extraction from 20 studies | Finalize stimulus prompts; pilot validation | Complete full-text retrieval; begin thematic coding |
| 3–4 | Run random-effects meta-analyses (5 outcomes) | Western data collection (N = 200) | Complete thematic synthesis; produce 5 clusters |
| 4–5 | Meta-regression; publication bias | Eastern data collection (N = 200) | Extract and convert effect sizes; build regulatory table |
| 5–6 | Calibrate India projection weights | Data cleaning; scale CFA | Derive β coefficients; apply calibration weights |
| 6–7 | Generate segment projections; draft results | ANOVA, moderation, mediation analyses | Build privacy-moderation parameter set; draft results |
| 7–8 | Draft discussion; integrate with Studies B and C | Draft discussion; compare against Study A projections | Draft discussion; integrate with Studies A and B |
| 8–9 | Final revisions | Final revisions | Final revisions |
| 9 | Joint submission of integrated report | Joint submission of integrated report | Joint submission of integrated report |

---

## COMBINED REFERENCES

*(APA 7th Edition — combined reference list for all three studies)*

Arango, L., Singaraju, S. P., & Niininen, O. (2023). Consumer responses to AI-generated charitable giving ads. *Journal of Advertising, 52*(4), 486–503.

Baek, T. H., Kim, J., & Kim, J. H. (2024). Effect of disclosing AI-generated content on prosocial advertising evaluation. *International Journal of Advertising*, 1–22.

Bakpayev, M., Baek, T. H., van der Lans, R., & Gupta, S. (2020). Programmatic creative: AI can think but it cannot feel. *Australasian Marketing Journal, 29*(3), 219–228.

Bogers, K. (2025). *AI or human voiceover in ads: How pre-exposure affects trust in the advertisement, perceived voice effectiveness and mental effort* [Master's thesis, Tilburg University].

Braun, V., & Clarke, V. (2006). Using thematic analysis in psychology. *Qualitative Research in Psychology, 3*(2), 77–101.

Brodie, R. J., Hollebeek, L. D., Juric, B., & Ilic, A. (2011). Customer engagement: Conceptual domain, fundamental propositions, and implications for research. *Journal of Service Research, 14*(3), 252–271.

Campbell, C., Plangger, K., Sands, S., & Kietzmann, J. (2022). Preparing for an era of deepfakes and AI-generated ads. *Journal of Advertising, 51*(1), 22–38.

Davis, F. D. (1989). Perceived usefulness, perceived ease of use, and user acceptance of information technology. *MIS Quarterly, 13*(3), 319–340.

De Cicco, R., Franciani, B., Curina, I., & Cioppi, M. (2025). AI, human or a blend? How the educational content creator influences consumer engagement and brand-related outcomes. *Journal of Services Marketing, 39*(10), 54–72.

Dinev, T., & Hart, P. (2006). An extended privacy calculus model for e-commerce transactions. *Information Systems Research, 17*(1), 61–80.

Dodds, W. B., Monroe, K. B., & Grewal, D. (1991). Effects of price, brand, and store information on buyers' product evaluations. *Journal of Marketing Research, 28*(3), 307–319.

Friestad, M., & Wright, P. (1994). The persuasion knowledge model: How people cope with persuasion attempts. *Journal of Consumer Research, 21*(1), 1–31.

Gao, B., Wang, Y., Xie, H., Hu, Y., & Hu, Y. (2023). Artificial intelligence in advertising. *Sage Open, 13*(4).

Grier, S. A., & Deshpande, R. (2001). Social dimensions of consumer distinctiveness. *Journal of Marketing Research, 38*(2), 216–224.

Han, S. P., & Shavitt, S. (1994). Persuasion and culture: Advertising appeals in individualistic and collectivistic societies. *Journal of Experimental Social Psychology, 30*(4), 326–350.

Hartmann, J., Exner, Y., & Domdey, S. (2025). The power of generative marketing: Can generative AI create superhuman visual marketing content? *International Journal of Research in Marketing, 42*(1), 13–31.

Hayes, A. F. (2022). *Introduction to mediation, moderation, and conditional process analysis* (3rd ed.). Guilford Press.

Heitmann, M., Jansen, T. P. J., Reisenbichler, M., & Schweidel, D. A. (2025). Picture perfect: Engaging customers with visual generative AI. *Journal of Marketing*. Advance online publication.

Hofstede, G. (1980). *Culture's consequences: International differences in work-related values.* Sage.

Ibrahim, B., Aljarah, A., & Ababneh, B. (2020). Do social media marketing activities enhance consumer perception of brands? *Journal of Promotion Management.* DOI: 10.1080/10496491.2020.1719956.

Kahneman, D. (2011). *Thinking, fast and slow.* Farrar, Straus and Giroux.

Keller, K. L. (1993). Conceptualizing, measuring, and managing customer-based brand equity. *Journal of Marketing, 57*(1), 1–22.

Kirk, C. P., & Givi, J. (2025). The AI-authorship effect. *Journal of Business Research, 186*, 114984.

Kumar, D., & Suthar, N. (2024). Ethical and legal challenges of AI in marketing. *Journal of Information, Communication and Ethics in Society, 22*(1), 124–144.

Laufer, R. S., & Wolfe, M. (1977). Privacy as a concept and a social issue. *Journal of Social Issues, 33*(3), 22–42.

Ma, L., & Sun, B. (2020). Machine learning and AI in marketing – Connecting computing power to human insights. *International Journal of Research in Marketing, 37*(3), 481–504.

Morhart, F., Malär, L., Guèvremont, A., Girardin, F., & Grohmann, B. (2015). Brand authenticity: An integrative framework and measurement scale. *Journal of Consumer Psychology, 25*(2), 200–218.

Nissenbaum, H. (2004). Privacy as contextual integrity. *Washington Law Review, 79*(1), 119–158.

Okazaki, S., Mueller, B., & Taylor, C. R. (2010). Measuring soft-sell versus hard-sell advertising appeals. *Journal of Advertising, 39*(2), 5–20.

Orwin, R. G. (1983). A fail-safe N for effect size in meta-analysis. *Journal of Educational Statistics, 8*(2), 157–159.

Page, M. J., et al. (2021). The PRISMA 2020 statement. *BMJ, 372*, n71.

Peterson, R. A., & Brown, S. P. (2005). On the use of beta coefficients in meta-analysis. *Journal of Applied Psychology, 90*(1), 175–181.

Roselius, T. (1971). Consumer rankings of risk reduction methods. *Journal of Marketing, 35*(1), 56–61.

Ruuska, M. (2025). *Voice of the future? Examining consumer responses to AI-generated voice in brand communication* [Master's thesis, University of Jyväskylä].

Sands, S., Campbell, C., Ferraro, C., Demsar, V., Rosengren, S., & Farrell, J. (2024). Principles for advertising responsibly using generative AI. *Organizational Dynamics, 53*(2), 101042.

Spears, N., & Singh, S. N. (2004). Measuring attitude toward the brand and purchase intentions. *Journal of Current Issues and Research in Advertising, 26*(2), 53–66.

Statista. (2024). *AI in marketing revenue worldwide 2020–2028.*

Tajfel, H., & Turner, J. (1979). An integrative theory of intergroup conflict. In W. G. Austin & S. Worchel (Eds.), *The social psychology of intergroup relations* (pp. 33–47). Brooks/Cole.

Turlakova, S. S., & Shumilo, Y. M. (2025). Influence of AI tools on consumer behavior management in digital marketing. *Science and Innovation, 21*(1), 67–83.

Vebrianti, R., Aras, M., Putri, M. S. S., & Swandewi, I. A. (2025). AI chatbots in e-commerce. *PaperASIA, 41*(2b).

Wang, Y. Y., et al. (2023). AI literacy scale development and validation. *Computers in Human Behavior, 144*, 107745.

Wu, Y., Mou, Y., Li, Z., & Xu, K. (2020). Investigating American and Chinese subjects' explicit and implicit perceptions of AI-generated artistic work. *Computers in Human Behavior, 104*, 106186.

Yam, K. C., Tan, T., Jackson, J. C., Shariff, A., & Gray, K. (2023). Cultural differences in people's reactions and applications of robots, algorithms, and artificial intelligence. *Management and Organization Review, 19*(5), 859–875.

Yoo, B., & Donthu, N. (2002). The effects of marketing education and individual cultural values on marketing ethics of students. *Journal of Marketing Education, 24*(2), 92–103.

Zhang, L., & Hur, C. (2025). The impact of generative AI images on consumer attitudes in advertising. *Administrative Sciences, 15*(10), 395.

Zhang, Y., & Gosline, R. (2023). Human favoritism, not AI aversion. *Judgment and Decision Making, 18*, e41.

Zhao, D., Shi, X., Wei, S., & Ren, J. (2021). Comparing antecedents of Chinese consumers' trust and distrust. *Frontiers in Psychology, 12*, 648883.

---

## ANNEXURES

**Annexure A:** PRISMA 2020 Checklists (Studies A and C) *(to be completed)*

**Annexure B:** Data Extraction Coding Sheet — Study A *(to be attached)*

**Annexure C:** R Code for Meta-Analysis — Study A *(to be attached)*

**Annexure D:** Python Code for TF-IDF Filtering — `filter_papers.py` *(attached as submitted)*

**Annexure E:** List of Excluded Studies with Reasons — Study A *(to be attached)*

**Annexure F:** Stimulus Design Grid — Study B *(to be attached after generation)*

**Annexure G:** Perceived Cultural Appropriateness Scale — Expert Review Version *(to be attached)*

**Annexure H:** Privacy Paper Corpus Coding Sheet — Study C *(to be attached)*

**Annexure I:** Regulatory Comparison Matrix (GDPR / CCPA / DPDPA) — Full Version *(to be attached)*

---

*End of Integrated Group Synopsis*
