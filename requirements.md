A note on requirements

Sh by itself does not require special hardware. However, it will make
use of it if it is available. If you would like to run Sh using hardware
acceleration you will need to have a card that supports the
ARB\_fragment\_program and ARB\_vertex\_program extensions. ATI Radeon
9600s and up do so, as well as all Nvidia GeForce FX cards. Other cards
also have support for these extensions, check your documentation to find
out. If your card only supports ARB\_vertex\_program, you can use Sh to
program that, but any examples using fragment programs will fail.

On Nvidia cards Sh will automatically make use of available extensions
such as NV\_fragment\_program\_option which provide some extended
instructions (e.g. branching in the vertex unit for NV30 and up, and
branches in the fragment unit for NV40 and up).

If you don't have a modern GPU you can install the Mesa OpenGL library,
which is a software implementation of OpenGL that, as of version 6.0,
supports the necessary extensions to run Sh programs.

Stream programs can be executed on the CPU without any special GPU
support using the "cc" backend, which compiles Sh code to the host CPU
using the GCC or Microsoft Visual C++ compiler.

Sh used to include support for a GPU simulator (Sm, see above) but this
support is deprecated right now. In the future we may revive it as work
on Sm continues.
