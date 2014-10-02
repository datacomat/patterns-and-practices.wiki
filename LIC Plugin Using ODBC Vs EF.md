**LIC plugins - using ODBC Vs EF**

<br>
**The issue**
>
<br>
Services that run any ODBC transactions seem to have issues when running a mix of plugins, some of which use OBDC and others that use Entity Framework.
<br>
You cannot have a service that runs transactions with both OBDC and Entitiy Framewrok along side each other.
<br>

**Solution you found**
>
- Solution 1
<br>
A temporary measure is to run the service as a 32bit service. But this means more memory consumption.
<br>
<br>
- Solution 2
<br>
A better solution will be to make sure all the plugins that service use are updated to use EF and then update the service to use EF and the new plugin versions too.
<br>
When updating the plugins make sure to create another version of the plugin so that existing services that already use ODBC still work. The new version will use EF and when a service is ready to use EF all they need to do is update the plugin contract package to use the latest version.
<br>
<br>
- Design decision for new plugins
<br>
Whenever a new plugin is created just use EF. You do not need to worry about providing an ODBC version of your plugin.

**Developers involved**
>
- [Ali Akil](mailto:alia@datacom.co.nz)
<hr>