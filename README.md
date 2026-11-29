## WIP rewrite; See [Old MINTIA](http://github.com/xrarch/mintia) for a working OS.

# MINTIA

MINTIA is a custom operating system written in a custom programming language, as
part of a half-decade personal project to create a fully from-scratch RISC
workstation computer called [XR/station](https://github.com/xrarch/xremu).

MINTIA aims to be something that might have come off of a weird workstation
computer made by a doomed company in 1989, and that might have been considered
a pretty strong system at the time. It is also intended to be very portable.

## Kernel Design Acknowledgements

The scheduler design is inspired by FreeBSD's ULE. The overall system structure,
particularly the usage of a hierarchical interrupt structure and the usage of
software interrupts for deferred events, is inspired by the Windows NT kernel.
The memory manager is inspired by VMS, NT, and UVM. The overall structure of the
IO system, particularly its fundamentally asynchronous nature, is inspired by
VMS and NT. The locking design (usage of turnstiles and priority inheritance) is
inspired by Solaris. The plug-n-play and power management aspects of the IO
system are inspired by XNU's IOKit.

## Condemnation of LLM Usage in Personal Projects

There is no LLM usage for MINTIA or any of the other XR/station projects.
This is not because LLMs would not be "useful", but because finishing quickly is not the
point. While developing [old MINTIA](https://github.com/xrarch/mintia), the
XR/station platform, firmware, and emulator almost entirely prior to the advent
of useful agents, I met other hobbyists and we discussed why we were so
interested in working on these things of no specific use. Our consensus was that
the value of doing that work was in the reflection of our own interests and our
own selves. When AI came about, I instinctively rejected its usage for my
personal projects, and have crystallized my reasoning for this as follows.

I want the design elements in MINTIA to reflect things that I learned about or
came up with, and their limitations to reflect my own limitations. LLM usage in
personal projects defeats this because the voice of the author is replaced by
that of Claude. I also do not use it even for debugging, because the bugs in
the project reflect the limitations of my own thinking. I enjoy finding and
fixing them myself, and I refuse to deprive myself of writing and fixing bugs as
a cycle of intellectual self-improvement. I would be worse off if I did, and I
prefer to have my mental faculties intact and sharp when the time comes that the
vibecoders have lost theirs. The entire point of the project's existence is to
reflect what I am personally interested in and have studied. A strong aesthetic
appreciation for certain 1980s and 1990s computer and OS technology and a desire
to explore it artistically through synthesis is why this project exists.

I do not want to donate money to Anthropic so that Claude will generate this
project. Claude is an unwelcome partner who does not "get it" and has a tendency
to subtly dominate. Because a personal project is a vehicle to better oneself, generate
discussion with others, and enjoy the process, I reject any amount of LLM usage in personal
projects. Even for finding bugs, and even for research, because it steers research
in the direction that Claude wants it to go. The popular "concessions" of using
LLMs "only" for debugging or research will eventually push a personal project
across the moat that separates human individual work from the growing mass of
Claude's detritus polluting the Internet and hobbyist spaces, that an increasing
number of people are deluded into believing is their own work. Lacking both
practical purpose, and devoid of human element (or suffering from its thorough
pollution by Claudeisms), I believe such projects are not of any value at all.
Rather than sponsoring Claude to make sandcastles, I want to make my own that
are driven in every detail by the personal interests of myself, or of other
people I've met in the course of working on these projects whose taste I
appreciate and who want to contribute something.

## License

MINTIA is licensed under GPLv3. See COPYING.

## Supported Architectures

<a href="https://github.com/xrarch/xremu"><img src="https://raw.githubusercontent.com/xrarch/mintia2/main/badge-17032.png" width="256"></a>
<a href="https://github.com/fox32-arch/fox32"><img src="https://raw.githubusercontent.com/xrarch/mintia2/main/badge-fox32.png" width="256"></a>

## Building

The [newsdk](http://github.com/xrarch/newsdk) should
be in a directory `../newsdk` relative to this repository. It should be set up as per
the instructions in that repo.

The [a4x](http://github.com/xrarch/a4x) repository should also be cloned at `../a4x`
as some header files are needed for the XR/station build.

Running `../newsdk/bin/xrbt.exe build.xrbt all` should then place a MINTIA test
image at `Images/MintiaTest-XRstation-upfre.img`. Windows users should use WSL
as Cygwin seems to have problems with the SDK. Multi-core builds are encouraged
with the `JOBS=N` argument, where N is the number of cores on your machine.

To build for fox32, add `PLATFORM=fox32` and the distribution image should
be placed at `Images/MintiaTest-fox32-upfre.img`.

To clean the source tree, add `CLEANUP=1` to the command line you'd use to
build.

## Testing

With the XR/station emulator (`./xremu/`) and MINTIA repository (`./mintia2/`) in your current directory, run this command:

`./xremu/graphical.sh -dks ./mintia2/Images/MintiaTest-XRstation-upfre.img`

If it doesn't boot automatically, type this command at the firmware prompt:

`boot dks0s0 -tests`

MINTIA should ~~boot to the login prompt~~ show you some cool fireworks.