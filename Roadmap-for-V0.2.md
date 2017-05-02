# Roadmap for Pandocomatic V0.2 #

There are currently 3 enhancement requests tagged with V0.2:

## [Preflight + Postflight Script System](https://github.com/htdebeer/pandocomatic/issues/18) ##

This is very simple, in that having scripts which accepts arguments and run before the preprocessor (preflight) and after the postprocessor (postflight). These scripts can move files, set things up or clean up a pandocomatic run.

### Implementation details: ###

## [Better Metadata management?](https://github.com/htdebeer/pandocomatic/issues/16) ##

Currently we can use Pandoc command line arguments to define metadata in Pandocomatic. Panzer has a very elegant metadata system, where I believe the AST is used. The question is whether it is worth allowing setting metadata via the AST or is the command line method good enough? 

### Implementation details: ###

## [Template Inheritance](https://github.com/htdebeer/pandocomatic/issues/15) ##
The basic idea is that often templates are very similar apart from a couple of differences. So it would be cool if one could inherit a parent template, then only specify the differences:

```yaml
templates:
  base:
    preprocessors: []
    pandoc:
      from: markdown
      to: html5
      standalone: true
      bibliography: core.bib
      csl: apa.csl
      filter: pandoc-citeproc
      dpi: 300
      toc: false
    postprocessors: []
  article-odt:
    parent: base
    pandoc:
      to: odt
  article-docx:
    parent: base
    pandoc
      to: docx
```

This would be a nice way to manage templates, reusing a base set of settings then changing just what is needed. 

### Implementation details: ###