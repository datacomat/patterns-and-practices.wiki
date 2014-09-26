### Starting COBOL Programming

**Introduction**
<br>
The COBOL language has been around since 1959. It has not changed much since, and to learn simple COBOL programming you will need to be prepared to do some work the old fashioned way.

First off, COBOL compilers do not normally come with an Integrated Development Environment (IDE). As a norm, developing COBOL programs is a task in command-line environment only. Although a vendor of COBOL compiler, MicroFocus, does provide an Eclipse-based IDE.

Secondly, because COBOL was never designed for personal computing, it does not support graphical user interface applications. At least in the context of legacy applications, which is essentially the only place where COBOL skill is needed. Consequently, writing and supporting COBOL application implies working with text-based applications.

Finally, COBOL programs are typically developed and deployed in UNIX-type environments. Which necessitates leaving behind Microsoft Windows for a while.

DATACOM has set up a RedHat Linux virtual machine with a MicroFocus COBOL compiler installed, which can be reached at this address: <i>LIC-DB2-RH-DEV.dsldev.local</i>. This server is the ideal place to practice COBOL programming.

**Setting Up The Environment**
<br>
To start playing with COBOL, you will need a few thing set up:
1. A local user account is created in <i>LIC-DB2-RH-DEV.dsldev.local</i> server.
2. A custom modification on the start up script of that account to enable COBOL compilation
3. An ssh client application, such as PuTTY is installed on your work PC
<br>
You will need to be familiar with Linux computing environment to set these up yourself. If you are not, [Ashley Watson](ashleyw:wilsons@datacom.co.nz) and [Wilson Siringoringo](mailto:wilsons@datacom.co.nz) can help, if you ask nicely.
<br>

**Writing Your First COBOL Program**
<br>
Once the environment is correctly set up, you can start writing your COBOL program. To do this, you need to know how a COBOL program is structured.

Typically a simple COBOL program source code is written in a self-containing text file. Unlike modern computing languages where a program consists of multiple (project, resource, etc, in addition to source code) files.

The usual "Hello World" program is useful to point out what needed to be done for a successful compilation. Here it is presented to demonstrate the minimum components of a COBOL program.

<br>
>
```

       program-id. HelloCOBOL.
       environment division.

       data division.

       procedure division.

       display "Hello COBOL".

       end program HelloCOBOL.
>

<br>
A COBOL program is organised in blocks, indicated by the keyword <I>division</i>, <i>section</i>, <i>paragraph</i>, and <i>sentence</i>. At the highest level, a program has to have three divisions:
1. environment division.
2. data division.
3. procedure division.

In COBOL, there is no explicit markers for the beginning and end of the blocks. Instead, the start of the block is implicitly defined by its declaration. Whereas the end of the block is identified either by the start of another block of the same level, or the end of the code file.

Hence in the sample code, the "environment division" block is actually empty, it consist of a blank line which is terminated by the declaration of the "data division". Whereas the "procedure division", which is where the program logic is defined, is terminated by the last line of the code.

<br>
<br>

**Compiling and Testing**
>
Type in the above code in a COBOL source code file "HelloCOBOL.cob". Compile the program using MicroFocus compiler from within the same directory as the source file.

>
```
$ cob64 -x HelloCOBOL.cob
<br>
>
<br>
The compiler does not generate any messages unless there are errors. If everything works right, the compiler will quietly generate an executable "HelloCOBOL" (without extension). Execute the program as you would a Linux command-line application.
<br>
>
```
$ ./HelloCOBOL
<br>
Hello COBOL
>
<br>

**Developers involved**

- [Wilson Siringoringo](mailto:wilsons@datacom.co.nz)
<hr>