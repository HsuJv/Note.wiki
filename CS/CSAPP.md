<!-- MarkdownTOC -->

- [A Tour of Computer Systems](#a-tour-of-computer-systems)
    - [Information Is Bits + Context](#information-is-bits--context)
    - [Programs Are translated by Other Programs into Different Forms](#programs-are-translated-by-other-programs-into-different-forms)
    - [Processors Read and Interpret Instructions Stored in Memory](#processors-read-and-interpret-instructions-stored-in-memory)
    - [Caches Matter](#caches-matter)
    - [Storage Devices From a Hierarchy](#storage-devices-from-a-hierarchy)
    - [The Operating System Manages the Hardware](#the-operating-system-manages-the-hardware)
    - [Important Themes](#important-themes)
    - [Summary](#summary)

<!-- /MarkdownTOC -->



### A Tour of Computer Systems

##### Information Is Bits + Context 
+ Files
    * Files that consist exclusively of ASCII characters are known as text files.
    * All other files are known as binary files
    * p.s. According to Wikipedia, "Text File" refers to a type of container , while plain text refers to a type of content. Text files contain plain text, but they are not limit to such.
+ All information in a system is represented as a bunch of bits.

##### Programs Are translated by Other Programs into Different Forms
+ On a Unix System, the translation from *C source file* to *object file* is performed by a compiler driver: 

    <table>
        <caption>The compilation system</caption>
        <thead>
            <tr>
                <th>Input</th>
                <th>Processor</th>
                <th>Output</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Source program (*.c/text)</td>
                <td>Preprocessor (cpp)</td>
                <td>Modified source program (*.i/text)</td>
            </tr>
                <tr>
                <td>Modified source program (*.i/text)</td>
                <td>Compiler (ccl)</td>
                <td>Assembly program (*.s/text)</td>
            </tr>
            <tr>
                <td>Assembly program (*.s/text)</td>
                <td>Assembler (as)</td>
                <td>Relocatable object programs (*.o/binary)</td>
            </tr>
            <tr>
                <td>Relocatable object programs (*.o/binary)</td>
                <td>Linker (ld)</td>
                <td>Executable object program (*/binary)</td>
           </tr>
        </tbody>
    </table>

    + Preprocessor phase: The preprocessor modifies the original C program according to directives that begin with "#". The result is another C program, typically with the .i suffix.
    + Compilation phase: The compiler translates the text \*.i into the text file \*.s, which contains an assembly-language program. Assembly language  provides a common output language for different compilers for different high-level languages.
    + Assembly phase: The assembler translates \*.s into machine-language instructions packages them in a form known as a relocatable object program, and stores the result in the object file \*.o
    + Linking phase: The linker handles the merge between the standard C library and source file. The result is an executable object file that is ready to be loaded into memory and executed by the system.

##### Processors Read and Interpret Instructions Stored in Memory
+ Hardware Organization of a System
    * ![HardwareOrganization](https://github.com/HsuJv/Note/blob/master/Pic/CSAPP2nd/HardwareOrganization.bmp)
    * Bus: Running throughout the system is a collection of electrical conduits called *buses* that carry bytes of information back and forth between the components. 
    * I/O Devices: Input/output devices are the system's connection to the external world. Each I/O device is connected to the I/O bus by either a *controller* or an *adapter* 
        - Controllers are chip sets in the device itself or on the system's main printed circuit board(or motherboard)
        - Adapter is a card that plugs into a slot on the motherboard.
        - Both of each is used to transfer information back and forth between the I/O bus and an I/O device.
    * Main Memory: The *main memory* is a temporary storage device that holds both a program and the data it manipulates while the processor is executing program.
    * Processor: The *central processing unit* (CPU), is the engine that interprets instructions stored in main memory.
        - At its core is a word-sized storage device called the program counter(PC)
        - At any point in time, the PC points the instruction which is to be executed next time in main memory.
    * Register file: The register file is a small storage device that consists of a collection of word-sized registers.
    * ALU: the *arithmetic/logic unit* (ALU) computes new data and address values.
+ Running the Program
    * Initially, the shell program is executing its instructions, waiting for us to type a command;
    * When we hit the enter key on the keyboard, the shell knows that we have finished typing the command.
    * The shell then loads the executable file, coping the code and data in the object file from disk to main memory.
    * Using a technique know as *direct memory access* (DMA), the data travels directly from disk to main memory, without passing through the process.

##### Caches Matter

##### Storage Devices From a Hierarchy

##### The Operating System Manages the Hardware

##### Important Themes

##### Summary