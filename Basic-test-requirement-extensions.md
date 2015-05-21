# API/Abstract
* [Requirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.junit/src/org/jboss/reddeer/junit/requirement/Requirement.java)

# Implementation(s)
* [CleanWorkspaceRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/cleanworkspace/CleanWorkspaceRequirement.java)
* [OpenPerspectiveRequirement](https://github.com/jboss-reddeer/reddeer/blob/master/plugins/org.jboss.reddeer.requirements/src/org/jboss/reddeer/requirements/openperspective/OpenPerspectiveRequirement.java)

# Usage
- CleanWorkspaceRequirement

It has very simple usage - just annotate test class with @CleanWorkspace annotation.
```java
package org.jboss.reddeer.snippet.test;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.requirements.cleanworkspace.CleanWorkspaceRequirement.CleanWorkspace;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
@CleanWorkspace
public class TestWithCleanWorkspaceRequirement {

	@Test
	public void testCase() {
		// here goes logic
	}
}
```
[source code](https://github.com/jboss-reddeer/reddeer/blob/master/snippets/src/org/jboss/reddeer/snippet/test/TestWithCleanWorkspaceRequirement.java)


This simple example demonstrates cleaning workspace before test cases are executed.

- OpenPerspectiveRequirement

Similar applies to OpenPerspectiveRequirement. Annotate test class with @OpenPerspective(JavaPerspective.class) annotation and Java perspective will be opened prior to test case execution.

```java
package org.jboss.reddeer.snippet.test;

import org.jboss.reddeer.eclipse.ui.perspectives.JavaPerspective;
import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.requirements.openperspective.OpenPerspectiveRequirement.OpenPerspective;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
@OpenPerspective(JavaPerspective.class)
public class TestWithOpenPerspectiveRequirement {

	@Test
	public void testCase() {
		// here goes logic
	}
}
```
[source code](https://github.com/jboss-reddeer/reddeer/blob/master/snippets/src/org/jboss/reddeer/snippet/test/TestWithOpenPerspectiveRequirement.java)


By default also Reset perspective command will be called for opened perspective. This can be disabled by setting reset parameter of the @OpenPerspective annotation to false. 
<code><pre>@OpenPerspective(value=JavaPerspective.class , reset=false)</pre></code>

See also [Writing minimal requirement](https://github.com/jboss-reddeer/reddeer/wiki/Write-minimal-requirement), [Requirements page](https://github.com/jboss-reddeer/reddeer/wiki/Requirements) and [Test configuration page](https://github.com/jboss-reddeer/reddeer/wiki/Tests-configuration)
