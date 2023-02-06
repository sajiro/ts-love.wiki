## EXTRACT

```
type Trip =
  | {
      origin: {
        uuid: string;
        city: string;
      };
    }
  | { originUuid: string };


// get a type from a discriminated type
type TripWithOriginRef = Extract<Trip, { originUuid: string }>;
const tripWithOriginRef = { originUuid: "123" };

const tripWithOriginWhole = {
  origin: {
    uuid: "string",
    city: "string",
  },
};
const hasOriginRef = (trip: Trip): trip is TripWithOriginRef => {
  return "originUuid" in trip;
};

// get the TripWithOriginRef using filter
const result = [tripWithOriginRef, tripWithOriginWhole].filter(hasOriginRef);
console.log(result);

// hover result so you will see the importance
/* type of the result should be 
const result: {
  originUuid: string;
}[] 
because we are filtering 
*/
```