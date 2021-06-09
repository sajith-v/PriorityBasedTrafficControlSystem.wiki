“Simulation of Urban MObility” or “SUMO” for short, is
an open source, microscopic, multi-modal traffic simulation. It
allows to simulate how a given traffic demand which consists of
single vehicles moves through a given road network. The simulation allows to address a large set of traffic management topics. It
is purely microscopic: each vehicle is modelled explicitly, has an
own route, and moves individually through the network. Simulations are deterministic by default but there are various options
for introducing randomness. Main features ae
1. Space-continuous and time-discrete vehicle movement
2. Different vehicle types
3. Multi-lane streets with lane changing
4. Different right-of-way rules, traffic lights
5. A fast openGL graphical user interface Manages networks
with several 10.000 edges (streets)
6. Fast execution speed (up to 100.000 vehicle updates/s on a
1GHz machine)
7. Interoperability with other application at run-time
8. Network-wide, edge-based, vehicle-based, and detector-based
outputs




`sudo apt-get install sumo sumo-tools sumo-doc`
`sudo add-apt-repository ppa:sumo/stable`
`sudo apt-get update`
`sudo apt-get install sumo sumo-tools sumo-doc`
