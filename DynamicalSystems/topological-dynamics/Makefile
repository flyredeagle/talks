all: syllabus.pdf

syllabus.pdf: syllabus.tex ../preamble.tex
	pdflatex syllabus.tex
	pdflatex syllabus.tex

clean:
	rm -f syllabus.aux
	rm -f syllabus.log
	rm -f syllabus.out
	rm -f syllabus.toc

distclean: clean
	rm -f *~
	rm -f syllabus.pdf
