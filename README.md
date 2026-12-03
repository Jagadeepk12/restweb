# Ex.06 Complex Problem: Restaurant Website
## Date:03/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html

<html>
    <head>
        <title>Home-Sree Caterers</title>
        <link href="home.css" rel="stylesheet">
    </head>
    <body class="img1">
        <nav class="id1">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
    <div class="content">
        <h1 class="head">Sree Caterers</h1>
        <font class="quote">"Good food is the foundation of genuine happiness.Experience the authentic taste of India with every delicious bite."</font><br><br>
        <font class="info">"Where traditional Indian Flavours meet unforgettble taste,every meal becomes a celebration and every moment a memory."</font>      
        <div class="images">
            <img src="i1.jpg">
            <img src="i2.jpg">
        </div>
        <footer class="footer">
    &copy; Jagadeep K(26015584)
        </footer> </div>
</body>
</html>

menu.html

<html>
    <head>
        <title>Menu - Sree Caterers</title>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body class="img1">
        <nav class="id1">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
    <div class="box"><br><br>
        <font class="head">MENU</font>
        <div class="row">
            <div class="food">
                <img src="cr.jpg">
                <div class="detail"><br>Chicken Fried Rice<br><font class="high">Rs.130</font></div>
            </div>
            <div class="food">
                <img src="cn.jpg">
                <div class="detail"><br>Chicken Noodles<br><font class="high">Rs.140</font></div>
            </div>
            <div class="food">
                <img src="pc.jpg">
                <div class="detail"><br>Parotta with Chicken Gravy<br><font class="high">Rs.90</font></div>
            </div>
            <div class="food">
                <img src="pr.jpg">
                <div class="detail"><br>Prawn Fried Rice<br><font class="high">Rs.160</font></div>
            </div>
            <div class="food">
                <img src="bn.jpg">
                <div class="detail"><br>Butter Naan<br><font class="high">Rs.50</font></div>
            </div>
            <div class="food">
                <img src="bc.jpg">
                <div class="detail"><br>Butter Chicken Masala<br><font class="high">Rs.190</font></div>
            </div>
            <div class="food">
                <img src="ice.jpg">
                <div class="detail"><br> Ice Cream<br><font class="high">Rs.70</font></div>
            </div>
        </div>

    </div>
        <footer class="footer">
        &copy; Jagadeep K(26015584)
    </footer>
    </body>
</html>

admin.html

<html>
    <head>
        <title>Admin - Sree Caterers</title>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body class="img1">
        <nav class="id1">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
    <div class="box"><br><br>
        <font class="head">Administration Team</font>
        <div class="row">
            <div class="admin">
                <img src="me.jpg">
                <div class="detail"><br>Jagadeep K<br><font class="high">Founder</font></div>
            </div>
            <div class="admin">
                <img src="aa.jpg">
                <div class="detail"><br>Allu Arjun<br><font class="high">CEO</font></div>
            </div>
            <div class="admin">
                <img src="vk.jpg">
                <div class="detail"><br>Virat Kohli<br><font class="high">General Manager</font></div>
            </div>
            <div class="admin">
                <img src="rm.jpg">
                <div class="detail"><br>Rashmika<br><font class="high">Asst. Manager</font></div>
            </div>
            <div class="admin">
                <img src="damu.jpg">
                <div class="detail"><br>Chef Damu<br><font class="high">Executive Chef</font></div>
            </div>
            <div class="admin">
                <img src="bhat.jpg">
                <div class="detail"><br>Chef Venkatesh Bhat<br><font class="high">Asst. Chef</font></div>
            </div>
        </div>

    </div>
        <footer class="footer">
        &copy; Jagadeep K(26015584)
    </footer>
    </body>
</html>

contact.html

<html>
    <head>
        <title>Contact - Sree Caterers</title>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body class="img1">
        <nav class="id1">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
    <div class="content">
        <h1 class="head">Contact Us</h1>
        <div class="info">
            <h2>Visit us at:</h2>
            <div>Sree Caterers</div>
            <div>Equatorial Garden,Saeetha University</div>
            <div>Chennai-602105</div>

            <h2>Phone:</h2>
            <div>+91 9876543210</div>

            <h2>Email:</h2>
            <div>sreecaterers@gmail.com</div>
        </div>
        <footer class="footer">
    &copy; Jagadeep K(26015584)
        </footer>
    </div>
    </body>
</html>

home.css

.img1
{
    background-image: url('bg1.avif');
    background-repeat: no-repeat;
    background-size: 100% 100%;
    background-attachment: fixed;
}
.id1 
{
    background:linear-gradient(60deg,gold,white,gold);
    padding: 5px;
    width: 50%;
    border: solid 3px black;
    border-radius: 15px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
}

.head 
{
    color: yellow;
    font-weight: bold;
    font-size: 100px;
    width: 50%;
    padding: 5px;
    font-style: italic;
    align-items: center;
}
.quote 
{
    font-style: normal;
    font-size: 30px;
    color: yellow;
}

.info 
{
    font-size: 25px;
    font-weight: bold;
    color: yellow;
}

.images 
{
    display: flex;
    justify-content: space-evenly;
    margin-top: 30px;
}

img 
{
    width: 330px;
    height:280px;
    border-radius: 10px;
    border: 2px solid;
}
.content{
    text-align: center;
    padding:5px;
    margin:auto;
}
.footer {
    position: fixed;      
    bottom: 0;          
    left: 0;
    width: 100%;          
    text-align: center;
    padding: 3px;
    font-size: 12px;
    background-color: yellow;
    border-top: 2px solid black;
}

menu.css

.img1
{
    background-image: url('bg1.avif');
    background-repeat: no-repeat;
    background-position: center;
    background-size: 100% 100%;
}
.id1 
{
    background:linear-gradient(60deg,gold,white,gold);
    padding: 5px;
    width: 50%;
    border: solid 3px black;
    border-radius: 15px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
}
.head 
{
    color: yellow;
    font-weight: bold;
    font-size: 60px;
    width: 40%;
    padding: 8px;
}
.footer {
    position: fixed;      
    bottom: 0;          
    left: 0;
    width: 100%;          
    text-align: center;
    padding: 3px;
    font-size: 12px;
    background-color: yellow;
    border-top: 2px solid black;
}
.row {
    display: flex;             
    justify-content: space-evenly;                
    gap: 10px;                 
    margin-top: 40px;
}

.food
 {
    text-align: center;
    background-color: rgb(249, 249, 249);
    padding: 10px;
    border-radius: 10px;
    border: 2px solid orangered;
    width: 200px;          
}
img {
    width: 180px;
    height: 250px;
    border-radius: 10px;
    border: 2px solid orangered;
}
.detail{
    font-size: 18px;
    color: rgb(0, 0, 0);
    font-weight: bold;
    padding: 10px;
}
.high{
    color:red;
}

admin.css

.img1
{
    background-image: url('bg1.avif');
    background-repeat: no-repeat;
    background-size: 100% 100%;
}
.id1 
{
    background:linear-gradient(60deg,gold,white,gold);
    padding: 5px;
    width: 50%;
    border: solid 3px black;
    border-radius: 15px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
}
.head 
{
    color: yellow;
    font-weight: bold;
    font-size: 60px;
    width: 40%;
    padding: 8px;
}
.footer {
    position: fixed;      
    bottom: 0;          
    left: 0;
    width: 100%;          
    text-align: center;
    padding: 3px;
    font-size: 12px;
    background-color:yellow;
    border-top: 2px solid black;
}
.row {
    display: flex;             
    justify-content: space-evenly;                
    gap: 20px;                 
    margin-top: 40px;
}

.admin {
    text-align: center;
    background-color: rgb(236, 247, 249);
    padding: 10px;
    border-radius: 10px;
    border: 2px solid orangered;
    width: 200px;          
}
img {
    width: 180px;
    height: 250px;
    border-radius: 10px;
    border: 2px solid orangered;
}
.detail{
    font-size: 20px;
    color: rgb(0, 0, 0);
    font-weight: bold;
    padding: 10px;
}
.high{
    color: red;
}

contact.css

.img1
{
    background-image: url('bg1.avif');
    background-repeat: no-repeat;
    background-size: 100% 100%;
}
.id1 
{
    background:linear-gradient(60deg,gold,white,gold);
    padding: 5px;
    width: 50%;
    border: solid 3px black;
    border-radius: 15px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
}
.head 
{
    color: yellow;
    font-weight: bold;
    font-size: 60px;
    width: 40%;
    padding: 8px;
}
.content{

    padding:30px;
    margin:auto;
}
.footer {
    position: fixed;      
    bottom: 0;          
    left: 0;
    width: 100%;          
    text-align: center;
    padding: 3px;
    font-size: 12px;
    background-color: yellow;
    border-top: 2px solid black;
}
.info 
{
    font-size: 23px;
    font-weight: bold;
    color: yellow;
}


```

## OUTPUT:

Home
![alt text](image.png)
Menu
![alt text](image-1.png)
Admin
![alt text](image-2.png)
Contact
![alt text](image-3.png)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
