PDFS := $(shell ls *.md | sed -e s/.md/.pdf/)


all: $(PDFS)


%.pdf: %.md
	pandoc $< -o $@


.PHONY: clean


clean:
	rm *.pdf
