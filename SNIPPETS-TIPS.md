## OPTIONAL 

```
function addWithCallback(x: number, callback?: () => void) {
  console.log(x);
  callback?.(); //shorthand
  /*   longhand 
  if (callback){
    callback()
  }
  */
}
console.log(addWithCallback(1));
```