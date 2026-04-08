# Web2
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Trang chủ</title>
    <style>
        body {
            font-family: Arial;
            margin: 0;
            padding: 0;
            background: #f4f4f4;
        }
        header {
            background: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }
        nav {
            background: #555;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 0 10px;
            text-decoration: none;
        }
        nav a:hover {
            color: yellow;
        }
        .container {
            padding: 20px;
        }
        .box {
            background: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 5px;
        }
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 10px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>

<header>
    <h1>Website của Quân</h1>
</header>

<nav>
    <a href="#">Trang chủ</a>
    <a href="login.html">Đăng nhập</a>
    <a href="register.html">Đăng ký</a>
</nav>

<div class="container">
    <div class="box">
        <h2>Chào mừng!</h2>
        <p>Đây là trang index (trang chủ).</p>
    </div>

    <div class="box">
        <h2>Giới thiệu</h2>
        <p>Website học lập trình web cơ bản.</p>
    </div>
</div>

<footer>
    <p>© 2026 Quân</p>
</footer>

</body>
</html>
