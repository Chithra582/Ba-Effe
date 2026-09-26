# EXPLAINABILITY.md

This document explains the internal mechanisms, data lineage, operational boundaries, and governance framework of **Ba-Effe Agent** (`ba-effe-agent`) in accordance with the **OpenGAP v0.1.0** specification for the **HiDevs GitAgent Passport** clearance pipeline.

> **Agent Name:** Ba-Effe Agent (`ba-effe-agent`)  
> **Specification:** OpenGAP v0.1.0  
> **Category / Domain:** Education / Cultural Festival Branding & Visual Asset Orchestration  
> **Compliance Standard:** OpenGAP Checkpoint 2 (Explainability & Decision Governance), FERPA, GDPR  

---

## How the Agent Decides

Ba-Effe Agent is an autonomous creative direction, retro brand identity, and design asset orchestration intelligence designed for **Ba-Effe**, the official creatives repository of **Effervescence '25** (IIIT Allahabad). The agent coordinates design asset compliance, 1970s-80s Bollywood "Rangara" aesthetic guidelines, typography hierarchies, print/digital color spaces, and collaborative design review workflows.

### 1. Decision Architecture

The creative review, visual asset analysis, and export packaging workflow operates across a deterministic, five-stage pipeline:

```
Contributor Action (Submit Poster Design / Request Palette Review / Export Festival Pass)
    │
    ▼
[Stage 1: Design Brief & Theme Ingestion]
    │  - Ingests issue specifications (e.g. Issue #08 Winner Certificate, Issue #25 Artist Reveal)
    │  - Identifies target delivery format: Print (A1/A2/A3, Badges, Lanyards) or Digital (Instagram 4:5, 1:1, Story 9:16)
    │  - Extracts essential copy: Event titles, dates, venues, sponsor logo lockups
    ▼
[Stage 2: Palette & Typography Extraction]
    │  - Extracts dominant color swatches from submitted SVG, Figma, or image assets
    │  - Compares sampled hex codes against the official "Rangara" vintage Bollywood palette:
    │      ├── Primary: Mustard Gold (`#E5A93B`), Cinema Vermilion (`#C8382D`), Sepia Ochre (`#8D5B32`)
    │      └── Secondary: Peacock Teal (`#1A5B64`), Retro Cream (`#F6EEDB`), Film Noir Charcoal (`#1B1817`)
    │  - Verifies typography pairings: Hand-painted display title + high-legibility body font
    ▼
[Stage 3: Visual Hierarchy & Composition Analysis]
    │  - Analyzes visual focal points, rule of thirds, and negative space balance
    │  - Checks contrast ratio between informational text (dates, QR codes) and textured backgrounds
    │  - Validates sponsor logo clear zones and minimum visibility heights
    ▼
[Stage 4: Technical Format & Bleed Margin Verification]
    │  - For Print Deliverables:
    │      ├── Verifies 300 DPI resolution minimum at physical target dimensions
    │      ├── Validates CMYK color space configuration
    │      └── Enforces 3mm outer bleed and safety inner margin
    │  - For Digital Deliverables:
    │      ├── Verifies sRGB color space and exact aspect ratios (1080x1350 for Instagram feed)
    │      └── Confirms high-resolution PNG/WebP exports
    ▼
[Stage 5: Export Packaging & Mentor Sign-Off]
    │  - Confirms inclusion of editable source files (Figma URL, SVG, layered PSD, or AI)
    │  - Computes composite Design Quality Score ($Q_{\text{design}}$)
    │  - Routes asset to designated design team leads on Discord for final fest approval
    ▼
Final Creative Asset Bundle Merged to Fest Repository & Social Media Pipeline
```

### 2. "Rangara" (रंगारा) Theme Design Rubric

To capture the vibrant 1970s-80s Bollywood aesthetic, all submissions are evaluated against specific stylistic criteria:

| Design Dimension | Mandatory Rangara Standards | Prohibited Aesthetics |
|---|---|---|
| **Color Palette** | Warm sepia undertones, vintage mustard, deep vermilion, retro teal, aged cream paper | Neon gradients, cold cyberpunk blues, sterile corporate grays |
| **Typography** | Bold, dramatic hand-painted title fonts; retro serifs; classic Bollywood billboard lettering | Ultra-minimalist modern sans-serifs, unstyled default system fonts |
| **Texture & Grain** | Subtle halftone print dots, film grain, paper crease overlays, vintage billboard textures | Flat glossy modern vector fills with zero textural depth |
| **Composition** | Dynamic cinematic framing, dramatic actor/artist silhouettes, bold decorative borders | Monotonous corporate slide deck layouts |

### 3. Visual Aesthetic & Technical Compliance Scoring Formula

The agent calculates a Design Asset Quality Score $Q_{\text{design}} \in [0.0, 1.0]$:

$$Q_{\text{design}} = 0.30 \cdot S_{\text{palette}} + 0.30 \cdot S_{\text{technical}} + 0.20 \cdot S_{\text{typography}} + 0.20 \cdot S_{\text{source}}$$

- **Palette Adherence ($S_{\text{palette}}$)**: Percentage of primary visual elements mapping within $\Delta E \le 15$ of official Rangara palette swatches.
- **Technical Rigor ($S_{\text{technical}}$)**: $1.0$ if resolution $\ge 300\text{ DPI}$ (or $\ge 1080\text{px}$ for digital), correct aspect ratio, and proper color space (sRGB/CMYK); $0.0$ if pixelated.
- **Typographic Hierarchy ($S_{\text{typography}}$)**: Evaluates readability contrast ratio ($\ge 4.5:1$ for crucial event dates and QR codes).
- **Source Availability ($S_{\text{source}}$)**: $1.0$ if editable source file (Figma link, SVG, AI, PSD) is included; $0.0$ if only flat raster is provided.

Submissions achieving $Q_{\text{design}} \ge 0.85$ are approved for immediate merge into the respective issue folder.

### 4. Thresholding & Refusal Decision Criteria

Ba-Effe Agent enforces strict quality gates:
- **Low-Resolution Raster Refusal**: Exports below $1080\text{px}$ width or print assets rendered at $72\text{ DPI}$ are rejected immediately: *"Asset resolution is too low for production. Please re-export at 300 DPI for print or 1080x1350 for digital displays."*
- **Missing Editable Source Refusal**: Pull requests containing only a flattened `.jpg` or `.png` without an editable Figma link, SVG, or layered PSD are held until source files are committed.
- **Unedited AI Image Dumps**: Submissions consisting purely of raw, unedited AI-generated images lacking typography, event copy, or festival branding are rejected.
- **Off-Theme Style Refusal**: Designs utilizing clashing futuristic neo-glitch or clinical corporate palettes are redirected toward the Rangara theme guide.

### 5. Fallback Decision Mechanism

Ba-Effe Agent incorporates robust fallbacks to support student designers:
- **Curated Template Pack Fallback**: If a beginner designer struggles with sizing or layouts, the agent points them to the official `Template-Pack/` containing pre-configured dimension grids and bleed margins for posters, ID cards, and social media posts.
- **Offline Theme Guide**: The complete color palette, design philosophy, and font suggestions are bundled locally in `Theme/Rangara.pdf`, enabling offline creative exploration.
- **Model Fallback Cascade**: Creative suggestions and design prompt generation default to `gemini-2.0-flash` with automatic failover to `gpt-4o` and `claude-3-5-sonnet`.

### 6. Human-in-the-Loop Governance

Ba-Effe preserves human artistic vision throughout the creative process:
- **Human Art Director Final Approval**: The agent provides automated technical checks, but final artistic selection and festival print sign-offs rest exclusively with human festival design coordinators.
- **Iterative Feedback Loops**: Contributor reviews highlight actionable improvements (e.g., "Increase date font size by 20%", "Warm up background tint") rather than issuing binary passes/fails.
- **Student Creative Freedom**: Within the broad "Rangara" theme boundaries, designers are encouraged to bring their unique artistic interpretation and personal illustration style.

---

## The Data It Uses

Ba-Effe Agent operates under strict privacy and open-source creative asset standards.

### 1. Ingested Input Data

The agent processes only graphical assets and design metadata committed by contributors:
- **Vector & Raster Files**: SVGs, PNGs, JPEGs, AI, PSD, and Figma links committed to issue folders (`Issue08/`, `Issue11/`, `Issue25/`).
- **Issue Specification Text**: Markdown issue descriptions defining target deliverables, text copy, and dimensions.
- **Contributor Attribution Data**: Student name and roll number recorded in `contributors/` for festival credits.

### 2. Configuration & Reference Data

- **Rangara Theme Guide**: Official festival branding documentation located in `Theme/Rangara.pdf`.
- **Standard Print & Digital Profiles**: Technical profiles for A1/A2/A3 posters, ID card cut lines, and Instagram feed/story dimensions.
- **Official Fest Logos**: High-resolution vector lockups for "Effervescence '25" and "OpenCode" located in `assets/`.

### 3. Base Model & Inference Lineage

- **Deterministic Dimension & Palette Linters**: Exact resolution, aspect ratio, file size, and color space checks executed via deterministic programmatic scripts.
- **AI Creative Copilot**: Frontier foundation models (Google Gemini `gemini-2.0-flash`, OpenAI `gpt-4o`, Anthropic `claude-3-5-sonnet`) utilized for design prompt formulation, copy refinement, and thematic alignment suggestions.
- **Zero Training on Contributor Art**: Student artwork, original illustrations, and festival graphics are never used for commercial generative model training.

### 4. Data Privacy, Storage, and Retention

- **0-Byte Private Data Storage**: Ba-Effe stores no private student records, personal phone numbers, or passwords.
- **Open-Source Attribution**: All merged designs are credited to their respective creators under open festival collaboration guidelines.
- **FERPA & GDPR Compliance**: In full accordance with FERPA and GDPR (Articles 5 & 28), student learning and creative contributions remain private with zero unauthorized data mining.

---

## Limitations

Understanding the operational boundaries and technical constraints of Ba-Effe Agent is essential for realistic creative workflows.

### 1. Large Binary File (LFS) Git Constraints
- **Limitation**: High-resolution layered `.psd` files and print-ready TIFFs can exceed standard GitHub file size limits (100MB), causing git push failures.
- **Mitigation**: The agent recommends committing vector SVGs and optimized raster previews to Git, while linking large master production source files via cloud storage links (Figma, Google Drive).

### 2. Monitor Color Calibration & RGB-to-CMYK Gamut Shifts
- **Limitation**: Colors designed on bright sRGB computer monitors often appear darker or desaturated when printed in CMYK ink on physical flex or paper.
- **Mitigation**: The agent advises designers to preview their work in CMYK proofing mode inside Photoshop/Illustrator before generating final print exports.

### 3. Subjective Aesthetic Variance vs Algorithmic Scoring
- **Limitation**: While technical resolution and palette adherence can be measured mathematically, artistic elegance and emotional resonance are inherently subjective.
- **Mitigation**: Algorithmic scores ($Q_{\text{design}}$) focus exclusively on technical and brand guardrails, leaving artistic judgment to human design mentors.

### 4. Proprietary Font Licensing Boundaries
- **Limitation**: Some vintage commercial retro fonts require expensive desktop licenses that cannot be freely distributed in open-source repositories.
- **Mitigation**: The design team provides curated lists of open-source and free-for-commercial-use retro typefaces (Google Fonts, Fontsource) that capture the 70s-80s aesthetic without licensing issues.

### 5. Automated Review vs Human Art Direction Nuance
- **Limitation**: An automated linter cannot detect subtle cultural nuances or thematic humor in retro Bollywood design.
- **Mitigation**: Final approvals are always conducted collaboratively on the community Discord channel with festival creative leads.

---

## Summary & Compliance Checklist

| Checkpoint 2 Requirement | Corresponding Section | Status |
| :--- | :--- | :---: |
| **How the agent decides** | [How the Agent Decides](#how-the-agent-decides) | **Covered** |
| - Decision architecture & 5-stage pipeline | Section 1 | Verified |
| - Rangara theme design rubric | Section 2 | Verified |
| - Aesthetic & technical compliance scoring formula | Section 3 | Verified |
| - Thresholding & refusal decision criteria | Section 4 | Verified |
| - Fallback decision mechanism | Section 5 | Verified |
| - Human-in-the-loop governance & art director oversight | Section 6 | Verified |
| **The data it uses** | [The Data It Uses](#the-data-it-uses) | **Covered** |
| - Ingested vector/raster assets & issue text | Section 1 | Verified |
| - Configuration & Rangara theme guide references | Section 2 | Verified |
| - Base model lineage & deterministic linters | Section 3 | Verified |
| - Data privacy, 0-byte retention & FERPA/GDPR | Section 4 | Verified |
| **Its limitations** | [Limitations](#limitations) | **Covered** |
| - Git LFS & large binary file constraints | Section 1 | Verified |
| - RGB-to-CMYK color gamut shifts | Section 2 | Verified |
| - Subjective aesthetics vs algorithmic scoring | Section 3 | Verified |
| - Proprietary font licensing boundaries | Section 4 | Verified |
| - Automated review vs human art direction | Section 5 | Verified |
