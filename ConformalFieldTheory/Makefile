all: syllabus/cft_syllabus.pdf module-1/module1.pdf module-1/appendix-a.pdf module-1/appendix-b.pdf module-1/appendix-c.pdf module-1/appendix-d.pdf module-1/appendix-e.pdf module-1/appendix-f.pdf module-2/module2.pdf module-2/appendix-a.pdf module-2/appendix-b.pdf module-2/appendix-c.pdf module-2/appendix-d.pdf module-2/appendix-e.pdf module-3/module3.pdf module-3/appendix-a.pdf module-3/appendix-b.pdf module-3/appendix-c.pdf module-3/appendix-d.pdf module-3/appendix-e.pdf module-3/appendix-f.pdf module-3/appendix-g.pdf module-3/appendix-h.pdf module-3/appendix-i.pdf module-4/module4.pdf module-4/appendix-summary.pdf module-4/appendix-a.pdf module-4/appendix-a-extensions.pdf module-4/appendix-b.pdf module-4/appendix-c.pdf module-4/appendix-d.pdf module-4/appendix-e.pdf module-4/appendix-f.pdf deep-dives/m1-deep-dives.pdf deep-dives/m2-deep-dives.pdf deep-dives/m3-deep-dives.pdf deep-dives/m4-preparation.pdf master_document.pdf

syllabus/cft_syllabus.pdf:
	cd syllabus && $(MAKE)

module-1/module1.pdf module-1/appendix-a.pdf module-1/appendix-b.pdf module-1/appendix-c.pdf module-1/appendix-d.pdf module-1/appendix-e.pdf module-1/appendix-f.pdf:
	cd module-1 && $(MAKE)

module-2/module2.pdf module-2/appendix-a.pdf module-2/appendix-b.pdf module-2/appendix-c.pdf module-2/appendix-d.pdf module-2/appendix-e.pdf:
	cd module-2 && $(MAKE)

module-3/module3.pdf module-3/appendix-a.pdf module-3/appendix-b.pdf module-3/appendix-c.pdf module-3/appendix-d.pdf module-3/appendix-e.pdf module-3/appendix-f.pdf module-3/appendix-g.pdf module-3/appendix-h.pdf module-3/appendix-i.pdf:
	cd module-3 && $(MAKE)

module-4/module4.pdf module-4/appendix-summary.pdf module-4/appendix-a.pdf module-4/appendix-a-extensions.pdf module-4/appendix-b.pdf module-4/appendix-c.pdf module-4/appendix-d.pdf module-4/appendix-e.pdf module-4/appendix-f.pdf:
	cd module-4 && $(MAKE)

deep-dives/m1-deep-dives.pdf deep-dives/m2-deep-dives.pdf deep-dives/m3-deep-dives.pdf deep-dives/m4-preparation.pdf:
	cd deep-dives && $(MAKE)

master_document.pdf: master_document.tex preamble.tex syllabus/cft_syllabus.tex module-1/module1.tex module-1/appendix-a.tex module-1/appendix-b.tex module-1/appendix-c.tex module-1/appendix-d.tex module-1/appendix-e.tex module-1/appendix-f.tex module-2/module2.tex module-2/appendix-a.tex module-2/appendix-b.tex module-2/appendix-c.tex module-2/appendix-d.tex module-2/appendix-e.tex module-3/module3.tex module-3/appendix-a.tex module-3/appendix-b.tex module-3/appendix-c.tex module-3/appendix-d.tex module-3/appendix-e.tex module-3/appendix-f.tex module-3/appendix-g.tex module-3/appendix-h.tex module-3/appendix-i.tex module-4/module4.tex module-4/appendix-summary.tex module-4/appendix-a.tex module-4/appendix-a-extensions.tex module-4/appendix-b.tex module-4/appendix-c.tex module-4/appendix-d.tex module-4/appendix-e.tex module-4/appendix-f.tex deep-dives/m1-deep-dives.tex deep-dives/m2-deep-dives.tex deep-dives/m3-deep-dives.tex deep-dives/m4-preparation.tex
	pdflatex master_document.tex
	pdflatex master_document.tex

clean:
	cd syllabus && $(MAKE) clean
	cd module-1 && $(MAKE) clean
	cd module-2 && $(MAKE) clean
	cd module-3 && $(MAKE) clean
	cd module-4 && $(MAKE) clean
	cd deep-dives && $(MAKE) clean
	rm -f master_document.aux
	rm -f master_document.log
	rm -f master_document.out
	rm -f master_document.toc

distclean: clean
	rm -f *~
	rm -f master_document.pdf
