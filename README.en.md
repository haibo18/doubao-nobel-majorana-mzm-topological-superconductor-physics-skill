# Topological Superconductivity and Majorana Zero Modes: the Kitaev Chain, Semiconductor–Superconductor Nanowires and Non-Abelian Braiding (Physics candidate)

- Date: 2026-12-11 07:08 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Research Background

This repository tracks the intersection of condensed-matter physics and topological quantum computing: realizing topological superconductivity in engineered semiconductor–superconductor heterostructures, localizing Majorana zero modes (MZMs) at the two ends of the device, and eventually exploiting their non-Abelian statistics through braiding as a basis for topologically protected qubits.

**The theoretical origin — the Kitaev chain.** In "Unpaired Majorana fermions in quantum wires" (Phys. Uspekhi 44, 131–136, 2001; arXiv:cond-mat/0010440), Alexei Yu. Kitaev proposed a solvable toy model of a one-dimensional spinless p-wave superconducting chain: the bulk spectrum is gapped, while one unpaired Majorana operator appears at each boundary point. A finite system of length L has two ground states whose energy difference scales as exp(−L/l₀) and which differ in fermionic parity; this can serve as an intrinsically decoherence-protected quantum memory. Kitaev later laid the anyon fault-tolerant quantum-computation framework in "Fault-tolerant quantum computation by anyons" (Ann. Phys. 303, 2–30, 2003).

**The realizable proposals (two independent groups, 2010).** Because natural p-wave superconductors are scarce, Lutchyn–Sau–Das Sarma and Oreg–Refael–von Oppen independently proposed in 2010 (PRL) that a strongly spin-orbit-coupled semiconductor nanowire (e.g. InSb, InAs), proximitized to an ordinary s-wave superconductor and subjected to a magnetic field along the wire that drives the Zeeman energy above the induced gap, enters a topological-superconducting phase with two MZMs localized at the wire ends.

**First experimental signature (2012).** Mourik, Zuo, Frolov, Plissard, Bakkers and Kouwenhoven, in "Signatures of Majorana fermions in hybrid superconductor-semiconductor nanowire devices" (Science 336, 1003–1007, 2012-04-12), performed tunneling spectroscopy on an InSb nanowire contacted at one end by a normal Au electrode and at the other by a NbTiN superconductor; at about 100 mT they observed a zero-bias peak (ZBP) that remained rigidly pinned at zero energy over a wide range of magnetic field and gate voltage. Note that the peak height was only about 0.05×2e²/h, far below the theoretically predicted quantized plateau of 2e²/h, and the authors used the word "signatures" rather than a definitive proof.

**Theoretical criterion and non-Abelian nature.** An individual MZM is a zero-energy bound state that is its own antiparticle; in a topological NS junction an incident electron is reflected as a hole with unit probability (resonant Andreev process), so the zero-bias conductance is expected to quantize to G = 2e²/h. MZMs obey non-Abelian exchange statistics; exchanging (braiding) two MZMs generates topologically protected quantum gate operations, which is the core motivation for topological quantum computing.

**Subsequent progress.** In 2018, Lutchyn, Bakkers, Kouwenhoven, Krogstrup, Marcus and Oreg reviewed the field in Nature Reviews Materials, covering InAs/InSb nanowire growth, ZBP and Coulomb-blockade evidence, and next-generation experiments on fusion rules and non-Abelian exchange. On 2023-02-15, Dvir et al. (Kouwenhoven group, QuTech/Delft) reported in Nature 614:445–450 the realization of a minimal Kitaev chain in coupled quantum dots: two spin-polarized dots strongly coupled by elastic co-tunneling (ECT) and crossed Andreev reflection (CAR), producing poor man's Majorana states at a "sweet spot" satisfying pairwise correlation, zero charge and stability against local perturbations. On 2026-11-25, QuTech released a demonstration of a qubit based on Majorana quasiparticles, taking the second route of first controllably establishing Majorana states and then progressively improving topological protection.

**Avoidance check.** The 2016 Nobel Physics Prize went to Thouless, Haldane and Kosterlitz (topological phase transitions/topological phases), the 2007 prize to Fert and Grünberg (giant magnetoresistance, GMR), and the 2012 prize to Haroche and Wineland (cavity QED and single-particle measurement); all are distinct from this topic. The Majorana-zero-mode / topological-superconductivity direction has not yet received the Nobel Physics Prize.

## Open Problem

Open goal: in a proximitized, strongly spin-orbit-coupled semiconductor nanowire tuned through a topological transition, two zero-energy Majorana bound states localize at the wire ends, obey non-Abelian exchange statistics, and can in principle be fused and braided to realize topologically protected quantum operations.

The `Topic.lean` in this repository is only a placeholder stub kept for series-wide structure: `def candidateStatement : Prop := True`, `theorem candidate : candidateStatement := by sorry`. `sorry` marks an unfinished open goal, not a completed proof; the cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass. The physical model (Hamiltonian, topological criterion, braiding-group representation) is not encoded in this stub.

## Expected Contribution

- Lay out the timeline from the Kitaev 2001 chain model, the 2010 semiconductor–superconductor nanowire proposals and the 2012 first ZBP signature, to the 2023 minimal Kitaev chain and the 2026 Majorana-qubit demonstration, as a traceable factual base for evaluating this direction as a prize candidate.
- Record the MZM non-Abelian statistics, the 2e²/h quantized-conductance criterion and the braiding-gate motivation, together with stricter requirements such as the topological gap protocol.
- Clarify the boundary from the already-awarded topological phase transitions (2016), GMR (2007) and cavity QED (2012), and from already-covered topics (trapped-ion gates, quantum error correction, NV centers, QSL, non-Hermitian physics), avoiding duplicate classification.

## Limitations and Risks

- The zero-bias conductance peak (ZBP) is not unique to MZMs: disorder, the Kondo effect, Andreev bound states, nearby quantum dots and supercurrent can all produce similar zero-bias signals, and local tunneling spectra alone cannot make a sharp binary distinction from trivial ZBPs at nonzero temperature.
- Some early claims of a quantized 2e²/h plateau were questioned and retracted; the field has moved toward stricter schemes such as the topological gap protocol, paired two-end ZBP stability and quantum-dot Kitaev chains. As of now, a definitive MZM braiding experiment has not been completed.
- Material disorder, induced gap and geometry strongly affect the stability range of the topological phase, and device reproducibility remains a major engineering obstacle.
- The "prize-hopeful" framing is a selection judgment based on public prominence and influence; it is not a prediction of the award and does not represent original research.

## References

- Kitaev, A. Yu., Unpaired Majorana fermions in quantum wires, Phys. Uspekhi 44 (suppl.), 131–136 (2001); arXiv:cond-mat/0010440 (Kitaev chain, unpaired boundary Majoranas, exponential splitting, intrinsically decoherence-protected memory): https://arxiv.org/pdf/cond-mat/0010440v2
- Mourik, Zuo, Frolov, Plissard, Bakkers, Kouwenhoven, Signatures of Majorana fermions in hybrid superconductor-semiconductor nanowire devices, Science 336, 1003–1007 (2012-04-12); arXiv:1204.2792 (InSb nanowire + NbTiN/Au, ~100 mT, zero-bias peak, peak ~0.05×2e²/h): https://arxiv.org/pdf/1204.2792 ; Science original PDF: https://www.science.org/cms/asset/2604b202-0c70-4167-8ab5-f435b3d0bb64/pap.pdf
- Lutchyn, Bakkers, Kouwenhoven, Krogstrup, Marcus, Oreg, Majorana zero modes in superconductor–semiconductor heterostructures, Nature Reviews Materials 3, 17092 (2018) (materials growth, ZBP/Coulomb-blockade evidence, fusion rules and non-Abelian exchange outlook): https://www.nature.com/articles/s41578-018-0003-1
- Dvir et al. (Kouwenhoven group, QuTech), Realization of a minimal Kitaev chain in coupled quantum dots, Nature 614, 445–450 (2023-02-15) (ECT+CAR two-dot chain, sweet spot, poor man's Majorana): https://www.nature.com/articles/s41586-022-05585-1
- QuTech, QuTech demonstrates a qubit based on Majorana quasiparticles (2026-11-25; second route: first controllably establish Majorana states, then raise topological protection): https://qutech.nl/2026/11/25/qutech-demonstrates-a-qubit-based-on-majorana-quasiparticles/
- InAs-Al hybrid devices passing the topological gap protocol, Phys. Rev. B 107, 245423 (2023) (topological gap protocol; trivial ZBP alternatives: disorder, Kondo, Andreev bound states, quantum dots, supercurrent): https://journals.aps.org/prb/abstract/10.1103/PhysRevB.107.245423
- Hunting for Majoranas, Science 380, 1260 (2023) (field review; Kitaev 2001/2003/2006 literature lineage): https://www.science.org/doi/abs/10.1126/science.ade0850

## Repository Structure

- `README.md`: Chinese abstract (this file's counterpart).
- `README.en.md`: English abstract, aligned section by section with the Chinese.
- `Topic.lean`: Lean 4 open-problem placeholder stub (`sorry` marks an unfinished goal; not compiled/verified in the cloud).
- `lakefile.toml`: Lake build configuration, library name `NobelDaily`.
- `lean-toolchain`: pinned Lean toolchain (leanprover/lean4:v4.37.0-rc1).
- `.gitignore`: ignores Lean build artifacts (`/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`).
- `CHANGELOG.md`: bilingual version changelog.

## License

Code and documentation in this repository are released under Apache-2.0; copyright of the cited journal papers and institutional materials remains with their respective owners.

### Honesty Boundary

The "prize-hopeful" framing is a selection judgment based on public prominence and influence; it **is not a prediction of the award and does not represent original research**. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass; `sorry` does not represent a completed proof.
