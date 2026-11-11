# 🚧 Open Items and Limitations

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Status](https://img.shields.io/badge/Status-Prototype_0.2.0-D93F0B?style=flat-square)
![Release](https://img.shields.io/badge/Published_release-none-6E7781?style=flat-square)
![Regulatory use](https://img.shields.io/badge/Regulatory_use-not_validated-B60205?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [README limitations](https://github.com/danielep71/K-FRTB-ASA/blob/main/README.md#limitations), the [roadmap](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/ROADMAP.md) and the [live milestones](https://github.com/danielep71/K-FRTB-ASA/milestones) govern; where this page differs, the repository wins.

What the prototype does not do, which decisions are still open, and where
the work goes next. The issue tracker is authoritative for current progress.

---

## ⚠️ Limitations of the prototype

| Area | Limitation |
| --- | --- |
| Excel | First build, compile, regression and round trips recorded at `323260b` on one Windows/Excel host ([Excel record](https://github.com/danielep71/K-FRTB-ASA/blob/4a3b97412e7a3b7f4c80b736d239a88377f851d5/docs/evidence/2026-10-31-excel-run-323260b.md)); synchronization and other manual cases remain open (#28/#72/#85/#206) |
| Release | No published release, workbook download or user manual: build the workbook from source |
| Risk classes | CSR securitization (non-CTP and CTP) not implemented; rows are rejected |
| DRC | Securitizations and the correlation trading portfolio not implemented |
| Pricing | Sensitivities and CVRs are inputs: the workbook does not price instruments or interpolate onto the regulatory vertices |
| RRAO | Eligibility is an input; no instrument classifier |
| Desks | No trading desk dimension; standalone desks are not assessed separately |
| Jurisdiction | Basel only; no EU CRR3 or other profile |
| Outputs | Capital only; RWA = 12.5 × capital is not written |
| Inputs | Columns are read by position and the headers are not checked; the `Control` switches fall back to `FALSE` without a warning when the value is not recognized |
| Scale | Only the synthetic sample and small cases have run; simple loops, not timed on large inputs |
| Use | No regulatory compliance, verified capital calculation or production readiness is claimed |

---

## 🔎 Interpretations decided (#29)

Decided on October 27, 2026 and implemented on the milestone 3 branch.

| # | Topic | Reading |
| --- | --- | --- |
| 1 | GIRR √2 discretion | Tenor, inflation and cross-currency basis weights (#136) |
| 2 | Covered bonds | The optional 1.5% for AA- or better is not modeled; bucket 8 uses 2.5%, and a `P_CSR` override applies to the whole bucket (#140) |
| 3 | FX curvature divisor | Only options not referencing the reporting currency; all FX with `FX_CURVATURE_DIVISOR_ALL`, which needs supervisory approval (#144) |
| 4 | DRC obligor attributes | A split obligor is rejected, the worst credit quality applies (#142); cash equity 0.25 or at least 1 (#134) |
| 5 | Scenario ties | Low, medium, high, as a reporting convention, noted on `Results` (#138) |
| 6 | Curvature risk weights | Not used; the bank's CVRs follow the documented shock contract (#140) |

Details on [Regulatory Basis](Regulatory-Basis#-interpretations-still-open).

---

## 🧾 Open prototype work

| Issue | Item |
| --- | --- |
| [#20](https://github.com/danielep71/K-FRTB-ASA/issues/20) | The Excel VBA workbook prototype |
| [#28](https://github.com/danielep71/K-FRTB-ASA/issues/28) | Excel host build, compile, execution and evidence, on a frozen `release/v0.3.0` candidate |
| [#30](https://github.com/danielep71/K-FRTB-ASA/issues/30) | The Excel round trip of the template and modules |
| [#32](https://github.com/danielep71/K-FRTB-ASA/issues/32) | Prototype evaluation and evidence closeout |
| [#29](https://github.com/danielep71/K-FRTB-ASA/issues/29) | The interpretations above: decided and implemented; closed on October 31, 2026 |

The states of these issues change; the
[issue list](https://github.com/danielep71/K-FRTB-ASA/issues) is current.

---

## 🗺️ Roadmap

The [roadmap](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/ROADMAP.md)
records the milestone plan from the repository setup to the first certified
release. Milestones carry no dates or release promises.

| Step | Objective |
| --- | --- |
| ✅ Repository setup | Governance, protections, CI, issue management and the release procedure (closed 2026-10-18) |
| 🧪 ASA prototype | This prototype: Excel build and run documented, sample reconciliation, source round trip verified, limits stated |
| 📐 Regulatory baseline and certification scope | Exactly what will be certified: standard and version, any CRR profile, products, exclusions, interpretations; the meaning of certification, the target platform and the supported Excel environments |
| ⚙️ Calculation engine completion | Every included requirement implemented with independently derived expected values |
| 🗂️ Workbook and user workflow | Guided use, understandable errors, no stale results, handling of confidential data |
| 🔍 Independent validation | A review by someone other than the implementer |
| 🛡️ Operational hardening | Malformed inputs, representative portfolios, run times, supported Excel environments |
| 📦 Release candidate and certification dossier | A frozen, rebuildable candidate and its dossier |
| 🏁 First certified release | Methodological, numerical and technical approval on the same commit and workbook |

The milestone names and numbers on GitHub are authoritative; see the
[milestones](https://github.com/danielep71/K-FRTB-ASA/milestones).

---

## 🔗 Related

- [Regulatory Basis](Regulatory-Basis) · [Validation Approach](Validation-Approach) · [Getting Started](Getting-Started) · [Home](Home)
- Repository: [README, limitations](https://github.com/danielep71/K-FRTB-ASA/blob/main/README.md#limitations) · [roadmap](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/ROADMAP.md) · [scope](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md)
