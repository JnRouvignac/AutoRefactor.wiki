[Source](http://autorefactor.org/ "Permalink to Automatically refactor entire code bases!")

# Automatically refactor entire code bases!

> **AutoRefactor is no longer planned to be released, it is planned to be [merged in Eclipse](https://bugs.eclipse.org/bugs/show_bug.cgi?id=551614). So update your Eclipse or install the development version of AutoRefactor.**

## About
The AutoRefactor project delivers free software that automatically refactor code bases.

The aim is to fix language/API usage in order to deliver smaller, more maintainable and more expressive code bases.

The first software will be an Eclipse plugin to automatically refactor Java code bases. License will be dual licensed under EPLv1.0 and GPLv3+.

## Why?

After years working in different large code bases, I (Jean-Noël Rouvignac) got tired of spending too much time applying the same code cleanups again and again. In addition, tools like [SonarQube™][1] (providing their own Java analyzer and also supporting the aggregation of [FindBugs™][2], [Checkstyle][3] and [PMD][4]) are fantastic, but they do not not help fix the thousand warnings you can find in legacy code bases.

I decided I had spent too much time on manually doing these changes, so I tried using [regular expressions][5]. They work great for some code transforms, but can only do so much: they do not understand the language semantics, reapplying them again and again consumes time, they sometimes fail to execute due to too much complexity. I then sought for better and libre solutions, but found none. This is when I started AutoRefactor.

[Software rots][6], particularly if the developers in charge do not care enough. Software has to be nurtured like a [garden][7]. Other causes for software rot are:

* developers lack of knowledge of the language in use and its features/idioms
* developers habits coming from other languages (any C programmers around?)
* new language features get added, but the code base lags behind
* incomplete automatic changes are applied
* short deadlines, lack of investment in the software, lack of stakeholder support for reducing the technical debt

## Goals

* Easier maintenance
* Modernized code base
* Leaner and more compact code base
* Performance improvements

## Features

Look at the [samples][8] showcasing each refactorings available in AutoRefactor.  
The samples are extracted from the unit tests suite.

## Install

### The development version

AutoRefactor release is outdated so the current dev state is the best solution:

1. Download [org.autorefactor.plugin.ui-1.3.0-SNAPSHOT.jar.txt](https://github.com/JnRouvignac/AutoRefactor/files/4920626/org.autorefactor.plugin.ui-1.3.0-SNAPSHOT.jar.txt) and [org.autorefactor.plugin-1.3.0-SNAPSHOT.jar.txt](https://github.com/JnRouvignac/AutoRefactor/files/4920627/org.autorefactor.plugin-1.3.0-SNAPSHOT.jar.txt)
1. Remove the `.txt` extension
1. Put the files in your `eclipse/dropins` folder
1. Launch Eclipse

### From the Eclipse marketplace

Drag to your running Eclipse workspace to install AutoRefactor: ![Drag to your running Eclipse workspace to install AutoRefactor][15]

### From AutoRefactor update site

#### stable release

* Go to `Menu` > `Help` > `Install New Software...`
* Click the `Add...` button on the right
* Enter "_AutoRefactor Releases_" in the `Name` field
* Enter "_http://autorefactor.org/releases/_" in the `Location` field
* Select `Programming Languages` > `AutoRefactor`
* Click the `Next >` button at the bottom
* Click the `Next >` button at the bottom
* Accept the terms of the license agreement
* Click the `Finish` button at the bottom.

#### nightly (maybe unstable)

For more adventurous users, nightlies (potentially unstable) are available at "_http://autorefactor.org/nightly/_".

## Usage

There are several ways to use AutoRefactor:

* Open a Java file, then type `Shift+Alt+Y` to automatically refactor the code
* In the package explorer, you can also select one or several Java files, packages or Java projects and type `Shift+Alt+Y`. The AutoRefactor plugin will apply the refactorings to all the selected Java files, or to the Java files located under the selected packages or under the Java projects.

Alternatively, you can open a Java file, or select one or several files, packages or Java project, then right-click > `AutoRefactor`, then:

* `Automatic refactoring` will automatically refactor the code
* `Choose refactorings...` will allow to choose which refactorings to automatically apply
You can see which changes have been applied in the "[Git Perspective][9]" (git) or the "[Team Synchronizing][10]" perspective (CVS, Subversion). You can also see which changes have been applied by looking at individual files [Local history][11], and comparing the last revision with the previous revision.

### Best practices

#### Choose the right time
* Wait for the frozen zones
* Prefer the beginning of coding iteration
* Cleanup the code before a review or a test

#### Cleanup the right code
* Start to cleanup test code
* Continue the cleanup on code well covered by tests

#### Do the right commits
* Commit the cleanup results in separate commits
* Do not merge automatic cleanups and handy cleanups

#### Choose the right rules
* Start to cleanup with the less dangerous rules; avoid the rules with "may change the behavior" in their description
* Run the remaining rules; as most of the code has been cleaned up, it becomes easy to review
* Reapply all the rules as some cleanups can become available after the previous cleanups

You can also organize a weekly _cleanup-learning_. You choose a rule, you clean the code, you push and then you gather your team to explain the best practice the rule is related to. It will:
* Improve your knowledge
* Improve your code
* Use the code as example
* Avoid bad copy/paste from bad pattern
* Ease any merge conflicts as people know exactly what have been changed

Developers are responsible for what they commit.

Since _[each commit should have a single purpose][12]_, it is recommended to _separate_ code refactorings from features/bug fixes, and commit them separately from each other. See Martin Fowler's [Preparatory refactoring][13] from [Workflows of Refactoring][14].

## News

### 2018-06-30 - v1.2.0 is out!

Now AutoRefactor supports Java 5 -> Java 8 (not Java 9). AutoRefactor runs on Eclipse Mars and above.

## Contribute

How to [Contribute][16]

## Support

Please support this project if it was useful to you. Consider the alternative: how much would it cost you to manually fix all the code?

Ideas:

* Donate the amount of technical debt you saved by using AutoRefactor,
* Donate 1$ per 10 lines of code removed,
* ...

Please contact me if you would like to sponsor a feature.

## Community

* Contribute refactoring ideas
* Test new refactorings on mature code bases

### Developers corner

#### Easy hacks

* Contribute new refactorings

#### Ideas

* Turn refactorings into proper [Eclipse extension points](http://help.eclipse.org/helios/index.jsp?topic=%2Forg.eclipse.jdt.doc.isv%2Freference%2Fextension-points%2Findex.html): [cleanups, save actions](http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.jdt.doc.isv%2Fguide%2Fjdt_api_contributing_a_cleanup.htm) or quick fixes
* [Pick an issue on GitHub](https://github.com/JnRouvignac/AutoRefactor/issues)
* Develop automatic refactoring for other languages:
    * C/C++ via the [Eclipse CDT DOM](http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.cdt.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fcdt%2Fcore%2Fdom%2Fast%2Fpackage-summary.html) or via [clang](http://clang.llvm.org/)
        * Note: [LLVM](http://llvm.org/) project provides [clang-modernize](http://clang.llvm.org/extra/clang-modernize.html) to refactor codebases to use modern constructs allowed by the much improved [C++11](http://en.wikipedia.org/wiki/C%2B%2B11) and [clang-tidy](http://clang.llvm.org/extra/clang-tidy.html) to detect and fix issues in C++ code bases.
    * PHP via the [Eclipse PDT DOM](http://eclipsesourcecode.appspot.com/jsrcs/org.eclipse.php.internal.core.compiler.ast.nodes.package.html)
    * JavaScript via the [Eclipse JSDT DOM](http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.wst.jsdt.doc%2Freference%2Fapi%2Forg%2Feclipse%2Fwst%2Fjsdt%2Fcore%2Fpackage-summary.html)
    * Go like [`gofix`](http://golang.org/cmd/go/#hdr-Run_go_tool_fix_on_packages)
    * Python via the [`ast.NodeTransformer`](https://docs.python.org/3.4/library/ast.html#ast.NodeTransformer) class
    * C#: Consider contributing to [SonarLint for Visual Studio](http://vs.sonarlint.org/) which provides automatic fixes for rule violations

## Links

#### Tools

* [Eclipse Java development tools (JDT)][17], the base for this plugin
* [UCDetector: Unnecessary Code Detector](http://www.ucdetector.org), eclipse plugin that finds unnecessary (dead) public java code; suggests to the reduce visibility of methods, fields, classes; and make fields final. It offers to fix the reported issues in a batch mode.
* [FindBugs™][2] and [fb-contrib™][19], bytecode-based software flaw finder for Java programs
* [Checkstyle][3], coding conventions checker for Java programs
* [PMD][4], source-based software flaw finder for Java programs
* [SonarQube™][1] provides its own Java static analyzer and also support the aggregation of the results of the precedent three software in a unified and coherent interface. It adds code coverage measurement and computes a lot of useful source code metrics. It is very useful for managing the health of source code and technical debt.
* [walkmod][20], a tool for Java source code that share common goals with AutoRefactor
* [Coccinelle][21], a fantastic source of inspiration for automated source-to-source transformations
    * [Pfff][22], a continuation of Coccinelle that can be used with several languages

#### Library

Find here several books inspiring everyday how and why this plugin is written:

* The book Refactoring: Improving the Design of Existing Code by Martin Fowler, Kent Beck, John Brant, William Opdyke, Don Roberts and [refactoring.com][23], its companion website
* The book Design Patterns: Elements of Reusable Object-Oriented Software by Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides
* The quote

> Programming is the art of telling another human being what one wants the computer to do.

by Donald Knuth

###### Trademarks

Oracle and Java are registered trademarks of Oracle and/or its affiliates. Other names may be trademarks of their respective owners.

![Creative Commons Attribution-ShareAlike 3.0 logo][24] This website is (C) 2013-2018 The AutoRefactor project and is licensed under the terms of the [Creative Commons Attribution-ShareAlike 3.0][25]

[1]: http://www.sonarqube.org
[2]: http://findbugs.sourceforge.net
[3]: http://checkstyle.sourceforge.net
[4]: http://pmd.sourceforge.net
[5]: http://en.wikipedia.org/wiki/Regular_expression
[6]: http://en.wikipedia.org/wiki/Software_rot
[7]: http://www.chrisaitchison.com/2011/05/03/you-are-not-a-software-engineer
[8]: html/samples.html
[9]: http://wiki.eclipse.org/EGit/User_Guide#Git_Perspective_and_Views
[10]: http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-115.htm&cp=0_3_16_2
[11]: http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2FgettingStarted%2Fqs-55.htm
[12]: https://homes.cs.washington.edu/~mernst/advice/version-control.html
[13]: http://martinfowler.com/articles/workflowsOfRefactoring/#preparatory
[14]: http://martinfowler.com/articles/workflowsOfRefactoring
[15]: https://marketplace.eclipse.org/sites/all/themes/solstice/_themes/solstice_marketplace/public/images/btn-install.png
[16]: https://github.com/JnRouvignac/AutoRefactor/blob/master/CONTRIBUTING.md
[17]: http://www.eclipse.org/jdt/
[19]: http://fb-contrib.sourceforge.net
[20]: http://walkmod.com/
[21]: http://coccinelle.lip6.fr/
[22]: https://github.com/facebook/pfff
[23]: http://www.refactoring.com/
[24]: http://i.creativecommons.org/l/by-sa/3.0/88x31.png
[25]: http://creativecommons.org/licenses/by-sa/3.0/