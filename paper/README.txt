Equilibrium performs postselection: predicting the centre spin of a cube from
its boundary can be PromisePostBPP-complete
A nearest-neighbour model on Z^3 with four Ising bits per site and integer
energies of magnitude at most 10, at every fixed rational T in [0.684,1.023]
Seth Douglas and Nidhal Mghirbi
Version 1.0.0, December 2026

Build from this directory with an existing pdfLaTeX installation:
python build.py
The script runs pdflatex three times in a new temporary directory inside this
directory, fails on any LaTeX warning, undefined reference or overfull or
underfull box, copies the result to main.pdf, and removes the temporary
directory after a clean build. Without Python, run three times:
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
No bibliography processor, shell escape, or package installation is required.

main.pdf is the built paper; main.tex and the section files it includes form
the complete source. abstract-text.tex is the LaTeX abstract and abstract.txt
its plain-text form.
