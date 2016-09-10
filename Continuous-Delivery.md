### Anatomy of the Deployment Pipeline

> What we end up with is (in lean parlance) a pull system. Testing teams deploy builds into testing environments themselves, at the push of a button. Operations can deploy builds into staging and production environments at the push of a button. Developers can see which builds have been through which stages in the release process, and what problems were found. Managers can watch such key metrics as cycle time, throughput, and code quality. As a result, everybody in the delivery process gets two things: access to the things they need when they need them, and visibility into the release process to improve feedback so that bottlenecks can be identified, optimized, and removed. This leads to a delivery process which is not only faster but also safer.

####

> you should be able to deploy the same binaries to every environment so you can ensure that the thing that you release is the same thing that you tested. 

####

> It is essential to use the same process to deploy to every environment, whether a developer or analyst’s workstation, a testing environment, or production, in order to ensure that the build and deployment process is tested effectively. 

### Automated Acceptance Testing

> Test implementations that refer directly to the application’s API or UI are brittle, and even small changes to the UI will immediately break all the tests referring to the changed UI element. It’s not uncommon to see huge swathes of such acceptance test suites break when a single UI element changes.

####

> If your application is well designed, the GUI layer represents a clearly defined collection of display-only code that doesn’t contain any business logic of its own. In this case, the risk associated with bypassing it and writing tests against the layer of code beneath it may be relatively small.

### Testing Nonfunctional Requirements

> A similar strategy can be useful for protecting known performance hot spots from getting worse over time as the code develops. When such a hot spot is identified, create a “guard test” that runs very quickly as part of you commit test cycle. Such tests act as a kind of performance smoke test—they aren’t going to tell you that your application meets all of its performance criteria, but they may highlight trends in the wrong direction and let you tackle them before they become a problem. However, watch out that you don’t introduce untrustworthy tests that fail intermittently with this strategy.

### Deploying and Releasing Applications

> Use the same process to deploy to every environment, including production.

####

> It should then be possible to choose one of these builds and press a button to have it deployed. This process is known as promotion. Promoting builds at the press of a button is what turns the deployment pipeline into a pull system, giving everybody involved in the delivery process the ability to manage their own work.

####

> The person or team doing the testing should have a way to select which version of the application they want to deploy into their testing environment.

####

> In the case of service-oriented architectures and componentized applications, all the services or components forming the application need to be promoted together.

####

> The People Who Do the Deployment Should Be Involved in Creating the Deployment Process.

> Often, deployment teams are asked to deploy systems that they have not had any hand in developing. They are given a CD and a sheaf of photocopied papers, with vague instructions like “Install SQL Server.”

> Things Go Better When Development and Operations Are Friends.

### Managing Infrastructure and Environments

> Middleware, whether web servers, messaging systems, or commercial off-the-shelf software (COTS), can be decomposed into three parts: binaries, configuration, and data. The three have different lifecycles which makes it important to treat them independently.

> In our view, no technology can be considered genuinely enterprise ready unless it is capable of being deployed and configured in an automated way. If you can’t keep vital configuration information in versioned storage and thus manage changes to in a controlled manner, the technology will become an obstacle to delivering high-quality results.

### Managing Data

> However, unlike commit tests, we do not recommend using application code or database dumps to put the application into the correct initial state for the test. Instead, in keeping with the system-level nature of the tests, we recommend using the application’s API to put it into the correct state.

### Managing Components and Dependencies

#### Hide New Functionality Until It Is Finished

> Writing software in this way requires a certain amount of planning, careful architecture, and disciplined development.

#### Branch by Abstraction

> This pattern is an alternative to branching when you need to make a large-scale change to an application. Instead of branching, an abstraction layer is created over the piece to be changed. A new implementation is then created in parallel with the existing implementation, and then when it is complete, the original implementation and (optionally) the abstraction layer are removed.

#### Pipeline Dependencies Graph

> All of the triggers are automatic, with the exception of deployments to the manual testing and production environments, which are generally manually authorized. 