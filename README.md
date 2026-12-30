
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#fff0f3">
<title>MochiDay ♡</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#fff3f5;color:#604c55;
 font-family:Tahoma,sans-serif;
}
header{
 padding:25px 20px 12px;display:flex;
 align-items:center;justify-content:space-between;
 max-width:650px;margin:auto
}
.logo{font-size:23px;font-weight:bold}
.logo small{display:block;font-size:11px;color:#aa929b;margin-top:6px}
.cat{
 font-size:42px;background:#ffe0e8;
 border-radius:20px;padding:10px;
 animation:float 3s ease-in-out infinite
}
@keyframes float{50%{transform:translateY(-7px) rotate(3deg)}}
nav{
 display:flex;gap:7px;overflow-x:auto;
 padding:12px;max-width:650px;margin:auto
}
nav button{
 flex:1;white-space:nowrap;border:0;
 background:#ffe3e9;color:#755761;
 padding:12px;border-radius:14px;font-size:12px
}
nav button.active{background:#d98da4;color:white}
main{max-width:650px;margin:auto;padding:10px 15px 50px}
.page{display:none;animation:appear .35s ease}
.page.active{display:block}
@keyframes appear{
 from{opacity:0;transform:translateY(9px)}
 to{opacity:1;transform:translateY(0)}
}
.card{
 background:#fffdfd;border-radius:23px;
 padding:19px;margin:12px 0;
 box-shadow:0 6px 25px #b77c8b12;
 border:1px solid #ffeaee
}
.hero{
 background:linear-gradient(135deg,#ffdce6,#fff0e8);
 min-height:160px;display:flex;
 align-items:center;justify-content:space-between
}
.hero h2{font-size:19px}
.hero p{font-size:12px;line-height:2;color:#98727e}
.hero .big{font-size:65px;animation:float 3s infinite}
h2{font-size:17px}
.muted{font-size:12px;color:#aa929b}
button{font-family:inherit;cursor:pointer}
.action{
 border:0;background:#d98da4;color:white;
 padding:12px 16px;border-radius:13px;
}
input,select{
 width:100%;padding:12px;margin:6px 0;
 border:1px solid #f3dce3;border-radius:12px;
 background:#fffafa;font:inherit;color:#604c55
}
label{font-size:12px;color:#aa929b}
.item{
 display:flex;align-items:center;
 justify-content:space-between;gap:8px;
 padding:12px 2px;border-bottom:1px solid #f8e9ed;
 font-size:13px
}
.delete{border:0;background:#fff0f3;color:#b66e83;padding:8px;border-radius:9px}
.days{display:grid;grid-template-columns:repeat(7,1fr);gap:4px}
.day{border:0;background:#fff0f3;border-radius:10px;padding:10px 1px;font-size:10px;color:#755761}
.day.active{background:#d98da4;color:white}
.hourglass{
 font-size:75px;text-align:center;
 animation:float 2.5s infinite ease-in-out;
 margin:15px
}
.sand{
 width:5px;height:35px;background:#e8b3a5;
 margin:auto;border-radius:10px;
 animation:fall .7s infinite alternate
}
@keyframes fall{to{height:18px;opacity:.3}}
.clock{font-size:42px;text-align:center;font-weight:bold;margin:10px}
.center{text-align:center}
</style>
</head>
<body>

<header>
 <div class="logo">MochiDay ♡<small>little moments, lovely days</small></div>
 <div class="cat">🐱</div>
</header>

<nav>
 <button class="active" onclick="page('home',this)">خانه</button>
 <button onclick="page('school',this)">مدرسه</button>
 <button onclick="page('timer',this)">ساعت‌شنی</button>
 <button onclick="page('reminders',this)">یادآورها</button>
</nav>

<main>
<section id="home" class="page active">
 <div class="card hero">
  <div>
   <h2>سلام قشنگم! 🌷</h2>
   <p>امروز هم می‌تونه یه روز<br>کوچولوی دوست‌داشتنی باشه.</p>
   <div class="muted" id="date"></div>
  </div>
  <div class="big">🐈</div>
 </div>
 <div class="card">
  <h2>برنامه امروز ♡</h2>
  <div id="today" class="muted">هنوز برنامه‌ای نداری.</div>
 </div>
 <div class="card center">
  <div style="font-size:35px">🌸</div>
  <h2>آروم پیش برو!</h2>
  <p class="muted">قرار نیست همه‌چیز رو یک‌روزه انجام بدی.</p>
 </div>
</section>

<section id="school" class="page">
 <div class="card">
  <h2>برنامه هفتگی من 📚</h2>
  <div class="days" id="days"></div>
  <div id="lessons"></div>
  <label>نام درس یا فعالیت</label>
  <input id="lesson" placeholder="مثلاً ریاضی">
  <label>ساعت</label>
  <input id="lessonTime" type="time" value="08:00">
  <button class="action" onclick="addLesson()">افزودن برنامه +</button>
 </div>
</section>

<section id="timer" class="page">
 <div class="card center">
  <h2>زمان تمرکز من ⏳</h2>
  <div class="hourglass">⌛</div>
  <div class="sand"></div>
  <div class="clock" id="clock">10:00</div>
  <label>مدت زمان به دقیقه</label>
  <input id="minutes" type="number" min="1" max="180" value="10">
  <button class="action" onclick="start()">شروع</button>
  <button class="action" onclick="pause()">مکث</button>
  <button class="action" onclick="reset()">تنظیم دوباره</button>
  <p id="status" class="muted">یه نفس عمیق بکش و شروع کن ♡</p>
 </div>
</section>

<section id="reminders" class="page">
 <div class="card">
  <h2>یادآورهای من 🔔</h2>
  <label>عنوان</label>
  <input id="remTitle" placeholder="مثلاً انجام تکالیف">
  <label>تاریخ و ساعت</label>
  <input id="remDate" type="datetime-local">
  <button class="action" onclick="addReminder()">ثبت یادآور +</button>
  <div id="remindersList"></div>
  <p class="muted">برای اعلان، اجازه مرورگر لازم است و ممکن است هنگام بسته بودن صفحه اجرا نشود.</p>
 </div>
</section>
</main>

<script>
const $=id=>document.getElementById(id);
const names=['شنبه','یکشنبه','دوشنبه','سه‌شنبه','چهارشنبه','پنجشنبه','جمعه'];
let selected=0;
let lessons=JSON.parse(localStorage.getItem('lessons')||'[]');
let reminders=JSON.parse(localStorage.getItem('reminders')||'[]');

function page(id,b){
 document.querySelectorAll('.page').forEach(x=>x.classList.remove('active'));
 $(id).classList.add('active');
 document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));
 b.classList.add('active');
}
function renderDays(){
 $('days').innerHTML=names.map((n,i)=>
 `<button class="day ${i===selected?'active':''}" onclick="choose(${i})">${n}</button>`
 ).join('');
}
function choose(i){selected=i;renderDays();renderLessons()}
function renderLessons(){
 let list=lessons.filter(x=>x.day===selected);
 $('lessons').innerHTML=list.length?list.map(x=>
 `<div class="item"><span>${x.time} · ${safe(x.name)}</span><button class="delete" onclick="removeLesson('${x.id}')">حذف</button></div>`
 ).join(''):'<p class="muted">برای این روز برنامه‌ای ثبت نشده.</p>';
}
function safe(s){
 return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function addLesson(){
 let name=$('lesson').value.trim();
 if(!name)return alert('اسم درس رو بنویس.');
 lessons.push({id:String(Date.now()),day:selected,name,time:$('lessonTime').value});
 localStorage.setItem('lessons',JSON.stringify(lessons));
 $('lesson').value='';renderLessons();renderHome();
}
function removeLesson(id){
 lessons=lessons.filter(x=>x.id!==id);
 localStorage.setItem('lessons',JSON.stringify(lessons));
 renderLessons();renderHome();
}
function renderHome(){
 let today=(new Date().getDay()+6)%7;
 let list=lessons.filter(x=>x.day===today);
 $('today').innerHTML=list.length?list.map(x=>
 `<div class="item">${safe(x.name)} <b>${x.time}</b></div>`
 ).join(''):'هنوز برنامه‌ای نداری.';
}
function addReminder(){
 let title=$('remTitle').value.trim(),date=$('remDate').value;
 if(!title||!date)return alert('عنوان و زمان رو وارد کن.');
 if(new Date(date)<=new Date())return alert('یک زمان آینده انتخاب کن.');
 reminders.push({id:String(Date.now()),title,date,done:false});
 localStorage.setItem('reminders',JSON.stringify(reminders));
 $('remTitle').value='';renderReminders();
 if('Notification'in window&&Notification.permission==='default')Notification.requestPermission();
}
function renderReminders(){
 $('remindersList').innerHTML=reminders.length?reminders.map(x=>
 `<div class="item"><span>${safe(x.title)}<br><small>${new Date(x.date).toLocaleString('fa-IR')}</small></span><button class="delete" onclick="removeReminder('${x.id}')">حذف</button></div>`
 ).join(''):'<p class="muted">هنوز یادآوری‌ای نداری.</p>';
}
function removeReminder(id){
 reminders=reminders.filter(x=>x.id!==id);
 localStorage.setItem('reminders',JSON.stringify(reminders));renderReminders();
}
let left=600,interval=null,end=0;
function showClock(){
 $('clock').textContent=String(Math.floor(left/60)).padStart(2,'0')+':'+String(left%60).padStart(2,'0');
}
function reset(){
 pause();
 left=Math.max(1,Math.min(180,+$('minutes').value||10))*60;
 showClock();$('status').textContent='آماده‌ای؟ ♡';
}
function start(){
 if(interval)return;
 if(left<=0)reset();
 end=Date.now()+left*1000;
 $('status').textContent='زمان تمرکز شروع شد 🌸';
 interval=setInterval(()=>{
  left=Math.max(0,Math.ceil((end-Date.now())/1000));showClock();
  if(left===0){pause();$('status').textContent='آفرین! تموم شد 🌷';alert('زمان تمرکز تموم شد!')}
 },250);
}
function pause(){
 if(interval){clearInterval(interval);interval=null;}
}
$('date').textContent=new Date().toLocaleDateString('fa-IR',{weekday:'long',year:'numeric',month:'long',day:'numeric'});
renderDays();renderLessons();renderHome();renderReminders();reset();
</script>
</body>
</html>
