# Equilibrium performs postselection: predicting the centre spin of a cube from its boundary can be PromisePostBPP-complete

## A nearest-neighbour model on Z^3 with four Ising bits per site and integer energies of magnitude at most 10, at every fixed rational T in [0.684,1.023]

Seth Douglas and Nidhal Mghirbi. Preprint, version 1.0.0, December 2026. [Archive DOI](https://doi.org/10.5281/zenodo.24803323) (all versions); version 1.0.0: [10.5281/zenodo.24803324](https://doi.org/10.5281/zenodo.24803324).

## Abstract

How hard is it to predict an equilibrium property of a finite sample at a fixed positive temperature when the material is fixed and only its surface is prescribed? We construct a translation-invariant nearest-neighbour model on Z^3 with four Ising bits per site and integer energies of magnitude at most 10, and show that at every rational temperature T in [0.684,1.023] the answer is: exactly as hard as randomized computation with postselection. Given the side L of a cube and the state of every site on its six faces, deciding whether the equilibrium mean of one bit at the centre is at least 1/4 or at most -1/4 is PromisePostBPP-complete; this class contains NP and MA and lies inside BPP^NP. The lattice, the energies, the temperature and the measured bit are fixed: the boundary is the only input. One reduction serves the whole band: its boundaries do not depend on T, the cube side is polynomial in the size of the computation, and the centre mean exceeds 3/4 in absolute value. Inside the cube two perpendicular families of planes carry diluted Ising magnets in their ordered phase, and the overall sign of each plane is a free bit. A doubly vacant site carries a two-bit colour whose sum over its values cancels exactly in the bulk, while a colour frozen on the surface favours agreement or disagreement of the two planes crossing above it. These contacts write a quadratic energy among the signs that suppresses the invalid runs of a randomized circuit and gives all valid runs the same weight: equilibrium performs the postselection. An eleven-state table does the same at the one temperature 1/ln(phi) at which its colours cancel. The hard boundaries are engineered; equilibration times are not addressed. The hardness rests on the up-down symmetry of the planes: an arbitrarily weak field on the occupied measured spins makes the centre mean exceed 3/4 on every large cube, whatever its boundary.

## Results

- **The model (Section 1.1).** A site of Z^3 carries two occupation bits o_A, o_B ∈ {0,1} and two signs σ_A, σ_B ∈ {−1,1}; Σ is the set of these 16 states. The collapsed spins of a site are a = o_A σ_A and b = o_B σ_B in {−1,0,1}; a site with a = b = 0 is doubly vacant, and its two signs form its colour. With D(s,s′) = −5 if s = s′ ≠ 0 and D(s,s′) = 4 otherwise, the energy is H = ∑_x (E_0(x) + E_1(x,x+e_1) + E_2(x,x+e_2) + E_3(x,x+e_3)), where unprimed quantities refer to x and primed ones to the neighbour x + e_d of the term E_d, E_0 = 2(2 − o_A − o_B) + σ_B 1{o_A = 1, o_B = 0}, E_1 = D(b,b′), E_2 = D(a,a′), E_3 = D(a,a′) + D(b,b′) + 1{o_A = o_B = 0} C(σ_A,σ_B; a′b′), and C is the colour energy of Table 1, every column of which contains two entries +1 and two entries −1. All energies are integers in [−10,10], and the measured spin is σ_A. For odd L, Λ_L = {1,…,L}^3 has centre c = ((L+1)/2, (L+1)/2, (L+1)/2); a boundary word ω ∈ Σ^{∂Λ_L} is a list of 6L^2 four-bit letters on the sites outside Λ_L that have a nearest neighbour in Λ_L, and ⟨·⟩_{L,ω,T} is the Gibbs measure on Σ^{Λ_L} at temperature T with boundary condition ω.
- **Theorem A (the centre sign is complete for postselected computation).** Fix a rational T ∈ [0.684,1.023], and let Centre_T be the promise problem: given an odd L and a boundary word ω ∈ Σ^{∂Λ_L}, answer yes if ⟨σ_A(c)⟩_{L,ω,T} ≥ 1/4 and no if ⟨σ_A(c)⟩_{L,ω,T} ≤ −1/4. Then Centre_T is PromisePostBPP-complete under deterministic polynomial-time many-one reductions. In particular it is NP-hard. The hardness half of Theorem A holds at every real T in the band, and the membership half at every T > 0 for which e^{−1/T} can be computed to k bits in time polynomial in k (Section 6).
- **Theorem B (one boundary for the whole band).** For every promise problem Π in PromisePostBPP there is a deterministic polynomial-time map w ↦ (L, ω) such that, for every T ∈ [0.684,1.023], ⟨σ_A(c)⟩_{L,ω,T} > 3/4 if w is a yes-instance of Π and ⟨σ_A(c)⟩_{L,ω,T} < −3/4 if w is a no-instance. Moreover, L and the positions of all letters of ω other than the neutral letter depend only on the length of w, these letters lie on two faces of the shell, and the bits of w enter only as the signs of some of them. The side L is of the order of the fourth power of the size of a circuit for Π (Section 5.3).
- **Theorem C (an arbitrarily weak field removes the hardness).** Let T ∈ [0.684,1.023] and h > 0, and add −h a = −h o_A σ_A to the one-site energy. There is L_0 = L_0(h,T) such that ⟨σ_A(c)⟩_{L,ω,T} > 3/4 in the modified model for every odd L ≥ L_0 and every ω ∈ Σ^{∂Λ_L}. So for the modified model the promise problem is in P.
- **Theorem D (eleven states at one temperature).** The eleven-state table has the eight letters (a,b) ∈ {−1,0,1}^2 ∖ {(0,0)} and three doubly vacant letters N, C_+, C_− (Section 2.4). Let φ = (1+√5)/2 and T_φ = 1/ln φ ≈ 2.078. For the eleven-state table, whose energies are integers with max|E|/T_φ = 20 ln φ < 9.63, Theorems A, B and C hold at the single temperature T_φ in place of the band, with the measured spin h = a if a ≠ 0 and h = 1 if a = 0. At every other temperature its colours do not cancel.

## Archive contents

- `paper/` contains the manuscript PDF (`main.pdf`), the LaTeX sources (`main.tex` and the section files it includes), the plain-text abstract (`abstract.txt`), the build script `build.py` and build instructions (`README.txt`).
- The root contains citation metadata, licensing information and `SHA256SUMS`, the SHA-256 digest of every distributed file except the checksum list itself. Verify it from the archive root with `sha256sum -c SHA256SUMS`.

## Build the paper

From `paper/`, with Python 3.8 or later and an existing pdfLaTeX installation:

```sh
python build.py
```

The script runs pdfLaTeX three times in a new temporary directory, stops on any LaTeX warning, undefined reference, or overfull or underfull box, and copies the result to `main.pdf`. Without Python, run three pdfLaTeX passes from `paper/`:

```sh
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
```

MiKTeX users may add `-disable-installer`. No bibliography program, external images or shell escape is required; the figure is drawn with TikZ. [Build instructions](paper/README.txt)

## Note on AI assistance

The language models Claude Opus 5.5, Claude Fable 5.2, GPT-6.2 Sol and GPT-6.2 Astra assisted with this work; the authors take responsibility for every claim (see "How this work was done" in the paper).

## Citation and license

Douglas, Seth, and Nidhal Mghirbi (2026). *Equilibrium performs postselection: predicting the centre spin of a cube from its boundary can be PromisePostBPP-complete: a nearest-neighbour model on Z^3 with four Ising bits per site and integer energies of magnitude at most 10, at every fixed rational T in [0.684,1.023]*. Version 1.0.0. Zenodo. https://doi.org/10.5281/zenodo.24803324. [Citation metadata](CITATION.cff)

Paper and documentation are licensed under CC BY 4.0; the build script under MIT or Apache-2.0, at your option. [Licensing details](RIGHTS.md)
