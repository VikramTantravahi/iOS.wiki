**UIVIEW/UILABEL**

`outputLabel.text = " \(name) \(phone) "`
**_Error: Value of type 'UIView?' has no member 'text'_**

Corrected by changing from 

`@IBOutlet weak var outputLabel: UIView!` 

to 

`@IBOutlet weak var outputLabel: UILabel!`

***

`tapRecogniser.addTarget(self, action: #selector(self.viewTapped))`

**Error: Argument of '#selector' refers to instance method 'viewTapped()' that is not exposed to Objective-C, Add '@objc' to expose this instance method to Objective-C**

Auto corrected

***
