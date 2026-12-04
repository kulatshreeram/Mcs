# MongoDB Assignment 2: Company Database

**Collections:** `Employee`, `Transaction`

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
Insert at least 5 documents in the `Employee` collection.

**Answer:**

```javascript
db.Employee.insertMany([
  {
    employeeId: 1,
    firstName: "Amit",
    lastName: "Shah",
    email: "amit@company.com",
    phone: "9000000001",
    address: {
      houseNo: 101,
      street: "MG Road",
      city: "Pune",
      state: "Maharashtra",
      country: "India",
      pincode: "411001"
    },
    salary: 50000,
    designation: "Developer",
    experience: 3,
    dateOfJoining: "2023-06-12",
    birthdate: "1998-04-15"
  },
  {
    employeeId: 2,
    firstName: "Rahul",
    lastName: "Patil",
    email: "rahul@company.com",
    phone: "9000000002",
    address: {
      houseNo: 202,
      street: "FC Road",
      city: "Pune",
      state: "Maharashtra",
      country: "India",
      pincode: "411004"
    },
    salary: 60000,
    designation: "Supervisor",
    experience: 5,
    dateOfJoining: "2021-03-10",
    birthdate: "1995-08-21"
  },
  {
    employeeId: 3,
    firstName: "Karan",
    lastName: "Mehta",
    email: "karan@company.com",
    phone: "9000000003",
    address: {
      houseNo: 303,
      street: "Link Road",
      city: "Mumbai",
      state: "Maharashtra",
      country: "India",
      pincode: "400050"
    },
    salary: 75000,
    designation: "Manager",
    experience: 8,
    dateOfJoining: "2018-07-20",
    birthdate: "1992-11-05"
  },
  {
    employeeId: 4,
    firstName: "Neha",
    lastName: "Joshi",
    email: "neha@company.com",
    phone: "9000000004",
    address: {
      houseNo: 404,
      street: "Park Street",
      city: "Mumbai",
      state: "Maharashtra",
      country: "India",
      pincode: "400001"
    },
    salary: 55000,
    designation: "Tester",
    experience: 4,
    dateOfJoining: "2022-01-15",
    birthdate: "1997-02-10"
  },
  {
    employeeId: 5,
    firstName: "Kunal",
    lastName: "Rao",
    email: "kunal@company.com",
    phone: "9000000005",
    address: {
      houseNo: 505,
      street: "Brigade Road",
      city: "Bangalore",
      state: "Karnataka",
      country: "India",
      pincode: "560001"
    },
    salary: 65000,
    designation: "Developer",
    experience: 6,
    dateOfJoining: "2020-09-01",
    birthdate: "1994-12-08"
  }
])
```

## Query 2
Insert multiple documents (an array of 10) into the `Transaction` collection.

**Answer:**

```javascript
db.Transaction.insert([
  {
    transactionId: 201,
    transactionDate: "2026-01-10",
    name: "Amit",
    transactionDetails: {
      itemId: 101,
      itemName: "Laptop",
      quantity: 1,
      price: 50000
    },
    payment: {
      type: "Credit",
      totalAmount: 50000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 202,
    transactionDate: "2026-01-15",
    name: "Rahul",
    transactionDetails: {
      itemId: 102,
      itemName: "Monitor",
      quantity: 2,
      price: 15000
    },
    payment: {
      type: "Debit",
      totalAmount: 30000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 203,
    transactionDate: "2026-02-05",
    name: "Karan",
    transactionDetails: {
      itemId: 103,
      itemName: "Keyboard",
      quantity: 5,
      price: 2000
    },
    payment: {
      type: "Cash",
      totalAmount: 10000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 204,
    transactionDate: "2026-02-15",
    name: "Neha",
    transactionDetails: {
      itemId: 104,
      itemName: "Mouse",
      quantity: 5,
      price: 1000
    },
    payment: {
      type: "Credit",
      totalAmount: 5000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 205,
    transactionDate: "2026-03-01",
    name: "Kunal",
    transactionDetails: {
      itemId: 105,
      itemName: "Printer",
      quantity: 1,
      price: 12000
    },
    payment: {
      type: "Debit",
      totalAmount: 12000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 206,
    transactionDate: "2026-03-10",
    name: "Amit",
    transactionDetails: {
      itemId: 106,
      itemName: "SSD",
      quantity: 2,
      price: 5000
    },
    payment: {
      type: "Cash",
      totalAmount: 10000,
      paymentSuccessful: true
    },
    remark: "Regular purchase"
  },
  {
    transactionId: 207,
    transactionDate: "2026-03-20",
    name: "Rahul",
    transactionDetails: {
      itemId: 107,
      itemName: "Tablet",
      quantity: 2,
      price: 20000
    },
    payment: {
      type: "Credit",
      totalAmount: 40000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 208,
    transactionDate: "2026-04-01",
    name: "Karan",
    transactionDetails: {
      itemId: 108,
      itemName: "Chair",
      quantity: 4,
      price: 5000
    },
    payment: {
      type: "Cash",
      totalAmount: 20000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 209,
    transactionDate: "2026-04-10",
    name: "Neha",
    transactionDetails: {
      itemId: 109,
      itemName: "Desk",
      quantity: 2,
      price: 8000
    },
    payment: {
      type: "Debit",
      totalAmount: 16000,
      paymentSuccessful: true
    },
    remark: ""
  },
  {
    transactionId: 210,
    transactionDate: "2026-04-20",
    name: "Kunal",
    transactionDetails: {
      itemId: 110,
      itemName: "Headset",
      quantity: 3,
      price: 3000
    },
    payment: {
      type: "Credit",
      totalAmount: 9000,
      paymentSuccessful: true
    },
    remark: ""
  }
])
```

> **Note:** `insert()` is deprecated in newer MongoDB versions. Use `db.Transaction.insertMany([...])` with the same array if your shell shows a deprecation warning.

## Query 3
Display all documents of both collections in a formatted manner.

**Answer:**

```javascript
db.Employee.find().pretty()

db.Transaction.find().pretty()
```

## Query 4
Update the salary of all employees by giving an increment of Rs. 4000.

**Answer:**

```javascript
db.Employee.updateMany(
  {},
  { $inc: { salary: 4000 } }
)
```

## Query 5
Update the remark for transaction id 201.

**Answer:**

```javascript
db.Transaction.updateOne(
  { transactionId: 201 },
  { $set: { remark: "Payment completed" } }
)
```

## Query 6
Update the designation of an employee named "Rahul" from Supervisor to Manager.

**Answer:**

```javascript
db.Employee.updateOne(
  { firstName: "Rahul", designation: "Supervisor" },
  { $set: { designation: "Manager" } }
)
```

## Query 7
Update the designation of an employee having Employee Id as 3.

**Answer:**

```javascript
db.Employee.updateOne(
  { employeeId: 3 },
  { $set: { designation: "Senior Manager" } }
)
```

## Query 8
Change the address of an employee having Employee Id as 1.

**Answer:**

```javascript
db.Employee.updateOne(
  { employeeId: 1 },
  {
    $set: {
      "address.houseNo": 505,
      "address.street": "Shivaji Road",
      "address.city": "Pune",
      "address.state": "Maharashtra",
      "address.country": "India",
      "address.pincode": "411005"
    }
  }
)
```

## Query 9
Delete the transaction made by "Amit" on "2026-03-10".

**Answer:**

```javascript
db.Transaction.deleteOne({
  name: "Amit",
  transactionDate: "2026-03-10"
})
```

## Query 10
Delete all employees whose first name starts with "K".

**Answer:**

```javascript
db.Employee.deleteMany({
  firstName: /^K/
})
```
