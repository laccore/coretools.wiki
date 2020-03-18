This page describes solutions and workarounds to common issues running PSICAT on a Mac (macOS/OSX).

### Security Issues
In OSX 10.7.3 "Lion", Apple introduced a security feature called [Gatekeeper](https://en.wikipedia.org/wiki/Gatekeeper_(macOS)) to help protect users from malicious software downloaded on the web. Unfortunately, legitimate software like PSICAT is also perceived as potentially dangerous by Gatekeeper.

After downloading PSICAT, you may see the following when you double-click the PSICAT or SchemeEditor icon:

![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_ok.png)


To resolve this problem, right-click on the application icon and choose "Open" in the menu that pops up. You'll then see the following:

![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_open.png)

Choose "Open" and PSICAT should launch. You shouldn't see this message on future launches.

