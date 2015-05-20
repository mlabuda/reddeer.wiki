RedDeer framework comes with basic support for apache tomcat server. XSD file is hosted at [[ http://www.jboss.org/schema/reddeer/ApacheServerRequirements.xsd]]. Implementing support for custom server adapter is as easy as extending the ServerRequirementBase XSD file: [[ http://www.jboss.org/schema/reddeer/ServerRequirementsBase.xsd ]] and implementing the supporting java files.

Apache Tomcat Server requirement can help you configure the server adapter in your tests. Steps are similar to the general custom requirement extension:

* annotate tests and utilize requirement and it's configuration
* create configuration xml file following xsd template
* run test with given RedDeer configuration file

## Test class annotation
```java
package org.jboss.reddeer.snippet.test;

import static org.junit.Assert.*;

import org.jboss.reddeer.eclipse.wst.server.ui.view.Server;
import org.jboss.reddeer.eclipse.wst.server.ui.view.ServersView;
import org.jboss.reddeer.eclipse.wst.server.ui.view.ServersViewEnums.ServerState;
import org.jboss.reddeer.junit.requirement.inject.InjectRequirement;
import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.requirements.server.ServerReqState;
import org.jboss.reddeer.requirements.server.apache.tomcat.ServerRequirement;
import org.jboss.reddeer.requirements.server.apache.tomcat.ServerRequirement.ApacheTomcatServer;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
@ApacheTomcatServer(state = ServerReqState.RUNNING)
public class ServerRunningTest {

	@InjectRequirement
	protected ServerRequirement requirement;

	@Test
	public void isServerRunningTest() {
		ServersView sw = new ServersView();
		sw.open();
		Server s = sw.getServer(requirement.getServerNameLabelText(requirement
				.getConfig()));
		assertTrue(s.getLabel().getState().equals(ServerState.STARTED));
	}

}
```

## Example of Server configuration file
```xml
package org.jboss.reddeer.snippet.test;

import static org.junit.Assert.*;

import org.jboss.reddeer.eclipse.wst.server.ui.view.Server;
import org.jboss.reddeer.eclipse.wst.server.ui.view.ServersView;
import org.jboss.reddeer.eclipse.wst.server.ui.view.ServersViewEnums.ServerState;
import org.jboss.reddeer.junit.requirement.inject.InjectRequirement;
import org.jboss.reddeer.junit.runner.RedDeerSuite;
import org.jboss.reddeer.requirements.server.ServerReqState;
import org.jboss.reddeer.requirements.server.apache.tomcat.ServerRequirement;
import org.jboss.reddeer.requirements.server.apache.tomcat.ServerRequirement.ApacheTomcatServer;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(RedDeerSuite.class)
@ApacheTomcatServer(state = ServerReqState.RUNNING)
public class ServerRunningTest {

	@InjectRequirement
	protected ServerRequirement requirement;

	@Test
	public void isServerRunningTest() {
		ServersView sw = new ServersView();
		sw.open();
		Server s = sw.getServer(requirement.getServerNameLabelText(requirement
				.getConfig()));
		assertTrue(s.getLabel().getState().equals(ServerState.STARTED));
	}

}
```

## Set location of RedDeer configuration
```
-Dreddeer.config=/opt/rd-conf/
```
