<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>E-commerce Catalog with Nested Documents in MongoDB</title>
</head>
<body>
<pre>
// ====== Sample Data Insertion ======
// Use your mongo shell or Mongoose equivalent

db.products.insertMany([
  {
    name: "T-Shirt",
    price: 29.99,
    category: "Apparel",
    variants: [
      { color: "Red", size: "M", stock: 100 },
      { color: "Blue", size: "L", stock: 50 },
      { color: "Black", size: "S", stock: 0 }
    ]
  },
  {
    name: "Sneakers",
    price: 89.99,
    category: "Footwear",
    variants: [
      { color: "White", size: "8", stock: 20 },
      { color: "White", size: "9", stock: 15 },
      { color: "Black", size: "10", stock: 5 }
    ]
  },
  {
    name: "Coffee Mug",
    price: 12.50,
    category: "Home & Kitchen",
    variants: [
      { color: "White", size: "300 ml", stock: 200 },
      { color: "Black", size: "350 ml", stock: 75 }
    ]
  }
]);

// ====== Query: Retrieve all products ======

db.products.find( { } ).pretty();

// ====== Query: Filter products by category ======

db.products.find(
  { category: "Apparel" }
).pretty();

// ====== Query: Project specific variant details ======

db.products.find(
  { "variants.color": "White" },
  {
    name: 1,
    "variants.$": 1  // returns only the variant that matched
  }
).pretty();

// ====== Using Mongoose (Node.js) example ======

const mongoose = require('mongoose');
const productSchema = new mongoose.Schema({
  name: String,
  price: Number,
  category: String,
  variants: [
    {
      color: String,
      size: String,
      stock: Number
    }
  ]
});

const Product = mongoose.model('Product', productSchema);

async function exampleQueries() {
  // retrieve all
  const all = await Product.find();
  console.log(all);

  // filter by category
  const footwear = await Product.find({ category: 'Footwear' });
  console.log(footwear);

  // project specific variant details
  const whiteVariants = await Product.find(
    { 'variants.color': 'White' },
    { name: 1, 'variants.$': 1 }
  );
  console.log(whiteVariants);
}

exampleQueries().catch(err => console.error(err));
</pre>

<p><strong>Key points:</strong></p>
<ul>
  <li>Each product document contains an array field `variants` consisting of nested documents. </li>
  <li>Nested documents are useful to model “one-to-many” style relationships (product → many variants) inside a single document. </li>
  <li>Queries on nested fields use dot-notation (e.g., `"variants.color": "White"`) as shown. :contentReference[oaicite:1]{index=1}</li>
  <li>Projection of array elements using positional operator (`$`) allows fetching just the matching nested element. </li>
  <li>Using Mongoose simplifies interacting with MongoDB from Node.js by defining a schema and running queries via the model methods. </li>
</ul>

</body>
</html>
