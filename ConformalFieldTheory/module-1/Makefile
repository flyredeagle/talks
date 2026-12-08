all: module1.pdf appendix-a.pdf appendix-b.pdf appendix-c.pdf appendix-d.pdf appendix-e.pdf appendix-f.pdf

module1.pdf: module1.tex ../preamble.tex
	pdflatex module1.tex
	pdflatex module1.tex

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

clean:
	rm -f *.aux
	rm -f *.log
	rm -f *.out
	rm -f *.toc

distclean: clean
	rm -f *~
	rm -f module1.pdf
	rm -f appendix-a.pdf
	rm -f appendix-b.pdf
	rm -f appendix-c.pdf
	rm -f appendix-d.pdf
	rm -f appendix-e.pdf
	rm -f appendix-f.pdf
