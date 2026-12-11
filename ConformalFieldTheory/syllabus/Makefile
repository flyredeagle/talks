all: cft_syllabus.pdf

cft_syllabus.pdf: cft_syllabus.tex ../preamble.tex
	pdflatex cft_syllabus.tex
	pdflatex cft_syllabus.tex

clean:
	rm -f cft_syllabus.aux
	rm -f cft_syllabus.log
	rm -f cft_syllabus.out
	rm -f cft_syllabus.toc

distclean: clean
	rm -f *~
	rm -f cft_syllabus.pdf
