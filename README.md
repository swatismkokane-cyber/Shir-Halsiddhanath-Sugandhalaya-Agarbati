<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Halsidhanath Sugandhalay Agarbatti</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #fff8ed;
    color: #42220e;
}
header {
    background: #71330e;
    color: white;
    text-align: center;
    padding: 30px 10px;
}
header h1 { margin: 0; }
nav {
    background: #e9a33b;
    padding: 14px;
    text-align: center;
}
nav a {
    color: #421d08;
    text-decoration: none;
    font-weight: bold;
    margin: 12px;
}
section {
    padding: 25px 15px;
    text-align: center;
}
.products {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 18px;
}
.card {
    background: white;
    padding: 20px;
    width: 220px;
    border-radius: 12px;
    box-shadow: 0 2px 9px #ccc;
}
.card h3 { color: #863d0c; }
.price {
    font-size: 22px;
    font-weight: bold;
    color: green;
}
button {
    background: #8a3c0b;
    color: white;
    border: none;
    padding: 10px 15px;
    border-radius: 6px;
    cursor: pointer;
    margin: 5px;
}
input {
    padding: 10px;
    margin: 6px;
    width: 220px;
    max-width: 85%;
}
.admin {
    background: #ffebc9;
    padding: 25px 10px;
}
footer {
    background: #71330e;
    color: white;
    padding: 20px;
    text-align: center;
}
</style>
</head>

<body>

<header>
<h1>HALSIDHANATH SUGANDHALAY</h1>
<h2>AGARBATTI</h2>
<p>खुशबू जो दिल को सुकून दे</p>
</header>

<nav>
<a href="#home">Home</a>
<a href="#products">Products</a>
<a href="#contact">Contact</a>
<a href="#admin">Edit Website</a>
</nav>

<section id="home">
<h2>हमारे सुगंधालय में आपका स्वागत है</h2>
<p>यहाँ विभिन्न प्रकार की अगरबत्तियाँ उपलब्ध हैं।</p>
</section>

<section id="products">
<h2>हमारे Products और Rates</h2>
<div class="products" id="productList"></div>
</section>

<section class="admin" id="admin">
<h2>⚙️ Website Admin Panel</h2>
<p>यहाँ से आप अपनी वेबसाइट खुद बदल सकती हैं।</p>

<h3>नया Product Add करें / Edit करें</h3>

<input id="pname" placeholder="Product का नाम">
<br>
<input id="pprice" type="number" placeholder="Price (₹)">
<br>
<input id="pdesc" placeholder="Product की जानकारी">
<br>

<button onclick="addProduct()">Add Product</button>
<button onclick="updateProduct()">Update Product</button>

<h3>मोबाइल नंबर बदलें</h3>
<input id="mobile" placeholder="अपना मोबाइल नंबर">
<br>
<button onclick="saveMobile()">Save Mobile Number</button>

<p id="message"></p>

<h3>अपने Products Edit / Delete करें</h3>
<div id="adminList"></div>
</section>

<section id="contact">
<h2>Contact Us</h2>
<p>मोबाइल: <span id="showMobile"></span></p>
<a id="whatsapp" href="#" target="_blank">
<button>WhatsApp पर Order करें</button>
</a>
</section>

<footer>
<p>© 2026 Halsidhanath Sugandhalay Agarbatti</p>
</footer>

<script>

let products = JSON.parse(localStorage.getItem("products")) || [
 {name:"चंदन अगरबत्ती",price:"",desc:"चंदन की खुशबू"},
 {name:"गुलाब अगरबत्ती",price:"",desc:"गुलाब की खुशबू"},
 {name:"मोगरा अगरबत्ती",price:"",desc:"मोगरा की खुशबू"}
];

let mobile = localStorage.getItem("mobile") || "";
let editIndex = -1;

function saveData() {
 localStorage.setItem("products",JSON.stringify(products));
}

function showProducts() {

 let list = document.getElementById("productList");
 let admin = document.getElementById("adminList");

 list.innerHTML = "";
 admin.innerHTML = "";

 products.forEach((p,i) => {

 list.innerHTML += `
 <div class="card">
 <h3>${escapeHTML(p.name)}</h3>
 <p>${escapeHTML(p.desc)}</p>
 <p class="price">${p.price ? "₹"+escapeHTML(p.price) : "कीमत जल्द अपडेट होगी"}</p>
 <button onclick="orderProduct(${i})">Order Now</button>
 </div>`;

 admin.innerHTML += `
 <div class="card">
 <h3>${escapeHTML(p.name)}</h3>
 <p>₹${escapeHTML(p.price || "कीमत नहीं डाली")}</p>
 <button onclick="editProduct(${i})">Edit</button>
 <button onclick="deleteProduct(${i})">Delete</button>
 </div>`;
 });
}

function escapeHTML(value) {
 return String(value).replace(/[&<>"']/g, c => ({
  "&":"&amp;","<":"&lt;",">":"&gt;",
  '"':"&quot;","'":"&#39;"
 })[c]);
}

function addProduct() {
 let name = document.getElementById("pname").value.trim();
 let price = document.getElementById("pprice").value;
 let desc = document.getElementById("pdesc").value.trim();

 if(!name || price === "" || Number(price)<0) {
  alert("Product का नाम और सही Price डालें");
  return;
 }

 products.push({name,price,desc});
 saveData();
 showProducts();
 clearForm();
 alert("Product Add हो गया!");
}

function editProduct(i) {
 editIndex = i;
 document.getElementById("pname").value = products[i].name;
 document.getElementById("pprice").value = products[i].price;
 document.getElementById("pdesc").value = products[i].desc;
}

function updateProduct() {
 if(editIndex < 0) {
  alert("पहले Edit बटन दबाएँ");
  return;
 }

 let name = document.getElementById("pname").value.trim();
 let price = document.getElementById("pprice").value;
 let desc = document.getElementById("pdesc").value.trim();

 if(!name || price === "" || Number(price)<0) {
  alert("सही नाम और Price डालें");
  return;
 }

 products[editIndex] = {name,price,desc};
 saveData();
 showProducts();
 clearForm();
 editIndex = -1;
 alert("बदलाव Save हो गए!");
}

function deleteProduct(i) {
 if(confirm("क्या आप यह Product हटाना चाहते हैं?")) {
  products.splice(i,1);
  saveData();
  showProducts();
 }
}

function clearForm() {
 document.getElementById("pname").value="";
 document.getElementById("pprice").value="";
 document.getElementById("pdesc").value="";
}

function saveMobile() {
 mobile = document.getElementById("mobile").value.trim();
 localStorage.setItem("mobile",mobile);
 showMobile();
 alert("मोबाइल नंबर Save हो गया!");
}

function showMobile() {
 document.getElementById("mobile").value=mobile;
 document.getElementById("showMobile").innerText=mobile || "अभी नंबर नहीं डाला";
 document.getElementById("whatsapp").href =
 mobile ? "https://wa.me/91"+mobile.replace(/\D/g,"") : "#";
}

function orderProduct(i) {
 if(!mobile) {
  alert("पहले मोबाइल नंबर सेट करें");
  return;
 }
 let text = "नमस्ते, मुझे "+products[i].name+
 " चाहिए। इसकी कीमत ₹"+products[i].price+" है।";
 window.open("https://wa.me/91"+mobile.replace(/\D/g,"")+
 "?text="+encodeURIComponent(text),"_blank");
}

showProducts();
showMobile();

</script>
</body>
</html>
