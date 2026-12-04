# MongoDB Assignment 1: Movie Database

**Database:** `Movie`  |  **Collections:** `Film`, `Actor`

---

## Table of Contents

- [Part A: Database and Collection Structure](#part-a-database-and-collection-structure)
- [Part B: Queries and Answers](#part-b-queries-and-answers)
- [Part C: Concepts Used](#part-c-concepts-used)
- [Important Execution Note](#important-execution-note)

---

## Part A: Database and Collection Structure

### Question 1
Create a database with the name `Movie`.

**Answer:**

```javascript
use Movie
```

### Question 2
Create a `Film` collection with the following fields:

- Film Id
- Title
- Year of release
- Genre / Category (a film can have more than one genre)
- Actors (first name and last name; more than one actor)
- Director (first name and last name; more than one director)
- Release details (place, date and rating)

**Answer:**

The `Film` collection is created automatically when documents are inserted.

```javascript
db.Film.insertMany([
  {
    filmId: 1,
    title: "Iron Man",
    year: 2008,
    genre: ["Action", "Sci-Fi"],
    actors: [
      { firstName: "Robert", lastName: "Downey" },
      { firstName: "Gwyneth", lastName: "Paltrow" }
    ],
    directors: [
      { firstName: "Jon", lastName: "Favreau" }
    ],
    releaseDetails: [
      { place: "USA", date: "2008-05-02", rating: 8 }
    ]
  },
  {
    filmId: 2,
    title: "Thor",
    year: 2011,
    genre: ["Action", "Fantasy"],
    actors: [
      { firstName: "Chris", lastName: "Hemsworth" },
      { firstName: "Tom", lastName: "Hiddleston" }
    ],
    directors: [
      { firstName: "Kenneth", lastName: "Branagh" }
    ],
    releaseDetails: [
      { place: "USA", date: "2011-05-06", rating: 7 }
    ]
  },
  {
    filmId: 3,
    title: "Joker",
    year: 2019,
    genre: ["Crime", "Drama"],
    actors: [
      { firstName: "Joaquin", lastName: "Phoenix" },
      { firstName: "Robert", lastName: "De Niro" }
    ],
    directors: [
      { firstName: "Todd", lastName: "Phillips" }
    ],
    releaseDetails: [
      { place: "USA", date: "2019-10-04", rating: 8 }
    ]
  },
  {
    filmId: 4,
    title: "Batman",
    year: 2019,
    genre: ["Action", "Crime"],
    actors: [
      { firstName: "Christian", lastName: "Bale" },
      { firstName: "Michael", lastName: "Caine" }
    ],
    directors: [
      { firstName: "Christopher", lastName: "Nolan" }
    ],
    releaseDetails: [
      { place: "USA", date: "2019-07-20", rating: 9 }
    ]
  },
  {
    filmId: 5,
    title: "Tenet",
    year: 2019,
    genre: ["Action", "Sci-Fi"],
    actors: [
      { firstName: "John", lastName: "Washington" },
      { firstName: "Robert", lastName: "Pattinson" }
    ],
    directors: [
      { firstName: "Christopher", lastName: "Nolan" }
    ],
    releaseDetails: [
      { place: "UK", date: "2020-08-26", rating: 8 }
    ]
  },
  {
    filmId: 6,
    title: "RRR",
    year: 2022,
    genre: ["Action", "Drama", "Historical"],
    actors: [
      { firstName: "Ram", lastName: "Charan" },
      { firstName: "NTR", lastName: "Rao" }
    ],
    directors: [
      { firstName: "S", lastName: "Rajamouli" }
    ],
    releaseDetails: [
      { place: "India", date: "2022-03-25", rating: 9 },
      { place: "USA", date: "2022-03-24", rating: 9 }
    ]
  },
  {
    filmId: 7,
    title: "Baahubali",
    year: 2015,
    genre: ["Action", "Fantasy"],
    actors: [
      { firstName: "Prabhas", lastName: "" },
      { firstName: "Rana", lastName: "Daggubati" }
    ],
    directors: [
      { firstName: "S", lastName: "Rajamouli" }
    ],
    releaseDetails: [
      { place: "India", date: "2015-07-10", rating: 9 }
    ]
  },
  {
    filmId: 8,
    title: "Devdas",
    year: 2002,
    genre: ["Romance", "Drama"],
    actors: [
      { firstName: "Shahrukh", lastName: "Khan" },
      { firstName: "Madhuri", lastName: "Dixit" }
    ],
    directors: [
      { firstName: "Sanjay", lastName: "Bhansali" }
    ],
    releaseDetails: [
      { place: "India", date: "2002-07-12", rating: 8 }
    ]
  },
  {
    filmId: 9,
    title: "Kal Ho Naa Ho",
    year: 2003,
    genre: ["Romance", "Drama"],
    actors: [
      { firstName: "Shahrukh", lastName: "Khan" },
      { firstName: "Madhuri", lastName: "Dixit" }
    ],
    directors: [
      { firstName: "Nikhil", lastName: "Advani" }
    ],
    releaseDetails: [
      { place: "India", date: "2003-11-28", rating: 8 }
    ]
  },
  {
    filmId: 10,
    title: "Eega",
    year: 2012,
    genre: ["Fantasy", "Comedy"],
    actors: [
      { firstName: "Nani", lastName: "" },
      { firstName: "Sudeep", lastName: "" }
    ],
    directors: [
      { firstName: "S", lastName: "Rajamouli" }
    ],
    releaseDetails: [
      { place: "India", date: "2012-07-06", rating: 8 }
    ]
  }
])
```

### Question 3
Create an `Actor` collection with the following fields:

- Actor Id
- First name
- Last name
- Address (street, city, state, country, pin-code)
- Contact details (email and phone number)
- Age

**Answer:**

The `Actor` collection is created automatically when documents are inserted.

```javascript
db.Actor.insertMany([
  {
    actorId: 1,
    firstName: "Robert",
    lastName: "Downey",
    address: {
      street: "Main St",
      city: "New York",
      state: "NY",
      country: "USA",
      pincode: "10001"
    },
    contact: {
      email: "robert@example.com",
      phone: "9000000001"
    },
    age: 61
  },
  {
    actorId: 2,
    firstName: "Chris",
    lastName: "Hemsworth",
    address: {
      street: "King St",
      city: "Melbourne",
      state: "Victoria",
      country: "Australia",
      pincode: "3000"
    },
    contact: {
      email: "chris@example.com",
      phone: "9000000002"
    },
    age: 42
  },
  {
    actorId: 3,
    firstName: "Joaquin",
    lastName: "Phoenix",
    address: {
      street: "Park Ave",
      city: "New York",
      state: "NY",
      country: "USA",
      pincode: "10002"
    },
    contact: {
      email: "joaquin@example.com",
      phone: "9000000003"
    },
    age: 51
  },
  {
    actorId: 4,
    firstName: "Christian",
    lastName: "Bale",
    address: {
      street: "King Rd",
      city: "London",
      state: "England",
      country: "UK",
      pincode: "SW1A"
    },
    contact: {
      email: "christian@example.com",
      phone: "9000000004"
    },
    age: 52
  },
  {
    actorId: 5,
    firstName: "Ram",
    lastName: "Charan",
    address: {
      street: "Lake Rd",
      city: "Hyderabad",
      state: "Telangana",
      country: "India",
      pincode: "500001"
    },
    contact: {
      email: "ram@example.com",
      phone: "9000000005"
    },
    age: 40
  },
  {
    actorId: 6,
    firstName: "NTR",
    lastName: "Rao",
    address: {
      street: "Park Rd",
      city: "Hyderabad",
      state: "Telangana",
      country: "India",
      pincode: "500002"
    },
    contact: {
      email: "ntr@example.com",
      phone: "9000000006"
    },
    age: 43
  },
  {
    actorId: 7,
    firstName: "Prabhas",
    lastName: "",
    address: {
      street: "Film Rd",
      city: "Hyderabad",
      state: "Telangana",
      country: "India",
      pincode: "500003"
    },
    contact: {
      email: "prabhas@example.com",
      phone: "9000000007"
    },
    age: 46
  },
  {
    actorId: 8,
    firstName: "Rana",
    lastName: "Daggubati",
    address: {
      street: "Hill Rd",
      city: "Hyderabad",
      state: "Telangana",
      country: "India",
      pincode: "500004"
    },
    contact: {
      email: "rana@example.com",
      phone: "9000000008"
    },
    age: 41
  },
  {
    actorId: 9,
    firstName: "Shahrukh",
    lastName: "Khan",
    address: {
      street: "Sea Rd",
      city: "Mumbai",
      state: "Maharashtra",
      country: "India",
      pincode: "400001"
    },
    contact: {
      email: "srk@example.com",
      phone: "9000000009"
    },
    age: 60
  },
  {
    actorId: 10,
    firstName: "Madhuri",
    lastName: "Dixit",
    address: {
      street: "Lake Rd",
      city: "Mumbai",
      state: "Maharashtra",
      country: "India",
      pincode: "400002"
    },
    contact: {
      email: "madhuri@example.com",
      phone: "9000000010"
    },
    age: 59
  }
])
```

---

## Part B: Queries and Answers

### Query 1
Insert at least 10 documents in the `Film` collection, satisfying the given conditions.

**Answer:**

The 10 `Film` documents are inserted using the `insertMany()` command in Question 2.

**Conditions covered:**

| Condition | Satisfied by |
|---|---|
| a. More than one genre | Iron Man, Thor, RRR and other films |
| b. More than one release place and date | RRR |
| c. At least three films with the same year | Joker, Batman and Tenet (year stored as 2019 in this dataset) |
| d. At least two films by the same director | Batman and Tenet (Christopher Nolan); RRR, Baahubali and Eega (S. Rajamouli) |
| e. Two films with both Shahrukh Khan and Madhuri Dixit | Devdas and Kal Ho Naa Ho |

### Query 2
Insert at least 10 documents in the `Actor` collection. Ensure the actors have acted in films in the `Film` collection.

**Answer:**

The 10 `Actor` documents are inserted using the `insertMany()` command in Question 3. Their names are also included in the `Film` documents.

### Query 3
Display all documents inserted in both collections.

**Answer:**

```javascript
db.Film.find()

db.Actor.find()
```

### Query 4
Add a value to the rating of the film whose title starts with `T`.

**Answer:**

```javascript
db.Film.updateOne(
  { title: /^T/ },
  { $set: { "releaseDetails.0.rating": 9 } }
)
```

To check the updated document:

```javascript
db.Film.find(
  { title: /^T/ },
  { title: 1, releaseDetails: 1 }
)
```

### Query 5
Add an actor named Tom Holland in the `Actor` collection. Also add the details of the film in which this actor has acted in the `Film` collection.

**Answer:**

Insert the actor:

```javascript
db.Actor.insertOne({
  actorId: 11,
  firstName: "Tom",
  lastName: "Holland",
  address: {
    street: "Park Lane",
    city: "London",
    state: "England",
    country: "UK",
    pincode: "SW1A"
  },
  contact: {
    email: "tom@example.com",
    phone: "9000000011"
  },
  age: 30
})
```

Insert the film:

```javascript
db.Film.insertOne({
  filmId: 11,
  title: "Spider-Man",
  year: 2017,
  genre: ["Action", "Adventure"],
  actors: [
    { firstName: "Tom", lastName: "Holland" }
  ],
  directors: [
    { firstName: "Jon", lastName: "Watts" }
  ],
  releaseDetails: [
    { place: "USA", date: "2017-07-07", rating: 8 }
  ]
})
```

To verify:

```javascript
db.Actor.find({ firstName: "Tom", lastName: "Holland" })

db.Film.find({ title: "Spider-Man" })
```

### Query 6
Delete the film `Spider-Man`.

**Answer:**

```javascript
db.Film.deleteOne({ title: "Spider-Man" })
```

To verify:

```javascript
db.Film.find({ title: "Spider-Man" })
```

### Query 7
Delete an actor named Tom Holland.

**Answer:**

```javascript
db.Actor.deleteOne({ firstName: "Tom", lastName: "Holland" })
```

To verify:

```javascript
db.Actor.find({ firstName: "Tom", lastName: "Holland" })
```

### Query 8
Delete all actors from the `Actor` collection whose age is greater than 50.

**Answer:**

```javascript
db.Actor.deleteMany({ age: { $gt: 50 } })
```

To verify the remaining documents:

```javascript
db.Actor.find()
```

> **Note:** Execute Query 9 before Query 8. See the [Important Execution Note](#important-execution-note).

### Query 9
Update the actor's address where Actor Id is 5.

**Answer:**

Actor Id 5 belongs to Ram Charan.

```javascript
db.Actor.updateOne(
  { actorId: 5 },
  {
    $set: {
      "address.street": "MG Road",
      "address.city": "Pune",
      "address.state": "Maharashtra",
      "address.country": "India",
      "address.pincode": "411001"
    }
  }
)
```

To verify:

```javascript
db.Actor.find({ actorId: 5 })
```

### Query 10
Update the genre of the film directed by Christopher Nolan.

**Answer:**

Christopher Nolan directed Batman and Tenet in this dataset. `updateMany()` changes the genre in both matching documents.

```javascript
db.Film.updateMany(
  {
    directors: {
      $elemMatch: { firstName: "Christopher", lastName: "Nolan" }
    }
  },
  { $set: { genre: ["Action", "Thriller"] } }
)
```

To verify:

```javascript
db.Film.find({
  directors: {
    $elemMatch: { firstName: "Christopher", lastName: "Nolan" }
  }
})
```

---

## Part C: Concepts Used

1. **Database**: A container used to store collections. The command `use Movie` switches to the Movie database. MongoDB creates the database physically when data is first stored in it.

2. **Collection**: A group of related documents. `Film` and `Actor` are the two collections used here. MongoDB creates a collection automatically when the first document is inserted.

3. **Document**: An individual record in a collection. Documents are stored in BSON, a binary representation of JSON-like data.

4. **`insertMany()`**: Inserts multiple documents in one command.

    ```javascript
    db.collectionName.insertMany([document1, document2])
    ```

5. **`insertOne()`**: Inserts a single document.

    ```javascript
    db.collectionName.insertOne({ field: value })
    ```

6. **`find()`**: Retrieves documents from a collection. `db.Film.find()` displays all Film documents; `db.Actor.find({ actorId: 5 })` displays documents matching the condition. A projection such as `{ title: 1 }` selects which fields to display.

7. **Embedded documents**: A document stored inside another document. Here `address`, `contact`, `actors`, `directors` and `releaseDetails` contain nested data. Example: `address: { street: "MG Road", city: "Pune" }`

8. **Arrays**: An array stores multiple values in one field. `genre` stores multiple genres, `actors` and `directors` store multiple people, and `releaseDetails` stores multiple release records.

9. **`updateOne()`**: Updates the first document that matches the filter.

    ```javascript
    db.collectionName.updateOne({ condition }, { $set: { field: newValue } })
    ```

10. **`updateMany()`**: Updates all documents that match the filter. Used in Query 10 because Christopher Nolan directed more than one film in the dataset.

11. **`$set` operator**: Adds a field or changes the value of an existing field without replacing the entire document. It can update nested fields using dot notation such as `"address.city"`.

12. **Regular expression**: `/^T/` matches strings that begin with the letter T. Used to find a film whose title starts with T.

13. **Array element update**: `"releaseDetails.0.rating"` refers to the `rating` field in the first element of the `releaseDetails` array. Array indexing starts at 0.

14. **`$elemMatch` operator**: Matches an array when at least one element satisfies all the specified conditions. Used to find films where one director element has both the given first name and last name.

15. **`deleteOne()`**: Deletes the first document that matches the condition.

    ```javascript
    db.collectionName.deleteOne({ condition })
    ```

16. **`deleteMany()`**: Deletes all documents that match the condition.

    ```javascript
    db.collectionName.deleteMany({ condition })
    ```

17. **`$gt` operator**: Greater than. `{ age: { $gt: 50 } }` matches actors whose age is strictly greater than 50. An actor aged exactly 50 is not included.

18. **Projection**: Controls which fields `find()` returns. A value of `1` includes a field. MongoDB includes `_id` by default unless it is explicitly excluded.

19. **Dot notation**: Used to access or update fields inside embedded documents or arrays. Examples: `"address.city"`, `"contact.email"`, `"releaseDetails.0.rating"`.

20. **`updateOne()` vs `updateMany()`**: `updateOne()` changes only the first matching document. `updateMany()` changes every matching document.

21. **`deleteOne()` vs `deleteMany()`**: `deleteOne()` removes only the first matching document. `deleteMany()` removes every matching document.

---

## Important Execution Note

The assignment lists Query 8 before Query 9. However, Query 8 deletes actors older than 50, including some of the actors in the initial dataset. Therefore, to demonstrate all queries on the same data, perform Query 9 before Query 8.

**Recommended execution order:**

1. Create the Movie database
2. Insert the Film documents
3. Insert the Actor documents
4. Display both collections
5. Execute Query 4
6. Execute Query 5
7. Execute Query 6
8. Execute Query 7
9. Execute Query 9
10. Execute Query 10
11. Execute Query 8 last

The year 2019 for Tenet is retained as requested for the assignment's same-year condition. The actor pairing in Devdas and Kal Ho Naa Ho is also retained as requested for this lab dataset.
