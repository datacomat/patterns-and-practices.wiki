### Example subject area page:

**Subject Area**
>
<br>
**links://**
<br>
<br>
http://XYZ1
<br>
http://XYZ2
<br>
<br>
Subject area description

<br>
**Problem you faced**
>
<br>
The washing machine will not do  my dishes.
<br>
![](http://canerdiannation.com/wordpress/wp-content/uploads/2013/11/transformers-Nemesis-Prime.jpg)
<br>
>
```

       program-id. COBOLFileOut.
       environment division.
       configuration section.
       input-output section.
       file-control.
       select TransmitFile assign to "transmit.dat"
               organization is record sequential.

       data division.
       file section.
       fd TransmitFile.
       copy "COBOLFileFmt.cpy".

       working-storage section.
       01 ws-counter pic s9(2) usage comp value 0.
       77 free-record-num pic s9(9).
       77 free-record-dec pic s9(4)v9(2) usage display.

       procedure division.

       open output TransmitFile.

       move "smth" to test-record-string.
       move 6699 to test-record-dec.
       move -6699 to test-record-dec-2.
       write test-record.
       move "dude" to test-record-string.
       move 4660 to test-record-dec.
       move -4660 to test-record-dec-2.
       write test-record.
       go to end-section.

       multi-write section.
       write test-record.
       add 1 to ws-counter.
       if ws-counter < 10
         go to multi-write.


       end-section.
       close TransmitFile.

           goback.

       end program COBOLFileOut.
<br>
>
<br>
Some further deliberation of your problem
<br>

**Solution you found**
>
- Solution 1
<br>
<br>
Wash by hand
<br>
>
		protected void Wash_Start()
        {
            GlobalConfiguration.Configure(config =>
            {
                config.TryWashingDishes();
                config.ComputerSaysNo();
                );
            });
        }
>
<br>
- Solution 2
<br>

**Developers involved**
>
- [Someone 1's email](mailto:xxx@datacom.co.nz)
- [Someone 2's email](mailto:xxx@datacom.co.nz)
<hr>