# hayat-solar-services
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#123b59">
<title>خدمات سولری حیات</title>
<style>
:root{--blue:#123b59;--green:#15966b;--bg:#f3f7fa;--white:#fff}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:#203040;font-family:Tahoma,Arial,sans-serif;line-height:1.8}
header{background:var(--blue);color:white;padding:22px 16px;text-align:center}
header h1{margin:0;font-size:24px}
header p{margin:5px 0 0;color:#d9e9f1}
nav{display:flex;gap:7px;overflow-x:auto;padding:10px;background:white;position:sticky;top:0;z-index:2}
nav button{white-space:nowrap;border:0;background:#eaf1f5;color:var(--blue);padding:9px 13px;border-radius:9px}
main{max-width:760px;margin:auto;padding:15px}
section{display:none;background:white;padding:18px;margin:13px 0;border-radius:14px;box-shadow:0 2px 12px #163b5910}
section.active{display:block}
h2{color:var(--blue);font-size:19px;margin-top:0}
label{display:block;margin-top:12px;font-size:14px}
input,select,textarea{width:100%;padding:12px;border:1px solid #d5e0e7;border-radius:9px;font:inherit;background:white}
textarea{min-height:90px}
.btn{border:0;border-radius:9px;background:var(--green);color:white;padding:12px 17px;font:inherit;margin-top:14px;width:100%}
.secondary{background:var(--blue)}
.service{padding:13px;border:1px solid #e1eaf0;border-radius:10px;margin:10px 0}
.price{color:var(--green);font-weight:bold}
.notice{background:#e9f7f1;padding:12px;border-radius:9px;font-size:13px}
footer{text-align:center;padding:25px;color:#667}
</style>
</head>
<body>
<header>
<h1>☀️ خدمات سولری حیات</h1>
<p>خدمات مطمئن، ارتباط آسان</p>
<p>مشوره، عیب‌یابی، محاسبه و راهنمای نصب سولر</p>
</header>

<nav>
<button onclick="showPage('home')">خانه</button>
<button onclick="showPage('request')">ثبت درخواست</button>
<button onclick="showPage('student')">شاگردی</button>
<button onclick="showPage('calculator')">محاسبه‌گر</button>
<button onclick="showPage('prices')">هزینه‌ها</button>
</nav>

<main>
<section id="home" class="active">
<h2>به خدمات سولری حیات خوش آمدید</h2>
<p>خدمات مشوره و راهنمایی تخنیکی سیستم‌های سولری به‌صورت آنلاین در سراسر افغانستان.</p>
<div class="notice">خدمات ما شامل سیستم‌های سولری خانه و پمپ‌های آب و آبیاری زراعتی است.</div>
<div class="service">☀️ مشوره تخنیکی سولر</div>
<div class="service">🔧 عیب‌یابی سیستم سولری</div>
<div class="service">📐 محاسبه و طراحی سیستم</div>
<div class="service">📱 راهنمای نصب و راه‌اندازی</div>
<button class="btn" onclick="showPage('request')">ثبت درخواست خدمات</button>
</section>

<section id="request">
<h2>ثبت درخواست خدمات</h2>
<form id="requestForm">
<label>نام شما</label><input name="name" required>
<label>شماره تماس یا واتساپ</label><input name="phone" required>
<label>ولایت و محل سکونت</label><input name="location" required>
<label>نوع سیستم</label>
<select name="system"><option>سولر خانه</option><option>پمپ آب و آبیاری زراعتی</option></select>
<label>نوع خدمات</label>
<select name="service"><option>مشوره</option><option>عیب‌یابی</option><option>محاسبه</option><option>راهنمای نصب</option></select>
<label>شرح مشکل یا درخواست</label><textarea name="description" required></textarea>
<label>برند و مدل انورتر (اختیاری)</label><input name="inverter">
<label>قدرت پمپ (اختیاری)</label><input name="pump">
<label>ولتاژ سیستم (اختیاری)</label><input name="voltage">
<label>کد خطا (اختیاری)</label><input name="error">
<button class="btn">ثبت درخواست</button>
</form>
<p id="requestResult" class="notice"></p>
</section>

<section id="student">
<h2>ثبت‌نام شاگردی</h2>
<p>با ما تخنیکر متخصص سولر شوید. آموزش خصوصی به‌صورت آنلاین.</p>
<form id="studentForm">
<label>نام کامل</label><input name="name" required>
<label>شماره تماس یا واتساپ</label><input name="phone" required>
<label>ولایت</label><input name="province" required>
<label>ولسوالی</label><input name="district">
<label>مهارت فعلی شما</label><textarea name="skill"></textarea>
<label>هدف شما از آموزش</label><textarea name="goal" required></textarea>
<button class="btn">ثبت‌نام</button>
</form>
<p id="studentResult" class="notice"></p>
</section>

<section id="calculator">
<h2>محاسبه‌گر ابتدایی سولر</h2>
<p>وسایل برقی مورد نیاز خود را وارد کنید.</p>
<label>مجموع توان وسایل برقی (وات)</label><input id="load" type="number" min="1" placeholder="مثلاً 1000">
<label>ساعات استفاده در شبانه‌روز</label><input id="hours" type="number" min="1" max="24" placeholder="مثلاً 5">
<button class="btn" onclick="calculate()">محاسبه سیستم پیشنهادی</button>
<div id="calcResult" class="notice" style="margin-top:15px"></div>
<p>این محاسبه ابتدایی است؛ طراحی نهایی به بررسی تخنیکی نیاز دارد.</p>
</section>

<section id="prices">
<h2>هزینه خدمات</h2>
<div class="service">مشوره زراعتی: <span class="price">۵۰ افغانی</span></div>
<div class="service">مشوره خانه: <span class="price">۴۰ افغانی</span></div>
<div class="service">عیب‌یابی زراعتی: <span class="price">۱۰۰ افغانی</span></div>
<div class="service">عیب‌یابی خانه: <span class="price">۸۰ افغانی</span></div>
<div class="service">محاسبه زراعتی: <span class="price">۲۰۰ افغانی</span></div>
<div class="service">محاسبه خانه: <span class="price">۱۵۰ افغانی</span></div>
<div class="service">راهنمای نصب زراعتی: <span class="price">۳۰۰ افغانی</span></div>
<div class="service">راهنمای نصب خانه: <span class="price">۲۰۰ افغانی</span></div>
<div class="notice">هزینه برای یک مشکل مشخص یک‌باره است. پیگیری همان مشکل شامل هزینه اضافی نیست. روش پرداخت پس از بررسی درخواست با شما هماهنگ می‌شود.</div>
</section>
</main>

<footer>خدمات سولری حیات | خدمات آنلاین در افغانستان</footer>

<script>
function showPage(id){
document.querySelectorAll('main section').forEach(s=>s.classList.remove('active'));
document.getElementById(id).classList.add('active');
window.scrollTo(0,0);
}
function saveLocal(key,data){
let old=JSON.parse(localStorage.getItem(key)||'[]');
old.push(data);
localStorage.setItem(key,JSON.stringify(old));
}
document.getElementById('requestForm').addEventListener('submit',function(e){
e.preventDefault();
let data=Object.fromEntries(new FormData(this).entries());
data.date=new Date().toISOString();
saveLocal('hayat_requests',data);
document.getElementById('requestResult').textContent='درخواست شما در همین دستگاه ذخیره شد. برای ارسال به مدیر، اتصال سیستم آنلاین در مرحله بعد فعال می‌شود.';
this.reset();
});
document.getElementById('studentForm').addEventListener('submit',function(e){
e.preventDefault();
let data=Object.fromEntries(new FormData(this).entries());
data.date=new Date().toISOString();
saveLocal('hayat_students',data);
document.getElementById('studentResult').textContent='درخواست شاگردی در همین دستگاه ذخیره شد. ارسال آنلاین در مرحله بعد فعال می‌شود.';
this.reset();
});
function calculate(){
let load=Number(document.getElementById('load').value);
let hours=Number(document.getElementById('hours').value);
if(load<=0||hours<=0||hours>24){document.getElementById('calcResult').textContent='لطفاً ارقام معتبر وارد کنید.';return;}
let daily=load*hours;
let panel=Math.ceil(daily/4/0.75/550)*550;
let inverter=Math.ceil(load*1.3/500)*500;
let battery=Math.ceil(daily/0.8/0.9/100)*100;
document.getElementById('calcResult').innerHTML='مصرف روزانه: '+daily+' وات‌ساعت<br>ظرفیت تقریبی پنل: '+panel+' وات<br>ظرفیت پیشنهادی انورتر: '+inverter+' وات<br>ظرفیت اسمی تقریبی بیطری: '+battery+' وات‌ساعت';
}
</script>
</body>
</html>
