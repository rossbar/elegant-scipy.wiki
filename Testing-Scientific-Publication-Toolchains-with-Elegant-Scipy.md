# Notes

General notes from the process of trying to build `Elegant Scipy` with open-source toolchains for scientific publishing.

## [IPyPublish](https://ipypublish.readthedocs.io/en/latest/index.html)

The rationale behind using IPyPublish first is that it seems to be the most complete toolchain wrt supporting markup features (i.e. support for `rmarkdown`/`pandoc`-flavored markdown) and code-running/build features (cf. `knitr`). Also seems to support direct conversion from `.Rmd` -> `html` so in principle can be tested different static-site generator backends (in addition to `sphinx`, which seems to have quite a bit of built-in support).

 - `.Rmd` comments: Useful way for sub-selecting parts of the file for testing with build chain:
   ```yaml
   ---
   # Everything between 
   # the \-\-\-
   # and preceded by \#
   # is a comment in `pandoc`-flavored markdown
   ---
