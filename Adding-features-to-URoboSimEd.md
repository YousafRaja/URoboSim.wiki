One might find it useful to change a variable at runtime that is not part of URoboSimEd. This is a quick tutorial on how new features can be added to URoboSimEd. I will show how the Enable Shape Collision check box was added.

1. Added a new variable in URoboSimEd.h:

`bool bEnableShapeCollisions = false;`

2. Copy/pasted one of the code blocks inside URoboSimEdModeToolkit. Note that the order of these code blocks determines the order in which they will appear in the editor. I needed a checkbox so I copied the code block for another checkbox that started like this:

	`//Enable UROSBridge-----------------`

3. Changed the labels, descriptions and comments. 

4. Inside Locals, copied and pasted one of the existing functions. In this case, I needed a checkbox so I can start with SetUROSBridge.

`static void SetUROSBridge(ECheckBoxState NewCheckedState) {			`
			`if (IURoboSimEd::IsAvailableEd()) {`
				`FURoboSimEdModule& placeHolder = IURoboSimEd::GetEd();`
				`placeHolder.bEnableUROSBridge = (NewCheckedState == ECheckBoxState::Checked) ? true : false;`
			`}			`
		`}`

5. Changed the name and replaced placeHolder.bEnableUROSBridge. Now scroll down to the code block you copied/pasted earlier and make sure this function is called.

`		.OnCheckStateChanged_Static(&Locals::SetShapeCollision)`

6. We need this functionality inside RRobot.cpp which already has included the interface "IURoboSimEd.h" inside RRobot.h. To make use of it inside RRobot.cpp, we start by making a variable inside RRobot.h, we'll give it the identical name.

`	bool bEnableShapeCollisions;`

7. Now going into RRobot.cpp, in the constructor, we can initialize this value. 

`	bEnableShapeCollisions = placeHolder.bEnableShapeCollisions;`

8. Now this value can be referenced anywhere inside RRobot.cpp. 

`if (!bEnableShapeCollisions) {`
			`ShapeComp->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Ignore);`
		`}`