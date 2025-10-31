# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

Add your response here...
## **Array of Objects**
An **array of objects** is a common data structure used to store a collection of related **data**, where each item in the collection is an `object`. Each object within the array can have its own set of properties and values.

#### For example: 
```javascript
const users = [
  { name: "Julio", age: 25 },
  { name: "Maria", age: 30 },
  { name: "Carlos", age: 28 }

  //console.log(users[0].name); 
];
```

* This data structure is accessed by index `([])`.
* Each element inside the array is an object.
* You usually loop through it with `.forEach()`, `.map()`, or `for...of`.

## **Object of Objects**
An **Object of Objects** refers to a structure where an object's properties themselves hold other objects as their values. This creates a nested or hierarchical data structure.

* **Key-Value Pairs:** A basic JavaScript object is a collection of **key-value** pairs. The keys are typically `strings`, and the values can be of **any data type**, including primitive types (`strings`, `numbers`, `booleans`, `null`, `undefined`) or reference types (`arrays`, `functions`, and other `objects`).

```javascript
const users = {
  julio: { age: 25, city: "NYC" },
  maria: { age: 30, city: "Miami" },
  carlos: { age: 28, city: "LA" }

  //console.log(users.julio.age); 
};
```
* You access items by **key**, not by index.
* Each **key** acts like a unique ID or name.
* The **keys** must be unique — if you reuse a key name, the new value will overwrite the old one.

#### Comparison

An **array of objects** is useful when you need to store a list of similar items in a specific order — like users, products, or messages — and you’ll often loop through them or access them by index.

An **object of objects**, on the other hand, is better when you want to store data where each item can be identified by a unique key (like `usernames` or `IDs`), and you don’t care about the order. It allows for faster lookups and more direct access.

#### Tradeoffs
* **Arrays of objects** are great for ordered data and are easier to loop through when you need to perform the same operation on every element.

* **Objects of objects** are faster for lookups and updates but don’t maintain order and are less convenient when you need to iterate through everything.

#### My choice

Personally, I would choose to use an object of objects because it’s easier for me to access elements directly by their key rather than having to remember or find their index in an array. I find it more intuitive to reference data by name — for example, `users["julio"]` — instead of something like `users[2]`.



https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object