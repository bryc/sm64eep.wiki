1. `metadata.offset` should be renamed to `param.addr`
2. `param.bit` should be `i`, not `1 << i`. Do bitshift later.
3. `param.type` should be `param.id`
4. As-you-type input validation
5. Less obtrusive method for assigning events and handling widget params.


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
```