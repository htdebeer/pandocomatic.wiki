# Roadmap for Pandocomatic V0.2 #

UPDATE: all enhancement requests tagged for V0.2 are now implemented! For new ideas, please see [the page for version 0.3](https://github.com/htdebeer/pandocomatic/wiki/Roadmap-for-V0.3)

There are currently 3 enhancement requests tagged with V0.2:

## [Preflight + Postflight Script System](https://github.com/htdebeer/pandocomatic/issues/18) ##

This is very simple, in that having scripts which accepts arguments and run before the preprocessor (preflight) and after the postprocessor (postflight). These scripts can move files, set things up or clean up a pandocomatic run.

### Considerations

- should the preflight/postflight be part of a template or part of a file conversion (which might use a template)? 
- should the dir converter also have a preflight/postflight options defined in the `pandocomatic.yaml` configuration files in a directory? So one can create a directory to store, say, generated images in if there are any generated when converting the files in the directory.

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

### Considerations

- Try to align creating and using templates with respect to properties. Maybe introduce properties `create-template` and `use-template`, for respectively specifying templates in a configuration file and using templates in a markdown file. This would mean that the name of the template is not its key anymore, but a separate property.

  For example:
  
  ```
  create-template:
    name: blog
    parent: web
    preflight: [...]
    preprocessors: [...]
    pandoc: [...]
    postprocessors: [...]
    postflight: [...]
  ```
  This would mean that some properties, such as `parent` are only available in the `create-template` objects.
- Currently, templates build on parent templates by adding to what's already there. How can we remove something from a template? Say, I have the option "toc" defined in my "web" template, but in my "blog" I do not want it. I could create a "webbase" template that does not have a "toc" and use that to base both "web" and "blog" on, but then I probably have to repeat myself quite often.


    
   

### Implementation details: ###