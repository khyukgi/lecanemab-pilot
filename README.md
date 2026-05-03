# Lecanemab CBF–OEF–CMRO₂ Pilot · Online Supplement

Companion online supplement to the **2026 한국연구재단 핵심연구(기본연구B) 신규과제 신청서**:

> *뇌 신경혈관단위의 유입–소비–배출 손상 기전 규명을 위한 고도화된 비침습 다중 MRI
> 융합 뇌 신경 생태학 영상 기술 개발 및 임상 적용*
>
> **Advanced Non-invasive Multi-MRI Fused Neuro-Ecology Map for Assessing
> Influx–Consumption–Efflux Dynamics in the Neurovascular Unit:
> From Technology Development to Clinical Application**

**PI**: Hyug-Gi Kim, PhD
**Status**: Pilot study · n=12 · Companion paper under review at *AJNR* (2026)

---

## 🌐 Live Site

| Language | URL |
|---|---|
| 🇰🇷 Korean (default) | https://khyukgi.github.io/lecanemab-pilot/ |
| 🇺🇸 English | https://khyukgi.github.io/lecanemab-pilot/en.html |

---

## 📋 What this site covers

Interactive visual review of the lecanemab interim analysis underpinning
the proposal's preliminary results section:

1. **Three-Phase CBF–OEF–CMRO₂ Trajectory** — non-linear hemodynamic-metabolic
   reorganization across 52 weeks of anti-amyloid antibody therapy
2. **Three response phenotypes** — including a novel *vascular-preserved · metabolism-declining*
   decoupled subtype invisible to ASL-CBF–only monitoring
3. **Statistical robustness** — multi-model LMM (M0 / M1 / M2) with covariate
   adjustment and direction-flip analysis
4. **Clinical translation paths** — ARIA pre-screening, phenotype-stratified
   therapy, surrogate endpoint development
5. **At-a-glance evaluation summary** — strengths, challenge, originality, creativity, clinical impact

---

## 🧪 Methods (brief)

- **Cohort**: n=12 patients receiving lecanemab biweekly; longitudinal MRI at
  weeks 0, 10, 14, 28, 52 (unbalanced)
- **Imaging**: ASL-CBF, χ-separation–based OEF, integrated CMRO₂ (12 ROIs × 3 modalities)
- **Statistics**: Linear mixed-effects models (REML) with subject random
  intercepts, Benjamini–Hochberg FDR correction (q<0.01); Ward hierarchical
  clustering with silhouette analysis (k=3, silhouette=0.634); PCA on the
  fused 36-feature space
- **Pipeline**: MATLAB R2024a · `Lecanemab_Interim_LMM_Analysis.m`

---

## 📄 Data availability

All numerical outputs (LMM β/SE/CI/p/FDR_q tables, phenotype assignments,
PCA coordinates and loadings, silhouette scores, and demographic
associations) are available from the corresponding author on reasonable
request, in line with the IRB-approved data-sharing protocol.

---

## ✏️ Citation

> Kim H-G, et al. Three-phase CBF–OEF–CMRO₂ trajectory during anti-amyloid
> antibody therapy in Alzheimer's disease: a non-invasive multimodal MRI
> pilot study. *AJNR*. Under review (2026).

---

## 📜 License

This online supplement is released under the **Creative Commons Attribution
4.0 International (CC BY 4.0)** license for non-commercial academic review
and reproducibility purposes.
