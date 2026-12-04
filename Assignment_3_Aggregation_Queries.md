# MongoDB Assignment 3: Query Operations and Aggregation

**Collections:** `Employee`, `Transaction` (from Assignment 2)

---

## Table of Contents

- [Query 1](#query-1)
- [Query 2](#query-2)
- [Query 3](#query-3)
- [Query 4](#query-4)
- [Query 5](#query-5)
- [Query 6](#query-6)
- [Query 7](#query-7)
- [Query 8](#query-8)
- [Query 9](#query-9)
- [Query 10](#query-10)

---

## Query 1
Find employees having designation as either `Manager` or `Floor Supervisor`.

**Answer:**

```javascript
db.Employee.find({
  designation: { $in: ["Manager", "Floor Supervisor"] }
})
```

## Query 2
Find an employee whose name ends with "l" and print the output in JSON format.

**Answer:**

```javascript
db.Employee.find({
  firstName: /l$/
}).forEach(printjson)
```

## Query 3
Display the name of an employee whose salary is greater than Rs. 60000 using a MongoDB cursor.

**Answer:**

```javascript
var cursor = db.Employee.find(
  { salary: { $gt: 60000 } },
  { firstName: 1, lastName: 1, _id: 0 }
)

cursor.forEach(function(doc) {
  print(doc.firstName + " " + doc.lastName)
})
```

## Query 4
Sort the employees in descending order of their designation.

**Answer:**

```javascript
db.Employee.find().sort({
  designation: -1
})
```

## Query 5
Count the total number of employees in a collection.

**Answer:**

```javascript
db.Employee.countDocuments()
```

## Query 6
Calculate the sum of the total amount paid for all the transaction documents.

**Answer:**

```javascript
db.Transaction.aggregate([
  {
    $group: {
      _id: null,
      totalAmount: { $sum: "$payment.totalAmount" }
    }
  }
])
```

## Query 7
Calculate the sum of the total amount paid for each payment type.

**Answer:**

```javascript
db.Transaction.aggregate([
  {
    $group: {
      _id: "$payment.type",
      totalAmount: { $sum: "$payment.totalAmount" }
    }
  }
])
```

## Query 8
Find the transaction id of the latest transaction.

**Answer:**

```javascript
db.Transaction.find(
  {},
  { transactionId: 1, transactionDate: 1, _id: 0 }
).sort({
  transactionDate: -1
}).limit(1)
```

## Query 9
Find the designation of employees who have made a transaction of amount greater than Rs. 500.

**Answer:**

```javascript
db.Transaction.aggregate([
  {
    $match: { "payment.totalAmount": { $gt: 500 } }
  },
  {
    $lookup: {
      from: "Employee",
      localField: "name",
      foreignField: "firstName",
      as: "emp"
    }
  },
  { $unwind: "$emp" },
  {
    $project: {
      _id: 0,
      designation: "$emp.designation"
    }
  }
])
```

## Query 10
Find the total quantity of a particular item sold using MapReduce.

Particular item: `"Laptop"`

**Answer (MapReduce):**

```javascript
var map = function() {
  if (this.transactionDetails.itemName == "Laptop") {
    emit(
      this.transactionDetails.itemName,
      this.transactionDetails.quantity
    );
  }
};

var reduce = function(key, values) {
  return Array.sum(values);
};

db.Transaction.mapReduce(
  map,
  reduce,
  { out: "item_quantity" }
)
```

Display the result:

```javascript
db.item_quantity.find().pretty()
```

**Modern MongoDB alternative (Aggregation Pipeline):**

> `mapReduce` is deprecated in recent MongoDB versions. The aggregation pipeline below gives the same result.

```javascript
db.Transaction.aggregate([
  {
    $match: { "transactionDetails.itemName": "Laptop" }
  },
  {
    $group: {
      _id: "$transactionDetails.itemName",
      totalQuantity: { $sum: "$transactionDetails.quantity" }
    }
  }
])
```
