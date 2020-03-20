This page describes solutions and workarounds to common issues running PSICAT and the associated SchemeEditor application on a Mac (macOS/OSX).

## Security Issues
### Launching PSICAT and SchemeEditor
In OSX 10.7.3 (Lion), Apple introduced a security feature called [Gatekeeper](https://en.wikipedia.org/wiki/Gatekeeper_(macOS)) to help protect users from malicious software downloaded on the web. Unfortunately, legitimate software like PSICAT is also perceived as potentially dangerous by Gatekeeper.

When launching PSICAT or SchemeEditor, you may see one of the following messages:

![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_ok.png)
![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_ok_catalina.png)


To resolve this problem, right-click on the application icon and choose "Open" in the menu that pops up. You'll then see one of the following:

![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_open.png)
![](https://github.com/laccore/coretools/blob/master/wiki/gatekeeper_open_catalina.png)

Choose "Open" and the application should launch. You shouldn't see this message on future launches.

### Creating a New Project

In macOS 10.12 (Sierra), Apple introduced a security feature called App Translocation. Apps distributed outside of the Mac App Store, such as PSICAT, are run from a randomized path. For the most part PSICAT runs normally under App Translocation, with one exception: it cannot locate the default lithology and symbol schemes located in the "resources" folder alongside PSICAT.app when a new project is being created.

When you choose the File > New > Project... menu option on a Mac using App Translocation, you'll see this:

![](https://github.com/laccore/coretools/blob/master/wiki/new_project_no_schemes.png)

To work around this issue, create your project as normal without selecting default schemes. Then, manually add default schemes with the following steps:
1. Choose the Edit > Choose Schemes... option to open the Edit Project Schemes dialog
2. Click the Add Schemes... button
3. Navigate to the resources folder within your PSICAT folder
4. Select a lithology scheme (Comprehensive or Soft Sediment) and click OK.
5. Repeat steps 2-3, then select the default symbol scheme and click OK.
6. You should now see your selected lithology and symbol scheme in the list.
7. Click OK to close the Edit Project Schemes dialog.
8. With default schemes in place, you can continue work on your project as usual.


## Java Issues
PSICAT and SchemeEditor depend on version 6 of the Java runtime. This version of Java was included in macOS/OSX until version 10.15 (Catalina), when it was removed.  When you try to launch PSICAT or SchemeEditor in Catalina, you'll likely see the following:

![](https://github.com/laccore/coretools/blob/master/wiki/catalina_java6.png)

Clicking "More Info..." will take you to a page where an installer can be downloaded. **However**, this installer cannot run on Catalina! Please [contact CSDCO](https://csdco.umn.edu/forms/contact-csdco) and we'll provide an installer that will run under Catalina.

