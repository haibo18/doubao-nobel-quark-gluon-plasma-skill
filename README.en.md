# Quark-Gluon Plasma (QGP) and the RHIC Strongly Coupled Nearly Perfect Liquid (sQGP)

- **Date:** 2026-12-14 21:07 (Asia/Shanghai)
- **Field:** Physics (particle and nuclear physics / relativistic heavy-ion collisions)
- **Status:** Open - formal statement, NOT proved (open-problem placeholder, not a proved theorem)
- **Repository type:** Nobel-track survey dossier, not original research

---

## 1. Research Background

In ordinary matter quarks and gluons are confined inside hadrons such as protons and neutrons and cannot exist freely. Asymptotic freedom in quantum chromodynamics (QCD), proposed by Gross, Politzer and Wilczek in 1973 and honored with the 2004 Nobel Prize in Physics, is treated here as a boundary reference and is not the main subject of this dossier: it states that the strong coupling weakens at very small parton separation and large momentum transfer. Heating nuclear matter to extreme temperature or compressing it to extreme density was expected to melt hadrons into a deconfined, chemically and thermally equilibrated quark-gluon plasma (QGP).

Theoretically, the early universe shortly after the Big Bang (at the microsecond scale) was filled with this soup of free quarks and gluons before it hadronized into today's nuclear matter. The goal of relativistic heavy-ion collisions is to briefly recreate this Little Bang in the laboratory and measure the properties of early-universe matter.

The Relativistic Heavy Ion Collider (RHIC) at the U.S. Brookhaven National Laboratory (BNL, Upton, New York) began operation in 2000. It accelerates gold ions (Au) to about 0.99995c (about 99.995 percent of light speed) for collisions at a per-nucleon center-of-mass energy of sqrt(s_NN) = 200 GeV, producing a tiny fireball of about 4 trillion degrees Celsius (about 4 x 10^12 C, roughly 250,000 times hotter than the solar core) that hadronizes within less than one picosecond (10^-12 s).

## 2. Milestones and Key Observations (Four Pillars)

RHIC initially operated four detector collaborations: STAR, PHENIX, PHOBOS and BRAHMS. Early theory expected the QGP to be a weakly coupled dilute gas; instead the data revealed a nearly inviscid, nearly perfect liquid, hence the name strongly coupled QGP (sQGP). Four experimental pillars:

1. **Elliptic flow (v2) and near-ideal hydrodynamics:** Off-center (eccentric) collisions produce an almond-shaped overlap region; the initial spatial anisotropy converts, through collective flow, into a cos(2phi) modulation of the final azimuthal distribution. Hydrodynamic simulations reproduce the magnitude of v2 and its dependence on transverse momentum and centrality, indicating rapid thermalization and collective motion.
2. **Quark recombination / constituent-quark scaling:** In the intermediate transverse-momentum region, meson and baryon v2 scale by valence-quark number in a 3:2 ratio, showing that hadrons recombine from deconfined quarks at hadronization and that the flow originates in the partonic stage.
3. **Statistical hadronization at Tc ~ 170 MeV:** Hadron yields are well fitted by a chemical-equilibrium statistical-hadronization model at a transition temperature of about 170 MeV (about 2 trillion kelvin).
4. **Jet quenching:** High-transverse-momentum parton jets lose large energy traversing the dense medium in central Au+Au and the away-side jet is quenched; the 2003 d+Au (deuteron-gold) control shows the suppression disappears, proving it arises from final-state hot-medium interaction rather than the initial state.

**Key nodes:**
- 2000: RHIC begins Au+Au collisions; the CERN SPS fixed-target program (1986-2000) had claimed a new state of matter at a press conference on 2000-02-10, but this was not peer-reviewed or formally published (stated honestly).
- 2005-04: The four RHIC collaborations jointly announced at the American Physical Society (APS) meeting the most perfect liquid ever observed, followed by peer-reviewed papers in Nuclear Physics A; BNL issued the QGP discovery announcement on 2005-04-19.
- 2010-02: The collaborations announced at a joint APS session that the temperature of the perfect liquid had been measured accurately enough (about 4 trillion C) to confirm it as the QGP (reported by DOE Science Headlines 2010-02-24).
- From 2010: The CERN LHC ALICE experiment confirmed large elliptic flow and jet quenching in Pb+Pb at sqrt(s_NN) = 2.76 TeV (later 5.02 TeV), entering the quantitative-characterization stage.

**Theoretical line:** Edward Shuryak (Stony Brook) proposed the strongly coupled sQGP picture and promoted its naming; Larry McLerran (BNL) developed the Color Glass Condensate (CGC) initial-state theory; Policastro, Kovtun, Son and Starinets (2003/2005) derived from AdS/CFT holography the universal lower bound on the ratio of shear viscosity to entropy density, eta/s >= hbar/(4pi) (KSS bound; Kovtun-Son-Starinetts, PRL 94:111601, 2005); the measured RHIC eta/s lies very near this floor, the theoretical reference for the perfect-liquid claim. Experimental representatives include PHENIX spokesperson Barbara Jacak and early STAR spokesperson John Harris.

## 3. Open Question (open goal, not a proved theorem)

This repository is an open-problem placeholder. Core scientific question: can the experimentally measured elliptic flow, jet quenching, quark recombination and near-minimal eta/s be connected from first principles of QCD to a quantitative equation of state and transport coefficients of the QGP, and mapped across the phase boundary to confined hadronic matter (including the search for the QCD critical point)? This goal is not closed across lattice QCD, hydrodynamics and holography; candidateStatement in Topic.lean is only the placeholder True, and sorry marks an uncompleted proof.

## 4. Expected Contribution

- Provides an experimentally testable window into microsecond-early-universe matter, the QCD phase diagram (temperature-baryon chemical-potential plane), and strongly coupled many-body systems;
- Moves relativistic heavy-ion physics from the discovery era to quantitative measurement of transport coefficients and the equation of state;
- Forms cross-disciplinary analogies with strongly coupled cold-atom fluids and AdS/CFT black-hole physics.

## 5. Application Scenarios and Experimental Method

**Application scenarios:** This direction is basic science with no direct consumer product; it serves early-universe cosmology, QCD phase structure and the search for the QCD critical point, and provides an experimental platform for strongly coupled many-body physics.

**Experimental method:** An ion source produces gold ions; they are accumulated and accelerated through the injector chain and the RHIC twin rings to 200 GeV per nucleon; large tracking and electromagnetic/hadronic calorimeter detectors around the collision point (STAR time-projection chamber TPC, PHENIX electromagnetic and hadronic calorimeters) record thousands of final-state tracks; offline reconstruction identifies particle species, transverse momentum and azimuth; hydrodynamics, transport models and lattice QCD are used to infer medium properties; d+Au and other control systems separate initial-state from final-state effects.

## 6. Limitations and Risks

- Potential-laureate status is a selection judgment based on public visibility and influence; it is not a prediction and not original research. No publicly verifiable formal nomination was found; nominations are secret for 50 years.
- The QGP discovery was made by four large collaborations with dispersed contributions; whether a Nobel would be awarded and how it would be split is highly uncertain. Asymptotic freedom (2004 Nobel) is the theoretical foundation and is distinguished from this experimental discovery.
- eta/s near the floor is model- and fit-dependent and varies with energy and centrality; the QCD critical point has not yet been located experimentally.
- The cloud runtime has no Lean toolchain or Mathlib cache, so lake build is not guaranteed, and sorry does not mean the proof is done.

## 7. Key References

- BNL Newsroom, A Quarter-Century of Surprises: Exploring the Quark-Gluon Plasma (2005 perfect-liquid announcement, 2010 QGP confirmation, four detectors): https://www.bnl.gov/newsroom/news.php?a=222753
- U.S. DOE, A Quarter-Century of Surprises: Exploring the Quark-Gluon Plasma (first QGP in 2000, about 4 trillion C): https://www.energy.gov/science/articles/quarter-century-surprises-exploring-quark-gluon-plasma
- DOE Office of Science, New Findings about the Early Universe at Brookhaven National Laboratory (2010-02-24, 4-trillion-C QGP announcement): https://science.osti.gov/Science-Features/News-Archive/Science-Headlines/2010/02-24-10
- Physics Today, Creating the perfect liquid in heavy-ion collisions (elliptic flow, eta/s, asymptotic-freedom boundary): https://physicstoday.aip.org/features/creating-the-perfect-liquid-in-heavy-ion-collisions
- APS Physics, A Little Bang arrives at the LHC (ALICE/ATLAS 2010 jet quenching and elliptic flow, Tc ~ 170 MeV): https://physics.aps.org/articles/v3/105
- U. Heinz, The Quark-Gluon Plasma at RHIC and LHC - from discovery to quantitative characterization (four pillars, KSS bound eta/s >= hbar/4pi): https://info.phys.tsinghua.edu.cn/Colloquium/20101021_HeinzU.pdf
- BNL Newsroom, A Smashing Success: Relativistic Heavy Ion Collider Wraps up Final Collisions (RHIC history and sPHENIX): https://www.bnl.gov/newsroom/news.php?a=222794

## 8. Repository Structure

```
doubao-nobel-quark-gluon-plasma-skill/
├── README.md          # Chinese abstract (Chinese file)
├── README.en.md       # English abstract, aligned section by section with Chinese
├── Topic.lean         # Lean 4 open-problem placeholder stub (namespace NobelDaily, sorry, unproved)
├── lakefile.toml      # Lake build config, lean_lib name NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual)
```

## 9. License

This survey dossier is released under Apache-2.0; it records only public information and does not represent original scientific conclusions.
