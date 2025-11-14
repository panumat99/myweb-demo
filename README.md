# myweb-demo
first webste deploy with render
Gen Ai : Website Toonxxxxxx with ChatGPT, Gemini
index.html
about.html
script.js
style.css

<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebValo - เกี่ยวกับเกม Valorant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="index.html">หน้าหลัก</a></li>
                <li><a href="about.html">เกี่ยวกับ</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="hero">
            <h1>ยินดีต้อนรับสู่ WebValo</h1>
            <p>สำรวจข้อมูลตัวละครและปืนในเกม Valorant</p>
        </section>

        <section id="featured">
            <h2>ตัวละครเด่น</h2>
            <div class="character-list">
                <!-- ตัวละครจะถูกเพิ่มที่นี่ -->
            </div>
        </section>

        <section id="weapons">
            <h2>ปืนใน Valorant</h2>
            <div class="weapon-list">
                <!-- ข้อมูลปืนจะถูกเพิ่มที่นี่ -->
            </div>
        </section>
    </main>

    <footer>
        <p>&co







<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เกี่ยวกับ - WebValo</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="index.html">หน้าหลัก</a></li>
                <li><a href="about.html">เกี่ยวกับ</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="about-content">
            <h1>เกี่ยวกับ WebValo</h1>
            <p>WebValo เป็นเว็บไซต์ที่รวบรวมข้อมูลเกี่ยวกับตัวละครและปืนในเกม Valorant รวมถึงการให้ข้อมูลเบื้องต้นและเคล็ดลับต่าง ๆ เพื่อช่วยให้ผู้เล่นสามารถพัฒนาทักษะในการเล่นเกมนี้ได้</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 WebValo | ทุกสิทธิ์ถูกสงวน</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>








/* การตั้งค่าเบื้องต้น */
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #1e1e1e;
    color: #fff;
}

header {
    background-color: #111;
    padding: 1em;
    text-align: center;
}

nav ul {
    list-style: none;
    padding: 0;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    color: #fff;
    text-decoration: none;
}

#hero {
    text-align: center;
    padding: 50px;
    background-image: url('valorant-hero.jpg');
    background-size: cover;
    color: #fff;
}

#featured, #weapons {
    padding: 20px;
}

h1, h2 {
    color: #f45d48;
}

.character-list, .weapon-list {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.character-list div, .weapon-list div {
    background-color: #333;
    padding: 15px;
    border-radius: 8px;
    width: 200px;
    text-align: center;
}

footer {
    background-color: #111;
    color: #ccc;
    text-align: center;
    padding: 10px;
    position: fixed;
    bottom: 0;
    width: 100%;
}






// ตัวอย่างการเพิ่มข้อมูลตัวละครและปืน
const characters = [
    { name: "Phoenix", role: "Duelist" },
    { name: "Sage", role: "Sentinel" },
    { name: "Jett", role: "Duelist" },
    { name: "Omen", role: "Controller" }
];

const weapons = [
    { name: "Vandal", type: "Assault Rifle" },
    { name: "Phantom", type: "Assault Rifle" },
    { name: "Operator", type: "Sniper Rifle" },
    { name: "Sheriff", type: "Pistol" }
];

function displayCharacters() {
    const characterList = document.querySelector('.character-list');
    characters.forEach(character => {
        const characterDiv = document.createElement('div');
        characterDiv.innerHTML = `<h3>${character.name}</h3><p>Role: ${character.role}</p>`;
        characterList.appendChild(characterDiv);
    });
}

function displayWeapons() {
    const weaponList = document.querySelector('.weapon-list');
    weapons.forEach(weapon => {
        const weaponDiv = document.createElement('div');
        weaponDiv.innerHTML = `<h3>${weapon.name}</h3><p>Type: ${weapon.type}</p>`;
        weaponList.appendChild(weaponDiv);
    });
}

document.addEventListener('DOMContentLoaded', () => {
    displayCharacters();
    displayWeapons();
});
