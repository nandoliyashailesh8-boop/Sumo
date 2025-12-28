<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bhargav Fashion</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Arial;background:#f4f4f4}
/* HEADER */
header{background:#ff3c00;color:white;text-align:center;padding:20px;}
header img{height:60px;margin-bottom:10px;}
/* NAV */
nav{background:#222;display:flex;justify-content:center;}
nav a{color:white;padding:15px;text-decoration:none;font-weight:bold;}
nav a:hover{background:#ff3c00}
/* PRODUCTS */
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:20px;padding:20px;}
.product{background:white;padding:10px;border-radius:10px;text-align:center;box-shadow:0 0 10px rgba(0,0,0,0.1);}
.product img{width:100%;border-radius:10px;}
.product button{background:#ff3c00;color:white;border:none;padding:10px;width:100%;border-radius:5px;cursor:pointer;font-weight:bold;}
.product button:hover{background:#e63900}
/* GALLERY */
.gallery{padding:20px;background:white;}
.gallery h2{text-align:center;color:#ff3c00;margin-bottom:15px;}
.gallery-images{display:flex;flex-wrap:wrap;justify-content:center;}
.gallery-images img{width:250px;margin:10px;border-radius:10px;}
/* PAYMENT */
.payment{background:white;margin:20px;padding:20px;text-align:center;border-radius:10px;box-shadow:0 0 10px rgba(0,0,0,0.1);}
.payment input{width:90%;padding:10px;margin:10px 0;}
.payment button{background:#ff3c00;color:white;padding:12px;width:90%;border:none;border-radius:5px;font-size:16px;cursor:pointer;}
.payment button:hover{background:#e63900;}
/* CART */
#cart{background:white;margin:20px;padding:20px;border-radius:10px;box-shadow:0 0 10px rgba(0,0,0,0.1);}
#cart h2{color:#ff3c00;text-align:center;margin-bottom:15px;}
.cart-items{list-style:none;padding:0;}
.cart-items li{padding:10px;border-bottom:1px solid #ddd; display:flex; justify-content:space-between;}
.cart-items li:last-child{border:none;}
footer{background:#222;color:white;text-align:center;padding:15px;margin-top:20px;}
</style>
</head>
<body>

<!-- HEADER -->
<header>
<img src="https://via.placeholder.com/200x60?text=LOGO" alt="Logo">
<h1>Bhargav Fashion</h1>
</header>

<!-- NAV -->
<nav>
<a href="#shop">Shop</a>
<a href="#gallery">Gallery</a>
<a href="#cart">Cart</a>
<a href="#payment">Checkout</a>
</nav>

<!-- PRODUCTS -->
<section id="shop" class="products">
<div class="product">
<img src="https://via.placeholder.com/300x300?text=T-Shirt" alt="Red T-Shirt">
<h3>Red T-Shirt</h3>
<p>₹499</p>
<button onclick="addToCart('Red T-Shirt',499)">Add to Cart</button>
</div>
<div class="product">
<img src="https://via.placeholder.com/300x300?text=Jeans" alt="Blue Jeans">
<h3>Blue Jeans</h3>
<p>₹899</p>
<button onclick="addToCart('Blue Jeans',899)">Add to Cart</button>
</div>
<div class="product">
<img src="https://via.placeholder.com/300x300?text=Jacket" alt="Black Jacket">
<h3>Black Jacket</h3>
<p>₹1299</p>
<button onclick="addToCart('Black Jacket',1299)">Add to Cart</button>
</div>
<div class="product">
<img src="https://via.placeholder.com/300x300?text=Shoes" alt="White Shoes">
<h3>White Shoes</h3>
<p>₹1499</p>
<button onclick="addToCart('White Shoes',1499)">Add to Cart</button>
</div>
</section>

<!-- GALLERY -->
<section id="gallery" class="gallery">
<h2>Product Gallery</h2>
<div class="gallery-images">
<img src="https://via.placeholder.com/400x300?text=Fashion+1" alt="Gallery Image 1">
<img src="https://via.placeholder.com/400x300?text=Fashion+2" alt="Gallery Image 2">
<img src="https://via.placeholder.com/400x300?text=Fashion+3" alt="Gallery Image 3">
</div>
</section>

<!-- CART -->
<section id="cart">
<h2>Your Cart</h2>
<ul class="cart-items" id="cart-items">
<!-- Items will appear here -->
</ul>
<p><b>Total: ₹<span id="cart-total">0</span></b></p>
</section>

<!-- PAYMENT -->
<section id="payment" class="payment">
<h2>Pay via UPI</h2>
<p><b>UPI ID:</b> Shihorabhargav0@oksbi</p>
<input type="text" placeholder="Your Name" id="name">
<input type="number" placeholder="Mobile Number" id="mobile">
<button onclick="checkout()">Pay & Order</button>
</section>

<!-- FOOTER -->
<footer>
© 2025 Bhargav Fashion | All Rights Reserved
</footer>

<script>
// CART LOGIC
let cart = [];
function addToCart(name, price){
    cart.push({name:name, price:price});
    renderCart();
}
function renderCart(){
    const cartItems = document.getElementById('cart-items');
    const cartTotal = document.getElementById('cart-total');
    cartItems.innerHTML = '';
    let total = 0;
    cart.forEach((item,index)=>{
        total += item.price;
        let li = document.createElement('li');
        li.innerHTML = `${item.name} - ₹${item.price} <button onclick="removeItem(${index})">Remove</button>`;
        cartItems.appendChild(li);
    });
    cartTotal.textContent = total;
}
function removeItem(index){
    cart.splice(index,1);
    renderCart();
}
function checkout(){
    if(cart.length==0){
        alert('Your cart is empty!');
        return;
    }
    let name = document.getElementById('name').value;
    let mobile = document.getElementById('mobile').value;
    if(name=='' || mobile==''){
        alert('Please enter your details!');
        return;
    }
    alert(`Thank you ${name}! Your order of ₹${document.getElementById('cart-total').textContent} has been placed. Pay via UPI: Shihorabhargav0@oksbi`);
    cart = [];
    renderCart();
    document.getElementById('name').value='';
    document.getElementById('mobile').value='';
}
</script>

</body>
</html>
