Welcome to the Javascriptnote wiki!

# Overskrift 1

## Overskrift 2
Her er noget javascrip jeg ikke forstår

```Javascript
const person = {
  name: "Bob",
  age: 25,
  job: "Designer",
  city: "New York"
};

const { job, city, ...remainingProperties } = person;

// { name: "Bob", age: 25 }
console.log(remainingProperties);
```