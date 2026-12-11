all: module4.pdf appendix-summary.pdf appendix-a.pdf appendix-a-extensions.pdf appendix-b.pdf appendix-c.pdf appendix-d.pdf appendix-e.pdf appendix-f.pdf

module4.pdf: module4.tex ../preamble.tex
	pdflatex module4.tex
	pdflatex module4.tex

appendix-summary.pdf: appendix-summary.tex ../preamble.tex
	pdflatex appendix-summary.tex
	pdflatex appendix-summary.tex

appendix-a.pdf: appendix-a.tex ../preamble.tex
	pdflatex appendix-a.tex
	pdflatex appendix-a.tex

appendix-a-extensions.pdf: appendix-a-extensions.tex ../preamble.tex
	pdflatex appendix-a-extensions.tex
	pdflatex appendix-a-extensions.tex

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

clean:
	rm -f *.aux
	rm -f *.log
	rm -f *.out
	rm -f *.toc

distclean: clean
	rm -f *~
	rm -f module4.pdf
	rm -f appendix-summary.pdf
	rm -f appendix-a.pdf
	rm -f appendix-a-extensions.pdf
	rm -f appendix-b.pdf
	rm -f appendix-c.pdf
	rm -f appendix-d.pdf
	rm -f appendix-e.pdf
	rm -f appendix-f.pdf
