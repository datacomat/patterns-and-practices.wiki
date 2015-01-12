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
@web.config, need to regress to 2.0 from 4.0 to be able to turn off
<httpRuntime requestValidationMode="2.0" />

@page aspx
<pages validateRequest="false" />
```
Use HTML output encoding
<br/>
```
lblSpanLabel.text = Server.HtmlEncode(txtNotTrustedInput.Text);
e.g.
Thank you Troy &lt;i&gt;Hunt&lt;/i&gt;  vs   Thank you Troy <I>Hunt</>

but this wont work well with:

var alertScript = "<script>alert('" + "Thank you " + Server.HtmlEncode(txtName.Text) + "');</script>";
ClientScript.RegisterClientScriptBlock(GetType(), "ThankYou", alertScript);
```
Solve by using AntiXSSLibrary (add to project references)



