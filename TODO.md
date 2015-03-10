1. Implement edit ability for Global values (Sound / Language)
2. _As-you-type input validation (Low priority, since a simple parseInt does a lot of the work)_

# Redesign

1. Rewrite the HTML generation code to be cleaner completely self-contained.
2. Start the redesign. Make the interface more user-friendly, and give it a nice styled look.
2. Implement "Dropdown" File menu - add options like Copy, Paste, Clear, Close, New, etc.
3. Visual effect/flash that indicates to the user that a file was loaded / changed.
2. Some form of indicator that unsaved changes were made - "Popup" message asking to confirm. (Low priority)

## File "Menu"
The GUI is currently very simple. There are buttons directly on the page for Save, Save As and Load, including a slot switch utility.

In order to implement additional functions, such as Clear slot,  Copy / Paste slot, and Close file, a more concise UI should be used - such as a dropdown menu.

This can be done best through a complete UI redesign. I may redesign the app once I am satisfied with the general functionality of the app being solid. 

## Reimplement the HTML generation functions

Revisit the implementation of the **Interface**. Keep the same simple design. 
Look into which method of DOM manipulation is best.

Here is an interesting proposal (Note the inline JS must be in its own file): 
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



----------

---------

# Generating HTML without modifying HTMLElement Object

Keeping this here just in case. I'm not planning to change it. I honestly can't think of a better way than assigning properties, besides using attributes such as `id="foo"` or `data-*="foo"`. There is also the choice of assigning _many_ different custom eventListeners to each element, like an anonymous function wrapper.

It is extremely convenient to assign parameters directly to the `HTMLElement` itself. And I dislike using attributes because they're needlessly long text, and not as flexible as modifying the `HTMLElement` object itself.

"Less obtrusive method for assigning events and handling widget params."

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