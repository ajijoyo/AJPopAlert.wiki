# PopAction

## Usage
By Default `PopAction` using `NSAttributedString`, but there is 2 way to inital AJPopAction : 
### 1. Using Init title a `String`
If you initial using type `String` it will set by default `font` to `systemFont(ofSize: 14)` and `foregroundColor` to `UIColor.darkText`  

### 2. Using Init title a `NSAttributedString`
If you initial using type `NSAttributedString` you have full control for styling textlabel.  


## Custom PopAction
`PopAction` is inheritance from `AJPopAction`  
You should inheritance a `AJPopAction` to create your custom action  
> Keep in mind, `AJPopAction` is inherintance a `UIControl`   

example : 
### 1. Create file at `AJPopAction`
```swift

class CustomButton : AJPopAction {

   var titleLabel : UILabel!
    var image : UIImageView!
    
    init(title:String,image:UIImage) {
        super.init(frame: .zero)
        titleLabel = UILabel()
        titleLabel.text = title
        
        self.image = UIImageView()
        self.image.image = image
        
        self.type = .normal
    }
    
    required init?(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }

}

```

### 2. Decleration `AJPopActionHandler`

`AJPopActionHandler` is callback with parameter a `UIViewController`

```swift
let button = CustomButton()
button.action = { (viewcontroller) in

}

let vc = AJPopAlert(title: "Lorem Ipsum", message: "Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum",position:.bottom)

vc.addAction(popAction: button)
```
