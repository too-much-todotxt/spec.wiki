History of todo.txt

The todo.txt specification was first documented/published circa 2006 on lifehacker.com (note screenshots missing, use archive.org http://web.archive.org/web/20090124143441/http://lifehacker.com/software/top/geek-to-live--list-your-life-in-txt-166299.php) (later todotxt.com, also missing see http://web.archive.org/web/20090126130822/http://todotxt.com/) by [Gina Trapani](https://github.com/ginatrapani).

Discussion and refinement occurred in Yahoo Groups, but all data is missing.

Some project work was performed in a Google Code project https://code.google.com/archive/p/todotxt/, no longer available

todotxt.org came into being TODO

The todo.sh (bash?) shell script was eventually moved to GitHub, the original project https://github.com/ginatrapani/todo.txt-cli has been deleted and now auto redirects to https://github.com/todotxt/todo.txt-cli

todo.txt-cli contained a wiki, the oldest version of a formal specification I could find. This now lives in https://github.com/todotxt/todo.txt-cli/wiki - however the history of the specification is not immediately visible due to deletions and editing.

This project, https://github.com/too-much-todotxt/spec is an import of that history limited to the spec as well as importing in the diagram that was linked in the later versions of the spec from George Snyder's https://github.com/snydergd/snydergd.github.io repo.

    git checkout https://github.com/todotxt/todo.txt-cli.wiki.git
    cd todo.txt-cli.wiki
    git fast-export HEAD -- The-Todo.txt-Format* > ..\todo.txt-cli.wiki_spec.fast-export
    cd ..

    # copy todo.txt-cli.wiki_spec.fast-export todo.txt-cli.wiki_spec.fast-export_rename
    # delete from line 3114 on wards, i.e. do not have new essetially empty  The-Todo.txt-Format.md  and  deleted ?The-Todo.txt-Format.textile
    # them replace all references to ".textile" to ".md" so as to avoid need to rename file later

    mkdir spec_md
    cd spec_md
    git init
    git fast-import < ..\todo.txt-cli.wiki_spec.fast-export_rename
    git checkout master
    cd ..

    git clone https://github.com/snydergd/snydergd.github.io.git
    git fast-export HEAD -- todo.txt_summary* > ..\snydergd_todo.txt_summary_image.fast-export
    cd ..

    mkdir todo_images
    cd todo_images
    git init
    git fast-import < ..\snydergd_todo.txt_summary_image.fast-export
    git checkout master
    cd ..

    # import image into spec repo
    cd spec_md
    git pull --allow-unrelated-histories ..\todo_images

Then the textile file was automatically converted with Pandoc, and then some manual clean-up applied.
