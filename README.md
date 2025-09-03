# Soso<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <title>靜態購物網站範例</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background: #111; color: #eee; }
    header, nav, footer { background: #222; padding: 1em; text-align: center; }
    nav a { color: #fff; margin: 0 10px; text-decoration: none; }
    .container { padding: 2em; }
    .product { border: 1px solid #444; padding: 1em; margin: 1em; display: inline-block; width: 200px; background: #1b1b1b; }
    button { background: #e91e63; color: white; border: none; padding: 8px 12px; cursor: pointer; }
    button:hover { background: #ff4081; }
    .hidden { display: none; }
    .cart, .profile, .wholesale { margin-top: 2em; }
  </style>
</head>
<body>
  <header>
    <h1>購物網站範例</h1>
    <p id="user-status">尚未登入</p>
  </header>

  <nav>
    <a href="#" onclick="showPage('home')">首頁</a>
    <a href="#" onclick="showPage('cart')">購物車</a>
    <a href="#" onclick="showPage('profile')">會員中心</a>
    <a href="#" onclick="showPage('wholesale')">批貨專區</a>
    <a href="#" onclick="login()">登入</a>
  </nav>

  <div class="container">
    <!-- 首頁商品 -->
    <div id="home" class="page">
      <h2>商品列表</h2>
      <div class="product">
        <h3>商品 A</h3>
        <p>NT$500</p>
        <button onclick="addToCart('商品 A', 500)">加入購物車</button>
      </div>
      <div class="product">
        <h3>商品 B</h3>
        <p>NT$800</p>
        <button onclick="addToCart('商品 B', 800)">加入購物車</button>
      </div>
    </div>

    <!-- 購物車 -->
    <div id="cart" class="page hidden">
      <h2>購物車</h2>
      <ul id="cart-items"></ul>
      <p id="cart-total">總計: NT$0</p>
    </div>

    <!-- 會員中心 -->
    <div id="profile" class="page hidden">
      <h2>會員中心</h2>
      <p>會員等級: <span id="user-level">一般</span></p>
      <p>點數: <span id="user-points">0</span></p>
      <h3>購買紀錄</h3>
      <ul id="purchase-history">
        <li>目前沒有購買紀錄</li>
      </ul>
    </div>

    <!-- 批貨專區 -->
    <div id="wholesale" class="page hidden">
      <h2>批貨專區（賣家專用）</h2>
      <div class="product">
        <h3>商品 A (批發)</h3>
        <p>NT$400</p>
      </div>
      <div class="product">
        <h3>商品 B (批發)</h3>
        <p>NT$600</p>
      </div>
    </div>
  </div>

  <footer>
    <p>© 2025 購物網站範例</p>
  </footer>

  <script>
    let cart = [];
    let user = { loggedIn: false, level: "一般", points: 0, purchases: [] };

    function showPage(pageId) {
      document.querySelectorAll(".page").forEach(p => p.classList.add("hidden"));
      document.getElementById(pageId).classList.remove("hidden");
    }

    function addToCart(name, price) {
      cart.push({ name, price });
      updateCart();
      alert(name + " 已加入購物車！");
    }

    function updateCart() {
      let cartList = document.getElementById("cart-items");
      cartList.innerHTML = "";
      let total = 0;
      cart.forEach(item => {
        let li = document.createElement("li");
        li.textContent = item.name + " - NT$" + item.price;
        cartList.appendChild(li);
        total += item.price;
      });
      document.getElementById("cart-total").textContent = "總計: NT$" + total;
    }

    function login() {
      user.loggedIn = true;
      user.level = "VIP"; // 假設登入後是 VIP
      user.points = 120;
      user.purchases = ["商品 A - NT$500", "商品 B - NT$800"];
      document.getElementById("user-status").textContent = "已登入 (VIP)";
      document.getElementById("user-level").textContent = user.level;
      document.getElementById("user-points").textContent = user.points;
      let history = document.getElementById("purchase-history");
      history.innerHTML = "";
      user.purchases.forEach(p => {
        let li = document.createElement("li");
        li.textContent = p;
        history.appendChild(li);
      });
      alert("登入成功，歡迎 VIP 會員！");
    }
  </script>
</body>
</html>
