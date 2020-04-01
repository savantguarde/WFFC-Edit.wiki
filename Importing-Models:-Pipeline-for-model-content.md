The editor loads in .CMO files as the raw geometric data.  Described here is a step by step process to go from a Model created in Maya, to a .CMO file so that it can be used in the editor.

Note that we are using the meshconverter tool found here under create new model here: https://github.com/microsoft/DirectXTK/wiki/Rendering-a-model

Note that, if there is an error with your CMO file, there will be an exception and the program will crash at that point. 

**MAYA to CMO Process:**
1. This assumes you have a created mesh in maya of a polygon model of some sort,  you need to ensure that the model is textured with an appropriate material and that texture coordinates are correctly created,

2. file-> export all:  you should export the scene to a file type .OBJ default settings for this should work fine.  .OBJ export should produce a .obj file which is the mesh, a .mtl file which is the material and any textures used should be exported along with it. 

3. use MESHCONVERTER to convert the model.  Meshconverter must be downloaded and compiled. Files for you model placed in the same folder as the compiled executable.  Meshconverter runs from the command line.  Use this Command line for your model: "meshconvert yourfile.obj -cmo -flipz -flipv -flipu -y"  This will produce the CMO file. 

4. Convert your texture to .dds.  You will require your texture to be in the DDS format.  Load your texture in visual studio "File-open" and re-save it as a dds.   

5. You should then be ready to add the .dds and .cmo to the data folder for testing.


**TROUBLESHOOTING**
if your object is completely dark.  Check the .MTL file used before you tried meshconvert. Open with notepad++ and there should be a line that reads Kd 1.00 1.00 1.00  this is the diffuse light.  If the values are zero, then thats why its dark.

