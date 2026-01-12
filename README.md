/project
 ├── index.html
 ├── style.css
 └── script.js
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f0f0f0;
}

header {
    background-color: #333;
    color: white;
    text-align: center;
    padding: 20px;
}

#search {
    width: 80%;
    padding: 10px;
    margin-top: 10px;
}

#anime-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
    padding: 20px;
}

.anime-card {
    background: white;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    text-align: center;
}

.anime-card img {
    width: 100%;
    height: 300px;
    object-fit: cover;
}

.anime-card h3 {
    margin: 10px 0;
}

.anime-card a {
    display: inline-block;
    padding: 10px;
    background-color: #007bff;
    color: white;
    text-decoration: none;
    border-radius: 4px;
    margin-bottom: 10px;
}

.anime-card a:hover {
    background-color: #0056b3;
}<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Anime Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Anime World</h1>
    <input type="text" id="search" placeholder="Search anime...">
</header>

<div id="anime-grid"></div>

<script src="script.js"></script>
</body>
</html>
