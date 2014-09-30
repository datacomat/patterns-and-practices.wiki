**Problem:**
For Ezi link replacement project (Phase1) we had to create an emulator to submit the ezilink files for HerdTesting to coldfusion front end until the herd testing service boundary can handle herdtest results DB update directly.

**Solution: **
The solution was to submit code to generate the file stream and submit the front end form using the HttpClient .Net object.

Below is the sample code that does that:

`var _client=new HttpClient();`

`var _endpoint = "http://www.livestock.org.nz/devl/P16993/P16993_action.cfm"`

`var multiPartContent = new MultipartFormDataContent();`

`//Populating form text fields values`

`multiPartContent.Add(new StringContent(eziLinkUpload.HerdTest.Visit.FarmOwnerParticipantCode), "\"ptpt_cd\"");`

`multiPartContent.Add(new StringContent("73421"), "\"pin\"");`

`multiPartContent.Add(new StringContent("P15606"), "\"act_cd\"");`

`//Populate the contents of the files as stream Content`

`var streamContent = new StreamContent(new MemoryStream(Encoding.ASCII.GetBytes(ToRequiredFormat(eziLinkUpload.HerdTest))));`

`multiPartContent.Add(streamContent, "\"textfile\"", "\"PVYQ022.TZX\"");`

`streamContent.Headers.ContentType = MediaTypeHeaderValue.Parse("application/octet-stream");`

`//Initilizing the httpRequestMessage object	
			`
`var httpRequest = new HttpRequestMessage();`

`httpRequest.Method = HttpMethod.Post;`

`httpRequest.RequestUri = new Uri(_endpoint);`

`httpRequest.Content = multiPartContent;`

`//Submitting the form to return the results`

`_client.Timeout = TimeSpan.FromSeconds(300);`

`HttpResponseMessage httpResponse = _client.SendAsync(httpRequest).Result;`