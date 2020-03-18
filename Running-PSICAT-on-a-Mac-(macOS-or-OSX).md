This page describes solutions and workarounds to common issues running PSICAT and the associated SchemeEditor application on a Mac (macOS/OSX).

### Security Issues
In OSX 10.7.3 "Lion", Apple introduced a security feature called [Gatekeeper](https://en.wikipedia.org/wiki/Gatekeeper_(macOS)) to help protect users from malicious software downloaded on the web. Unfortunately, legitimate software like PSICAT is also perceived as potentially dangerous by Gatekeeper.

When launching PSICAT or SchemeEditor, you may see one of the following messages:

![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_ok.png)
![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_ok_catalina.png)


To resolve this problem, right-click on the application icon and choose "Open" in the menu that pops up. You'll then see one of the following:

![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_open.png)
![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_open_catalina.png)

Choose "Open" and the application should launch. You shouldn't see this message on future launches.


### Java Issues

PSICAT and SchemeEditor depend on version 6 of the Java runtime. This version of Java was included in macOS/OSX until version 10.15 (Catalina), when it was removed.  When you try to launch PSICAT or SchemeEditor in Catalina, you'll likely see the following:

![](https://github.com/laccore/coretools/blob/master/wiki/catalina_java6.png)

Clicking "More Info..." will take you to a page where an installer can be downloaded. **However**, this installer cannot run on Catalina! Please [contact CSDCO](https://csdco.umn.edu/forms/contact-csdco) and we'll provide an installer that will run under Catalina.

