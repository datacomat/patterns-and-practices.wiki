**Starting and stopping services remotely on another machine**
>
<br>
**links://**
<br>
<br>
http://XYZ1
<br>
<br>
Subject area description

<br>
**Trying to stop and start a service remotely**
>
<br>
...
>
<br>
>
<br>

**Solution**
>
- Solution 1
<br>

```		
$ServiceName = "Fax"

#Start-Service -InputObject $(Get-Service -Computer MAQSOODA -Name FAX)

#(Get-Service -ComputerName MAQSOODA -Name "Fax").Start()

 $arrService = Get-Service -Name $ServiceName
 if ($arrService.Status -ne "Running")
 {
    Start-Service $ServiceName
    Write-Host "Starting " $ServiceName " service" 
    " ---------------------- " 
    " Service is now started"
 }
 if ($arrService.Status -eq "running")
 { 
    Write-Host "$ServiceName service is already started"
 }
```

**Developers involved**
>
- [Maqsood](mailto:maqsooda@datacom.co.nz)
<hr>