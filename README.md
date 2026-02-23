# 📘 DOM Events & Manipulation Practice (বাংলা ব্যাখ্যাসহ)

## 🚀 প্রজেক্ট পরিচিতি

এই প্রজেক্টে আমি JavaScript ব্যবহার করে DOM (Document Object Model) নিয়ে বিভিন্ন ধরনের কাজ শিখেছি।  
বিশেষ করে Event Handling, Dynamic Element তৈরি করা, Event Bubbling, Event Delegation ইত্যাদি গুরুত্বপূর্ণ বিষয় প্র্যাকটিস করেছি।

এই README-তে প্রতিটি কনসেপ্ট সহজ বাংলায় ব্যাখ্যা করা হয়েছে।

---

# 📂 কী কী শিখেছি

---

## 1️⃣ Basic DOM Selection

DOM থেকে element ধরার বিভিন্ন পদ্ধতি:

### ✅ getElementById()

একটি নির্দিষ্ট element তার id দিয়ে ধরার জন্য ব্যবহার করা হয়।

```javascript
const element = document.getElementById('id-name');
```

👉 যখন কোনো element-এর id unique থাকে, তখন এটি সবচেয়ে বেশি ব্যবহৃত হয়।

---

### ✅ getElementsByTagName()

```javascript
document.getElementsByTagName('h1')[0];
```

👉 একই tag এর একাধিক element থাকলে সেগুলো collection আকারে দেয়।  
👉 তাই index ব্যবহার করতে হয়।

---

### ✅ getElementsByClassName()

```javascript
document.getElementsByClassName('item');
```

👉 একই class এর একাধিক element নির্বাচন করতে ব্যবহৃত হয়।

---

# 2️⃣ Inline Event (Basic Way)

```html
<button onclick="console.log('Hello')">Click</button>
```

👉 সরাসরি HTML এর ভিতরে event লেখা হয়।  
✔ শেখার জন্য ভালো  
❌ Professional project এ ব্যবহার করা হয় না  

---

# 3️⃣ Function Based Event

```html
<button onclick="makeyellow()">Make Yellow</button>
```

```javascript
function makeyellow(){
    document.body.style.backgroundColor = 'yellow';
}
```

👉 Button click করলে function call হয়।  
👉 Function body এর background color পরিবর্তন করে।

---

# 4️⃣ onclick Property

```javascript
const btn = document.getElementById('btn-make-blue');

btn.onclick = function(){
    document.body.style.backgroundColor = 'blue';
}
```

👉 JavaScript দিয়ে সরাসরি onclick assign করা যায়।  
👉 তবে একাধিক event listener ব্যবহার করা যায় না।

---

# 5️⃣ addEventListener() (Best Practice)

```javascript
document.getElementById('btn-make-green')
.addEventListener('click', function(){
    document.body.style.backgroundColor = 'green';
});
```

👉 সবচেয়ে ভালো ও আধুনিক পদ্ধতি।  
✔ একাধিক listener যোগ করা যায়  
✔ Code cleaner হয়  

---

# 6️⃣ Dynamic Text Change

```javascript
document.getElementById('btn-update-tittle')
.addEventListener('click', function(){
    document.getElementById('page-tittle').innerText = 'Naimur';
});
```

👉 innerText ব্যবহার করে HTML element-এর লেখা পরিবর্তন করা যায়।

---

# 7️⃣ User Input নেওয়া

```javascript
const input = document.getElementById('input-name');
const value = input.value;
```

👉 User input থেকে লেখা নেওয়া হয়।  
👉 value property ব্যবহার করা হয়।

---

# 8️⃣ নতুন Element তৈরি ও যোগ করা

```javascript
const p = document.createElement('p');
p.innerText = value;
container.appendChild(p);
```

👉 createElement দিয়ে নতুন element তৈরি করা হয়।  
👉 appendChild দিয়ে DOM-এ যোগ করা হয়।

---

# 9️⃣ Comment Box প্রজেক্ট

### কী কী করা হয়েছে:

- Button click detect করা  
- Textarea থেকে লেখা নেওয়া  
- নতুন `<p>` তৈরি  
- Comment container এ যোগ করা  
- Input ফাঁকা করা  

👉 এটি একটি ছোট Dynamic UI প্রজেক্ট।

---

# 🔟 Event Bubbling

### Structure:
```
body → section → ol → li
```

👉 যখন কোনো child element-এ click করা হয়, event parent হয়ে উপরে উঠে যায়।  
👉 এটাকে Event Bubbling বলে।

```javascript
event.stopPropagation();
```

👉 Bubbling বন্ধ করতে ব্যবহৃত হয়।

---

# 1️⃣1️⃣ Event Delegation

```javascript
document.getElementById('item-list')
.addEventListener('click', function(event){
    event.target.parentNode.removeChild(event.target);
});
```

👉 Parent element-এ event বসিয়ে child handle করা।  
👉 Dynamic element-এর জন্য খুব দরকারি।

---

# 1️⃣2️⃣ Dynamic Item Add

```javascript
const li = document.createElement('li');
li.innerText = 'Brand new item';
ol.appendChild(li);
```

👉 Runtime-এ নতুন element যোগ করা যায়।

---

# 1️⃣3️⃣ Button Enable / Disable

```javascript
if(event.target.value === 'delete'){
    btn.removeAttribute('disabled');
} else {
    btn.setAttribute('disabled', true);
}
```

👉 Input অনুযায়ী button enable বা disable করা যায়।  
👉 Conditional UI control শেখা হয়েছে।

---

# 1️⃣4️⃣ Element Hide / Delete

```javascript
document.getElementById('src-info').style.display = 'none';
```

👉 display: none ব্যবহার করে element লুকানো যায়।

---

# 1️⃣5️⃣ Mouse Events

- mouseenter  
- mousemove  
- mouseout  

👉 Mouse interaction detect করা যায়।

---

# 1️⃣6️⃣ Focus & Blur

- focus → Input এ click করলে  
- blur → Input থেকে বের হলে  

👉 User interaction বুঝতে সাহায্য করে।

---

# 1️⃣7️⃣ Keyboard Event

```javascript
document.getElementById('user-name')
.addEventListener('keyup', function(event){
    console.log(event.target.value);
});
```

👉 Real-time typing detect করা যায়।

---

# 🎯 আমি যা শিখেছি

- DOM Selection  
- Event Handling  
- Event Bubbling  
- Event Delegation  
- Dynamic DOM Manipulation  
- Input Handling  
- UI Control Logic  
- Mouse & Keyboard Interaction  

---

# 🏆 উপসংহার

এই প্র্যাকটিসের মাধ্যমে আমি এখন:

✔ Dynamic ওয়েব UI তৈরি করতে পারি  
✔ DOM structure বুঝতে পারি  
✔ Event system পরিষ্কারভাবে বুঝি  
✔ Real-world interaction implement করতে পারি  

---

## 🚀 পরবর্তী লক্ষ্য

- Todo App তৈরি করা  
- Form Validation Project  
- Modal System  
- Mini Interactive Web App  

---

⭐ এই প্রজেক্টটি ভালো লাগলে GitHub-এ Star দিতে ভুলবেন না!