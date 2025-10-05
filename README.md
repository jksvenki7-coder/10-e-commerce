# 10-e-commerce
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>JKS Group of Business</title>
<style>
  body { background: #181a20; color: #fff; font-family: Arial, sans-serif; margin: 0; padding: 0;}
  header { background: #16202a; text-align: center; font-size: 2em; font-weight: bold; color: #18f0f8; padding: 15px 0;}
  nav { display: flex; justify-content: center; background: #121618; padding: 10px 0 20px 0; gap: 18px; border-bottom: 1px solid #00f8ff33;}
  nav button { background: transparent; border: 2px solid #00ffff99; color: #fff; font-size: 1em; padding: 8px 24px; border-radius: 7px; cursor: pointer; font-weight: bold; transition: background .2s, color .2s;}
  nav button:hover, nav button.active { background: #0ff1c628; color: #00f8ff;}
  .main-center { text-align: center; margin-top: 32px;}
  .ecom-title { font-size: 1.3em; font-weight: bold; margin-bottom: 16px; color: #ffd700; text-shadow: 0 1px 10px #ffeea1;}
  .folder-bar { display: flex; justify-content: center; gap: 30px; margin-top: 12px; margin-bottom: 32px; flex-wrap: wrap;}
  .folder-btn { padding: 18px 32px; border: none; background: #11131d; color: #ffd700; font-size: 1.05em; border-radius: 14px; box-shadow: 0 0 16px #f7edb3f5; font-weight: bold; cursor: pointer; transition: transform .15s, background .15s; outline: 2px solid #fcc62e70; outline-offset: 2px;}
  .folder-btn:hover { background: #22262b; transform: scale(1.06); color: #fff261;}
  .back-btn { margin-top: 19px; padding: 10px 28px; font-size: 1em; border-radius: 7px; border: none; background: #ffd700; color: #0e0801; font-weight: bold; box-shadow: 0 0 14px #fdeaa5; cursor: pointer; letter-spacing: 2px;}
  .hidden { display: none;}
  .products-list { max-width: 435px; margin: 25px auto 11px auto; text-align: center;}
  .products-list .prod-item { margin: 11px 0; padding: 13px 10px; background: #252930; border-radius: 10px; font-size: 1.08em; color: #ffe28a; display: flex; align-items: center; justify-content: center; gap: 14px; box-shadow: 0 0 9px #2a3144;}
  .prod-item input[type='number']{ width: 61px; padding:4px; border-radius: 6px; border:1px solid #888; font-size: 1em; margin-left: 11px; margin-right:3px;}
  .prod-add-btn { margin-left: 10px; background: #ffe000 linear-gradient(#ffe000,#f9ad02); color: #222; border: none; font-weight: bold; border-radius: 6px; padding: 7px 16px; cursor: pointer; box-shadow: 0 1px 4px #b7b071;}
  .cart-box{ background: #252930; color: #ffd700; margin: 15px auto 13px auto; padding: 11px 20px 2px 20px; border-radius: 13px; box-shadow: 0 0 9px #ffe96163; max-width: 425px;}
  .cart-list { list-style: none; margin: 0; padding:0; font-size: .98em;}
  .cart-list li { border-bottom: 1px solid #33290a4f; margin: 6px 0; padding-bottom: 3px; }
  .submit-btn { margin: 13px 0 10px 0; padding: 10px 32px; font-size: 1em; border-radius: 7px; border: none; background: #ffd700; color: #161205; font-weight: bold; box-shadow: 0 0 12px #fce37d; cursor: pointer; letter-spacing: 2px;}
  .customer-details { background: #293141; margin: 15px auto 0 auto; padding: 11px 22px; color: #fff; border-radius: 10px; max-width:390px; text-align: left; font-size: 1em;}
  .customer-details label{ display:block; font-weight:bold; margin-top:10px; color:#ffd400;}
  .customer-details input, .customer-details textarea{ width:100%; margin:4px 0 0 0; border-radius:5px; padding:5px; font-size:.95em;}
</style>
</head>
<body>
<header>JKS Group of Business</header>
<nav>
  <button class="active" id="nav-dashboard">Dashboard</button>
  <button id="nav-profile">Profile</button>
  <button id="nav-wallet">Wallet</button>
  <button id="nav-orders">Orders</button>
  <button id="nav-camera">Camera</button>
  <button id="nav-maps">Google Maps</button>
</nav>
<main>
  <div id="main-page" class="main-center">
    <div class="ecom-title">My E-commerce</div>
    <div class="folder-bar">
      <button class="folder-btn" data-folder="Groceries">Groceries</button>
      <button class="folder-btn" data-folder="Food">Food</button>
      <button class="folder-btn" data-folder="Pharmacy">Pharmacy</button>
      <button class="folder-btn" data-folder="Others">Others</button>
    </div>
  </div>
  <!-- All Products, Cart, Customer Details Section -->
  <div id="products-section" class="hidden">
    <div class="ecom-title" id="section-title"></div>
    <div class="products-list" id="products-list"></div>
    <div class="cart-box">
      <h3>Cart</h3>
      <ul class="cart-list" id="cart-list"></ul>
      <button class="submit-btn" id="submit-order" disabled>Submit Order via WhatsApp</button>
    </div>
    <form class="customer-details hidden" id="customer-details-form">
      <label>Name:</label>
      <input type="text" id="cust-name" required>
      <label>Mobile Number:</label>
      <input type="tel" id="cust-mobile" required pattern="^\+?\d{10,15}$" placeholder="+919876543210">
      <label>Delivery Address:</label>
      <textarea id="cust-address" required rows="2"></textarea>
      <button type="submit" class="submit-btn">Send Order</button>
    </form>
    <button class="back-btn" id="products-back-btn">Back</button>
  </div>
  <!-- Others section - Person details only -->
  <div id="others-section" class="hidden">
    <div class="ecom-title">Other Services (Custom Order)</div>
    <form class="customer-details" id="others-order-form">
      <label>Name:</label>
      <input type="text" id="others-name" required>
      <label>Mobile Number:</label>
      <input type="tel" id="others-mobile" required pattern="^\+?\d{10,15}$" placeholder="+919876543210">
      <label>Order Details:</label>
      <textarea id="others-order" required rows="3"></textarea>
      <label>Delivery Address:</label>
      <textarea id="others-address" required rows="2"></textarea>
      <button type="submit" class="submit-btn">Send Order via WhatsApp</button>
    </form>
    <button class="back-btn" id="others-back-btn">Back</button>
  </div>
</main>
<script>
const groceries = [
  "Sona Masoori Rice", "Basmati Rice", "Wheat Atta", "Maida",
  "Sugar", "Salt", "Tea Powder", "Coffee Powder", "Toor Dal", "Moong Dal", "Chana Dal", "Masoor Dal",
  "Sunflower Oil", "Mustard Oil", "Groundnut Oil", "Ghee", "Pickle", "Papad",
  "Milk (1 lt)", "Curd (500g)", "Paneer (200g)", "Butter (100g)", "Ghee (200g)", "Buttermilk (500ml)",
  "Boiler Chicken (kg)", "Country Chicken (kg)", "Mutton (Bone) (kg)", "Mutton (Boneless) (kg)", "Fish (kg)",
  "Eggs (10 pcs)", "Prawns (kg)", "Crabs (kg)",
  "Rose", "Jasmine", "Marigold", "Lotus", "Chrysanthemum",
  "Banana", "Apple", "Mango", "Grapes", "Orange", "Papaya", "Watermelon", "Sapota", "Pomegranate",
  "Tomato", "Potato", "Carrot", "Beans", "Onion", "Cabbage", "Cauliflower", "Drumstick", "Cucumber", "Capsicum", "Brinjal",
  "Bonda", "Bajji", "Vada", "Pakoda", "Mixture", "Murukku", "Chips", "Samosa",
  "Thumsup (600 ml)","Mirinda (600 ml)", "Sprite (600 ml)", "Red Bull", "Monster", "Jil Jeera", "Mango Juice", "Lassi"
];
const food = [
  "Idli Plate", "Dosa Plate", "Vada Plate", "Pesarattu Plate", "Upma Plate", "Poori Plate", "Pongal Plate",
  "Chicken Biryani", "Mutton Biryani", "Egg Biryani", "Veg Biryani", "Paneer Biryani",
  "Egg Fried Rice", "Chicken Fried Rice", "Veg Fried Rice", "Schezwan Rice",
  "Gobi 65", "Paneer 65", "Veg Spring Roll", "Potato Wedges", "Mushroom 65", "Baby Corn Fry", "Chicken 65", "Chilli Chicken", 
  "Egg Roll", "Paneer Roll", "Chicken Roll", "Veg Roll", "Kathi Roll",
  "Chicken Seekh Kabab", "Mutton Kabab", "Veg Kabab",
  "Veg Burger", "Chicken Burger", "Cheese Burger",
  "Margherita Pizza", "Paneer Tikka Pizza", "Chicken Tikka Pizza", "Farmhouse Pizza",
  "Chicken Wings", "Chicken Popcorn", "Fried Chicken Drumstick",
  "Vanilla Ice Cream", "Chocolate Ice Cream", "Strawberry Ice Cream", "Kulfi", "Matka Ice Cream","Butterscotch Ice Cream",
  "Orange Juice", "Mosambi Juice", "Watermelon Juice", "Mango Juice","Pomegranate Juice","Ganga Jamuna Juice",
  "Mango Shake", "Oreo Shake", "Chocolate Shake", "Banana Shake", "Badam Shake",
  "Pav Bhaji", "Pani Puri", "Samosa", "Cutlet", "Mixture", "Pakoda", "Bajji", "Onion Rings", "Aloo Chat", "Masala Puri", "Gobi Chat", "Paneer Chat", "Egg Chat", "Mushroom Chat",
  "Gulab Jamun", "Rasgulla", "Double ka Meetha", "Fruit Salad", "Kheer"
];
const pharmacy = [
  "Paracetamol Sheet", "Dolo 650 Sheet", "Cough Syrup Bottle", "Cetirizine Sheet", "Vitamin C Sheet",
  "Bandage Roll", "Cotton Pack", "Pain Relief Balm", "Ointment Betadine", "Volini Gel", "ORS Sachet",
  "Masks Pack", "Sanitizer Bottle", "Thermometer", "Glucose Powder", "First Aid Kit"
];

let cart = [];
let currentFolder='';

// Main/folder logic
const showMain = ()=>{
  document.getElementById('main-page').classList.remove('hidden');
  document.getElementById('products-section').classList.add('hidden');
  document.getElementById('others-section').classList.add('hidden');
};

// Products section logic
function showProducts(folder){
  currentFolder = folder;
  cart = [];
  refreshCartUI();
  document.getElementById('main-page').classList.add('hidden');
  document.getElementById('products-section').classList.remove('hidden');
  document.getElementById('customer-details-form').classList.add('hidden');
  document.getElementById('others-section').classList.add('hidden');
  document.getElementById('section-title').textContent = folder;
  const list = document.getElementById('products-list');
  list.innerHTML = '';
  let items = folder==="Groceries"?groceries:(folder==="Food"?food:(folder==="Pharmacy"?pharmacy:[]));
  if(!items.length) return;
  items.forEach(item=>{
    let unit = "Qty";
    if(folder==="Groceries"){
      if(item.includes("kg")||item.toLowerCase().includes("g")||item.includes("ml")) unit="Pack";
      else if(item.toLowerCase().includes("egg")) unit="Dozen";
    } else if(folder==="Food"){
      if(item.includes("Juice")||item.includes("Shake")) unit="Glass";
      else if(item.toLowerCase().includes("ice cream")) unit="Cup";
      else if(item.includes("Burger")||item.includes("Pizza")||item.includes("Roll")) unit = "Piece";
      else unit = "Plate";
    } else if(folder==="Pharmacy"){
      if(item.toLowerCase().includes("sheet")) unit="Sheet";
      else if(item.toLowerCase().includes("bottle")) unit="Bottle";
      else if(item.toLowerCase().includes("pack")|| item.toLowerCase().includes("kit")) unit = "Pack";
      else unit="Piece";
    }
    let div = document.createElement('div');
    div.className = 'prod-item';
    let input = document.createElement('input');
    input.type = 'number';
    input.min = '1'; input.value = '1';
    let label = document.createElement('span');
    label.textContent = " "+unit;
    let btn = document.createElement('button');
    btn.className = 'prod-add-btn';
    btn.innerText = "Add to Cart";
    btn.onclick = ()=>{addToCart(item, parseInt(input.value), unit);};
    div.append(item, input, label, btn);
    list.appendChild(div);
  });
}

function addToCart(item, qty, unit){
  if(qty<1){alert("Min quantity is 1");return;}
  const idx = cart.findIndex(obj=>obj.item===item&&obj.unit===unit);
  if(idx>=0) cart[idx].qty+=qty;
  else cart.push({item, qty, unit});
  refreshCartUI();
}

function refreshCartUI(){
  const ul = document.getElementById('cart-list');
  ul.innerHTML = '';
  cart.forEach(c =>{
    let li = document.createElement('li');
    li.textContent = `${c.item} - ${c.qty} ${c.unit}`;
    ul.appendChild(li);
  });
  document.getElementById('submit-order').disabled = (cart.length===0);
}

// Folder button logic
document.querySelectorAll('.folder-btn').forEach(btn=>{
  btn.onclick = ()=>{
    if(btn.dataset.folder==="Others"){ showOthers(); }
    else{ showProducts(btn.dataset.folder); }
  };
});
document.getElementById('products-back-btn').onclick = showMain;

// WhatsApp order for products
document.getElementById('submit-order').onclick = ()=>{
  document.getElementById('customer-details-form').classList.remove('hidden');
  document.getElementById('customer-details-form').scrollIntoView({behavior:"smooth"});
};

document.getElementById('customer-details-form').onsubmit = function(e){
  e.preventDefault();
  if(cart.length===0){alert("Cart Empty"); return;}
  const name = document.getElementById('cust-name').value.trim();
  const mobile = document.getElementById('cust-mobile').value.trim();
  const addr = document.getElementById('cust-address').value.trim();
  if(!name||!mobile||!addr){alert("Fill all details");return;}
  let text = `Order From: ${name}\nMobile: ${mobile}\nAddress: ${addr}\n\nItems:\n`;
  cart.forEach(c => { text += `- ${c.item} : ${c.qty} ${c.unit}\n`; });
  const whatsappNumber = "919877143043";
  const waurl = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(text)}`;
  window.open(waurl, '_blank');
  alert("Order placed via WhatsApp!");
  showMain();
};

// Others Folder (only Person Details form, NO item list)
function showOthers(){
  document.getElementById('main-page').classList.add('hidden');
  document.getElementById('products-section').classList.add('hidden');
  document.getElementById('others-section').classList.remove('hidden');
}
document.getElementById('others-back-btn').onclick = showMain;

document.getElementById('others-order-form').onsubmit = function(e){
  e.preventDefault();
  const name = document.getElementById('others-name').value.trim();
  const mobile = document.getElementById('others-mobile').value.trim();
  const details = document.getElementById('others-order').value.trim();
  const addr = document.getElementById('others-address').value.trim();
  if(!name||!mobile||!details||!addr){alert("Fill all details");return;}
  let text = `Order From: ${name}\nMobile: ${mobile}\nAddress: ${addr}\nOrder Details: ${details}`;
  const whatsappNumber = "919877143043";
  const waurl = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(text)}`;
  window.open(waurl, '_blank');
  alert("Custom order placed via WhatsApp!");
  showMain();
};

showMain();
</script>
</body>
</html>
