RedDeerSuite takes care of proper test initialization and configuration of tests (via annotations and configuration xml files)
### Basic testsuite
For simple use of RedDeer JUnit component, just annotate your test class as `@RedDeerSuite` like so:
```java
package org.jboss.reddeer.snippet.suite;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class Tests {

    @Test
    public void testCaseOne(){
        // here goes logic
    }

    @Test
    public void testCaseTwo(){
        // here goes logic
    }
}
```

###Basic testsuite with multiple test classes
With RedDeer you can create test suites with multiple classes the same way it is with JUnit4 (by using `@SuiteClasses` annotation)
```java
package org.jboss.reddeer.snippet.suite;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class Tests {

    @Test
    public void testCaseOne(){
        // here goes logic
    }

    @Test
    public void testCaseTwo(){
        // here goes logic
    }
}
```
### Extending RedDeerSuite
RedDeerSuite can be extended to provide pre and/or post actions (like cleanup workspace, closing startup popup shell, ...)
```java
package org.jboss.reddeer.snippet.suite;

import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
public class Tests {

    @Test
    public void testCaseOne(){
        // here goes logic
    }

    @Test
    public void testCaseTwo(){
        // here goes logic
    }
}
```
