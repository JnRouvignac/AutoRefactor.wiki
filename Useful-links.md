# Eclipse JDT / AST
* [Abstract Syntax Tree (Eclipse Corner Article)](http://www.eclipse.org/articles/article.php?file=Article-JavaCodeManipulation_AST/index.html)
 * [JDT Core > Manipulating Java code](http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.jdt.doc.isv%2Fguide%2Fjdt_api_manip.htm)
 * [Plugging into the workbench > plugin.xml > org.eclipse.ui.menus](http://help.eclipse.org/indigo/index.jsp?topic=/org.eclipse.platform.doc.isv/guide/workbench_cmd_menus.htm)
* Excellent presentation about JDT, design decisions, hard to discover APIs and their usage
 * [How To Train the JDT Dragon](http://fr.slideshare.net/aupsy/how-to-train-the-jdt-dragon)
* Description of how to implement refactorings with LTK
 * [Unleashing the Power of Refactoring (Eclipse Corner Article)](http://www.eclipse.org/articles/article.php?file=Article-Unleashing-the-Power-of-Refactoring/index.html)
* Describes LTK:
 * [Eclipse CDT refactoring overview and internals](http://wiki.eclipse.org/images/b/be/PTPUserDev2012_Ruegg_Refactoring.pdf)
* Describes LTK + explains transition from Eclipse 3.X code to e4 code
 * [Eclipse Architecture and Patterns](http://wiki.ifs.hsr.ch/APF/files/10_Eclipse_Architecture_and_Patterns.pdf)
* Navigating through JDT and LTK code base
 * [Eclipse Refactoring](http://people.clarkson.edu/~dhou/courses/EE564-s07/Eclipse-Refactoring.pdf)

# Misc
* [[CFG analysis puzzlers]]
* Interesting list of Legacy APIs for AutoRefactor to "fix":
 * [modernizer-maven-plugin](https://github.com/andrewgaul/modernizer-maven-plugin/blob/master/src/main/resources/modernizer.xml)

# Tools similar to AutoRefactor
* [An attempt at removing duplicate code in C / C++ code bases](http://dspeyer.dyndns.org/autorefactor.pdf)
* [clang-tidy](http://clang.llvm.org/extra/clang-tidy.html)
* [gofix](http://blog.golang.org/introducing-gofix)
* [LAMBDAFICATOR: Crossing the gap from imperative to functional programming through refactorings](http://refactoring.info/tools/LambdaFicator/)
* pfff and Codemod
 * [pfff](https://github.com/facebook/pfff) is a set of tools and OCaml APIs to write program analysis, source code indexer, code visualizations, code navigations, or style-preserving source-to-source transformations such as refactorings on source code with support for many programming langages
 * [Codemod](https://github.com/facebook/codemod) is a tool/library to assist you with large-scale codebase refactors that can be partially automated but still require human oversight and occasional intervention
 * If I had found these tools, I may never have started AutoRefactor
* Eclipse plugins for Java code:
 * The Unnecessary Code Detector: [UCDetector](http://www.ucdetector.org/), an Eclipse plugin that reduces visibility of fields, methods, types, etc. and can suggest when to use final for fields. Done by Johannes Neubauer
 * [jDeodorant](http://java.uom.gr/~jdeodorant/index.php?option=com_content&view=category&layout=blog&id=30&Itemid=58)
   * Giri Panamoottil Krishnan, and Nikolaos Tsantalis, "Unification and Refactoring of Clones," IEEE CSMR-WCRE 2014 Software Evolution Week (CSMR-WCRE'2014), Antwerp, Belgium, February 3-7, 2014.
 * [Spartan Refactoring](https://bitbucket.org/alkhimey/spartanrefactoring), an Eclipse plugin that has the same goals as AutoRefactor but with a bit less features. Done by [Artium Nihamkin](http://www.nihamkin.com).
   * Based on [Spartan programming](http://ssdl-wiki.cs.technion.ac.il/wiki/index.php/Spartan_programming) by [Itay Maman](http://www.cs.technion.ac.il/~imaman/)
    * Jeff Atwood speaks about [Spartan programming](http://blog.codinghorror.com/spartan-programming/) also in [Code smaller](http://blog.codinghorror.com/code-smaller/) and [The Best Code is No Code At All](http://blog.codinghorror.com/the-best-code-is-no-code-at-all/).
 * [Tane eclipse refactorings](http://www.stateofflow.com/projects/81/tane-eclipse-refactorings). Done by Lance Walton and Channing Walton.

# How to write AutoRefactor tools for other languages
* C/C++: Eclipse CDT,  clang
* Python: https://docs.python.org/2/library/ast.html
* JavaScript: Eclipse JSDT

# Inspiring practices for writing more readable code
The following books/articles/videos are inspiring, I do not say all recommendations must absolutely be followed, but many things are looking right:
* _Refactoring: Improving the Design of Existing Code_, by [Martin Fowler](http://en.wikipedia.org/wiki/Martin_Fowler)
* _Clean Code: A Handbook of Agile Software Craftsmanship_, by [Robert C. Martin, alias Uncle Bob](https://en.wikipedia.org/wiki/Robert_Cecil_Martin)
* _Object Calisthenics_, 9 steps to better software design today, by Jeff Bay
* [_Seven Ineffective Coding Habits of Many Programmers_](http://vimeo.com/97329157), [Kevlin Henney](https://en.wikipedia.org/wiki/Kevlin_Henney)
* [Spartan programming](http://ssdl-wiki.cs.technion.ac.il/wiki/index.php/Spartan_programming) by [Itay Maman](http://www.cs.technion.ac.il/~imaman/)

# Bibliography
* [Reconciling manual and automatic refactoring](http://www4.ncsu.edu/~xge/BeneFactor/reconcile.pdf)
* [Interesting refactoring exercises](http://fr.slideshare.net/janevegeorge/automated-refactoring)
* [Refactoring research homepage](http://refactoring.info)
* [Sixth ACM Workshop on Refactoring Tools](http://refactoring.info/WRT13)
* [Similar to my extract method: Maintaining Clones through Eclipse Refactoring Extensions](http://gray.cs.ua.edu/pubs/wrt-2009-robert.pdf)
* Search for PDF: "Identification of extract method refactoring opportunities for the decomposition of methods"