all: module3.pdf appendix-a.pdf appendix-b.pdf appendix-c.pdf appendix-d.pdf appendix-e.pdf appendix-f.pdf appendix-g.pdf appendix-h.pdf appendix-i.pdf

module3.pdf: module3.tex ../preamble.tex
	pdflatex module3.tex
	pdflatex module3.tex

appendix-a.pdf: appendix-a.tex ../preamble.tex
	pdflatex appendix-a.tex
	pdflatex appendix-a.tex

appendix-b.pdf: appendix-b.tex ../preamble.tex
	pdflatex appendix-b.tex
	pdflatex appendix-b.tex

appendix-c.pdf: appendix-c.tex ../preamble.tex
	pdflatex appendix-c.tex
	pdflatex appendix-c.tex

appendix-d.pdf: appendix-d.tex ../preamble.tex
	pdflatex appendix-d.tex
	pdflatex appendix-d.tex

appendix-e.pdf: appendix-e.tex ../preamble.tex
	pdflatex appendix-e.tex
	pdflatex appendix-e.tex

appendix-f.pdf: appendix-f.tex ../preamble.tex
	pdflatex appendix-f.tex
	pdflatex appendix-f.tex

appendix-g.pdf: appendix-g.tex ../preamble.tex
	pdflatex appendix-g.tex
	pdflatex appendix-g.tex

appendix-h.pdf: appendix-h.tex ../preamble.tex
	pdflatex appendix-h.tex
	pdflatex appendix-h.tex

appendix-i.pdf: appendix-i.tex ../preamble.tex
	pdflatex appendix-i.tex
	pdflatex appendix-i.tex

clean:
	rm -f *.aux
	rm -f *.log
	rm -f *.out
	rm -f *.toc

distclean: clean
	rm -f *~
	rm -f module3.pdf
	rm -f appendix-a.pdf
	rm -f appendix-b.pdf
	rm -f appendix-c.pdf
	rm -f appendix-d.pdf
	rm -f appendix-e.pdf
	rm -f appendix-f.pdf
	rm -f appendix-g.pdf
	rm -f appendix-h.pdf
	rm -f appendix-i.pdf
