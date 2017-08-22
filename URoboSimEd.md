This is the module for the newly added visual component of URoboSim which is found in the Editor Modes tab.

# Enable UROSBridge
TODO: (Optional) Integrate UROSBridge with URoboSimEd and use this check box to control whether or not to connect to the server. 

# Enable AngularMotors
This will basically use UE4's angular motors to keep all joints in place. Disabling this leads to a rag-doll like actor.

# Enable Collision Tags
This will allow the parser to also use information from collision tags within the URDF. By default this had to be disabled since it was causing issues.

# Collision Filter
The purpose of this is to select which links should have self-collisions disabled. Note that changes must be saved to take effect. 

Any changes here will only be applied the next time a robot is dragged in from the Content Browser into the game-world.

