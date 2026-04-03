<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The Exchange Was Exquisite</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #111;
      color: #fff;
    }
    header {
      background: #000;
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      color: orange;
    }
    .container {
      padding: 20px;
      text-align: center;
    }
    .product {
      display: flex;
      justify-content: center;
      gap: 30px;
      flex-wrap: wrap;
    }
    .card {
      background: #222;
      padding: 15px;
      border-radius: 10px;
      width: 300px;
    }
    .card img {
      width: 100%;
      border-radius: 10px;
    }
    select, button {
      margin-top: 10px;
      padding: 10px;
      width: 100%;
      border-radius: 5px;
      border: none;
    }
    button {
      background: orange;
      color: black;
      font-weight: bold;
      cursor: pointer;
    }
    .cart {
      margin-top: 30px;
      background: #222;
      padding: 15px;
      border-radius: 10px;
    }
    footer {
      margin-top: 40px;
      padding: 20px;
      background: #000;
      text-align: center;
    }
  </style>
</head>
<body>

<header>
  <h1>The Exchange Was Exquisite</h1>
  <p>Owner: Ntokoto Nghonyama | Call: 0614827518</p>
</header>

<div class="container">
  <h2>Our T-Shirts</h2>
  <div class="product">

    <div class="card">
      <img src="white-shirt.png" alt="White T-Shirt">
      <h3>White T-Shirt</h3>
      <select id="size1">
        <option value="280">Small - R280</option>
        <option value="300">Medium - R300</option>
        <option value="320">Large - R320</option>
      </select>
      <button onclick="addToCart('White T-Shirt', 'size1')">Add to Cart</button>
    </div>

    <div class="card">
      <img src="black-shirt.png" alt="Black T-Shirt">
      <h3>Black T-Shirt</h3>
      <select id="size2">
        <option value="280">Small - R280</option>
        <option value="300">Medium - R300</option>
        <option value="320">Large - R320</option>
      </select>
      <button onclick="addToCart('Black T-Shirt', 'size2')">Add to Cart</button>
    </div>

  </div>

  <div class="cart">
    <h2>Cart</h2>
    <ul id="cartItems"></ul>
    <h3 id="total">Total: R0</h3>
  </div>
</div>

<footer>
  <p>© 2026 The Exchange Was Exquisite</p>
</footer>

<script>
  let total = 0;

  function addToCart(product, sizeId) {
    const price = parseInt(document.getElementById(sizeId).value);
    const sizeText = document.getElementById(sizeId).options[document.getElementById(sizeId).selectedIndex].text;

    const li = document.createElement('li');
    li.textContent = `${product} (${sizeText})`;
    document.getElementById('cartItems').appendChild(li);

    total += price;
    document.getElementById('total').textContent = 'Total: R' + total;
  }
</script>

</body>
</html>
