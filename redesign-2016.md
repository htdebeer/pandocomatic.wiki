After having used pandocomatic for about a year and a half, I have found some issues. I think it is time for a redesign and I will construct my ideas here.

# Issues and wishes

 1. It is unclear how pandocomatic works. It lacks any form of discoverability whatsoever.
 2. Configuring pandocomatic is not straightforward. In particular, once you have a directory tree to convert with pandoc, it is hard to see what pandocomatic configuration is used where.
 3. I mostly use it to generate a static web site, but I would like to use it more for running pandoc on my papers and such as well. It would be nice if it would work like [do-pandoc.rb](
https://heerdebeer.org/Software/markdown/paru/#specify-pandoc-options-in-a-markdown-file-itself). For example, that it would automate the use of pandoc for simple files as well as for whole directory trees.
 4. Using pandocomatic-global assets, such as templates, filters, pre/post processors, CSL files, bibliographies, and so on, is difficult. How and where do you install them? How do they interact with assets that are local to the file being processed? And what about pandoc's global or user specific assets?
 5. Sometimes it would be great if I could see what will happen if Id run pandocomatic on a file or directory, but the only way to know for sure it to run it. Of course, I can copy the whole directory and run it on the copy, but that is a hassle.
 6. When I generate my web site, I almost always immediately deploy it. It would be nice if pandocomatic could do that as well. Now I use a bash script that uses rsync for that.
 7. Add your points :-)