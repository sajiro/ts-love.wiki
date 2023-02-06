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