1. `metadata.offset` should be renamed to `param.addr`
2. `param.bit` should be `i`, not `1 << i`. Do bitshift later.
3. `param.type` should be `param.id`
4. As-you-type input validation
5. Less obtrusive method for assigning events and handling widget params.
6. Use a function for setting filename, instead of referring to a Node directly. **Much** cleaner.
7. The `grab` function should be a global method, not solely part of UIHandler - it is a utility function.
8. Rename `openFile` to `selectFile` or `chooseFile`.

**Note:** The metadata issue above can possibly be implemented using objects and prototypes?

```js
// This is one prototype that could possibly be used to avoid Node modifying

var update = function(param)
{
    console.log(param);
}

for(var i = 0; i < 10; i++)
{
    var elem  =  document.createElement("input");
    elem.type = "checkbox";
  
    (function(i){
        elem.addEventListener("click", function(){
            update(i);
        });
    })(i);
    document.body.appendChild(elem);
} 

// or 
                        (function (param) {
                            var o = elem(["input",{
                                type:'checkbox',
                                $_addEventListener: ["click", function(){ test(param); } ]
                            }]);
                            row.childNodes[1].appendChild(o);
                       })(["flag",i,j]);
```

Revisit the implementation of the **Interface**. Keep the same simple design. 
Look into which method of DOM manipulation is best.

Here is an interesting proposal: 
```html
<!doctype html>
<html>
    <head>
        <title>sm64eep</title>
        <meta charset="utf-8">
        <link rel="stylesheet" type="text/css" href="style.css">
        <script src="sm64eep.js"></script>
        <script>
        window.addEventListener("load", function() {
            var Editor = new SM64Editor();
            Editor.init();
        });
        </script>
    </head>
    <body id="SM64Editor">SM64Editor did not initialize.</body>
</html>
```

The `<body>` tag is empty, but has a very specific `id` set. The editor is designed to take up the entire page. 
`Editor.go()` will replace the entire `body#SM64Editor` content with the actual editor. 