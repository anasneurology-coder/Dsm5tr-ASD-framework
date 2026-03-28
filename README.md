# DSM-5-TR ASD Clinical Evaluation Framework

**A structured clinical decision-support framework for Autism Spectrum Disorder evaluation based on DSM-5-TR criteria.**

Designed by **Dr Mohammad Anas**, Pediatric Neurologist (MD, DrNB)  
ORCID: [0009-0004-9126-8981](https://orcid.org/0009-0004-9126-8981)  
Contact: anasneurology@gmail.com  
GitHub: [anasneurology-coder](https://github.com/anasneurology-coder)

---

## What This Is

A single-file, zero-dependency HTML tool that guides clinicians through a structured ASD evaluation aligned with DSM-5-TR diagnostic criteria. Designed to reduce diagnostic variability and improve documentation consistency in ASD evaluation. It is **not** a scoring instrument or automated diagnostic tool — it structures clinical reasoning and generates a formatted diagnostic report.

**Intended users:** Pediatric neurologists, developmental pediatricians, child psychiatrists, and trained ASD evaluators.

## What It Is Not

- Not a replacement for ADOS-2, ADI-R, or other standardized instruments
- Implements structured DSM-5-TR decision logic while preserving clinician-led judgment at each criterion level
- Not a screening tool — designed for specialist-level diagnostic evaluation

## Key Features

- **DSM-5-TR criteria architecture** (A1–A3, B1–B4, C, D, E) with exemplar checklists
- **Carpenter-aligned sub-groupings** within each criterion, derived from the DSM criterion text
- **Evidence source tracking** (Observed / Reported / Both) per criterion
- **Onset pattern capture** (Early developmental / Regressive / Plateau / Unclear)
- **Three-state diagnostic logic** (Met / Not Met / Unsure → Indeterminate) with tiered clinical guidance
- **Sub-threshold D pathway** for cases where symptom criteria are met but functional impairment is borderline
- **Neurological red flags** including epileptic encephalopathy signals (LKS, CSWS)
- **Optional CARS2 score entry** for recording externally administered results (scored using official WPS materials)
- **Comorbidity & functional profile** capture
- **Clinical observations** free-text field
- **DSM-5-TR specifiers and severity ratings**
- **PDF report generation** with locked attribution
- **Fully offline** — no server, no account, no internet required

## Clinical Structuring

This framework applies DSM-5-TR criteria with clinical structuring informed by Carpenter's operational approach to ASD evaluation:

> Carpenter LA (2013). *DSM-5 Autism Spectrum Disorder: Guidelines & Criteria Exemplars.* Medical University of South Carolina.

The sub-groupings within each criterion (e.g., A1 broken into "Abnormal social approach," "Failure of normal back-and-forth conversation," "Reduced sharing of interests," etc.) follow the DSM criterion text structure as operationalized by Carpenter. Additional contributions — neurological red flags, onset pattern logic, evidence source tracking, tiered diagnostic indeterminacy, and the sub-threshold D pathway — are original to this framework.

## Usage

1. Download `dsm5tr_asd_framework_v1.0.html`
2. Open in any modern browser (Chrome, Firefox, Safari, Edge)
3. Complete the evaluation
4. Click "Evaluate & Generate Report"
5. Export as PDF or print

No installation required. Works offline. Patient data is stored only in browser session memory and is automatically cleared when the tab closes.

## License

**Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**

You are free to:
- **Use** — in clinical practice, education, and training
- **Share** — copy and redistribute in any format
- **Adapt** — remix and build upon the material

Under the following terms:
- **Attribution** — You must credit Dr Mohammad Anas and this framework
- **NonCommercial** — You may not use the material for commercial purposes

Full license: https://creativecommons.org/licenses/by-nc/4.0/

## Citation

If referencing this framework in academic or clinical publications:

> Anas, M. (2025). *DSM-5-TR ASD Clinical Evaluation Framework* (v1.0). Available at: https://github.com/anasneurology-coder/dsm5tr-asd-framework

## Version History

| Version | Date | Changes |
|---------|------|---------|
| v1.0 | 2025 | Initial public release. DSM-5-TR criteria with Carpenter-aligned sub-groupings, evidence source toggles, onset pattern capture, neurological red flags (including epileptic encephalopathy), optional entry of externally administered CARS2 scores, tiered diagnostic logic, clinical notes, PDF export with locked attribution. |

## Disclaimer

This framework is intended for use by qualified clinicians as a decision-support tool. It does not replace clinical judgment, standardized diagnostic instruments, or comprehensive developmental assessment. The author assumes no liability for clinical decisions made using this tool.
