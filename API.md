## Initialization

Rectangle-Comment is initialized by calling the constructor of RectangleComment class with the id of the target img tag.

    var rectangleComment = new RectangleComment("example");

HTML:

     <img id="example" src="example.jpg">

The constructor's second argument is an object that allows you to initialize Rectangle-Comment with Options:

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
        },
      }
    );