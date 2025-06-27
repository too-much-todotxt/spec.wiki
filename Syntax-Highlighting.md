Tools with built-in (and plugin/extension) todo.txt syntax highlighting (and potentially auto-formatting/completion).

## Sample todo.txt file

Contents of https://github.com/too-much-todotxt/spec/blob/main/todo_example.txt

```todo
-*- coding: utf-8 -*-
Ensure https://github.com/too-much-todotxt/spec/wiki/Syntax-Highlighting#sample-todotxt-file is up-to-date
(A) Call Mom @Phone +Family
(A) 2025-06-09 Call Dad @Phone +Family
x 2025-06-09 2025-06-09 Call Sister @Phone +Family pri:A
(A) Schedule annual checkup +Health
x 2025-06-09 2025-06-09 Outline chapter 4 +Novel @Computer pri:B
(B) Outline chapter 5 +Novel @Computer
(B) 2025-06-09 Outline chapter 6 +Novel @Computer
(C) Add cover sheets @Office +TPSReports
Plan backyard herb garden @Home
Pick up milk @GroceryStore
Research self-publishing services +Novel @Computer
(D) d priority
(E) e priority
(F) f priority
(G) g priority
(Z) z priority
Check status of order number 123456-12-11-121 do not match date
Check status of order number 123456-12-11-33 do not match date
(D not match priority) test
write down friends birthday of 1901-02-03
(E) key:value immediately after a priority
buy new USB hardrive p:1
write up report p:5
p:3 something else to do
blocks:p1 put money in bank key:value
2025-01-12 note backup due:2025-01-31 hide:1 rec:1b rec2:+2w p:2 blocks:p5
Unicode key values emjoi:😜 smile:😀
Check notification at https://someserver.com @Office
Email someone@somecompany.com about that thing @Office @Computer
x 2025-01-12 2025-01-12 calendar backup
x Download Todo.txt mobile app @Phone
x Get Tetanus shot +Health
x Buy malaria tablets +ExoticVacation
```

## vim

  * Vim
      * https://github.com/Calder-Ty/todotext.vim
https://github.com/tomtom/ttodo_vim NOTE links to other vim scripts/plugins
      * https://github.com/freitass/todo.txt-vim
          * Fork https://gitlab.com/dbeniamine/todo.txt-vim with project sorting
          * https://github.com/dbeniamine/todo.txt-vim
      * https://github.com/sideshowcoder/vimtodotxt
      * http://johngodlee.xyz/posts/2022-06-20-todo/

## Markor

  * [Markor](https://github.com/gsantner/markor) under android
      * Colors https://github.com/gsantner/markor/blob/master/app/src/main/java/net/gsantner/markor/format/todotxt/TodoTxtBasicSyntaxHighlighter.java#L13

            COLOR_CATEGORY = 0xef6C00;  # #ef6C00 https://www.color-hex.com/color/ef6C00  orange - https://convertingcolors.com/hex-color-EF2929.html
            COLOR_CONTEXT =  0x88b04b;  # #88b04b https://www.color-hex.com/color/88b04b  green

            COLOR_PRIORITY_A = 0xEF2929;  # #EF2929 https://www.color-hex.com/color/EF2929  red
            COLOR_PRIORITY_B = 0xd16900;  # #d16900 https://www.color-hex.com/color/d16900  orange/brown
            COLOR_PRIORITY_C = 0x59a112;  # #59a112 https://www.color-hex.com/color/59a112  green
            COLOR_PRIORITY_D = 0x0091c2;  # #0091c2 https://www.color-hex.com/color/0091c2  blue
            COLOR_PRIORITY_E = 0xa952cb;  # #a952cb https://www.color-hex.com/color/a952cb  purple
            COLOR_PRIORITY_F = 0x878986;  # #878986 https://www.color-hex.com/color/878986  gray/grey

            COLOR_DONE_DARK =  0x999d9d9d;  # #9d9d9d https://www.color-hex.com/color/9d9d9d  gray/grey
            COLOR_DONE_LIGHT = 0x993d3d3d;  # #3d3d3d https://www.color-hex.com/color/3d3d3d  almost black
            COLOR_DATE_LIGHT = 0xcc6d6d6d;  # #6d6d6d https://www.color-hex.com/color/6d6d6d  gray/grey
            COLOR_DATE_DARK =  COLOR_DONE_DARK;

## scintillua / SciTE

  * [scintillua](https://github.com/orbitalquark/scintillua) as used by scintillua plugin to SciTE and [vis editor](https://sr.ht/~martanne/vis/),
      * https://github.com/orbitalquark/scintillua/issues/134

## Misc

Include add-ons and plugins

  * [gedit](https://github.com/edusantana/todo-txt-gedit-highlight)
  * [Kate](https://github.com/fpersson/kate-todo)
  * [bat](https://github.com/sharkdp/bat)
  * [Sublime Text](https://github.com/dertuxmalwieder/SublimeTodoTxt)
  * [Visual Code](https://github.com/robarnolddev/todo-txt)
      * https://github.com/dunstontc/vscode-todotxt
      * https://github.com/davraamides/todotxt-mode **NOTE** non-conforming extended syntax rules implementation. For example, it supports leading spaces for prior and done (presumably for nested tasks)
  * [Nova](https://github.com/coderchrismills/NovaExtensions/tree/main/Todo-txt/todo.txt.novaextension)
  * [TextMate Bundle](https://github.com/sideshowcoder/tmTodoTXT)
  * [Atom](https://github.com/todotxt/language-todotxt)



Also see:

  * https://github.com/too-much-todotxt/spec/issues/25
