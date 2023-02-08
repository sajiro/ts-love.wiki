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

## Similar
```
// This
const handleInputChange: ChangeEventHandler<HTMLInputElement> = (e) => {

// is the same as this
const handleInputChange = (e: ChangeEvent<HTMLInputElement>): void => {
```