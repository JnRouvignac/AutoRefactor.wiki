* for [issue #28](https://github.com/JnRouvignac/AutoRefactor/issues/28):
 * **`org.eclipse.jface.text.Position` with `IDocument.addPosition(Position)`**
 * or `org.eclipse.jdt.core.dom.rewrite.ASTRewrite.track(ASTNode node)` 
* `ITextEditor.getSelectionProvider().setSelection(ISelection)`
```java
TextSelection selection = new TextSelection(position.getOffset(), position.getLength());
ITextEditor editor = ...;
editor.getSelectionProvider().setSelection(selection);
```
* `org.eclipse.core.runtime.jobs.JobGroup`, see [bug 432049](https://bugs.eclipse.org/bugs/show_bug.cgi?id=432049) for [issue #107](https://github.com/JnRouvignac/AutoRefactor/issues/107)
* `org.eclipse.jface.text.IDocumentExtension4.startRewriteSession(DocumentRewriteSessionType)`
* `DocumentUndoManager.beginCompoundChange()` and `IDocumentUndoManager.endCompoundChange()`:
```java
        IDocumentUndoManager manager = DocumentUndoManagerRegistry.getDocumentUndoManager(document);
        manager.beginCompoundChange();
        edit.apply(document);
        manager.endCompoundChange();
```