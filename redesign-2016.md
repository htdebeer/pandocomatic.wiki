After having used pandocomatic for about a year and a half, I have found some issues. I think it is time for a redesign and I will construct my ideas here.

The basis of pandocomatic stays the same: *automating the use of pandoc*.

# Issues and wishes

 1. It is unclear how pandocomatic works. It lacks any form of discoverability whatsoever.
 2. Configuring pandocomatic is not straightforward. In particular, once you have a directory tree to convert with pandoc, it is hard to see what pandocomatic configuration is used where.
 3. I mostly use it to generate a static web site, but I would like to use it more for running pandoc on my papers and such as well. It would be nice if it would work like [do-pandoc.rb](
https://heerdebeer.org/Software/markdown/paru/#specify-pandoc-options-in-a-markdown-file-itself). For example, that it would automate the use of pandoc for simple files as well as for whole directory trees.
 4. Using pandocomatic-global assets, such as templates, filters, pre/post processors, CSL files, bibliographies, and so on, is difficult. How and where do you install them? How do they interact with assets that are local to the file being processed? And what about pandoc's global or user specific assets? It probably is best to keep in line and build on how Pandoc handles assets, if possible.
 5. Sometimes it would be great if I could see what will happen if Id run pandocomatic on a file or directory, but the only way to know for sure it to run it. Of course, I can copy the whole directory and run it on the copy, but that is a hassle.
 6. When I generate my web site, I almost always immediately deploy it. It would be nice if pandocomatic could do that as well. Now I use a bash script that uses rsync for that.
 7. Add your points :-)

# Current ideas on potential solutions

- Use subcommands with pandocomatic (à la git, apt, and the like) so that a user has more of a conversation with pandocomatic detailing specifics. A help subcommand could work for discoverability. You could have separate subcommands to run "do-pandoc.rb" on a file or generate a static site of a directory tree. There could be a command to deploy. One to configure or set-up a new pandocomatic file or tree. Some to manage assets. But in the end it is all about *automatic the use of pandoc*.
- Have an interactive mode of sorts asking for confirmation and offering possible suggestions for improvements. With a "quiet" flag this could be suppressed.
- Keep it simple: given a configuration pandocomatic does

        input-file | preprocessor_0 | ... | preprocessor_N | pandoc -> json | filter_0 | ... | filter_N | pandoc -> output | postprocessor_0 | ... postprocessor_N | output-file

  where the middle part is basic pandoc with filters. Pandocomatic adds the pre- and postprocessors parts. But in the end it is one stream of an input file filtering through all kinds of processors into an output file. For a directory, this process is execute for each file and sub directory (if so configured, of coure).
- In line with do-pandoc.rb, it would be great to have configuration inside pandoc markdown files, as well as in pandocomatic.yaml files in directories. 

## Technical matters

- Create tests for everything so pandocomatic is easier to maintain
- Build on [paru](https://heerdebeer.org/Software/markdown/paru/), I didn't build it for nothing :-)
- Support pandoc 1.18 and later. Pandocomatic is still alpha software, so do not worry about breaking API. Then again, if backwards compatibility is possible, go for it.