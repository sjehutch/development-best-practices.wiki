iOS apps by design are asynchronous and require a service oriented architecture (SOA). Integrations with other systems are typically through web services. These web services do the heavy processing for the apps such as searching through 100,000 records or identifying modified records need to be synced to the device. While doing this processing on the server is a good idea in an SOA, it’s more important with mobile devices for performance and battery life.

**Storyboards VS Xib VS Code**

**We recommend that all apps use storyboards and auto layout.**

We do this for a variety of reasons: The biggest reason is that Apple has made this the clear direction for the platform and as of XCode 5.1 the development tools support their goal. While code only development may be easy for simple apps, it can unnecessarily create a brittle app. In addition, apps and devices will change over time that could require interactions that aren’t as simple as the original design. Storyboards and auto layout help with supporting apps in steady state or have occasional enhancements without having to master the entire layout over and over for simple changes. This doesn’t mean that there aren’t reasons to use xibs and custom views, but they should be in more supporting roles rather than the core of the app.

**Technical Debt**

It is expected that a developer will leave the code better than they found it. Old technical debt should be fixed where possible. New technical debt should be avoided at all times unless there are constraints or bugs in dependencies that need to be handled.