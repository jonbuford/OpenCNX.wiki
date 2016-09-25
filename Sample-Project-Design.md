This page shows a sample design of Laser Driver Function Module. This module consists of a Laser driving circuit with a hard-logic safety circuit (inspired by Lasersaur's design) along with a Laser Diode driving circuit. This project was designed using the [Template Files](https://github.com/jonbuford/OpenCNX/tree/master/templates/OpenCNX_34_Module/kicad) available on Github.  
  
###Eeschema
Shown in the image below is the schematics of the whole module. Along with the OpenCNX 34-pin connector component, this schematics contains two logic chips (AND and NAND), voltage regulator, digital potentiometer, resistor, capacitors and connector pins. 

![](https://github.com/jonbuford/OpenCNX/blob/master/templates/OpenCNX_34_Module/kicad/Sample-Project-Design/Sample%20Schematics_Laser%20Module.png)  
  
In the schematics, all the connections are made either using connection wires or labels. All of the unconnected pins/terminals are crossed out by placing 'not-connected' flags.  
  
###Associating Components with Footprints  
All the components are associated with their respected footprints as shown below.
  
![](https://github.com/jonbuford/OpenCNX/blob/master/templates/OpenCNX_34_Module/kicad/Sample-Project-Design/Sample%20Footprints%20List_Laser%20Module.png)  
  
The footprint has to be same as the component you will order and use on your PCB.   
  
###Pcbnew
After generating netlist and associating footprints, run _Pcbnew_ and read the netlist. This will import all the footprints on the PCB layout. Once you arrange all the footprints and connect them with tracks according to your connections in schematics, your design will look similar to the one shown below.  
  
![](https://github.com/jonbuford/OpenCNX/blob/master/templates/OpenCNX_34_Module/kicad/Sample-Project-Design/Sample%20PCB_Laser%20Module.png)  
  
Finally fill out the zones on each side of the board.  
  
![](https://github.com/jonbuford/OpenCNX/blob/master/templates/OpenCNX_34_Module/kicad/Sample-Project-Design/Sample%20PCB%202_Laser%20Module.png)  
  
Once done with the final design, you can add a logo or text on the silkscreen layer of the board. 