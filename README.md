<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sienna Vale | VIP Experience</title>

<style>
body {
    margin: 0;
    font-family: "Georgia", serif;
    background: #0b0b0b;
    color: white;
}

.hero {
    min-height: 100vh;
    background:
    linear-gradient(rgba(0,0,0,.55), rgba(0,0,0,.85)),
    url("sienna-photo.jpg") center/cover;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:20px;
}

.box {
    max-width:600px;
}

h1 {
    font-size:60px;
    letter-spacing:3px;
    margin-bottom:10px;
}

.tagline {
    font-size:24px;
    color:#e8c27a;
}

p {
    font-size:18px;
    line-height:1.6;
}

.button {
    display:inline-block;
    margin-top:25px;
    padding:18px 45px;
    background:#d4af37;
    color:#000;
    text-decoration:none;
    border-radius:50px;
    font-weight:bold;
    font-size:18px;
}

.button:hover {
    background:#fff;
}

.vip {
    background:#111;
    padding:50px 20px;
    text-align:center;
}

.card {
    display:inline-block;
    background:#181818;
    padding:30px;
    margin:15px;
    border-radius:20px;
    width:260px;
}

.price {
    color:#e8c27a;
    font-size:30px;
}

footer {
    text-align:center;
    padding:20px;
    color:#888;
}
</style>
</head>

<body>

<section class="hero">
<div class="box">

<h1>Sienna Vale</h1>

<div class="tagline">
Luxury. Mystery. Exclusive Access.
</div>

<p>
Welcome to my private world. A place for men who appreciate confidence,
beauty, and a VIP experience made just for them.
</p>

<a class="button" href="#vip">
Become VIP
</a>

</div>
</section>


<section class="vip" id="vip">

<h2>Choose Your Experience</h2>

<div class="card">
<h3>Silver</h3>
<div class="price">$49</div>
<p>
Exclusive updates and private content.
</p>
</div>

<div class="card">
<h3>Gold VIP</h3>
<div class="price">$199</div>
<p>
Premium access, priority messages, and special experiences.
</p>
</div>

<div class="card">
<h3>Diamond</h3>
<div class="price">$999</div>
<p>
The ultimate VIP experience with personalized attention.
</p>
</div>

</section>

<footer>
© Sienna Vale • Premium Membership
</footer>

</body>
</html>
