### Iteration / loops

```
const eventsMap =  new Map()

for (const [key, value] of eventsMap){
//
}

cont  [[key, value]] =  eventsMap
```

### Set for better performance 
```
const  myArr = [1,2,3]
//if you  dont want dups use set
const mySEt = new Set([1,2,3])

```

### Maps
```
const metaData=  new Map()

metaData.set('field', 'value')
//if you want temp calue u dont want to send to database use 'WEakMap()'

metaData.set(myEevnt, {focused:true})

//if you you are planning to delete/update the fields of an object use map for better performance
// in map if you dont provide a key you will not get value (see below)

const amp  = new Map()
amp.get('valueOf')// undefined


```

### eXtract the type of getContent()

```
import {getContent} from "builder.io"
const content = await getContent()

type Content  = Awaited<ReturnType><typeof getCOntent>
type ContentType =  NonNullable<Parameters><typeof getContent>[0]>


function content(content:Content, type:COntentType) {
//
}
```