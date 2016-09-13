##Specifications

This page provides the basic specifications and other relevant information of the Function Module to help you get started on designing your very own module. These specifications will help you to keep your design compatible with your Atomotion controller.

###1. Function Module Specs  
The Function Module is the feature that differentiates Atomotion from other controllers out in the market. Our team has provided some basic modules, including Stepper Motor, Thermal Drive, Laser Drive, etc. However, in order to give you the freedom to customize your device the way you want, we have designed Atomotion in a way to allow easy designing and adding of the Function Module.   
  
A detailed schematics with the dimensions of the Function Module is provided on [GitHub](https://github.com/jonbuford/OpenCNX/blob/master/interface_def/OpenCNX34_Function_Modules_Mechanical_Spec.PDF). There you will find the exact location of OpenCNX connector and the space provided for components on each side of the board. 
  
To make it easier for you, a [KiCAD Template File](https://github.com/jonbuford/OpenCNX/tree/master/templates/OpenCNX_34_Module/kicad) with the module design has been provided.
  
In this design, a 34-pin, shrouded connector header is used. This connector is available on [DigiKey](http://www.digikey.com/product-detail/en/sullins-connector-solutions/SBH11-PBPC-D17-RA-BK/S9182-ND/1990075). This male pin header is compatible to the [female header](http://www.digikey.com/product-detail/en/sullins-connector-solutions/SFH11-PBPC-D17-ST-BK/S9199-ND/1990092) attached to the Backplane Module. While we recommend you to use the aforementioned male pin header, you are free to use another given that it is compatible with the female header and the size of the module.  
  
###2. KiCAD Template
Atomotion modules were designed on KiCAD as it is a commonly used software for circuit and PCB designing.

While KiCAD is a relatively simple and easy-to-use software, it comes with its own cons. Creating a user template file for KiCAD gave quite a few problems. Therefore, to make it simple, the GitHub contains all the files under the '[KiCAD Template](https://github.com/jonbuford/OpenCNX/tree/master/templates/OpenCNX_34_Module/kicad)' folder. You simply have to download those files and copy in to your project file. 
Template files include the following:
-	KiCAD schematics with OpenCNX 34-pin connector component
-	KiCAD PCB layout
-	OpenCNX 34-pin connector footprint and CAD model
