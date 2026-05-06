#  Paluer Saint – Django Website Template

##  About this project

This is a simple Django-based website template for a brand called **Paluer Saint**.
The website focuses on showcasing **sound systems, music, and services** like repairs and product sales.

It’s designed as a beginner-friendly project to practice **HTML, CSS, and Django static files**.

---

##  What this website does

This site is mainly a front-end layout that includes:

* A **navigation bar** to move around the page
* A **home section** introducing the brand
* A **product/marketplace section** with images
* A **services section** with a repair form
* An **about section** explaining the business
* A **contact/footer section** with details

It gives a full idea of how a real business website could look.

---

## ⚙️ Django Features Used

* `{% load static %}` → used to load static files
* Static CSS file (`product.css`)
* Static images (stored in `static/images/`)

---

##  File Structure (example)

```
project/
│
├── templates/
│   └── index.html
│
├── static/
│   ├── product.css
│   └── images/
│       ├── speaker1.jpg
│       ├── speaker2.jpg
│       └── ...
```

---

## Sections Explained

### Navigation Bar

Contains links to:

* Home
* Products
* About
* Contact

---

###  Home Section

* Introduces **Paluer Saint**
* Short message about products
* “Explore Now” button

---

###  Search & Music Section

* Search input field
* Table showing:

  * Playlists
  * Instrumentals
  * Gospel
  * Reggae

---

###  Marketplace Section

* Displays product images (speakers)
* Shows available sound systems

---

### 🛠️ Services Section

* Repair service information
* A form where users can:

  * Enter name
  * Enter contact details
  * Register for service

---

###  About Section

* Explains what Paluer Saint is about
* Talks about sound systems and instruments
* Displays additional images

---

###  Markets & Products

* Cards showing:

  * Installation services
  * Repair market
  * Sound systems
* Popular product highlights

---

###  Footer

* Contact number
* Email address
* Location in Harare

---

##  How to run this in Django

1. Make sure Django is installed

   ```
   pip install django
   ```

2. Place the HTML file inside your `templates` folder

3. Place CSS and images inside `static/`

4. In your Django view:

   ```python
   def home(request):
       return render(request, 'index.html')
   ```

5. Run the server:

   ```
   python manage.py runserver
   ```

---

## Things to fix / improve

This project works, but there are a few issues you should clean up:

* Fix typos (e.g. *Quelity → Quality*, *Fealing → Feeling*)
* Replace invalid input types like:

  ```html
  <input type="Enter Name">
  ```

  with:

  ```html
  <input type="text">
  ```
* Remove extra symbols like:

  ```html
  <div class="card">>
  ```
* Avoid using `vh` for image height (use `px` instead)
* Improve accessibility and structure (headings, labels, etc.)

---

##  Ideas to improve this project

If you want to take this further, you can:

* Connect products to a **Django database**
* Add a **shopping cart system**
* Make the contact form actually submit data
* Add **user login/signup**
* Improve UI with animations and better layout

---

## What you learn from this

This project helps you understand:

* Django templates
* Static file management
* Website structure
* HTML layout and sections
* Basic UI design

---

##  Final thoughts

This is a strong beginner project that shows how to build a real-looking business website using Django. With some improvements and backend features, it can grow into a fully functional e-commerce or service platform.
