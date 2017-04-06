Provided in the framework is a simple vector camera system. All calculations and manipulations of the camera system are done within Game.cpp. 

Note that while the camera is currently contained within the game.cpp file, if you were going to make it substantially more complex, it would be worthwhile removing it into its own dedicated camera class. 

As stated, the camera provided is a simple vector camera system. This means that the end result of all calculations will be simple vectors describing the camera's orientation in space.  Generally a Forward, right and up vector are whats required to represent the cameras orientation effectively.  Once calculated, these vectors are fed into `Matrix::CreateLookAt`to generate the view matrix.  note:  actually Createlookat takes in position, a lookat point (add the forward vector to camera position to get this) and an up vector.

to be cnt