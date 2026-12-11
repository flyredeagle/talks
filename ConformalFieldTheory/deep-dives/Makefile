all: m1-deep-dives.pdf m2-deep-dives.pdf m3-deep-dives.pdf m4-preparation.pdf

m1-deep-dives.pdf: m1-deep-dives.tex ../preamble.tex
	pdflatex m1-deep-dives.tex
	pdflatex m1-deep-dives.tex

m2-deep-dives.pdf: m2-deep-dives.tex ../preamble.tex
	pdflatex m2-deep-dives.tex
	pdflatex m2-deep-dives.tex

m3-deep-dives.pdf: m3-deep-dives.tex ../preamble.tex
	pdflatex m3-deep-dives.tex
	pdflatex m3-deep-dives.tex

m4-preparation.pdf: m4-preparation.tex ../preamble.tex
	pdflatex m4-preparation.tex
	pdflatex m4-preparation.tex

clean:
	rm -f *.aux
	rm -f *.log
	rm -f *.out
	rm -f *.toc

distclean: clean
	rm -f *~
	rm -f m1-deep-dives.pdf
	rm -f m2-deep-dives.pdf
	rm -f m3-deep-dives.pdf
	rm -f m4-preparation.pdf
