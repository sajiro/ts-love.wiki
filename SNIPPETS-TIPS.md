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