NS-3 is a discrete-event network simulator for Internet systems, targeted primarily for research and educational use. NS-3
is free software, licensed under the GNU GPLv2 license, and is
publicly available for research, development, and use. NS-3 has
been developed to provide an open, extensible network simulation platform, for networking research and education. In brief,
NS-3 provides models of how packet data networks work and
perform, and provides a simulation engine for users to conduct
simulation experiments. A few key points are worth noting at
the onset:
1. NS-3 is open-source, and the project strives to maintain an
open environment for researchers to contribute and share
their software.
2. NS-3 is not a backwards-compatible extension of NS-2; it
is a new simulator. The two simulators are both written in
C++ but NS-3 is a new simulator that does not support
the NS-2 APIs. Some models from NS-2 have already been
ported from NS-2 to NS-3.
3. Simulation programs are C++ executables or python scripts.
6
NS-3 is built as a system of software libraries that work together. User programs can be written that links with (or imports
from) these libraries. User programs are written in either the
C++ or Python programming languages. NS-3 is distributed
as source code, meaning that the target system needs to have
a software development environment to build the libraries first,
then build the user program.
