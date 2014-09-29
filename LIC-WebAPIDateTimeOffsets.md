**Datetime offsets and WebAPI**
>
<br>
[https://github.com/lic-nz/itops-treatment/blob/feature-health-intervention-event/LIC.Services.ITOperations.Treatment.WebApi/Areas/v0/Contract/ITreatmentEvent.cs](https://github.com/lic-nz/itops-treatment/blob/feature-health-intervention-event/LIC.Services.ITOperations.Treatment.WebApi/Areas/v0/Contract/ITreatmentEvent.cs)**
<br>
<br>
Web API contracts do not have datetimeoffset as a valid data type, you would have to use the standard datetime data type in the outward facing API contract

<br>
**Problem: validating datetime against datetimeoffset**
>
<br>
<br>

**Solution you found**
>
- Solution 1
In the contract class code:
```
public DateTimeOffset? CheckPropertyDateTimeOffset() 
{ 
return string.IsNullOrEmpty(this.PropertyDate) 
	? (DateTimeOffset?)null 
	: DateTimeOffset.ParseExact(this.PropertyDate, "o", null); 
} 

In the MVC controller handling code:
<br>
Raise an HTTP error as appropriate if the check fails, all processing of this data this point on will be in DateTimeOffset format from the WebAPI layer all the way to the Data layer.
>

**Developers involved**
>
- [David](mailto:davidy@datacom.co.nz)
- [George](mailto:georgej@datacom.co.nz)
<hr>