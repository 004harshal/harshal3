# harshal3 

</head>
<body>
  <header>
    <h1>Simple Shop</h1>
    <div id="cart">
      🛒 Cart: <span id="cart-count">0</span>
    </div>
  </header>

  <main>
    <div class="product" data-name="T-shirt" data-price="499">
      <h2>T-shirt</h2>
      <p>₹499</p>
      <button onclick="addToCart(this)">Add to Cart</button>
    </div>

    <div class="product" data-name="Jeans" data-price="999">
      <h2>Jeans</h2>
      <p>₹999</p>
      <button onclick="addToCart(this)">Add to Cart</button>
    </div>

    <div class="product" data-name="Sneakers" data-price="1499">
      <h2>Sneakers</h2>
      <p>₹1499</p>
      <button onclick="addToCart(this)">Add to Cart</button>
    </div>
  </main>

  <script src="script.js"></script>
</body>
</html>
