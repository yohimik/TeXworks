# Install the compiler and Russian language support with brew install texlive.
name := Semyon-Fedyukovich

.PHONY: all
all: $(name).pdf $(name)-ru.pdf

$(name)-ru.pdf: engine = xelatex
engine = pdflatex

%.pdf: %.tex
	mkdir -p out
	$(engine) -interaction=nonstopmode -halt-on-error -output-directory=out $<
	$(engine) -interaction=nonstopmode -halt-on-error -output-directory=out $<
	cp out/$@ $@
