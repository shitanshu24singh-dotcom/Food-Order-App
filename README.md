<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Food Order App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f9;
      margin: 0;
      padding: 20px;
    }
    h1 {
      text-align: center;
    }
    .menu, .cart {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-top: 20px;
    }
    .card {
      background: #fff;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      text-align: center;
    }
    .card h3 {
      margin: 10px 0;
    }
    button {
      padding: 8px 12px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      background: #2196F3;
      color: white;
    }
    button:hover {
      background: #1976D2;
    }
    .cart-item {
      background: #fff;
      padding: 10px;
      border-radius: 5px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .total {
      text-align: center;
      margin-top: 20px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <h1>Food Order App</h1>

  <h2>Menu</h2>
  <div class="menu" id="menu"></div>

  <h2>Your Cart</h2>
  <div class="cart" id="cart"></div>
  <p class="total">Total: ₹<span id="total">0</span></p>

  <script>
    const menuItems = [
      { id: 1, name: "Pizza", price: 250 },
      { id: 2, name: "Burger", price: 150 },
      { id: 3, name: "Pasta", price: 200 },
      { id: 4, name: "Sandwich", price: 100 },
      { id: 5, name: "Cold Coffee", price: 80 }
    ];

    const cart = [];
    const menuEl = document.getElementById("menu");
    const cartEl = document.getElementById("cart");
    const totalEl = document.getElementById("total");

    function renderMenu() {
      menuItems.forEach(item => {
        const card = document.createElement("div");
        card.className = "card";
        card.innerHTML = `
          <h3>${item.name}</h3>
          <p>₹${item.price}</p>
          <button onclick="addToCart(${item.id})">Add to Cart</button>
        `;
        menuEl.appendChild(card);
      });
    }

    function addToCart(id) {
      const item = menuItems.find(m => m.id === id);
      cart.push(item);
      renderCart();
    }

    function removeFromCart(index) {
      cart.splice(index, 1);
      renderCart();
    }

    function renderCart() {
      cartEl.innerHTML = "";
      let total = 0;
      cart.forEach((item, index) => {
        total += item.price;
        const cartItem = document.createElement("div");
        cartItem.className = "cart-item";
        cartItem.innerHTML = `
          ${item.name} - ₹${item.price}
          <button onclick="removeFromCart(${index})">Remove</button>
        `;
        cartEl.appendChild(cartItem);
      });
      totalEl.textContent = total;
    }

    renderMenu();
  </script>
</body>
</html>
