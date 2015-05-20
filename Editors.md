## Api/Abstract
The main interface to interact with editors in RedDeer is `Editor` from `org.jboss.reddeer.workbench.api` plugin. Whenever you implement new editor, this is the interface to begin with.

## Implementation
* `DefaultEditor` is the most basic implementation of editors in RedDeer. This class should be used, whenever you need nothing more than basic operations (open, close, save, check whether is editor dirty, content assist, ...)
* `TextEditor` is extension of `DefaultEditor` and on top of it provides text operations for searching, selecting and altering text within this editor. This class should in general be used with eclipse editors implementing `ITextEditor`.
* `BrowserEditor`, from plugin `org.jboss.reddeer.eclipse` is extension of AbstractEditor and is used for instances of `org.eclipse.ui.internal.browser.WebBrowserEditor`. It provides standard browser operations as forward, reload, change url, ...

## Usage
```java
package org.jboss.reddeer.snippet.test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.workbench.api.Editor;
import org.jboss.reddeer.workbench.impl.editor.DefaultEditor;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class EditorTest {

  @Test
  public void test(){
    //Currently active editor will gain focus or the first available
    Editor editor = new DefaultEditor(); 
    // some logic here
    // This will save&close currently active editor
    editor.close(true); 
  }
}
```
This is the most basic test scenario. This test focuses currently active editor (editor which is currently visible), execute some desired actions and save&close the editor - `close(boolean save)`.

## QuickFix
All editors extending AbstractEditor can use QuickFix assistant. QuickFix is always invokend using proper key combination. If none is found, QuickFix assistant will fail.

## Usage
```java
package org.jboss.reddeer.snippet.test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.workbench.api.Editor;
import org.jboss.reddeer.workbench.impl.editor.DefaultEditor;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class EditorTest {

  @Test
  public void test(){
    //Currently active editor will gain focus or the first available
    Editor editor = new DefaultEditor(); 
    // some logic here
    // This will save&close currently active editor
    editor.close(true); 
  }
}
```

## CodeCompletion
All editors extending AbstractEditor can use code assistant. Code Assist is always invokend using proper key combination. If none is found, code assist will fail.

## Usage
```java
package org.jboss.reddeer.snippet.test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.workbench.api.Editor;
import org.jboss.reddeer.workbench.impl.editor.DefaultEditor;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class EditorTest {

  @Test
  public void test(){
    //Currently active editor will gain focus or the first available
    Editor editor = new DefaultEditor(); 
    // some logic here
    // This will save&close currently active editor
    editor.close(true); 
  }
}
```

## OpenOn
All editors extending AbstractEditor can use OpenOn assistant. OpenOn is always invokend using proper key combination. If none is found, OpenOn assist will fail.

## Usage
```java
package org.jboss.reddeer.snippet.test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.workbench.api.Editor;
import org.jboss.reddeer.workbench.impl.editor.DefaultEditor;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class EditorTest {

  @Test
  public void test(){
    //Currently active editor will gain focus or the first available
    Editor editor = new DefaultEditor(); 
    // some logic here
    // This will save&close currently active editor
    editor.close(true); 
  }
}
```

## Validation markers
It's also possible to check validation markers. Also As-You-Type markers are supported.

## Usage
```java
package org.jboss.reddeer.snippet.test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.workbench.api.Editor;
import org.jboss.reddeer.workbench.impl.editor.DefaultEditor;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class EditorTest {

  @Test
  public void test(){
    //Currently active editor will gain focus or the first available
    Editor editor = new DefaultEditor(); 
    // some logic here
    // This will save&close currently active editor
    editor.close(true); 
  }
}
```
