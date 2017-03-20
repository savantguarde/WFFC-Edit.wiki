The following is a list of features and functionality that the basic framework provides be aware of what it does and DOESNT do:  

SQLite Database Loading / Saving - TOOLMAIN:  Application will load in all objects and the terrain chunk into the * SceneGraph / SceneChunk Objects via the OnactionLoad() method. There is also a method called Onactionsave().  This will save all objects in the scene graph, back into the object table in the database.   Note: it does not save the chunk data.  This is something you will have to code yourself. 

* Chunk Terrain Load/Save: Loading and saving of the terrain height map DISPLAYCHUNK.CPP :  Loads in data from Terrain height map (.RAW) file.   Please note that you can create your own terrain Height map in Photoshop if you wish.  Must be 128*128 and in GREYSCALE mode.  When you save from Photoshop, make sure that "No header" is checked.   When saved, it simply writes back into the height map file,  note that this does not save ANY of the other data associated with the terrain. Just the height map.

* Camera motion:  Camera navigation around scene with WSAD keys and Q/E for rotation. 

* Object Rendering - GAME.CPP :  All objects are rendered in game.cpp in the render method. This is achieved with the DirectX toolkit  There are commented out / commented lines that will instruct you on how to enable wireframe for the object rendering and chunks. 


**What the framework doesnt do,  that might catch you out:**

* if you update an objects position / model etc.  The visual will not change:  This is due to directX using a display list that is created FROM the scenegraph when everything is loaded.  If you change the models data in any way, the visual will not update because the display list has not been changed.   You must call  m_d3dRenderer.BuildDisplayList(&m_sceneGraph); in toolmain to update the display list based on the current scenegraph.

* mouse input:  mouse position can be tracked within the WM_MOUSEMOVE message handled in Toolmain ~(look it up on MSDN).  Mouse clicks are read by the WM_LBUTTONDOWN WM_RBUTTONDOWN messages (placeholder message thats commented out will be added in.   As with the keyboard,  its recommended you only store the mouse STATE here (Add to the input commands struct) and use this information elsewhere. Particularly if its to manipulate the camera functionality as this is all calculated in game.CPP (And the input commands are passed down here).  Typical variables that you would probably need to consider adding to the input commands: 

       * mouse x position 
       * mouse y position
       * mouse x dra last frame?
       * mouse y drag
       * mouse l button
       * mouse r button