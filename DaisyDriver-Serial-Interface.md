DaisyDriver modules are commanded and queried using a serial link over USB. Commands sent to the DaisyDriver must be sent with the following parameters; 115200 baud, 8 data bits, 1 stop bit, no parity, and terminated with the carriage return character "\r". Unrecognised commands or commands with insufficient characters will be reported via the serial connection, and ignored.
The DaisyDriver comes preloaded with commands to access its main functions. These commands are listed alphabetically below, with details of their operation.

**NET** _Address, Command, Arguments_

NET sends commands to modules connected in a chain. As all DaisyDriver commands are sent to the first module in a chain, commands for downstream modules must be sent with NET. 

_example:_  `NET 3 MOV 500 500 500 \r` sends module 3 to (500, 500, 500).

**MOV** _X Y Z_

MOV commands the module to move to step to a certain position, specified by the arguments. MOV is an absolute positioning command, rather than a relative positioning command. This means that repeated calls to MOV must specify different coordinates in order to cause motion.

_example:_  `MOV 500 500 500 \r` sends a module to (500, 500, 500).

**STV** _Vx Vy Vz_

STV sets the velocities of the axes, as measured in steps per second. _N.B. Commanding the motors to run at velocities greater than 1000 steps/s will cause them to behave unreliably_.

_example:_  `STV 300 400 500 \r` sets the module's X velocity to 300 steps/s, the Y velocity to 400 steps/s, and the Z velocity to 500 steps/s. 

**ENG** 

ENG activates the axes of a module, switching the motor drivers on if they have been disengaged. This command takes no arguments. 

_example:_  `ENG \r` activates the axes of a module, turning on the current to the motor windings.

**SLP** 

SLP deactivates the axes of a module, switching the motor drivers off if they are engaged. This command takes no arguments

_example:_  `SLP \r` deactivates the axes of a module, turning off the current to the motor windings.





