Provided in the framework is a simple vector camera system. All calculations and manipulations of the camera system are done within Game.cpp. 

Note that while the camera is currently contained within the game.cpp file, if you were going to make it substantially more complex, it would be worthwhile removing it into its own dedicated camera class. 

As stated, the camera provided is a simple vector camera system. This means that the end result of all calculations will be simple vectors describing the camera's orientation in space.  Generally a Forward, right and up vector are whats required to represent the cameras orientation effectively.  Once calculated, these vectors are fed into `Matrix::CreateLookAt`to generate the view matrix.  note:  actually Createlookat takes in position, a lookat point (add the forward vector to camera position to get this) and an up vector.

in its default functionality, the camera will only rotate in yaw (around the y axis).  to accomplish this, there are no matrices created or anything like that, instead we are simply generating a look direction by using the parametric equation of a circle.  

_x = rcosΘ_

_y = rsinΘ_

r being the Radius of the circle.  so for any angle T we provide (radians) the result will be the point on the circle of a radius 1 at that angle. ergo, our look direction.   Change the angle (by adding or subtracting from the angle) and the view direction changes smoothly.  The equation is represented with the following code:

`m_camLookDirection.x = sin((m_camOrientation.y)*3.1415 / 180);`
`m_camLookDirection.z = cos((m_camOrientation.y)*3.1415 / 180);`
`m_camLookDirection.Normalize();`

note: always normalise your vectors when you are done calculating. Just in case.

However if we want to map camera movement to the mouse in a useful fashion (perhaps moving the camera when the mouse is dragged), yaw alone is probably not enough,  typically we also want to pitch the camera up and down (rotation around the X axis) in order to do this, the above equation is not enough, we need to move onto the parametric equation of a sphere:

_x = rCosΘsinΦ_

_y = rSinΘsinΦ_

_z = rCosΦ_

So we jump from two lines to three and add in another angle, our pitch angle.   If you are struggling to visualise this, imagine the lines of longitude and latitude on a globe.  These two lines are the longitude and latitude as with the circle.  Supply these angles and the result will be XYZ coordinates for a point on the sphere.   Its up to you to code this however. 


**ARC-BALL Camera:**

The coursework spec mentions an arc-ball camera as a possibility for advanced camera functionality.  This can still be achieved with a vector camera system. The key difference here is that arc ball typically will rotate AROUND an object that's the focal point of the users attention, allowing the user to inspect of manipulate said object.  so in actuality, The lookat point is the focal point we are looking at,  the camera POSITION is what must be calculated with the parametric equation of a sphere.  There are a few issues and its not quite _that _simple, but give it a go!
