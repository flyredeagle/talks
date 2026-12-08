all: syllabus/cft_syllabus.pdf module-1/module1.pdf module-1/appendix-a.pdf module-1/appendix-b.pdf module-1/appendix-c.pdf module-1/appendix-d.pdf module-1/appendix-e.pdf module-1/appendix-f.pdf master_document.pdf

syllabus/cft_syllabus.pdf:
	cd syllabus && $(MAKE)

module-1/module1.pdf module-1/appendix-a.pdf module-1/appendix-b.pdf module-1/appendix-c.pdf module-1/appendix-d.pdf module-1/appendix-e.pdf module-1/appendix-f.pdf:
	cd module-1 && $(MAKE)

master_document.pdf: master_document.tex preamble.tex syllabus/cft_syllabus.tex module-1/module1.tex module-1/appendix-a.tex module-1/appendix-b.tex module-1/appendix-c.tex module-1/appendix-d.tex module-1/appendix-e.tex module-1/appendix-f.tex
	pdflatex master_document.tex
	pdflatex master_document.tex

clean:
	cd syllabus && $(MAKE) clean
	cd module-1 && $(MAKE) clean
	rm -f master_document.aux
	rm -f master_document.log
	rm -f master_document.out
	rm -f master_document.toc

distclean: clean
	rm -f *~
	rm -f master_document.pdf
