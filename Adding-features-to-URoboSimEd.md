One might find it useful to change a variable at runtime that is not part of URoboSimEd. This is a quick tutorial on how new features can be added to URoboSimEd. I will show how the Enable Shape Collision check box was added.

1. Add a new variable in URoboSimEd.h:

`bool bEnableShapeCollisions = false;`

2. Copy/paste one of the code blocks inside URoboSimEdModeToolkit. Note that the order of these code blocks determines the order in which they will appear in the editor. I needed a checkbox so I copied another checkbox:

	`//Enable UROSBridge-----------------`
			`+ SVerticalBox::Slot()`
		`.AutoHeight()`
		`.HAlign(HAlign_Center)`
		`.Padding(5)`
		`[`
			`SNew(SHorizontalBox)`
			`+ SHorizontalBox::Slot()`
		`.AutoWidth()`
		`.Padding(10)`
		`[`
			`SNew(STextBlock)`
			`.Text(LOCTEXT("EnableUROSBridgeLabel", "Enable UROSBridge"))`
		`]`
	`+ SHorizontalBox::Slot()`
		`[`
			`SNew(SCheckBox)`
			`.ToolTipText(LOCTEXT("EnableUROSBridgeToolTip", "If enabled, will try to connect to a server once game starts."))`
		`.IsChecked(ECheckBoxState::Unchecked)`
		`.OnCheckStateChanged_Static(&Locals::SetUROSBridge)`
		`]`
		`]`

3. Change the labels and their descriptions. 

4. Inside Locals, create a new function depending on if you want to implement a checkbox, button, etc. In this case I can start with SetUROSBridge.

`static void SetUROSBridge(ECheckBoxState NewCheckedState) {			`
			`if (IURoboSimEd::IsAvailableEd()) {`
				`FURoboSimEdModule& placeHolder = IURoboSimEd::GetEd();`
				`placeHolder.bEnableUROSBridge = (NewCheckedState == ECheckBoxState::Checked) ? true : false;`
			`}			`
		`}`

5. Changed the name and replaced placeHolder.bEnableUROSBridge. Now scroll down to where the code block you copied/pasted earlier and make sure this function is called.

`		.OnCheckStateChanged_Static(&Locals::SetShapeCollision)`

6. We need this functionality inside RRobot.cpp and have included the interface inside RRobot.h. To make use of it inside RRobot.cpp, we start by making a variable inside RRobot.h, we'll give it the identical name.

`	bool bEnableShapeCollisions;`

7. Now going into RRobot.cpp, in the constructor, we can initialize this value. 

`		bEnableUROSBridge = placeHolder.bEnableUROSBridge;`

8. Now this value can be referenced anywhere inside RRobot.cpp. 

`if (!bEnableShapeCollisions) {`
			`ShapeComp->SetCollisionResponseToAllChannels(ECollisionResponse::ECR_Ignore);`
		`}`