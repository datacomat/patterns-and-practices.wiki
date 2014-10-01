**MVC debugging hangs**
>
<br>
When debugging Datacom Customer Connect project, VS 2013  periodically crashed.
Found the cause to be VS2013 loading debug symbols from an unknown source.

**Solutions**
>
- Solution 1
<br>
<br>
- Go to tools/options.
<br>
- search for symbols in the top left hand corner.
<br>
- Make sure it's not loading .pdb files from a non existent location, if project loading is still particularly slow you can opt to cache symbol files in a nominated directory.
<br>
<br>

**Developers involved**
>
- [David](mailto:davidy@datacom.co.nz)
<hr>