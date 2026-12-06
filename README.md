
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Правила ТГЧ</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#080b18;
 color:#f4f5ff;
 font-family:Arial,sans-serif;
}
header{
 padding:45px 18px 35px;
 text-align:center;
 background:linear-gradient(135deg,#171044,#101d42,#080b18);
 border-bottom:1px solid #34306d;
}
.logo{font-size:38px;margin-bottom:12px}
h1{font-size:30px;margin:8px 0;color:#fff}
header p{color:#b7b9d9}
.container{max-width:850px;margin:auto;padding:20px}
.notice{
 background:#171b32;
 border:1px solid #343b69;
 padding:17px;border-radius:15px;
 color:#c9caff;line-height:1.6;
 margin-bottom:20px;
}
.search{
 width:100%;padding:16px;
 border-radius:12px;border:1px solid #444a78;
 background:#11162a;color:white;
 font-size:16px;outline:none;
 margin-bottom:15px;
}
.buttons{display:flex;gap:10px;margin-bottom:20px}
button{
 cursor:pointer;border:0;border-radius:11px;
 padding:13px 15px;color:white;
 background:linear-gradient(135deg,#704bdf,#376ce9);
 font-weight:bold;font-size:14px;
}
.buttons button{flex:1}
.category{
 background:#11162a;
 border:1px solid #282f50;
 border-radius:16px;
 margin-bottom:13px;
 overflow:hidden;
}
.category summary{
 list-style:none;cursor:pointer;
 padding:19px;
 font-size:17px;font-weight:bold;
 display:flex;justify-content:space-between;
 align-items:center;
}
.category summary::-webkit-details-marker{display:none}
.category summary:after{content:"＋";color:#a99aff;font-size:22px}
.category[open] summary:after{content:"−"}
.category[open] summary{
 background:linear-gradient(90deg,#21194d,#151e3b);
}
.content{padding:5px 17px 17px}
.rule{
 padding:14px 0;
 border-bottom:1px solid #282e49;
 line-height:1.65;
 color:#d7daf0;
 overflow-wrap:anywhere;
}
.rule:last-child{border:0}
.rule b{color:#a99aff}
footer{
 text-align:center;padding:30px 15px;
 color:#858cac;font-size:13px;
}
.empty{display:none;text-align:center;padding:25px;color:#aeb5d5}
@media(max-width:500px){
 h1{font-size:25px}
 .logo{font-size:32px}
 .container{padding:13px}
 .category summary{font-size:15px;padding:17px}
 .buttons{flex-direction:column}
}
</style>
</head>
<body>

<header>
 <div class="logo">✦</div>
 <h1>ПРАВИЛА ТГЧ</h1>
 <p>Официальный свод правил Telegram-чата</p>
</header>

<div class="container">

<div class="notice">
 <b>Добро пожаловать!</b><br>
 Здесь собраны правила общения, система наказаний,
 обязанности администрации и правила пиара.
 Ознакомься со всеми разделами, чтобы избежать нарушений.
</div>

<input class="search" id="search" placeholder="🔎 Поиск по правилам..." oninput="searchRules()">

<div class="buttons">
 <button onclick="expandAll()">Раскрыть всё</button>
 <button onclick="collapseAll()">Свернуть всё</button>
</div>

<div id="rules">

<details class="category">
<summary>📌 1. Общие правила</summary>
<div class="content">
<div class="rule"><b>1.0.</b> Каждый участник обязан соблюдать правила чата.</div>
<div class="rule"><b>1.1.</b> Запрещены оскорбления участников и администрации.</div>
<div class="rule"><b>1.2.</b> Запрещены спам, флуд и бессмысленное повторение сообщений.</div>
<div class="rule"><b>1.3.</b> Запрещена реклама без разрешения администрации.</div>
<div class="rule"><b>1.4.</b> Запрещены провокации, конфликты и намеренное разжигание ссор.</div>
<div class="rule"><b>1.5.</b> Запрещено выдавать себя за администратора или создателя.</div>
<div class="rule"><b>1.6.</b> Запрещено распространять личную информацию других участников.</div>
<div class="rule"><b>1.7.</b> Запрещены угрозы и травля участников.</div>
<div class="rule"><b>1.8.</b> Запрещено обходить ограничения и наказания с помощью дополнительных аккаунтов.</div>
<div class="rule"><b>1.9.</b> Запрещено отправлять подозрительные ссылки и вредоносные файлы.</div>
<div class="rule"><b>1.10.</b> Запрещено намеренно мешать общению в чате.</div>
<div class="rule"><b>1.11.</b> Участники обязаны уважать друг друга.</div>
<div class="rule"><b>1.12.</b> Спорные ситуации рассматриваются администрацией.</div>
<div class="rule"><b>1.13.</b> Незнание правил не освобождает от ответственности.</div>
</div>
</details>

<details class="category">
<summary>🔇 2. Система MUTE</summary>
<div class="content">
<div class="rule"><b>1.0.</b> Мут — временное ограничение возможности отправлять сообщения.</div>
<div class="rule"><b>1.1.</b> Спам сообщениями — предупреждение или мут.</div>
<div class="rule"><b>1.2.</b> Флуд символами и повторяющимися сообщениями — мут.</div>
<div class="rule"><b>1.3.</b> Оскорбления — мут с учётом ситуации.</div>
<div class="rule"><b>1.4.</b> Провокации участников — мут.</div>
<div class="rule"><b>1.5.</b> Чрезмерное использование CAPS LOCK — предупреждение или мут.</div>
<div class="rule"><b>1.6.</b> Многократное нарушение порядка — увеличение срока мута.</div>
<div class="rule"><b>1.7.</b> Обход мута с другого аккаунта — дополнительное наказание.</div>
<div class="rule"><b>1.8.</b> Реклама без разрешения — мут.</div>
<div class="rule"><b>1.9.</b> Решение о сроке наказания принимает администрация.</div>
</div>
</details>

<details class="category">
<summary>⚠️ 3. Система WARN</summary>
<div class="content">
<div class="rule"><b>2.0.</b> Варн — официальное предупреждение участнику.</div>
<div class="rule"><b>2.1.</b> Повторные нарушения общих правил.</div>
<div class="rule"><b>2.2.</b> Неуважительное поведение по отношению к участникам.</div>
<div class="rule"><b>2.3.</b> Провоцирование конфликтов.</div>
<div class="rule"><b>2.4.</b> Игнорирование замечаний администрации.</div>
<div class="rule"><b>2.5.</b> Неоднократный спам и флуд.</div>
<div class="rule"><b>2.6.</b> Нарушение правил пиара.</div>
<div class="rule"><b>2.7.</b> Необоснованные жалобы и намеренное введение администрации в заблуждение.</div>
<div class="rule"><b>2.8.</b> При накоплении предупреждений администрация может назначить более строгое наказание.</div>
</div>
</details>

<details class="category">
<summary>⛔ 4. Система BAN</summary>
<div class="content">
<div class="rule"><b>3.0.</b> Бан — ограничение доступа участника к чату.</div>
<div class="rule"><b>3.1.</b> Угрозы участникам и серьёзная травля.</div>
<div class="rule"><b>3.2.</b> Распространение личных данных без согласия.</div>
<div class="rule"><b>3.3.</b> Мошенничество и обман участников.</div>
<div class="rule"><b>3.4.</b> Вредоносные ссылки и опасные файлы.</div>
<div class="rule"><b>3.5.</b> Организованный спам и попытки сорвать работу чата.</div>
<div class="rule"><b>3.6.</b> Систематическое нарушение правил после предупреждений.</div>
<div class="rule"><b>3.7.</b> Злоупотребление дополнительными аккаунтами для обхода наказаний.</div>
<div class="rule"><b>3.8.</b> Срок и возможность снятия бана определяются администрацией.</div>
</div>
</details>

<details class="category">
<summary>👑 5. Правила администрации</summary>
<div class="content">
<div class="rule"><b>4.0.</b> Администрация обязана соблюдать правила наравне с участниками.</div>
<div class="rule"><b>4.1.</b> Запрещено злоупотреблять полномочиями.</div>
<div class="rule"><b>4.2.</b> Запрещено выдавать наказания без причины.</div>
<div class="rule"><b>4.3.</b> Необходимо рассматривать жалобы участников.</div>
<div class="rule"><b>4.4.</b> Необходимо следить за порядком в чате.</div>
<div class="rule"><b>4.5.</b> Необходимо помогать участникам с вопросами.</div>
<div class="rule"><b>4.6.</b> Необходимо проверять анкеты кандидатов.</div>
<div class="rule"><b>4.7.</b> Необходимо фиксировать серьёзные нарушения.</div>
<div class="rule"><b>4.8.</b> Запрещено раскрывать конфиденциальную информацию администрации.</div>
<div class="rule"><b>4.9.</b> Запрещено использовать должность ради личной выгоды.</div>
<div class="rule"><b>4.10.</b> Администратор обязан быть объективным и вежливым.</div>
<div class="rule"><b>4.11.</b> Создатель и старшая администрация рассматривают спорные ситуации.</div>
</div>
</details>

<details class="category">
<summary>📢 6. Правила пиара</summary>
<div class="content">
<div class="rule"><b>5.0.</b> Пиар разрешён только в установленных местах.</div>
<div class="rule"><b>5.1.</b> Запрещено отправлять рекламу в личные сообщения без согласия.</div>
<div class="rule"><b>5.2.</b> Запрещён массовый спам рекламой.</div>
<div class="rule"><b>5.3.</b> Запрещена реклама мошеннических и опасных ресурсов.</div>
<div class="rule"><b>5.4.</b> Необходимо соблюдать установленный интервал между публикациями.</div>
<div class="rule"><b>5.5.</b> Запрещено обманывать участников ради привлечения в сторонние чаты.</div>
<div class="rule"><b>5.6.</b> При нарушении правил пиар может быть ограничен администрацией.</div>
</div>
</details>

</div>

<div class="empty" id="empty">Ничего не найдено</div>
</div>

<footer>
✦ ПРАВИЛА ТГЧ ✦<br>
Соблюдай правила. Уважай участников.
</footer>

<script>
function expandAll(){
 document.querySelectorAll('.category').forEach(x=>x.open=true);
}
function collapseAll(){
 document.querySelectorAll('.category').forEach(x=>x.open=false);
}
function searchRules(){
 const q=document.getElementById('search').value.toLowerCase().trim();
 const cats=document.querySelectorAll('.category');
 let found=0;
 cats.forEach(cat=>{
  const matches=cat.textContent.toLowerCase().includes(q);
  cat.style.display=matches?'block':'none';
  if(matches){
   found++;
   if(q)cat.open=true;
  }
 });
 document.getElementById('empty').style.display=found?'none':'block';
}
</script>
</body>
</html>
