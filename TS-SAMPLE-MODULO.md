```
export default function App() {
  const STUDENTS = [
    { id: 0, name: "aaa" },
    { id: 1, name: "bbb" },
    { id: 2, name: "hellownakakabasakanapala" }
  ];

  const jumpleLetters = (str: string) => {
    const newStrs = str.split("");
    let newStr = "";
    newStrs.forEach((item, i) => {
      if (i % 2 === 0) {
        newStr += item.toUpperCase() + " ";
      } else {
        newStr += str + " ";
      }
      console.log(item);
    });

    return newStr;
  };

  return (
    <div>
      <>
        {STUDENTS.map((item, idx) => {
          return <div key={item.id}>{jumpleLetters(item.name)}</div>;
        })}
      </>
    </div>
  );
}`
```
