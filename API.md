## Initialization

Rectangle-Comment is initialized by calling the constructor of RectangleComment class with the id of the target img tag.

    var rectangleComment = new RectangleComment("example");

HTML:

     <img id="example" src="example.jpg">

The constructor's second argument is an object that allows you to initialize Rectangle-Comment with Options/Callbacks:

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

## Options

### resources

An object listing resources on the UI.

* labelAddButton : Specify string as label of button to add rectangle

Example:

    resources : {
      labelAddButton : "Add"
    },

## Callbacks

### onBeforeRectCreated

Example:

    function(x, y, width, height, color, number, comment) {      
        return {
            userName : "Tom",
            userIcon : "http://icon.test/img/tom.png",
            date : "2016/01/06 20:50:30"
        };
    }

A rectangle will not be added on the image if callback returns false.

    function(x, y, width, height, color, number, comment) {      
        return false;
    }