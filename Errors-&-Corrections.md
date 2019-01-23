**UIVIEW/UILABEL**

`outputLabel.text = " \(name) \(phone) "`
**_Error: Value of type 'UIView?' has no member 'text'_**

Corrected by changing from 

`@IBOutlet weak var outputLabel: UIView!` 

to 

`@IBOutlet weak var outputLabel: UILabel!`
