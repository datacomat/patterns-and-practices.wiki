A TFS repository has been set up for the development of frameworks, tools and utilities.  This repository has been configured to use Git for the underlying source storage.

***

### Connecting to the Repository (Visual Studio)

To connect to this repository from within Visual Studio, open the Team Explorer and add the `http://dnztfds2013/tfs/sandiakl` server if not already connected.

You should then be able to add the **Datacom - AM Internal Development of Tools** repository.  You may need to be added to repository group membership(s) in order to obtain the required access.  If you think this may be the case, speak to [Jolyon](mailto:jolyond@datacom.co.nz), [Sean](mailto:seanfl@datacom.co.nz) or [Richard](mailto:richardm@datacom.co.nz).

When you have added the repository to your Visual Studio environment, Team Explorer will suggest that you Clone the repository.  Once you have done this and have a Git repository for your development, you may use the Git support integrated into Visual Studio or your preferred Git tools on that repository.

For Git use outside of Visual Studio you may need to install Git itself.

#### Potentially Useful Git Links

 * [Git](http://git-scm.com/)
 * [TortoiseGit](https://code.google.com/p/tortoisegit/)

***

### Repository Content and Organisation

In these early days of the establishment the organisation of the repository is expected to be relatively fluid as our needs evolve.

Currently the repository is organised into two main areas:

*   Frameworks
*   Test Harnesses


#### Frameworks

The **Frameworks** area contains solutions and source for frameworks and other libraries developed by us for use in applications, utilities and other frameworks.

Typically a framework will be developed as a [Portable Class Library](http://msdn.microsoft.com/en-us/library/gg597391(v=vs.110).aspx) in an effort to ensure that framework libraries are suitable for use in as wide a range of application and other project types as possible, for example on mobile devices in addition to desktop applications.


#### Test Harnesses

This area is a "scratch" development area for applications that exercise frameworks under development.