In this post, I show you how to parse JSON string into particular JavaScript Object (i.e. with a certain prototype).

JavaScript provides JSON.parse() API to parse JSON string into a JavaScript object. But in this post, I show you how to parse JSON string into a JavaScript object prototype using a constructor function.

# Parse JSON String into JavaScript Object Prototype or JavaScript Class
Let's create a JavaScript constructor function:
```javascript
function Post(){
    this.id = "";
    this.title = "";
    this.description = "";
    this.postedUser = new User();
}

function User(){
    this.id="";
    this.name = "";
    this.age = "";
}
```
To test, we need to create JSON object in JavaScript like:
```json
var json2 = {
    "post" : {
        "id" : "1",
        "title" : "post title",
        "description" : "post description",
        "postedUser" : {
            "id" : "1",
            "name" : "Ramesh",
            "age" : "29"
        }
    }
}
```
Now, we create a JavaScript function to parse above JSON into JavaScript object:
```javascript
function demo(){
    // parse to json string
    var jsonStr = JSON.stringify(json2);

    // parse json string into JavaScript Object
    var object = JSON.parse(jsonStr);

    console.log(object);
    console.log(object.getTitle());
}

demo();
```
# Complete Code and Output
```javascript
function Post(){
    this.id = "";
    this.title = "";
    this.description = "";
    this.postedUser = new User();
}

function User(){
    this.id="";
    this.name = "";
    this.age = "";
}

var json2 = {
    "post" : {
        "id" : "1",
        "title" : "post title",
        "description" : "post description",
        "postedUser" : {
            "id" : "1",
            "name" : "Ramesh",
            "age" : "29"
        }
    }
}

function demo(){
    // parse to json string
    var jsonStr = JSON.stringify(json2);

    // parse json string into JavaScript Object
    var object = JSON.parse(jsonStr);

    console.log(object);
    console.log(object.getTitle());
}

demo();
```


diagram here



