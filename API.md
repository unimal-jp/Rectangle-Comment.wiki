## 1. Initialization

Rectangle-Comment is initialized by calling the constructor of RectangleComment class with the id of the target \<img\> tag.

    var rectangleComment = new RectangleComment("example");

HTML:

    <div style="position: relative">
      <img id="example" src="example.jpg">
    </div>

**Note: You must set "position" property in CSS of the parent element of the \<img\> tag "relative".**

The constructor's second argument is an object that allows you to initialize Rectangle-Comment with Options/Callbacks.

    var rectangleComment = new RectangleComment("example",
      {
        resources : {
          labelAddButton : "Add"
        },

        onBeforeRectCreated : function(x, y, width, height, color, number, comment) {
          return {
            userName : "Tom",
            userIcon : "http://icon.test/img/tom.png",
            date : "2016/01/06 20:50:30"
          };
        }
      }
    );

## 2. Options

### 2.1 resources

An object listing resources on the UI.

* labelAddButton : Specify string as label of button to add rectangle

Example:

    resources : {
      labelAddButton : "Add"
    },

## 3. Callbacks

### 3.1 onBeforeRectCreated

CallBack called before a rectangle is added on the image after user clicks add button.  
You can use this callback for two purposes: the first is to persist data passed from the arguments to a database and so on, the second is to return options to specify properties of a new rectangle to be added.

Example:

    function(x, y, width, height, color, number, comment) {
        //Persist data
     
        return {
            userName : "Tom",
            userIcon : "http://icon.test/img/tom.png",
            date : "2016/01/06 20:50:30"
        };
    }

Return value is an object to specify properties of a rectangle to be added.

* userName : 
* userIcon : 
* date : String not Date object.

Or a rectangle will not be added on the image if callback returns false.

    function(x, y, width, height, color, number, comment) {      
        return false;
    }

Arguments:

* x : (number)
* y :  (number)
* width :  (number)
* height : (number)
* color : (string)
* number : (number)
* comment : (string)

## 5. Functions

### 5.1 addRect

Add a rectangle. The purpose is to restore the rectangles which you persisted to a database and so on before.

Example:

    rectangleComment.addRect(
      50, 50, 100, 100, 
      "rgba(255,255,255,0.90)", 
      "Hello!", 
      "2016/01/07 10:35:24", 
      "imaguma", 
      "img/imaguma.png"
    );

Arguments:

    rectangleComment.addRect(x, y, width, height, color, comment, date, userName, userIcon)

* x : (number)
* y :  (number)
* width :  (number)
* height : (number)
* color : (string)
* comment : (string)
* date : (string)
* userName : (string)
* userIcon : (string)

### 5.2 setBorderColor

Set the border color of rectangles to be added after this function is called.

Example:

    rectangleComment.addRect("rgba(255,0,0,0.90)");

Argument:

    rectangleComment.addRect(color);

* color : (string)

### 5.3 resizeImage

Resize the image. The rectangles on the image will be Resized together.  
Specify value as a percentage.

Example:

    rectangleComment.resizeImage(80);

### 5.4 disable

Disable adding new rectangles and hide the rectangles added already. 

Example:

    rectangleComment.disable();

### 5.5 enable

Enable adding new rectangles and show the rectangles added already.

Example:

    rectangleComment.enable();