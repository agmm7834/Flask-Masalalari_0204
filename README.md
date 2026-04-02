# Flask Masalalari — 30 ta (Sodda va O'rtacha)

---

## 🟢 SODDA (1–15)

---

### 1. Talabalar ro'yxati
**Route:** `/students`
**Funksiya:** `students_page()`
**Template:** `students.html`

**Berilgan:**
```python
students = ["Ali", "Vali", "Guli", "Zafar", "Nilufar", "Sardor", "Malika"]
```
**Vazifa:** Berilgan `students` ro'yxatini `students.html` da `<ol>` (tartibli ro'yxat) ko'rinishida chiqar. Har bir ism yonida tartib raqami bo'lsin. Ro'yxat necha kishidan iboratligini `<p>` teg ichida ko'rsat.

---

### 2. Harorat tekshiruvi
**Route:** `/weather`
**Funksiya:** `weather_page()`
**Template:** `weather.html`

**Berilgan:**
```python
temperature = 37
```
**Vazifa:** Berilgan `temperature` qiymatidan foydalanib `weather.html` da: 0 dan past bo'lsa **"Sovuq"**, 0–20 oralig'ida **"Iliq"**, 20 dan yuqori bo'lsa **"Issiq"** deb `<h2>` teg ichida chiqar.

---

### 3. Meva narxlari
**Route:** `/fruits`
**Funksiya:** `fruits_page()`
**Template:** `fruits.html`

**Berilgan:**
```python
fruits = [
    {"name": "Olma",   "price": 8000},
    {"name": "Banan",  "price": 12000},
    {"name": "Uzum",   "price": 25000},
    {"name": "Shaftoli","price": 15000},
]
```
**Vazifa:** Berilgan `fruits` ro'yxatini `fruits.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Meva | Narx (so'm)**. Jadval oxirida barcha narxlarning **yig'indisini** ko'rsat.

---

### 4. Haftaning kunlari
**Route:** `/week`
**Funksiya:** `week_page()`
**Template:** `week.html`

**Berilgan:**
```python
days = ["Dushanba", "Seshanba", "Chorshanba", "Payshanba", "Juma", "Shanba", "Yakshanba"]
```
**Vazifa:** Berilgan `days` ro'yxatini `week.html` da `<ul>` ko'rinishida chiqar. Faqat **dam olish kunlari** (`Shanba`, `Yakshanba`) yonida 🏖️ belgisi bo'lsin, qolganlar yonida 💼 belgisi bo'lsin.

---

### 5. Login tekshiruvi
**Route:** `/login`
**Funksiya:** `login_page()`
**Template:** `login.html`

**Berilgan:**
```python
username = "admin"
password = "1234"
```
**Vazifa:** `login.html` da `username` va `password` to'g'ri bo'lsa **"Xush kelibsiz, admin!"**, noto'g'ri bo'lsa **"Login yoki parol xato!"** deb `<h2>` teg ichida chiqar.

---

### 6. Kinolar ro'yxati
**Route:** `/movies`
**Funksiya:** `movies_page()`
**Template:** `movies.html`

**Berilgan:**
```python
movies = [
    {"title": "Inception",    "year": 2010, "rating": 8.8},
    {"title": "Interstellar", "year": 2014, "rating": 8.6},
    {"title": "The Matrix",   "year": 1999, "rating": 8.7},
    {"title": "Avatar",       "year": 2009, "rating": 7.8},
    {"title": "Joker",        "year": 2019, "rating": 8.4},
]
```
**Vazifa:** Berilgan `movies` ro'yxatini `movies.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **№ | Film nomi | Yil | Reyting**. Reytingi 8.5 dan yuqori bo'lgan filmlar qatori **sariq** rangda bo'lsin.

---

### 7. Sonni toifalash
**Route:** `/classify`
**Funksiya:** `classify_page()`
**Template:** `classify.html`

**Berilgan:**
```python
numbers = [0, -5, 42, -1, 7, 0, -99, 3]
```
**Vazifa:** Berilgan `numbers` ro'yxatini `classify.html` da uch guruhga ajratib chiqar: **Musbat sonlar**, **Manfiy sonlar**, **Nol**. Har guruh alohida `<ul>` ro'yxatda bo'lsin.

---

### 8. Talaba bahosi
**Route:** `/grade`
**Funksiya:** `grade_page()`
**Template:** `grade.html`

**Berilgan:**
```python
students = [
    {"name": "Ali",     "score": 95},
    {"name": "Vali",    "score": 72},
    {"name": "Guli",    "score": 58},
    {"name": "Zafar",   "score": 88},
    {"name": "Nilufar", "score": 45},
]
```
**Vazifa:** Berilgan `students` ro'yxatini `grade.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Ism | Ball | Baho**. Ball 90+ → **"A"**, 75–89 → **"B"**, 60–74 → **"C"**, 60 dan past → **"D"** deb chiqar.

---

### 9. Mahsulot qidiruvi
**Route:** `/search`
**Funksiya:** `search_page()`
**Template:** `search.html`

**Berilgan:**
```python
products = ["Noutbuk", "Telefon", "Planshet", "Televizor", "Sichqoncha", "Klaviatura"]
query = "Tel"
```
**Vazifa:** Berilgan `products` ro'yxatidan `query` so'zini o'z ichiga olgan mahsulotlarni topib `search.html` da `<ul>` ko'rinishida chiqar. Topilmasa **"Hech narsa topilmadi"** xabari chiqsin.

---

### 10. Kartochka — foydalanuvchi profili
**Route:** `/profile`
**Funksiya:** `profile_page()`
**Template:** `profile.html`

**Berilgan:**
```python
user = {
    "name"  : "Sardor Rahimov",
    "age"   : 24,
    "city"  : "Toshkent",
    "job"   : "Python Developer",
    "email" : "sardor@gmail.com"
}
```
**Vazifa:** Berilgan `user` dict'ini `profile.html` da profil kartochkasi ko'rinishida chiqar. Har bir maydon (`name`, `age`, `city`, `job`, `email`) alohida `<p>` teg ichida, **bold** belgi bilan: masalan `Ism: Sardor Rahimov`.

---

### 11. Do'kon savatchasi
**Route:** `/cart`
**Funksiya:** `cart_page()`
**Template:** `cart.html`

**Berilgan:**
```python
cart = [
    {"item": "Kitob",     "qty": 2, "price": 35000},
    {"item": "Qalam",     "qty": 5, "price": 3000},
    {"item": "Daftar",    "qty": 3, "price": 8000},
]
```
**Vazifa:** Berilgan `cart` ro'yxatini `cart.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Mahsulot | Miqdor | Narx | Jami**. Har bir qator uchun `qty × price` ni hisoblab **Jami** ustunida chiqar. Jadval oxirida umumiy summani ko'rsat.

---

### 12. Shifokor qabuli
**Route:** `/patients`
**Funksiya:** `patients_page()`
**Template:** `patients.html`

**Berilgan:**
```python
patients = [
    {"name": "Hamid",   "age": 65, "status": "Qabul kutmoqda"},
    {"name": "Sarvinoz","age": 30, "status": "Qabul bo'ldi"},
    {"name": "Jasur",   "age": 45, "status": "Qabul kutmoqda"},
    {"name": "Dilnoza", "age": 28, "status": "Qabul bo'ldi"},
]
```
**Vazifa:** Berilgan `patients` ro'yxatini `patients.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Ism | Yosh | Holat**. Holati **"Qabul kutmoqda"** bo'lganlar qatori **sariq**, **"Qabul bo'ldi"** bo'lganlar qatori **yashil** rangda bo'lsin.

---

### 13. Parol kuchi
**Route:** `/password`
**Funksiya:** `password_page()`
**Template:** `password.html`

**Berilgan:**
```python
password = "hello"
```
**Vazifa:** Berilgan `password` uzunligiga qarab `password.html` da: 6 belgidan kam → **"Zaif parol"** (qizil), 6–10 belgi → **"O'rtacha parol"** (sariq), 10 dan ortiq → **"Kuchli parol"** (yashil) deb `<h2>` teg ichida chiqar.

---

### 14. Takroriy ismlar
**Route:** `/duplicates`
**Funksiya:** `duplicates_page()`
**Template:** `duplicates.html`

**Berilgan:**
```python
names = ["Ali", "Vali", "Ali", "Guli", "Vali", "Ali", "Sardor"]
```
**Vazifa:** Berilgan `names` ro'yxatidan foydalanib `duplicates.html` da ikkita narsa chiqar: 1) Har bir ismdan nechta borligini `<ul>` ko'rinishida (`Ali — 3 ta`). 2) Faqat bir marta uchragan ismlarni alohida `<ul>` da chiqar.

---

### 15. Vaqt salomlashish
**Route:** `/greet`
**Funksiya:** `greet_page()`
**Template:** `greet.html`

**Berilgan:**
```python
hour = 14  # soat (0–23)
name = "Sardor"
```
**Vazifa:** Berilgan `hour` va `name` dan foydalanib `greet.html` da: 6–12 → **"Xayrli tong, Sardor!"**, 12–18 → **"Xayrli kun, Sardor!"**, 18–22 → **"Xayrli kech, Sardor!"**, qolgan vaqt → **"Yaxshi tunlar, Sardor!"** deb `<h1>` teg ichida chiqar.

---

## 🟡 O'RTACHA (16–30)

---

### 16. Eng ko'p sotilgan mahsulot
**Route:** `/bestseller`
**Funksiya:** `bestseller_page()`
**Template:** `bestseller.html`

**Berilgan:**
```python
sales = [
    {"product": "Noutbuk",    "sold": 145},
    {"product": "Telefon",    "sold": 320},
    {"product": "Planshet",   "sold": 98},
    {"product": "Quloqchin",  "sold": 275},
    {"product": "Soat",       "sold": 190},
]
```
**Vazifa:** Berilgan `sales` ro'yxatini `bestseller.html` da `<table>` jadvalda chiqar. Ustunlar: **Mahsulot | Sotilgan | Holat**. Eng ko'p sotilgan mahsulot qatoriga 🏆 belgisi va **"Lider"** yozing, qolganlariga **"Oddiy"** yozing. Jadval ostida eng ko'p va eng kam sotilgan mahsulot nomini chiqar.

---

### 17. Kurs konvertatsiyasi
**Route:** `/currency`
**Funksiya:** `currency_page()`
**Template:** `currency.html`

**Berilgan:**
```python
amount_usd = 150
rates = {
    "UZS": 12700,
    "EUR": 0.92,
    "RUB": 90.5,
    "GBP": 0.79,
}
```
**Vazifa:** Berilgan `amount_usd` ni `rates` dict'idagi har bir valyutaga ko'paytiring va `currency.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Valyuta | Kurs | Natija**. Masalan: `150 USD = 1,905,000 UZS`.

---

### 18. Talabalar davomati
**Route:** `/attendance`
**Funksiya:** `attendance_page()`
**Template:** `attendance.html`

**Berilgan:**
```python
attendance = [
    {"name": "Ali",     "present": 18, "total": 20},
    {"name": "Vali",    "present": 12, "total": 20},
    {"name": "Guli",    "present": 20, "total": 20},
    {"name": "Zafar",   "present": 9,  "total": 20},
    {"name": "Nilufar", "present": 15, "total": 20},
]
```
**Vazifa:** Berilgan `attendance` ro'yxatini `attendance.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Ism | Qatnashgan | Jami | Foiz | Holat**. Foizni hisoblang (`present/total*100`). 80% dan yuqori → **"O'tdi"** (yashil), past → **"Qoldi"** (qizil).

---

### 19. Retsept kalkulyatori
**Route:** `/recipe`
**Funksiya:** `recipe_page()`
**Template:** `recipe.html`

**Berilgan:**
```python
recipe = {
    "name"       : "Osh",
    "servings"   : 4,
    "ingredients": [
        {"item": "Guruch",  "amount": 500, "unit": "gr"},
        {"item": "Go'sht",  "amount": 400, "unit": "gr"},
        {"item": "Sabzi",   "amount": 300, "unit": "gr"},
        {"item": "Piyoz",   "amount": 200, "unit": "gr"},
        {"item": "Yog'",    "amount": 100, "unit": "ml"},
    ]
}
multiply = 2
```
**Vazifa:** Berilgan `recipe` dict'ini `recipe.html` da chiqar. `multiply` ga ko'paytirilgan miqdorlarni jadvalda ko'rsat. Ustunlar: **Ingredient | Asl miqdor | {multiply} kishilik miqdor | O'lchov**. Yuqorida retsept nomi va necha kishilik ekanini ko'rsat.

---

### 20. Ish jadvali
**Route:** `/schedule`
**Funksiya:** `schedule_page()`
**Template:** `schedule.html`

**Berilgan:**
```python
schedule = [
    {"day": "Dushanba",   "subject": "Python",     "time": "09:00"},
    {"day": "Seshanba",   "subject": "Django",      "time": "11:00"},
    {"day": "Chorshanba", "subject": "JavaScript",  "time": "09:00"},
    {"day": "Payshanba",  "subject": "SQL",         "time": "14:00"},
    {"day": "Juma",       "subject": "Git",         "time": "10:00"},
]
```
**Vazifa:** Berilgan `schedule` ro'yxatini `schedule.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Kun | Fan | Vaqt**. Vaqti 10:00 dan oldin bo'lsa **"Ertalabki dars"** (moviy), 10:00–13:00 → **"Kunduzgi dars"** (yashil), 13:00 dan keyin → **"Kechki dars"** (to'q sariq) deb Holat ustunida chiqar.

---

### 21. Xodimlar bo'limi
**Route:** `/employees`
**Funksiya:** `employees_page()`
**Template:** `employees.html`

**Berilgan:**
```python
employees = [
    {"name": "Akbar",   "dept": "IT",        "salary": 8000000},
    {"name": "Barno",   "dept": "HR",        "salary": 5000000},
    {"name": "Jasur",   "dept": "IT",        "salary": 9500000},
    {"name": "Dilorom", "dept": "Marketing", "salary": 6000000},
    {"name": "Eldor",   "dept": "IT",        "salary": 7500000},
    {"name": "Feruza",  "dept": "HR",        "salary": 5500000},
]
```
**Vazifa:** Berilgan `employees` ro'yxatini `employees.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Ism | Bo'lim | Maosh**. Jadval ostida har bir bo'lim uchun **o'rtacha maosh**ni alohida `<p>` teg ichida chiqar. IT bo'limidagi xodimlar sonini ham ko'rsat.

---

### 22. Raqobat reytingi
**Route:** `/leaderboard`
**Funksiya:** `leaderboard_page()`
**Template:** `leaderboard.html`

**Berilgan:**
```python
players = [
    {"name": "Ali",     "score": 4500},
    {"name": "Bekzod",  "score": 7200},
    {"name": "Camila",  "score": 6800},
    {"name": "Dilshod", "score": 7200},
    {"name": "Ezgulik", "score": 3100},
]
```
**Vazifa:** Berilgan `players` ro'yxatini `leaderboard.html` da ballga qarab **kamayish tartibida** saralab `<table>` jadvalda chiqar. Ustunlar: **O'rin | Ism | Ball**. 1-o'rin 🥇, 2-o'rin 🥈, 3-o'rin 🥉 belgisi bilan chiqar. Bir xil ball bo'lsa ikkalasiga ham bir xil o'rin berilsin.

---

### 23. Kutubxona kitoblari
**Route:** `/library`
**Funksiya:** `library_page()`
**Template:** `library.html`

**Berilgan:**
```python
books = [
    {"title": "Clean Code",        "author": "Robert Martin", "available": True},
    {"title": "The Pragmatic Programmer", "author": "Hunt & Thomas", "available": False},
    {"title": "Python Crash Course","author": "Eric Matthes",  "available": True},
    {"title": "Flask Web Dev",      "author": "Miguel Grinberg","available": False},
    {"title": "Design Patterns",    "author": "GoF",            "available": True},
]
```
**Vazifa:** Berilgan `books` ro'yxatini `library.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Kitob nomi | Muallif | Holat**. `available: True` bo'lsa **"Mavjud"** (yashil), `False` bo'lsa **"Berilgan"** (qizil) deb chiqar. Jadval ostida nechta kitob mavjud, nechta berilganini ko'rsat.

---

### 24. Kunlik xarajatlar
**Route:** `/expenses`
**Funksiya:** `expenses_page()`
**Template:** `expenses.html`

**Berilgan:**
```python
expenses = [
    {"category": "Oziq-ovqat", "amount": 85000},
    {"category": "Transport",  "amount": 25000},
    {"category": "Kiyim",      "amount": 150000},
    {"category": "Ko'ngilochar","amount": 60000},
    {"category": "Kommunal",   "amount": 45000},
]
budget = 300000
```
**Vazifa:** Berilgan `expenses` ro'yxatini `expenses.html` da `<table>` jadvalda chiqar. Ustunlar: **Kategoriya | Xarajat | Ulush (%)**. Har bir xarajat umumiy summadan necha foiz ekanini hisoblang. Jadval ostida umumiy xarajatni va `budget` dan qancha qolganini chiqar. Agar xarajat budjetdan oshsa **"Byudjet oshib ketdi!"** (qizil) deb ogohlantirish chiqar.

---

### 25. Avtomobil solishtirish
**Route:** `/cars`
**Funksiya:** `cars_page()`
**Template:** `cars.html`

**Berilgan:**
```python
cars = [
    {"brand": "Chevrolet", "model": "Nexia",  "year": 2021, "price": 135000000, "fuel": "Benzin"},
    {"brand": "Hyundai",   "model": "Accent", "year": 2022, "price": 185000000, "fuel": "Benzin"},
    {"brand": "Chevrolet", "model": "Malibu", "year": 2023, "price": 285000000, "fuel": "Benzin"},
    {"brand": "BYD",       "model": "Atto 3", "year": 2023, "price": 320000000, "fuel": "Elektr"},
    {"brand": "Hyundai",   "model": "Tucson", "year": 2022, "price": 350000000, "fuel": "Benzin"},
]
```
**Vazifa:** Berilgan `cars` ro'yxatini `cars.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Brend | Model | Yil | Narx | Yoqilg'i**. Narxi 200 mln dan past → **"Arzon"** (yashil), 200–300 mln → **"O'rtacha"** (sariq), 300 mln dan yuqori → **"Premium"** (qizil) deb alohida ustunda chiqar. Elektr mashinalar yonida ⚡ belgisi bo'lsin.

---

### 26. Telegram kanal statistikasi
**Route:** `/channels`
**Funksiya:** `channels_page()`
**Template:** `channels.html`

**Berilgan:**
```python
channels = [
    {"name": "@uzcoders",    "subscribers": 45200, "posts_per_day": 5},
    {"name": "@techuz",      "subscribers": 12800, "posts_per_day": 12},
    {"name": "@pythonuz",    "subscribers": 98500, "posts_per_day": 3},
    {"name": "@devnewsuz",   "subscribers": 23100, "posts_per_day": 8},
    {"name": "@aiuzbekistan","subscribers": 5600,  "posts_per_day": 2},
]
```
**Vazifa:** Berilgan `channels` ro'yxatini `channels.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Kanal | Obunachi | Kun/Post | Faollik**. Obunachisi 50 000 dan ko'p → **"Yirik kanal"**, 10 000–50 000 → **"O'rta kanal"**, past → **"Kichik kanal"** deb Faollik ustunida chiqar. Jadval ostida eng ko'p obunachili kanalning nomini chiqar.

---

### 27. Imtihon natijalari
**Route:** `/exam`
**Funksiya:** `exam_page()`
**Template:** `exam.html`

**Berilgan:**
```python
results = [
    {"name": "Ali",     "math": 85, "english": 72, "it": 91},
    {"name": "Barno",   "math": 60, "english": 88, "it": 75},
    {"name": "Jasur",   "math": 45, "english": 55, "it": 50},
    {"name": "Dilnoza", "math": 92, "english": 95, "it": 89},
    {"name": "Eldor",   "math": 78, "english": 65, "it": 82},
]
```
**Vazifa:** Berilgan `results` ro'yxatini `exam.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Ism | Matematika | Ingliz | IT | O'rtacha | Natija**. Har bir talaba uchun 3 fan o'rtachasini hisoblang. O'rtacha 75+ → **"O'tdi"** (yashil), past → **"Qoldi"** (qizil). Jadval ostida har bir fanning o'rtacha ballini chiqar.

---

### 28. Shaharlar ma'lumoti
**Route:** `/cities`
**Funksiya:** `cities_page()`
**Template:** `cities.html`

**Berilgan:**
```python
cities = [
    {"name": "Toshkent",   "population": 2800000, "area": 335,  "region": "Markaz"},
    {"name": "Samarqand",  "population": 550000,  "area": 120,  "region": "Janub"},
    {"name": "Namangan",   "population": 475000,  "area": 75,   "region": "Shimol"},
    {"name": "Andijon",    "population": 430000,  "area": 60,   "region": "Shimol"},
    {"name": "Buxoro",     "population": 280000,  "area": 90,   "region": "Janub"},
    {"name": "Nukus",      "population": 310000,  "area": 110,  "region": "G'arb"},
]
```
**Vazifa:** Berilgan `cities` ro'yxatini `cities.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Shahar | Aholi | Maydon (km²) | Zichlik | Mintaqa**. Zichlikni hisoblang (`population / area`). Zichligi 5000 dan yuqori → **"Zich"** (qizil), 2000–5000 → **"O'rtacha"** (sariq), past → **"Siyrak"** (yashil). Jadval ostida eng ko'p aholili shaharni chiqar.

---

### 29. To'lov holati
**Route:** `/payments`
**Funksiya:** `payments_page()`
**Template:** `payments.html`

**Berilgan:**
```python
payments = [
    {"client": "Akbar Toshmatov",  "amount": 500000,  "paid": True,  "method": "Karta"},
    {"client": "Barno Yusupova",   "amount": 1200000, "paid": False, "method": "Naqd"},
    {"client": "Jasur Qodirov",    "amount": 750000,  "paid": True,  "method": "Karta"},
    {"client": "Dilnoza Xasanova", "amount": 300000,  "paid": False, "method": "Karta"},
    {"client": "Eldor Mirzayev",   "amount": 950000,  "paid": True,  "method": "Naqd"},
]
```
**Vazifa:** Berilgan `payments` ro'yxatini `payments.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Mijoz | Summa | To'lov usuli | Holat**. `paid: True` → **"To'langan"** (yashil), `False` → **"Kutilmoqda"** (qizil). Jadval ostida: jami to'langan summa va jami qarzdorlik summasini alohida chiqar.

---

### 30. Fitness — mashg'ulot kuzatuvi
**Route:** `/fitness`
**Funksiya:** `fitness_page()`
**Template:** `fitness.html`

**Berilgan:**
```python
workouts = [
    {"day": "Dushanba",   "exercise": "Yugurish",    "duration": 30, "calories": 280},
    {"day": "Seshanba",   "exercise": "Suzish",      "duration": 45, "calories": 400},
    {"day": "Chorshanba", "exercise": "Velosiped",   "duration": 60, "calories": 500},
    {"day": "Payshanba",  "exercise": "Dam olish",   "duration": 0,  "calories": 0},
    {"day": "Juma",       "exercise": "Yoga",        "duration": 40, "calories": 180},
    {"day": "Shanba",     "exercise": "Og'irlik",    "duration": 50, "calories": 350},
    {"day": "Yakshanba",  "exercise": "Dam olish",   "duration": 0,  "calories": 0},
]
goal_calories = 2000
```
**Vazifa:** Berilgan `workouts` ro'yxatini `fitness.html` da `<table>` jadval ko'rinishida chiqar. Ustunlar: **Kun | Mashq | Davomiyligi (min) | Kaloriya**. **"Dam olish"** kunlari qatori kulrang bo'lsin. Jadval ostida: haftalik jami kaloriya va `goal_calories` ga qancha qolganini chiqar. Agar maqsadga yetilgan bo'lsa **"Maqsad bajarildi! 🎉"** chiqar.
