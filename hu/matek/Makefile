PDFS := egyenletrendszerek.pdf \
	masodfoku.pdf \
	trigonometry.pdf \
	notable-numbers.pdf


SVGS := $(shell ls *.eps | sed -e s/.eps/.svg/)


all: $(SVGS) $(PDFS)


%.svg: %.eps
	eps2svg $< $@ 


%.pdf: %.md
	pandoc $< -o $@


.PHONY: clean


clean:
	# rm *.pdf
	rm *.svg
