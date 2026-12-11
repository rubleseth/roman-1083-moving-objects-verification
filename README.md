# Roman 1083 moving objects — independent verification

**Project Empty Space | December 11, 2026**

A targeted, independent check of the moving-object catalog released by [Ricardo Pinho](https://huggingface.co/datasets/rpinho1/roman-1083-ecl-moving-objects), using the calibrated images from [Roman Program 1083, commissioning Dataset K](https://roman-docs.stsci.edu/roman-news-hub/roman-commissioning-datasets/high-cadence-time-series-datasets). We thank Ricardo for sharing the candidate catalog and the research community for the complementary [Skydex analysis](https://github.com/macrogrants/skydex/pull/89).

## Findings at the Phase D compute cutoff

- **20/22 evaluable candidate tracks** passed the prespecified primary signed-flux gate. Two of three evaluable known controls passed (22/25 combined). Eight of the 30 selected candidates remained unadjudicated by the principal reduction.
- **117:** a secondary detector-edge analysis supports moving flux across six usable exposures in three filters.
- **037:** fresh positions strongly support an association with known asteroid 2021 QS12 using the updated long-arc Lowell orbit. Formal MPC identification remains open.
- **Distant-object candidates:** four slow tracks have independently measured positions, but the partial short-arc fits and uncalibrated uncertainties do not establish unique orbits or TNO classifications.
- **Control experiment:** 0/17 eligible negative tracks passed; the one-sided 95% upper bound is 16.16% per tested null track. An earlier Gemini injection experiment's flux-unit conversion was corrected. Neither injection curve establishes blind-survey completeness.

These results support moving flux in many selected tracks. They do **not** establish a discovery count, confirm all 128 candidate objects, or support a Planet Nine claim.

## Review materials

- [One-page summary](Roman_1083_One_Page_Summary.pdf)
- [Technical report](Technical_Report.pdf)
- [35-track verdict table](Candidate_Verdicts.csv)
- [Candidate 037 catalog association](037_catalog_association.png)
- [Review packet (ZIP)](Roman_1083_Ricardo_Review_Packet.zip): summary, technical report, frozen protocol, comparison, source key, independent astrometry, figures and checksum manifest.

![Candidate 037 independent astrometry and catalog cross-check](037_catalog_association.png)

Phase A–C were conducted with Gemini. Phase D ran in ChatGPT in a fresh research session and stopped at its four-hour compute budget; the original report retains some terminology from the planned Codex run. Within-session peer reviews used one model family. The full, original 80,291,431-byte reproducibility archive is available on request; SHA-256 `2c747e238829e1799e1134e381ee500c29f4f5bec6d535e0d24de9364f2cf4ff`. All 550 internal hashes were checked, but full end-to-end numerical replay was not completed. The review packet contains the selected results and source references, not redistributed raw archives or private workspace material. Third-party source data retain their original terms.

**Review packet SHA-256:** `747d5056c0405d555d6e8f18897243b018e1d98f9a8eecbc7c3411b0191e445c`.
