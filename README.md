# Ex.05 Restaurant Website
# Date:5/12/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
~~~
rest.html

 <html>
    <body style="background-color: rgb(26, 50, 55);"> 
        <head>
            <style>
                .food-card
                {
                background-image: url(orgbg.jpg);
                border-radius: 15px;
                border: rgb(244, 87, 34) solid;
                width: 350px;
                height: 590px;
                text-align: center;
                }
                .menus{
                    display: flex;
                    flex-direction: row;
                    justify-content: center;
                    flex-wrap: wrap;
                    justify-content: space-around;
                    gap: 25px;
                }
                .price{
                    color: aliceblue;
                    font-size: 20px;
                }
            </style>
            
        </head>
        <div style="text-align: center;">
                        <img src="naf.png" height="550px">
        </div>
        <nav style="background-color: #f46e01; text-align: center; padding: 30px;  display: flex; justify-content: space-evenly; font-size: 20px; border-radius: 5px; font-family: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;">
            <a href="rest.htmls" style="color: rgb(3, 128, 124);">Home</a>
            <a href="menu.html" style="color: aliceblue; ">Menu</a>
            <a href="admin.html" style="color: aliceblue;">Administration</a>
            <a href="contact.html" style="color: aliceblue;">Contact Us</a>
        </nav>
        <br>
        <div style="background-image: url(piza.jpg); background-position: 140%; height: 150px; border-radius: 15px; ; border: 9px solid rgb(22, 37, 37);">
            <h1 style="background-color:rgba(211, 211, 211, 0.286); padding-left: 15px;;">Welcome to Naf Eats!</h1>
            <p style="background-color: rgba(0, 255, 234, 0.393); font-size: 25px; font-family: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;">
                Craving something delicious?
                Enjoy our juicy burgers, crispy snacks
                and mouth-watering flavours
                Freshly prepared and served with love!
            </p>
        </div>
        <br>
        <br>
        <div class="menus">
            <div class="food-card">
                <h3>New On Menu</h3>
                <img src="clbu.png" style="height: 250px; border-radius: 6px;">
                <p> Discover our delicious collection of juicy burgers,
                    crispy fries, chicken snacks and freshly prepared
                    favourites. There's something tasty for everyone!
                </p>
                
                <br>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Check Now!!</button>
            </div>

            <div class="food-card">
                <h3>Book a Table</h3>
                <img src="resimg.png" style="height: 250px; width: 325px; border-radius: 6px;">
                <p>Planning to enjoy a meal with friends or family?
                    Reserve your table at Naf Eats and enjoy freshly
                    prepared burgers and snacks in a welcoming atmosphere
                </p>
                
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Book Now</button>
            </div>

            <div class="food-card">
                <h3>Opening Hours</h3>
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQR7QqhiF6yHH1eKnaT9st3v-qKQyhdpQTjZtVHyWr9IQ&s=10" style="height: 250px; border-radius: 6px;">
                <p>Visit Naf Eats for your favourite burgers and snacks.
                    We're ready to serve you with fresh food and
                     delicious flavours throughout our working hours
                </p>
                <p>
                     Monday - Friday: 10 AM - 10 PM<br>
                    Saturday: 10 AM - 11 PM<br>
                    Sunday: 10 AM - 9 PM
                </p>
                
            </div>

            <br>
            <h2 style="padding: 100px;">Design and Developed by Alvin Gladious</h2>

        </div>    
    </body>
</html>

menu.html

 <html>
    <body style="background-color: rgb(26, 50, 55);"> 
        <head>
            <style>
                .food-card
                {
                background-image: url(bgburg2.png);
                border-radius: 15px;
                border: rgb(244, 87, 34) solid;
                width: 350px;
                height: 500px;
                text-align: center;
                }
                .menus{
                    display: flex;
                    flex-direction: row;
                    justify-content: center;
                    flex-wrap: wrap;
                    justify-content: space-around;
                    gap: 25px;
                }
                .price{
                    color: aliceblue;
                    font-size: 20px;
                }
            </style>
            
        </head>
        <div style="text-align: left; background-color: #1a323760; background-image: url(bgorange.png); background-position: center bottom;">
                        <img src="naf.png" height="250px" >
            
        </div>
        <nav style="background-color: #f46e01; text-align: center; padding: 30px;  display: flex; justify-content: space-evenly; font-size: 20px; border-radius: 5px; font-family: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;">
            <a href="rest.html" style="color: rgb(240, 247, 255);">Home</a>
            <a href="menu.html" style="color: rgb(3, 128, 124);">Menu</a>
            <a href="admin.html" style="color: aliceblue;">Administration</a>
            <a href="contact.html" style="color: aliceblue;">Contact Us</a>
        </nav>
        <br>
        <div style="background-image: url(bgornge2.png); height: 150px; border-radius: 15px; ; border: 9px solid rgb(22, 37, 37);">
            <h1 style="background-color:rgba(211, 211, 211, 0.286); text-align: center;">Todays Special</h1>
            <p style="background-color: rgba(255, 136, 0, 0.393); font-size: 25px; font-family: 'Lucida Sans'; text-align: center;">
                Todays Menu
            </p>
        </div>
        <br>
        <br>
        <div class="menus">
            <div class="food-card">
                <h3>Classic Burger</h3>
                <img src="clbu.png" style="height: 250px; border-radius: 6px;">
                <p>A delicious grilled burger with fresh lettuce, tomato, onion and our special house sauce</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(62, 42, 28) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>

            <div class="food-card">
                <h3>Classic Burger</h3>
                <img src="cb.png" style="height: 250px; border-radius: 6px;">
                <p>A juicy burger topped with melted cheese, fresh vegetables and creamy sauce</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>

            <div class="food-card">
                <h3>Chicken Burger</h3>
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQR7QqhiF6yHH1eKnaT9st3v-qKQyhdpQTjZtVHyWr9IQ&s=10" style="height: 250px; border-radius: 6px;">
                <p>Crunchy fried chicken layered with lettuce and delicious mayonnaise in a soft bun</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Veggie Burger</h3>
                <img src="https://www.vegrecipesofindia.com/wp-content/uploads/2020/12/burger-recipe-1.jpg" style="height: 250px; border-radius: 6px;">
                <p>A tasty vegetable patty combined with fresh lettuce, tomato and our signature sauce</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>French Fries</h3>
                <img src="https://images.immediate.co.uk/production/volatile/sites/30/2021/03/French-fries-b9e3e0c.jpg?resize=768,713" style="height: 250px; border-radius: 6px;">
                <p>Golden and crispy potato fries, lightly salted and perfect for every snack lover</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Peri Peri Fries</h3>
                <img src="https://b.zmtcdn.com/data/dish_photos/84a/4e95df262694e22d62e5712895bb184a.jpeg" style="height: 250px;width: 250px; border-radius: 6px;">
                <p>Crispy fries coated with spicy peri peri seasoning for an exciting flavour</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Chicken Nuggets</h3>
                <img src="https://static.toiimg.com/thumb/53222328.cms?imgsize=217320&width=800&height=800" style="height: 250px; border-radius: 6px;">
                <p>>Delicious bite-sized chicken pieces with a crispy golden coating and dipping sauce</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Classic Hot Dog</h3>
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHSqgWIVpwDYt7lqqhn52bXjSU0LIMVU66KKyJTG1Jd7Keg_7-aA8yfEo&s=10" style="height: 250px; width: 250px; border-radius: 6px;">
                <p>A tasty sausage in a soft bun topped with ketchup, mustard and fresh toppings</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Chicken Wings</h3>
                <img src="cw.png" style="height: 250px; width: 250px; border-radius: 6px;">
                <p>A juicy burger topped with melted cheese, fresh vegetables and creamy sauce</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Loaded Nachos</h3>
                <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4By-UP-6BQW4LSCmJyl87p6fwuM8AN7Hc7zu26sdgcLsVyu3hA5vcU_iG&s=10" style="height: 250px; border-radius: 6px;">
                <p>Crunchy nachos topped with melted cheese, jalapenos and delicious toppings</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Onion Rings</h3>
                <img src="https://www.kuchpakrahahai.in/wp-content/uploads/2023/09/Air-fryer-onion-rings-no-egg.jpg" style="height: 250px; border-radius: 6px;">
                <p>Fresh onion rings coated in seasoned batter and fried until golden and crispy</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
            <div class="food-card">
                <h3>Chicken sandwich</h3>
                <img src="https://royalcakesandbakes.in/wp-content/uploads/2026/10/featured-chicken-club-sandwich-recipe.jpg" style="height: 250px; border-radius: 6px;">
                <p>A satisfying sandwich filled with chicken, fresh vegetables and creamy dressing</p>
                <div class="price">₹149</div>
                <button href="#contact" class="order-btn" style="height: 50px; width: 100px; border: 3px rgb(26, 50, 55) solid ; border-radius: 5px; background-color: #f46e01; color: rgb(123, 28, 225); font-size: 15px;">Order Now</button>
            </div>
        </div>



    </body>

</html>

admin.html

 <html>
    <body style="background-color: rgb(26, 50, 55);"> 
        <head>
            <style>
                .food-card
                {
                background-image: url(greenbg.jpg);
                border-radius: 15px;
                border: rgb(244, 87, 34) solid;
                width: 350px;
                height: 500px;
                text-align: center;
                color: aliceblue;
                }
                .menus{
                    display: flex;
                    flex-direction: row;
                    justify-content: center;
                    flex-wrap: wrap;
                    justify-content: space-around;
                    gap: 25px;
                }
                .price{
                    color: aliceblue;
                    font-size: 20px;
                }
            </style>
            
        </head>
        <div style="text-align: left; background-color: #1a323760; background-image: url(bgorange.png); background-position: center bottom;">
                        <img src="naf.png" height="250px" >
            
        </div>
        <nav style="background-color: #f46e01; text-align: center; padding: 30px;  display: flex; justify-content: space-evenly; font-size: 20px; border-radius: 5px; font-family: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;">
            <a href="rest.html" style="color: rgb(240, 247, 255);">Home</a>
            <a href="menu.html" style="color: rgb(240, 247, 255);">Menu</a>
            <a href="admin.html" style="color: rgb(3, 128, 124);">Administration</a>
            <a href="contact.html" style="color: aliceblue;">Contact Us</a>
        </nav>
        <br>
        <div style="background-image: url(bgornge2.png); height: 150px; border-radius: 15px; ; border: 9px solid rgb(22, 37, 37);">
            <h1 style="background-color:rgba(211, 211, 211, 0.286); text-align: center;">Our Administration Team</h1>
        </div>
        <br>
        <br>
        <div class="menus">
            <div class="food-card">
                <h3>Main Cheif</h3>
                <img src="cheif.jpg" style="height: 250px; border-radius: 6px;">
                <h2>Sanji</h2>
                <p>Main cheif and management
                    <br> of the kitchen</p>
                
            </div>

            <div class="food-card">
                <h3>Manager</h3>
                <img src="manager.jpg" style="height: 250px; border-radius: 6px;">
                <h2>Luffy</h2>
                <p>Manager and head of the restarunt</p>
                
            </div>

            <div class="food-card">
                <h3>Investor</h3>
                <img src="investor.jpg" style="height: 250px; border-radius: 6px;">
                <h2>Zoro</h2>
                <p>Investor and supporter of the restarunt</p>
            </div>
        </div>



    </body>

</html>

contact.html

 <html>
    <body style="background-color: rgb(26, 50, 55);"> 
        <head>
            <style>
                .food-card
                {
                background-image: url(greenbg.jpg);
                border-radius: 15px;
                border: rgb(244, 87, 34) solid;
                width: 500px;
                height: 250px;
                text-align: center;
                color: aliceblue;
                }
                .menus{
                    display: flex;
                    flex-direction: row;
                    justify-content: center;
                    flex-wrap: wrap;
                    justify-content: space-around;
                    gap: 25px;
                }
                .price{
                    color: aliceblue;
                    font-size: 20px;
                }
            </style>
            
        </head>
        <div style="text-align: left; background-color: #1a323760; background-image: url(bgorange.png); background-position: center bottom;">
                        <img src="naf.png" height="250px" >
            
        </div>
        <nav style="background-color: #f46e01; text-align: center; padding: 30px;  display: flex; justify-content: space-evenly; font-size: 20px; border-radius: 5px; font-family: 'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;">
            <a href="rest.html" style="color: rgb(240, 247, 255);">Home</a>
            <a href="menu.html" style="color: rgb(240, 247, 255);">Menu</a>
            <a href="admin.html" style="color: aliceblue;">Administration</a>
            <a href="contact.html" style="color:rgb(3, 128, 124) ;">Contact Us</a>
        </nav>
        <br>
        <div style="background-image: url(bgornge2.png); height: 150px; border-radius: 15px; ; border: 9px solid rgb(22, 37, 37);">
            <h1 style="background-color:rgba(211, 211, 211, 0.286); text-align: center;">More Information</h1>
        </div>
        <br>
        <br>
        <div class="menus">
            
            <div class="food-card">
                <br>
                <br>
                <h3>NAF COKKINGS-Whatsapp and Phone</h3>
                <p>+91 94527 35085</p>
                
                
            </div>

            <div class="food-card">
                <br>
                <br>
                <h3>Email us</h3>
                <p>nafrest@gmail.com</p>
                
            </div>

            <div class="food-card">
                <br>
                <br>
                <h3>vist us</h3>
                <p>Food street,near bus stand
                    <br>Pattur,Mangadu
                    <br>Chennai-6000691
                </p>
            </div>
            <div class="food-card">
                <br>
                <br>
                <h3>Opening hours</h3>
                
                <p> Monday - Friday: 10 AM - 10 PM<br>
                    Saturday: 10 AM - 11 PM<br>
                    Sunday: 10 AM - 9 PM</p>
                    <a href="menu.html" style="color: rgb(0, 33, 15);">Book Now!</a>
            </div>
        </div>



    </body>

</html>        
~~~
# OUTPUT:
<img width="1920" height="1080" alt="Screenshot 2026-12-06 133133" src="https://github.com/user-attachments/assets/fe9ddffa-e37c-4fd0-a375-b3a4decd7193" />
<img width="1920" height="1080" alt="Screenshot 2026-12-06 133150" src="https://github.com/user-attachments/assets/18727f77-ffeb-48ec-8177-0bfbbbdf837b" />
<img width="1920" height="1080" alt="Screenshot 2026-12-06 133239" src="https://github.com/user-attachments/assets/82bd8747-4e8d-434b-a84f-7b910951085e" />
<img width="1920" height="1080" alt="Screenshot 2026-12-06 133248" src="https://github.com/user-attachments/assets/aa13bf86-f20d-4736-b978-8012a34c5fc6" />
<img width="1920" height="1080" alt="Screenshot 2026-12-06 133605" src="https://github.com/user-attachments/assets/102777e7-7758-42a9-8183-acaab2091946" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
