Validate all input against a whitelist:
<br/>
URL vetting:
<br/>
```
var newUrl = Request.QueryString["Url"];
if (!Uri.IsWellFormedUriString(newUrl, UriKind.Absolute))
{
  litLeavingTag.Text = "An invalid URL has been specified.";
  return;
}
```
Request validation is the .NET framework’s native defence against XSS.

Don't do this!!!!
```
<pages validateRequest="false" />
```