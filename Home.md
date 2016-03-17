Austin Jenkins
ECE 387

My project uses the Ultimate GPS Breakout sold by Adafruit. The centerpiece of this module is the FGPMMOPA6H GPS chip produced by GlobalTop Technology.

For my midterm, I created a GPS guidance system. The user can navigate to one of four predefined locations. This is done using the GPS data gathered from the chip to find the users latitude, longitude, and current direction of movement. The system determines which general direction the target location is, and then calculates the angular difference between the current position and the desired position. This determines which direction the user should be moving. This data is then compared to the users current direction of movement. The system determines the difference and calculates the angle at which the user must turn to get back on course. This is then displayed to the user as simple commands such as turn left, right, or continue forward.

Moving forward, the goal is to integrate the system with geocoding software, and allow the user to input any address they desire.