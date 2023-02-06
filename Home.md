## Typescript "IN" operator

```
export const PrintDeliminated = (doc: DeliminatedDoc) => {
  return <></>;
};

export const PrintPlain = (doc: PlainDoc) => {
  return <></>;
};

export const PrintDoc = (doc: DeliminatedDoc | PlainDoc) => {
  if ("field" in doc) {
    PrintDeliminated();
  } else {
    PrintPlain();
  }
};

```

## Type Predicates (using IS)

```
//#Type Predicates

type FinalInvoice = {
  name: "FinalInvoice";
};

type DraftInvoice = {
  name: "DraftInvoice";
};

type Invoice = FinalInvoice | DraftInvoice;

const isFinalInvoice = (invoice: Invoice): invoice is FinalInvoice => {
  return invoice.name === "FinalInvoice";
};

const isDraftInvoice = (invoice: Invoice): invoice is DraftInvoice => {
  return invoice.name === "DraftInvoice";
};

const amo : Invoice = {
  name:"DraftInvoice"
}

console.log(isFinalInvoice(amo));
```


## Module into types

```
//constants.ts 

export const ADD_TODO = "ADD_TODO";
export const DELETE_TODO = "DELETE_TODO ";
export const EDIT_TODO = "EDIT_TODO ";

//main.ts file
export type ActionModule = typeof import ("./constants");

export type Actions = ActionModule[keyof ActionModule];
// this is like below 

export type Actions = "ADD_TODO" | "DELETE_TODO" | "EDIT_TODO"


```

## (design system / styling ) typehelper for custom type with random type

```
type IconSize  = LooseAutoComplete<"sm" | "xs">;
type LooseAutoComplete<T extends string> = T | Omit<string, T>

interface IconProps {
    size:IconSize;
}

export const Icon = (props:IconProps) => {
    return <></>
}

const Component = () => {
    return (
        <>
            <Icon size= "xs"></Icon>
            <Icon size= "something"></Icon>
        </>
    )
}

```
## Create new set 

```
 const createSet = <T,>() => {
   return new Set<T>();
};

const createSet = <TItem> () : Set<TItem> => {
return new Set()
} 

const strinSet = createSet<string>();
const numSet = createSet<number>();
const unknownSet = createSet();

```
## Use generic function 

```

const returnAmp = <TItem>(t:IItem) => {
return t
} 

```

## Use generic interface 

```
interface DataWrapper<Tdata> {
  data:Tdata
}

type userData = DataWrapper<User>

export  interface User {
   id:number;
    name:string;
}

const user:userData = {
data:{
 id:1
}
}

# OR

type UserData = DataContainer<{
id:number;
    name:string;
}>

```

## Create Table component using Generics

```
type TableData = {
  id: number;
  name: string;
};

interface TableProps<TItem> {
  items: TItem[];
}

export const Table = <TItem extends Partial<TableData>>(
  props: TableProps<TItem>
) => {
  const { items } = props;
  const _onClick = (item: TItem) => {
    console.log("popo", item.name);
  };
  return (
    <div>
      {items.map((item, i) => {
        return (
          <li key={i} onClick={() => _onClick(item)}>
            {i}.{item.name} {item.id}
          </li>
        );
      })}
    </div>
  );
};

export const Component = () => {
  return (
    <>
      <Table
        items={[
          { id: 1, name: "aaaa" },
          { id: 2, name: "bbbbb" },
        ]}
      ></Table>
      
    </>
  );
};
```

## better catch error using coersing

```try {
// condition
}catch(e) {
if (e instance of Error){
 return e.message
}
}
```


## narrow down branches of union type

```const coerseAmount = (amount:number | {amount:number}) => {
 if (typeof amount === 'object'){
    return amount
}
return amount.amount
}
```

## assign dynamic keys

 ```
const cache: Record<string, string> = {};
```




## type arguments passing
//before :  const guitarist = new Set(); it will be unknown and you will be able to pass either string or number
```
  const guitarist = new Set<string>();

  guitarist.add('aaaa');
  guitarist.add(1);
```
```
function length<T>(list: List<T>) {
  return list.rest === undefined ? 0 : 1 + length(list.rest);
}
```
This function does not do anything with the elements of the list, so it can be generic over the element type.




## use this better 
```
class Queue<T> {
  private data = [];
  push = (item: T) => this.data.push(item);
  pop = (): T => this.data.shift();
}

class Queue {
       private data = [];
       push = (item) => this.data.push(item);
       pop = () => this.data.shift();
      }

      const queue = new Queue();
      queue.push(0);
      queue.push("1"); // Oops a mistake

```
## Adding or implement new  dynamic properties in a type(discriminated unions)
```
type User = {
  id: number;
  name: string;
} & adminRole;
type adminRole =
  | {
      role: 'admin';
      password: string;
    }
  | { role: 'user' };
  
export const defaultUser: User = {
  id: 1,
  name: 'aaa',
  role: 'admin',
};
```
function with generic variable 
```
const amp<T> = (val:T) => {
return val
}
```


## dont use return type unless ....
```
type Event = 'WINDOW_FOCUSED' | 'WINDOW_BLURRED';
type StateD = {
  lastUpdate: number;
  isFocused: boolean;
};

export const handleState = (event: Event): StateD => {
  if (event === 'WINDOW_BLURRED') {
    return { isFocused: false, lastUpdate: Date.now() };
  } else {
    return { isFocused: true, lastUpdate: Date.now() };
  }
};
```

## make sure objects have required props
```
interface starship {
  name:string;
  enable:boolean;
}

const starships: Record<string, starship> = {
    one:{
      name:"wakoko",
      enable:true
    },
    two:{
      name:"wahihi",
      enable:false
    }
}

```

## short circuit evaluation
```
const content = undefined
const { item } = content || {}
console.log(item)                       // undefined
```

## Create new type based on old type but add new properties 

```
export interface ISendEventRequestBody {
  idType: string;
  id: string;
  tags: string[];
  type?: CommonEventType;
  subject: string;
  messageData: string;
}

type IEventInfoType = Pick<ISendEventRequestBody, 'type' | 'subject'> & {
  status: string;
};
```