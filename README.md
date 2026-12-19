Ex.05 Complex Problem: Restaurant Website

AIM:

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

PROGRAM:
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crimson & Cedar Bistro - Home</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="wrapper">
        <header>
            <div class="brand-badge">CC</div>
            <h1>CRIMSON &amp; CEDAR</h1>
        </header>

        <nav>
            <ul>
                <li><a href="index.html" class="active">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="administration.html">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>

        <section class="hero">
            <h2>Weekend Feast: 25% Off All Platters</h2>
            <p>Savor wood-fired specialties, handmade breads, and fresh seasonal harvests crafted daily. Join us every Saturday and Sunday for an exclusive 25% savings on dine-in family platters.</p>
        </section>

        <section class="card-grid">
            <article class="card">
                <div>
                    <h3>Seasonal Menu</h3>
                    <div class="card-banner menu-art">Artisan Grills &amp; Curries</div>
                    <p>Discover twelve chef-curated recipes spanning smoky kebabs, slow-simmered biryanis, stone-baked flatbreads, and rich desserts.</p>
                </div>
                <a href="menu.html">Explore all 12 dishes &rarr;</a>
            </article>

            <article class="card">
                <div>
                    <h3>Reserve a Table</h3>
                    <div class="card-banner table-art">Cozy Indoor &amp; Patio Dining</div>
                    <p>Plan your next family dinner, celebration, or lunch meeting with guaranteed seating and personalized hospitality.</p>
                </div>
                <a href="contact.html">Book your table &rarr;</a>
            </article>

            <article class="card">
                <div>
                    <h3>Opening Hours</h3>
                    <div class="card-banner hours-art">Open 7 Days a Week</div>
                    <p>Freshly prepared lunch and dinner service throughout the week:</p>
                    <ul class="hours">
                        <li>Mon - Fri: 12:00 PM - 10:00 PM</li>
                        <li>Saturday: 12:00 PM - 11:30 PM</li>
                        <li>Sunday: 12:00 PM - 9:30 PM</li>
                    </ul>
                </div>
            </article>
        </section>

        <footer>
            <div class="footer-brand">CC</div>
            <p>Designed &amp; Developed by <strong>Rakshana Priya P A</strong> | BE CSE</p>
        </footer>
    </div>
</body>
</html>
```
menu.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crimson & Cedar Bistro - Menu</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="wrapper">
        <header>
            <div class="brand-badge">CC</div>
            <h1>CRIMSON &amp; CEDAR</h1>
        </header>

        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="menu.html" class="active">Menu</a></li>
                <li><a href="administration.html">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>

        <h2 class="section-title">Signature Menu (12 Specialties)</h2>

        <section class="menu-grid">
            <div class="menu-card">
                <span class="dish-num">#01</span>
                <h4>Smoked Cedar Biryani</h4>
                <p>Aged basmati rice layered with saffron, caramelized onions, and whole spices.</p>
                <span class="price">₹290</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#02</span>
                <h4>Charcoal Paneer Tikka</h4>
                <p>Cottage cheese cubes marinated in hung curd, Kashmiri chili, and roasted cumin.</p>
                <span class="price">₹240</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#03</span>
                <h4>Crimson Butter Masala</h4>
                <p>Slow-simmered velvety tomato and fenugreek gravy finished with fresh cream.</p>
                <span class="price">₹310</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#04</span>
                <h4>Wood-Fired Margherita</h4>
                <p>Hand-stretched sourdough crust with crushed San Marzano tomatoes and basil.</p>
                <span class="price">₹340</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#05</span>
                <h4>Roasted Garlic Alfredo</h4>
                <p>Penne tossed in parmesan cream sauce with sautéed wild mushrooms.</p>
                <span class="price">₹280</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#06</span>
                <h4>Crispy Ghee Roast Dosa</h4>
                <p>Golden fermented lentil crepe served with spiced potato masala and chutneys.</p>
                <span class="price">₹150</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#07</span>
                <h4>Flame-Grilled Harvest Burger</h4>
                <p>Herb-crusted patty topped with aged cheddar, pickled onions, and house aioli.</p>
                <span class="price">₹230</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#08</span>
                <h4>Mediterranean Citrus Salad</h4>
                <p>Crisp greens, Kalamata olives, cherry tomatoes, feta, and lemon vinaigrette.</p>
                <span class="price">₹195</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#09</span>
                <h4>Truffle Butter Naan Basket</h4>
                <p>Assorted tandoor flatbreads brushed with roasted garlic and herb butter.</p>
                <span class="price">₹110</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#10</span>
                <h4>Molten Hazelnut Lava Cake</h4>
                <p>Warm dark chocolate cake with a liquid hazelnut center and vanilla bean gelato.</p>
                <span class="price">₹185</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#11</span>
                <h4>Espresso Mascarpone Tiramisu</h4>
                <p>House-baked savoiardi layered with whipped mascarpone and dark cocoa.</p>
                <span class="price">₹215</span>
            </div>
            <div class="menu-card">
                <span class="dish-num">#12</span>
                <h4>Spiced Pomegranate Fizz</h4>
                <p>Fresh pomegranate reduction shaken with mint leaves, lime, and soda.</p>
                <span class="price">₹120</span>
            </div>
        </section>

        <footer>
            <div class="footer-brand">CC</div>
            <p>Designed &amp; Developed by <strong>Rakshana Priya P A</strong> | BE CSE</p>
        </footer>
    </div>
</body>
</html>
```
administration.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crimson & Cedar Bistro - Administration</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="wrapper">
        <header>
            <div class="brand-badge">CC</div>
            <h1>CRIMSON &amp; CEDAR</h1>
        </header>

        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="administration.html" class="active">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>

        <h2 class="section-title">Leadership &amp; Culinary Team (6 Members)</h2>

        <section class="team-grid">
            <div class="member-card">
                <div class="avatar">AM</div>
                <h4>Arjun Menon</h4>
                <p class="role">Founder &amp; Managing Director</p>
                <p class="bio">15+ years curating regional fine-dining concepts and sustainable kitchen operations.</p>
            </div>
            <div class="member-card">
                <div class="avatar">VN</div>
                <h4>Chef Vikram Nair</h4>
                <p class="role">Executive Head Chef</p>
                <p class="bio">Specializes in open-fire grilling, slow-cooked gravies, and seasonal tasting menus.</p>
            </div>
            <div class="member-card">
                <div class="avatar">PS</div>
                <h4>Priya Subramanian</h4>
                <p class="role">General Operations Manager</p>
                <p class="bio">Oversees dining room service standards, vendor partnerships, and guest experience.</p>
            </div>
            <div class="member-card">
                <div class="avatar">RK</div>
                <h4>Chef Rohan Kulkarni</h4>
                <p class="role">Senior Sous Chef</p>
                <p class="bio">Leads daily kitchen prep, spice blending, and artisanal flatbread production.</p>
            </div>
            <div class="member-card">
                <div class="avatar">AI</div>
                <h4>Ananya Iyer</h4>
                <p class="role">Head Pastry &amp; Dessert Chef</p>
                <p class="bio">Crafts plated desserts, sourdough breads, and house-churned gelatos.</p>
            </div>
            <div class="member-card">
                <div class="avatar">KR</div>
                <h4>Karthik Rajagopal</h4>
                <p class="role">Guest Relations &amp; Events Lead</p>
                <p class="bio">Coordinates private dining bookings, banquet catering, and table reservations.</p>
            </div>
        </section>

        <footer>
            <div class="footer-brand">CC</div>
            <p>Designed &amp; Developed by <strong>Rakshana Priya P A</strong> | BE CSE</p>
        </footer>
    </div>
</body>
</html>
```
contact.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crimson & Cedar Bistro - Contact Us</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="wrapper">
        <header>
            <div class="brand-badge">CC</div>
            <h1>CRIMSON &amp; CEDAR</h1>
        </header>

        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="administration.html">Administration</a></li>
                <li><a href="contact.html" class="active">Contact Us</a></li>
            </ul>
        </nav>

        <h2 class="section-title">Contact Us &amp; Table Reservations</h2>

        <section class="contact-layout">
            <div class="contact-info">
                <h3>Visit Our Restaurant</h3>
                <p><strong>Address:</strong> No. 28, Cathedral Road, Gopalapuram, Chennai, Tamil Nadu - 600086</p>
                <p><strong>Phone:</strong> +91 98401 23456 / 044-2811 4590</p>
                <p><strong>Email:</strong> reservations@crimsoncedarbistro.in</p>
                <p><strong>Hours:</strong> Mon - Sun (12:00 PM to 11:00 PM)</p>
            </div>

            <form class="contact-form" action="#" method="post">
                <h3>Quick Reservation Inquiry</h3>
                <label for="guestName">Full Name</label>
                <input type="text" id="guestName" placeholder="Enter your name" required>

                <label for="guestEmail">Email Address</label>
                <input type="email" id="guestEmail" placeholder="Enter your email" required>

                <label for="guestDate">Preferred Date &amp; Guests</label>
                <input type="text" id="guestDate" placeholder="e.g., Saturday 8 PM - 4 Guests" required>

                <button type="submit">Send Reservation Request</button>
            </form>
        </section>

        <footer>
            <div class="footer-brand">CC</div>
            <p>Designed &amp; Developed by <strong>Rakshana Priya P A</strong> | BE CSE</p>
        </footer>
    </div>
</body>
</html>
```
style.css
```
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Georgia, 'Times New Roman', serif;
    background-color: #FBF8F3;
    color: #2B2623;
    line-height: 1.6;
}

.wrapper {
    max-width: 1080px;
    margin: 0 auto;
    padding: 24px 20px 36px 20px;
}

header {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 16px;
    margin-bottom: 22px;
}

.brand-badge {
    width: 56px;
    height: 56px;
    background-color: #8B2635;
    color: #FBF8F3;
    font-weight: bold;
    font-size: 1.35rem;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 12px;
    letter-spacing: 2px;
}

header h1 {
    font-size: 2.25rem;
    letter-spacing: 7px;
    color: #8B2635;
}

nav {
    background-color: #262220;
    border-radius: 14px;
    padding: 12px 24px;
    margin-bottom: 24px;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: space-around;
}

nav ul li a {
    color: #FBF8F3;
    text-decoration: none;
    font-family: 'Courier New', Courier, monospace;
    font-size: 1.1rem;
    font-weight: bold;
    padding: 6px 14px;
    border-radius: 8px;
}

nav ul li a:hover,
nav ul li a.active {
    background-color: #8B2635;
    color: #FFFFFF;
}

.hero {
    background: linear-gradient(135deg, #8B2635, #5C1621);
    color: #FFFFFF;
    padding: 36px 30px;
    border-radius: 16px;
    margin-bottom: 24px;
}

.hero h2 {
    font-family: Arial, sans-serif;
    font-size: 2rem;
    margin-bottom: 12px;
}

.hero p {
    max-width: 720px;
    font-size: 0.96rem;
}

.card-grid,
.menu-grid,
.team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 28px;
}

.card,
.menu-card,
.member-card {
    background-color: #F2E8DC;
    border-radius: 14px;
    padding: 20px;
}

.card {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.card h3 {
    font-size: 1.35rem;
    margin-bottom: 14px;
    color: #262220;
}

.card-banner {
    height: 130px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    color: #FFFFFF;
    margin-bottom: 14px;
    text-align: center;
    padding: 10px;
}

.menu-art { background: linear-gradient(135deg, #A43820, #6E2312); }
.table-art { background: linear-gradient(135deg, #3D5A45, #233829); }
.hours-art { background: linear-gradient(135deg, #7A5C38, #4A361F); }

.card p {
    font-size: 0.9rem;
    margin-bottom: 14px;
}

.hours {
    list-style: none;
    margin-left: 16px;
    font-size: 0.88rem;
}

.card a {
    color: #8B2635;
    font-weight: bold;
    text-decoration: underline;
    font-size: 0.92rem;
}

.section-title {
    text-align: center;
    font-size: 1.85rem;
    color: #8B2635;
    margin-bottom: 22px;
}

.menu-card {
    text-align: center;
}

.dish-num {
    display: inline-block;
    font-size: 0.8rem;
    font-weight: bold;
    color: #8B2635;
    margin-bottom: 6px;
}

.menu-card h4 {
    font-size: 1.15rem;
    margin-bottom: 8px;
}

.menu-card p {
    font-size: 0.88rem;
    margin-bottom: 12px;
}

.price {
    display: inline-block;
    background-color: #8B2635;
    color: #FFFFFF;
    padding: 4px 14px;
    border-radius: 20px;
    font-weight: bold;
    font-size: 0.9rem;
}

.member-card {
    text-align: center;
}

.avatar {
    width: 84px;
    height: 84px;
    border-radius: 50%;
    background-color: #8B2635;
    color: #FFFFFF;
    font-size: 1.5rem;
    font-weight: bold;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 14px auto;
}

.member-card h4 {
    font-size: 1.2rem;
    margin-bottom: 4px;
}

.member-card .role {
    color: #8B2635;
    font-weight: bold;
    font-size: 0.9rem;
    margin-bottom: 8px;
}

.member-card .bio {
    font-size: 0.86rem;
}

.contact-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    margin-bottom: 28px;
}

.contact-info,
.contact-form {
    background-color: #F2E8DC;
    border-radius: 14px;
    padding: 26px;
}

.contact-info h3,
.contact-form h3 {
    color: #8B2635;
    margin-bottom: 14px;
}

.contact-info p {
    margin-bottom: 10px;
    font-size: 0.95rem;
}

.contact-form label {
    display: block;
    font-weight: bold;
    font-size: 0.88rem;
    margin-bottom: 5px;
}

.contact-form input {
    width: 100%;
    padding: 10px;
    margin-bottom: 14px;
    border: 1px solid #C8B8A6;
    border-radius: 8px;
}

.contact-form button {
    width: 100%;
    padding: 12px;
    background-color: #8B2635;
    color: #FFFFFF;
    border: none;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
}

footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 16px;
    border-top: 2px solid #DFD3C3;
    font-size: 0.92rem;
}

.footer-brand {
    border: 2px solid #262220;
    padding: 4px 10px;
    font-weight: bold;
    border-radius: 6px;
}

@media (max-width: 768px) {
    .card-grid, .menu-grid, .team-grid, .contact-layout {
        grid-template-columns: 1fr;
    }
    nav ul {
        flex-direction: column;
        align-items: center;
        gap: 8px;
    }
}
```

OUTPUT:
<img width="1344" height="756" alt="image_39b61f8d" src="https://github.com/user-attachments/assets/f3c2ca5e-835d-4ead-b19d-84277b00c1b8" />

RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
