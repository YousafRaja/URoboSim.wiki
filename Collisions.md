# Disabling Self Collisions
Self-collision needs to be disabled on certain links which contain meshes that will collide with other links. 

This is done during robot generation by first adding every link to a custom collision channel that's reserved for the robot (currently using _ECC_GameTraceChannel1_). Next, for any link on which self-collision should be disabled, it must be specified in robot.cpp inside the CreateActorsFromNode class.

`if (Link->Name.Contains("wheel_link") || Link->Name.Contains("shoulder") || Link->Name.Contains("arm") || Link->Name.Contains("finger_link")) {`
			`//Prevents certain links from colliding with themselves.`
			`MeshComp->SetCollisionResponseToChannel(ECollisionChannel::ECC_GameTraceChannel1, ECollisionResponse::ECR_Ignore);`
			`MeshComp->WeldTo(ParentComp);`
		`}`

The above code disables collision on wheel, shoulder, arm and finger joints by setting them to ignore the robot's custom collision channel.

# URDF Collision Tags
At the moment, the URDF parser has been modified to ignore all collision tags and only use the visual tags when creating the robot.