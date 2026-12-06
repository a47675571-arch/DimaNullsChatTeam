
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#090d1b">
<title>ПРАВИЛА ТГЧ</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090d1b;color:white;font-family:Arial,sans-serif}
header{text-align:center;padding:35px 12px;background:linear-gradient(135deg,#101d40,#492080,#10152d);border-bottom:1px solid #6878d9}
header h1{font-size:32px;letter-spacing:3px}
header p{color:#c6ceff}
nav{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;padding:14px;background:#11182b;position:sticky;top:0;z-index:5}
button{background:#202d52;color:white;border:1px solid #586bb0;border-radius:11px;padding:12px;cursor:pointer}
button:hover{background:#4658a8}
main{max-width:950px;margin:auto;padding:17px}
.card{background:linear-gradient(145deg,#17213d,#101629);border:1px solid #354779;border-radius:17px;padding:20px;margin:15px 0;box-shadow:0 5px 25px #0005;animation:fade .3s}
@keyframes fade{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
h2{color:#aebeff}
p{color:#dce1f3;line-height:1.7}
.rule{padding:13px;border-bottom:1px solid #303d61;line-height:1.6;color:#e0e5f5}
input{width:100%;padding:14px;border-radius:11px;border:1px solid #5367a9;background:#080e20;color:white;font-size:16px}
.badge{display:inline-block;background:#293b70;padding:7px 12px;border-radius:20px;font-size:12px;margin:4px}
footer{text-align:center;padding:30px;color:#929dbb}
</style>
</head>
<body>

<header>
<h1>✦ ПРАВИЛА ТГЧ ✦</h1>
<p>Официальный справочник Telegram-чата</p>
<span class="badge">COMMUNITY RULES</span>
<span class="badge">VERSION 1.0</span>
</header>

<nav>
<button onclick="show('home')">Главная</button>
<button onclick="show('general')">Общие правила</button>
<button onclick="show('mute')">Муты</button>
<button onclick="show('warn')">Варны</button>
<button onclick="show('ban')">Баны</button>
<button onclick="show('admin')">Администрация</button>
<button onclick="show('advert')">Пиар</button>
</nav>

<main id="content"></main>

<footer>
© 2026 ПРАВИЛА ТГЧ
<p>Соблюдай правила — уважай участников.</p>
</footer>

<script>
const data={
home:{
title:"Добро пожаловать!",
items:[
"Это официальный справочник правил Telegram-чата.",
"Правила обязательны для всех участников.",
"Незнание правил не освобождает от ответственности.",
"Администрация следит за порядком и безопасностью сообщества."
]},
general:{
title:"📘 ОБЩИЕ ПРАВИЛА",
items:[
"1.0. Уважайте всех участников чата.",
"1.1. Запрещены оскорбления и унижение.",
"1.2. Запрещена травля и преследование.",
"1.3. Запрещён спам сообщениями.",
"1.4. Запрещено засорять чат бессмысленными сообщениями.",
"1.5. Запрещено публиковать чужие личные данные.",
"1.6. Запрещены угрозы и запугивание.",
"1.7. Запрещено распространять вредоносные ссылки.",
"1.8. Запрещено намеренно провоцировать конфликты.",
"1.9. Запрещено выдавать себя за администрацию.",
"1.10. Запрещено обходить ограничения чата.",
"1.11. Запрещён опасный и незаконный контент.",
"1.12. Соблюдайте тематику сообщества.",
"1.13. Не мешайте другим участникам общаться.",
"1.14. Соблюдайте указания администрации."
]},
mute:{
title:"🔇 МУТЫ — КАТЕГОРИЯ 1.0",
items:[
"1.0. Спам сообщениями.",
"1.1. Флуд одинаковыми сообщениями.",
"1.2. Чрезмерное использование CAPS LOCK.",
"1.3. Отправка бессмысленных символов.",
"1.4. Чрезмерная отправка стикеров и GIF.",
"1.5. Оффтоп в тематическом обсуждении.",
"1.6. Навязчивые упоминания участников.",
"1.7. Повторные нежелательные сообщения.",
"1.8. Засорение обсуждений.",
"1.9. Продолжение спора после просьбы остановиться.",
"1.10. Нарушение порядка общения."
]},
warn:{
title:"⚠️ ВАРНЫ — КАТЕГОРИЯ 2.0",
items:[
"2.0. Оскорбление участника.",
"2.1. Провокация серьёзного конфликта.",
"2.2. Неуважительное поведение.",
"2.3. Повторное нарушение правил.",
"2.4. Игнорирование предупреждений модератора.",
"2.5. Выдача ложной информации от имени администрации.",
"2.6. Намеренное нарушение порядка.",
"2.7. Попытка обойти наказание.",
"2.8. Нарушение правил пиара.",
"2.9. Систематический спам."
]},
ban:{
title:"⛔ БАНЫ — КАТЕГОРИЯ 3.0",
items:[
"3.0. Серьёзные угрозы участникам.",
"3.1. Систематическая травля.",
"3.2. Публикация личных данных без разрешения.",
"3.3. Мошенничество и обман участников.",
"3.4. Распространение вредоносных материалов.",
"3.5. Систематическое нарушение правил.",
"3.6. Использование чата для незаконной деятельности.",
"3.7. Серьёзная угроза безопасности сообщества.",
"3.8. Повторное возвращение после постоянного бана."
]},
admin:{
title:"👑 АДМИНИСТРАЦИЯ",
items:[
"4.0. Администрация соблюдает правила наравне с участниками.",
"4.1. Младший модератор следит за порядком и помогает участникам.",
"4.2. Старший модератор контролирует работу младших модераторов.",
"4.3. Младший администратор помогает управлять чатом.",
"4.4. Старший администратор контролирует работу администрации.",
"4.5. Создатель отвечает за развитие и управление проектом.",
"4.6. Запрещено злоупотреблять полномочиями.",
"4.7. Наказание должно соответствовать нарушению.",
"4.8. Запрещено выдавать наказания из личной неприязни.",
"4.9. Жалобы участников должны рассматриваться.",
"4.10. Важные решения необходимо фиксировать.",
"4.11. Запрещено раскрывать конфиденциальную информацию."
]},
advert:{
title:"📢 ПРАВИЛА ПИАРА",
items:[
"5.0. Реклама разрешена только в установленных местах.",
"5.1. Запрещён массовый рекламный спам.",
"5.2. Запрещена реклама мошеннических проектов.",
"5.3. Запрещена навязчивая рассылка.",
"5.4. Соблюдайте требования администрации.",
"5.5. Не публикуйте чужую рекламу без разрешения.",
"5.6. Уважайте правила других сообществ."
]}
};

function show(key){
const section=data[key];
let html='<section class="card"><h2>'+section.title+'</h2>';
section.items.forEach(item=>{
html+='<div class="rule">'+item+'</div>';
});
html+='<p><button onclick="show(\'home\')">← На главную</button></p></section>';
document.getElementById('content').innerHTML=html;
window.scrollTo(0,0);
}

function searchRules(){
const q=document.getElementById('search').value.toLowerCase();
const result=document.getElementById('results');
if(!q){result.innerHTML='';return}
let found=[];
Object.values(data).forEach(section=>{
section.items.forEach(item=>{
if(item.toLowerCase().includes(q))found.push(item);
});
});
result.innerHTML=found.length
?found.map(x=>'<div class="rule">'+x+'</div>').join('')
:'Ничего не найдено.';
}

document.getElementById('content').innerHTML=`
<section class="card">
<h2>Добро пожаловать в правила ТГЧ!</h2>
<p>Здесь собраны все основные правила, категории нарушений и обязанности администрации.</p>
</section>
<section class="card">
<h2>🔎 Поиск по правилам</h2>
<input id="search" placeholder="Поиск: спам, реклама, оскорбления..." oninput="searchRules()">
<div id="results"></div>
</section>
<section class="card">
<h2>📚 Разделы справочника</h2>
<p>📘 Общие правила</p>
<p>🔇 Муты 1.0–1.10</p>
<p>⚠️ Варны 2.0–2.9</p>
<p>⛔ Баны 3.0–3.8</p>
<p>👑 Администрация 4.0–4.11</p>
<p>📢 Пиар 5.0–5.6</p>
</section>`;
</script>
</body>
</html>
