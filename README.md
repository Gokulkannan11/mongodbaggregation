
# MongoDB Aggregation & Logical Operators – Full Examples

This guide demonstrates MongoDB **Aggregation Framework** and **Logical Operators** using a sample dataset. All examples are in **one file**.

---

## 1. Sample Dataset

```js
// Orders Collection
db.orders.insertMany([
  { _id: 1, cust_id: "C001", status: "A", amount: 500, items: ["pen", "book"] },
  { _id: 2, cust_id: "C002", status: "B", amount: 200, items: ["pencil", "eraser"] },
  { _id: 3, cust_id: "C001", status: "A", amount: 300, items: ["notebook", "scale"] },
  { _id: 4, cust_id: "C003", status: "A", amount: 700, items: ["bag", "bottle"] }
])

// Customers Collection
db.customers.insertMany([
  { _id: "C001", name: "Alice", age: 28, status: "active" },
  { _id: "C002", name: "Bob", age: 17, status: "pending" },
  { _id: "C003", name: "Charlie", age: 35, status: "active" }
])
```

---

## 2. Aggregation Examples

### 2.1 `$match`

Filter orders with status = "A":

```js
db.orders.aggregate([
  { $match: { status: "A" } }
])
```

### 2.2 `$group`

Group orders by `cust_id` and calculate total amount:

```js
db.orders.aggregate([
  { $group: { _id: "$cust_id", totalAmount: { $sum: "$amount" } } }
])
```

### 2.3 `$project`

Select fields with computed tax (10% of amount):

```js
db.orders.aggregate([
  { $project: { cust_id: 1, amount: 1, tax: { $multiply: ["$amount", 0.1] } } }
])
```

### 2.4 `$sort`

Sort customers by age descending:

```js
db.customers.aggregate([
  { $sort: { age: -1 } }
])
```

### 2.5 `$limit & $skip`

Get the 2nd most expensive order:

```js
db.orders.aggregate([
  { $sort: { amount: -1 } },
  { $skip: 1 },
  { $limit: 1 }
])
```

### 2.6 `$lookup`

Join `orders` with `customers`:

```js
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "cust_id",
      foreignField: "_id",
      as: "customerDetails"
    }
  }
])
```

### 2.7 `$unwind`

Flatten `items` array in orders:

```js
db.orders.aggregate([
  { $unwind: "$items" }
])
```

### 2.8 Full Pipeline

Top 2 customers by total amount (status = "A"):

```js
db.orders.aggregate([
  { $match: { status: "A" } },
  { $group: { _id: "$cust_id", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } },
  { $limit: 2 }
])
```

---

## 3. Logical Operators Examples

### 3.1 `$and`

Active customers older than 25:

```js
db.customers.find({
  $and: [
    { age: { $gt: 25 } },
    { status: "active" }
  ]
})
```

### 3.2 `$or`

Customers under 18 or pending:

```js
db.customers.find({
  $or: [
    { age: { $lt: 18 } },
    { status: "pending" }
  ]
})
```

### 3.3 `$not`

Customers **not older than 30**:

```js
db.customers.find({
  age: { $not: { $gt: 30 } }
})
```

### 3.4 `$nor`

Customers who are **neither active nor younger than 20**:

```js
db.customers.find({
  $nor: [
    { status: "active" },
    { age: { $lt: 20 } }
  ]
})
```

---

## 4. Combined Example

Active customers older than 25 and their total order amount:

```js
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "cust_id",
      foreignField: "_id",
      as: "customerInfo"
    }
  },
  { $unwind: "$customerInfo" },
  { $match: { $and: [ { "customerInfo.age": { $gt: 25 } }, { "customerInfo.status": "active" } ] } },
  { $group: { _id: "$cust_id", totalSpent: { $sum: "$amount" } } },
  { $sort: { totalSpent: -1 } }
])
```

---

✅ This single file contains:

* Sample dataset
* All aggregation stages (`$match`, `$group`, `$project`, `$sort`, `$limit`, `$skip`, `$lookup`, `$unwind`)
* Logical operators (`$and`, `$or`, `$not`, `$nor`)
* Combined pipeline example
