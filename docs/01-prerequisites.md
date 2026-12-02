# Prerequisites for Packaging JavaFX Apps
So, whilst the in-built JavaFX Plugin for InteliJ is a great starting point,
it undoubtably has flaws. This is due to a combination unconsidered edge-cases the plugin
developers and the fact JavaFX support is generally not a high priority.

One of the things not considered is warning / information on OS-specific prerequisites for 
packaging your application. Most OS-specific considerations / prerequisites are specific to creating the installer
with `jpackage`. To skip this step, run the build with `-Djpackage.skip` (e.g. `mvn verify -Djpackage.skip`).

## Linux
Linux is probably both the most "straight forward" and "temperamental" of the operating systems to
package on. _(Is anyone actually surprised by this?)_

It is straight forward as, other than the specific JDK you wish to use, the packaging itself is pretty
much plug and play. However, I give no guarantees on individual distros and desktop environments. I have 
only built on CachyOS (Arch-Based) so far. Hence, for distros may have various quirks such as different default
native libraries, issues that are dependent on desktop environment, and other such headaches. 

_(WIP: In the future, it would be the intention for potential contributors to populate this section with information regarding
specific, per-distro, requirements)_ 

## Windows
Unlike Linux, Windows requires the "Wix Toolset" to be able to create the Windows installer for the application. Whilst
a bit more of a pain, it does actually lead to a much smoother installation process than the alternatives for macOS and
Linux. 

Firstly, you need to install [Wix Toolset v3](https://github.com/wixtoolset/wix3). Whilst wix3 is out of support, it
is what jpackage is designed to use. (_If anyone knows how to set up jpackage utilising the currently supported wix 
version, please feel free to make a contribution to update this section_).

As it is a windows application, it is required for you to manually add the installed toolset to the PATH. This allows 
Windows to run programs via the terminal / command prompts (in this case, the Wix Toolset) without having to specify the
directory path for the program. Specially, you will want to add `C:\Program Files (x86)\WiX Toolset v3.14\bin` to the
PATH. For general guidance of how to add something to the PATH, please refer to
[this guide](https://stackoverflow.com/questions/44272416/add-a-folder-to-the-path-environment-variable-in-windows-10-with-screenshots).

Also, the `winMenu` [jpackage property](/docs/05-jpackage-maven-plugin.md) needs to be implemented, or else there will
be no way to run the program (other than the console, and who the heck uses the terminal to run programs on Windows haha).

## macOS
The first requirement for packaging on macOS is... don't... use a real PC...

Jokes aside, in the 31 years I have been alive on this planet, I have never once touched a computer that was running macOS.
As such, I have genuinely no idea what walled-garden level headaches are awaiting any poor soul trying to package apps on
that OS. 

_(WIP: This one would require a much more in-depth contribution from someone, as not only would I need someone to write
the guidance, but then I would have to go away and test if it is actually correct, which would mean having to use macOS 
for the first time in my life. So, if anyone has the patience to help me with this one, please first create an issue so 
we can discuss how we can approach this guidance in an effective manner)_

