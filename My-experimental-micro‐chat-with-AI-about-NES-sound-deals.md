# My experimental micro-chat with AI about NES sound deals

AI service I used: https://app.getonboardai.com/chat/

Repo to explore: mediaexplorer74/nemu


## Our "dialogue"
- AI: 
Hi! I am an expert on the mediaexplorer74/nemu repository. Ask me anything! To share your feedback with our team, click [here](https://calendly.com/dakshgupta/free-coffee)


- ME:
What is the purpose of the command script in the "Src" directory?

- AI:
The command script Clean-Bin-Obj-Folders.cmd in the Src directory is a utility script for cleaning up the project. It recursively searches for directories named bin and obj starting from the current directory (denoted by .) and deletes them if they exist.

These _bin_ and _obj_ directories are typically created during the build process of a .NET project. The bin directory contains the project's output (like DLL and EXE files), and the obj directory contains temporary files used during the build process.

_Deleting these directories_ helps to ensure a _clean build_ and is often done before building the project to avoid any issues caused by leftover files from previous builds.


- ME: 
Please analyze the source code and give some recommendation how to add (realize) sound functionality.

- AI: 
To add _sound functionality_ to the NES emulator, you would need to implement an _Audio Processing Unit_ (APU) that emulates the NES's sound hardware. Here are some general steps you might follow:

_Understand the NES APU_: The NES APU is a complex piece of hardware with several channels (two pulse wave channels, a triangle wave channel, a noise channel, and a delta modulation channel). Each of these channels has its own set of registers and behavior. You'll need to understand how these work in order to accurately emulate them.

_Create an APU class_: This class should contain the state of the APU, including the state of each channel and any global state. It should also have methods to read from and write to APU registers, and a method to generate a sample of audio output.

_Integrate the APU with the CPU_: The CPU communicates with the APU by reading from and writing to APU registers. You'll need to add code to your CPU emulation to handle these read and write operations. The APU also has a frame counter that can generate interrupts, which your CPU emulation will need to handle.

_Generate audio output_: The APU class should have a method that generates a sample of audio output. This will involve mixing the output from each channel together. You'll need to call this method at the appropriate rate (typically 44100 times per second for 44.1 kHz audio) and send the output to your system's audio hardware.

_Test your implementation_: There are a number of NES test ROMs available that can help you verify that your APU implementation is correct.

Remember that this is a complex task that will require a _good understanding of both the NES hardware and digital audio_. You might find it helpful to use a library or framework to handle some of the _lower-level details of audio programming_.

_To be continued..._