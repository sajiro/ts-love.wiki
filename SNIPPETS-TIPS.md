### YARN Check deps
```
yarn why @types/react
```

### //return the type of the function  if you dont know the type
```
function getChar() {
  return {name: 'aaa', email: 'bbbb', age: 21}
}

type popo = ReturnType<typeof getChar>

```

## ANOTHER DISCRIMINATED UNION SAMPLE

```
type AppEvent =
  | { kind: "click"; x: number; y: number }
  | { kind: "keypress"; key: string; code: number }
  | { kind: "focus"; element: HTMLElement };

function handleEvent(event: AppEvent) {
  switch (event.kind) {
    case "click":
      // We know it is a mouse click, so we can access `x` and `y` now
      console.log(`Mouse clicked at (${event.x}, ${event.y})`);
      break;
    case "keypress":
      // We know it is a key press, so we can access `key` and `code` now
      console.log(`Key pressed: (key=${event.key}, code=${event.code})`);
      break;
    case "focus":
      // We know it is a focus event, so we can access `element`
      console.log(`Focused element: ${event.element.tagName}`);
      break;
  }
}
```
## COMBINE MUTIPLE TYPES AND ASSIGN BASED ON SPECIFIC PROPERTY

```
type  AdminType  = {
    role:'admin',
    data: string;
    age:number;
    location:string
}

type GuestType = {
    role:'guest',
    email:string
  
}

type UserType = {
    role:'user',
}

type CombineTypes = AdminType | GuestType | UserType;

type AdminTypeOrGuestTypeOrUserType = Extract<CombineTypes, { role: "guest" | "admin" | "user" }>;

const kamote:AdminTypeOrGuestTypeOrUserType  = {
    role:'guest',
     email:'rrrrrr'

    /* role:"admin",
    data:'assdasd',
    age:21,
    location:'rrrr' */
    /* role:'user' */
   
    //data:'gegegege'
}
console.log(kamote);

const f = (d:AdminTypeOrGuestTypeOrUserType ) => d.role = 'admin';
console.log(f);
```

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