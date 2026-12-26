PDFS := interface-class-object.pdf \
	managing-resources.pdf \
	interface-class-object.pdf \
	odd-nuggets-sw-testing.pdf


all: $(PDFS)


%.pdf: %.md
	pandoc $< -o $@


.PHONY: clean


clean:
	# rm *.pdf
	rm *.svg
