# کد ۲ — قالبِ چهار صفحه

`home.tpl` · `it.tpl` · `fin.tpl` · `admin.tpl` — هر کدام با `{{PART:...}}`هایش.

> بخشی از پشتیبانِ کاملِ کد. کامیت `35f0fa4`.

4 فایل · 17٬520 خط


## فهرست

- [`public/_t/admin.tpl`](#publictadmintpl)
- [`public/_t/fin.tpl`](#publictfintpl)
- [`public/_t/home.tpl`](#publicthometpl)
- [`public/_t/it.tpl`](#publictittpl)

---


<a id="publictadmintpl"></a>
## `public/_t/admin.tpl`

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="noindex, nofollow">
<link rel="icon" type="image/png" sizes="64x64" href="/favicon-sl.4.png">
<link rel="apple-touch-icon" href="/app-icon-apple.2.png">
<!-- مانیفستِ سایت از اول «start_url: /login» داشت — یعنی برای همین پنل
     ساخته شده بود — ولی هیچ صفحه‌ای لینکش نمی‌کرد، پس پنل روی گوشی نصب
     نمی‌شد. هر دو کارتابل این خط را داشتند؛ فقط پنل جا مانده بود. -->
<link rel="manifest" href="/app.webmanifest">
<!-- رنگِ نوارِ بالای مرورگر، جدا برای روز و شب. یک مقدارِ ثابت در تمِ
     شب یک نوارِ روشن بالای صفحهٔ تیره می‌گذاشت. -->
<meta name="theme-color" content="#EDF1F6" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#0B141D" media="(prefers-color-scheme: dark)">
<script>
try{ if(localStorage.getItem("admin-planer:theme") === "dark")
  document.documentElement.setAttribute("data-theme","dark"); }catch(e){}
</script>
<title>پنل کارتابل‌ها</title>
<style>
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:400;font-display:swap;
  src:url(/f/Vazirmatn-Regular.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:500;font-display:swap;
  src:url(/f/Vazirmatn-Medium.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:600;font-display:swap;
  src:url(/f/Vazirmatn-SemiBold.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:700;font-display:swap;
  src:url(/f/Vazirmatn-Bold.2.woff2) format("woff2")}
</style>
<style>
/* ==========================================================================
   پنل کارتابل‌ها — شیوه‌نامه
   رنگ‌ها همان لهجهٔ کارتابل‌هاست تا وقتی بینشان جابه‌جا می‌شوید حس
   دو برنامهٔ جدا ندهد. تم شب رنگِ وارونه نیست؛ مقدارهای خودش را دارد.
   ========================================================================== */
:root{
  --paper:#EDF1F6; --paper-2:#F7F9FB;
  /* «ink-faint» پیش از این #8697A8 بود و روی سفید نسبتِ ۲٫۹۳ می‌داد —
     زیرِ ۴٫۵ که برای متنِ ریز لازم است. اندازه‌گیری ۶۲ متن را زیرِ حد
     نشان داد و بیشترشان از همین یک توکن می‌آمدند: زیرنویسِ نشانی،
     برچسبِ کاشی‌ها، و هر «—»ی که جای دادهٔ خالی نشسته.

     #64748B نسبتِ ۴٫۷۶ می‌دهد و هنوز از ink-soft (۷٫۴) روشن‌تر است،
     پس سلسله‌مراتب سرِ جایش می‌ماند. */
  --ink:#0B2545; --ink-soft:#43586D; --ink-faint:#64748B;
  /* رنگِ هویت از خودِ لوگو می‌آید: آبیِ SLTech. «btn» جدا از «brass»
     است چون متنِ دکمه سفید است و در تمِ شب یک آبیِ روشن، متنِ سفید را
     ناخوانا می‌کرد — این‌طور هم لینک خوانا می‌ماند هم دکمه. */
  --brass:#1A4FA3; --brass-deep:#123E80; --brass-bg:#E4EAF7; --brass-ink:#14458F;
  --btn:#1A4FA3; --btn-deep:#123E80;
  --green:#2F6B4F; --green-bg:#E4EFE8; --green-ink:#2F6B4F;
  --amber:#B5791B; --amber-bg:#FAF0DD; --amber-ink:#8E5E12;
  --red:#A6222B;   --red-bg:#F7E2E3;   --red-ink:#8E1D25;
  --purple:#5B3E8C;--purple-bg:#EBE5F3;--purple-ink:#5B3E8C;
  --line:#DCE3EA; --line-soft:#E9EEF3; --white:#FFFFFF;
  --font:'Vazirmatn', Tahoma, 'Segoe UI', Arial, sans-serif;
  /* تقویمِ شمسی همان پارهٔ کارتابل‌هاست و با این دو نام کار می‌کند */
  --card-border:var(--line); --font-body:var(--font);
  --r-lg:18px; --r:13px; --r-sm:9px;
  --sh-1:0 1px 2px rgba(11,37,69,.04), 0 2px 8px rgba(11,37,69,.05);
  --sh-2:0 2px 6px rgba(11,37,69,.06), 0 12px 32px rgba(11,37,69,.09);
  --sh-3:0 8px 24px rgba(11,37,69,.12), 0 32px 64px rgba(11,37,69,.16);
  --glow:0 0 0 3px rgba(26,79,163,.18);
  /* رنگِ هویتِ سه نوع کارتابل. این سه با سنجهٔ کوررنگی بررسی شده‌اند:
     نزدیک‌ترین جفتشان در دید عادی ΔE ۱۹٫۶ و در پروتان ۱۲٫۸ فاصله دارد.
     جای ثابتی دارند و هیچ‌وقت چرخانده نمی‌شوند.

     فام دست نخورده و فقط روشنی کم شده: چیپِ «مدیر IT» روی زمینهٔ
     خودش نسبتِ ۳٫۴۶ می‌داد و «مالی» ۳٫۲۵ — هر دو زیرِ ۴٫۵ که برای
     متنِ ده‌پیکسلی لازم است. حالا ۴٫۸۴ و ۵٫۲۳. چون فام عوض نشده،
     همان فاصلهٔ کوررنگی سرِ جایش است. */
  --s-it:#0A7570; --s-fin:#8A5A12; --s-gen:#6E45B0;
  --s-it-bg:#E2F3F2; --s-fin-bg:#FAF0DD; --s-gen-bg:#EDE7F6;
  --bar:#0A8F88; --bar-soft:#E2F3F2;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --paper:#0B141D; --paper-2:#101C27;
    --ink:#E7EEF4; --ink-soft:#AAB9C7; --ink-faint:#78899A;
    --brass:#6AA3FF; --brass-deep:#4C88EE; --brass-bg:#11213C; --brass-ink:#9BC4FF;
  --btn:#2A5FBF; --btn-deep:#1D4794;
    --green:#5FB07E; --green-bg:#15301F; --green-ink:#7CC698;
    --amber:#DFA94F; --amber-bg:#382B11; --amber-ink:#EBBE72;
    --red:#E8737C;   --red-bg:#391A1D;   --red-ink:#F09099;
    --purple:#A88FD8;--purple-bg:#221A33;--purple-ink:#BCA8E4;
    --line:#1F2C38; --line-soft:#182430; --white:#121E29;
    --sh-1:0 1px 2px rgba(0,0,0,.3), 0 2px 8px rgba(0,0,0,.26);
    --sh-2:0 2px 6px rgba(0,0,0,.32), 0 12px 32px rgba(0,0,0,.36);
    --sh-3:0 8px 24px rgba(0,0,0,.45), 0 32px 64px rgba(0,0,0,.5);
    --glow:0 0 0 3px rgba(106,163,255,.22);
    /* گامِ شب از همان رنگ‌ها، ولی دوباره سنجیده — نه وارونهٔ خودکارِ روز */
    --s-it:#1FA298; --s-fin:#B8862C; --s-gen:#8B73C8;
    --s-it-bg:#10302E; --s-fin-bg:#382B11; --s-gen-bg:#221A33;
    --bar:#3FB6AE; --bar-soft:#12312F;
  }
}
:root[data-theme="dark"]{
  --paper:#0B141D; --paper-2:#101C27;
  --ink:#E7EEF4; --ink-soft:#AAB9C7; --ink-faint:#78899A;
  --brass:#3FB6AE; --brass-deep:#2E958F; --brass-bg:#10302E; --brass-ink:#5CCCC4;
  --green:#5FB07E; --green-bg:#15301F; --green-ink:#7CC698;
  --amber:#DFA94F; --amber-bg:#382B11; --amber-ink:#EBBE72;
  --red:#E8737C;   --red-bg:#391A1D;   --red-ink:#F09099;
  --purple:#A88FD8;--purple-bg:#221A33;--purple-ink:#BCA8E4;
  --line:#1F2C38; --line-soft:#182430; --white:#121E29;
  --sh-1:0 1px 2px rgba(0,0,0,.3), 0 2px 8px rgba(0,0,0,.26);
  --sh-2:0 2px 6px rgba(0,0,0,.32), 0 12px 32px rgba(0,0,0,.36);
  --sh-3:0 8px 24px rgba(0,0,0,.45), 0 32px 64px rgba(0,0,0,.5);
  --glow:0 0 0 3px rgba(63,182,174,.2);
  /* گامِ شب از همان رنگ‌ها، ولی دوباره سنجیده — نه وارونهٔ خودکارِ روز */
  --s-it:#1FA298; --s-fin:#B8862C; --s-gen:#8B73C8;
  --s-it-bg:#10302E; --s-fin-bg:#382B11; --s-gen-bg:#221A33;
  --bar:#3FB6AE; --bar-soft:#12312F;
}

*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  font-family:var(--font); font-size:13.5px; line-height:1.75;
  color:var(--ink);
  background:
    radial-gradient(900px 420px at 100% -8%, rgba(26,79,163,.07), transparent 62%),
    radial-gradient(760px 380px at -8% 4%, rgba(91,62,140,.06), transparent 58%),
    var(--paper);
  background-attachment:fixed;
  min-height:100vh; -webkit-font-smoothing:antialiased;
}
::selection{ background:var(--brass); color:#fff; }
h1,h2,h3,h4{ font-weight:700; letter-spacing:-.01em; }
a{ color:var(--brass-ink); }

/* ---------- قفل ورود ---------- */
#gate{ position:fixed; inset:0; z-index:90; display:flex; align-items:center;
  justify-content:center; padding:20px;
  background:
    radial-gradient(700px 360px at 50% -10%, rgba(26,79,163,.10), transparent 60%),
    var(--paper); }
#gate[hidden]{ display:none; }
.gate-card{ background:var(--white); border:1px solid var(--line);
  border-radius:var(--r-lg); box-shadow:var(--sh-2); padding:34px 28px 28px;
  width:100%; max-width:390px; text-align:center;
  animation:rise .4s cubic-bezier(.2,.8,.3,1); }
@keyframes rise{ from{ opacity:0; transform:translateY(10px); } to{ opacity:1; transform:none; } }
/* نشانِ SLTech — همان لوگوی برند، گِرد بریده تا در کنارِ متن جا بیفتد. */
.gate-mark{ display:block; width:68px; height:68px; margin:0 auto 10px;
  border-radius:50%; }
/* «SLTech» به‌جای تصویر، متن است: در هر اندازه‌ای تیز می‌ماند و
   روی کارتِ سفید هم مثل تصویرِ پس‌زمینه‌دار یک مستطیلِ تیره نمی‌سازد. */
.brandword{ font-family:system-ui, -apple-system, "Segoe UI", Arial, sans-serif;
  font-size:19px; font-weight:600; letter-spacing:.14em; margin:0 0 14px;
  background:linear-gradient(180deg, var(--ink) 0%, var(--ink-soft) 100%);
  -webkit-background-clip:text; background-clip:text; color:transparent;
  -webkit-text-fill-color:transparent; }
@supports not (background-clip: text){ .brandword{ color:var(--ink); -webkit-text-fill-color:currentColor; } }

.gate-card h1{ font-size:17.5px; margin:0 0 7px; }
.gate-card p{ font-size:12.5px; color:var(--ink-soft); line-height:2.05; margin:0 0 18px; }
.gate-card input{ width:100%; padding:12px 13px; margin-bottom:9px;
  border:1px solid var(--line); border-radius:var(--r);
  font-family:var(--font); font-size:13.5px;
  background:var(--paper-2); color:var(--ink); transition:border-color .15s, box-shadow .15s; }
.gate-card input::placeholder{ color:var(--ink-faint); }
.gate-card input:focus{ outline:none; border-color:var(--brass);
  background:var(--white); box-shadow:var(--glow); }
.gate-card button[type="submit"]{ width:100%; padding:12px; border:0; border-radius:var(--r);
  background:linear-gradient(145deg, var(--btn), var(--btn-deep)); color:#fff;
  font-family:var(--font); font-size:14px; font-weight:700; cursor:pointer;
  box-shadow:0 4px 12px rgba(18,62,128,.28); transition:transform .12s, box-shadow .15s; }
.gate-card button[type="submit"]:hover{ transform:translateY(-1px);
  box-shadow:0 6px 18px rgba(18,62,128,.34); }
.gate-card button[type="submit"]:disabled{ opacity:.6; cursor:default; transform:none; }
.gate-err{ color:var(--red-ink); font-size:12.5px; min-height:20px; margin-top:9px; }
.gate-note{ color:var(--ink-soft); font-size:12.5px; margin-top:8px; line-height:2; }
.gate-forgot{ display:block; margin:10px auto 0; background:none; border:0; padding:4px;
  color:var(--ink-faint); font:inherit; font-size:12px; cursor:pointer;
  text-decoration:underline; text-underline-offset:3px; }
.gate-forgot:hover{ color:var(--brass); }
.gate-forgot:disabled{ cursor:default; opacity:.6; text-decoration:none; }

/* ---------- چارچوب ---------- */
/* یک متغیّر برای حاشیهٔ کناری، چون نوارِ چسبان با حاشیهٔ منفی از آن
   بیرون می‌زند: اگر دو عدد از هم بیفتند، روی موبایل نوارِ افقی می‌آید. */
:root{ --gut:18px; }
@media (max-width:560px){ :root{ --gut:14px; } }
.wrap{ max-width:1160px; margin:0 auto; padding:0 var(--gut) 70px; }

/* سربالا می‌چسبد تا «خروج» و تمِ شب همیشه دمِ دست باشد، و پشتش مات
   می‌شود تا کارت‌ها از زیرش رد شوند بی‌آنکه متن را شلوغ کنند. */
/* سربرگ پیش از این یک نوارِ سفیدِ باریک بود و بالای صفحه هیچ وزنی
   نداشت. حالا رنگِ هویت را خودش دارد: یک لایهٔ خیلی کم‌رنگِ آبی که
   از لبهٔ شروع می‌آید و محو می‌شود، با یک خطِ نازکِ هم‌رنگ زیرش به
   جای خطِ خاکستری. متن و دکمه‌ها دست‌نخورده‌اند، پس کنتراست هم
   همان است. */
.topbar{ position:sticky; top:0; z-index:40;
  margin:0 calc(-1 * var(--gut)) 18px;
  padding:14px var(--gut); border-bottom:1px solid transparent;
  background:
    linear-gradient(to left,
      color-mix(in srgb, var(--brass) 11%, transparent),
      color-mix(in srgb, var(--purple) 7%, transparent) 46%,
      transparent 82%),
    color-mix(in srgb, var(--paper) 86%, transparent);
  backdrop-filter:blur(10px) saturate(1.4); }
.topbar::after{ content:""; position:absolute; inset:auto 0 0 0; height:1px;
  background:linear-gradient(to left,
    color-mix(in srgb, var(--brass) 42%, transparent),
    var(--line) 55%, transparent); }
@supports not (backdrop-filter: blur(1px)){
  .topbar{ background:var(--paper); }
}
.top{ display:flex; align-items:center; gap:13px;
  max-width:1270px; margin:0 auto; }
.mark{ width:42px; height:42px; flex:none; display:block; border-radius:50%;
  box-shadow:0 3px 10px rgba(18,46,110,.28); }
.top .titles{ flex:1; min-width:0; }
.top h1{ font-size:19px; margin:0; }
.top .sub2{ font-size:11.5px; color:var(--ink-faint); margin:1px 0 0; }
.icon-btn{ width:36px; height:36px; flex:none; display:flex; align-items:center;
  justify-content:center; border:1px solid var(--line); background:var(--white);
  color:var(--ink-soft); border-radius:11px; cursor:pointer; font-size:14px;
  transition:border-color .15s, color .15s, transform .12s; }
.icon-btn:hover{ border-color:var(--brass); color:var(--brass-ink); transform:translateY(-1px); }

/* ---------- زنگوله ---------- */
.bell-wrap{ position:relative; flex:none; }
.bell-btn{ position:relative; }
.bell-dot{
  position:absolute; top:-5px; inset-inline-end:-5px; min-width:17px; height:17px;
  padding:0 4px; border-radius:9px; background:var(--red,#A6222B); color:#fff;
  font-size:10.5px; font-weight:700; line-height:17px; text-align:center;
  box-shadow:0 0 0 2px var(--paper);
}
.bell-pop{
  position:absolute; top:calc(100% + 9px); inset-inline-end:0; z-index:60;
  width:min(360px, calc(100vw - 32px));
  background:var(--white); border:1px solid var(--line); border-radius:14px;
  box-shadow:0 18px 44px rgba(10,22,48,.22); overflow:hidden;
}
.bell-head{
  display:flex; align-items:center; justify-content:space-between;
  padding:11px 14px; border-bottom:1px solid var(--line); font-size:13px;
}
.bell-x{ border:0; background:none; cursor:pointer; color:var(--ink-faint); font-size:13px; }
.bell-x:hover{ color:var(--ink); }
.bell-list{ max-height:min(52vh, 340px); overflow-y:auto; }
/* کادرِ هر خبر کوچک است و متنش دو خط بیشتر نمی‌شود: فهرستی که هر
   خبرش چهار خط بود، با سه خبر تمامِ صفحه را می‌گرفت. */
.bell-item{
  display:flex; align-items:center; gap:8px; padding:7px 11px;
  border-bottom:1px solid var(--line-soft, var(--line));
  border-inline-start:3px solid transparent;
}
.bell-item:last-child{ border-bottom:0; }
.bell-item .bi{ font-size:14px; line-height:1.4; flex:none; }
.bell-item .bt{ min-width:0; flex:1; }
.bell-item b{ font-size:12px; display:block; line-height:1.5;
  white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.bell-item p{ margin:1px 0 0; font-size:11px; line-height:1.6; color:var(--ink-soft);
  overflow-wrap:anywhere;
  display:-webkit-box; -webkit-line-clamp:2; -webkit-box-orient:vertical; overflow:hidden; }
.bell-item .bar{ flex:none; font-size:15px; line-height:1; color:var(--brass); }
.bell-item.b-bad{ border-inline-start-color:var(--red,#A6222B); }
.bell-item.b-warn{ border-inline-start-color:var(--amber,#B4801F); }
.bell-item.b-ok{ border-inline-start-color:var(--green,#2C7A4B); }
.bell-item.b-info{ border-inline-start-color:var(--line); }
.bell-empty{ padding:22px 14px; text-align:center; font-size:12px; color:var(--ink-faint); }
/* خبرِ دیده‌شده پاک نمی‌شود، کم‌رنگ می‌شود: شاید فردا بخواهی دوباره بخوانی‌اش. */
.bell-item.b-seen{ opacity:.52; }
.bell-foot{ padding:9px 11px; border-top:1px solid var(--line); display:flex; }
.bell-foot button{
  border:1px solid var(--line); background:var(--paper-2); color:var(--ink);
  border-radius:9px; padding:6px 12px; font-family:inherit; font-size:11.5px; cursor:pointer;
}
.bell-foot button:hover{ border-color:var(--brass); }
.bell-foot button[disabled]{ opacity:.5; cursor:default; }
/* روی گوشی، کشویی باید به خودِ نوار بچسبد نه به دکمهٔ زنگوله.
   زنگوله وسطِ نوار است و پنجره از فاصله‌اش تا هر لبه پهن‌تر؛ پس به
   هر طرف که بچسبد از صفحه بیرون می‌زند. در ۴۱۲ پیکسل ۸۱ پیکسل بیرون
   بود و اولِ هر سطر بریده می‌شد — و در ۳۶۰ پیکسل خودِ صفحه هم افقی
   می‌لغزید.

   «position:static» روی پوشش یعنی مرجعِ جایگاه می‌شود .topbar، که
   خودش چسبان است و تمامِ عرضِ صفحه را می‌گیرد. پس inset-inline:12px
   از دو لبهٔ صفحه فاصله می‌گیرد و top:calc(100%+8px) زیرِ نوار
   می‌نشیند — هر ارتفاعی که نوار داشته باشد. زنگولهٔ خودِ کارتابل
   همین کار را با عددِ ثابتِ 64px می‌کند؛ این‌جا نوار ۸۰ پیکسل است،
   پس عددِ ثابت غلط می‌شد. */
@media (max-width:760px){
  .bell-wrap{ position:static; }
  .bell-pop{ top:calc(100% + 8px); inset-inline:12px; width:auto; }
}
/* هر خبر زدنی است — دستِ‌کم برای «خواندم» */
.bell-item{ cursor:pointer; }
.bell-item:hover{ background:var(--paper-2, rgba(0,0,0,.03)); }
.bell-item:focus-visible{ outline:2px solid var(--brass); outline-offset:-2px; }
/* و جایی که رفتیم، یک چشمک می‌زند تا پیدا باشد */
@keyframes bellFlash{
  0%, 100%{ box-shadow:0 0 0 0 transparent; }
  25%, 65%{ box-shadow:0 0 0 3px color-mix(in srgb, var(--brass) 55%, transparent); }
}
.bell-flash{ animation:bellFlash 2.2s ease; border-radius:10px; }
@media (prefers-reduced-motion:reduce){
  .bell-flash{ animation:none; outline:2px solid var(--brass); }
}
/* نشانِ نخوانده روی سربرگِ «پیام‌ها» */
.tabs button{ position:relative; }
.tabs button .tab-n{
  display:inline-block; min-width:17px; margin-inline-start:6px; padding:0 4px;
  border-radius:9px; background:var(--red,#A6222B); color:#fff;
  font-size:10.5px; line-height:17px; text-align:center; font-weight:700;
}

/* ---------- نوار آمار ---------- */
/* کاشی‌ها کش نمی‌آیند. با «1fr» چهار کاشی تمامِ عرضِ صفحه را پر
   می‌کردند — یعنی روی نمایشگرِ پهن هر کاشی پانصد پیکسل می‌شد برای
   محتوایی که صد پیکسل است، و دوسومش خالی می‌ماند. سقفِ ۲۴۰ پیکسل
   یعنی کاشی به اندازهٔ حرفش جا می‌گیرد و بقیهٔ عرض برای چیزی می‌ماند
   که واقعاً به آن احتیاج دارد. */
/* با آمدنِ نوارِ کناری، ستونِ محتوا دیگر هزار و دویست پیکسل نیست؛
   چهار کاشیِ کشیده در آن حدودِ دویست‌وچهل پیکسل درمی‌آیند — همان
   اندازه‌ای که سقفِ قبلی دستی تحمیل می‌کرد. پس سقف برداشته شد و
   کاشی‌ها ردیف را پر می‌کنند، بی‌آنکه جای خالیِ بدریخت بماند. */
.stats{ display:grid; gap:11px; margin-bottom:18px;
  grid-template-columns:repeat(auto-fit, minmax(150px,1fr));
  justify-content:start; }
/* روی صفحهٔ باریک همان کشِ قبلی درست است: آن‌جا عرضِ اضافه‌ای نیست
   که هدر برود، و کاشیِ ۲۴۰ پیکسلی کنارِ لبه بدریخت می‌افتد. */
@media (max-width:760px){
  .stats{ grid-template-columns:repeat(auto-fit, minmax(150px,1fr)); }
}
.stat{ position:relative; display:flex; align-items:center; gap:13px;
  background:var(--white); border:1px solid var(--line); border-radius:var(--r);
  padding:15px 17px; box-shadow:var(--sh-1); overflow:hidden;
  transition:box-shadow .2s, transform .15s, border-color .2s; }
.stat:hover{ box-shadow:var(--sh-2); transform:translateY(-2px);
  border-color:color-mix(in srgb, var(--sc, var(--brass)) 45%, var(--line)); }
/* همان نوارِ کارتابل، نه یک نوارِ دیگر: سه پیکسل، بالای کارت، تمامِ
   عرض، و گرادیان «to left» چون صفحه راست‌به‌چپ است و نوار باید از
   لبهٔ شروع بیاید. پیش از این پنل نوارِ عمودیِ چهارپیکسلیِ کنارِ کارت
   داشت — یعنی دو زبان برای یک چیز، و پنل از کارتابل عقب به نظر
   می‌آمد. */
.stat::before{ content:""; position:absolute;
  top:0; right:0; left:0; bottom:auto; width:auto; height:3px;
  background:linear-gradient(to left,
    var(--sc, var(--brass)),
    color-mix(in srgb, var(--sc, var(--brass)) 30%, transparent) 78%,
    transparent); }
/* هالهٔ خیلی کم‌رنگِ هم‌رنگِ کارت، پشتِ عدد — کارت را از یک کادرِ
   سفیدِ ساده درمی‌آورد بی‌آنکه متن را کم‌سو کند. */
.stat::after{ content:""; position:absolute; inset-block-start:-34px; inset-inline-start:-30px;
  width:120px; height:120px; border-radius:50%; pointer-events:none;
  background:radial-gradient(circle, color-mix(in srgb, var(--sc, var(--brass)) 13%, transparent), transparent 68%); }
.stat .si, .stat .sv{ position:relative; }
.stat .si{ width:40px; height:40px; flex:none; border-radius:13px; font-size:17px;
  display:flex; align-items:center; justify-content:center;
  /* نشانه SVG است و رنگش را از همین‌جا می‌گیرد */
  color:var(--sc, var(--brass));
  background:var(--sbg, var(--brass-bg));
  box-shadow:inset 0 0 0 1px color-mix(in srgb, var(--sc, var(--brass)) 22%, transparent); }
.stat .sv{ min-width:0; }
.stat .n{ font-size:25px; font-weight:800; line-height:1.2; letter-spacing:-.02em;
  font-variant-numeric:tabular-nums; }
.stat .l{ font-size:11.5px; color:var(--ink-faint); line-height:1.7; }
.stat.s-all .n{ color:var(--brass-ink, var(--ink)); }
.stat.s-all{ --sc:var(--brass); --sbg:var(--brass-bg); }
.stat.s-on{ --sc:var(--green); --sbg:var(--green-bg); }
.stat.s-on .n{ color:var(--green-ink); }
.stat.s-off{ --sc:var(--amber); --sbg:var(--amber-bg); }
.stat.s-off .n{ color:var(--amber-ink); }
.stat.s-key{ --sc:var(--purple); --sbg:var(--purple-bg); }
.stat.s-key .n{ font-size:14px; line-height:1.9; }

/* ---------- سربرگ‌ها: نوارِ کناری ---------- */
/* دوازده سربرگ در یک ردیفِ افقی روی صفحهٔ معمولی سه خط می‌شد و
   یک‌سومِ بالای پنل را می‌خورد؛ روی موبایل هم همان سه خط. حالا روی
   صفحهٔ پهن یک نوارِ ایستادهٔ چسبان کنارِ راست است — جایِ همیشگیِ
   منو در راست‌به‌چپ — و همیشه دمِ دست می‌ماند بی‌آنکه با صفحه پایین
   برود. روی صفحهٔ باریک همان ردیفِ افقی است، ولی یک‌خطی و کشویی،
   نه سه‌خطی. ساختارِ HTML دست‌نخورده است: همان دکمه‌ها با همان
   data-tab، پس هر چه به آن‌ها وصل بود سرِ جایش است. */
.tabs{ display:flex; gap:3px; margin:0 auto 18px;
  background:var(--white); border:1px solid var(--line); border-radius:15px;
  padding:6px; box-shadow:var(--sh-1); max-width:100%; }
.tabs button{ display:flex; align-items:center; gap:9px; position:relative;
  padding:9px 12px; border:0; background:transparent; color:var(--ink-soft);
  border-radius:11px; font-family:var(--font); font-size:12.5px; font-weight:500;
  cursor:pointer; transition:background .15s, color .15s; white-space:nowrap; }
.tabs button .st-ic{ width:17px; height:17px; flex:none; opacity:.78; }
.tabs button .tl{ min-width:0; }
.tabs button:hover{ color:var(--ink); background:var(--paper-2); }
.tabs button:hover .st-ic{ opacity:1; }
.tabs button.active{ background:linear-gradient(145deg, var(--btn, var(--brass)), var(--btn-deep, var(--brass)));
  color:#fff; font-weight:700; box-shadow:0 3px 11px rgba(18,62,128,.34); }
.tabs button.active .st-ic{ opacity:1; }
/* نشانِ نخوانده همیشه به لبهٔ پایانیِ دکمه می‌چسبد، نه چسبیده به متن */
.tabs button .tab-n{ margin-inline-start:auto; }

/* صفحهٔ پهن: دو ستون، نوار کنارِ راست و چسبان. */
@media (min-width:1000px){
  .wrap{ max-width:1270px; display:grid; align-items:start;
    grid-template-columns:230px minmax(0,1fr); column-gap:20px; }
  /* هر چیزِ دیگری که داخلِ wrap است در ستونِ محتوا می‌نشیند. */
  .wrap > *{ grid-column:2; min-width:0; }
  .topbar{ grid-column:1 / -1; }
  /* ردیفِ ۲ تا آخر: ستونِ محتوا هر چند بخش داشته باشد، نوار کنارش
     کشیده می‌شود. «span 60» چون ردیف‌ها ضمنی‌اند و 1-/ به انتهای
     شبکهٔ صریح می‌رسد، نه به انتهای صفحه. */
  .tabs{ grid-column:1; grid-row:2 / span 60; flex-direction:column;
    position:sticky; top:84px; margin:0; width:100%;
    max-height:calc(100vh - 104px); overflow-y:auto; }
  .tabs button{ width:100%; text-align:start; }
}
/* صفحهٔ باریک: ردیفِ شکسته، نه نوارِ کشویی. نوارِ کشویی امتحان شد و
   پس زده شد: روی ۳۶۰ پیکسل هشت سربرگ از دوازده‌تا بیرونِ قاب می‌افتاد
   و هیچ نشانه‌ای هم نداشت که آن‌جا چیزی هست — یعنی منو روی موبایل
   نصفه می‌شد. شکسته‌شدن همهٔ دوازده‌تا را نشان می‌دهد. برای اینکه
   جای کمتری بگیرد، این‌جا نشانه‌ها کوچک‌تر و فاصله‌ها تنگ‌ترند. */
@media (max-width:999px){
  .tabs{ flex-direction:row; flex-wrap:wrap; justify-content:center;
    width:fit-content; margin:0 auto 18px; }
  .tabs button{ gap:6px; padding:7px 11px; font-size:12px; }
  .tabs button .st-ic{ width:15px; height:15px; }
}

/* ---------- پنل ---------- */
.panel{ background:var(--white); border:1px solid var(--line); border-radius:var(--r-lg);
  box-shadow:var(--sh-1); padding:20px; margin-bottom:14px; }
.panel h2{ font-size:15px; margin:0 0 5px; display:flex; align-items:center; gap:7px; }
.panel .sub{ font-size:12px; color:var(--ink-soft); line-height:2; margin:0 0 16px; }

/* ---------- دکمه‌ها ---------- */
.btn{ padding:8px 14px; border:1px solid var(--line); background:var(--white);
  color:var(--ink-soft); border-radius:var(--r-sm); font-family:var(--font);
  font-size:12.5px; font-weight:500; cursor:pointer;
  transition:border-color .15s, color .15s, background .15s, transform .12s; }
.btn:hover{ border-color:var(--brass); color:var(--brass-ink); transform:translateY(-1px); }
.btn:active{ transform:none; }
.btn-main{ background:linear-gradient(145deg, var(--btn), var(--btn-deep));
  border-color:transparent; color:#fff; font-weight:700;
  box-shadow:0 3px 10px rgba(18,62,128,.26); }
.btn-main:hover{ color:#fff; border-color:transparent;
  box-shadow:0 5px 14px rgba(18,62,128,.32); }
.btn-danger{ color:var(--red-ink); border-color:var(--red-bg); background:var(--red-bg); }
.btn-danger:hover{ background:var(--red); color:#fff; border-color:var(--red); }
.btn-off{ color:var(--amber-ink); border-color:var(--amber-bg); background:var(--amber-bg); }
.btn-off:hover{ background:var(--amber); color:#fff; border-color:var(--amber); }
.btn-on{ color:var(--green-ink); border-color:var(--green-bg); background:var(--green-bg); }
.btn-on:hover{ background:var(--green); color:#fff; border-color:var(--green); }
.btn:disabled{ opacity:.5; cursor:default; transform:none; }

/* ---------- کادرها ---------- */
.row{ display:flex; gap:12px; flex-wrap:wrap; align-items:flex-end; }
.fld{ display:flex; flex-direction:column; gap:6px; min-width:150px; flex:1; }
/* بدونِ این، صفتِ hidden روی .fld بی‌اثر است: display:flex بر
   display:none ِ مرورگر می‌چربد و کادر پنهان‌شده همچنان دیده می‌شود. */
/* فرم‌های پنل با قلمِ خودِ صفحه.

   مرورگر برای select و input و textarea قلمِ خودش را می‌گذارد، نه
   قلمِ صفحه را — و آن قلم برای فارسی Arial بود. نتیجه‌اش در فرمِ
   «اشتراکِ بخش» دیده می‌شد: برچسب‌ها وزیرمتن و کادرها ارییل، با
   کشیدگی و فاصله‌گذاریِ متفاوت در یک ردیف.

   این یک قاعده همهٔ فرم‌های پنل را درست می‌کند، نه فقط آن یکی. */
select, option, optgroup, input, textarea, button{ font-family:var(--font); }

.fld[hidden]{ display:none; }
.fld label{ font-size:11.5px; color:var(--ink-soft); font-weight:500; }
.fld input, .fld select{ padding:10px 11px; border:1px solid var(--line);
  border-radius:var(--r-sm); font-family:var(--font); font-size:13px;
  background:var(--paper-2); color:var(--ink);
  transition:border-color .15s, box-shadow .15s, background .15s; }
.fld input::placeholder{ color:var(--ink-faint); }
.fld input:focus, .fld select:focus{ outline:none; border-color:var(--brass);
  background:var(--white); box-shadow:var(--glow); }
.hint{ font-size:11.5px; color:var(--ink-faint); line-height:2; margin-top:8px; }
.hint2{ font-size:11px; color:var(--ink-faint); font-weight:400; }
/* ---------- جدولِ کدهای تخفیف ---------- */
.cptab{ width:100%; border-collapse:collapse; font-size:13px; }
.cptab th{ text-align:start; font-weight:600; color:var(--ink-soft); font-size:11.5px;
  padding:6px 8px; border-bottom:1px solid var(--line); }
.cptab td{ padding:8px; border-bottom:1px solid var(--line-soft); color:var(--ink); }
.cptab tr:last-child td{ border-bottom:0; }
.cptab tr.cpdead td{ color:var(--ink-faint); text-decoration:line-through; }
.cptab tr.cpdead td:last-child{ text-decoration:none; }
/* ---------- سفارش‌ها ---------- */
.ordrow{ border:1px solid var(--line); border-radius:var(--r); padding:14px 16px;
  margin-bottom:11px; background:var(--white); }
.ohead{ display:flex; align-items:center; gap:10px; flex-wrap:wrap; margin-bottom:10px; }
.ono{ font-weight:700; font-size:15px; letter-spacing:.05em; color:var(--brass-ink); }
.ordrow .acts{ display:flex; gap:8px; flex-wrap:wrap; margin-top:11px; }
.pill-fin{ background:var(--s-fin-bg); color:var(--s-fin); }
.pill-it{ background:var(--s-it-bg); color:var(--s-it); }
/* ---------- گفتگوهای پشتیبانی ---------- */
.thread{ border:1px solid var(--line); border-radius:var(--r); margin-bottom:12px;
  overflow:hidden; background:var(--paper-2); }
.thead{ display:flex; align-items:center; gap:9px; flex-wrap:wrap;
  padding:10px 13px; background:var(--white); border-bottom:1px solid var(--line-soft);
  font-size:13px; }
.mbody{ padding:11px 13px; display:flex; flex-direction:column; gap:7px;
  max-height:280px; overflow:auto; }
.mline{ display:flex; gap:9px; align-items:baseline; font-size:13px; line-height:1.9; }
.mline .mt{ font-size:10.5px; color:var(--ink-faint); white-space:nowrap; flex:none; }
.mline .mx{ padding:6px 11px; border-radius:var(--r-sm); }
.mline.in .mx{ background:var(--white); border:1px solid var(--line); }
.mline.out{ flex-direction:row-reverse; }
.mline.out .mx{ background:var(--brass-bg); color:var(--brass-ink); }
.mreply{ display:flex; gap:8px; padding:10px 13px; border-top:1px solid var(--line-soft);
  background:var(--white); }
.mreply .rtext{ flex:1; padding:9px 11px; border:1px solid var(--line);
  border-radius:var(--r-sm); background:var(--paper-2); color:var(--ink);
  font-family:var(--font); font-size:13px; }
.mreply .rtext:focus{ outline:none; border-color:var(--brass); box-shadow:var(--glow); }
/* یک ردیفِ پلن: نام، قیمت، مدت، توضیح، و دکمهٔ برداشتن */
/* هشت خانه: نام، نوع، قیمتِ پایه، تا چند نفر، هر نفرِ اضافه، روز،
   توضیح، و دکمهٔ حذف. پیش از این پنج ستون بود و سه فیلدِ تازه
   سطرِ دوم را به‌هم می‌ریخت. */
.planrow{ display:grid; gap:8px; align-items:center; margin-bottom:8px;
  grid-template-columns: 1.2fr 1.1fr .85fr .6fr .8fr .5fr 1.2fr auto; }
@media (max-width:1100px){ .planrow{ grid-template-columns:1fr 1fr 1fr auto; } }
@media (max-width:640px){ .planrow{ grid-template-columns:1fr 1fr; } }
.planrow select{ width:100%; padding:9px 8px; border:1px solid var(--line);
  border-radius:9px; font-family:inherit; font-size:12.5px;
  background:var(--white); color:var(--ink); }

/* ---------- قیمتِ آپشن‌ها ----------
   سه گروه کنارِ هم؛ داخلِ هر گروه، هر بخش یک سطر با نام در یک سو و
   کادرِ قیمت در سوی دیگر. بدونِ این، همه پشتِ هم در یک خط می‌نشستند. */
.vprice{ display:grid; gap:16px; grid-template-columns:repeat(auto-fit, minmax(240px,1fr)); }
.vprice-g{ border:1px solid var(--line); border-radius:12px; padding:12px 13px;
  background:var(--paper,#F6F8FB); }
.vprice-g > b{ display:block; font-size:12.5px; margin-bottom:9px; color:var(--ink); }
.vprice-row{ display:flex; align-items:center; justify-content:space-between;
  gap:10px; padding:5px 0; font-size:12.5px; }
.vprice-row + .vprice-row{ border-top:1px solid var(--line); }
.vprice-row > span{ flex:1 1 auto; min-width:0; color:var(--ink-soft); }
.vprice-row input{ flex:0 0 110px; width:110px; padding:7px 9px;
  border:1px solid var(--line); border-radius:8px; font-family:inherit;
  font-size:12px; background:var(--white); color:var(--ink); }
.vprice-row em{ flex:0 0 auto; font-style:normal; font-size:11.5px; color:var(--ink-faint); }
.vprice-row.free > span{ color:var(--ink-faint); }
.planrow input{ width:100%; padding:9px 11px; border:1px solid var(--line);
  border-radius:var(--r-sm); background:var(--paper-2); color:var(--ink);
  font-family:var(--font); font-size:13px; }
.planrow input:focus{ outline:none; border-color:var(--brass); box-shadow:var(--glow); }
.planrow .x{ width:32px; height:32px; border-radius:var(--r-sm); border:1px solid var(--line);
  background:var(--white); color:var(--red-ink); cursor:pointer; line-height:1; }
.planrow .x:hover{ background:var(--red-bg); border-color:var(--red-bg); }
.hint b{ color:var(--ink-soft); }

/* ---------- کارت کارتابل ---------- */
/* ۳۵۲ پیکسل یعنی روی نمایشگرِ ۱۵۰۰ فقط سه ستون جا می‌شد و کارتِ
   چهارم تنها در ردیفِ بعد می‌ماند با یک ردیفِ خالیِ بزرگ کنارش.
   حالا کارت کوتاه‌تر هم هست، پس ۳۱۰ کافی است و چهار ستون می‌نشیند. */
.plist{ display:grid; grid-template-columns:repeat(auto-fill, minmax(310px,1fr)); gap:14px;
  align-items:stretch; }
.pcard{ display:flex; flex-direction:column; }
.pcard .acts{ margin-top:auto; }
.pcard{ position:relative; background:var(--white); border:1px solid var(--line);
  border-radius:var(--r-lg); box-shadow:var(--sh-1); padding:18px 17px 16px;
  overflow:hidden; transition:box-shadow .22s, transform .18s, border-color .18s; }
/* پیش از این تنها رنگِ کارت همین سه پیکسل بود و بقیه‌اش خاکستری
   روی سفید. حالا سرِ کارت — نشانه و نام و نشان‌ها — روی یک تهِ‌رنگِ
   خیلی کم‌رنگ از رنگِ خودِ نوع می‌نشیند، پس در یک نگاه معلوم است
   کدام کارت از کدام جنس است. */
.pcard::before{ content:""; position:absolute; inset:0 0 auto 0; height:3px;
  background:var(--accent, var(--brass)); opacity:.9; z-index:1; }
.pcard{ padding-top:0; }
.pcard .facts{ border-top:0; padding-top:0; }
/* یک هالهٔ نرم از رنگِ خودِ نوع، که فقط موقعِ نزدیک‌شدن دیده می‌شود */
.pcard::after{ content:""; position:absolute; inset:-40% -30% auto auto;
  width:190px; height:190px; border-radius:50%; pointer-events:none;
  background:radial-gradient(circle, var(--accent, var(--brass)), transparent 68%);
  opacity:0; transition:opacity .3s; }
.pcard:hover{ box-shadow:var(--sh-2); transform:translateY(-3px);
  border-color:color-mix(in srgb, var(--accent, var(--brass)) 35%, var(--line)); }
.pcard:hover::after{ opacity:.07; }
.pcard > *{ position:relative; }
.pcard.k-it{ --accent:var(--s-it); }
.pcard.k-fin{ --accent:var(--s-fin); }
.pcard.k-gen{ --accent:var(--s-gen); }
.pcard.off{ opacity:.75; }
.pcard.off::before{ background:var(--amber); }
.pc-head{ display:flex; align-items:flex-start; gap:10px;
  margin:0 -17px 12px; padding:16px 17px 13px;
  background:linear-gradient(to left,
    color-mix(in srgb, var(--accent, var(--brass)) 9%, transparent),
    color-mix(in srgb, var(--accent, var(--brass)) 3%, transparent) 70%,
    transparent);
  border-bottom:1px solid color-mix(in srgb, var(--accent, var(--brass)) 15%, var(--line-soft)); }
.pc-head .urlrow{ margin-bottom:0; }
.pc-ic{ width:36px; height:36px; flex:none; border-radius:12px; font-size:17px;
  display:flex; align-items:center; justify-content:center;
  background:var(--accent-bg, var(--brass-bg)); }
.pcard.k-it .pc-ic{ background:var(--s-it-bg); }
.pcard.k-fin .pc-ic{ background:var(--s-fin-bg); }
.pcard.k-gen .pc-ic{ background:var(--s-gen-bg); }
.pcard h3{ margin:0; font-size:15px; display:flex; align-items:center;
  gap:6px; flex-wrap:wrap; line-height:1.6; }
.pill{ font-size:10px; padding:2px 8px; border-radius:999px; font-weight:700;
  line-height:1.8; }
.pill-it{ background:var(--s-it-bg); color:var(--s-it); }
.pill-fin{ background:var(--s-fin-bg); color:var(--s-fin); }
.pill-gen{ background:var(--s-gen-bg); color:var(--s-gen); }
.pill-builtin{ background:var(--amber-bg); color:var(--amber-ink); }
.pill-off{ background:var(--red-bg); color:var(--red-ink); }
.urlrow{ display:flex; align-items:center; gap:5px; margin:3px 0 12px; }
.pcard .url{ font-size:11.5px; color:var(--brass-ink); text-decoration:none;
  direction:ltr; display:inline-block; padding:3px 9px; border-radius:7px;
  background:var(--paper-2); border:1px solid var(--line-soft);
  transition:border-color .15s, background .15s;
  max-width:100%; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
.pcard .url:hover{ border-color:var(--brass); background:var(--white); }
.copy{ border:1px solid var(--line-soft); background:var(--paper-2);
  color:var(--ink-faint); border-radius:7px; padding:3px 7px; font-size:11px;
  cursor:pointer; line-height:1.7; transition:color .15s, border-color .15s; }
.copy:hover{ color:var(--brass-ink); border-color:var(--brass); }
.copy.done{ color:var(--green-ink); border-color:var(--green); }
/* واقعیت‌های کوتاه در دو ستون. نسخهٔ اولِ همین بازطراحی هر کدام را
   در یک جعبهٔ جدا گذاشت و نتیجه بدتر از فهرستِ قبلی شد: کارت
   بلندتر، و «—» حالا جعبه هم داشت. جعبه برای چیزی است که باید دیده
   شود، نه برای چیزی که نیست.

   دو ستون یعنی همان شش واقعیت در سه خط، با برچسبِ ریزِ بالا به‌جای
   ستونِ ۱۱۲پیکسلیِ کنار. */
.facts{ display:grid; grid-template-columns:1fr 1fr; gap:9px 14px;
  border-top:1px solid var(--line-soft); padding-top:12px; margin-bottom:11px; }
.facts .f{ min-width:0; }
.facts .f i{ display:block; font-style:normal; font-size:9.5px;
  color:var(--ink-faint); line-height:1.55; }
.facts .f b{ display:block; font-size:12.5px; font-weight:600; color:var(--ink);
  line-height:1.65; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
.facts .f.f-user{ grid-column:1 / -1; }
.facts .f.f-user b{ display:flex; align-items:center; gap:4px; }
.facts .f.f-user .copy{ padding:1px 5px; border:0; background:transparent;
  color:var(--ink-faint); }
/* «نیست» نباید به‌اندازهٔ «هست» پررنگ باشد. */
.facts .f.f-dim b{ color:var(--ink-faint); font-weight:500; }
.facts .f.f-yes b{ color:var(--green-ink); }
.facts .f.f-warn b{ color:var(--amber-ink); }
@media (max-width:420px){ .facts{ grid-template-columns:1fr; } }

/* چیزهای بلند — فهرستِ بخش‌ها، دسترسی‌ها — تمامِ عرض. برچسب بالا،
   متن زیرش و تا دو خط باز می‌شود؛ قبلاً در ستونِ باریک با «…»
   بریده می‌شد و معلوم نبود چه چیزی جا مانده. */
.longrow{ margin:0 0 7px; min-width:0; }
.longrow i{ display:block; font-style:normal; font-size:9.5px;
  color:var(--ink-faint); line-height:1.6; }
.longrow p{ margin:0; font-size:12px; color:var(--ink-soft); line-height:1.75;
  display:-webkit-box; -webkit-line-clamp:2; -webkit-box-orient:vertical;
  overflow:hidden; }
.pcard .acts{ display:flex; gap:6px; flex-wrap:wrap;
  border-top:1px solid var(--line-soft); padding-top:13px; }
.pcard .acts .btn{ padding:6px 11px; font-size:11.5px; }
.pcard .acts .btn-ic{ padding:6px 9px; font-size:13px; line-height:1.4; }

/* ---------- نوار جستجو ---------- */
/* روی صفحهٔ باریک، کادرِ جستجو و دو دکمهٔ پشتیبان کنارِ هم جا نمی‌شدند
   و صد پیکسل از لبه می‌زدند بیرون — کلِ پنل افقی می‌لغزید. حالا
   می‌شکنند: کادر یک خطِ کامل، دکمه‌ها خطِ بعد. */
.findbar{ display:flex; gap:9px; align-items:center; margin-bottom:14px; flex-wrap:wrap; }
.findbar .btn{ flex:none; }
.findbar input{ min-width:0; }
@media (max-width:560px){
  .findbar input{ flex:1 1 100%; }
  .findbar .btn{ flex:1 1 auto; }
}
.bk-note{ font-size:12.5px; line-height:1.9; color:var(--ink-soft); margin:8px 2px 0; min-height:20px; }
.bk-note.bad{ color:#A6222B; }
.bk-note.good{ color:#1E7A4A; }
.bk-note.warn{ color:#B5791B; }
.findbar input{ flex:1; padding:10px 13px; border:1px solid var(--line);
  border-radius:var(--r); font-family:var(--font); font-size:13px;
  background:var(--white); color:var(--ink); box-shadow:var(--sh-1);
  transition:border-color .15s, box-shadow .15s; }
.findbar input::placeholder{ color:var(--ink-faint); }
.findbar input:focus{ outline:none; border-color:var(--brass); box-shadow:var(--glow); }
.findbar .n{ font-size:11.5px; color:var(--ink-faint); white-space:nowrap; }
/* ...به‌جز گزارشِ پشتیبان، که برخلافِ شمارنده‌های کنارش یک جملهٔ کامل
   است («آخرین پشتیبانِ خودکار: … — … — ۱۹۳، 5.8M، نسخهٔ ساعتی، ۱
   پیوست»). با nowrap روی صفحهٔ ۳۶۰ پیکسلی ۳۷۹ پیکسل می‌شد و کلِ
   صفحه را افقی می‌لغزاند. */
.findbar #opsLine{ white-space:normal; min-width:0; }

/* ---------- انتخاب نوع کارتابل ---------- */
.kinds{ display:grid; grid-template-columns:repeat(auto-fit, minmax(210px,1fr));
  gap:10px; margin-bottom:16px; }
.kind{ text-align:right; border:1px solid var(--line); background:var(--paper-2);
  border-radius:var(--r); padding:13px 14px; cursor:pointer; font-family:var(--font);
  color:var(--ink); transition:border-color .15s, background .15s, box-shadow .15s; }
.kind:hover{ border-color:var(--brass); background:var(--white); }
.kind.on{ border-color:var(--brass); background:var(--white); box-shadow:var(--glow); }
.kind .kt{ font-size:13.5px; font-weight:700; display:flex; align-items:center; gap:7px; }
.kind .kn{ font-size:11.5px; color:var(--ink-faint); line-height:1.95; margin-top:5px; }

/* ---------- بخش‌هایی که باز یا بسته‌اند ---------- */
.feats{ display:grid; grid-template-columns:repeat(auto-fit, minmax(230px,1fr)); gap:8px; }
.feat{ display:flex; gap:9px; align-items:flex-start; padding:10px 11px;
  border:1px solid var(--line); border-radius:var(--r-sm); background:var(--paper-2);
  cursor:pointer; transition:border-color .15s, background .15s; }
.feat:hover{ border-color:var(--brass); background:var(--white); }
.feat input{ margin:3px 0 0; accent-color:var(--brass); width:15px; height:15px;
  flex:none; cursor:pointer; }
.feat .ft{ font-size:12.5px; font-weight:600; }
.feat .fn{ font-size:11.5px; color:var(--ink-faint); line-height:1.85; }
.feat.closed{ background:var(--red-bg); border-color:var(--red-bg); }
.feat.closed .ft{ color:var(--red-ink); }

/* ---------- بخش‌های شخصی ---------- */
.secrow{ display:flex; gap:8px; align-items:center; margin-bottom:8px; flex-wrap:wrap;
  background:var(--paper-2); border:1px solid var(--line-soft);
  border-radius:var(--r-sm); padding:8px; }
.secrow input, .secrow select{ padding:8px 10px; border:1px solid var(--line);
  border-radius:8px; font-family:var(--font); font-size:12.5px;
  background:var(--white); color:var(--ink); }
.secrow input:focus, .secrow select:focus{ outline:none; border-color:var(--brass);
  box-shadow:var(--glow); }
.secrow input.bad{ border-color:var(--red); background:var(--red-bg); }
.secrow .stitle{ flex:1; min-width:130px; }
.secrow .scols{ flex:1.4; min-width:160px; }
.x{ border:0; background:transparent; color:var(--red-ink); font-size:15px;
  cursor:pointer; padding:3px 7px; border-radius:7px; transition:background .15s; }
.x:hover{ background:var(--red-bg); }

/* ---------- پیام ---------- */
/* کادرِ پیام شناور است: نه چیزی را هل می‌دهد، نه صفحه را تکان
   می‌دهد. هر جای فهرست که باشی، پیام را می‌بینی. */
#msg{ position:fixed; top:72px; inset-inline:0; margin-inline:auto; z-index:95;
  width:min(620px, calc(100vw - 24px)); pointer-events:none; }
@media (max-width:760px){ #msg{ top:60px; } }
#msg:empty{ display:none; }
.msg{ position:relative; pointer-events:auto;
  padding:12px 36px 12px 14px; border-radius:var(--r); font-size:12.5px; line-height:2.1;
  margin:0 0 10px; white-space:pre-wrap; word-break:break-word;
  max-height:min(60vh, 460px); overflow:auto;
  animation:rise .3s cubic-bezier(.2,.8,.3,1); box-shadow:var(--sh-2, var(--sh-1)); }
/* نشانهٔ بستن با CSS نوشته می‌شود، نه با متن: متنش داخلِ
   textContentِ پیام می‌نشست و هر کسی که پیام را می‌خواند، یک «✕»
   هم سرِ جمله می‌دید. */
.msg-x{ position:absolute; top:6px; inset-inline-end:8px; border:0; background:none;
  cursor:pointer; font-size:13px; line-height:1; color:inherit; opacity:.6; padding:4px; }
.msg-x::before{ content:"✕"; }
.msg-x:hover{ opacity:1; }
/* فهرستی که دارد تازه می‌شود: کم‌رنگ، نه خالی */
.is-busy{ opacity:.55; transition:opacity .15s; }
.msg-ok{ background:var(--green-bg); color:var(--green-ink);
  border:1px solid transparent; border-right:3px solid var(--green); }
.msg-bad{ background:var(--red-bg); color:var(--red-ink);
  border:1px solid transparent; border-right:3px solid var(--red); }
.msg b{ font-weight:700; }
.msg code{ font-family:ui-monospace, Menlo, Consolas, monospace; direction:ltr;
  display:inline-block; background:var(--white); padding:5px 11px; border-radius:8px;
  font-size:13.5px; letter-spacing:.6px; margin:3px 0; box-shadow:var(--sh-1);
  color:var(--ink); }

/* ---------- گزارش ---------- */
.grid2{ display:grid; grid-template-columns:repeat(auto-fit, minmax(320px,1fr)); gap:14px; }
.mix{ display:flex; height:26px; border-radius:8px; overflow:hidden; gap:2px;
  background:var(--line-soft); margin-bottom:12px; }
.mix i{ display:block; }
.legend{ display:flex; gap:16px; flex-wrap:wrap; font-size:12px; color:var(--ink-soft); }
.legend b{ display:inline-flex; align-items:center; gap:6px; font-weight:500; }
.legend b::before{ content:""; width:10px; height:10px; border-radius:3px;
  background:var(--c); flex:none; }
.legend .v{ color:var(--ink); font-weight:700; }

/* میله‌های افقی — یک رنگ، چون اندازه را نشان می‌دهند نه هویت را */
.bars{ display:flex; flex-direction:column; gap:9px; }
.bar-row{ display:grid; grid-template-columns:86px 1fr auto; gap:10px; align-items:center;
  font-size:12px; }
.bar-row .nm{ color:var(--ink-soft); overflow:hidden; text-overflow:ellipsis;
  white-space:nowrap; }
/* فلکس، نه بلاک: در راست‌چین جای شروعِ میله باید بدون ابهام سمتِ راست
   باشد — میله از راست رشد می‌کند، هم‌جهت با خواندن. */
.bar-track{ display:flex; justify-content:flex-start; height:16px;
  background:var(--bar-soft); border-radius:5px; overflow:hidden; }
.bar-fill{ display:block; height:100%; flex:none; background:var(--bar); border-radius:5px;
  transition:width .5s cubic-bezier(.2,.8,.3,1); }
.bar-row .v{ color:var(--ink); font-weight:600; font-variant-numeric:tabular-nums;
  min-width:56px; text-align:left; direction:ltr; }

/* ستون‌های روزانه */
.cols{ display:flex; align-items:flex-end; gap:2px; height:104px;
  padding-bottom:2px; border-bottom:1px solid var(--line); }
.col{ flex:1; min-width:3px; background:var(--bar); border-radius:3px 3px 0 0;
  min-height:2px; transition:opacity .15s; }
.col.zero{ background:var(--line); }
.col:hover{ opacity:.65; }
.cols-x{ display:flex; justify-content:space-between; font-size:11px;
  color:var(--ink-faint); margin-top:7px; }

.chart-empty{ color:var(--ink-faint); font-size:12.5px; text-align:center;
  padding:26px 10px; }
.chip{ display:inline-flex; align-items:center; gap:5px; font-size:11px;
  padding:2px 9px; border-radius:999px; font-weight:600; white-space:nowrap; }
.chip-ok{ background:var(--green-bg); color:var(--green-ink); }
.chip-warn{ background:var(--amber-bg); color:var(--amber-ink); }
.chip-bad{ background:var(--red-bg); color:var(--red-ink); }
.chip-none{ background:var(--line-soft); color:var(--ink-faint); }

/* ---------- سیاهه ---------- */
.tbl{ overflow-x:auto; border:1px solid var(--line-soft); border-radius:var(--r); }
table{ width:100%; border-collapse:collapse; font-size:12px; }
th,td{ padding:9px 11px; border-bottom:1px solid var(--line-soft); text-align:right; }
tbody tr:last-child td{ border-bottom:0; }
tbody tr:hover{ background:var(--paper-2); }
th{ color:var(--ink-faint); font-weight:600; font-size:11px;
  background:var(--paper-2); position:sticky; top:0; }
td.ltr{ direction:ltr; text-align:left; color:var(--ink-soft); }

/* ---------- پنجره ---------- */
.ov{ position:fixed; inset:0; z-index:80; display:flex; align-items:center;
  justify-content:center; padding:18px;
  background:rgba(8,22,38,.55); backdrop-filter:blur(3px);
  animation:fade .2s ease; }
@keyframes fade{ from{ opacity:0; } to{ opacity:1; } }
.ov[hidden]{ display:none; }
.ov-box{ background:var(--white); border:1px solid var(--line);
  border-radius:var(--r-lg); box-shadow:var(--sh-3); padding:24px;
  width:100%; max-width:560px; max-height:88vh; overflow:auto;
  animation:rise .28s cubic-bezier(.2,.8,.3,1); }
.ov-box h2{ margin:0 0 5px; font-size:16px;
  position:sticky; top:-24px; background:var(--white); padding:2px 0 6px;
  z-index:2; }
/* کفِ پنجره می‌چسبد: در فهرست‌های بلند، «ذخیره» همیشه دیده می‌شود. */
.ov-acts{ display:flex; gap:9px; margin-top:20px;
  border-top:1px solid var(--line-soft); padding-top:16px;
  position:sticky; bottom:-24px; background:var(--white); padding-bottom:4px; }
/* ---------- فاکتور فروش ----------
   داخلِ همان پنجرهٔ معمولی می‌نشیند، ولی موقعِ چاپ تنها چیزی است که
   روی کاغذ می‌رود: بقیهٔ صفحه با media print خاموش می‌شود. چون خروجی
   را مرورگر می‌سازد، «ذخیرهٔ PDF» هم همان دکمهٔ چاپ است. */
.ov-box.inv{ max-width:760px; }
.invoice{ color:#111; }
.inv-top{ display:flex; align-items:flex-start; justify-content:space-between;
  gap:16px; flex-wrap:wrap; border-bottom:2px solid var(--line); padding-bottom:14px; }
.inv-top .who h3{ margin:0 0 4px; font-size:17px; letter-spacing:.02em; }
.inv-top .who div{ font-size:11.5px; color:var(--ink-soft); line-height:1.9; }
.inv-title{ text-align:left; }
/* فقط عنوانِ «فاکتور فروش»، نه هر b ای که داخلِ این بلوک می‌افتد —
   وگرنه شمارهٔ فاکتور هم هم‌قدِ عنوان می‌شد. */
.inv-title > b{ display:block; font-size:15px; margin-bottom:4px; }
.inv-title span{ font-size:11.5px; color:var(--ink-soft); line-height:1.9; }
.inv-title span b{ font-size:12px; color:var(--ink); letter-spacing:.04em; }
.inv-meta{ display:grid; grid-template-columns:1fr 1fr; gap:6px 18px;
  margin:14px 0 16px; font-size:12.5px; }
.inv-meta .r{ display:flex; gap:8px; }
.inv-meta .r span:first-child{ color:var(--ink-faint); min-width:82px; }
.inv-meta .r span:last-child{ font-weight:600; }
table.inv-tab{ width:100%; border-collapse:collapse; font-size:12.5px; }
table.inv-tab th{ background:var(--paper-2); color:var(--ink-soft); font-weight:700;
  padding:9px 8px; border:1px solid var(--line); text-align:center; }
table.inv-tab td{ padding:9px 8px; border:1px solid var(--line); text-align:center; }
table.inv-tab td.desc{ text-align:right; }
.inv-sum{ margin-top:14px; margin-inline-start:auto; width:min(320px,100%);
  font-size:12.5px; }
.inv-sum .r{ display:flex; justify-content:space-between; gap:12px; padding:6px 2px;
  border-bottom:1px dashed var(--line); }
.inv-sum .r.total{ border-bottom:0; border-top:2px solid var(--line); margin-top:4px;
  padding-top:10px; font-size:14px; font-weight:800; }
.inv-sum .r.off span:last-child{ color:var(--green-ink); }
.inv-pay{ margin-top:18px; padding:12px 14px; border:1px solid var(--line);
  border-radius:var(--r); background:var(--paper-2); font-size:12px; line-height:2; }
.inv-pay b{ font-variant-numeric:tabular-nums; letter-spacing:.06em; }
.inv-foot{ margin-top:16px; font-size:11px; color:var(--ink-faint); line-height:1.9;
  border-top:1px solid var(--line-soft); padding-top:10px; }

@media print{
  /* هر چیزی جز پنجره از کاغذ برداشته می‌شود؛ خودِ پنجره هم از حالتِ
     شناور درمی‌آید وگرنه فقط یک صفحهٔ آن چاپ می‌شد.

     «:not([hidden])» دو جا لازم است و نبودش گران بود: «display:block
     !important» از صفتِ hidden قوی‌تر است، پس با Ctrl+P و پنجرهٔ بسته،
     کلِ پنل خاموش می‌شد و یک پنجرهٔ خالی — یا ماندهٔ پنجرهٔ قبلی — روی
     کاغذ می‌رفت. حالا تا پنجره‌ای باز نباشد، این بخش ساکت است و پنل
     همان‌طور که دیده می‌شود چاپ می‌شود. */
  body:has(> .ov:not([hidden])) > *{ display:none !important; }
  body > .ov:not([hidden]){ display:block !important; position:static; padding:0;
    background:none; backdrop-filter:none; animation:none; }
  /* «.ov-box.inv» دو کلاسه است و از این قاعده قوی‌تر؛ اگر اسمش این‌جا
     نیاید، فاکتور روی کاغذ همان ۷۶۰ پیکسل می‌ماند و گوشهٔ صفحه می‌چسبد. */
  .ov-box, .ov-box.inv{ max-width:none; width:100%; max-height:none; overflow:visible;
    border:0; box-shadow:none; padding:0; margin:0; animation:none; }
  .ov-acts, .inv-noprint{ display:none !important; }
  .invoice{ color:#000; }
  table.inv-tab th{ background:#EFEFEF !important; -webkit-print-color-adjust:exact; }
  @page{ margin:14mm; }
}

/* ---------- سازمان ----------
   همان قابِ بخش‌های مشترک، فقط با تورفتگی که عمق را نشان بدهد. خطِ
   عمودیِ سمتِ شروع، زیرمجموعه بودن را از یک نگاه معلوم می‌کند. */
/* ---------- قابِ کارت‌ها: بخش‌های مشترک و گروه‌های سازمانی ----------
   یک شکل برای هر دو. جدا که بودند، فقط یکی‌دو پیکسل با هم فرق داشتند —
   که خودش نشانهٔ کپی بود، نه تصمیم — و هر تغییرِ ظاهری دو جا لازم داشت. */
.shbox, .orgrow{ border:1px solid var(--line); border-radius:var(--r); padding:14px 16px;
  margin-bottom:11px; background:var(--paper-2); }
.shbox .h, .orgrow .h{ display:flex; align-items:center; gap:9px; flex-wrap:wrap; margin-bottom:8px; }
.shbox .h b, .orgrow .h b{ font-size:14px; }
.shbox .h .ic, .orgrow .h .ic{ font-size:16px; }
.shbox .mem, .orgrow .mem{ display:flex; gap:6px; flex-wrap:wrap; margin-top:8px; }
.shbox .mem .p, .orgrow .mem .p{ font-size:11.5px; background:var(--white);
  border:1px solid var(--line); border-radius:999px; padding:3px 10px; color:var(--ink-soft); }
.shbox .mem .none, .orgrow .mem .none{ color:var(--amber-ink); border-color:var(--amber);
  background:var(--amber-bg); }
.shbox .acts, .orgrow .acts{ display:flex; gap:8px; margin-top:12px; flex-wrap:wrap; }
/* تنها چیزی که مالِ خودِ درخت است */
.orgrow .h .branch{ color:var(--ink-faint); font-size:15px; }
.shcols{ font-size:11.5px; color:var(--ink-faint); line-height:1.9; }
.shpick{ display:grid; grid-template-columns:repeat(auto-fill,minmax(190px,1fr)); gap:7px;
  margin-top:7px; }
.shpick .kk{ font-size:11px; color:var(--ink-faint); }
.shpick label, .shlock{ display:flex; align-items:center; gap:8px; font-size:12.5px;
  border:1px solid var(--line); border-radius:var(--r-sm); padding:8px 10px;
  background:var(--paper-2); cursor:pointer; }
.shpick label:hover, .shlock:hover{ border-color:var(--brass); }
.shpick input, .shlock input{ width:auto; margin:0; }
.shlock{ margin-top:7px; }
/* قاعدهٔ دسترسیِ ستون‌ها — یک ردیف برای هر ستون */
.permgrid{ display:grid; grid-template-columns:repeat(auto-fill,minmax(250px,1fr)); gap:7px;
  margin-top:7px; }
.permrow{ display:flex; align-items:center; gap:8px; font-size:12.5px;
  border:1px solid var(--line); border-radius:var(--r-sm); padding:7px 10px;
  background:var(--paper-2); }
.permrow.cus{ flex-wrap:wrap; }
.permrow .cn{ flex:1 1 130px; min-width:110px; font-family:inherit; font-size:12.5px;
  padding:6px 9px; border:1px solid var(--line); border-radius:var(--r-sm);
  background:var(--white); color:var(--ink); }
.permrow .ck{ flex:0 0 118px; }
.permrow .co{ flex:1 1 130px; min-width:110px; font-family:inherit; font-size:12px;
  padding:6px 9px; border:1px solid var(--line); border-radius:var(--r-sm);
  background:var(--white); color:var(--ink); }
.permrow .poff[disabled]{ opacity:.3; cursor:default; }
.coladd{ display:flex; gap:8px; }
.coladd input{ flex:1; font-family:inherit; font-size:13px; padding:8px 11px;
  border:1px solid var(--line); border-radius:var(--r-sm);
  background:var(--white); color:var(--ink); }
  /* ستونی که برداشته شده: هست تا بشود برش گرداند، ولی معلوم است که
     دیگر در جدول نیست. */
  .permrow.gone{ opacity:.5; }
  .permrow.gone .pn{ text-decoration:line-through; }
  .permrow .poff{
    background:transparent; border:0; color:var(--ink-faint); cursor:pointer;
    font-size:12px; line-height:1; padding:5px 7px; border-radius:7px; flex:none;
  }
  .permrow .poff:hover{ background:var(--red-bg,#F6E1E2); color:var(--red-ink,#A6222B); }
  .permrow.gone .poff:hover{ background:var(--green-bg,#E3EFE7); color:var(--green-ink,#1E7A4A); }
.permrow .pn{ flex:0 0 auto; min-width:78px; color:var(--ink-soft); font-weight:600; }
.permrow .pf{ font-size:11.5px; color:var(--ink-faint); }
.permrow select{ flex:1; min-width:0; font-size:12px; padding:4px 6px; }
.shlock input:disabled{ cursor:default; }
.shlock:has(input:disabled){ opacity:.72; cursor:default; }

#loading{ position:fixed; inset:0; background:var(--paper); z-index:95;
  display:flex; align-items:center; justify-content:center;
  color:var(--ink-faint); font-size:13px; }

/* ---------- موبایل ---------- */
@media (max-width:560px){
  .wrap{ padding-bottom:50px; }
  .top h1{ font-size:17px; }
  .plist{ grid-template-columns:1fr; }
  .tabs{ width:100%; }
  .tabs button{ flex:1; padding:8px 10px; font-size:12px; }
  .ov-box{ padding:18px; }
  .meta .m span:first-child{ min-width:96px; }
}
{{PART:datepickcss}}
{{PART:updowncss}}
  /* آیکنِ برداری — پنل شیوه‌نامهٔ مشترکِ کارتابل را ندارد، پس
     اندازه‌اش همین‌جا نوشته می‌شود. */
  /* قلمِ همهٔ نشانه‌ها یک‌جا. این‌ها داخلِ <use> کپی می‌شوند و انتخابگرِ
   CSS به درونِ آن کپی نمی‌رسد — ولی ویژگی‌های ارث‌بر (fill و stroke)
   می‌رسند. پس به‌جای نوشتنِ پنج صفت روی دویست‌وپنجاه شکل در نقشِ
   آیکن‌ها، یک بار این‌جا نوشته می‌شود؛ نقش نصف شد.
   (شکلِ پُر صفتِ خودش را دارد و بر ارث می‌چربد.) */
svg:has(> use){
  fill:none; stroke:currentColor; stroke-width:1.6;
  stroke-linecap:round; stroke-linejoin:round;
}
svg.st-ic{ width:15px; height:15px; flex:0 0 auto; vertical-align:-2px; }
  .icon-btn svg.st-ic{ width:17px; height:17px; }
  .h .ic svg.st-ic, .ic svg.st-ic{ width:15px; height:15px; }
  .chip svg.st-ic{ width:12px; height:12px; vertical-align:-2px; }
</style>
</head>
<body>
{{PART:navicons}}

<div id="loading">در حال بارگذاری…</div>

<div id="gate" hidden>
  <form class="gate-card" id="gateForm">
    <img class="gate-mark" src="/icon-sl-144.1.png" alt="SLTech" width="68" height="68">
    <div class="brandword">SLTech</div>
    <h1 id="gateTitle">ورود به کارتابل</h1>
    <p id="gateSub">نام کاربری و رمزتان را بزنید تا وارد کارتابل خودتان شوید.</p>
    <input type="text" id="gateCode" placeholder="کدِ ربات" autocomplete="off" dir="ltr" hidden data-ascii>
    <input type="text" id="gateUser" placeholder="نام کاربری" autocomplete="username"
           dir="ltr" spellcheck="false" autocapitalize="off" data-ascii>
    <input type="password" id="gatePass" placeholder="رمز" autocomplete="current-password">
    <input type="password" id="gatePass2" placeholder="تکرار رمز" autocomplete="new-password" hidden>
    <button type="submit" id="gateBtn">ورود</button>
    <button type="button" class="btn" id="gateCodeBtn" style="width:100%; margin-top:8px;" hidden>
      فرستادن کد به ربات</button>
    <div class="gate-err" id="gateErr"></div>
    <div class="gate-note" id="gateNote"></div>
    <button type="button" class="gate-forgot" id="gateForgot">رمزم را فراموش کرده‌ام</button>
  </form>
</div>

<div class="wrap" id="app" hidden>
  <div class="topbar"><div class="top">
    <img class="mark" src="/icon-sl-144.1.png" alt="SLTech" width="42" height="42">
    <div class="titles">
      <h1>پنل کارتابل‌ها</h1>
      <p class="sub2" id="topSub"></p>
    </div>
    <div class="bell-wrap">
      <button class="icon-btn bell-btn" id="bellBtn" title="خبرها" aria-expanded="false">
        <svg class="st-ic ic-bell" aria-hidden="true"><use href="#i-bell"></use></svg><span class="bell-dot" id="bellDot" hidden></span>
      </button>
      <div class="bell-pop" id="bellPop" hidden>
        <div class="bell-head">
          <b>خبرها</b>
          <button type="button" class="bell-x" id="bellX" title="بستن">✕</button>
        </div>
        <div class="bell-list" id="bellList"></div>
        <div class="bell-foot">
          <button type="button" id="bellSeenAll">همه را دیدم</button>
        </div>
      </div>
    </div>
    <button class="icon-btn" id="themeBtn" title="تم روز و شب"><svg class="st-ic ic-moon" aria-hidden="true"><use href="#i-moon"></use></svg></button>
    <button class="btn" id="logoutBtn">خروج</button>
  </div></div>

  <div class="stats" id="stats"></div>

  <div class="tabs">
    <button data-tab="list" class="active"><svg class="st-ic ic-folder" aria-hidden="true"><use href="#i-folder"></use></svg><span class="tl">کارتابل‌ها</span></button>
    <button data-tab="report"><svg class="st-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg><span class="tl">گزارش</span></button>
    <button data-tab="new"><svg class="st-ic ic-star" aria-hidden="true"><use href="#i-star"></use></svg><span class="tl">کارتابل تازه</span></button>
    <button data-tab="orders"><svg class="st-ic ic-cart" aria-hidden="true"><use href="#i-cart"></use></svg><span class="tl">سفارش‌ها</span></button>
    <button data-tab="msgs"><svg class="st-ic ic-chat" aria-hidden="true"><use href="#i-chat"></use></svg><span class="tl">پیام‌ها</span></button>
    <button data-tab="news"><svg class="st-ic ic-mega" aria-hidden="true"><use href="#i-mega"></use></svg><span class="tl">خبرها</span></button>
    <button data-tab="articles"><svg class="st-ic ic-book" aria-hidden="true"><use href="#i-book"></use></svg><span class="tl">مقاله‌ها</span></button>
    <button data-tab="orgs"><svg class="st-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg><span class="tl">سازمان</span></button>
    <button data-tab="shared"><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg><span class="tl">بخش‌های مشترک</span></button>
    <button data-tab="site"><svg class="st-ic ic-gear" aria-hidden="true"><use href="#i-gear"></use></svg><span class="tl">تنظیمات سایت</span></button>
    <button data-tab="keys"><svg class="st-ic ic-key" aria-hidden="true"><use href="#i-key"></use></svg><span class="tl">کلیدها و رمز ادمین</span></button>
    <button data-tab="log"><svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg><span class="tl">سیاههٔ کارها</span></button>
  </div>

  <div id="msg"></div>

  <section id="tab-list">
    <div class="findbar">
      <!-- کادرِ جستجو برداشته شد: کروم رمزِ ذخیره‌شدهٔ این دامنه را
           داخلش می‌ریخت و هیچ راهِ مطمئنی برای جلوگیری‌اش نماند. فهرستِ
           کارتابل‌ها کوتاه است و با Ctrl+F مرورگر هم پیدا می‌شود. -->
      <span class="n" id="plistCount"></span>
      <!-- پشتیبانِ همه با هم. فهرست همان لحظه از پایگاه‌داده خوانده
           می‌شود، پس کارتابلی که همین امروز ساخته شده هم داخلش هست. -->
      <button class="btn btn-sm" id="bkAll" title="یک زیپ با یک پوشه برای هر کارتابل">
        <svg class="st-ic ic-zip" aria-hidden="true"><use href="#i-zip"></use></svg> پشتیبان همه، همین حالا</button>
      <button class="btn btn-sm" id="bkAllDl" title="همان زیپ، روی همین دستگاه"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg></button>
      <span class="n" id="opsLine" title="از گزارشِ خودِ سرور">…</span>
    </div>
    <div class="bk-note" id="bkAllNote"></div>
    <div class="plist" id="plist"></div>
  </section>

  <section id="tab-report" hidden>
    <div class="panel">
      <h2>ترکیب کارتابل‌ها</h2>
      <p class="sub">هر کارتابل از کدام نوع است.</p>
      <div id="rMix"></div>
    </div>

    <div class="grid2">
      <div class="panel">
        <h2>حجم داده</h2>
        <p class="sub">اندازهٔ چیزی که هر کارتابل روی سرور دارد — خودِ داده خوانده نمی‌شود، فقط اندازه‌اش.</p>
        <div id="rSize"></div>
      </div>
      <div class="panel">
        <h2>کارهای این پنل</h2>
        <p class="sub">سی روز گذشته.</p>
        <div id="rAct"></div>
      </div>
    </div>

    <div class="panel">
      <h2>وضعیت هر کارتابل</h2>
      <p class="sub">همان چیزی که نمودارها نشان می‌دهند، عدد به عدد.</p>
      <div id="rTable"></div>
    </div>
  </section>

  <section id="tab-new" hidden>
    <div class="panel">
      <h2>ساختن کارتابل تازه</h2>
      <p class="sub">نامِ شخص، آدرسی که کارتابلش روی آن باز می‌شود، و نام کاربری‌ای که
        با آن از صفحهٔ ورود وارد می‌شود. رمزِ ورود همین‌جا یک‌بار نشان داده می‌شود و
        بعد دیگر هیچ‌جا نیست — همان لحظه جایی یادداشتش کنید.</p>
      <div class="kinds" id="nKinds"></div>
      <div id="nViewsWrap" hidden>
        <p class="sub" style="margin:0 0 9px;">این شغل معمولاً به این بخش‌ها کار دارد —
          هر کدام را نخواستید، همین‌جا تیکش را بردارید.</p>
        <div class="feats" id="nViews"></div>
      </div>
      <div class="row">
        <div class="fld"><label>نام شخص</label><input type="text" id="nName" placeholder="مثلاً: نسرین" autocomplete="off"></div>
        <div class="fld"><label>آدرس کارتابل</label><input type="text" id="nSlug" placeholder="nasrin" dir="ltr" autocomplete="off" spellcheck="false" data-ascii></div>
        <div class="fld"><label>نام کاربری (خالی = مثل آدرس)</label>
          <input type="text" id="nUser" placeholder="nasrin" dir="ltr" autocomplete="off" spellcheck="false" data-ascii></div>
        <div class="fld"><label>چک‌لیست آماده (اختیاری)</label><select id="nJob"></select></div>
        <div class="fld"><label>رمز ورود (خالی = خودکار)</label>
          <input type="text" id="nPass" placeholder="خودش می‌سازد" dir="ltr" autocomplete="off" data-ascii></div>
        <div class="fld"><label>مهلت تا تاریخِ (خالی = بی‌مهلت)</label>
          <input type="text" id="nUntil" data-date autocomplete="off"
            placeholder="تاریخ را انتخاب کنید"></div>
      </div>
      <input type="hidden" id="nKind" value="gen">
      <div class="hint" id="nPreview"></div>
      <div style="margin-top:12px;"><button class="btn btn-main" id="nCreate">ساختن کارتابل</button></div>
    </div>
  </section>

  <section id="tab-orders" hidden>
    <div class="panel">
      <h2>سفارش‌های کارتابل</h2>
      <p class="sub">هر سفارشی که از صفحهٔ اصلی ثبت شود این‌جاست. فیشِ خریدار در
        سربرگ «پیام‌ها» می‌آید — با همان شمارهٔ فاکتور.</p>
      <div id="ordBody" class="hint">…</div>
    </div>
  </section>

  <section id="tab-msgs" hidden>
    <div class="panel">
      <h2>پیام‌های پشتیبانی</h2>
      <p class="sub">هر پیامی که به ربات‌ها یا فرمِ سایت برسد این‌جاست. جواب از همین‌جا
        هم می‌رود، هم می‌توانید در خودِ ربات روی پیام ریپلای کنید.</p>
      <div id="msgBody" class="hint">…</div>
    </div>
  </section>

  <style>
  .nwrow{ border:1px solid var(--line); border-radius:var(--r); padding:12px 14px;
    margin-bottom:9px; background:var(--paper-2); }
  .nwrow.sent{ border-color:var(--ok, #2E7D5B); }
  .nwrow .top{ display:flex; align-items:center; gap:9px; flex-wrap:wrap; margin-bottom:8px; }
  .nwrow .st{ font-size:11px; padding:2px 10px; border-radius:999px;
    border:1px solid var(--line); color:var(--ink-soft); background:var(--white); }
  .nwrow .st.sent{ border-color:var(--ok, #2E7D5B); color:var(--ok, #2E7D5B); font-weight:700; }
  .nwrow .when{ font-size:11px; color:var(--ink-faint); margin-right:auto; }
  .nwrow input.ic{ width:52px; text-align:center; }
  .nwrow input.ti{ flex:1 1 220px; min-width:0; }
  .nwrow textarea{ width:100%; box-sizing:border-box; min-height:58px; margin-bottom:8px; }
  .nwrow .acts{ display:flex; gap:7px; flex-wrap:wrap; align-items:center; }
  .nwrow .acts label{ font-size:11.5px; color:var(--ink-soft); display:flex;
    align-items:center; gap:5px; }
  </style>
  <!-- مقاله‌های دامنهٔ پنل. مقاله‌های فروشگاه جای دیگری‌اند و حالا که
       دو سایت جدا شده‌اند، این یکی خودش را لازم داشت. -->
  <section id="tab-articles" hidden>
    <div class="panel">
      <h2>مقاله‌های sltech.ir</h2>
      <p class="sub">هرچه این‌جا بنویسید و «منتشر» بزنید، در
        <code>sltech.ir/maghale/</code> دیده می‌شود و به نقشهٔ سایت می‌رود.
        متنش ساده است، نه HTML: خطِ خالی یعنی پاراگرافِ تازه،
        <code>## </code> اولِ خط یعنی تیتر، و <code>- </code> یعنی فهرست.</p>
      <div class="nwrow">
        <div class="top">
          <input class="ic" id="arSlug" placeholder="neshani-english" dir="ltr" style="flex:0 0 190px">
          <input class="ti" id="arTitle" placeholder="عنوانِ مقاله">
        </div>
        <input id="arExcerpt" placeholder="یک جملهٔ کوتاه — در فهرست و در گوگل همین دیده می‌شود">
        <textarea id="arBody" rows="10" placeholder="متنِ مقاله…"></textarea>
        <div class="acts">
          <label><input type="checkbox" id="arPub" checked> منتشر شود</label>
          <button class="btn" id="arSave">ذخیره</button>
          <button class="btn btn-ghost" id="arNew">نوشتهٔ تازه</button>
          <span class="set-state" id="arState"></span>
        </div>
      </div>
      <div id="arList" class="nwlist"></div>
    </div>
  </section>

  <section id="tab-news" hidden>
    <div class="panel">
      <h2>خبرهای کارتابل</h2>
      <p class="sub">هر بخش یا کارِ تازه‌ای که روی کارتابل‌ها می‌آید، اول این‌جا به‌شکلِ
        <b>پیش‌نویس</b> می‌نشیند. متنش را هرطور خواستید عوض کنید؛ تا «ارسال به همه» را
        نزنید هیچ کاربری نمی‌بیندش. بعد از ارسال، خبر در زنگولهٔ همهٔ کارتابل‌ها و یک
        پنجرهٔ «تازه چه خبر؟» دیده می‌شود.</p>
      <div class="nwrow">
        <div class="top">
          <input class="ic" id="nwIcon" maxlength="4" placeholder="📣">
          <input class="ti" id="nwTitle" placeholder="عنوانِ خبرِ تازه">
        </div>
        <textarea id="nwBody" placeholder="متنِ خبر — یکی دو جمله، به زبانِ خودِ کاربر."></textarea>
        <div class="acts"><button class="btn btn-sm" id="nwAdd">بنویس (پیش‌نویس)</button></div>
      </div>
      <div id="nwList" class="hint">…</div>
    </div>
  </section>

    <style>
  /* فرمِ اشتراکِ بخش: یک ردیف روی دسکتاپ، ستونی روی گوشی */
  /* فرمِ اشتراک، با همان زبانِ بصریِ بقیهٔ پنل: یک کارتِ کم‌رنگ، و
     چهار انتخاب که روی صفحهٔ باریک زیر هم می‌روند نه این‌که از کادر
     بزنند بیرون. */
  .vsf{ display:grid; gap:11px; grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
    align-items:end; margin:16px 0 10px; padding:14px 16px;
    border:1px solid var(--line); border-radius:var(--r); background:var(--paper-2); }
  .vsf label{ display:flex; flex-direction:column; gap:6px; font-size:12px;
    color:var(--ink-soft); font-weight:600; }
  .vsf select{ width:100%; padding:9px 11px; font-size:12.5px;
    border:1px solid var(--line); border-radius:var(--r-sm);
    background:var(--paper-2); color:var(--ink); }
  .vsf select:focus-visible{ outline:2px solid var(--brass); outline-offset:1px; }
  /* نامِ بخش‌ها بلند است («سررسید اسناد دریافتنی از مشتری»)؛ کادر
     نباید از کارت بزند بیرون. */
  .vsf select, .vsf option{ max-width:100%; text-overflow:ellipsis; }
  .vsf .go{ display:flex; align-items:flex-end; }
  .vsf .go .btn{ width:100%; }

  /* هر اشتراک یک ردیف: چپ، چه چیزی از کِه؛ راست، به کِه و با چه
     دسترسی‌ای. همان شکلِ .orgrow تا دو فهرستِ کنار هم، دو جور به نظر
     نرسند. */
  .vsrow{ border:1px solid var(--line); border-radius:var(--r); padding:12px 15px;
    margin-bottom:9px; background:var(--paper-2);
    display:flex; align-items:center; gap:12px; flex-wrap:wrap; }
  .vsrow .ttl{ display:flex; align-items:center; gap:8px; min-width:180px; }
  .vsrow .ttl .ic{ font-size:16px; }
  .vsrow .ttl b{ font-size:14px; }
  .vsrow .flow{ display:flex; align-items:center; gap:7px; font-size:12px;
    color:var(--ink-soft); flex-wrap:wrap; }
  .vsrow .flow .p{ background:var(--white); border:1px solid var(--line);
    border-radius:999px; padding:3px 10px; }
  .vsrow .flow .ar{ color:var(--ink-faint); }
  .vsrow .w{ font-size:11.5px; padding:3px 11px; border-radius:999px;
    border:1px solid var(--line); color:var(--ink-soft); background:var(--white); }
  .vsrow .w.on{ border-color:var(--brass); color:var(--brass); font-weight:700; }
  .vsrow .gone{ color:var(--amber-ink); background:var(--amber-bg);
    border:1px solid var(--amber); border-radius:999px; padding:3px 10px; font-size:11.5px; }
  .vsrow .sp{ flex:1 1 20px; }
  .vsrow .acts{ display:flex; gap:8px; flex-wrap:wrap; }
  </style>
  <section id="tab-orgs" hidden>
    <div class="panel">
      <h2>سازمان</h2>
      <p class="sub">شرکت و بخش‌هایش را این‌جا تعریف کنید و آدم‌ها را داخلشان بگذارید.
        بعد بخش‌های مشترک به‌جای فهرستِ اسم، به یک گروه وصل می‌شوند: هر کس را به
        «مالی» اضافه کنید همان لحظه همهٔ جدول‌های مالی را می‌گیرد، و هر کس را
        بردارید دستش از همه‌شان کوتاه می‌شود.</p>
      <p class="sub">عضوِ «احیا» جدول‌های «مالی» را نمی‌بیند مگر عضوِ مالی هم باشد.
        عمدی است: با ارث‌بریِ خودکار، بعدِ سه لایه دیگر معلوم نیست چه کسی چه چیزی
        را می‌بیند.</p>
      <div id="orgTree" class="hint">…</div>
      <div class="ov-acts" style="position:static; border-top:0; padding-top:14px;">
        <button class="btn btn-main" id="orgNew">＋ گروه تازه</button>
      </div>
    </div>
  </section>

  <section id="tab-shared" hidden>
    <div class="panel">
      <h2>بخش‌های مشترک</h2>
      <p class="sub">یک جدول که چند کارتابل با هم دارند و هرکدام می‌توانند عوضش کنند —
        مثلاً فهرستِ شرکت‌ها که هم سیامک و هم علی رویش کار می‌کنند. هر تغییری که یکی
        بدهد، چند ثانیه بعد برای بقیه هم دیده می‌شود.</p>
      <p class="sub">«دیتای شخصی» این‌جا نیست و نمی‌تواند باشد: محتوایش با کلیدِ خودِ
        کاربر در مرورگر رمز می‌شود و سرور اصلاً نمی‌بیندش. مشترک کردنش یعنی پخش کردنِ
        آن کلید بین چند نفر.</p>
      <div id="shList" class="hint">…</div>
      <div class="ov-acts" style="position:static; border-top:0; padding-top:14px;">
        <button class="btn btn-main" id="shNew">＋ بخش مشترک تازه</button>
      </div>
    </div>

    <div class="panel">
      <h2>گفت‌وگوها</h2>
      <p class="sub">مثل بخشِ مشترک ساخته می‌شود — یا به یک گروهِ سازمانی وصل، یا با
        فهرستِ دستیِ کارتابل‌ها — ولی محتوایش جدول نیست، پیام است. اعضای همان گروه
        داخلِ کارتابلِ خودشان با هم حرف می‌زنند؛ هیچ‌چیز بیرون نمی‌رود و به تلگرام و
        بله هم نمی‌رسد.</p>
      <p class="sub">صدای خبرِ پیام عمداً با صدای خبرِ کارها فرق دارد، تا بی‌نگاه کردن
        معلوم باشد کدام آمده. پیام‌ها می‌مانند و فقط نویسندهٔ هر پیام می‌تواند مالِ
        خودش را بردارد — نه مدیر، نه ادمین: گفت‌وگویی که نوشته‌اش دستِ دیگری باشد،
        کسی در آن حرف نمی‌زند.</p>
      <div id="chList" class="hint">…</div>
      <div class="ov-acts" style="position:static; border-top:0; padding-top:14px;">
        <button class="btn btn-main" id="chNew">＋ گفت‌وگوی تازه</button>
      </div>
    </div>

    <div class="panel">
      <h2>اشتراکِ بخشِ یک کارتابل با یک گروه</h2>
      <p class="sub">بالا جدولی است که همین‌جا از صفر ساخته می‌شود و صاحبی ندارد.
        این‌جا بخشِ خودِ کارتابلِ یک نفر با یک گروه به اشتراک می‌رود — مثلاً
        «سرورها و بکاپ»ِ سیامک با «احیا › فنی». داده رونوشت نمی‌شود: هر تغییری که
        عضوِ گروه بدهد، در کارتابلِ صاحبِ بخش هم همان است.</p>
      <p class="sub">اجازهٔ تغییر فقط از همین‌جا داده می‌شود؛ کاربر نمی‌تواند بخشی را
        خودش بدهد یا پس بگیرد.</p>

      <div class="vsf">
        <label>کارتابلِ صاحبِ بخش
          <select id="vsOwner"></select></label>
        <label>بخش
          <select id="vsView"></select></label>
        <label>گروهِ گیرنده
          <select id="vsOrg"></select></label>
        <label class="vsf-w">دسترسی
          <select id="vsW">
            <option value="0">فقط دیدن</option>
            <option value="1">دیدن و تغییر</option>
          </select></label>
        <span class="go"><button class="btn btn-main" id="vsAdd">به اشتراک بگذار</button></span>
      </div>
      <div id="vsNote" class="hint2"></div>
      <div id="vsList" class="hint">…</div>
    </div>
  </section>

  <section id="tab-site" hidden>
    <div class="panel">
      <h2>راه‌های تماس</h2>
      <p class="sub">همین‌ها روی صفحهٔ اصلیِ سایت می‌نشینند. هرکدام را خالی بگذارید،
        از صفحه هم برداشته می‌شود.</p>
      <div class="row">
        <div class="fld"><label>تلگرام (نام کاربری یا لینک)</label>
          <input type="text" id="stTelegram" dir="ltr" placeholder="@sltech_ir" autocomplete="off" data-ascii></div>
        <div class="fld"><label>بله (نام کاربری یا لینک)</label>
          <input type="text" id="stBale" dir="ltr" placeholder="@sltech_ir" autocomplete="off" data-ascii></div>
      </div>
      <div class="row">
        <div class="fld"><label>تلفن</label>
          <input type="text" id="stPhone" dir="ltr" placeholder="۰۲۱…" autocomplete="off"></div>
        <div class="fld"><label>ایمیل</label>
          <input type="text" id="stEmail" dir="ltr" placeholder="info@sltech.ir" autocomplete="off" data-ascii></div>
      </div>
    </div>

    <div class="panel">
      <h2>پرداخت</h2>
      <p class="sub">شمارهٔ کارتی که برای خریدِ کارتابل اعلام می‌شود.</p>
      <div class="row">
        <div class="fld"><label>شمارهٔ کارت (۱۶ رقم)</label>
          <input type="text" id="stCard" dir="ltr" inputmode="numeric" placeholder="6037…" autocomplete="off" data-ascii></div>
        <div class="fld"><label>به نام</label>
          <input type="text" id="stCardName" placeholder="نام صاحب کارت" autocomplete="off"></div>
      </div>
    </div>

    <div class="panel">
      <h2>پلن‌ها و قیمت</h2>
      <p class="sub">تا شش پلن. «مدت» همان تعداد روزی است که کارتابل باز می‌ماند —
        صفر یعنی بی‌مهلت. پلنی که نامش خالی باشد ذخیره نمی‌شود.</p>
      <div id="stPlans"></div>
      <div style="margin-top:10px; display:flex; gap:8px; flex-wrap:wrap;">
        <button class="btn" id="stAddPlan">＋ پلن تازه</button>
        <button class="btn btn-brass" id="stStdPlans">پلن‌های پیشنهادی را بگذار</button>
      </div>
      <p class="sub" style="margin-top:8px;">دکمهٔ دوم دو پلنِ «شخصی» و «سازمانی» را با
        قیمت‌های توافق‌شده در فرم می‌گذارد — جای پلن‌های فعلی. تا «ذخیرهٔ تنظیمات» را
        نزنید چیزی روی سایت عوض نمی‌شود.</p>

    </div>

    <div class="panel">
      <h2>قیمتِ آپشن‌ها</h2>
      <p class="sub">هر بخشی که در قیمتِ پایه نیست، این‌قدر حساب می‌شود.
        خریدار همین عددها را در صفحهٔ خرید می‌بیند و فاکتورش هم با همین‌ها بسته می‌شود.</p>
      <div class="findbar">
        <label>قیمتِ پیش‌فرضِ هر بخش
          <input type="number" id="stExtraPrice" dir="ltr" min="0" placeholder="۲۵۰۰۰۰"></label>
        <label>سفارشی‌سازیِ یک بخش
          <input type="number" id="stCustomPrice" dir="ltr" min="0" placeholder="۴۰۰۰۰۰"></label>
        <label>قیمتِ کهنه تا چند ساعت؟
          <input type="number" id="stRatesStale" dir="ltr" min="0" max="48" step="0.5" placeholder="۱۲"></label>
      </div>
      <p class="sub" style="margin-top:10px;">وقتی فیدِ بازار می‌افتد، بخشِ «قیمت بازار»
        به‌جای خالی شدن آخرین قیمتِ سالم را با سنش نشان می‌دهد («قیمتِ ۳ ساعت پیش»).
        این‌جا می‌گویید تا کِی این کار را بکند. <b>۰</b> یعنی اصلاً قیمتِ کهنه نشان نده.</p>
      <p class="sub" style="margin-top:14px;">اگر بخشی قیمتِ جدا دارد، این‌جا بنویسید.
        خالی یعنی همان قیمتِ پیش‌فرضِ بالا. بخش‌هایی که «در قیمت» هستند رایگان‌اند و
        عددی نمی‌گیرند.</p>
      <div class="vprice" id="stViewPrices"></div>
    </div>

    <div class="panel">
      <h2>کدهای تخفیف</h2>
      <p class="sub">کد روی مبلغِ سفارش اعمال می‌شود. «درصد» از کلِ مبلغ کم می‌کند و
        «مبلغ» عددِ ثابت. سقفِ استفاده و مهلت اختیاری‌اند — خالی یعنی بی‌حد.</p>
      <div class="row">
        <div class="fld"><label>کد</label>
          <input type="text" id="cpCode" dir="ltr" placeholder="NOWRUZ" autocomplete="off" data-ascii></div>
        <div class="fld"><label>نوع</label>
          <select id="cpKind"><option value="percent">درصد</option><option value="amount">مبلغ (تومان)</option></select></div>
        <div class="fld"><label>مقدار</label>
          <input type="number" id="cpValue" dir="ltr" min="1" placeholder="۲۰"></div>
      </div>
      <div class="row" style="margin-top:8px;">
        <div class="fld"><label>حداقل خرید (اختیاری)</label>
          <input type="number" id="cpMin" dir="ltr" min="0" placeholder="۰"></div>
        <div class="fld"><label>سقف استفاده (اختیاری)</label>
          <input type="number" id="cpMax" dir="ltr" min="0" placeholder="بی‌حد"></div>
        <div class="fld"><label>مهلت به روز (اختیاری)</label>
          <input type="number" id="cpDays" dir="ltr" min="0" max="3650" placeholder="بی‌مهلت"></div>
        <div><button class="btn btn-main" id="cpSave">ثبت کد</button></div>
      </div>
      <div id="cpList" class="hint" style="margin-top:14px;">…</div>
    </div>

    <div class="panel">
      <h2>ربات‌ها</h2>
      <p class="sub">پشتیبان‌ها و پیام‌ها به هر دو ربات می‌روند. توکن یک‌طرفه ذخیره
        می‌شود: بعد از ذخیره دیگر نشان داده نمی‌شود و فقط چهار رقمِ آخرش را می‌بینید.
        برای برداشتنِ یک توکن، به‌جایش یک خط تیره <code>-</code> بنویسید.</p>
      <!-- چه چیزی از این کانال‌ها می‌رود. این خط برای یادآوری نیست،
           برای جلوگیری از فراموشی است: یک بار تلگرام برداشته شد و
           هیچ‌کس یادش نبود که کدِ بازیابیِ «دیتای شخصی» هم از همان
           می‌آمد. -->
      <p class="sub" id="botsLive" style="margin-top:6px;"></p>
      <div class="row">
        <div class="fld"><label>توکن تلگرام <span id="stTgHas" class="hint2"></span></label>
          <input type="password" id="stTgToken" dir="ltr" autocomplete="off" placeholder="خالی = دست نخورد" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div class="fld"><label>شناسهٔ گفتگوی تلگرام</label>
          <input type="text" id="stTgChat" dir="ltr" autocomplete="off" placeholder="مثلاً ۱۲۳۴۵۶۷۸" data-ascii></div>
        <div><button class="btn" id="stTgTest">پیام آزمایشی</button></div>
      </div>
      <div class="row" style="margin-top:8px;">
        <div class="fld"><label>توکن بله <span id="stBaleHas" class="hint2"></span></label>
          <input type="password" id="stBaleToken" dir="ltr" autocomplete="off" placeholder="خالی = دست نخورد" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div class="fld"><label>شناسهٔ گفتگوی بله</label>
          <input type="text" id="stBaleChat" dir="ltr" autocomplete="off" placeholder="مثلاً ۱۲۳۴۵۶۷۸" data-ascii></div>
        <div><button class="btn" id="stBaleTest">پیام آزمایشی</button></div>
      </div>
      <div class="row" style="margin-top:8px;">
        <div class="fld"><label>رباتِ قدیمیِ کارتابل <span id="stOldHas" class="hint2"></span></label>
          <input type="text" id="stOldToken" dir="ltr" autocomplete="off"
                 placeholder="خالی = دست نخورد، «-» = برداشته شود" data-ascii></div>
        <div class="fld"><label>گفتگوی رباتِ قدیمی</label>
          <input type="text" id="stOldChat" dir="ltr" readonly tabindex="-1" data-ascii></div>
      </div>
      <div class="hint">شناسهٔ گفتگو را از خودِ ربات می‌گیرید: یک پیام به ربات بدهید و
        بعد «پیام آزمایشی» را بزنید تا مطمئن شوید به همان‌جا می‌رسد.
        <br>رباتِ قدیمیِ کارتابل از صفحهٔ تنظیماتِ خودِ کارتابل‌ها گذاشته شده و پشتیبان
        <b>به آن هم</b> می‌رود؛ پس اگر توکنش مرده باشد، عوض‌کردنِ توکنِ بالا جلوی
        خطا را نمی‌گیرد. برای برداشتنش یک خط تیره بنویسید.</div>
      <div style="margin-top:14px; padding-top:14px; border-top:1px solid var(--line-soft);">
        <button class="btn" id="stHook">وصل کردن ربات‌ها به سایت</button>
        <span class="hint2" id="stHookNote" style="margin-inline-start:10px;"></span>
        <div class="hint">تا این را نزنید، پیامی که مردم به ربات می‌دهند به سایت نمی‌رسد.
          بعد از عوض کردنِ توکن هم یک‌بار دیگر بزنیدش.</div>
      </div>
    </div>

    <div style="margin:4px 0 30px;"><button class="btn btn-main" id="stSave">ذخیرهٔ تنظیمات</button></div>
  </section>

  <section id="tab-keys" hidden>
    <!-- ورودِ دومرحله‌ای. عمداً اختیاری و پیش‌فرض خاموش: اگر ربات روزی
         از کار بیفتد، صاحبِ سایت نباید پشتِ درِ خودش بماند. -->
    <div class="panel">
      <h2>ورود دومرحله‌ای</h2>
      <p class="sub">تا امروز ورود به این پنل فقط رمز بود — هرکس رمز را می‌دانست، همه‌چیز را
        داشت. با روشن کردنِ این، بعد از رمز یک کدِ شش‌رقمی به همان گفتگوی رباتی می‌رود که
        پشتیبان‌ها می‌روند؛ بی آن کد، ورود انجام نمی‌شود.</p>
      <p class="sub">اگر روزی ربات از کار افتاد و کد نرسید، از روی خودِ سرور خاموشش کنید:
        <b dir="ltr">node server/index.js --admin-2fa off</b></p>
      <div class="row">
        <div><button class="btn" id="a2faGo">…</button></div>
        <span class="n" id="a2faState"></span>
      </div>
    </div>

    <div class="panel">
      <h2>نام کاربری ادمین</h2>
      <p class="sub">با همین نام از صفحهٔ ورودِ مشترک (<b dir="ltr" class="host-here">/login</b>)
        وارد این پنل می‌شوید — همان صفحه‌ای که کاربرها هم از آن وارد کارتابلِ خودشان می‌شوند.</p>
      <div class="row">
        <div class="fld"><label>نام کاربری</label>
          <input type="text" id="auName" dir="ltr" autocomplete="off" spellcheck="false" data-ascii></div>
        <div><button class="btn btn-main" id="auGo">ذخیره</button></div>
      </div>
    </div>

    <div class="panel">
      <h2>رمز ادمین</h2>
      <p class="sub">با عوض شدنش همهٔ نشست‌های باز — روی هر دستگاهی — بسته می‌شوند.</p>
      <div class="row">
        <div class="fld"><label>رمز فعلی</label><input type="password" id="apCur" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div class="fld"><label>رمز تازه (دست‌کم ۱۰ حرف)</label><input type="password" id="apNew" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div class="fld"><label>تکرار</label><input type="password" id="apNew2" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div><button class="btn btn-main" id="apGo">عوض کن</button></div>
      </div>
    </div>

    <div class="panel">
      <h2>کلید اضطراری دیتای شخصی</h2>
      <p class="sub">دیتای شخصیِ هر کاربر با رمزِ خودش قفل است و سرور کلیدش را ندارد.
        این کلید همان تورِ اضطراری است: مرورگرِ کاربر رمزش را با «کلید عمومی» می‌پیچد،
        و باز کردنش <b>رمزِ ادمینِ خودتان</b> را می‌خواهد — همان رمزی که با آن وارد
        این پنل شدید. رمز فقط در همین مرورگر تایپ می‌شود و برای باز کردنِ کلید
        هیچ‌وقت به سرور نمی‌رسد.</p>
      <div id="escrowState" class="hint"></div>
      <div class="row" style="margin-top:10px;">
        <div class="fld"><label>رمز ادمین</label>
          <input type="password" id="ekPass" autocomplete="current-password" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div><button class="btn btn-main" id="ekGo">ساختن کلید</button></div>
      </div>
      <div class="hint"><svg class="st-ic ic-warn" aria-hidden="true"><use href="#i-warn"></use></svg> از این به بعد رمزِ ادمین دو کار می‌کند: هم درِ این پنل را باز
        می‌کند، هم این کلید را. وقتی رمزِ ادمین را عوض کنید، کلید همان‌جا خودش با
        رمزِ تازه دوباره پیچیده می‌شود. ساختنِ کلیدِ تازه اما بسته‌های قدیمی را باز
        نمی‌کند — ولی دسترسی‌تان خودش برمی‌گردد: دفعهٔ بعد که هر کاربر صندوقش را باز
        کند، مرورگرش پاکتِ تازه می‌سپارد. دیتای شخصیِ کاربرها در هیچ حالتی از دست
        نمی‌رود؛ رمزِ خودشان همیشه بازش می‌کند.</div>
    </div>

    <div class="panel">
      <h2>کلید با رمز ادمین باز نمی‌شود؟</h2>
      <p class="sub">کلیدهایی که پیش از یکی‌شدنِ رمزها ساخته شده‌اند با «عبارت عبور ادمین»ِ
        جداگانهٔ قدیمی قفل‌اند، نه با رمزِ ورود. همان عبارت را همین یک‌بار این‌جا بزنید تا
        کلید به رمزِ ادمین منتقل شود. <b>جفت‌کلید عوض نمی‌شود</b>، پس رمزهای شخصیِ
        کاربرهای فعلی از دست نمی‌رود — برعکسِ «ساختن کلید تازه».</p>
      <div class="row">
        <div class="fld"><label>رمز ادمین (همان رمزِ ورود)</label>
          <input type="password" id="mgAdmin" autocomplete="current-password" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div class="fld"><label>عبارت عبورِ قبلی</label>
          <input type="password" id="mgOld" autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
        <div><button class="btn btn-main" id="mgGo">انتقال بده</button></div>
      </div>
      <div class="hint" id="mgNote"></div>
    </div>
  </section>

  <section id="tab-log" hidden>
    <div class="panel">
      <h2>سیاههٔ کارها</h2>
      <p class="sub">صد کارِ آخر.</p>
      <div id="logBody"></div>
    </div>
  </section>
</div>

<div class="ov" id="ov" hidden><div class="ov-box" id="ovBox"></div></div>

<script>
/* دامنه را از خودِ صفحه می‌خوانیم، نه از متنِ ثابت. این‌طور اگر دامنه
   عوض شود — یا پنل روی دامنهٔ دیگری هم بالا بیاید — هر آدرسی که به
   کاربر نشان داده یا رونوشت می‌شود خودش درست است.

   جایش بالای همه‌چیز است چون «const» مثل «function» بالا نمی‌رود:
   پایین‌تر که بنویسی، کدِ بالاتر موقع اجرا به آن نمی‌رسد. */
const HOST = location.host;
const ORIGIN = location.origin;

/* ==========================================================================
   پنل ادمینِ کارتابل‌ها
   ========================================================================== */

const API = "/api/admin.planer";
let DATA = { items: [], kinds: [], jobs: [], vaultTypes: [], escrowReady: false };

async function api(path, opt = {}){
  const res = await fetch(API + path, Object.assign({
    credentials: "same-origin",
    headers: { "Content-Type": "application/json" }
  }, opt));
  let data = null;
  try{ data = await res.json(); }catch(e){}
  return { ok: res.ok, status: res.status, data: data || {} };
}

const esc = t => String(t == null ? "" : t)
  .replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;")
  .replace(/"/g,"&quot;").replace(/'/g,"&#39;");

function faDateTime(ms){
  if(!ms) return "—";
  try{
    const d = new Date(Number(ms));
    return new Intl.DateTimeFormat("fa-IR-u-ca-persian",{year:"numeric",month:"long",day:"numeric"}).format(d)
      + " — " + new Intl.DateTimeFormat("fa-IR",{hour:"2-digit",minute:"2-digit",hour12:false}).format(d);
  }catch(e){ return "—"; }
}

/* «آخرین استفاده» را نزدیک‌تر از «تاریخ» می‌خوانند: «۲ ساعت پیش»
   یک نگاه می‌خواهد، «۲۲ مهر — ۰۷:۴۳» دو تا. پس هر دو را می‌دهیم:
   عدد نزدیک در متن، تاریخِ دقیق روی tooltip. */
function seenText(ms){
  if(!ms) return "—";
  const s = Math.round((Date.now() - Number(ms)) / 1000);
  if(s < 0)      return faDateTime(ms);
  if(s < 120)    return "همین حالا";
  if(s < 3600)   return fa(Math.round(s/60)) + " دقیقه پیش";
  if(s < 86400)  return fa(Math.round(s/3600)) + " ساعت پیش";
  if(s < 7*86400)return fa(Math.round(s/86400)) + " روز پیش";
  return faDateTime(ms);
}

/* هر پیام شمارهٔ خودش را دارد: وگرنه تایمرِ پیامِ قبلی پیامِ بعدی را
   پاک می‌کرد و کار انجام‌شده بی‌جواب به نظر می‌رسید. */
let msgSeq = 0;
/* پیامِ نتیجه. دو چیزِ این تابع، فهرست را بالا و پایین می‌کرد:

   یک) هر بار صفحه را می‌کشید سرِ بالا (scrollTo) تا پیام دیده شود.
       یعنی هر «غیرفعال شد» یا «ذخیره شد»، آدم را از همان‌جایی که کار
       می‌کرد می‌پراند بالای صفحه.
   دو) کادرِ پیام داخلِ خودِ صفحه بود، پس ظاهر شدنش همهٔ فهرست را به
       اندازهٔ بلندیِ خودش هل می‌داد پایین.

   حالا کادر شناور است (position:fixed) و هیچ‌جا را هل نمی‌دهد، و
   صفحه هم سرِ جای خودش می‌ماند. */
function say(text, bad){
  const el = document.getElementById("msg");
  const mine = ++msgSeq;
  el.innerHTML = `<div class="msg ${bad?'msg-bad':'msg-ok'}">` +
    `<button type="button" class="msg-x" title="بستن" aria-label="بستن"></button>` +
    `<div class="msg-t">${text}</div></div>`;
  el.querySelectorAll("[data-copy]").forEach(b=> b.onclick = ()=> copyText(b));
  const x = el.querySelector(".msg-x");
  if(x) x.onclick = ()=> { el.innerHTML = ""; };
  if(!bad) setTimeout(()=>{ if(msgSeq === mine) el.innerHTML = ""; }, 12000);
}

/* فهرست وسطِ تازه‌سازی خالی نمی‌شود. تا دیروز هر بار که فهرستی از
   نو خوانده می‌شد، اول محتوایش با یک «…» جایگزین می‌شد: صفحه یک‌باره
   کوتاه می‌شد، جای اسکرول می‌پرید، و وقتی محتوا برمی‌گشت آدم جای
   دیگری بود. حالا فقط کم‌رنگ می‌شود و جای همه‌چیز سرِ جایش می‌ماند.

   نشانه خودش برداشته می‌شود: اولین باری که چیزی داخلِ همان کادر
   نوشته شود، یعنی کار تمام است. */
function loading(box){
  if(!box) return;
  if(!String(box.textContent || "").trim()){ box.textContent = "…"; return; }
  box.classList.add("is-busy");
  const off = ()=> box.classList.remove("is-busy");
  const mo = new MutationObserver(()=>{ off(); mo.disconnect(); });
  mo.observe(box, { childList:true, characterData:true, subtree:true });
  setTimeout(()=>{ off(); mo.disconnect(); }, 8000);
}

/* جای صفحه را نگه می‌دارد. فهرست که از نو کشیده می‌شود، کارتی که
   زیرِ دست بود باید همان‌جا بماند — نه اینکه صفحه بپرد.

   چرا یک تابع و نه «قبلش بگیر، بعدش بگذار» در هر جا: بعضی از این
   بازسازی‌ها async هستند و اگر هر کدام خودش این کار را بکند، یکی
   یادش می‌رود. */
function keepPlace(fn){
  const y = window.scrollY;
  const r = fn();
  const back = ()=>{ if(Math.abs(window.scrollY - y) > 1) window.scrollTo(0, y); };
  back();
  requestAnimationFrame(back);
  return r;
}

/* ---------- ابزارِ رمزنگاری ---------- */
const b64 = buf => btoa(String.fromCharCode(...new Uint8Array(buf)));
const unb64 = s => Uint8Array.from(atob(s), c => c.charCodeAt(0));

async function keyFrom(pass, salt, uses){
  const base = await crypto.subtle.importKey("raw", new TextEncoder().encode(pass),
    "PBKDF2", false, ["deriveKey"]);
  return crypto.subtle.deriveKey({ name:"PBKDF2", salt, iterations:150000, hash:"SHA-256" },
    base, { name:"AES-GCM", length:256 }, false, uses);
}

/* جاهایی که دامنه در خودِ HTML نوشته شده بود، همین‌جا پر می‌شوند. */
document.querySelectorAll(".host-here").forEach(el=>{ el.textContent = HOST + el.textContent; });
const _topSub = document.getElementById("topSub");
if(_topSub) _topSub.textContent = HOST;

/* ---------- قفل ورود ---------- */
let needsSetup = false;
let ADMIN_USER = "admin";

(async function gate(){
  const me = await api("/me");
  document.getElementById("loading").style.display = "none";
  if(me.ok && me.data.in){ ADMIN_USER = me.data.user || "admin"; openApp(me.data.lastLogin); return; }
  needsSetup = !!(me.data && me.data.needsSetup);
  if(needsSetup){
    document.getElementById("gateTitle").textContent = "اولین بار: نام کاربری و رمز ادمین را بگذارید";
    document.getElementById("gateSub").innerHTML =
      "تا وقتی رمزی نیست این پنل بی‌صاحب است، پس رمزِ اول با کدی گذاشته می‌شود " +
      "که فقط به همان گفتگوی رباتیِ پشتیبان‌ها می‌رود.<br>" +
      "اول کد را بگیرید، بعد کد و رمزِ تازه را این‌جا بزنید.";
    document.getElementById("gateUser").placeholder = "نام کاربریِ ادمین (پیش‌فرض admin)";
    document.getElementById("gateUser").setAttribute("autocomplete","off");
    document.getElementById("gatePass").placeholder = "رمز تازه (دست‌کم ۱۰ حرف)";
    document.getElementById("gatePass").setAttribute("autocomplete","new-password");
    document.getElementById("gatePass2").hidden = false;
    document.getElementById("gateCode").hidden = false;
    document.getElementById("gateCodeBtn").hidden = false;
    document.getElementById("gateBtn").textContent = "بگذار و وارد شو";
    document.getElementById("gateForgot").hidden = true;
    document.getElementById("gateCodeBtn").addEventListener("click", async ()=>{
      const b = document.getElementById("gateCodeBtn");
      const note = document.getElementById("gateNote");
      b.disabled = true; note.textContent = "در حال فرستادن…";
      const r = await api("/setup-code", { method:"POST", body:"{}" });
      note.textContent = r.ok
        ? "کد فرستاده شد. تا ۱۵ دقیقه معتبر است."
        : (r.data.error || "نشد.");
      b.disabled = false;
    });
  }
  document.getElementById("gate").hidden = false;
  setTimeout(()=>{ try{ document.getElementById("gateUser").focus(); }catch(e){} }, 60);

  /* رمزِ تازه فقط به رباتِ پشتیبان‌ها می‌رود، نه به این صفحه. */
  document.getElementById("gateForgot").addEventListener("click", async ()=>{
    const b = document.getElementById("gateForgot");
    const err = document.getElementById("gateErr");
    const note = document.getElementById("gateNote");
    const user = document.getElementById("gateUser").value.trim().toLowerCase();
    err.textContent = ""; note.textContent = "";
    if(!user){ err.textContent = "اول نام کاربری را بنویسید."; return; }
    if(!confirm("رمزِ تازه ساخته می‌شود و به رباتِ پشتیبان می‌رود. رمزِ فعلی از کار می‌افتد.\n\nادامه؟")) return;
    b.disabled = true; note.textContent = "در حال فرستادن…";
    const r = await api("/forgot", { method:"POST", body: JSON.stringify({ user }) });
    note.textContent = "";
    if(r.ok) note.textContent = "رمزِ تازه به " +
      ((r.data && r.data.to || []).join(" و ") || "رباتِ پشتیبان") +
      " رفت. از همان‌جا بردارید و این‌جا بزنید.";
    else err.textContent = r.data.error || "نشد.";
    b.disabled = false;
  });
})();

/* گامِ دومِ ورودِ ادمین: رمز که درست بود، سرور کدی به رباتِ پشتیبان می‌فرستد
   و همین فرم تبدیل می‌شود به کادرِ کد. */
let twoStep = false;

document.getElementById("gateForm").addEventListener("submit", async (e)=>{
  e.preventDefault();
  const user = document.getElementById("gateUser").value.trim();
  const pass = document.getElementById("gatePass").value;
  const btn = document.getElementById("gateBtn");
  const err = document.getElementById("gateErr");
  err.textContent = "";

  if(twoStep){
    const code = document.getElementById("gateCode").value.trim();
    if(!code){ err.textContent = "کد را بزنید."; return; }
    btn.disabled = true; btn.textContent = "…";
    const rc = await api("/signin/code",
      { method:"POST", body: JSON.stringify({ code: code, remember: true }) });
    if(rc.ok){ btn.textContent = "در حال باز کردن…"; setTimeout(()=> location.reload(), 600); return; }
    err.textContent = rc.data.error || "نشد.";
    btn.disabled = false; btn.textContent = "تأیید کد";
    return;
  }

  if(!pass) return;
  if(needsSetup){
    if(pass.length < 10){ err.textContent = "رمز ادمین دست‌کم ۱۰ حرف باشد."; return; }
    if(pass !== document.getElementById("gatePass2").value){ err.textContent = "تکرار رمز نمی‌خواند."; return; }
    if(!document.getElementById("gateCode").value.trim()){
      err.textContent = "اول کد را از پیامِ ربات بگیرید و این‌جا بزنید."; return; }
  } else if(!user){
    err.textContent = "نام کاربری را بنویسید."; return;
  }
  btn.disabled = true; btn.textContent = "…";
  /* یک فرم، دو مقصد: «signin» هم ادمین را می‌شناسد هم کاربرها را و
     خودش می‌گوید کجا باید رفت. */
  const r = await api(needsSetup ? "/setup" : "/signin",
    { method:"POST", body: JSON.stringify({ user: user, password: pass, remember: true,
      code: document.getElementById("gateCode").value.trim() }) });
  /* رمز درست بود ولی هنوز وارد نشده‌ایم: کد لازم است. */
  if(r.data && r.data.needCode){
    twoStep = true;
    const codeEl = document.getElementById("gateCode");
    codeEl.hidden = false;
    codeEl.placeholder = "کدِ شش‌رقمی";
    codeEl.focus();
    document.getElementById("gatePass").hidden = true;
    document.getElementById("gateUser").hidden = true;
    document.getElementById("gateNote").innerHTML =
      "کدِ ورود به " + esc((r.data.to || []).join(" و ") || "رباتِ پشتیبان") +
      " فرستاده شد.<br>ده دقیقه اعتبار دارد.";
    btn.disabled = false; btn.textContent = "تأیید کد";
    return;
  }
  if(r.ok){
    const prev = Number(r.data.lastLogin || 0);
    const note = document.getElementById("gateNote");
    /* کاربرِ عادی به کارتابلِ خودش می‌رود؛ ادمین همین صفحه را
       می‌گیرد، چون پنلش همین‌جاست. */
    if(r.data.go){
      btn.textContent = "در حال باز کردن کارتابل…";
      note.innerHTML = "خوش آمدید <b>" + esc(r.data.name || "") + "</b>" +
        (prev > 0 ? "<br>آخرین ورودِ قبلی شما: <b>" + esc(faDateTime(prev)) + "</b>" : "");
      setTimeout(()=>{ location.href = r.data.go; }, prev > 0 ? 1800 : 350);
      return;
    }
    if(prev > 0){
      note.innerHTML = "آخرین ورودِ شما به این پنل:<br><b>" + esc(faDateTime(prev)) + "</b>";
      btn.textContent = "در حال باز کردن…";
      setTimeout(()=> location.reload(), 2000);
    } else location.reload();
    return;
  }
  err.textContent = r.data.error || "نشد.";
  btn.disabled = false; btn.textContent = needsSetup ? "بگذار و وارد شو" : "ورود";
});

/* ---------- برنامه ---------- */
/* ---------------- نشانه‌های کاشی‌ها ----------------
   این چهار کاشی پیش از این با نویسه‌های یونیکد کشیده می‌شدند:
   🗂 (U+1F5C2) و ⏸ (U+23F8) و ✓ (U+2713). روی مک درست می‌آمدند و
   روی ویندوز نه — چون آن دو تای اول بدونِ «گزینشگرِ نمایشِ ایموجی»
   به شکلِ متنی خوانده می‌شوند و قلم‌های ویندوز شکلِ متنی‌شان را
   ندارند، پس مربعِ خالی می‌افتاد.

   گذاشتنِ U+FE0F هم درمانِ مطمئنی نبود: پوششِ ویندوز برای همین دو
   نویسه بین نسخه‌ها فرق می‌کند. پس شکل را خودمان می‌کشیم — SVG به
   هیچ قلمی وابسته نیست و همه‌جا یکسان می‌آید. رنگ را هم از خودِ
   کاشی می‌گیرد (currentColor)، پس حالتِ شب هم درست است. */
const svg = d =>
  '<svg viewBox="0 0 24 24" width="19" height="19" fill="none" ' +
  'stroke="currentColor" stroke-width="2" stroke-linecap="round" ' +
  'stroke-linejoin="round" aria-hidden="true" focusable="false">' + d + '</svg>';

const ICON = {
  folder: svg('<path d="M3 7a2 2 0 0 1 2-2h4l2 2h8a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>'),
  check:  svg('<path d="M20 6 9 17l-5-5"/>'),
  pause:  svg('<rect x="7" y="5" width="3.4" height="14" rx="1"/>' +
              '<rect x="13.6" y="5" width="3.4" height="14" rx="1"/>'),
  key:    svg('<circle cx="8" cy="15" r="4"/><path d="m10.9 12.1 7.5-7.5"/>' +
              '<path d="m16.5 6.5 2 2"/><path d="m19.5 3.5 2 2"/>'),
  warn:   svg('<path d="M10.3 3.9 1.8 18a2 2 0 0 0 1.7 3h17a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0z"/>' +
              '<path d="M12 9v4"/><path d="M12 17h.01"/>'),
  /* سه نشانهٔ دیگر که همین ایراد را داشتند. ⧉ (U+29C9) از همه بدتر بود:
     تنها محتوای دکمه‌های «رونوشت» است، پس روی ویندوز آن دکمه‌ها یک
     مربعِ خالی می‌شدند و معلوم نبود چه‌کاره‌اند. */
  copy:   svg('<rect x="9" y="9" width="12" height="12" rx="2"/>' +
              '<path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/>'),
  trash:  svg('<path d="M3 6h18"/><path d="M8 6V4a1 1 0 0 1 1-1h6a1 1 0 0 1 1 1v2"/>' +
              '<path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6"/>' +
              '<path d="M10 11v6"/><path d="M14 11v6"/>'),
  archive: svg('<rect x="2" y="4" width="20" height="5" rx="1"/>' +
               '<path d="M4 9v10a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9"/><path d="M10 13h4"/>')
};


/* نشانه‌های تازه از نقشِ یکجای آیکن‌ها می‌آیند (navicons) — همان نقشی
   که کارتابل هم از آن می‌خواند. پس پنل و کارتابل یک دست آیکن دارند و
   هیچ شکلکی به قلمِ سیستم وابسته نیست. */
const SP = id => {
  var v = String(id == null ? "" : id);
  if (/^\s*</.test(v)) return v;                  /* از قبل خودش نشانه است */
  if (!/^[a-z0-9-]+$/.test(v)) v = "file";        /* نامِ ناجور، نه <use>ِ پوک */
  return '<svg class="st-ic ic-' + v + '" aria-hidden="true"><use href="#i-' + v + '"></use></svg>';
};

function openApp(lastLogin){
  /* پنهان‌کردن کافی نیست، باید از صفحه برود.
     دلیلش یک ایرادِ واقعی بود که کاربر دید: تا وقتی کادرِ رمزِ این فرم
     در صفحه بماند، کروم یک «فرمِ ورود» می‌بیند و دنبالِ کادرِ نام
     کاربری می‌گردد. فرم که پنهان است، نزدیک‌ترین کادرِ متنیِ دیده‌شده
     را برمی‌دارد — یعنی کادرِ جستجو — و نامِ کاربریِ ذخیره‌شده را
     داخلش می‌ریزد. بارِ اولِ ورود به پنل، «admin» توی جستجو می‌نشست.

     همان کاری که صفحهٔ ورودِ کارتابل‌ها می‌کند: گره می‌ماند (جاهایی به
     وجودش تکیه شده) ولی محتوایش می‌رود. خروج هم صفحه را reload می‌کند،
     پس این فرم دیگر لازم نیست. */
  const g = document.getElementById("gate");
  g.hidden = true;
  /* میان‌بُرهای نشانهٔ برنامه با «#report» و مانندش می‌آیند. یک پله
     تأخیر، تا سربرگ‌ها رسم شده باشند. */
  setTimeout(tabFromHash, 0);
  try{ g.innerHTML = ""; }catch(e){}
  document.getElementById("app").hidden = false;
  /* ورودِ قبلی به زنگوله می‌رود، نه به نوارِ گذرا: آن نوار ۱۲ ثانیه
     بعد می‌رفت و اگر آدم سرش جای دیگری بود، هیچ‌وقت نمی‌دیدش. */
  BELL_LOGIN = lastLogin || 0;
  setupTheme();
  setupBell();
  setupTabs();
  setupNew();
  setupKeys();
  setupSite();
  setupArticles();
  loadPlanners();
}

function setupTheme(){
  const btn = document.getElementById("themeBtn");
  const cur = ()=> document.documentElement.getAttribute("data-theme")
    || (window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");
  /* آیکنِ برداری، پس innerHTML نه textContent */
    const paint = ()=> btn.innerHTML = cur()==="dark"
      ? '<svg class="st-ic ic-sun" aria-hidden="true"><use href="#i-sun"></use></svg>'
      : '<svg class="st-ic ic-moon" aria-hidden="true"><use href="#i-moon"></use></svg>';
  paint();
  btn.addEventListener("click", ()=>{
    const next = cur()==="dark" ? "light" : "dark";
    document.documentElement.setAttribute("data-theme", next);
    try{ localStorage.setItem("admin-planer:theme", next); }catch(e){}
    paint();
  });
}

function setupTabs(){
/* ---------- ورودِ دومرحله‌ای ---------- */
async function loadA2fa(){
  const btn = document.getElementById("a2faGo");
  const st  = document.getElementById("a2faState");
  if(!btn) return;
  const r = await api("/ops");       /* همان‌جا وضعیتش هم می‌آید */
  const on = !!(r.ok && r.data.twofa);
  btn.textContent = on ? "خاموش کن" : "روشن کن";
  btn.className = on ? "btn" : "btn btn-main";
  if(st) st.innerHTML = on
    ? "<b>روشن است</b> — بعد از رمز، کد هم لازم است."
    : "خاموش است — ورود فقط با رمز.";
  btn.onclick = async ()=>{
    btn.disabled = true;
    const rr = await api("/admin2fa", { method:"POST", body: JSON.stringify({ on: !on }) });
    btn.disabled = false;
    if(!rr.ok){ say(rr.data.error || "نشد.", true); return; }
    say(rr.data.on ? "روشن شد. از این به بعد کد هم لازم است." : "خاموش شد.");
    loadA2fa();
  };
}

/* ---------- حالِ نگهداری ----------
   «آخرین پشتیبان» جایی در پنل نبود و تنها راهِ فهمیدنش رفتن روی
   سرور بود. حالا همین‌جا نوشته می‌شود، و اگر کهنه باشد قرمز. */
async function loadOps(){
  const el = document.getElementById("opsLine");
  if(!el) return;
  const r = await api("/ops");
  if(!r.ok){ el.textContent = ""; return; }
  const b = r.data.backup;
  /* «هنوز خبری نیست» یک وضعیتِ خنثی است، نه خرابی. قرمزش می‌کردیم و
     ادمین فکر می‌کرد چیزی شکسته. رنگِ هشدار برای وقتی می‌ماند که
     پشتیبان واقعاً نرفته باشد. */
  if(!b || !b.at){ el.innerHTML = '<b style="color:var(--ink-soft)">پشتیبانِ خودکار: هنوز خبری نیست</b>'; return; }
  const mins = Math.round((r.data.now - b.at) / 60000);
  const late = mins > 200 || b.ok === false;
  el.innerHTML = (late ? '<b style="color:var(--bad,#A6222B)">' : '<b>') +
    "آخرین پشتیبانِ خودکار: " + faDateTime(b.at) + "</b>" +
    (b.size ? " — " + esc(b.size) : "") +
    (b.hourly != null ? "، " + fa(b.hourly) + " نسخهٔ ساعتی" : "") +
    (b.files ? "، " + fa(b.files) + " پیوست" : "") +
    (late ? ' <svg class="st-ic ic-warn" aria-hidden="true"><use href="#i-warn"></use></svg>' : '');
}

/* ---------- خبرهای کارتابل ----------
   تغییرهای تازهٔ خودِ کارتابل این‌جا به‌شکلِ پیش‌نویس می‌آیند و تا
   ادمین نفرستدشان، هیچ کاربری نمی‌بیندشان. */
async function loadNews(){
  const box = document.getElementById("nwList");
  if(!box) return;
  box.textContent = "…";
  const r = await api("/news");
  if(!r.ok){ box.textContent = "نشد خواند."; return; }
  const items = r.data.items || [];
  if(!items.length){ box.textContent = "خبری نیست."; return; }
  box.innerHTML = items.map(n=>`
    <div class="nwrow ${n.status === "sent" ? "sent" : ""}" data-id="${esc(n.id)}">
      <div class="top">
        <input class="ic" data-f="icon" maxlength="4" value="${esc(n.icon||"")}">
        <input class="ti" data-f="title" value="${esc(n.title||"")}">
        <span class="st ${n.status === "sent" ? "sent" : ""}">${n.status === "sent" ? "فرستاده شد" : "پیش‌نویس"}</span>
        <span class="when">${n.sent_at ? faDateTime(n.sent_at) : ""}</span>
      </div>
      <textarea data-f="body">${esc(n.body||"")}</textarea>
      <div class="acts">
        <button class="btn btn-sm" data-save="1">ذخیره</button>
        ${n.status === "sent"
          ? '<button class="btn btn-sm btn-ghost" data-unsend="1">پس بگیر</button>'
          : '<label><input type="checkbox" data-push="1"> اعلانِ گوشی هم بفرست</label>' +
            '<button class="btn btn-sm" data-send="1">ارسال به همه</button>'}
        <button class="btn btn-sm btn-ghost" data-del="1">پاک کن</button>
      </div>
    </div>`).join("");
}

function nwRowData(row){
  const g = f => (row.querySelector('[data-f="'+f+'"]')||{}).value || "";
  return { id: row.dataset.id, icon: g("icon"), title: g("title"), body: g("body") };
}

document.addEventListener("click", async e=>{
  const row = e.target.closest ? e.target.closest(".nwrow[data-id]") : null;
  if(!row) return;
  const id = row.dataset.id;
  if(e.target.closest("[data-save]")){
    const r = await api("/news", { method:"POST", body: JSON.stringify(nwRowData(row)) });
    say(r.ok ? "متنِ خبر ذخیره شد." : (r.data.error || "نشد."), !r.ok);
    return;
  }
  if(e.target.closest("[data-send]")){
    if(!confirm("این خبر برای همهٔ کارتابل‌ها فرستاده شود؟")) return;
    /* اول متنِ همین لحظه ذخیره می‌شود، بعد می‌رود: وگرنه ادمین متن را
       عوض می‌کرد و نسخهٔ قبلی می‌رفت. */
    await api("/news", { method:"POST", body: JSON.stringify(nwRowData(row)) });
    const push = !!(row.querySelector('[data-push]')||{}).checked;
    const r = await api("/news/" + encodeURIComponent(id) + "/send",
      { method:"POST", body: JSON.stringify({ push }) });
    say(r.ok ? ("فرستاده شد." + (r.data.pushed ? " اعلانِ گوشی برای " + fa(r.data.pushed) + " کارتابل." : ""))
             : (r.data.error || "نشد."), !r.ok);
    loadNews();
    return;
  }
  if(e.target.closest("[data-unsend]")){
    const r = await api("/news/" + encodeURIComponent(id) + "/unsend", { method:"POST", body:"{}" });
    say(r.ok ? "پس گرفته شد — از این به بعد کسی نمی‌بیندش." : "نشد.", !r.ok);
    loadNews();
    return;
  }
  if(e.target.closest("[data-del]")){
    if(!confirm("این خبر پاک شود؟")) return;
    const r = await api("/news/" + encodeURIComponent(id), { method:"DELETE" });
    say(r.ok ? "پاک شد." : "نشد.", !r.ok);
    loadNews();
  }
});

  document.querySelectorAll(".tabs button").forEach(b=>{
    b.addEventListener("click", ()=>{
      document.querySelectorAll(".tabs button").forEach(x=> x.classList.toggle("active", x===b));
      /* فهرست از خودِ دکمه‌ها می‌آید، نه از یک آرایهٔ دستی — وگرنه هر
         سربرگِ تازه یادش می‌رفت و بخشش باز نمی‌شد. */
      document.querySelectorAll(".tabs button").forEach(x=>{
        const sec = document.getElementById("tab-" + x.dataset.tab);
        if(sec) sec.hidden = (x !== b);
      });
      if(b.dataset.tab === "log") loadLog();
      if(b.dataset.tab === "msgs") loadMessages();
      if(b.dataset.tab === "news") loadNews();
      if(b.dataset.tab === "articles") loadArticles();
      if(b.dataset.tab === "orders") loadOrders();
      if(b.dataset.tab === "report") loadReport();
      if(b.dataset.tab === "shared"){ loadShared(); loadChat(); loadVShares(); }
      if(b.dataset.tab === "orgs") loadOrgs();
    });
  });
  loadOps();
  loadA2fa();
  const nwa = document.getElementById("nwAdd");
  if(nwa) nwa.addEventListener("click", async ()=>{
    const g = id => (document.getElementById(id)||{}).value || "";
    const r = await api("/news", { method:"POST", body: JSON.stringify(
      { icon: g("nwIcon"), title: g("nwTitle"), body: g("nwBody") }) });
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    ["nwIcon","nwTitle","nwBody"].forEach(id=>{ const el=document.getElementById(id); if(el) el.value=""; });
    say("پیش‌نویس ساخته شد — تا نفرستیدش کسی نمی‌بیندش.");
    loadNews();
  });
  const shn = document.getElementById("shNew");
  if(shn) shn.addEventListener("click", ()=> shForm(null));
  const chn = document.getElementById("chNew");
  if(chn) chn.addEventListener("click", ()=> chForm(null));
  const ogn = document.getElementById("orgNew");
  if(ogn) ogn.addEventListener("click", ()=> orgForm(null));
  setupVsAdd();

  /* ---- پشتیبانِ همهٔ کارتابل‌ها ----
     فهرست را سرور همان لحظه از پایگاه‌داده می‌خواند، پس کارتابلی که
     همین امروز ساخته شده هم داخلش هست — جایی ثبت‌نام نمی‌خواهد. */
  const bkAll = document.getElementById("bkAll");
  if(bkAll) bkAll.addEventListener("click", async ()=>{
    const n = (DATA.items || []).filter(x=> !x.disabled).length;
    if(!confirm("پشتیبانِ " + fa(n) + " کارتابل در یک زیپ ساخته و همین حالا فرستاده شود؟")) return;
    bkAll.disabled = true;
    bkNote("در حال ساختن… چند لحظه طول می‌کشد.");
    const r = await api("/backup/all", { method:"POST" });
    bkAll.disabled = false;
    if(!r.ok){ bkNote(r.data.error || "نشد.", "bad"); return; }
    bkNote("رفت — " + fa(r.data.count) + " کارتابل، " +
           fa(Math.round(r.data.size / 1024)) + " کیلوبایت، به " + (r.data.to || []).join(" و ") +
           ((r.data.failed || []).length ? " (نرسید: " + r.data.failed.join(" — ") + ")" : ""), "good");
  });
  const bkDl = document.getElementById("bkAllDl");
  if(bkDl) bkDl.addEventListener("click", ()=>{
    bkNote("در حال ساختن… فایل خودش دانلود می‌شود.");
    location.href = API + "/backup/all";
    setTimeout(()=> bkNote(""), 6000);
  });
  document.getElementById("logoutBtn").addEventListener("click", async ()=>{
    await api("/logout", { method:"POST" });
    location.reload();
  });
}

/* ---------- زنگوله ----------
   هر چه ادمین باید بداند یک‌جا جمع می‌شود: پشتیبانِ دیشب، کارتابلی که
   مهلتش دارد تمام می‌شود، کلیدِ اضطراری که گذاشته نشده. پیش از این
   این‌ها پراکنده بودند — یکی خطِ قرمزِ بالای فهرست، یکی نوارِ سبزِ
   گذرا که ۱۲ ثانیه بعد می‌رفت، و بقیه اصلاً جایی گفته نمی‌شدند.

   «هشدار» شمرده می‌شود و نقطهٔ قرمز می‌گیرد؛ «خبر» فقط نوشته می‌شود. */
let BELL_LOGIN = 0;

function bellItems(){
  const out = [];
  /* هر خبر یک کلید دارد، و کلید از محتوایش ساخته می‌شود: خبری که عوض
     شود کلیدِ تازه دارد و دوباره شمرده می‌شود، و خبری که همان است
     بعد از «همه را دیدم» دیگر شمرده نمی‌شود. بی این، شمارنده روی
     چیزی مثل «کلیدِ اضطراری گذاشته نشده» برای همیشه گیر می‌کرد. */
  const add = (kind, icon, title, body, key, go) =>
    out.push({ kind, icon, title, body, key: key || (kind + "|" + title), go });

  /* پیام‌های پشتیبانیِ خوانده‌نشده — بالاترین خبر، چون کسی منتظرِ
     جواب است. زدنش تبِ «پیام‌ها» را باز می‌کند. */
  const mn = DATA.msgNews;
  if(mn && Number(mn.n))
    add("info", "chat", PLU.pick(mn.n, "پیامِ تازهٔ پشتیبانی", "پیام‌های تازهٔ پشتیبانی"),
      PLU.n(mn.n, "پیامِ خوانده‌نشده") + (mn.last ? " — " + faDateTime(mn.last) : ""),
      "msg|" + mn.n + "|" + (mn.last || 0), ()=> goBellTab("msgs"));

  /* خطاهای برنامه. تا دیروز هیچ‌جا دیده نمی‌شدند و فقط در journald
     می‌نشستند؛ حالا سرویس پیام می‌دهد و این‌جا هم شمرده می‌شوند.
     کلید از شمارشان ساخته می‌شود تا خطای تازه دوباره دیده شود. */
  const ae = DATA.appErrors;
  if(ae && Number(ae.kinds)){
    const t = (ae.top || [])[0] || {};
    add("warn", "warn", "خطای سرور در ۲۴ ساعت گذشته",
      PLU.n(ae.kinds, "جور خطا") + "، " + PLU.n(ae.total, "بار") +
      (t.path ? " — بیشترین: " + t.method + " " + t.path : "") +
      (t.msg ? " (" + t.msg + ")" : ""),
      "apperr|" + ae.kinds + "|" + ae.total);
  }

  /* پشتیبانِ همگانی */
  const b = DATA.backupAll;
  const goBk = ()=> goBellTab("list", "bkAll");
  if(b && b.at){
    const when = faDateTime(b.at);
    /* پشتیبان شبانه است. اگر چند شب خبری نشود یعنی چیزی خوابیده —
       کرون، سرویس، یا خودِ ساختِ زیپ. تا امروز همان «پشتیبان رفت» با
       تاریخِ کهنه می‌نشست و کسی تاریخ را نمی‌خواند؛ سکوت شبیهِ سلامت
       بود. حالا بعد از دو شب خودش می‌گوید. */
    const nights = Math.floor((Date.now() - b.at) / 864e5);
    if(b.ok && nights >= 2){
      add("warn", "clock", "پشتیبان " + fa(nights) + " روز است نرفته",
        "آخرین نوبتِ موفق: " + when + ". پشتیبان هر شب می‌رود، پس یعنی " +
        "چیزی خوابیده — از «پشتیبان همین حالا» امتحان کنید.",
        "bk-stale|" + nights, goBk);
    }
    if(b.ok){
      add("ok", "zip", "پشتیبان رفت",
        when + " — " + fa(b.count || 0) + " کارتابل، " +
        fa(Math.round((b.size || 0) / 1024)) + " کیلوبایت",
        "bk-ok|" + b.at, goBk);
      if((b.failed || []).length)
        add("warn", "warn", PLU.pick((b.failed || []).length,
              "یکی از ربات‌ها نگرفت", "چند ربات نگرفتند"),
          (b.failed || []).join(" و "), "bk-failed|" + b.at,
          ()=> goBellTab("site"));
      if((b.noHtml || []).length)
        add("warn", "warn", PLU.pick((b.noHtml || []).length,
              "این کارتابل صفحهٔ HTML نداشت", "این کارتابل‌ها صفحهٔ HTML نداشتند"),
          (b.noHtml || []).join("، "), "bk-nohtml|" + b.at, goBk);
    } else {
      add("bad", "ban", "پشتیبان نرفت",
        when + " — " + (b.error || "بی‌دلیلِ ثبت‌شده"), "bk-bad|" + b.at, goBk);
    }
  } else {
    add("warn", "zip", "هنوز پشتیبانی ثبت نشده",
      "اولین نوبت که برود، همین‌جا می‌آید.", "bk-none", goBk);
  }

  /* پشتیبانِ هر کارتابل، جدا از همگانی. دکمهٔ «پشتیبان» داخلِ خودِ
     کارتابل هم همین راه را می‌رود، و اگر نیمه‌کاره بماند تنها جایی که
     می‌شد فهمید، همان کانالی بود که نگرفته. */
  (DATA.items || []).forEach(p=>{
    const lb = p.lastBackup;
    if(!lb || !lb.at) return;
    const who = p.name || p.slug;
    if(lb.ok === false)
      add("bad", "ban", "پشتیبانِ " + who + " نرفت",
        faDateTime(lb.at) + " — " + (lb.error || "بی‌دلیلِ ثبت‌شده"),
        "pbk-bad|" + p.slug + "|" + lb.at, ()=> goBellTab("site"));
    else if((lb.failed || []).length)
      add("warn", "warn", "پشتیبانِ " + who + " به همهٔ ربات‌ها نرسید",
        "نرسید به: " + (lb.failed || []).join(" و ") + " — " + faDateTime(lb.at),
        "pbk-part|" + p.slug + "|" + lb.at, ()=> goBellTab("site"));
  });

  /* مهلتِ کارتابل‌ها */
  const now = Date.now(), DAY = 864e5;
  const over = [], soon = [];
  (DATA.items || []).forEach(p=>{
    if(!p.until) return;
    if(p.until < now) over.push(p.name || p.slug);
    else if(p.until - now < 7 * DAY) soon.push((p.name || p.slug) + " — " + fa(Math.ceil((p.until - now) / DAY)) + " روز");
  });
  /* کلید از نامِ کارتابل‌ها ساخته می‌شود نه از تعدادِ روزِ مانده،
     وگرنه هر روز همان خبر تازه حساب می‌شد. */
  if(over.length) add("bad", "clock", PLU.pick(over.length, "مهلتش تمام شده", "مهلتشان تمام شده"), over.join("، "),
    "exp-over|" + over.slice().sort().join("|"), ()=> goBellPlanner(over[0]));
  if(soon.length) add("warn", "clock", PLU.pick(soon.length, "مهلتش نزدیک است", "مهلتشان نزدیک است"), soon.join("، "),
    "exp-soon|" + soon.map(x=> x.split(" — ")[0]).sort().join("|"),
    ()=> goBellPlanner(String(soon[0] || "").split(" — ")[0]));

  /* تلاشِ ناموفقِ ورود — رمزِ اشتباه */
  const bp = [];
  (DATA.items || []).forEach(p=>{
    const x = p.badPass;
    if(x && Number(x.n)) bp.push((p.name || p.slug) + ": " + PLU.n(x.n, "بار"));
  });
  const abp = DATA.adminBadPass;
  if(abp && Number(abp.n)) bp.push("پنلِ ادمین: " + PLU.n(abp.n, "بار"));
  if(bp.length){
    /* آخرین تلاش، از هرکدام که تازه‌تر است */
    const last = [...(DATA.items || []).map(p=> p.badPass), abp]
      .filter(x=> x && Number(x.n)).reduce((m,x)=> Math.max(m, Number(x.at) || 0), 0);
    add("warn", "lock", "تلاشِ ناموفقِ ورود",
      bp.join("، ") + (last ? " — " + faDateTime(last) : ""),
      "badpass|" + bp.join("|"),
      ()=> goBellPlanner(String(bp[0] || "").split(":")[0]));
  }

  /* کلیدِ اضطراری */
  if(!DATA.escrowReady)
    add("warn", "key", "کلیدِ اضطراری گذاشته نشده",
        "بی آن، رمزِ فراموش‌شدهٔ کاربر باز نمی‌شود.",
        "escrow-missing", ()=> goBellTab("keys", "escrowState"));

  /* ورودِ قبلی — خبرِ محض است و جایی برای رفتن ندارد */
  if(BELL_LOGIN) add("info", "unlock", "ورودِ قبلی شما", faDateTime(BELL_LOGIN),
    "login|" + BELL_LOGIN);

  return out;
}

/* ---------- خبرهای دیده‌شده ----------
   در همین مرورگر نگه داشته می‌شوند. پنلِ ادمین جای دادهٔ کاربر نیست
   که بشود این را کنارِ بقیه ذخیره کرد، و «دیدمش» هم چیزی نیست که
   ارزشِ یک جدولِ تازه روی سرور را داشته باشد. */
/* زمانِ تازه‌ترین پیامِ رسیده را «خوانده» می‌کند. عددِ خودِ پیام را
   می‌فرستیم نه «همین حالا»: اگر وسطِ باز بودنِ تب پیامی برسد، نباید
   ناخوانده‌خورده شود. */
async function markMessagesSeen(items){
  const upto = (items || []).reduce((m, x)=>
    Math.max(m, Number(x && x.created) || 0), 0);
  if(!upto) return;
  if(DATA.msgNews && Number(DATA.msgNews.since) >= upto) return;
  try{
    await api("/messages/seen",
      { method:"POST", body: JSON.stringify({ upto }) });
  }catch(e){ return; }
  DATA.msgNews = { n: 0, last: upto, since: upto };
  bellPaint();
  paintMsgBadge();
}

/* نشانِ کوچکِ کنارِ سربرگِ «پیام‌ها» — تا بی‌باز کردنِ زنگوله هم
   پیدا باشد. */
function paintMsgBadge(){
  const btn = document.querySelector('.tabs button[data-tab="msgs"]');
  if(!btn) return;
  const n = Number((DATA.msgNews || {}).n) || 0;
  let dot = btn.querySelector(".tab-n");
  if(!n){ if(dot) dot.remove(); return; }
  if(!dot){
    dot = document.createElement("span");
    dot.className = "tab-n";
    btn.appendChild(dot);
  }
  dot.textContent = fa(n);
}

/* ---------- «برو همان‌جا» ----------
   خبری که جایی برای رفتن دارد باید با یک زدن آدم را ببرد همان‌جا.
   پیش از این، زدنِ خبر هیچ کاری نمی‌کرد و آدم باید خودش می‌گشت. */
/* ---------- باز کردنِ یک سربرگ از روی نشانی ----------
   میان‌بُرهای نشانهٔ برنامه (فشارِ طولانی روی آیکن) «/login#report» و
   مانندش را باز می‌کنند. بی این، هر سه میان‌بُر همان سربرگِ پیش‌فرض را
   می‌آوردند — یعنی ظاهراً کار می‌کردند و عملاً نه.
   سودِ دومش: حالا می‌شود به یک سربرگ لینک داد یا نشانکش کرد. */
function tabFromHash(){
  const v = String(location.hash || "").replace(/^#/, "");
  if(!v || !/^[a-z]+$/.test(v)) return;
  const btn = document.querySelector('.tabs button[data-tab="' + v + '"]');
  /* «اگر از قبل باز نیست»: زدنِ دوبارهٔ دکمه یعنی یک بار رسمِ بی‌دلیلِ
     همان جدول‌ها. */
  if(btn && !btn.classList.contains("active")) btn.click();
}
window.addEventListener("hashchange", tabFromHash);

function goBellTab(tab, focusId){
  const btn = document.querySelector('.tabs button[data-tab="' + tab + '"]');
  if(btn) btn.click();
  if(!focusId) return;
  setTimeout(()=>{
    const el = document.getElementById(focusId);
    if(!el) return;
    el.scrollIntoView({ behavior:"smooth", block:"center" });
    el.classList.add("bell-flash");
    setTimeout(()=> el.classList.remove("bell-flash"), 2400);
  }, 180);
}
/* کارتِ یک کارتابل در فهرست — با نامی که در متنِ خبر آمده */
function goBellPlanner(name){
  goBellTab("list");
  const want = String(name || "").trim();
  setTimeout(()=>{
    const cards = [...document.querySelectorAll('#tab-list [data-slug]')];
    const row = cards.find(c=> c.getAttribute("data-slug") === want) ||
      cards.find(c=> (c.querySelector("h3,h4,.p-name") || {}).textContent &&
                     (c.querySelector("h3,h4,.p-name").textContent || "").indexOf(want) >= 0);
    const el = row || document.getElementById("tab-list");
    if(!el) return;
    el.scrollIntoView({ behavior:"smooth", block:"center" });
    if(row){
      row.classList.add("bell-flash");
      setTimeout(()=> row.classList.remove("bell-flash"), 2400);
    }
  }, 220);
}

const BELL_SEEN_KEY = "sl-admin-bell-seen";
function bellSeen(){
  try{ const v = JSON.parse(localStorage.getItem(BELL_SEEN_KEY) || "[]");
       return Array.isArray(v) ? v : []; }catch(e){ return []; }
}
function bellMarkAll(items){
  try{
    const keep = bellSeen();
    items.forEach(i=>{ if(keep.indexOf(i.key) < 0) keep.push(i.key); });
    localStorage.setItem(BELL_SEEN_KEY, JSON.stringify(keep.slice(-240)));
  }catch(e){ /* مرورگرِ بسته‌دست — همان یک‌بار نشان می‌دهد و بس */ }
}

function bellPaint(){
  const list = document.getElementById("bellList");
  const dot = document.getElementById("bellDot");
  if(!list) return;
  const items = bellItems();
  const seen = bellSeen();
  const unseen = items.filter(i=> seen.indexOf(i.key) < 0);
  /* شمارنده فقط نخوانده‌ها را می‌شمارد — همین است که دیگر روی یک
     عددِ همیشگی گیر نمی‌کند. */
  dot.hidden = !unseen.length;
  dot.textContent = unseen.length ? fa(unseen.length) : "";
  /* هر خبر زدنی است، چه جایی برای رفتن داشته باشد چه نه: زدنش
     دستِ‌کم یعنی «همین یکی را خواندم». پیکانِ کوچک فقط روی آن‌هایی
     می‌آید که جایی برای رفتن دارند — به‌جای یک خطِ نوشتهٔ اضافه. */
  list.innerHTML = items.length ? items.map((i, n)=>`
    <div class="bell-item b-${i.kind}${seen.indexOf(i.key) < 0 ? "" : " b-seen"}${i.go ? " b-go" : ""}"
         data-bi="${n}" role="button" tabindex="0">
      <span class="bi">${SP(i.icon)}</span>
      <div class="bt"><b>${esc(i.title)}</b><p>${esc(i.body)}</p></div>
      ${i.go ? `<span class="bar">›</span>` : ""}
    </div>`).join("")
    : `<div class="bell-empty">فعلاً خبری نیست.</div>`;
  const sb = document.getElementById("bellSeenAll");
  if(sb) sb.disabled = !unseen.length;

  /* زدنِ خبر: همان یکی «دیده‌شده» می‌شود — و اگر جایی برای رفتن
     داشت، پنجره بسته می‌شود و می‌رویم همان‌جا. وگرنه پنجره باز
     می‌ماند تا آدم ببیند که همان یکی کم‌رنگ شد. */
  const hit = (el)=>{
    const i = items[Number(el.getAttribute("data-bi"))];
    if(!i) return;
    bellMarkAll([i]);
    if(typeof i.go === "function"){
      const pop = document.getElementById("bellPop");
      if(pop) pop.hidden = true;
      const bb = document.getElementById("bellBtn");
      if(bb) bb.setAttribute("aria-expanded", "false");
      try{ i.go(); }catch(e){ }
    }
    bellPaint();
  };
  list.querySelectorAll("[data-bi]").forEach(el=>{
    /* کلیک به سندِ بالا نمی‌رسد: آن‌جا هر کلیکِ بیرونِ پنجره پنجره را
       می‌بندد، و چون همین پایین فهرست از نو کشیده می‌شود، این گره تا
       آن لحظه دیگر داخلِ پنجره نیست و «بیرون» حساب می‌شد. */
    el.addEventListener("click", (e)=>{ e.stopPropagation(); hit(el); });
    el.addEventListener("keydown", (e)=>{
      if(e.key === "Enter" || e.key === " "){ e.preventDefault(); hit(el); }
    });
  });
}

function setupBell(){
  const btn = document.getElementById("bellBtn");
  const pop = document.getElementById("bellPop");
  if(!btn || !pop) return;
  const close = ()=>{ pop.hidden = true; btn.setAttribute("aria-expanded","false"); };
  btn.addEventListener("click", (e)=>{
    e.stopPropagation();
    const open = pop.hidden;
    if(open) bellPaint();
    pop.hidden = !open;
    btn.setAttribute("aria-expanded", open ? "true" : "false");
  });
  document.getElementById("bellX").addEventListener("click", close);
  const seenBtn = document.getElementById("bellSeenAll");
  if(seenBtn) seenBtn.addEventListener("click", ()=>{ bellMarkAll(bellItems()); bellPaint(); });
  /* کلیکِ بیرون و Esc می‌بندندش — وگرنه روی موبایل باز می‌ماند و
     جلوی بقیهٔ صفحه را می‌گیرد. */
  document.addEventListener("click", (e)=>{ if(!pop.hidden && !pop.contains(e.target)) close(); });
  document.addEventListener("keydown", (e)=>{ if(e.key === "Escape") close(); });
}

/* ---------- فهرست ---------- */
/* یادداشتِ زیرِ دکمه‌های پشتیبان. هم setupTabs از آن استفاده می‌کند هم
   loadPlanners، پس این‌جاست نه داخلِ یکی از آن دو. */
function bkNote(t, cls){
  const el = document.getElementById("bkAllNote");
  if(!el) return;
  el.textContent = t || "";
  el.className = "bk-note" + (cls ? " " + cls : "");
}

/* آخرین تلاشِ پشتیبانِ همگانی — چه رفته باشد چه نه. پیش از این،
   پشتیبانی که نمی‌رفت هیچ ردی نمی‌گذاشت و کسی نمی‌فهمید چرا چیزی
   نیامده. */
function bkLast(){
  /* متنش حالا داخلِ زنگوله است. این‌جا فقط یک خطِ کوتاه می‌ماند تا
     کسی که روی همین صفحه ایستاده بداند آخرین نوبت چه شد. */
  bellPaint();
  const b = DATA.backupAll;
  if(!b || !b.at) return;
  /* «رفت ولی نه به همه‌جا» نباید تیکِ سبز بگیرد: تا دیروز همین یک خط
     سبز بود و فقط زنگوله می‌دانست که یکی از ربات‌ها نگرفته. */
  const half = b.ok && ((b.partial) || (b.failed || []).length);
  if(half)
    bkNote("آخرین پشتیبان رفت، ولی نه به همه‌جا — " + faDateTime(b.at) +
           " · نرسید به: " + (b.failed || []).join(" | "), "warn");
  else
    bkNote(b.ok ? "آخرین پشتیبان: " + faDateTime(b.at) + " ✓"
                : "آخرین پشتیبان نرفت — " + faDateTime(b.at), b.ok ? "good" : "bad");
}

async function loadPlanners(){
  const r = await api("/planners");
  if(!r.ok){ say(r.data.error || "فهرست نیامد.", true); return; }
  DATA = r.data;
  fillSelect("nJob", [{id:"",label:"— بدون چک‌لیست آماده —"}].concat(DATA.jobs));
  renderKindPicker();
  renderNewViews();
  renderPlanners();
  renderEscrowState();
  paintMsgBadge();
  bkLast();
}

function fillSelect(id, items){
  const el = document.getElementById(id);
  if(!el || el.options.length) return;
  el.innerHTML = items.map(i=>`<option value="${esc(i.id)}">${esc(i.label)}</option>`).join("");
}

function kindLabel(k){ const f = DATA.kinds.find(x=>x.id===k); return f ? f.label : k; }
function kindIcon(k){ const f = DATA.kinds.find(x=>x.id===k); return SP((f && f.icon) || 'folder'); }
function featLabel(id){
  if(id.startsWith("view:")){
    const v = Object.values(DATA.views||{}).flat().find(x=>x.id===id.slice(5));
    return v ? v.label : id.slice(5);
  }
  const f = (DATA.features||[]).find(x=>x.id===id);
  return f ? f.label : id;
}

/* ---------- مهلت، به تاریخ ----------
   آدم «تا پانزدهم آذر» را در ذهن دارد، نه «۳۷ روز». خانه‌ها تاریخ
   می‌گیرند و همین‌جا به لحظه تبدیل می‌شوند — پایانِ همان روز، نه
   نیمه‌شبِ آغازش، وگرنه روزی که انتخاب شده خودش مهلت نداشت. */
function untilText2(ms){
  try{ return window.DatePick ? DatePick.fromStamp(ms) : ""; }catch(e){ return ""; }
}
/* خروجی: عدد (۰ یعنی بی‌مهلت) یا null اگر نوشته‌شده ولی تاریخ نبود */
function untilValue(id){
  const el = document.getElementById(id);
  if(!el) return 0;
  const txt = String(el.value || "").trim();
  if(!txt) return 0;
  let d = null;
  try{ d = DatePick.parse(txt); }catch(e){ d = null; }
  if(!d) return null;
  return DatePick.toStamp(d.jy, d.jm, d.jd);
}

/* مهلتِ کارتابل: چند روز مانده، یا کِی تمام شد. */
function daysLeft(until){
  if(!until) return null;
  /* همان گردکردنی که کارتابل‌ها هم می‌کنند، تا دو جا دو عدد نگویند. */
  if(until <= Date.now()) return 0;
  return Math.max(1, Math.round((until - Date.now()) / 86400000));
}
function untilText(p){
  const d = daysLeft(p.until);
  if(d === null) return "بی‌مهلت";
  if(d <= 0) return "تمام شد — " + esc(faDateTime(p.until));
  /* خودِ تاریخ هم می‌آید، نه فقط شمارِ روز: مهلت را با تاریخ
     می‌گذاریم، پس با تاریخ هم باید دیده شود. */
  const dt = untilText2(p.until);
  return "‏" + fa(d) + " روز مانده" + (dt ? " — تا " + esc(dt) : "");
}

function renderStats(){
  const n = DATA.items.length;
  const off = DATA.items.filter(p=>p.closed).length;
  const keys = DATA.items.filter(p=>p.hasEscrow).length;
  const tile = (cls, ic, v, l) =>
    `<div class="stat ${cls}"><div class="si">${ic}</div>
      <div class="sv"><div class="n">${v}</div><div class="l">${l}</div></div></div>`;
  document.getElementById("stats").innerHTML =
    tile("s-all", ICON.folder, fa(n), "کارتابل") +
    tile("s-on",  ICON.check,  fa(n-off), "فعال") +
    tile("s-off", ICON.pause,  fa(off), "غیرفعال") +
    /* این یکی هم عدد است مثل سه‌تای دیگر. قبلاً متن بود («ساخته شده»)
       و ریتمِ کاشی‌ها را می‌شکست. */
    tile("s-key", DATA.escrowReady ? ICON.key : ICON.warn,
      DATA.escrowReady ? fa(keys) : "—",
      DATA.escrowReady ? "رمز شخصی نزد شما" : "کلید اضطراری نیست");
}

/* عددهای فارسی — همان چیزی که در کارتابل‌ها هم دیده می‌شود */
function fa(n){ return String(n).replace(/[0-9]/g, d=>"۰۱۲۳۴۵۶۷۸۹"[d]); }
function jobLabel(j){ const f = DATA.jobs.find(x=>x.id===j); return f ? f.label : ""; }

function renderPlanners(){
  return keepPlace(()=> renderPlannersNow());
}
function renderPlannersNow(){
  const wrap = document.getElementById("plist");
  const items = DATA.items;
  const cnt = document.getElementById("plistCount");
  if(cnt) cnt.textContent = fa(items.length) + " کارتابل";
  wrap.innerHTML = items.map(p=>`
    <div class="pcard k-${esc(p.kind)}${p.closed?' off':''}" data-slug="${esc(p.slug)}">
      <div class="pc-head">
        <div class="pc-ic">${kindIcon(p.kind)}</div>
        <div style="min-width:0;flex:1;">
          <h3>${esc(p.name)}
            <span class="pill pill-${esc(p.kind)}">${esc(kindLabel(p.kind))}</span>
            ${p.core ? `<span class="pill pill-builtin">اصلی</span>` : ``}
            ${p.disabled ? `<span class="pill pill-off">غیرفعال</span>`
              : (p.until && daysLeft(p.until) <= 0)
                ? `<span class="pill pill-off">مهلت تمام</span>`
                : (p.until && daysLeft(p.until) <= 7)
                  ? `<span class="pill pill-builtin">${fa(daysLeft(p.until))} روز مانده</span>` : ``}</h3>
          <div class="urlrow">
            <a class="url" href="${esc(p.url)}" target="_blank" rel="noopener">${esc(HOST)}${esc(p.url)}</a>
            <button class="copy" data-copy="${esc(ORIGIN)}${esc(p.url)}"
              title="رونوشتِ آدرس">${ICON.copy}</button>
          </div>
        </div>
      </div>
      <!-- پیش از این همهٔ این‌ها یک فهرستِ هفت‌ردیفیِ برچسب/مقدار
           بودند: برچسبِ ۱۱۲پیکسلی سمتِ راست، مقدار سمتِ چپ، هر ردیف
           یک خط. یعنی نصفِ عرضِ کارت برچسب بود، ارتفاعش هفت خط، و
           مقدارهای بلند با «…» بریده می‌شدند. چهار ردیف هم همیشه
           می‌آمدند، حتی وقتی مقدارشان «—» بود.

           حالا دو دسته‌اند. کوتاه‌ها (زمان، بله/نه) نشان می‌شوند و
           کنارِ هم می‌نشینند — همان حرف در یک‌سوم ارتفاع. بلندها
           (فهرستِ بخش‌ها و دسترسی‌ها) تمامِ عرض را می‌گیرند با برچسبِ
           ریز بالایشان، پس دیگر بریده نمی‌شوند. -->
      <div class="facts">
        ${[
          ['نام کاربری', `<span dir="ltr">${esc(p.user || p.slug)}</span>` +
            `<button class="copy" data-copy="${esc(p.user || p.slug)}" ` +
            `title="رونوشتِ نام کاربری">${ICON.copy}</button>`, 'f-user'],
          ['مقصد بله', `<span dir="ltr">${esc(p.bale || p.phone || "—")}</span>`,
            (p.bale || p.phone) ? '' : 'f-dim'],
          ['آخرین استفاده', esc(seenText(p.lastSeen)),
            p.lastSeen ? '' : 'f-dim', p.lastSeen ? faDateTime(p.lastSeen) : ''],
          ['ورود با رمز', esc(faDateTime(p.lastLogin)), p.lastLogin ? '' : 'f-dim'],
          ['رمز شخصی نزد شما', p.hasEscrow ? 'بله' : '—', p.hasEscrow ? 'f-yes' : 'f-dim'],
          ['مهلت', untilText(p),
            p.until && daysLeft(p.until) <= 7 ? 'f-warn' : 'f-dim'],
          /* «هیچ پیامی نیامد» دو معنی دارد؛ این ردیف می‌گوید کدام. */
          ['خلاصهٔ صبحگاهی', digestText(p), digestTone(p),
            DATA.digestLog ? faDateTime(DATA.digestLog.at) : '']
        ].map(r => `<div class="f ${r[2] || ''}"` +
            (r[3] ? ` title="${esc(r[3])}"` : '') +
            `><i>${r[0]}</i><b>${r[1]}</b></div>`).join('')}
      </div>
      ${[
          ['چک‌لیست آماده', p.job ? esc(jobLabel(p.job)) : ''],
          ['بخش‌های شخصی', (p.vault||[]).length
            ? esc((p.vault||[]).map(v=>v.title).join("، ")) : ''],
          ['بخش‌های کارتابل', ((DATA.views||{})[p.kind]||[]).length
            ? ((p.views||[]).length
                ? esc(((DATA.views||{})[p.kind]||[])
                    .filter(v=> (p.views||[]).includes(v.id)).map(v=>v.label).join("، "))
                : 'هیچ‌کدام')
            : ''],
          ['دسترسی‌های بسته', (p.off||[]).length
            ? esc((p.off||[]).map(featLabel).join("، ")) : '']
        ].filter(r => r[1] !== '' && r[1] != null)
         .map(r => `<div class="longrow"><i>${r[0]}</i><p>${r[1]}</p></div>`)
         .join('')}
      <div class="acts">
        <!-- «ویرایش» کارِ هر روز است و بقیه گاه‌به‌گاه. وقتی پنج دکمهٔ
             هم‌وزن کنارِ هم بنشینند، چشم باید هر بار هر پنج‌تا را
             بخواند تا همان یکی را پیدا کند. -->
        <button class="btn btn-main" data-edit="${esc(p.slug)}">ویرایش</button>
        <button class="btn" data-pw="${esc(p.slug)}">رمز ورود</button>
        <button class="btn" data-creds="${esc(p.slug)}"
          title="فرستادنِ نام کاربری و رمز برای خودِ این شخص، با بله">ارسال مشخصات</button>
        <button class="btn" data-vpw="${esc(p.slug)}" title="رمز دیتای شخصی">رمز شخصی</button>
        <button class="btn${p.hasReadOnly ? ' btn-on' : ''}" data-ropw="${esc(p.slug)}"
          title="رمزی که فقط می‌بیند و چیزی را عوض نمی‌کند">${
            p.hasReadOnly ? "رمز خواندن ✓" : "رمز خواندن"}</button>
        ${p.tfa ? `<button class="btn btn-on" data-tfaoff="${esc(p.slug)}"
          title="تأیید دو مرحله‌ای روشن است — اگر پشتِ در مانده، از همین‌جا خاموشش کنید">دو مرحله‌ای ✓</button>` : ``}
        ${((DATA.views||{})[p.kind]||[]).some(v=> v.id === "veeam")
          ? `<button class="btn" data-vee="${esc(p.slug)}" title="کلیدِ اسکریپتِ گزارشِ Veeam">کلید Veeam</button>` : ``}
        ${p.builtin ? `` : `<button class="btn ${p.closed?'btn-on':'btn-off'}" data-off="${esc(p.slug)}">${
          p.closed ? "فعال کن" : "غیرفعال"}</button>`}
        ${p.builtin || p.core ? `` : `<button class="btn btn-danger btn-ic" data-del="${esc(p.slug)}" title="حذف کامل این کارتابل">${ICON.trash}</button>`}
      </div>
    </div>`).join("") || `<div class="panel" style="text-align:center;color:var(--ink-faint);">
      هنوز کارتابلی نیست. از سربرگ «کارتابل تازه» شروع کنید.</div>`;
  renderStats();
  wrap.querySelectorAll("[data-copy]").forEach(b=> b.onclick = ()=> copyText(b));

  wrap.querySelectorAll("[data-edit]").forEach(b=> b.onclick = ()=> openEdit(b.dataset.edit));
  wrap.querySelectorAll("[data-pw]").forEach(b=> b.onclick = ()=> resetLoginPassword(b.dataset.pw));
  wrap.querySelectorAll("[data-creds]").forEach(b=> b.onclick = ()=> openSendCreds(b.dataset.creds));
  wrap.querySelectorAll("[data-vpw]").forEach(b=> b.onclick = ()=> openVaultReset(b.dataset.vpw));
  wrap.querySelectorAll("[data-ropw]").forEach(b=> b.onclick = ()=> readOnlyPassword(b.dataset.ropw));
  wrap.querySelectorAll("[data-tfaoff]").forEach(b=> b.onclick = ()=> twoStepOff(b.dataset.tfaoff));
  wrap.querySelectorAll("[data-vee]").forEach(b=> b.onclick = ()=> openVeeamKey(b.dataset.vee));
  wrap.querySelectorAll("[data-off]").forEach(b=> b.onclick = ()=> toggleState(b.dataset.off));
  wrap.querySelectorAll("[data-del]").forEach(b=> b.onclick = ()=> openDelete(b.dataset.del));
}

/* ---------- خلاصهٔ صبحگاهی در کارت ----------
   سه حالت باید از هم جدا بماند: خاموش، «رفت»، و «چیزی نبود». حالتِ
   چهارم — «کار اصلاً اجرا نشده» — همان نبودنِ گزارش است و «—» نشان
   داده می‌شود، نه «مرتب». */
function digestRow(p){
  const lg = DATA.digestLog;
  if(!lg || !Array.isArray(lg.rows)) return null;
  return lg.rows.find(r=> r.slug === p.slug) || null;
}
function digestText(p){
  if((p.digest||{}).off) return "خاموش";
  const r = digestRow(p);
  if(!r) return "—";
  if(r.skipped) return esc(r.skipped);
  if(r.error) return "نرفت";
  if(r.quiet || !r.n) return "چیزی نبود";
  return fa(r.n) + " مورد";
}
function digestTone(p){
  if((p.digest||{}).off) return "f-dim";
  const r = digestRow(p);
  if(!r) return "f-dim";
  if(r.error) return "f-warn";
  if(r.quiet || !r.n) return "f-dim";
  return "f-yes";
}

const find = slug => DATA.items.find(p=>p.slug===slug);
/* نامِ خواندنیِ یک کارتابل. سه جا همین «پیدا کن، اگر بود نامش وگرنه
   خودِ slug» نوشته شده بود. */
const nameOf = slug => { const p = find(slug); return (p && p.name) || slug; };
/* یک ردیفِ تیک‌خور در .shpick — سه جا همین مارک‌آپ ساخته می‌شد و باید
   با CSSِ .shpick هم‌قدم می‌ماند. */
const pickRow = (slug, checked) =>
  '<label><input type="checkbox" value="' + esc(slug) + '"' + (checked ? " checked" : "") + '>' +
  '<span>' + esc(nameOf(slug)) + '</span>' +
  '<span class="kk" dir="ltr">' + esc(slug) + '</span></label>';
const pickList = (slugs, isOn) => slugs.length
  ? slugs.map(sg => pickRow(sg, isOn(sg))).join("")
  : '<div class="hint">هنوز کارتابلی نیست.</div>';

/* رونوشت — قبلاً باید آدرس یا رمز را دستی انتخاب می‌کردید. */
async function copyText(btn){
  const t = btn.dataset.copy;
  try{
    if(navigator.clipboard && window.isSecureContext) await navigator.clipboard.writeText(t);
    else {
      const ta = document.createElement("textarea");
      ta.value = t; ta.style.position = "fixed"; ta.style.opacity = "0";
      document.body.appendChild(ta); ta.select();
      document.execCommand("copy"); ta.remove();
    }
    const was = btn.textContent;
    btn.textContent = "✓"; btn.classList.add("done");
    setTimeout(()=>{ btn.textContent = was; btn.classList.remove("done"); }, 1400);
  }catch(e){ /* بعضی مرورگرها اجازه نمی‌دهند — همان متن روی صفحه هست */ }
}

/* ---------- پنجره ---------- */
function openOverlay(html){
  const box = document.getElementById("ovBox");
  box.classList.remove("inv");   /* وگرنه پنجرهٔ بعدی هم پهنِ فاکتور می‌ماند */
  box.innerHTML = html;
  document.getElementById("ov").hidden = false;
}
function closeOverlay(){ document.getElementById("ov").hidden = true; }
document.getElementById("ov").addEventListener("click", e=>{
  if(e.target.id === "ov") closeOverlay();
});

/* ---------- ویرایش ---------- */
function sectionRow(sec){
  const types = DATA.vaultTypes.map(t=>
    `<option value="${esc(t.id)}" ${sec.type===t.id?"selected":""}>${esc(t.label)}</option>`).join("");
  return `<div class="secrow" data-sec>
    <select class="stype">${types}</select>
    <input class="stitle" type="text" value="${esc(sec.title||"")}"
      placeholder="عنوان بخش (لازم)" autocomplete="off">
    <input class="scols" type="text" value="${esc((sec.cols||[]).join("، "))}"
      placeholder="ستون‌ها با ، جدا شوند (فقط جدول دل‌خواه)">
    <input class="sid" type="hidden" value="${esc(sec.id||"")}">
    <button type="button" class="x" title="بردار">✕</button>
  </div>`;
}

function openEdit(slug){
  const p = find(slug);
  if(!p) return;
  const jobs = [{id:"",label:"— بدون چک‌لیست آماده —"}].concat(DATA.jobs);
  openOverlay(`
    <h2>ویرایش «${esc(p.name)}»</h2>
    <p class="sub">${p.builtin ? "این کارتابل هنوز در جدول نیست، پس فقط دیده می‌شود." : esc(HOST)+esc(p.url)}</p>
    <div class="row">
      <div class="fld"><label>نام</label><input type="text" id="eName" value="${esc(p.name)}"></div>
      <div class="fld"><label>نام کاربری</label>
        <input type="text" id="eUser" dir="ltr" autocomplete="off" spellcheck="false"
          value="${esc(p.user || p.slug)}" ${p.builtin ? "disabled" : ""} data-ascii></div>
      <div class="fld"><label>مهلت تا تاریخِ</label>
        <input type="text" id="eUntil" data-date autocomplete="off"
          value="${p.until ? esc(untilText2(p.until)) : ""}"
          placeholder="بی‌مهلت — برای مهلت‌دار کردن، تاریخ را انتخاب کنید"></div>
      <div class="fld"><label>شغل (چک‌لیست آماده)</label><select id="eJob">${
        jobs.map(j=>`<option value="${esc(j.id)}" ${p.job===j.id?"selected":""}>${esc(j.label)}</option>`).join("")
      }</select></div>
      <div class="fld"><label>گفتگوی خلاصهٔ صبحگاهی (خالی = ربات‌های سایت)</label>
        <input type="text" id="eDigest" dir="ltr" autocomplete="off" spellcheck="false"
          value="${esc((p.digest||{}).chat || "")}" placeholder="شناسهٔ عددیِ گفتگو" data-ascii></div>
    </div>
    <label class="feat${(p.digest||{}).off ? ' closed' : ''}" style="margin-top:4px;">
      <input type="checkbox" id="eDigestOn" ${(p.digest||{}).off ? "" : "checked"}>
      <span><span class="ft">خلاصهٔ صبحگاهی برایش برود</span><br>
        <span class="fn">هر روز صبح، کارهای عقب‌افتاده و سررسیدهای نزدیکِ همین کارتابل.
          اگر چیزی نباشد پیامی نمی‌رود. «دیتای شخصی» هیچ‌وقت در این پیام نمی‌آید.</span></span>
    </label>
    <p class="hint" style="margin-top:6px;">چیزی که فقط ساعتِ هفتِ صبح اجرا می‌شود،
      عملاً امتحان نمی‌شود. با این دکمه همین حالا یک خلاصه می‌رود — با همان
      تنظیماتِ <b>ذخیره‌شده</b>، نه آنچه در کادرِ بالا تایپ شده.
      <button type="button" class="btn" id="eDigestNow"
        style="margin-inline-start:8px;">ارسالِ آزمایشی</button></p>
    <p class="hint">${p.until
      ? "این کارتابل " + (daysLeft(p.until) > 0
          ? "تا " + esc(faDateTime(p.until)) + " باز است و بعدش خودش بسته می‌شود."
          : "مهلتش " + esc(faDateTime(p.until)) + " تمام شده و الان بسته است.") +
        " برای برداشتنِ مهلت، صفر بزنید."
      : "بی‌مهلت است. اگر عددی بزنید، از همین حالا شمرده می‌شود و سرِ روزِ آخر خودش بسته می‌شود."}</p>

    <p class="sub" style="margin-top:18px;">کاربر به کدام بخش‌ها دسترسی داشته باشد —
      تیکِ برداشته‌شده یعنی آن بخش برایش بسته است و نه می‌بیندش نه می‌تواند
      از راهِ دیگری بازش کند.</p>
    <div class="feats">${(DATA.features||[]).map(f=>`
      <label class="feat${(p.off||[]).includes(f.id) ? ' closed' : ''}">
        <input type="checkbox" data-feat="${esc(f.id)}" ${(p.off||[]).includes(f.id) ? "" : "checked"}>
        <span><span class="ft">${esc(f.label)}</span><br>
          <span class="fn">${esc(f.note||"")}</span></span>
      </label>`).join("")}</div>

    ${(((DATA.views||{})[p.kind])||[]).length ? `
    <p class="sub" style="margin-top:18px;">کدام بخش‌های خودِ کارتابل را ببیند —
      داشبورد، چک‌لیست، برنامهٔ روزانه، راهنما و تنظیمات همیشه هستند.</p>
    <div class="feats">${(((DATA.views||{})[p.kind])||[]).map(v=>`
      <label class="feat${(p.views||[]).includes(v.id) ? '' : ' closed'}">
        <input type="checkbox" data-view="${esc(v.id)}"
          ${(p.views||[]).includes(v.id) ? "checked" : ""}>
        <span><span class="ft">${esc(v.label)}</span></span>
      </label>`).join("")}</div>` : ``}

    <p class="sub" style="margin-top:18px;">بخش‌های «دیتای شخصی» — برداشتنِ یک بخش
      محتوایش را پاک نمی‌کند؛ فقط از چشمِ کاربر پنهان می‌شود و با برگرداندنش
      دوباره پیدا می‌شود.</p>
    <div id="eSecs">${(p.vault||[]).map(sectionRow).join("")}</div>
    <button type="button" class="btn" id="eAddSec">＋ بخش تازه</button>
    <div class="ov-acts">
      ${p.builtin ? "" : `<button class="btn btn-main" id="eSave">ذخیره</button>`}
      <button class="btn" id="eCancel">بستن</button>
    </div>
    <div class="gate-err" id="eErr"></div>`);

  /* عمداً از تنظیماتِ ذخیره‌شده می‌رود، نه از کادرِ همین پنجره: اگر
     شناسه‌ای که هنوز ذخیره نشده را امتحان کنیم، «رفت» چیزی را ثابت
     نمی‌کند — فردا صبح همان شناسهٔ قدیمی به کار می‌رود. */
  document.getElementById("eDigestNow").onclick = async (e)=>{
    const b = e.currentTarget;
    b.disabled = true; b.textContent = "می‌فرستد…";
    const r = await api("/planners/" + slug + "/digest", { method:"POST", body:"{}" });
    b.disabled = false; b.textContent = "ارسالِ آزمایشی";
    if(!r.ok){ document.getElementById("eErr").textContent = r.data.error || "نشد."; return; }
    document.getElementById("eErr").textContent = "";
    say(r.data.note || "فرستاده شد.");
  };

  const wire = ()=>{
    document.querySelectorAll("#eSecs .x").forEach(x=>
      x.onclick = ()=> { x.closest("[data-sec]").remove(); });
    document.querySelectorAll("#eSecs .stitle").forEach(i=>
      i.oninput = ()=>{ i.classList.remove("bad");
        document.getElementById("eErr").textContent = ""; });
  };
  wire();
  document.getElementById("eAddSec").onclick = ()=>{
    document.getElementById("eSecs").insertAdjacentHTML("beforeend",
      sectionRow({ id:"", type:"table", title:"", cols:[] }));
    wire();
    /* مکان‌نما می‌رود داخلِ عنوان، چون همان است که لازم است. */
    const rows = document.querySelectorAll("#eSecs [data-sec] .stitle");
    const last = rows[rows.length - 1];
    if(last){ last.focus(); last.scrollIntoView({ block:"nearest" }); }
  };
  document.querySelectorAll(".feat input").forEach(inp=>{
    inp.onchange = ()=> inp.closest(".feat").classList.toggle("closed", !inp.checked);
  });
  document.getElementById("eCancel").onclick = closeOverlay;
  const save = document.getElementById("eSave");
  if(save) save.onclick = async ()=>{
    const secs = [];
    const used = new Set();
    document.querySelectorAll("#eSecs .stitle").forEach(i=> i.classList.remove("bad"));
    for(const row of document.querySelectorAll("#eSecs [data-sec]")){
      const box = row.querySelector(".stitle");
      const title = box.value.trim();
      /* قبلاً ردیفِ بی‌عنوان بی‌صدا دور ریخته می‌شد و ادمین خیال می‌کرد
         بخش ساخته شده ولی «پریده». حالا می‌گوید کدام ردیف. */
      if(!title){
        box.classList.add("bad");
        box.focus();
        box.scrollIntoView({ block:"nearest" });
        document.getElementById("eErr").textContent =
          "برای هر بخش یک عنوان بنویسید — ردیفِ بی‌عنوان ذخیره نمی‌شود.";
        return;
      }
      const type = row.querySelector(".stype").value;
      let id = row.querySelector(".sid").value.trim();
      if(!id){
        /* شناسه فقط یک‌بار ساخته می‌شود و بعد دست نمی‌خورد: داده‌ی هر بخش
           زیر همین شناسه نشسته، پس عوض کردنش یعنی گم کردنِ محتوا. */
        id = "s" + Date.now().toString(36) + Math.random().toString(36).slice(2,6);
      }
      if(used.has(id)) continue;
      used.add(id);
      const cols = row.querySelector(".scols").value.split(/[،,]/).map(c=>c.trim()).filter(Boolean);
      secs.push(Object.assign({ id, type, title }, type==="table" && cols.length ? { cols } : {}));
    }
    if(!secs.length){ document.getElementById("eErr").textContent = "دست‌کم یک بخش باید بماند."; return; }
    save.disabled = true;
    /* فقط تیک‌های همین پنجره — نه هرچه در کلِ صفحه هست. و «فهرستِ
       خالی» فرستاده نمی‌شود: این بلوک شرطی است و اگر رندر نشده باشد،
       صفرتا تیک یعنی «نمی‌دانم»، نه «همه را ببند». همین یک جا بود که
       یک بارِ ذخیره، بخش‌های یک کارتابل را می‌برد. */
    const ov = document.getElementById("ovBox");
    const featBoxes = Array.from(ov.querySelectorAll(".feat input[data-feat]"));
    const viewBoxes = Array.from(ov.querySelectorAll(".feat input[data-view]"));
    const off = featBoxes.length
      ? featBoxes.filter(i=> !i.checked).map(i=> i.dataset.feat) : undefined;
    const views = viewBoxes.length
      ? viewBoxes.filter(i=> i.checked).map(i=> i.dataset.view) : undefined;
    if(viewBoxes.length && !views.length){
      document.getElementById("eErr").textContent =
        "دست‌کم یک بخشِ کارتابل باید باز بماند.";
      save.disabled = false; return;
    }
    /* خالی یعنی بی‌مهلت؛ تاریخ یعنی تا پایانِ همان روز */
    const until = untilValue("eUntil");
    if(until === null){
      document.getElementById("eErr").textContent = "تاریخِ مهلت را از تقویم انتخاب کنید.";
      save.disabled = false; return;
    }
    const r = await api("/planners/" + slug, { method:"PUT", body: JSON.stringify({
      name: document.getElementById("eName").value.trim(),
      user: document.getElementById("eUser").value.trim().toLowerCase(),
      job: document.getElementById("eJob").value,
      off, views, vault: secs, until,
      digest: { chat: document.getElementById("eDigest").value.trim(),
                off: !document.getElementById("eDigestOn").checked }
    })});
    save.disabled = false;
    if(!r.ok){ document.getElementById("eErr").textContent = r.data.error || "نشد."; return; }
    closeOverlay();
    say("ذخیره شد.");
    loadPlanners();
  };
}

/* ---------- رمز ورود ---------- */
async function resetLoginPassword(slug){
  const p = find(slug);
  if(!p) return;
  const typed = prompt(
    "رمز تازهٔ ورود برای «" + p.name + "».\n" +
    "خالی بگذارید تا خودش یک رمزِ قوی بسازد.\n\n" +
    "⚠️ با این کار هر دستگاهی که وارد مانده بیرون می‌افتد. " +
    "دیتای کارتابل و دیتای شخصی دست نمی‌خورند.");
  if(typed === null) return;
  const r = await api("/planners/" + slug + "/password",
    { method:"POST", body: JSON.stringify({ password: typed.trim() }) });
  if(!r.ok){ say(r.data.error || "نشد.", true); return; }
  say("رمزِ ورودِ «" + esc(p.name) + "» عوض شد:<br><code>" + esc(r.data.password) + "</code>" +
      ` <button class="copy" data-copy="${esc(r.data.password)}" title="رونوشت">${ICON.copy}</button><br>` +
      "همین حالا جایی یادداشتش کنید — بعد از بستنِ این پیام دیگر هیچ‌جا نیست.");
  loadPlanners();
}

/* ---------- رمزِ فقط‌خواندنی ----------
   برای وقتی که باید جدولی را دستِ کسی داد بی‌آنکه بتواند عوضش کند.
   دو حالت دارد: اگر رمزی هست، می‌شود برش داشت؛ وگرنه گذاشته می‌شود. */
/* تنها کاری که مدیر با تأیید دو مرحله‌ای می‌کند: خاموش‌کردن.
   روشن‌کردنش دستِ خودِ صاحبِ کارتابل است، چون آن‌جا یک پیامِ آزمایشی
   می‌رود و تا نرسد روشن نمی‌شود. این‌جا فقط راهِ برگشت است: کسی که
   بله‌اش از کار افتاده پشتِ در می‌ماند. */
async function twoStepOff(slug){
  const p = find(slug);
  if(!p) return;
  if(!confirm("تأیید دو مرحله‌ای «" + p.name + "» خاموش شود؟\n\n" +
    "بعدش فقط با رمز وارد می‌شود. خودش می‌تواند دوباره روشنش کند.")) return;
  const r = await api("/planners/" + encodeURIComponent(slug) + "/tfa", { method:"DELETE" });
  if(!r.ok){ toast(r.data.error || "نشد.", false); return; }
  toast("خاموش شد.");
  await load();
}

async function readOnlyPassword(slug){
  const p = find(slug);
  if(!p) return;
  if(p.hasReadOnly){
    if(!confirm("رمزِ خواندنِ «" + p.name + "» برداشته شود؟\n\n" +
      "هر کسی که با آن وارد مانده بیرون می‌افتد. رمزِ اصلی و خودِ " +
      "دیتا دست نمی‌خورند.")) return;
    const r = await api("/planners/" + slug + "/ropassword", { method:"DELETE" });
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    say("رمزِ خواندنِ «" + esc(p.name) + "» برداشته شد.");
    loadPlanners();
    return;
  }
  const typed = prompt(
    "رمزِ فقط‌خواندنی برای «" + p.name + "».\n" +
    "خالی بگذارید تا خودش یک رمزِ قوی بسازد.\n\n" +
    "با این رمز همه‌چیزِ کارتابل دیده می‌شود ولی هیچ‌چیز عوض نمی‌شود — " +
    "نه ردیفی اضافه می‌شود، نه حذف، نه ذخیره. «دیتای شخصی» هم مثل " +
    "همیشه رمزِ خودش را می‌خواهد.");
  if(typed === null) return;
  const r = await api("/planners/" + slug + "/ropassword",
    { method:"POST", body: JSON.stringify({ password: typed.trim() }) });
  if(!r.ok){ say(r.data.error || "نشد.", true); return; }
  say("رمزِ خواندنِ «" + esc(p.name) + "»:<br><code>" + esc(r.data.password) + "</code>" +
      ` <button class="copy" data-copy="${esc(r.data.password)}" title="رونوشت">${ICON.copy}</button><br>` +
      "با همان نامِ کاربریِ این کارتابل وارد می‌شود. " +
      "همین حالا یادداشتش کنید — بعد از بستنِ این پیام دیگر هیچ‌جا نیست.");
  loadPlanners();
}

/* ---------- ارسال مشخصات ----------
   نام کاربری و رمز را تا حالا دستی جایی می‌نوشتیم و برای کاربر
   می‌فرستادیم. این پنجره همان متن را با رباتِ بله می‌فرستد.

   رمز درهم‌شده ذخیره می‌شود، پس سرور نمی‌تواند رمزِ فعلی را بخواند و
   خودش داخلِ متن بگذارد. دو راهِ صادق می‌ماند:
     • رمزی که خودتان گذاشته‌اید را بنویسید — سرور با درهمِ ذخیره‌شده
       می‌سنجدش و اگر یکی نبود پیام را نمی‌فرستد. پس هیچ‌وقت رمزی که
       کار نمی‌کند دستِ کاربر نمی‌رسد.
     • «رمزِ تازه بگذار» را بزنید — همان لحظه رمز گذاشته می‌شود و
       بعد پیام می‌رود. بهایش این است که هر دستگاهی که وارد مانده
       بیرون می‌افتد. */
const credsText = (user, pass) => [
  "سلام دوست عزیز 🌹", "",
  "برای استفاده از سایت پلنر از لینک زیر وارد شو:", "",
  "🔗 https://sltech.ir/", "",
  "👤 یوزر: " + user,
  "🔑 پسورد: " + pass, "",
  "📱💻 سایت هم با گوشی و هم با کامپیوتر قابل استفاده‌ست.", "",
  "موفق باشی 😊"
].join("\n");

function openSendCreds(slug){
  const p = find(slug);
  if(!p) return;
  const user = p.user || p.slug;
  const dest = p.bale || p.phone || "";

  openOverlay(`
    <h2>ارسال مشخصات — ${esc(p.name)}</h2>
    <p class="sub">نام کاربری و رمزِ ورود با <b>بله</b> برای خودِ همین شخص فرستاده
      می‌شود — همان متنی که پایین می‌بینید.</p>
    ${DATA.baleReady ? `` : `<div class="hint" style="color:var(--red)">
      توکنِ رباتِ بله گذاشته نشده، پس پیامی نمی‌رود. اول سربرگِ «سایت» را پر کنید.</div>`}
    <div class="row">
      <div class="fld"><label>نام کاربری</label>
        <input type="text" id="scUser" dir="ltr" value="${esc(user)}" disabled></div>
      <div class="fld"><label>رمز ورود</label>
        <input type="text" id="scPass" dir="ltr" autocomplete="off" spellcheck="false"
          placeholder="همان رمزی که خودتان گذاشته‌اید" data-ascii></div>
      <div class="fld"><label>مقصد بله — شمارهٔ موبایل یا شناسهٔ گفتگو</label>
        <input type="text" id="scDest" dir="ltr" autocomplete="off" spellcheck="false"
          value="${esc(dest)}" placeholder="۰۹۱۲۱۲۳۴۵۶۷" data-ascii></div>
    </div>
    <label class="feat" id="scResetBox" style="margin-top:4px;display:flex;">
      <input type="checkbox" id="scReset">
      <span><span class="ft">رمزِ تازه بگذار</span><br>
        <span class="fn">رمزِ بالا همان لحظه روی کارتابل نشانده می‌شود — خالی بگذارید
        تا خودش یکی قوی بسازد. هر دستگاهی که وارد مانده بیرون می‌افتد.</span></span>
    </label>
    <p class="hint">با شمارهٔ موبایل فقط وقتی می‌رود که آن شخص یک‌بار رباتِ بله را باز
      کرده و شماره‌اش را داده باشد؛ وگرنه بله راهی برای رساندنِ پیام ندارد و باید
      شناسهٔ گفتگویش را نوشت. مقصدی که کار کند یادِ همین کارتابل می‌ماند.</p>
    <div class="hint2" style="margin-top:14px;">پیش‌نمایشِ پیام:</div>
    <pre id="scPrev" style="margin-top:6px;white-space:pre-wrap;line-height:2;
      background:var(--paper-2);border:1px solid var(--line);border-radius:12px;padding:12px 14px;
      font-family:inherit;"></pre>
    <div class="ov-acts">
      <button class="btn btn-main" id="scSend" ${DATA.baleReady ? "" : "disabled"}>بفرست</button>
      <button class="btn" id="scClose">بستن</button>
    </div>
    <div class="gate-err" id="scErr"></div>`);

  const pw = document.getElementById("scPass");
  const rs = document.getElementById("scReset");
  const prev = document.getElementById("scPrev");
  /* پیش‌نمایش از همان تابعی می‌آید که سرور هم دارد، پس چیزی که
     ادمین می‌بیند همان چیزی است که می‌رود. */
  const draw = ()=> {
    prev.textContent = credsText(user,
      pw.value.trim() || (rs.checked ? "(رمزی که همین حالا ساخته می‌شود)" : "…"));
  };
  pw.oninput = draw;
  rs.onchange = ()=>{
    document.getElementById("scResetBox").classList.toggle("closed", !rs.checked);
    draw();
  };
  document.getElementById("scResetBox").classList.add("closed");
  draw();
  document.getElementById("scClose").onclick = closeOverlay;

  const btn = document.getElementById("scSend");
  btn.onclick = async ()=>{
    const err = document.getElementById("scErr");
    err.textContent = "";
    const d = document.getElementById("scDest").value.trim();
    /* شمارهٔ موبایل و شناسهٔ گفتگو هر دو عددند؛ ۱۱ رقمیِ ۰۹… شماره
       است و بقیه شناسه. تشخیصش همین‌جا داده می‌شود تا سرور لازم
       نباشد حدس بزند. */
    const digits = d.replace(/[۰-۹]/g, c=>String("۰۱۲۳۴۵۶۷۸۹".indexOf(c))).replace(/\D/g,"");
    const asPhone = /^(0?9\d{9}|98\d{10}|00989\d{9})$/.test(digits);
    btn.disabled = true;
    const r = await api("/planners/" + slug + "/send-creds", { method:"POST",
      body: JSON.stringify({
        password: pw.value.trim(),
        reset: rs.checked,
        phone: asPhone ? d : "",
        chat: asPhone ? "" : d
      })});
    btn.disabled = false;
    if(!r.ok){
      err.innerHTML = esc(r.data.error || "نشد.") + (r.data.password
        ? "<br>رمزِ تازه گذاشته شد ولی پیام نرفت — همین حالا جایی یادداشتش کنید:<br>" +
          `<code>${esc(r.data.password)}</code>` +
          ` <button class="copy" data-copy="${esc(r.data.password)}" title="رونوشت">${ICON.copy}</button>`
        : "");
      err.querySelectorAll("[data-copy]").forEach(b=> b.onclick = ()=> copyText(b));
      if(r.data.password) loadPlanners();
      return;
    }
    closeOverlay();
    say("مشخصاتِ «" + esc(p.name) + "» با بله فرستاده شد." + (r.data.password
      ? "<br>رمزِ تازه: <code>" + esc(r.data.password) + "</code>" +
        ` <button class="copy" data-copy="${esc(r.data.password)}" title="رونوشت">${ICON.copy}</button>`
      : ""));
    loadPlanners();
  };
}

/* ---------- رمز دیتای شخصی ---------- */
/* ---------- کلیدِ گزارشِ Veeam ----------
   سرورِ ما به شبکهٔ داخلیِ شرکت دسترسی ندارد، پس نمی‌تواند خودش سراغِ
   Veeam برود. یک اسکریپتِ کوچک آن طرف می‌نشیند، از REST APIِ خودِ
   Veeam می‌پرسد و نتیجه را با این کلید می‌فرستد.

   کلید فقط همین یک کار را می‌کند: با آن نمی‌شود کارتابل را خواند یا
   چیزی در آن نوشت. درهم‌شده ذخیره می‌شود، پس فقط همان یک بار که
   ساخته می‌شود دیده می‌شود — مثل رمزِ ورود. */
async function openVeeamKey(slug){
  const p = find(slug);
  if(!p) return;
  const r = await api("/planners/" + slug + "/veeam-key");
  if(!r.ok){ say(r.data.error || "نشد.", true); return; }
  const set = !!r.data.set, last = r.data.last;

  const when = t=>{
    if(!t) return "—";
    try{ return new Intl.DateTimeFormat("fa-IR",{dateStyle:"medium",timeStyle:"short"}).format(new Date(Number(t))); }
    catch(e){ return new Date(Number(t)).toLocaleString(); }
  };
  const state = !set
    ? `<div class="hint">هنوز کلیدی ساخته نشده، پس هیچ گزارشی پذیرفته نمی‌شود.</div>`
    : last
      ? `<div class="hint">آخرین گزارش: <b>${esc(when(last.at))}</b>` +
        (last.host ? ` — از <span dir="ltr">${esc(last.host)}</span>` : ``) +
        ` — ${fa(last.jobs)} جاب` +
        (last.error ? `<br><span style="color:var(--red)">آخرین بار به Veeam نرسید: ${esc(last.error)}</span>` : ``) +
        `</div>`
      : `<div class="hint">کلید هست ولی هنوز هیچ گزارشی نرسیده. یعنی اسکریپت
           یا نصب نشده یا به سرورِ ما نمی‌رسد.</div>`;

  openOverlay(`
    <h2>کلید گزارش Veeam — ${esc(p.name)}</h2>
    <p class="sub">این کلید را به اسکریپتی می‌دهید که روی شبکهٔ شرکت نصب می‌شود.
      با آن فقط می‌شود گزارشِ Veeam را <b>فرستاد</b> — نه کارتابل را خواند، نه
      چیزی در آن نوشت.</p>
    <p class="sub">کلید درهم‌شده ذخیره می‌شود، پس فقط همین یک‌بار که ساخته شود
      دیده می‌شود. گم شد؟ یکی تازه بسازید — همان لحظه قبلی از کار می‌افتد و
      باید اسکریپت را هم به‌روز کنید.</p>
    ${state}
    <div class="ov-acts">
      <button class="btn btn-main" id="veeNew">${set ? "کلید تازه بساز" : "کلید بساز"}</button>
      ${set ? `<button class="btn btn-off" id="veeDel">کلید را بردار</button>` : ``}
      <button class="btn" id="veeClose">بستن</button>
    </div>
    <div class="gate-err" id="veeErr"></div>
    <div id="veeOut"></div>`);

  document.getElementById("veeClose").onclick = closeOverlay;
  document.getElementById("veeNew").onclick = async ()=>{
    if(set && !confirm("کلیدِ تازه یعنی کلیدِ فعلی همان لحظه از کار می‌افتد و تا " +
                       "به‌روز کردنِ اسکریپت، هیچ گزارشی نمی‌رسد. ادامه؟")) return;
    const g = await api("/planners/" + slug + "/veeam-key", { method:"POST", body:"{}" });
    if(!g.ok){ document.getElementById("veeErr").textContent = g.data.error || "نشد."; return; }
    const url = location.origin + "/api/" + (p.api || p.slug) + "/veeam/push";
    document.getElementById("veeOut").innerHTML =
      `<div class="hint2" style="margin-top:14px;">کلید — همین حالا جایی یادداشتش کنید:</div>` +
      `<div class="kk" dir="ltr" style="margin-top:6px;word-break:break-all;">${esc(g.data.key)}` +
      ` <button class="copy" data-copy="${esc(g.data.key)}" title="رونوشت">${ICON.copy}</button></div>` +
      `<div class="hint2" style="margin-top:12px;">آدرسِ فرستادن:</div>` +
      `<div class="kk" dir="ltr" style="margin-top:6px;word-break:break-all;">${esc(url)}` +
      ` <button class="copy" data-copy="${esc(url)}" title="رونوشت">${ICON.copy}</button></div>` +
      `<p class="sub" style="margin-top:12px;">اسکریپتِ ویندوزی
         (<span dir="ltr">server/veeam-push.ps1</span>) و راهنمای قدم‌به‌قدمش
         (<span dir="ltr">server/veeam-push.README.md</span>) در همین پروژه‌اند.</p>`;
    document.querySelectorAll("#veeOut [data-copy]").forEach(b=> b.onclick = ()=> copyText(b));
  };
  const del = document.getElementById("veeDel");
  if(del) del.onclick = async ()=>{
    if(!confirm("کلید برداشته شود؟ از همان لحظه هیچ گزارشی پذیرفته نمی‌شود. " +
                "گزارشی که تا حالا رسیده دست نمی‌خورد.")) return;
    const d = await api("/planners/" + slug + "/veeam-key", { method:"DELETE" });
    if(!d.ok){ document.getElementById("veeErr").textContent = d.data.error || "نشد."; return; }
    closeOverlay(); say("کلید برداشته شد.");
  };
}

function openVaultReset(slug){
  const p = find(slug);
  if(!p) return;
  if(!DATA.escrowReady){
    say("اول باید از بخش «کلیدها» کلیدِ اضطراری را بسازید. بدونش رمزِ دیتای شخصی " +
        "هیچ راهِ بازگشتی ندارد — و این عمدی است.", true);
    return;
  }
  if(!p.hasEscrow){
    say("«" + esc(p.name) + "» هنوز رمزِ دیتای شخصی‌اش را به کلیدِ ادمین نسپرده، پس " +
        "چیزی برای باز کردن نیست.<br>این کار خودکار است ولی فقط یک‌بار لازم دارد: " +
        "خودش از کارتابلش برود به «دیتای شخصی» و رمزش را یک‌بار عوض کند (یا اگر " +
        "هنوز نگذاشته، بگذارد) — از همان لحظه بستهٔ رمزش نزد شما می‌نشیند.", true);
    return;
  }
  openOverlay(`
    <h2>رمز دیتای شخصی — ${esc(p.name)}</h2>
    <p class="sub">رمزِ ادمینِ خودتان را بزنید تا بستهٔ رمزِ او باز شود. همه‌چیز
      داخل همین مرورگر انجام می‌شود؛ نه رمزِ شما به سرور می‌رود نه رمزِ او.
      <b>محتوای صندوق دست نمی‌خورد</b> — فقط با رمزِ تازه دوباره قفل می‌شود.</p>
    <div class="row">
      <div class="fld"><label>رمز ادمین</label>
        <input type="password" id="vAdmin" autocomplete="current-password" data-lpignore="true" data-1p-ignore data-form-type="other"></div>
    </div>
    <div class="row" style="margin-top:10px;">
      <div class="fld"><label>رمز تازهٔ کاربر (خالی = فقط رمز فعلی را نشانم بده)</label>
        <input type="text" id="vNew" dir="ltr" data-ascii></div>
    </div>
    <div class="ov-acts">
      <button class="btn btn-main" id="vGo">ادامه</button>
      <button class="btn" id="vCancel">بستن</button>
    </div>
    <div class="gate-err" id="vErr"></div>
    <div id="vOut"></div>`);

  document.getElementById("vCancel").onclick = closeOverlay;
  document.getElementById("vGo").onclick = ()=> runVaultReset(slug);
}

/* ---------- کلیدِ اضطراری: باز کردن، پیچیدن، انتقال ----------

   کلیدهایی که پیش از یکی‌شدنِ رمزها ساخته شده‌اند با «عبارتِ عبورِ
   ادمین»ِ جداگانهٔ قدیمی پیچیده‌اند، نه با رمزِ ورود. برای همین هر
   جا کلید باز می‌شود، اگر رمزِ ادمین نگرفت همان یک‌بار عبارتِ قبلی
   پرسیده و کلید از همان‌جا به رمزِ ادمین منتقل می‌شود — بعدش دیگر
   سؤالی نیست. جفت‌کلید عوض نمی‌شود، پس بسته‌های رمزِ کاربرها همه
   سرِ جایشان می‌مانند. */
async function wrapPkcs8(pkcs8, pass){
  const salt = crypto.getRandomValues(new Uint8Array(16));
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const key = await keyFrom(pass, salt, ["encrypt"]);
  const cipher = await crypto.subtle.encrypt({ name:"AES-GCM", iv }, key, pkcs8);
  return { salt: b64(salt), iv: b64(iv), cipher: b64(cipher) };
}

async function escrowPkcs8(adminPass, legacyPass){
  const k = await api("/escrow-key");
  if(!k.ok || !k.data.priv) throw new Error("کلیدِ اضطراری روی سرور نیست.");
  const { salt, iv, cipher } = k.data.priv;
  const open = async (pw)=>{
    const key = await keyFrom(pw, unb64(salt), ["decrypt"]);
    return crypto.subtle.decrypt({ name:"AES-GCM", iv: unb64(iv) }, key, unb64(cipher));
  };
  try{ return { pkcs8: await open(adminPass), legacy: false }; }
  catch(e){ /* پایین‌تر با عبارتِ قبلی امتحان می‌شود */ }

  const old = legacyPass || prompt(
    "این کلید با رمزِ ادمین باز نشد — یعنی پیش از یکی‌شدنِ رمزها، با " +
    "«عبارت عبورِ ادمین»ِ جداگانه ساخته شده.\n\n" +
    "همان عبارت را همین یک‌بار بزنید تا کلید به رمزِ ادمین منتقل شود.");
  if(!old) throw new Error(
    "کلید با رمزِ ادمین باز نمی‌شود. اگر عبارتِ قبلی را دارید، یک‌بار بزنید تا منتقل شود؛ " +
    "وگرنه باید کلیدِ تازه بسازید — که بسته‌های رمزِ فعلی را باز نمی‌کند.");
  try{ return { pkcs8: await open(old), legacy: true }; }
  catch(e){ throw new Error("با آن عبارت هم باز نشد. مطمئنید همان عبارتی است که کلید با آن ساخته شد؟"); }
}

/* کلید را برای استفاده باز می‌کند؛ اگر لازم شد، در همان مسیر منتقلش هم می‌کند. */
async function unwrapEscrowKey(adminPass, legacyPass){
  const { pkcs8, legacy } = await escrowPkcs8(adminPass, legacyPass);
  if(legacy){
    const r = await api("/escrow-rewrap", { method:"POST", body: JSON.stringify({
      password: adminPass, priv: await wrapPkcs8(pkcs8, adminPass) })});
    if(!r.ok) throw new Error("انتقالِ کلید به رمزِ ادمین نشد: " + (r.data.error || ""));
    DATA.escrowLegacy = false;
    say("کلیدِ اضطراری به رمزِ ادمین منتقل شد — از این به بعد همان رمزِ ورود کافی است.");
  }
  return crypto.subtle.importKey("pkcs8", pkcs8,
    { name:"RSA-OAEP", hash:"SHA-256" }, false, ["decrypt"]);
}

/* کلید را با رمزِ فعلی باز می‌کنیم و با رمزِ تازه دوباره می‌پیچیم؛
   هر دو کار داخل همین مرورگر. اگر کلید با عبارتِ جداگانهٔ قدیمی ساخته
   شده باشد، همان‌جا می‌پرسیمش تا کاربر گیر نکند. */
async function rewrapEscrowKey(curPass, newPass){
  const { pkcs8 } = await escrowPkcs8(curPass);
  return wrapPkcs8(pkcs8, newPass);
}

async function runVaultReset(slug){
  const p = find(slug);
  const err = document.getElementById("vErr");
  const out = document.getElementById("vOut");
  const go = document.getElementById("vGo");
  err.textContent = ""; out.innerHTML = "";
  const adminPass = document.getElementById("vAdmin").value;
  const newPass = document.getElementById("vNew").value.trim();
  if(!adminPass){ err.textContent = "رمز ادمین را بزنید."; return; }
  if(newPass && newPass.length < 4){ err.textContent = "رمزِ تازه دست‌کم ۴ حرف."; return; }
  go.disabled = true; go.textContent = "…";
  try{
    const priv = await unwrapEscrowKey(adminPass);

    const e = await api("/planners/" + slug + "/escrow");
    if(!e.ok) throw new Error(e.data.error || "بستهٔ رمزِ این کاربر نیامد.");
    const oldPassBuf = await crypto.subtle.decrypt({ name:"RSA-OAEP" }, priv, unb64(e.data.escrow.cipher));
    const oldPass = new TextDecoder().decode(oldPassBuf);

    if(!newPass){
      out.innerHTML = `<div class="msg msg-ok">رمزِ فعلیِ دیتای شخصیِ «${esc(p.name)}»:
        <br><code>${esc(oldPass)}</code><br>
        چیزی عوض نشد. اگر می‌خواهید رمزِ تازه بگذارید، آن را در کادرِ بالا بنویسید.</div>`;
      go.disabled = false; go.textContent = "ادامه";
      return;
    }

    /* صندوق را با رمزِ فعلی باز و با رمزِ تازه دوباره می‌بندیم. محتوا
       همان است که بود — فقط قفلش عوض می‌شود. */
    const v = await api("/planners/" + slug + "/vault");
    if(!v.ok) throw new Error(v.data.error || "صندوقِ این کاربر نیامد.");
    const vault = v.data.vault;
    if(!vault || !vault.cipher) throw new Error("این کاربر هنوز دیتای شخصی نگذاشته.");
    const oldKey = await keyFrom(oldPass, unb64(vault.salt), ["decrypt"]);
    let plain;
    try{
      plain = await crypto.subtle.decrypt({ name:"AES-GCM", iv: unb64(vault.iv) }, oldKey, unb64(vault.cipher));
    }catch(ex){ throw new Error("بستهٔ رمز با صندوق نمی‌خواند. شاید کاربر بعداً رمزش را بی‌کلیدِ ادمین عوض کرده."); }

    const salt = crypto.getRandomValues(new Uint8Array(16));
    const iv = crypto.getRandomValues(new Uint8Array(12));
    const newKey = await keyFrom(newPass, salt, ["encrypt"]);
    const cipher = await crypto.subtle.encrypt({ name:"AES-GCM", iv }, newKey, plain);

    /* رمزِ تازه را هم دوباره با کلیدِ عمومی می‌پیچیم تا دفعهٔ بعد هم
       همین راه باز باشد. */
    const k = await api("/escrow-key");
    const pub = await crypto.subtle.importKey("jwk", k.data.pub,
      { name:"RSA-OAEP", hash:"SHA-256" }, false, ["encrypt"]);
    const wrapped = await crypto.subtle.encrypt({ name:"RSA-OAEP" }, pub,
      new TextEncoder().encode(newPass));

    const put = await api("/planners/" + slug + "/vault", { method:"PUT", body: JSON.stringify({
      vault: { salt: b64(salt), iv: b64(iv), cipher: b64(cipher) },
      recovery: null,
      escrow: { cipher: b64(wrapped), at: Date.now() }
    })});
    if(!put.ok) throw new Error(put.data.error || "ذخیره نشد.");

    out.innerHTML = `<div class="msg msg-ok">رمزِ دیتای شخصیِ «${esc(p.name)}» عوض شد و
      <b>محتوایش دست‌نخورده ماند</b>. رمزِ تازه:<br><code>${esc(newPass)}</code><br>
      کدِ بازیابیِ قبلی‌اش دیگر کار نمی‌کند؛ به او بگویید یک کدِ تازه بسازد.</div>`;
    go.textContent = "انجام شد";
    loadPlanners();
  }catch(ex){
    err.textContent = ex.message || String(ex);
    go.disabled = false; go.textContent = "ادامه";
  }
}

/* پرسیدنِ یک تاریخ، با همان تقویمی که همه‌جای پنل هست. prompt
   نمی‌توانست تقویم نشان بدهد و آدم باید تاریخ را با دست می‌نوشت. */
function askUntil({ title, note, value }){
  return new Promise(resolve=>{
    openOverlay(`
      <h3>${esc(title || "مهلت")}</h3>
      <p class="sub">${esc(note || "")}</p>
      <div class="fld"><label>تا تاریخِ</label>
        <input type="text" id="auDate" data-date autocomplete="off"
          value="${esc(value || "")}" placeholder="تاریخ را انتخاب کنید"></div>
      <div class="hint" id="auErr"></div>
      <div class="ov-acts">
        <button class="btn btn-main" id="auOk">تأیید</button>
        <button class="btn" id="auNo">بی‌مهلت</button>
        <button class="btn" id="auCancel">لغو</button>
      </div>`);
    if(window.datePickScan) window.datePickScan(document.getElementById("ovBox"));
    const done = v =>{ closeOverlay(); resolve(v); };
    document.getElementById("auOk").onclick = ()=>{
      const v = untilValue("auDate");
      if(v === null){ document.getElementById("auErr").textContent =
        "تاریخ را از تقویم انتخاب کنید."; return; }
      done(v);
    };
    document.getElementById("auNo").onclick = ()=> done(0);
    document.getElementById("auCancel").onclick = ()=> done(undefined);
  });
}

/* ---------- غیرفعال / فعال ---------- */
async function toggleState(slug){
  const p = find(slug);
  if(!p) return;
  const off = !p.closed;
  if(off && !confirm(
      "«" + p.name + "» غیرفعال شود؟\n\n" +
      "• آدرسش دیگر باز نمی‌شود و هر دستگاهی که وارد مانده بیرون می‌افتد.\n" +
      "• پشتیبان خودکار هم دیگر برایش نمی‌رود.\n" +
      "• هیچ داده‌ای پاک نمی‌شود؛ هر وقت خواستید با یک کلیک برمی‌گردد.")) return;
  /* اگر مهلتش گذشته، روشن‌کردنِ خالی بی‌فایده است — لحظهٔ بعد دوباره
     خودش بسته می‌شود. پس همان‌جا می‌پرسیم چند روز دیگر. */
  let until;
  if(!off && p.until && daysLeft(p.until) <= 0){
    until = await askUntil({
      title: "مهلتِ «" + p.name + "» تمام شده",
      note: "تا چه تاریخی باز بماند؟ خالی بگذارید تا بی‌مهلت شود.",
      value: untilText2(Date.now() + 30 * 86400000)
    });
    if(until === undefined) return;          /* لغو شد */
  }
  const r = await api("/planners/" + slug + "/state",
    { method:"POST", body: JSON.stringify({ disabled: off, until }) });
  if(!r.ok){ say(r.data.error || "نشد.", true); return; }
  say(off
    ? "«" + esc(p.name) + "» غیرفعال شد. داده‌هایش سرِ جایشان است و پشتیبان خودکار هم دیگر برایش نمی‌رود."
    : "«" + esc(p.name) + "» دوباره فعال شد. رمزِ ورودش همان است که بود.");
  loadPlanners();
}

/* ---------- حذف ---------- */
function openDelete(slug){
  const p = find(slug);
  if(!p) return;
  openOverlay(`
    <h2>حذف «${esc(p.name)}»</h2>
    <p class="sub">این کار برگشت ندارد: خودِ کارتابل، همهٔ داده‌هایش، تاریخچه‌اش و
      دیتای شخصی‌اش پاک می‌شوند. پشتیبان‌هایی که به ربات رفته‌اند سرِ جایشان می‌مانند.</p>
    <div class="row">
      <div class="fld"><label>برای تأیید، <code>${esc(slug)}</code> را تایپ کنید</label>
        <input type="text" id="dSlug" dir="ltr" autocomplete="off" autocorrect="off"
          autocapitalize="off" spellcheck="false" name="confirm-text"
          placeholder="${esc(slug)}" data-ascii></div>
    </div>
    <div class="ov-acts">
      <button class="btn btn-danger" id="dGo">حذف کن</button>
      <button class="btn" id="dCancel">بی‌خیال</button>
    </div>
    <div class="gate-err" id="dErr"></div>`);
  document.getElementById("dCancel").onclick = closeOverlay;
  document.getElementById("dGo").onclick = async ()=>{
    /* اگر مرورگر آدرسِ کامل را ریخته باشد، آخرین تکه‌اش همان چیزی است
       که خواسته‌ایم. یک‌بار همین باعث شد حذف اصلاً کار نکند. */
    const typed = document.getElementById("dSlug").value.trim().toLowerCase()
      .replace(/^https?:\/\//, "").replace(/[?#].*$/, "")
      .replace(/\/+$/, "").split("/").filter(Boolean).pop() || "";
    const r = await api("/planners/" + slug, { method:"DELETE",
      body: JSON.stringify({ confirm: typed }) });
    if(!r.ok){ document.getElementById("dErr").textContent = r.data.error || "نشد."; return; }
    closeOverlay();
    say("«" + esc(p.name) + "» حذف شد.");
    loadPlanners();
  };
}

/* ---------- کارتابل تازه ---------- */
function renderKindPicker(){
  const box = document.getElementById("nKinds");
  if(!box || !DATA.kinds.length) return;
  const cur = document.getElementById("nKind").value;
  box.innerHTML = DATA.kinds.map(k=>`
    <button type="button" class="kind${k.id===cur?' on':''}" data-kind="${esc(k.id)}">
      <div class="kt">${SP(k.icon||'folder')} ${esc(k.label)}</div>
      <div class="kn">${esc(k.note||"")}</div>
    </button>`).join("");
  box.querySelectorAll("[data-kind]").forEach(b=> b.onclick = ()=>{
    document.getElementById("nKind").value = b.dataset.kind;
    renderKindPicker();
    paintNew();
    renderNewViews();
  });
}

/* بخش‌هایی که این نوع کارتابل می‌تواند داشته باشد، با پیشنهادِ شغل
   از پیش تیک‌خورده. */
function renderNewViews(){
  const wrap = document.getElementById("nViewsWrap");
  const box  = document.getElementById("nViews");
  if(!wrap || !box) return;
  const kind = document.getElementById("nKind").value;
  const all  = ((DATA.views||{})[kind]) || [];
  if(!all.length){ wrap.hidden = true; box.innerHTML = ""; return; }
  const job  = (DATA.jobs||[]).find(j=> j.id === document.getElementById("nJob").value);
  /* برای «عمومی» پیشنهادِ شغل ملاک است؛ برای IT و مالی همه‌چیز باز. */
  const on = kind === "gen" ? new Set((job && job.views) || []) : new Set(all.map(v=>v.id));
  wrap.hidden = false;
  box.innerHTML = all.map(v=>`
    <label class="feat${on.has(v.id) ? '' : ' closed'}">
      <input type="checkbox" data-nview="${esc(v.id)}" ${on.has(v.id) ? "checked" : ""}>
      <span><span class="ft">${esc(v.label)}</span></span>
    </label>`).join("");
  box.querySelectorAll("input").forEach(i=>{
    i.onchange = ()=> i.closest(".feat").classList.toggle("closed", !i.checked);
  });
}

function paintNew(){
  const slug = document.getElementById("nSlug");
  const prev = document.getElementById("nPreview");
  if(!prev) return;
  const v = slug.value.trim().toLowerCase();
  prev.innerHTML = v
    ? "آدرسش می‌شود: <b>" + esc(HOST) + "/" + esc(v) + "</b>"
    : "آدرس فقط حروف انگلیسی کوچک، عدد و خط تیره.";
}

function setupNew(){
  const name = document.getElementById("nName");
  const slug = document.getElementById("nSlug");
  const kind = document.getElementById("nKind");
  slug.addEventListener("input", paintNew);
  document.getElementById("nJob").addEventListener("change", renderNewViews);
  const paint = paintNew;
  setTimeout(()=>{ paintNew(); renderNewViews(); }, 0);

  document.getElementById("nCreate").onclick = async ()=>{
    const btn = document.getElementById("nCreate");
    const nUntilVal = untilValue("nUntil");
    if(nUntilVal === null){ say("تاریخِ مهلت را از تقویم انتخاب کنید.", true); return; }
    btn.disabled = true;
    const r = await api("/planners", { method:"POST", body: JSON.stringify({
      name: name.value.trim(),
      slug: slug.value.trim().toLowerCase(),
      user: document.getElementById("nUser").value.trim().toLowerCase(),
      kind: kind.value,
      job: document.getElementById("nJob").value,
      views: Array.from(document.querySelectorAll("#nViews input"))
        .filter(i=> i.checked).map(i=> i.dataset.nview),
      password: document.getElementById("nPass").value.trim(),
      until: nUntilVal
    })});
    btn.disabled = false;
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    name.value = ""; slug.value = ""; document.getElementById("nPass").value = "";
    document.getElementById("nUser").value = "";
    document.getElementById("nUntil").value = "";
    paint();
    say("کارتابل ساخته شد: <b>" + esc(HOST) + esc(r.data.url) + "</b><br>" +
        "از صفحهٔ ورود (<b>" + esc(HOST) + "/login</b>) با این نام کاربری وارد می‌شود:<br>" +
        "<code>" + esc(r.data.user) + "</code>" +
        ` <button class="copy" data-copy="${esc(r.data.user)}" title="رونوشت">${ICON.copy}</button><br>` +
        "رمزِ ورودش:<br><code>" + esc(r.data.password) + "</code>" +
        ` <button class="copy" data-copy="${esc(r.data.password)}" title="رونوشت">${ICON.copy}</button><br>` +
        "همین حالا جایی یادداشتش کنید — بعد از بستنِ این پیام دیگر هیچ‌جا نیست.");
    /* اگر این کارتابل از روی یک سفارش ساخته شده، همان‌جا بسته می‌شود —
       وگرنه فهرستِ سفارش‌ها پر می‌ماند از کارهای انجام‌شده. */
    if(PENDING_ORDER){
      await api("/orders/" + PENDING_ORDER.id, { method:"PUT",
        body: JSON.stringify({ status:"done", slug: r.data.slug }) });
      PENDING_ORDER = null;
    }
    loadPlanners();
    document.querySelector('.tabs button[data-tab="list"]').click();
  };
}

/* ---------- سفارش‌ها ---------- */
const ORD_STATUS = {
  new:      { label:"تازه",        cls:"pill-builtin" },
  paid:     { label:"پرداخت شد",   cls:"pill-fin" },
  done:     { label:"کارتابل ساخته شد", cls:"pill-it" },
  canceled: { label:"لغو",         cls:"pill-off" }
};
const KIND_FA = { gen:"عمومی", it:"مدیر IT", fin:"مالی" };

async function loadOrders(){
  const box = document.getElementById("ordBody");
  loading(box);
  const r = await api("/orders");
  if(!r.ok){ box.textContent = r.data.error || "نشد."; return; }
  const items = r.data.items || [];
  if(!items.length){ box.textContent = "هنوز سفارشی ثبت نشده."; return; }

  box.innerHTML = items.map(o=>{
    const st = ORD_STATUS[o.status] || ORD_STATUS.new;
    const job = (DATA.jobs || []).find(j=> j.id === o.job);
    return `<div class="ordrow">
      <div class="ohead">
        <span class="ono" dir="ltr">${esc(o.id)}</span>
        <span class="pill ${st.cls}">${esc(st.label)}</span>
        <span class="hint2">${esc(faDateTime(o.created))}</span>
      </div>
      <div class="meta">
        <div class="m"><span>خریدار</span><span>${esc(o.name || "—")}</span></div>
        <div class="m"><span>تماس</span><span dir="ltr">${esc(o.contact || "—")}</span></div>
        <div class="m"><span>پلن</span><span>${esc(o.plan)}${o.seats > 1 ? " × " + fa(o.seats) : ""}</span></div>
        <div class="m"><span>مبلغ</span><span>${fa(Number(o.price).toLocaleString("en-US"))} تومان</span></div>
        <div class="m"><span>نوع و شغل</span><span>${esc(KIND_FA[o.kind] || o.kind)}${job ? " — " + esc(job.label) : ""}</span></div>
        <div class="m"><span>مدت</span><span>${o.days ? fa(o.days) + " روز" : "بی‌مهلت"}</span></div>
        ${o.slug ? `<div class="m"><span>کارتابل</span><span dir="ltr">${esc(o.slug)}</span></div>` : ``}
      </div>
      ${o.note ? `<div class="hint">توضیح خریدار: ${esc(o.note)}</div>` : ``}
      <div class="acts">
        <button class="btn" data-oinv="${esc(o.id)}"><svg class="st-ic ic-receipt" aria-hidden="true"><use href="#i-receipt"></use></svg> فاکتور</button>
        ${o.status === "new" ? `<button class="btn" data-ost="${esc(o.id)}|paid">پرداخت شد</button>` : ``}
        ${o.status !== "done" && o.status !== "canceled"
          ? `<button class="btn btn-main" data-omake="${esc(o.id)}">ساختن کارتابل</button>` : ``}
        ${o.status !== "canceled" && o.status !== "done"
          ? `<button class="btn btn-off" data-ost="${esc(o.id)}|canceled">لغو</button>` : ``}
      </div>
    </div>`;
  }).join("");

  box.querySelectorAll("[data-oinv]").forEach(b=>{
    b.onclick = ()=>{
      const o = items.find(x=> x.id === b.dataset.oinv);
      if(o) openInvoice(o);
    };
  });

  box.querySelectorAll("[data-ost]").forEach(b=>{
    b.onclick = async ()=>{
      const [id, status] = b.dataset.ost.split("|");
      if(status === "canceled" && !confirm("این سفارش لغو شود؟")) return;
      b.disabled = true;
      const r = await api("/orders/" + id, { method:"PUT", body: JSON.stringify({ status }) });
      if(!r.ok){ b.disabled = false; say(r.data.error || "نشد.", true); return; }
      say("وضعیت عوض شد.");
      loadOrders();
    };
  });

  /* «ساختن کارتابل» فرمِ سربرگِ تازه را پر می‌کند و می‌بردتان همان‌جا —
     بعد از ساختن، خودش سفارش را «تمام‌شده» علامت می‌زند. */
  box.querySelectorAll("[data-omake]").forEach(b=>{
    b.onclick = ()=>{
      const o = items.find(x=> x.id === b.dataset.omake);
      if(!o) return;
      PENDING_ORDER = o;
      document.querySelector('.tabs button[data-tab="new"]').click();
      document.getElementById("nName").value = o.name || "";
      document.getElementById("nKind").value = o.kind || "gen";
      const k = document.querySelector('.kind[data-kind="' + (o.kind || "gen") + '"]');
      if(k) k.click();
      const jb = document.getElementById("nJob");
      if(jb && o.job) { jb.value = o.job; jb.dispatchEvent(new Event("change")); }
      /* فاکتور «مدت» را به روز می‌گوید؛ فرم تاریخ می‌خواهد، پس
         همین‌جا به تاریخِ پایان تبدیلش می‌کنیم. */
      const dd = document.getElementById("nUntil");
      if(dd) dd.value = Number(o.days)
        ? untilText2(Date.now() + Number(o.days) * 86400000) : "";
      say("فرم از روی فاکتور <b dir=\"ltr\">" + esc(o.id) + "</b> پر شد. آدرس و نام کاربری را بنویسید و بسازید.");
    };
  });
}

/* ---------- بخش‌های مشترک ----------
   ادمین می‌سازدشان و تعیین می‌کند کدام کارتابل‌ها عضو باشند. دادهٔ
   داخلشان این‌جا دیده نمی‌شود — فقط شمارِ ردیف‌ها، تا معلوم باشد کدام
   بخش خالی مانده. */
/* ---------- سازمان ----------
   درخت در حافظه ساخته می‌شود، نه با پرسشِ بازگشتی: فهرست چند ده تاست
   و یک بار خواندن از ده بار پرسیدن ارزان‌تر و ساده‌تر است. */
let ORGS = [];

async function loadOrgs(){
  const box = document.getElementById("orgTree");
  loading(box);
  const r = await api("/orgs");
  if(!r.ok){ box.textContent = r.data.error || "نشد."; return; }
  ORGS = r.data.items || [];
  if(!ORGS.length){
    box.innerHTML = '<div class="hint">هنوز گروهی ساخته نشده. ' +
      'با دکمهٔ پایین شرکت را بسازید، بعد بخش‌هایش را زیرش.</div>';
    return;
  }
  const kids = {};
  ORGS.forEach(o=> (kids[o.parent || ""] = kids[o.parent || ""] || []).push(o));
  const draw = (pid, depth)=> (kids[pid] || []).map(o=>{
    const mem = o.members.length
      ? o.members.map(m=> '<span class="p">' + esc(nameOf(m)) + '</span>').join("")
      : '<span class="p none">هنوز کسی داخلش نیست</span>';
    return '<div class="orgrow" style="margin-inline-start:' + (depth * 22) + 'px">' +
      '<div class="h">' + (depth ? '<span class="branch">└</span>' : '<span class="ic"><svg class="st-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg></span>') +
        '<b>' + esc(o.name) + '</b>' +
        '<span class="hint2">' + fa(o.members.length) + ' نفر</span>' +
        (o.boxes ? '<span class="hint2">' + fa(o.boxes) + ' بخش مشترک</span>' : '') +
      '</div>' +
      '<div class="mem">' + mem + '</div>' +
      '<div class="mem">' + ((o.mgrs && o.mgrs.length)
        ? '<span class="hint2">مدیر:</span>' + o.mgrs.map(m=> '<span class="p">' + esc(nameOf(m)) + '</span>').join("")
        : '<span class="p none">مدیری ندارد</span>') + '</div>' +
      '<div class="acts">' +
        '<button class="btn" data-ogedit="' + esc(o.id) + '">ویرایش</button>' +
        '<button class="btn" data-ogkid="' + esc(o.id) + '">＋ زیرمجموعه</button>' +
        '<button class="btn btn-off" data-ogdel="' + esc(o.id) + '">حذف</button>' +
      '</div></div>' + draw(o.id, depth + 1);
  }).join("");
  box.innerHTML = draw("", 0);

  box.querySelectorAll("[data-ogedit]").forEach(b=>{
    b.onclick = ()=> orgForm(ORGS.find(o=> o.id === b.dataset.ogedit));
  });
  box.querySelectorAll("[data-ogkid]").forEach(b=>{
    b.onclick = ()=> orgForm(null, b.dataset.ogkid);
  });
  box.querySelectorAll("[data-ogdel]").forEach(b=>{
    b.onclick = async ()=>{
      const o = ORGS.find(x=> x.id === b.dataset.ogdel);
      if(!confirm("«" + o.name + "» پاک شود؟ خودِ کارتابل‌ها دست نمی‌خورند؛ فقط این گروه.")) return;
      b.disabled = true;
      const r = await api("/orgs/" + o.id, { method:"DELETE" });
      if(!r.ok){ b.disabled = false; say(r.data.error || "نشد.", true); return; }
      say("برداشته شد."); loadOrgs();
    };
  });
}

/* فرمِ گروه. «بالادست» فهرستِ بقیهٔ گروه‌هاست منهای خودش و زیرمجموعه‌هایش
   — وگرنه می‌شد گروهی را زیرِ بچهٔ خودش برد و درخت به خودش برمی‌گشت. */
function orgForm(cur, parentId){
  const o = cur || { id:"", name:"", parent: parentId || "", members:[], mgrs:[] };
  const isNew = !cur;
  const under = (id)=>{
    const out = [id];
    for(let i=0;i<out.length;i++)
      ORGS.filter(x=> x.parent === out[i]).forEach(x=> out.push(x.id));
    return out;
  };
  const banned = isNew ? [] : under(o.id);
  const planners = (DATA.items || []);
  openOverlay(`
    <h2>${isNew ? "گروه تازه" : "ویرایش «" + esc(o.name) + "»"}</h2>
    <p class="sub">یک شرکت یا بخش. آدم‌هایی که این‌جا می‌گذارید، هر بخشِ مشترکی که
       به این گروه وصل باشد را می‌بینند.</p>
    <div class="fld"><label>نام</label>
      <input type="text" id="ogName" maxlength="60" value="${esc(o.name)}"
             placeholder="مثلاً: احیا  یا  مالی"></div>
    <div class="fld"><label>زیرمجموعهٔ کدام گروه؟</label>
      <select id="ogParent">
        <option value="">— هیچ‌کدام (خودش یک شرکت است) —</option>
        ${ORGS.filter(x=> banned.indexOf(x.id) < 0).map(x=>
          '<option value="' + esc(x.id) + '"' + (x.id === o.parent ? " selected" : "") +
          ">" + esc(x.path) + "</option>").join("")}
      </select></div>
    <div class="fld"><label>چه کسانی داخلش باشند</label>
      <div class="shpick" id="ogMem">
        ${pickList(planners.map(pp=> pp.slug), sg=> o.members.indexOf(sg) >= 0)}
      </div></div>
    <div class="fld"><label>مدیرِ گروه</label>
      <div class="shpick" id="ogMgr"></div>
      <div class="hint">فقط از میانِ همان‌هایی که بالا تیک خورده‌اند.
        مدیرِ گروه، مدیرِ همهٔ بخش‌های مشترکِ این گروه هم هست: مسئول و
        مهلت را او تعیین می‌کند و قفلِ ردیف‌های بقیه برایش باز است.</div></div>
    <div class="ov-acts">
      <button class="btn btn-main" id="ogSave">ذخیره</button>
      <button class="btn" onclick="closeOverlay()">انصراف</button>
    </div>`);

  /* فهرستِ مدیر از روی همان تیک‌های عضویت ساخته می‌شود و با هر
     تغییرشان از نو — همان کاری که فرمِ بخشِ مشترک می‌کند. */
  const ogMgrSet = new Set(o.mgrs || []);
  const drawOgMgr = ()=>{
    const box = document.getElementById("ogMgr");
    const picked = Array.from(document.querySelectorAll("#ogMem input:checked")).map(i=> i.value);
    box.innerHTML = picked.length
      ? pickList(picked, sg=> ogMgrSet.has(sg))
      : '<div class="hint">اول عضو انتخاب کنید.</div>';
    box.querySelectorAll("input").forEach(i=>{
      i.onchange = ()=> i.checked ? ogMgrSet.add(i.value) : ogMgrSet.delete(i.value);
    });
  };
  document.querySelectorAll("#ogMem input").forEach(i=> i.addEventListener("change", ()=>{
    if(!i.checked) ogMgrSet.delete(i.value);
    drawOgMgr();
  }));
  drawOgMgr();

  document.getElementById("ogSave").onclick = async ()=>{
    const body = {
      id: o.id,
      name: document.getElementById("ogName").value.trim(),
      parent: document.getElementById("ogParent").value,
      members: Array.from(document.querySelectorAll("#ogMem input:checked")).map(i=> i.value),
      mgrs: Array.from(document.querySelectorAll("#ogMgr input:checked")).map(i=> i.value)
    };
    const btn = document.getElementById("ogSave");
    btn.disabled = true;
    const r = await api("/orgs", { method:"POST", body: JSON.stringify(body) });
    if(!r.ok){ btn.disabled = false; say(r.data.error || "نشد.", true); return; }
    closeOverlay();
    say(r.data.created ? "ساخته شد." : "ذخیره شد.");
    loadOrgs();
  };
}

let SH_TYPES = [], SH_RULES = [], PRESETS = [];

/* ---------- اشتراکِ بخشِ یک کارتابل با یک گروه ----------
   سه بازشو و یک دکمه. بازشویِ «بخش» به بازشویِ «کارتابل» بند است،
   چون قالبِ مالی بخش‌های دیگری دارد تا قالبِ فنی — فهرستِ ثابت یعنی
   ادمین می‌توانست «حساب‌های بانکی» را برای کارتابلِ فنی انتخاب کند و
   سرور رد کند، بی‌آنکه معلوم شود چرا. */
let VS_OWNERS = [], VS_ORGS = [];

async function loadVShares(){
  const box = document.getElementById("vsList");
  if(!box) return;
  loading(box);
  const r = await api("/view-shares");
  if(!r.ok){ box.textContent = r.data.error || "نشد."; return; }
  VS_OWNERS = r.data.owners || [];
  VS_ORGS   = r.data.orgs || [];
  fillVsForm();

  const items = r.data.items || [];
  if(!items.length){
    box.innerHTML = '<div class="hint">هنوز بخشی به اشتراک گذاشته نشده.</div>';
    return;
  }
  box.innerHTML = items.map(it=>
    '<div class="vsrow">' +
      '<span class="ttl"><span class="ic">' + esc(it.icon) + '</span><b>' + esc(it.label) + '</b></span>' +
      '<span class="flow">' +
        '<span class="p">' + esc(it.ownerName) + '</span>' +
        '<span class="ar">◀</span>' +
        '<span class="p">' + esc(it.orgPath || "—") + '</span>' +
      '</span>' +
      '<span class="w' + (it.w ? ' on' : '') + '">' +
        (it.w ? 'دیدن و تغییر' : 'فقط دیدن') + '</span>' +
      (it.orphan ? '<span class="gone">کارتابل یا گروهش دیگر نیست</span>' : '') +
      '<span class="sp"></span>' +
      '<span class="acts">' +
        '<button class="btn" data-vsw="' + esc(it.id) + '" data-w="' + (it.w ? '0' : '1') +
          '" data-o="' + esc(it.owner) + '" data-v="' + esc(it.view) + '" data-g="' + esc(it.org) + '">' +
          (it.w ? 'فقط دیدن' : 'اجازهٔ تغییر') + '</button>' +
        '<button class="btn btn-off" data-vsdel="' + esc(it.id) + '">حذف</button>' +
      '</span>' +
    '</div>').join("");

  /* عوض کردنِ دسترسی همان «ذخیرهٔ دوباره» است: کلیدِ یگانهٔ جدول
     (صاحب+بخش+گروه) همان ردیف را پیدا می‌کند، پس ردیفِ دومی ساخته
     نمی‌شود. */
  box.querySelectorAll("[data-vsw]").forEach(b=>{
    b.onclick = async ()=>{
      b.disabled = true;
      const r2 = await api("/view-shares", { method:"POST", body: JSON.stringify({
        owner: b.dataset.o, view: b.dataset.v, org: b.dataset.g, w: b.dataset.w === "1"
      })});
      if(!r2.ok){ b.disabled = false; say(r2.data.error || "نشد.", true); return; }
      say("دسترسی عوض شد."); loadVShares();
    };
  });
  box.querySelectorAll("[data-vsdel]").forEach(b=>{
    b.onclick = async ()=>{
      if(!confirm("این اشتراک برداشته شود؟ دادهٔ کارتابل دست نمی‌خورد؛ فقط دسترسیِ گروه.")) return;
      b.disabled = true;
      const r2 = await api("/view-shares/" + b.dataset.vsdel, { method:"DELETE" });
      if(!r2.ok){ b.disabled = false; say(r2.data.error || "نشد.", true); return; }
      say("برداشته شد."); loadVShares();
    };
  });
}

function fillVsForm(){
  const ow = document.getElementById("vsOwner");
  const vw = document.getElementById("vsView");
  const og = document.getElementById("vsOrg");
  if(!ow || !vw || !og) return;

  const keepOwner = ow.value;
  ow.innerHTML = VS_OWNERS.map(o=>
    '<option value="' + esc(o.slug) + '">' + esc(o.name) + '</option>').join("");
  if(keepOwner && VS_OWNERS.some(o=> o.slug === keepOwner)) ow.value = keepOwner;

  og.innerHTML = VS_ORGS.length
    ? VS_ORGS.map(o=> '<option value="' + esc(o.id) + '">' + esc(o.path) +
        ' (' + fa(o.members) + ' نفر)</option>').join("")
    : '<option value="">— هنوز گروهی نساخته‌اید —</option>';

  const views = ()=>{
    const o = VS_OWNERS.find(x=> x.slug === ow.value);
    const list = (o && o.views) || [];
    /* بخشی که برای این کارتابل بسته است هم در فهرست می‌مانَد — ادمین
       می‌تواند به اشتراکش بگذارد — ولی نشان‌دار، تا بداند صاحبش خودش
       آن بخش را روی صفحه‌اش نمی‌بیند. */
    vw.innerHTML = list.length
      ? list.map(v=> '<option value="' + esc(v.id) + '">' + esc(v.icon) + ' ' + esc(v.label) +
          (v.shut ? ' — (در کارتابلِ خودش بسته است)' : '') + '</option>').join("")
      : '<option value="">— بخشِ اشتراکی‌شدنی ندارد —</option>';
  };
  views();
  ow.onchange = views;
}

function setupVsAdd(){
  const btn = document.getElementById("vsAdd");
  if(!btn) return;
  btn.addEventListener("click", async ()=>{
    const note = document.getElementById("vsNote");
    const owner = (document.getElementById("vsOwner") || {}).value || "";
    const view  = (document.getElementById("vsView") || {}).value || "";
    const org   = (document.getElementById("vsOrg") || {}).value || "";
    const w     = ((document.getElementById("vsW") || {}).value || "0") === "1";
    if(note) note.textContent = "";
    if(!owner || !view || !org){
      if(note) note.textContent = "کارتابل، بخش و گروه را انتخاب کنید.";
      return;
    }
    btn.disabled = true;
    const r = await api("/view-shares", { method:"POST",
      body: JSON.stringify({ owner, view, org, w }) });
    btn.disabled = false;
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    say("به اشتراک گذاشته شد.");
    loadVShares();
  });
}

/* ---------- گفت‌وگوها ----------
   همان ساختارِ بخش‌های مشترک، بی‌ستون و بی‌قاعدهٔ دسترسی: در یک
   گفت‌وگو همه می‌نویسند و همه می‌خوانند. تنها چیزی که این‌جا تعیین
   می‌شود، این است که چه کسانی داخلش‌اند. */
async function loadChat(){
  const box = document.getElementById("chList");
  if(!box) return;
  loading(box);
  const r = await api("/chat-rooms");
  if(!r.ok){ box.textContent = r.data.error || "نشد."; return; }
  const items = r.data.items || [];
  if(!items.length){
    box.innerHTML = '<div class="hint">هنوز گفت‌وگویی ساخته نشده. ' +
      'با دکمهٔ پایین اولی را بسازید.</div>';
    return;
  }
  box.innerHTML = items.map(c=>{
    const mem = c.members.length
      ? c.members.map(m=> '<span class="p">' + esc(m) + '</span>').join("")
      : '<span class="p none">هیچ کارتابلی عضو نیست — کسی این گفت‌وگو را نمی‌بیند</span>';
    return `<div class="shbox">
      <div class="h">
        <span class="ic"><svg class="st-ic ic-chat" aria-hidden="true"><use href="#i-chat"></use></svg></span>
        <b>${esc(c.title)}</b>
        <span class="hint2">${fa(c.msgs)} پیام</span>
        <span class="hint2" dir="ltr">${esc(c.id)}</span>
      </div>
      <div class="mem">${c.org
        ? '<span class="hint2">گروه:</span><span class="p">' + esc(c.orgPath || c.org) + '</span>'
        : mem}</div>
      <div class="acts">
        <button class="btn" data-chedit="${esc(c.id)}">ویرایش</button>
        <button class="btn btn-off" data-chdel="${esc(c.id)}">حذف</button>
      </div>
    </div>`;
  }).join("");

  box.querySelectorAll("[data-chedit]").forEach(btn=>{
    btn.onclick = ()=> chForm(items.find(x=> x.id === btn.dataset.chedit));
  });
  box.querySelectorAll("[data-chdel]").forEach(btn=>{
    btn.onclick = async ()=>{
      const c = items.find(x=> x.id === btn.dataset.chdel);
      if(!confirm("«" + c.title + "» و همهٔ " + c.msgs + " پیامش برای همیشه پاک شود؟ " +
                  "این کار برگشت ندارد.")) return;
      btn.disabled = true;
      const rr = await api("/chat-rooms/" + c.id, { method:"DELETE" });
      if(!rr.ok){ btn.disabled = false; say(rr.data.error || "نشد.", true); return; }
      say("برداشته شد."); loadChat();
    };
  });
}

function chForm(c){
  const isNew = !c;
  c = c || { id:"", title:"", org:"", members:[] };
  const planners = (DATA.items || []);
  openOverlay(`
    <h2>${isNew ? "گفت‌وگوی تازه" : "ویرایش «" + esc(c.title) + "»"}</h2>
    <p class="sub">اعضا داخلِ کارتابلِ خودشان با هم حرف می‌زنند. پیام‌ها همان‌جا
      می‌مانند و جای دیگری نمی‌روند.</p>
    <div class="fld"><label>عنوان — همین در نوار کنارِ کارتابل‌ها دیده می‌شود</label>
      <input type="text" id="chTitle" maxlength="60" value="${esc(c.title)}"
             placeholder="مثلاً: گفت‌وگوی تیمِ فنی"></div>
    <div class="fld"><label>شناسه (انگلیسی، بعداً عوض نمی‌شود)</label>
      <input type="text" id="chId" dir="ltr" maxlength="31" value="${esc(c.id)}"
             placeholder="chat-fani" ${isNew ? "" : "disabled"} data-ascii></div>
    <div class="fld"><label>اعضا از کجا بیایند</label>
      <select id="chSrc">
        <option value="list">فهرستِ دستیِ کارتابل‌ها</option>
        <option value="org">یک گروهِ سازمانی</option>
      </select>
      <div class="hint">با گروه، هر کس را به گروه اضافه کنید خودش داخلِ گفت‌وگو
        می‌آید و هر کس را بردارید بیرون می‌رود — دیگر لازم نیست این‌جا بیایید.</div></div>
    <div class="fld" id="chOrgWrap" hidden><label>کدام گروه</label>
      <select id="chOrg"><option value="">— انتخاب کنید —</option></select>
      <div class="hint" id="chOrgWho"></div></div>
    <div class="fld" id="chMemWrap"><label>کدام کارتابل‌ها عضو باشند</label>
      <div class="shpick" id="chMem">
        ${pickList(planners.map(pp=> pp.slug), sg=> c.members.includes(sg))}
      </div></div>
    <div class="ov-acts">
      <button class="btn btn-main" id="chSave">ذخیره</button>
      <button class="btn" onclick="closeOverlay()">انصراف</button>
    </div>`);

  const srcEl = document.getElementById("chSrc");
  srcEl.value = c.org ? "org" : "list";

  const fillOrgs = async ()=>{
    if(!ORGS.length){
      const r = await api("/orgs");
      if(r.ok) ORGS = r.data.items || [];
    }
    const sel = document.getElementById("chOrg");
    sel.innerHTML = '<option value="">— انتخاب کنید —</option>' +
      ORGS.map(x=> '<option value="' + esc(x.id) + '"' + (x.id === c.org ? " selected" : "") +
        ">" + esc(x.path) + " (" + fa(x.members.length) + " نفر)</option>").join("");
    syncSrc();
  };
  const syncSrc = ()=>{
    const byOrg = srcEl.value === "org";
    document.getElementById("chOrgWrap").hidden = !byOrg;
    document.getElementById("chMemWrap").hidden = byOrg;
    const who = document.getElementById("chOrgWho");
    if(byOrg){
      const id = document.getElementById("chOrg").value;
      const o = ORGS.find(x=> x.id === id);
      who.textContent = o
        ? (o.members.length ? "اعضای این گروه: " + o.members.join("، ")
                            : "این گروه هنوز عضوی ندارد — کسی گفت‌وگو را نمی‌بیند.")
        : "یک گروه انتخاب کنید.";
    }
  };
  srcEl.onchange = syncSrc;
  fillOrgs();
  document.getElementById("chOrg").onchange = syncSrc;

  document.getElementById("chSave").onclick = async ()=>{
    const byOrg = srcEl.value === "org";
    const body = {
      id: (document.getElementById("chId").value || "").trim().toLowerCase(),
      title: document.getElementById("chTitle").value,
      org: byOrg ? document.getElementById("chOrg").value : "",
      members: byOrg ? [] : [...document.querySelectorAll("#chMem input:checked")]
        .map(x=> x.value)
    };
    const r = await api("/chat-rooms", { method:"POST", body: JSON.stringify(body) });
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    closeOverlay();
    say(r.data.created ? "ساخته شد." : "ذخیره شد.");
    loadChat();
  };
}

async function loadShared(){
  const box = document.getElementById("shList");
  loading(box);
  const r = await api("/shared-boxes");
  if(!r.ok){ box.textContent = r.data.error || "نشد."; return; }
  SH_TYPES = r.data.types || [];
  SH_RULES = r.data.rules || [];
  PRESETS  = r.data.presets || [];
  const items = r.data.items || [];
  if(!items.length){
    box.innerHTML = '<div class="hint">هنوز بخشِ مشترکی ساخته نشده. ' +
      'با دکمهٔ پایین اولی را بسازید.</div>';
    return;
  }
  box.innerHTML = items.map(b=>{
    const mem = b.members.length
      ? b.members.map(m=> '<span class="p">' + esc(m) + '</span>').join("")
      : '<span class="p none">هیچ کارتابلی عضو نیست — کسی این بخش را نمی‌بیند</span>';
    return `<div class="shbox">
      <div class="h">
        <span class="ic">${esc(b.icon)}</span>
        <b>${esc(b.title)}</b>
        <span class="pill pill-builtin">${esc(b.label)}</span>
        <span class="hint2">${fa(b.rows)} ردیف</span>
        <span class="hint2" dir="ltr">${esc(b.id)}</span>
      </div>
      <div class="shcols">${b.cols.map(c=> esc(c.t)).join(" · ")}</div>
      <div class="mem">${b.org
        ? '<span class="hint2">گروه:</span><span class="p">' + esc(b.orgPath || b.org) + '</span>' + mem
        : mem}</div>
      <div class="mem">${
        (b.mgrs && b.mgrs.length)
          ? '<span class="hint2">مدیر:</span>' + b.mgrs.map(m=> '<span class="p">' + esc(m) + '</span>').join("")
          : '<span class="p none">مدیری ندارد</span>'
      }<span class="hint2">${b.rowlock ? "هر کس فقط ردیفِ خودش" : "همه همه‌چیز را"}</span></div>
      <div class="acts">
        <button class="btn" data-shedit="${esc(b.id)}">ویرایش</button>
        <button class="btn btn-off" data-shdel="${esc(b.id)}">حذف</button>
      </div>
    </div>`;
  }).join("");

  box.querySelectorAll("[data-shedit]").forEach(btn=>{
    btn.onclick = ()=> shForm(items.find(x=> x.id === btn.dataset.shedit));
  });
  box.querySelectorAll("[data-shdel]").forEach(btn=>{
    btn.onclick = async ()=>{
      const b = items.find(x=> x.id === btn.dataset.shdel);
      if(!confirm("«" + b.title + "» و همهٔ " + b.rows + " ردیفش برای همیشه پاک شود؟ این کار برگشت ندارد.")) return;
      btn.disabled = true;
      const r = await api("/shared-boxes/" + b.id, { method:"DELETE" });
      if(!r.ok){ btn.disabled = false; say(r.data.error || "نشد.", true); return; }
      say("برداشته شد."); loadShared();
    };
  });
}

/* فرمِ ساخت و ویرایش. شناسه بعد از ساخته شدن قفل می‌شود، چون ردیف‌ها
   با همان شناسه به بخش وصل‌اند و عوض کردنش یعنی گم شدنشان. */
/* ستون‌های ذخیره‌شدهٔ جدولِ دلخواه را دوباره به همان متنی برمی‌گرداند
   که ادمین نوشته بود، تا ویرایش از جایی که بود ادامه پیدا کند. */
function colSpecText(cols){
  const W = { long:"بلند", date:"تاریخ", money:"مبلغ", num:"عدد" };
  return (cols || []).map(c=>{
    if(c.kind === "pick" && (c.opts || []).length) return c.t + ":" + c.opts.join("/");
    return W[c.kind] ? c.t + ":" + W[c.kind] : c.t;
  }).join("، ");
}

function shForm(cur){
  const b = cur || { id:"", title:"", type:"notes", members:[], mgrs:[], rowlock:1, org:"",
                     perms:{}, off:[], colspec:null, rows:0 };
  const isNew = !cur;
  const planners = (DATA.items || []);
  openOverlay(`
    <h2>${isNew ? "بخش مشترک تازه" : "ویرایش «" + esc(b.title) + "»"}</h2>
    <p class="sub">یک جدول که چند کارتابل با هم دارند. هر عضوی می‌تواند ردیف اضافه،
       ویرایش یا حذف کند و بقیه چند ثانیه بعد می‌بینند.</p>
    <div class="fld"><label>عنوان — همین در نوار کنارِ کارتابل‌ها دیده می‌شود</label>
      <input type="text" id="shTitle" maxlength="60" value="${esc(b.title)}"
             placeholder="مثلاً: شرکت‌های مشترک"></div>
    <div class="fld"><label>شناسه (انگلیسی، بعداً عوض نمی‌شود)</label>
      <input type="text" id="shId" dir="ltr" maxlength="31" value="${esc(b.id)}"
             placeholder="shared-companies" ${isNew ? "" : "disabled"} data-ascii></div>
    <div class="fld"><label>نوع جدول${(!isNew && b.rows) ? " — چون داده دارد عوض نمی‌شود" : ""}</label>
      <select id="shType" ${(!isNew && b.rows) ? "disabled" : ""}>
        ${SH_TYPES.map(t=> '<option value="' + esc(t.id) + '"' +
            (t.id === b.type ? " selected" : "") + ">" + esc(t.icon) + " " + esc(t.label) +
            "</option>").join("")}
      </select>
      <div class="shcols" id="shCols"></div></div>
    <div class="fld" id="shColWrap" hidden>
      <label>از روی یک الگوی آماده شروع کنید — یا ستون‌ها را خودتان بنویسید</label>
      <div class="coladd">
        <select id="shPreset">
          <option value="">— الگوی آماده —</option>
          ${PRESETS.map(p=> '<option value="' + esc(p.id) + '">' + esc(p.label) +
              "</option>").join("")}
        </select>
        <button type="button" class="btn btn-sm" id="shPresetGo">بگذار</button>
      </div>
      <div class="hint" id="shPresetHint"></div>
      <label style="margin-top:12px;">ستون‌ها</label>
      <div class="coladd">
        <input type="text" id="shColNew" maxlength="30" autocomplete="off"
               placeholder="نامِ ستون، مثلاً: مشتری">
        <button type="button" class="btn btn-brass btn-sm" id="shColAdd">＋ افزودن</button>
      </div>
      <div class="hint">نام را بنویسید و Enter بزنید (یا «افزودن»). هر چه بنویسید
        همان یک ستون می‌شود — کاما و خط تیره داخلِ نام مشکلی ندارند.
        نوعِ داده و اینکه چه کسی بتواند عوضش کند، پایین‌تر برای هر ستون جداست.
        حداکثر ۱۲ ستون. «مسئول» و «تاریخ ثبت» خودشان اضافه می‌شوند — خبر دادن،
        فیلترِ «وظایفِ من» و نمای مدیر از همان‌ها می‌آیند.</div></div>
    <div class="fld"><label>هر ستون: نوعِ داده، و چه کسی عوضش کند</label>
      <div class="permgrid" id="shPerms"></div>
      <div class="hint">«مسئول» یعنی همان کسی که در ستونِ مسئول انتخاب شده.
        تا وقتی مسئولی انتخاب نشده، سازندهٔ ردیف همان نقش را دارد.
        این قاعده‌ها روی سرور اعمال می‌شوند، نه فقط در صفحه.</div></div>
    <div class="fld"><label>اعضا از کجا بیایند</label>
      <select id="shSrc">
        <option value="list">فهرستِ دستیِ کارتابل‌ها</option>
        <option value="org">یک گروهِ سازمانی</option>
      </select>
      <div class="hint">با گروه، هر کس را به گروه اضافه کنید خودش این بخش را
        می‌گیرد و هر کس را بردارید دستش کوتاه می‌شود — دیگر لازم نیست این‌جا
        بیایید.</div></div>
    <div class="fld" id="shOrgWrap" hidden><label>کدام گروه</label>
      <select id="shOrg"><option value="">— انتخاب کنید —</option></select>
      <div class="hint" id="shOrgWho"></div></div>
    <div class="fld" id="shMemWrap"><label>کدام کارتابل‌ها عضو باشند</label>
      <div class="shpick" id="shMem">
        ${pickList(planners.map(pp=> pp.slug), sg=> b.members.includes(sg))}
      </div></div>
    <div class="fld"><label>مدیرِ این بخش — مسئول و مهلت را او تعیین می‌کند</label>
      <div class="shpick" id="shMgr"></div>
      <div class="hint">فقط از میانِ اعضا. مدیر قفلِ ردیف‌های بقیه را هم باز می‌کند،
        وگرنه اگر کسی برود ردیف‌هایش برای همیشه دست‌نخوردنی می‌مانند.</div></div>
    <div class="fld"><label>قفلِ مالکیت</label>
      <label class="shlock"><input type="checkbox" id="shLock"${b.rowlock ? " checked" : ""}>
        <span>هر کس فقط ردیفی را که خودش ساخته تغییر بدهد</span></label>
      <div class="hint" id="shLockNote"></div></div>
    <div class="ov-acts">
      <button class="btn btn-main" id="shSave">ذخیره</button>
      <button class="btn" onclick="closeOverlay()">انصراف</button>
    </div>`);

  /* گروه‌ها ممکن است هنوز خوانده نشده باشند (اگر کاربر مستقیم آمده
     سراغِ این سربرگ). یک بار می‌خوانیم و کشویی را پر می‌کنیم. */
  const fillOrgs = async ()=>{
    if(!ORGS.length){
      const r = await api("/orgs");
      if(r.ok) ORGS = r.data.items || [];
    }
    const sel = document.getElementById("shOrg");
    sel.innerHTML = '<option value="">— انتخاب کنید —</option>' +
      ORGS.map(x=> '<option value="' + esc(x.id) + '"' + (x.id === b.org ? " selected" : "") +
        ">" + esc(x.path) + " (" + fa(x.members.length) + " نفر)</option>").join("");
    /* تنها نویسندهٔ #shOrgWho همان syncSrc است؛ دو نویسنده یعنی یکی‌شان
       یک روز عوض می‌شود و آن یکی نه. */
    syncSrc();
  };

  /* فهرستِ مدیرها از روی اعضای مؤثر ساخته می‌شود و با هر تغییرشان از
     نو. اگر جدا بود، می‌شد کسی را مدیر کرد که عضو نیست — یعنی مدیرِ
     بخشی که خودش نمی‌بیندش. */
  const mgrSet = new Set(b.mgrs || []);
  const effMembers = ()=>{
    if(document.getElementById("shSrc").value === "org"){
      const o = ORGS.find(x=> x.id === document.getElementById("shOrg").value);
      return o ? o.members.slice() : [];
    }
    return Array.from(document.querySelectorAll("#shMem input:checked")).map(i=> i.value);
  };
  const syncSrc = ()=>{
    const byOrg = document.getElementById("shSrc").value === "org";
    document.getElementById("shOrgWrap").hidden = !byOrg;
    document.getElementById("shMemWrap").hidden = byOrg;
    if(byOrg){
      const o = ORGS.find(x=> x.id === document.getElementById("shOrg").value);
      document.getElementById("shOrgWho").textContent = o
        ? (o.members.length
            ? "الان: " + o.members.map(nameOf).join("، ")
            : "این گروه هنوز عضوی ندارد — کسی این بخش را نمی‌بیند.")
        : (ORGS.length ? "" : "هنوز گروهی ساخته نشده — سربرگِ «سازمان».");
    }
    drawMgr();
  };
  const drawMgr = ()=>{
    const box = document.getElementById("shMgr");
    const picked = effMembers();
    if(!picked.length){ box.innerHTML = '<div class="hint">اول عضو انتخاب کنید.</div>'; return; }
    box.innerHTML = pickList(picked, sg=> mgrSet.has(sg));
    box.querySelectorAll("input").forEach(i=>{
      i.onchange = ()=> i.checked ? mgrSet.add(i.value) : mgrSet.delete(i.value);
    });
  };
  document.querySelectorAll("#shMem input").forEach(i=> i.addEventListener("change", ()=>{
    /* کسی که از عضویت درآمد، مدیر هم نمی‌ماند */
    if(!i.checked) mgrSet.delete(i.value);
    drawMgr();
  }));
  document.getElementById("shSrc").value = b.org ? "org" : "list";
  document.getElementById("shSrc").addEventListener("change", syncSrc);
  document.getElementById("shOrg").addEventListener("change", syncSrc);
  fillOrgs();

  /* «کارهای تیمی» بدونِ قفل بی‌معنی است — کلِ حرفش همین است. */
  const syncLock = ()=>{
    const isTeam = document.getElementById("shType").value === "team";
    const el = document.getElementById("shLock");
    if(isTeam){ el.checked = true; el.disabled = true;
      document.getElementById("shLockNote").textContent =
        "در «کارهای تیمی» همیشه روشن است؛ هر ستون صاحبِ خودش را دارد."; }
    else { el.disabled = false;
      document.getElementById("shLockNote").textContent =
        "خاموش یعنی هر عضوی هر ردیفی را عوض می‌کند — برای جدولِ سرورها و شرکت‌ها معمولاً همین درست است، برای یادداشت و کار نه."; }
  };
  document.getElementById("shType").addEventListener("change", syncLock);
  syncLock();

  /* قاعدهٔ هر ستون. آنچه از قبل ذخیره شده روی پیش‌فرضِ نوع می‌نشیند،
     پس ستونی که دست نخورده همان رفتارِ همیشگی‌اش را دارد. */
  const permOf = (b.perms && typeof b.perms === "object") ? Object.assign({}, b.perms) : {};
  /* قاعده‌های ستون‌های دلخواه با کلیدِ واقعی (c1، c2 …) ذخیره شده‌اند،
     ولی این فرم ستون‌ها را با «@نام» می‌شناسد چون هنوز کلیدی ندارند.
     بدونِ این نگاشت، باز کردنِ فرمِ ویرایش قاعده‌ها را «پیش‌فرض»
     نشان می‌داد و ذخیرهٔ بعدی بی‌صدا پاکشان می‌کرد. */
  (b.colspec || []).forEach(c=>{ if(c.k && permOf[c.k]) permOf["@" + c.t] = permOf[c.k]; });
  /* ستون‌هایی که از این بخش برداشته شده‌اند. برداشتن داده را پاک
     نمی‌کند — ستون از جدول می‌رود و اگر برش گردانید، مقدارها سرِ
     جایشان‌اند. */
  const offOf = new Set(Array.isArray(b.off) ? b.off : []);
  (b.colspec || []).forEach(c=>{ if(c.k && offOf.has(c.k)) offOf.add("@" + c.t); });

  /* همان تجزیه‌ای که سرور می‌کند، فقط برای نشان دادن: اسم و نوعِ هر
     ستون، تا قاعده‌هایش همان‌جا انتخاب شود. کلیدها این‌جا از روی نام
     ساخته می‌شوند و فقط برای همین فرم‌اند — کلیدِ واقعی را سرور
     می‌دهد و با نام نگهشان می‌دارد، پس قاعده‌ای که این‌جا انتخاب
     می‌شود سرِ جای خودش می‌نشیند. */
  /* ستون‌های دلخواه یک آرایهٔ زنده‌اند که با «افزودن» پُر می‌شود. کلیدِ
     «@نام» فقط مالِ همین فرم است؛ کلیدِ واقعی را سرور می‌دهد و با نام
     نگهشان می‌دارد، پس عوض کردنِ نام داده را نمی‌پراند. */
  const CUS = (b.colspec || []).map(c=> ({
    t: c.t, kind: c.kind || "text", opts: (c.opts || []).join("/") }));
  const specCols = ()=> CUS.map(c=> ({ k: "@" + c.t, t: c.t, edit: "", cus: c }));

  /* الگو ستون‌ها را یک‌جا می‌گذارد. جایگزین می‌کند، نه اضافه — وگرنه
     با دو بار زدن، ستون‌ها دوتا می‌شوند. */
  const applyPreset = ()=>{
    const sel = document.getElementById("shPreset");
    const p = PRESETS.find(x=> x.id === sel.value);
    if(!p) return;
    if(CUS.length && !confirm("ستون‌های فعلی با الگوی «" + p.label + "» جایگزین شوند؟")) return;
    CUS.length = 0;
    p.cols.forEach(c=> CUS.push({ t: c.t, kind: c.kind || "text",
                                  opts: (c.opts || []).join("/") }));
    const ttl = document.getElementById("shTitle");
    if(!ttl.value.trim()) ttl.value = p.label;
    showCols();
  };

  const addCol = ()=>{
    const el = document.getElementById("shColNew");
    const t = (el.value || "").trim().slice(0, 30);
    if(!t) return;
    if(CUS.length >= 12){ say("بیشتر از ۱۲ ستون نمی‌شود.", true); return; }
    if(CUS.some(c=> c.t === t)){ say("ستونی با همین نام هست.", true); return; }
    CUS.push({ t, kind:"text", opts:"" });
    el.value = ""; el.focus();
    showCols();
  };

  const showCols = ()=>{
    const t = SH_TYPES.find(x=> x.id === document.getElementById("shType").value);
    const isCustom = !!(t && t.custom);
    const wrap = document.getElementById("shColWrap");
    if(wrap) wrap.hidden = !isCustom;
    /* ستون‌های خودِ ادمین جلو، ستون‌فقرات (مسئول و تاریخ ثبت) آخر —
       همان ترتیبی که سرور می‌سازد. */
    const cols = !t ? [] : isCustom ? specCols().concat(t.cols) : t.cols;
    const names = cols.filter(c=> !offOf.has(c.k)).map(c=> c.t);
    document.getElementById("shCols").textContent = names.length ? "ستون‌ها: " + names.join(" · ")
      : isCustom ? "هنوز ستونی ننوشته‌اید." : "";

    const box = document.getElementById("shPerms");
    if(!t){ box.innerHTML = ""; return; }
    box.innerHTML = cols.map(c=>{
      /* ستونِ نمایشی (مثل «تاریخ ثبت») داده نیست و کسی نمی‌تواند
         عوضش کند، پس کشویی هم نمی‌خواهد. */
      if(!c.k || c.edit === "never")
        return '<div class="permrow"><span class="pn">' + esc(c.t) + '</span>' +
               '<span class="pf">خودکار — دستِ کسی نیست</span></div>';
      /* گزینهٔ خالی باید باشد، وگرنه ستونی که قاعدهٔ پیش‌فرض ندارد هیچ
         گزینه‌ای را «selected» نمی‌کند و مرورگر اولی را برمی‌دارد — یعنی
         جدولِ شرکت‌ها و سرورها بی‌آنکه کسی بخواهد قفلِ مدیر می‌شد. */
      const cur = permOf[c.k] || "";
      const dflt = c.edit
        ? ((SH_RULES.find(r=> r.id === c.edit) || {}).label || c.edit)
        : "طبقِ قفلِ مالکیت";
      const gone = offOf.has(c.k);
      /* ستونِ دلخواه: نام، نوعِ داده و دسترسی هر سه در همین یک ردیف */
      if(c.cus){
        const i = CUS.indexOf(c.cus);
        const KINDS = [["text","متن یک‌خطی"],["long","متن چندخطی"],["date","تاریخ"],
                       ["money","مبلغ"],["num","عدد"],["pick","کشویی"]];
        return '<div class="permrow cus' + (gone ? " gone" : "") + '">' +
          '<input class="cn" data-cn="' + i + '" value="' + esc(c.t) + '" maxlength="30">' +
          '<select class="ck" data-ck="' + i + '">' + KINDS.map(k=>
            '<option value="' + k[0] + '"' + (c.cus.kind === k[0] ? " selected" : "") +
            ">" + k[1] + "</option>").join("") + "</select>" +
          (c.cus.kind === "pick"
            ? '<input class="co" data-co="' + i + '" value="' + esc(c.cus.opts) +
              '" placeholder="باز/بسته/معوق">'
            : "") +
          '<select data-perm="' + esc(c.k) + '"' + (gone ? " disabled" : "") + ">" +
            '<option value=""' + (permOf[c.k] ? "" : " selected") + ">پیش‌فرض</option>" +
            SH_RULES.map(r=> '<option value="' + esc(r.id) + '"' +
              (r.id === (permOf[c.k] || "") ? " selected" : "") + ">" + esc(r.label) + "</option>").join("") +
          "</select>" +
          '<button type="button" class="poff" data-up="' + i + '" title="بالاتر"' +
            (i === 0 ? " disabled" : "") + ">▲</button>" +
          '<button type="button" class="poff" data-dn="' + i + '" title="پایین‌تر"' +
            (i === CUS.length - 1 ? " disabled" : "") + ">▼</button>" +
          '<button type="button" class="poff" data-del="' + i + '" title="حذفِ این ستون">✕</button>' +
        "</div>";
      }
      return '<div class="permrow' + (gone ? " gone" : "") + '"><span class="pn">' + esc(c.t) + '</span>' +
        '<select data-perm="' + esc(c.k) + '"' + (gone ? " disabled" : "") + ">" +
        '<option value=""' + (cur ? "" : " selected") + ">پیش‌فرض — " + esc(dflt) + "</option>" +
        SH_RULES.map(r=> '<option value="' + esc(r.id) + '"' +
          (r.id === cur ? " selected" : "") + ">" + esc(r.label) + "</option>").join("") +
        "</select>" +
        '<button type="button" class="poff" data-off="' + esc(c.k) + '" title="' +
          (gone ? "برگرداندنِ این ستون" : "برداشتنِ این ستون از جدول") + '">' +
          (gone ? "↩" : "✕") + "</button></div>";
    }).join("");
    box.querySelectorAll("[data-perm]").forEach(sel=>{
      sel.onchange = ()=> permOf[sel.getAttribute("data-perm")] = sel.value;
    });
    /* نام با change ثبت می‌شود نه با هر حرف، وگرنه هر کلید یک
       بازسازیِ کامل بود و مکان‌نما می‌پرید. */
    box.querySelectorAll("[data-cn]").forEach(el=>{
      el.onchange = ()=>{
        const i = Number(el.getAttribute("data-cn"));
        const t = (el.value || "").trim().slice(0,30);
        if(!t || CUS.some((c,j)=> j !== i && c.t === t)){ showCols(); return; }
        const was = "@" + CUS[i].t, now = "@" + t;
        if(permOf[was]){ permOf[now] = permOf[was]; delete permOf[was]; }
        if(offOf.has(was)){ offOf.delete(was); offOf.add(now); }
        CUS[i].t = t; showCols();
      };
    });
    box.querySelectorAll("[data-ck]").forEach(el=>{
      el.onchange = ()=>{ CUS[Number(el.getAttribute("data-ck"))].kind = el.value; showCols(); };
    });
    box.querySelectorAll("[data-co]").forEach(el=>{
      el.onchange = ()=>{ CUS[Number(el.getAttribute("data-co"))].opts = el.value; };
    });
    box.querySelectorAll("[data-del]").forEach(el=>{
      el.onclick = ()=>{ CUS.splice(Number(el.getAttribute("data-del")), 1); showCols(); };
    });
    const move = (i, d)=>{
      if(i + d < 0 || i + d >= CUS.length) return;
      const x = CUS[i]; CUS[i] = CUS[i + d]; CUS[i + d] = x; showCols();
    };
    box.querySelectorAll("[data-up]").forEach(el=>{
      el.onclick = ()=> move(Number(el.getAttribute("data-up")), -1); });
    box.querySelectorAll("[data-dn]").forEach(el=>{
      el.onclick = ()=> move(Number(el.getAttribute("data-dn")), 1); });
    box.querySelectorAll("[data-off]").forEach(btn=>{
      btn.onclick = ()=>{
        const k = btn.getAttribute("data-off");
        if(offOf.has(k)) offOf.delete(k); else offOf.add(k);
        showCols();
      };
    });
  };
  document.getElementById("shType").addEventListener("change", showCols);
  document.getElementById("shColAdd").addEventListener("click", addCol);
  document.getElementById("shColNew").addEventListener("keydown", e=>{
    if(e.key === "Enter"){ e.preventDefault(); addCol(); }
  });
  showCols();

  /* از روی نوعِ جدول یک شناسهٔ پیشنهادی می‌سازیم تا کسی مجبور نباشد
     خودش اسمِ انگلیسی دربیاورد. فقط تا وقتی دست نخورده باشد. */
  if(isNew){
    const idEl = document.getElementById("shId");
    let touched = false;
    idEl.addEventListener("input", ()=> touched = true);
    const suggest = ()=>{
      if(touched) return;
      idEl.value = document.getElementById("shType").value + "-" + String(Date.now()).slice(-4);
    };
    document.getElementById("shTitle").addEventListener("input", suggest);
    document.getElementById("shType").addEventListener("change", suggest);
  }
  const pgo = document.getElementById("shPresetGo");
  if(pgo){
    pgo.onclick = applyPreset;
    document.getElementById("shPreset").addEventListener("change", ()=>{
      const p = PRESETS.find(x=> x.id === document.getElementById("shPreset").value);
      document.getElementById("shPresetHint").textContent = p ? p.hint : "";
    });
  }

  document.getElementById("shSave").onclick = async ()=>{
    const body = {
      id: (document.getElementById("shId").value || b.id).trim().toLowerCase(),
      title: document.getElementById("shTitle").value.trim(),
      type: document.getElementById("shType").value,
      org: document.getElementById("shSrc").value === "org"
             ? document.getElementById("shOrg").value : "",
      members: Array.from(document.querySelectorAll("#shMem input:checked")).map(i=> i.value),
      mgrs: Array.from(document.querySelectorAll("#shMgr input:checked")).map(i=> i.value),
      rowlock: document.getElementById("shLock").checked ? 1 : 0,
      cols: CUS.map(c=> ({ t: c.t, kind: c.kind,
                           opts: c.kind === "pick" ? String(c.opts || "").split("/") : [] })),
      /* ستون‌های دلخواه با «@نام» می‌روند، مثلِ قاعده‌هایشان */
      off: Array.from(offOf),
      /* کلیدِ ستون‌های دلخواه در این فرم «@نام» است؛ سرور آن‌ها را با
         نام می‌شناسد، پس همان‌طور فرستاده می‌شوند. */
      perms: Array.from(document.querySelectorAll("#shPerms [data-perm]"))
        .reduce((a, sel)=>{ a[sel.getAttribute("data-perm")] = sel.value; return a; }, {})
    };
    const btn = document.getElementById("shSave");
    btn.disabled = true;
    const r = await api("/shared-boxes", { method:"POST", body: JSON.stringify(body) });
    if(!r.ok){ btn.disabled = false; say(r.data.error || "نشد.", true); return; }
    closeOverlay();
    say(r.data.created ? "ساخته شد." : "ذخیره شد.");
    loadShared();
  };
}

/* ---------- فاکتور فروش ----------
   شمارهٔ سفارش همان شمارهٔ فاکتور است؛ چیزِ تازه‌ای ساخته نمی‌شود تا
   یک خرید دو شماره نداشته باشد. مبلغ‌ها از خودِ ردیفِ سفارش می‌آیند،
   نه از پلن‌های امروز: اگر فردا قیمت‌ها عوض شود، فاکتورِ دیروز باید
   همان چیزی بماند که طرف پرداخت کرده. */
function money(n){ return fa(Number(n || 0).toLocaleString("en-US")); }

async function openInvoice(o){
  /* اگر هنوز سراغِ سربرگِ «تنظیمات سایت» نرفته‌ایم، مشخصاتِ فروشنده
     دستمان نیست؛ همین‌جا یک بار می‌گیریمش. */
  if(!SITE || !SITE.card){
    const r = await api("/site");
    if(r.ok && r.data.site) SITE = r.data.site;
  }
  const seats = Math.max(1, Number(o.seats || 1));
  const unit  = Number(o.price || 0) + Number(o.discount || 0);   /* پیش از تخفیف */
  const gross = unit;
  const off   = Number(o.discount || 0);
  const net   = Number(o.price || 0);
  const ways  = [
    SITE.phone    ? "تلفن: " + esc(SITE.phone) : "",
    SITE.email    ? "ایمیل: " + esc(SITE.email) : "",
    SITE.telegram ? "تلگرام: " + esc(SITE.telegram) : ""
  ].filter(Boolean).join(" · ");
  const job = (DATA.jobs || []).find(j=> j.id === o.job);
  const desc = "کارتابل ماهانهٔ SLTech — " + esc(o.plan)
             + (o.kind ? " (" + esc(KIND_FA[o.kind] || o.kind) + ")" : "")
             + (job ? " — " + esc(job.label) : "")
             + (o.days ? " — " + fa(o.days) + " روز" : "");

  openInvoiceBox(`
    <div class="invoice">
      <div class="inv-top">
        <div class="who">
          <h3>SLTech</h3>
          <div>${ways || "sltech.ir"}</div>
        </div>
        <div class="inv-title">
          <b>فاکتور فروش</b>
          <span>شمارهٔ فاکتور: <b dir="ltr">${esc(o.id)}</b><br>
                تاریخ: ${esc(faDateTime(o.created))}</span>
        </div>
      </div>

      <div class="inv-meta">
        <div class="r"><span>خریدار</span><span>${esc(o.name || "—")}</span></div>
        <div class="r"><span>راه تماس</span><span dir="ltr">${esc(o.contact || "—")}</span></div>
        <div class="r"><span>وضعیت</span><span>${esc((ORD_STATUS[o.status] || ORD_STATUS.new).label)}</span></div>
        ${o.slug ? `<div class="r"><span>آدرس کارتابل</span><span dir="ltr">${esc(o.slug)}</span></div>` : ``}
      </div>

      <table class="inv-tab">
        <thead><tr>
          <th style="width:34px">#</th><th>شرح</th>
          <th style="width:60px">تعداد</th>
          <th style="width:110px">مبلغ واحد</th>
          <th style="width:120px">جمع</th>
        </tr></thead>
        <tbody><tr>
          <td>۱</td>
          <td class="desc">${desc}</td>
          <td>${fa(seats)}</td>
          <td>${money(Math.round(gross / seats))}</td>
          <td>${money(gross)}</td>
        </tr></tbody>
      </table>

      <div class="inv-sum">
        <div class="r"><span>جمع کل</span><span>${money(gross)} تومان</span></div>
        ${off ? `<div class="r off"><span>تخفیف${o.coupon ? ' (' + esc(o.coupon) + ')' : ''}</span>
                   <span>− ${money(off)} تومان</span></div>` : ``}
        <div class="r total"><span>مبلغ قابل پرداخت</span><span>${money(net)} تومان</span></div>
      </div>

      ${SITE.card ? `<div class="inv-pay">
        پرداخت به شمارهٔ کارت <b dir="ltr">${esc(SITE.card)}</b>
        ${SITE.cardName ? "به نام " + esc(SITE.cardName) : ""}
        <br>پس از واریز، فیش را برای پشتیبانی بفرستید تا کارتابل ساخته شود.
      </div>` : ``}

      ${o.note ? `<div class="inv-foot">توضیح خریدار: ${esc(o.note)}</div>` : ``}
      <div class="inv-foot">این فاکتور از پنل SLTech صادر شده و نیازی به مهر و امضا ندارد.</div>
    </div>
    <div class="ov-acts">
      <button class="btn btn-main" id="invPrint">چاپ / ذخیرهٔ PDF</button>
      <button class="btn" onclick="closeOverlay()">بستن</button>
    </div>`);

  const pb = document.getElementById("invPrint");
  if(pb) pb.onclick = ()=> window.print();
}

/* همان پنجرهٔ معمولی، با یک کلاسِ اضافه که پهن‌ترش می‌کند */
function openInvoiceBox(html){
  const box = document.getElementById("ovBox");
  box.classList.add("inv");
  box.innerHTML = html;
  document.getElementById("ov").hidden = false;
}

/* سفارشی که منتظرِ ساخته شدنِ کارتابلش هستیم */
let PENDING_ORDER = null;

/* ---------- پیام‌ها ---------- */
const PF_NAME = { sltg:"تلگرام", slbale:"بله", slweb:"فرمِ سایت" };

async function loadMessages(){
  const box = document.getElementById("msgBody");
  loading(box);
  const r = await api("/messages");
  if(!r.ok){ box.textContent = r.data.error || "نشد."; return; }
  const items = r.data.items || [];
  /* باز کردنِ این تب یعنی دیدمشان: تا زمانِ تازه‌ترین پیام «خوانده»
     می‌شود و شمارندهٔ زنگوله خاموش می‌شود. تا دیروز پیامِ تازه هیچ
     نشانی نداشت و باید خودِ آدم سر می‌زد. */
  markMessagesSeen(items);
  if(!items.length){ box.textContent = "هنوز پیامی نیامده."; return; }

  /* پیام‌ها بر اساس گفتگو دسته می‌شوند، وگرنه فهرستِ درهمی می‌شد که
     معلوم نیست کدام جواب مالِ کدام سؤال است. */
  const threads = new Map();
  for(const it of items){
    const k = it.platform + "|" + it.chat_id;
    if(!threads.has(k)) threads.set(k, { pf:it.platform, chat:it.chat_id,
                                         name:it.name||"", phone:it.phone||"", msgs:[] });
    const t = threads.get(k);
    if(it.name && !t.name) t.name = it.name;
    if(it.phone && !t.phone) t.phone = it.phone;
    t.msgs.push(it);
  }
  box.innerHTML = Array.from(threads.values()).map(t=>{
    const lines = t.msgs.slice().reverse().map(mm=>`
      <div class="mline ${mm.dir === "in" ? "in" : "out"}">
        <span class="mt">${esc(faDateTime(mm.created))}</span>
        <span class="mx">${esc(mm.text || "")}</span>
      </div>`).join("");
    const canReply = t.pf !== "slweb";
    return `<div class="thread">
      <div class="thead">
        <b>${esc(t.name || "ناشناس")}</b>
        <span class="pill pill-builtin">${esc(PF_NAME[t.pf] || t.pf)}</span>
        ${t.phone ? `<span class="hint2" dir="ltr">${esc(t.phone)}</span>` : ``}
        <span class="hint2" dir="ltr">${esc(t.chat)}</span>
      </div>
      <div class="mbody">${lines}</div>
      ${canReply
        ? `<div class="mreply">
             <input type="text" class="rtext" placeholder="جواب…" autocomplete="off">
             <button class="btn" data-reply="${esc(t.pf)}|${esc(t.chat)}">بفرست</button>
           </div>`
        : `<div class="hint">این از فرمِ سایت آمده و گفتگویی ندارد — از همان راهِ تماسی که
             گذاشته جوابش را بدهید.</div>`}
    </div>`;
  }).join("");

  box.querySelectorAll("[data-reply]").forEach(btn=>{
    btn.onclick = async ()=>{
      const [pf, chat] = btn.dataset.reply.split("|");
      const input = btn.closest(".mreply").querySelector(".rtext");
      const text = input.value.trim();
      if(!text) return;
      btn.disabled = true;
      const r = await api("/messages/reply", { method:"POST",
        body: JSON.stringify({ pf, chat, text }) });
      btn.disabled = false;
      if(!r.ok){ say(r.data.error || "نشد.", true); return; }
      input.value = "";
      say("جواب رفت.");
      loadMessages();
    };
  });
}

/* ---------- تنظیماتِ سایت ---------- */
let SITE = { plans: [] };

function planRow(pl){
  pl = pl || { name:"", price:"", days:"", note:"" };
  const d = document.createElement("div");
  d.className = "planrow";
  d.innerHTML = `
    <input class="p-name"  type="text"   placeholder="نام پلن (لازم)" value="${esc(pl.name||"")}">
    <select class="p-tier" title="نوعِ پلن">
      <option value="personal"${pl.tier === "org" ? "" : " selected"}>شخصی — به ازای هر کارتابل</option>
      <option value="org"${pl.tier === "org" ? " selected" : ""}>سازمانی — قیمتِ پایه برای چند نفر</option>
    </select>
    <input class="p-price" type="number" dir="ltr" min="0" placeholder="قیمتِ پایه (تومان)" value="${pl.price ?? ""}">
    <input class="p-base"  type="number" dir="ltr" min="1" max="200" placeholder="تا چند نفر" value="${pl.baseSeats ?? ""}">
    <input class="p-per"   type="number" dir="ltr" min="0" placeholder="هر نفرِ اضافه" value="${pl.perSeat ?? ""}">
    <input class="p-days"  type="number" dir="ltr" min="0" max="3650" placeholder="روز" value="${pl.days ?? ""}">
    <input class="p-note"  type="text"   placeholder="یک خط توضیح (اختیاری)" value="${esc(pl.note||"")}">
    <button type="button" class="x" title="بردار">✕</button>`;
  d.querySelector(".x").onclick = ()=> d.remove();
  return d;
}

function renderPlans(list){
  const box = document.getElementById("stPlans");
  box.innerHTML = "";
  (list && list.length ? list : [null]).forEach(pl=> box.appendChild(planRow(pl)));
}

/* فهرستِ همهٔ بخش‌ها با قیمتِ هرکدام. نام‌ها و رایگان‌ها از سرور
   می‌آیند تا با صفحهٔ خرید یکی بماند. */
const VIEW_ORDER = [
  /* فقط بخش‌های واقعیِ هر قالب. نام‌های آماده گروهِ خودشان را دارند و
     اگر این‌جا هم بیایند، دو بار در فهرست می‌نشینند و دو کادرِ قیمت
     برای یک چیز ساخته می‌شود. */
  ["قالبِ عمومی", ["servers","companies","mvpn"]],
  ["قالبِ مالی",  ["invoices","payables","payablenotes","receivablenotes",
                   "expenses","bank","budget","parties"]],
  ["در همهٔ شغل‌ها", ["datetools","report"]],
  ["بخش‌های آماده", ["contracts","assets","vendors","meetings","feedback","training"]]
];

function renderViewPrices(){
  const box = document.getElementById("stViewPrices");
  const labels = SITE.viewLabels || {};
  const free = SITE.freeViews || ["datetools"];
  const have = SITE.viewPrices || {};
  const dflt = SITE.viewPriceDefaults || {};
  box.innerHTML = VIEW_ORDER.map(([group, ids])=>{
    const rows = ids.filter(v => labels[v]).map(v=>{
      const isFree = free.indexOf(v) >= 0;
      return `<label class="vprice-row${isFree ? " free" : ""}">
        <span>${esc(labels[v] || v)}</span>
        ${isFree
          ? `<em>در قیمت — رایگان</em>`
          : `<input type="number" dir="ltr" min="0" data-vp="${esc(v)}"
                    placeholder="پیش‌فرض" value="${have[v] ?? (dflt[v] ?? "")}">`}
      </label>`;
    }).join("");
    return rows ? `<div class="vprice-g"><b>${esc(group)}</b>${rows}</div>` : "";
  }).join("");
}

function readViewPrices(){
  const out = {};
  document.querySelectorAll("#stViewPrices [data-vp]").forEach(i=>{
    const v = i.value.trim();
    if(v !== "") out[i.dataset.vp] = Number(v);
  });
  return out;
}

function readPlans(){
  return Array.from(document.querySelectorAll("#stPlans .planrow")).map(r=>{
    const tier = r.querySelector(".p-tier").value === "org" ? "org" : "personal";
    const price = Number(r.querySelector(".p-price").value || 0);
    const base = Number(r.querySelector(".p-base").value || 0);
    const per = r.querySelector(".p-per").value;
    return {
      name: r.querySelector(".p-name").value.trim(),
      tier, price,
      /* خالی گذاشتن باید کارِ درست را بکند، نه اینکه پلن را بشکند:
         شخصی یعنی یک کارتابل و همان قیمت برای هرکدام؛ سازمانی یعنی
         دو نفرِ پایه. */
      baseSeats: base > 0 ? base : (tier === "org" ? 2 : 1),
      perSeat: per === "" ? (tier === "org" ? 0 : price) : Number(per || 0),
      days: Number(r.querySelector(".p-days").value || 0),
      note: r.querySelector(".p-note").value.trim()
    };
  }).filter(p=> p.name);
}

function paintBots(bots, live){
  const el = document.getElementById("botsLive");
  if(el){
    const n = (live || []).length;
    el.innerHTML = n
      ? SP('key') + " کدِ ورودِ دومرحله‌ای، رمزِ تازهٔ کارتابل‌ها، و کدِ بازیابیِ «دیتای شخصی» " +
        "فقط به <b>" + (live || []).map(esc).join("</b> و <b>") + "</b> می‌روند." +
        (n === 1 ? " تنها همین یک کانال — اگر بیفتد، هیچ‌کدامِ این کدها نمی‌رسند." : "")
      : SP('ban') + " هیچ کانالِ زنده‌ای نیست: پشتیبان ساخته می‌شود ولی جایی نمی‌رود، و کدِ " +
        "ورود و رمزِ تازه و کدِ بازیابی هم به دستِ کسی نمی‌رسد.";
    el.style.color = n ? "" : "var(--bad-ink, var(--red))";
  }
  const mark = (el2, b)=>{
    el2.textContent = b && b.set ? "— گذاشته شده (…" + b.tail + ")" : "— هنوز گذاشته نشده";
  };
  mark(document.getElementById("stTgHas"), bots && bots.telegram);
  mark(document.getElementById("stBaleHas"), bots && bots.bale);
  mark(document.getElementById("stOldHas"), bots && bots.old);
  const oc = document.getElementById("stOldChat");
  if(oc) oc.value = (bots && bots.old && bots.old.chat) || "";
}

function paintSite(d){
  SITE = d.site || { plans: [] };
  const v = (id, val)=>{ const el = document.getElementById(id); if(el) el.value = val || ""; };
  v("stTelegram", SITE.telegram); v("stBale", SITE.bale);
  v("stPhone", SITE.phone);       v("stEmail", SITE.email);
  v("stCard", SITE.card);         v("stCardName", SITE.cardName);
  v("stTgChat", SITE.tgChat);     v("stBaleChat", SITE.baleChat);
  renderPlans(SITE.plans);
  document.getElementById("stExtraPrice").value = SITE.extraPrice || "";
  document.getElementById("stRatesStale").value =
    SITE.ratesStaleHours === undefined ? "" : SITE.ratesStaleHours;
  document.getElementById("stCustomPrice").value = SITE.customPrice || "";
  renderViewPrices();
  paintBots(d.bots, d.botsLive);
}

/* ---------- کدهای تخفیف ---------- */
async function loadCoupons(){
  const box = document.getElementById("cpList");
  const r = await api("/coupons");
  if(!r.ok){ box.textContent = r.data.error || "نشد."; return; }
  const items = r.data.items || [];
  if(!items.length){ box.textContent = "هنوز کدی ساخته نشده."; return; }
  box.innerHTML = `<table class="cptab"><thead><tr>
      <th>کد</th><th>تخفیف</th><th>حداقل</th><th>استفاده</th><th>مهلت</th><th></th>
    </tr></thead><tbody>` + items.map(c=>{
    const left = c.expires ? (c.expires > Date.now()
        ? "تا " + faDateTime(c.expires) : "تمام شده") : "بی‌مهلت";
    const uses = c.max_uses ? fa(c.used) + " از " + fa(c.max_uses) : fa(c.used);
    return `<tr class="${(!c.active || (c.expires && c.expires < Date.now()) ||
                          (c.max_uses && c.used >= c.max_uses)) ? "cpdead" : ""}">
      <td dir="ltr"><b>${esc(c.code)}</b></td>
      <td>${c.kind === "amount" ? fa(Number(c.value).toLocaleString("en-US")) + " تومان"
                                : fa(c.value) + "٪"}</td>
      <td>${c.min_total ? fa(Number(c.min_total).toLocaleString("en-US")) : "—"}</td>
      <td>${uses}</td>
      <td>${esc(left)}</td>
      <td><button class="btn btn-danger btn-ic" data-cpdel="${esc(c.code)}" title="بردار">${ICON.trash}</button></td>
    </tr>`; }).join("") + "</tbody></table>";

  box.querySelectorAll("[data-cpdel]").forEach(b=>{
    b.onclick = async ()=>{
      if(!confirm("کد «" + b.dataset.cpdel + "» برداشته شود؟")) return;
      const r = await api("/coupons/" + encodeURIComponent(b.dataset.cpdel), { method:"DELETE" });
      if(!r.ok){ say(r.data.error || "نشد.", true); return; }
      say("کد برداشته شد."); loadCoupons();
    };
  });
}

/* ---------- مقاله‌های دامنهٔ پنل ----------
   مقاله‌های فروشگاه جای دیگری‌اند. این‌ها مالِ sltech.ir هستند و
   همان‌جا در /maghale/ دیده می‌شوند. */
async function loadArticles(){
  const box = document.getElementById("arList");
  if(!box) return;
  box.textContent = "…";
  const r = await api("/articles");
  if(!r.ok){ box.textContent = "نشد خواند."; return; }
  const items = r.data.articles || [];
  if(!items.length){ box.innerHTML = '<p class="sub">هنوز مقاله‌ای نوشته نشده.</p>'; return; }
  box.innerHTML = items.map(a=>`
    <div class="nwrow" data-slug="${esc(a.slug)}">
      <div class="top">
        <b style="flex:1">${esc(a.title)}</b>
        <span class="st ${a.published ? "sent" : ""}">${a.published ? "منتشر شده" : "پیش‌نویس"}</span>
        <span class="when">${faDateTime(a.created)}</span>
      </div>
      <div class="sub" style="margin:0 0 8px">${esc(a.excerpt || "")}</div>
      <div class="acts">
        <button class="btn btn-sm" data-edit="1">ویرایش</button>
        <a class="btn btn-sm btn-ghost" target="_blank" rel="noopener"
           href="/maghale/${esc(a.slug)}/">دیدنش</a>
        <button class="btn btn-sm btn-ghost" data-del="1">پاک کن</button>
      </div>
    </div>`).join("");
}

function arFill(a){
  document.getElementById("arSlug").value = a ? a.slug : "";
  document.getElementById("arTitle").value = a ? a.title : "";
  document.getElementById("arExcerpt").value = a ? (a.excerpt || "") : "";
  document.getElementById("arBody").value = a ? (a.body || "") : "";
  document.getElementById("arPub").checked = a ? !!a.published : true;
}

function setupArticles(){
  const st = t => { const e = document.getElementById("arState"); if(e) e.textContent = t || ""; };

  const save = document.getElementById("arSave");
  if(save) save.addEventListener("click", async ()=>{
    const payload = {
      slug: document.getElementById("arSlug").value.trim().toLowerCase(),
      title: document.getElementById("arTitle").value.trim(),
      excerpt: document.getElementById("arExcerpt").value.trim(),
      body: document.getElementById("arBody").value,
      published: document.getElementById("arPub").checked ? 1 : 0
    };
    st("در حال ذخیره…");
    const r = await api("/articles", { method:"POST", body: JSON.stringify(payload) });
    st(r.ok ? "✓ ذخیره شد — " + r.data.url : (r.data.error || "ذخیره نشد"));
    if(r.ok) loadArticles();
  });

  const fresh = document.getElementById("arNew");
  if(fresh) fresh.addEventListener("click", ()=>{ arFill(null); st("نوشتهٔ تازه"); });

  const list = document.getElementById("arList");
  if(list) list.addEventListener("click", async e=>{
    const row = e.target.closest(".nwrow");
    if(!row) return;
    const slug = row.dataset.slug;
    if(e.target.dataset.edit){
      const r = await api("/articles/" + encodeURIComponent(slug));
      if(r.ok){ arFill(r.data.article); st("برای ویرایش باز شد"); window.scrollTo(0,0); }
    }
    if(e.target.dataset.del){
      if(!confirm("مقالهٔ «" + slug + "» پاک شود؟")) return;
      const r = await api("/articles/" + encodeURIComponent(slug), { method:"DELETE" });
      if(r.ok) loadArticles();
    }
  });
}

async function setupSite(){
  document.getElementById("cpSave").onclick = async ()=>{
    const btn = document.getElementById("cpSave");
    const g = id => document.getElementById(id).value.trim();
    btn.disabled = true;
    const r = await api("/coupons", { method:"POST", body: JSON.stringify({
      code: g("cpCode"), kind: document.getElementById("cpKind").value,
      value: g("cpValue"), min_total: g("cpMin"), max_uses: g("cpMax"), days: g("cpDays")
    })});
    btn.disabled = false;
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    ["cpCode","cpValue","cpMin","cpMax","cpDays"].forEach(i=> document.getElementById(i).value = "");
    say("کد <b dir=\"ltr\">" + esc(r.data.code) + "</b> ثبت شد.");
    loadCoupons();
  };
  loadCoupons();

  document.getElementById("stStdPlans").onclick = ()=>{
    const std = SITE.planDefaults || [];
    if(!std.length){ say("پلنِ پیشنهادی‌ای تعریف نشده.", true); return; }
    const cur = readPlans();
    /* جایگزین می‌کند، نه اضافه — وگرنه پلن‌های قدیمی می‌مانند و سایت
       چهار کارت نشان می‌دهد. پس اول می‌پرسد. */
    if(cur.length && !confirm(
        "پلن‌های فعلی (" + cur.map(p=> p.name).join("، ") + ") برداشته و " +
        "دو پلنِ پیشنهادی جایشان گذاشته شود؟\n\nتا «ذخیرهٔ تنظیمات» را نزنید " +
        "روی سایت چیزی عوض نمی‌شود.")) return;
    renderPlans(std);
    say("گذاشته شد. نگاهی بیندازید و «ذخیرهٔ تنظیمات» را بزنید.");
  };

  document.getElementById("stAddPlan").onclick = ()=>{
    const box = document.getElementById("stPlans");
    const row = planRow(null);
    box.appendChild(row);
    row.querySelector(".p-name").focus();
  };

  const test = async (bot, btn)=>{
    btn.disabled = true; const t = btn.textContent; btn.textContent = "…";
    const chat = document.getElementById(bot === "bale" ? "stBaleChat" : "stTgChat").value.trim();
    const r = await api("/site/bot-test", { method:"POST", body: JSON.stringify({ bot, chat }) });
    say(r.ok ? "پیام آزمایشی رفت. اگر در گفتگو دیدیدش، این ربات درست تنظیم است."
             : (r.data.error || "نشد."), !r.ok);
    btn.disabled = false; btn.textContent = t;
  };
  document.getElementById("stHook").onclick = async (e)=>{
    const btn = e.currentTarget, note = document.getElementById("stHookNote");
    btn.disabled = true; note.textContent = "…";
    const r = await api("/messages/hook", { method:"POST", body:"{}" });
    btn.disabled = false;
    if(!r.ok){ note.textContent = ""; say(r.data.error || "نشد.", true); return; }
    const h = r.data.hooks || {};
    const okd = ["telegram","bale"].filter(k=> h[k] && h[k].ok);
    const bad_ = ["telegram","bale"].filter(k=> h[k] && !h[k].ok)
      .map(k=> (k==="bale"?"بله":"تلگرام") + ": " + (h[k].error||"نشد"));
    note.textContent = okd.length ? "✅ وصل شد: " + okd.map(k=> k==="bale"?"بله":"تلگرام").join("، ") : "";
    say(okd.length ? "ربات‌ها وصل شدند." + (bad_.length ? "<br>" + esc(bad_.join(" — ")) : "")
                   : esc(bad_.join(" — ") || "هیچ‌کدام وصل نشد."), !okd.length);
  };

  document.getElementById("stTgTest").onclick = e => test("telegram", e.currentTarget);
  document.getElementById("stBaleTest").onclick = e => test("bale", e.currentTarget);

  document.getElementById("stSave").onclick = async ()=>{
    const btn = document.getElementById("stSave");
    const g = id => document.getElementById(id).value.trim();
    btn.disabled = true; btn.textContent = "…";
    const r = await api("/site", { method:"PUT", body: JSON.stringify({
      telegram: g("stTelegram"), bale: g("stBale"),
      phone: g("stPhone"), email: g("stEmail"),
      card: g("stCard"), cardName: g("stCardName"),
      tgChat: g("stTgChat"), baleChat: g("stBaleChat"),
      /* توکن فقط وقتی می‌رود که چیزی تایپ شده باشد */
      tgToken: g("stTgToken"), baleToken: g("stBaleToken"),
      oldToken: g("stOldToken"),
      plans: readPlans(),
      extraPrice: Number(g("stExtraPrice") || 0),
      ratesStaleHours: g("stRatesStale") === "" ? 12 : Number(g("stRatesStale")),
      customPrice: Number(g("stCustomPrice") || 0),
      viewPrices: readViewPrices()
    })});
    btn.disabled = false; btn.textContent = "ذخیرهٔ تنظیمات";
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    /* کادرِ توکن خالی می‌شود تا کسی از روی صفحه نخواندش */
    document.getElementById("stTgToken").value = "";
    document.getElementById("stBaleToken").value = "";
    document.getElementById("stOldToken").value = "";
    paintSite(r.data);
    say("تنظیمات ذخیره شد.");
  };

  const r = await api("/site");
  if(r.ok) paintSite(r.data);
}

/* ---------- کلیدها ---------- */
function renderEscrowState(){
  document.getElementById("escrowState").innerHTML = DATA.escrowReady
    ? SP('done') + " کلید ساخته شده. کارتابل‌هایی که رمزِ دیتای شخصی‌شان نزد شماست: <b>" +
      DATA.items.filter(p=>p.hasEscrow).length + "</b> از " + DATA.items.length + "."
    : SP('warn') + " هنوز کلیدی نیست. تا وقتی نباشد، رمزِ فراموش‌شدهٔ دیتای شخصی هیچ راهِ بازگشتی ندارد.";
  document.getElementById("ekGo").textContent = DATA.escrowReady ? "ساختن کلید تازه" : "ساختن کلید";
}

function setupKeys(){
  const au = document.getElementById("auName");
  au.value = ADMIN_USER || "admin";
  document.getElementById("auGo").onclick = async ()=>{
    const user = au.value.trim().toLowerCase();
    if(!user){ say("نام کاربری را بنویسید.", true); return; }
    const r = await api("/admin-user", { method:"POST", body: JSON.stringify({ user }) });
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    ADMIN_USER = r.data.user; au.value = ADMIN_USER;
    say("از این به بعد با <code dir=\"ltr\">" + esc(ADMIN_USER) + "</code> وارد شوید.");
  };

  document.getElementById("apGo").onclick = async ()=>{
    const btn = document.getElementById("apGo");
    const cur = document.getElementById("apCur").value;
    const np = document.getElementById("apNew").value;
    if(np !== document.getElementById("apNew2").value){ say("تکرار رمز نمی‌خواند.", true); return; }
    if(np.length < 10){ say("رمزِ ادمین دست‌کم ۱۰ حرف باشد.", true); return; }

    /* کلیدِ اضطراری پشتِ همین رمز است، پس قبل از عوض‌شدنش باید با
       رمزِ تازه دوباره پیچیده شود — وگرنه پشتِ رمزِ قدیمی جا می‌ماند و
       دیگر هیچ‌وقت باز نمی‌شود.

       بودنِ کلید را از خودِ سرور می‌پرسیم، نه از فهرستی که لحظهٔ باز
       شدنِ صفحه بار شده: اگر کلید را در یک زبانهٔ دیگر ساخته باشید،
       این صفحه از آن بی‌خبر است و کلید پشتِ رمزِ قدیمی جا می‌ماند. */
    let priv;
    const ek = await api("/escrow-key");
    if(ek.ok && ek.data && ek.data.priv){
      btn.disabled = true; btn.textContent = "…";
      try{
        priv = await rewrapEscrowKey(cur, np);
      }catch(ex){
        btn.disabled = false; btn.textContent = "عوض کن";
        say(ex.message || String(ex), true);
        return;
      }
    }

    btn.disabled = true; btn.textContent = "…";
    const r = await api("/password", { method:"POST",
      body: JSON.stringify({ current: cur, password: np, ...(priv ? { priv } : {}) }) });
    btn.disabled = false; btn.textContent = "عوض کن";
    if(!r.ok){ say(r.data.error || "نشد.", true); return; }
    ["apCur","apNew","apNew2"].forEach(i=> document.getElementById(i).value = "");
    say("رمز ادمین عوض شد. بقیهٔ نشست‌ها بسته شدند." +
        (priv ? "<br>کلیدِ اضطراری هم با رمزِ تازه دوباره پیچیده شد." : ""));
  };

  document.getElementById("mgGo").onclick = async ()=>{
    const btn = document.getElementById("mgGo");
    const note = document.getElementById("mgNote");
    const adminPass = document.getElementById("mgAdmin").value;
    const oldPass = document.getElementById("mgOld").value;
    note.textContent = "";
    if(!adminPass || !oldPass){ say("هر دو کادر را پر کنید.", true); return; }
    btn.disabled = true; btn.textContent = "…";
    try{
      /* اگر کلید از قبل با رمزِ ادمین باز شود، همین را می‌گوییم و
         دست به چیزی نمی‌زنیم. */
      const { pkcs8, legacy } = await escrowPkcs8(adminPass, oldPass);
      if(!legacy){
        note.textContent = "این کلید از قبل با رمزِ ادمین باز می‌شود — چیزی برای انتقال نبود.";
      }else{
        const r = await api("/escrow-rewrap", { method:"POST", body: JSON.stringify({
          password: adminPass, priv: await wrapPkcs8(pkcs8, adminPass) })});
        if(!r.ok) throw new Error(r.data.error || "ذخیره نشد.");
        note.textContent = "✅ منتقل شد. از این به بعد همان رمزِ ورودِ ادمین کافی است.";
        say("کلیدِ اضطراری به رمزِ ادمین منتقل شد.");
      }
      document.getElementById("mgAdmin").value = "";
      document.getElementById("mgOld").value = "";
    }catch(ex){ say(ex.message || String(ex), true); }
    btn.disabled = false; btn.textContent = "انتقال بده";
  };

  document.getElementById("ekGo").onclick = async ()=>{
    const pass = document.getElementById("ekPass").value;
    if(!pass){ say("رمزِ ادمین را بزنید.", true); return; }
    /* اول از سرور می‌پرسیم رمز درست است یا نه. اگر نپرسیم، یک اشتباهِ
       تایپی کلیدی می‌سازد که هیچ‌وقت باز نمی‌شود. */
    const v = await api("/verify-password", { method:"POST", body: JSON.stringify({ password: pass }) });
    if(!v.ok){ say(v.data.error || "رمز ادمین درست نیست.", true); return; }
    if(DATA.escrowReady && !confirm(
        "کلیدِ تازه جایگزینِ کلیدِ فعلی می‌شود.\n\n" +
        "• بسته‌هایی که با کلیدِ قبلی پیچیده شده‌اند دیگر باز نمی‌شوند و " +
        "همین‌جا برداشته می‌شوند.\n" +
        "• دیتای شخصیِ هیچ کاربری از دست نمی‌رود؛ رمزِ خودش مثل قبل بازش می‌کند.\n" +
        "• دسترسیِ اضطراریِ شما خودش برمی‌گردد: دفعهٔ بعد که هر کاربر " +
        "صندوقش را باز کند، مرورگرش پاکتِ تازه می‌سپارد.\n\nادامه بدهم؟")) return;

    const btn = document.getElementById("ekGo");
    btn.disabled = true; btn.textContent = "در حال ساختن…";
    try{
      const pair = await crypto.subtle.generateKey(
        { name:"RSA-OAEP", modulusLength:2048, publicExponent:new Uint8Array([1,0,1]), hash:"SHA-256" },
        true, ["encrypt","decrypt"]);
      const pub = await crypto.subtle.exportKey("jwk", pair.publicKey);
      const pkcs8 = await crypto.subtle.exportKey("pkcs8", pair.privateKey);
      const salt = crypto.getRandomValues(new Uint8Array(16));
      const iv = crypto.getRandomValues(new Uint8Array(12));
      const key = await keyFrom(pass, salt, ["encrypt"]);
      const cipher = await crypto.subtle.encrypt({ name:"AES-GCM", iv }, key, pkcs8);
      const r = await api("/escrow-key", { method:"POST", body: JSON.stringify({
        pub, priv: { salt: b64(salt), iv: b64(iv), cipher: b64(cipher) },
        replace: !!DATA.escrowReady
      })});
      if(!r.ok) throw new Error(r.data.error || "ذخیره نشد.");
      document.getElementById("ekPass").value = "";
      const dropped = Number(r.data.dropped || 0);
      say("کلید ساخته و ذخیره شد. از این به بعد با همین رمزِ ادمین باز می‌شود." +
        (dropped
          ? "<br>" + fa(dropped) + " پاکتِ قدیمی که با کلیدِ قبلی پیچیده شده بود برداشته شد. " +
            "هر کاربر دفعهٔ بعد که صندوقش را باز کند، پاکتِ تازه‌اش خودش می‌نشیند."
          : ""));
      loadPlanners();
    }catch(ex){ say(ex.message || String(ex), true); }
    btn.disabled = false;
    renderEscrowState();
  };
}

/* ==========================================================================
   گزارش
   نمودارها با همین div و CSS ساخته می‌شوند، نه کتابخانهٔ بیرونی: این
   صفحه نباید برای نشان دادنِ چهار میله منتظرِ اینترنت بماند.
   ========================================================================== */
let REPORT = null;

/* رنگِ هویتِ هر نوع. جای ثابتی دارد و با فیلتر عوض نمی‌شود. */
const KIND_COLOR = { it:"var(--s-it)", fin:"var(--s-fin)", gen:"var(--s-gen)" };

function kb(n){
  if(!n) return "۰";
  if(n < 1024) return fa(n) + " بایت";
  if(n < 1024*1024) return fa((n/1024).toFixed(1)) + " کیلوبایت";
  return fa((n/1024/1024).toFixed(2)) + " مگابایت";
}
function daysAgo(ms, now){ return ms ? Math.floor((now - ms) / 86400000) : null; }
function agoText(ms, now){
  if(!ms) return "هرگز";
  const d = daysAgo(ms, now);
  if(d <= 0) return "امروز";
  if(d === 1) return "دیروز";
  if(d < 30) return fa(d) + " روز پیش";
  if(d < 365) return fa(Math.floor(d/30)) + " ماه پیش";
  return fa(Math.floor(d/365)) + " سال پیش";
}
function faDate(ms){
  try{ return new Intl.DateTimeFormat("fa-IR-u-ca-persian",
    {month:"long", day:"numeric"}).format(new Date(ms)); }
  catch(e){ return ""; }
}

async function loadReport(){
  const r = await api("/report");
  if(!r.ok){ say(r.data.error || "گزارش نیامد.", true); return; }
  REPORT = r.data;
  renderMix(); renderSize(); renderActivity(); renderReportTable();
}

/* ترکیب: یک میلهٔ افقی با برچسبِ مستقیم. برای چهار پنج کارتابل، نمودار
   دایره‌ای بیشتر تزئین است تا اطلاعات. */
function renderMix(){
  const el = document.getElementById("rMix");
  const items = REPORT.planners;
  const total = items.length || 1;
  const seen = DATA.kinds.map(k=>({ id:k.id, label:k.label,
    n: items.filter(p=>p.kind===k.id).length })).filter(k=>k.n > 0);
  if(!seen.length){ el.innerHTML = `<p class="chart-empty">کارتابلی نیست.</p>`; return; }
  el.innerHTML =
    `<div class="mix">${seen.map(k=>
      `<i style="width:${(k.n/total*100).toFixed(2)}%;background:${KIND_COLOR[k.id]||'var(--bar)'}"
          title="${esc(k.label)}: ${fa(k.n)}"></i>`).join("")}</div>
     <div class="legend">${seen.map(k=>
      `<b style="--c:${KIND_COLOR[k.id]||'var(--bar)'}">${esc(k.label)}
        <span class="v">${fa(k.n)}</span></b>`).join("")}</div>`;
}

/* حجم داده: اندازه است نه هویت، پس یک رنگ بس است. */
function renderSize(){
  const el = document.getElementById("rSize");
  const items = REPORT.planners.slice().sort((a,b)=> b.bytes - a.bytes);
  if(!items.length || !items[0].bytes){
    el.innerHTML = `<p class="chart-empty">هنوز داده‌ای ذخیره نشده.</p>`; return; }
  const max = items[0].bytes || 1;
  el.innerHTML = `<div class="bars">${items.map(p=>`
    <div class="bar-row">
      <span class="nm" title="${esc(p.name)}">${esc(p.name)}</span>
      <span class="bar-track"><span class="bar-fill" style="width:${
        Math.max(2, p.bytes/max*100).toFixed(1)}%"></span></span>
      <span class="v">${kb(p.bytes)}</span>
    </div>`).join("")}</div>`;
}

function renderActivity(){
  const el = document.getElementById("rAct");
  const a = REPORT.activity || [];
  if(!a.length || !a.some(d=>d.n)){
    el.innerHTML = `<p class="chart-empty">در سی روز گذشته کاری در پنل انجام نشده.</p>`; return; }
  const max = Math.max(...a.map(d=>d.n), 1);
  el.innerHTML = `
    <div class="cols">${a.map(d=>`
      <span class="col${d.n?'':' zero'}" style="height:${d.n? Math.max(6, d.n/max*100) : 2}%"
        title="${esc(faDate(d.at))} — ${fa(d.n)} کار"></span>`).join("")}</div>
    <div class="cols-x"><span>${esc(faDate(a[0].at))}</span>
      <span>${esc(faDate(a[a.length-1].at))}</span></div>`;
}

/* وضعیت — رنگ به‌تنهایی حرف نمی‌زند؛ نشانه و نوشته هم کنارش هست. */
function backupChip(b, now){
  if(!b || !b.at) return `<span class="chip chip-none">— بی‌سابقه</span>`;
  if(b.ok === false) return `<span class="chip chip-bad" title="${esc(b.error||"")}">✕ نرفت</span>`;
  /* رفت، ولی نه به همهٔ ربات‌ها. تا امروز این حالت همان «✓ رفت»ِ سبز
     را می‌گرفت، پس از این جدول هیچ‌وقت معلوم نمی‌شد که یک کانال
     ماه‌ها است چیزی نمی‌گیرد. */
  if((b.failed || []).length)
    return `<span class="chip chip-warn" title="${esc("نرسید به: " + (b.failed||[]).join(" / "))}">! ناقص</span>`;
  const d = daysAgo(b.at, now);
  if(d > 2) return `<span class="chip chip-warn">! ${esc(agoText(b.at, now))}</span>`;
  return `<span class="chip chip-ok">✓ ${esc(agoText(b.at, now))}</span>`;
}

function renderReportTable(){
  const now = REPORT.now;
  document.getElementById("rTable").innerHTML = `
    <div class="tbl"><table>
      <thead><tr>
        <th>کارتابل</th><th>نوع</th><th>وضعیت</th><th>حجم</th>
        <th>نسخه</th><th>آخرین ذخیره</th><th>آخرین ورود</th><th>پشتیبان</th>
      </tr></thead>
      <tbody>${REPORT.planners.map(p=>`<tr>
        <td>${esc(p.name)}</td>
        <td><span class="pill pill-${esc(p.kind)}">${esc(kindLabel(p.kind))}</span></td>
        <td>${p.disabled
          ? `<span class="chip chip-warn">⏸ غیرفعال</span>`
          : p.expired
            ? `<span class="chip chip-warn"><svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg> مهلت تمام</span>`
            : `<span class="chip chip-ok">✓ فعال</span>`}</td>
        <td>${kb(p.bytes)}</td>
        <td>${fa(p.rev)}${p.snapshots ? ` <span style="color:var(--ink-faint)">(${
          fa(p.snapshots)} عکس)</span>` : ``}</td>
        <td>${esc(agoText(p.updated, now))}</td>
        <td>${esc(agoText(p.lastLogin, now))}</td>
        <td>${backupChip(p.lastBackup, now)}</td>
      </tr>`).join("")}</tbody>
    </table></div>`;
}

/* ---------- سیاهه ---------- */
async function loadLog(){
  const r = await api("/log");
  const items = (r.data && r.data.items) || [];
  const WHAT = { login:"ورود ادمین", create:"ساختن کارتابل", update:"ویرایش",
    delete:"حذف", password:"رمز ورود", "vault-password":"رمز دیتای شخصی",
    "admin-password":"رمز ادمین", "escrow-key":"کلید اضطراری",
    "send-creds":"ارسال مشخصات" };
  document.getElementById("logBody").innerHTML = items.length
    ? `<div class="tbl"><table><thead><tr><th>زمان</th><th>کار</th><th>کارتابل</th><th>توضیح</th></tr></thead>
       <tbody>${items.map(i=>`<tr>
         <td>${esc(faDateTime(i.at))}</td>
         <td>${esc(WHAT[i.what] || i.what)}</td>
         <td class="ltr">${esc(i.slug || "—")}</td>
         <td class="ltr">${esc(i.note || "")}</td></tr>`).join("")}</tbody></table></div>`
    : `<p class="hint">هنوز چیزی ثبت نشده.</p>`;
}
</script>
<script>
{{PART:fadigits}}
{{PART:plural}}
{{PART:datepick}}
{{PART:updown}}
/* دسترس‌پذیریِ پنجره‌ها: تلهٔ فوکوس، برگشتِ فوکوس، و aria-modal.
   این لایه از اول در هر دو کارتابل بود و پنل جا مانده بود — همان
   الگویی که مانیفست و رنگِ نوار هم گرفتارش شدند.
   کامنتِ جاوااسکریپت، نه HTML: این‌جا داخلِ <script> است و بارِ اول
   با <!-- نوشتمش و کلِ اسکریپتِ پنل را خواباند. */
{{PART:a11y}}
</script>
</body>
</html>
```


<a id="publictfintpl"></a>
## `public/_t/fin.tpl`

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="icon" type="image/png" href="{{ICON}}">
<link rel="apple-touch-icon" href="/app-icon-apple.2.png">
<!-- برنامهٔ اندروید: مانیفست برای هر کارتابل جداگانه ساخته می‌شود، پس
     نشانی‌اش نسبی است («/siamak/app.webmanifest»). -->
<link rel="manifest" href="app.webmanifest">
<meta name="theme-color" content="#EEF2F6">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="SLTech">
<meta name="application-name" content="SLTech">
<script>
/* تم ذخیره‌شده را پیش از رسم شدن صفحه می‌گذاریم؛ وگرنه صفحهٔ ورود
   روشن می‌ماند و بعد از ورود یک دفعه تاریک می‌شود. */
try{ if(localStorage.getItem("{{STORE}}" + ":theme") === "dark")
  document.documentElement.setAttribute("data-theme","dark"); }catch(e){}
</script>
<script>
/* چک‌لیستِ آمادهٔ شغلی که ادمین برای این کارتابل انتخاب کرده.
   فقط دانهٔ اولیه است: بعد از اولین ذخیره، داده مالِ کاربر است. */
window.KARTABL_JOB = {{JOBSEED}};
/* بخش‌های «دیتای شخصی» که ادمین برای این کاربر باز گذاشته. */
window.KARTABL_VAULT = {{VAULTSECS}};
window.KARTABL_SLUG  = "{{SLUG}}";
/* بخش‌هایی که ادمین برای این کاربر بسته است. */
window.KARTABL_OFF = {{FEATOFF}};
/* تاریخِ پایانِ مهلت. صفر یعنی بی‌مهلت. */
window.KARTABL_UNTIL = {{UNTIL}};
/* کارتابلِ نمایشی: بی‌رمز باز می‌شود و هرچه داخلش نوشته شود روی سرور
   نمی‌نشیند — فقط در همین مرورگر. */
window.KARTABL_DEMO = {{DEMO}} === 1;
/* نام‌هایی که بدنهٔ اصلیِ اسکریپت لازم دارد. پیش از این مستقیم داخلِ
   خودِ آن بدنه نوشته می‌شدند ({{STORE}} و امثالش) — یعنی آن بدنه برای
   هر کارتابل متنِ متفاوتی بود و نمی‌شد یک بار فرستاد و یک سال در
   مرورگر نگه داشت. حالا فقط همین چند خط فرق می‌کند. */
window.KARTABL_STORE    = "{{STORE}}";
window.KARTABL_FILEJSON = "{{FILEJSON}}";
window.KARTABL_FILEXLSX = "{{FILEXLSX}}";
window.KARTABL_DBCACHE  = "{{DBCACHE}}";
window.KARTABL_NAME     = "{{NAME}}";
window.KARTABL_API      = "{{API}}";
window.KARTABL_IDB      = "{{IDB}}";
</script>
<title>{{TITLE}}</title>
{{PART:gatecss}}
<style>
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:400;font-display:swap;
  src:url(/f/Vazirmatn-Regular.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:500;font-display:swap;
  src:url(/f/Vazirmatn-Medium.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:600;font-display:swap;
  src:url(/f/Vazirmatn-SemiBold.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:700;font-display:swap;
  src:url(/f/Vazirmatn-Bold.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:800;font-display:swap;
  src:url(/f/Vazirmatn-ExtraBold.2.woff2) format("woff2")}
</style>
<link rel="preload" as="font" type="font/woff2" href="/f/Vazirmatn-Regular.2.woff2" crossorigin>
<style>
  :root{
    --paper:#F2F5F7;
    --paper-deep:#E7ECF0;
    --ink:#0B2545;
    --ink-soft:#3E5164;
    --ink-faint:#8592A0;
    /* رنگِ هویت از لوگوی SLTech می‌آید، همان‌که پنل و صفحهٔ اصلی دارند. */
    --brass:#1A4FA3;
    --brass-deep:#123E80;
    --brass-bg:#E4EAF7;
    --green:#2F6B4F;
    --green-bg:#E3EFE7;
    --amber:#C98A2C;
    --amber-bg:#FBF1DF;
    --red:#A6222B;
    --red-bg:#F6E1E2;
    --teal:#0F6E63;
    --teal-bg:#E1EEEC;
    --purple:#5B3E8C;
    --purple-bg:#EAE4F2;
    --line:#D8DFE4;
    --card-border:#DBE2E7;
    --white:#FFFFFF;
    /* رنگ لهجهٔ کارت‌ها — در تم شب مقدار دیگری می‌گیرند (پایین شیوه‌نامه) */
    --c1:#0B9B95; --t1:#E2F3F2;
    --c2:#B07813; --t2:#F8F0DC;
    --c3:#6A45A8; --t3:#EDE7F5;
    --c4:#1E7A4A; --t4:#E3EFE7;
    --bad:#A6222B; --bad-bg:#F6E1E2; --bad-ink:#8E1D25;
    /* «جوهر» رنگ‌ها از خودِ رنگ جداست: همین رنگ وقتی متن می‌شود در شب باید
       روشن شود، ولی وقتی پس‌زمینهٔ دکمه است باید تیره بماند تا متنِ سفیدش
       خوانا بماند. --deep هم همان سرمه‌ایِ سطح‌هاست که نباید با متن قاطی شود. */
    --deep:#0B2545;
    --brass-ink:#14458F;
    --red-ink:#A6222B;
    --green-ink:#2F6B4F;
    --amber-ink:#C98A2C;
    --teal-ink:#0F6E63;
    --purple-ink:#5B3E8C;
    --font-display:'Vazirmatn', Tahoma, 'Segoe UI', 'Arial', sans-serif;
    --font-body:'Vazirmatn', Tahoma, 'Segoe UI', 'Arial', sans-serif;
    --radius:12px;
    --shadow: 0 1px 2px rgba(11,37,69,.06), 0 4px 14px rgba(11,37,69,.07);
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;height:100%;}
  body{
    font-family:var(--font-body);
    background:var(--paper);
    color:var(--ink);
    min-height:100vh;
  }
  ::selection{ background:var(--brass); color:#fff; }

  /* ---------- Top bar ---------- */
  /* نوار بالا یک تختهٔ سرمه‌ایِ پررنگ بود و از تمامِ صفحه سنگین‌تر می‌زد؛
     چشم اول می‌رفت سراغِ نوار، نه سراغِ کار. حالا مثل پنل مدیر کاغذیِ
     مات است: یک خط نازک زیرش، متنِ جوهری، و رنگِ برند فقط جایی که باید
     دیده شود. */
  .topbar{
    height:68px;
    background:color-mix(in srgb, var(--white) 86%, transparent);
    backdrop-filter:blur(10px) saturate(1.3);
    color:var(--ink);
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 28px;
    box-shadow:0 1px 2px rgba(11,37,69,.05);
    position:sticky; top:0; z-index:40;
    border-bottom:1px solid var(--card-border);
  }
  @supports not (backdrop-filter: blur(1px)){ .topbar{ background:var(--white); } }
  .brand{ display:flex; align-items:center; gap:12px; }
  /* روی کاغذِ روشن، نشان گِرد بریده می‌شود تا مثل یک مستطیلِ چسبانده‌شده
     به نظر نرسد — همان کاری که پنل مدیر و صفحهٔ ورود می‌کنند. */
  .brand .mark{
    height:42px; width:42px; flex:none; display:block;
    border-radius:50%; object-fit:cover;
    box-shadow:0 3px 10px rgba(18,46,110,.22);
  }
  .brand .titles{ line-height:1.15; }
  .brand h1{ font-family:var(--font-display); font-size:18px; margin:0; font-weight:700; color:var(--ink); }
  /* این سه برچسبِ ریز روی زمینهٔ روشن نشسته‌اند؛ با --ink-faint کنتراستشان
     ۳:۱ می‌شد که برای متنِ ۱۱ پیکسلی کم است. یک پله تیره‌تر. */
  .brand small{ color:var(--ink-soft); font-size:11.5px; }
  .period{ display:flex; align-items:center; gap:8px; }
  .period input{
    font-family:var(--font-body); font-size:13px;
    background:var(--white); border:1px solid var(--card-border);
    color:var(--ink); border-radius:9px; padding:7px 10px; width:88px; text-align:center;
  }
  .period input::placeholder{ color:var(--ink-faint); }
{{PART:tablecss}}
{{PART:cellpopcss}}
{{PART:updowncss}}
{{PART:rowdragcss}}
{{PART:tsortcss}}
{{PART:bulkaddcss}}
{{PART:pingcss}}
{{PART:zippercss}}
{{PART:ibancss}}
{{PART:ratescss}}
{{PART:tblxlsxcss}}
{{PART:ledgercss}}
{{PART:studycss}}
{{PART:timepickcss}}
{{PART:datepickcss}}
{{PART:daycalcss}}
  .mpop-carry{
    display:flex; align-items:center; gap:7px; margin:9px 2px 2px;
    font-size:12px; color:var(--ink-soft); cursor:pointer;
  }
  .mpop-carry input{ margin:0; }
  /* خانهٔ تیکِ تکرار در چک‌لیست: وسطِ ستون، و بزرگ‌تر از پیش‌فرض تا
     روی گوشی با شست هم زده شود. */
  .rep-cell{ text-align:center; }
  /* دوره‌های تکرار. کادرِ باریک، چون ستونش باریک است و متنش کوتاه. */
  .rep-box{
    width:100%; max-width:92px; cursor:pointer; font-family:var(--font-body);
    font-size:11.5px; font-weight:700; text-align:center; color:var(--ink-soft);
    background:var(--paper); border:1px solid var(--line); border-radius:999px;
    padding:4px 2px;
  }
  .rep-box:hover{ border-color:var(--brass); color:var(--brass-ink); }
  .rep-cell{ min-width:96px; }

  .mpop-note{ font-size:11.5px; color:var(--red-ink,#A6222B); line-height:1.9; min-height:19px; }
  .period label{ font-size:12px; color:var(--ink-faint); }

  /* ---------- ساعتِ نوارِ بالا ---------- */
  /* همان نوارِ ساعتِ کارتابلِ فنی، مو‌به‌مو: تاریخ کنارِ ساعت، هر دو
     کنارِ دکمهٔ ماه. پیش از این این قالب قرصِ ساعتِ خودش را داشت که
     تاریخ نداشت و جای دیگری از نوار می‌نشست. */
  .topbar-clock{
    font-family:var(--font-display); font-size:13.5px; font-weight:700; color:var(--brass-ink);
    background:var(--brass-bg); border:1px solid transparent;
    border-radius:20px; padding:7px 4px; letter-spacing:1px; margin-inline-end:6px;
    display:inline-block; width:104px; box-sizing:border-box; text-align:center;
    font-variant-numeric:tabular-nums; white-space:nowrap;
  }
  .period select{
    font-family:var(--font-body); font-size:13px;
    background:var(--white); border:1px solid var(--card-border);
    color:var(--ink); border-radius:9px; padding:7px 10px; min-width:120px; text-align:center;
  }
  .period select option{ color:var(--ink); }


  /* ---------- Shell ---------- */
  .shell{ display:flex; align-items:flex-start; min-height:calc(100vh - 68px); }
  .sidebar{
    width:230px; flex:none; background:var(--white); border-left:1px solid var(--card-border);
    height:calc(100vh - 68px); padding:18px 12px; position:sticky; top:68px;
    display:flex; flex-direction:column; overflow:hidden;
  }
  /* چهارده بخش با نام‌های بلند از ارتفاع صفحه می‌زد بیرون. حالا فهرست
     خودش اسکرول می‌شود و دکمه‌های پشتیبان و بازیابی و خروج همیشه
     دمِ دست می‌مانند. */
  .nav-list{
    flex:1 1 auto; min-height:0; overflow-y:auto;
    display:flex; flex-direction:column;
  }
  .nav-label{ font-size:11px; color:var(--ink-faint); font-weight:700; padding:0 8px 8px; }
  .navbtn{
    display:flex; align-items:center; gap:10px; width:100%; text-align:right;
    background:none; border:none; padding:10px 10px; border-radius:9px; cursor:pointer;
    font-family:var(--font-body); font-size:13px; color:var(--ink-soft); margin-bottom:2px;
    transition:background .12s, color .12s;
  }
  /* آیکن‌ها بدون قاب‌اند و فقط پررنگی‌شان عوض می‌شود — همان کاری که
     کارتابل فنی هم می‌کند، تا دو کارتابل یک‌شکل بمانند. */
  .navbtn .ic{ font-size:16px; width:22px; text-align:center;
    opacity:.62; transition:opacity .15s; }
  .navbtn:hover .ic{ opacity:.9; }
  .navbtn.active .ic{ opacity:1; }
  .navbtn:hover{ background:var(--paper-deep); }
  .navbtn.active{ background:var(--brass-bg); color:var(--brass-ink); font-weight:700;
    position:relative; }
  /* همان نوارِ باریکِ لبهٔ راست که کارتابل فنی دارد. */
  .navbtn.active::before{
    content:""; position:absolute; inset-inline-start:0; top:50%; transform:translateY(-50%);
    width:3px; height:20px; border-radius:0 3px 3px 0; background:var(--brass);
  }
  .navbtn-lock.active{ background:var(--purple-bg); color:var(--purple-ink); }
  .navbtn-lock.active::before{ background:var(--purple); }
{{PART:untilwarn}}
{{PART:vaultcss}}

{{PART:convertcss}}

  .sidebar-foot{
    flex:0 0 auto; margin-top:12px; padding-top:14px;
    border-top:1px solid var(--line); font-size:11px; color:var(--ink-faint); line-height:1.7;
    display:flex; flex-direction:column; gap:7px;
  }
  .sidebar-foot .save-hint{ min-height:15px; }
  .foot-actions{ display:flex; gap:6px; }
  .sidebar-foot .btn{ padding:7px 6px; font-size:11px; }
  .foot-actions .btn{ flex:1; }
  .foot-lock{ width:100%; }

  .content{ flex:1; min-width:0; padding:26px 32px; }
  .view{ display:none; }
  .view.active{ display:block; animation:fade .25s ease; }
  @keyframes fade{ from{opacity:0; transform:translateY(4px);} to{opacity:1; transform:none;} }

  .section-title{
    font-family:var(--font-display); font-size:20px; font-weight:600; color:var(--ink);
    margin:2px 0 4px; position:relative; padding-right:14px;
  }
  .section-title::before{
    content:""; position:absolute; right:0; top:3px; bottom:3px; width:4px; border-radius:3px;
    background:linear-gradient(180deg,var(--brass),var(--brass-deep));
  }
  .section-sub{ color:var(--ink-faint); font-size:12.5px; margin-bottom:18px; }

  /* ---------- Stat cards ---------- */
  .cards{
    display:grid; grid-template-columns:repeat(auto-fit, minmax(186px,1fr)); gap:12px; margin-bottom:22px;
  }
  /* کارت‌ها قبلاً بلوک‌های تمام‌رنگِ اشباع بودند با یک ایموجی بزرگِ کم‌رنگ
     پشتشان. رنگِ پُر در سطح بزرگ، عدد را کم‌جان می‌کند و صفحه را شلوغ.
     حالا زمینه سفید است و رنگ فقط در دو جای کوچک می‌نشیند: نوار کناری و
     قاب آیکن. عدد — که حرف اصلی کارت است — پررنگ‌ترین چیز کارت شد. */
  .stat{
    background:var(--white); border:1px solid var(--card-border); border-radius:var(--radius);
    padding:14px 16px 13px; position:relative; overflow:hidden; box-shadow:var(--shadow);
    transition:transform .18s, box-shadow .18s;
    animation:statIn .4s ease backwards;
  }
  .stat::before{
    content:""; position:absolute; inset-inline-start:0; top:0; bottom:0;
    width:3px; background:var(--accent, var(--brass));
  }
  .stat:nth-child(1){ animation-delay:.02s; }
  .stat:nth-child(2){ animation-delay:.07s; }
  .stat:nth-child(3){ animation-delay:.12s; }
  .stat:nth-child(4){ animation-delay:.17s; }
  .stat:nth-child(5){ animation-delay:.22s; }
  .stat:nth-child(6){ animation-delay:.27s; }
  @keyframes statIn{ from{opacity:0; transform:translateY(8px);} to{opacity:1; transform:none;} }
  .stat:hover{ transform:translateY(-2px); box-shadow:0 6px 18px rgba(11,37,69,.13); }

  .stat-head{ display:flex; align-items:center; gap:8px; }
  .stat-ic{
    width:27px; height:27px; flex:none; border-radius:8px;
    display:grid; place-items:center; font-size:14px; line-height:1;
    background:var(--tint, var(--brass-bg));
  }
  .stat-lbl{ font-size:11.5px; font-weight:600; color:var(--ink-soft); line-height:1.45; }
  /* عددِ بزرگ با ارقام متناسب، نه tabular — در اندازهٔ درشت، ارقامِ
     هم‌عرض عدد را شل و بازنشان می‌دهند. */
  .stat-val{
    font-family:var(--font-display); font-size:25px; font-weight:700; color:var(--ink);
    margin-top:11px; line-height:1.15; letter-spacing:-.2px; word-break:break-word;
  }
  .stat-sub{ font-size:11px; color:var(--ink-faint); margin-top:3px; font-weight:500; }

  /* کارت‌های «معوق» وضعیت‌اند، نه اندازه: وقتی صفر است خبرِ خوب است و
     نباید قرمز باشد. رنگ به‌تنهایی هم حرف نمی‌زند — آیکن و متن هم هست. */
  .stat.is-clear{ --accent:var(--c4); --tint:var(--t4); }
  .stat.is-alert{ --accent:var(--bad); --tint:var(--bad-bg); }
  .stat.is-alert .stat-val{ color:var(--bad-ink); }

  /* کارتِ خوش‌آمد یک تختهٔ سرمه‌ایِ تمام‌عرض بود و بالای کارت‌های سفیدِ
     پایین‌تر مثل بنرِ تبلیغ می‌نشست. حالا خودش هم کارت است: کاغذِ روشن،
     یک نوارِ باریکِ رنگِ برند لبهٔ شروع، و ساعت و تاریخ دو چیپِ آرام. */
  .dash-hero{
    background:var(--white); color:var(--ink);
    border:1px solid var(--card-border);
    border-radius:14px; padding:18px 22px; margin-bottom:18px;
    display:flex; align-items:center; justify-content:space-between; gap:14px; flex-wrap:wrap;
    box-shadow:var(--shadow); position:relative; overflow:hidden;
  }
  /* کارتابلِ مالی نوارِ پیشرفت ندارد، پس کارت فقط یک خوش‌آمد و یک
     تاریخ دارد. با بلندیِ قبلی یک کادرِ بزرگِ تقریباً خالی می‌شد. */
  .dash-hero:not(:has(.dh-pace)){ padding:12px 20px; }
  .dash-hero:not(:has(.dh-pace)) .dh-sub{ margin-top:2px; }
  .dash-hero:not(:has(.dh-pace)) .dh-date{ padding:6px 16px; }
  .dash-hero::after{
    content:""; position:absolute; inset-block:0; inset-inline-start:0;
    width:3px; background:var(--brass); pointer-events:none;
  }
  .dash-hero .dh-greet{ font-family:var(--font-display); font-size:16px; font-weight:700; color:var(--ink); position:relative; z-index:1; }
  .dash-hero .dh-sub{ font-size:11.5px; color:var(--ink-soft); margin-top:4px; position:relative; z-index:1; }

  /* همان دو چیپِ کارتابلِ فنی، مو‌به‌مو: تاریخ روی کاغذ، ساعت روی رنگِ
     برند، هر دو هم‌عرض تا با عوض شدنِ ثانیه چیزی جابه‌جا نشود. */
  .dash-hero .dh-date{
    background:var(--paper); border:1px solid var(--card-border); border-radius:12px;
    padding:9px 18px; font-size:11px; font-weight:600; color:var(--ink-soft);
    text-align:center; position:relative; z-index:1; width:132px; box-sizing:border-box;
  }
  .dash-hero .dh-date b{
    display:block; font-family:var(--font-display); font-size:14.5px; margin-top:4px;
    font-weight:700; color:var(--ink);
  }

  .dash-group-label{
    display:flex; align-items:center; gap:9px; font-size:12.5px; font-weight:700; color:var(--ink-soft);
    margin:22px 0 10px; padding-bottom:7px; border-bottom:1px solid var(--card-border);
  }
  /* رنگِ گروه این‌جاست، نه روی تک‌تکِ کارت‌ها. */
  .dash-group-label .dgl-ic{
    font-size:13px; width:24px; height:24px; flex:none; border-radius:8px;
    display:flex; align-items:center; justify-content:center;
    background:var(--dgl-bg, var(--brass-bg));
  }
  .dash-group-label.g-blue { --dgl-bg:var(--brass-bg); }
  .dash-group-label.g-green{ --dgl-bg:var(--green-bg); }
  .dash-group-label.g-amber{ --dgl-bg:var(--amber-bg); }
  .dash-group-label.g-teal { --dgl-bg:var(--teal-bg); }

  /* هر گروه از کارت‌های داشبورد یک نوارِ رنگیِ سه‌پیکسلی بالایش داشت؛
     کنارِ هم نامنظم به نظر می‌رسید و رنگ چیزی نمی‌گفت که عنوانِ گروه
     نگفته باشد. حالا همهٔ کارت‌ها یک‌شکل‌اند. کلاس‌ها مانده‌اند چون
     جاوااسکریپت و آزمون‌ها با همین‌ها کارت‌ها را پیدا می‌کنند. */
  .panel.accent-blue, .panel.accent-amber, .panel.accent-teal,
  .panel.accent-green, .panel.accent-red{ border-top:1px solid var(--card-border); }

  /* ---------- Panels / grids ---------- */
  .grid2{ display:grid; grid-template-columns:1fr 1fr; gap:16px; margin-bottom:16px; }
  @media (max-width:900px){ .grid2{ grid-template-columns:1fr; } }
  .dt-row{ display:flex; gap:8px; }
  .dt-row select, .dt-row input[type="date"]{
    flex:1; box-sizing:border-box; border:1px solid var(--card-border); border-radius:8px;
    padding:9px 10px; font-family:var(--font-body); font-size:12.5px; color:var(--ink); background:var(--white);
  }
  .dt-row select:focus, .dt-row input:focus{ outline:none; border-color:var(--brass); }
  .dt-result{
    margin-top:14px; padding:12px 14px; background:var(--paper); border:1px solid var(--card-border); border-radius:10px;
    font-family:var(--font-display); font-size:15px; font-weight:700; color:var(--ink); text-align:center; min-height:20px;
  }
  .dt-diff-grid{ display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  @media (max-width:700px){ .dt-diff-grid{ grid-template-columns:1fr; } }
  .dt-diff-grid label{ font-size:11.5px; color:var(--ink-soft); display:block; margin-bottom:6px; }
  .dt-diff-result{ font-size:13px; line-height:2; }
  .dt-diff-result b{ color:var(--brass-ink); font-family:var(--font-display); font-size:16px; }
  .grid3{ display:grid; grid-template-columns:1fr 1fr 1fr; gap:16px; margin-bottom:16px; }
  @media (max-width:1100px){ .grid3{ grid-template-columns:1fr 1fr; } }
  @media (max-width:700px){ .grid3{ grid-template-columns:1fr; } }
  .panel{
    background:var(--white); border:1px solid var(--card-border); border-radius:12px;
    box-shadow:0 1px 3px rgba(11,37,69,.05); padding:18px 20px; transition:box-shadow .18s;
  }
  .panel:hover{ box-shadow:0 6px 16px rgba(11,37,69,.08); }
  .panel h3{
    font-family:var(--font-display); font-size:14.5px; margin:0 0 14px; color:var(--ink);
    {{PART:chartboxcss}}
  .tbl-wrap{ overflow-x:auto; border-radius:10px; }
  /* ---------- Tables ---------- */
  table{ width:100%; border-collapse:collapse; font-size:12px; }
  /* سربرگِ جدول یک تختهٔ سرمه‌ای بود؛ حالا که نوار بالا روشن شده، همین
     تخته سنگین‌ترین چیزِ صفحه می‌شد. کاغذی‌اش می‌کنیم — خطِ پررنگِ زیرش
     همان کاری را می‌کند که رنگ می‌کرد. */
  thead th{
    background:var(--paper-deep); color:var(--ink-soft); font-weight:700; padding:9px 6px; text-align:center;
    position:sticky; top:0; font-size:11.5px;
    border-bottom:2px solid var(--card-border);
  }
  tbody td{ padding:5px 6px; border-bottom:1px solid var(--line); text-align:center; vertical-align:middle; font-size:12px; }
  tbody tr:nth-child(even){ background:var(--paper); }
  tbody tr:hover{ background:var(--brass-bg); }
  .filter-row th{ background:var(--paper-deep); padding:4px 5px; position:sticky; top:32px; }
  {{PART:multifiltercss}}
  /* ---------- toggle switches ---------- */
  .edit-toggle-wrap{ display:inline-flex; align-items:center; gap:5px; font-size:10.5px; color:var(--ink-soft); user-select:none; white-space:nowrap; }
  .edit-switch{ position:relative; display:inline-block; width:28px; height:16px; flex:none; }
  .edit-switch input{ opacity:0; width:0; height:0; }
  .edit-switch .track{ position:absolute; inset:0; background:var(--line); border-radius:999px; transition:.18s; cursor:pointer; }
  .edit-switch .track::before{ content:""; position:absolute; width:12px; height:12px; left:2px; top:2px; background:var(--white); border-radius:50%; transition:.18s; box-shadow:0 1px 2px rgba(0,0,0,.3); }
  .edit-switch input:checked + .track{ background:var(--red); }
  /* کلید روشن که می‌شد، دایره‌اش ۱۲ پیکسل به چپ می‌رفت — یعنی از خودِ
     ریل بیرون، روی نوشتهٔ «حذف/تغییر». ریل ۲۸ پیکسل است و دایره ۱۲ و
     از left:2 شروع می‌شود، پس سرِ دیگرش +۱۲ است، نه -۱۲. */
  .edit-switch input:checked + .track::before{ transform:translateX(12px); }

  .btn{ font-family:var(--font-body); cursor:pointer; border:none; border-radius:8px; padding:9px 16px; font-size:13px; font-weight:600; transition:.15s; }
  .btn-brass{ background:var(--brass); color:#fff; }
  .btn-brass:hover{ background:var(--brass-deep); }
  .btn-ghost{ background:var(--paper-deep); color:var(--ink-soft); }
  .btn-ghost:hover{ background:var(--line); }
  .btn-sm{ padding:5px 12px !important; font-size:12px !important; }
  {{PART:delbtncss}}
  .star-btn{
    background:transparent; border:none; cursor:pointer; font-size:16px; padding:4px 6px;
    border-radius:6px; transition:transform .12s, background .12s; color:var(--ink-faint);
  }
  .star-btn:hover{ background:var(--amber-bg); transform:scale(1.15); }
  .star-btn.active{ color:#C98A2C; }
  .rm-field-row{ display:flex; gap:8px; margin-bottom:12px; }
  .rm-field-row input{
    flex:1; min-width:0; box-sizing:border-box; font-family:inherit; font-size:13px;
    padding:8px; border:1px solid var(--card-border); border-radius:7px; text-align:center;
  }
  .rm-time-input{ width:100%; box-sizing:border-box; font-family:inherit; font-size:13px; padding:8px; border:1px solid var(--card-border); border-radius:7px; margin-bottom:14px; }
  .rm-task-label{ font-size:12.5px; color:var(--ink-soft); margin-bottom:12px; }
  .rm-actions{ display:flex; gap:8px; }
  .rm-actions .btn{ flex:1; }
  .reminder-pop-title{ font-size:15px; font-weight:700; color:var(--ink); margin-bottom:8px; }
  .reminder-pop-meta{ font-size:12px; color:var(--ink-faint); margin-top:4px; }

  .toolbar{ display:flex; align-items:center; gap:10px; margin-bottom:16px; flex-wrap:wrap; }
  .save-hint{ color:var(--ink-faint); }

  .badge{ display:inline-block; padding:2px 10px; border-radius:999px; font-size:11px; font-weight:700; }
  /* وضعیت، به‌شکلِ قرص. رنگ همان سه رنگی است که در داشبورد هم
     برای وضعیت به‌کار می‌رود، پس چیزِ تازه‌ای به صفحه اضافه نمی‌کند —
     فقط همان را سرِ جای خودش می‌آورد: با یک نگاه روی جدول معلوم است
     کدام ردیف مانده. data-st با خودِ select تازه می‌شود. */
  .badge.done{ background:var(--green-bg); color:var(--green-ink); }
  .badge.doing{ background:var(--teal-bg); color:var(--teal-ink); }
  .badge.todo{ background:var(--red-bg); color:var(--red-ink); }

  .editable-cell{ cursor:text; }
  .editable-cell[data-field="enteredBy"]:not(:empty){
    font-size:11px; color:var(--brass-ink); font-weight:600;
  }
  .add-row input, .add-row select{ background:var(--paper); border:1px solid var(--line); border-radius:6px; padding:5px 7px; font-size:12px; font-family:inherit; }
  .add-row input:focus, .add-row select:focus{ outline:2px solid var(--brass); }
  /* نوارِ خروجیِ برنامهٔ ماه — بالای جدول، چسبیده به سمتِ شروع */
  .day-ex{ display:flex; gap:8px; flex-wrap:wrap; margin:0 0 10px; }
  /* یک ردیف برای همهٔ دکمه‌های بالای جدول */
  .day-bar{ display:flex; gap:8px; flex-wrap:wrap; align-items:center; margin:0 0 10px; }
  .day-bar .day-ex{ margin:0; }
  @media (max-width:560px){ .day-ex .btn{ flex:1 1 auto; } }
  @media print{ .day-ex{ display:none !important; } }
  .visit-add-bar{ display:flex; align-items:center; gap:8px; margin-top:10px; padding:8px 10px; background:var(--paper); border:1px solid var(--line); border-radius:8px; flex-wrap:wrap; }
  .visit-add-bar input, .visit-add-bar select{ background:var(--white); border:1px solid var(--line); border-radius:6px; padding:6px 8px; font-size:12.5px; font-family:inherit; }
  .visit-add-bar input:focus, .visit-add-bar select:focus{ outline:none; border-color:var(--brass); }
  .editable-text input{ width:100%; box-sizing:border-box; border:1px solid transparent; background:transparent; font-family:inherit; font-size:12px; padding:4px 5px; border-radius:5px; }
  .editable-text input:hover{ border-color:var(--card-border); }
  .editable-text input:focus{ outline:none; border-color:var(--brass); background:var(--white); }
  /* ستون‌ها پهنای خودشان را دارند و زیرِ یک حد فشرده نمی‌شوند؛
     صفحهٔ باریک‌تر خودِ جدول را می‌لغزاند. */
  /* فقط برای نمایشگرِ بزرگ: روی گوشی ستون‌های درجهٔ دوم برداشته
     می‌شوند و این min-width آن را بی‌اثر می‌کرد — جدول همان ۱۱۸۰
     می‌ماند و فضای آزادشده می‌رفت به ستونِ «وضعیت». */
  @media (min-width:761px){ .daily-plan-table{ min-width:1180px; } }
  .daily-plan-table td, .daily-plan-table th{ padding-left:10px; padding-right:10px; }
  .daily-plan-table td:nth-child(5), .daily-plan-table th:nth-child(5){ border-right:1px solid var(--line); padding-right:14px; }
  .daily-plan-table td:nth-child(6), .daily-plan-table th:nth-child(6){ padding-right:14px; padding-left:14px; }
  .daily-plan-table td.editable-text input, .daily-plan-table td select{ width:100%; box-sizing:border-box; }
  /* «✅ تاریخ انجام» در دو خط می‌شکست و سرِ ستون را دو برابر
     می‌کرد. ستون کمی پهن‌تر شد و عنوان دیگر نمی‌شکند. */
  .daily-plan-table th.nowrap{ white-space:nowrap; }
  .daily-date-cell{ color:var(--ink-faint); font-size:11.5px; white-space:nowrap; text-align:center; }
  /* تاریخِ انجام: تا وقتی کار تمام نشده «—» است و کم‌رنگ می‌ماند؛
     تمام که شد، سبز می‌شود تا با یک نگاه معلوم باشد. */
  .daily-done-cell.on{ color:var(--green-ink); font-weight:600; }
  /* خالی که باشد خودش خط تیره نشان می‌دهد. خطِ تیره را داخلِ خانه
     نمی‌نویسیم: خانه contenteditable است و «—» جزوِ متنش می‌شد،
     یعنی تقویم می‌خواست آن را تاریخ بخواند و ذخیره‌اش هم می‌کرد. */
  .daily-done-cell:empty::before{ content:"—"; color:var(--ink-faint); }
  .daily-done-cell{ cursor:pointer; }
  .daily-done-cell:focus-visible{ outline:2px solid var(--brass); outline-offset:-2px; }

  /* ---------- Chart drill-down modal ---------- */
  .cm-overlay{
    position:fixed; inset:0; background:rgba(11,37,69,.45); z-index:400; display:none;
    align-items:center; justify-content:center; padding:20px; backdrop-filter:blur(1px);
  }
  .cm-overlay.open{ display:flex; animation:cmFade .15s ease; }
  @keyframes cmFade{ from{opacity:0;} to{opacity:1;} }
  .cm-box{
    background:var(--white); border-radius:14px; width:100%; max-width:480px; max-height:80vh;
    display:flex; flex-direction:column; box-shadow:0 20px 60px rgba(11,37,69,.35);
    animation:cmPop .18s ease;
  }
  @keyframes cmPop{ from{opacity:0; transform:scale(.96) translateY(6px);} to{opacity:1; transform:none;} }
  .cm-head{
    display:flex; align-items:center; justify-content:space-between; gap:10px;
    padding:16px 18px; border-bottom:1px solid var(--line);
  }
  .cm-title{ font-family:var(--font-display); font-size:15px; font-weight:700; color:var(--ink); display:flex; align-items:center; gap:8px; }
  .cm-count{ background:var(--brass-bg); color:var(--brass-ink); border-radius:999px; padding:2px 10px; font-size:11.5px; font-weight:700; }
  .cm-close{ background:none; border:none; font-size:18px; color:var(--ink-faint); cursor:pointer; line-height:1; padding:4px; }
  .cm-close:hover{ color:var(--red-ink); }
  .cm-body{ padding:8px 10px; overflow-y:auto; }
  .cm-empty{ padding:30px 10px; text-align:center; color:var(--ink-faint); font-size:12.5px; }
  .cm-item{ padding:10px 10px; border-radius:8px; }
  .cm-item:hover{ background:var(--brass-bg); }
  .cm-item + .cm-item{ border-top:1px solid var(--line); }
  .cm-item-title{ font-weight:700; font-size:13px; color:var(--ink); margin-bottom:3px; }
  .cm-item-meta{ display:flex; flex-wrap:wrap; gap:8px; font-size:11px; color:var(--ink-faint); }
  .cm-item-meta span{ display:inline-flex; align-items:center; gap:3px; }

  .guide-item{ display:flex; gap:14px; padding:14px 0; border-bottom:1px solid var(--paper-deep); }
  .guide-item:last-child{ border-bottom:none; }
  .guide-item .ic{ font-size:22px; width:34px; text-align:center; flex:none; }
  .guide-item h4{ margin:0 0 4px; font-family:var(--font-display); font-size:13.5px; }
  .guide-item p{ margin:0; font-size:12.5px; color:var(--ink-soft); line-height:1.8; }

  .loading{ position:fixed; inset:0; background:var(--paper); z-index:999; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:14px; }
  .spin{ width:40px; height:40px; border:4px solid var(--card-border); border-top-color:var(--brass); border-radius:50%; animation:spin 1s linear infinite; }
  @keyframes spin{ to{ transform:rotate(360deg); } }

  .appfoot{ text-align:center; color:var(--ink-faint); font-size:11.5px; padding:20px 0 10px; }


  /* شش کارتِ داشبورد با auto-fit به ۵+۱ می‌شکست و یک ردیفِ تک‌کارته با
     جای خالی کنارش می‌ماند. تعداد ستون را صریح می‌گذاریم تا همیشه
     ردیف‌های پر باشد: ۶ روی نمایشگر پهن، ۳ روی متوسط، ۲ روی گوشی. */
  #statCards{ grid-template-columns:repeat(2,1fr); }
  @media (min-width:640px){ #statCards{ grid-template-columns:repeat(3,1fr); } }
  @media (min-width:1380px){ #statCards{ grid-template-columns:repeat(6,1fr); } }
{{PART:navcss}}
{{PART:navgrpcss}}
{{PART:bellcss}}
{{PART:digestlinkcss}}
{{PART:readonlycss}}
{{PART:partycss}}
{{PART:monthcmpcss}}
{{PART:colorcss}}
  .theme-btn:hover{ border-color:var(--brass); background:var(--brass-bg); }
  .theme-btn:active{ transform:scale(.94); }

/* آخرین چیزی که بار می‌شود، چون حرفِ آخر را می‌زند — پوستهٔ مشترکِ
   هر دو قالب. */
{{PART:themecss}}
  /* چیدمانِ صفحهٔ باریک عمداً آخر از همه می‌آید. themecss یک‌بار
     دیگر .sidebar و .content و .topbar را می‌نویسد؛ با وزنِ برابر و
     جایگاهِ دیرتر، هرچه این فایل گفته بود را پس می‌زد — از جمله
     «flex:0 0 216px» که در چیدمانِ ستونیِ گوشی به‌جای عرض، قدِ نوار
     را ۲۱۶ پیکسل قفل می‌کرد و منو را به آن شکل درمی‌آورد.
     مدیا-کوئری باید حرفِ آخر را بزند. */
/* تم‌های کارتابل بعد از پوستهٔ مشترک، چون همان متغیرها را
   عوض می‌کنند و باید حرفِ آخر را بزنند. */
{{PART:kthemecss}}
{{PART:mobilecss}}
/* ظاهرِ برنامهٔ گوشی، آخر از همه: حرفِ آخر را باید بزند. */
{{PART:findcss}}
{{PART:rowsheetcss}}
{{PART:attachcss}} {{PART:calcss}} {{PART:calevtcss}} {{PART:newscss}} {{PART:tourcss}} {{PART:democss}} {{PART:daypickcss}}
{{PART:selchipcss}}
{{PART:tidycss}}
{{PART:scrollhintcss}}
{{PART:firstruncss}}
{{PART:polishcss}}
{{PART:undocss}}
{{PART:overduecss}}
{{PART:chartcfgcss}}
{{PART:pacecss}}
{{PART:printanycss}}
{{PART:pwacss}}
</style>
</head>
<body>
{{PART:navicons}}

<div id="gateScreen">
  <form class="gate-card" id="gateForm" autocomplete="off">
    <img class="gate-mark" src="/icon-sl-144.1.png" alt="SLTech" width="68" height="68">
    <div class="brandword">SLTech</div>
    <h2>{{TITLE}}</h2>
    <p>برای ورود، رمز عبور کارتابل را وارد کنید.</p>
    <input type="password" id="gatePass" placeholder="رمز عبور" autocomplete="current-password" required>
    <label class="gate-remember"><input type="checkbox" id="gateRemember" checked> ۳۰ روز مرا به خاطر بسپار</label>
    <button type="submit" id="gateBtn">ورود</button>
    <div class="gate-err" id="gateErr"></div>
    <div class="gate-note" id="gateNote"></div>
    <button type="button" class="gate-forgot" id="gateForgot">رمز را فراموش کرده‌ام</button>
  </form>
</div>

<div class="loading" id="loadingScreen"><div class="spin"></div><span>در حال بارگذاری کارتابل...</span></div>

<div class="topbar">
  <div class="brand">
    <img class="mark" src="/icon-sl-144.1.png" width="42" height="42" alt="SLTech">
    <div class="titles">
      <h1>{{TITLE}}</h1>
      <small>مطالبات، بدهی‌ها، هزینه‌ها و نقدینگی</small>
    </div>
  </div>
  <!-- سه کنترلِ ماه (انتخاب، ساختن، تغییر نام) یکی شدند: یک دکمه که
       نامِ ماهِ جاری را نشان می‌دهد و با زدنش پنجرهٔ ماه‌ها باز می‌شود.
       نوارِ بالا جای تصمیم گرفتن نیست، جای دیدن است. -->
  <div class="period">
    <!-- جست‌وجوی سراسری: بینِ همهٔ ماه‌ها و جدول‌ها. Ctrl+K هم همین را باز می‌کند. -->
    <button type="button" class="find-btn" id="findBtn" title="جست‌وجو (Ctrl+K)" aria-label="جست‌وجو"><span class="fb-ic"><svg class="st-ic ic-search" aria-hidden="true"><use href="#i-search"></use></svg></span><span class="fb-t">جست‌وجو در همهٔ ماه‌ها و جدول‌ها…</span><span class="fb-k">Ctrl K</span></button>
    <button type="button" class="month-btn" id="monthBtn" title="ماه‌ها">
      <span class="ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></span><span id="monthBtnLabel">—</span><span class="caret">▾</span>
    </button>
    <span class="topbar-date" id="topbarDate">—</span>
    <span class="topbar-clock" id="topbarClock">--:--:--</span>
    <button type="button" class="theme-btn" id="themeBtn" title="تم شب"><svg class="st-ic ic-moon" aria-hidden="true"><use href="#i-moon"></use></svg></button>
  </div>
</div>

<!-- پنجرهٔ ماه‌ها: رفتن به یک ماه، تغییر نامش، و ساختنِ ماهِ تازه —
     همه یک جا. پیش از این سه کنترلِ جدا در نوارِ بالا بودند. -->
<div class="mpop" id="monthPop" hidden>
  <div class="mpop-card" role="dialog" aria-label="ماه‌ها">
    <div class="mpop-h">ماه‌ها<button type="button" class="mpop-x" id="monthPopX" title="بستن">✕</button></div>
    <div class="mpop-list" id="monthPopList"></div>
    <div class="mpop-new">
      <div class="mpop-sub">ماه تازه</div>
      <div class="mpop-row">
        <input id="newMonthName" type="text" placeholder="نام ماه، مثلاً آبان">
        <input id="newMonthYear" type="text" placeholder="سال، مثلاً ۱۴۰۴">
        <button type="button" class="btn btn-brass btn-sm" id="confirmNewMonthBtn">بساز و برو</button>
      </div>
      <!-- ماهِ تازه با فهرستِ خالی شروع می‌شد و کاربر باید همه را دوباره
           تایپ می‌کرد. حالا وظیفه‌های تکرارشونده می‌آیند — و چون ممکن
           است کسی واقعاً ماهِ خالی بخواهد، تیکش برداشتنی است. -->
      <label class="mpop-carry">
        <input type="checkbox" id="newMonthCarry" checked>
        وظیفه‌های تکرارشوندهٔ ماهِ قبل را بیاور
      </label>
      <div class="mpop-note" id="monthPopNote"></div>
    </div>
  </div>
</div>

<div class="shell">
  <div class="sidebar">
    <div class="nav-label">بخش‌ها</div>
    <nav class="nav-list">
      <div class="nav-grp" data-grp="day">
        <button type="button" class="nav-ghead" data-ghead="day" aria-expanded="true"><span class="ngh-t">هر روز</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn active" data-view="dashboard"><svg class="ic ic-dash" aria-hidden="true"><use href="#i-dash"></use></svg> داشبورد</button>
          <button class="navbtn" data-view="checklist"><svg class="ic ic-check" aria-hidden="true"><use href="#i-check"></use></svg> چک‌لیست ماهانه</button>
          <button class="navbtn" data-view="daily"><svg class="ic ic-daily" aria-hidden="true"><use href="#i-daily"></use></svg> برنامه روزانه</button>
          <button class="navbtn" data-view="cal"><svg class="ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> تقویم</button>
          <button class="navbtn" data-view="study" data-feat="view:study"><svg class="ic ic-study" aria-hidden="true"><use href="#i-study"></use></svg> برنامهٔ درسی</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="money">
        <button type="button" class="nav-ghead" data-ghead="money" aria-expanded="true"><span class="ngh-t">مالی</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="invoices" data-feat="view:invoices"><svg class="ic ic-receipt" aria-hidden="true"><use href="#i-receipt"></use></svg> سررسید اسناد دریافتنی از مشتری</button>
          <button class="navbtn" data-view="payables" data-feat="view:payables"><svg class="ic ic-card" aria-hidden="true"><use href="#i-card"></use></svg> بدهی‌ها و پرداخت‌ها</button>
          <button class="navbtn" data-view="payablenotes" data-feat="view:payablenotes"><svg class="ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> اسناد پرداختنی نزد دیگران</button>
          <button class="navbtn" data-view="receivablenotes" data-feat="view:receivablenotes"><svg class="ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> اسناد دریافتنی به نفع شرکت</button>
          <button class="navbtn" data-view="expenses" data-feat="view:expenses"><svg class="ic ic-scale" aria-hidden="true"><use href="#i-scale"></use></svg> منابع و مصارف</button>
          <button class="navbtn" data-view="bank" data-feat="view:bank"><svg class="ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> حساب‌های بانکی</button>
          <button class="navbtn" data-view="budget" data-feat="view:budget"><svg class="ic ic-pie" aria-hidden="true"><use href="#i-pie"></use></svg> بودجه‌بندی ماهانه</button>
          <button class="navbtn" data-view="parties" data-feat="view:parties"><svg class="ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> طرف‌حساب‌ها</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="ledg">
        <button type="button" class="nav-ghead" data-ghead="ledg" aria-expanded="true"><span class="ngh-t">دفترها</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="contracts" data-feat="view:contracts"><svg class="ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> قراردادها</button>
          <button class="navbtn" data-view="vendors" data-feat="view:vendors"><svg class="ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> تأمین‌کننده‌ها</button>
          <button class="navbtn" data-view="assets" data-feat="view:assets"><svg class="ic ic-box" aria-hidden="true"><use href="#i-box"></use></svg> دارایی‌ها و امانت</button>
          <button class="navbtn" data-view="meetings" data-feat="view:meetings"><svg class="ic ic-talk" aria-hidden="true"><use href="#i-talk"></use></svg> جلسات و صورت‌جلسه</button>
          <button class="navbtn" data-view="training" data-feat="view:training"><svg class="ic ic-cap" aria-hidden="true"><use href="#i-cap"></use></svg> آموزش</button>
          <button class="navbtn" data-view="feedback" data-feat="view:feedback"><svg class="ic ic-chat" aria-hidden="true"><use href="#i-chat"></use></svg> بازخوردها</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="tool">
        <button type="button" class="nav-ghead" data-ghead="tool" aria-expanded="true"><span class="ngh-t">ابزار</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="ping" data-feat="view:ping"><svg class="ic ic-wifi" aria-hidden="true"><use href="#i-wifi"></use></svg> پینگ دستگاه‌ها</button>
          <button class="navbtn" data-view="datetools" data-feat="view:datetools"><svg class="ic ic-calc" aria-hidden="true"><use href="#i-calc"></use></svg> تبدیل</button>
          <button class="navbtn" data-view="report" data-feat="view:report"><svg class="ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg> گزارش‌ساز</button>
          <button class="navbtn" data-view="zip" data-feat="view:zip"><svg class="ic ic-zip" aria-hidden="true"><use href="#i-zip"></use></svg> فشرده‌ساز فایل</button>
          <button class="navbtn" data-view="rates" data-feat="view:rates"><svg class="ic ic-money" aria-hidden="true"><use href="#i-money"></use></svg> قیمت بازار</button>
          <button class="navbtn" data-view="iban" data-feat="view:iban"><svg class="ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> شبا و بانک</button>
          <button class="navbtn navbtn-lock" data-view="personal" data-feat="vault"><svg class="ic ic-lock" aria-hidden="true"><use href="#i-lock"></use></svg> دیتای شخصی</button>
          <button class="navbtn" data-view="assistant" data-feat="ai"><svg class="ic ic-ai" aria-hidden="true"><use href="#i-ai"></use></svg> دستیار هوشمند</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="set">
        <button type="button" class="nav-ghead" data-ghead="set" aria-expanded="true"><span class="ngh-t">راهنما و تنظیمات</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="guide"><svg class="ic ic-help" aria-hidden="true"><use href="#i-help"></use></svg> راهنما</button>
          <button class="navbtn" data-view="settings"><svg class="ic ic-gear" aria-hidden="true"><use href="#i-gear"></use></svg> تنظیمات</button>
        </div>
      </div>
    </nav>
    <div class="sidebar-foot">
      <div class="save-hint" id="saveHint"></div>
      <div class="foot-actions">
        <button class="btn btn-ghost" id="exportBtn" data-feat="files"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> پشتیبان</button>
        <button class="btn btn-ghost" id="importBtn" data-feat="files"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> بازیابی</button>
      </div>
      <input type="file" id="importFile" accept="application/json" aria-label="فایلِ پشتیبان برای بازیابی" style="display:none;">
      <button class="btn btn-ghost foot-lock" id="lockBtn"><svg class="st-ic ic-lock" aria-hidden="true"><use href="#i-lock"></use></svg> خروج از کارتابل</button>
    </div>
  </div>

  <div class="content">

    <!-- DASHBOARD -->
    <section class="view active" id="view-dashboard">
      <div class="section-title">داشبورد مالی</div>
      <div class="section-sub">خلاصه‌ی زنده‌ی وضعیت مالی این ماه</div>

      <div class="dash-hero" id="dashHero"></div>

      <div class="od-bar" id="odBar" hidden></div>
      <div id="firstRun" hidden></div>
      <div class="cards" id="statCards"></div>

      <div class="dash-group-label g-blue"><span class="dgl-ic"><svg class="h-ic ic-check" aria-hidden="true"><use href="#i-check"></use></svg></span> وظایف و برنامه‌ی این ماه</div>
      <div class="grid2">
        <div class="panel accent-green">
          <h3><svg class="h-ic ic-pie" aria-hidden="true"><use href="#i-pie"></use></svg> وضعیت وظایف چک‌لیست ماهانه</h3>
          <div class="chart-box"><canvas id="chartChecklistStatus"></canvas></div>
        </div>
        <div class="panel accent-green">
          <h3><svg class="h-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> وضعیت برنامه روزانه</h3>
          <div class="chart-box"><canvas id="chartDailyStatus"></canvas></div>
        </div>
      </div>

      <div class="dash-group-label g-blue"><span class="dgl-ic"><svg class="h-ic ic-receipt" aria-hidden="true"><use href="#i-receipt"></use></svg></span> سررسید اسناد پرداختنی و دریافتنی شرکت</div>
      <div class="grid2">
        <div class="panel accent-blue">
          <h3><svg class="h-ic ic-pie" aria-hidden="true"><use href="#i-pie"></use></svg> وضعیت فاکتورها (مطالبات از مشتری)</h3>
          <div class="chart-box"><canvas id="chartInvoiceStatus"></canvas></div>
        </div>
        <div class="panel accent-blue">
          <h3><svg class="h-ic ic-pie" aria-hidden="true"><use href="#i-pie"></use></svg> وضعیت بدهی به تامین‌کنندگان</h3>
          <div class="chart-box"><canvas id="chartPayableStatus"></canvas></div>
        </div>
      </div>

      <div class="dash-group-label g-amber"><span class="dgl-ic"><svg class="h-ic ic-calc" aria-hidden="true"><use href="#i-calc"></use></svg></span> هزینه‌ها و بودجه</div>
      <div class="grid2">
        <div class="panel accent-amber">
          <h3><svg class="h-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg> هزینه‌ها بر اساس دسته‌بندی</h3>
          <div class="chart-box"><canvas id="chartExpenseCategory"></canvas></div>
        </div>
        <div class="panel accent-amber">
          <h3><svg class="h-ic ic-scale" aria-hidden="true"><use href="#i-scale"></use></svg> بودجه در مقابل هزینه‌ی واقعی</h3>
          <div class="chart-box"><canvas id="chartBudgetVsActual"></canvas></div>
        </div>
      </div>

      <div class="dash-group-label g-teal"><span class="dgl-ic"><svg class="h-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg></span> نقدینگی و طرف‌حساب‌ها</div>
      <div class="grid2">
        <div class="panel accent-teal">
          <h3><svg class="h-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> موجودی حساب‌های بانکی</h3>
          <div class="chart-box"><canvas id="chartBankBalances"></canvas></div>
        </div>
        <div class="panel accent-teal">
          <h3><svg class="h-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> بیشترین مطالبات باز به تفکیک مشتری</h3>
          <div class="chart-box"><canvas id="chartTopDebtors"></canvas></div>
        </div>
      </div>


      <!-- ماه تمام می‌شود ولی تا امروز هیچ جمع‌بندی‌ای نداشت: بایگانی
           پر از ماه بود و هیچ‌جا نمی‌شد دید آذر بهتر بود یا دی. -->
      <div class="panel" id="mcBox">
        <h3><svg class="h-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg> مقایسهٔ ماه‌ها</h3>
        <p class="hint">ماه‌های بایگانی‌شده کنار هم — چند کار بود، چند تا انجام شد، چند تا عقب افتاد.
          <button type="button" class="btn btn-ghost btn-sm" id="mcRefresh">تازه‌سازی</button>
        </p>
        <div id="mcBody"><p class="mc-empty">در حال خواندن…</p></div>
      </div>

      <div class="dash-group-label g-blue" id="customChartsLabel" hidden><span class="dgl-ic"><svg class="h-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg></span> نمودارهای خودتان</div>
      <div class="grid2" id="customCharts" hidden></div>
    </section>

    <!-- CHECKLIST -->
    <section class="view" id="view-checklist">
      <div class="section-title">چک‌لیست وظایف ماهانه</div>
      <div class="section-sub">وظایف تکرارشونده‌ی این کارتابل — هر ردیف را ویرایش کنید یا وظیفه‌ی جدید اضافه کنید</div>
      <!-- «بازنشانی» بالا می‌ماند: کارِ همهٔ جدول است، نه افزودنِ یک
           ردیف. دکمهٔ افزودن مثل بقیهٔ جدول‌ها پایین رفت. -->
      <div class="toolbar">
        <button class="btn btn-brass btn-sm" id="bulkAddBtn" title="یک کار را روی چند روزِ ماه بگذارید — مثلاً هر چهارشنبه"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> کار روی چند روز</button>
        <button class="btn btn-ghost btn-sm" id="sortTasksBtn" title="فهرست را به ترتیبِ مهلت بچین">↕ ترتیب بر اساس مهلت</button>
        <button class="btn btn-ghost" id="resetTasksBtn">بازنشانی چک‌لیست</button>
      </div>
      <div class="tbl-wrap">
        <table>
          <thead><tr>
            <th style="width:26px;" class="col-num">#</th><th class="col-hide-s">دسته‌بندی</th><th class="col-main">وظیفه</th><th class="col-hide-s">مسئول</th>
            <th style="width:80px;" class="col-date">مهلت (روز)</th><th style="width:110px;" class="col-stat">وضعیت</th><th style="width:90px;" class="col-hide-s">اولویت</th>
            <th class="col-hide-s">یادداشت</th><th style="width:36px;" class="col-hide-s" title="یادآور"><svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg></th>
            <th style="width:48px;" class="col-hide-s" title="پیوست: عکس، فاکتور، فایل"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></th>
            <th style="width:46px;" class="col-hide-s" title="دورهٔ تکرارِ هر وظیفه: هر ماه، هر سه ماه، هر شش ماه، یا سالانه"><svg class="st-ic ic-repeat" aria-hidden="true"><use href="#i-repeat"></use></svg></th>
            <th style="width:40px;" class="col-del" title="حذف"><svg class="st-ic ic-trash" aria-hidden="true"><use href="#i-trash"></use></svg></th>
          </tr></thead>
          <tbody id="checklistBody"></tbody>
        </table>
      </div>
      <div class="visit-add-bar" style="margin-top:10px;">
        <button class="btn btn-brass btn-sm" id="addTaskBtn">＋ افزودن وظیفه</button>
      </div>
      <datalist id="taskCategoryOptions"></datalist>
    </section>

    <!-- DAILY -->
    <section class="view" id="view-daily">
      <div class="section-title">برنامه روزانه ماه</div>
      <div class="section-sub">وظایف اصلی، طرف‌حساب مرتبط و وضعیت هر روز</div>
      <!-- خروجیِ برنامهٔ ماه. ادمین می‌تواند این دو دکمه را بدهد یا
           پس بگیرد؛ بی‌اجازه، همین‌جا از صفحه برداشته می‌شوند. -->
      <div class="day-ex" data-feat="export">
        <button type="button" class="btn btn-ghost btn-sm" id="dayXlsxBtn"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> خروجی اکسل</button>
        <button type="button" class="btn btn-ghost btn-sm" id="dayPdfBtn"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> خروجی PDF</button>
      </div>
      <div class="tbl-wrap">
        <table class="daily-plan-table">
          <thead>
          <tr><th style="width:44px;" class="col-num">ردیف</th><th style="width:100px;" class="col-hide-s"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> تاریخ</th><th style="width:18%;" class="col-main"><svg class="st-ic ic-flag" aria-hidden="true"><use href="#i-flag"></use></svg> وظایف اصلی</th><th class="col-hide-s"><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> توضیحات</th><th style="width:140px;" class="col-hide-s"><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> طرف‌حساب</th><th style="width:172px;" class="col-stat">وضعیت</th><th style="width:108px;" class="nowrap col-hide-s"><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg> تاریخ انجام</th><th style="width:36px;" class="col-hide-s" title="یادآور"><svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg></th><th style="width:48px;" class="col-hide-s" title="پیوست: عکس، فاکتور، فایل"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></th><th style="width:40px;" class="col-del"></th></tr>
          <tr class="filter-row">
            <th></th>
            <th class="col-hide-s"><div class="msf" id="msfDailyDate" data-key="createdDate"></div></th>
            <th></th><th class="col-hide-s"></th>
            <th class="col-hide-s"><div class="msf" id="msfDailyParty" data-key="company"></div></th>
            <th><div class="msf" id="msfDailyStatus" data-key="status"></div></th>
            <th class="col-hide-s"></th><th class="col-hide-s"></th><th class="col-hide-s"></th><th></th>
          </tr>
          </thead>
          <tbody id="dailyBody"></tbody>
        </table>
      </div>
      <div class="visit-add-bar" style="margin-top:10px;">
        <button class="btn btn-brass btn-sm" id="addDayRowBtn">＋ افزودن ردیف/وظیفه</button>
      </div>
      <datalist id="dailyPartyOptions"></datalist>
    </section>

    <!-- CALENDAR -->
    <section class="view" id="view-cal">
      <div class="section-title">تقویم</div>
      <div class="section-sub">کارهای هر روز، تعطیلی‌ها، و یادداشتِ خودتان</div>
      <div class="c2-bar">
        <button type="button" class="c2-nav" data-cal-step="-1" title="ماهِ قبل">‹</button>
        <span class="c2-ttl" id="calTtl"></span>
        <button type="button" class="c2-nav" data-cal-step="1" title="ماهِ بعد">›</button>
        <button type="button" class="c2-today-btn" id="calToday">امروز</button>
        <button type="button" class="c2-today-btn" id="calMode">نمای هفته</button>
        <button type="button" class="c2-today-btn c2-print" id="calPrint" title="چاپ یا PDF" data-print-ic>چاپ</button>
        <span class="c2-shift">تعطیلی‌های قمری:
          <select id="calShift" title="اگر اعلامِ رسمی یک روز جلوتر یا عقب‌تر بود، از همین‌جا جابه‌جا کنید">
            <option value="-1">یک روز عقب</option>
            <option value="0">بدون جابه‌جایی</option>
            <option value="1">یک روز جلو</option>
          </select></span>
      </div>
      <div class="c2-main">
        <div class="c2-box">
          <div class="c2-wd"><span data-s="ش">شنبه</span><span data-s="ی">یک‌شنبه</span><span data-s="د">دوشنبه</span><span data-s="س">سه‌شنبه</span><span data-s="چ">چهارشنبه</span><span data-s="پ">پنج‌شنبه</span><span data-s="ج">جمعه</span></div>
          <div class="c2-grid" id="calGrid"></div>
        </div>
        <div class="c2-side" id="calSide"></div>
      </div>
      <div class="c2-legend">
        <span><span class="sw" style="background:var(--red-bg);border:1px solid var(--red-ink);"></span> تعطیل</span>
        <span><span class="sw" style="border:2px solid var(--c2);"></span> امروز</span>
        <span><span class="sw" style="background:var(--brass-bg);border:1px solid var(--brass);"></span>
          مناسبت — روزِ کاری است، فقط اسم دارد</span>
        <span><svg class="st-ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> یادداشت دارد</span>
        <span class="c2-exact">تاریخ‌ها از تقویمِ رسمیِ همین سال‌اند، نه حساب‌شده.
          اگر روزی را جور دیگری می‌خواهید، خودِ آن روز را تعطیل یا کاری کنید.</span>
        <span class="c2-approx"><b>*</b> تقویمِ رسمیِ این سال هنوز وارد نشده، پس تعطیلی‌های
          قمری‌اش حساب‌شده و تقریبی‌اند — روزشان را هلال تعیین می‌کند. با «تعطیلی‌های قمری»
          بالا یا با تعطیل/کاری کردنِ خودِ روز درستش کنید.</span>
      </div>
    </section>

    <!-- INVOICES -->
    <section class="view" id="view-invoices" data-feat="view:invoices">
      <div class="section-title">سررسید اسناد دریافتنی از مشتری</div>
      <div class="section-sub">فهرست فاکتورهای صادرشده و وضعیت وصول مطالبات</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshInvoicesBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleInvoicesBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="invoicesSyncStatus"></span>
      </div>
      <div class="cards" id="invoiceCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-receipt" aria-hidden="true"><use href="#i-receipt"></use></svg> فهرست فاکتورها</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th>شماره فاکتور</th><th>مشتری</th><th style="width:100px;">تاریخ</th>
              <th style="width:100px;">سررسید</th><th style="width:100px;">مبلغ کل</th><th style="width:100px;">پرداخت‌شده</th>
              <th style="width:100px;">وضعیت</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleInvoices"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th>
              <th><input type="text" class="invoice-filter" data-key="invoiceNo" placeholder="جستجو..."></th>
              <th><input type="text" class="invoice-filter" data-key="customer" placeholder="جستجو..."></th>
              <th></th><th></th><th></th><th></th>
              <th><div class="msf" id="msfInvoiceStatus" data-key="status"></div></th>
              <th></th><th></th>
            </tr>
            </thead>
            <tbody id="invoicesBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PAYABLES -->
    <section class="view" id="view-payables" data-feat="view:payables">
      <div class="section-title">بدهی و پرداخت</div>
      <div class="section-sub">فهرست بدهی‌ها به تامین‌کنندگان به تفکیک پروژه</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshPayablesBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="samplePayablesBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="payablesSyncStatus"></span>
      </div>
      <div class="cards" id="payableCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-card" aria-hidden="true"><use href="#i-card"></use></svg> فهرست بدهی و پرداخت</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th>ذینفع/تامین‌کننده</th><th style="width:130px;">پروژه</th>
              <th style="width:110px;">تاریخ سررسید</th><th>موضوع</th><th style="width:120px;">مبلغ</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editTogglePayables"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th>
              <th><input type="text" class="payable-filter" data-key="beneficiary" placeholder="جستجو..."></th>
              <th><input type="text" class="payable-filter" data-key="project" placeholder="جستجو..."></th>
              <th></th>
              <th><input type="text" class="payable-filter" data-key="subject" placeholder="جستجو..."></th>
              <th></th><th></th><th></th>
            </tr>
            </thead>
            <tbody id="payablesBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PAYABLE NOTES (چک‌های پرداختنی نزد دیگران) -->
    <section class="view" id="view-payablenotes" data-feat="view:payablenotes">
      <div class="section-title">اسناد پرداختنی نزد دیگران</div>
      <div class="section-sub">چک‌ها و اسنادی که شرکت به دیگران بدهکار است</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshPayableNotesBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="samplePayableNotesBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="payableNotesSyncStatus"></span>
      </div>
      <div class="cards" id="payableNotesCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> فهرست اسناد پرداختنی</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th style="width:120px;">شماره چک</th><th style="width:120px;">تاریخ سررسید چک</th>
              <th style="width:120px;">مبلغ</th><th>ذینفع</th><th>موضوع</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editTogglePayableNotes"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th><th></th><th></th><th></th>
              <th><input type="text" class="payablenote-filter" data-key="beneficiary" placeholder="جستجو..."></th>
              <th><input type="text" class="payablenote-filter" data-key="subject" placeholder="جستجو..."></th>
              <th></th><th></th>
            </tr>
            </thead>
            <tbody id="payableNotesBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- RECEIVABLE NOTES (چک‌های دریافتنی به نفع شرکت) -->
    <section class="view" id="view-receivablenotes" data-feat="view:receivablenotes">
      <div class="section-title">اسناد دریافتنی به نفع شرکت</div>
      <div class="section-sub">چک‌ها و اسنادی که دیگران به شرکت بدهکارند</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshReceivableNotesBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleReceivableNotesBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="receivableNotesSyncStatus"></span>
      </div>
      <div class="cards" id="receivableNotesCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> فهرست اسناد دریافتنی</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th style="width:120px;">شماره چک</th><th style="width:120px;">تاریخ سررسید چک</th>
              <th style="width:120px;">مبلغ</th><th>خریدار</th><th>موضوع</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleReceivableNotes"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th><th></th><th></th><th></th>
              <th><input type="text" class="receivablenote-filter" data-key="buyer" placeholder="جستجو..."></th>
              <th><input type="text" class="receivablenote-filter" data-key="subject" placeholder="جستجو..."></th>
              <th></th><th></th>
            </tr>
            </thead>
            <tbody id="receivableNotesBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- EXPENSES -->
    <section class="view" id="view-expenses" data-feat="view:expenses">
      <div class="section-title">منابع و مصارف</div>
      <div class="section-sub">ثبت منابع (دریافت‌ها و ورودی‌های نقدی) و مصارف (هزینه‌ها و خروجی‌های نقدی)</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshExpensesBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleExpensesBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="expensesSyncStatus"></span>
      </div>
      <div class="cards" id="expenseCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-calc" aria-hidden="true"><use href="#i-calc"></use></svg> فهرست منابع و مصارف</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th style="width:100px;">تاریخ</th><th style="width:90px;">نوع</th><th style="width:150px;">دسته‌بندی</th>
              <th>شرح</th><th style="width:110px;">مبلغ</th><th style="width:130px;">روش پرداخت</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleExpenses"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th><th></th>
              <th><div class="msf" id="msfExpenseType" data-key="type"></div></th>
              <th><div class="msf" id="msfExpenseCategory" data-key="category"></div></th>
              <th><input type="text" class="expense-filter" data-key="description" placeholder="جستجو..."></th>
              <th></th>
              <th><div class="msf" id="msfExpensePayment" data-key="paymentMethod"></div></th>
              <th></th><th></th>
            </tr>
            </thead>
            <tbody id="expensesBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- BANK ACCOUNTS -->
    <section class="view" id="view-bank" data-feat="view:bank">
      <div class="section-title">حساب‌های بانکی و نقدینگی</div>
      <div class="section-sub">فهرست حساب‌ها و موجودی هرکدام</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshBankBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleBankBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="bankSyncStatus"></span>
      </div>
      <div class="cards" id="bankCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> فهرست حساب‌ها</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th>نام حساب</th><th>بانک</th><th>شماره حساب</th>
              <th style="width:130px;">موجودی</th><th>یادداشت</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleBank"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            </thead>
            <tbody id="bankBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- BUDGET -->
    <section class="view" id="view-budget" data-feat="view:budget">
      <div class="section-title">بودجه‌بندی ماهانه</div>
      <div class="section-sub">مقایسه‌ی بودجه‌ی مصوب با هزینه‌ی واقعی هر دسته</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshBudgetBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleBudgetBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="budgetSyncStatus"></span>
      </div>
      <div class="panel">
        <h3><svg class="h-ic ic-scale" aria-hidden="true"><use href="#i-scale"></use></svg> فهرست بودجه</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th style="width:130px;">دوره</th><th>دسته‌بندی</th>
              <th style="width:120px;">بودجه</th><th style="width:120px;">هزینه‌ی واقعی</th><th style="width:100px;">انحراف</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleBudget"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            </thead>
            <tbody id="budgetBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PARTIES -->
    <section class="view" id="view-parties" data-feat="view:parties">
      <div class="section-title">طرف‌حساب‌ها</div>
      <div class="section-sub">فهرست مشتریان و تامین‌کنندگان</div>
      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshPartiesBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="samplePartiesBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="partiesSyncStatus"></span>
      </div>
      <!-- یک نام، هرچه از او در کارتابل هست. تا امروز برای جوابِ
           «با پارس چقدر حساب داریم؟» باید پنج جدول را جدا جدا
           می‌گشتی و خودت جمع می‌زدی. -->
      <div class="panel" id="partyBox">
        <h3><svg class="h-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> پروندهٔ طرف‌حساب</h3>
        <p class="hint">هرچه از یک نام در این کارتابل هست — فاکتور، بدهی، چک، هزینه — یک‌جا.</p>
        <div class="pty-head">
          <select id="partyPick" aria-label="نامِ طرف‌حساب"><option value="">— انتخاب کنید —</option></select>
          <button type="button" class="btn btn-ghost btn-sm" id="partyRefresh">تازه‌سازیِ فهرست</button>
          <span class="pty-count" id="partyCount"></span>
        </div>
        <div id="partyBody"><p class="pty-empty">یک نام انتخاب کنید.</p></div>
      </div>

      <div class="panel">
        <h3><svg class="h-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> فهرست طرف‌حساب‌ها</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th>نام</th><th style="width:110px;">نوع</th>
              <th style="width:130px;">تلفن</th><th>مسئول تماس</th><th>یادداشت</th>
              <th style="width:110px;">واردکننده</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleParties"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th>
              <th><input type="text" class="party-filter" data-key="name" placeholder="جستجو..."></th>
              <th><div class="msf" id="msfPartyType" data-key="type"></div></th>
              <th></th><th></th><th></th><th></th><th></th>
            </tr>
            </thead>
            <tbody id="partiesBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PING -->
    <section class="view" id="view-ping" data-feat="view:ping">
      <div class="section-title">پینگ دستگاه‌ها</div>
      <div class="section-sub">نشانی‌های مهم را این‌جا نگه دارید و با یک کلیک ببینید زنده‌اند یا نه — همه با هم، یا تک‌تک</div>
      <div class="toolbar">
        <button class="btn btn-brass btn-sm" id="pingAllBtn" title="همهٔ نشانی‌ها را با هم بررسی کن"><svg class="st-ic ic-plug" aria-hidden="true"><use href="#i-plug"></use></svg> پینگ همه</button>
      </div>
      <div class="cards" id="pingCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-wifi" aria-hidden="true"><use href="#i-wifi"></use></svg> نشانی‌ها</h3>
        <div class="tbl-wrap">
          <table>
            <thead><tr>
              <th style="width:26px;">#</th>
              <th style="width:22%;">نام</th>
              <th style="width:22%;">نشانی (IP یا نام)</th>
              <th style="width:90px;">پورت</th>
              <th>وضعیت</th>
              <th style="width:90px;">آخرین بررسی</th>
              <th style="width:76px;"></th>
              <th style="width:40px;" class="col-del"></th>
            </tr></thead>
            <tbody id="pingBody"></tbody>
          </table>
        </div>
        <div class="pg-add">
          <input type="text" id="pgNewName" class="pg-n" placeholder="نام — مثلاً دفتر مرکزی"
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          <input type="text" id="pgNewHost" class="pg-h" placeholder="نشانی — مثلاً 192.168.1.201" data-ascii
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          <input type="text" id="pgNewPort" class="pg-p" placeholder="پورت" data-ascii inputmode="numeric"
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          <button class="btn btn-brass btn-sm" id="pgAddBtn">＋ افزودن</button>
        </div>
        <div class="save-hint" style="margin-top:9px;">پورت اختیاری است. اگر بنویسید، همان پورت بررسی می‌شود (برای دستگاه حضور و غیاب معمولاً ۴۳۷۰) و اگر خالی باشد، پینگ معمولی گرفته می‌شود.</div>
      </div>
    </section>

    <!-- PERSONAL (password protected) -->
    <section class="view" id="view-personal" data-feat="vault">
      <div class="section-title">دیتای شخصی</div>
      <div class="section-sub">این بخش با رمز عبور جداگانه محافظت می‌شود و داده‌هایش حتی در فایل اکسل و فایل ذخیره‌سازی به‌صورت رمزنگاری‌شده نگه‌داری می‌شود — بدون رمز درست، هیچ‌کس (از جمله خود این برنامه) نمی‌تواند آن را بخواند.</div>
      <div id="personalWrap"></div>
    </section>

{{PART:settings}}
    {{PART:ratesview}}
    {{PART:iban}}
    {{PART:zipper}}
{{PART:ledgerviews}}
{{PART:studyview}}
    {{PART:datetools}}
    <!-- ASSISTANT -->
{{PART:report}}

    <section class="view" id="view-assistant" data-feat="ai">
      <div class="section-title">دستیار هوشمند</div>
      <div class="section-sub">هر چیزی بپرسید — هم دربارهٔ همین کارتابل، هم هر سؤال دیگری</div>
      <div class="ai-wrap">
        <div class="ai-log" id="aiLog"></div>
        <div class="ai-tips" id="aiTips"></div>
        <div class="ai-bar">
          <textarea id="aiInput" rows="1" placeholder="سؤالتان را بنویسید…"></textarea>
          <button type="button" class="btn btn-brass ai-send" id="aiSend">بفرست</button>
        </div>
      </div>
      <div class="ai-foot">
        <div class="ai-note">Enter می‌فرستد، Shift+Enter خط تازه می‌آورد. جواب‌ها را هوش مصنوعی می‌سازد و ممکن است اشتباه باشند — عددهای مهم را از خودِ کارتابل هم ببینید. «دیتای شخصی» رمزنگاری‌شده است و به دستیار داده نمی‌شود.</div>
        <button type="button" class="btn btn-ghost" id="aiClear"><svg class="st-ic ic-trash" aria-hidden="true"><use href="#i-trash"></use></svg> پاک کردن گفتگو</button>
      </div>
    </section>

    <section class="view" id="view-guide">
      <div class="section-title">راهنمای استفاده</div>
      <div class="section-sub">این کارتابل دستیار دیجیتال روزانه‌ی شماست</div>
      <div class="set-row" style="margin:0 0 14px;">
        <button type="button" class="btn btn-ghost btn-sm"
                data-tour-go="1">↻ گشتِ کوتاهِ کارتابل را دوباره نشانم بده</button>
      </div>
      <div class="panel">
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg></div>
          <div><h4>داشبورد</h4><p>خلاصه‌ی وضعیت مالی این ماه را با کارت و نمودار نشان می‌دهد — به‌طور خودکار از داده‌های بخش‌های دیگر محاسبه می‌شود.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg></div>
          <div><h4>چک‌لیست ماهانه</h4><p>وظایف تکرارشونده‌ی این کارتابل برای این ماه. هر ماه جدید که می‌سازید، این چک‌لیست خالی شروع می‌شود.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></div>
          <div><h4>برنامه روزانه</h4><p>وظایف و طرف‌حساب‌های مرتبط با هر روز را ثبت کنید. تا کاری «انجام شد» بخورد، تاریخِ انجامش خودش می‌افتد. با ساختن ماه جدید، فقط ردیف‌های «در حال انجام» یا «انجام نشده» به ماه جدید منتقل می‌شوند؛ ردیف‌های «انجام شد» در همان ماه می‌مانند.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></div>
          <div><h4>تقویم</h4><p>همان کارها، این بار روی تقویمِ ماه: هر روز با وظیفه‌ها و مهلت‌های خودش.
            تعطیلی‌ها به‌رنگ‌اند — جمعه‌ها، تعطیلیِ رسمیِ شمسی، و قمری‌ها که کنارشان <b>*</b> دارد چون
            روزِ دقیقشان را هلال تعیین می‌کند؛ اگر اعلامِ رسمی یک روز آن‌طرف‌تر بود، از بالای همان صفحه
            یا با تعطیل/کاری کردنِ خودِ روز درستش کنید. برای هر روز هم می‌شود یادداشت گذاشت و هر ماه
            رنگِ خودش را دارد.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-folder" aria-hidden="true"><use href="#i-folder"></use></svg></div>
          <div><h4>ماه‌ها</h4><p>از منوی «ماه» بالای صفحه بین ماه‌های قبلی جابه‌جا شوید، یا با دکمه‌ی «＋ ماه جدید» یک ماه تازه بسازید. فاکتورها، بدهی‌ها، هزینه‌ها، حساب‌های بانکی، بودجه و طرف‌حساب‌ها مستقل از ماه هستند و در همه‌ی ماه‌ها یکسان می‌مانند.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-receipt" aria-hidden="true"><use href="#i-receipt"></use></svg></div>
          <div><h4>فاکتورها و مطالبات</h4><p>فاکتورهای صادرشده برای مشتریان را ثبت کنید. مبلغ کل، مبلغ پرداخت‌شده و وضعیت وصول هر فاکتور را وارد کنید.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-card" aria-hidden="true"><use href="#i-card"></use></svg></div>
          <div><h4>بدهی‌ها و پرداخت‌ها</h4><p>صورت‌حساب‌های دریافتی از تامین‌کنندگان را ثبت و وضعیت پرداخت را دنبال کنید.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-calc" aria-hidden="true"><use href="#i-calc"></use></svg></div>
          <div><h4>هزینه‌های جاری</h4><p>هزینه‌های روزمره‌ی شرکت را با تاریخ، دسته‌بندی و روش پرداخت ثبت کنید.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg></div>
          <div><h4>حساب‌های بانکی و نقدینگی</h4><p>حساب‌های بانکی و موجودی نقدی شرکت را مدیریت کنید — جمع کل نقدینگی در داشبورد نمایش داده می‌شود.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-scale" aria-hidden="true"><use href="#i-scale"></use></svg></div>
          <div><h4>بودجه‌بندی ماهانه</h4><p>برای هر دسته‌ی هزینه، بودجه‌ی مصوب و هزینه‌ی واقعی را وارد کنید تا انحراف به‌طور خودکار محاسبه شود.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg></div>
          <div><h4>طرف‌حساب‌ها</h4><p>فهرست مشتریان و تامین‌کنندگان را مدیریت کنید تا در فرم‌های فاکتور و بدهی قابل انتخاب باشند.</p></div>
        </div>
      </div>
    </section>

    <footer class="appfoot">{{TITLE}} — نسخه‌ی دیجیتال پلنر</footer>
  </div>
</div>

<div class="exp-ov" id="expOverlay" hidden>
  <div class="exp-box">
    <div class="exp-ic"><svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg></div>
    <h3>مهلتِ این کارتابل رو به پایان است</h3>
    <div class="exp-n" id="expDays"></div>
    <p id="expNote"></p>
    <button type="button" id="expOk">باشه، متوجه شدم</button>
  </div>
</div>

<div class="cm-overlay" id="chartModalOverlay">
  <div class="cm-box">
    <div class="cm-head">
      <div class="cm-title" id="chartModalTitle"></div>
      <button class="cm-close" id="chartModalClose">✕</button>
    </div>
    <div class="cm-body" id="chartModalBody"></div>
  </div>
</div>

<div class="cm-overlay" id="reminderModalOverlay">
  <div class="cm-box" style="max-width:360px;">
    <div class="cm-head">
      <div class="cm-title"><svg class="st-ic ic-star" aria-hidden="true"><use href="#i-star"></use></svg> تنظیم یادآوری</div>
      <button class="cm-close" id="reminderModalClose">✕</button>
    </div>
    <div class="cm-body" id="reminderModalBody" style="padding:18px;"></div>
  </div>
</div>

<div class="cm-overlay" id="reminderPopupOverlay">
  <div class="cm-box" style="max-width:380px;">
    <div class="cm-head">
      <div class="cm-title"><svg class="st-ic ic-bell" aria-hidden="true"><use href="#i-bell"></use></svg> یادآوری</div>
      <button class="cm-close" id="reminderPopupClose">✕</button>
    </div>
    <div class="cm-body" id="reminderPopupBody" style="padding:18px;"></div>
  </div>
</div>
{{PART:gatejs}}
<script>
const PARTY_TYPES = ["مشتری","تامین‌کننده"];
const INVOICE_STATUS = ["پرداخت‌شده","جزئی","معوق"];
const PAYMENT_METHODS = ["نقدی","کارت بانکی","چک","انتقال بانکی"];
const EXPENSE_CATEGORIES = ["اجاره","حقوق و دستمزد","قبوض (آب/برق/گاز/تلفن)","نرم‌افزار و لایسنس","تجهیزات و تعمیرات","حمل‌ونقل","بازاریابی و تبلیغات","مالیات و بیمه","متفرقه"];
const SOURCE_USE_TYPES = ["منبع","مصرف"];

/* ---------- Resilient Chart.js loader ---------- */
const CHART_CDN_URLS = [
  /* همان نسخه‌ای که کارتابل IT هم از آن استفاده می‌کند — یک فایل روی
     سرور، نه دو کپی. سیاست امنیتی سایت فقط 'self' و cdnjs را می‌پذیرد،
     پس بقیهٔ میرورها روی این دامنه هرگز بالا نمی‌آیند. */
  "/v/chart.umd.min.js",
  "https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.4/chart.umd.min.js"
];
/* فایل ۲۰۰ کیلوبایتی روی اینترنت کند — یا بار اولی که هنوز روی لبهٔ
   کلادفلر کش نشده — راحت از شش ثانیه رد می‌شود. برای فایل خودی مهلت
   بلندتری می‌دهیم. */
{{PART:chartlib}}
/* ---------- Resilient SheetJS (xlsx) loader ---------- */
const XLSX_CDN_URLS = [
  "/v/xlsx.full.min.js",
  "https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"
];
let xlsxLibPromise = null;
function xlsxReady(){ return typeof XLSX !== "undefined"; }
async function ensureXlsxLib(){
  if(xlsxReady()) return true;
  if(!xlsxLibPromise){
    xlsxLibPromise = (async ()=>{
      for(const url of XLSX_CDN_URLS){
        try{
          await loadScriptOnce(url, timeoutFor(url));
          if(xlsxReady()) return true;
        }catch(e){ /* try next mirror */ }
      }
      return false;
    })();
  }
  return xlsxLibPromise;
}

function toPersianDigits(n){
  const map = {"0":"۰","1":"۱","2":"۲","3":"۳","4":"۴","5":"۵","6":"۶","7":"۷","8":"۸","9":"۹"};
  return String(n).replace(/[0-9]/g, d=>map[d]);
}
const fa = toPersianDigits;
function escapeHtml(s){
  if(s==null) return "";
  return String(s).replace(/[&<>"']/g, c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function formatMoney(n){
  n = Math.round(parseFloat(n)||0);
  const s = Math.abs(n).toLocaleString("en-US");
  return (n<0?"-":"") + fa(s);
}
/* ---------- پول، همان‌طور که خوانده می‌شود ----------
   تا امروز عددِ مبلغ داخلِ ردیف‌ها خام نوشته می‌شد: «125000000».
   formatMoney فقط در کارت‌های بالای صفحه به کار می‌رفت. در یک ستونِ
   عددِ خام، یک صفرِ کم یا زیاد اصلاً دیده نمی‌شود — و دقیقاً همان‌جا
   مهم است که دیده شود.

   خانه contenteditable است، پس چیزی که نشان می‌دهیم همان چیزی است
   که کاربر ویرایش می‌کند؛ موقعِ ذخیره دوباره از parseFloat رد می‌شود
   که حالا جداکننده را می‌فهمد (fadigits). رفت و برگشتش بسته است. */
const MONEY_CELL = { amount:1, paid:1, balance:1, budgetAmount:1, actualAmount:1 };
function cellText(field, v){
  if(!MONEY_CELL[field]) return v == null ? "" : v;
  if(v === "" || v == null) return "";
  return formatMoney(v);
}
/* پس از ذخیره، همان خانه را با شکلِ خوانا بازنویسی می‌کند. بی این،
   تا رندرِ بعدی عددِ خامِ تایپ‌شده سرِ جایش می‌ماند. */
function reflowMoney(td, field, row){
  if(!MONEY_CELL[field] || !row) return;
  td.textContent = cellText(field, row[field]);
}
/* برای پانویسِ نوارِ «کجای ماهی»: عددِ میلیاردی در یک سطرِ کوچک جا
   نمی‌شود، پس خلاصه‌اش می‌کنیم. جاهای دیگر همان formatMoney سرِ جایش است. */
function shortMoney(n){
  n = Math.round(parseFloat(n)||0);
  const a = Math.abs(n);
  /* جداکنندهٔ اعشارِ فارسی «٫» است، نه نقطهٔ لاتین: «۱.۳ میلیارد»
     وسطِ یک سطرِ فارسی غلط دیده می‌شود. */
  const trim = v => String(v.toFixed(1)).replace(/\.0$/,"").replace(".","٫");
  if(a >= 1e9) return fa(trim(n/1e9)) + " میلیارد";
  if(a >= 1e6) return fa(trim(n/1e6)) + " میلیون";
  return formatMoney(n);
}
function getTodayJalaliStr(){
  try{
    const fmt = new Intl.DateTimeFormat("fa-IR-u-ca-persian-nu-latn", {year:"numeric", month:"2-digit", day:"2-digit"});
    const parts = fmt.formatToParts(new Date());
    const y = parts.find(p=>p.type==="year").value;
    const m = parts.find(p=>p.type==="month").value;
    const d = parts.find(p=>p.type==="day").value;
    return `${y}/${m}/${d}`;
  }catch(e){
    return new Date().toLocaleDateString("fa-IR");
  }
}

const JALALI_MONTH_NAMES = ["فروردین","اردیبهشت","خرداد","تیر","مرداد","شهریور","مهر","آبان","آذر","دی","بهمن","اسفند"];

/* ---------- Jalali <-> Gregorian conversion (for reminder scheduling) ---------- */
function jalaliToGregorian(jy, jm, jd){
  jy = parseInt(jy); jm = parseInt(jm); jd = parseInt(jd);
  jy += 1595;
  let days = -355668 + (365 * jy) + (~~(jy / 33) * 8) + ~~(((jy % 33) + 3) / 4) + jd + ((jm < 7) ? (jm - 1) * 31 : ((jm - 7) * 30) + 186);
  let gy = 400 * ~~(days / 146097);
  days %= 146097;
  if (days > 36524) {
    gy += 100 * ~~(--days / 36524);
    days %= 36524;
    if (days >= 365) days++;
  }
  gy += 4 * ~~(days / 1461);
  days %= 1461;
  if (days > 365) {
    gy += ~~((days - 1) / 365);
    days = (days - 1) % 365;
  }
  let gd = days + 1;
  const sal_a = [0, 31, ((gy % 4 === 0 && gy % 100 !== 0) || (gy % 400 === 0)) ? 29 : 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31];
  let gm;
  for (gm = 1; gm <= 12; gm++) {
    const v = sal_a[gm];
    if (gd <= v) break;
    gd -= v;
  }
  return [gy, gm, gd];
}

/* ---------- Live clock: stable width, updates every second, no layout shift ---------- */
function updateLiveClock(){
  const now = new Date();
  try{
    const timeFmt = new Intl.DateTimeFormat("fa-IR-u-nu-latn", {hour:"2-digit", minute:"2-digit", second:"2-digit", hour12:false});
    const tp = timeFmt.formatToParts(now);
    const h = tp.find(p=>p.type==="hour").value;
    const mi = tp.find(p=>p.type==="minute").value;
    const se = tp.find(p=>p.type==="second").value;
    const timeStr = `${fa(h)}:${fa(mi)}:${fa(se)}`;
    const timeEl = document.getElementById("topbarClock");
    if(timeEl) timeEl.textContent = timeStr;
    const dhTimeEl = document.getElementById("dashHeroClock");
    if(dhTimeEl) dhTimeEl.textContent = timeStr;

    const dateFmt = new Intl.DateTimeFormat("fa-IR-u-ca-persian-nu-latn", {year:"numeric", month:"2-digit", day:"2-digit"});
    const dp = dateFmt.formatToParts(now);
    const y = dp.find(p=>p.type==="year").value;
    const m = dp.find(p=>p.type==="month").value;
    const d = dp.find(p=>p.type==="day").value;
    const dateStr = `${fa(d)} ${JALALI_MONTH_NAMES[parseInt(m,10)-1]} ${fa(y)}`;
    /* نوارِ بالا روزِ هفته را هم می‌گوید («پنجشنبه ۲ مهر») — همان چیزی
       که کارتابلِ فنی نشان می‌دهد. داشبورد تاریخِ کاملِ خودش را دارد. */
    const dateEl = document.getElementById("topbarDate");
    if(dateEl){
      try{
        dateEl.textContent = new Intl.DateTimeFormat("fa-IR-u-ca-persian",
          { weekday:"short", day:"numeric", month:"long" }).format(now);
      }catch(e){ dateEl.textContent = dateStr; }
    }
  }catch(e){ /* clock is decorative — fail silently */ }
}
setInterval(updateLiveClock, 1000);
updateLiveClock();

/* ---------- Reminder system for checklist tasks ---------- */
function openReminderSetter(kind, idx){
  const list = kind==="day" ? state.days : state.tasks;
  const item = list[idx];
  if(!item) return;
  const label = kind==="day" ? (item.main || "(بدون عنوان)") : (item.task || "(بدون عنوان)");
  const overlay = document.getElementById("reminderModalOverlay");
  const body = document.getElementById("reminderModalBody");
  const today = getTodayJalaliStr().split("/");
  const y = item.reminder ? item.reminder.y : today[0];
  const m = item.reminder ? item.reminder.m : today[1];
  const d = item.reminder ? item.reminder.d : today[2];
  const time = item.reminder ? item.reminder.time : "09:00";
  body.innerHTML = `
    <div class="rm-task-label">${kind==="day"?"وظیفه‌ی روزانه":"وظیفه"}: <b>${escapeHtml(label)}</b></div>
    <div class="rm-field-row">
      <input type="number" id="remYear" value="${parseInt(y)}" placeholder="سال">
      <input type="number" id="remMonth" value="${parseInt(m)}" min="1" max="12" placeholder="ماه">
      <input type="number" id="remDay" value="${parseInt(d)}" min="1" max="31" placeholder="روز">
    </div>
    <input type="time" id="remTime" value="${time}" class="rm-time-input">
    <div class="rm-actions">
      <button class="btn btn-brass btn-sm" id="saveReminderBtn">ذخیره یادآوری</button>
      ${item.reminder? `<button class="btn btn-ghost btn-sm" id="clearReminderBtn">حذف یادآوری</button>`:""}
    </div>
  `;
  overlay.classList.add("open");
  document.getElementById("saveReminderBtn").onclick = ()=>{
    const ry = parseInt(document.getElementById("remYear").value);
    const rm = parseInt(document.getElementById("remMonth").value);
    const rd = parseInt(document.getElementById("remDay").value);
    const rt = document.getElementById("remTime").value;
    if(!ry || !rm || !rd || !rt){ alert("تاریخ و ساعت را کامل وارد کنید."); return; }
    const [gy,gm,gd] = jalaliToGregorian(ry,rm,rd);
    const [hh,mm] = rt.split(":").map(Number);
    const ts = new Date(gy, gm-1, gd, hh, mm, 0).getTime();
    list[idx].reminder = { y:ry, m:rm, d:rd, time:rt, ts, fired:false };
    scheduleSave();
    if(kind==="day") renderDaily(); else renderChecklist();
    overlay.classList.remove("open");
  };
  const clearBtn = document.getElementById("clearReminderBtn");
  if(clearBtn) clearBtn.onclick = ()=>{
    delete list[idx].reminder;
    scheduleSave();
    if(kind==="day") renderDaily(); else renderChecklist();
    overlay.classList.remove("open");
  };
}
function closeReminderSetter(){
  const overlay = document.getElementById("reminderModalOverlay");
  if(overlay) overlay.classList.remove("open");
}

function playDing(){
  try{
    const ctx = new (window.AudioContext||window.webkitAudioContext)();
    const now = ctx.currentTime;
    [0, 0.16].forEach((offset, i)=>{
      const o = ctx.createOscillator();
      const g = ctx.createGain();
      o.type = "sine";
      o.frequency.setValueAtTime(i===0?988:1318, now+offset);
      g.gain.setValueAtTime(0.0001, now+offset);
      g.gain.exponentialRampToValueAtTime(0.22, now+offset+0.02);
      g.gain.exponentialRampToValueAtTime(0.0001, now+offset+0.5);
      o.connect(g); g.connect(ctx.destination);
      o.start(now+offset); o.stop(now+offset+0.55);
    });
  }catch(e){ /* audio not available — fail silently */ }
}

let reminderQueue = [];
let reminderShowing = false;
function showReminderPopup(item, kind){
  reminderQueue.push({item, kind});
  if(!reminderShowing) processReminderQueue();
}
function processReminderQueue(){
  if(reminderQueue.length===0){ reminderShowing=false; return; }
  reminderShowing = true;
  const {item, kind} = reminderQueue.shift();
  playDing();
  const overlay = document.getElementById("reminderPopupOverlay");
  const body = document.getElementById("reminderPopupBody");
  const title = kind==="day" ? (item.main||"وظیفه‌ی روزانه") : (item.task||"وظیفه");
  body.innerHTML = `
    <div class="reminder-pop-title">${escapeHtml(title)}</div>
    ${kind==="day" && item.meet? `<div class="reminder-pop-meta"><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> ${escapeHtml(item.meet)}</div>`:""}
    ${kind==="day" && item.company? `<div class="reminder-pop-meta"><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> ${escapeHtml(item.company)}</div>`:""}
    ${kind==="task" && item.category? `<div class="reminder-pop-meta"><svg class="st-ic ic-folder" aria-hidden="true"><use href="#i-folder"></use></svg> ${escapeHtml(item.category)}</div>`:""}
    ${kind==="task" && item.owner? `<div class="reminder-pop-meta"><svg class="st-ic ic-user" aria-hidden="true"><use href="#i-user"></use></svg> ${escapeHtml(item.owner)}</div>`:""}
    <div class="reminder-pop-meta"><svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg> زمان یادآوری: ${fa(item.reminder.d)}/${fa(item.reminder.m)}/${fa(item.reminder.y)} — ${escapeHtml(item.reminder.time)}</div>
  `;
  overlay.classList.add("open");
}
function getAllRemindableListsLive(){
  const taskLists = [];
  const dayLists = [];
  Object.keys(state.monthsData||{}).forEach(key=>{
    if(key===state.currentMonthKey) return;
    taskLists.push(state.monthsData[key].tasks || []);
    dayLists.push(state.monthsData[key].days || []);
  });
  if(state.currentMonthKey){ taskLists.push(state.tasks || []); dayLists.push(state.days || []); }
  return { taskLists, dayLists };
}
function checkReminders(){
  if(!state) return;
  const now = Date.now();
  let anyFired = false;
  const { taskLists, dayLists } = getAllRemindableListsLive();
  taskLists.forEach(tasks=>{
    (tasks||[]).forEach(t=>{
      if(t.reminder && !t.reminder.fired && t.reminder.ts<=now){
        t.reminder.fired = true;
        anyFired = true;
        showReminderPopup(t, "task");
      }
    });
  });
  dayLists.forEach(days=>{
    (days||[]).forEach(d=>{
      if(d.reminder && !d.reminder.fired && d.reminder.ts<=now){
        d.reminder.fired = true;
        anyFired = true;
        showReminderPopup(d, "day");
      }
    });
  });
  if(anyFired) scheduleSave();
}
function setupReminders(){
  const closeBtn = document.getElementById("reminderModalClose");
  if(closeBtn) closeBtn.addEventListener("click", closeReminderSetter);
  const overlay = document.getElementById("reminderModalOverlay");
  if(overlay) overlay.addEventListener("click", (e)=>{ if(e.target===overlay) closeReminderSetter(); });

  const popupClose = document.getElementById("reminderPopupClose");
  const popupOverlay = document.getElementById("reminderPopupOverlay");
  const dismissPopup = ()=>{
    popupOverlay.classList.remove("open");
    setTimeout(processReminderQueue, 300);
  };
  if(popupClose) popupClose.addEventListener("click", dismissPopup);
  if(popupOverlay) popupOverlay.addEventListener("click", (e)=>{ if(e.target===popupOverlay) dismissPopup(); });

  setInterval(checkReminders, 15000);
  setTimeout(checkReminders, 2000);
}

let dirHandle = null;
let saveHintTimer = null;
function flashSaveHint(text){
  const hint = document.getElementById("saveHint");
  if(!hint) return;
  hint.textContent = text;
  clearTimeout(saveHintTimer);
  saveHintTimer = setTimeout(()=>{ hint.textContent = ""; }, 3000);
}
{{PART:fadigits}}
{{PART:plural}}
{{PART:idb}}
function fsaSupported(){ return typeof window.showDirectoryPicker === "function"; }

async function readStateFromFolder(){
  if(!dirHandle) return;
  try{
    const fh = await dirHandle.getFileHandle(FILE_NAME, {create:false});
    const file = await fh.getFile();
    const text = await file.text();
    const parsed = JSON.parse(text);
    state = Object.assign(deepClone(DEFAULT_STATE), parsed);
    if(!state.tasks) state.tasks = [];
    if(!state.days || !Array.isArray(state.days) || !state.days.length) state.days = deepClone(DEFAULT_STATE.days);
    ensureMonthsMigration();
    localStorage.setItem(STORE_KEY, JSON.stringify(state));
    renderMonthSelector();
    renderChecklistAndDaily();
  }catch(e){
    // no existing JSON file in this folder yet — keep current state, it will be created on next save
  }
}
async function tryReconnectFolder(){
  /* ادمین این بخش را بسته: نه وصل می‌شویم، نه سراغِ پوشه‌ای که
     قبلاً وصل بوده می‌رویم. */
  if(featClosed("folder")) return;
  if(!fsaSupported()){
    updateFolderStatus("💡 اتصال به پوشه فقط در Chrome/Edge پشتیبانی می‌شود.");
    const btn = document.getElementById("connectFolderBtn");
    if(btn){ btn.disabled = true; btn.style.opacity = .5; btn.textContent = "🗂️ نامعتبر در این مرورگر"; }
    return;
  }
  const handle = await idbGet("dir");
  if(!handle){
    updateFolderStatus("داده‌ها فقط روی حافظه‌ی این مرورگر ذخیره می‌شود.");
    return;
  }
  try{
    const perm = await handle.queryPermission({mode:"readwrite"});
    if(perm === "granted"){
      dirHandle = handle;
      updateFolderStatus("🗂️ متصل به پوشه: «"+handle.name+"»");
      await readStateFromFolder();
      await loadDatabase();
    } else {
      updateFolderStatus("🗂️ قبلاً به پوشه «"+handle.name+"» وصل بودید — برای ادامه، دوباره روی «اتصال به پوشه» بزنید.");
    }
  }catch(e){
    updateFolderStatus("داده‌ها فقط روی حافظه‌ی این مرورگر ذخیره می‌شود.");
  }
}
async function connectFolder(){
  /* ادمین این بخش را بسته: نه وصل می‌شویم، نه سراغِ پوشه‌ای که
     قبلاً وصل بوده می‌رویم. */
  if(featClosed("folder")) return;
  if(!fsaSupported()){
    alert("اتصال به پوشه فقط در مرورگرهای Chrome یا Edge (نسخه‌ی دسکتاپ) پشتیبانی می‌شود.");
    return;
  }
  try{
    const handle = await window.showDirectoryPicker({ mode:"readwrite" });
    dirHandle = handle;
    await idbSet("dir", handle);
    updateFolderStatus("🗂️ متصل به پوشه: «"+handle.name+"»");
    await readStateFromFolder();
    await loadDatabase();
  }catch(e){
    // user cancelled the picker
  }
}

/* ---------- Single database workbook ---------- */
const DB_FILE_NAME = window.KARTABL_FILEXLSX;
const DB_CACHE_KEY = window.KARTABL_DBCACHE;
let dbWorkbook = null;
let dbFileName = null;

let partiesData = [];
let invoicesData = [];
let payablesData = [];
let payableNotesData = [];
let receivableNotesData = [];
let expensesData = [];
let bankData = [];
let budgetData = [];

let editMode = { invoices:false, payables:false, payablenotes:false, receivablenotes:false, expenses:false, bank:false, budget:false, parties:false };

function buildEmptyDatabaseWorkbook(){
  const wb = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["نام","نوع","تلفن","مسئول تماس","یادداشت","واردکننده"]]), "طرف‌حساب‌ها");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["شماره فاکتور","مشتری","تاریخ","سررسید","مبلغ کل","پرداخت‌شده","وضعیت","واردکننده"]]), "اسناد دریافتنی از مشتری");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["ذینفع/تامین‌کننده","پروژه","تاریخ سررسید","موضوع","مبلغ","واردکننده"]]), "بدهی و پرداخت");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["شماره چک","تاریخ سررسید چک","مبلغ","ذینفع","موضوع","واردکننده"]]), "اسناد پرداختنی نزد دیگران");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["شماره چک","تاریخ سررسید چک","مبلغ","خریدار","موضوع","واردکننده"]]), "اسناد دریافتنی شرکت");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["تاریخ","نوع","دسته‌بندی","شرح","مبلغ","روش پرداخت","واردکننده"]]), "منابع و مصارف");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["نام حساب","بانک","شماره حساب","موجودی","یادداشت","واردکننده"]]), "حساب‌های بانکی");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["دوره","دسته‌بندی","بودجه","هزینه‌ی واقعی","واردکننده"]]), "بودجه‌بندی");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["ماه","دسته‌بندی","وظیفه","مسئول","مهلت","وضعیت","اولویت","یادداشت"]]), "چک‌لیست ماهانه");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["ماه","روز","تاریخ ثبت","وظایف اصلی","توضیحات","طرف‌حساب","وضعیت"]]), "برنامه روزانه");
  /* بخش شخصی فقط به شکل رمزشده نوشته می‌شود؛ بدون این برگه،
     savePersonalSheet جایی برای نوشتن ندارد. */
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["EncryptedBlob"]]), "PersonalVault");
  return wb;
}
/* کتابخانهٔ اکسل تنبل بار می‌شود؛ تا نیامده XLSX وجود ندارد. این
   توابع درست وسطِ افزودن و ویرایشِ ردیف صدا زده می‌شوند، پس شکستنشان
   یعنی خطِ بعدی — رسمِ دوبارهٔ جدول — اجرا نمی‌شود و ردیفِ تازه تا
   جابه‌جا شدنِ کاربر بینِ بخش‌ها روی صفحه نمی‌آید. */
let xlsxWarming = false;
function wbReady(){
  if(xlsxReady()) return true;
  if(!xlsxWarming){
    xlsxWarming = true;
    Promise.resolve(ensureXlsxLib()).then(ok=>{
      xlsxWarming = false;
      if(ok) rebuildAllSheets();
    }).catch(()=>{ xlsxWarming = false; });
  }
  return false;
}
function rebuildAllSheets(){
  [savePartiesSheet, saveInvoicesSheet, savePayablesSheet, savePayableNotesSheet,
   saveReceivableNotesSheet, saveExpensesSheet, saveBankSheet, saveBudgetSheet,
   saveTasksSheet, saveDaysSheet]
    .forEach(f=>{ try{ if(typeof f === "function") f(); }catch(e){ console.error(e); } });
}
function ensureDbWorkbook(){
  if(!wbReady()) return null;
  if(!dbWorkbook) dbWorkbook = buildEmptyDatabaseWorkbook();
  return dbWorkbook;
}
function sheetToMatrix(wb, name){
  const ws = wb.Sheets[name];
  if(!ws) return null;
  return XLSX.utils.sheet_to_json(ws, {header:1, raw:true, defval:null});
}

async function findDbFileHandle(){
  if(!dirHandle) return null;
  try{
    return await dirHandle.getFileHandle(DB_FILE_NAME, {create:false});
  }catch(e){ /* fall through */ }
  for await (const [name, handle] of dirHandle.entries()){
    if(handle.kind === "file" && /\.xlsx$/i.test(name) && /مالی|finance/i.test(name)) return handle;
  }
  return null;
}

function updateAllSyncStatus(text){
  ["invoicesSyncStatus","payablesSyncStatus","expensesSyncStatus","bankSyncStatus","budgetSyncStatus","partiesSyncStatus"].forEach(id=>{
    const el = document.getElementById(id);
    if(el) el.textContent = text;
  });
}

/* خواندنِ یک‌بارهٔ فایل، بی‌آنکه به پوشه‌ای وصل باشیم.
   پیش از این دکمه شما را می‌برد سراغِ «اتصال به پوشه»، یعنی برای یک بار
   خواندنِ فایل هم باید یک پوشه را همیشه در اختیار صفحه می‌گذاشتید.
   حالا فایل را می‌گیرد، می‌خواند، داخل کارتابل می‌نشاند و رهایش می‌کند —
   داده روی سرور است، نه در آن فایل. */
async function importDatabaseFromFile(){
  if(xlsxOff()) return;
  const file = await pickFile(".xlsx,.xls");
  if(!file) return;
  updateAllSyncStatus("در حال خواندن فایل...");
  const wb = await readWorkbook(file);
  if(!wb){ updateAllSyncStatus(""); return; }
  try{
    dbWorkbook = wb;
    dbFileName = file.name;
    /* برگه‌ای که در فایل نیست یعنی «دربارهٔ این بخش حرفی ندارم»، نه
       «این بخش را خالی کن». پیش از این هر خواندنی همهٔ بخش‌ها را
       جایگزین می‌کرد و فایلی که فقط یک برگه داشت، بقیه را صفر می‌کرد. */
    for(const k in LAST_READ) delete LAST_READ[k];
    const got = [], empty = [];
    const take = (label, key, parse, set)=>{
      const rows = parse(wb) || [];
      const r = LAST_READ[key];
      if(rows.length){
        set(rows);
        got.push(label + ": " + fa(rows.length) + " ردیف" +
          (r && r.sheet ? " از برگهٔ «" + r.sheet + "»" : "") +
          (r && r.extras && r.extras.length ? " + " + fa(r.extras.length) + " ستونِ اضافه" : ""));
      } else empty.push(label);
    };
    take("طرف‌حساب‌ها", "parties", parsePartiesSheet, v=> partiesData = v);
    take("اسناد دریافتنی از مشتری", "invoices", parseInvoicesSheet, v=> invoicesData = v);
    take("بدهی و پرداخت", "payables", parsePayablesSheet, v=> payablesData = v);
    take("اسناد پرداختنی", "payableNotes", parsePayableNotesSheet, v=> payableNotesData = v);
    take("اسناد دریافتنی شرکت", "receivableNotes", parseReceivableNotesSheet, v=> receivableNotesData = v);
    take("منابع و مصارف", "expenses", parseExpensesSheet, v=> expensesData = v);
    take("حساب‌های بانکی", "bank", parseBankSheet, v=> bankData = v);
    take("بودجه‌بندی", "budget", parseBudgetSheet, v=> budgetData = v);
    /* بخشِ رمزدار عمداً از فایل خوانده نمی‌شود: کلیدش دستِ خودِ کاربر
       است و اگر این‌جا جایگزین شود، آن‌چه باز کرده بود قفل می‌ماند. */
    persistCache();
    scheduleSave();
    renderEverything();
    if(!got.length){
      const sheets = (wb.SheetNames||[]).join("، ") || "—";
      updateAllSyncStatus("⚠️ از «" + file.name + "» هیچ ردیفی خوانده نشد. " +
        "برگه‌های فایل: " + sheets + ". سطرِ اولِ هر برگه باید نامِ ستون‌ها باشد " +
        "(مثلاً «مبلغ»، «سررسید»، «مشتری»).");
    } else {
      updateAllSyncStatus("✓ از «" + file.name + "» خوانده شد — " + got.join(" · ") +
        (empty.length ? " · چیزی برای این بخش‌ها نبود و دست‌نخورده ماندند: " + empty.join("، ") : ""));
    }
  }catch(e){
    console.error(e);
    updateAllSyncStatus("⚠️ فایل خوانده شد ولی ساختارش با کارتابل نمی‌خواند.");
  }
}

async function loadDatabase(){
  /* بی‌پوشه هم باید بشود خواند — همان خواندنِ یک‌باره. */
  if(!dirHandle) return importDatabaseFromFile();
  updateAllSyncStatus("در حال بارگذاری...");
  const ok = await ensureXlsxLib();
  if(!ok){
    updateAllSyncStatus("⚠️ کتابخانه‌ی خواندن اکسل بارگذاری نشد (اینترنت را بررسی کنید).");
    return;
  }
  try{
    let fileHandle = await findDbFileHandle();
    if(!fileHandle){
      dbWorkbook = buildEmptyDatabaseWorkbook();
      dbFileName = DB_FILE_NAME;
      partiesData = []; invoicesData = []; payablesData = []; payableNotesData = []; receivableNotesData = []; expensesData = []; bankData = []; budgetData = [];
      persistCache();
      await writeDbNow();
      renderEverything();
      updateAllSyncStatus("✓ فایل دیتابیس جدید «"+DB_FILE_NAME+"» ساخته شد.");
      return;
    }
    const file = await fileHandle.getFile();
    const buf = await file.arrayBuffer();
    dbWorkbook = XLSX.read(buf, {type:"array", raw:true, cellDates:false});
    dbFileName = file.name;

    partiesData = parsePartiesSheet(dbWorkbook);
    invoicesData = parseInvoicesSheet(dbWorkbook);
    payablesData = parsePayablesSheet(dbWorkbook);
    payableNotesData = parsePayableNotesSheet(dbWorkbook);
    receivableNotesData = parseReceivableNotesSheet(dbWorkbook);
    expensesData = parseExpensesSheet(dbWorkbook);
    bankData = parseBankSheet(dbWorkbook);
    budgetData = parseBudgetSheet(dbWorkbook);

    persistCache();
    renderEverything();
    updateAllSyncStatus("✓ همگام با «"+dbFileName+"» — "+new Date().toLocaleString("fa-IR"));
  }catch(e){
    console.error(e);
    updateAllSyncStatus("⚠️ خطا در خواندن فایل دیتابیس.");
  }
}

/* نوشتنِ محلی از فرستادن به سرور جدا شد، مثل کارتابل فنی: مسیرِ
   پشتیبانِ آفلاین فقط نوشتنِ محلی می‌خواهد و نباید از راهی برود که
   کارش رساندن به سرور است. */
function persistCacheLocal(){
  try{
    /* یک جا برای فهرستِ جدول‌ها: پیش از این، این تابع فهرستِ خودش را
       داشت و دو جدولِ «اسناد پرداختنی» و «اسناد دریافتنی» در آن نبود،
       پس هر بار که صفحه بسته می‌شد ردیف‌هایشان از بین می‌رفت. حالا
       همان dbSnapshot که برای همگام‌سازی با سرور به کار می‌رود اینجا
       هم به کار می‌رود تا دیگر دو فهرست از هم جدا نشوند. */
    const snap = dbSnapshot();
    snap.fileName = dbFileName;
    localStorage.setItem(DB_CACHE_KEY, JSON.stringify(snap));
  }catch(e){ /* non-fatal */ }
}
function persistCache(){
  try{ Cloud.push(); }catch(e){ /* هنوز بالا نیامده */ }
  persistCacheLocal();
}
function loadCachedDatabase(){
  const seed = bkSeed();
  if(seed && seed.db){
    applyDbSnapshot(seed.db);
    bkSeedDone();
    try{ persistCacheLocal(); }catch(e){}
    return;
  }
  try{
    const raw = localStorage.getItem(DB_CACHE_KEY);
    if(!raw) return;
    const c = JSON.parse(raw);
    applyDbSnapshot(c);
    dbFileName = c.fileName || null;
  }catch(e){ /* ignore corrupt cache */ }
}

let dbWriteTimer = null;
function scheduleDbWrite(){
  persistCache();
  flashSaveHint("در حال ذخیره روی اکسل...");
  clearTimeout(dbWriteTimer);
  dbWriteTimer = setTimeout(writeDbNow, 500);
}
async function writeDbNow(){
  if(!dirHandle || !dbWorkbook) return;
  const ok = await ensureXlsxLib();
  if(!ok) return;
  try{
    const buf = XLSX.write(dbWorkbook, {type:"array", bookType:"xlsx"});
    const targetName = dbFileName || DB_FILE_NAME;
    const fh = await dirHandle.getFileHandle(targetName, {create:true});
    const writable = await fh.createWritable();
    await writable.write(buf);
    await writable.close();
    updateAllSyncStatus("✓ ذخیره شد در «"+targetName+"» — "+new Date().toLocaleString("fa-IR"));
    flashSaveHint("✓ ذخیره شد");
  }catch(e){
    console.error(e);
    updateAllSyncStatus("⚠️ ذخیره در اکسل ناموفق بود.");
  }
}
/* ---------------- Multi-select filter dropdown widget ---------------- */
let msfPanelEl = null;
function ensureMsfPanel(){
  if(msfPanelEl) return msfPanelEl;
  msfPanelEl = document.createElement("div");
  msfPanelEl.className = "msf-panel";
  document.body.appendChild(msfPanelEl);
  document.addEventListener("click", (e)=>{
    if(msfPanelEl.classList.contains("open") && !msfPanelEl.contains(e.target) && !e.target.closest(".msf-btn")){
      closeMsfPanel();
    }
  });
  return msfPanelEl;
}
function closeMsfPanel(){
  if(!msfPanelEl) return;
  msfPanelEl.classList.remove("open");
  document.querySelectorAll(".msf-btn.open").forEach(b=>b.classList.remove("open"));
}
{{PART:multifilter}}
/* ---------------- Chart drill-down modal ---------------- */
function openChartModal(title, icon, items, renderItem){
  const overlay = document.getElementById("chartModalOverlay");
  const titleEl = document.getElementById("chartModalTitle");
  const bodyEl = document.getElementById("chartModalBody");
  titleEl.innerHTML = `<span>${icon||""}</span> ${escapeHtml(title)} <span class="cm-count">${fa(items.length)}</span>`;
  bodyEl.innerHTML = items.length
    ? items.map(renderItem).join("")
    : `<div class="cm-empty">موردی برای نمایش نیست.</div>`;
  overlay.classList.add("open");
}
function closeChartModal(){
  const overlay = document.getElementById("chartModalOverlay");
  if(overlay) overlay.classList.remove("open");
}
function setupChartModal(){
  const overlay = document.getElementById("chartModalOverlay");
  const closeBtn = document.getElementById("chartModalClose");
  if(closeBtn) closeBtn.addEventListener("click", closeChartModal);
  if(overlay) overlay.addEventListener("click", (e)=>{ if(e.target===overlay) closeChartModal(); });
  document.addEventListener("keydown", (e)=>{ if(e.key==="Escape") closeChartModal(); });
}
function chartHoverCursor(evt, elements){
  if(evt.native && evt.native.target) evt.native.target.style.cursor = elements.length ? "pointer" : "default";
}
function renderInvoiceModalItem(inv){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(inv.invoiceNo)} — ${escapeHtml(inv.customer)}</div>
    <div class="cm-item-meta">
      <span><svg class="st-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> ${formatMoney(inv.amount)} تومان</span>
      <span><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg> پرداخت‌شده: ${formatMoney(inv.paid)}</span>
      ${inv.dueDate? `<span>📅 سررسید: ${escapeHtml(inv.dueDate)}</span>`:""}
    </div>
  </div>`;
}
function renderPayableModalItem(p){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(p.beneficiary)}${p.subject? " — "+escapeHtml(p.subject):""}</div>
    <div class="cm-item-meta">
      <span><svg class="st-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> ${formatMoney(p.amount)} تومان</span>
      ${p.project? `<span><svg class="st-ic ic-folder" aria-hidden="true"><use href="#i-folder"></use></svg> پروژه: ${escapeHtml(p.project)}</span>`:""}
      ${p.dueDate? `<span>📅 سررسید: ${escapeHtml(p.dueDate)}</span>`:""}
    </div>
  </div>`;
}
function renderExpenseModalItem(e){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(e.description||"(بدون شرح)")}</div>
    <div class="cm-item-meta">
      <span><svg class="st-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> ${formatMoney(e.amount)} تومان</span>
      ${e.date? `<span>📅 ${escapeHtml(e.date)}</span>`:""}
      ${e.paymentMethod? `<span><svg class="st-ic ic-card" aria-hidden="true"><use href="#i-card"></use></svg> ${escapeHtml(e.paymentMethod)}</span>`:""}
    </div>
  </div>`;
}
function renderDebtorModalItem(d){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(d.customer)}</div>
    <div class="cm-item-meta"><span><svg class="st-ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> مانده: ${formatMoney(d.remaining)} تومان</span></div>
  </div>`;
}
function renderTaskModalItem(t){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(t.task||"(بدون عنوان)")}</div>
    <div class="cm-item-meta">
      ${t.category? `<span><svg class="st-ic ic-folder" aria-hidden="true"><use href="#i-folder"></use></svg> ${escapeHtml(t.category)}</span>`:""}
      ${t.owner? `<span><svg class="st-ic ic-user" aria-hidden="true"><use href="#i-user"></use></svg> ${escapeHtml(t.owner)}</span>`:""}
      ${t.deadline!=null && t.deadline!==""? `<span>📅 روز ${fa(t.deadline)}</span>`:""}
      ${t.priority? `<span>🚦 ${escapeHtml(t.priority)}</span>`:""}
    </div>
  </div>`;
}
function renderDayModalItem(d){
  return `<div class="cm-item">
    <div class="cm-item-title">${d.main? escapeHtml(d.main) : "(بدون عنوان)"}</div>
    <div class="cm-item-meta">
      ${d.meet? `<span><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> ${escapeHtml(d.meet)}</span>`:""}
      ${d.company? `<span><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> ${escapeHtml(d.company)}</span>`:""}
      ${d.createdDate? `<span>📅 ${escapeHtml(d.createdDate)}</span>`:""}
    </div>
  </div>`;
}
/* ================= Parties ================= */
/* گزارشِ آخرین خواندن، تا پیامِ پایان راست بگوید. */
const LAST_READ = {};

/* ---------- نامِ ستون‌ها در فایلِ اکسل ----------
   هر ستون چند نام دارد: آنچه خودِ کارتابل می‌نویسد، و آنچه مردم در
   فایل‌هایشان می‌گذارند. مقایسه بی‌فاصله و بی‌نیم‌فاصله است. */
const XS_PARTIES = [
  { k:'name',    as:['نام','نام طرف‌حساب','طرف حساب','شرکت','نام شرکت','Name','Party'] },
  { k:'type',    as:['نوع','نوع طرف‌حساب','Type'] },
  { k:'phone',   as:['تلفن','شماره تماس','موبایل','Phone'] },
  { k:'contact', as:['رابط','نام رابط','تماس با','Contact'] },
  { k:'note',    as:['یادداشت','توضیحات','شرح','Note'] },
  { k:'enteredBy', as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];
const XS_INVOICES = [
  { k:'invoiceNo', as:['شماره فاکتور','شماره سند','شماره','Invoice','InvoiceNo'] },
  { k:'customer',  as:['مشتری','نام مشتری','طرف حساب','خریدار','Customer'] },
  { k:'date',      as:['تاریخ','تاریخ صدور','Date'] },
  { k:'dueDate',   as:['سررسید','تاریخ سررسید','مهلت','DueDate'] },
  { k:'amount',    as:['مبلغ','مبلغ کل','جمع','Amount'] },
  { k:'paid',      as:['پرداخت‌شده','پرداختی','وصول‌شده','Paid'] },
  { k:'status',    as:['وضعیت','Status'] },
  { k:'enteredBy', as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];
const XS_PAYABLES = [
  { k:'beneficiary', as:['ذی‌نفع','دریافت‌کننده','طرف حساب','Beneficiary'] },
  { k:'project',     as:['پروژه','موضوع پروژه','Project'] },
  { k:'dueDate',     as:['سررسید','تاریخ','مهلت','DueDate'] },
  { k:'subject',     as:['شرح','موضوع','بابت','Subject'] },
  { k:'amount',      as:['مبلغ','Amount'] },
  { k:'enteredBy',   as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];
const XS_PNOTES = [
  { k:'checkNo',     as:['شماره چک','شماره سند','شماره','CheckNo'] },
  { k:'dueDate',     as:['سررسید','تاریخ سررسید','تاریخ','DueDate'] },
  { k:'amount',      as:['مبلغ','Amount'] },
  { k:'beneficiary', as:['ذی‌نفع','در وجه','دریافت‌کننده','Beneficiary'] },
  { k:'subject',     as:['شرح','بابت','موضوع','Subject'] },
  { k:'enteredBy',   as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];
const XS_RNOTES = [
  { k:'checkNo',   as:['شماره چک','شماره سند','شماره','CheckNo'] },
  { k:'dueDate',   as:['سررسید','تاریخ سررسید','تاریخ','DueDate'] },
  { k:'amount',    as:['مبلغ','Amount'] },
  { k:'buyer',     as:['خریدار','پرداخت‌کننده','طرف حساب','Buyer'] },
  { k:'subject',   as:['شرح','بابت','موضوع','Subject'] },
  { k:'enteredBy', as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];
const XS_EXPENSES = [
  { k:'date',          as:['تاریخ','Date'] },
  { k:'type',          as:['نوع','منبع یا مصرف','Type'] },
  { k:'category',      as:['دسته','دسته‌بندی','Category'] },
  { k:'description',   as:['شرح','توضیحات','موضوع','Description'] },
  { k:'amount',        as:['مبلغ','Amount'] },
  { k:'paymentMethod', as:['روش پرداخت','نحوه پرداخت','Method'] },
  { k:'enteredBy',     as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];
const XS_BANK = [
  { k:'accountName',   as:['نام حساب','عنوان حساب','AccountName'] },
  { k:'bank',          as:['بانک','نام بانک','Bank'] },
  { k:'accountNumber', as:['شماره حساب','شبا','Account','AccountNumber'] },
  { k:'balance',       as:['موجودی','مانده','Balance'] },
  { k:'note',          as:['یادداشت','توضیحات','Note'] },
  { k:'enteredBy',     as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];
const XS_BUDGET = [
  { k:'period',       as:['دوره','ماه','Period'] },
  { k:'category',     as:['دسته','دسته‌بندی','سرفصل','Category'] },
  { k:'budgetAmount', as:['بودجه','مبلغ بودجه','پیش‌بینی','Budget'] },
  { k:'actualAmount', as:['عملکرد','واقعی','هزینه واقعی','Actual'] },
  { k:'enteredBy',    as:['وارد کننده','ثبت‌کننده','EnteredBy'] }
];

function parsePartiesSheet(wb){
  const r = XMap.read(wb, "طرف‌حساب‌ها", XS_PARTIES);
  LAST_READ.parties = r;
  return r.rows.filter(x=> String(x.name||"").trim()).map(x=>({
    name:x.name, type:x.type||"", phone:x.phone||"", contact:x.contact||"",
    note:x.note||"", enteredBy:x.enteredBy||"", _x:x._x }));
}
function partiesToAOA(){
  const header = ["نام","نوع","تلفن","مسئول تماس","یادداشت","واردکننده"];
  const rows = partiesData.map(p=>[p.name||"", p.type||"", p.phone||"", p.contact||"", p.note||"", p.enteredBy||""]);
  return [header, ...rows];
}
function savePartiesSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["طرف‌حساب‌ها"] = XLSX.utils.aoa_to_sheet(partiesToAOA());
  scheduleDbWrite();
}
let partyFilters = {};
function applyPartyFilters(list){
  return list.filter(p=>{
    for(const key of Object.keys(partyFilters)){
      const filters = partyFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(p[key]==null?"":p[key]).toLowerCase();
      if(key==="type"){
        if(!filters.some(f=> f.toLowerCase()===val)) return false;
      } else {
        if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
      }
    }
    return true;
  });
}
function commitPartyCell(idx, field, value){
  if(!partiesData[idx]) return;
  partiesData[idx][field] = value;
  savePartiesSheet();
}
function addPartyRow(vals){
  partiesData.push({ name:vals.name, type:vals.type||PARTY_TYPES[0], phone:vals.phone||"", contact:vals.contact||"", note:"", enteredBy: vals.enteredBy||"" });
  savePartiesSheet();
  renderParties();
}
function renderParties(){
  const body = document.getElementById("partiesBody");
  if(!body) return;
  const typeSel = document.getElementById("msfPartyType");
  if(typeSel) renderMultiFilter(typeSel, partiesData.map(p=>p.type), partyFilters, "type", renderParties);

  const list = applyPartyFilters(partiesData);
  const editableTd = (value, idx, field)=>
    `<td class="editable-cell" contenteditable="${editMode.parties?'true':'false'}" data-idx="${idx}" data-field="${field}" style="opacity:${editMode.parties?'1':'0.85'}; cursor:${editMode.parties?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = list.map((p)=>{
    const idx = partiesData.indexOf(p);
    return `<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(p.name, idx, "name")}
      <td>
        <select data-idx="${idx}" class="party-type-select" ${editMode.parties?'':'disabled'}
                aria-label="نوعِ طرف‌حساب ${escapeHtml(p.name || ("ردیف " + fa(idx+1)))}">
          ${PARTY_TYPES.map(t=>`<option value="${t}" ${p.type===t?"selected":""}>${t}</option>`).join("")}
        </select>
      </td>
      ${editableTd(p.phone, idx, "phone")}
      ${editableTd(p.contact, idx, "contact")}
      ${editableTd(p.note, idx, "note")}
      ${editableTd(p.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-party="${idx}" ${editMode.parties?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newPartyName" placeholder="نام" style="width:100%;"></td>
      <td>
        <select id="newPartyType" aria-label="نوعِ طرفِ حساب" style="width:100%;">${PARTY_TYPES.map(t=>`<option value="${t}">${t}</option>`).join("")}</select>
      </td>
      <td><input type="text" id="newPartyPhone" placeholder="تلفن" style="width:100%;"></td>
      <td><input type="text" id="newPartyContact" placeholder="مسئول تماس" style="width:100%;"></td>
      <td></td>
      <td><input type="text" id="newPartyEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addPartyBtn">افزودن</button></td>
    </tr>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="8" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  /* ستونی که از فایل اکسل آمده و نمی‌شناختیمش، این‌جا به جدول
     می‌چسبد — به همان ترتیبی که ردیف‌ها کشیده شده‌اند. */
  XMap.paintExtras(body.closest("table"), bodyRows ? list : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitPartyCell(i, f, td.textContent.trim());
      reflowMoney(td, f, partiesData[i]);
    });
  });
  body.querySelectorAll(".party-type-select").forEach(sel=>{
    sel.addEventListener("change", ()=>{ commitPartyCell(parseInt(sel.getAttribute("data-idx")), "type", sel.value); });
  });
  body.querySelectorAll("[data-remove-party]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-party"));
      const nm = String((partiesData[i]||{}).name || "").trim();
      delRow(partiesData, i, nm ? `طرف‌حسابِ «${nm}»` : "این ردیف",
        ()=>{ savePartiesSheet(); renderParties(); });
    });
  });
  const addBtn = document.getElementById("addPartyBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const name = document.getElementById("newPartyName").value.trim();
    if(!name){ alert("نام را وارد کنید."); return; }
    addPartyRow({
      name, type: document.getElementById("newPartyType").value,
      phone: document.getElementById("newPartyPhone").value.trim(),
      contact: document.getElementById("newPartyContact").value.trim(),
      enteredBy: document.getElementById("newPartyEnteredBy").value.trim()
    });
  });
}
function setupParties(){
  document.getElementById("refreshPartiesBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".party-filter").forEach(el=>{
    el.addEventListener("input", ()=>{
      partyFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      renderParties();
    });
  });
  const toggle = document.getElementById("editToggleParties");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.parties = toggle.checked; renderParties(); });
}
/* ================= Invoices (مطالبات از مشتری) ================= */
function parseInvoicesSheet(wb){
  const r = XMap.read(wb, "اسناد دریافتنی از مشتری", XS_INVOICES);
  LAST_READ.invoices = r;
  return r.rows.filter(x=> String(x.invoiceNo||"").trim() || String(x.customer||"").trim()).map(x=>({
    invoiceNo:x.invoiceNo||"", customer:x.customer||"", date:x.date||"", dueDate:x.dueDate||"",
    amount: parseFloat(x.amount)||0, paid: parseFloat(x.paid)||0,
    status: x.status||INVOICE_STATUS[2], enteredBy:x.enteredBy||"", _x:x._x }));
}
function invoicesToAOA(){
  const header = ["شماره فاکتور","مشتری","تاریخ","سررسید","مبلغ کل","پرداخت‌شده","وضعیت","واردکننده"];
  const rows = invoicesData.map(i=>[i.invoiceNo||"", i.customer||"", i.date||"", i.dueDate||"", i.amount||0, i.paid||0, i.status||"", i.enteredBy||""]);
  return [header, ...rows];
}
function saveInvoicesSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["اسناد دریافتنی از مشتری"] = XLSX.utils.aoa_to_sheet(invoicesToAOA());
  scheduleDbWrite();
}
let invoiceFilters = {};
function applyInvoiceFilters(list){
  return list.filter(inv=>{
    for(const key of Object.keys(invoiceFilters)){
      const filters = invoiceFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(inv[key]==null?"":inv[key]).toLowerCase();
      if(key==="status"){
        if(!filters.some(f=> f.toLowerCase()===val)) return false;
      } else {
        if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
      }
    }
    return true;
  });
}
function commitInvoiceCell(idx, field, value){
  if(!invoicesData[idx]) return;
  if(field==="amount" || field==="paid") value = parseFloat(value)||0;
  invoicesData[idx][field] = value;
  saveInvoicesSheet();
}
function addInvoiceRow(vals){
  invoicesData.push({
    invoiceNo: vals.invoiceNo, customer: vals.customer, date: vals.date||fa(getTodayJalaliStr()),
    dueDate: vals.dueDate||"", amount: parseFloat(vals.amount)||0, paid: parseFloat(vals.paid)||0,
    status: vals.status||INVOICE_STATUS[2], enteredBy: vals.enteredBy||""
  });
  saveInvoicesSheet();
  renderInvoices();
}
function invoiceStatusBadgeClass(s){
  if(s==="پرداخت‌شده") return "done";
  if(s==="جزئی") return "doing";
  return "todo";
}
function renderInvoices(){
  const body = document.getElementById("invoicesBody");
  if(!body) return;
  const cardsWrap = document.getElementById("invoiceCards");
  const total = invoicesData.reduce((s,i)=>s+ (i.amount||0), 0);
  const outstanding = invoicesData.filter(i=>i.status!=="پرداخت‌شده").reduce((s,i)=>s+ Math.max(0,(i.amount||0)-(i.paid||0)), 0);
  const overdueCount = invoicesData.filter(i=> i.status==="معوق" || invoiceLate(i) > 0).length;
  if(cardsWrap) cardsWrap.innerHTML = `
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-receipt")}</span><span class="stat-lbl">تعداد فاکتورها</span></div><div class="stat-val">${fa(invoicesData.length)}</div></div>
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-bank")}</span><span class="stat-lbl">جمع کل فاکتورها</span></div><div class="stat-val">${formatMoney(total)}</div></div>
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-clock")}</span><span class="stat-lbl">مانده‌ی وصول‌نشده</span></div><div class="stat-val">${formatMoney(outstanding)}</div></div>
    <div class="stat ${(overdueCount) > 0 ? "is-alert" : "is-clear"}"><div class="stat-head"><span class="stat-ic">${statIcon((overdueCount) > 0 ? "i-flag" : "i-done")}</span><span class="stat-lbl">فاکتورهای معوق</span></div><div class="stat-val">${fa(overdueCount)}</div><div class="stat-sub">${(overdueCount) > 0 ? "نیاز به پیگیری" : "چیزی عقب نیفتاده"}</div></div>
  `;

  const statusSel = document.getElementById("msfInvoiceStatus");
  if(statusSel) renderMultiFilter(statusSel, invoicesData.map(i=>i.status), invoiceFilters, "status", renderInvoices);

  const list = applyInvoiceFilters(invoicesData);
  /* «late» تعدادِ روزهای گذشته از سررسید است؛ صفر یعنی نگذشته. */
  /* نشانه فقط رنگ و عنوانِ موشواره است، نه متنِ داخلِ خانه: این
     خانه contenteditable است و هر چیزی که تویش بگذاریم، موقعِ
     ویرایش جزوِ خودِ مقدار می‌شود. یک بار همین شد و آزمونِ
     «تاریخ در ردیفِ تازه نشست» گرفتش. */
  const editableTd = (value, idx, field, late)=>
    `<td class="editable-cell${late ? ' od-cell' : ''}" contenteditable="${editMode.invoices?'true':'false'}" data-idx="${idx}" data-field="${field}"${late ? ` title="${escapeHtml(odTitle(late))}"` : ''} style="opacity:${editMode.invoices?'1':'0.85'}; cursor:${editMode.invoices?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = list.map((inv)=>{
    const idx = invoicesData.indexOf(inv);
    return `<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(inv.invoiceNo, idx, "invoiceNo")}
      ${editableTd(inv.customer, idx, "customer")}
      ${editableTd(inv.date, idx, "date")}
      ${editableTd(inv.dueDate, idx, "dueDate", invoiceLate(inv))}
      ${editableTd(inv.amount, idx, "amount")}
      ${editableTd(inv.paid, idx, "paid")}
      <td>
        <select class="invoice-status-select" data-idx="${idx}" ${editMode.invoices?'':'disabled'}>
          ${INVOICE_STATUS.map(s=>`<option value="${s}" ${inv.status===s?"selected":""}>${s}</option>`).join("")}
        </select>
      </td>
      ${editableTd(inv.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-invoice="${idx}" ${editMode.invoices?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newInvoiceNo" placeholder="شماره" style="width:100%;"></td>
      <td><input type="text" id="newInvoiceCustomer" placeholder="مشتری" list="partyCustomerOptions" style="width:100%;"></td>
      <td><input type="text" id="newInvoiceDate" data-date placeholder="تاریخ" style="width:100%;"></td>
      <td><input type="text" id="newInvoiceDueDate" data-date placeholder="سررسید" style="width:100%;"></td>
      <td><input type="number" id="newInvoiceAmount" placeholder="مبلغ" style="width:100%;"></td>
      <td><input type="number" id="newInvoicePaid" placeholder="پرداخت‌شده" style="width:100%;"></td>
      <td>
        <select id="newInvoiceStatus" aria-label="وضعیتِ فاکتور" style="width:100%;">${INVOICE_STATUS.map(s=>`<option value="${s}">${s}</option>`).join("")}</select>
      </td>
      <td><input type="text" id="newInvoiceEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addInvoiceBtn">افزودن</button></td>
    </tr>
    <datalist id="partyCustomerOptions">${partiesData.filter(p=>p.type==="مشتری").map(p=>`<option value="${escapeHtml(p.name)}">`).join("")}</datalist>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="10" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? list : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitInvoiceCell(i, f, td.textContent.trim());
      reflowMoney(td, f, invoicesData[i]);
    });
  });
  body.querySelectorAll(".invoice-status-select").forEach(sel=>{
    sel.addEventListener("change", ()=>{ commitInvoiceCell(parseInt(sel.getAttribute("data-idx")), "status", sel.value); renderInvoices(); });
  });
  body.querySelectorAll("[data-remove-invoice]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-invoice"));
      const nm = String((invoicesData[i]||{}).invoiceNo || "").trim();
      delRow(invoicesData, i, nm ? `فاکتورِ «${nm}»` : "این ردیف",
        ()=>{ saveInvoicesSheet(); renderInvoices(); });
    });
  });
  const addBtn = document.getElementById("addInvoiceBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const invoiceNo = document.getElementById("newInvoiceNo").value.trim();
    const customer = document.getElementById("newInvoiceCustomer").value.trim();
    if(!invoiceNo || !customer){ alert("شماره فاکتور و نام مشتری را وارد کنید."); return; }
    addInvoiceRow({
      invoiceNo, customer,
      date: document.getElementById("newInvoiceDate").value.trim(),
      dueDate: document.getElementById("newInvoiceDueDate").value.trim(),
      amount: document.getElementById("newInvoiceAmount").value,
      paid: document.getElementById("newInvoicePaid").value,
      status: document.getElementById("newInvoiceStatus").value,
      enteredBy: document.getElementById("newInvoiceEnteredBy").value.trim()
    });
  });
}
function setupInvoices(){
  document.getElementById("refreshInvoicesBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".invoice-filter").forEach(el=>{
    el.addEventListener("input", ()=>{
      invoiceFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      renderInvoices();
    });
  });
  const toggle = document.getElementById("editToggleInvoices");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.invoices = toggle.checked; renderInvoices(); });
}
/* ================= Payables (بدهی به تامین‌کننده) ================= */
function parsePayablesSheet(wb){
  const r = XMap.read(wb, "بدهی و پرداخت", XS_PAYABLES);
  LAST_READ.payables = r;
  return r.rows.filter(x=> String(x.beneficiary||"").trim()).map(x=>({
    beneficiary:x.beneficiary||"", project:x.project||"", dueDate:x.dueDate||"",
    subject:x.subject||"", amount: parseFloat(x.amount)||0, enteredBy:x.enteredBy||"", _x:x._x }));
}
function payablesToAOA(){
  const header = ["ذینفع/تامین‌کننده","پروژه","تاریخ سررسید","موضوع","مبلغ","واردکننده"];
  const rows = payablesData.map(p=>[p.beneficiary||"", p.project||"", p.dueDate||"", p.subject||"", p.amount||0, p.enteredBy||""]);
  return [header, ...rows];
}
function savePayablesSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["بدهی و پرداخت"] = XLSX.utils.aoa_to_sheet(payablesToAOA());
  scheduleDbWrite();
}
let payableFilters = {};
function applyPayableFilters(list){
  return list.filter(p=>{
    for(const key of Object.keys(payableFilters)){
      const filters = payableFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(p[key]==null?"":p[key]).toLowerCase();
      if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
    }
    return true;
  });
}
function commitPayableCell(idx, field, value){
  if(!payablesData[idx]) return;
  if(field==="amount") value = parseFloat(value)||0;
  payablesData[idx][field] = value;
  savePayablesSheet();
}
function addPayableRow(vals){
  payablesData.push({
    beneficiary: vals.beneficiary, project: vals.project||"", dueDate: vals.dueDate||"",
    subject: vals.subject||"", amount: parseFloat(vals.amount)||0, enteredBy: vals.enteredBy||""
  });
  savePayablesSheet();
  renderPayables();
}
function renderPayables(){
  const body = document.getElementById("payablesBody");
  if(!body) return;
  const cardsWrap = document.getElementById("payableCards");
  const total = payablesData.reduce((s,p)=>s+ (p.amount||0), 0);
  /* مقایسهٔ متنی بود و هیچ‌وقت درست نمی‌شد: تاریخ‌ها با رقمِ فارسی
     ذخیره می‌شوند و «۱۴۰۵/۰۸/۲۰» هیچ‌وقت از «1405/08/24» کوچک‌تر
     نیست. یعنی این کارت از روزِ اول صفر نشان می‌داد. */
  const overdueCount = payablesData.filter(p=> payableLate(p) > 0).length;
  if(cardsWrap) cardsWrap.innerHTML = `
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-card")}</span><span class="stat-lbl">تعداد ردیف‌ها</span></div><div class="stat-val">${fa(payablesData.length)}</div></div>
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-bank")}</span><span class="stat-lbl">جمع کل بدهی‌ها</span></div><div class="stat-val">${formatMoney(total)}</div></div>
    <div class="stat ${(overdueCount) > 0 ? "is-alert" : "is-clear"}"><div class="stat-head"><span class="stat-ic">${statIcon((overdueCount) > 0 ? "i-flag" : "i-done")}</span><span class="stat-lbl">سررسیدگذشته</span></div><div class="stat-val">${fa(overdueCount)}</div><div class="stat-sub">${(overdueCount) > 0 ? "نیاز به پیگیری" : "چیزی عقب نیفتاده"}</div></div>
  `;

  const list = applyPayableFilters(payablesData);
  /* نشانه فقط رنگ و عنوانِ موشواره است، نه متنِ داخلِ خانه: این
     خانه contenteditable است و هر چیزی که تویش بگذاریم، موقعِ
     ویرایش جزوِ خودِ مقدار می‌شود. یک بار همین شد و آزمونِ
     «تاریخ در ردیفِ تازه نشست» گرفتش. */
  const editableTd = (value, idx, field, late)=>
    `<td class="editable-cell${late ? ' od-cell' : ''}" contenteditable="${editMode.payables?'true':'false'}" data-idx="${idx}" data-field="${field}"${late ? ` title="${escapeHtml(odTitle(late))}"` : ''} style="opacity:${editMode.payables?'1':'0.85'}; cursor:${editMode.payables?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = list.map((p)=>{
    const idx = payablesData.indexOf(p);
    return `<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(p.beneficiary, idx, "beneficiary")}
      ${editableTd(p.project, idx, "project")}
      ${editableTd(p.dueDate, idx, "dueDate", payableLate(p))}
      ${editableTd(p.subject, idx, "subject")}
      ${editableTd(p.amount, idx, "amount")}
      ${editableTd(p.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-payable="${idx}" ${editMode.payables?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newPayableBeneficiary" placeholder="ذینفع/تامین‌کننده" list="partySupplierOptions" style="width:100%;"></td>
      <td><input type="text" id="newPayableProject" placeholder="پروژه" style="width:100%;"></td>
      <td><input type="text" id="newPayableDueDate" data-date placeholder="سررسید" style="width:100%;"></td>
      <td><input type="text" id="newPayableSubject" placeholder="موضوع" style="width:100%;"></td>
      <td><input type="number" id="newPayableAmount" placeholder="مبلغ" style="width:100%;"></td>
      <td><input type="text" id="newPayableEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addPayableBtn">افزودن</button></td>
    </tr>
    <datalist id="partySupplierOptions">${partiesData.filter(p=>p.type==="تامین‌کننده").map(p=>`<option value="${escapeHtml(p.name)}">`).join("")}</datalist>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="8" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? list : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitPayableCell(i, f, td.textContent.trim());
      reflowMoney(td, f, payablesData[i]);
    });
  });
  body.querySelectorAll("[data-remove-payable]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-payable"));
      const nm = String((payablesData[i]||{}).beneficiary || "").trim();
      delRow(payablesData, i, nm ? `بدهیِ «${nm}»` : "این ردیف",
        ()=>{ savePayablesSheet(); renderPayables(); });
    });
  });
  const addBtn = document.getElementById("addPayableBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const beneficiary = document.getElementById("newPayableBeneficiary").value.trim();
    if(!beneficiary){ alert("نام ذینفع/تامین‌کننده را وارد کنید."); return; }
    addPayableRow({
      beneficiary,
      project: document.getElementById("newPayableProject").value.trim(),
      dueDate: document.getElementById("newPayableDueDate").value.trim(),
      subject: document.getElementById("newPayableSubject").value.trim(),
      amount: document.getElementById("newPayableAmount").value,
      enteredBy: document.getElementById("newPayableEnteredBy").value.trim()
    });
  });
}
function setupPayables(){
  document.getElementById("refreshPayablesBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".payable-filter").forEach(el=>{
    el.addEventListener("input", ()=>{
      payableFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      renderPayables();
    });
  });
  const toggle = document.getElementById("editTogglePayables");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.payables = toggle.checked; renderPayables(); });
}

/* ================= Payable Notes (اسناد پرداختنی نزد دیگران) ================= */
function parsePayableNotesSheet(wb){
  const r = XMap.read(wb, "اسناد پرداختنی نزد دیگران", XS_PNOTES);
  LAST_READ.payableNotes = r;
  return r.rows.filter(x=> String(x.checkNo||"").trim() || String(x.beneficiary||"").trim()).map(x=>({
    checkNo:x.checkNo||"", dueDate:x.dueDate||"", amount: parseFloat(x.amount)||0,
    beneficiary:x.beneficiary||"", subject:x.subject||"", enteredBy:x.enteredBy||"", _x:x._x }));
}
function payableNotesToAOA(){
  const header = ["شماره چک","تاریخ سررسید چک","مبلغ","ذینفع","موضوع","واردکننده"];
  const rows = payableNotesData.map(n=>[n.checkNo||"", n.dueDate||"", n.amount||0, n.beneficiary||"", n.subject||"", n.enteredBy||""]);
  return [header, ...rows];
}
function savePayableNotesSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["اسناد پرداختنی نزد دیگران"] = XLSX.utils.aoa_to_sheet(payableNotesToAOA());
  scheduleDbWrite();
}
let payableNoteFilters = {};
function applyPayableNoteFilters(list){
  return list.filter(n=>{
    for(const key of Object.keys(payableNoteFilters)){
      const filters = payableNoteFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(n[key]==null?"":n[key]).toLowerCase();
      if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
    }
    return true;
  });
}
function commitPayableNoteCell(idx, field, value){
  if(!payableNotesData[idx]) return;
  if(field==="amount") value = parseFloat(value)||0;
  payableNotesData[idx][field] = value;
  savePayableNotesSheet();
}
function addPayableNoteRow(vals){
  payableNotesData.push({ checkNo: vals.checkNo||"", dueDate: vals.dueDate||"", amount: parseFloat(vals.amount)||0, beneficiary: vals.beneficiary||"", subject: vals.subject||"", enteredBy: vals.enteredBy||"" });
  savePayableNotesSheet();
  renderPayableNotes();
}
function renderPayableNotes(){
  const body = document.getElementById("payableNotesBody");
  if(!body) return;
  const cardsWrap = document.getElementById("payableNotesCards");
  const total = payableNotesData.reduce((s,n)=>s+(n.amount||0),0);
  if(cardsWrap) cardsWrap.innerHTML = `
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-file")}</span><span class="stat-lbl">تعداد اسناد پرداختنی</span></div><div class="stat-val">${fa(payableNotesData.length)}</div></div>
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-bank")}</span><span class="stat-lbl">جمع کل مبلغ</span></div><div class="stat-val">${formatMoney(total)}</div></div>
  `;
  const list = applyPayableNoteFilters(payableNotesData);
  const editableTd = (value, idx, field)=>
    `<td class="editable-cell" contenteditable="${editMode.payablenotes?'true':'false'}" data-idx="${idx}" data-field="${field}" style="opacity:${editMode.payablenotes?'1':'0.85'}; cursor:${editMode.payablenotes?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = list.map((n)=>{
    const idx = payableNotesData.indexOf(n);
    return `<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(n.checkNo, idx, "checkNo")}
      ${editableTd(n.dueDate, idx, "dueDate")}
      ${editableTd(n.amount, idx, "amount")}
      ${editableTd(n.beneficiary, idx, "beneficiary")}
      ${editableTd(n.subject, idx, "subject")}
      ${editableTd(n.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-payablenote="${idx}" ${editMode.payablenotes?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newPayableNoteCheckNo" placeholder="شماره چک" style="width:100%;"></td>
      <td><input type="text" id="newPayableNoteDueDate" data-date placeholder="تاریخ سررسید" style="width:100%;"></td>
      <td><input type="number" id="newPayableNoteAmount" placeholder="مبلغ" style="width:100%;"></td>
      <td><input type="text" id="newPayableNoteBeneficiary" placeholder="ذینفع" list="partySupplierOptions" style="width:100%;"></td>
      <td><input type="text" id="newPayableNoteSubject" placeholder="موضوع" style="width:100%;"></td>
      <td><input type="text" id="newPayableNoteEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addPayableNoteBtn">افزودن</button></td>
    </tr>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="8" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? list : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitPayableNoteCell(i, f, td.textContent.trim());
      reflowMoney(td, f, payableNotesData[i]);
    });
  });
  body.querySelectorAll("[data-remove-payablenote]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-payablenote"));
      const nm = String((payableNotesData[i]||{}).beneficiary || "").trim();
      delRow(payableNotesData, i, nm ? `سندِ «${nm}»` : "این ردیف",
        ()=>{ savePayableNotesSheet(); renderPayableNotes(); });
    });
  });
  const addBtn = document.getElementById("addPayableNoteBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const checkNo = document.getElementById("newPayableNoteCheckNo").value.trim();
    const beneficiary = document.getElementById("newPayableNoteBeneficiary").value.trim();
    if(!checkNo || !beneficiary){ alert("شماره چک و ذینفع را وارد کنید."); return; }
    addPayableNoteRow({
      checkNo, beneficiary,
      dueDate: document.getElementById("newPayableNoteDueDate").value.trim(),
      amount: document.getElementById("newPayableNoteAmount").value,
      subject: document.getElementById("newPayableNoteSubject").value.trim(),
      enteredBy: document.getElementById("newPayableNoteEnteredBy").value.trim()
    });
  });
}
function setupPayableNotes(){
  document.getElementById("refreshPayableNotesBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".payablenote-filter").forEach(el=>{
    el.addEventListener("input", ()=>{
      payableNoteFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      renderPayableNotes();
    });
  });
  const toggle = document.getElementById("editTogglePayableNotes");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.payablenotes = toggle.checked; renderPayableNotes(); });
}

/* ================= Receivable Notes (اسناد دریافتنی به نفع شرکت) ================= */
function parseReceivableNotesSheet(wb){
  const r = XMap.read(wb, "اسناد دریافتنی شرکت", XS_RNOTES);
  LAST_READ.receivableNotes = r;
  return r.rows.filter(x=> String(x.checkNo||"").trim() || String(x.buyer||"").trim()).map(x=>({
    checkNo:x.checkNo||"", dueDate:x.dueDate||"", amount: parseFloat(x.amount)||0,
    buyer:x.buyer||"", subject:x.subject||"", enteredBy:x.enteredBy||"", _x:x._x }));
}
function receivableNotesToAOA(){
  const header = ["شماره چک","تاریخ سررسید چک","مبلغ","خریدار","موضوع","واردکننده"];
  const rows = receivableNotesData.map(n=>[n.checkNo||"", n.dueDate||"", n.amount||0, n.buyer||"", n.subject||"", n.enteredBy||""]);
  return [header, ...rows];
}
function saveReceivableNotesSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["اسناد دریافتنی شرکت"] = XLSX.utils.aoa_to_sheet(receivableNotesToAOA());
  scheduleDbWrite();
}
let receivableNoteFilters = {};
function applyReceivableNoteFilters(list){
  return list.filter(n=>{
    for(const key of Object.keys(receivableNoteFilters)){
      const filters = receivableNoteFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(n[key]==null?"":n[key]).toLowerCase();
      if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
    }
    return true;
  });
}
function commitReceivableNoteCell(idx, field, value){
  if(!receivableNotesData[idx]) return;
  if(field==="amount") value = parseFloat(value)||0;
  receivableNotesData[idx][field] = value;
  saveReceivableNotesSheet();
}
function addReceivableNoteRow(vals){
  receivableNotesData.push({ checkNo: vals.checkNo||"", dueDate: vals.dueDate||"", amount: parseFloat(vals.amount)||0, buyer: vals.buyer||"", subject: vals.subject||"", enteredBy: vals.enteredBy||"" });
  saveReceivableNotesSheet();
  renderReceivableNotes();
}
function renderReceivableNotes(){
  const body = document.getElementById("receivableNotesBody");
  if(!body) return;
  const cardsWrap = document.getElementById("receivableNotesCards");
  const total = receivableNotesData.reduce((s,n)=>s+(n.amount||0),0);
  if(cardsWrap) cardsWrap.innerHTML = `
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-file")}</span><span class="stat-lbl">تعداد اسناد دریافتنی</span></div><div class="stat-val">${fa(receivableNotesData.length)}</div></div>
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-bank")}</span><span class="stat-lbl">جمع کل مبلغ</span></div><div class="stat-val">${formatMoney(total)}</div></div>
  `;
  const list = applyReceivableNoteFilters(receivableNotesData);
  const editableTd = (value, idx, field)=>
    `<td class="editable-cell" contenteditable="${editMode.receivablenotes?'true':'false'}" data-idx="${idx}" data-field="${field}" style="opacity:${editMode.receivablenotes?'1':'0.85'}; cursor:${editMode.receivablenotes?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = list.map((n)=>{
    const idx = receivableNotesData.indexOf(n);
    return `<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(n.checkNo, idx, "checkNo")}
      ${editableTd(n.dueDate, idx, "dueDate")}
      ${editableTd(n.amount, idx, "amount")}
      ${editableTd(n.buyer, idx, "buyer")}
      ${editableTd(n.subject, idx, "subject")}
      ${editableTd(n.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-receivablenote="${idx}" ${editMode.receivablenotes?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newReceivableNoteCheckNo" placeholder="شماره چک" style="width:100%;"></td>
      <td><input type="text" id="newReceivableNoteDueDate" data-date placeholder="تاریخ سررسید" style="width:100%;"></td>
      <td><input type="number" id="newReceivableNoteAmount" placeholder="مبلغ" style="width:100%;"></td>
      <td><input type="text" id="newReceivableNoteBuyer" placeholder="خریدار" list="partyCustomerOptions" style="width:100%;"></td>
      <td><input type="text" id="newReceivableNoteSubject" placeholder="موضوع" style="width:100%;"></td>
      <td><input type="text" id="newReceivableNoteEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addReceivableNoteBtn">افزودن</button></td>
    </tr>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="8" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? list : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitReceivableNoteCell(i, f, td.textContent.trim());
      reflowMoney(td, f, receivableNotesData[i]);
    });
  });
  body.querySelectorAll("[data-remove-receivablenote]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-receivablenote"));
      const nm = String((receivableNotesData[i]||{}).customer || "").trim();
      delRow(receivableNotesData, i, nm ? `سندِ «${nm}»` : "این ردیف",
        ()=>{ saveReceivableNotesSheet(); renderReceivableNotes(); });
    });
  });
  const addBtn = document.getElementById("addReceivableNoteBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const checkNo = document.getElementById("newReceivableNoteCheckNo").value.trim();
    const buyer = document.getElementById("newReceivableNoteBuyer").value.trim();
    if(!checkNo || !buyer){ alert("شماره چک و خریدار را وارد کنید."); return; }
    addReceivableNoteRow({
      checkNo, buyer,
      dueDate: document.getElementById("newReceivableNoteDueDate").value.trim(),
      amount: document.getElementById("newReceivableNoteAmount").value,
      subject: document.getElementById("newReceivableNoteSubject").value.trim(),
      enteredBy: document.getElementById("newReceivableNoteEnteredBy").value.trim()
    });
  });
}
function setupReceivableNotes(){
  document.getElementById("refreshReceivableNotesBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".receivablenote-filter").forEach(el=>{
    el.addEventListener("input", ()=>{
      receivableNoteFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      renderReceivableNotes();
    });
  });
  const toggle = document.getElementById("editToggleReceivableNotes");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.receivablenotes = toggle.checked; renderReceivableNotes(); });
}

/* ================= Sources & Uses (منابع و مصارف) ================= */
function parseExpensesSheet(wb){
  const r = XMap.read(wb, "منابع و مصارف", XS_EXPENSES);
  LAST_READ.expenses = r;
  return r.rows.filter(x=> String(x.date||"").trim() || String(x.description||"").trim()).map(x=>({
    date:x.date||"", type:x.type||SOURCE_USE_TYPES[1], category:x.category||"",
    description:x.description||"", amount: parseFloat(x.amount)||0,
    paymentMethod:x.paymentMethod||"", enteredBy:x.enteredBy||"", _x:x._x }));
}
function expensesToAOA(){
  const header = ["تاریخ","نوع","دسته‌بندی","شرح","مبلغ","روش پرداخت","واردکننده"];
  const rows = expensesData.map(e=>[e.date||"", e.type||SOURCE_USE_TYPES[1], e.category||"", e.description||"", e.amount||0, e.paymentMethod||"", e.enteredBy||""]);
  return [header, ...rows];
}
function saveExpensesSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["منابع و مصارف"] = XLSX.utils.aoa_to_sheet(expensesToAOA());
  scheduleDbWrite();
}
let expenseFilters = {};
function applyExpenseFilters(list){
  return list.filter(e=>{
    for(const key of Object.keys(expenseFilters)){
      const filters = expenseFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(e[key]==null?"":e[key]).toLowerCase();
      if(key==="category" || key==="paymentMethod" || key==="type"){
        if(!filters.some(f=> f.toLowerCase()===val)) return false;
      } else {
        if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
      }
    }
    return true;
  });
}
function commitExpenseCell(idx, field, value){
  if(!expensesData[idx]) return;
  if(field==="amount") value = parseFloat(value)||0;
  expensesData[idx][field] = value;
  saveExpensesSheet();
}
function addExpenseRow(vals){
  expensesData.push({ date: vals.date||fa(getTodayJalaliStr()), type: vals.type||SOURCE_USE_TYPES[1], category: vals.category||EXPENSE_CATEGORIES[EXPENSE_CATEGORIES.length-1], description: vals.description||"", amount: parseFloat(vals.amount)||0, paymentMethod: vals.paymentMethod||PAYMENT_METHODS[0], enteredBy: vals.enteredBy||"" });
  saveExpensesSheet();
  renderExpenses();
}
function renderExpenses(){
  const body = document.getElementById("expensesBody");
  if(!body) return;
  const cardsWrap = document.getElementById("expenseCards");
  const totalSources = expensesData.filter(e=>e.type===SOURCE_USE_TYPES[0]).reduce((s,e)=>s+(e.amount||0),0);
  const totalUses = expensesData.filter(e=>e.type===SOURCE_USE_TYPES[1]).reduce((s,e)=>s+(e.amount||0),0);
  const net = totalSources - totalUses;
  if(cardsWrap) cardsWrap.innerHTML = `
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-restore")}</span><span class="stat-lbl">جمع منابع</span></div><div class="stat-val">${formatMoney(totalSources)}</div></div>
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-report")}</span><span class="stat-lbl">جمع مصارف</span></div><div class="stat-val">${formatMoney(totalUses)}</div></div>
    <div class="stat ${net>=0?'plain':'is-alert'}">
      <div class="stat-head"><span class="stat-ic">${statIcon(net>=0?"i-scale":"i-flag")}</span><span class="stat-lbl">تراز (منابع − مصارف)</span></div>
      <div class="stat-val">${formatMoney(net)}</div>
      <div class="stat-sub">${net>=0?'مثبت — منابع بیشتر از مصارف':'منفی — مصارف بیشتر از منابع'}</div>
    </div>
  `;

  const typeSel = document.getElementById("msfExpenseType");
  if(typeSel) renderMultiFilter(typeSel, expensesData.map(e=>e.type), expenseFilters, "type", renderExpenses);
  const catSel = document.getElementById("msfExpenseCategory");
  if(catSel) renderMultiFilter(catSel, expensesData.map(e=>e.category), expenseFilters, "category", renderExpenses);
  const paySel = document.getElementById("msfExpensePayment");
  if(paySel) renderMultiFilter(paySel, expensesData.map(e=>e.paymentMethod), expenseFilters, "paymentMethod", renderExpenses);

  const list = applyExpenseFilters(expensesData);
  const editableTd = (value, idx, field)=>
    `<td class="editable-cell" contenteditable="${editMode.expenses?'true':'false'}" data-idx="${idx}" data-field="${field}" style="opacity:${editMode.expenses?'1':'0.85'}; cursor:${editMode.expenses?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = list.map((e)=>{
    const idx = expensesData.indexOf(e);
    return `<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(e.date, idx, "date")}
      <td>
        <select class="expense-type-select" data-idx="${idx}" ${editMode.expenses?'':'disabled'}>
          ${SOURCE_USE_TYPES.map(t=>`<option value="${t}" ${e.type===t?"selected":""}>${t}</option>`).join("")}
        </select>
      </td>
      <td>
        <select class="expense-category-select" data-idx="${idx}" ${editMode.expenses?'':'disabled'}>
          ${EXPENSE_CATEGORIES.map(c=>`<option value="${c}" ${e.category===c?"selected":""}>${c}</option>`).join("")}
        </select>
      </td>
      ${editableTd(e.description, idx, "description")}
      ${editableTd(e.amount, idx, "amount")}
      <td>
        <select class="expense-payment-select" data-idx="${idx}" ${editMode.expenses?'':'disabled'}>
          ${PAYMENT_METHODS.map(m=>`<option value="${m}" ${e.paymentMethod===m?"selected":""}>${m}</option>`).join("")}
        </select>
      </td>
      ${editableTd(e.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-expense="${idx}" ${editMode.expenses?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newExpenseDate" data-date placeholder="تاریخ" style="width:100%;"></td>
      <td>
        <select id="newExpenseType" aria-label="نوعِ هزینه" style="width:100%;">${SOURCE_USE_TYPES.map(t=>`<option value="${t}">${t}</option>`).join("")}</select>
      </td>
      <td>
        <select id="newExpenseCategory" aria-label="دستهٔ هزینه" style="width:100%;">${EXPENSE_CATEGORIES.map(c=>`<option value="${c}">${c}</option>`).join("")}</select>
      </td>
      <td><input type="text" id="newExpenseDescription" placeholder="شرح" style="width:100%;"></td>
      <td><input type="number" id="newExpenseAmount" placeholder="مبلغ" style="width:100%;"></td>
      <td>
        <select id="newExpensePayment" aria-label="شیوهٔ پرداخت" style="width:100%;">${PAYMENT_METHODS.map(m=>`<option value="${m}">${m}</option>`).join("")}</select>
      </td>
      <td><input type="text" id="newExpenseEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addExpenseBtn">افزودن</button></td>
    </tr>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="9" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? list : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitExpenseCell(i, f, td.textContent.trim());
      reflowMoney(td, f, expensesData[i]);
    });
  });
  body.querySelectorAll(".expense-type-select").forEach(sel=>{
    sel.addEventListener("change", ()=>{ commitExpenseCell(parseInt(sel.getAttribute("data-idx")), "type", sel.value); renderExpenses(); });
  });
  body.querySelectorAll(".expense-category-select").forEach(sel=>{
    sel.addEventListener("change", ()=>{ commitExpenseCell(parseInt(sel.getAttribute("data-idx")), "category", sel.value); });
  });
  body.querySelectorAll(".expense-payment-select").forEach(sel=>{
    sel.addEventListener("change", ()=>{ commitExpenseCell(parseInt(sel.getAttribute("data-idx")), "paymentMethod", sel.value); });
  });
  body.querySelectorAll("[data-remove-expense]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-expense"));
      const nm = String((expensesData[i]||{}).description || "").trim();
      delRow(expensesData, i, nm ? `ردیفِ «${nm}»` : "این ردیف",
        ()=>{ saveExpensesSheet(); renderExpenses(); });
    });
  });
  const addBtn = document.getElementById("addExpenseBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const description = document.getElementById("newExpenseDescription").value.trim();
    const amount = document.getElementById("newExpenseAmount").value;
    if(!amount){ alert("مبلغ را وارد کنید."); return; }
    addExpenseRow({
      date: document.getElementById("newExpenseDate").value.trim(),
      type: document.getElementById("newExpenseType").value,
      category: document.getElementById("newExpenseCategory").value,
      description, amount,
      paymentMethod: document.getElementById("newExpensePayment").value,
      enteredBy: document.getElementById("newExpenseEnteredBy").value.trim()
    });
  });
}
function setupExpenses(){
  document.getElementById("refreshExpensesBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".expense-filter").forEach(el=>{
    el.addEventListener("input", ()=>{
      expenseFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      renderExpenses();
    });
  });
  const toggle = document.getElementById("editToggleExpenses");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.expenses = toggle.checked; renderExpenses(); });
}

/* ================= Bank Accounts ================= */
function parseBankSheet(wb){
  const r = XMap.read(wb, "حساب‌های بانکی", XS_BANK);
  LAST_READ.bank = r;
  return r.rows.filter(x=> String(x.accountName||"").trim()).map(x=>({
    accountName:x.accountName||"", bank:x.bank||"", accountNumber:x.accountNumber||"",
    balance: parseFloat(x.balance)||0, note:x.note||"", enteredBy:x.enteredBy||"", _x:x._x }));
}
function bankToAOA(){
  const header = ["نام حساب","بانک","شماره حساب","موجودی","یادداشت","واردکننده"];
  const rows = bankData.map(b=>[b.accountName||"", b.bank||"", b.accountNumber||"", b.balance||0, b.note||"", b.enteredBy||""]);
  return [header, ...rows];
}
function saveBankSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["حساب‌های بانکی"] = XLSX.utils.aoa_to_sheet(bankToAOA());
  scheduleDbWrite();
}
function commitBankCell(idx, field, value){
  if(!bankData[idx]) return;
  if(field==="balance") value = parseFloat(value)||0;
  bankData[idx][field] = value;
  saveBankSheet();
}
function addBankRow(vals){
  bankData.push({ accountName: vals.accountName, bank: vals.bank||"", accountNumber: vals.accountNumber||"", balance: parseFloat(vals.balance)||0, note:"", enteredBy: vals.enteredBy||"" });
  saveBankSheet();
  renderBank();
}
function renderBank(){
  const body = document.getElementById("bankBody");
  if(!body) return;
  const cardsWrap = document.getElementById("bankCards");
  const total = bankData.reduce((s,b)=>s+ (b.balance||0), 0);
  if(cardsWrap) cardsWrap.innerHTML = `
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-bank")}</span><span class="stat-lbl">تعداد حساب‌ها</span></div><div class="stat-val">${fa(bankData.length)}</div></div>
    <div class="stat plain"><div class="stat-head"><span class="stat-ic">${statIcon("i-bank")}</span><span class="stat-lbl">جمع نقدینگی</span></div><div class="stat-val">${formatMoney(total)}</div></div>
  `;
  const editableTd = (value, idx, field)=>
    `<td class="editable-cell" contenteditable="${editMode.bank?'true':'false'}" data-idx="${idx}" data-field="${field}" style="opacity:${editMode.bank?'1':'0.85'}; cursor:${editMode.bank?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = bankData.map((b,idx)=>`<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(b.accountName, idx, "accountName")}
      ${editableTd(b.bank, idx, "bank")}
      ${editableTd(b.accountNumber, idx, "accountNumber")}
      ${editableTd(b.balance, idx, "balance")}
      ${editableTd(b.note, idx, "note")}
      ${editableTd(b.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-bank="${idx}" ${editMode.bank?'':'disabled'} title="حذف">✕</button></td>
    </tr>`).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newBankName" placeholder="نام حساب" style="width:100%;"></td>
      <td><input type="text" id="newBankBank" placeholder="بانک" style="width:100%;"></td>
      <td><input type="text" id="newBankNumber" placeholder="شماره حساب" style="width:100%;"></td>
      <td><input type="number" id="newBankBalance" placeholder="موجودی" style="width:100%;"></td>
      <td></td>
      <td><input type="text" id="newBankEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addBankBtn">افزودن</button></td>
    </tr>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="8" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? bankData : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitBankCell(i, f, td.textContent.trim());
      reflowMoney(td, f, bankData[i]);
    });
  });
  body.querySelectorAll("[data-remove-bank]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-bank"));
      const nm = String((bankData[i]||{}).accountName || "").trim();
      delRow(bankData, i, nm ? `حسابِ «${nm}»` : "این ردیف",
        ()=>{ saveBankSheet(); renderBank(); });
    });
  });
  const addBtn = document.getElementById("addBankBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const accountName = document.getElementById("newBankName").value.trim();
    if(!accountName){ alert("نام حساب را وارد کنید."); return; }
    addBankRow({
      accountName, bank: document.getElementById("newBankBank").value.trim(),
      accountNumber: document.getElementById("newBankNumber").value.trim(),
      balance: document.getElementById("newBankBalance").value,
      enteredBy: document.getElementById("newBankEnteredBy").value.trim()
    });
  });
}
function setupBank(){
  document.getElementById("refreshBankBtn").addEventListener("click", loadDatabase);
  const toggle = document.getElementById("editToggleBank");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.bank = toggle.checked; renderBank(); });
}

/* ================= Budget ================= */
function parseBudgetSheet(wb){
  const r = XMap.read(wb, "بودجه‌بندی", XS_BUDGET);
  LAST_READ.budget = r;
  return r.rows.filter(x=> String(x.category||"").trim()).map(x=>({
    period:x.period||"", category:x.category||"", budgetAmount: parseFloat(x.budgetAmount)||0,
    actualAmount: parseFloat(x.actualAmount)||0, enteredBy:x.enteredBy||"", _x:x._x }));
}
function budgetToAOA(){
  const header = ["دوره","دسته‌بندی","بودجه","هزینه‌ی واقعی","واردکننده"];
  const rows = budgetData.map(b=>[b.period||"", b.category||"", b.budgetAmount||0, b.actualAmount||0, b.enteredBy||""]);
  return [header, ...rows];
}
function saveBudgetSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["بودجه‌بندی"] = XLSX.utils.aoa_to_sheet(budgetToAOA());
  scheduleDbWrite();
}
function commitBudgetCell(idx, field, value){
  if(!budgetData[idx]) return;
  if(field==="budgetAmount" || field==="actualAmount") value = parseFloat(value)||0;
  budgetData[idx][field] = value;
  saveBudgetSheet();
  renderBudget();
}
function addBudgetRow(vals){
  budgetData.push({ period: vals.period||fa(getTodayJalaliStr()), category: vals.category, budgetAmount: parseFloat(vals.budgetAmount)||0, actualAmount: parseFloat(vals.actualAmount)||0, enteredBy: vals.enteredBy||"" });
  saveBudgetSheet();
  renderBudget();
}
function renderBudget(){
  const body = document.getElementById("budgetBody");
  if(!body) return;
  const editableTd = (value, idx, field)=>
    `<td class="editable-cell" contenteditable="${editMode.budget?'true':'false'}" data-idx="${idx}" data-field="${field}" style="opacity:${editMode.budget?'1':'0.85'}; cursor:${editMode.budget?'text':'default'};">${escapeHtml(cellText(field, value))}</td>`;

  const bodyRows = budgetData.map((b,idx)=>{
    const variance = (b.budgetAmount||0) - (b.actualAmount||0);
    const varColor = variance>=0 ? "var(--green)" : "var(--red)";
    return `<tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(b.period, idx, "period")}
      ${editableTd(b.category, idx, "category")}
      ${editableTd(b.budgetAmount, idx, "budgetAmount")}
      ${editableTd(b.actualAmount, idx, "actualAmount")}
      <td style="color:${varColor}; font-weight:700;">${formatMoney(variance)}</td>
      ${editableTd(b.enteredBy, idx, "enteredBy")}
      <td><button class="btn-del" data-remove-budget="${idx}" ${editMode.budget?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newBudgetPeriod" placeholder="دوره" style="width:100%;"></td>
      <td><input type="text" id="newBudgetCategory" placeholder="دسته‌بندی" list="expenseCategoryOptions" style="width:100%;"></td>
      <td><input type="number" id="newBudgetAmount" placeholder="بودجه" style="width:100%;"></td>
      <td><input type="number" id="newBudgetActual" placeholder="هزینه‌ی واقعی" style="width:100%;"></td>
      <td></td>
      <td><input type="text" id="newBudgetEnteredBy" placeholder="نام وارد کننده" style="width:100%;"></td>
      <td><button class="btn btn-brass btn-sm" id="addBudgetBtn">افزودن</button></td>
    </tr>
    <datalist id="expenseCategoryOptions">${EXPENSE_CATEGORIES.map(c=>`<option value="${c}">`).join("")}</datalist>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="8" style="color:var(--ink-faint);">موردی پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? budgetData : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      const i = parseInt(td.getAttribute("data-idx")), f = td.getAttribute("data-field");
      commitBudgetCell(i, f, td.textContent.trim());
      reflowMoney(td, f, budgetData[i]);
    });
  });
  body.querySelectorAll("[data-remove-budget]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-budget"));
      const nm = String((budgetData[i]||{}).category || "").trim();
      delRow(budgetData, i, nm ? `بودجهٔ «${nm}»` : "این ردیف",
        ()=>{ saveBudgetSheet(); renderBudget(); });
    });
  });
  const addBtn = document.getElementById("addBudgetBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const category = document.getElementById("newBudgetCategory").value.trim();
    if(!category){ alert("دسته‌بندی را وارد کنید."); return; }
    addBudgetRow({
      period: document.getElementById("newBudgetPeriod").value.trim(),
      category,
      budgetAmount: document.getElementById("newBudgetAmount").value,
      actualAmount: document.getElementById("newBudgetActual").value,
      enteredBy: document.getElementById("newBudgetEnteredBy").value.trim()
    });
  });
}
function setupBudget(){
  document.getElementById("refreshBudgetBtn").addEventListener("click", loadDatabase);
  const toggle = document.getElementById("editToggleBudget");
  if(toggle) toggle.addEventListener("change", ()=>{ editMode.budget = toggle.checked; renderBudget(); });
}
/* ================= Monthly Checklist + Daily Plan (per-month state) ================= */
const CATEGORIES = (window.KARTABL_JOB && window.KARTABL_JOB.categories)
  || ["صورت‌های مالی","مطالبات و وصول","پرداخت به تامین‌کنندگان","حقوق و دستمزد","مالیات و بیمه","بودجه و گزارش‌گیری","بانک و نقدینگی","سایر"];
const STATUS = ["انجام نشده","در حال انجام","انجام شد"];

/* دوره‌های تکرار — عدد همان «هر چند ماه یک بار» است */
const REPEATS = [[0,"هرگز"],[1,"هر ماه"],[3,"هر ۳ ماه"],[6,"هر ۶ ماه"],[12,"سالانه"]];
function repeatLabel(t){
  const ev = repeatEvery(t);
  const row = REPEATS.find(r=> r[0] === ev);
  return ev ? (row ? row[1] : "هر " + fa(ev) + " ماه") + " تکرار می‌شود" : "فقط همین ماه";
}


/* قرصِ وضعیت: رنگش از data-st می‌آید و این‌جا همان لحظه تازه می‌شود.
   یک شنوندهٔ واحد روی document، نه یکی به‌ازای هر ردیف: جدول‌ها از نو
   ساخته می‌شوند و شنونده‌های ردیفی هر بار باید دوباره بسته می‌شدند. */
document.addEventListener("change", function(e){
  const el = e.target;
  /* چیپ‌ها در بخشِ مشترکِ selchip. */
});

const PRIORITY = ["بالا","متوسط","پایین"];

const DEFAULT_STATE = {
  meta: { month:"", year:"" },
  /* بخش «دیتای شخصی» خالی شروع می‌شود: بار اول که بازش کنید خودتان یک
     رمز جداگانه می‌گذارید و از همان لحظه محتوایش با AES رمز می‌شود. */
  personalVault: null,
  /* شغلِ انتخاب‌شده اگر چک‌لیستِ خودش را داشته باشد، همان می‌نشیند —
     مثل کارتابل عمومی. فقط برای کارتابلِ تازه: بعد از اولین ذخیره،
     داده مالِ کاربر است و این‌جا دیگر به آن دست نمی‌زند. */
  tasks: (window.KARTABL_JOB && Array.isArray(window.KARTABL_JOB.tasks))
    ? JSON.parse(JSON.stringify(window.KARTABL_JOB.tasks))
    : [],
  days: Array.from({length:25}, (_,i)=>({day:i+1, createdDate:"", main:"", meet:"", company:"", status:""})),
  monthsData: {},
  currentMonthKey: null
};

let state = null;
const STORE_KEY = window.KARTABL_STORE;
const FILE_NAME = window.KARTABL_FILEJSON;
let saveTimer = null;

function deepClone(o){ return JSON.parse(JSON.stringify(o)); }

async function writeStateToFolder(){
  if(!dirHandle) return;
  try{
    const fh = await dirHandle.getFileHandle(FILE_NAME, {create:true});
    const writable = await fh.createWritable();
    await writable.write(JSON.stringify(state));
    await writable.close();
  }catch(e){ console.error(e); }
}
function scheduleSave(){
  /* همين يك خط جلوى آن پنجاه سطر را مى‌گيرد: نسخهٔ محلى و
     نسخهٔ سرور هر دو با بايگانىِ تازه نوشته مى‌شوند. */
  try{ syncWorkingMonth(); }catch(e){}
  flashSaveHint("در حال ذخیره...");
  clearTimeout(saveTimer);
  saveTimer = setTimeout(async ()=>{
    try{
      localStorage.setItem(STORE_KEY, JSON.stringify(state));
      if(dirHandle) await writeStateToFolder();
      if(dirHandle){ saveTasksSheet(); saveDaysSheet(); }
      flashSaveHint("✓ ذخیره شد");
      /* نسخهٔ محلی نوشته شد؛ حالا همان را روی سرور هم بگذار */
      try{ Cloud.push(); }catch(e){ /* هنوز بالا نیامده */ }
    }catch(e){
      flashSaveHint("ذخیره ناموفق بود");
    }
  }, 500);
}
{{PART:bkdata}}
     بایت‌هاست. شاخهٔ جدا پیش‌فرض‌های پایین را رد می‌کرد — همان
     واگرایی که در کارتابل فنی نبود و این‌جا بود. */
  const seed = bkSeed();
  try{
    const raw = (seed && seed.state) ? JSON.stringify(seed.state) : localStorage.getItem(STORE_KEY);
    if(raw){
      const parsed = JSON.parse(raw);
      state = Object.assign(deepClone(DEFAULT_STATE), parsed);
      if(!state.tasks) state.tasks = [];
      if(!state.days || !Array.isArray(state.days) || !state.days.length) state.days = deepClone(DEFAULT_STATE.days);
    } else {
      state = deepClone(DEFAULT_STATE);
    }
  }catch(e){
    state = deepClone(DEFAULT_STATE);
  }
  ensureMonthsMigration();
  /* آنچه از فایلِ پشتیبان آمد روی همین مرورگر هم می‌نشیند، تا اگر
     صفحه را دوباره باز کردی همان‌جا باشد. */
  if(seed && seed.state){ try{ localStorage.setItem(STORE_KEY, JSON.stringify(state)); }catch(e){} }
}

/* ---------------- Monthly data helpers ---------------- */
function monthKeyOf(month, year){
  /* سال همیشه با رقمِ انگلیسی در کلید می‌نشیند، هرچه تایپ شده باشد. */
  return (faToEn(year).trim()||"?") + "|" + (String(month||"").trim()||"?");
}
function monthLabelOf(key){
  const parts = String(key).split("|");
  return (parts[1]||"") + " " + (parts[0]||"");
}
function ensureMonthsMigration(){
  if(!state.monthsData || typeof state.monthsData!=="object") state.monthsData = {};
  normalizeMonthKeys();
  // the old unnamed placeholder month (from early versions, before a month was ever named) —
  // remove the key itself, but keep any real data it holds by merging it into the active month
  const hadKey = state.currentMonthKey;
  const stray = state.monthsData["?|?"];
  if(stray){
    delete state.monthsData["?|?"];
    if(state.currentMonthKey === "?|?") state.currentMonthKey = null;
  }
  if(!state.currentMonthKey || !state.monthsData[state.currentMonthKey]){
    if(!state.meta || !state.meta.month || !state.meta.year ||
       state.meta.month==="?" || state.meta.year==="?"){
      const todayParts = getTodayJalaliStr().split("/");
      state.meta = Object.assign({}, state.meta, {
        month: JALALI_MONTH_NAMES[parseInt(todayParts[1],10)-1], year: todayParts[0] });
    }
    const key = monthKeyOf(state.meta.month, state.meta.year);
    /* ردیف‌های زنده یا مالِ همین ماه‌اند یا مالِ ماهی که نامش گم
       شده. در هر دو حال «نسخهٔ کاری»اند و تازه‌تر از بایگانی:
       بایگانیِ هر ماه فقط موقعِ عوض‌کردنِ ماه به‌روز می‌شود، پس
       نشاندنِ بایگانی روی ردیف‌های زنده یعنی پاک‌کردنِ کارِ امروز.
       یک بار همین شد و آزمون «۴ ردیف → ۱ ردیف» را گرفت. */
    const lost = !hadKey || hadKey === "?|?";
    if(!state.monthsData[key] || lost){
      state.monthsData[key] = { tasks: state.tasks, days: state.days };
    } else {
      state.tasks = state.monthsData[key].tasks;
      state.days = state.monthsData[key].days;
    }
    state.currentMonthKey = key;
  }
  if(stray){
    /* ردیفی که همین حالا در ماهِ جاری هست، دوباره اضافه نمی‌شود:
       وقتی کلیدِ بی‌نام خودش ماهِ کاری بوده، state.tasks همان
       ردیف‌هاست و پیوستنِ کورکورانه هر کار را دو تا می‌کرد. */
    const target = state.monthsData[state.currentMonthKey];
    const sigOf = r => [r && r.task, r && r.category, r && r.deadline,
                        r && r.status, r && r.owner].join("\u0000");
    const haveT = new Set((target.tasks||[]).map(sigOf));
    const addT = (stray.tasks||[]).filter(r=> r && !haveT.has(sigOf(r)));
    if(addT.length){
      target.tasks = (target.tasks||[]).concat(addT);
      state.tasks = target.tasks;
    }
    const dSig = d => [d && d.createdDate, d && d.main, d && d.meet,
                       d && d.company, d && d.status].join("\u0000");
    const haveD = new Set((target.days||[]).map(dSig));
    const addD = (stray.days||[]).filter(d=> d && (d.main || d.meet || d.status || d.company))
      .filter(d=> !haveD.has(dSig(d)));
    if(addD.length){
      target.days = (target.days||[]).concat(addD);
      state.days = target.days;
    }
  }
  /* سطرهای قدیمیِ بی‌تاریخ: روزِ اولِ ماهِ خودشان را می‌گیرند */
  try{ if(backfillCreatedDates() > 0) scheduleSave(); }catch(e){}
}
function allMonthsSnapshot(){
  const snap = deepClone(state.monthsData||{});
  if(state.currentMonthKey) snap[state.currentMonthKey] = { tasks: state.tasks, days: state.days };
  return snap;
}
function switchToMonth(monthName, year, opts){
  monthName = String(monthName||"").trim();
  year = String(year||"").trim();
  if(!monthName || !year){ alert("نام ماه و سال را کامل وارد کنید."); return; }
  const key = monthKeyOf(monthName, year);
  if(state.currentMonthKey) state.monthsData[state.currentMonthKey] = { tasks: state.tasks, days: state.days };

  if(state.monthsData[key]){
    state.tasks = state.monthsData[key].tasks;
    state.days = state.monthsData[key].days;
  } else {
    const prevDays = state.currentMonthKey && state.monthsData[state.currentMonthKey] ? state.monthsData[state.currentMonthKey].days : [];
    /* ماهی که از پنلِ «کار روی چند روز» ساخته می‌شود هیچ‌چیز با
       خودش نمی‌آورد — نه چک‌لیست، نه برنامهٔ روزانه. آن‌جا کاربر
       گفته «این چند کار را در این ماه بگذار»، نه «ماهِ قبل را
       بیاور». ماهی که از پنجرهٔ ماه‌ها ساخته شود همان رفتارِ
       همیشگی را دارد. */
    const carried = (opts && opts.carryDays === false) ? [] : (prevDays||[])
      .filter(d=> d.status==="در حال انجام" || d.status==="انجام نشده")
      .map((d,i)=>({ day:i+1, createdDate:d.createdDate||"", main:d.main||"", meet:d.meet||"", company:d.company||"", status:d.status }));
    /* چک‌لیست دیگر از صفر شروع نمی‌شود: وظیفه‌های تکرارشوندهٔ ماهِ
       قبل می‌آیند با وضعیتِ صفرشده. اگر کاربر در پنجرهٔ ماه‌ها تیکش را
       برداشته باشد، هیچ‌کدام نمی‌آیند. */
    const prevTasks = state.currentMonthKey && state.monthsData[state.currentMonthKey]
      ? state.monthsData[state.currentMonthKey].tasks : [];
    /* همهٔ ماه‌ها نگاه می‌شوند، نه فقط ماهِ قبل: وظیفهٔ سه‌ماهه در
       ماهِ میانی نمی‌آید و اگر فقط ماهِ قبل ملاک بود، زنجیره‌اش پاره
       می‌شد. */
    state.tasks = monthlyCarry(state.monthsData, state.currentMonthKey, key,
                               !opts || opts.carryTasks !== false);
    state.days = carried.length ? carried : deepClone(DEFAULT_STATE.days);
    state.monthsData[key] = { tasks: state.tasks, days: state.days };
  }
  state.currentMonthKey = key;
  state.meta.month = monthName;
  state.meta.year = year;
  afterMonthChange();
}

/* هر چیزی که بعد از عوض شدنِ ماه باید دوباره کشیده شود. یک فهرست، دو
   صدازننده (عوض کردنِ ماه و تغییرِ نامش). این دنباله در دو قالب فرق
   دارد، پس هر کدام مالِ خودش را دارد. */
function afterMonthChange(){
  renderMonthSelector();
  renderChecklistAndDaily();
  renderCards(); renderCharts();
  scheduleSave();
}
{{PART:monthpop}}
{{PART:monthpopjs}}
/* ---------------- Excel mirror for Tasks / DailyPlan (all months, Month column) ---------------- */
function tasksToAOA(){
  const header = ["ماه","دسته‌بندی","وظیفه","مسئول","مهلت","وضعیت","اولویت","یادداشت"];
  const rows = [];
  const snapshot = allMonthsSnapshot();
  Object.keys(snapshot).forEach(key=>{
    const label = monthLabelOf(key);
    (snapshot[key].tasks||[]).forEach(t=> rows.push([label, t.category||"", t.task||"", t.owner||"", t.deadline||"", t.status||"", t.priority||"", t.note||""]));
  });
  return [header, ...rows];
}
function saveTasksSheet(){
  if(!dirHandle) return;
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["چک‌لیست ماهانه"] = XLSX.utils.aoa_to_sheet(tasksToAOA());
  scheduleDbWrite();
}
function daysToAOA(){
  const header = ["ماه","روز","تاریخ ثبت","وظایف اصلی","توضیحات","طرف‌حساب","وضعیت"];
  const rows = [];
  const snapshot = allMonthsSnapshot();
  Object.keys(snapshot).forEach(key=>{
    const label = monthLabelOf(key);
    (snapshot[key].days||[]).forEach(d=> rows.push([label, d.day||"", d.createdDate||"", d.main||"", d.meet||"", d.company||"", d.status||""]));
  });
  return [header, ...rows];
}
function saveDaysSheet(){
  if(!dirHandle) return;
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["برنامه روزانه"] = XLSX.utils.aoa_to_sheet(daysToAOA());
  scheduleDbWrite();
}

/* ---------------- Checklist rendering ---------------- */
function computeChecklistStats(){
  const total = state.tasks.length;
  const done = state.tasks.filter(t=>t.status==="انجام شد").length;
  const doing = state.tasks.filter(t=>t.status==="در حال انجام").length;
  const todo = state.tasks.filter(t=>t.status==="انجام نشده").length;
  const critical = state.tasks.filter(t=>t.priority==="بالا" && t.status!=="انجام شد").length;
  const pct = total ? Math.round((done/total)*100) : 0;
  return {total,done,doing,todo,critical,pct};
}
function computeDailyStats(){
  const doneDays = state.days.filter(d=>d.status==="انجام شد").length;
  const doingDays = state.days.filter(d=>d.status==="در حال انجام").length;
  const todoDays = state.days.filter(d=>d.status==="انجام نشده").length;
  const emptyDays = state.days.filter(d=>!d.status).length;
  const totalDays = state.days.length;
  return {doneDays, doingDays, todoDays, emptyDays, totalDays};
}
function renderChecklist(){
  const body = document.getElementById("checklistBody");
  if(!body) return;
  const catList = document.getElementById("taskCategoryOptions");
  if(catList){
    const uniqueCats = [...new Set([...CATEGORIES, ...state.tasks.map(t=>t.category).filter(Boolean)])];
    catList.innerHTML = uniqueCats.map(c=>`<option value="${escapeHtml(c)}">`).join("");
  }
  body.innerHTML = state.tasks.map((t,i)=>`
    <tr data-idx="${i}">
      <td>${fa(i+1)}</td>
      <td class="editable-text col-hide-s"><input type="text" data-field="category" value="${escapeHtml(t.category)}" list="taskCategoryOptions" placeholder="دسته‌بندی"></td>
      <td class="editable-text"><input type="text" data-field="task" aria-label="وظیفه" value="${escapeHtml(t.task)}"></td>
      <td class="editable-text col-hide-s"><input type="text" data-field="owner" aria-label="مسئول" value="${escapeHtml(t.owner)}"></td>
      <td data-nocp>
        <button type="button" class="date-box keep-print${t.deadline ? '' : ' empty'}${odDays(t) ? ' od' : ''}" data-idx="${i}"
                title="${odDays(t) ? escapeHtml(odTitle(odDays(t))) : 'انتخابِ روزِ مهلت'}">
          <span class="cal-ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></span>
          <span class="dv">${t.deadline ? fa(t.deadline)+' ام' : 'بی‌مهلت'}</span>
        </button>
      </td>
      <td>
        <select data-field="status" class="st-select" aria-label="وضعیت" data-st="${escapeHtml(t.status||'')}">
          ${t.status ? "" : '<option value="" selected>—</option>'}
          ${STATUS.map(s=>`<option value="${s}" ${t.status===s?"selected":""}>${s}</option>`).join("")}
        </select>
      </td>
      <td class="col-hide-s">
        <select data-field="priority" class="pr-select" aria-label="اولویت"
                data-pr="${escapeHtml(t.priority||'')}">
          ${t.priority ? "" : '<option value="" selected>—</option>'}
          ${PRIORITY.map(p=>`<option value="${p}" ${t.priority===p?"selected":""}>${p}</option>`).join("")}
        </select>
      </td>
      <td class="editable-text col-hide-s"><input type="text" data-field="note" aria-label="توضیحات" value="${escapeHtml(t.note)}"></td>
      <td class="col-hide-s"><button class="star-btn ${t.reminder && !t.reminder.fired ? 'active':''}" data-star="${i}" title="${t.reminder && !t.reminder.fired ? 'یادآور تنظیم‌شده — برای تغییر کلیک کنید':'تنظیم یادآور'}">${t.reminder && !t.reminder.fired ? '<svg class="st-ic ic-star-on" aria-hidden="true"><use href="#i-star-on"></use></svg>':'<svg class="st-ic ic-star" aria-hidden="true"><use href="#i-star"></use></svg>'}</button></td>
      <td class="clip-cell col-hide-s" data-kind="task" data-i="${i}" data-nocp>
        <button type="button" class="clip-btn" title="افزودن پیوست"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></button>
      </td>
      <td class="rep-cell col-hide-s" data-nocp>
        <select class="rep-box" data-rep="${i}" title="${repeatLabel(t)}">
          ${REPEATS.map(r=>`<option value="${r[0]}" ${repeatEvery(t)===r[0]?"selected":""}>${r[1]}</option>`).join("")}
        </select>
      </td>
      <td><button class="btn-del" data-del="${i}" title="حذف">✕</button></td>
    </tr>
  `).join("") || `<tr class="tbl-empty"><td colspan="11">
         <span class="te-ic"><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg></span>
         <div class="te-h">هنوز کاری در چک‌لیست نیست</div>
         <div class="te-p">چک‌لیستِ ماهانه کارهای تکرارشونده‌ی مالی است.<br>
           با <b>«افزودن وظیفه»</b> پایینِ جدول یکی بسازید، یا با
           <b>«بازنشانی چک‌لیست»</b> فهرستِ آماده را برگردانید.</div>
       </td></tr>`;

  /* تیکِ تکرار: بی‌رسمِ دوبارهٔ جدول، تا فهرست بالا و پایین نپرد. */
  /* مهلت: تا حالا یک کادرِ عدد بود و آدم باید می‌دانست چندمِ ماه
     چه روزی است. حالا همان تقویمی باز می‌شود که کارتابلِ فنی دارد. */
  body.querySelectorAll(".date-box").forEach(box=>{
    box.addEventListener("click", ()=>{
      const idx = parseInt(box.getAttribute("data-idx"));
      openDayPicker(box, state.tasks[idx].deadline, day=>{
        state.tasks[idx].deadline = day;
        renderChecklist(); renderCards(); renderCharts(); scheduleSave();
      });
    });
  });
  body.querySelectorAll(".rep-box").forEach(cb=>{
    cb.addEventListener("change", ()=>{
      const i = parseInt(cb.getAttribute("data-rep"));
      const ev = parseInt(cb.value, 10) || 0;
      const t = state.tasks[i];
      t.every = ev;
      t.repeat = ev > 0;                 /* دادهٔ قدیمی را هم هم‌خوان نگه می‌دارد */
      if(!t.rid) t.rid = "t-" + Math.random().toString(36).slice(2, 10);
      /* شمارشِ دوره از همین ماه شروع می‌شود، نه از ماهِ ناپیدا */
      if(!t.since) t.since = state.currentMonthKey || "";
      cb.title = repeatLabel(t);
      scheduleSave();
    });
  });
  body.querySelectorAll("[data-star]").forEach(btn=>{
    btn.addEventListener("click", ()=> openReminderSetter("task", parseInt(btn.getAttribute("data-star"))));
  });

  body.querySelectorAll("[data-field]").forEach(el=>{
    el.addEventListener("change", onTaskFieldChange);
    if(el.tagName==="INPUT") el.addEventListener("input", onTaskFieldChange);
  });
  /* تنها جدولی بود که بی‌پرسش حذف می‌کرد: یک کلیکِ ناخواسته و ردیف
     رفته بود، بی‌راهِ برگشت. بقیهٔ جدول‌های همین صفحه می‌پرسند. */
  body.querySelectorAll("[data-del]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const idx = parseInt(btn.getAttribute("data-del"));
      const name = ((state.tasks[idx]||{}).task || "").trim();
      delRow(state.tasks, idx, name ? `وظیفهٔ «${name}»` : "وظیفه",
        ()=>{ renderChecklist(); renderCards(); renderCharts(); scheduleSave(); });
    });
  });
}
function onTaskFieldChange(e){
  const tr = e.target.closest("tr");
  const idx = parseInt(tr.getAttribute("data-idx"));
  const field = e.target.getAttribute("data-field");
  let val = e.target.value;
  if(field==="deadline") val = val==="" ? "" : parseInt(val);
  state.tasks[idx][field] = val;
  renderCards(); renderCharts();
  scheduleSave();
}
function setupChecklist(){
  const addBtn = document.getElementById("addTaskBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    state.tasks.push({category:CATEGORIES[0], task:"وظیفه جدید", owner:"", deadline:1,
      status:"انجام نشده", priority:"متوسط", note:"",
      rid:"t-"+Math.random().toString(36).slice(2,10), since: state.currentMonthKey || "", every:1});
    renderChecklist(); renderCards(); renderCharts();
    scheduleSave();
  });
  const bulk = document.getElementById("bulkAddBtn");
  if(bulk) bulk.addEventListener("click", ()=>{ if(window.BULKADD) BULKADD.open(); });
  const sortBtn = document.getElementById("sortTasksBtn");
  if(sortBtn) sortBtn.addEventListener("click", ()=>{ if(window.BULKADD) BULKADD.sortNow(); });
  const resetBtn = document.getElementById("resetTasksBtn");
  if(resetBtn) resetBtn.addEventListener("click", ()=>{
    if(confirm("چک‌لیست این ماه پاک شود؟ این کار قابل بازگشت نیست.")){
      state.tasks = [];
      renderChecklist(); renderCards(); renderCharts();
      scheduleSave();
    }
  });
}

/* ---------------- Daily plan rendering ---------------- */
let dailyFilters = { status: [], company: [], createdDate: [] };
/* تقویمِ روزها (پارهٔ daycal) با همین فیلتر کار می‌کند: زدنِ یک روز
   در تقویم، همان تاریخ را در همین پالایه تیک می‌زند. یک حالت، دو
   راهِ تنظیم — وگرنه دو فیلترِ جدا روی یک ستون گیج‌کننده می‌شد. */
window.DAY_DATE = { get: ()=> dailyFilters.createdDate || [],
                    set: v => { dailyFilters.createdDate = v; } };
function renderDaily(){
  const body = document.getElementById("dailyBody");
  if(!body) return;
  const statusFilter = dailyFilters.status || [];
  const companyFilter = dailyFilters.company || [];
  /* پالایهٔ تاریخ: مقدارش با رقمِ فارسی نگه داشته می‌شود، چون همان
     چیزی است که در ستون دیده می‌شود و در فهرستِ پالایه هم همان. */
  const dateFilter = dailyFilters.createdDate || [];
  const rowsToShow = (state.days
    .map((d,i)=>({...d, idx:i}))
    .filter(d=> dateFilter.length===0 || dateFilter.includes(fa(d.createdDate||"")))
    .filter(d=> statusFilter.length===0 || statusFilter.includes(d.status))
    .filter(d=> companyFilter.length===0 || companyFilter.includes(d.company||"")));
  /* فهرستِ تاریخ‌ها، مرتب و بی‌تکرار */
  const msfDateEl = document.getElementById("msfDailyDate");
  if(msfDateEl) renderMultiFilter(msfDateEl,
    [...new Set(state.days.map(d=> d.createdDate).filter(Boolean))].sort().map(v=> fa(v)),
    dailyFilters, "createdDate", renderDaily);
  const msfStatusEl = document.getElementById("msfDailyStatus");
  if(msfStatusEl) renderMultiFilter(msfStatusEl, STATUS, dailyFilters, "status", renderDaily);
  const msfPartyEl = document.getElementById("msfDailyParty");
  if(msfPartyEl) renderMultiFilter(msfPartyEl, state.days.map(d=>d.company).filter(Boolean), dailyFilters, "company", renderDaily);

  /* امروز کدام ردیف است، و راهنما کجا لازم است — توضیحش در جزوِ
     tidycss. متنِ راهنما در همهٔ ردیف‌های خالی تکرار می‌شد؛ حالا
     فقط جایی می‌آید که آدم می‌خواهد تویش بنویسد. */
  const todayStr = getTodayJalaliStr();
  const isToday = d => String(d.createdDate||"") === todayStr;
  const emptyRow = d => !(d.main||d.meet||d.company||d.status);
  let hintIdx = rowsToShow.findIndex(d=> isToday(d) && emptyRow(d));
  if(hintIdx < 0) hintIdx = rowsToShow.findIndex(emptyRow);

  body.innerHTML = rowsToShow.map((d,displayIdx)=>`
    <tr data-idx="${d.idx}"${isToday(d)?' class="is-today"':''}>
      <td><strong>${fa(displayIdx+1)}</strong></td>
      <td class="daily-date-cell col-hide-s" title="تاریخِ ثبتِ این ردیف">${escapeHtml(fa(d.createdDate||"—"))}${isToday(d)?'<span class="today-tag">امروز</span>':''}</td>
      <td class="editable-text"><input type="text" data-field="main" aria-label="وظایف اصلی" value="${escapeHtml(d.main)}"${displayIdx===hintIdx?' placeholder="وظایف اصلی امروز"':''}></td>
      <td class="editable-text col-hide-s"><input type="text" data-field="meet" aria-label="توضیحات" value="${escapeHtml(d.meet)}"${displayIdx===hintIdx?' placeholder="توضیحات"':''}></td>
      <td class="editable-text col-hide-s"><input type="text" data-field="company" aria-label="نام طرف‌حساب" value="${escapeHtml(d.company||'')}"${displayIdx===hintIdx?' placeholder="نام طرف‌حساب"':''} list="dailyPartyOptions"></td>
      <td>
        <select data-field="status" class="st-select" aria-label="وضعیت" data-st="${escapeHtml(d.status||'')}">
          <option value="" ${d.status===""?"selected":""}>—</option>
          ${STATUS.map(s=>`<option value="${s}" ${d.status===s?"selected":""}>${s}</option>`).join("")}
        </select>
      </td>
      <td class="daily-date-cell daily-done-cell col-hide-s${d.doneDate?' on':''}"
          contenteditable="true" data-field="doneDate" data-date
          data-val="${escapeHtml(fa(d.doneDate||""))}"
          title="تاریخِ انجام — برای تغییر کلیک کنید">${escapeHtml(fa(d.doneDate||""))}</td>
      <td class="col-hide-s"><button class="star-btn ${d.reminder && !d.reminder.fired ? 'active':''}" data-day-star="${d.idx}" title="${d.reminder && !d.reminder.fired ? 'یادآور تنظیم‌شده — برای تغییر کلیک کنید':'تنظیم یادآور'}">${d.reminder && !d.reminder.fired ? '<svg class="st-ic ic-star-on" aria-hidden="true"><use href="#i-star-on"></use></svg>':'<svg class="st-ic ic-star" aria-hidden="true"><use href="#i-star"></use></svg>'}</button></td>
      <td class="clip-cell col-hide-s" data-kind="day" data-i="${d.idx}" data-nocp>
        <button type="button" class="clip-btn" title="افزودن پیوست"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></button>
      </td>
      <td><button class="btn-del" data-remove-day="${d.idx}" title="حذف این ردیف">✕</button></td>
    </tr>
  `).join("") || (state.days.length
    ? `<tr><td colspan="10" style="color:var(--ink-faint);">موردی با این وضعیت پیدا نشد</td></tr>`
    : `<tr class="tbl-empty"><td colspan="10">
         <span class="te-ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></span>
         <div class="te-h">برنامهٔ این ماه هنوز خالی است</div>
         <div class="te-p">هر روز یک ردیف: کارِ اصلی، توضیحات، و طرف‌حساب.<br>
           با <b>«افزودن روز»</b> پایینِ همین جدول شروع کنید.</div>
       </td></tr>`);

  const partyNames = partiesData.map(p=>p.name);
  const dl = document.getElementById("dailyPartyOptions");
  if(dl) dl.innerHTML = partyNames.map(n=>`<option value="${escapeHtml(n)}">`).join("");

  body.querySelectorAll("[data-day-star]").forEach(btn=>{
    btn.addEventListener("click", ()=> openReminderSetter("day", parseInt(btn.getAttribute("data-day-star"))));
  });

  body.querySelectorAll("[data-field]").forEach(el=>{
    el.addEventListener("change", onDayFieldChange);
    if(el.tagName==="INPUT") el.addEventListener("input", onDayFieldChange);
    /* خانهٔ تاریخِ انجام contenteditable است: change نمی‌دهد. تقویم
       پس از انتخاب، input و بعد blur می‌فرستد — دومی روی خودِ خانه
       است و بالا نمی‌آید، پس باید همین‌جا شنیده شود. */
    else if(el.isContentEditable) el.addEventListener("blur", onDayFieldChange);
  });
  body.querySelectorAll("[data-remove-day]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const idx = parseInt(btn.getAttribute("data-remove-day"));
      const nm = ((state.days[idx]||{}).main || "").trim();
      delRow(state.days, idx, nm ? `روزِ «${nm}»` : "این ردیف از برنامه",
        ()=>{ renderDaily(); renderCharts(); scheduleSave(); });
    });
  });
  /* نشانِ «این روز» بالای جدول: چه فیلتر از تقویم آمده باشد چه از
     پالایهٔ ستونِ تاریخ، همین‌جا تازه می‌شود. */
  if(window.DAYCAL) DAYCAL.refresh();
}
function addDayRow(){
  const maxDay = state.days.reduce((m,d)=> Math.max(m, parseInt(d.day)||0), 0);
  state.days.push({ day: maxDay+1, createdDate: getTodayJalaliStr(), main:"", meet:"", company:"", status:"", doneDate:"" });
  renderDaily();
  scheduleSave();
}
function onDayFieldChange(e){
  /* خانهٔ تاریخِ انجام روی blur ذخیره می‌شود، و رندرِ دوباره همان خانه
     را از صفحه برمی‌دارد — برداشتنِ خانه‌ای که فوکوس دارد، خودش یک
     blur می‌فرستد. آن blur متنِ قدیمی را حمل می‌کند و روی چیزی که
     همین حالا نوشته شده می‌نویسد.

     دیده شد: تاریخ را دستی گذاشتم، بعد وضعیت را «انجام شد» کردم؛
     تاریخِ امروز نشست و بلافاصله همان تاریخِ قبلی رویش نوشته شد.
     خانه‌ای که دیگر در صفحه نیست، حرفی برای گفتن ندارد. */
  if(e.type === "blur" && !e.target.isConnected) return;
  /* و خانه‌ای که چیزی در آن عوض نشده هم حرفی ندارد. data-val همان
     چیزی است که موقعِ کشیدنِ جدول در خانه نوشته شد؛ تا وقتی متن با
     آن یکی است، این blur فقط «از خانه رفتم بیرون» را می‌گوید. */
  if(e.target.isContentEditable &&
     e.target.textContent.trim() === (e.target.getAttribute("data-val") || "")) return;
  const tr = e.target.closest("tr");
  const idx = parseInt(tr.getAttribute("data-idx"));
  const field = e.target.getAttribute("data-field");
  const row = state.days[idx];
  if(!row) return;
  const was = row[field];
  /* خانه‌ها یک جور نیستند: input و select مقدارشان در value است و
     خانهٔ تاریخِ انجام در متنِ خودش. */
  const val = e.target.isContentEditable
    ? e.target.textContent.trim()
    : e.target.value;
  row[field] = val;
  if(e.target.isContentEditable) e.target.setAttribute("data-val", val);
  /* رنگِ سبزِ خانه با خودِ تاریخ یکی بماند، بی آنکه کلِ جدول از نو
     کشیده شود و نشانه‌گرِ کسی بپرد. */
  if(field === "doneDate") e.target.classList.toggle("on", !!val);
  /* تاریخِ ایجاد، اولین باری که چیزی در ردیف نوشته می‌شود.

     ایرادی که گزارش شد همین بود: ردیف‌های آمادهٔ ماه (و ماه‌های تازه)
     با تاریخِ خالی ساخته می‌شوند و فقط ردیفی که با دکمهٔ «افزودن»
     می‌آمد تاریخ می‌گرفت. پس در بعضی کارتابل‌ها ستونِ تاریخ خط تیره
     می‌ماند. حالا هر ردیفی که پر شود، همان لحظه تاریخ می‌خورد — و اگر
     از قبل تاریخ داشته باشد دست نمی‌خورد. */
  if(!String(row.createdDate || "").trim() && String(val || "").trim())
    row.createdDate = getTodayJalaliStr();
  /* تاریخِ انجام خودش می‌افتد: همان لحظه‌ای که کار «انجام شد» می‌شود.
     و اگر کار دوباره باز شود پاک می‌شود — تاریخِ انجام برای کاری که
     هنوز تمام نشده دروغ است. همان قاعده‌ای که بخش‌های مشترک دارند.
     ولی دستی هم می‌شود عوضش کرد: کاری که دیروز تمام شده و امروز
     تیک می‌خورَد، تاریخِ امروز را می‌گیرد و آن غلط است. خانه تقویمِ
     شمسیِ همین برنامه را باز می‌کند، همان که ستونِ تاریخِ فاکتورها
     دارد. خالی‌کردنش هم آزاد است.

     تاریخِ دستی وضعیت را عوض نمی‌کند: اگر کسی تاریخ بگذارد ولی
     وضعیت را «انجام شد» نکند، ما از طرفش تصمیم نمی‌گیریم. فقط
     برعکسش خودکار است، چون تاریخِ انجام برای کاری که دوباره باز
     شده دروغ است. */
  if(field === "status"){
    const isDone = v => String(v == null ? "" : v).trim() === "انجام شد";
    if(isDone(row.status) && !isDone(was)) row.doneDate = fa(getTodayJalaliStr());
    else if(!isDone(row.status) && isDone(was)) row.doneDate = "";
    renderCharts();
    /* دوباره می‌کشیم تا تاریخِ تازه همان لحظه دیده شود. فقط برای
       وضعیت، چون این یکی <select> است و نشانه‌گرِ کسی را نمی‌پراند. */
    renderDaily();
  }
  scheduleSave();
}
function setupDaily(){
  const addBtn = document.getElementById("addDayRowBtn");
  if(addBtn) addBtn.addEventListener("click", addDayRow);
}
function renderChecklistAndDaily(){
  renderChecklist();
  renderDaily();
}


/* ================= Dashboard ================= */
let charts = {};
function destroyChart(key){ if(charts[key]){ charts[key].destroy(); delete charts[key]; } }

/* ---------- سررسیدی که گذشته ----------
   «معوق» تا امروز فقط یک وضعیتِ دستی بود: فاکتوری که سررسیدش رد
   شده بود، تا وقتی کسی خودش وضعیتش را عوض نکند، هیچ‌جا شمرده
   نمی‌شد. همان حفره‌ای که در کارها بسته شد، این‌جا برای پول باز
   بود — و این یکی گران‌تر تمام می‌شود.

   مانده‌دار بودن شرط است: فاکتورِ تسویه‌شده هرچقدر هم سررسیدش
   گذشته باشد، کاری با کسی ندارد. */
function remainOf(x){ return Math.max(0, (x.amount||0) - (x.paid||0)); }
function invoiceLate(i){ return i && remainOf(i) > 0 ? odPastDate(i.dueDate) : 0; }
function payableLate(p){ return p && remainOf(p) > 0 ? odPastDate(p.dueDate) : 0; }
function lateInvoices(){ return (invoicesData||[]).filter(i=> invoiceLate(i) > 0); }
function latePayables(){ return (payablesData||[]).filter(p=> payableLate(p) > 0); }

/* خط‌های اضافیِ نوارِ خبر — موتورش در جزوِ overdue است. */
function odMoreLines(){
  const out = [];
  const inv = lateInvoices().length, pay = latePayables().length;
  if(inv) out.push({ icon:'<svg class="st-ic ic-receipt" aria-hidden="true"><use href="#i-receipt"></use></svg>',
                     html:"<b>"+PLU.n(inv,"فاکتور")+"</b> "+PLU.pick(inv,"سررسیدش","سررسیدشان")+
                          " گذشته و هنوز وصول "+PLU.pick(inv,"نشده","نشده‌اند")+".",
                     btn:PLU.pick(inv,"دیدنش","دیدنشان"), view:"invoices" });
  if(pay) out.push({ icon:'<svg class="st-ic ic-card" aria-hidden="true"><use href="#i-card"></use></svg>',
                     html:"<b>"+PLU.n(pay,"بدهی")+"</b> "+PLU.pick(pay,"سررسیدش","سررسیدشان")+
                          " گذشته و هنوز پرداخت "+PLU.pick(pay,"نشده","نشده‌اند")+".",
                     btn:PLU.pick(pay,"دیدنش","دیدنشان"), view:"payables" });
  return out;
}

function computeFinanceStats(){
  const totalReceivable = invoicesData.filter(i=>i.status!=="پرداخت‌شده").reduce((s,i)=>s+Math.max(0,(i.amount||0)-(i.paid||0)),0);
  const totalPayable = payablesData.filter(p=>p.status!=="پرداخت‌شده").reduce((s,p)=>s+Math.max(0,(p.amount||0)-(p.paid||0)),0);
  const totalCash = bankData.reduce((s,b)=>s+(b.balance||0),0);
  const totalExpenses = expensesData.reduce((s,e)=>s+(e.amount||0),0);
  /* «معوق» یعنی یا خودِ کاربر گفته، یا سررسیدش گذشته و مانده دارد.
     پیش از این فقط حالتِ اول شمرده می‌شد. */
  const overdueInvoices = invoicesData.filter(i=> i.status==="معوق" || invoiceLate(i) > 0).length;
  const overduePayables = payablesData.filter(p=> p.status==="معوق" || payableLate(p) > 0).length;
  return { totalReceivable, totalPayable, totalCash, totalExpenses, overdueInvoices, overduePayables };
}

function renderDashHero(){
  const el = document.getElementById("dashHero");
  if(!el) return;
  const hour = new Date().getHours();
  let greet = "شب بخیر";
  if(hour>=5 && hour<12) greet = "صبح بخیر";
  else if(hour>=12 && hour<17) greet = "ظهرتون بخیر";
  else if(hour>=17 && hour<21) greet = "عصر بخیر";
  const todayStr = getTodayJalaliStr();
  const parts = todayStr.split("/");
  const monthNames = ["فروردین","اردیبهشت","خرداد","تیر","مرداد","شهریور","مهر","آبان","آذر","دی","بهمن","اسفند"];
  const monthName = parts[1] ? monthNames[parseInt(parts[1],10)-1] : "";
  /* نوارِ «کجای ماهی» وسطِ قاب می‌نشیند — همان‌جایی که خالی بود و چشم
     اول رویش می‌افتاد. در کارتابلِ مالی «پیشرفت» یعنی وصولِ مطالبات:
     چقدر از آن‌چه فاکتور شده گرفته شده، کنارِ این‌که چقدر از ماه گذشته. */
  const billed = invoicesData.reduce((t,i)=> t + Math.max(0, i.amount||0), 0);
  const got = invoicesData.reduce((t,i)=> t + Math.min(Math.max(0, i.paid||0), Math.max(0, i.amount||0)), 0);
  const pace = typeof paceHtml === "function"
    ? paceHtml(got, billed,
        parseInt(parts[0],10), parseInt(parts[1],10), parseInt(parts[2],10),
        { foot: shortMoney(got) + " از " + shortMoney(billed) + " تومان وصول شده",
          full: "همه وصول شد" })
    : "";
  el.innerHTML = `
    <div>
      <div class="dh-greet">${greet}، ${window.KARTABL_NAME}</div>
      <div class="dh-sub">خلاصه‌ی وضعیت مالی امروز و این ماه، همه‌جا یک نگاه</div>
    </div>
    ${pace}
    <div class="dh-date">امروز<b>${parts[2]?fa(parts[2]):""} ${monthName} ${parts[0]?fa(parts[0]):""}</b></div>
  `;
  updateLiveClock();
}

/* آیکنِ برداری از همان اسپرایتِ نوارِ کنار — یک زبان در کلِ صفحه،
   و بی‌شکلکِ سیستمی که هر جا یک شکل است. */
function statIcon(id){
  return '<svg class="st-ic ic-' + id.slice(2) + '" aria-hidden="true">' +
         '<use href="#' + id + '"></use></svg>';
}

function renderCards(){
  const s = computeFinanceStats();
  const wrap = document.getElementById("statCards");
  if(!wrap) return;
  /* چهار کارتِ مبلغ تا دیروز چهار رنگِ مختلف داشتند — فیروزه‌ای،
     کهربایی، بنفش، سبز — و رنگ هیچ نمی‌گفت، فقط تزیین بود. مبلغ
     اندازه است، نه وضعیت؛ پس خنثی‌اند. رنگ فقط برای دو کارتِ «معوق»
     می‌مانَد که واقعاً وضعیت می‌گویند — همان قاعده‌ای که کارتابلِ فنی
     هم دارد. */
  /* «۰ تومان» وقتی هیچ ردیفی نیست، عدد نیست — یعنی «هنوز چیزی
     ننوشته‌ای». دو چیزِ متفاوت‌اند و کارتابلِ تازه با چهار صفرِ پشتِ
     هم خودش را فقیر نشان می‌داد. پس اگر منبع خالی است، کارت خطِ تیره
     می‌شود و راهِ نوشتن را می‌دهد. */
  const money = (ic, label, val, src, view, empty) => {
    if (src && !src.length && window.FIRSTRUN)
      return FIRSTRUN.card({ icon: ic, label: label, view: view, empty: empty, cta: "افزودن" });
    return `<div class="stat plain">
       <div class="stat-head"><span class="stat-ic">${statIcon(ic)}</span><span class="stat-lbl">${label}</span></div>
       <div class="stat-val">${formatMoney(val)}</div>
       <div class="stat-sub">تومان</div>
     </div>`;
  };

  /* «معوق» اندازه نیست، وضعیت است: صفرِ آن خبر خوب است و نباید قرمز
     نشان داده شود. رنگ هم تنها نشانه نیست — آیکن و متن هم هست. */
  const overdue = (label, count, clearText) => {
    const alert = count > 0;
    return `<div class="stat ${alert ? "is-alert" : "is-clear"}">
       <div class="stat-head"><span class="stat-ic">${statIcon(alert ? "i-flag" : "i-done")}</span><span class="stat-lbl">${label}</span></div>
       <div class="stat-val">${fa(count)}</div>
       <div class="stat-sub">${alert ? "نیاز به پیگیری" : clearText}</div>
     </div>`;
  };

  wrap.innerHTML =
    money("i-receipt", "کل مطالبات باز", s.totalReceivable,
          invoicesData, "invoices", "هنوز فاکتوری ثبت نشده") +
    money("i-card", "کل بدهی باز", s.totalPayable,
          payablesData, "payables", "هنوز بدهی‌ای ثبت نشده") +
    money("i-calc", "جمع هزینه‌های ثبت‌شده", s.totalExpenses,
          expensesData, "expenses", "هنوز هزینه‌ای ثبت نشده") +
    money("i-bank", "موجودی نقدی کل", s.totalCash,
          bankData, "bank", "هنوز حسابی ثبت نشده") +
    overdue("فاکتورهای معوق", s.overdueInvoices, "همه به‌موقع") +
    overdue("بدهی‌های معوق",  s.overduePayables, "چیزی عقب نیفتاده");

  /* نوارِ شروع فقط وقتی می‌آید که هیچ‌کدام از دفترها چیزی ندارند. با
     اولین ردیف خودش می‌رود و دیگر دیده نمی‌شود. */
  try {
    const bare = !invoicesData.length && !payablesData.length &&
                 !expensesData.length && !bankData.length;
    if (window.FIRSTRUN) {
      if (bare) FIRSTRUN.strip("firstRun", "از کجا شروع کنیم؟",
        "کارتابل خالی است. با یکی از این‌ها شروع کنید؛ این نوار با اولین ردیف خودش می‌رود.", [
        { view: "invoices", icon: "i-receipt", title: "یک فاکتور بنویسید",
          note: "طلبی که از کسی دارید" },
        { view: "payables", icon: "i-card", title: "یک بدهی بنویسید",
          note: "چیزی که باید بپردازید" },
        { view: "bank", icon: "i-bank", title: "حساب بانکی‌تان را بگذارید",
          note: "تا موجودی را یک‌جا ببینید" }
      ]);
      else FIRSTRUN.hide("firstRun");
    }
  } catch (e) { }

  /* نوارِ وصول هم از همین داده می‌خواند؛ هر جا کارت‌ها تازه می‌شوند
     آن هم تازه شود، وگرنه قابِ بالا و کارت‌های پایین دو حرف می‌زنند. */
  renderDashHero();
}
{{PART:charttone}}
/* ---------------- نمودارهای داشبورد ----------------
   این دو فهرست تنها چیزی است که موتورِ «چیدنِ نمودارها» از کارتابل
   می‌خواهد: نمودارهای آماده‌اش، و جدول‌هایی که می‌شود از رویشان
   نمودار ساخت. موتور خودش در جزوِ chartcfg است و با کارتابلِ فنی
   یکی است. */
window.CHART_BUILT = [
  { id:"chk",     canvas:"chartChecklistStatus", label:"وضعیت وظایف چک‌لیست" },
  { id:"daily",   canvas:"chartDailyStatus",     label:"وضعیت برنامه روزانه" },
  { id:"inv",     canvas:"chartInvoiceStatus",   label:"وضعیت فاکتورها" },
  { id:"pay",     canvas:"chartPayableStatus",   label:"وضعیت بدهی‌ها" },
  { id:"expcat",  canvas:"chartExpenseCategory", label:"هزینه‌ها بر اساس دسته‌بندی" },
  { id:"budget",  canvas:"chartBudgetVsActual",  label:"بودجه در مقابل هزینه" },
  { id:"bank",    canvas:"chartBankBalances",    label:"موجودی حساب‌های بانکی" },
  { id:"debtors", canvas:"chartTopDebtors",      label:"بیشترین مطالبات به تفکیک مشتری" }
];

window.CHART_SRC = [
  { id:"tasks", label:"چک‌لیست ماهانه",
    rows:()=> (state && state.tasks) || [],
    fields:[{k:"category",label:"دسته‌بندی"},{k:"status",label:"وضعیت"},
            {k:"priority",label:"اولویت"},{k:"owner",label:"مسئول"},
            {k:"deadline",label:"روزِ مهلت"}],
    nums:[] },
  { id:"days", label:"برنامهٔ روزانه",
    rows:()=> (state && state.days) || [],
    fields:[{k:"status",label:"وضعیت"},{k:"company",label:"طرف‌حساب"},
            {k:"meet",label:"جلسه"},{k:"main",label:"کارِ اصلی"}],
    nums:[] },
  { id:"invoices", label:"اسناد دریافتنی از مشتری",
    rows:()=> invoicesData || [],
    fields:[{k:"status",label:"وضعیت"},{k:"customer",label:"مشتری"},
            {k:"enteredBy",label:"واردکننده"},{k:"dueDate",label:"سررسید"},
            {k:"date",label:"تاریخ"}],
    nums:[{k:"amount",label:"مبلغ کل"},{k:"paid",label:"پرداخت‌شده"}] },
  { id:"payables", label:"بدهی‌ها و پرداخت‌ها",
    rows:()=> payablesData || [],
    fields:[{k:"beneficiary",label:"ذی‌نفع"},{k:"project",label:"پروژه"},
            {k:"subject",label:"موضوع"},{k:"dueDate",label:"سررسید"},
            {k:"enteredBy",label:"واردکننده"}],
    nums:[{k:"amount",label:"مبلغ"}] },
  { id:"expenses", label:"منابع و مصارف",
    rows:()=> expensesData || [],
    fields:[{k:"category",label:"دسته‌بندی"},{k:"type",label:"نوع"},
            {k:"paymentMethod",label:"روشِ پرداخت"},{k:"date",label:"تاریخ"},
            {k:"enteredBy",label:"واردکننده"}],
    nums:[{k:"amount",label:"مبلغ"}] },
  { id:"bank", label:"حساب‌های بانکی",
    rows:()=> bankData || [],
    fields:[{k:"bank",label:"بانک"},{k:"accountName",label:"عنوان حساب"}],
    nums:[{k:"balance",label:"موجودی"}] },
  { id:"parties", label:"طرف‌حساب‌ها",
    rows:()=> partiesData || [],
    fields:[{k:"type",label:"نوع"},{k:"contact",label:"رابط"},{k:"name",label:"نام"}],
    nums:[] },
  { id:"budget", label:"بودجه‌بندی ماهانه",
    rows:()=> budgetData || [],
    fields:[{k:"category",label:"دسته‌بندی"},{k:"period",label:"دوره"}],
    nums:[{k:"budgetAmount",label:"بودجه"},{k:"actualAmount",label:"واقعی"}] }
];

async function renderCharts(){
  const ok = await chartLibPromise;
  const ids = ["chartChecklistStatus","chartDailyStatus","chartInvoiceStatus","chartPayableStatus","chartExpenseCategory","chartBudgetVsActual","chartBankBalances","chartTopDebtors"];
  /* پنهان‌کردنِ نمودارهای خاموش به Chart.js کاری ندارد، پس پیش از
     بررسیِ کتابخانه انجام می‌شود تا اگر هم نیامد درست بماند. */
  try{ applyBuiltinCharts(); }catch(e){ console.error('[چیدنِ نمودارها]', e); }
  try{ renderOverdueBar(); }catch(e){ console.error('[نوارِ عقب‌افتاده]', e); }
  if(!ok){
    ids.forEach(id=>{
      const el = document.getElementById(id);
      if(el) el.parentElement.innerHTML = `<p style="color:var(--ink-faint); font-size:12px;">نمودار بارگذاری نشد (اینترنت را بررسی کنید).</p>`;
    });
    return;
  }

  destroyChart("checklistStatus");
  (function(){
    const s = computeChecklistStats();
    charts.checklistStatus = new Chart(document.getElementById("chartChecklistStatus"), {
      type:"doughnut",
      data:{ labels:["انجام شد","در حال انجام","انجام نشده"], datasets:[{
        data:[s.done, s.doing, s.todo],
        backgroundColor:[chartTone().done, chartTone().doing, chartTone().todo],
        hoverBackgroundColor:chartHover([chartTone().done, chartTone().doing, chartTone().todo]),
        borderColor:chartTone().surface, borderWidth:2, hoverOffset:12
      }] },
      options:{
        layout:{padding:14}, cutout:"58%",
        plugins:{ legend:{position:"bottom", labels:{font:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}}},
          tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+ctx.label+": "+fa(ctx.parsed)} } },
        animation:{animateScale:true}, onHover:chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          const displayLabels = ["انجام شد","در حال انجام","انجام نشده"];
          const idx = elements[0].index;
          const items = state.tasks.filter(t=>t.status===displayLabels[idx]);
          openChartModal("چک‌لیست ماهانه — "+displayLabels[idx], "✅", items, renderTaskModalItem);
        }
      }
    });
  })();

  destroyChart("dailyStatus");
  (function(){
    const d = computeDailyStats();
    charts.dailyStatus = new Chart(document.getElementById("chartDailyStatus"), {
      type:"doughnut",
      data:{ labels:["انجام شد","در حال انجام","انجام نشده","بدون وضعیت"], datasets:[{
        data:[d.doneDays, d.doingDays, d.todoDays, d.emptyDays],
        backgroundColor:[chartTone().done, chartTone().doing, chartTone().todo, chartTone().none],
        hoverBackgroundColor:chartHover([chartTone().done, chartTone().doing, chartTone().todo, chartTone().none]),
        borderColor:chartTone().surface, borderWidth:2, hoverOffset:12
      }] },
      options:{
        layout:{padding:14}, cutout:"58%",
        plugins:{ legend:{position:"bottom", labels:{font:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}}},
          tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+ctx.label+": "+fa(ctx.parsed)+" روز"} } },
        animation:{animateScale:true}, onHover:chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          const displayLabels = ["انجام شد","در حال انجام","انجام نشده","بدون وضعیت"];
          const idx = elements[0].index;
          const items = idx===3 ? state.days.filter(dd=>!dd.status) : state.days.filter(dd=>dd.status===displayLabels[idx]);
          openChartModal("برنامه روزانه — "+displayLabels[idx], "🗓️", items, renderDayModalItem);
        }
      }
    });
  })();

  destroyChart("invoiceStatus");
  (function(){
    const counts = INVOICE_STATUS.map(s=> invoicesData.filter(i=>i.status===s).length);
    charts.invoiceStatus = new Chart(document.getElementById("chartInvoiceStatus"), {
      type:"doughnut",
      data:{ labels:INVOICE_STATUS, datasets:[{
        data:counts, backgroundColor:[chartTone().done, chartTone().todo, chartTone().bad],
        hoverBackgroundColor:chartHover([chartTone().done, chartTone().todo, chartTone().bad]),
        borderColor:chartTone().surface, borderWidth:2, hoverOffset:12
      }] },
      options:{
        layout:{padding:14}, cutout:"58%",
        plugins:{ legend:{position:"bottom", labels:{font:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}}},
          tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+ctx.label+": "+fa(ctx.parsed)} } },
        animation:{animateScale:true}, onHover:chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          const status = INVOICE_STATUS[elements[0].index];
          openChartModal("فاکتورها — "+status, "🧾", invoicesData.filter(i=>i.status===status), renderInvoiceModalItem);
        }
      }
    });
  })();

  destroyChart("payableStatus");
  (function(){
    const projects = [...new Set(payablesData.map(p=>p.project||"بدون پروژه"))];
    const sums = projects.map(pr=> payablesData.filter(p=>(p.project||"بدون پروژه")===pr).reduce((s,p)=>s+(p.amount||0),0));
    charts.payableStatus = new Chart(document.getElementById("chartPayableStatus"), {
      type:"bar",
      data:{ labels:projects, datasets:[{ data:sums, backgroundColor:chartTone().cat[0], hoverBackgroundColor:chartHover([chartTone().cat[0]])[0], borderRadius:4 }] },
      options:{
        indexAxis:"y",
        plugins:{ legend:{display:false}, tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+formatMoney(ctx.parsed.x)} } },
        scales:{ x:{ ticks:{ callback:v=>chartShort(v) } }, y:{ ticks:{ autoSkip:false, font:{family:"Vazirmatn, Tahoma, Arial, sans-serif", size:11} } } },
        onHover:chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          const project = projects[elements[0].index];
          openChartModal("بدهی‌ها — پروژه‌ی "+project, "💳", payablesData.filter(p=>(p.project||"بدون پروژه")===project), renderPayableModalItem);
        }
      }
    });
  })();

  destroyChart("expenseCategory");
  (function(){
    const cats = [...new Set(expensesData.map(e=>e.category).filter(Boolean))];
    const sums = cats.map(c=> expensesData.filter(e=>e.category===c).reduce((s,e)=>s+(e.amount||0),0));
    charts.expenseCategory = new Chart(document.getElementById("chartExpenseCategory"), {
      type:"bar",
      data:{ labels:cats, datasets:[{ data:sums, backgroundColor:chartTone().cat[0], hoverBackgroundColor:chartHover([chartTone().cat[0]])[0], borderRadius:4 }] },
      options:{
        indexAxis:"y",
        plugins:{ legend:{display:false}, tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+formatMoney(ctx.parsed.x)} } },
        scales:{ x:{ ticks:{ callback:v=>chartShort(v) } }, y:{ ticks:{ autoSkip:false, font:{family:"Vazirmatn, Tahoma, Arial, sans-serif", size:11} } } },
        onHover:chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          const cat = cats[elements[0].index];
          openChartModal("هزینه‌ها — "+cat, "🧮", expensesData.filter(e=>e.category===cat), renderExpenseModalItem);
        }
      }
    });
  })();

  destroyChart("budgetVsActual");
  (function(){
    const cats = [...new Set(budgetData.map(b=>b.category).filter(Boolean))];
    const budgetSums = cats.map(c=> budgetData.filter(b=>b.category===c).reduce((s,b)=>s+(b.budgetAmount||0),0));
    const actualSums = cats.map(c=> budgetData.filter(b=>b.category===c).reduce((s,b)=>s+(b.actualAmount||0),0));
    charts.budgetVsActual = new Chart(document.getElementById("chartBudgetVsActual"), {
      type:"bar",
      data:{ labels:cats, datasets:[
        { label:"بودجه", data:budgetSums, backgroundColor:chartTone().cat[0], borderRadius:4 },
        { label:"هزینه‌ی واقعی", data:actualSums, backgroundColor:chartTone().cat[1], borderRadius:4 }
      ] },
      options:{
        plugins:{ legend:{position:"bottom", labels:{font:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}}},
          tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+ctx.dataset.label+": "+formatMoney(ctx.parsed.y)} } },
        scales:{ y:{ ticks:{ callback:v=>chartShort(v) } }, x:{ ticks:{ autoSkip:false, font:{family:"Vazirmatn, Tahoma, Arial, sans-serif"} } } }
      }
    });
  })();

  destroyChart("bankBalances");
  (function(){
    charts.bankBalances = new Chart(document.getElementById("chartBankBalances"), {
      type:"bar",
      data:{ labels:bankData.map(b=>b.accountName), datasets:[{ data:bankData.map(b=>b.balance||0), backgroundColor:chartTone().cat[0], hoverBackgroundColor:chartHover([chartTone().cat[0]])[0], borderRadius:4 }] },
      options:{
        indexAxis:"y",
        plugins:{ legend:{display:false}, tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+formatMoney(ctx.parsed.x)} } },
        scales:{ x:{ ticks:{ callback:v=>chartShort(v) } }, y:{ ticks:{ autoSkip:false, font:{family:"Vazirmatn, Tahoma, Arial, sans-serif", size:11} } } }
      }
    });
  })();

  destroyChart("topDebtors");
  (function(){
    const byCustomer = {};
    invoicesData.filter(i=>i.status!=="پرداخت‌شده").forEach(i=>{
      byCustomer[i.customer] = (byCustomer[i.customer]||0) + Math.max(0,(i.amount||0)-(i.paid||0));
    });
    const paired = Object.entries(byCustomer).map(([customer,remaining])=>({customer,remaining})).sort((a,b)=>b.remaining-a.remaining).slice(0,8);
    charts.topDebtors = new Chart(document.getElementById("chartTopDebtors"), {
      type:"bar",
      data:{ labels:paired.map(p=>p.customer), datasets:[{ data:paired.map(p=>p.remaining), backgroundColor:chartTone().cat[0], hoverBackgroundColor:chartHover([chartTone().cat[0]])[0], borderRadius:4 }] },
      options:{
        indexAxis:"y",
        plugins:{ legend:{display:false}, tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+formatMoney(ctx.parsed.x)} } },
        scales:{ x:{ ticks:{ callback:v=>chartShort(v) } }, y:{ ticks:{ autoSkip:false, font:{family:"Vazirmatn, Tahoma, Arial, sans-serif", size:11} } } },
        onHover:chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          openChartModal("مطالبات باز", "👥", [paired[elements[0].index]], renderDebtorModalItem);
        }
      }
    });
  })();
  try{ renderCustomCharts(); }catch(e){ console.error('[نمودارهای دلخواه]', e); }
}

function renderEverything(){
  renderDashHero();
  renderCards();
  renderCharts();
  renderChecklistAndDaily();
  renderParties();
  renderInvoices();
  renderPayables();
  renderPayableNotes();
  renderReceivableNotes();
  renderExpenses();
  renderBank();
  renderBudget();
  try{ if(window.PING) PING.wire(); }catch(e){ console.error(e); }
  try{ if(window.LEDGER) LEDGER.renderAll(); }catch(e){ console.error(e); }
  try{ if(window.STUDY) STUDY.render(); }catch(e){ console.error(e); }
}
{{PART:noautofill}}
/* ================= Navigation & init ================= */
function setupNav(){
  document.querySelectorAll(".navbtn").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      document.querySelectorAll(".navbtn").forEach(b=>b.classList.remove("active"));
      btn.classList.add("active");
      const view = btn.getAttribute("data-view");
      document.querySelectorAll(".view").forEach(v=>v.classList.remove("active"));
      document.getElementById("view-"+view).classList.add("active");
      if(view==="dashboard"){ renderDashHero(); renderCards(); renderCharts(); renderOverdueBar(); }
      if(view==="settings"){ renderChartSettings(); wireChartSettings(); }
      /* بخش شخصی هر بار که باز می‌شود دوباره کشیده می‌شود: اگر قفل باشد
         صفحهٔ رمز و اگر باز باشد محتوایش. */
      if(view==="personal") renderPersonalView();
      if(view==="cal"){ try{ CAL.init(); CAL.render(); }catch(e){} }
      if(view==="zip"){ try{ ZIPPER.wire(); }catch(e){} }
      if(view==="iban"){ try{ IBAN.wire(); }catch(e){} }
      /* قیمت‌ها فقط وقتی بیرون را می‌زنند که همین بخش باز باشد؛
         با رفتن از این‌جا تایمر همان لحظه می‌ایستد. */
      if(view==="rates"){ try{ RATES.open(); }catch(e){} }
      else { try{ RATES.stop(); }catch(e){} }
      /* شش دفترِ تازه همه یک موتور دارند، پس یک خط بس است */
      if(window.LEDGER && LEDGER.has(view)) LEDGER.wire(view);
      if(view==="study"){ try{ STUDY.wire(); }catch(e){} }
    });
  });
}

/* سال‌های کبیسهٔ شمسی — این قالب از همان روزِ اول از این فهرست
   استفاده می‌کرد ولی هیچ‌جا نساخته بودش: هر حسابی که به اسفند
   می‌رسید (مثلاً وامِ دوازده‌قسطی) همان‌جا با خطا می‌افتاد. */
const JALALI_LEAP_YEARS = new Set([1403,1408,1412,1416,1420,1424,1428,1432,1436]);
function daysInJalaliMonth(year, month){
  if(month>=1 && month<=6) return 31;
  if(month>=7 && month<=11) return 30;
  return JALALI_LEAP_YEARS.has(year) ? 30 : 29; // month 12 - اسفند
}
function jalaliMonthDayOptions(year, month, selectedDay){
  const n = daysInJalaliMonth(year, month);
  let out = "";
  for(let d=1; d<=n; d++) out += `<option value="${d}" ${d===selectedDay?"selected":""}>${fa(d)}</option>`;
  return out;
}
function getTodayJalaliParts(){
  const str = getTodayJalaliStr();
  const p = str.split("/");
  const monthNames = ["فروردین","اردیبهشت","خرداد","تیر","مرداد","شهریور","مهر","آبان","آذر","دی","بهمن","اسفند"];
  return { year: p[0]||"", monthNum: p[1]?parseInt(p[1],10):0, day: p[2]?parseInt(p[2],10):0, monthName: p[1] ? monthNames[parseInt(p[1],10)-1] : "" };
}
function fillJalaliMonthSelect(sel, curM){
  sel.innerHTML = JALALI_MONTH_NAMES.map((m,i)=>`<option value="${i+1}" ${i+1===curM?"selected":""}>${m}</option>`).join("");
}
function fillJalaliYearSelect(sel, curY){
  sel.innerHTML = "";
  for(let y=1370; y<=curY+10; y++) sel.innerHTML += `<option value="${y}" ${y===curY?"selected":""}>${fa(y)}</option>`;
}
function formatJalaliLong(y,m,d){
  return `${fa(d)} ${JALALI_MONTH_NAMES[m-1]} ${fa(y)}`;
}
function formatGregorianLong(y,m,d){
  const names = ["January","February","March","April","May","June","July","August","September","October","November","December"];
  return `${d} ${names[m-1]} ${y}`;
{{PART:jalalicore}}
{{PART:jalalicore2}}
{{PART:jalali}}
function dbSnapshot(){
  return {
    parties: partiesData, invoices: invoicesData, payables: payablesData,
    /* این دو در نسخهٔ قبلی از قلم افتاده بودند: در حافظهٔ محلی ذخیره
       نمی‌شدند و با هر بار باز کردن صفحه از بین می‌رفتند. */
    payableNotes: payableNotesData, receivableNotes: receivableNotesData,
    expenses: expensesData, bank: bankData, budget: budgetData
  };
}

/* ---------- منبع‌های «پروندهٔ طرف‌حساب» ----------
   خودِ پاره نمی‌داند این صفحه چه جدول‌هایی دارد و نباید هم بداند؛
   هر صفحه خودش می‌گوید کجا را بگردد، با کدام ستون نام را بشناسد و
   کدام ستون پول است.

   «در جریان» یعنی چکی که هنوز پاس نشده: جمعِ همهٔ چک‌ها عددِ بی‌معنایی
   است، چون چکِ سالِ پیش هم تویش است. */
window.PARTY_SOURCES = function(){
  const open = s => !/پاس|وصول|باطل|برگشت/.test(String(s||""));
  return [
    { key:"parties", label:"در فهرستِ طرف‌حساب‌ها", rows: partiesData, name:["name"],
      cols:[["name","نام"],["type","نوع"],["phone","تلفن"],["contact","مسئول تماس"],["note","یادداشت"]] },
    { key:"invoices", label:"فاکتورها", rows: invoicesData, name:["customer"],
      cols:[["invoiceNo","شماره"],["date","تاریخ"],["dueDate","سررسید"],
            ["amount","مبلغ"],["paid","پرداخت‌شده"],["status","وضعیت"]],
      money:["amount","paid"],
      sum:{ invoiced:(r,n)=> n(r.amount), received:(r,n)=> n(r.paid),
            openAR:(r,n)=> Math.max(0, n(r.amount) - n(r.paid)) } },
    { key:"payables", label:"بدهی‌ها", rows: payablesData, name:["beneficiary"],
      cols:[["project","پروژه"],["subject","شرح"],["dueDate","سررسید"],["amount","مبلغ"]],
      money:["amount"], sum:{ payable:(r,n)=> n(r.amount) } },
    { key:"payableNotes", label:"چک‌های پرداختنی", rows: payableNotesData, name:["beneficiary"],
      cols:[["checkNo","شمارهٔ چک"],["dueDate","سررسید"],["amount","مبلغ"],["subject","شرح"],["status","وضعیت"]],
      money:["amount"], note:"«در جریان» یعنی چکی که هنوز پاس نشده.",
      sum:{ chequeOut:(r,n)=> open(r.status) ? n(r.amount) : 0 } },
    { key:"receivableNotes", label:"چک‌های دریافتنی", rows: receivableNotesData, name:["buyer"],
      cols:[["checkNo","شمارهٔ چک"],["dueDate","سررسید"],["amount","مبلغ"],["subject","شرح"],["status","وضعیت"]],
      money:["amount"], note:"«در جریان» یعنی چکی که هنوز وصول نشده.",
      sum:{ chequeIn:(r,n)=> open(r.status) ? n(r.amount) : 0 } },
    { key:"expenses", label:"هزینه‌ها", rows: expensesData, name:["description","category"],
      cols:[["date","تاریخ"],["category","دسته"],["description","شرح"],["amount","مبلغ"]],
      money:["amount"], sum:{ spent:(r,n)=> n(r.amount) } }
  ].filter(s => Array.isArray(s.rows) && s.rows.length);
};

function applyDbSnapshot(c){
  if(!c) return;
  partiesData = c.parties || [];
  invoicesData = c.invoices || [];
  payablesData = c.payables || [];
  payableNotesData = c.payableNotes || [];
  receivableNotesData = c.receivableNotes || [];
  expensesData = c.expenses || [];
  bankData = c.bank || [];
  budgetData = c.budget || [];
}
{{PART:mergemonths}}
{{PART:cloudsync}}
      online = true; blocked = false;
      rev = srvRev;
      if(r.data.state){
        state = Object.assign(deepClone(DEFAULT_STATE), r.data.state);
        /* جای خالی را فقط وقتی با نمونه پر می‌کنیم که سرور اصلاً چیزی
           نداشته باشد؛ وگرنه ردیف‌های نمونه روی دادهٔ واقعی نوشته می‌شوند. */
        if(srvRev === 0 && (!state.days || !Array.isArray(state.days) || !state.days.length))
          state.days = deepClone(DEFAULT_STATE.days);
        if(!Array.isArray(state.tasks)) state.tasks = [];
        if(!Array.isArray(state.days)) state.days = [];
        ensureMonthsMigration();
        try{ localStorage.setItem(STORE_KEY, JSON.stringify(state)); }catch(e){}
      }
      if(r.data.db){
        applyDbSnapshot(r.data.db);
        try{ persistCache(); }catch(e){}
      }
      setCloudStatus(r.data.updated
        ? "آخرین همگام‌سازی: " + new Date(r.data.updated).toLocaleString("fa-IR")
        : "روی سرور هنوز چیزی ذخیره نشده.");
      return true;
    }catch(e){
      online = false;
      setCloudStatus("آفلاین — فعلاً روی همین مرورگر کار می‌کنید.");
      return false;
    }
  }

{{PART:cloudpush}}
{{PART:convert}}
{{PART:vault}}
/* گرفتن و برگرداندن فایل پشتیبان JSON. کارتابل مالی این دو دکمه را
   نداشت و تنها راه بیرون بردن داده، «اتصال به پوشه» بود که فقط در
   کروم کار می‌کند. */
function setupToolbar(){
  /* همان بخشِ مشترکِ کارتابلِ فنی. این‌جا «db» تقریباً همه‌چیز است،
     پس برچسب‌ها فرق دارند — ولی شکلِ فایل و تشخیصِ نسخهٔ قدیمی یک
     جا نوشته شده، نه دو جا. */
  KBK_REDRAW = ()=>{
    ensureMonthsMigration();
    renderMonthSelector();
    renderEverything();
    renderPersonalView();
  };
  kbkWireButtons({
    fileName: FILE_NAME,
    fullLabel: "همه‌چیز — ماه‌ها، طرف‌حساب‌ها، اسناد، هزینه‌ها، بانک و بودجه",
    halfLabel: "ماه‌ها و تنظیمات"
  });
}


/* ---------- تم روز و شب ----------
   انتخاب هر پلنر جداست و در حافظهٔ همان مرورگر می‌ماند. پیش‌فرض روز است
   تا چیزی بی‌خبر عوض نشود؛ تا وقتی دکمه را نزنید همان شکل قبلی می‌ماند. */
const THEME_KEY = STORE_KEY + ":theme";

function currentTheme(){
  return document.documentElement.getAttribute("data-theme") === "dark" ? "dark" : "light";
}

function redrawAfterTheme(){ renderEverything(); }
{{PART:theme}}
/* ---------- دستیار هوشمند ----------
   گفتگو در حافظهٔ همین مرورگر می‌ماند (هر کارتابل کلیدِ خودش را دارد) و
   هر بار چند پیامِ آخر همراه سؤال بالا می‌رود تا دستیار رشتهٔ حرف را گم
   نکند. متنِ داده‌های کارتابل را سرور خودش می‌سازد؛ این‌جا فقط تاریخِ
   امروز را می‌فرستیم تا سررسیدگذشته‌ها را درست تشخیص بدهد. */
const AI_KEY = STORE_KEY + ":ai";
const AI_TIPS = ["جمع بدهی‌های سررسیدگذشته چقدر است؟",
  "فاکتورهای وصول‌نشده را فهرست کن",
  "خلاصه‌ی وضعیت مالی این ماه را بگو",
  "بودجه با هزینه‌ی واقعی چقدر اختلاف دارد؟",
  "یک نامه‌ی مودبانه برای پیگیری طلب بنویس"];
{{PART:xlsxmap}}
{{PART:datepick}}

/* ---------- نمونهٔ اکسل ----------
   هر بخش یک فایلِ آماده با همان سرستون‌ها و دو ردیفِ نمونه می‌دهد. */
const XSAMPLE = {
  samplePartiesBtn: { sheet:"طرف‌حساب‌ها", schema:()=>XS_PARTIES, file:"نمونه-طرف‌حساب‌ها.xlsx", rows:[
    { name:"شرکت نمونه", type:"مشتری", phone:"۰۲۱۱۲۳۴۵۶۷۸", contact:"نام رابط", note:"", enteredBy:"" },
    { name:"تأمین‌کنندهٔ نمونه", type:"تأمین‌کننده", phone:"۰۹۱۲۰۰۰۰۰۰۰", contact:"", note:"", enteredBy:"" }
  ]},
  sampleInvoicesBtn: { sheet:"اسناد دریافتنی از مشتری", schema:()=>XS_INVOICES, file:"نمونه-اسناد-دریافتنی.xlsx", rows:[
    { invoiceNo:"۱۰۰۱", customer:"شرکت نمونه", date:"۱۴۰۵/۰۷/۰۱", dueDate:"۱۴۰۵/۰۸/۰۱",
      amount:50000000, paid:0, status:"باز", enteredBy:"" },
    { invoiceNo:"۱۰۰۲", customer:"شرکت نمونه", date:"۱۴۰۵/۰۷/۰۵", dueDate:"۱۴۰۵/۰۸/۰۵",
      amount:32000000, paid:32000000, status:"پرداخت‌شده", enteredBy:"" }
  ]},
  samplePayablesBtn: { sheet:"بدهی و پرداخت", schema:()=>XS_PAYABLES, file:"نمونه-بدهی-و-پرداخت.xlsx", rows:[
    { beneficiary:"تأمین‌کنندهٔ نمونه", project:"پروژهٔ الف", dueDate:"۱۴۰۵/۰۷/۲۵",
      subject:"خرید تجهیزات", amount:18000000, enteredBy:"" },
    { beneficiary:"پیمانکار نمونه", project:"پروژهٔ ب", dueDate:"۱۴۰۵/۰۸/۱۰",
      subject:"حق‌الزحمه", amount:9500000, enteredBy:"" }
  ]},
  samplePayableNotesBtn: { sheet:"اسناد پرداختنی نزد دیگران", schema:()=>XS_PNOTES, file:"نمونه-اسناد-پرداختنی.xlsx", rows:[
    { checkNo:"۸۸۱۲۳۴", dueDate:"۱۴۰۵/۰۸/۱۵", amount:25000000, beneficiary:"تأمین‌کنندهٔ نمونه", subject:"بابت فاکتور ۱۰۰۱", enteredBy:"" },
    { checkNo:"۸۸۱۲۳۵", dueDate:"۱۴۰۵/۰۹/۰۱", amount:12000000, beneficiary:"پیمانکار نمونه", subject:"", enteredBy:"" }
  ]},
  sampleReceivableNotesBtn: { sheet:"اسناد دریافتنی شرکت", schema:()=>XS_RNOTES, file:"نمونه-اسناد-دریافتنی-شرکت.xlsx", rows:[
    { checkNo:"۷۷۴۴۲۱", dueDate:"۱۴۰۵/۰۸/۲۰", amount:40000000, buyer:"شرکت نمونه", subject:"بابت فاکتور ۱۰۰۲", enteredBy:"" },
    { checkNo:"۷۷۴۴۲۲", dueDate:"۱۴۰۵/۰۹/۱۰", amount:15000000, buyer:"شرکت نمونه", subject:"", enteredBy:"" }
  ]},
  sampleExpensesBtn: { sheet:"منابع و مصارف", schema:()=>XS_EXPENSES, file:"نمونه-منابع-و-مصارف.xlsx", rows:[
    { date:"۱۴۰۵/۰۷/۰۱", type:"منابع", category:"فروش", description:"وصول فاکتور ۱۰۰۲", amount:32000000, paymentMethod:"واریز بانکی", enteredBy:"" },
    { date:"۱۴۰۵/۰۷/۰۳", type:"مصارف", category:"اجاره", description:"اجارهٔ دفتر", amount:18000000, paymentMethod:"چک", enteredBy:"" }
  ]},
  sampleBankBtn: { sheet:"حساب‌های بانکی", schema:()=>XS_BANK, file:"نمونه-حساب‌های-بانکی.xlsx", rows:[
    { accountName:"جاری اصلی", bank:"ملت", accountNumber:"۱۲۳۴۵۶۷۸۹۰", balance:250000000, note:"", enteredBy:"" },
    { accountName:"پس‌انداز", bank:"سامان", accountNumber:"۹۸۷۶۵۴۳۲۱۰", balance:80000000, note:"", enteredBy:"" }
  ]},
  sampleBudgetBtn: { sheet:"بودجه‌بندی", schema:()=>XS_BUDGET, file:"نمونه-بودجه‌بندی.xlsx", rows:[
    { period:"مهر ۱۴۰۵", category:"بازاریابی", budgetAmount:20000000, actualAmount:17500000, enteredBy:"" },
    { period:"مهر ۱۴۰۵", category:"حقوق و دستمزد", budgetAmount:120000000, actualAmount:120000000, enteredBy:"" }
  ]}
};

async function downloadSample(id){
  const spec = XSAMPLE[id];
  if(!spec) return;
  updateAllSyncStatus("در حال ساختنِ فایلِ نمونه...");
  const ok = await ensureXlsxLib();
  if(!ok){ updateAllSyncStatus("⚠️ کتابخانه‌ی اکسل بارگذاری نشد (اینترنت را بررسی کنید)."); return; }
  try{
    XMap.sample(spec.sheet, spec.schema(), spec.rows, spec.file);
    updateAllSyncStatus("✓ «" + spec.file + "» دانلود شد. ردیف‌های نمونه را پاک کنید، " +
      "دادهٔ خودتان را بنویسید و با «خواندن از فایل اکسل» برگردانید.");
  }catch(e){
    console.error(e);
    updateAllSyncStatus("⚠️ ساختنِ فایلِ نمونه نشد.");
  }
}
Object.keys(XSAMPLE).forEach(id=>{
  const b = document.getElementById(id);
  if(b) b.addEventListener("click", ()=> downloadSample(id));
});

{{PART:cellpop}}
{{PART:updown}}
{{PART:dellock}}
{{PART:dayexport}}
{{PART:navmobile}}
{{PART:dayjump}}
{{PART:daycal}}
{{PART:ktheme}}
/* فهرست‌هایی که در خودِ کارتابل (state) می‌نشینند، نه در فایلِ
   دیتابیس. جست‌وجوی سراسری هر دو را با هم می‌گردد. */
window.SEARCH_STATE = [
  { key:"contracts", label:"قراردادها",     view:"contracts", body:"", title:"party" },
  { key:"vendors",   label:"تأمین‌کننده‌ها", view:"vendors",   body:"", title:"name" },
  { key:"assets",    label:"دارایی‌ها",      view:"assets",    body:"", title:"item" },
  { key:"meetings",  label:"جلسات",          view:"meetings",  body:"", title:"subj" },
  { key:"training",  label:"آموزش",          view:"training",  body:"", title:"title" },
  { key:"feedback",  label:"بازخوردها",      view:"feedback",  body:"", title:"from" }
];
/* جدول‌های غیرماهانه‌ای که جست‌وجوی سراسری باید ببیند. */
window.SEARCH_MAP = [
  { key:"parties",          label:"طرف‌حساب‌ها",     view:"parties",          body:"partiesBody",          title:"name" },
  { key:"invoices",         label:"فاکتورها",        view:"invoices",         body:"invoicesBody",         title:"party" },
  { key:"payables",         label:"پرداختنی‌ها",     view:"payables",         body:"payablesBody",         title:"party" },
  { key:"payableNotes",     label:"اسناد پرداختنی",  view:"payablenotes",     body:"payableNotesBody",     title:"party" },
  { key:"receivableNotes",  label:"اسناد دریافتنی",  view:"receivablenotes",  body:"receivableNotesBody",  title:"party" },
  { key:"expenses",         label:"هزینه‌ها",        view:"expenses",         body:"expensesBody",         title:"title" },
  { key:"bank",             label:"بانک",            view:"bank",             body:"bankBody",             title:"bank" },
  { key:"budget",           label:"بودجه",           view:"budget",           body:"budgetBody",           title:"category" }
];
{{PART:find}}
{{PART:rowsheet}}
{{PART:attach}}
{{PART:daypick}}
{{PART:cal}}
{{PART:calevt}}
{{PART:news}}
{{PART:a11y}}
{{PART:tour}}
{{PART:demo}}
{{PART:remind}}
{{PART:bkfile}}
{{PART:navmore}}
{{PART:navgrp}}
{{PART:selchip}}
{{PART:undo}}
{{PART:firstrun}}
{{PART:overdue}}
{{PART:chartcfg}}
{{PART:pace}}
{{PART:printany}}
{{PART:scrollhint}}
{{PART:pwa}}
{{PART:bell}}
window.DIGEST_KIND = "fin";
{{PART:digestlink}}
{{PART:readonly}}
{{PART:party}}
{{PART:monthcmp}}
{{PART:rowdrag}}
{{PART:tsort}}
{{PART:bulkadd}}
{{PART:ping}}
{{PART:ibanjs}}
{{PART:rates}}
{{PART:tblxlsx}}
{{PART:zipperjs}}
{{PART:ledger}}
{{PART:ledgers}}
{{PART:timepick}}
{{PART:study}}

/* ---------------- جابه‌جاییِ ردیف‌ها ----------------
   هر جدول این‌جا می‌گوید آرایه‌اش کجاست و بعد از جابه‌جایی چه باید
   صدا زد. خودِ کشیدن کارِ ROWDRAG است؛ این فهرست فقط نقشه است. */
if(window.ROWDRAG) ROWDRAG.register({
  checklistBody:       { arr: ()=> state.tasks,
                         done: ()=>{ scheduleSave(); renderChecklist(); } },
  dailyBody:           { arr: ()=> state.days,
                         done: ()=>{ scheduleSave(); renderDaily(); } },
  partiesBody:         { arr: ()=> partiesData,
                         done: ()=>{ savePartiesSheet(); renderParties(); } },
  invoicesBody:        { arr: ()=> invoicesData,
                         done: ()=>{ saveInvoicesSheet(); renderInvoices(); } },
  payablesBody:        { arr: ()=> payablesData,
                         done: ()=>{ savePayablesSheet(); renderPayables(); } },
  payableNotesBody:    { arr: ()=> payableNotesData,
                         done: ()=>{ savePayableNotesSheet(); renderPayableNotes(); } },
  receivableNotesBody: { arr: ()=> receivableNotesData,
                         done: ()=>{ saveReceivableNotesSheet(); renderReceivableNotes(); } },
  expensesBody:        { arr: ()=> expensesData,
                         done: ()=>{ saveExpensesSheet(); renderExpenses(); } },
  bankBody:            { arr: ()=> bankData,
                         done: ()=>{ saveBankSheet(); renderBank(); } },
  budgetBody:          { arr: ()=> budgetData,
                         done: ()=>{ saveBudgetSheet(); renderBudget(); } }
});


{{PART:reportjs}}

{{PART:aiassist}}
async function init(){
  try{
    await loadState();
    loadCachedDatabase();
    /* نسخهٔ محلی فقط برای این است که صفحه فوری بالا بیاید؛ مرجع سرور
       است. منتظر می‌مانیم تا تکلیف ورود روشن شود، بعد داده را می‌گیریم. */
    try{ if(gateReady) await gateReady; }catch(e){}
    if(signedIn){
      try{ await Cloud.pull(); }catch(e){ /* آفلاین — با نسخهٔ محلی ادامه */ }
    }
    /* هر کدام جدا: اگر یکی بخورد زمین، بقیهٔ کارتابل نباید با آن برود. */
    [odAutoMonth, renderMonthSelector, setupNav, setupMeta, setupChartModal, setupDateTools, setupConvert, setupChecklist,
     setupDaily, setupReminders, setupParties, setupInvoices, setupPayables,
     setupPayableNotes, setupReceivableNotes, setupExpenses, setupBank,
     setupBudget, setupSettings, setupToolbar, setupTheme, setupAssistant,
     setupAiSettings, showLastLogin, showExpiryWarning, renderPersonalView,
     ()=>{ const cf = document.getElementById("connectFolderBtn");
           if(cf) cf.addEventListener("click", connectFolder); },
     renderEverything, setupShared, setupNoAutofill,
     ()=>{ try{ ATTACH.refresh(); }catch(e){} },
     ()=>{ try{ REMIND.init(); }catch(e){} },
     ()=>{ try{ CAL.init(); }catch(e){} },
     ()=>{ try{ NEWS.init(); }catch(e){} },
     ()=>{ try{ TOUR.init(); }catch(e){} }
    ].forEach(fn=>{ try{ fn(); }catch(e){ console.error("راه‌اندازی "+(fn.name||"")+":", e); } });
  }catch(e){
    console.error("خطا در راه‌اندازی کارتابل مالی:", e);
  }finally{
    document.getElementById("loadingScreen").style.display = "none";
  }
  try{ tryReconnectFolder(); }catch(e){ /* folder sync is optional */ }
}

init();
</script>
</body>
</html>
```


<a id="publicthometpl"></a>
## `public/_t/home.tpl`

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<!-- رنگِ نوارِ بالای مرورگر روی گوشی. بی این، نوار سفیدِ پیش‌فرض بالای
     صفحهٔ شب می‌نشست و برنامه وصله‌شده به‌نظر می‌رسید. -->
<meta name="theme-color" content="#EDF1F6" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#0B141D" media="(prefers-color-scheme: dark)">
<script>
try{ const t = localStorage.getItem("sltech:theme");
  if(t === "dark" || (!t && matchMedia("(prefers-color-scheme: dark)").matches))
    document.documentElement.setAttribute("data-theme","dark"); }catch(e){}
</script>
<script>
/* ---------- جانِ صفحه ----------
   بخش‌ها موقعِ رسیدن به دید آرام بالا می‌آیند. این تصمیم همین‌جا در
   head گرفته می‌شود، نه پایینِ صفحه: اگر پایین گرفته شود، مرورگر یک
   بار همه‌چیز را کشیده و بعد پنهانشان می‌کنیم — یعنی یک پرشِ زشت.

   و یک نگهبان: اگر به هر دلیلی اسکریپتِ پایین بالا نیامد، صفحه نباید
   نامرئی بماند. بعد از دو ثانیه کلاس برداشته می‌شود و همه‌چیز سرِ
   جایش است. اسکریپتِ پایین که راه بیفتد، خودش نگهبان را می‌خواباند. */
try{
  var __d = document.documentElement;
  if("IntersectionObserver" in window &&
     !matchMedia("(prefers-reduced-motion: reduce)").matches){
    __d.classList.add("anim");
    window.__animGuard = setTimeout(function(){ __d.classList.remove("anim"); }, 2200);
  }
}catch(e){}
</script>
<title>کارتابل ماهانه SLTech — برنامهٔ ماه هر شغلی، یک‌جا</title>
<meta name="description" content="کارتابل ماهانه: چک‌لیست آمادهٔ شغل خودتان، برنامهٔ روزانه، داشبورد، و بخش رمزدار شخصی. برای مدیر IT، مالی، منابع انسانی، فروش، انبار، پشتیبانی و ده شغل دیگر.">
<link rel="icon" type="image/png" sizes="64x64" href="/favicon-sl.4.png">
<link rel="apple-touch-icon" href="/app-icon-apple.2.png">
<meta property="og:type" content="website">
<meta property="og:title" content="کارتابل ماهانه SLTech">
<meta property="og:description" content="برنامهٔ ماهِ هر شغلی، یک‌جا — با چک‌لیست آماده، برنامهٔ روزانه و بخش رمزدار شخصی.">
<!-- کارتِ هم‌رسانی: نشانِ ۵۱۲×۵۱۲ در تلگرام و واتساپ یک مربعِ کوچک
     می‌شد، نه کارت. ابعاد هم نوشته شده تا پیش از دانلودِ عکس جا باز شود.

     تا امروز «og.png» بود — و آن کارتِ فروشگاه سنساست. یعنی هر لینکی
     که از sltech در تلگرام یا بله فرستاده می‌شد، پیش‌نمایشش آگهیِ
     محصولاتِ بهداشتیِ یک سایتِ دیگر را نشان می‌داد. هر دو سایت از یک
     پوشهٔ public سرو می‌شوند، پس نامِ یکسان یعنی فایلِ یکسان. این یکی
     مالِ خودِ SLTech است و فروشگاه همان og.png خودش را دارد. -->
<meta property="og:image" content="https://sltech.ir/og-sl.2.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="کارتابل ماهانه SLTech">
<meta property="og:url" content="https://sltech.ir/">
<meta property="og:site_name" content="SLTech">
<meta property="og:locale" content="fa_IR">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="کارتابل ماهانه SLTech">
<meta name="twitter:description" content="برنامهٔ ماهِ هر شغلی، یک‌جا — با چک‌لیست آماده، برنامهٔ روزانه و بخش رمزدار شخصی.">
<meta name="twitter:image" content="https://sltech.ir/og-sl.2.jpg">
<link rel="canonical" href="https://sltech.ir/">
<!-- دادهٔ ساختاریافته از خودِ سرور می‌آید، نه از همین‌جا: راه‌های تماس و
     شمارِ شغل‌ها در تنظیماتِ پنل‌اند و اگر این‌جا نوشته شوند، روزی با
     آنچه در صفحه دیده می‌شود نمی‌خوانند — و دادهٔ ساختاریافته‌ای که با
     صفحه نخواند، از نبودنش بدتر است. -->
{{LD}}
<style>
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:400;font-display:swap;
  src:url(/f/Vazirmatn-Regular.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:500;font-display:swap;
  src:url(/f/Vazirmatn-Medium.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:600;font-display:swap;
  src:url(/f/Vazirmatn-SemiBold.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:700;font-display:swap;
  src:url(/f/Vazirmatn-Bold.2.woff2) format("woff2")}

/* رنگ‌ها همان‌هایی‌اند که پنل و لوگو دارند، تا صفحهٔ فروش و خودِ
   محصول دو چیز جدا به نظر نرسند. */
:root{
  --paper:#EDF1F6; --paper-2:#F7F9FB; --white:#FFFFFF;
  --ink:#0B2545; --ink-soft:#43586D; --ink-faint:#8697A8;
  --brand:#1A4FA3; --brand-deep:#123E80; --brand-soft:#E4EAF7; --brand-ink:#14458F;
  --line:#DCE3EA; --line-soft:#E9EEF3;
  /* سه رنگِ نوعِ کارتابل — همان‌هایی که داخل خودِ پنل هم هستند و با
     سنجهٔ کوررنگی انتخاب شده‌اند، پس این‌جا هم عوض نمی‌شوند. */
  --s-gen:#6E45B0; --s-it:#0A8F88; --s-fin:#B5791B;
  --s-gen-bg:#EDE7F6; --s-it-bg:#E2F3F2; --s-fin-bg:#FAF0DD;
  --r-lg:20px; --r:14px; --r-sm:10px;
  --sh-1:0 1px 2px rgba(11,37,69,.04), 0 2px 10px rgba(11,37,69,.05);
  --sh-2:0 2px 6px rgba(11,37,69,.06), 0 14px 36px rgba(11,37,69,.09);
  --gut:20px;
}
:root[data-theme="dark"]{
  --paper:#0B141D; --paper-2:#101C27; --white:#121E29;
  --ink:#E7EEF4; --ink-soft:#AAB9C7; --ink-faint:#78899A;
  --brand:#6AA3FF; --brand-deep:#4C88EE; --brand-soft:#11213C; --brand-ink:#9BC4FF;
  --line:#1F2C38; --line-soft:#182430;
  --s-gen:#8B73C8; --s-it:#1FA298; --s-fin:#B8862C;
  --s-gen-bg:#221A33; --s-it-bg:#10302E; --s-fin-bg:#382B11;
  --sh-1:0 1px 2px rgba(0,0,0,.3), 0 2px 10px rgba(0,0,0,.26);
  --sh-2:0 2px 6px rgba(0,0,0,.32), 0 14px 36px rgba(0,0,0,.38);
}
@media (max-width:560px){ :root{ --gut:15px; } }

*{box-sizing:border-box;}
html,body{margin:0;padding:0;}
body{
  font-family:Vazirmatn, Tahoma, "Segoe UI", Arial, sans-serif;
  background:var(--paper); color:var(--ink); line-height:2;
  font-size:15px; -webkit-font-smoothing:antialiased;
  /* پیش از این دو لکهٔ آبیِ پنج تا هشت درصدی بود — یعنی عملاً هیچ، و
     همان یک آبی. حالا سه رنگ از خودِ پالت با هم می‌آیند و صفحه از
     بالا تا پایین یک خاکستریِ تخت نیست.

     color-mix به جای rgba ثابت: در تم شب همین‌ها با رنگ‌های شب
     ساخته می‌شوند، وگرنه لکه‌های آبیِ روشن روی زمینهٔ تیره می‌ماند. */
  background-image:
    radial-gradient(760px 420px at 96% -6%,
      color-mix(in srgb, var(--brand) 20%, transparent), transparent 62%),
    radial-gradient(680px 380px at 4% 6%,
      color-mix(in srgb, var(--s-it) 15%, transparent), transparent 58%),
    radial-gradient(900px 520px at 50% 108%,
      color-mix(in srgb, var(--s-gen) 13%, transparent), transparent 60%);
  background-attachment:fixed;
}
.wrap{ max-width:1080px; margin:0 auto; padding:0 var(--gut); }

/* ---------- نوار بالا ---------- */
.top{ position:sticky; top:0; z-index:40; border-bottom:1px solid var(--line);
  background:color-mix(in srgb, var(--paper) 84%, transparent);
  backdrop-filter:blur(10px) saturate(1.4); }
@supports not (backdrop-filter: blur(1px)){ .top{ background:var(--paper); } }
.top .wrap{ display:flex; align-items:center; gap:12px; padding-block:12px; }
.brand{ display:flex; align-items:center; gap:10px; text-decoration:none; color:inherit; }
.brand img{ width:38px; height:38px; border-radius:50%; display:block;
  box-shadow:0 3px 10px rgba(18,46,110,.28); }
.brand b{ font-size:17px; letter-spacing:.1em; }
.top .sp{ flex:1; }

/* ---------- منوی بالا ----------
   روی صفحهٔ باریک یک ردیفِ لغزان می‌شود، نه اینکه بشکند و نوار را
   دو طبقه کند. ماسکِ لبه نشان می‌دهد که هنوز چیزی آن طرف هست. */
.topnav{ display:flex; align-items:center; gap:2px; min-width:0;
  overflow-x:auto; overflow-y:hidden; scrollbar-width:none;
  scroll-snap-type:x proximity; margin-inline-start:6px; }
.topnav::-webkit-scrollbar{ display:none; }
.topnav a{ flex:0 0 auto; scroll-snap-align:center; white-space:nowrap;
  text-decoration:none; color:var(--ink-soft); font-size:13.5px; font-weight:600;
  padding:7px 11px; border-radius:999px; position:relative;
  transition:color .15s, background .15s; }
.topnav a:hover{ color:var(--brand); background:var(--brand-soft); }
.topnav a[hidden]{ display:none; }
/* «hidden» باید همه‌جا پنهان کند. روی دکمه‌ها نمی‌کرد: قاعدهٔ
   پیش‌فرضِ مرورگر برای [hidden] از display:inline-flexِ .btn ضعیف‌تر
   است، پس دکمهٔ پنهان — مثلِ «پلن‌ها و قیمت» وقتی فروش خاموش است —
   سرِ جایش دیده می‌شد. */
[hidden]{ display:none !important; }
/* بخشی که همین حالا جلوِ چشم است پررنگ می‌شود — وگرنه منو می‌گوید
   کجا می‌شود رفت ولی نمی‌گوید کجا هستیم. */
/* پس‌زمینه‌اش را قرصِ لغزان می‌دهد، نه خودش — وگرنه دو نشانه روی هم
   می‌افتاد. اگر آن قرص بالا نیامد، این قاعده برش می‌گردانَد. */
.topnav a.on{ color:var(--brand); }
html:not(.hasdot) .topnav a.on{ background:var(--brand-soft); }
@media (max-width:980px){
  .topnav{ order:3; flex-basis:100%; margin-inline-start:0;
    -webkit-mask-image:linear-gradient(to left, transparent 0, #000 16px,
                        #000 calc(100% - 16px), transparent 100%);
            mask-image:linear-gradient(to left, transparent 0, #000 16px,
                        #000 calc(100% - 16px), transparent 100%); }
  .top .wrap{ flex-wrap:wrap; padding-bottom:6px; }
  .top .sp{ order:2; }
}
/* زیرِ ۶۲۰ پیکسل، ردیفِ لغزان آخرین پیوند («مقاله‌ها») را بیرونِ کادر
   نگه می‌داشت و فقط یک محوشدگیِ باریک از بودنش خبر می‌داد. هشت
   پیوندِ کوتاه در دو ردیف جا می‌شوند؛ سی پیکسل گران‌تر است و هیچ
   پیوندی پنهان نمی‌ماند. */
@media (max-width:620px){
  .topnav{ flex-wrap:wrap; justify-content:center; row-gap:4px;
    -webkit-mask-image:none; mask-image:none; }
}
.icon-btn{ width:38px; height:38px; border-radius:50%; border:1px solid var(--line);
  background:var(--white); color:var(--ink); cursor:pointer; font-size:15px; line-height:1;
  display:grid; place-items:center; }
.icon-btn:hover{ border-color:var(--brand); }

.btn{ display:inline-flex; align-items:center; justify-content:center; gap:7px;
  padding:11px 20px; border-radius:var(--r); border:1px solid var(--line);
  background:var(--white); color:var(--ink); font:inherit; font-weight:600;
  text-decoration:none; cursor:pointer; transition:transform .12s, box-shadow .15s, border-color .15s; }
.btn:hover{ transform:translateY(-1px); border-color:var(--brand); }
.btn-main{ background:linear-gradient(145deg, var(--brand), var(--brand-deep));
  color:#fff; border-color:transparent; box-shadow:0 3px 12px rgba(18,62,128,.28); }
.btn-main:hover{ box-shadow:0 6px 18px rgba(18,62,128,.34); border-color:transparent; }
/* دکمهٔ درجه‌سه: هست، ولی وزنِ دکمهٔ اصلی را نمی‌گیرد. سه دکمهٔ
   هم‌وزن یعنی هیچ‌کدام. */
.btn-ghost{ background:transparent; border-color:color-mix(in srgb, var(--brand) 28%, var(--line));
  color:var(--ink-soft); box-shadow:none; }
.btn-ghost:hover{ color:var(--ink); border-color:var(--brand); }
/* دکمهٔ فایلِ نصب: هم‌وزنِ بقیه، ولی با رنگِ فیروزه‌ایِ خودِ پالت تا از
   دکمه‌های راهنما جدا دیده شود. رنگ از متغیر می‌آید، پس حالتِ شب هم
   خودش درست است. */
  /* دکمهٔ دمو: مثلِ دکمهٔ اصلی خوانده شود ولی جای آن را نگیرد */
  .btn-demo{ border-color:var(--brass); color:var(--brass-ink); font-weight:700; }
  .btn-demo:hover{ background:var(--brass-bg); }
  /* دکمهٔ «پلن‌ها» کلاسِ خودش را دارد و نه «btn-demo»: آن یکی مالِ
     کارتابلِ نمایشی است و وقتی نمایشی برداشته شود، باید از صفحه
     برود — نه این‌که روی دکمهٔ دیگری جا بماند. */
  .btn-buy{ border-color:var(--brass); color:var(--brass-ink); font-weight:700; }
  .btn-buy:hover{ background:var(--brass-bg); }

.btn-apk{ border-color:var(--s-it); color:var(--s-it); }
.btn-apk:hover{ border-color:var(--s-it); }

/* ---------- سرصفحه ---------- */
/* سرصفحه یک میدانِ خالیِ خاکستری بود. حالا روی یک تختهٔ نرم با
   هالهٔ رنگی می‌نشیند — همان سه رنگِ پالت، نرم‌تر. */
.hero{
  padding:56px 0 46px; position:relative;
  display:grid; grid-template-columns:minmax(0,1fr) minmax(0,1.05fr);
  align-items:center; gap:34px;
}
@media (max-width:900px){
  .hero{ grid-template-columns:1fr; text-align:center; gap:26px; }
  .hero .cta{ justify-content:center; }
  .hero .note{ justify-content:center; }
}
.hero::before{
  content:""; position:absolute; inset:14px -14px 22px; z-index:-1;
  border-radius:34px;
  background:
    radial-gradient(520px 280px at 72% 18%,
      color-mix(in srgb, var(--brand) 16%, transparent), transparent 66%),
    radial-gradient(460px 260px at 22% 78%,
      color-mix(in srgb, var(--s-it) 14%, transparent), transparent 64%),
    color-mix(in srgb, var(--white) 55%, transparent);
  box-shadow:inset 0 0 0 1px color-mix(in srgb, var(--brand) 9%, transparent);
}
.hero h1{ font-size:37px; line-height:1.55; margin:0 0 16px; letter-spacing:-.01em; }
/* کلمهٔ کلیدی فقط آبی بود و در متنِ سرمه‌ای گم می‌شد؛ حالا زیرش یک
   موجِ رنگی دارد. */
.hero h1 .hl{ color:var(--brand); position:relative; white-space:nowrap; }
.hero h1 .hl::after{
  content:""; position:absolute; inset-inline:-2px; bottom:2px; height:.36em;
  border-radius:99px; z-index:-1;
  background:linear-gradient(90deg,
    color-mix(in srgb, var(--s-it) 38%, transparent),
    color-mix(in srgb, var(--brand) 30%, transparent)); }
.hero p.lead{ font-size:16.5px; color:var(--ink-soft); max-width:620px; margin:0 0 26px; }
.hero .cta{ display:flex; gap:11px; flex-wrap:wrap; }
.hero .note{
  margin-top:16px; font-size:12.5px; color:var(--ink-faint);
  display:flex; flex-wrap:wrap; align-items:center; gap:7px;
}
.hero .note a{ color:var(--brand); font-weight:600; }
.hero .note a:hover{ text-decoration:underline; }
.hero .note .dot{ opacity:.5; }

/* عکسِ محصول: کمی کج و با سایه، تا «تصویرِ یک صفحه» باشد نه یک
   مستطیلِ چسبیده به متن. روی صفحهٔ باریک صاف می‌شود. */
.hero-shot{ margin:0; }
.hero-shot img{
  display:block; width:100%; height:auto; border-radius:16px;
  border:1px solid color-mix(in srgb, var(--brand) 14%, transparent);
  box-shadow:0 2px 6px rgba(11,37,69,.06), 0 24px 60px rgba(11,37,69,.16);
  transform:perspective(1400px) rotateY(3.2deg) rotateX(.6deg);
  transition:transform .35s;
}
.hero-shot img:hover{ transform:none; }
@media (max-width:900px){ .hero-shot img{ transform:none; } }
@media (prefers-reduced-motion: reduce){ .hero-shot img{ transform:none; transition:none; } }

@media (max-width:640px){ .hero{ padding:38px 0 30px; } .hero h1{ font-size:27px; } .hero p.lead{ font-size:15px; } }
/* روی گوشی، تمامِ داشبورد در ۳۷۰ پیکسل یعنی هفده ستون و پنج نمودار
   در عرضِ یک کفِ دست: چیزی خوانده نمی‌شود و عکس فقط «یک چیزِ شلوغ»
   را نشان می‌دهد. پس همان‌جا بریده می‌شود: گوشهٔ بالا-راست — سرصفحه و
   کارت‌های خلاصه — در اندازه‌ای که واقعاً خوانده شود. */
@media (max-width:640px){
  .hero-shot{
    overflow:hidden; height:214px; border-radius:16px;
    border:1px solid color-mix(in srgb, var(--brand) 14%, transparent);
    box-shadow:0 2px 6px rgba(11,37,69,.06), 0 16px 40px rgba(11,37,69,.14);
  }
  /* عکس پهن‌تر از قاب می‌شود تا واقعاً بزرگ‌نمایی شود، نه این‌که فقط
     بریده شود: در جهتِ راست‌به‌چپ لبهٔ راستش سرِ جا می‌ماند و گوشهٔ
     بالا-راستِ داشبورد — نوارِ بخش‌ها، کارتِ خوش‌آمد و کارت‌های خلاصه
     — دو برابرِ قبل دیده می‌شود. */
  .hero-shot img{
    width:220%; max-width:none; height:auto;
    border:0; border-radius:0; box-shadow:none;
  }
}

/* ---------- بخش‌ها ---------- */
/* نوارِ بالا چسبان است، پس پرش به یک بخش عنوانش را زیرِ نوار پنهان
   می‌کرد. این حاشیه فقط برای پرشِ لنگر است، نه برای چیدمان. */
/* ارتفاعِ واقعیِ نوار را خودِ اسکریپت در --barh می‌گذارد؛ عددِ ثابت
   هر بار که نوار یک ردیف کم یا زیاد می‌شد از کار می‌افتاد. دو قاعدهٔ
   پایین پشتیبانِ حالتِ بی‌جاوااسکریپت‌اند. */
section{ padding:52px 0; scroll-margin-top:calc(var(--barh, 86px) + 8px); }
/* روی صفحهٔ باریک، نوارِ بالا دو ردیف می‌شود و ۱۲۶ پیکسل می‌گیرد — با
   همان ۸۶، عنوانِ هر بخش بعد از پرش زیرِ نوار می‌ماند و آدم فکر می‌کند
   وسطِ متن افتاده. */
@media (max-width:760px){ section{ scroll-margin-top:calc(var(--barh, 134px) + 8px); } }
@media (max-width:620px){ section{ scroll-margin-top:calc(var(--barh, 178px) + 8px); } }
.sec-head{ margin-bottom:28px; }
/* هر بخش یک نشانِ رنگی می‌گیرد. تا پیش از این همهٔ تیترها یک‌جور
   سرمه‌ای بودند و صفحه از بالا تا پایین یک رنگ به نظر می‌رسید. */
.sec-head h2{ font-size:25px; margin:0 0 8px; display:flex; align-items:center; gap:10px; }
.sec-head h2::before{ content:""; flex:0 0 auto; width:7px; height:30px; border-radius:99px;
  background:linear-gradient(180deg, var(--tone, var(--brand)),
             color-mix(in srgb, var(--tone, var(--brand)) 45%, transparent));
  box-shadow:0 2px 10px color-mix(in srgb, var(--tone, var(--brand)) 40%, transparent); }
.sec-head p{ color:var(--ink-soft); margin:0; max-width:640px; }
#why   { --tone:#C0532B; }
#what  { --tone:var(--brand); }
#kinds { --tone:var(--s-gen); }
#jobs  { --tone:var(--s-it); }
#safe  { --tone:#1E7A4A; }
#buy   { --tone:var(--s-fin); }
#how   { --tone:var(--brand); }
#faq   { --tone:var(--s-gen); }
@media (max-width:640px){ section{ padding:38px 0; } .sec-head h2{ font-size:21px; } }

.grid{ display:grid; gap:15px; }
.g2{ grid-template-columns:repeat(2, 1fr); }
.g3{ grid-template-columns:repeat(3, 1fr); }
.g4{ grid-template-columns:repeat(auto-fill, minmax(215px, 1fr)); }
@media (max-width:860px){ .g3{ grid-template-columns:1fr 1fr; } }
@media (max-width:620px){ .g2, .g3{ grid-template-columns:1fr; } }

.card{ background:var(--white); border:1px solid var(--line); border-radius:var(--r-lg);
  padding:21px; box-shadow:var(--sh-1);
  transition:border-color .15s, box-shadow .18s, transform .15s; }
.card:hover{ transform:translateY(-2px); box-shadow:var(--sh-2);
  border-color:color-mix(in srgb, var(--tone, var(--brand)) 40%, var(--line)); }
.card h3{ margin:0 0 7px; font-size:16.5px; display:flex; align-items:center; gap:9px; }
.card p{ margin:0; color:var(--ink-soft); font-size:13.8px; }
/* ایموجیِ تنها روی کارتِ سفید گم می‌شد. حالا داخلِ یک مربعِ رنگی
   می‌نشیند و هر کارت رنگِ خودش را دارد — رنگ‌ها از همان پالتی که
   داخلِ کارتابل هم هست، نه چیزی تازه. */
/* هر SVGای که از نقشِ آیکن‌ها می‌آید باید اندازه داشته باشد. اگر
   نداشته باشد مرورگر آن را تا هرجا که جا هست بزرگ می‌کند — یک بار
   همین شد و ماهِ دکمهٔ شب/روز به اندازهٔ نصفِ سربرگ درآمد. پس اول یک
   اندازهٔ پیش‌فرض برای همه، بعد استثناها. */
/* قلمِ همهٔ نشانه‌ها یک‌جا. این‌ها داخلِ <use> کپی می‌شوند و انتخابگرِ
   CSS به درونِ آن کپی نمی‌رسد — ولی ویژگی‌های ارث‌بر (fill و stroke)
   می‌رسند. پس به‌جای نوشتنِ پنج صفت روی دویست‌وپنجاه شکل در نقشِ
   آیکن‌ها، یک بار این‌جا نوشته می‌شود؛ نقش نصف شد.
   (شکلِ پُر صفتِ خودش را دارد و بر ارث می‌چربد.) */
svg:has(> use){
  fill:none; stroke:currentColor; stroke-width:1.6;
  stroke-linecap:round; stroke-linejoin:round;
}
svg.st-ic{ width:16px; height:16px; flex:0 0 auto; vertical-align:-2px; }
.icon-btn svg.st-ic{ width:17px; height:17px; display:block; }
.card .ic svg.st-ic{ width:19px; height:19px; display:block; color:var(--tone, var(--brand)); }
.job .e svg.st-ic{ width:17px; height:17px; display:block; color:var(--tone, var(--brand)); }
.card .ic{ font-size:17px; line-height:1; flex:0 0 auto;
  width:36px; height:36px; border-radius:11px; display:grid; place-items:center;
  background:linear-gradient(145deg,
    color-mix(in srgb, var(--tone, var(--brand)) 26%, var(--white)),
    color-mix(in srgb, var(--tone, var(--brand)) 13%, var(--white)));
  box-shadow:inset 0 0 0 1px color-mix(in srgb, var(--tone, var(--brand)) 30%, transparent),
             0 2px 8px color-mix(in srgb, var(--tone, var(--brand)) 18%, transparent); }
/* نوارِ باریکِ رنگی بالای هر کارت — از دور هم پیداست که کارت‌ها
   یک‌دست نیستند. */
.card{ position:relative; overflow:hidden; }
.card::after{ content:""; position:absolute; inset-inline:0; top:0; height:3px;
  background:linear-gradient(90deg, var(--tone, var(--brand)),
    color-mix(in srgb, var(--tone, var(--brand)) 35%, transparent)); }

/* شش رنگ که پشتِ سرِ هم روی کارت‌ها می‌افتند، پس هر شبکه‌ای
   رنگارنگ می‌شود بی‌آنکه لازم باشد به هر کارت دستی رنگ بدهیم. */
.grid > .card:nth-child(6n+1){ --tone:var(--brand); }
.grid > .card:nth-child(6n+2){ --tone:var(--s-it); }
.grid > .card:nth-child(6n+3){ --tone:var(--s-fin); }
.grid > .card:nth-child(6n+4){ --tone:var(--s-gen); }
.grid > .card:nth-child(6n+5){ --tone:#1E7A4A; }
.grid > .card:nth-child(6n+6){ --tone:#C0532B; }

/* مشکل‌ها — کارت‌های کم‌رنگ‌تر، چون حرفِ خوشایندی نیستند. ولی
   بی‌رنگ هم نه: لبهٔ گرم می‌گوید این‌ها دردند، نه امکانات. */
/* کارت‌های «چرا لازم است».

   خط‌چین و زمینهٔ چهاردرصدی روی کاغذِ روشن تقریباً دیده نمی‌شد — شش
   کارتِ خاکستریِ هم‌وزن که مثل یک دیوار خوانده می‌شدند. حالا زمینهٔ
   سفید دارند (مثلِ بقیهٔ کارت‌های صفحه)، یک خطِ نارنجیِ باریک در لبهٔ
   شروع که می‌گوید «این‌ها دردند، نه قابلیت»، و تیترِ پررنگ‌تر. */
.pain{ background:var(--white); border-style:solid; box-shadow:var(--sh-1);
  border-color:var(--line);
  border-inline-start:3px solid color-mix(in srgb, #C0532B 70%, transparent); }
.pain::after{ display:none; }
.pain h3{ font-size:16px; color:var(--ink); font-weight:700; }
.pain p{ color:var(--ink-soft); }
.pain:hover{ border-color:var(--line);
  border-inline-start-color:#C0532B; box-shadow:var(--sh-2); }

/* ---------- سه نوع ---------- */
.kind{ position:relative; overflow:hidden; }
.kind::before{ content:""; position:absolute; inset:0 0 auto 0; height:4px; background:var(--accent); }
.kind.k-gen{ --accent:var(--s-gen); --accent-bg:var(--s-gen-bg); }
.kind.k-it{ --accent:var(--s-it); --accent-bg:var(--s-it-bg); }
.kind.k-fin{ --accent:var(--s-fin); --accent-bg:var(--s-fin-bg); }
.kind .tag{ display:inline-block; font-size:11.5px; font-weight:600; padding:3px 10px;
  border-radius:999px; background:var(--accent-bg); color:var(--accent); margin-bottom:9px; }
.kind ul{ margin:12px 0 0; padding:0 17px 0 0; color:var(--ink-soft); font-size:13.5px; }
.kind ul li{ margin-bottom:4px; }

/* ---------- شغل‌ها ---------- */
/* عکس‌های محصول. یک ستون روی گوشی، چون بریدنشان به دو ستون یعنی
   هیچ‌کدام خوانا نیست. */
.artline{ margin:16px 0 0; font-size:13px; }
.artline a{ color:inherit; opacity:.85; text-decoration:none; border-bottom:1px solid currentColor; }
.artline a:hover{ opacity:1; }
.shots{ display:grid; gap:18px; }
.shots figure{ margin:0; }
.shots img{ width:100%; height:auto; display:block; border:1px solid var(--line);
  border-radius:var(--r); box-shadow:var(--sh-1); background:var(--white); }
.shots figcaption{ margin-top:8px; font-size:12.5px; color:var(--ink-faint); text-align:center; }
@media (min-width:900px){ .shots{ grid-template-columns:1fr 1fr; }
  .shots figure:first-child{ grid-column:1 / -1; } }
.jobs{ display:grid; gap:9px; grid-template-columns:repeat(auto-fill, minmax(230px, 1fr)); }
.job{ display:flex; align-items:center; gap:10px; background:var(--white);
  border:1px solid var(--line); border-radius:var(--r); padding:12px 14px;
  transition:border-color .15s, box-shadow .15s;
  /* کاشی حالا لینکِ صفحهٔ همان شغل است، نه یک div؛ ولی باید دقیقاً
     مثلِ قبل دیده شود. */
  color:inherit; text-decoration:none; }
.job:hover{ border-color:color-mix(in srgb, var(--tone, var(--brand)) 45%, var(--line));
  box-shadow:var(--sh-1); }
.job .n{ font-weight:600; font-size:14px; flex:1; min-width:0; }
.job .c{ font-size:11.5px; white-space:nowrap; padding:2px 9px; border-radius:999px;
  color:var(--tone, var(--brand-ink));
  background:color-mix(in srgb, var(--tone, var(--brand)) 13%, var(--white)); }
.job .e{ font-size:16px; line-height:1; flex:0 0 auto;
  width:30px; height:30px; border-radius:9px; display:grid; place-items:center;
  background:color-mix(in srgb, var(--tone, var(--brand)) 13%, var(--white)); }
/* شغل‌ها زیادند و یک‌دست آبی بودنشان فهرست را یکنواخت می‌کرد. */
.jobs > .job:nth-child(5n+1){ --tone:var(--brand); }
.jobs > .job:nth-child(5n+2){ --tone:var(--s-it); }
.jobs > .job:nth-child(5n+3){ --tone:var(--s-fin); }
.jobs > .job:nth-child(5n+4){ --tone:var(--s-gen); }
.jobs > .job:nth-child(5n+5){ --tone:#1E7A4A; }

/* ---------- گام‌ها ---------- */
.steps{ counter-reset:s; display:grid; gap:14px; grid-template-columns:repeat(3,1fr); }
@media (max-width:760px){ .steps{ grid-template-columns:1fr; } }
.step{ background:var(--white); border:1px solid var(--line); border-radius:var(--r-lg);
  padding:21px; position:relative; }
.step::before{ counter-increment:s; content:counter(s);
  position:absolute; inset-block-start:-13px; inset-inline-start:21px;
  width:30px; height:30px; border-radius:50%; display:grid; place-items:center;
  background:linear-gradient(145deg, var(--tone, var(--brand)),
             color-mix(in srgb, var(--tone, var(--brand)) 70%, #000)); color:#fff;
  font-weight:700; font-size:14px; box-shadow:0 3px 10px rgba(18,62,128,.3); }
/* سه گام، سه رنگ — پیشرفت را دیدنی‌تر می‌کند تا سه دایرهٔ یک‌شکل. */
.steps > .step:nth-child(1){ --tone:var(--brand); }
.steps > .step:nth-child(2){ --tone:var(--s-it); }
.steps > .step:nth-child(3){ --tone:#1E7A4A; }
.step{ transition:border-color .15s, box-shadow .15s; }
.step:hover{ border-color:color-mix(in srgb, var(--tone, var(--brand)) 40%, var(--line));
  box-shadow:var(--sh-1); }
.step h3{ margin:9px 0 6px; font-size:16px; }
.step p{ margin:0; color:var(--ink-soft); font-size:13.8px; }

/* ---------- گام‌های نصب روی گوشی ----------
   شماره‌ها را خودِ <ol> می‌دهد، پس در راست‌به‌چپ هم سرِ جای خودشان‌اند
   و لازم نیست دستی نوشته شوند. */
.howto{ margin:11px 0 0; padding-inline-start:20px; padding-inline-end:0;
  color:var(--ink-soft); font-size:13.5px; line-height:2.05; }
.howto li{ margin-bottom:1px; }
.howto b{ color:var(--ink); font-weight:600; }
#app .card{ display:flex; flex-direction:column; }
/* دکمه ته کارت می‌چسبد تا سه کارت هم‌قد دیده شوند، هرچند متنشان
   هم‌اندازه نیست. */
#app .card .btn{ margin-top:auto; align-self:stretch; margin-block-start:15px; }
.app-note{ margin:18px auto 0; max-width:640px; text-align:center;
  font-size:12.5px; line-height:1.9; color:var(--ink-faint); }

/* ---------- امنیت ---------- */
.safe{ background:var(--white); border:1px solid var(--line); border-radius:var(--r-lg);
  padding:26px; box-shadow:var(--sh-1); }
.safe ul{ margin:0; padding:0 19px 0 0; }
.safe li{ margin-bottom:11px; color:var(--ink-soft); font-size:14px; }
.safe li b{ color:var(--ink); font-weight:600; }

/* ---------- پرسش‌ها ---------- */
details{ background:var(--white); border:1px solid var(--line); border-radius:var(--r);
  padding:14px 18px; margin-bottom:9px; }
details[open]{ border-color:var(--brand); }
summary{ cursor:pointer; font-weight:600; font-size:14.5px; list-style:none; }
summary::-webkit-details-marker{ display:none; }
summary::after{ content:"+"; float:left; color:var(--brand); font-weight:700; }
details[open] summary::after{ content:"−"; }
details p{ margin:10px 0 0; color:var(--ink-soft); font-size:13.8px; }

/* ---------- پایان ---------- */
.final{ background:linear-gradient(150deg, var(--brand), var(--brand-deep));
  border-radius:var(--r-lg); padding:40px 28px; text-align:center; color:#fff;
  box-shadow:var(--sh-2); }
.final h2{ margin:0 0 10px; font-size:24px; color:#fff; }
.final p{ margin:0 auto 22px; max-width:520px; color:rgba(255,255,255,.88); font-size:14.5px; }
.final .btn{ background:#fff; color:var(--brand-deep); border-color:transparent; }
.final .btn-ghost{ background:transparent; color:#fff; border-color:rgba(255,255,255,.55); }
.ask{ max-width:560px; margin:0 auto; text-align:start; }
.ask-row{ display:grid; gap:10px; grid-template-columns:1fr 1fr; margin-bottom:10px; }
@media (max-width:520px){ .ask-row{ grid-template-columns:1fr; } }
.ask input, .ask textarea{ width:100%; padding:12px 14px; border-radius:var(--r);
  border:1px solid rgba(255,255,255,.3); background:rgba(255,255,255,.12); color:#fff;
  font-family:inherit; font-size:14px; }
.ask input::placeholder, .ask textarea::placeholder{ color:rgba(255,255,255,.6); }
.ask input:focus, .ask textarea:focus{ outline:none; border-color:#fff;
  background:rgba(255,255,255,.18); }
.ask textarea{ resize:vertical; line-height:1.9; }
.ask-acts{ display:flex; gap:10px; justify-content:center; flex-wrap:wrap; margin-top:12px; }
.ask-note{ margin-top:10px; font-size:13px; color:rgba(255,255,255,.9); min-height:20px;
  text-align:center; }
.ways{ margin-top:18px; display:flex; gap:9px; justify-content:center; flex-wrap:wrap; }
.ways a{ color:#fff; text-decoration:none; font-size:13px; padding:7px 14px; border-radius:999px;
  border:1px solid rgba(255,255,255,.35); }
.ways a:hover{ background:rgba(255,255,255,.14); }

/* ---------- ردیف‌های شغلِ سازمانی ----------
   سه چیز از نسخهٔ اول زشت بود و هر سه را عکس نشان داد:

   قیمتِ هر بخش دو خط می‌شد («۲۵۰,۰۰۰» بالا و «تومان» پایین)، چون
   خانه‌ها عرضِ محتوا داشتند. حالا شبکه‌ای با ستون‌های هم‌عرض است و
   قیمت nowrap.

   بلندیِ کنترل‌های یک ردیف با هم فرق داشت — کشوی شغل ۴۳ پیکسل و
   دکمه‌ها ۳۰ — پس ردیف پلکانی به نظر می‌رسید. حالا همه ۴۲.

   و تابلوی بخش‌ها یک جعبهٔ شناور بود که معلوم نبود مالِ کدام ردیف
   است. حالا خودِ ردیف وقتی باز است قاب می‌گیرد، پس تابلو تویِ آن
   می‌نشیند نه زیرش. */
.oroles{margin:14px 0 0;padding:14px;border:1px solid var(--line);
  border-radius:var(--r);background:var(--paper)}
.oroles-head{display:flex;align-items:center;gap:10px;margin-bottom:12px;font-size:13.5px}
.oroles-head span{margin-inline-start:auto;color:var(--brand);font-weight:700;font-size:13px}

.orole{display:flex;align-items:center;gap:8px;flex-wrap:wrap;
  padding:7px;margin-bottom:7px;border-radius:12px;
  border:1px solid transparent;transition:border-color .16s, background .16s}
.orole.open{border-color:var(--line);background:var(--white)}
.orole select{flex:1 1 180px;min-width:0;height:42px;padding-block:0}

/* شمارنده یک کادر است، نه یک کادر و یک برچسبِ شناور کنارش */
.orole .cnt{flex:0 0 104px;display:flex;align-items:center;height:42px;
  padding-inline:10px;border:1px solid var(--line);border-radius:var(--r);
  background:var(--paper-2);transition:border-color .15s}
.orole .cnt:focus-within{border-color:var(--brand)}
.orole .cnt input{width:100%;min-width:0;padding:0;border:none;background:none;
  text-align:center;font-size:14px;color:var(--ink)}
.orole .cnt input:focus{outline:none}
.orole .cnt span{flex:none;font-size:11.5px;color:var(--ink-faint);padding-inline-start:4px}

.orole .secs,.orole .x{flex:none;height:42px;border-radius:var(--r);cursor:pointer;
  border:1px solid var(--line);background:var(--white);color:var(--ink-soft);
  font-family:inherit;transition:border-color .15s, color .15s}
.orole .secs{padding:0 14px;font-size:12.5px}
.orole .secs:hover{border-color:var(--brand);color:var(--brand)}
.orole .secs.on{border-color:var(--brand);color:var(--brand);background:var(--brand-soft)}
.orole .x{width:42px;padding:0;font-size:14px}
.orole .x:hover{border-color:var(--red,#A6222B);color:var(--red,#A6222B)}

/* شبکه، نه انبوهِ درهم: ستون‌های هم‌عرض و خانه‌های هم‌قد */
.orole-secs{flex:1 1 100%;display:none;margin-top:3px;padding:10px;
  border-radius:10px;background:var(--paper);border:1px solid var(--line-soft);
  grid-template-columns:repeat(auto-fill,minmax(196px,1fr));gap:7px}
.orole-secs.open{display:grid}
.orole-secs label{display:grid;grid-template-columns:auto 1fr auto;align-items:center;
  gap:9px;padding:9px 11px;border-radius:9px;cursor:pointer;
  background:var(--white);border:1px solid transparent;transition:border-color .15s}
.orole-secs label:hover{border-color:var(--line)}
.orole-secs label:has(input:checked){border-color:var(--brand);background:var(--brand-soft)}
.orole-secs input{margin:0;flex:none}
.orole-secs .nm{font-size:12.5px;color:var(--ink);min-width:0;
  overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
/* «۲۵۰,۰۰۰ تومان» نباید وسطش بشکند */
.orole-secs .pr{font-size:11px;color:var(--ink-faint);white-space:nowrap}
.orole-secs .none{grid-column:1/-1;font-size:12px;color:var(--ink-faint);padding:4px 2px}

.oroles-note{font-size:11.5px;color:var(--ink-faint);line-height:1.9;margin-top:10px}
@media (max-width:560px){
  .orole{gap:7px}
  .orole select{flex:1 1 100%}
  .orole .cnt{flex:1 1 auto}
  .orole-secs{grid-template-columns:1fr}
}

/* ---------- پلن‌ها و سفارش ---------- */
/* شش پلن روی یک شبکهٔ سه‌ستونه: سه بالا، سه پایین. auto-fit پیش از
   این چهار تا را بالا می‌چید و دو تا را پایین، که هم بی‌قواره بود هم
   ستونِ آخر را تنها می‌گذاشت. */
/* دو کارت، وسطِ صفحه. شبکهٔ سه‌ستونی برای شش کارت بود؛ با دو کارت
   همان شبکه آن‌ها را به لبه می‌چسباند و ستونِ سوم خالی می‌ماند. حالا
   هر کارت عرضِ خودش را دارد و مجموعشان وسط می‌نشیند. */
.plans{ display:flex; flex-wrap:wrap; justify-content:center; align-items:stretch;
  gap:20px; max-width:760px; margin-inline:auto; }
.plans > .plan{ flex:1 1 320px; max-width:360px; }
@media (max-width:620px){ .plans{ gap:16px; } .plans > .plan{ flex:1 1 100%; max-width:none; } }
/* کارت‌ها ستونی‌اند تا قدشان با هم یکی شود و دکمه‌ها در یک خط بنشینند —
   بدون آن، هر کارت به اندازهٔ متنِ خودش بلند می‌شد. */
.plan{ display:flex; flex-direction:column; position:relative; overflow:hidden;
  background:var(--white); border:1px solid var(--line); border-radius:var(--r-lg);
  padding:30px 26px 24px; text-align:center; box-shadow:var(--sh-1);
  transition:transform .18s, box-shadow .18s, border-color .18s; }
.plan::before{ content:""; position:absolute; inset-inline:0; top:0; height:4px;
  background:linear-gradient(90deg, var(--brand), var(--brand-deep)); }
.plan:hover{ transform:translateY(-3px); box-shadow:var(--sh-2); border-color:var(--brand); }
/* کارتِ سازمانی برجسته‌تر است، چون گران‌تر و کامل‌تر است و معمولاً
   همان چیزی است که سازمان‌ها دنبالش می‌آیند. */
.plan-org{ border-color:var(--brand); box-shadow:var(--sh-2); }
.plan-org::after{ content:"برای تیم‌ها"; position:absolute; top:14px; inset-inline-start:14px;
  font-size:10.5px; font-weight:700; letter-spacing:.02em;
  color:var(--brand); background:var(--brand-bg,rgba(26,79,163,.10));
  border-radius:999px; padding:4px 10px; }

.plan h3{ margin:0 0 4px; font-size:18px; font-weight:700; line-height:1.7; }
.plan .price{ font-size:30px; font-weight:800; color:var(--brand); margin:10px 0 4px;
  font-variant-numeric:tabular-nums; letter-spacing:-.01em; }
/* خطِ اول زیرِ قیمت می‌گوید عدد بابتِ چیست؛ خطِ دوم مدت. اولی مهم‌تر
   است، پس پررنگ‌تر می‌ماند. */
.plan .per{ font-size:12.5px; color:var(--ink-soft); line-height:1.95; }
.plan .per + .per{ color:var(--ink-faint); font-size:11.5px; }
.plan .pnote{ flex:1; font-size:13.5px; color:var(--ink-soft); line-height:2;
  text-align:center; margin:16px 0 20px; padding-top:16px;
  border-top:1px dashed var(--line); }
.plan .btn{ width:100%; padding-block:12px; font-size:14px; }
.order{ max-width:620px; margin:22px auto 0; }
.order h3{ margin:0 0 14px; font-size:16px; }
.order .ask-row{ display:grid; gap:10px; grid-template-columns:1fr 1fr; margin-bottom:10px; }
/* ردیف‌هایی که فقط برای یک نوعِ پلن‌اند با صفتِ hidden بسته می‌شوند،
   ولی display در CSS بر hidden می‌چربد و همیشه دیده می‌شدند. */
.order .ask-row[hidden], .ask-row[hidden]{ display:none; }
.order input[hidden]{ display:none; }

/* ---------- انتخابِ بخش‌ها ----------
   کاربر باید در یک نگاه ببیند چه چیزی در قیمت هست و چه چیزی نیست؛
   پس قیمتِ هر بخش کنارِ خودش می‌نشیند، نه در یک جدولِ جدا. */
.oseat{ display:flex; align-items:center; gap:9px; }
.oseat label{ font-size:12.5px; color:var(--ink-soft); white-space:nowrap; }
.oseat input{ flex:1 1 auto; min-width:0; }

.osec{ border:1px solid var(--card-border); border-radius:12px;
       padding:12px 13px; margin-bottom:10px; background:var(--paper); }
.osec-head{ display:flex; align-items:baseline; gap:9px; flex-wrap:wrap; margin-bottom:9px; }
.osec-head b{ font-size:13px; }
.osec-head span{ font-size:11.5px; color:var(--ink-faint); }
.osec-list{ display:grid; gap:7px; }
/* جدول، نه flex: با flex هر ردیف عرضِ خودش را می‌گرفت و نام‌ها
   وسطِ ردیف دو خطی می‌شدند. این‌طور چهار ستون در همهٔ ردیف‌ها
   هم‌تراز می‌مانند و نام جای کافی دارد. */
.osec-item{
  display:grid; grid-template-columns:auto 1fr auto auto;
  align-items:center; gap:10px; cursor:pointer;
  border:1px solid var(--card-border); border-radius:10px;
  padding:9px 11px; background:var(--white); font-size:12.5px;
}
.osec-item > input[type=checkbox]{ margin:0; }
.osec-item:hover{ border-color:var(--brass,#1A4FA3); }
/* بخشِ داخلِ قیمت انتخابی نیست، پس نباید شبیهِ دکمه باشد. */
.osec-item.free{ cursor:default; opacity:.8; background:transparent; }
.osec-item.free:hover{ border-color:var(--card-border); }
.osec-nm{ min-width:0; }
.osec-pr{ font-size:11.5px; color:var(--ink-soft); white-space:nowrap; }
.osec-cu{ display:flex; align-items:center; gap:5px; font-size:11.5px;
          color:var(--ink-faint); white-space:nowrap; cursor:pointer; }
.osec-cu input:disabled + *, .osec-cu input:disabled{ cursor:not-allowed; }

/* تفکیکِ مبلغ — تا «۷٬۰۵۰٬۰۰۰» عددی از ناکجا نباشد. */
/* پیغامِ «کمتر از پایه» زیرِ شمارشگر. جا همیشه هست تا با آمدنش
   فرم بالا و پایین نپرد. */
.seatnote{ min-height:17px; font-size:11.5px; color:var(--bad,#A6222B);
  margin:-4px 0 8px; }
.order input.bad{ border-color:var(--bad,#A6222B); }

.obill{ display:grid; gap:4px; margin:2px 0 10px; }
.obill div{ display:flex; justify-content:space-between; gap:12px;
            font-size:12px; color:var(--ink-soft); }
.obill b{ color:var(--ink); font-weight:600; }

/* روی موبایل «سفارشی» زیرِ همان ردیف می‌رود، وگرنه نام له می‌شود. */
@media (max-width:520px){
  .osec-item{ grid-template-columns:auto 1fr auto; row-gap:6px; }
  .osec-cu{ grid-column:2 / -1; justify-self:start; }
}
@media (max-width:520px){ .order .ask-row{ grid-template-columns:1fr; } }
.order input, .order select, .order textarea{ width:100%; padding:11px 13px;
  border:1px solid var(--line); border-radius:var(--r); background:var(--paper-2);
  color:var(--ink); font-family:inherit; font-size:14px; }
.order input:focus, .order select:focus, .order textarea:focus{ outline:none;
  border-color:var(--brand); }
.order textarea{ resize:vertical; line-height:1.9; }
.order .ask-acts{ justify-content:flex-start; }
.order .ask-note{ text-align:start; color:var(--ink-soft); }
.osum{ display:flex; align-items:center; font-weight:600; color:var(--brand-ink);
  background:var(--brand-soft); border-radius:var(--r); padding:0 14px; font-size:14px; }
.osum .was{ text-decoration:line-through; color:var(--ink-faint); font-weight:400;
  margin-inline-end:8px; font-size:13px; }
.cprow{ grid-template-columns:1fr auto !important; }
.cpnote{ font-size:13px; margin:2px 0 10px; min-height:20px; }
.cpnote.good{ color:#1E7A4A; }
.cpnote.bad{ color:#A6222B; }
:root[data-theme="dark"] .cpnote.good{ color:#5FB07E; }
:root[data-theme="dark"] .cpnote.bad{ color:#E8737C; }
.invoice{ max-width:620px; margin:22px auto 0; }
.invoice h3{ margin:0 0 10px; font-size:17px; }
.invoice .no{ font-size:23px; font-weight:700; letter-spacing:.06em; color:var(--brand);
  direction:ltr; }
.invoice .kv{ display:flex; justify-content:space-between; gap:12px; padding:9px 0;
  border-bottom:1px dashed var(--line); font-size:14px; }
.invoice .kv:last-of-type{ border-bottom:0; }
.invoice .kv b{ direction:ltr; }
.invoice .steps2{ margin:14px 0 0; padding:0 18px 0 0; color:var(--ink-soft); font-size:13.5px; }
.invoice .steps2 li{ margin-bottom:6px; }

footer{ padding:34px 0 46px; text-align:center; color:var(--ink-faint); font-size:12.5px; }
footer a{ color:var(--ink-soft); text-decoration:none; }
footer a:hover{ color:var(--brand); }
footer .sep{ opacity:.5; margin:0 8px; }
/* ---------- اتصال به ربات، بالای فرمِ سفارش ---------- */
.conn{ border:1px solid var(--line); border-radius:14px; padding:14px;
  background:var(--paper-2, rgba(127,127,127,.05)); margin-bottom:14px; }
.conn-head{ display:flex; gap:11px; align-items:flex-start; margin-bottom:11px; }
.conn-step{ width:26px; height:26px; flex:none; border-radius:50%; display:flex;
  align-items:center; justify-content:center; font-size:12.5px; font-weight:700;
  background:var(--btn, #123e80); color:#fff; }
.conn-head b{ font-size:13.5px; }
.conn-head p{ margin:3px 0 0; font-size:12px; line-height:1.9; opacity:.75; }
.conn-btns{ display:flex; gap:8px; flex-wrap:wrap; }
.conn-b{ text-decoration:none; }
.conn-load{ opacity:.6; font-size:13px; }
.conn-wait{ display:flex; align-items:center; gap:7px; flex-wrap:wrap;
  margin-top:10px; font-size:12px; opacity:.8; }
.conn-wait .dot{ width:7px; height:7px; border-radius:50%; background:var(--btn, #123e80);
  animation:connPulse 1.2s ease-in-out infinite; }
@keyframes connPulse{ 0%,100%{ opacity:.25; } 50%{ opacity:1; } }
@media (prefers-reduced-motion:reduce){ .conn-wait .dot{ animation:none; opacity:.7; } }
.conn-ok{ font-size:13px; display:flex; align-items:center; gap:8px; flex-wrap:wrap; }
.linkish{ border:0; background:none; padding:0; cursor:pointer; font:inherit;
  font-size:12px; color:var(--btn, #123e80); text-decoration:underline; }

/* ==================== حرکت ====================
   سه چیز، و هر سه فقط وقتی که کاربر حرکت را نخواسته باشد کنار می‌روند:

   یک) سربرگِ صفحه پشتِ سر هم می‌آید — تیتر، بعد متن، بعد دکمه‌ها.
   دو) هر دسته که به دید می‌رسد، آرام بالا می‌آید؛ اعضای یک دسته با
       فاصلهٔ کوتاه، پس شانزده چیپِ شغل‌ها موج‌وار می‌آیند نه یک‌باره.
   سه) هالهٔ پشتِ سربرگ خیلی آهسته نفس می‌کشد. بیست ثانیه یک رفت‌وبرگشت
       — آن‌قدر کند که موقع خواندن حواس را پرت نکند.

   هیچ‌کدام روی hover نیست: چیزی که زیرِ موس تکان بخورد، آزاردهنده است
   نه زنده. */
@keyframes heroIn{ from{ opacity:0; transform:translateY(18px); } to{ opacity:1; transform:none; } }
html.anim .hero h1,
html.anim .hero p.lead,
html.anim .hero .cta,
html.anim .hero p.note{ animation:heroIn .62s cubic-bezier(.22,.61,.36,1) backwards; }
html.anim .hero h1{ animation-delay:.06s; }
html.anim .hero p.lead{ animation-delay:.16s; }
html.anim .hero .cta{ animation-delay:.26s; }
html.anim .hero p.note{ animation-delay:.36s; }

@keyframes auroraBreathe{
  from{ transform:translate3d(0,0,0) scale(1); }
  to{ transform:translate3d(0,-7px,0) scale(1.02); }
}
html.anim .hero::before{ animation:auroraBreathe 20s ease-in-out infinite alternate; }

/* پنهان‌شدن فقط با کلاسِ .rv است که جاوااسکریپت می‌گذارد؛ پس اگر
   اسکریپت نرسید یا نگهبان کلاسِ anim را برداشت، چیزی گم نمی‌شود. */
html.anim .rv{ opacity:0; transform:translateY(16px); }
html.anim .rv.in{
  opacity:1; transform:none;
  transition:opacity .55s cubic-bezier(.22,.61,.36,1) var(--d,0ms),
             transform .55s cubic-bezier(.22,.61,.36,1) var(--d,0ms);
}
/* چیپ‌های شغل کوچک‌اند؛ از پایین که بیایند زیادی است، کمی هم باز شوند
   بهتر می‌نشیند. */
html.anim .job.rv{ transform:translateY(10px) scale(.96); }
html.anim .job.rv.in{ transform:none; }

@media (prefers-reduced-motion:reduce){
  html.anim .hero h1, html.anim .hero p.lead,
  html.anim .hero .cta, html.anim .hero p.note{ animation:none; }
  html.anim .hero::before{ animation:none; }
  html.anim .rv, html.anim .job.rv{ opacity:1; transform:none; transition:none; }
}
/* ---------- نوارِ پیشرفتِ خواندن ----------
   یک خطِ نازک لبهٔ پایینِ نوارِ چسبان که می‌گوید چقدر از صفحه خوانده
   شده. در راست‌به‌چپ از راست پر می‌شود، پس لنگرش راست است. */
.prog{
  position:absolute; inset-inline:0; bottom:-1px; height:2.5px; z-index:1;
  background:linear-gradient(90deg, var(--s-it), var(--brand));
  transform:scaleX(0); transform-origin:right center;
  transition:transform .1s linear; pointer-events:none;
}

/* ---------- قرصِ لغزانِ بخشِ جاری ----------
   به‌جای اینکه قرص برای هر گزینه خاموش و روشن شود، یک قرص است که
   می‌لغزد. اولِ فهرست در DOM می‌نشیند تا زیرِ نوشته‌ها بماند نه رویشان؛
   پس‌زمینهٔ خودِ لینک‌ها شفاف است و متن از رویش خوانده می‌شود. */
.topnav{ position:relative; }
.navdot{
  /* left فیزیکی، نه inset-inline-start: در راست‌به‌چپ آن یعنی right و
     قرص از لبهٔ راست شروع می‌شد، در حالی که offsetLeft همیشه از چپ
     سنجیده می‌شود — قرص ۲۸۷ پیکسل بیرونِ نوار می‌افتاد. */
  position:absolute; inset-block:2px; left:0; width:0;
  border-radius:999px; opacity:0; pointer-events:none;
  background:var(--brand-soft);
  transition:width .34s cubic-bezier(.22,.61,.36,1),
             transform .34s cubic-bezier(.22,.61,.36,1),
             opacity .2s;
}

/* ---------- موجِ زیرِ کلمهٔ کلیدی ----------
   تا دیروز همان اول آن‌جا بود. حالا بعد از نشستنِ تیتر کشیده می‌شود،
   از راست به چپ — مثل کسی که زیرِ کلمه خط می‌کشد. */
@keyframes swashDraw{ from{ transform:scaleX(0); opacity:0; } to{ transform:scaleX(1); opacity:1; } }
html.anim .hero h1 .hl::after{
  transform-origin:right center;
  animation:swashDraw .5s cubic-bezier(.22,.61,.36,1) .52s backwards;
}

/* ---------- پرسش‌ها ----------
   جوابْ باز که می‌شود سُر می‌خورد پایین، و نشانهٔ + با یک چرخش به −
   می‌رسد. بسته‌شدن فوری می‌ماند: محتوای details وقتی بسته است اصلاً
   کشیده نمی‌شود، پس چیزی نیست که آرام برود. */
@keyframes faqIn{ from{ opacity:0; transform:translateY(-7px); } to{ opacity:1; transform:none; } }
@keyframes markPop{ from{ transform:scale(.45) rotate(-90deg); } to{ transform:none; } }
html.anim details[open] > *:not(summary){
  animation:faqIn .3s cubic-bezier(.22,.61,.36,1) backwards;
}
html.anim details[open] summary::after{
  animation:markPop .26s cubic-bezier(.34,1.56,.64,1);
}

@media (prefers-reduced-motion:reduce){
  .prog{ transition:none; }
  .navdot{ transition:none; }
  html.anim .hero h1 .hl::after{ animation:none; }
  html.anim details[open] > *:not(summary),
  html.anim details[open] summary::after{ animation:none; }
}
</style>
</head>
<body>
{{PART:navicons}}

<div class="top"><div class="wrap">
  <a class="brand" href="/">
    <img src="/icon-sl-144.1.png" alt="SLTech" width="38" height="38">
    <b>SLTech</b>
  </a>
  <!-- تا پیش از این نوارِ بالا فقط لوگو و دکمهٔ ورود بود. صفحه هشت
       بخش دارد و هیچ راهی به آن‌ها نبود جز اسکرول کردن تا ته. -->
  <nav class="topnav" id="topnav" aria-label="بخش‌های صفحه">
    <span class="navdot" id="navdot" aria-hidden="true"></span>
    <!-- ترتیبِ این‌ها همان ترتیبِ بخش‌ها در صفحه است، نه سلیقه‌ای:
         خطِ زیرِ منو با اسکرول روی بخشِ جاری می‌لغزد و اگر ترتیب
         به هم بخورد، روی لینکِ اشتباه می‌ایستد.

         «دمو» و «شروع» از این‌جا برداشته شدند — هر دو در سربرگ
         دکمه و لینکِ خودشان را دارند، و ده لینک در یک نوار یعنی
         هیچ‌کدام. -->
    <a href="#why">چرا؟</a>
    <a href="#kinds">انواع</a>
    <a href="#look">نمایش</a>
    <a href="#jobs">شغل‌ها</a>
    <a href="#buy" class="buyLink" hidden>پلن‌ها</a>
    <a href="#app">روی گوشی</a>
    <a href="#faq">پرسش‌ها</a>
    <a href="/maghale/">مقاله‌ها</a>
  </nav>
  <div class="sp"></div>
  <button class="icon-btn" id="themeBtn" title="تم روز و شب" aria-label="تم روز و شب"><svg class="st-ic ic-moon" aria-hidden="true"><use href="#i-moon"></use></svg></button>
  <a class="btn btn-main" href="/login">ورود به کارتابل</a>
</div><div class="prog" id="prog" aria-hidden="true"></div></div>

<div class="wrap">

  <!-- سربرگ.

       تا دیروز چهار دکمهٔ هم‌وزن کنارِ هم بود — «شغل‌ها»، «دمو»،
       «چطور شروع کنم»، «اندروید» — و وقتی فروش روشن بود، پنج‌تا.
       چهار انتخابِ هم‌وزن یعنی هیچ انتخاب؛ آدم هیچ‌کدام را نمی‌زند.
       حالا یک دکمهٔ اصلی است (دیدنِ خودِ کارتابل، چون دیدن از خواندن
       بهتر است)، یکی کنارش اگر فروش روشن باشد، و بقیه لینکِ ساده.

       و عکسِ خودِ محصول آمد. محصولی که تمامش «دیدنی» است، بالای
       صفحه‌اش یک کادرِ خالی داشت و سه پاراگراف متن. -->
  <header class="hero">
    <div class="hero-txt">
      <h1>کارِ این ماهتان <span class="hl">یک‌جا</span> جمع است — نه در ذهن، نه پخش در چند جا</h1>
      <p class="lead">
        کارتابل ماهانه یک صفحهٔ کاری است برای خودتان: چک‌لیستِ آمادهٔ همان شغلی که دارید،
        برنامهٔ روزانه، داشبوردی که می‌گوید ماه چطور پیش می‌رود، و یک بخشِ رمزدار برای
        چیزهایی که نباید جایی بنویسیدشان.
      </p>
      <div class="cta">
        {{DEMO}}<a class="btn btn-main demoLink" href="/demo/">کارتابل را همین حالا ببینم</a>{{/DEMO}}
        <a class="btn btn-buy buyLink" href="#buy" hidden>پلن‌ها و قیمت</a>
        <a class="btn btn-ghost" href="#jobs">شغل‌ها را ببینم</a>
      </div>
      <p class="note">
        <a href="#how">چطور شروع کنم؟</a>
        <span class="dot">·</span>
        <!-- فایلِ نصبِ اندروید. «download» لازم است، وگرنه بعضی مرورگرها
             به‌جای دانلود، سعی می‌کنند بازش کنند. -->
        <a href="/sltech.apk" download>برنامهٔ اندروید</a>
        <span class="dot">·</span>
        در مرورگر باز می‌شود، روی موبایل هم
      </p>
    </div>
    <figure class="hero-shot">
      <img src="/shot-kartabl.2.webp" width="1280" height="853" decoding="async"
           alt="داشبوردِ کارتابل ماهانه: کارت‌های خلاصهٔ ماه، نمودارها و فهرستِ مهلت‌های نزدیک">
    </figure>
  </header>

  <section id="why">
    <div class="sec-head">
      <h2>چرا اصلاً چنین چیزی لازم است؟</h2>
      <p>اگر هیچ‌کدام از این‌ها برایتان آشنا نیست، احتمالاً لازمتان نمی‌شود.</p>
    </div>
    <div class="grid g3">
      <div class="card pain">
        <h3><span class="ic"><svg class="st-ic ic-ai" aria-hidden="true"><use href="#i-ai"></use></svg></span> کارها در سرتان است</h3>
        <p>کارِ ماه جایی نوشته نشده. یادتان می‌آید، ولی آخرِ ماه یکی‌شان یادتان نمی‌آید — و
           همان یکی معمولاً همانی است که نباید فراموش می‌شد.</p>
      </div>
      <div class="card pain">
        <h3><span class="ic"><svg class="st-ic ic-chat" aria-hidden="true"><use href="#i-chat"></use></svg></span> پخش است بین چند جا</h3>
        <p>چند تا در پیام‌ها، چند تا روی کاغذ، چند تا در یک اکسل روی لپ‌تاپ. هیچ‌کدام
           نمی‌داند آن یکی چه خبر دارد.</p>
      </div>
      <div class="card pain">
        <h3><span class="ic"><svg class="st-ic ic-trend-down" aria-hidden="true"><use href="#i-trend-down"></use></svg></span> گزارش دادن سخت است</h3>
        <p>مدیر می‌پرسد «ماه چطور پیش رفت؟» و شما باید از حافظه جواب بدهید یا نیم ساعت
           دنبال ردِ کارها بگردید.</p>
      </div>
      <div class="card pain">
        <h3><span class="ic"><svg class="st-ic ic-key" aria-hidden="true"><use href="#i-key"></use></svg></span> رمزها در یادداشتِ گوشی‌اند</h3>
        <p>رمزِ پنلِ شرکت‌ها، شمارهٔ قسط‌ها، دفترِ تلفنِ کاری — همه در جایی که اگر گوشی
           دست کسی بیفتد، همه‌اش را دارد.</p>
      </div>
      <div class="card pain">
        <h3><span class="ic"><svg class="st-ic ic-save" aria-hidden="true"><use href="#i-save"></use></svg></span> یک نسخه بیشتر ندارد</h3>
        <p>آن فایل اکسل روی یک لپ‌تاپ است. اگر لپ‌تاپ برود، هرچه در آن بوده هم رفته.</p>
      </div>
      <div class="card pain">
        <h3><span class="ic"><svg class="st-ic ic-repeat" aria-hidden="true"><use href="#i-repeat"></use></svg></span> هر ماه از صفر</h3>
        <p>اولِ هر ماه دوباره می‌نشینید و فهرستِ کارها را از نو می‌نویسید — همان فهرستی
           که ماه قبل هم نوشته بودید.</p>
      </div>
    </div>
  </section>

  <section id="what">
    <div class="sec-head">
      <h2>داخلِ هر کارتابل چه هست</h2>
      <p>این شش‌تا ستون‌فقرات‌اند و در همهٔ کارتابل‌ها هستند.</p>
    </div>
    <div class="grid g3">
      <div class="card"><h3><span class="ic"><svg class="st-ic ic-dash" aria-hidden="true"><use href="#i-dash"></use></svg></span> داشبورد</h3>
        <p>یک نگاه و می‌فهمید ماه چطور پیش می‌رود: چند کار مانده، چند تا سررسیدش نزدیک است،
           کدام دسته عقب افتاده.</p></div>
      <div class="card"><h3><span class="ic"><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg></span> چک‌لیست ماهانه</h3>
        <p>کارهای ماه با دسته، مسئول، روزِ مهلت و اولویت. ماهِ بعد از صفر شروع نمی‌کنید.</p></div>
      <div class="card"><h3><span class="ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></span> برنامهٔ روزانه</h3>
        <p>بیست‌وپنج روزِ کاری، هر روز کارِ اصلی و جلسه و شرکتِ مربوطه‌اش.</p></div>
      <div class="card"><h3><span class="ic"><svg class="st-ic ic-lock" aria-hidden="true"><use href="#i-lock"></use></svg></span> دیتای شخصی</h3>
        <p>بخشی با رمزِ جداگانهٔ خودتان: رمزِ شرکت‌ها، اقساط، دفتر تلفن، یا هر جدولی که
           خودتان تعریف کنید.</p></div>
      <div class="card"><h3><span class="ic"><svg class="st-ic ic-bot" aria-hidden="true"><use href="#i-bot"></use></svg></span> دستیار هوشمند</h3>
        <p>از دادهٔ خودِ کارتابلتان می‌پرسید: «این ماه چه چیزهایی عقب است؟» و جواب می‌گیرید.</p></div>
      <div class="card"><h3><span class="ic"><svg class="st-ic ic-book" aria-hidden="true"><use href="#i-book"></use></svg></span> راهنما و تنظیمات</h3>
        <p>راهنمای داخلِ خودِ صفحه، و تنظیماتی مثل رمز ورود و تم روز و شب.</p></div>
    </div>
  </section>

  <section id="kinds">
    <div class="sec-head">
      <h2>سه نوع کارتابل</h2>
      <p>هر سه همان ستون‌فقرات را دارند؛ فرقشان در بخش‌های تخصصی است.</p>
    </div>
    <div class="grid g3">
      <div class="card kind k-gen">
        <span class="tag">عمومی</span>
        <h3>برای هر شغلی</h3>
        <p>همان شش بخشِ اصلی، بدون چیزِ اضافه. اگر شغلتان در فهرستِ پایین هست،
           چک‌لیستِ آماده‌اش هم رویش می‌نشیند.</p>
        <ul><li>داشبورد و چک‌لیست و برنامهٔ روزانه</li>
            <li>دیتای شخصی و دستیار</li>
            <li>بخش‌های اختیاری: شرکت‌ها، تبدیل تاریخ</li></ul>
      </div>
      <div class="card kind k-it">
        <span class="tag">مدیر IT</span>
        <h3>زیرساخت و پشتیبانی</h3>
        <p>برای کسی که سرور و شبکه و کاربر دستش است.</p>
        <ul><li>سرورها و وضعیت بکاپ</li>
            <li>تاریخچهٔ بازدید و پشتیبانیِ شرکت‌ها</li>
            <li>خطوط و سرویس MVPN</li>
            <li>تبدیل تاریخ شمسی و میلادی</li></ul>
      </div>
      <div class="card kind k-fin">
        <span class="tag">مالی</span>
        <h3>حساب و سررسید</h3>
        <p>برای مدیر مالی و حسابداری، با هشت بخشِ مخصوص خودش.</p>
        <ul><li>اسناد دریافتنی و پرداختنی و سررسیدها</li>
            <li>بدهی‌ها، منابع و مصارف</li>
            <li>حساب‌های بانکی و بودجهٔ ماهانه</li>
            <li>طرف‌حساب‌ها</li></ul>
      </div>
    </div>
  </section>

  <!-- عکسِ خودِ محصول. تا امروز کسی که از گوگل می‌آمد هیچ تصویری
       نمی‌دید و باید از روی متن حدس می‌زد چه می‌خرد. این عکس‌ها دستی
       ساخته نشده‌اند: server/shots.mjs آن‌ها را از خودِ کارتابلِ
       نمایشی می‌گیرد، پس هیچ‌وقت با محصول فرق نمی‌کنند. -->
  <section id="look">
    <div class="sec-head">
      <h2>خودش این شکلی است</h2>
      <p>سه بخش از کارتابلِ نمایشی — همان چیزی که بعد از ورود می‌بینید.
         روی هرکدام بزنید تا بزرگ شود.</p>
    </div>
    <div class="shots">
      <figure><a href="/shots/checklist.jpg" target="_blank" rel="noopener">
        <img src="/shots/checklist.jpg" width="1680" height="880" loading="lazy"
             alt="چک‌لیست ماهانه: دسته، وظیفه، مسئول، مهلت و وضعیت هر کار"></a>
        <figcaption>چک‌لیست ماهانه — کارهای ماه با مسئول و مهلت</figcaption></figure>
      <figure><a href="/shots/daily.jpg" target="_blank" rel="noopener">
        <img src="/shots/daily.jpg" width="1680" height="880" loading="lazy"
             alt="برنامهٔ روزانه: کار هر روز، شرکت، وضعیت و تاریخ انجام"></a>
        <figcaption>برنامهٔ روزانه — روزبه‌روزِ ماه</figcaption></figure>
      <figure><a href="/shots/dashboard.jpg" target="_blank" rel="noopener">
        <img src="/shots/dashboard.jpg" width="1680" height="880" loading="lazy"
             alt="داشبورد: نمودار پیشرفت ماه و شمار کارهای انجام‌شده"></a>
        <figcaption>داشبورد — ماه چطور پیش می‌رود</figcaption></figure>
    </div>
  </section>

  <section id="jobs">
    <div class="sec-head">
      <h2>چک‌لیستِ آمادهٔ {{JOBCOUNT}} شغل</h2>
      <p>با انتخابِ شغل، کارتابل از روزِ اول پر است — نه یک جدولِ خالی. هر وظیفه دسته و
         مسئول و روزِ مهلت دارد، و همه‌شان از همان لحظه قابل ویرایش‌اند.</p>
    </div>
    <div class="jobs">
      {{JOBTILES}}
    </div>
    <p style="color:var(--ink-faint); font-size:13px; margin-top:14px;">
      روی هر کدام بزنید، کلِ چک‌لیستش را می‌بینید. شغلتان این‌جا نیست؟ کارتابلِ خالی هم هست — خودتان دسته‌ها و کارها را می‌نویسید.
      یا بگویید چه کاری می‌کنید تا چک‌لیستش را برایتان بسازیم.
    </p>
  </section>

  <section id="safe">
    <div class="sec-head">
      <h2>دادهٔ شما کجاست و چه کسی می‌بیندش</h2>
      <p>این بخش را با دقت بخوانید؛ اگر قرار است کارِ روزانه‌تان این‌جا بنشیند، حقتان است
         بدانید پشتش چه خبر است.</p>
    </div>
    <div class="safe">
      <ul>
        <li><b>هر کارتابل درِ خودش را دارد.</b> ورود با نام کاربری و رمز، و نشست با امضای
          دیجیتال نگه داشته می‌شود. ورود به یکی، به آن یکی دسترسی نمی‌دهد.</li>
        <li><b>رمزها خام ذخیره نمی‌شوند.</b> با PBKDF2 و صدهزار دور نگه داشته می‌شوند؛
          یعنی حتی کسی که به دیتابیس برسد رمزِ شما را ندارد.</li>
        <li><b>«دیتای شخصی» را خودِ سرور هم نمی‌تواند باز کند.</b> محتوایش در مرورگرِ
          خودتان با AES-256 رمز می‌شود و کلیدش هیچ‌وقت به سرور نمی‌رسد. اگر روزی دادهٔ
          سرور هم لو برود، آن بخش باز نمی‌شود.</li>
        <li><b>پشتیبان خودکار، دو بار در روز.</b> نسخهٔ کاملِ کارتابل نزد ما نگه داشته
          می‌شود. اگر روزی چیزی پاک شد یا خراب رفت، برمی‌گردانیمش.</li>
        <li><b>تاریخچه دارد.</b> هر تغییرِ مهم نسخهٔ قبلی‌اش نگه داشته می‌شود، پس یک
          اشتباه قابل برگشت است.</li>

      </ul>
    </div>
  </section>

  <section id="buy" hidden>
    <div class="sec-head">
      <h2>پلن‌ها</h2>
      <p>پلن را انتخاب کنید و فرم را پر. شمارهٔ فاکتور همان‌جا به شما داده می‌شود.</p>
    </div>
    <div class="plans" id="planList"></div>

    <form class="order card" id="orderForm" hidden>
      <h3 id="orderHead"></h3>
      <!-- اتصال به ربات: تا وصل نشود، شماره‌ای برای خبر دادن نداریم و
           فاکتور جایی نمی‌رود. برای همین اول از هر چیزِ دیگری می‌آید. -->
      <div class="conn" id="oConn">
        <div class="conn-head">
          <span class="conn-step">۱</span>
          <div>
            <b>اول وصل شوید</b>
            <p>سفارش و فاکتور از همین راه به خودتان می‌رسد. شماره‌تان را خودِ پیام‌رسان تأیید می‌کند.</p>
          </div>
        </div>
        <div class="conn-btns" id="oConnBtns"></div>
        <div class="conn-wait" id="oConnWait" hidden>
          <span class="dot"></span> منتظرِ تأییدِ شما در پیام‌رسان…
          <button type="button" class="linkish" id="oConnAgain">لینک دوباره</button>
        </div>
        <div class="conn-ok" id="oConnOk" hidden></div>
        <div class="ask-note" id="oConnNote"></div>
      </div>

      <div class="ask-row">
        <input type="text" id="oName" placeholder="نام و نام خانوادگی" autocomplete="name">
        <!-- فقط برای پلنِ سازمانی؛ برای شخصی پنهان می‌ماند. -->
        <input type="text" id="oOrgName" placeholder="نام سازمان" hidden>
      </div>
      <!-- شخصی: یک شغل و یک عدد. -->
      <div class="ask-row" id="oOneRow">
        <select id="oJob"><option value="">— شغل را انتخاب کنید —</option></select>
        <div class="oseat">
          <label for="oSeats" id="oSeatLb">تعداد کارتابل</label>
          <input type="number" id="oSeats" min="1" max="200" value="1" dir="ltr">
        </div>
      </div>

      <!-- سازمانی: یک سازمان یک شغل نیست. «۱۵ کاربر» یعنی مثلاً ۱
           مدیرعامل، ۵ حسابدار، ۲ دفتردار، ۳ بازرگانی و ۴ فنی — و هر
           کدام قالبِ کارتابلِ خودش را می‌خواهد. پس ردیف‌به‌ردیف. -->
      <div class="oroles" id="oRoles" hidden>
        <div class="oroles-head">
          <b>شغل‌ها و تعدادِ نفرات</b>
          <span id="oRolesSum"></span>
        </div>
        <div id="oRoleList"></div>
        <button type="button" class="btn btn-sm" id="oRoleAdd">＋ افزودن شغل</button>
        <div class="oroles-note">برای هر شغل، تعدادِ نفراتش را بنویسید. جمعشان
          می‌شود تعدادِ کارتابل‌های سازمان.</div>
      </div>
      <div class="seatnote" id="oSeatNote"></div>

      <!-- بخش‌های همان شغل. آن‌هایی که در قیمت هستند نشان داده می‌شوند
           ولی تیکشان قفل است؛ بقیه هرکدام قیمتِ خودش را دارد. -->
      <div class="osec" id="oSecBox" hidden>
        <div class="osec-head">
          <b>بخش‌های کارتابل</b>
          <span id="oSecHint"></span>
        </div>
        <div class="osec-list" id="oSecList"></div>
      </div>

      <div class="ask-row" id="oSharedRow" hidden>
        <input type="text" id="oSharedNote"
               placeholder="بخشِ مشترکِ سازمان — چه چیزی بین نفرات مشترک باشد؟">
      </div>

      <div class="obill" id="oBill"></div>
      <div class="ask-row">
        <div class="osum" id="oSum"></div>
      </div>
      <div class="ask-row cprow">
        <input type="text" id="oCoupon" dir="ltr" placeholder="کد تخفیف (اگر دارید)" autocomplete="off">
        <button class="btn" type="button" id="oCpGo">اعمال کد</button>
      </div>
      <div class="cpnote" id="oCpNote"></div>
      <textarea id="oNote" rows="2" placeholder="توضیح (اختیاری)"></textarea>
      <div class="ask-acts">
        <button class="btn btn-main" type="submit" id="oGo">ثبت سفارش</button>
        <button class="btn" type="button" id="oCancel">بی‌خیال</button>
      </div>
      <div class="ask-note" id="oNote2"></div>
    </form>

    <div class="card invoice" id="invoice" hidden></div>
  </section>

  <section id="how">
    <div class="sec-head">
      <h2>چطور شروع می‌شود</h2>
      <p>ثبت‌نامِ خودکار نداریم — عمدی است. هر کارتابل دستی ساخته می‌شود تا از همان اول
         شغل و بخش‌هایش درست تنظیم باشد.</p>
    </div>
    <div class="steps">
      <div class="step">
        <h3>می‌گویید چه کاری می‌کنید</h3>
        <p>شغلتان را می‌گویید و اینکه چند نفر قرار است کارتابل داشته باشند.</p>
      </div>
      <div class="step">
        <h3>کارتابل ساخته می‌شود</h3>
        <p>با چک‌لیستِ همان شغل، بخش‌هایی که لازم دارید، و نام کاربری و رمزِ خودتان.</p>
      </div>
      <div class="step">
        <h3>وارد می‌شوید</h3>
        <p>از همین سایت، با نام کاربری و رمز. از همان روزِ اول پر است و آماده.</p>
      </div>
    </div>
  </section>

  <!-- کارتابل روی گوشی. سه راه، و هر سه به یک جا می‌رسند — پس به‌جای
       یک «دانلود» تنها، هر سه با گام‌هایشان نوشته شده‌اند تا کسی دنبالِ
       راهی که ندارد نگردد. -->
  <section id="app">
    <div class="sec-head">
      <h2>روی گوشی، مثلِ یک برنامه</h2>
      <p>کارتابل همان صفحهٔ وب است و چیزِ تازه‌ای یاد نمی‌گیرید؛ ولی می‌تواند روی صفحهٔ
         خانهٔ گوشی بنشیند و بی‌نوارِ آدرس باز شود — با نوارِ دکمه‌های پایینی، و بعد از
         اولین باز شدن، بی‌اینترنت هم.</p>
    </div>
    <div class="grid g3">

      <div class="card">
        <h3><span class="ic"><svg class="st-ic ic-box" aria-hidden="true"><use href="#i-box"></use></svg></span> اندروید — با فایلِ نصب</h3>
        <p>اگر دوست دارید مثلِ هر برنامهٔ دیگری یک فایل بگیرید و نصب کنید:</p>
        <ol class="howto">
          <li>دکمهٔ پایین را بزنید تا فایل دانلود شود.</li>
          <li>روی فایلِ دانلودشده بزنید؛ اندروید یک بار اجازهٔ نصب می‌خواهد — بدهید.</li>
          <li>نشانهٔ <b>SLTech</b> روی صفحهٔ خانه می‌نشیند؛ از همان‌جا باز کنید.</li>
        </ol>
        <a class="btn btn-apk" href="/sltech.apk" download>
          <svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> دانلودِ فایلِ نصب
        </a>
      </div>

      <div class="card">
        <h3><span class="ic"><svg class="st-ic ic-globe" aria-hidden="true"><use href="#i-globe"></use></svg></span> اندروید — بی‌دانلود</h3>
        <p>اگر نمی‌خواهید فایلی دانلود کنید، خودِ کروم همین کار را می‌کند:</p>
        <ol class="howto">
          <li>با <b>Chrome</b> وارد <b>sltech.ir</b> شوید.</li>
          <li>منوی سه‌نقطهٔ بالای مرورگر را باز کنید.</li>
          <li><b>Install app</b> یا <b>افزودن به صفحهٔ اصلی</b> را بزنید.</li>
          <li>یک بار دیگر <b>نصب</b> را تأیید کنید.</li>
        </ol>
      </div>

      <div class="card">
        <h3><span class="ic"><svg class="st-ic ic-phone" aria-hidden="true"><use href="#i-phone"></use></svg></span> آیفون</h3>
        <p>برای آیفون نیازی به دانلود یا نصبِ برنامه نیست؛ فقط کافی است کارتابل را به
           صفحهٔ اصلیِ گوشی اضافه کنید:</p>
        <ol class="howto">
          <li>مرورگر <b>Safari</b> را باز کنید و وارد <b>sltech.ir</b> شوید.</li>
          <li>روی دکمهٔ <b>Share</b> (اشتراک‌گذاری) بزنید.</li>
          <li>گزینهٔ <b>Add to Home Screen</b> (افزودن به صفحهٔ اصلی) را انتخاب کنید.</li>
          <li>در آخر، روی <b>Add</b> (افزودن) بزنید.</li>
        </ol>
      </div>
    </div>
    <p class="app-note">هر سه راه به یک جا می‌رسند: همان کارتابل و همان داده. چیزی جدا
      نصب نمی‌شود که بخواهد به‌روز شود — هر تغییری که در سایت بدهیم، همان لحظه داخلِ
      برنامه هم هست.</p>
  </section>

  <section id="faq">
    <div class="sec-head"><h2>پرسش‌های پرتکرار</h2></div>

    <details>
      <summary>روی موبایل هم کار می‌کند؟</summary>
      <p>بله. در مرورگر باز می‌شود و برای صفحهٔ کوچک هم چیده شده. روی اندروید دو راهِ
         دیگر هم هست: از منوی کروم «افزودن به صفحهٔ اصلی»، یا
         <a href="/sltech.apk" download>فایلِ نصب (APK)</a> را بگیرید و مثلِ هر برنامهٔ
         دیگری نصبش کنید. هر دو همان کارتابل‌اند، فقط بی‌نوارِ آدرس و با نوارِ دکمه‌های
         پایینی.</p>
    </details>
    <details>
      <summary>اگر اینترنت قطع باشد چه؟</summary>
      <p>کارتابل با نسخهٔ داخلِ مرورگر بالا می‌آید و کار می‌کند؛ به‌محض وصل شدن، تغییرها
         خودشان بالا می‌روند.</p>
    </details>
    <details>
      <summary>چند نفر می‌توانند کارتابل داشته باشند؟</summary>
      <p>هر تعداد. هر کس کارتابل و دادهٔ کاملاً جدا دارد و هیچ‌کس دادهٔ دیگری را نمی‌بیند.</p>
    </details>
    <details>
      <summary>می‌شود بخش‌ها را کم و زیاد کرد؟</summary>
      <p>بله. برای هر کاربر جداگانه تعیین می‌شود کدام بخش‌ها باز باشد — مثلاً یک هلپ‌دسک
         شاید به بخش MVPN کاری نداشته باشد.</p>
    </details>
    <details>
      <summary>اگر رمزم را فراموش کنم؟</summary>
      <p>از همان صفحهٔ ورود دکمهٔ «رمز را فراموش کرده‌ام» هست؛ رمزِ تازه به پشتیبانی
         می‌رسد و از همان‌جا به دستتان می‌رسد — رمزِ قبلی از همان لحظه دیگر کار نمی‌کند.
         برای «دیتای شخصی» هم یک راهِ اضطراری هست، به شرطی که از قبل تنظیم شده باشد.</p>
    </details>
    <details>
      <summary>دادهٔ قبلی‌ام را می‌شود وارد کرد؟</summary>
      <p>اگر در اکسل است، بله. بگویید چه دارید تا ببینیم چطور منتقلش کنیم.</p>
    </details>
  </section>

  <section>
    <div class="final">
      <h2>کارتابلِ شغلِ خودتان را بگیرید</h2>
      <p>بگویید چه کاری می‌کنید و چند نفرید؛ کارتابل با چک‌لیستِ همان شغل آماده می‌شود.</p>
      <form id="askForm" class="ask">
        <div class="ask-row">
          <input type="text" id="askName" placeholder="نام شما" autocomplete="name">
          <input type="text" id="askContact" placeholder="تلگرام، شماره یا ایمیل" dir="ltr" autocomplete="off">
        </div>
        <textarea id="askText" rows="3" placeholder="چه کاری می‌کنید و چند نفرید؟"></textarea>
        <div class="ask-acts">
          <button class="btn" type="submit" id="askGo">بفرست</button>
          <a class="btn btn-ghost" href="/login">ورود به کارتابل</a>
        </div>
        <div class="ask-note" id="askNote"></div>
      </form>
      <div class="ways" id="ways"></div>
      <!-- مقاله‌ها جایی لازم دارد که از نوارِ بالا هم دیده شود و هم
           از تهِ صفحه: نوارِ بالا روی گوشی جمع می‌شود. -->
      <p class="artline"><a href="/maghale/">مقاله‌ها و نوشته‌ها ←</a></p>
    </div>
  </section>

</div>

<footer>
  <div class="wrap">
    <a href="/login">ورود به کارتابل</a>
    <span class="sep">·</span>
    <a href="#jobs">شغل‌ها</a>
    <span class="sep">·</span>
    <a href="#safe">امنیت</a>
    <div style="margin-top:9px;">SLTech — کارتابل ماهانه</div>
  </div>
</footer>

<script>
/* تم: انتخابِ کاربر روی همین مرورگر می‌ماند. */
(function(){
  const root = document.documentElement;
  const btn = document.getElementById("themeBtn");
  const paint = ()=>{ const d = root.getAttribute("data-theme") === "dark";
    btn.innerHTML = '<svg class="st-ic ic-' + (d ? "sun" : "moon") + '" aria-hidden="true">'
      + '<use href="#i-' + (d ? "sun" : "moon") + '"></use></svg>'; };
  paint();
  btn.addEventListener("click", ()=>{
    const dark = root.getAttribute("data-theme") === "dark";
    if(dark) root.removeAttribute("data-theme"); else root.setAttribute("data-theme","dark");
    try{ localStorage.setItem("sltech:theme", dark ? "light" : "dark"); }catch(e){}
    paint();
  });
})();

/* ---------- منوی بالا ----------
   کدام بخش جلوِ چشم است؟ IntersectionObserver این را ارزان می‌گوید،
   بی‌آنکه لازم باشد در رویدادِ اسکرول هر بار موقعیتِ همه حساب شود.

   نوارِ بالا چسبان است و حدودِ ۸۶px از دید را می‌گیرد، پس مرزِ بالا
   همان‌قدر پایین آورده می‌شود — وگرنه بخشی که زیرِ نوار پنهان است
   «فعال» حساب می‌شد. */
(function(){
  const nav = document.getElementById("topnav");
  if(!nav || !("IntersectionObserver" in window)) return;
  const links = [...nav.querySelectorAll("a[href^='#']")];
  const byId = {};
  links.forEach(a => { byId[a.getAttribute("href").slice(1)] = a; });

  /* روی صفحهٔ باریک نوار می‌لغزد و تبِ فعال ممکن است بیرون از دید
     باشد؛ خودش را وسط می‌آورد. همان کاری که نوارِ کارتابل می‌کند. */
  const show = a => {
    if(!a || nav.scrollWidth <= nav.clientWidth + 2) return;
    try{ a.scrollIntoView({ behavior:"smooth", inline:"center", block:"nearest" }); }catch(e){}
  };

  let current = null;
  const mark = id => {
    if(id === current) return;
    current = id;
    links.forEach(a => a.classList.remove("on"));
    const a = byId[id];
    if(a){ a.classList.add("on"); show(a); }
  };

  /* از میانِ بخش‌هایی که همین حالا دیده می‌شوند بالاترین انتخاب
     می‌شود: وقتی دو بخش هم‌زمان در دیدند، آن که خوانده می‌شود
     بالایی است. ترتیب از خودِ منو می‌آید، نه از ترتیبِ رویدادها. */
  const order = links.map(a => a.getAttribute("href").slice(1));

  /* اول با IntersectionObserver نوشته بودمش و جواب نداد: با حاشیهٔ
     پایینی، کادرِ دید آن‌قدر کوچک می‌شد که بخش‌های آخر اصلاً داخلش
     نمی‌افتادند و منو روی «شروع» گیر می‌کرد. تنظیمِ آن حاشیه هم یعنی
     حدس زدنِ عددی که با بلند و کوتاه شدنِ بخش‌ها عوض می‌شود.

     این ساده‌تر است و حدس ندارد: «بخشِ جاری» آخرین بخشی است که سرش
     از زیرِ نوارِ بالا رد شده. هشت تا getBoundingClientRect در هر
     قابِ اسکرول هزینه‌ای ندارد. */
  const LINE = 96;                       /* کمی پایین‌ترِ نوارِ چسبان */
  const atEnd = () =>
    innerHeight + scrollY >= document.documentElement.scrollHeight - 4;

  const pick = () => {
    let best = null;
    for(const id of order){
      const el = document.getElementById(id);
      if(!el || el.hidden) continue;
      if(el.getBoundingClientRect().top <= LINE) best = id;
    }
    /* ته صفحه استثناست: آخرین بخش هیچ‌وقت سرش به آن خط نمی‌رسد،
       چون جایی برای اسکرول کردن نمانده. */
    if(atEnd()){
      for(let i = order.length - 1; i >= 0; i--){
        const el = document.getElementById(order[i]);
        if(el && !el.hidden){ best = order[i]; break; }
      }
    }
    if(best) mark(best);
  };

  let queued = false;
  const onScroll = () => {
    if(queued) return;
    queued = true;
    requestAnimationFrame(() => { queued = false; pick(); });
  };
  addEventListener("scroll", onScroll, { passive: true });
  addEventListener("resize", onScroll);
  pick();
})();

/* ---------- فرمِ تماس ----------
   پیام همان‌جا ذخیره می‌شود و در پنل دیده می‌شود؛ خبرش هم به هر دو
   ربات می‌رود. پس «رسید» را وقتی می‌گوییم که واقعاً ثبت شده باشد. */
document.getElementById("askForm").addEventListener("submit", async (e)=>{
  e.preventDefault();
  const btn = document.getElementById("askGo");
  const note = document.getElementById("askNote");
  const text = document.getElementById("askText").value.trim();
  const contact = document.getElementById("askContact").value.trim();
  note.textContent = "";
  if(!text){ note.textContent = "یک خط بنویسید تا بدانیم چه می‌خواهید."; return; }
  if(!contact){ note.textContent = "یک راهِ تماس بگذارید، وگرنه جوابی نمی‌شود داد."; return; }
  btn.disabled = true; btn.textContent = "…";
  try{
    const r = await fetch("/api/sl/contact", { method:"POST",
      headers:{ "Content-Type":"application/json" },
      body: JSON.stringify({ name: document.getElementById("askName").value.trim(),
                             contact, text }) });
    const d = await r.json().catch(()=>({}));
    if(r.ok && d.ok){
      document.getElementById("askForm").reset();
      note.textContent = "✅ رسید. به‌زودی از همان راهی که گفتید جواب می‌دهیم.";
    } else note.textContent = d.error || "نشد. کمی بعد دوباره امتحان کنید.";
  }catch(err){ note.textContent = "نشد. اتصالتان را ببینید و دوباره بفرستید."; }
  btn.disabled = false; btn.textContent = "بفرست";
});

/* ---------- پلن‌ها و سفارش ----------
   پلن‌ها از تنظیماتِ پنل می‌آیند. اگر پلنی تعریف نشده باشد، این بخش
   اصلاً نشان داده نمی‌شود — بهتر از یک فهرستِ خالیِ «به‌زودی». */
/* شغل‌ها و بخش‌هایشان از سرور می‌آیند (همان جایی که کارتابل از آن
   ساخته می‌شود). پیش از این یک نسخهٔ دستی هم این‌جا بود و با اضافه
   شدنِ هر شغل، یکی‌شان عقب می‌ماند. */
let JOBS = [], SITE = { extraPrice: 0, customPrice: 0 }, FREE = ["datetools"], VLB = {};
const faD = n => String(n).replace(/[0-9]/g, d=>"۰۱۲۳۴۵۶۷۸۹"[d]);
const money = n => faD(Number(n||0).toLocaleString("en-US")) + " تومان";
const escH = t => String(t==null?"":t).replace(/[<>&"]/g,
  c=>({"<":"&lt;",">":"&gt;","&":"&amp;",'"':"&quot;"}[c]));
let PLANS = [], PICKED = null;

function showPlans(plans){
  PLANS = plans || [];
  if(!PLANS.length) return;
  document.getElementById("buy").hidden = false;
  document.querySelectorAll(".buyLink").forEach(a=> a.hidden = false);
  document.getElementById("planList").innerHTML = PLANS.map((p,i)=>{
    const org = p.tier === "org";
    const base = Math.max(1, Number(p.baseSeats) || 1);
    const per  = Number(p.perSeat) || 0;
    /* زیرِ قیمت باید بگوید این عدد بابتِ چیست، وگرنه «۴ میلیون» کنارِ
       «۱ میلیون» گران به نظر می‌رسد بی‌آنکه معلوم باشد چند نفر است. */
    const per1 = org
      ? "برای " + faD(base) + " نفر" + (per ? " — هر نفرِ اضافه " + money(per) : "")
      : "برای هر کارتابل";
    return `
    <div class="plan${org ? " plan-org" : ""}">
      <h3>${escH(p.name)}</h3>
      <div class="price">${escH(money(p.price))}</div>
      <div class="per">${escH(per1)}</div>
      <div class="per">${p.days ? faD(p.days) + " روز" : "بی‌مهلت"}</div>
      <div class="pnote">${escH(p.note || "")}</div>
      <button class="btn btn-main" data-plan="${i}">انتخاب</button>
    </div>`;
  }).join("");

  const jobSel = document.getElementById("oJob");
  JOBS.forEach(j=>{
    const o = document.createElement("option"); o.value = j.id; o.textContent = j.label;
    jobSel.appendChild(o);
  });
  jobSel.addEventListener("change", paintSections);

  document.querySelectorAll("[data-plan]").forEach(b=>{
    b.onclick = ()=>{
      PICKED = PLANS[Number(b.dataset.plan)];
      COUPON = null;
      document.getElementById("oCpNote").textContent = "";
      document.getElementById("invoice").hidden = true;
      const f = document.getElementById("orderForm");
      f.hidden = false;
      document.getElementById("orderHead").textContent =
        "سفارشِ پلنِ «" + PICKED.name + "»";
      tuneForm();
      /* کدِ اتصال همان لحظه ساخته می‌شود تا کاربر منتظرِ کلیکِ دوم
         نماند؛ اگر قبلاً وصل شده، دست نمی‌خورد. */
      connPaint();
      if(!CONN.ready) connStart();
      sumUp();
      f.scrollIntoView({ behavior:"smooth", block:"center" });
    };
  });
  /* عددِ کمتر از پایه را همان‌جا می‌گوییم، نه سرِ ثبتِ سفارش —
     صفتِ min جلوی تایپ را نمی‌گیرد، فقط اعتبارسنجیِ فرم را. */
  document.getElementById("oRoleAdd").addEventListener("click", ()=>{ addRole(); sumUp(); });
  document.getElementById("oSeats").addEventListener("input", ()=>{
    const el = document.getElementById("oSeats");
    const lo = seatMin();
    const n = Number(el.value) || 0;
    const note = document.getElementById("oSeatNote");
    note.textContent = (el.value !== "" && n < lo)
      ? "این پلن از " + faD(lo) + " نفر به بالاست." : "";
    el.classList.toggle("bad", el.value !== "" && n < lo);
    sumUp();
  });
  document.getElementById("oCpGo").addEventListener("click", applyCoupon);
  document.getElementById("oCoupon").addEventListener("keydown", e=>{
    if(e.key === "Enter"){ e.preventDefault(); applyCoupon(); }
  });
  document.getElementById("oCancel").onclick = ()=>{
    document.getElementById("orderForm").hidden = true; PICKED = null;
    connStop();
  };
}

let COUPON = null;   /* {code, off} — فقط بعد از تأییدِ سرور پر می‌شود */

/* کمترین تعدادِ این پلن. سازمانی از تعدادِ پایه شروع می‌شود. */
function seatMin(){
  if(!PICKED) return 1;
  return PICKED.tier === "org" ? Math.max(1, Number(PICKED.baseSeats) || 1) : 1;
}

/* ==================== ردیف‌های شغلِ سازمانی ====================
   هر ردیف یک شغل است با تعدادِ نفراتِ خودش و بخش‌های اضافهٔ خودش.
   «بخش‌های خودش» مهم است: هر شغل بخش‌های متفاوتی دارد و حسابدار
   بابتِ «VeeamBackup» پول نمی‌دهد. */
function roleRows(){
  return [...document.querySelectorAll('#oRoleList .orole')].map(row=>({
    job: row.querySelector('select').value,
    count: Math.max(1, Math.min(200, Number(row.querySelector('.cnt input').value) || 1)),
    views: [...row.querySelectorAll('.orole-secs input[data-v]')]
      .filter(c=>c.checked && !c.disabled).map(c=>c.dataset.v),
    customs: [...row.querySelectorAll('.orole-secs input[data-c]')]
      .filter(c=>c.checked && !c.disabled).map(c=>c.dataset.c)
  })).filter(r=>r.job);
}

function roleSeats(){ return roleRows().reduce((t,r)=>t+r.count, 0); }

/* بخش‌های همان شغل، داخلِ همان ردیف. بسته می‌ماند تا فرم شلوغ نشود —
   کسی که فقط تعداد می‌خواهد بدهد، نباید از کنارِ ده تیک رد شود. */
function paintRoleSecs(row){
  const box = row.querySelector('.orole-secs');
  const job = JOBS.find(j=>j.id === row.querySelector('select').value);
  const paid = job ? (job.views||[]).filter(v=>FREE.indexOf(v) < 0) : [];
  box.innerHTML = paid.length
    ? paid.map(v=>`<label><input type="checkbox" data-v="${escH(v)}">` +
        `<span class="nm">${escH(VLB[v]||v)}</span>` +
        `<span class="pr">${escH(money(viewPrice(v)))}</span></label>`).join("")
    : '<span class="none">این شغل بخشِ اضافه‌ای ندارد.</span>';
  row.querySelector('.secs').hidden = !paid.length;
}

function addRole(job, count){
  const list = document.getElementById("oRoleList");
  const row = document.createElement("div");
  row.className = "orole";
  row.innerHTML =
    '<select aria-label="شغل"><option value="">— شغل —</option>' +
    JOBS.map(j=>`<option value="${escH(j.id)}">${escH(j.label)}</option>`).join("") + '</select>' +
    '<div class="cnt"><input type="number" min="1" max="200" value="1" dir="ltr" aria-label="تعداد نفرات"><span>نفر</span></div>' +
    '<button type="button" class="secs" hidden>بخش‌ها</button>' +
    '<button type="button" class="x" title="حذف این شغل" aria-label="حذف این شغل">✕</button>' +
    '<div class="orole-secs"></div>';
  list.appendChild(row);
  if(job) row.querySelector('select').value = job;
  if(count) row.querySelector('.cnt input').value = String(count);
  row.querySelector('select').addEventListener("change", ()=>{ paintRoleSecs(row); sumUp(); });
  row.querySelector('.cnt input').addEventListener("input", sumUp);
  row.addEventListener("change", e=>{ if(e.target.matches('input[type=checkbox]')) sumUp(); });
  row.querySelector('.secs').addEventListener("click", ()=>{
    const b = row.querySelector('.orole-secs');
    const on = b.classList.toggle("open");
    row.querySelector('.secs').classList.toggle("on", on);
    /* خودِ ردیف قاب می‌گیرد، تا تابلو معلوم باشد مالِ کدام است */
    row.classList.toggle("open", on);
  });
  row.querySelector('.x').addEventListener("click", ()=>{
    row.remove();
    if(!document.querySelectorAll('#oRoleList .orole').length) addRole();
    sumUp();
  });
  paintRoleSecs(row);
  return row;
}

function seatCount(){
  /* سازمانی عددِ جداگانه ندارد: تعدادش جمعِ ردیف‌هاست. دو عددی که
     بتوانند با هم نخوانند، روزی نمی‌خوانند. */
  if(PICKED && PICKED.tier === "org") return roleSeats();
  const n = Number(document.getElementById("oSeats").value) || 0;
  return Math.max(seatMin(), Math.min(200, n));
}

/* فرم را به نوعِ پلن تنظیم می‌کند. «شخصی» و «سازمانی» فیلدهای متفاوتی
   می‌خواهند: سازمانی نامِ سازمان و بخشِ مشترک دارد، و شمارشگرش «نفر»
   است نه «کارتابل». */
function tuneForm(){
  if(!PICKED) return;
  const org = PICKED.tier === "org";
  const base = Math.max(1, Number(PICKED.baseSeats) || 1);

  document.getElementById("oOrgName").hidden  = !org;
  document.getElementById("oSharedRow").hidden = !org;
  document.getElementById("oSeatLb").textContent = org ? "تعداد نفرات" : "تعداد کارتابل";

  /* سازمانی ردیف‌ساز می‌گیرد و شخصی همان یک شغل و یک عدد. هر دو
     هم‌زمان دیده نمی‌شوند، وگرنه معلوم نیست کدام سند است. */
  document.getElementById("oOneRow").hidden = org;
  document.getElementById("oRoles").hidden  = !org;
  document.getElementById("oSecBox").hidden = org || document.getElementById("oSecBox").hidden;
  if(org && !document.querySelectorAll('#oRoleList .orole').length) addRole();

  /* سازمانی از تعدادِ پایه شروع می‌شود؛ کمتر از آن معنایی ندارد و
     قیمت را هم کم نمی‌کند، پس نگذاریم کاربر عددِ گمراه‌کننده بزند. */
  /* تعداد از پایهٔ همین پلن شروع می‌شود. اگر عددِ پلنِ قبلی بماند،
     کاربر کارتی را انتخاب می‌کند که «۴ میلیون» نوشته و فرم مبلغِ
     دیگری نشان می‌دهد — و دلیلش هیچ‌جا پیدا نیست. */
  const seat = document.getElementById("oSeats");
  seat.min = org ? String(base) : "1";
  seat.value = String(org ? base : 1);

  paintSections();
}

/* بخش‌های شغلِ انتخاب‌شده. آن‌هایی که در قیمت هستند تیکِ قفل دارند؛
   بقیه هرکدام قیمتِ خودش را نشان می‌دهد، و کنارِ هرکدام گزینهٔ
   «سفارشی» که هزینهٔ جداگانه دارد. */
/* قیمتِ یک بخش: اگر قیمتِ جدا دارد همان، وگرنه قیمتِ پیش‌فرض.
   همان قاعده‌ای که سرور دارد — این‌جا فقط برای نشان دادن. */
/* سرور قیمتِ هر بخش را حل‌شده می‌فرستد، پس این‌جا فقط خوانده می‌شود.
   پیش از این این تابع فرمولِ خودش را داشت و با سرور یکی نبود — آن‌جا
   قیمتِ پیش‌فرضِ هر بخش هم بود و این‌جا نه. نتیجه‌اش «۰ تومان» روی
   صفحه بود و عددی دیگر در فاکتور. */
function viewPrice(v){
  const own = Number((SITE.viewPrices || {})[v]);
  if(Number.isFinite(own) && own >= 0) return Math.round(own);
  return Math.max(0, Math.round(Number(SITE.extraPrice) || 0));
}

/* واحدِ شمارش: سازمانی «نفر» می‌شمارد و شخصی «کارتابل». یک جا نوشته
   شده تا در فهرستِ بخش‌ها و در فاکتور یکی باشد. */
function unitName(){
  return PICKED && PICKED.tier === "org" ? "نفر" : "کارتابل";
}

function paintSections(){
  const jid = document.getElementById("oJob").value;
  const job = JOBS.find(j => j.id === jid);
  const box = document.getElementById("oSecBox");
  const list = document.getElementById("oSecList");
  if(!job || !(job.views||[]).length){ box.hidden = true; list.innerHTML = ""; sumUp(); return; }

  box.hidden = false;
  /* سفارشی‌سازی یک‌بار حساب می‌شود، بخش‌ها نفر به نفر. چون این دو
     کنارِ هم‌اند و هر دو عدد دارند، باید در خودِ متن فرق بگذارند —
     وگرنه کاربر یکی را جای دیگری می‌خواند. */
  document.getElementById("oSecHint").textContent =
    SITE.customPrice ? "سفارشی‌سازیِ هر بخش " + money(SITE.customPrice) + " (یک‌بار)" : "";

  list.innerHTML = job.views.map(v=>{
    const free = FREE.indexOf(v) >= 0;
    const nm = VLB[v] || v;
    return `<label class="osec-item${free ? " free" : ""}">
      <input type="checkbox" data-view="${escH(v)}"${free ? " checked disabled" : ""}>
      <span class="osec-nm">${escH(nm)}</span>
      <span class="osec-pr">${free ? "در قیمت"
        : escH(money(viewPrice(v)) + " / " + unitName())}</span>
      ${free ? "" : `<label class="osec-cu"><input type="checkbox" data-custom="${escH(v)}" disabled>
         سفارشی</label>`}
    </label>`;
  }).join("");

  list.querySelectorAll("[data-view]").forEach(cb=>{
    cb.addEventListener("change", ()=>{
      /* «سفارشی» فقط وقتی معنا دارد که خودِ بخش خریده شده باشد. */
      const cu = list.querySelector('[data-custom="' + cb.dataset.view + '"]');
      if(cu){ cu.disabled = !cb.checked; if(!cb.checked) cu.checked = false; }
      sumUp();
    });
  });
  list.querySelectorAll("[data-custom]").forEach(cb=> cb.addEventListener("change", sumUp));
  sumUp();
}

/* بخش‌هایی که کاربر انتخاب کرده — رایگان‌ها شمرده نمی‌شوند. */
function pickedViews(){
  return [...document.querySelectorAll('#oSecList [data-view]')]
    .filter(cb => cb.checked && !cb.disabled).map(cb => cb.dataset.view);
}
function pickedCustoms(){
  return [...document.querySelectorAll('#oSecList [data-custom]')]
    .filter(cb => cb.checked && !cb.disabled).map(cb => cb.dataset.custom);
}

/* همان فرمولِ سرور. این‌جا فقط برای نشان دادن است؛ فاکتور را سرور
   می‌سازد و اگر جایی فرق کند، حرفِ سرور درست است. */
function calcTotal(){
  if(!PICKED) return { seatPart:0, extraPart:0, customPart:0, total:0 };
  const base = Math.max(0, Number(PICKED.price) || 0);
  const baseSeats = Math.max(1, Number(PICKED.baseSeats) || 1);
  const per = Math.max(0, Number(PICKED.perSeat) || 0);
  const seatPart = base + Math.max(0, seatCount() - baseSeats) * per;
  /* بخش‌ها نفر به نفر، سفارشی‌سازی یک‌بار — عینِ فرمولِ سرور.
     در حالتِ سازمانی، «نفر به نفر» یعنی نفراتِ همان ردیف: بخشی که
     فقط فنی‌ها خواسته‌اند، برای حسابدارها حساب نمی‌شود. */
  const org = PICKED.tier === "org";
  const rows = org ? roleRows() : [];
  const extraPart = org
    ? rows.reduce((t,r)=> t + r.count * r.views.reduce((s2,v)=> s2 + viewPrice(v), 0), 0)
    : seatCount() * pickedViews().reduce((t, v)=> t + viewPrice(v), 0);
  const customCount = org
    ? new Set(rows.flatMap(r=>r.customs)).size
    : pickedCustoms().length;
  const customPart = customCount * Math.max(0, Number(SITE.customPrice) || 0);
  return { seatPart, extraPart, customPart, total: seatPart + extraPart + customPart };
}

function sumUp(){
  if(!PICKED) return;
  if(PICKED.tier === "org"){
    const n = roleSeats();
    const min = seatMin();
    const el = document.getElementById("oRolesSum");
    el.textContent = n ? faD(n) + " نفر" + (n < min ? "  (این پلن از " + faD(min) + " نفر به بالاست)" : "") : "";
    el.style.color = n && n < min ? "var(--red, #A6222B)" : "";
  }
  const b = calcTotal();
  const full = b.total;

  /* تفکیک، تا معلوم باشد این عدد از کجا آمده. */
  const rows = [];
  const unit = unitName();
  rows.push(["پایه — " + faD(seatCount()) + " " + unit, b.seatPart]);
  /* عدد بدونِ «× چند نفر» گیج‌کننده بود: کاربر قیمتِ کنارِ بخش را
     می‌دید و جمعِ دیگری در فاکتور. حالا ضرب در خودِ سطر نوشته است. */
  if(b.extraPart)  rows.push(["بخش‌های اضافه — " + faD(seatCount()) + " " + unit, b.extraPart]);
  if(b.customPart) rows.push(["سفارشی‌سازی — یک‌بار", b.customPart]);
  document.getElementById("oBill").innerHTML =
    rows.length > 1
      ? rows.map(r=>`<div><span>${escH(r[0])}</span><b>${escH(money(r[1]))}</b></div>`).join("")
      : "";

  const box = document.getElementById("oSum");
  if(COUPON && COUPON.off > 0 && COUPON.total === full){
    box.innerHTML = `<span class="was">${escH(money(full))}</span>` + escH(money(full - COUPON.off));
  } else {
    /* هر چیزی که مبلغ را عوض کند، تخفیفِ قبلی را بی‌اعتبار می‌کند. */
    if(COUPON && COUPON.total !== full){
      COUPON = null;
      const n = document.getElementById("oCpNote");
      n.className = "cpnote"; n.textContent = "مبلغ عوض شد — کد را دوباره اعمال کنید.";
    }
    box.textContent = money(full);
  }
}

async function applyCoupon(){
  if(!PICKED) return;
  const btn = document.getElementById("oCpGo");
  const note = document.getElementById("oCpNote");
  const code = document.getElementById("oCoupon").value.trim();
  note.className = "cpnote"; note.textContent = "";
  if(!code){ COUPON = null; sumUp(); return; }
  btn.disabled = true;
  try{
    const r = await fetch("/api/sl/coupon", { method:"POST",
      headers:{ "Content-Type":"application/json" },
      body: JSON.stringify({ code, plan: PICKED.name, seats: seatCount(),
        views: pickedViews(), customs: pickedCustoms() }) });
    const d = await r.json().catch(()=>({}));
    if(r.ok && d.ok){
      COUPON = { code: d.code, off: d.off, total: d.total };
      note.className = "cpnote good";
      note.textContent = "✅ کد اعمال شد — " + money(d.off) + " تخفیف.";
    } else {
      COUPON = null;
      note.className = "cpnote bad";
      note.textContent = d.error || "این کد کار نکرد.";
    }
  }catch(e){ note.className = "cpnote bad"; note.textContent = "نشد. دوباره امتحان کنید."; }
  btn.disabled = false;
  sumUp();
}

/* ---------- اتصال به رباتِ SLTech ----------
   سایت کدی می‌گیرد، کاربر با آن به ربات می‌رود و شماره‌اش را تأیید
   می‌کند، و ما هر چند ثانیه می‌پرسیم تمام شد یا نه. شماره هیچ‌وقت از
   این‌جا فرستاده نمی‌شود — سرور خودش از همان کد برش می‌دارد. */
const CONN = { nonce:"", ready:false, phone:"", name:"", via:"" };
let connTimer = null;

function connStop(){ if(connTimer){ clearInterval(connTimer); connTimer = null; } }

function connPaint(){
  const btns = document.getElementById("oConnBtns");
  const wait = document.getElementById("oConnWait");
  const okb  = document.getElementById("oConnOk");
  if(CONN.ready){
    btns.hidden = true; wait.hidden = true; okb.hidden = false;
    okb.innerHTML = "✅ وصل شدید — <b>" + escH(faD(CONN.phone)) + "</b>" +
      (CONN.name ? " (" + escH(CONN.name) + ")" : "") +
      ' <button type="button" class="linkish" id="oConnOff">تغییر</button>';
    document.getElementById("oConnOff").onclick = ()=>{
      connStop(); CONN.nonce=""; CONN.ready=false; CONN.phone=""; CONN.name="";
      document.getElementById("oConnNote").textContent = "";
      connPaint();
    };
    return;
  }
  okb.hidden = true; btns.hidden = false;
}

async function connStart(){
  const note = document.getElementById("oConnNote");
  const btns = document.getElementById("oConnBtns");
  note.textContent = "";
  btns.innerHTML = '<span class="conn-load">…</span>';
  try{
    const r = await fetch("/api/sl/bot/start", { method:"POST" });
    const d = await r.json().catch(()=>({}));
    if(!(r.ok && d.ok)){
      btns.innerHTML = "";
      note.textContent = d.error || "اتصال آماده نیست.";
      return;
    }
    CONN.nonce = d.nonce;
    const L = d.links || {};
    btns.innerHTML =
      (L.telegram ? `<a class="btn btn-main conn-b" target="_blank" rel="noopener" href="${escH(L.telegram)}">ادامه با تلگرام</a>` : "") +
      (L.bale ? `<a class="btn conn-b" target="_blank" rel="noopener" href="${escH(L.bale)}">ادامه با بله</a>` : "");
    document.getElementById("oConnWait").hidden = false;
    connStop();
    connTimer = setInterval(connPoll, 3000);
    setTimeout(connStop, 10 * 60000);
  }catch(e){ btns.innerHTML = ""; note.textContent = "نشد. اتصالتان را ببینید."; }
}

async function connPoll(){
  if(!CONN.nonce || CONN.ready) return connStop();
  try{
    const r = await fetch("/api/sl/bot/check?nonce=" + encodeURIComponent(CONN.nonce));
    const d = await r.json().catch(()=>({}));
    if(r.status === 410){ connStop(); CONN.nonce = "";
      document.getElementById("oConnWait").hidden = true;
      document.getElementById("oConnNote").textContent = "وقتش گذشت — دوباره بزنید."; return; }
    if(d && d.status === "ready"){
      connStop();
      CONN.ready = true; CONN.phone = d.phone || ""; CONN.name = d.name || ""; CONN.via = d.via || "";
      const nm = document.getElementById("oName");
      if(nm && !nm.value.trim() && CONN.name) nm.value = CONN.name;
      connPaint();
    }
  }catch(e){ /* شبکه لغزید؛ دورِ بعد */ }
}

document.getElementById("oConnAgain").onclick = connStart;

document.getElementById("orderForm").addEventListener("submit", async (e)=>{
  e.preventDefault();
  if(!PICKED) return;
  const note = document.getElementById("oNote2");
  const btn = document.getElementById("oGo");
  const g = id => document.getElementById(id).value.trim();
  note.textContent = "";
  if(!CONN.ready){ note.textContent = "اول با تلگرام یا بله وصل شوید."; 
    document.getElementById("oConn").scrollIntoView({behavior:"smooth", block:"center"}); return; }
  if(!g("oName")){ note.textContent = "نامتان را بنویسید."; return; }
  btn.disabled = true; btn.textContent = "…";
  try{
    const r = await fetch("/api/sl/order", { method:"POST",
      headers:{ "Content-Type":"application/json" },
      body: JSON.stringify({ plan: PICKED.name, name: g("oName"), nonce: CONN.nonce,
        /* قالبِ کارتابل از خودِ شغل می‌آید، نه از یک کشوی جدا — کاربر
           نباید بداند «مالی» یا «عمومی» یعنی چه؛ شغلش را می‌گوید. */
        kind: (JOBS.find(j=>j.id===g("oJob"))||{}).kind || "gen",
        job: g("oJob"), seats: g("oSeats"), note: g("oNote"),
        views: pickedViews(), customs: pickedCustoms(),
        /* سازمانی ردیف می‌فرستد؛ سرور از روی همین‌ها تعداد و قیمت را
           خودش حساب می‌کند و به عددهای این صفحه اعتماد نمی‌کند. */
        lines: PICKED.tier === "org" ? roleRows() : [],
        orgName: g("oOrgName"), sharedNote: g("oSharedNote"),
        coupon: g("oCoupon") }) });
    const d = await r.json().catch(()=>({}));
    if(!(r.ok && d.ok)){ note.textContent = d.error || "نشد. کمی بعد دوباره."; }
    else showInvoice(d);
  }catch(err){ note.textContent = "نشد. اتصالتان را ببینید."; }
  btn.disabled = false; btn.textContent = "ثبت سفارش";
});

function showInvoice(d){
  document.getElementById("orderForm").hidden = true;
  const box = document.getElementById("invoice");
  const card = d.card
    ? `<div class="kv"><span>شمارهٔ کارت</span><b>${escH(d.card.replace(/(\d{4})(?=\d)/g, "$1-"))}</b></div>
       ${d.cardName ? `<div class="kv"><span>به نام</span><b>${escH(d.cardName)}</b></div>` : ""}`
    : `<div class="kv"><span>شمارهٔ کارت</span><b>در پیام به شما داده می‌شود</b></div>`;
  const at = u => String(u||"").replace(/^@/,"").replace(/^https?:\/\/[^/]+\//,"");
  const ways = [];
  if(d.telegram) ways.push(`<a href="https://t.me/${escH(at(d.telegram))}" target="_blank" rel="noopener">تلگرام</a>`);
  if(d.bale) ways.push(`<a href="https://ble.ir/${escH(at(d.bale))}" target="_blank" rel="noopener">بله</a>`);
  box.innerHTML = `
    <h3>✅ سفارشتان ثبت شد</h3>
    <div class="kv"><span>شمارهٔ فاکتور</span><span class="no">${escH(d.id)}</span></div>
    <div class="kv"><span>پلن</span><b>${escH(d.plan)}</b></div>
    ${d.discount > 0
      ? `<div class="kv"><span>مبلغ پلن</span><b>${escH(money(d.full))}</b></div>
         <div class="kv"><span>تخفیف (${escH(d.coupon)})</span><b>${escH(money(d.discount))}</b></div>
         <div class="kv"><span>قابل پرداخت</span><b>${escH(money(d.price))}</b></div>`
      : `<div class="kv"><span>مبلغ</span><b>${escH(money(d.price))}</b></div>` +
        (d.couponError ? `<div class="kv"><span>کد تخفیف</span><b>${escH(d.couponError)}</b></div>` : ``)}
    ${card}
    <ol class="steps2">
      <li>مبلغ را به همان کارت واریز کنید.</li>
      <li>تصویرِ فیش را همراهِ شمارهٔ فاکتور <b>${escH(d.id)}</b> برای ما بفرستید
          ${ways.length ? "— " + ways.join(" یا ") : ""}.</li>
      <li>تأیید که شد، کارتابلتان ساخته می‌شود و نام کاربری و رمزش را می‌گیرید.</li>
    </ol>
    <p style="color:var(--ink-faint); font-size:12.5px; margin:12px 0 0;">
      این شماره را یادداشت کنید؛ بدونش فیشتان معلوم نیست مالِ کدام سفارش است.</p>`;
  box.hidden = false;
  box.scrollIntoView({ behavior:"smooth", block:"center" });
}

/* راه‌های تماس از تنظیماتِ پنل می‌آید، نه از متنِ ثابتِ این صفحه. */
(async function ways(){
  try{
    const r = await fetch("/api/sl/site");
    const d = await r.json().catch(()=>({}));
    const s = (d && d.site) || {};
    const box = document.getElementById("ways");
    const esc = t => String(t==null?"":t).replace(/[<>&"]/g, c=>({"<":"&lt;",">":"&gt;","&":"&amp;",'"':"&quot;"}[c]));
    const link = (href, label)=> `<a href="${esc(href)}" target="_blank" rel="noopener">${esc(label)}</a>`;
    const at = u => String(u||"").replace(/^@/,"").replace(/^https?:\/\/[^/]+\//,"");
    const out = [];
    if(s.telegram) out.push(link("https://t.me/" + at(s.telegram), "تلگرام"));
    if(s.bale)     out.push(link("https://ble.ir/" + at(s.bale), "بله"));
    if(s.phone)    out.push(link("tel:" + s.phone, s.phone));
    if(s.email)    out.push(link("mailto:" + s.email, s.email));
    box.innerHTML = out.join("");
    SITE = s;
    JOBS = Array.isArray(d.jobs) ? d.jobs : [];
    FREE = Array.isArray(d.freeViews) ? d.freeViews : ["datetools"];
    VLB  = d.viewLabels || {};
    showPlans(s.plans);
  }catch(e){ /* نبودنش صفحه را خراب نمی‌کند */ }
})();

/* لینک‌های داخلِ صفحه نرم بروند، ولی نوارِ چسبانِ بالا رویشان نیفتد. */
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener("click", e=>{
    const el = document.querySelector(a.getAttribute("href"));
    if(!el) return;
    e.preventDefault();
    const y = el.getBoundingClientRect().top + window.scrollY - 70;
    window.scrollTo({ top:y, behavior:"smooth" });
  });
});

/* ---------- آوردنِ بخش‌ها ----------
   یک ناظر برای همهٔ صفحه: هرچه به دید برسد یک بار می‌آید و از فهرستِ
   تماشا بیرون می‌رود. پلن‌ها بعداً و با جاوااسکریپت ساخته می‌شوند، پس
   ناظرِ دومی هم هست که هر چیزِ تازه‌ای را به اولی معرفی می‌کند —
   این‌طور جایی که پلن‌ها ساخته می‌شود لازم نیست چیزی از این‌جا بداند. */
(function(){
  if(!document.documentElement.classList.contains("anim")) return;

  var SEL = ".sec-head, .card, .job, .step, .safe li, #faq details, .plan";
  var io = new IntersectionObserver(function(es){
    for(var i = 0; i < es.length; i++){
      if(!es[i].isIntersecting) continue;
      var el = es[i].target;
      el.classList.add("in");
      io.unobserve(el);
      /* عدد با همان تأخیرِ خودِ چیپ شروع می‌شود، نه زودتر */
      if(window.countUpIn && el.classList.contains("job"))
        window.countUpIn(el.querySelector(".c"),
                         parseInt(el.style.getPropertyValue("--d"), 10) || 0);
    }
  }, { rootMargin: "0px 0px -6% 0px", threshold: .05 });

  /* فاصلهٔ کوتاه بینِ اعضای یک دسته. سقف دارد، وگرنه چیپِ شانزدهم
     سه‌چهارم ثانیه بعد از اولی می‌آمد و دیگر «موج» نبود، «تأخیر» بود. */
  function scan(){
    var els = document.querySelectorAll(SEL), seen = [], counts = [];
    for(var i = 0; i < els.length; i++){
      var el = els[i];
      if(el.classList.contains("rv")) continue;
      var p = el.parentNode, k = seen.indexOf(p);
      if(k < 0){ k = seen.push(p) - 1; counts[k] = 0; }
      el.style.setProperty("--d", Math.min(counts[k]++, 7) * 45 + "ms");
      el.classList.add("rv");
      io.observe(el);
    }
  }
  scan();

  var t = null;
  new MutationObserver(function(){
    clearTimeout(t); t = setTimeout(scan, 120);
  }).observe(document.body, { childList:true, subtree:true });

  window.revealScan = scan;

  /* نگهبان را تازه حالا می‌خوابانیم، نه اولِ کار.
     اگر بالاتر از این خط چیزی می‌شکست و نگهبان از قبل خوابیده بود،
     ردیف‌هایی که scan علامت زده ولی به ناظر نرسانده بود برای همیشه
     نامرئی می‌ماندند. این‌طور هر شکستی به حالتِ «همه‌چیز پیدا» ختم
     می‌شود. */
  try{ clearTimeout(window.__animGuard); }catch(e){}
})();

/* ---------- نوارِ پیشرفت و خطِ لغزانِ منو ----------
   این دو به کلاسِ anim بسته نیستند: پیشرفتِ خواندن و «کجاییم» خبرند،
   نه تزئین. کسی که حرکت نمی‌خواهد، همان‌ها را بی‌لغزش می‌بیند —
   شیوه‌نامه گذارشان را برمی‌دارد، نه خودشان را. */
(function(){
  var prog = document.getElementById("prog");
  var nav  = document.getElementById("topnav");
  var dot  = document.getElementById("navdot");
  if(!prog && !nav) return;

  function paintProg(){
    if(!prog) return;
    var d = document.documentElement;
    var h = d.scrollHeight - innerHeight;
    var f = h > 4 ? Math.min(1, Math.max(0, (scrollY || d.scrollTop) / h)) : 0;
    prog.style.transform = "scaleX(" + f.toFixed(4) + ")";
  }

  /* offsetLeft نسبت به خودِ نوار سنجیده می‌شود، چون نوار position:relative
     است — پس در هر دو جهت و با نوارِ لغزانِ موبایل هم درست می‌نشیند. */
  function paintDot(){
    if(!nav || !dot) return;
    var a = nav.querySelector("a.on");
    if(!a || a.hidden){ dot.style.opacity = "0"; dot.style.width = "0"; return; }
    dot.style.width = a.offsetWidth + "px";
    dot.style.transform = "translateX(" + a.offsetLeft + "px)";
    /* زیرِ ۶۲۰ پیکسل فهرست دو ردیف می‌شود. با inset-block تنها، قرص
       قدِ هر دو ردیف را می‌گرفت و پشتِ پیوندِ ردیفِ دیگر هم می‌نشست. */
    dot.style.top = (a.offsetTop + 2) + "px";
    dot.style.bottom = "auto";
    dot.style.height = Math.max(0, a.offsetHeight - 4) + "px";
    dot.style.opacity = "1";
    /* حالا که قرص واقعاً نشست، پس‌زمینهٔ پشتیبانِ .on لازم نیست */
    document.documentElement.classList.add("hasdot");
  }

  /* پرشِ لنگر باید از زیرِ نوارِ چسبان رد شود. ارتفاعِ نوار با عرضِ
     صفحه عوض می‌شود (یک ردیف یا دو)، پس همین‌جا اندازه گرفته می‌شود
     نه با عددِ ثابت در شیوه‌نامه. */
  function paintBarH(){
    var bar = document.querySelector(".top");
    if(!bar) return;
    var h = Math.round(bar.getBoundingClientRect().height);
    if(h > 0) document.documentElement.style.setProperty("--barh", h + "px");
  }
  paintBarH();
  addEventListener("load", paintBarH);

  var queued = false;
  function tick(){
    if(queued) return;
    queued = true;
    requestAnimationFrame(function(){ queued = false; paintBarH(); paintProg(); paintDot(); });
  }
  addEventListener("scroll", tick, { passive:true });
  addEventListener("resize", tick);
  if(nav) nav.addEventListener("scroll", tick, { passive:true });

  /* کدام بخش «جاری» است را اسکریپتِ منو تصمیم می‌گیرد. به‌جای دست‌بردن
     در آن، همین‌جا تماشا می‌کنیم کِی کلاسِ on جابه‌جا می‌شود. */
  if(nav && "MutationObserver" in window)
    new MutationObserver(tick).observe(nav,
      { attributes:true, subtree:true, attributeFilter:["class","hidden"] });

  tick();
  addEventListener("load", tick);
})();

/* ---------- شمردنِ عددِ چیپ‌های شغل ----------
   «۱۵ وظیفه» از صفر بالا می‌آید، همان لحظه‌ای که چیپ می‌رسد — نه زودتر،
   وگرنه پشتِ شفافیت تمام می‌شود و کسی نمی‌بیندش. */
(function(){
  if(!document.documentElement.classList.contains("anim")) return;
  var FA = "۰۱۲۳۴۵۶۷۸۹";
  var faOf = function(n){ return String(n).replace(/[0-9]/g, function(d){ return FA[+d]; }); };

  window.countUpIn = function(el, delay){
    try{
      if(!el || el.__counted) return;
      var txt = el.textContent, m = txt.match(/[۰-۹0-9]+/);
      if(!m) return;
      var target = Number(m[0].replace(/[۰-۹]/g, function(d){ return String(FA.indexOf(d)); }));
      if(!isFinite(target) || target < 2 || target > 999) return;
      el.__counted = true;
      var head = txt.slice(0, m.index), tail = txt.slice(m.index + m[0].length);
      var put = function(n){ el.textContent = head + faOf(n) + tail; };
      put(0);
      setTimeout(function(){
        var t0 = 0, dur = 620;
        var step = function(ts){
          if(!t0) t0 = ts;
          var k = Math.min(1, (ts - t0) / dur);
          put(Math.round(target * (1 - Math.pow(1 - k, 3))));
          if(k < 1) requestAnimationFrame(step); else put(target);
        };
        requestAnimationFrame(step);
      }, delay || 0);
    }catch(e){ /* شمردن که نشد، عدد سرِ جایش است */ }
  };
})();
</script>

</body>
</html>
```


<a id="publictittpl"></a>
## `public/_t/it.tpl`

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="icon" type="image/png" href="{{ICON}}">
<link rel="apple-touch-icon" href="/app-icon-apple.2.png">
<!-- برنامهٔ اندروید: مانیفست برای هر کارتابل جداگانه ساخته می‌شود، پس
     نشانی‌اش نسبی است («/siamak/app.webmanifest»). -->
<link rel="manifest" href="app.webmanifest">
<meta name="theme-color" content="#EEF2F6">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="SLTech">
<meta name="application-name" content="SLTech">
<script>
/* تم ذخیره‌شده را پیش از رسم شدن صفحه می‌گذاریم؛ وگرنه صفحهٔ ورود
   روشن می‌ماند و بعد از ورود یک دفعه تاریک می‌شود. */
try{ if(localStorage.getItem("{{STORE}}" + ":theme") === "dark")
  document.documentElement.setAttribute("data-theme","dark"); }catch(e){}
</script>
<script>
/* چک‌لیستِ آمادهٔ شغلی که ادمین برای این کارتابل انتخاب کرده.
   فقط دانهٔ اولیه است: بعد از اولین ذخیره، داده مالِ کاربر است. */
window.KARTABL_JOB = {{JOBSEED}};
/* بخش‌های «دیتای شخصی» که ادمین برای این کاربر باز گذاشته. */
window.KARTABL_VAULT = {{VAULTSECS}};
window.KARTABL_SLUG  = "{{SLUG}}";
/* بخش‌هایی که ادمین برای این کاربر بسته است. */
window.KARTABL_OFF = {{FEATOFF}};
/* تاریخِ پایانِ مهلت. صفر یعنی بی‌مهلت. */
window.KARTABL_UNTIL = {{UNTIL}};
/* کارتابلِ نمایشی: بی‌رمز باز می‌شود و هرچه داخلش نوشته شود روی سرور
   نمی‌نشیند — فقط در همین مرورگر. */
window.KARTABL_DEMO = {{DEMO}} === 1;
/* نام‌هایی که بدنهٔ اصلیِ اسکریپت لازم دارد. پیش از این مستقیم داخلِ
   خودِ آن بدنه نوشته می‌شدند ({{STORE}} و امثالش) — یعنی آن بدنه برای
   هر کارتابل متنِ متفاوتی بود و نمی‌شد یک بار فرستاد و یک سال در
   مرورگر نگه داشت. حالا فقط همین چند خط فرق می‌کند. */
window.KARTABL_STORE    = "{{STORE}}";
window.KARTABL_FILEJSON = "{{FILEJSON}}";
window.KARTABL_FILEXLSX = "{{FILEXLSX}}";
window.KARTABL_DBCACHE  = "{{DBCACHE}}";
window.KARTABL_NAME     = "{{NAME}}";
window.KARTABL_API      = "{{API}}";
window.KARTABL_IDB      = "{{IDB}}";
</script>
<title>{{TITLE}}</title>
<style>
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:400;font-display:swap;
  src:url(/f/Vazirmatn-Regular.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:500;font-display:swap;
  src:url(/f/Vazirmatn-Medium.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:600;font-display:swap;
  src:url(/f/Vazirmatn-SemiBold.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:700;font-display:swap;
  src:url(/f/Vazirmatn-Bold.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:800;font-display:swap;
  src:url(/f/Vazirmatn-ExtraBold.2.woff2) format("woff2")}
</style>
<link rel="preload" as="font" type="font/woff2" href="/f/Vazirmatn-Regular.2.woff2" crossorigin>
{{PART:gatecss}}
<style>
  :root{
    --paper:#EEF2F6;
    --paper-deep:#E2E8EE;
    --ink:#0B2545;
    --ink-soft:#3E5164;
    --ink-faint:#8592A0;
    /* رنگِ هویت از لوگوی SLTech می‌آید، همان‌که پنل و صفحهٔ اصلی دارند. */
    --brass:#1A4FA3;
    --brass-deep:#123E80;
    --brass-bg:#E4EAF7;
    --green:#2F6B4F;
    --green-bg:#E3EFE7;
    --amber:#C98A2C;
    --amber-bg:#FBF1DF;
    --red:#A6222B;
    --red-bg:#F6E1E2;
    --teal:#0F6E63;
    --teal-bg:#E1EEEC;
    --purple:#5B3E8C;
    --purple-bg:#EAE4F2;
    --line:#DCE3E9;
    --card-border:#E1E7EC;
    --white:#FFFFFF;
    /* رنگ لهجهٔ کارت‌ها — در تم شب مقدار دیگری می‌گیرند (پایین شیوه‌نامه) */
    --c1:#0B9B95; --t1:#E2F3F2;
    --c2:#B07813; --t2:#F8F0DC;
    --c3:#6A45A8; --t3:#EDE7F5;
    --c4:#1E7A4A; --t4:#E3EFE7;
    --bad:#A6222B; --bad-bg:#F6E1E2; --bad-ink:#8E1D25;
    /* «جوهر» رنگ‌ها از خودِ رنگ جداست: همین رنگ وقتی متن می‌شود در شب باید
       روشن شود، ولی وقتی پس‌زمینهٔ دکمه است باید تیره بماند تا متنِ سفیدش
       خوانا بماند. --deep هم همان سرمه‌ایِ سطح‌هاست که نباید با متن قاطی شود. */
    --deep:#0B2545;
    --brass-ink:#14458F;
    --red-ink:#A6222B;
    --green-ink:#2F6B4F;
    --amber-ink:#C98A2C;
    --teal-ink:#0F6E63;
    --purple-ink:#5B3E8C;
    --font-display:'Vazirmatn', Tahoma, 'Segoe UI', 'Arial', sans-serif;
    --font-body:'Vazirmatn', Tahoma, 'Segoe UI', 'Arial', sans-serif;
    --radius:14px;
    --radius-sm:10px;
    --shadow: 0 1px 2px rgba(11,37,69,.05), 0 6px 18px rgba(11,37,69,.06);
    --shadow-lg: 0 4px 12px rgba(11,37,69,.08), 0 18px 40px rgba(11,37,69,.10);
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;height:100%;}
  body{
    font-family:var(--font-body);
    background:
      radial-gradient(1200px 500px at 100% -5%, rgba(14,139,139,.06), transparent 60%),
      radial-gradient(1000px 480px at -10% 0%, rgba(91,62,140,.05), transparent 55%),
      var(--paper);
    background-attachment:fixed;
    color:var(--ink);
    min-height:100vh;
    -webkit-font-smoothing:antialiased;
  }
  ::selection{ background:var(--brass); color:#fff; }


{{PART:untilwarn}}

  /* ---------- Top bar ----------
     نوار بالا یک تختهٔ سرمه‌ایِ پررنگ بود و از تمامِ صفحه سنگین‌تر می‌زد؛
     چشم اول می‌رفت سراغِ نوار، نه سراغِ کار. حالا مثل پنل مدیر کاغذیِ
     مات است: یک خط نازک زیرش، متنِ جوهری، و رنگِ برند فقط جایی که باید
     دیده شود. */
  .topbar{
    height:70px;
    background:color-mix(in srgb, var(--white) 86%, transparent);
    backdrop-filter:blur(10px) saturate(1.3);
    color:var(--ink);
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 28px;
    box-shadow:0 1px 2px rgba(11,37,69,.05);
    position:sticky; top:0; z-index:40;
    border-bottom:1px solid var(--card-border);
  }
  @supports not (backdrop-filter: blur(1px)){ .topbar{ background:var(--white); } }
  .brand{ display:flex; align-items:center; gap:12px; }
  /* روی کاغذِ روشن، نشان گِرد بریده می‌شود تا مثل یک مستطیلِ چسبانده‌شده
     به نظر نرسد — همان کاری که پنل مدیر و صفحهٔ ورود می‌کنند. */
  .brand .mark{
    height:42px; width:42px; flex:none; display:block;
    border-radius:50%; object-fit:cover;
    box-shadow:0 3px 10px rgba(18,46,110,.22);
  }
  .brand .titles{ line-height:1.15; }
  .brand h1{ font-family:var(--font-display); font-size:18px; margin:0; font-weight:700; letter-spacing:.2px; color:var(--ink); }
  /* این سه برچسبِ ریز روی زمینهٔ روشن نشسته‌اند؛ با --ink-faint کنتراستشان
     ۳:۱ می‌شد که برای متنِ ۱۱ پیکسلی کم است. یک پله تیره‌تر. */
  .brand small{ color:var(--ink-soft); font-size:11.5px; }
  .period{ display:flex; align-items:center; gap:8px; }
  .period input{
    font-family:var(--font-body); font-size:13px;
    background:var(--white); border:1px solid var(--card-border);
    color:var(--ink); border-radius:9px; padding:7px 10px; width:88px; text-align:center;
  }
  .period input::placeholder{ color:var(--ink-faint); }
  .period label{ font-size:12px; color:var(--ink-faint); }
  .period select{
    font-family:var(--font-body); font-size:13px;
    background:var(--white); border:1px solid var(--card-border);
    color:var(--ink); border-radius:9px; padding:7px 10px; min-width:120px; text-align:center;
  }
  .period select option{ color:var(--ink); }
{{PART:tablecss}}
{{PART:rownotecss}}
{{PART:updowncss}}
{{PART:cellpopcss}}
{{PART:rowdragcss}}
{{PART:tsortcss}}
{{PART:bulkaddcss}}
{{PART:runbookcss}}
{{PART:ledgercss}}
{{PART:studycss}}
{{PART:timepickcss}}
{{PART:snipcss}}
{{PART:zippercss}}
{{PART:ibancss}}
{{PART:ratescss}}
{{PART:tblxlsxcss}}
{{PART:subnetcss}}
{{PART:healthcss}}
{{PART:systemscss}}
{{PART:restorecss}}
{{PART:pingcss}}
{{PART:portcheckcss}}
{{PART:datepickcss}}
{{PART:daycalcss}}
  .mpop-carry{
    display:flex; align-items:center; gap:7px; margin:9px 2px 2px;
    font-size:12px; color:var(--ink-soft); cursor:pointer;
  }
  .mpop-carry input{ margin:0; }
  /* خانهٔ تیکِ تکرار در چک‌لیست: وسطِ ستون، و بزرگ‌تر از پیش‌فرض تا
     روی گوشی با شست هم زده شود. */
  .rep-cell{ text-align:center; }
  /* دوره‌های تکرار. کادرِ باریک، چون ستونش باریک است و متنش کوتاه. */
  .rep-box{
    width:100%; max-width:92px; cursor:pointer; font-family:var(--font-body);
    font-size:11.5px; font-weight:700; text-align:center; color:var(--ink-soft);
    background:var(--paper); border:1px solid var(--line); border-radius:999px;
    padding:4px 2px;
  }
  .rep-box:hover{ border-color:var(--brass); color:var(--brass-ink); }
  .rep-cell{ min-width:96px; }

  .mpop-note{ font-size:11.5px; color:var(--red-ink,#A6222B); line-height:1.9; min-height:19px; }


  /* ---------- Shell ---------- */
  .shell{ display:flex; align-items:flex-start; min-height:calc(100vh - 70px); }
  .sidebar{
    width:216px; flex:0 0 216px;
    padding:22px 14px;
    position:sticky; top:70px;
    height:calc(100vh - 70px);
    overflow:hidden;
    border-left:1px solid rgba(11,37,69,.07);
    background:linear-gradient(180deg, rgba(255,255,255,.55), rgba(255,255,255,.15));
    backdrop-filter:blur(4px);
    display:flex; flex-direction:column;
  }
  .nav-label{
    font-size:10.5px; font-weight:700; color:var(--ink-faint); letter-spacing:.6px;
    padding:0 12px; margin-bottom:8px; text-transform:uppercase;
  }
  .navbtn{
    display:flex; align-items:center; gap:9px;
    width:100%; text-align:right; border:none; background:transparent;
    font-family:var(--font-body); font-size:12.6px; font-weight:600; color:var(--ink-soft);
    line-height:1.45;
    padding:9px 11px; border-radius:11px; cursor:pointer; margin-bottom:2px;
    transition:background .15s, color .15s, box-shadow .15s;
    position:relative;
  }
  /* آیکن‌ها قبلاً هر کدام داخل یک مربعِ خاکستری بودند؛ چهارده مربعِ
     پشتِ هم، ستون را شلوغ می‌کرد و قدیمی به نظر می‌رسید. حالا آیکن
     خودش تنهاست و فقط پررنگی‌اش عوض می‌شود. */
  .navbtn .ic{
    font-size:15px; width:20px; height:20px; flex:0 0 20px;
    display:flex; align-items:center; justify-content:center;
    background:none; opacity:.62; transition:opacity .15s, transform .15s;
  }
  /* hover دکمه را ۲ پیکسل جابه‌جا می‌کرد. وقتی موس از فهرست رد می‌شود،
     هر ردیف به نوبت سُر می‌خورد و کلِ ستون می‌لرزد. رنگ به‌تنهایی
     می‌گوید «زیرِ موس این است» — جابه‌جایی لازم نیست. */
  .navbtn:hover{ background:rgba(11,37,69,.05); }
  .navbtn:hover .ic{ opacity:.9; }
  /* حالتِ فعال هم روشن شد: یک قرصِ کم‌رنگِ رنگِ برند به‌جای تختهٔ
     سرمه‌ای، تا با بقیهٔ صفحه هم‌وزن بماند. */
  .navbtn.active{
    background:var(--brass-bg); color:var(--brass-ink); box-shadow:none; transform:none;
  }
  .navbtn.active .ic{ opacity:1; }
  .navbtn.active::before{
    content:""; position:absolute; inset-inline-start:0; top:50%; transform:translateY(-50%);
    width:3px; height:20px; border-radius:0 3px 3px 0; background:var(--brass);
  }
  .navbtn-lock.active{ background:var(--purple-bg); color:var(--purple-ink); }
  .navbtn-lock.active::before{ background:var(--purple); }
  /* فهرست بخش‌ها هرقدر بلند شود خودش اسکرول می‌شود و پاورقی — پشتیبان،
     بازیابی و خروج — همیشه دمِ دست می‌ماند. قبلاً روی نمایشگر کوتاه
     همین دکمه‌ها از ته ستون می‌زدند بیرون. */
  .nav-list{
    flex:1 1 auto; min-height:0; overflow-y:auto;
    display:flex; flex-direction:column;
  }
  .sidebar-foot{
    flex:0 0 auto; padding-top:14px; border-top:1px solid rgba(11,37,69,.08);
    font-size:11px; color:var(--ink-faint); line-height:1.7;
    display:flex; flex-direction:column; gap:7px;
  }
  .sidebar-foot .save-hint{ min-height:15px; }
  .foot-actions{ display:flex; gap:6px; }
  .sidebar-foot .btn{ padding:7px 6px; font-size:11px; }
  .foot-actions .btn{ flex:1; }
  .foot-lock{ width:100%; }



  .content{ flex:1; padding:26px 30px 60px; min-width:0; }
  .view{ display:none; }
  .view.active{ display:block; animation:fade .25s ease; }
  @keyframes fade{ from{opacity:0; transform:translateY(4px);} to{opacity:1; transform:none;} }

  .section-title{
    font-family:var(--font-display); font-size:21px; font-weight:700; color:var(--ink);
    margin:2px 0 4px; position:relative; padding-right:15px;
  }
  .section-title::before{
    content:""; position:absolute; right:0; top:2px; bottom:2px; width:5px; border-radius:3px;
    background:linear-gradient(180deg,var(--brass),var(--brass-deep));
    box-shadow:0 2px 8px rgba(14,139,139,.35);
  }
  .section-sub{ color:var(--ink-faint); font-size:12.5px; margin-bottom:18px; }

  /* ---------- Cards ---------- */
  .grid-auto{ display:grid; gap:16px;
    grid-template-columns:repeat(auto-fit, minmax(260px,1fr)); }
  .cards{
    display:grid; grid-template-columns:repeat(auto-fit, minmax(148px,1fr)); gap:12px; margin-bottom:22px;
  }
  /* کاشی‌ها قبلاً شش گرادیانِ اشباع بودند و کنار هم مثل تبلیغ به نظر
     می‌رسیدند. حالا کارتِ سفیدند با یک نوارِ رنگی و عددِ رنگی: رنگ
     همان معنی را می‌رساند، بی‌آنکه صفحه را فریاد بزند. */
  .stat{
    border-radius:var(--radius); padding:15px 16px 16px;
    background:var(--white); color:var(--ink);
    border:1px solid var(--card-border);
    box-shadow:0 1px 2px rgba(11,37,69,.04), 0 6px 18px rgba(11,37,69,.06);
    position:relative; overflow:hidden; transition:transform .18s, box-shadow .18s;
    animation:statIn .4s ease backwards;
  }
  .stat::before{
    content:""; position:absolute; inset:0 0 auto 0; height:3px;
    background:var(--tone, var(--brass));
  }
  .stat:nth-child(1){ animation-delay:.02s; }
  .stat:nth-child(2){ animation-delay:.07s; }
  .stat:nth-child(3){ animation-delay:.12s; }
  .stat:nth-child(4){ animation-delay:.17s; }
  .stat:nth-child(5){ animation-delay:.22s; }
  .stat:nth-child(6){ animation-delay:.27s; }
  @keyframes statIn{ from{opacity:0; transform:translateY(8px);} to{opacity:1; transform:none;} }
  .stat:hover{ transform:translateY(-2px);
    box-shadow:0 2px 6px rgba(11,37,69,.06), 0 14px 30px rgba(11,37,69,.10); }

  /* کارتِ خوش‌آمد یک تختهٔ سرمه‌ایِ تمام‌عرض بود و بالای کارت‌های سفیدِ
     پایین‌تر مثل بنرِ تبلیغ می‌نشست. حالا خودش هم کارت است: کاغذِ روشن،
     یک نوارِ باریکِ رنگِ برند لبهٔ شروع، و ساعت و تاریخ دو چیپِ آرام. */
  .dash-hero{
    background:var(--white); color:var(--ink);
    border:1px solid var(--card-border);
    border-radius:var(--radius); padding:18px 22px; margin-bottom:18px;
    display:flex; align-items:center; justify-content:space-between; gap:14px; flex-wrap:wrap;
    box-shadow:var(--shadow); position:relative; overflow:hidden;
  }
  /* کارتابلِ مالی نوارِ پیشرفت ندارد، پس کارت فقط یک خوش‌آمد و یک
     تاریخ دارد. با بلندیِ قبلی یک کادرِ بزرگِ تقریباً خالی می‌شد. */
  .dash-hero:not(:has(.dh-pace)){ padding:12px 20px; }
  .dash-hero:not(:has(.dh-pace)) .dh-sub{ margin-top:2px; }
  .dash-hero:not(:has(.dh-pace)) .dh-date{ padding:6px 16px; }
  .dash-hero::after{
    content:""; position:absolute; inset-block:0; inset-inline-start:0;
    width:3px; background:var(--brass); pointer-events:none;
  }
  .dash-hero .dh-greet{ font-family:var(--font-display); font-size:16px; font-weight:700; color:var(--ink); position:relative; z-index:1; }
  .dash-hero .dh-sub{ font-size:11.5px; color:var(--ink-soft); margin-top:4px; position:relative; z-index:1; }
  .dash-hero .dh-date{
    background:var(--paper); border:1px solid var(--card-border); border-radius:12px;
    padding:9px 18px; font-size:11px; font-weight:600; color:var(--ink-soft);
    text-align:center; position:relative; z-index:1; width:132px; box-sizing:border-box;
  }
  .dash-hero .dh-date b{
    display:block; font-family:var(--font-display); font-size:14.5px; margin-top:4px;
    font-weight:700; color:var(--ink);
  }
  .topbar-clock{
    font-family:var(--font-display); font-size:13.5px; font-weight:700; color:var(--brass-ink);
    background:var(--brass-bg); border:1px solid transparent;
    border-radius:20px; padding:7px 4px; letter-spacing:1px; margin-inline-end:6px;
    display:inline-block; width:104px; box-sizing:border-box; text-align:center;
    font-variant-numeric:tabular-nums; white-space:nowrap;
  }

  /* ---------- Reminders banner ---------- */
  /* دو نوارِ هشدار (یادآورها و عقب‌افتاده‌ها) پشتِ هم می‌نشینند و با
     حاشیه‌های قبلی روی هم صد و ده پیکسل می‌شدند — یعنی محتوای اصلیِ
     داشبورد را از بالای صفحه هل می‌دادند بیرون. کوتاه‌ترشان کردم:
     همان حرف، در دوسومِ جا. */
  .reminders-banner{ display:flex; flex-direction:column; gap:6px; margin-bottom:10px; }
  .reminders-banner:empty{ display:none; }
  .reminder-item{
    display:flex; align-items:center; gap:9px; padding:7px 12px; border-radius:10px;
    background:var(--amber-bg); border:1px solid var(--amber); font-size:12px; color:var(--ink);
  }
  .reminder-item.overdue{ background:var(--red-bg); border-color:var(--red); }
  .reminder-item .ric{ font-size:16px; flex:0 0 auto; }
  .reminder-item .rtxt{ flex:1; line-height:1.7; }
  .reminder-item .rtxt b{ font-weight:700; }
  .reminder-item .rdismiss{
    border:none; background:transparent; color:var(--ink-faint); cursor:pointer; font-size:13px; padding:2px 6px;
  }
  .reminder-item .rdismiss:hover{ color:var(--red-ink); }

  /* ---------- Important star toggle (daily plan) ---------- */
  .star-btn{
    border:none; background:transparent; cursor:pointer; font-size:17px; line-height:1; padding:2px 4px;
    color:var(--ink-faint); transition:transform .12s;
  }
  .star-btn:hover{ transform:scale(1.18); }
  .star-btn.is-important{ color:var(--brass); }
  .reminder-popup{
    position:fixed; z-index:210; background:var(--white); border:1px solid var(--card-border); border-radius:14px;
    box-shadow:0 14px 36px rgba(11,37,69,.28); padding:0; display:none; width:252px; overflow:hidden;
  }
  .reminder-popup.open{ display:block; }
  .reminder-popup label{
    font-size:11.5px; color:#fff; display:block; padding:10px 14px; margin:0;
    background:linear-gradient(120deg,var(--deep) 0%,#173B5C 100%); font-weight:600;
  }
  .reminder-popup .rp-dategrid{
    display:grid; grid-template-columns:0.8fr 1.3fr 1fr; gap:6px; margin:14px 14px 10px;
  }
  .reminder-popup .rp-timegrid{
    display:grid; grid-template-columns:1fr auto 1fr; gap:6px; margin:0 14px 14px; width:64%;
    align-items:center;
  }
  .reminder-popup select{
    width:100%; box-sizing:border-box; border:1px solid var(--card-border); border-radius:8px;
    padding:7px 4px; font-family:var(--font-body); font-size:12.5px; color:var(--ink); background:var(--paper);
    text-align:center; cursor:pointer; transition:border-color .15s;
  }
  .reminder-popup select:focus{ outline:none; border-color:var(--brass); }
  /* این یک <label> است و «.reminder-popup label» بالاتر نوارِ عنوانِ
     پاپ‌آپ را می‌سازد — گرادیانِ سرمه‌ای با نوشتهٔ سفید. نسخهٔ اول
     فقط رنگِ نوشته را تیره کرد و پس‌زمینه را دست‌نخورده گذاشت، یعنی
     تیره روی تیره و عملاً ناخوانا. پس این‌جا همهٔ آن قاعده پس زده
     می‌شود، نه تکه‌اش. */
  .reminder-popup .rp-send{
    display:flex; align-items:center; gap:8px;
    background:var(--brass-bg); background-image:none;
    color:var(--brass-ink); font-weight:600; font-size:11.5px;
    padding:9px 14px; margin:0 0 10px; border-top:1px solid var(--card-border);
    cursor:pointer;
  }
  .reminder-popup .rp-send:hover{ filter:brightness(.97); }
  .reminder-popup .rp-send span{ flex:1; }
  .reminder-popup .rp-send input{
    accent-color:var(--brass); width:15px; height:15px; margin:0;
    flex:none; cursor:pointer;
  }
  .reminder-popup .rp-row{ display:flex; gap:6px; padding:0 14px 14px; }
  .reminder-popup .rp-row button{
    flex:1; border-radius:8px; padding:8px 6px; font-size:11.5px; cursor:pointer; font-family:var(--font-body);
    transition:opacity .15s;
  }
  .reminder-popup .rp-row button:hover{ opacity:.85; }
  .reminder-popup .rp-save{ border:none; background:var(--brass); color:#fff; font-weight:700; }
  .reminder-popup .rp-clear{ border:1px solid var(--card-border); background:transparent; color:var(--red-ink); }
  .reminder-popup .rp-close{ border:1px solid var(--card-border); background:transparent; color:var(--ink-soft); }

  /* ---------- On-screen reminder alert modal ---------- */
  .reminder-modal-overlay{
    position:fixed; inset:0; z-index:500; background:rgba(11,20,33,.55);
    display:none; align-items:center; justify-content:center; padding:16px;
    backdrop-filter:blur(1px);
  }
  .reminder-modal-overlay.open{ display:flex; }
  .reminder-modal{
    background:var(--white); border-radius:16px; padding:26px 24px; max-width:340px; width:100%;
    text-align:center; box-shadow:0 20px 50px rgba(0,0,0,.35);
    animation:rmPop .22s cubic-bezier(.2,.9,.3,1.2);
  }
  @keyframes rmPop{ 0%{ transform:scale(.85); opacity:0; } 100%{ transform:scale(1); opacity:1; } }
  .reminder-modal .rm-icon{ font-size:38px; margin-bottom:8px; }
  .reminder-modal .rm-title{ font-family:var(--font-display); font-size:16px; font-weight:700; color:var(--ink); margin-bottom:8px; }
  .reminder-modal .rm-msg{ font-size:13px; color:var(--ink-soft); line-height:1.8; margin-bottom:18px; }
  .reminder-modal .rm-ok{
    border:none; background:var(--brass); color:#fff; font-weight:700; border-radius:9px;
    padding:9px 26px; font-size:13px; cursor:pointer; font-family:var(--font-body);
  }

  .company-just-added{ animation:flashGreen 1.8s ease; }
  @keyframes flashGreen{
    0%{ background:var(--green-bg); } 100%{ background:transparent; }
  }
  .visit-add-confirm{ font-size:11.5px; color:var(--green-ink); font-weight:600; margin-inline-start:8px; }

  .dash-group-label{
    display:flex; align-items:center; gap:9px; font-size:12.5px; font-weight:700; color:var(--ink-soft);
    margin:22px 0 10px; padding-bottom:7px; border-bottom:1px solid var(--card-border);
  }
  /* رنگِ گروه این‌جاست، نه روی تک‌تکِ کارت‌ها. */
  .dash-group-label .dgl-ic{
    font-size:13px; width:24px; height:24px; flex:none; border-radius:8px;
    display:flex; align-items:center; justify-content:center;
    background:var(--dgl-bg, var(--brass-bg));
  }
  .dash-group-label.g-blue { --dgl-bg:var(--brass-bg); }
  .dash-group-label.g-amber{ --dgl-bg:var(--amber-bg); }
  .dash-group-label.g-teal { --dgl-bg:var(--teal-bg); }

  /* هر گروه از کارت‌های داشبورد یک نوارِ رنگیِ سه‌پیکسلی بالایش داشت؛
     کنارِ هم نامنظم به نظر می‌رسید و رنگ چیزی نمی‌گفت که عنوانِ گروه
     نگفته باشد. حالا همهٔ کارت‌ها یک‌شکل‌اند. کلاس‌ها مانده‌اند چون
     جاوااسکریپت و آزمون‌ها با همین‌ها کارت‌ها را پیدا می‌کنند. */
  .panel.accent-blue, .panel.accent-amber, .panel.accent-teal{ border-top:1px solid var(--card-border); }
  .stat .lbl{ font-size:12px; font-weight:600; color:var(--ink-soft);
    display:flex; align-items:center; gap:6px; }
  .stat .val{ font-family:var(--font-display); font-size:30px; font-weight:700;
    margin-top:7px; color:var(--tone, var(--brass)); line-height:1.25; }
  .stat .sub{ font-size:11.5px; font-weight:600; color:var(--ink-faint); margin-top:2px; }
  /* آبی و بنفش معنایی ندارند — «کل وظایف» و «درصد پیشرفت» شمارش‌اند،
     نه وضعیت. پس رنگِ برندِ تم را می‌گیرند تا با عوض شدنِ تم همراه
     شوند. سبز و کهربایی و قرمز و فیروزه‌ای می‌مانند: آن‌ها وضعیت را
     می‌گویند و با تم نباید معنی‌شان عوض شود. */
  .stat.blue  { --tone:var(--brass); }
  .stat.green { --tone:#1E7A4A; }
  .stat.teal  { --tone:#0A8F88; }
  .stat.amber { --tone:#B5791B; }
  .stat.red   { --tone:#A6222B; }
  .stat.purple{ --tone:var(--brass-deep); }
  /* «.stat.plain» و اندازهٔ آیکنِ کارت در شیوه‌نامهٔ مشترک‌اند
     (themecss)، تا قالبِ مالی هم همان را بگیرد. */
  :root[data-theme="dark"] .stat.blue  { --tone:var(--brass); }
  :root[data-theme="dark"] .stat.green { --tone:#5FB07E; }
  :root[data-theme="dark"] .stat.teal  { --tone:#1FA298; }
  :root[data-theme="dark"] .stat.amber { --tone:#DFA94F; }
  :root[data-theme="dark"] .stat.red   { --tone:#E8737C; }
  :root[data-theme="dark"] .stat.purple{ --tone:var(--brass); }

  /* ---------- Panels / grid ---------- */
  .grid2{ display:grid; grid-template-columns:1fr 1fr; gap:16px; margin-bottom:16px; }
  @media (max-width:900px){ .grid2{ grid-template-columns:1fr; } }
  .dt-row{ display:flex; gap:8px; }
  .dt-row select, .dt-row input[type="date"]{
    flex:1; box-sizing:border-box; border:1px solid var(--card-border); border-radius:8px;
    padding:9px 10px; font-family:var(--font-body); font-size:12.5px; color:var(--ink); background:var(--white);
  }
  .dt-row select:focus, .dt-row input:focus{ outline:none; border-color:var(--brass); }
  .dt-result{
    margin-top:14px; padding:12px 14px; background:var(--paper); border:1px solid var(--card-border); border-radius:10px;
    font-family:var(--font-display); font-size:15px; font-weight:700; color:var(--ink); text-align:center; min-height:20px;
  }
  .dt-diff-grid{ display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  @media (max-width:700px){ .dt-diff-grid{ grid-template-columns:1fr; } }
  .dt-diff-grid label{ font-size:11.5px; color:var(--ink-soft); display:block; margin-bottom:6px; }
  .dt-diff-result{ font-size:13px; line-height:2; }
  .dt-diff-result b{ color:var(--brass-ink); font-family:var(--font-display); font-size:16px; }
  .grid3{ display:grid; grid-template-columns:1fr 1fr 1fr; gap:16px; margin-bottom:16px; }
  @media (max-width:1100px){ .grid3{ grid-template-columns:1fr 1fr; } }
  @media (max-width:700px){ .grid3{ grid-template-columns:1fr; } }
  .panel{
    background:var(--white); border:1px solid var(--card-border); border-radius:var(--radius);
    box-shadow:var(--shadow); padding:18px 20px; transition:box-shadow .2s, transform .2s;
  }
  .panel:hover{ box-shadow:var(--shadow-lg); transform:translateY(-1px); }
  .panel h3{
    font-family:var(--font-display); font-size:14.5px; margin:0 0 14px; color:var(--ink); font-weight:700;
    {{PART:chartboxcss}}
  /* signature stamp */
  .stamp-wrap{ display:flex; align-items:center; justify-content:center; padding:10px 0 4px; }
  .stamp{
    width:168px; height:168px; border-radius:50%;
    border:3px solid var(--brass); position:relative;
    display:flex; align-items:center; justify-content:center;
    color:var(--brass-ink);
    opacity:.95;
  }
  .stamp::before{
    content:""; position:absolute; inset:9px; border-radius:50%;
    border:1.5px dashed var(--brass);
  }
  .stamp .stxt{ text-align:center; font-family:var(--font-display); }
  .stamp .stxt .pct{ font-size:30px; font-weight:700; display:block; line-height:1; }
  .stamp .stxt .lab{ font-size:10.5px; font-weight:600; letter-spacing:.5px; display:block; margin-top:5px; }

  /* ---------- Tables ---------- */
  table{ width:100%; border-collapse:collapse; font-size:12px; }
  /* سربرگِ جدول یک تختهٔ سرمه‌ای بود؛ حالا که نوار بالا روشن شده، همین
     تخته سنگین‌ترین چیزِ صفحه می‌شد. کاغذی‌اش می‌کنیم — خطِ پررنگِ زیرش
     همان کاری را می‌کند که رنگ می‌کرد. */
  thead th{
    background:var(--paper-deep); color:var(--ink-soft); font-weight:700; padding:10px 6px; text-align:center;
    position:sticky; top:0; font-size:11.5px; letter-spacing:.2px;
    border-bottom:2px solid var(--card-border);
  }
  .tbl-wrap table thead tr:first-child th:first-child{ border-top-right-radius:var(--radius); }
  .tbl-wrap table thead tr:first-child th:last-child{ border-top-left-radius:var(--radius); }
  tbody td{ padding:6px 6px; border-bottom:1px solid var(--line); text-align:center; vertical-align:middle; font-size:12px; transition:background .1s; }
  tbody tr:nth-child(even){ background:var(--paper); }
  tbody tr:hover{ background:var(--brass-bg); }

  /* ستونِ «زمان‌بندی» در فهرستِ سرورها، رنگی.
     رنگ از پرتکرار به کم‌تکرار می‌رود — سبزِ «روزانه دوبار» تا سرخِ
     «شش ماه یک بار» — پس خودش می‌گوید کدام سرور بیشتر محافظت می‌شود
     و کدام کمتر؛ ترتیبِ رنگ‌ها معنا دارد، تصادفی نیست.
     متن داخلِ خودِ خانه می‌مانَد، پس رنگ راهنمای جداگانه لازم ندارد.
     رنگِ خانه روی رنگِ hoverِ ردیف می‌نشیند، چون آن روی <tr> است و
     این روی <td>. */
  td.sch{
    background:var(--sch-bg, transparent);
    color:var(--sch-ink, inherit);
    font-weight:600;
  }
  /* نشانه یک نقطهٔ رنگی است که به خودِ متن می‌چسبد، نه نواری در لبهٔ
     خانه: نوار از دور شبیهِ خطِ جداکنندهٔ ستون می‌شد و وقتی همهٔ
     ردیف‌ها داشتندش، یک خطِ ممتد می‌ساخت که چیزی نمی‌گفت.
     ::before است، پس داخلِ textContent نمی‌آید و ویرایشِ خانه و
     ذخیره‌اش دست‌نخورده می‌مانَد. */
  td.sch::before{
    content:""; display:inline-block; vertical-align:middle;
    width:9px; height:9px; border-radius:50%;
    background:var(--sch, transparent);
    margin-inline-end:7px; margin-top:-2px;
  }
  /* خالی نشانه ندارد — چیزی برای گفتن نیست */
  td.sch-none::before{ display:none; }
  /* ناشناس: نقطهٔ توخالی، تا پیدا باشد ولی با پنج‌تای اصلی قاطی نشود */
  td.sch-other::before{ background:transparent; box-shadow:inset 0 0 0 2px var(--ink-faint); }
  td.sch-d2{ --sch:var(--green);  --sch-bg:var(--green-bg);  --sch-ink:var(--green-ink); }
  /* آبی، نه فیروزه‌ای: فیروزه‌ایِ این پالت کنارِ سبز تقریباً همان سبز
     دیده می‌شد و دو ردیفِ کنارِ هم از هم جدا نمی‌شدند — یعنی همان
     کاری که رنگ قرار بود بکند، نمی‌کرد. */
  td.sch-d1{ --sch:var(--brass);  --sch-bg:var(--brass-bg);  --sch-ink:var(--brass-ink); }
  td.sch-m1{ --sch:var(--amber);  --sch-bg:var(--amber-bg);  --sch-ink:var(--amber-ink); }
  td.sch-m4{ --sch:var(--purple); --sch-bg:var(--purple-bg); --sch-ink:var(--purple-ink); }
  td.sch-m6{ --sch:var(--red);    --sch-bg:var(--red-bg);    --sch-ink:var(--red-ink); }
  /* نوشته‌ای که در فهرستِ پنج‌تایی نیست — رنگی نمی‌گیرد ولی بی‌نشان هم
     نمی‌مانَد، تا غلطِ تایپی خودش را نشان بدهد. */
  td.sch-other{ --sch:transparent; --sch-bg:transparent; --sch-ink:var(--ink-soft); }
  td.sch-none{ --sch:transparent; --sch-bg:transparent; --sch-ink:var(--ink-faint); }
  .filter-row th{ background:var(--paper-deep); padding:4px 5px; position:sticky; top:34px; }
  {{PART:multifiltercss}}
  /* ---------- Chart drill-down modal ---------- */
  .cm-overlay{
    position:fixed; inset:0; background:rgba(11,37,69,.45); z-index:400; display:none;
    align-items:center; justify-content:center; padding:20px; backdrop-filter:blur(1px);
  }
  .cm-overlay.open{ display:flex; animation:cmFade .15s ease; }
  @keyframes cmFade{ from{opacity:0;} to{opacity:1;} }
  .cm-box{
    background:var(--white); border-radius:14px; width:100%; max-width:480px; max-height:80vh;
    display:flex; flex-direction:column; box-shadow:0 20px 60px rgba(11,37,69,.35);
    animation:cmPop .18s ease;
  }
  @keyframes cmPop{ from{opacity:0; transform:scale(.96) translateY(6px);} to{opacity:1; transform:none;} }
  .cm-head{
    display:flex; align-items:center; justify-content:space-between; gap:10px;
    padding:16px 18px; border-bottom:1px solid var(--line);
  }
  .cm-title{ font-family:var(--font-display); font-size:15px; font-weight:700; color:var(--ink); display:flex; align-items:center; gap:8px; }
  .cm-count{ background:var(--brass-bg); color:var(--brass-ink); border-radius:999px; padding:2px 10px; font-size:11.5px; font-weight:700; }
  .cm-close{ background:none; border:none; font-size:18px; color:var(--ink-faint); cursor:pointer; line-height:1; padding:4px; }
  .cm-close:hover{ color:var(--red-ink); }
  .cm-body{ padding:8px 10px; overflow-y:auto; }
  .cm-empty{ padding:30px 10px; text-align:center; color:var(--ink-faint); font-size:12.5px; }
  .cm-item{ padding:10px 10px; border-radius:8px; }
  .cm-item:hover{ background:var(--brass-bg); }
  .cm-item + .cm-item{ border-top:1px solid var(--line); }
  .cm-item-title{ font-weight:700; font-size:13px; color:var(--ink); margin-bottom:3px; }
  .cm-item-meta{ display:flex; flex-wrap:wrap; gap:8px; font-size:11px; color:var(--ink-faint); }
  .cm-item-meta span{ display:inline-flex; align-items:center; gap:3px; }
{{PART:daypickcss}}
  .remote-grid-wrap{ overflow-x:auto; border-radius:14px; }
  .remote-grid{ border-collapse:separate; border-spacing:0; font-size:12px; width:100%; }
  .remote-grid th, .remote-grid td{ border-bottom:1px solid var(--line); border-inline-start:1px solid var(--line); padding:10px 8px; text-align:center; }
  .remote-grid thead th{
    background:var(--paper-deep); color:var(--ink-soft); position:sticky; top:0; font-weight:700;
    border-inline-start:1px solid var(--card-border); border-bottom:2px solid var(--card-border); z-index:2;
  }
  .remote-grid thead th:first-child{ border-top-right-radius:12px; }
  .remote-grid thead th:last-child{ border-top-left-radius:12px; }
  .remote-grid tbody tr:nth-child(even) td{ background:var(--paper); }
  .remote-grid tbody tr:hover td{ background:var(--brass-bg); }
  .remote-grid tbody tr:nth-child(even) td.server-name{ background:var(--paper); }
  .remote-grid tbody tr:hover td.server-name{ background:var(--brass-bg); }
  .remote-grid td.server-name{ text-align:right; font-weight:600; white-space:normal; background:var(--white); position:sticky; right:0; padding:10px 12px; z-index:1; box-shadow:2px 0 4px rgba(0,0,0,.04); }
  /* چهل‌وچند دایرهٔ سبزِ توپُر کنار هم، تختهٔ چراغ می‌شد نه جدول. حالا
     تینتِ سبز با جوهرِ سبز — همان زبانی که نشان‌های بقیهٔ صفحه دارند. */
  .day-toggle{
    width:32px; height:32px; border-radius:50%; border:1.5px solid var(--card-border);
    background:var(--white); cursor:pointer; font-size:13px; font-weight:700;
    color:var(--ink-faint); transition:background .12s, color .12s, border-color .12s;
  }
  .day-toggle:hover{ border-color:var(--brass); background:var(--brass-bg); }
  .day-toggle.checked{ background:var(--green-bg); color:var(--green-ink); border-color:var(--green); }
  .remote-day-head{ display:flex; align-items:center; justify-content:center; gap:4px; }
  /* این دو تا سفید-روی-سرمه‌ای بودند، از وقتی که سربرگِ جدول‌ها تخته‌ای
     تیره بود. سربرگ که کاغذی شد، سفید روی سفید افتادند و تاریخ‌ها
     عملاً ناپیدا شدند. */
  .remote-date-header{
    width:52px; text-align:center; font-size:11px; font-family:var(--font-body);
    background:var(--white); color:var(--ink); border:1px solid var(--card-border);
    border-radius:6px; padding:4px 2px;
  }
  .remote-date-header::placeholder{ color:var(--ink-faint); }
  /* وقتی «حذف/تغییر» خاموش است، تاریخ فقط متن است نه کادرِ ورودی */
  .remote-date-header:disabled{ background:transparent; border-color:transparent;
    color:var(--ink-soft); -webkit-text-fill-color:var(--ink-soft); opacity:1; }
  .remote-date-header:focus{ outline:none; background:var(--white); color:var(--ink);
    border-color:var(--brass); box-shadow:0 0 0 3px rgba(26,79,163,.15); }
  .remote-day-del{
    border:none; background:transparent; color:var(--ink-faint); width:20px; height:20px;
    border-radius:6px; font-size:10px; line-height:1; cursor:pointer; flex:0 0 auto; padding:0;
    transition:background .12s, color .12s;
  }
  .remote-day-del:hover{ background:var(--red-bg); color:var(--red-ink); }
  /* خاموش که باشد اصلاً نباشد — وگرنه یک ردیف ✕ِ بی‌کار بالای جدول می‌ماند */
  .remote-day-del:disabled{ display:none; }
  .remote-grid-wrap .remote-count-cell{ font-weight:700; color:var(--brass-ink); }
  .tbl-wrap{ overflow-x:auto; border-radius:var(--radius); border:1px solid var(--card-border); box-shadow:var(--shadow); background:var(--white);}
  td input[type=text], td input[type=number], td select, textarea.cell{
    width:100%; border:1px solid transparent; background:transparent; font-family:var(--font-body);
    font-size:12.6px; padding:5px 4px; border-radius:5px; color:var(--ink); text-align:center;
  }
  td input[type=text]:focus, td input[type=number]:focus, td select:focus{
    border-color:var(--brass); background:var(--white); outline:none;
  }
  td.editable-text input{ text-align:right; }
  .badge{ display:inline-block; padding:3px 9px; border-radius:20px; font-size:11.5px; font-weight:700; }
  .badge.done{ background:var(--green-bg); color:var(--green-ink); }
  .badge.doing{ background:var(--amber-bg); color:var(--amber-ink); }
  .badge.todo{ background:var(--red-bg); color:var(--red-ink); }
  /* وضعیت، به‌شکلِ قرص. رنگ همان سه رنگی است که در داشبورد هم
     برای وضعیت به‌کار می‌رود، پس چیزِ تازه‌ای به صفحه اضافه نمی‌کند —
     فقط همان را سرِ جای خودش می‌آورد: با یک نگاه روی جدول معلوم است
     کدام ردیف مانده. data-st با خودِ select تازه می‌شود. */
  .pr-high{ color:var(--red-ink); font-weight:800; }
  .pr-mid{ color:var(--amber-ink); font-weight:800; }
  .pr-low{ color:var(--green-ink); font-weight:800; }

  .toolbar{ display:flex; justify-content:space-between; align-items:center; margin-bottom:12px; gap:10px; flex-wrap:wrap; }
  .btn{
    font-family:var(--font-body); font-weight:700; font-size:12.8px; border:none; border-radius:10px;
    padding:9px 16px; cursor:pointer; display:inline-flex; align-items:center; gap:6px;
    transition:transform .12s, box-shadow .15s, background .15s, border-color .15s, color .15s;
  }
  .btn:active{ transform:translateY(1px); }
  .btn-brass{ background:linear-gradient(135deg,var(--brass),var(--brass-deep)); color:#fff; box-shadow:0 3px 10px rgba(14,139,139,.30); }
  .btn-brass:hover{ box-shadow:0 6px 16px rgba(14,139,139,.42); transform:translateY(-1px); }
  .btn-ghost{ background:transparent; color:var(--ink-soft); border:1px solid var(--card-border); }
  .btn-ghost:hover{ border-color:var(--brass); color:var(--brass-ink); background:var(--brass-bg); }
  {{PART:delbtncss}}
  .del-toggle-wrap, .edit-toggle-wrap{ display:inline-flex; align-items:center; gap:5px; font-size:10.5px; color:var(--ink-soft); user-select:none; white-space:nowrap; }
  .del-switch, .edit-switch{ position:relative; display:inline-block; width:28px; height:16px; flex:none; }
  .del-switch input, .edit-switch input{ opacity:0; width:0; height:0; }
  .del-switch .track, .edit-switch .track{ position:absolute; inset:0; background:var(--line); border-radius:999px; transition:.18s; cursor:pointer; }
  .del-switch .track::before, .edit-switch .track::before{ content:""; position:absolute; width:12px; height:12px; left:2px; top:2px; background:var(--white); border-radius:50%; transition:.18s; box-shadow:0 1px 2px rgba(0,0,0,.3); }
  .del-switch input:checked + .track, .edit-switch input:checked + .track{ background:var(--red); }
  /* کلید روشن که می‌شد، دایره‌اش ۱۲ پیکسل به چپ می‌رفت — یعنی از خودِ
     ریل بیرون، روی نوشتهٔ «حذف/تغییر». ریل ۲۸ پیکسل است و دایره ۱۲ و
     از left:2 شروع می‌شود، پس سرِ دیگرش +۱۲ است، نه -۱۲. */
  .del-switch input:checked + .track::before, .edit-switch input:checked + .track::before{ transform:translateX(12px); }
  .add-row input, .add-row select{ background:var(--paper); border:1px solid var(--line); border-radius:6px; padding:5px 7px; font-size:12px; font-family:inherit; }
  .add-row input:focus, .add-row select:focus{ outline:2px solid var(--brass); }
  .compound-field{ display:flex; align-items:stretch; border:1px solid var(--line); border-radius:8px; overflow:hidden; background:var(--paper); }
  .compound-field input{ border:none; background:transparent; padding:7px 9px; font-size:12.5px; font-family:inherit; flex:1; min-width:0; }
  .compound-field input:focus{ outline:none; background:var(--white); }
  .compound-field .divider{ width:1px; background:var(--line); }
  .compound-field:focus-within{ border-color:var(--brass); }
  .new-company-card{ display:flex; align-items:center; justify-content:center; gap:10px; padding:22px; border:1.5px dashed var(--line); border-radius:12px; background:var(--paper); flex-wrap:wrap; }
  .new-company-card input{ border:1px solid var(--line); border-radius:8px; padding:9px 14px; font-size:13px; font-family:inherit; min-width:220px; text-align:center; background:var(--white); }
  .new-company-card input:focus{ outline:2px solid var(--brass); border-color:var(--brass); }
  .company-last-visits{ display:flex; flex-direction:column; max-height:260px; overflow-y:auto; }
  .clv-row{ display:flex; align-items:center; justify-content:space-between; gap:10px; padding:9px 4px; border-bottom:1px solid var(--line); font-size:12.5px; }
  .clv-row:last-child{ border-bottom:none; }
  .clv-name{ font-weight:700; color:var(--ink); white-space:nowrap; }
  .clv-date{ display:flex; align-items:center; gap:6px; color:var(--ink-soft); font-size:12px; white-space:nowrap; }
  .clv-type{ background:var(--brass-bg); color:var(--brass-ink); border-radius:999px; padding:1px 8px; font-size:10.5px; font-weight:600; }
  .clv-empty{ color:var(--ink-faint); font-style:italic; }
  /* ستون‌ها پهنای خودشان را دارند و زیرِ یک حد فشرده نمی‌شوند:
     «سنگ آهن» نباید «سنگ» شود. صفحهٔ باریک‌تر، خودِ جدول را می‌لغزاند
     (همان کاری که روی گوشی از قبل می‌کرد). */
  /* فقط برای نمایشگرِ بزرگ: روی گوشی ستون‌های درجهٔ دوم برداشته
     می‌شوند و این min-width آن را بی‌اثر می‌کرد — جدول همان ۱۱۸۰
     می‌ماند و فضای آزادشده می‌رفت به ستونِ «وضعیت». */
  @media (min-width:761px){ .daily-plan-table{ min-width:1180px; } }
  .daily-plan-table td, .daily-plan-table th{ padding-left:10px; padding-right:10px; }
  .daily-plan-table td:nth-child(4), .daily-plan-table th:nth-child(4){ border-right:1px solid var(--line); padding-right:14px; }
  .daily-plan-table td:nth-child(5), .daily-plan-table th:nth-child(5){ padding-right:14px; padding-left:14px; }
  .daily-plan-table td.editable-text input, .daily-plan-table td select{ width:100%; box-sizing:border-box; }
  /* «✅ تاریخ انجام» در دو خط می‌شکست و سرِ ستون را دو برابر
     می‌کرد. ستون کمی پهن‌تر شد و عنوان دیگر نمی‌شکند. */
  .daily-plan-table th.nowrap{ white-space:nowrap; }
  .daily-date-cell{ color:var(--ink-faint); font-size:11.5px; white-space:nowrap; text-align:center; }
  /* تاریخِ انجام: تا وقتی کار تمام نشده «—» است و کم‌رنگ می‌ماند؛
     تمام که شد، سبز می‌شود تا با یک نگاه معلوم باشد. */
  .daily-done-cell.on{ color:var(--green-ink); font-weight:600; }
  /* خالی که باشد خودش خط تیره نشان می‌دهد. خطِ تیره را داخلِ خانه
     نمی‌نویسیم: خانه contenteditable است و «—» جزوِ متنش می‌شد،
     یعنی تقویم می‌خواست آن را تاریخ بخواند و ذخیره‌اش هم می‌کرد. */
  .daily-done-cell:empty::before{ content:"—"; color:var(--ink-faint); }
  .daily-done-cell{ cursor:pointer; }
  .daily-done-cell:focus-visible{ outline:2px solid var(--brass); outline-offset:-2px; }
  .cal-block{ margin-bottom:20px; }
  .cal-head{ display:flex; align-items:center; gap:12px; flex-wrap:wrap; margin-bottom:10px; }
  .cal-head h4{ font-family:var(--font-display); font-size:13.5px; margin:0; color:var(--ink); }
  .cal-nav{ display:flex; align-items:center; gap:8px; background:var(--paper); border:1px solid var(--line); border-radius:8px; padding:3px 10px; }
  .cal-nav-btn{ background:none; border:none; cursor:pointer; font-size:15px; color:var(--brass-ink); font-weight:700; padding:0 4px; line-height:1; }
  .cal-nav-btn:hover{ color:var(--brass); }
  .cal-label{ font-size:12.5px; font-weight:700; min-width:100px; text-align:center; }
  .cal-count{ font-size:11.5px; color:var(--ink-faint); margin-inline-start:auto; }
  .cal-grid{ display:flex; flex-wrap:wrap; gap:6px; }
  .cal-day{ width:34px; height:34px; border-radius:8px; border:1.5px solid var(--line); background:var(--white); cursor:pointer; font-size:12px; font-weight:600; color:var(--ink-soft); transition:.12s; }
  .cal-day:hover{ border-color:var(--brass); }
  .cal-day.done{ background:var(--brass); border-color:var(--brass-ink); color:#fff; }
  .btn-sm{ padding:5px 12px !important; font-size:12px !important; }
  /* نوارِ خروجیِ برنامهٔ ماه — بالای جدول، چسبیده به سمتِ شروع */
  .day-ex{ display:flex; gap:8px; flex-wrap:wrap; margin:0 0 10px; }
  /* یک ردیف برای همهٔ دکمه‌های بالای جدول */
  .day-bar{ display:flex; gap:8px; flex-wrap:wrap; align-items:center; margin:0 0 10px; }
  .day-bar .day-ex{ margin:0; }
  @media (max-width:560px){ .day-ex .btn{ flex:1 1 auto; } }
  @media print{ .day-ex{ display:none !important; } }
  .visit-add-bar{ display:flex; align-items:center; gap:8px; margin-top:10px; padding:8px 10px; background:var(--paper); border:1px solid var(--line); border-radius:8px; }
  .visit-add-bar input, .visit-add-bar select{ background:var(--white); border:1px solid var(--line); border-radius:6px; padding:6px 8px; font-size:12.5px; font-family:inherit; }
  .visit-add-bar input:focus, .visit-add-bar select:focus{ outline:none; border-color:var(--brass); }
  .company-visits-table th, .company-visits-table td{ text-align:center; }
  /* چهار ستون روی تمام عرض صفحه کشیده می‌شدند: ستون تاریخ ۳۹۴ پیکسل
     می‌گرفت برای متنی مثل «05.06.25». حالا جدول به اندازهٔ ستون‌هایش
     است، نه به اندازهٔ صفحه. */
  .company-visits-table{ table-layout:fixed; }
  /* ستون نام سرور موقع اسکرول افقی سرِ جا می‌ماند، پس باید پس‌زمینه
     داشته باشد وگرنه تیک‌ها از زیرش رد می‌شوند. */
  .remote-grid td.server-name{ position:sticky; right:0; background:var(--white); z-index:1; }
  .remote-grid tbody tr:nth-child(even) td.server-name{ background:var(--paper); }
  .save-hint{ font-size:11px; color:var(--ink-faint); }

  /* Guide */
  .guide-item{ display:flex; gap:14px; padding:14px 0; border-bottom:1px dashed var(--line); }
  .guide-item:last-child{ border-bottom:none; }
  .guide-item .ic{ font-size:20px; width:34px; text-align:center; flex:0 0 34px; }
  .guide-item h4{ margin:0 0 4px; font-family:var(--font-display); font-size:14.5px; }
  .guide-item p{ margin:0; font-size:13px; color:var(--ink-soft); line-height:1.8; }
  .legend-row{ display:flex; gap:18px; flex-wrap:wrap; margin-top:14px; font-size:12.5px; color:var(--ink-soft); }
  .legend-row span{ display:inline-flex; align-items:center; gap:6px; }
  .dot{ width:11px; height:11px; border-radius:3px; display:inline-block; }

  .loading{
    position:fixed; inset:0; background:var(--paper); z-index:100; display:flex;
    align-items:center; justify-content:center; flex-direction:column; gap:10px;
  }
  .loading .spin{
    width:34px; height:34px; border-radius:50%; border:3px solid var(--line); border-top-color:var(--brass);
    animation:spin 0.9s linear infinite;
  }
  @keyframes spin{ to{ transform:rotate(360deg); } }
  .loading span{ font-size:13px; color:var(--ink-soft); font-family:var(--font-body); }

  footer.appfoot{ text-align:center; color:var(--ink-faint); font-size:11px; padding:18px 0 6px; }
{{PART:vaultcss}}

{{PART:convertcss}}

{{PART:navcss}}
{{PART:navgrpcss}}
{{PART:bellcss}}
{{PART:digestlinkcss}}
{{PART:readonlycss}}
{{PART:partycss}}
{{PART:monthcmpcss}}
{{PART:colorcss}}
{{PART:veeamcss}}
  .theme-btn:hover{ border-color:var(--brass); background:var(--brass-bg); }
  .theme-btn:active{ transform:scale(.94); }
  /* نوار کناریِ این پلنر پردهٔ سفیدِ نیمه‌شفاف روی صفحه است، نه توکن؛
     در شب باید پرده خیلی رقیق‌تر شود وگرنه یک تختهٔ خاکستری می‌شود. */
  [data-theme="dark"] .sidebar{
    background:linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.015));
    border-left-color:var(--line);
  }
  [data-theme="dark"] .reminder-item{ background:var(--amber-bg); border-color:#4A3D1F; }
  [data-theme="dark"] .reminder-item.overdue{ background:var(--red-bg); border-color:#5A2A2E; }
  [data-theme="dark"] .dt-result{ background:var(--paper-deep); }
  [data-theme="dark"] .day-picker-popup button{ background:var(--paper-deep); color:var(--ink); }
  [data-theme="dark"] .day-toggle:hover{ background:var(--paper-deep); }
  [data-theme="dark"] .compound-field,
  [data-theme="dark"] .new-company-card,
  [data-theme="dark"] .cal-nav{ background:var(--paper-deep); }
  [data-theme="dark"] .remote-grid tbody tr:nth-child(even) td,
  [data-theme="dark"] .remote-grid tbody tr:nth-child(even) td.server-name{ background:#18232F; }
  [data-theme="dark"] .remote-grid tbody tr:hover td,
  [data-theme="dark"] .remote-grid tbody tr:hover td.server-name{ background:#1E2B39; }
  [data-theme="dark"] .remote-grid td.server-name{ background:var(--white); }

/* آخرین چیزی که بار می‌شود، چون حرفِ آخر را می‌زند — پوستهٔ مشترکِ
   هر دو قالب. */
{{PART:themecss}}
  /* چیدمانِ صفحهٔ باریک عمداً آخر از همه می‌آید. themecss یک‌بار
     دیگر .sidebar و .content و .topbar را می‌نویسد؛ با وزنِ برابر و
     جایگاهِ دیرتر، هرچه این فایل گفته بود را پس می‌زد — از جمله
     «flex:0 0 216px» که در چیدمانِ ستونیِ گوشی به‌جای عرض، قدِ نوار
     را ۲۱۶ پیکسل قفل می‌کرد و منو را به آن شکل درمی‌آورد.
     مدیا-کوئری باید حرفِ آخر را بزند. */
/* تم‌های کارتابل بعد از پوستهٔ مشترک، چون همان متغیرها را
   عوض می‌کنند و باید حرفِ آخر را بزنند. */
{{PART:kthemecss}}
{{PART:mobilecss}}
/* ظاهرِ برنامهٔ گوشی، آخر از همه: حرفِ آخر را باید بزند. */
{{PART:findcss}}
{{PART:rowsheetcss}}
{{PART:attachcss}} {{PART:calcss}} {{PART:calevtcss}} {{PART:newscss}} {{PART:notescss}} {{PART:tourcss}} {{PART:democss}}
{{PART:selchipcss}}
{{PART:tidycss}}
{{PART:scrollhintcss}}
{{PART:firstruncss}}
{{PART:polishcss}}
{{PART:undocss}}
{{PART:overduecss}}
{{PART:chartcfgcss}}
{{PART:pacecss}}
{{PART:printanycss}}
{{PART:pwacss}}
</style>
</head>
<body>
{{PART:navicons}}

<div id="gateScreen">
  <form class="gate-card" id="gateForm" autocomplete="off">
    <img class="gate-mark" src="/icon-sl-144.1.png" alt="SLTech" width="68" height="68">
    <div class="brandword">SLTech</div>
    <h2>{{TITLE}}</h2>
    <p>برای ورود، رمز عبور کارتابل را وارد کنید.</p>
    <input type="password" id="gatePass" placeholder="رمز عبور" autocomplete="current-password" required>
    <label class="gate-remember"><input type="checkbox" id="gateRemember" checked> ۳۰ روز مرا به خاطر بسپار</label>
    <button type="submit" id="gateBtn">ورود</button>
    <div class="gate-err" id="gateErr"></div>
    <div class="gate-note" id="gateNote"></div>
    <button type="button" class="gate-forgot" id="gateForgot">رمز را فراموش کرده‌ام</button>
  </form>
</div>

<div class="loading" id="loadingScreen"><div class="spin"></div><span>در حال بارگذاری کارتابل...</span></div>

<div class="topbar">
  <div class="brand">
    <img class="mark" src="/icon-sl-144.1.png" width="42" height="42" alt="SLTech">
    <div class="titles">
      <h1>{{TITLE}}</h1>
      <small>بکاپ، سرورها، امنیت و برنامه‌ی ماه</small>
    </div>
  </div>
  <!-- سه کنترلِ ماه (انتخاب، ساختن، تغییر نام) یکی شدند: یک دکمه که
       نامِ ماهِ جاری را نشان می‌دهد و با زدنش پنجرهٔ ماه‌ها باز می‌شود.
       نوارِ بالا جای تصمیم گرفتن نیست، جای دیدن است. -->
  <div class="period">
    <!-- جست‌وجوی سراسری: بینِ همهٔ ماه‌ها و جدول‌ها. Ctrl+K هم همین را باز می‌کند. -->
    <button type="button" class="find-btn" id="findBtn" title="جست‌وجو (Ctrl+K)" aria-label="جست‌وجو"><span class="fb-ic"><svg class="st-ic ic-search" aria-hidden="true"><use href="#i-search"></use></svg></span><span class="fb-t">جست‌وجو در همهٔ ماه‌ها و جدول‌ها…</span><span class="fb-k">Ctrl K</span></button>
    <button type="button" class="month-btn" id="monthBtn" title="ماه‌ها">
      <span class="ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></span><span id="monthBtnLabel">—</span><span class="caret">▾</span>
    </button>
    <span class="topbar-date" id="topbarDate">—</span>
    <span class="topbar-clock" id="topbarClock">--:--:--</span>
    <button type="button" class="theme-btn" id="themeBtn" title="تم شب"><svg class="st-ic ic-moon" aria-hidden="true"><use href="#i-moon"></use></svg></button>
  </div>
</div>

<!-- پنجرهٔ ماه‌ها: رفتن به یک ماه، تغییر نامش، و ساختنِ ماهِ تازه —
     همه یک جا. پیش از این سه کنترلِ جدا در نوارِ بالا بودند. -->
<div class="mpop" id="monthPop" hidden>
  <div class="mpop-card" role="dialog" aria-label="ماه‌ها">
    <div class="mpop-h">ماه‌ها<button type="button" class="mpop-x" id="monthPopX" title="بستن">✕</button></div>
    <div class="mpop-list" id="monthPopList"></div>
    <div class="mpop-new">
      <div class="mpop-sub">ماه تازه</div>
      <div class="mpop-row">
        <input id="newMonthName" type="text" placeholder="نام ماه، مثلاً آبان">
        <input id="newMonthYear" type="text" placeholder="سال، مثلاً ۱۴۰۴">
        <button type="button" class="btn btn-brass btn-sm" id="confirmNewMonthBtn">بساز و برو</button>
      </div>
      <!-- ماهِ تازه با فهرستِ خالی شروع می‌شد و کاربر باید همه را دوباره
           تایپ می‌کرد. حالا وظیفه‌های تکرارشونده می‌آیند — و چون ممکن
           است کسی واقعاً ماهِ خالی بخواهد، تیکش برداشتنی است. -->
      <label class="mpop-carry">
        <input type="checkbox" id="newMonthCarry" checked>
        وظیفه‌های تکرارشوندهٔ ماهِ قبل را بیاور
      </label>
      <div class="mpop-note" id="monthPopNote"></div>
    </div>
  </div>
</div>

<div class="shell">
  <div class="sidebar">
    <div class="nav-label">بخش‌ها</div>
    <nav class="nav-list">
      <div class="nav-grp" data-grp="day">
        <button type="button" class="nav-ghead" data-ghead="day" aria-expanded="true"><span class="ngh-t">هر روز</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn active" data-view="dashboard"><svg class="ic ic-dash" aria-hidden="true"><use href="#i-dash"></use></svg> داشبورد</button>
          <button class="navbtn" data-view="checklist"><svg class="ic ic-check" aria-hidden="true"><use href="#i-check"></use></svg> چک‌لیست ماهانه</button>
          <button class="navbtn" data-view="daily"><svg class="ic ic-daily" aria-hidden="true"><use href="#i-daily"></use></svg> برنامه روزانه</button>
          <button class="navbtn" data-view="cal"><svg class="ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> تقویم</button>
          <button class="navbtn" data-view="study" data-feat="view:study"><svg class="ic ic-study" aria-hidden="true"><use href="#i-study"></use></svg> برنامهٔ درسی</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="infra">
        <button type="button" class="nav-ghead" data-ghead="infra" aria-expanded="true"><span class="ngh-t">زیرساخت</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="servers" data-feat="view:servers"><svg class="ic ic-server" aria-hidden="true"><use href="#i-server"></use></svg> سرورها و بکاپ</button>
          <button class="navbtn" data-view="companies" data-feat="view:companies"><svg class="ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> شرکت‌ها</button>
          <button class="navbtn" data-view="mvpn" data-feat="view:mvpn"><svg class="ic ic-phone" aria-hidden="true"><use href="#i-phone"></use></svg> سرویس MVPN</button>
          <button class="navbtn" data-view="systems" data-feat="view:systems"><svg class="ic ic-monitor" aria-hidden="true"><use href="#i-monitor"></use></svg> سیستم‌ها</button>
          <button class="navbtn" data-view="health" data-feat="view:health"><svg class="ic ic-pulse" aria-hidden="true"><use href="#i-pulse"></use></svg> گزارش سلامت</button>
          <button class="navbtn" data-view="runbook" data-feat="view:runbook"><svg class="ic ic-book" aria-hidden="true"><use href="#i-book"></use></svg> رانبوک‌ها</button>
          <button class="navbtn" data-view="snip" data-feat="view:snip"><svg class="ic ic-term" aria-hidden="true"><use href="#i-term"></use></svg> اسکریپت‌خانه</button>
          <button class="navbtn" data-view="restore" data-feat="view:restore"><svg class="ic ic-restore" aria-hidden="true"><use href="#i-restore"></use></svg> تست ری‌استور</button>
          <button class="navbtn" data-view="ping" data-feat="view:ping"><svg class="ic ic-wifi" aria-hidden="true"><use href="#i-wifi"></use></svg> پینگ دستگاه‌ها</button>
          <button class="navbtn" data-view="portcheck" data-feat="view:portcheck"><svg class="ic ic-plug" aria-hidden="true"><use href="#i-plug"></use></svg> پورت‌چکر</button>
          <button class="navbtn" data-view="veeam" data-feat="view:veeam"><svg class="ic ic-shield" aria-hidden="true"><use href="#i-shield"></use></svg> VeeamBackup</button>
          <button class="navbtn" data-view="vpn" data-feat="view:vpn"><svg class="ic ic-vpn" aria-hidden="true"><use href="#i-vpn"></use></svg> وی‌پی‌ان‌های سازمان</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="ledg">
        <button type="button" class="nav-ghead" data-ghead="ledg" aria-expanded="true"><span class="ngh-t">دفترها</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="contracts" data-feat="view:contracts"><svg class="ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> قراردادها</button>
          <button class="navbtn" data-view="vendors" data-feat="view:vendors"><svg class="ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> تأمین‌کننده‌ها</button>
          <button class="navbtn" data-view="assets" data-feat="view:assets"><svg class="ic ic-box" aria-hidden="true"><use href="#i-box"></use></svg> دارایی‌ها و امانت</button>
          <button class="navbtn" data-view="meetings" data-feat="view:meetings"><svg class="ic ic-talk" aria-hidden="true"><use href="#i-talk"></use></svg> جلسات و صورت‌جلسه</button>
          <button class="navbtn" data-view="training" data-feat="view:training"><svg class="ic ic-cap" aria-hidden="true"><use href="#i-cap"></use></svg> آموزش</button>
          <button class="navbtn" data-view="feedback" data-feat="view:feedback"><svg class="ic ic-chat" aria-hidden="true"><use href="#i-chat"></use></svg> بازخوردها</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="tool">
        <button type="button" class="nav-ghead" data-ghead="tool" aria-expanded="true"><span class="ngh-t">ابزار</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="datetools" data-feat="view:datetools"><svg class="ic ic-calc" aria-hidden="true"><use href="#i-calc"></use></svg> تبدیل</button>
          <button class="navbtn" data-view="report" data-feat="view:report"><svg class="ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg> گزارش‌ساز</button>
          <button class="navbtn" data-view="zip" data-feat="view:zip"><svg class="ic ic-zip" aria-hidden="true"><use href="#i-zip"></use></svg> فشرده‌ساز فایل</button>
          <button class="navbtn" data-view="rates" data-feat="view:rates"><svg class="ic ic-money" aria-hidden="true"><use href="#i-money"></use></svg> قیمت بازار</button>
          <button class="navbtn" data-view="iban" data-feat="view:iban"><svg class="ic ic-bank" aria-hidden="true"><use href="#i-bank"></use></svg> شبا و بانک</button>
          <button class="navbtn navbtn-lock" data-view="personal" data-feat="vault"><svg class="ic ic-lock" aria-hidden="true"><use href="#i-lock"></use></svg> دیتای شخصی</button>
          <button class="navbtn" data-view="assistant" data-feat="ai"><svg class="ic ic-ai" aria-hidden="true"><use href="#i-ai"></use></svg> دستیار هوشمند</button>
        </div>
      </div>
      <div class="nav-grp" data-grp="set">
        <button type="button" class="nav-ghead" data-ghead="set" aria-expanded="true"><span class="ngh-t">راهنما و تنظیمات</span><span class="ngh-n"></span><svg class="ngh-c" viewBox="0 0 24 24" aria-hidden="true"><path d="m8 10 4 4 4-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <div class="nav-gbody">
          <button class="navbtn" data-view="guide"><svg class="ic ic-help" aria-hidden="true"><use href="#i-help"></use></svg> راهنما</button>
          <button class="navbtn" data-view="settings"><svg class="ic ic-gear" aria-hidden="true"><use href="#i-gear"></use></svg> تنظیمات</button>
        </div>
      </div>
    </nav>
    <div class="sidebar-foot">
      <div class="save-hint" id="saveHint"></div>
      <div class="foot-actions">
        <button class="btn btn-ghost" id="exportBtn" data-feat="files"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> پشتیبان</button>
        <button class="btn btn-ghost" id="importBtn" data-feat="files"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> بازیابی</button>
      </div>
      <input type="file" id="importFile" accept="application/json" aria-label="فایلِ پشتیبان برای بازیابی" style="display:none;">
      <button class="btn btn-ghost foot-lock" id="lockBtn"><svg class="st-ic ic-lock" aria-hidden="true"><use href="#i-lock"></use></svg> خروج از کارتابل</button>
    </div>
  </div>

  <div class="content">

    <!-- DASHBOARD -->
    <section class="view active" id="view-dashboard">
      <div class="section-title">داشبورد ماهانه</div>
<!--IT-->      <div class="section-sub">خلاصه‌ی زنده‌ی وضعیت وظایف فنی این ماه</div><!--/IT--><!--GEN-->      <div class="section-sub">خلاصه‌ی زنده‌ی وضعیت وظایف این ماه</div><!--/GEN-->

      <div class="dash-hero" id="dashHero"></div>

      <div class="reminders-banner" id="remindersBanner"></div>
      <div class="od-bar" id="odBar" hidden></div>

      <div id="firstRun" hidden></div>
      <div class="cards" id="statCards"></div>

      <div class="dash-group-label g-blue"><span class="dgl-ic"><svg class="h-ic ic-check" aria-hidden="true"><use href="#i-check"></use></svg></span> وظایف و برنامه‌ی این ماه</div>
      <div class="grid-auto">
        <div class="panel accent-blue">
          <h3><svg class="h-ic ic-pie" aria-hidden="true"><use href="#i-pie"></use></svg> وضعیت وظایف ماه</h3>
          <div class="chart-box"><canvas id="chartStatus"></canvas></div>
        </div>
        <div class="panel accent-blue">
          <h3><svg class="h-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> وضعیت برنامه روزانه</h3>
          <div class="chart-box"><canvas id="chartDaily"></canvas></div>
        </div>
        <div class="panel accent-blue" data-feat="view:servers">
          <h3><svg class="h-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg> نرخ کلی موفقیت بکاپ روزانه</h3>
          <div class="chart-box"><canvas id="chartBackupSuccessRate"></canvas></div>
        </div>
      </div>

      <div data-feat="view:companies">
      <div class="dash-group-label g-amber"><span class="dgl-ic"><svg class="h-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg></span> شرکت‌ها</div>
      <div class="grid3">
        <div class="panel accent-amber">
          <h3><svg class="h-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> آخرین بازدید شرکت‌ها</h3>
          <div id="companyLastVisits" class="company-last-visits"></div>
        </div>
        <div class="panel accent-amber">
          <h3><svg class="h-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> پربازدیدترین شرکت‌ها</h3>
          <div class="chart-box"><canvas id="chartTopCompanies"></canvas></div>
        </div>
        <div class="panel accent-amber">
          <h3><svg class="h-ic ic-gear" aria-hidden="true"><use href="#i-gear"></use></svg> نسبت نوع بازدید شرکت‌ها</h3>
          <div class="chart-box"><canvas id="chartVisitType"></canvas></div>
        </div>
      </div>

      </div>

      <div data-feat="view:mvpn">
      <div class="dash-group-label g-teal"><span class="dgl-ic"><svg class="h-ic ic-monitor" aria-hidden="true"><use href="#i-monitor"></use></svg></span> زیرساخت و ارتباطات</div>
      <div class="grid2">
        <div class="panel accent-teal">
          <h3><svg class="h-ic ic-phone" aria-hidden="true"><use href="#i-phone"></use></svg> وضعیت خطوط MVPN</h3>
          <div class="chart-box"><canvas id="chartMvpnStage"></canvas></div>
        </div>
        <div class="panel accent-teal">
          <h3><svg class="h-ic ic-wifi" aria-hidden="true"><use href="#i-wifi"></use></svg> وضعیت چک‌لیست ریموت</h3>
          <div class="chart-box"><canvas id="chartRemoteStatus"></canvas></div>
        </div>
      </div>
      </div>

      <div class="dash-group-label g-blue" id="customChartsLabel" hidden><span class="dgl-ic"><svg class="h-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg></span> نمودارهای خودتان</div>
      <div class="grid-auto" id="customCharts" hidden></div>

      <div class="panel">
        <h3><svg class="h-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg> مهلت‌های نزدیک</h3>
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>وظیفه</th><th>دسته‌بندی</th><th>مهلت (روز از ماه)</th><th>وضعیت</th><th>اولویت</th></tr></thead>
            <tbody id="deadlinesBody"></tbody>
          </table>
        </div>
      </div>

      <!-- ماه تمام می‌شود ولی تا امروز هیچ جمع‌بندی‌ای نداشت: بایگانی
           پر از ماه بود و هیچ‌جا نمی‌شد دید آذر بهتر بود یا دی. -->
      <div class="panel" id="mcBox">
        <h3><svg class="h-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg> مقایسهٔ ماه‌ها</h3>
        <p class="hint">ماه‌های بایگانی‌شده کنار هم — چند کار بود، چند تا انجام شد، چند تا عقب افتاد.
          <button type="button" class="btn btn-ghost btn-sm" id="mcRefresh">تازه‌سازی</button>
        </p>
        <div id="mcBody"><p class="mc-empty">در حال خواندن…</p></div>
      </div>
    </section>

    <!-- CHECKLIST -->
    <section class="view" id="view-checklist">
      <div class="section-title">چک‌لیست وظایف ماهانه</div>
<!--IT-->      <div class="section-sub">وظایف تکرارشونده‌ی مدیر IT — هر ردیف را ویرایش کنید یا وظیفه‌ی جدید اضافه کنید</div><!--/IT--><!--GEN-->      <div class="section-sub">وظایف تکرارشونده‌ی این ماه — هر ردیف را ویرایش کنید یا وظیفه‌ی جدید اضافه کنید</div><!--/GEN-->
      <!-- «بازنشانی» بالا می‌ماند: کارِ همهٔ جدول است، نه افزودنِ یک
           ردیف. دکمهٔ افزودن مثل بقیهٔ جدول‌ها پایین رفت. -->
      <div class="toolbar">
        <button class="btn btn-brass btn-sm" id="bulkAddBtn" title="یک کار را روی چند روزِ ماه بگذارید — مثلاً هر چهارشنبه"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> کار روی چند روز</button>
        <button class="btn btn-ghost btn-sm" id="sortTasksBtn" title="فهرست را به ترتیبِ مهلت بچین">↕ ترتیب بر اساس مهلت</button>
        <button class="btn btn-ghost" id="resetTasksBtn">بازنشانی چک‌لیست</button>
      </div>
      <div class="tbl-wrap">
        <table>
          <thead><tr>
            <th style="width:26px;" class="col-num">#</th><th class="col-hide-s col-cat">دسته‌بندی</th><th class="col-main">وظیفه</th><th style="width:108px;" class="col-hide-s">مسئول</th>
            <th style="width:104px;" class="col-date">مهلت</th><th style="width:110px;" class="col-stat">وضعیت</th><th style="width:90px;" class="col-hide-s">اولویت</th>
            <th class="col-hide-s col-note">یادداشت</th>
            <th style="width:48px;" class="col-hide-s" title="پیوست: عکس، فاکتور، فایل"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></th>
            <th style="width:46px;" class="col-hide-s" title="دورهٔ تکرارِ هر وظیفه: هر ماه، هر سه ماه، هر شش ماه، یا سالانه"><svg class="st-ic ic-repeat" aria-hidden="true"><use href="#i-repeat"></use></svg></th>
            <th style="width:40px;" class="col-del" title="حذف"><svg class="st-ic ic-trash" aria-hidden="true"><use href="#i-trash"></use></svg></th>
          </tr></thead>
          <tbody id="checklistBody"></tbody>
        </table>
      </div>
      <div class="visit-add-bar" style="margin-top:10px;">
        <button class="btn btn-brass btn-sm" id="addTaskBtn">＋ افزودن وظیفه</button>
      </div>
    </section>

    <!-- DAILY -->
    <section class="view" id="view-daily">
      <div class="section-title">برنامه روزانه ماه</div>
      <div class="section-sub">وظایف اصلی، جلسات و وضعیت هر روز</div>
      <!-- خروجیِ برنامهٔ ماه. ادمین می‌تواند این دو دکمه را بدهد یا
           پس بگیرد؛ بی‌اجازه، همین‌جا از صفحه برداشته می‌شوند. -->
      <div class="day-ex" data-feat="export">
        <button type="button" class="btn btn-ghost btn-sm" id="dayXlsxBtn"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> خروجی اکسل</button>
        <button type="button" class="btn btn-ghost btn-sm" id="dayPdfBtn"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> خروجی PDF</button>
      </div>
      <div class="tbl-wrap">
        <table class="daily-plan-table">
          <thead>
          <tr><th style="width:38px;" class="col-num">ردیف</th><th style="width:80px;" class="col-hide-s"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> تاریخ</th><th style="width:16%;" class="col-main"><svg class="st-ic ic-flag" aria-hidden="true"><use href="#i-flag"></use></svg> وظایف اصلی</th><th style="width:34%;" class="col-hide-s"><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> توضیحات</th><th style="width:150px;" class="col-hide-s"><svg class="st-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> شرکت</th><th style="width:172px;" class="col-stat">وضعیت</th><th style="width:108px;" class="nowrap col-hide-s"><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg> تاریخ انجام</th><th style="width:36px;" class="col-hide-s" title="مهم / یادآوری"><svg class="st-ic ic-flag" aria-hidden="true"><use href="#i-flag"></use></svg></th><th style="width:48px;" class="col-hide-s" title="پیوست: عکس، فاکتور، فایل"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></th><th style="width:34px;" class="col-del"></th></tr>
          <tr class="filter-row">
            <th></th>
            <th class="col-hide-s"><div class="msf" id="msfDailyDate" data-key="createdDate"></div></th>
            <th></th><th class="col-hide-s"></th>
            <th class="col-hide-s"><div class="msf" id="msfDailyCompany" data-key="company"></div></th>
            <th><div class="msf" id="msfDailyStatus" data-key="status"></div></th>
            <th class="col-hide-s"></th>
            <th class="col-hide-s"></th>
            <th class="col-hide-s"></th>
            <th></th>
          </tr>
          </thead>
          <tbody id="dailyBody"></tbody>
        </table>
      </div>
      <div class="visit-add-bar" style="margin-top:10px;">
        <button class="btn btn-brass btn-sm" id="addDayRowBtn">＋ افزودن روز/وظیفه</button>
      </div>
      <datalist id="dailyCompanyOptions"></datalist>
    </section>

    <!-- CALENDAR -->
    <section class="view" id="view-cal">
      <div class="section-title">تقویم</div>
      <div class="section-sub">کارهای هر روز، تعطیلی‌ها، و یادداشتِ خودتان</div>
      <div class="c2-bar">
        <button type="button" class="c2-nav" data-cal-step="-1" title="ماهِ قبل">‹</button>
        <span class="c2-ttl" id="calTtl"></span>
        <button type="button" class="c2-nav" data-cal-step="1" title="ماهِ بعد">›</button>
        <button type="button" class="c2-today-btn" id="calToday">امروز</button>
        <button type="button" class="c2-today-btn" id="calMode">نمای هفته</button>
        <button type="button" class="c2-today-btn c2-print" id="calPrint" title="چاپ یا PDF" data-print-ic>چاپ</button>
        <span class="c2-shift">تعطیلی‌های قمری:
          <select id="calShift" title="اگر اعلامِ رسمی یک روز جلوتر یا عقب‌تر بود، از همین‌جا جابه‌جا کنید">
            <option value="-1">یک روز عقب</option>
            <option value="0">بدون جابه‌جایی</option>
            <option value="1">یک روز جلو</option>
          </select></span>
      </div>
      <div class="c2-main">
        <div class="c2-box">
          <div class="c2-wd"><span data-s="ش">شنبه</span><span data-s="ی">یک‌شنبه</span><span data-s="د">دوشنبه</span><span data-s="س">سه‌شنبه</span><span data-s="چ">چهارشنبه</span><span data-s="پ">پنج‌شنبه</span><span data-s="ج">جمعه</span></div>
          <div class="c2-grid" id="calGrid"></div>
        </div>
        <div class="c2-side" id="calSide"></div>
      </div>
      <div class="c2-legend">
        <span><span class="sw" style="background:var(--red-bg);border:1px solid var(--red-ink);"></span> تعطیل</span>
        <span><span class="sw" style="border:2px solid var(--c2);"></span> امروز</span>
        <span><span class="sw" style="background:var(--brass-bg);border:1px solid var(--brass);"></span>
          مناسبت — روزِ کاری است، فقط اسم دارد</span>
        <span><svg class="st-ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> یادداشت دارد</span>
        <span class="c2-exact">تاریخ‌ها از تقویمِ رسمیِ همین سال‌اند، نه حساب‌شده.
          اگر روزی را جور دیگری می‌خواهید، خودِ آن روز را تعطیل یا کاری کنید.</span>
        <span class="c2-approx"><b>*</b> تقویمِ رسمیِ این سال هنوز وارد نشده، پس تعطیلی‌های
          قمری‌اش حساب‌شده و تقریبی‌اند — روزشان را هلال تعیین می‌کند. با «تعطیلی‌های قمری»
          بالا یا با تعطیل/کاری کردنِ خودِ روز درستش کنید.</span>
      </div>
    </section>

    <!-- SERVERS & BACKUP -->
    <section class="view" id="view-servers" data-feat="view:servers">
      <div class="section-title">سرورها و بکاپ</div>
      <div class="section-sub">فهرست سرورها و وضعیت بکاپ‌گیری بر اساس دیتای شما</div>

      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshExcelBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleServersBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="backupSyncStatus" style="font-size:11.5px;"></span>
      </div>

      <div class="cards" id="serverCards"></div>

      <div class="grid2">
        <div class="panel">
          <h3><svg class="h-ic ic-box" aria-hidden="true"><use href="#i-box"></use></svg> تعداد سرورها بر اساس زمان‌بندی بکاپ</h3>
          <div class="chart-box"><canvas id="chartSchedule"></canvas></div>
        </div>
        <div class="panel">
          <h3><svg class="h-ic ic-server" aria-hidden="true"><use href="#i-server"></use></svg> حجم بکاپ به تفکیک محل ذخیره‌سازی (GB)</h3>
          <div class="chart-box"><canvas id="chartStorage"></canvas></div>
        </div>
      </div>

      <div class="panel">
        <h3><svg class="h-ic ic-monitor" aria-hidden="true"><use href="#i-monitor"></use></svg> فهرست سرورها</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th>سرور</th><th style="width:135px;">IP / محل</th>
              <th style="width:92px;">حجم vbk (GB)</th><th style="width:92px;">حجم vib (GB)</th>
              <th style="width:130px;">زمان‌بندی بکاپ</th><th style="width:110px;">آخرین ریستور</th><th style="width:110px;">آخرین فول بک‌آپ</th><th style="width:100px;">Storage</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleServers"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th>
              <th><input type="text" class="col-filter" data-key="server" placeholder="جستجو..."></th>
              <th><input type="text" class="col-filter" data-key="location" placeholder="جستجو..."></th>
              <th><input type="text" class="col-filter" data-key="sizeUsed" placeholder="جستجو..."></th>
              <th><input type="text" class="col-filter" data-key="sizeVib" placeholder="جستجو..."></th>
              <th><div class="msf" id="msfSchedule" data-key="schedule"></div></th>
              <th><input type="text" class="col-filter" data-key="lastRestore" placeholder="جستجو..."></th>
              <th><input type="text" class="col-filter" data-key="lastFullBackup" placeholder="جستجو..."></th>
              <th><div class="msf" id="msfStorage" data-key="storage"></div></th>
              <th></th>
            </tr>
            </thead>
            <tbody id="serversBody"></tbody>
          </table>
        </div>
      </div>

      <div class="panel">
        <h3><svg class="h-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg> تقویم موفقیت بکاپ روزانه</h3>
        <p style="font-size:12.5px; color:var(--ink-soft); line-height:1.9; margin:0 0 12px;">
          از <b id="dailySlotsTxt"></b> نوبت بکاپ برنامه‌ریزی‌شده، تعداد <b id="dailyMarksTxt"></b> نوبت با موفقیت ثبت شده — نرخ موفقیت کلی: <b id="dailyPctTxt"></b>. آخرین تاریخ ثبت‌شده: <b id="lastBackupDateTxt"></b>.
        </p>
        <div id="dailyRibbonTables"></div>
      </div>

      <div class="panel">
        <h3><svg class="h-ic ic-wifi" aria-hidden="true"><use href="#i-wifi"></use></svg> چک‌لیست بررسی ریموت روزانه</h3>
        <p style="font-size:12.5px; color:var(--ink-soft); line-height:1.9; margin:0 0 10px;">
          روی هر روز کلیک کنید تا به‌عنوان «بررسی‌شده و موفق» علامت بخورد.
        </p>
        <div class="toolbar" data-feat="xlsx" style="margin-bottom:12px;">
          <button class="btn btn-brass" id="refreshRemoteBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleRemoteBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
          <span class="save-hint" id="remoteSyncStatus" style="font-size:11.5px;"></span>
        </div>
        <div id="remoteChecklistWrap"></div>
      </div>

      <!-- جدول‌ها جای عدد و وضعیت‌اند، نه جای «چرا». این‌جا همان
           «چرا»ها می‌نشینند: چرا بکاپِ فلان سرور هفتگی است، شمارهٔ
           پشتیبانِ استوریج، قرارِ ماهِ بعد. -->
      <div class="panel">
        <h3><svg class="h-ic ic-file" aria-hidden="true"><use href="#i-file"></use></svg> توضیحات</h3>
        <p style="font-size:12.5px; color:var(--ink-soft); line-height:1.9; margin:0 0 12px;">
          هر نکته‌ای دربارهٔ سرورها و بکاپ که در جدول جا نمی‌شود — خودش ذخیره می‌شود و
          روی همهٔ دستگاه‌هایتان هست.
        </p>
        <div class="nt-wrap" data-notes="servers"></div>
        <button type="button" class="btn btn-brass btn-sm" data-notes-add="servers">＋ افزودن توضیح</button>
      </div>
    </section>

    <!-- COMPANIES -->
    <section class="view" id="view-companies" data-feat="view:companies">
      <div class="section-title">شرکت‌ها</div>
      <div class="section-sub">تاریخچه‌ی بازدید/پشتیبانی شرکت‌ها</div>

      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshDateBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleCompaniesBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="dateSyncStatus" style="font-size:11.5px;"></span>
      </div>

      <!-- یک نام، هرچه از او در کارتابل هست: بازدیدها، خطِ MVPN،
           و هر سروری که به نامِ همان شرکت ثبت شده. -->
      <div class="panel" id="partyBox">
        <h3><svg class="h-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> پروندهٔ طرف‌حساب</h3>
        <p class="hint">هرچه از یک نام در این کارتابل هست — بازدید، خط، سرور — یک‌جا.</p>
        <div class="pty-head">
          <select id="partyPick" aria-label="نامِ طرف‌حساب"><option value="">— انتخاب کنید —</option></select>
          <button type="button" class="btn btn-ghost btn-sm" id="partyRefresh">تازه‌سازیِ فهرست</button>
          <span class="pty-count" id="partyCount"></span>
        </div>
        <div id="partyBody"><p class="pty-empty">یک نام انتخاب کنید.</p></div>
      </div>

      <div id="companiesWrap"></div>
    </section>

    <!-- MVPN -->
    <section class="view" id="view-mvpn" data-feat="view:mvpn">
      <div class="section-title">سرویس MVPN</div>
      <div class="section-sub">فهرست خطوط سازمانی</div>

      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="refreshMvpnBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sampleMvpnBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <span class="save-hint" id="mvpnSyncStatus" style="font-size:11.5px;"></span>
      </div>

      <div class="cards" id="mvpnCards"></div>

      <div class="panel">
        <h3><svg class="h-ic ic-phone" aria-hidden="true"><use href="#i-phone"></use></svg> فهرست خطوط</h3>
        <div class="tbl-wrap">
          <table>
            <thead>
            <tr>
              <th style="width:26px;">#</th><th style="width:135px;">شماره تماس</th><th>مالکیت سیم‌کارت</th><th>مرحله</th>
              <th style="width:90px;">داخلی</th><th>طرح انتخابی</th>
              <th style="width:70px;">
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
                  <span class="edit-switch"><input type="checkbox" id="editToggleMvpn"><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr>
            <tr class="filter-row">
              <th></th>
              <th><input type="text" class="mvpn-filter" data-key="phone" placeholder="جستجو..."></th>
              <th><input type="text" class="mvpn-filter" data-key="owner" placeholder="جستجو..."></th>
              <th><div class="msf" id="msfStage" data-key="stage"></div></th>
              <th><input type="text" class="mvpn-filter" data-key="ext" placeholder="جستجو..."></th>
              <th><div class="msf" id="msfPlan" data-key="plan"></div></th>
              <th></th>
            </tr>
            </thead>
            <tbody id="mvpnBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PING -->
    <section class="view" id="view-ping" data-feat="view:ping">
      <div class="section-title">پینگ دستگاه‌ها</div>
      <div class="section-sub">نشانی‌های مهم را این‌جا نگه دارید و با یک کلیک ببینید زنده‌اند یا نه — همه با هم، یا تک‌تک</div>
      <div class="toolbar">
        <button class="btn btn-brass btn-sm" id="pingAllBtn" title="همهٔ نشانی‌ها را با هم بررسی کن"><svg class="st-ic ic-plug" aria-hidden="true"><use href="#i-plug"></use></svg> پینگ همه</button>
      </div>
      <div class="cards" id="pingCards"></div>
      <div class="panel">
        <h3><svg class="h-ic ic-wifi" aria-hidden="true"><use href="#i-wifi"></use></svg> نشانی‌ها</h3>
        <div class="tbl-wrap">
          <table>
            <thead><tr>
              <th style="width:26px;">#</th>
              <th style="width:22%;">نام</th>
              <th style="width:22%;">نشانی (IP یا نام)</th>
              <th style="width:90px;">پورت</th>
              <th>وضعیت</th>
              <th style="width:90px;">آخرین بررسی</th>
              <th style="width:130px;">۳۰ روزِ گذشته</th>
              <th style="width:76px;"></th>
              <th style="width:40px;" class="col-del"></th>
            </tr></thead>
            <tbody id="pingBody"></tbody>
          </table>
        </div>
        <div class="pg-add">
          <input type="text" id="pgNewName" class="pg-n" placeholder="نام — مثلاً دفتر مرکزی"
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          <input type="text" id="pgNewHost" class="pg-h" placeholder="نشانی — مثلاً 192.168.1.201" data-ascii
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          <input type="text" id="pgNewPort" class="pg-p" placeholder="پورت" data-ascii inputmode="numeric"
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          <button class="btn btn-brass btn-sm" id="pgAddBtn">＋ افزودن</button>
        </div>
        <div class="save-hint" style="margin-top:9px;">پورت اختیاری است. اگر بنویسید، همان پورت بررسی می‌شود (برای دستگاه حضور و غیاب معمولاً ۴۳۷۰) و اگر خالی باشد، پینگ معمولی گرفته می‌شود.</div>
      </div>
    </section>

    <!-- MONTHLY HEALTH REPORT -->
    <section class="view" id="view-health" data-feat="view:health">
      <div class="section-title">گزارش سلامت ماهانه</div>
      <div class="section-sub">یک صفحه برای گذاشتن جلوی مدیر — همهٔ عددها از همین کارتابل درمی‌آید</div>

      <div class="hr-bar-top">
        <span class="hr-lbl">ماهِ گزارش:</span>
        <select id="hrMonth" aria-label="ماهِ گزارش"></select>
      </div>

      <div class="hr-when" id="hrWhen"></div>

      <div class="cards" id="hrCards"></div>
      <div id="hrBody"></div>

    </section>

    <!-- RUNBOOKS -->
    <section class="view" id="view-runbook" data-feat="view:runbook">
      <div class="section-title">رانبوک‌ها</div>
      <div class="section-sub">دستورالعملِ کارهای تکراری، گام به گام — سرِ شب که چیزی خراب می‌شود، حافظه کار نمی‌کند</div>

      <div class="rb-bar">
        <button class="btn btn-brass" id="rbAddBtn">＋ دستورالعملِ تازه</button>
        <button class="btn btn-ghost" id="rbSeedBtn" title="دوازده دستورالعملِ آمادهٔ کارهای تکراری را کنارِ مالِ خودت می‌گذارد"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> رانبوک‌های آماده</button>
        <input type="text" id="rbFind" placeholder="جست‌وجو در عنوان، دسته و گام‌ها…"
               autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
        <span class="rb-count" id="rbCount"></span>
      </div>

      <datalist id="rbTags"></datalist>
      <div id="rbList"></div>
    </section>

    <!-- VPN -->
    <section class="view" id="view-vpn" data-feat="view:vpn">
      <div class="section-title">وی‌پی‌ان‌های سازمان</div>
      <div class="section-sub">کدام وی‌پی‌ان برای کی، روی چه سروری، با چه کاربری — همان چیزی که وقتی چیزی وصل نمی‌شود لازم دارید</div>
      <div id="lg_vpn"></div>
    </section>

{{PART:ledgerviews}}

{{PART:studyview}}

    <!-- SNIPPETS -->
    <section class="view" id="view-snip" data-feat="view:snip">
      <div class="section-title">اسکریپت‌خانه</div>
      <div class="section-sub">دستورهای پرکاربرد، با جست‌وجو و دکمهٔ کپی — جای آن فایلِ txt روی دسکتاپ</div>

      <div class="sp-bar">
        <button class="btn btn-brass" id="spAddBtn">＋ دستورِ تازه</button>
        <button class="btn btn-ghost" id="spSeedBtn" title="فهرستِ آمادهٔ دستورهای پرکاربرد را کنارِ دستورهای خودت می‌گذارد"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> دستورهای آماده</button>
        <input type="text" id="spFind" placeholder="جست‌وجو در عنوان، دسته و خودِ دستور…"
               autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
        <span class="sp-count" id="spCount"></span>
      </div>

      <div class="sp-tagbar" id="spTagBar"></div>
      <datalist id="spTags"></datalist>
      <div id="spList"></div>
    </section>

    <!-- SYSTEMS -->
    <section class="view" id="view-systems" data-feat="view:systems">
      <div class="section-title">سیستم‌ها</div>
      <div class="section-sub">هر فایلِ اکسلی را بدهید — ستون‌هایش از سطرِ اولِ خودش خوانده می‌شود و هر برگه جدولِ خودش را می‌گیرد</div>

      <div class="toolbar" data-feat="xlsx">
        <button class="btn btn-brass" id="syXlsxBtn"><svg class="st-ic ic-up" aria-hidden="true"><use href="#i-up"></use></svg> خواندن از فایل اکسل</button>
        <button class="btn btn-ghost" id="sySampleBtn" title="یک فایلِ آماده با همین ستون‌ها"><svg class="st-ic ic-down" aria-hidden="true"><use href="#i-down"></use></svg> نمونهٔ اکسل</button>
        <input type="file" id="syFile" accept=".xlsx,.xlsm,.xls,.csv" aria-label="فایلِ اکسلِ سیستم‌ها" style="display:none;">
        <span class="save-hint" id="syXStatus" style="font-size:11.5px;"></span>
      </div>

      <div class="sy-old" id="syOld" hidden></div>
      <div class="sy-tabs" id="syTabs" hidden></div>

      <div class="sy-bar">
        <input type="text" id="syFind" data-ascii placeholder="جست‌وجو در همهٔ ستون‌های این برگه…"
               autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
        <span class="sy-count" id="syCount"></span>
      </div>

      <div class="cards" id="syCards"></div>

      <div class="panel">
        <h3><svg class="h-ic ic-monitor" aria-hidden="true"><use href="#i-monitor"></use></svg> فهرستِ سیستم‌ها</h3>
        <div class="tbl-wrap">
          <table>
            <thead id="syHead"></thead>
            <tbody id="syBody"></tbody>
          </table>
        </div>

        <div class="sy-add" id="syAdd"></div>
        <div class="save-hint" style="margin-top:9px;">هر خانه را همان‌جا تغییر دهید؛ خودش ذخیره می‌شود. آی‌پی یا یوزرِ تکراری قرمز می‌شود. خواندن از اکسل چیزی را پاک نمی‌کند: ردیف‌های تازه اضافه می‌شوند و تکراری‌ها رد.</div>
      </div>
    </section>

    <!-- RESTORE TEST -->
    <section class="view" id="view-restore" data-feat="view:restore">
      <div class="section-title">تست ری‌استور</div>
      <div class="section-sub">بکاپی که تا حالا برنگشته، بکاپ نیست — این‌جا می‌بینید کدام سرور از موعدِ تستش گذشته</div>

      <div class="rs-bar">
        <span>هر</span>
        <input type="text" id="rsDays" data-ascii inputmode="numeric" aria-label="هر چند روز یک‌بار تستِ ری‌استور"
               autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
        <span>روز یک بار باید تست شود. همین ستونِ «آخرین ری‌استور» در جدولِ سرورها خوانده می‌شود.</span>
      </div>

      <div class="cards" id="rsCards"></div>

      <div class="panel">
        <h3><svg class="h-ic ic-restore" aria-hidden="true"><use href="#i-restore"></use></svg> سرورها، به ترتیبِ آخرین ری‌استور</h3>
        <div class="tbl-wrap">
          <table>
            <thead><tr>
              <th style="width:34px;">#</th>
              <th style="width:20%;">سرور</th>
              <th style="width:16%;">IP/محل</th>
              <th style="width:118px;" id="rsSortWhen" class="rs-sort" aria-sort="descending">آخرین ری‌استور <span class="rs-arrow">▾</span></th>
              <th style="width:96px;">از آن تست</th>
              <th>وضعیت</th>
              <th style="width:138px;" class="col-del"></th>
            </tr></thead>
            <tbody id="rsBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PORTCHECK -->
    <section class="view" id="view-portcheck" data-feat="view:portcheck">
      <div class="section-title">پورت‌چکر</div>
      <div class="section-sub">ببینید یک پورت از بیرونِ شبکه باز است یا نه — از روی سرورِ کارتابل، همان‌طور که دنیا می‌بیند</div>

      <div class="pc-bar">
        <div class="pc-fld pc-host">
          <label for="pcHost">نشانی</label>
          <input type="text" id="pcHost" data-ascii placeholder="مثلاً 93.114.110.74 یا sltech.ir"
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
        </div>
        <div class="pc-fld pc-ports">
          <label for="pcPorts">پورت‌ها</label>
          <input type="text" id="pcPorts" data-ascii value="80, 443" placeholder="مثلاً 80, 443, 8291 یا 8000-8010"
                 autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
        </div>
        <button class="btn btn-brass btn-sm" id="pcGo">بررسی</button>
      </div>
      <div class="pc-say" id="pcMine"></div>
      <div class="pc-sets" id="pcSets"></div>
      <div class="pc-say" id="pcSay"></div>

      <div class="panel">
        <h3><svg class="h-ic ic-plug" aria-hidden="true"><use href="#i-plug"></use></svg> نتیجه</h3>
        <div class="tbl-wrap">
          <table>
            <thead><tr>
              <th style="width:26px;">#</th>
              <th style="width:90px;">پورت</th>
              <th>سرویس</th>
              <th style="width:40%;">وضعیت</th>
              <th style="width:110px;">زمان</th>
            </tr></thead>
            <tbody id="pcBody"></tbody>
          </table>
        </div>
      </div>
    
      <div class="panel" style="margin-top:16px;">
        <h3><svg class="h-ic ic-calc" aria-hidden="true"><use href="#i-calc"></use></svg> محاسبهٔ زیرشبکه</h3>
        <div class="sn-grid">
          <div class="sn-f">
            <label for="snA">نشانی و ماسک</label>
            <input type="text" id="snA" data-ascii value="192.168.1.10/24" placeholder="192.168.1.10/24"
                   autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          </div>
          <div class="sn-f">
            <label for="snB">نشانیِ دوم (اختیاری) — هم‌شبکه است؟</label>
            <input type="text" id="snB" data-ascii placeholder="192.168.2.40"
                   autocomplete="off" data-lpignore="true" data-1p-ignore data-form-type="other">
          </div>
        </div>
        <div class="sn-same" id="snSameOut"></div>
        <div id="snOut"></div>
        <div class="sn-hint">«192.168.1.10/24» یا «192.168.1.10 255.255.255.0» — هر دو خوانده می‌شود. اگر ماسک ننویسید، ۲۴ فرض می‌شود. همه‌چیز در خودِ مرورگر حساب می‌شود و نشانی‌تان جایی فرستاده نمی‌شود.</div>
      </div>
</section>

    <!-- PERSONAL (password protected) -->
    <section class="view" id="view-personal" data-feat="vault">
      <div class="section-title">دیتای شخصی</div>
      <div class="section-sub">این بخش با رمز عبور جداگانه محافظت می‌شود و داده‌هایش حتی در فایل اکسل و فایل ذخیره‌سازی به‌صورت رمزنگاری‌شده نگه‌داری می‌شود — بدون رمز درست، هیچ‌کس (از جمله خود این برنامه) نمی‌تواند آن را بخواند.</div>
      <div id="personalWrap"></div>
    </section>

    {{PART:ratesview}}
    {{PART:iban}}
    {{PART:zipper}}
    {{PART:datetools}}
{{PART:settings}}
    <!-- ASSISTANT -->
{{PART:report}}
{{PART:veeam}}

    <section class="view" id="view-assistant" data-feat="ai">
      <div class="section-title">دستیار هوشمند</div>
      <div class="section-sub">هر چیزی بپرسید — هم دربارهٔ همین کارتابل، هم هر سؤال دیگری</div>
      <div class="ai-wrap">
        <div class="ai-log" id="aiLog"></div>
        <div class="ai-tips" id="aiTips"></div>
        <div class="ai-bar">
          <textarea id="aiInput" rows="1" placeholder="سؤالتان را بنویسید…"></textarea>
          <button type="button" class="btn btn-brass ai-send" id="aiSend">بفرست</button>
        </div>
      </div>
      <div class="ai-foot">
        <div class="ai-note">Enter می‌فرستد، Shift+Enter خط تازه می‌آورد. جواب‌ها را هوش مصنوعی می‌سازد و ممکن است اشتباه باشند — عددهای مهم را از خودِ کارتابل هم ببینید. «دیتای شخصی» رمزنگاری‌شده است و به دستیار داده نمی‌شود.</div>
        <button type="button" class="btn btn-ghost" id="aiClear"><svg class="st-ic ic-trash" aria-hidden="true"><use href="#i-trash"></use></svg> پاک کردن گفتگو</button>
      </div>
    </section>

    <section class="view" id="view-guide">
      <div class="section-title">راهنمای استفاده</div>
      <div class="section-sub">این کارتابل جایگزین دیجیتال پلنر اکسل شماست</div>
      <!-- کسی که گشتِ اول را رد کرده و بعد پشیمان شده، نباید دنبالِ
           پاک کردنِ چیزی بگردد. -->
      <div class="set-row" style="margin:0 0 14px;">
        <button type="button" class="btn btn-ghost btn-sm"
                data-tour-go="1">↻ گشتِ کوتاهِ کارتابل را دوباره نشانم بده</button>
      </div>
      <div class="panel">
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg></div>
          <div><h4>داشبورد</h4><p>خلاصه‌ی وضعیت ماه را به‌صورت کارت، نمودار و مهر پیشرفت نشان می‌دهد — به‌طور خودکار از چک‌لیست محاسبه می‌شود.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg></div>
          <div><h4>چک‌لیست وظایف ماهانه</h4><p>وظایف تکرارشونده را مدیریت کنید: وضعیت و اولویت را از منوی کشویی هر ردیف انتخاب نمایید، وظیفه اضافه یا حذف کنید.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></div>
          <div><h4>برنامه روزانه</h4><p>برای هر روز ماه، وظایف اصلی، جلسات و وضعیت پیشرفت را ثبت کنید. تا کاری «انجام شد» بخورد، تاریخِ انجامش خودش می‌افتد.</p></div>
        </div>
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></div>
          <div><h4>تقویم</h4><p>همان کارها، این بار روی تقویمِ ماه: هر روز با وظیفه‌ها و مهلت‌های خودش.
            تعطیلی‌ها به‌رنگ‌اند — جمعه‌ها، تعطیلیِ رسمیِ شمسی، و قمری‌ها که کنارشان <b>*</b> دارد چون
            روزِ دقیقشان را هلال تعیین می‌کند؛ اگر اعلامِ رسمی یک روز آن‌طرف‌تر بود، از بالای همان صفحه
            یا با تعطیل/کاری کردنِ خودِ روز درستش کنید. برای هر روز هم می‌شود یادداشت گذاشت و هر ماه
            رنگِ خودش را دارد.</p></div>
        </div>
<!--IT-->
        <div class="guide-item">
          <div class="ic"><svg class="st-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg></div>
          <div><h4>شاخص‌های کلیدی (KPI)</h4><p>هدف و مقدار واقعی هر شاخص فنی (مثل آپ‌تایم یا نرخ موفقیت بکاپ) را وارد کنید تا انحراف و درصد تحقق به‌طور خودکار محاسبه و نمودار آن رسم شود.</p></div>
        </div>
<!--/IT-->
        <div class="guide-item" data-feat="view:servers">
          <div class="ic"><svg class="st-ic ic-monitor" aria-hidden="true"><use href="#i-monitor"></use></svg></div>
          <div><h4>سرورها و بکاپ</h4><p>فهرست سرورها، زمان‌بندی بکاپ و تقویم بکاپ روزانه. هر افزودن سرور، ویرایش سلول یا تیک‌زدنِ تقویم، همان لحظه روی سرور ذخیره می‌شود.</p></div>
        </div>
        <div class="guide-item" data-feat="view:companies">
          <div class="ic"><svg class="st-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg></div>
          <div><h4>شرکت‌ها</h4><p>تاریخچهٔ بازدید و پشتیبانی هر شرکت. می‌توانید بازدید تازه اضافه کنید یا شرکت جدید بسازید؛ همه‌چیز خودکار ذخیره می‌شود.</p></div>
        </div>
        <div class="guide-item" data-feat="view:mvpn">
          <div class="ic"><svg class="st-ic ic-phone" aria-hidden="true"><use href="#i-phone"></use></svg></div>
          <div><h4>سرویس MVPN</h4><p>فهرست خطوط سازمانی. روی هر خانه کلیک کنید تا ویرایش شود، یا خط تازه اضافه کنید — خودکار ذخیره می‌شود.</p></div>
        </div>
        <div class="guide-item" data-feat="view:servers">
          <div class="ic"><svg class="st-ic ic-wifi" aria-hidden="true"><use href="#i-wifi"></use></svg></div>
          <div><h4>چک‌لیست بررسی ریموت روزانه</h4><p>روی هر روز کلیک کنید تا علامت «بررسی‌شده و موفق» بخورد، یا سرور و روزِ تازه اضافه کنید.</p></div>
        </div>
        <div class="legend-row">
          <span><i class="dot" style="background:var(--green);"></i> انجام شد</span>
          <span><i class="dot" style="background:var(--amber);"></i> در حال انجام</span>
          <span><i class="dot" style="background:var(--red);"></i> انجام نشده</span>
        </div>
      </div>
    </section>

    <footer class="appfoot">{{TITLE}} — نسخه‌ی دیجیتال پلنر</footer>
  </div>
</div>

<div class="exp-ov" id="expOverlay" hidden>
  <div class="exp-box">
    <div class="exp-ic"><svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg></div>
    <h3>مهلتِ این کارتابل رو به پایان است</h3>
    <div class="exp-n" id="expDays"></div>
    <p id="expNote"></p>
    <button type="button" id="expOk">باشه، متوجه شدم</button>
  </div>
</div>

<div class="cm-overlay" id="chartModalOverlay">
  <div class="cm-box">
    <div class="cm-head">
      <div class="cm-title" id="chartModalTitle"></div>
      <button class="cm-close" id="chartModalClose">✕</button>
    </div>
    <div class="cm-body" id="chartModalBody"></div>
  </div>
</div>
{{PART:gatejs}}
<script>
const STATUS = ["انجام نشده","در حال انجام","انجام شد"];

/* دوره‌های تکرار — عدد همان «هر چند ماه یک بار» است */
const REPEATS = [[0,"هرگز"],[1,"هر ماه"],[3,"هر ۳ ماه"],[6,"هر ۶ ماه"],[12,"سالانه"]];
function repeatLabel(t){
  const ev = repeatEvery(t);
  const row = REPEATS.find(r=> r[0] === ev);
  return ev ? (row ? row[1] : "هر " + fa(ev) + " ماه") + " تکرار می‌شود" : "فقط همین ماه";
}


/* قرصِ وضعیت: رنگش از data-st می‌آید و این‌جا همان لحظه تازه می‌شود.
   یک شنوندهٔ واحد روی document، نه یکی به‌ازای هر ردیف: جدول‌ها از نو
   ساخته می‌شوند و شنونده‌های ردیفی هر بار باید دوباره بسته می‌شدند. */
/* چیپ‌های وضعیت و اولویت در بخشِ مشترکِ selchip نشسته‌اند. */

const PRIORITY = ["بالا","متوسط","پایین"];
const CATEGORIES = (window.KARTABL_JOB && window.KARTABL_JOB.categories)
  || ["بکاپ‌گیری","سرورها و زیرساخت","امنیت سایبری","شبکه","پشتیبانی کاربران","لایسنس و تمدیدها","مانیتورینگ","مستندسازی","سایر"];

/* گزینه‌های ستون «دسته» برای یک وظیفه.

   دستهٔ خودِ وظیفه هم — حتی اگر در فهرستِ شغل نباشد — اضافه می‌شود.
   بدون این، اگر مدیر شغلِ کاربر را عوض می‌کرد، دستهٔ وظیفه‌های قبلی از
   فهرست می‌افتاد و مرورگر گزینهٔ اول را انتخاب‌شده نشان می‌داد: کاربر
   می‌دید دستهٔ وظیفه‌اش بی‌آنکه دست بزند عوض شده، و اولین تغییرِ بعدی
   همان را ذخیره می‌کرد. */
function categoryOptions(cur){
  const c = cur == null ? "" : String(cur);
  const list = (c && !CATEGORIES.includes(c)) ? [c].concat(CATEGORIES) : CATEGORIES;
  return list.map(x=>`<option value="${escapeHtml(x)}" ${c===x?"selected":""}>${escapeHtml(x)}</option>`).join("");
}

/* ---------- Resilient Chart.js loader (tries several mirrors in case one is blocked) ---------- */
const CHART_CDN_URLS = [
  /* نسخهٔ محلی روی خودِ همین دامنه — از داخل ایران همیشه باز می‌شود.
     سیاست امنیتی سایت script-src 'self' و cdnjs است، پس jsdelivr و
     unpkg و fastly روی این دامنه هرگز بالا نمی‌آیند و فقط خطای کنسول
     می‌سازند؛ تنها پشتیبانی که واقعاً می‌تواند کار کند cdnjs است. */
  "/v/chart.umd.min.js",
  "https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.4/chart.umd.min.js"
];
/* فایل ۲۰۰ کیلوبایتی روی اینترنت کند — یا بار اولی که هنوز روی لبهٔ
   کلادفلر کش نشده — راحت از شش ثانیه رد می‌شود. یک‌بار همین‌طور شد و
   صفحه بی‌دلیل سراغ CDN رفت. برای فایل خودی مهلت بلندتری می‌دهیم. */
{{PART:chartlib}}
/* ---------- Resilient SheetJS (xlsx) loader — lazy, only loads when needed ---------- */
const XLSX_CDN_URLS = [
  /* همان منطق نسخهٔ محلی برای کتابخانهٔ اکسل */
  "/v/xlsx.full.min.js",
  "https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"
];
let xlsxLibPromise = null;
function xlsxReady(){ return typeof XLSX !== "undefined"; }
async function ensureXlsxLib(){
  if(xlsxReady()) return true;
  if(!xlsxLibPromise){
    xlsxLibPromise = (async ()=>{
      for(const url of XLSX_CDN_URLS){
        try{
          await loadScriptOnce(url, timeoutFor(url));
          if(xlsxReady()) return true;
        }catch(e){ /* try next mirror */ }
      }
      return false;
    })();
  }
  return xlsxLibPromise;
}

const DEFAULT_STATE = {
  meta:{ month:"", year:"" },
  remoteChecks:{},
  remoteCheckDates: Array.from({length:15}, ()=>""),
  /* شغلِ انتخاب‌شده اگر چک‌لیستِ خودش را داشته باشد، همان می‌نشیند. */
  tasks: (window.KARTABL_JOB && window.KARTABL_JOB.tasks)
    ? JSON.parse(JSON.stringify(window.KARTABL_JOB.tasks))
    : [
    {category:"بکاپ‌گیری", task:"بررسی صحت بکاپ شبانه‌ی سرورها", owner:"کارشناس زیرساخت", deadline:1, status:"انجام شد", priority:"بالا", note:"نمونه تکمیل‌شده"},
    {category:"بکاپ‌گیری", task:"تست بازیابی اطلاعات (Restore Test) از بکاپ", owner:"مدیر IT", deadline:15, status:"انجام نشده", priority:"بالا", note:""},
    {category:"سرورها و زیرساخت", task:"بررسی سلامت و منابع سرورها (CPU/RAM/Disk)", owner:"کارشناس زیرساخت", deadline:5, status:"انجام نشده", priority:"بالا", note:""},
    {category:"سرورها و زیرساخت", task:"به‌روزرسانی و پچ سیستم‌عامل سرورها", owner:"کارشناس زیرساخت", deadline:20, status:"انجام نشده", priority:"بالا", note:""},
    {category:"سرورها و زیرساخت", task:"بررسی فضای ذخیره‌سازی و پاک‌سازی لاگ‌های اضافی", owner:"کارشناس زیرساخت", deadline:23, status:"انجام نشده", priority:"پایین", note:""},
    {category:"امنیت سایبری", task:"به‌روزرسانی آنتی‌ویروس و فایروال", owner:"کارشناس امنیت", deadline:10, status:"انجام نشده", priority:"بالا", note:""},
    {category:"امنیت سایبری", task:"بازبینی لاگ‌های امنیتی و هشدارهای مشکوک", owner:"کارشناس امنیت", deadline:7, status:"انجام نشده", priority:"بالا", note:""},
    {category:"امنیت سایبری", task:"ممیزی سطوح دسترسی و حساب‌های کاربری", owner:"مدیر IT", deadline:25, status:"انجام نشده", priority:"متوسط", note:""},
    {category:"شبکه", task:"بررسی وضعیت تجهیزات شبکه (روتر/سوییچ)", owner:"کارشناس شبکه", deadline:12, status:"انجام نشده", priority:"متوسط", note:""},
    {category:"شبکه", task:"تست سرعت و پایداری اینترنت دفاتر", owner:"کارشناس شبکه", deadline:18, status:"انجام نشده", priority:"پایین", note:""},
    {category:"پشتیبانی کاربران", task:"بررسی و بستن تیکت‌های باز پشتیبانی", owner:"کارشناس پشتیبانی", deadline:3, status:"انجام نشده", priority:"بالا", note:""},
    {category:"لایسنس و تمدیدها", task:"بررسی تاریخ انقضای لایسنس‌های نرم‌افزاری", owner:"مدیر IT", deadline:22, status:"انجام نشده", priority:"متوسط", note:""},
    {category:"لایسنس و تمدیدها", task:"تمدید دامنه و گواهی SSL", owner:"مدیر IT", deadline:28, status:"انجام نشده", priority:"بالا", note:""},
    {category:"مانیتورینگ", task:"بررسی داشبورد مانیتورینگ و آپ‌تایم سرویس‌ها", owner:"کارشناس زیرساخت", deadline:4, status:"انجام نشده", priority:"متوسط", note:""},
    {category:"مستندسازی", task:"به‌روزرسانی مستندات فنی و دیاگرام شبکه", owner:"مدیر IT", deadline:26, status:"انجام نشده", priority:"پایین", note:""},
    {category:"سایر", task:"جلسه هماهنگی هفتگی تیم IT", owner:"مدیر IT", deadline:2, status:"انجام نشده", priority:"پایین", note:""}
  ],
  days: Array.from({length:25}, (_,i)=>({day:i+1, createdDate:"", main:"", meet:"", company:"", status:"", important:false, reminderAt:"", reminderFired:false})),
  monthsData: {},
  currentMonthKey: null,
  personalVault: null
};

let state = null;
let charts = {};
const STORE_KEY = window.KARTABL_STORE;
const FILE_NAME = window.KARTABL_FILEJSON;
let saveTimer = null;
let dirHandle = null;

function deepClone(o){ return JSON.parse(JSON.stringify(o)); }
{{PART:fadigits}}
{{PART:plural}}
{{PART:idb}}

function fsaSupported(){ return typeof window.showDirectoryPicker === "function"; }

async function tryReconnectFolder(){
  /* ادمین این بخش را بسته: نه وصل می‌شویم، نه سراغِ پوشه‌ای که
     قبلاً وصل بوده می‌رویم. */
  if(featClosed("folder")) return;
  /* در سافاری و مرورگر گوشی این امکان نیست. قبلاً یک دکمهٔ خاکستریِ
     «نامعتبر در این مرورگر» ته ستون کناری می‌ماند که فقط جا می‌گرفت؛
     حالا کل بخش نشان داده نمی‌شود. */
  const panel = document.getElementById("folderPanel");
  if(!fsaSupported()) return;
  if(panel) panel.hidden = false;
  const handle = await idbGet("dir");
  if(!handle){
    updateFolderStatus("به هیچ پوشه‌ای وصل نیست.");
    return;
  }
  try{
    const perm = await handle.queryPermission({mode:"readwrite"});
    if(perm === "granted"){
      dirHandle = handle;
      updateFolderStatus("🗂️ متصل به پوشه: «"+handle.name+"» — فایل به‌روزرسانی می‌شود.");
      await writeToFolder();
      await loadDatabase();
    } else {
      updateFolderStatus("🗂️ قبلاً به پوشه «"+handle.name+"» وصل بودید — برای ادامه، دوباره روی «اتصال به پوشه» بزنید.");
    }
  }catch(e){
    updateFolderStatus("داده‌ها روی سرور ذخیره می‌شوند و از هر دستگاهی در دسترس‌اند.");
  }
}

async function connectFolder(){
  /* ادمین این بخش را بسته: نه وصل می‌شویم، نه سراغِ پوشه‌ای که
     قبلاً وصل بوده می‌رویم. */
  if(featClosed("folder")) return;
  if(!fsaSupported()) return;
  try{
    const handle = await window.showDirectoryPicker({ mode:"readwrite" });
    dirHandle = handle;
    await idbSet("dir", handle);

    let existing = null;
    try{
      const fh = await handle.getFileHandle(FILE_NAME, {create:false});
      const file = await fh.getFile();
      existing = JSON.parse(await file.text());
    }catch(e){ existing = null; }

    if(existing){
      const loadOld = confirm("این پوشه شامل داده‌ی ذخیره‌شده از قبل (مثلاً از یک سیستم دیگر) است.\nباز کردن همان داده‌؟\n\n«تایید» = بارگذاری داده‌ی موجود در پوشه\n«لغو» = نادیده گرفتن آن و ذخیره‌ی داده‌ی فعلی این مرورگر در پوشه");
      if(loadOld){
        state = Object.assign(deepClone(DEFAULT_STATE), existing);
        if(!state.tasks || !state.tasks.length) state.tasks = deepClone(DEFAULT_STATE.tasks);
        if(!state.days || !Array.isArray(state.days) || !state.days.length) state.days = deepClone(DEFAULT_STATE.days);
        if(!state.remoteChecks || typeof state.remoteChecks!=="object") state.remoteChecks = {};
        if(!state.remoteCheckDates || !Array.isArray(state.remoteCheckDates) || !state.remoteCheckDates.length) state.remoteCheckDates = deepClone(DEFAULT_STATE.remoteCheckDates);
        ensureMonthsMigration();
        renderMeta();
        renderMonthSelector();
        renderAll();
        localStorage.setItem(STORE_KEY, JSON.stringify(state));
      }
    }

    updateFolderStatus("🗂️ متصل به پوشه: «"+handle.name+"» — فایل به‌روزرسانی می‌شود.");
    await writeToFolder();
    await loadDatabase();
  }catch(e){
    // user cancelled the picker — no error needed
  }
}

async function writeToFolder(){
  if(!dirHandle) return;
  try{
    const perm = await dirHandle.queryPermission({mode:"readwrite"});
    if(perm !== "granted"){
      const req = await dirHandle.requestPermission({mode:"readwrite"});
      if(req !== "granted") return;
    }
    const fileHandle = await dirHandle.getFileHandle(FILE_NAME, {create:true});
    const writable = await fileHandle.createWritable();
    await writable.write(JSON.stringify(state, null, 2));
    await writable.close();
  }catch(e){
    updateFolderStatus("⚠️ نوشتن در پوشه ناموفق بود — داده‌ها فقط در مرورگر ذخیره می‌شوند.");
  }
}

/* ---------------- Monthly data (checklist + daily plan are per-month) ---------------- */

function monthKeyOf(month, year){
  /* سال همیشه با رقمِ انگلیسی در کلید می‌نشیند، هرچه تایپ شده باشد. */
  return (faToEn(year).trim()||"?") + "|" + (String(month||"").trim()||"?");
}
function monthLabelOf(key){
  const parts = String(key).split("|");
  return (parts[1]||"") + " " + (parts[0]||"");
}
function ensureMonthsMigration(){
  if(!state.monthsData || typeof state.monthsData!=="object") state.monthsData = {};
  normalizeMonthKeys();
  /* ماهِ بی‌نام: در کارتابلِ تازه meta خالی است، و کلیدِ ماه «?|?»
     می‌شد. سه چیز از همان‌جا خراب می‌شد — چیپِ بالای صفحه «؟ ؟»
     نشان می‌داد، تقویم هرچقدر هم کارِ مهلت‌دار بود خالی می‌ماند
     (چون کارهای «همین ماه» را از همین کلید می‌گیرد)، و کارهای ماهِ
     اول برای همیشه زیرِ یک کلیدِ بی‌معنی بایگانی می‌شدند.

     کارتابلِ مالی همین را از قبل درست کرده بود؛ این‌جا نشده بود.
     دادهٔ کلیدِ بی‌نام دور ریخته نمی‌شود: به ماهِ جاری می‌پیوندد. */
  const hadKey = state.currentMonthKey;
  const stray = state.monthsData["?|?"];
  if(stray){
    delete state.monthsData["?|?"];
    if(state.currentMonthKey === "?|?") state.currentMonthKey = null;
  }
  if(!state.currentMonthKey || !state.monthsData[state.currentMonthKey]){
    if(!state.meta || !state.meta.month || !state.meta.year ||
       state.meta.month==="?" || state.meta.year==="?"){
      const todayParts = getTodayJalaliStr().split("/");
      state.meta = Object.assign({}, state.meta, {
        month: JALALI_MONTH_NAMES[parseInt(todayParts[1],10)-1], year: todayParts[0] });
    }
    const key = monthKeyOf(state.meta.month, state.meta.year);
    /* ردیف‌های زنده یا مالِ همین ماه‌اند یا مالِ ماهی که نامش گم
       شده. در هر دو حال «نسخهٔ کاری»اند و تازه‌تر از بایگانی:
       بایگانیِ هر ماه فقط موقعِ عوض‌کردنِ ماه به‌روز می‌شود، پس
       نشاندنِ بایگانی روی ردیف‌های زنده یعنی پاک‌کردنِ کارِ امروز.
       یک بار همین شد و آزمون «۴ ردیف → ۱ ردیف» را گرفت. */
    const lost = !hadKey || hadKey === "?|?";
    if(!state.monthsData[key] || lost){
      state.monthsData[key] = { tasks: state.tasks, days: state.days };
    } else {
      state.tasks = state.monthsData[key].tasks;
      state.days = state.monthsData[key].days;
    }
    state.currentMonthKey = key;
  }
  if(stray){
    /* ردیفی که همین حالا در ماهِ جاری هست، دوباره اضافه نمی‌شود:
       وقتی کلیدِ بی‌نام خودش ماهِ کاری بوده، state.tasks همان
       ردیف‌هاست و پیوستنِ کورکورانه هر کار را دو تا می‌کرد. */
    const target = state.monthsData[state.currentMonthKey];
    const sigOf = r => [r && r.task, r && r.category, r && r.deadline,
                        r && r.status, r && r.owner].join("\u0000");
    const haveT = new Set((target.tasks||[]).map(sigOf));
    const addT = (stray.tasks||[]).filter(r=> r && !haveT.has(sigOf(r)));
    if(addT.length){
      target.tasks = (target.tasks||[]).concat(addT);
      state.tasks = target.tasks;
    }
    const dSig = d => [d && d.createdDate, d && d.main, d && d.meet,
                       d && d.company, d && d.status].join("\u0000");
    const haveD = new Set((target.days||[]).map(dSig));
    const addD = (stray.days||[]).filter(d=> d && (d.main || d.meet || d.status || d.company))
      .filter(d=> !haveD.has(dSig(d)));
    if(addD.length){
      target.days = (target.days||[]).concat(addD);
      state.days = target.days;
    }
  }
  /* سطرهای قدیمیِ بی‌تاریخ: روزِ اولِ ماهِ خودشان را می‌گیرند */
  try{ if(backfillCreatedDates() > 0) scheduleSave(); }catch(e){}
}
function allMonthsSnapshot(){
  const snap = deepClone(state.monthsData||{});
  if(state.currentMonthKey) snap[state.currentMonthKey] = { tasks: state.tasks, days: state.days };
  return snap;
}
function switchToMonth(monthName, year, opts){
  monthName = String(monthName||"").trim();
  year = String(year||"").trim();
  if(!monthName || !year){ alert("نام ماه و سال را کامل وارد کنید."); return; }
  const key = monthKeyOf(monthName, year);
  // flush current working copy back into the map before switching away
  if(state.currentMonthKey) state.monthsData[state.currentMonthKey] = { tasks: state.tasks, days: state.days };

  if(state.monthsData[key]){
    state.tasks = state.monthsData[key].tasks;
    state.days = state.monthsData[key].days;
  } else {
    // brand new month: checklist starts empty; daily plan carries over only pending/in-progress items
    const prevDays = state.currentMonthKey && state.monthsData[state.currentMonthKey] ? state.monthsData[state.currentMonthKey].days : [];
    /* ماهی که از پنلِ «کار روی چند روز» ساخته می‌شود هیچ‌چیز با
       خودش نمی‌آورد — نه چک‌لیست، نه برنامهٔ روزانه. آن‌جا کاربر
       گفته «این چند کار را در این ماه بگذار»، نه «ماهِ قبل را
       بیاور». ماهی که از پنجرهٔ ماه‌ها ساخته شود همان رفتارِ
       همیشگی را دارد. */
    const carried = (opts && opts.carryDays === false) ? [] : (prevDays||[])
      .filter(d=> d.status==="در حال انجام" || d.status==="انجام نشده")
      .map((d,i)=>({ day:i+1, createdDate:d.createdDate||"", main:d.main||"", meet:d.meet||"", company:d.company||"", status:d.status }));
    /* چک‌لیست دیگر از صفر شروع نمی‌شود: وظیفه‌های تکرارشوندهٔ ماهِ
       قبل می‌آیند با وضعیتِ صفرشده. اگر کاربر در پنجرهٔ ماه‌ها تیکش را
       برداشته باشد، هیچ‌کدام نمی‌آیند. */
    const prevTasks = state.currentMonthKey && state.monthsData[state.currentMonthKey]
      ? state.monthsData[state.currentMonthKey].tasks : [];
    /* همهٔ ماه‌ها نگاه می‌شوند، نه فقط ماهِ قبل: وظیفهٔ سه‌ماهه در
       ماهِ میانی نمی‌آید و اگر فقط ماهِ قبل ملاک بود، زنجیره‌اش پاره
       می‌شد. */
    state.tasks = monthlyCarry(state.monthsData, state.currentMonthKey, key,
                               !opts || opts.carryTasks !== false);
    state.days = carried.length ? carried : deepClone(DEFAULT_STATE.days);
    state.monthsData[key] = { tasks: state.tasks, days: state.days };
  }
  state.currentMonthKey = key;
  state.meta.month = monthName;
  state.meta.year = year;
  afterMonthChange();
}

/* هر چیزی که بعد از عوض شدنِ ماه باید دوباره کشیده شود. یک فهرست، دو
   صدازننده (عوض کردنِ ماه و تغییرِ نامش) — دو فهرست یعنی یکی‌شان یک
   روز چیزی می‌گیرد که آن یکی نمی‌گیرد. این دنباله در دو قالب فرق
   دارد، پس هر کدام مالِ خودش را دارد. */
function afterMonthChange(){
  renderMeta();
  renderMonthSelector();
  renderAll();
  scheduleSave();
}
{{PART:monthpop}}

{{PART:bkdata}}
     بایت‌هاست. اگر شاخهٔ جدا بود، پر کردنِ پیش‌فرض‌ها دو جا نوشته
     می‌شد و یکی‌شان یک روز عقب می‌افتاد. */
  const seed = bkSeed();
  try{
    const raw = (seed && seed.state) ? JSON.stringify(seed.state) : localStorage.getItem(STORE_KEY);
    if(raw){
      const parsed = JSON.parse(raw);
      state = Object.assign(deepClone(DEFAULT_STATE), parsed);
      if(!state.tasks || !state.tasks.length) state.tasks = deepClone(DEFAULT_STATE.tasks);
      if(!state.days || !Array.isArray(state.days) || !state.days.length) state.days = deepClone(DEFAULT_STATE.days);
      if(!state.remoteChecks || typeof state.remoteChecks!=="object") state.remoteChecks = {};
      if(!state.remoteCheckDates || !Array.isArray(state.remoteCheckDates) || !state.remoteCheckDates.length) state.remoteCheckDates = deepClone(DEFAULT_STATE.remoteCheckDates);
    } else {
      state = deepClone(DEFAULT_STATE);
    }
  }catch(e){
    state = deepClone(DEFAULT_STATE);
  }
  ensureMonthsMigration();
  /* آنچه از فایلِ پشتیبان آمد روی همین مرورگر هم می‌نشیند، تا اگر
     صفحه را دوباره باز کردی همان‌جا باشد. */
  if(seed && seed.state){ try{ localStorage.setItem(STORE_KEY, JSON.stringify(state)); }catch(e){} }
}

function scheduleSave(){
  /* همين يك خط جلوى آن پنجاه سطر را مى‌گيرد: نسخهٔ محلى و
     نسخهٔ سرور هر دو با بايگانىِ تازه نوشته مى‌شوند. */
  try{ syncWorkingMonth(); }catch(e){}
  const hint = document.getElementById("saveHint");
  if(hint) hint.textContent = "در حال ذخیره...";
  clearTimeout(saveTimer);
  saveTimer = setTimeout(async ()=>{
    try{
      localStorage.setItem(STORE_KEY, JSON.stringify(state));
      if(dirHandle) await writeToFolder();
      if(dirHandle){ saveTasksSheet(); saveDaysSheet(); }
      if(hint) hint.textContent = "✓ ذخیره شد";
      /* نسخهٔ محلی نوشته شد؛ حالا همان را روی سرور هم بگذار */
      try{ Cloud.push(); }catch(e){ /* هنوز بالا نیامده */ }
    }catch(e){
      if(hint) hint.textContent = "ذخیره ناموفق بود";
    }
  }, 500);
}

/* ---------------- Rendering ---------------- */

function renderMeta(){
  renderMonthSelector();
}

function statusBadgeClass(s){
  if(s==="انجام شد") return "done";
  if(s==="در حال انجام") return "doing";
  return "todo";
}
function priorityClass(p){
  if(p==="بالا") return "pr-high";
  if(p==="متوسط") return "pr-mid";
  return "pr-low";
}

function computeStats(){
  const total = state.tasks.length;
  const done = state.tasks.filter(t=>t.status==="انجام شد").length;
  const doing = state.tasks.filter(t=>t.status==="در حال انجام").length;
  const todo = state.tasks.filter(t=>t.status==="انجام نشده").length;
  const critical = state.tasks.filter(t=>t.priority==="بالا" && t.status!=="انجام شد").length;
  const pct = total ? Math.round((done/total)*100) : 0;
  return {total,done,doing,todo,critical,pct};
}

function computeDailyStats(){
  const doneDays = state.days.filter(d=>d.status==="انجام شد").length;
  const doingDays = state.days.filter(d=>d.status==="در حال انجام").length;
  const todoDays = state.days.filter(d=>d.status==="انجام نشده").length;
  const emptyDays = state.days.filter(d=>!d.status).length;
  const totalDays = state.days.length;
  return {doneDays, doingDays, todoDays, emptyDays, totalDays};
}

/* ---------------- Chart drill-down modal ---------------- */

function openChartModal(title, icon, items, renderItem){
  const overlay = document.getElementById("chartModalOverlay");
  const titleEl = document.getElementById("chartModalTitle");
  const bodyEl = document.getElementById("chartModalBody");
  titleEl.innerHTML = `<span>${icon||""}</span> ${escapeHtml(title)} <span class="cm-count">${fa(items.length)}</span>`;
  bodyEl.innerHTML = items.length
    ? items.map(renderItem).join("")
    : `<div class="cm-empty">موردی برای نمایش نیست.</div>`;
  overlay.classList.add("open");
}
function closeChartModal(){
  const overlay = document.getElementById("chartModalOverlay");
  if(overlay) overlay.classList.remove("open");
}
function setupChartModal(){
  const overlay = document.getElementById("chartModalOverlay");
  const closeBtn = document.getElementById("chartModalClose");
  if(closeBtn) closeBtn.addEventListener("click", closeChartModal);
  if(overlay) overlay.addEventListener("click", (e)=>{ if(e.target===overlay) closeChartModal(); });
  document.addEventListener("keydown", (e)=>{ if(e.key==="Escape") closeChartModal(); });
}
function renderTaskModalItem(t){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(t.task||"(بدون عنوان)")}</div>
    <div class="cm-item-meta">
      ${t.category? `<span><svg class="st-ic ic-folder" aria-hidden="true"><use href="#i-folder"></use></svg> ${escapeHtml(t.category)}</span>`:""}
      ${t.owner? `<span><svg class="st-ic ic-user" aria-hidden="true"><use href="#i-user"></use></svg> ${escapeHtml(t.owner)}</span>`:""}
      ${t.deadline!=null && t.deadline!==""? `<span>📅 روز ${fa(t.deadline)}</span>`:""}
      ${t.priority? `<span>🚦 ${escapeHtml(t.priority)}</span>`:""}
    </div>
  </div>`;
}
function renderDayModalItem(d, idx){
  return `<div class="cm-item">
    <div class="cm-item-title">ردیف ${fa((idx!=null?idx:0)+1)}${d.main? " — "+escapeHtml(d.main):""}</div>
    <div class="cm-item-meta">
      ${d.meet? `<span><svg class="st-ic ic-users" aria-hidden="true"><use href="#i-users"></use></svg> ${escapeHtml(d.meet)}</span>`:""}
      ${d.company? `<span><svg class="st-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> ${escapeHtml(d.company)}</span>`:""}
    </div>
  </div>`;
}
function renderMvpnModalItem(l){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(l.owner||"(بدون نام)")}</div>
    <div class="cm-item-meta">
      <span>📞 ${escapeHtml(l.phone||"")}</span>
      ${l.ext? `<span>☎️ داخلی ${escapeHtml(l.ext)}</span>`:""}
      ${l.plan? `<span>📦 ${escapeHtml(l.plan)}</span>`:""}
    </div>
  </div>`;
}
function renderVisitModalItem(v){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(v.dateStr||"")}</div>
    <div class="cm-item-meta">
      ${v.time? `<span>⏱️ ${escapeHtml(v.time)}</span>`:""}
      ${v.type? `<span>🔧 ${escapeHtml(TYPE_LABELS_FA[v.type]||v.type)}</span>`:""}
    </div>
  </div>`;
}
function renderVisitModalItemWithCompany(v){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(v.company||"")} — ${escapeHtml(v.dateStr||"")}</div>
    <div class="cm-item-meta">
      ${v.time? `<span>⏱️ ${escapeHtml(v.time)}</span>`:""}
    </div>
  </div>`;
}
function renderRemoteStatusModalItem(p){
  return `<div class="cm-item">
    <div class="cm-item-title">${escapeHtml(p.server)}</div>
    <div class="cm-item-meta">
      <span><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg> ${fa(p.count)} روز بررسی‌شده</span>
      <span><svg class="st-ic ic-report" aria-hidden="true"><use href="#i-report"></use></svg> ${fa(p.pct)}٪</span>
    </div>
  </div>`;
}
function renderBackupDayModalItem(e){
  return `<div class="cm-item">
    <div class="cm-item-title">${fa(e.year)}/${fa(e.month)}/${fa(e.day)}</div>
    <div class="cm-item-meta">
      <span>${e.done? "✅ موفق" : "❌ ناموفق/بدون ثبت"}</span>
    </div>
  </div>`;
}
function chartHoverCursor(evt, elements){
  if(evt.native && evt.native.target) evt.native.target.style.cursor = elements.length ? "pointer" : "default";
}

function renderCompanyLastVisits(){
  const el = document.getElementById("companyLastVisits");
  if(!el) return;
  const names = companiesData ? Object.keys(companiesData.companies) : [];
  if(!names.length){
    el.innerHTML = `<p style="color:var(--ink-faint); font-size:12.5px; padding:8px 2px;">داده‌ای از شرکت‌ها بارگذاری نشده — از پوشه‌ی مشترک وصل شوید.</p>`;
    return;
  }
  const rows = names.map(name=>{
    const entries = companiesData.companies[name] || [];
    const last = entries.length ? entries[entries.length-1] : null;
    return { name, last };
  });
  rows.sort((a,b)=>{
    if(!a.last && !b.last) return a.name.localeCompare(b.name, "fa");
    if(!a.last) return 1;
    if(!b.last) return -1;
    return b.last.dateStr.localeCompare(a.last.dateStr);
  });
  el.innerHTML = rows.map(r=>`
    <div class="clv-row">
      <span class="clv-name"><svg class="st-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> ${escapeHtml(r.name)}</span>
      ${r.last
        ? `<span class="clv-date">${escapeHtml(r.last.dateStr)}<span class="clv-type">${escapeHtml(TYPE_LABELS_FA[r.last.type]||r.last.type||"")}</span></span>`
        : `<span class="clv-date clv-empty">بدون بازدید ثبت‌شده</span>`}
    </div>
  `).join("");
}

function toPersianDigits(n){
  const map = {"0":"۰","1":"۱","2":"۲","3":"۳","4":"۴","5":"۵","6":"۶","7":"۷","8":"۸","9":"۹"};
  return String(n).replace(/[0-9]/g, d=>map[d]);
}
const fa = toPersianDigits;

function getTodayJalaliStr(){
  try{
    const fmt = new Intl.DateTimeFormat("fa-IR-u-ca-persian-nu-latn", {year:"numeric", month:"2-digit", day:"2-digit"});
    const parts = fmt.formatToParts(new Date());
    const y = parts.find(p=>p.type==="year").value;
    const m = parts.find(p=>p.type==="month").value;
    const d = parts.find(p=>p.type==="day").value;
    return `${y}/${m}/${d}`;
  }catch(e){
    return new Date().toLocaleDateString("fa-IR");
  }
}

function renderDashHero(){
  const el = document.getElementById("dashHero");
  if(!el) return;
  const hour = new Date().getHours();
  let greet = "شب بخیر";
  if(hour>=5 && hour<12) greet = "صبح بخیر";
  else if(hour>=12 && hour<17) greet = "ظهرتون بخیر";
  else if(hour>=17 && hour<21) greet = "عصر بخیر";
  const todayStr = getTodayJalaliStr();
  const parts = todayStr.split("/");
  const monthNames = ["فروردین","اردیبهشت","خرداد","تیر","مرداد","شهریور","مهر","آبان","آذر","دی","بهمن","اسفند"];
  const monthName = parts[1] ? monthNames[parseInt(parts[1],10)-1] : "";
  /* نوارِ «کجای ماهی» وسطِ قاب می‌نشیند — همان‌جایی که تا امروز خالی
     بود و چشم اول رویش می‌افتاد. دو عددی که هر دو روی صفحه بودند ولی
     کنارِ هم نبودند: چقدر کار شده، چقدر ماه گذشته. */
  const s = computeStats();
  const pace = typeof paceHtml === "function"
    ? paceHtml(s.done, s.total,
        parseInt(parts[0],10), parseInt(parts[1],10), parseInt(parts[2],10))
    : "";
  el.innerHTML = `
    <div>
      <div class="dh-greet">${greet}، ${window.KARTABL_NAME}</div>
      <div class="dh-sub">خلاصه‌ی وضعیت امروز و این ماه، همه‌جا یک نگاه</div>
    </div>
    ${pace}
    <div class="dh-date">امروز<b>${parts[2]?fa(parts[2]):""} ${monthName} ${parts[0]?fa(parts[0]):""}</b></div>
  `;
  updateLiveClocks();
}

/* ---------------- Live clock ---------------- */
function updateLiveClocks(){
  const now = new Date();
  const hh = String(now.getHours()).padStart(2,"0");
  const mm = String(now.getMinutes()).padStart(2,"0");
  const ss = String(now.getSeconds()).padStart(2,"0");
  const txt = fa(`${hh}:${mm}:${ss}`);
  const topEl = document.getElementById("topbarClock");
  if(topEl) topEl.textContent = txt;
  /* تاریخِ امروز فقط وقتی عوض می‌شود که روز عوض شود، ولی ساختنش ارزان
     است و این‌طور نیازی به تایمرِ دوم نیست. */
  const dEl = document.getElementById("topbarDate");
  if(dEl){
    try{
      dEl.textContent = new Intl.DateTimeFormat("fa-IR-u-ca-persian",
        { weekday:"short", day:"numeric", month:"long" }).format(now);
    }catch(e){ dEl.textContent = ""; }
  }
  const heroEl = document.getElementById("dashHeroClock");
  if(heroEl) heroEl.textContent = txt;
}
setInterval(updateLiveClocks, 1000);

/* کارت‌های بالای داشبورد.

   تا دیروز شش کارت بودند با شش رنگِ مختلف — آبی، سبز، فیروزه‌ای،
   کهربایی، قرمز، بنفش — و رنگ هیچ معنایی نمی‌داد، فقط تزیین بود.
   وقتی همه‌چیز رنگی است، چشم نمی‌داند اول کجا را ببیند.

   حالا رنگ فقط دو جا می‌آید و هر دو جا معنی دارد: سبز یعنی «انجام
   شد»، و قرمز یعنی «این‌ها معطل‌اند» — که اگر صفر باشد، خودش سبزِ
   آسوده می‌شود. بقیه خاکستریِ خنثی‌اند، چون شمارش‌اند نه وضعیت.

   و کارتِ «درصد پیشرفت» برداشته شد: همان عدد، با نوار و با جملهٔ
   «عقب از برنامه»، دو وجب بالاتر در سربرگِ داشبورد هست. عددی که دو
   بار در یک صفحه بیاید، بارِ دوم چیزی اضافه نمی‌کند. */
function renderCards(){
  const s = computeStats();
  const wrap = document.getElementById("statCards");
  const left = Math.max(0, s.total - s.done);
  /* ماهِ خالی: «انجام شده ۰» را سبز نشان دادن و زیرش نوشتن «چیزی معطل
     نمانده»، دلداریِ توخالی است — چیزی نمانده چون چیزی نیامده. وقتی
     هنوز کاری ثبت نشده، رنگ برداشته می‌شود و آن جمله‌ها هم. */
  const bare = !s.total;
  const tone = c => bare ? 'plain' : c;
  wrap.innerHTML = `
    <div class="stat plain"><div class="lbl">${navIcon('i-check')} کل وظایف ماه</div>
      <div class="val">${bare ? '<span class="fr-dash">—</span>' : fa(s.total)}</div>
      ${bare ? '<div class="sub fr-sub">هنوز کاری ثبت نشده <span class="fr-dot">·</span> ' +
               '<button type="button" class="fr-go" data-goview="checklist">افزودن</button></div>' : ''}</div>
    <div class="stat ${tone('green')}"><div class="lbl">${navIcon('i-done')} انجام شده</div>
      <div class="val">${fa(s.done)}</div>
      <div class="sub">${s.total ? 'از ' + fa(s.total) : ''}</div></div>
    <div class="stat plain"><div class="lbl">${navIcon('i-restore')} در حال انجام</div>
      <div class="val">${fa(s.doing)}</div></div>
    <div class="stat plain"><div class="lbl">${navIcon('i-clock')} انجام نشده</div>
      <div class="val">${fa(s.todo)}</div>
      <div class="sub">${bare ? '' : (left ? fa(left) + ' کار تا پایانِ ماه' : 'چیزی نمانده')}</div></div>
    <div class="stat ${s.critical ? 'red' : tone('green')}"><div class="lbl">${navIcon('i-flag')} اولویت بالا (باز)</div>
      <div class="val">${fa(s.critical)}</div>
      <div class="sub">${bare ? '' : (s.critical ? 'اول این‌ها' : 'چیزی معطل نمانده')}</div></div>
  `;

  /* پنج صفرِ پشتِ هم چیزی نمی‌گوید جز این‌که هنوز کاری ننوشته‌ای. پس
     وقتی ماه خالی است، بالای کارت‌ها نوارِ شروع می‌آید و می‌گوید از
     کجا. با اولین کار خودش می‌رود. */
  try {
    if (window.FIRSTRUN) {
      if (!s.total) FIRSTRUN.strip("firstRun", "از کجا شروع کنیم؟",
        "این ماه هنوز کاری ندارد. با یکی از این‌ها شروع کنید؛ این نوار با اولین کار خودش می‌رود.", [
        { view: "checklist", icon: "i-check", title: "چک‌لیستِ ماه را پر کنید",
          note: "کارهایی که این ماه باید انجام شوند" },
        { view: "daily", icon: "i-daily", title: "برنامهٔ روزانه",
          note: "کارِ هر روز، با مسئول و ساعت" },
        { view: "servers", icon: "i-server", title: "سرورها و بکاپ",
          note: "تا وضعیتشان روی داشبورد بیاید" }
      ]);
      else FIRSTRUN.hide("firstRun");
    }
  } catch (e) { }
}

/* آیکنِ برداری از همان اسپرایتِ نوارِ کنار — تا کارت‌ها و نوار یک
   زبان داشته باشند و شکلکِ سیستمی در کار نباشد. */
/* «۰٪ موفقیت» را سبز نشان دادن، دروغِ رنگی است. وقتی هنوز سروری
   ثبت نشده هم قرمز بی‌جاست — چیزی خراب نشده، چیزی هنوز نیامده. */
function dailyRateTone(pct, servers){
  if(!servers) return 'plain';
  if(pct >= 90) return 'green';
  if(pct < 70) return 'red';
  return 'plain';
}

function navIcon(id){
  return '<svg class="st-ic ic-' + id.slice(2) + '" aria-hidden="true">' +
           '<use href="#' + id + '"></use></svg>';
}

function renderDeadlines(){
  const body = document.getElementById("deadlinesBody");
  /* عقب‌افتاده‌ها اول، بعد بقیه به ترتیبِ روز: جدولی که «مهلت‌های
     نزدیک» نام دارد باید از آن‌چه گذشته شروع کند، نه از روزِ یک. */
  const rows = [...state.tasks]
    .map((t,i)=>({...t, idx:i}))
    .sort((a,b)=>{
      const oa = odDays(a), ob = odDays(b);
      if(oa !== ob) return ob - oa;
      return (a.deadline||0)-(b.deadline||0);
    })
    .slice(0,10);
  body.innerHTML = rows.map(t=>`
    <tr>
      <td style="text-align:right;">${escapeHtml(t.task)}</td>
      <td>${escapeHtml(t.category)}</td>
      <td${odDays(t) ? ' class="od-cell"' : ''}>${t.deadline!==""&&t.deadline!=null ? fa(t.deadline) : ""}${
        odDays(t) ? '<small>' + escapeHtml(odTitle(odDays(t))) + '</small>' : ''}</td>
      <td><span class="badge ${statusBadgeClass(t.status)}">${t.status}</span></td>
      <td class="${priorityClass(t.priority)}">${t.priority}</td>
    </tr>
  `).join("");
}

/* ---------------- Reminders / notifications ---------------- */
const NOTIFIED_KEY = "it-manager-notified-keys-v1";
let notifiedKeysCache = null;
function loadNotifiedKeys(){
  if(notifiedKeysCache) return notifiedKeysCache;
  try{
    const raw = localStorage.getItem(NOTIFIED_KEY);
    notifiedKeysCache = raw ? new Set(JSON.parse(raw)) : new Set();
  }catch(e){ notifiedKeysCache = new Set(); }
  return notifiedKeysCache;
}
function markNotified(key){
  const set = loadNotifiedKeys();
  set.add(key);
  try{ localStorage.setItem(NOTIFIED_KEY, JSON.stringify([...set])); }catch(e){}
}
function alreadyNotified(key){ return loadNotifiedKeys().has(key); }

function requestNotifyPermission(){
  try{
    if(typeof Notification !== "undefined" && Notification.permission === "default"){
      Notification.requestPermission();
    }
  }catch(e){ /* Notification API not available — banner-only fallback */ }
}
/* اعلانِ خودِ سیستم. روی اندروید «new Notification(...)» اجازه ندارد و
   همان‌جا خطا می‌دهد (Illegal constructor): اعلان باید از راهِ
   سرویس‌ورکر برود. حالا که کارتابل سرویس‌ورکر دارد، اول همان راه
   امتحان می‌شود و رویِ دسکتاپ همان راهِ قبلی می‌ماند. */
function fireBrowserNotification(title, body){
  try{
    if(typeof Notification === "undefined" || Notification.permission !== "granted") return;
    const opt = { body, icon:"/app-icon-192.2.png", badge:"/app-icon-192.2.png",
                  lang:"fa", dir:"rtl", tag:"kartabl-reminder" };
    const plain = ()=>{ try{ new Notification(title, opt); }catch(e){} };
    /* «controller» و نه فقط «serviceWorker»: جایی که سرویس‌ورکری ثبت
       نشده (نسخهٔ پشتیبانِ آفلاین، یا http غیرِ localhost)، «ready»
       هیچ‌وقت جواب نمی‌دهد و اعلان بی‌صدا گم می‌شد. */
    if(navigator.serviceWorker && navigator.serviceWorker.controller){
      navigator.serviceWorker.ready.then(reg=>{
        if(reg && reg.showNotification) reg.showNotification(title, opt);
        else plain();
      }).catch(plain);
      return;
    }
    plain();
  }catch(e){ /* ignore */ }
}

/* ---------------- Reminder sound (Web Audio, no external file needed) ---------------- */
let sharedAudioCtx = null;
function getAudioCtx(){
  try{
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if(!AudioCtx) return null;
    if(!sharedAudioCtx) sharedAudioCtx = new AudioCtx();
    if(sharedAudioCtx.state === "suspended") sharedAudioCtx.resume();
    return sharedAudioCtx;
  }catch(e){ return null; }
}
// اولین کلیک/لمس کاربر روی صفحه، پخش صدا را در مرورگرهایی که پخش خودکار صدا را محدود می‌کنند فعال می‌کند
["click","touchstart","keydown"].forEach(evt=>{
  document.addEventListener(evt, ()=>{ getAudioCtx(); }, { once:true });
});
function playReminderSound(){
  const ctx = getAudioCtx();
  if(!ctx) return;
  try{
    const now = ctx.currentTime;
    [880, 1320].forEach((freq, i)=>{
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = "sine";
      osc.frequency.value = freq;
      const start = now + i*0.15;
      gain.gain.setValueAtTime(0.0001, start);
      gain.gain.exponentialRampToValueAtTime(0.30, start+0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, start+0.55);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(start);
      osc.stop(start+0.6);
    });
  }catch(e){ /* ignore */ }
}

function getTodayJalaliParts(){
  const str = getTodayJalaliStr();
  const p = str.split("/");
  const monthNames = ["فروردین","اردیبهشت","خرداد","تیر","مرداد","شهریور","مهر","آبان","آذر","دی","بهمن","اسفند"];
  return { year: p[0]||"", monthNum: p[1]?parseInt(p[1],10):0, day: p[2]?parseInt(p[2],10):0, monthName: p[1] ? monthNames[parseInt(p[1],10)-1] : "" };
}

function computeChecklistReminders(){
  const today = getTodayJalaliParts();
  const isCurrentRealMonth = state.meta && String(state.meta.month||"").trim()===today.monthName
    && String(state.meta.year||"").trim()===String(today.year).trim();
  if(!isCurrentRealMonth) return [];
  const out = [];
  /* دو روز مانده و یک روز مانده — نه فقط یکی. یک خبر برای کاری که
     دو روز دیگر است یعنی اگر همان یک بار را ندیدی، دیگر خبری نیست.
     همین قاعده در یادآورِ گوشی هم هست (پارهٔ remind)، پس صفحه و
     اعلان یک چیز می‌گویند. */
  state.tasks.forEach((t,idx)=>{
    if(t.status === "انجام شد") return;
    const deadline = parseInt(t.deadline);
    if(!Number.isFinite(deadline)) return;
    const diff = deadline - today.day;
    if(diff >= 1 && diff <= 2){
      /* فاصله در کلید هست: اگر یادآورِ «۲ روز» را بستی، یادآورِ
         «فردا» باز هم می‌آید — خبرِ تازه‌ای است، نه همان. */
      const key = "chk|"+(state.currentMonthKey||"")+"|"+idx+"|"+deadline+"|"+diff;
      out.push({ key, kind:"checklist", overdue:false,
        text: (diff === 1 ? "فردا" : fa(String(diff)) + " روز دیگر") +
              ` مهلت وظیفه‌ی «${t.task}» (${t.category}) فرا می‌رسد.` });
    }
  });
  return out;
}

function computeDailyImportantReminders(){
  const out = [];
  const now = new Date();
  state.days.forEach((d,idx)=>{
    if(!d.important || !d.reminderAt) return;
    const t = new Date(d.reminderAt);
    if(isNaN(t.getTime())) return;
    const key = "day|"+(state.currentMonthKey||"")+"|"+idx+"|"+d.reminderAt;
    const label = d.main ? d.main : ("روز "+(d.day!=null?fa(d.day):""));
    if(t.getTime() <= now.getTime()){
      out.push({ key, kind:"daily", overdue:true, idx,
        text: `یادآوری موعد رسیده برای «${escapeHtml(label)}» (${formatReminderAtFa(d.reminderAt)})` });
    } else if(t.getTime() - now.getTime() <= 24*3600*1000){
      out.push({ key: key+"|upcoming", kind:"daily", overdue:false, idx,
        text: `یادآوری نزدیک برای «${escapeHtml(label)}» — ${formatReminderAtFa(d.reminderAt)}` });
    }
  });
  return out;
}

let dismissedReminderKeys = new Set();
function renderRemindersBanner(){
  const el = document.getElementById("remindersBanner");
  if(!el) return;
  const items = [...computeChecklistReminders(), ...computeDailyImportantReminders()]
    .filter(r=> !dismissedReminderKeys.has(r.key));
  if(items.length === 0){ el.innerHTML = ""; return; }
  el.innerHTML = items.map(r=>`
    <div class="reminder-item ${r.overdue?'overdue':''}">
      <span class="ric">${r.overdue?`<svg class="st-ic ic-bell" aria-hidden="true"><use href="#i-bell"></use></svg>`:`<svg class="st-ic ic-clock" aria-hidden="true"><use href="#i-clock"></use></svg>`}</span>
      <span class="rtxt">${r.text}</span>
      <button type="button" class="rdismiss" data-dismiss-key="${escapeHtml(r.key)}" title="بستن">✕</button>
    </div>
  `).join("");
  el.querySelectorAll("[data-dismiss-key]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      dismissedReminderKeys.add(btn.getAttribute("data-dismiss-key"));
      renderRemindersBanner();
    });
  });
}

function checkAndFireReminders(){
  if(!state) return;
  const chk = computeChecklistReminders();
  chk.forEach(r=>{
    if(!alreadyNotified(r.key)){
      fireBrowserNotification("🕒 مهلت نزدیک", r.text);
      enqueueReminderModal("مهلت نزدیک است", r.text, "i-clock");
      markNotified(r.key);
    }
  });
  const daily = computeDailyImportantReminders().filter(r=>r.overdue);
  daily.forEach(r=>{
    if(!alreadyNotified(r.key)){
      fireBrowserNotification("⭐ یادآوری برنامهٔ روزانه", r.text);
      enqueueReminderModal("یادآوری برنامهٔ روزانه", r.text, "i-flag");
      markNotified(r.key);
      if(state.days[r.idx]) state.days[r.idx].reminderFired = true;
    }
  });
  if(daily.length){ scheduleSave(); }
  renderRemindersBanner();
}

function escapeHtml(s){
  return (s||"").toString().replace(/[&<>"']/g, m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[m]));
}

function destroyChart(key){ if(charts[key]){ charts[key].destroy(); delete charts[key]; } }

function chartsReady(){ return typeof Chart !== "undefined"; }

function placeholderBox(id, text, dashed){
  const el = document.getElementById(id);
  if(el && el.tagName === "CANVAS"){
    const p = document.createElement("div");
    p.id = id;
    p.style.cssText = "padding:36px 10px; text-align:center; color:var(--ink-faint); font-size:12.5px; border-radius:8px;" + (dashed ? " border:1px dashed var(--line);" : "");
    p.textContent = text;
    el.replaceWith(p);
  }
}
function noteNoCharts(ids){
  ids.forEach(id=> placeholderBox(id, "⚠️ نمودار در دسترس نیست (اتصال اینترنت لازم است). بقیه‌ی برنامه بدون اینترنت هم کار می‌کند.", true));
}
function noteLoadingCharts(ids){
  ids.forEach(id=> placeholderBox(id, "در حال بارگذاری نمودار...", false));
}
function restoreCanvas(id, heightAttr){
  const el = document.getElementById(id);
  if(el && el.tagName !== "CANVAS"){
    const c = document.createElement("canvas");
    c.id = id;
    if(heightAttr) c.setAttribute("height", heightAttr);
    el.replaceWith(c);
  }
}
{{PART:charttone}}
function renderCharts(){
  const s = computeStats();
  const d = computeDailyStats();
  renderCompanyLastVisits();
  const ids = ["chartStatus","chartMvpnStage","chartDaily","chartTopCompanies","chartRemoteStatus","chartVisitType","chartBackupSuccessRate"];

  /* پنهان‌کردنِ نمودارهای خاموش پیش از هر چیزِ دیگر: به Chart.js کاری
     ندارد، پس اگر کتابخانه هم نیامد باز هم درست است. */
  try{ applyBuiltinCharts(); }catch(e){ console.error('[چیدنِ نمودارها]', e); }
  try{ renderOverdueBar(); }catch(e){ console.error('[نوارِ عقب‌افتاده]', e); }

  if(!chartsReady()){
    noteLoadingCharts(ids);
    chartLibPromise.then(ok=>{
      if(ok){ ids.forEach(id=>restoreCanvas(id)); renderCharts(); }
      else noteNoCharts(ids);
    });
    return;
  }

  try{
    destroyChart("status");
    charts.status = new Chart(document.getElementById("chartStatus"), {
      type:"doughnut",
      data:{ labels:["انجام شده","در حال انجام","انجام نشده"],
        datasets:[{
          data:[s.done, s.doing, s.todo],
          backgroundColor:[chartTone().done, chartTone().doing, chartTone().todo],
          hoverBackgroundColor:chartHover([chartTone().done, chartTone().doing, chartTone().todo]),
          borderColor:chartTone().surface, borderWidth:2,
          hoverOffset:12, hoverBorderWidth:3
        }] },
      options:{
        layout:{ padding:14 }, cutout:"58%",
        plugins:{
          legend:{ position:"bottom", labels:{ font:{ family:"Vazirmatn, Tahoma, Arial, sans-serif" } } },
          tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, titleFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{ label:(ctx)=> " "+ctx.label+": "+fa(ctx.parsed) } }
        },
        animation:{ animateScale:true },
        onHover: chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          const displayLabels = ["انجام شده","در حال انجام","انجام نشده"];
          const statusValues = ["انجام شد","در حال انجام","انجام نشده"];
          const idx = elements[0].index;
          const items = state.tasks.filter(t=>t.status===statusValues[idx]);
          openChartModal("وظایف ماه — "+displayLabels[idx], "📋", items, renderTaskModalItem);
        }
      }
    });

    destroyChart("mvpnStage");
    if(document.getElementById("chartMvpnStage")) (function(){
      const mvpnLines = (mvpnData && mvpnData.lines) || [];
      const activeCount = mvpnLines.filter(l=>String(l.stage||"").includes("فعال شده")).length;
      const removeCount = mvpnLines.filter(l=>String(l.stage||"").includes("حذف")).length;
      const otherCount = mvpnLines.length - activeCount - removeCount;
      charts.mvpnStage = new Chart(document.getElementById("chartMvpnStage"), {
        type:"doughnut",
        data:{ labels:["فعال","در حال حذف","سایر"],
          datasets:[{
            data:[activeCount, removeCount, otherCount],
            backgroundColor:[chartTone().done, chartTone().bad, chartTone().todo],
            hoverBackgroundColor:chartHover([chartTone().done, chartTone().bad, chartTone().todo]),
            borderColor:chartTone().surface, borderWidth:2,
            hoverOffset:12, hoverBorderWidth:3
          }] },
        options:{
          layout:{ padding:14 }, cutout:"58%",
          plugins:{
            legend:{ position:"bottom", labels:{ font:{ family:"Vazirmatn, Tahoma, Arial, sans-serif" } } },
            tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, titleFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{ label:(ctx)=> " "+ctx.label+": "+fa(ctx.parsed)+" خط" } }
          },
          animation:{ animateScale:true },
          onHover: chartHoverCursor,
          onClick:(evt, elements)=>{
            if(!elements.length) return;
            const idx = elements[0].index;
            let items;
            if(idx===0) items = mvpnLines.filter(l=>String(l.stage||"").includes("فعال شده"));
            else if(idx===1) items = mvpnLines.filter(l=>String(l.stage||"").includes("حذف"));
            else items = mvpnLines.filter(l=>!String(l.stage||"").includes("فعال شده") && !String(l.stage||"").includes("حذف"));
            openChartModal("خطوط MVPN — "+["فعال","در حال حذف","سایر"][idx], "📱", items, renderMvpnModalItem);
          }
        }
      });
    })();

    destroyChart("topCompanies");
    if(document.getElementById("chartTopCompanies")) (function(){
      const names = companiesData ? Object.keys(companiesData.companies) : [];
      const counts = names.map(n=> (companiesData.companies[n]||[]).length);
      const paired = names.map((n,i)=>({name:n, count:counts[i]})).sort((a,b)=> b.count-a.count).slice(0,8);
      charts.topCompanies = new Chart(document.getElementById("chartTopCompanies"), {
        type:"bar",
        data:{ labels:paired.map(p=>p.name), datasets:[{ data:paired.map(p=>p.count), backgroundColor:chartTone().cat[0], hoverBackgroundColor:chartHover([chartTone().cat[0]])[0], borderRadius:4 }] },
        options:{
          indexAxis:"y",
          plugins:{ legend:{display:false}, tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{ label:(ctx)=> " "+fa(ctx.parsed.x)+" بازدید" } } },
          scales:{ x:{ ticks:{ precision:0, callback:v=>fa(v) } }, y:{ ticks:{ font:{ family:"Vazirmatn, Tahoma, Arial, sans-serif", size:11 } } } },
          onHover: chartHoverCursor,
          onClick:(evt, elements)=>{
            if(!elements.length) return;
            const name = paired[elements[0].index].name;
            const items = (companiesData.companies[name]||[]).slice().reverse();
            openChartModal("بازدیدهای "+name, "🏢", items, renderVisitModalItem);
          }
        }
      });
    })();

    destroyChart("remoteStatus");
    if(document.getElementById("chartRemoteStatus")) (function(){
      const roster = (remoteBackupData && remoteBackupData.roster) || [];
      const totalDays = state.remoteCheckDates.length || 1;
      const paired = roster.map(m=>{
        const checks = state.remoteChecks[m.server] || {};
        const count = Object.values(checks).filter(Boolean).length;
        return { server: m.server, count, pct: totalDays ? Math.round((count/totalDays)*100) : 0 };
      });
      charts.remoteStatus = new Chart(document.getElementById("chartRemoteStatus"), {
        type:"bar",
        data:{ labels:paired.map(p=>p.server), datasets:[{ data:paired.map(p=>p.pct), backgroundColor:chartTone().cat[0], hoverBackgroundColor:chartHover([chartTone().cat[0]])[0], borderRadius:4 }] },
        options:{
          indexAxis:"y",
          plugins:{ legend:{display:false}, tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{ label:(ctx)=> " "+fa(ctx.parsed.x)+"٪ بررسی‌شده" } } },
          scales:{ x:{ min:0, max:100, ticks:{ callback:v=>fa(v)+"٪" } }, y:{ ticks:{ font:{ family:"Vazirmatn, Tahoma, Arial, sans-serif", size:11 } } } },
          onHover: chartHoverCursor,
          onClick:(evt, elements)=>{
            if(!elements.length) return;
            const p = paired[elements[0].index];
            openChartModal("چک‌لیست ریموت", "📡", [p], renderRemoteStatusModalItem);
          }
        }
      });
    })();

    destroyChart("visitType");
    if(document.getElementById("chartVisitType")) (function(){
      const allVisits = [];
      const names = companiesData ? Object.keys(companiesData.companies) : [];
      names.forEach(n=> (companiesData.companies[n]||[]).forEach(v=> allVisits.push(Object.assign({company:n}, v))));
      const counts = TYPE_OPTIONS.map(t=> allVisits.filter(v=>v.type===t).length);
      charts.visitType = new Chart(document.getElementById("chartVisitType"), {
        type:"doughnut",
        data:{ labels:TYPE_OPTIONS.map(t=>TYPE_LABELS_FA[t]||t),
          datasets:[{
            data:counts,
            backgroundColor:chartTone().cat.slice(0,3),
            hoverBackgroundColor:chartHover(chartTone().cat.slice(0,3)),
            borderColor:chartTone().surface, borderWidth:2, hoverOffset:12, hoverBorderWidth:3
          }] },
        options:{
          layout:{ padding:14 }, cutout:"58%",
          plugins:{
            legend:{ position:"bottom", labels:{ font:{ family:"Vazirmatn, Tahoma, Arial, sans-serif" } } },
            tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, titleFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{ label:(ctx)=> " "+ctx.label+": "+fa(ctx.parsed)+" بازدید" } }
          },
          animation:{ animateScale:true },
          onHover: chartHoverCursor,
          onClick:(evt, elements)=>{
            if(!elements.length) return;
            const type = TYPE_OPTIONS[elements[0].index];
            const items = allVisits.filter(v=>v.type===type).slice().reverse();
            openChartModal("بازدیدهای "+(TYPE_LABELS_FA[type]||type), "🔧", items, renderVisitModalItemWithCompany);
          }
        }
      });
    })();

    destroyChart("backupSuccessRate");
    if(document.getElementById("chartBackupSuccessRate")) (function(){
      const merged = {};
      Object.keys(dailyLog).forEach(group=>{
        (dailyLog[group]||[]).forEach(e=>{
          const key = e.year+"-"+e.month+"-"+e.day;
          if(!merged[key]) merged[key] = { year:e.year, month:e.month, day:e.day, done:false };
          if(e.done) merged[key].done = true;
        });
      });
      const all = Object.values(merged);
      const successCount = all.filter(e=>e.done).length;
      const failCount = all.length - successCount;
      const pct = all.length ? Math.round((successCount/all.length)*100) : 0;
      charts.backupSuccessRate = new Chart(document.getElementById("chartBackupSuccessRate"), {
        type:"doughnut",
        data:{ labels:["موفق","ناموفق / بدون ثبت"],
          datasets:[{
            data:[successCount, failCount],
            backgroundColor:[chartTone().done, chartTone().bad],
            hoverBackgroundColor:chartHover([chartTone().done, chartTone().bad]),
            borderColor:chartTone().surface, borderWidth:2, hoverOffset:12, hoverBorderWidth:3
          }] },
        options:{
          layout:{ padding:14 }, cutout:"62%",
          plugins:{
            legend:{ position:"bottom", labels:{ font:{ family:"Vazirmatn, Tahoma, Arial, sans-serif" } } },
            tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, titleFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{ label:(ctx)=> " "+ctx.label+": "+fa(ctx.parsed)+" روز" } }
          },
          animation:{ animateScale:true },
          onHover: chartHoverCursor,
          onClick:(evt, elements)=>{
            if(!elements.length) return;
            const isSuccess = elements[0].index===0;
            const items = all.filter(e=> e.done===isSuccess)
              .sort((a,b)=> (b.year*10000+b.month*100+b.day)-(a.year*10000+a.month*100+a.day))
              .slice(0,40);
            openChartModal("روزهای "+(isSuccess?"موفق":"ناموفق/بدون ثبت")+" — "+fa(pct)+"٪ کل موفقیت", "✅", items, renderBackupDayModalItem);
          }
        }
      });
    })();

    destroyChart("daily");
    charts.daily = new Chart(document.getElementById("chartDaily"), {
      type:"doughnut",
      data:{ labels:["انجام شده","در حال انجام","انجام نشده","بدون وضعیت"],
        datasets:[{
          data:[d.doneDays, d.doingDays, d.todoDays, d.emptyDays],
          backgroundColor:[chartTone().done, chartTone().doing, chartTone().todo, chartTone().none],
          hoverBackgroundColor:chartHover([chartTone().done, chartTone().doing, chartTone().todo, chartTone().none]),
          borderColor:chartTone().surface, borderWidth:2,
          hoverOffset:12, hoverBorderWidth:3
        }] },
      options:{
        layout:{ padding:14 }, cutout:"58%",
        plugins:{
          legend:{ position:"bottom", labels:{ font:{ family:"Vazirmatn, Tahoma, Arial, sans-serif" } } },
          tooltip:{ bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, titleFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{ label:(ctx)=> " "+ctx.label+": "+fa(ctx.parsed)+" روز" } }
        },
        animation:{ animateScale:true },
        onHover: chartHoverCursor,
        onClick:(evt, elements)=>{
          if(!elements.length) return;
          const displayLabels = ["انجام شده","در حال انجام","انجام نشده","بدون وضعیت"];
          const statusValues = ["انجام شد","در حال انجام","انجام نشده",""];
          const idx = elements[0].index;
          const items = idx===3 ? state.days.filter(dd=>!dd.status) : state.days.filter(dd=>dd.status===statusValues[idx]);
          openChartModal("وضعیت برنامه روزانه — "+displayLabels[idx], "🗓️", items, renderDayModalItem);
        }
      }
    });
  }catch(e){
    noteNoCharts(ids);
  }

  try{ renderCustomCharts(); }catch(e){ console.error('[نمودارهای دلخواه]', e); }
}

function renderChecklist(){
  const body = document.getElementById("checklistBody");
  body.innerHTML = state.tasks.map((t,i)=>`
    <tr data-idx="${i}" class="${odDays(t) ? 'od-row' : ''}">
      <td>${fa(i+1)}</td>
      <td class="col-hide-s">
        <select data-field="category" aria-label="دسته‌بندی">${categoryOptions(t.category)}</select>
      </td>
      <td class="editable-text"><input type="text" data-field="task" aria-label="وظیفه" title="${escapeHtml(t.task)}" value="${escapeHtml(t.task)}"></td>
      <td class="editable-text col-hide-s"><input type="text" data-field="owner" aria-label="مسئول" title="${escapeHtml(t.owner)}" value="${escapeHtml(t.owner)}"></td>
      <td data-nocp>
        <button type="button" class="date-box keep-print${t.deadline ? '' : ' empty'}${odDays(t) ? ' od' : ''}" data-idx="${i}"
                title="${odDays(t) ? escapeHtml(odTitle(odDays(t))) : 'انتخاب روزِ مهلت'}">
          <span class="cal-ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></span>
          <span class="dv">${t.deadline ? fa(t.deadline)+' ام' : 'بی‌مهلت'}</span>
        </button>
      </td>
      <td>
        <select data-field="status" class="st-select" aria-label="وضعیت" data-st="${escapeHtml(t.status||'')}">
          ${t.status ? "" : '<option value="" selected>—</option>'}
          ${STATUS.map(s=>`<option value="${s}" ${t.status===s?"selected":""}>${s}</option>`).join("")}
        </select>
      </td>
      <td class="col-hide-s">
        <!-- خانهٔ خالی گزینهٔ خالی می‌خواهد: اگر ردیفی اولویت نداشته
             باشد و گزینهٔ خالی نباشد، مرورگر اولین گزینه («بالا») را
             نشان می‌دهد در حالی که در داده چیزی نیست — یعنی صفحه
             چیزی می‌گوید که راست نیست. چیپِ رنگی هم خنثی می‌ماند و
             همین ناهماهنگی لوش داد. -->
        <select data-field="priority" class="pr-select" aria-label="اولویت"
                data-pr="${escapeHtml(t.priority||'')}">
          ${t.priority ? "" : '<option value="" selected>—</option>'}
          ${PRIORITY.map(p=>`<option value="${p}" ${t.priority===p?"selected":""}>${p}</option>`).join("")}
        </select>
      </td>
      <td class="editable-text col-hide-s"><input type="text" data-field="note" aria-label="توضیحات" value="${escapeHtml(t.note)}"></td>
      <td class="clip-cell col-hide-s" data-kind="task" data-i="${i}" data-nocp>
        <button type="button" class="clip-btn" title="افزودن پیوست"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></button>
      </td>
      <td class="rep-cell col-hide-s" data-nocp>
        <select class="rep-box" data-rep="${i}" title="${repeatLabel(t)}">
          ${REPEATS.map(r=>`<option value="${r[0]}" ${repeatEvery(t)===r[0]?"selected":""}>${r[1]}</option>`).join("")}
        </select>
      </td>
      <td><button class="btn-del" data-del="${i}" title="حذف">✕</button></td>
    </tr>
  `).join("") || `<tr class="tbl-empty"><td colspan="11">
         <span class="te-ic"><svg class="st-ic ic-done" aria-hidden="true"><use href="#i-done"></use></svg></span>
         <div class="te-h">هنوز کاری در چک‌لیست نیست</div>
         <div class="te-p">چک‌لیستِ ماهانه کارهای تکرارشونده‌ی شغلتان است.<br>
           با <b>«افزودن وظیفه»</b> پایینِ جدول یکی بسازید، یا با
           <b>«بازنشانی چک‌لیست»</b> فهرستِ آمادهٔ شغلتان را برگردانید.</div>
       </td></tr>`;

  body.querySelectorAll("[data-field]").forEach(el=>{
    el.addEventListener("change", onTaskFieldChange);
    if(el.tagName==="INPUT" && !el.readOnly) el.addEventListener("input", onTaskFieldChange);
  });
  body.querySelectorAll(".date-box").forEach(box=>{
    box.addEventListener("click", ()=>{
      const idx = parseInt(box.getAttribute("data-idx"));
      openDayPicker(box, state.tasks[idx].deadline, day=>{
        state.tasks[idx].deadline = day;
        renderChecklist(); renderCards(); renderDeadlines(); renderCharts();
        renderDashHero(); scheduleSave();
      });
    });
  });
  /* تیکِ تکرار: بی‌رسمِ دوبارهٔ جدول. رسمِ دوباره یعنی پرشِ فهرست —
     همان چیزی که یک بار گرفته شد و درست شد. */
  body.querySelectorAll(".rep-box").forEach(cb=>{
    cb.addEventListener("change", ()=>{
      const i = parseInt(cb.getAttribute("data-rep"));
      const ev = parseInt(cb.value, 10) || 0;
      const t = state.tasks[i];
      t.every = ev;
      t.repeat = ev > 0;                 /* دادهٔ قدیمی را هم هم‌خوان نگه می‌دارد */
      if(!t.rid) t.rid = "t-" + Math.random().toString(36).slice(2, 10);
      /* شمارشِ دوره از همین ماه شروع می‌شود، نه از ماهِ ناپیدا */
      if(!t.since) t.since = state.currentMonthKey || "";
      cb.title = repeatLabel(t);
      scheduleSave();
    });
  });
  /* تنها جدولی بود که بی‌پرسش حذف می‌کرد: یک کلیکِ ناخواسته و ردیف
     رفته بود، بی‌راهِ برگشت. بقیهٔ جدول‌های همین صفحه می‌پرسند. */
  body.querySelectorAll("[data-del]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const idx = parseInt(btn.getAttribute("data-del"));
      const name = ((state.tasks[idx]||{}).task || "").trim();
      delRow(state.tasks, idx, name ? `وظیفهٔ «${name}»` : "وظیفه",
        ()=>{ renderAll(); scheduleSave(); });
    });
  });
}

{{PART:daypick}}

function onTaskFieldChange(e){
  const tr = e.target.closest("tr");
  const idx = parseInt(tr.getAttribute("data-idx"));
  const field = e.target.getAttribute("data-field");
  let val = e.target.value;
  if(field==="deadline") val = val === "" ? "" : parseInt(val);
  state.tasks[idx][field] = val;
  /* نوارِ «کجای ماهی» هم از همین آمار می‌آید، پس هرجا کاشی‌ها
     تازه می‌شوند این هم باید تازه شود — وگرنه عددِ قابِ بالا با
     عددِ کاشیِ زیرش نمی‌خواند و همان بی‌اعتمادی را می‌سازد.
     (ساعتِ زندهٔ داخلِ قاب خودش دوباره راه می‌افتد.) */
  renderCards(); renderDeadlines(); renderCharts(); renderDashHero(); renderRemindersBanner();
  scheduleSave();
}

let dailyStatusFilters = { status: [], company: [], createdDate: [] };
/* تقویمِ روزها (پارهٔ daycal) با همین فیلتر کار می‌کند: زدنِ یک روز
   در تقویم، همان تاریخ را در همین پالایه تیک می‌زند. یک حالت، دو
   راهِ تنظیم — وگرنه دو فیلترِ جدا روی یک ستون گیج‌کننده می‌شد. */
window.DAY_DATE = { get: ()=> dailyStatusFilters.createdDate || [],
                    set: v => { dailyStatusFilters.createdDate = v; } };

function renderDaily(){
  const body = document.getElementById("dailyBody");
  const statusFilter = dailyStatusFilters.status || [];
  const companyFilter = dailyStatusFilters.company || [];
  /* پالایهٔ تاریخ: مقدارش با رقمِ فارسی نگه داشته می‌شود، چون همان
     چیزی است که در ستون دیده می‌شود و در فهرستِ پالایه هم همان. */
  const dateFilter = dailyStatusFilters.createdDate || [];
  const rowsToShow = (state.days
    .map((d,i)=>({...d, idx:i}))
    .filter(d=> dateFilter.length===0 || dateFilter.includes(fa(d.createdDate||"")))
    .filter(d=> statusFilter.length===0 || statusFilter.includes(d.status))
    .filter(d=> companyFilter.length===0 || companyFilter.includes(d.company||"")));
  /* فهرستِ تاریخ‌ها، مرتب و بی‌تکرار */
  const msfDateEl = document.getElementById("msfDailyDate");
  if(msfDateEl) renderMultiFilter(msfDateEl,
    [...new Set(state.days.map(d=> d.createdDate).filter(Boolean))].sort().map(v=> fa(v)),
    dailyStatusFilters, "createdDate", renderDaily);
  const msfEl = document.getElementById("msfDailyStatus");
  if(msfEl) renderMultiFilter(msfEl, STATUS, dailyStatusFilters, "status", renderDaily);
  const msfCompanyEl = document.getElementById("msfDailyCompany");
  if(msfCompanyEl) renderMultiFilter(msfCompanyEl, state.days.map(d=>d.company).filter(Boolean), dailyStatusFilters, "company", renderDaily);
  /* امروز کدام ردیف است، و راهنما کجا لازم است.

     تا امروز متنِ راهنمای هر سه ستون در تمامِ ردیف‌های خالی تکرار
     می‌شد — روی یک ماهِ سی‌ویک‌روزه نود بار روی یک صفحه. راهنما جایی
     لازم است که آدم می‌خواهد تویش بنویسد: ردیفِ امروز، یا اگر امروز
     ردیفی ندارد، اولین ردیفِ خالی. */
  const todayStr = getTodayJalaliStr();
  const isToday = d => String(d.createdDate||"") === todayStr;
  const emptyRow = d => !(d.main||d.meet||d.company||d.status);
  let hintIdx = rowsToShow.findIndex(d=> isToday(d) && emptyRow(d));
  if(hintIdx < 0) hintIdx = rowsToShow.findIndex(emptyRow);

  body.innerHTML = rowsToShow.map((d,displayIdx)=>`
    <tr data-idx="${d.idx}"${isToday(d)?' class="is-today"':''}>
      <td><strong>${fa(displayIdx+1)}</strong></td>
      <td class="daily-date-cell col-hide-s" title="تاریخِ ثبتِ این ردیف">${escapeHtml(fa(d.createdDate||"—"))}${isToday(d)?'<span class="today-tag">امروز</span>':''}</td>
      <td class="editable-text"><input type="text" data-field="main" aria-label="وظایف اصلی" value="${escapeHtml(d.main)}"${displayIdx===hintIdx?' placeholder="وظایف اصلی امروز"':''}></td>
      <td class="editable-text col-hide-s"><input type="text" data-field="meet" aria-label="جلسات" value="${escapeHtml(d.meet)}"${displayIdx===hintIdx?' placeholder="جلسات"':''}></td>
      <td class="editable-text col-hide-s"><input type="text" data-field="company" aria-label="نام شرکت" value="${escapeHtml(d.company||'')}"${displayIdx===hintIdx?' placeholder="نام شرکت"':''} list="dailyCompanyOptions"></td>
      <td>
        <select data-field="status" class="st-select" aria-label="وضعیت" data-st="${escapeHtml(d.status||'')}">
          <option value="" ${d.status===""?"selected":""}>—</option>
          ${STATUS.map(s=>`<option value="${s}" ${d.status===s?"selected":""}>${s}</option>`).join("")}
        </select>
      </td>
      <td class="daily-date-cell daily-done-cell col-hide-s${d.doneDate?' on':''}"
          contenteditable="true" data-field="doneDate" data-date
          data-val="${escapeHtml(fa(d.doneDate||""))}"
          title="تاریخِ انجام — برای تغییر کلیک کنید">${escapeHtml(fa(d.doneDate||""))}</td>
      <td style="text-align:center;" class="col-hide-s">
        <button type="button" class="star-btn ${d.important?'is-important':''}" data-star-idx="${d.idx}"
          title="${d.important && d.reminderAt ? 'یادآوری: '+formatReminderAtFa(d.reminderAt) : 'علامت‌گذاری به‌عنوان مهم برای یادآوری'}">${d.important?'<svg class="st-ic ic-star-on" aria-hidden="true"><use href="#i-star-on"></use></svg>':'<svg class="st-ic ic-star" aria-hidden="true"><use href="#i-star"></use></svg>'}</button>
      </td>
      <td class="clip-cell col-hide-s" data-kind="day" data-i="${d.idx}" data-nocp>
        <button type="button" class="clip-btn" title="افزودن پیوست"><svg class="st-ic ic-clip" aria-hidden="true"><use href="#i-clip"></use></svg></button>
      </td>
      <td><button class="btn-del" data-remove-day="${d.idx}" title="حذف این ردیف">✕</button></td>
    </tr>
  `).join("") || (state.days.length
    ? `<tr><td colspan="10" style="color:var(--ink-faint);">موردی با این وضعیت پیدا نشد</td></tr>`
    : `<tr class="tbl-empty"><td colspan="10">
         <span class="te-ic"><svg class="st-ic ic-cal" aria-hidden="true"><use href="#i-cal"></use></svg></span>
         <div class="te-h">برنامهٔ این ماه هنوز خالی است</div>
         <div class="te-p">هر روز یک ردیف: کارِ اصلی، جلسه، و شرکت.<br>
           با <b>«افزودن روز»</b> پایینِ همین جدول شروع کنید.</div>
       </td></tr>`);
  const companyNames = companiesData ? Object.keys(companiesData.companies) : [];
  const dl = document.getElementById("dailyCompanyOptions");
  if(dl) dl.innerHTML = companyNames.map(n=>`<option value="${escapeHtml(n)}">`).join("");
  body.querySelectorAll("[data-field]").forEach(el=>{
    el.addEventListener("change", onDayFieldChange);
    if(el.tagName==="INPUT") el.addEventListener("input", onDayFieldChange);
    /* خانهٔ تاریخِ انجام contenteditable است: change نمی‌دهد. تقویم
       پس از انتخاب، input و بعد blur می‌فرستد — دومی روی خودِ خانه
       است و بالا نمی‌آید، پس باید همین‌جا شنیده شود. */
    else if(el.isContentEditable) el.addEventListener("blur", onDayFieldChange);
  });
  body.querySelectorAll("[data-remove-day]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const idx = parseInt(btn.getAttribute("data-remove-day"));
      const nm = ((state.days[idx]||{}).main || "").trim();
      delRow(state.days, idx, nm ? `روزِ «${nm}»` : "این روز از برنامه",
        ()=>{ renderDaily(); renderCharts(); scheduleSave(); });
    });
  });
  body.querySelectorAll("[data-star-idx]").forEach(btn=>{
    btn.addEventListener("click", (e)=>{
      e.stopPropagation();
      const idx = parseInt(btn.getAttribute("data-star-idx"));
      openReminderPopup(btn, idx);
    });
  });
  /* نشانِ «این روز» بالای جدول: چه فیلتر از تقویم آمده باشد چه از
     پالایهٔ ستونِ تاریخ، همین‌جا تازه می‌شود. */
  if(window.DAYCAL) DAYCAL.refresh();
}

function addDayRow(){
  const maxDay = state.days.reduce((m,d)=> Math.max(m, parseInt(d.day)||0), 0);
  state.days.push({ day: maxDay+1, createdDate: getTodayJalaliStr(), main:"", meet:"", company:"", status:"", doneDate:"", important:false, reminderAt:"", reminderFired:false });
  renderDaily();
  scheduleSave();
{{PART:jalalicore}}
function jalaliToGregorian(jy,jm,jd){ return d2g(j2d(jy,jm,jd)); }
{{PART:jalalicore2}}

/* ---------------- Important-item reminder popup (daily plan) — تاریخ شمسی ---------------- */
let reminderPopupEl = null;
function jalaliMonthDayOptions(year, month, selectedDay){
  const n = daysInJalaliMonth(year, month);
  let out = "";
  for(let d=1; d<=n; d++) out += `<option value="${d}" ${d===selectedDay?"selected":""}>${fa(d)}</option>`;
  return out;
}
function ensureReminderPopup(){
  if(reminderPopupEl) return reminderPopupEl;
  reminderPopupEl = document.createElement("div");
  reminderPopupEl.className = "reminder-popup";
  reminderPopupEl.innerHTML = `
    <label>تاریخ و ساعت یادآوری (شمسی)</label>
    <div class="rp-dategrid">
      <select id="rpDay"></select>
      <select id="rpMonth"></select>
      <select id="rpYear"></select>
    </div>
    <div class="rp-timegrid">
      <select id="rpMinute"></select>
      <span style="align-self:center;">:</span>
      <select id="rpHour"></select>
    </div>
    <!-- ستاره تا امروز فقط یادآورِ روی صفحه و وب‌پوش را روشن می‌کرد.
         این گزینهٔ دوم همان ردیف را در خلاصهٔ صبحگاهیِ پیام‌رسان هم
         می‌آورد، همان روزی که یادآوری‌اش برای آن است. -->
    <label class="rp-send"><input type="checkbox" id="rpDigest">
      <span>در پیام‌رسان هم بفرست</span></label>
    <div class="rp-row">
      <button type="button" class="rp-save" id="reminderPopupSave">ذخیره</button>
      <button type="button" class="rp-clear" id="reminderPopupClear">پاک کردن</button>
      <button type="button" class="rp-close" id="reminderPopupClose">بستن</button>
    </div>
  `;
  document.body.appendChild(reminderPopupEl);

  const yearSel = reminderPopupEl.querySelector("#rpYear");
  const monthSel = reminderPopupEl.querySelector("#rpMonth");
  const daySel = reminderPopupEl.querySelector("#rpDay");
  const hourSel = reminderPopupEl.querySelector("#rpHour");
  const minuteSel = reminderPopupEl.querySelector("#rpMinute");

  monthSel.innerHTML = JALALI_MONTH_NAMES.map((m,i)=>`<option value="${i+1}">${m}</option>`).join("");
  for(let h=0; h<24; h++) hourSel.innerHTML += `<option value="${h}">${fa(String(h).padStart(2,"0"))}</option>`;
  for(let m=0; m<60; m++) minuteSel.innerHTML += `<option value="${m}">${fa(String(m).padStart(2,"0"))}</option>`;

  function refreshDayOptions(){
    const y = parseInt(yearSel.value), m = parseInt(monthSel.value);
    const keepDay = parseInt(daySel.value) || 1;
    daySel.innerHTML = jalaliMonthDayOptions(y, m, Math.min(keepDay, daysInJalaliMonth(y,m)));
  }
  yearSel.addEventListener("change", refreshDayOptions);
  monthSel.addEventListener("change", refreshDayOptions);

  document.getElementById("reminderPopupSave").addEventListener("click", ()=>{
    const idx = parseInt(reminderPopupEl.getAttribute("data-target-idx"));
    const jy = parseInt(yearSel.value), jm = parseInt(monthSel.value), jd = parseInt(daySel.value);
    const hh = parseInt(hourSel.value), mi = parseInt(minuteSel.value);
    if(!jy || !jm || !jd){ alert("لطفاً تاریخ را انتخاب کنید."); return; }
    const g = jalaliToGregorian(jy, jm, jd);
    const pad = n=>String(n).padStart(2,"0");
    const val = `${g.gy}-${pad(g.gm)}-${pad(g.gd)}T${pad(hh)}:${pad(mi)}`;
    state.days[idx].important = true;
    state.days[idx].reminderAt = val;
    state.days[idx].reminderFired = false;
    state.days[idx].digestSend = !!document.getElementById("rpDigest").checked;
    closeReminderPopup();
    renderDaily();
    renderRemindersBanner();
    scheduleSave();
    pushReminderQueue();
  });
  /* صفِ یادآور هر پنج دقیقه یک بار بالا می‌رود. برای ردیفی که همین
     حالا ساعتش را گذاشته‌ای این خیلی دیر است: یادآورِ سه دقیقهٔ بعد
     پیش از رسیدنِ صف به سرور، وقتش گذشته بود و هیچ‌وقت نمی‌آمد. پس
     ذخیره و پاک‌کردن، صف را همان لحظه می‌فرستند. */
  function pushReminderQueue(){
    try{ if(window.REMIND && REMIND.sync) REMIND.sync(true); }catch(e){}
  }

  document.getElementById("reminderPopupClear").addEventListener("click", ()=>{
    const idx = parseInt(reminderPopupEl.getAttribute("data-target-idx"));
    state.days[idx].important = false;
    state.days[idx].reminderAt = "";
    state.days[idx].reminderFired = false;
    state.days[idx].digestSend = false;
    closeReminderPopup();
    renderDaily();
    renderRemindersBanner();
    scheduleSave();
    pushReminderQueue();
  });
  document.getElementById("reminderPopupClose").addEventListener("click", closeReminderPopup);

  document.addEventListener("click", (e)=>{
    if(!reminderPopupEl.classList.contains("open")) return;
    if(reminderPopupEl.contains(e.target)) return;
    if(e.target.closest("[data-star-idx]")) return;
    closeReminderPopup();
  });
  return reminderPopupEl;
}
function closeReminderPopup(){
  if(reminderPopupEl) reminderPopupEl.classList.remove("open");
}
function openReminderPopup(anchorEl, idx){
  const popup = ensureReminderPopup();
  const d = state.days[idx];
  const today = getTodayJalaliParts();
  let jy = parseInt(today.year)||1405, jm = today.monthNum||1, jd = today.day||1, hh = new Date().getHours(), mi = 0;
  if(d.reminderAt){
    const dt = new Date(d.reminderAt);
    if(!isNaN(dt.getTime())){
      const jp = gregorianToJalali(dt.getFullYear(), dt.getMonth()+1, dt.getDate());
      jy = jp.jy; jm = jp.jm; jd = jp.jd; hh = dt.getHours(); mi = dt.getMinutes();
    }
  }
  const yearSel = document.getElementById("rpYear");
  yearSel.innerHTML = "";
  for(let y=jy-1; y<=jy+2; y++) yearSel.innerHTML += `<option value="${y}" ${y===jy?"selected":""}>${fa(y)}</option>`;
  document.getElementById("rpMonth").value = jm;
  document.getElementById("rpDay").innerHTML = jalaliMonthDayOptions(jy, jm, jd);
  document.getElementById("rpHour").value = hh;
  document.getElementById("rpMinute").value = mi;
  document.getElementById("rpDigest").checked = !!d.digestSend;

  popup.setAttribute("data-target-idx", idx);
  const rect = anchorEl.getBoundingClientRect();
  const popupHeight = 290, popupWidth = 252;
  let top = rect.bottom + 6;
  if(top + popupHeight > window.innerHeight) top = Math.max(8, rect.top - popupHeight - 6);
  let left = rect.left - popupWidth + rect.width;
  if(left < 8) left = 8;
  if(left + popupWidth > window.innerWidth - 8) left = window.innerWidth - popupWidth - 8;
  popup.style.top = top + "px";
  popup.style.left = left + "px";
  popup.classList.add("open");
}
function formatReminderAtFa(val){
  try{
    const d = new Date(val);
    if(isNaN(d.getTime())) return val;
    const jp = gregorianToJalali(d.getFullYear(), d.getMonth()+1, d.getDate());
    return fa(jp.jy)+"/"+fa(String(jp.jm).padStart(2,"0"))+"/"+fa(String(jp.jd).padStart(2,"0")) + " — " + fa(String(d.getHours()).padStart(2,"0")+":"+String(d.getMinutes()).padStart(2,"0"));
  }catch(e){ return val; }
}

/* ---------------- On-screen reminder alert modal ---------------- */
/* مودالِ یادآور حالا یکی است و در «calevt» ساخته می‌شود — همان
   عنصر، با هر دو نامِ کلاس، تا هم این‌جا و هم آن‌جا بشناسندش. اگر دو
   تا می‌ساختیم، یک مهلتِ چک‌لیست و یک تولد در یک دقیقه دو کادر روی
   هم می‌شدند. این‌ها فقط دروازه‌اند به آن صف. */
function closeReminderModal(){ try{ if(window.KBMODAL) KBMODAL.close(); }catch(e){} }
function enqueueReminderModal(title, msg, icon){
  if(window.KBMODAL){ KBMODAL.push({ title: title, msg: msg, icon: icon || "i-bell" }); return; }
  /* اگر به هر دلیل بالا نیامده باشد، یادآور نباید گم شود. */
  try{ alert(title + "\n" + msg); }catch(e){}
}

function onDayFieldChange(e){
  /* خانهٔ تاریخِ انجام روی blur ذخیره می‌شود، و رندرِ دوباره همان خانه
     را از صفحه برمی‌دارد — برداشتنِ خانه‌ای که فوکوس دارد، خودش یک
     blur می‌فرستد. آن blur متنِ قدیمی را حمل می‌کند و روی چیزی که
     همین حالا نوشته شده می‌نویسد.

     دیده شد: تاریخ را دستی گذاشتم، بعد وضعیت را «انجام شد» کردم؛
     تاریخِ امروز نشست و بلافاصله همان تاریخِ قبلی رویش نوشته شد.
     خانه‌ای که دیگر در صفحه نیست، حرفی برای گفتن ندارد. */
  if(e.type === "blur" && !e.target.isConnected) return;
  /* و خانه‌ای که چیزی در آن عوض نشده هم حرفی ندارد. data-val همان
     چیزی است که موقعِ کشیدنِ جدول در خانه نوشته شد؛ تا وقتی متن با
     آن یکی است، این blur فقط «از خانه رفتم بیرون» را می‌گوید. */
  if(e.target.isContentEditable &&
     e.target.textContent.trim() === (e.target.getAttribute("data-val") || "")) return;
  const tr = e.target.closest("tr");
  const idx = parseInt(tr.getAttribute("data-idx"));
  const field = e.target.getAttribute("data-field");
  const row = state.days[idx];
  if(!row) return;
  const was = row[field];
  /* خانه‌ها یک جور نیستند: input و select مقدارشان در value است و
     خانهٔ تاریخِ انجام در متنِ خودش. */
  const val = e.target.isContentEditable
    ? e.target.textContent.trim()
    : e.target.value;
  row[field] = val;
  if(e.target.isContentEditable) e.target.setAttribute("data-val", val);
  /* رنگِ سبزِ خانه با خودِ تاریخ یکی بماند، بی آنکه کلِ جدول از نو
     کشیده شود و نشانه‌گرِ کسی بپرد. */
  if(field === "doneDate") e.target.classList.toggle("on", !!val);
  /* تاریخِ ایجاد، اولین باری که چیزی در ردیف نوشته می‌شود.

     ایرادی که گزارش شد همین بود: ردیف‌های آمادهٔ ماه (و ماه‌های تازه)
     با تاریخِ خالی ساخته می‌شوند و فقط ردیفی که با دکمهٔ «افزودن»
     می‌آمد تاریخ می‌گرفت. پس در بعضی کارتابل‌ها ستونِ تاریخ خط تیره
     می‌ماند. حالا هر ردیفی که پر شود، همان لحظه تاریخ می‌خورد — و اگر
     از قبل تاریخ داشته باشد دست نمی‌خورد. */
  if(!String(row.createdDate || "").trim() && String(val || "").trim())
    row.createdDate = getTodayJalaliStr();
  /* تاریخِ انجام خودش می‌افتد: همان لحظه‌ای که کار «انجام شد» می‌شود.
     و اگر کار دوباره باز شود پاک می‌شود — تاریخِ انجام برای کاری که
     هنوز تمام نشده دروغ است. همان قاعده‌ای که بخش‌های مشترک دارند.
     ولی دستی هم می‌شود عوضش کرد: کاری که دیروز تمام شده و امروز
     تیک می‌خورَد، تاریخِ امروز را می‌گیرد و آن غلط است. خانه تقویمِ
     شمسیِ همین برنامه را باز می‌کند، همان که ستونِ تاریخِ فاکتورها
     دارد. خالی‌کردنش هم آزاد است.

     تاریخِ دستی وضعیت را عوض نمی‌کند: اگر کسی تاریخ بگذارد ولی
     وضعیت را «انجام شد» نکند، ما از طرفش تصمیم نمی‌گیریم. فقط
     برعکسش خودکار است، چون تاریخِ انجام برای کاری که دوباره باز
     شده دروغ است. */
  if(field === "status"){
    const isDone = v => String(v == null ? "" : v).trim() === "انجام شد";
    if(isDone(row.status) && !isDone(was)) row.doneDate = fa(getTodayJalaliStr());
    else if(!isDone(row.status) && isDone(was)) row.doneDate = "";
    renderCharts();
    /* دوباره می‌کشیم تا تاریخِ تازه همان لحظه دیده شود. فقط برای
       وضعیت، چون این یکی <select> است و نشانه‌گرِ کسی را نمی‌پراند. */
    renderDaily();
  }
  scheduleSave();
}


/* =========================================================================
   یک‌پارچه‌سازی: به‌جای ۴ فایل اکسل، همه‌چیز در یک فایل واحد ذخیره می‌شود:
   فایلِ اکسلِ کارتابل — با ۵ برگ: Servers، DailyBackupLog، Companies،
   MVPN، RemoteChecklist. هر تغییری که در همین صفحه بدهید (افزودن/ویرایش/تیک
   زدن) بلافاصله روی همین یک فایل نوشته می‌شود.
   ========================================================================= */
const DB_FILE_NAME = window.KARTABL_FILEXLSX;
const DB_CACHE_KEY = window.KARTABL_DBCACHE;

let dbWorkbook = null;      // SheetJS workbook currently loaded/edited in memory
let dbFileName = null;      // actual file name found in the folder (defaults to DB_FILE_NAME)
let dbSyncedAt = null;

let backupData = null;      // { vm:[{location,server,size,sizeUsed,sizeVib,schedule,lastRestore,lastFullBackup,time,storage}] }
let dailyLog = { "روزانه یک‌بار": [], "روزانه دوبار": [] }; // group -> [{year,month,day,done}]
let companiesData = null;   // { companies: { name: [{dateStr,time,type}] } }
let mvpnData = null;        // { lines: [{phone,owner,stage,ext,extFull,plan}] }
let remoteBackupData = null;// { roster: [{company,ip}] }

let vmFilters = {};
let mvpnFilters = {};
let editMode = { servers:false, mvpn:false, remote:false };
let editModeCompanies = {}; // per-company edit toggle, keyed by company name

function sheetToMatrix(wb, name){
  const ws = wb.Sheets[name];
  if(!ws) return null;
  return XLSX.utils.sheet_to_json(ws, {header:1, raw:true, defval:null});
}

function updateDbStatus(text){
  ["backupSyncStatus","dateSyncStatus","mvpnSyncStatus","remoteSyncStatus"].forEach(id=>{
    const el = document.getElementById(id);
    if(el) el.textContent = text;
  });
}

/* ---------------- finding / loading the single database file ---------------- */

async function findDbFileHandle(){
  if(!dirHandle) return null;
  try{
    return await dirHandle.getFileHandle(DB_FILE_NAME, {create:false});
  }catch(e){ /* fall through to a loose search below */ }
  for await (const [name, handle] of dirHandle.entries()){
    if(handle.kind === "file" && /\.xlsx$/i.test(name) && /دیتابیس|database/i.test(name)) return handle;
  }
  return null;
}

/* خواندنِ یک‌بارهٔ فایل، بی‌آنکه به پوشه‌ای وصل باشیم.
   پیش از این بدونِ اتصال به پوشه اصلاً راهی برای خواندنِ اکسل نبود و
   کاربر پشتِ یک پیامِ «اول وصل شوید» می‌ماند. حالا فایل را می‌گیرد،
   می‌خواند، داخل کارتابل می‌نشاند و رهایش می‌کند — داده روی سرور است،
   نه در آن فایل. */
async function importDatabaseFromFile(){
  if(xlsxOff()) return;
  const file = await pickFile(".xlsx,.xls");
  if(!file) return;
  updateDbStatus("در حال خواندن فایل...");
  const wb = await readWorkbook(file);
  if(!wb){ updateDbStatus(""); return; }
  try{
    dbWorkbook = wb;
    dbFileName = file.name;
    /* برگه‌ای که در فایل نیست یعنی «دربارهٔ این بخش حرفی ندارم»، نه
       «این بخش را خالی کن». پیش از این، خواندنِ هر فایلی که مثلاً برگهٔ
       MVPN نداشت، خطوط MVPN را بی‌صدا صفر می‌کرد — و چون بقیهٔ بخش‌ها
       سرِ جایشان بودند، افتِ کل آن‌قدر نبود که نگهبانِ سرور را بیدار
       کند. همین یک خط، داده را می‌برد.
       این چیزی است که کاربر دو بار دیدش: «بازم سرویس MVPN پرید». */
    /* پیش از این فقط برگه‌ای خوانده می‌شد که نامش دقیقاً «Servers» یا
       «MVPN» بود. فایلی که مردم می‌سازند «Sheet1» نام دارد، پس هیچ‌چیز
       خوانده نمی‌شد و صفحه با خیالِ راحت می‌گفت «✓ خوانده شد».
       حالا XMap خودش برگه را پیدا می‌کند: نامِ خواسته‌شده اگر بود،
       وگرنه برگه‌ای که سرستون‌هایش بیشتر با همین بخش می‌خواند. */
    for(const k in LAST_READ) delete LAST_READ[k];
    const got = [], empty = [];
    const note = (label, r, n)=>{
      if(r && r.found && n > 0) got.push(label + ": " + fa(n) + " ردیف" +
        (r.sheet ? " از برگهٔ «" + r.sheet + "»" : "") +
        (r.extras && r.extras.length ? " + " + fa(r.extras.length) + " ستونِ اضافه" : ""));
      else empty.push(label);
    };
    const vm = parseServersSheet(wb);
    if(vm.length) backupData = { vm };
    note("سرورها", LAST_READ.servers, vm.length);

    const dl = parseDailyLogSheet(wb);
    const dlN = Object.keys(dl||{}).reduce((n,g)=> n + (dl[g]||[]).length, 0);
    if(dlN) dailyLog = dl;
    note("بکاپ روزانه", LAST_READ.dailylog, dlN);

    const cp = parseCompaniesSheet(wb);
    const cpN = Object.keys(cp||{}).length;
    if(cpN) companiesData = { companies: cp };
    note("شرکت‌ها", LAST_READ.companies, cpN);

    const mv = parseMvpnSheetFlat(wb);
    if(mv.length) mvpnData = { lines: mv };
    note("MVPN", LAST_READ.mvpn, mv.length);

    const remote = parseRemoteChecklistSheet(wb);
    if(remote && remote.roster && remote.roster.length){
      remoteBackupData = { roster: remote.roster };
      if(remote.dates) state.remoteCheckDates = remote.dates;
      if(remote.checks) state.remoteChecks = remote.checks;
    }
    note("چک‌لیست ریموت", LAST_READ.remote, (remote && remote.roster || []).length);
    /* بخشِ رمزدار عمداً از فایل خوانده نمی‌شود: کلیدش دستِ خودِ کاربر
       است و اگر این‌جا جایگزین شود، آن‌چه باز کرده بود قفل می‌ماند. */
    dbSyncedAt = new Date().toISOString();
    persistDbCache();
    scheduleSave();
    /* همه‌جا تازه می‌شود، نه فقط چهار بخش. پیش از این داشبورد و
       چک‌لیست و برنامهٔ روزانه دست‌نخورده می‌ماندند و داده تا وقتی
       کاربر بینِ بخش‌ها جابه‌جا نمی‌شد روی صفحه نمی‌نشست. */
    refreshEverything();
    /* و راست بگوید. «✓ خوانده شد» وقتی هیچ ردیفی نیامده، بدترین
       جوابِ ممکن است: کاربر فکر می‌کند کار تمام شده. */
    if(!got.length){
      const sheets = (wb.SheetNames||[]).join("، ") || "—";
      updateDbStatus("⚠️ از «" + file.name + "» هیچ ردیفی خوانده نشد. " +
        "برگه‌های فایل: " + sheets + ". سطرِ اولِ هر برگه باید نامِ ستون‌ها باشد " +
        "(مثلاً «شماره تماس»، «مالک»، «مرحله»).");
    } else {
      updateDbStatus("✓ از «" + file.name + "» خوانده شد — " + got.join(" · ") +
        (empty.length ? " · چیزی برای این بخش‌ها نبود و دست‌نخورده ماندند: " + empty.join("، ") : ""));
    }
  }catch(e){
    console.error(e);
    updateDbStatus("⚠️ فایل خوانده شد ولی ساختارش با کارتابل نمی‌خواند.");
  }
}

async function loadDatabase(){
  /* بی‌پوشه هم باید بشود خواند — همان خواندنِ یک‌باره. */
  if(!dirHandle) return importDatabaseFromFile();
  updateDbStatus("در حال بارگذاری کتابخانه...");
  const ok = await ensureXlsxLib();
  if(!ok){
    updateDbStatus("⚠️ کتابخانه‌ی خواندن اکسل بارگذاری نشد (اینترنت را بررسی کنید).");
    return;
  }
  try{
    updateDbStatus("در حال جستجوی فایل دیتابیس در پوشه...");
    let fileHandle = await findDbFileHandle();
    if(!fileHandle){
      // no database file yet in this folder — create a brand new empty one
      dbWorkbook = buildEmptyDatabaseWorkbook();
      dbFileName = DB_FILE_NAME;
      backupData = { vm: [] };
      dailyLog = { "روزانه یک‌بار": [], "روزانه دوبار": [] };
      companiesData = { companies: {} };
      mvpnData = { lines: [] };
      remoteBackupData = { roster: [] };
      state.remoteChecks = {};
      state.remoteCheckDates = [];
      dbSyncedAt = new Date().toISOString();
      persistDbCache();
      await writeDbNow();
      renderServers(); renderCompanies(); renderMvpn(); renderRemoteChecklist(); renderCharts();
      updateDbStatus("✓ فایل دیتابیس جدید «"+DB_FILE_NAME+"» ساخته شد.");
      return;
    }
    const file = await fileHandle.getFile();
    const buf = await file.arrayBuffer();
    dbWorkbook = XLSX.read(buf, {type:"array", raw:true, cellDates:false});
    dbFileName = file.name;

    backupData = { vm: parseServersSheet(dbWorkbook) };
    dailyLog = parseDailyLogSheet(dbWorkbook);
    companiesData = { companies: parseCompaniesSheet(dbWorkbook) };
    mvpnData = { lines: parseMvpnSheetFlat(dbWorkbook) };
    const remote = parseRemoteChecklistSheet(dbWorkbook);
    remoteBackupData = { roster: remote.roster };
    if(remote.dates){
      state.remoteCheckDates = remote.dates;
    }
    if(remote.checks){
      state.remoteChecks = remote.checks;
    }
    const vaultFromFile = parsePersonalVaultSheet(dbWorkbook);
    if(vaultFromFile && vaultFromFile.cipher){
      // اگر بخش شخصی همین حالا در این نشست باز/رمزگشایی شده، آن را قفل می‌کنیم
      // تا با نسخه‌ی ذخیره‌شده روی فایل جایگزین شود و دچار ناهماهنگی نشویم.
      if(personalUnlocked) lockPersonal();
      state.personalVault = vaultFromFile;
    }

    dbSyncedAt = new Date().toISOString();
    persistDbCache();
    scheduleSave();
    renderServers(); renderCompanies(); renderMvpn(); renderRemoteChecklist(); renderCharts();
    updateDbStatus("✓ همگام با «"+dbFileName+"» — "+new Date().toLocaleString("fa-IR"));
  }catch(e){
    console.error(e);
    updateDbStatus("⚠️ خطا در خواندن فایل دیتابیس.");
  }
}

function buildEmptyDatabaseWorkbook(){
  const wb = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["Location","Server","Size","SizeUsed","ScheduleBackup","LastRestore","LastFullBackup","Time","Storage"]]), "Servers");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["Group","Year","Month","Day","Done"]]), "DailyBackupLog");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["Company","Date","Time","Type","Note"]]), "Companies");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["Phone","Owner","Stage","Ext","ExtFull","Plan"]]), "MVPN");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["Server"]]), "RemoteChecklist");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["Month","Category","Task","Owner","Deadline","Status","Priority","Note"]]), "Tasks");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["Month","Day","CreatedDate","Main","Meet","Company","Status"]]), "DailyPlan");
  XLSX.utils.book_append_sheet(wb, XLSX.utils.aoa_to_sheet([["EncryptedBlob"]]), "PersonalVault");
  return wb;
}

function persistDbCacheLocal(){
  try{
    /* یک جا برای فهرستِ جدول‌ها: همان dbSnapshot که برای همگام‌سازی با
       سرور به کار می‌رود اینجا هم به کار می‌رود، تا اگر فردا جدولی
       اضافه شد از قلم نیفتد و با بستنِ صفحه از بین نرود. */
    const snap = dbSnapshot();
    snap.fileName = dbFileName;
    snap.syncedAt = dbSyncedAt;
    localStorage.setItem(DB_CACHE_KEY, JSON.stringify(snap));
  }catch(e){ /* storage full or unavailable — non-fatal */ }
}

/* هر تغییرِ دیتابیس هم روی همین مرورگر می‌نشیند هم بالا می‌رود. نسخهٔ
   محلی اول نوشته می‌شود تا اگر اینترنت قطع بود چیزی گم نشود. */
function persistDbCache(){
  persistDbCacheLocal();
  try{ Cloud.push(); }catch(e){ /* هنوز بالا نیامده */ }
}

function loadCachedDatabase(){
  const seed = bkSeed();
  if(seed && seed.db){
    applyDbSnapshot(seed.db);
    bkSeedDone();
    try{ persistDbCacheLocal(); }catch(e){}
    return;
  }
  try{
    const raw = localStorage.getItem(DB_CACHE_KEY);
    if(!raw) return;
    const c = JSON.parse(raw);
    applyDbSnapshot(c);
    dbFileName = c.fileName || null;
    dbSyncedAt = c.syncedAt || null;
  }catch(e){ /* ignore corrupt cache */ }
}

/* ---------------- writing the whole workbook back to disk ---------------- */

let dbWriteTimer = null;
function scheduleDbWrite(){
  persistDbCache();
  const hint = document.getElementById("saveHint");
  if(hint) hint.textContent = "در حال ذخیره روی اکسل...";
  clearTimeout(dbWriteTimer);
  dbWriteTimer = setTimeout(writeDbNow, 500);
}

async function writeDbNow(){
  if(!dirHandle || !dbWorkbook) return;
  const ok = await ensureXlsxLib();
  if(!ok) return;
  try{
    const buf = XLSX.write(dbWorkbook, {type:"array", bookType:"xlsx"});
    const targetName = dbFileName || DB_FILE_NAME;
    const fh = await dirHandle.getFileHandle(targetName, {create:true});
    const writable = await fh.createWritable();
    await writable.write(buf);
    await writable.close();
    updateDbStatus("✓ ذخیره شد در «"+targetName+"» — "+new Date().toLocaleString("fa-IR"));
    const hint = document.getElementById("saveHint");
    if(hint) hint.textContent = "✓ ذخیره شد";
  }catch(e){
    console.error(e);
    updateDbStatus("⚠️ ذخیره در اکسل ناموفق بود.");
  }
}

/* کتابخانهٔ اکسل تنبل بار می‌شود: تا وقتی کسی سراغِ اکسل نرفته،
   XLSX اصلاً وجود ندارد. هر نوشتنی روی کتابچه بی‌او یک
   ReferenceError بود — و چون این توابع درست وسطِ «ردیف را اضافه کن»
   صدا زده می‌شوند، کار همان‌جا می‌ایستاد و خطِ بعدی، که رسمِ دوبارهٔ
   جدول بود، اجرا نمی‌شد. نتیجه این بود که ردیفِ تازه تا کاربر بینِ
   بخش‌ها جابه‌جا نمی‌شد روی صفحه نمی‌آمد.

   حالا نبودنِ کتابخانه فقط یعنی «فعلاً روی فایل ننویس». داده سرِ
   جایش است — localStorage و سرور — و کتابخانه که آمد، برگه‌ها از روی
   همان داده دوباره ساخته می‌شوند. */
let xlsxWarming = false;
function wbReady(){
  if(xlsxReady()) return true;
  if(!xlsxWarming){
    xlsxWarming = true;
    Promise.resolve(ensureXlsxLib()).then(ok=>{
      xlsxWarming = false;
      if(ok) rebuildAllSheets();
    }).catch(()=>{ xlsxWarming = false; });
  }
  return false;
}
function rebuildAllSheets(){
  [saveTasksSheet, saveDaysSheet, saveServersSheet, saveDailyLogSheet,
   saveCompaniesSheet, saveMvpnSheet, saveRemoteChecklistSheet]
    .forEach(f=>{ try{ f(); }catch(e){ console.error(e); } });
}
function ensureDbWorkbook(){
  if(!wbReady()) return null;
  if(!dbWorkbook) dbWorkbook = buildEmptyDatabaseWorkbook();
  return dbWorkbook;
}

/* ---------------- Tasks & DailyPlan sheets (mirror of state.tasks / state.days) ---------------- */

function tasksToAOA(){
  const header = ["Month","Category","Task","Owner","Deadline","Status","Priority","Note"];
  const rows = [];
  const snapshot = allMonthsSnapshot();
  Object.keys(snapshot).forEach(key=>{
    const label = monthLabelOf(key);
    (snapshot[key].tasks||[]).forEach(t=> rows.push([label, t.category||"", t.task||"", t.owner||"", t.deadline||"", t.status||"", t.priority||"", t.note||""]));
  });
  return [header, ...rows];
}
function saveTasksSheet(){
  if(!dirHandle) return;
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["Tasks"] = XLSX.utils.aoa_to_sheet(tasksToAOA());
  scheduleDbWrite();
}

function daysToAOA(){
  const header = ["Month","Day","CreatedDate","Main","Meet","Company","Status"];
  const rows = [];
  const snapshot = allMonthsSnapshot();
  Object.keys(snapshot).forEach(key=>{
    const label = monthLabelOf(key);
    (snapshot[key].days||[]).forEach(d=> rows.push([label, d.day||"", d.createdDate||"", d.main||"", d.meet||"", d.company||"", d.status||""]));
  });
  return [header, ...rows];
}
function saveDaysSheet(){
  if(!dirHandle) return;
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["DailyPlan"] = XLSX.utils.aoa_to_sheet(daysToAOA());
  scheduleDbWrite();
}

/* ---------------- Servers sheet ---------------- */

/* گزارشِ آخرین خواندن، برای اینکه پیامِ پایان راست بگوید. */
const LAST_READ = {};

/* ---------- نامِ ستون‌ها در فایلِ اکسل ----------
   هر ستون چند نام دارد: نامی که خودِ کارتابل می‌نویسد، و نام‌هایی که
   مردم در فایل‌هایشان می‌گذارند. مقایسه بی‌فاصله و بی‌نیم‌فاصله است،
   پس «شمارهٔ تماس» و «شماره تماس» یکی‌اند و لازم نیست هر دو بیایند. */
const XS_SERVERS = [
  { k:'location',      as:['Location','محل','مکان','سایت','دیتاسنتر','IP','آدرس','آی‌پی'] },
  { k:'server',        as:['Server','سرور','نام سرور','هاست','ماشین'] },
  { k:'size',          as:['Size','حجم','حجم کل','اندازه'] },
  { k:'sizeUsed',      as:['SizeVbk','SizeUsed','حجم vbk','حجم استفاده‌شده','مصرف','استفاده'] },
  { k:'sizeVib',       as:['SizeVib','حجم vib'] },
  { k:'schedule',      as:['ScheduleBackup','Schedule','زمان‌بندی','زمان‌بندی بکاپ','دوره'] },
  { k:'lastRestore',   as:['LastRestore','آخرین ریستور','آخرین بازیابی'] },
  { k:'lastFullBackup',as:['LastFullBackup','آخرین فول بکاپ','آخرین بکاپ کامل'] },
  { k:'time',          as:['Time','ساعت','زمان'] },
  { k:'storage',       as:['Storage','محل ذخیره','استوریج','مقصد'] },
  /* یادداشتِ فنیِ ردیف. ستونِ تازه‌ای در تهِ فایل است؛ فایل‌های قدیمی
     که ندارند، خالی خوانده می‌شوند. */
  { k:'note',          as:['Note','یادداشت','توضیحات فنی'] }
];
const XS_MVPN = [
  { k:'phone',   as:['Phone','شماره تماس','شماره خط','شماره','موبایل','تلفن'] },
  { k:'owner',   as:['Owner','مالکیت سیم‌کارت','مالک','نام مالک','صاحب خط','کاربر'] },
  { k:'stage',   as:['Stage','مرحله','وضعیت'] },
  { k:'ext',     as:['Ext','داخلی','شماره داخلی'] },
  { k:'extFull', as:['ExtFull','داخلی کامل'] },
  { k:'plan',    as:['Plan','طرح','طرح انتخابی','بسته'] }
];
const XS_COMPANIES = [
  { k:'company', as:['Company','شرکت','نام شرکت','مشتری'] },
  { k:'dateStr', as:['Date','تاریخ','تاریخ بازدید'] },
  { k:'time',    as:['Time','مدت','مدت زمان','ساعت'] },
  { k:'type',    as:['Type','نوع','نوع بازدید'] },
  /* توضیحِ هر بازدید. ستونش در خودِ شیت است، نه فقط در حافظه — وگرنه
     اولین ذخیره آن را دور می‌ریخت، چون شیت هر بار از نو ساخته
     می‌شود. */
  { k:'note',    as:['Note','توضیحات','یادداشت','شرح','توضیح'] }
];
const XS_DAILYLOG = [
  { k:'group', as:['Group','گروه','دسته'] },
  { k:'year',  as:['Year','سال'] },
  { k:'month', as:['Month','ماه'] },
  { k:'day',   as:['Day','روز'] },
  { k:'done',  as:['Done','انجام شد','انجام','وضعیت'] }
];

function parseServersSheet(wb){
  const r = XMap.read(wb, "Servers", XS_SERVERS);
  LAST_READ.servers = r;
  return r.rows.filter(x=> String(x.server||"").trim()).map(x=>({
    location: x.location||"", server: String(x.server), size: x.size||0,
    sizeUsed: x.sizeUsed||0, sizeVib: x.sizeVib||0,
    schedule: x.schedule||"", lastRestore: x.lastRestore||"", lastFullBackup: x.lastFullBackup||"",
    time: x.time||"", storage: x.storage||"", _x: x._x
  }));
}

function serversToAOA(){
  /* «SizeUsed» عمداً همان نامِ قبلی ماند و «SizeVbk» نشد: فایل‌های
     دیتابیسی که از قبل روی دستگاهِ کاربر هستند با همین نام نوشته
     شده‌اند، و عوض کردنش یعنی ستونِ حجمِ همه‌شان خالی بیاید. */
  const header = ["Location","Server","Size","SizeUsed","SizeVib","ScheduleBackup","LastRestore","LastFullBackup","Time","Storage","Note"];
  const rows = (backupData && backupData.vm || []).map(m=>[
    m.location||"", m.server||"", m.size||0, m.sizeUsed||0, m.sizeVib||0,
    m.schedule||"", m.lastRestore||"", m.lastFullBackup||"", m.time||"", m.storage||"", m.note||""
  ]);
  return [header, ...rows];
}

function saveServersSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["Servers"] = XLSX.utils.aoa_to_sheet(serversToAOA());
  scheduleDbWrite();
}

function commitServerCell(idx, field, value){
  if(!backupData || !backupData.vm[idx]) return;
  backupData.vm[idx][field] = value;
  saveServersSheet();
}

function addServerRow(vals){
  if(!backupData) backupData = { vm: [] };
  backupData.vm.push({
    location: vals.location||"", server: vals.server, size: parseFloat(vals.size)||0,
    sizeUsed: parseFloat(vals.sizeUsed)||0, sizeVib: parseFloat(vals.sizeVib)||0,
    schedule: vals.schedule||"", lastRestore: "", lastFullBackup: "", time: vals.time||"", storage: vals.storage||""
  });
  // با افزودن ردیف جدید، حالت «حذف/تغییر» به‌طور خودکار فعال می‌شود تا ردیف
  // بلافاصله قابل مشاهده و ویرایش باشد و نیازی به کلیک جداگانه یا جابه‌جایی ماه نباشد.
  editMode.servers = true;
  saveServersSheet();
  renderServers();
}

/* ---------------- DailyBackupLog sheet (shared روزانه یک‌بار / روزانه دوبار) ---------------- */

function parseDailyLogSheet(wb){
  const r0 = XMap.read(wb, "DailyBackupLog", XS_DAILYLOG);
  LAST_READ.dailylog = r0;
  const out = { "روزانه یک‌بار": [], "روزانه دوبار": [] };
  for(const x of r0.rows){
    const group = x.group;
    if(!group || !out[group]) continue;
    const year = parseInt(x.year,10), month = parseInt(x.month,10), day = parseInt(x.day,10);
    if(isNaN(year)||isNaN(month)||isNaN(day)) continue;
    const done = String(x.done).trim().toUpperCase()==="TRUE" || x.done === true;
    out[group].push({year, month, day, done});
  }
  Object.keys(out).forEach(g=> out[g].sort((a,b)=> (a.year*10000+a.month*100+a.day) - (b.year*10000+b.month*100+b.day)));
  return out;
}

function dailyLogToAOA(){
  const header = ["Group","Year","Month","Day","Done"];
  const rows = [];
  Object.keys(dailyLog).forEach(group=>{
    dailyLog[group].forEach(e=> rows.push([group, e.year, e.month, e.day, e.done ? "TRUE":"FALSE"]));
  });
  return [header, ...rows];
}

function saveDailyLogSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["DailyBackupLog"] = XLSX.utils.aoa_to_sheet(dailyLogToAOA());
  scheduleDbWrite();
}

function toggleDailyLogEntry(group, idx){
  if(!dailyLog[group] || !dailyLog[group][idx]) return;
  dailyLog[group][idx].done = !dailyLog[group][idx].done;
  saveDailyLogSheet();
  renderDailyCalendar();
}

function removeDailyLogEntry(group, idx){
  if(!dailyLog[group]) return;
  dailyLog[group].splice(idx,1);
  saveDailyLogSheet();
  renderDailyCalendar();
}

function getDailyEntry(group, year, month, day){
  if(!dailyLog[group]) return null;
  return dailyLog[group].find(e=> e.year===year && e.month===month && e.day===day) || null;
}

function toggleCalendarDay(group, year, month, day){
  if(!dailyLog[group]) dailyLog[group] = [];
  let e = getDailyEntry(group, year, month, day);
  if(!e){
    e = { year, month, day, done:true };
    dailyLog[group].push(e);
  } else {
    e.done = !e.done;
  }
  saveDailyLogSheet();
  renderServers();
}

const JALALI_LEAP_YEARS = new Set([1403,1408,1412,1416,1420,1424,1428,1432,1436]);
function daysInJalaliMonth(year, month){
  if(month>=1 && month<=6) return 31;
  if(month>=7 && month<=11) return 30;
  return JALALI_LEAP_YEARS.has(year) ? 30 : 29; // month 12 - اسفند
}
const JALALI_MONTH_NAMES = ["فروردین","اردیبهشت","خرداد","تیر","مرداد","شهریور","مهر","آبان","آذر","دی","بهمن","اسفند"];

function currentJalaliYM(){
  const t = getTodayJalaliParts();
  return { year: parseInt(t.year)||1405, month: t.monthNum||1 };
}

let dailyCalSel = (function(){
  const ym = currentJalaliYM();
  return {
    "روزانه یک‌بار": { year: ym.year, month: ym.month },
    "روزانه دوبار": { year: ym.year, month: ym.month }
  };
})();

function shiftDailyCalMonth(group, delta){
  const sel = dailyCalSel[group] || (dailyCalSel[group] = currentJalaliYM());
  let m = sel.month + delta;
  let y = sel.year;
  if(m<1){ m=12; y--; }
  if(m>12){ m=1; y++; }
  sel.month = m; sel.year = y;
  renderDailyCalendar();
}

/* ---------------- Companies sheet ---------------- */

function parseCompaniesSheet(wb){
  const r = XMap.read(wb, "Companies", XS_COMPANIES);
  LAST_READ.companies = r;
  const out = {};
  /* ردیفِ بی‌تاریخ وارد نمی‌شود — ولی بی‌صدا هم رد نمی‌شود، وگرنه
     کاربر فکر می‌کند همه‌چیز آمده. */
  let skipped = 0;
  for(const x of r.rows){
    const company = x.company;
    if(!company) continue;
    const dateStr = String(x.dateStr==null ? "" : x.dateStr).trim();
    if(!out[company]) out[company] = [];
    if(!dateStr){ skipped++; continue; }
    out[company].push({ dateStr: fa(dateStr), time: fa(String(x.time||"")),
                        type: String(x.type||""),
                        note: String(x.note||""), _x: x._x });
  }
  if(skipped) setTimeout(()=> alert(
    fa(skipped) + " ردیف بدونِ تاریخ در شیت Companies بود و وارد نشد."), 0);
  Object.keys(out).forEach(name=> out[name].sort((a,b)=> a.dateStr.localeCompare(b.dateStr)));
  return out;
}

function companiesToAOA(){
  const header = ["Company","Date","Time","Type","Note"];
  const rows = [];
  Object.keys(companiesData.companies).forEach(name=>{
    companiesData.companies[name].forEach(e=>
      rows.push([name, e.dateStr, e.time, e.type, e.note || ""]));
  });
  return [header, ...rows];
}

function saveCompaniesSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["Companies"] = XLSX.utils.aoa_to_sheet(companiesToAOA());
  scheduleDbWrite();
}

function addCompanyVisit(name, dateStr, time, type){
  if(!companiesData) companiesData = { companies:{} };
  if(!companiesData.companies[name]) companiesData.companies[name] = [];
  companiesData.companies[name].push({ dateStr: fa(dateStr), time: fa(time), type, note:"" });
  companiesData.companies[name].sort((a,b)=> a.dateStr.localeCompare(b.dateStr));
  // فعال‌سازی خودکار حالت «حذف/تغییر» برای این شرکت تا ردیف تازه‌اضافه‌شده
  // بلافاصله قابل‌مشاهده، ویرایش و بررسی باشد و نیازی به کلیک جداگانه نباشد.
  editModeCompanies[name] = true;
  saveCompaniesSheet();
  renderCompanies();
  flashCompanySaved(name);
}

let companySavedFlashTimer = null;
function flashCompanySaved(name){
  const wrap = document.getElementById("companiesWrap");
  if(!wrap) return;
  const panels = wrap.querySelectorAll(".panel");
  panels.forEach(p=>{
    const h3 = p.querySelector("h3");
    if(h3 && h3.textContent.trim() === ("🏢 "+name)){
      p.classList.add("company-just-added");
      const bar = p.querySelector(".visit-add-bar");
      if(bar && !bar.querySelector(".visit-add-confirm")){
        const span = document.createElement("span");
        span.className = "visit-add-confirm";
        span.textContent = "✓ ثبت و ذخیره شد";
        bar.appendChild(span);
        clearTimeout(companySavedFlashTimer);
        companySavedFlashTimer = setTimeout(()=>{ span.remove(); }, 2500);
      }
    }
  });
}

function addNewCompany(name){
  if(!companiesData) companiesData = { companies:{} };
  if(!name || companiesData.companies[name]) return;
  companiesData.companies[name] = [];
  saveCompaniesSheet();
  renderCompanies();
}

function removeCompanyVisit(name, idx){
  if(!companiesData || !companiesData.companies[name]) return;
  delRow(companiesData.companies[name], idx, `بازدیدِ «${name}»`,
    ()=>{ saveCompaniesSheet(); renderCompanies(); });
}

/* ---------------- MVPN sheet ---------------- */

function parseMvpnSheetFlat(wb){
  const r = XMap.read(wb, "MVPN", XS_MVPN);
  LAST_READ.mvpn = r;
  return r.rows.filter(x=> String(x.phone||"").trim()).map(x=>({
    phone: String(x.phone), owner: x.owner||"", stage: x.stage||"",
    ext: x.ext!=null ? String(x.ext) : "", extFull: x.extFull!=null ? String(x.extFull) : "",
    plan: x.plan||"", _x: x._x
  }));
}

function mvpnToAOA(){
  const header = ["Phone","Owner","Stage","Ext","ExtFull","Plan"];
  const rows = (mvpnData && mvpnData.lines || []).map(l=>[l.phone||"", l.owner||"", l.stage||"", l.ext||"", l.extFull||"", l.plan||""]);
  return [header, ...rows];
}

function saveMvpnSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["MVPN"] = XLSX.utils.aoa_to_sheet(mvpnToAOA());
  scheduleDbWrite();
}

function commitMvpnCell(idx, field, value){
  if(!mvpnData || !mvpnData.lines[idx]) return;
  mvpnData.lines[idx][field] = value;
  saveMvpnSheet();
}

function addMvpnLine(vals){
  if(!mvpnData) mvpnData = { lines: [] };
  mvpnData.lines.push({ phone: vals.phone||"", owner: vals.owner||"", stage: vals.stage||"فعال شده", ext: vals.ext||"", extFull: vals.ext ? ("50"+vals.ext) : "", plan: vals.plan||"" });
  editMode.mvpn = true;
  saveMvpnSheet();
  renderMvpn();
}

/* ---------------- RemoteChecklist sheet ---------------- */

function parseRemoteChecklistSheet(wb){
  /* این برگه ستونِ ثابت ندارد — ستونِ اول نامِ سرور است و بقیه تاریخ.
     پس فقط پیدا کردنِ خودِ برگه از XMap می‌آید، نه نگاشتِ ستون‌ها. */
  const name = XMap.pickSheet(wb, "RemoteChecklist",
    [{ k:'server', as:['Server','سرور','نام سرور'] }], true);
  const rows = name ? XMap.matrix(wb, name) : null;
  LAST_READ.remote = { found: !!rows, sheet: name, extras: [] };
  if(!rows) return { roster: [], dates: null, checks: null };
  const header = rows[0]||[];
  const dateCols = [];
  for(let c=1;c<header.length;c++){
    if(header[c]!=null && String(header[c]).trim()!=="") dateCols.push(c);
  }
  const roster = [];
  const checks = {};
  for(let r=1;r<rows.length;r++){
    const row = rows[r]||[];
    const server = row[0];
    if(!server) continue;
    const serverStr = String(server);
    roster.push({ server: serverStr });
    const rowChecks = {};
    dateCols.forEach((c,i)=>{ if(String(row[c]||"").trim()==="*") rowChecks[i+1] = true; });
    checks[serverStr] = rowChecks;
  }
  const dates = dateCols.map(c=> String(header[c]||""));
  return { roster, dates: dates.length?dates:null, checks: Object.keys(checks).length?checks:null };
}

function remoteChecklistToAOA(){
  const header = ["Server", ...state.remoteCheckDates.map((d,i)=> (d&&d.trim()) ? d : ("Day "+(i+1)))];
  const rows = (remoteBackupData && remoteBackupData.roster || []).map(m=>{
    const checks = state.remoteChecks[m.server] || {};
    return [m.server, ...state.remoteCheckDates.map((_,i)=> checks[i+1] ? "*" : "")];
  });
  return [header, ...rows];
}

function saveRemoteChecklistSheet(){
  const wb = ensureDbWorkbook();
  if(!wb) return;
  wb.Sheets["RemoteChecklist"] = XLSX.utils.aoa_to_sheet(remoteChecklistToAOA());
  scheduleDbWrite();
}

function addRemoteServer(server){
  if(!remoteBackupData) remoteBackupData = { roster: [] };
  if(remoteBackupData.roster.some(m=>m.server===server)){ alert("این سرور از قبل در فهرست هست."); return; }
  remoteBackupData.roster.push({ server });
  editMode.remote = true;
  saveRemoteChecklistSheet();
  renderRemoteChecklist();
}

function addRemoteDay(label){
  state.remoteCheckDates.push(label || "");
  editMode.remote = true;
  saveRemoteChecklistSheet();
  scheduleSave();
  renderRemoteChecklist();
}

function removeRemoteDay(idx){
  /* این یکی هم برگشت‌پذیر است، ولی برگرداندنش با splice نمی‌شود:
     شماره‌ی روزهای بعدی یک واحد عقب کشیده می‌شوند. ساده‌ترین راهِ
     درست، نگه‌داشتنِ یک نسخهٔ کاملِ پیش از دست‌کاری است — این دو
     خانه کوچک‌اند و کپی‌شان چیزی نیست. */
  const snapDates = state.remoteCheckDates.slice();
  const snapChecks = JSON.parse(JSON.stringify(state.remoteChecks || {}));
  const label = snapDates[idx] || ('روز ' + toPersianDigits(idx+1));
  ASKDEL('ستونِ «' + label + '»', ()=>{
    state.remoteCheckDates.splice(idx,1);
    // شماره‌ی روزهای بعد از ستون حذف‌شده یک واحد عقب کشیده می‌شود تا با موقعیت ستون‌ها هماهنگ بماند
    Object.keys(state.remoteChecks).forEach(server=>{
      const checks = state.remoteChecks[server] || {};
      const shifted = {};
      Object.keys(checks).forEach(dayStr=>{
        const day = parseInt(dayStr);
        if(day === idx+1) return; // حذف تیک همان روز
        shifted[day > idx+1 ? day-1 : day] = checks[dayStr];
      });
      state.remoteChecks[server] = shifted;
    });
    const after = ()=>{ saveRemoteChecklistSheet(); scheduleSave(); renderRemoteChecklist(); };
    after();
    try{
      UNDO.show('ستونِ «' + label + '» حذف شد', ()=>{
        state.remoteCheckDates = snapDates;
        state.remoteChecks = snapChecks;
        after();
      });
    }catch(e){ console.error('[حذفِ ستونِ ریموت]', e); }
  });
}

/* ---------------- Rendering: Servers & daily calendar ---------------- */

const SCHEDULE_OPTIONS = ["روزانه یک بار","روزانه دوبار","ماهانه یک بار","چهارماه یک بار","شش ماه یک بار"];

/* کلاسِ رنگِ زمان‌بندی. نوشتهٔ داخلِ خانه دستی وارد می‌شود، پس یک شکلِ
   ثابت ندارد: «روزانه یک بار» و «روزانه یک‌بار» و «روزانه 1 بار» همه
   یک چیزند. نیم‌فاصله و فاصله‌های اضافه و رقم‌های فارسی را یکسان
   می‌کنیم و بعد می‌سنجیم.
   ترتیبِ سنجه‌ها مهم است: «شش ماه» و «چهارماه» پیش از «ماه» می‌آیند،
   وگرنه هر سه ماهانه حساب می‌شدند. */
function scheduleClass(v){
  let s = String(v == null ? "" : v)
    .replace(/\u200c/g, " ")                       /* نیم‌فاصله */
    .replace(/[۰-۹]/g, d => "۰۱۲۳۴۵۶۷۸۹".indexOf(d))
    .replace(/\s+/g, " ").trim();
  if(!s) return "sch-none";
  if(/روزانه|هر روز/.test(s))
    return /دو ?بار|2 ?بار|دوبار/.test(s) ? "sch-d2" : "sch-d1";
  if(/شش ?ماه|6 ?ماه/.test(s))   return "sch-m6";
  if(/چهار ?ماه|4 ?ماه/.test(s)) return "sch-m4";
  if(/ماهانه|1 ?ماه|هر ماه/.test(s)) return "sch-m1";
  return "sch-other";
}

function applyVmFilters(vm){
  return vm.filter(m=>{
    for(const key of Object.keys(vmFilters)){
      const filters = vmFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(m[key]==null?"":m[key]).toLowerCase();
      if(key==="schedule" || key==="storage"){
        // For select filters, check if value is in the selected list
        if(!filters.some(f=> f.toLowerCase()===val)) return false;
      } else {
        // For text filters, check if value includes the search term
        if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
      }
    }
    return true;
  });
}

function fillFilterOptions(selectEl, values, keepValue){
  const unique = [...new Set(values.filter(v=>v!=null && v!==""))];
  selectEl.innerHTML = `<option value="">همه</option>` + unique.map(v=>`<option value="${escapeHtml(v)}" ${v===keepValue?"selected":""}>${escapeHtml(v)}</option>`).join("");
}

/* ---------------- Multi-select filter dropdown widget ---------------- */

let msfPanelEl = null;
function ensureMsfPanel(){
  if(msfPanelEl) return msfPanelEl;
  msfPanelEl = document.createElement("div");
  msfPanelEl.className = "msf-panel";
  document.body.appendChild(msfPanelEl);
  document.addEventListener("click", (e)=>{
    if(msfPanelEl.classList.contains("open") && !msfPanelEl.contains(e.target) && !e.target.closest(".msf-btn")){
      closeMsfPanel();
    }
  });
  return msfPanelEl;
}
function closeMsfPanel(){
  if(!msfPanelEl) return;
  msfPanelEl.classList.remove("open");
  document.querySelectorAll(".msf-btn.open").forEach(b=>b.classList.remove("open"));
}

{{PART:multifilter}}
function updateEditableMode(section){
  const enabled = editMode[section];
  document.querySelectorAll(`[data-section="${section}"]`).forEach(td=>{
    td.contentEditable = enabled ? "true" : "false";
    td.style.opacity = enabled ? "1" : "0.7";
    td.style.cursor = enabled ? "text" : "default";
  });
}

/* حالتِ «تغییر» را از خودِ editMode می‌خوانَد، نه «false» ثابت.
   پیش از این updateEditableMode فقط از دستِ همان کلید صدا زده می‌شد؛
   پس هر بازسازیِ دیگرِ جدول — افزودنِ ردیف، حذفِ ردیف، خواندن از اکسل،
   رسیدنِ داده از سرور — خانه‌ها را دوباره قفل می‌کرد، در حالی که کلید
   هنوز روشن بود. کاربر کلید را می‌زد، یک ردیف می‌افزود، و دیگر هیچ
   خانه‌ای را نمی‌توانست ویرایش کند. */
function editableTd(value, idx, field, section, cls){
  const on = !!editMode[section];
  return `<td class="editable-cell${cls?' '+cls:''}" contenteditable="${on?'true':'false'}" data-idx="${idx}" data-field="${field}" data-section="${section}" style="opacity:${on?'1':'0.7'}; cursor:${on?'text':'default'};">${escapeHtml(value==null?"":value)}</td>`;
}

function renderServers(){
  const cardsWrap = document.getElementById("serverCards");
  const body = document.getElementById("serversBody");
  if(!cardsWrap || !body) return;
  const svToggle = document.getElementById("editToggleServers");
  if(svToggle) svToggle.checked = !!editMode.servers;

  const vmAll = (backupData && backupData.vm) || [];
  /* حجمِ کل یعنی هر دو با هم. اگر فقط vbk شمرده شود، کارت عددی
     می‌دهد که از آن‌چه روی استوریج نشسته کمتر است. */
  const sizeOf = m => (parseFloat(m.sizeUsed)||0) + (parseFloat(m.sizeVib)||0);
  const totalSize = vmAll.reduce((s,m)=>s+sizeOf(m),0);
  const byStorage = {};
  vmAll.forEach(m=>{ const k=m.storage||"نامشخص"; byStorage[k]=(byStorage[k]||0)+sizeOf(m); });
  const byScheduleCount = {};
  vmAll.forEach(m=>{ const k=m.schedule||"نامشخص"; byScheduleCount[k]=(byScheduleCount[k]||0)+1; });

  let dailySlots=0, dailyMarks=0, lastDate=null;
  Object.keys(dailyLog).forEach(group=>{
    (dailyLog[group]||[]).forEach(e=>{
      dailySlots++;
      if(e.done) dailyMarks++;
      const key = e.year*10000+e.month*100+e.day;
      if(!lastDate || key>lastDate.key) lastDate = {key, ...e};
    });
  });
  const dailyPct = dailySlots ? Math.round((dailyMarks/dailySlots)*100) : 0;

  cardsWrap.innerHTML = `
    <div class="stat plain"><div class="lbl">${navIcon('i-monitor')} تعداد سرورها</div><div class="val">${fa(vmAll.length)}</div></div>
    <div class="stat plain"><div class="lbl">${navIcon('i-server')} حجم کل (GB)</div><div class="val">${fa(Math.round(totalSize))}</div></div>
    <div class="stat ${dailyRateTone(dailyPct, vmAll.length)}"><div class="lbl">${navIcon('i-done')} نرخ موفقیت بکاپ روزانه</div><div class="val">${fa(dailyPct)}٪</div></div>
    <div class="stat plain"><div class="lbl">${navIcon('i-box')} گروه‌های زمان‌بندی</div><div class="val">${fa(Object.keys(byScheduleCount).length)}</div></div>
  `;

  const schedSel = document.getElementById("msfSchedule");
  const storSel = document.getElementById("msfStorage");
  if(schedSel) renderMultiFilter(schedSel, vmAll.map(m=>m.schedule), vmFilters, "schedule", renderServers);
  if(storSel) renderMultiFilter(storSel, vmAll.map(m=>m.storage), vmFilters, "storage", renderServers);

  const vm = applyVmFilters(vmAll);
  const bodyRows = vm.map((m)=>{
    const idx = vmAll.indexOf(m);
    return `
    <tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(m.server, idx, "server", "servers")}
      ${editableTd(m.location, idx, "location", "servers")}
      ${editableTd(m.sizeUsed, idx, "sizeUsed", "servers")}
      ${editableTd(m.sizeVib, idx, "sizeVib", "servers")}
      ${editableTd(m.schedule, idx, "schedule", "servers", "sch " + scheduleClass(m.schedule))}
      ${editableTd(m.lastRestore, idx, "lastRestore", "servers")}
      ${editableTd(m.lastFullBackup, idx, "lastFullBackup", "servers")}
      ${editableTd(m.storage, idx, "storage", "servers")}
      <td class="sv-acts">${ROWNOTE.btn(!!(m.note||"").trim(), { "data-note-server": idx }, "یادداشتِ فنیِ این سرور")}<button class="btn-del" data-remove-server="${idx}" ${editMode.servers?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newServerName" placeholder="نام سرور" style="width:100%;"></td>
      <td><input type="text" id="newServerLocation" placeholder="IP/محل" style="width:100%;"></td>
      <td><input type="number" id="newServerSize" placeholder="vbk" style="width:100%;"></td>
      <td><input type="number" id="newServerSizeVib" placeholder="vib" style="width:100%;"></td>
      <td><input type="text" id="newServerSchedule" placeholder="روزانه یک بار" list="scheduleOptions" style="width:100%;"></td>
      <td colspan="2"><input type="text" id="newServerTime" placeholder="زمان بکاپ" style="width:100%;"></td>
      <td><input type="text" id="newServerStorage" placeholder="Storage-01" style="width:100%;"></td>
      <td><button class="btn btn-brass" id="addServerBtn" style="padding:4px 8px; font-size:12px;">افزودن</button></td>
    </tr>
    <datalist id="scheduleOptions">${SCHEDULE_OPTIONS.map(o=>`<option value="${o}">`).join("")}</datalist>
  `;

  body.innerHTML = (bodyRows || `<tr><td colspan="10" style="color:var(--ink-faint);">موردی با این فیلتر پیدا نشد</td></tr>`) + addRow;
  /* ستونی که در فایل بود و ما نمی‌شناختیم، این‌جا به جدول می‌چسبد —
     به همان ترتیبی که ردیف‌ها کشیده شده‌اند. */
  XMap.paintExtras(body.closest("table"), bodyRows ? vm : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      commitServerCell(parseInt(td.getAttribute("data-idx")), td.getAttribute("data-field"), td.textContent.trim());
    });
  });
  /* یادداشتِ فنیِ سرور: چه می‌کند، چطور ری‌استارت می‌شود، به چه
     چیزی وابسته است. سرِ شب که چیزی خراب می‌شود، حافظه کار نمی‌کند. */
  body.querySelectorAll("[data-note-server]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-note-server"), 10);
      const m = (backupData.vm||[])[i];
      if(!m) return;
      ROWNOTE.open({
        title: "یادداشتِ فنی — " + (m.server || "سرور"),
        text: m.note || "",
        onSave: v=>{ m.note = v; saveServersSheet(); renderServers(); }
      });
    });
  });
  body.querySelectorAll("[data-remove-server]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-server"));
      const nm = ((backupData.vm[i]||{}).server || "").trim();
      delRow(backupData.vm, i, nm ? `سرورِ «${nm}»` : "این سرور",
        ()=>{ saveServersSheet(); renderServers(); });
    });
  });
  const addBtn = document.getElementById("addServerBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const server = document.getElementById("newServerName").value.trim();
    if(!server){ alert("نام سرور را وارد کنید."); return; }
    addServerRow({
      server, location: document.getElementById("newServerLocation").value.trim(),
      size: document.getElementById("newServerSize").value,
      sizeUsed: document.getElementById("newServerSize").value,
      sizeVib: document.getElementById("newServerSizeVib").value,
      schedule: document.getElementById("newServerSchedule").value.trim(),
      time: document.getElementById("newServerTime").value.trim(),
      storage: document.getElementById("newServerStorage").value.trim()
    });
  });

  document.getElementById("dailySlotsTxt").textContent = fa(dailySlots);
  document.getElementById("dailyMarksTxt").textContent = fa(dailyMarks);
  document.getElementById("dailyPctTxt").textContent = fa(dailyPct)+"٪";
  document.getElementById("lastBackupDateTxt").textContent = lastDate ? `${fa(lastDate.year)}/${fa(lastDate.month)}/${fa(lastDate.day)}` : "-";

  renderDailyCalendar();

  destroyChart("schedule");
  destroyChart("storage");
  if(!chartsReady()) return;
  try{
    charts.schedule = new Chart(document.getElementById("chartSchedule"), {
      type:"bar",
      data:{ labels:Object.keys(byScheduleCount), datasets:[{ data:Object.values(byScheduleCount), backgroundColor:chartTone().cat[0], hoverBackgroundColor:chartHover([chartTone().cat[0]])[0], borderRadius:4 }] },
      options:{ indexAxis:"y", plugins:{legend:{display:false}, tooltip:{bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+fa(ctx.parsed.x)+" سرور"}}}, scales:{ x:{ticks:{callback:v=>fa(v), precision:0}}, y:{ticks:{font:{family:"Vazirmatn, Tahoma, Arial, sans-serif", size:11}}} } }
    });
    charts.storage = new Chart(document.getElementById("chartStorage"), {
      type:"doughnut",
      data:{ labels:Object.keys(byStorage), datasets:[{ data:Object.values(byStorage).map(v=>Math.round(v)), backgroundColor:chartTone().cat, hoverBackgroundColor:chartHover(chartTone().cat), hoverOffset:12, borderColor:chartTone().surface, borderWidth:2 }] },
      options:{ layout:{padding:14}, cutout:"58%", plugins:{legend:{position:"bottom", labels:{font:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}}}, tooltip:{bodyFont:{family:"Vazirmatn, Tahoma, Arial, sans-serif"}, callbacks:{label:(ctx)=>" "+ctx.label+": "+fa(ctx.parsed)+" GB"}}} }
    });
  }catch(e){ /* charts optional here */ }
}

function renderDailyCalendar(){
  const wrap = document.getElementById("dailyRibbonTables");
  if(!wrap) return;

  const blocks = Object.keys(dailyLog).map(group=>{
    const sel = dailyCalSel[group] || (dailyCalSel[group] = currentJalaliYM());
    const nDays = daysInJalaliMonth(sel.year, sel.month);
    const cells = Array.from({length:nDays}, (_,i)=>{
      const day = i+1;
      const e = getDailyEntry(group, sel.year, sel.month, day);
      const done = !!(e && e.done);
      return `<button type="button" class="cal-day ${done?'done':''}" data-group="${escapeHtml(group)}" data-y="${sel.year}" data-m="${sel.month}" data-d="${day}" title="${fa(sel.year)}/${fa(sel.month)}/${fa(day)}">${fa(day)}</button>`;
    }).join("");
    const doneCount = Array.from({length:nDays}, (_,i)=> getDailyEntry(group, sel.year, sel.month, i+1)).filter(e=>e&&e.done).length;
    return `
      <div class="cal-block">
        <div class="cal-head">
          <h4>${escapeHtml(group)}</h4>
          <div class="cal-nav">
            <button type="button" class="cal-nav-btn" data-nav="${escapeHtml(group)}|-1">‹</button>
            <span class="cal-label">${JALALI_MONTH_NAMES[sel.month-1]} ${fa(sel.year)}</span>
            <button type="button" class="cal-nav-btn" data-nav="${escapeHtml(group)}|1">›</button>
          </div>
          <span class="cal-count">${fa(doneCount)} / ${fa(nDays)} روز موفق</span>
        </div>
        <div class="cal-grid">${cells}</div>
      </div>`;
  }).join("");

  wrap.innerHTML = blocks || `<p style="color:var(--ink-faint); font-size:12.5px;">داده‌ای برای نمایش نیست.</p>`;

  wrap.querySelectorAll(".cal-day").forEach(btn=>{
    btn.addEventListener("click", ()=> toggleCalendarDay(
      btn.getAttribute("data-group"),
      parseInt(btn.getAttribute("data-y")),
      parseInt(btn.getAttribute("data-m")),
      parseInt(btn.getAttribute("data-d"))
    ));
  });
  wrap.querySelectorAll("[data-nav]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const [group, delta] = btn.getAttribute("data-nav").split("|");
      shiftDailyCalMonth(group, parseInt(delta));
    });
  });
}

function setupServers(){
  /* در کارتابلِ عمومی این نما وجود ندارد */
  if(!document.getElementById("refreshExcelBtn")) return;
  document.getElementById("refreshExcelBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".col-filter").forEach(el=>{
    const evt = el.tagName==="SELECT" ? "change" : "input";
    el.addEventListener(evt, ()=>{
      if(el.tagName==="SELECT"){
        // For select (possibly multiple), get selected values
        vmFilters[el.getAttribute("data-key")] = Array.from(el.selectedOptions).map(o=>o.value).filter(v=>v!=="");
      } else {
        // For text input
        vmFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      }
      renderServers();
    });
  });
  const delToggle = document.getElementById("editToggleServers");
  if(delToggle) delToggle.addEventListener("change", ()=>{
    editMode.servers = delToggle.checked;
    renderServers();
    updateEditableMode("servers");
  });
}

/* ---------------- Rendering: Companies ---------------- */

const TYPE_LABELS_FA = { "Remote":"ریموت", "Person":"حضوری", "Remote+Person":"ریموت + حضوری" };
const TYPE_OPTIONS = ["Remote","Person","Remote+Person"];

function commitCompanyVisitCell(name, idx, field, value){
  if(!companiesData || !companiesData.companies[name] || !companiesData.companies[name][idx]) return;
  /* بازدیدِ بی‌تاریخ بازدید نیست: در فهرست یک ردیفِ خالی می‌ماند، در
     شمارش یکی اضافه می‌کند و در نمودارِ نوع یک «نامشخص» می‌سازد.
     دکمهٔ ＋ جلویش را می‌گرفت ولی ویرایشِ درجا نه — خانه را که خالی
     می‌کردی، خالی ذخیره می‌شد. */
  if(field === "dateStr" && !String(value||"").trim()){
    alert("تاریخ بازدید نمی‌تواند خالی بماند. اگر این بازدید اشتباه ثبت شده، با ✕ حذفش کنید.");
    renderCompanies();
    return;
  }
  /* عددِ لاتین در این بخش نمی‌مانَد: هر چه نوشته شود (یا از فایلِ
     اکسل بیاید) با رقمِ فارسی ذخیره می‌شود، تا جدول یک‌دست باشد و
     ردیفی که از اکسل آمده با ردیفی که دستی نوشته شده فرق نکند. */
  companiesData.companies[name][idx][field] =
    (field === "dateStr" || field === "time") ? fa(value) : value;
  saveCompaniesSheet();
}

function renderCompanies(){
  const wrap = document.getElementById("companiesWrap");
  if(!wrap) return;

  const names = companiesData ? Object.keys(companiesData.companies) : [];
  /* ردیف‌هایی که از قبل با رقمِ لاتین ذخیره شده‌اند همین‌جا یک‌دست
     می‌شوند — وگرنه جدول نصف فارسی و نصف لاتین می‌مانَد و ترتیبِ
     تاریخ‌ها هم به هم می‌ریزد (رقمِ لاتین پیش از فارسی می‌نشیند). */
  names.forEach(n=>{
    (companiesData.companies[n]||[]).forEach(e=>{
      if(/[0-9]/.test(e.dateStr||"")) e.dateStr = fa(e.dateStr);
      if(/[0-9]/.test(e.time||"")) e.time = fa(e.time);
    });
  });
  const panels = names.map(name=>{
    const isEditable = !!editModeCompanies[name];
    const entries = companiesData.companies[name] || [];
    const total = entries.length;
    const byType = {};
    entries.forEach(e=>{ const k=e.type||"نامشخص"; byType[k]=(byType[k]||0)+1; });
    const last = entries[entries.length-1];
    const rows = [...entries].reverse().map(e=>{
      const idx = entries.indexOf(e);
      const typeOptions = TYPE_OPTIONS.map(o=>`<option value="${o}" ${o===e.type?"selected":""}>${TYPE_LABELS_FA[o]}</option>`).join("");
      return `
      <tr>
        <td class="editable-cell" contenteditable="${isEditable?'true':'false'}" data-section="companies" data-company="${escapeHtml(name)}" data-idx="${idx}" data-field="dateStr" style="opacity:${isEditable?'1':'0.7'}; cursor:${isEditable?'text':'default'};">${fa(escapeHtml(e.dateStr))}</td>
        <td class="editable-cell" contenteditable="${isEditable?'true':'false'}" data-section="companies" data-company="${escapeHtml(name)}" data-idx="${idx}" data-field="time" style="opacity:${isEditable?'1':'0.7'}; cursor:${isEditable?'text':'default'};">${fa(escapeHtml(e.time))}</td>
        <td><select class="visit-type-select" aria-label="نوعِ بازدید" data-company="${escapeHtml(name)}" data-idx="${idx}" ${isEditable?'':'disabled'}>${typeOptions}</select></td>
        <td class="rn-cell">${ROWNOTE.btn(!!(e.note||"").trim(), {
          "data-note-company": escapeHtml(name), "data-note-idx": idx })}</td>
        <td><button class="btn-del" data-remove-visit="${escapeHtml(name)}|${idx}" ${isEditable?'':'disabled'} title="حذف">✕</button></td>
      </tr>`;
    }).join("");
    const typeChips = Object.entries(byType).map(([k,v])=>
      `<span class="badge doing" style="margin-inline-end:6px;">${escapeHtml(TYPE_LABELS_FA[k]||k)}: ${fa(v)}</span>`).join("");
    return `
      <div class="panel" style="margin-bottom:16px;">
        <h3><svg class="h-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> ${fa(escapeHtml(name))}</h3>
        <div style="display:flex; gap:18px; flex-wrap:wrap; align-items:center; margin-bottom:12px; font-size:12.5px;">
          <span><b>${fa(total)}</b> بازدید ثبت‌شده</span>
          <span>آخرین بازدید: <b>${last? fa(escapeHtml(last.dateStr)) : "—"}</b></span>
          <span>${typeChips}</span>
        </div>
        <div class="tbl-wrap visits-wrap" style="max-height:280px; overflow-y:auto;">
          <table class="company-visits-table">
            <colgroup>
              <col style="width:20%;"><col style="width:17%;"><col style="width:31%;">
              <col style="width:12%;"><col style="width:20%;">
            </colgroup>
            <thead><tr>
              <th>تاریخ</th><th>مدت زمان</th><th>نوع</th>
              <th title="برای هر بازدید می‌توانید توضیح بنویسید">توضیحات</th>
              <th>
                <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر برای این شرکت">
                  <span class="edit-switch"><input type="checkbox" class="edit-toggle-company" data-company="${escapeHtml(name)}" ${isEditable?'checked':''}><span class="track"></span></span>
                  حذف/تغییر
                </label>
              </th>
            </tr></thead>
            <tbody data-rd="companyVisits" data-company="${escapeHtml(name)}">${rows || '<tr><td colspan="4" style="color:var(--ink-faint);">داده‌ای نیست</td></tr>'}</tbody>
          </table>
        </div>
        <div class="visit-add-bar">
          <input type="text" class="new-visit-date" data-company="${escapeHtml(name)}" placeholder="تاریخ — ۱۴۰۵.۰۵.۲۰" style="width:160px;">
          <input type="text" class="new-visit-time" data-company="${escapeHtml(name)}" placeholder="مدت — ۳۰m" style="width:130px;">
          <select class="new-visit-type" aria-label="نوعِ بازدیدِ تازه" data-company="${escapeHtml(name)}" style="width:70px;">${TYPE_OPTIONS.map(o=>`<option value="${o}">${TYPE_LABELS_FA[o]}</option>`).join("")}</select>
          <button class="btn btn-brass btn-sm" data-add-visit="${escapeHtml(name)}">＋</button>
        </div>
      </div>`;
  }).join("");

  wrap.innerHTML = panels + `
    <div class="new-company-card">
      <span style="font-size:13px; color:var(--ink-soft);"><svg class="st-ic ic-building" aria-hidden="true"><use href="#i-building"></use></svg> شرکت جدید:</span>
      <input type="text" id="newCompanyName" placeholder="نام شرکت را وارد کنید...">
      <button class="btn btn-brass btn-sm" id="addCompanyBtn">＋ افزودن شرکت</button>
    </div>`;

  wrap.querySelectorAll("[data-add-visit]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const name = btn.getAttribute("data-add-visit");
      const dateStr = wrap.querySelector(`.new-visit-date[data-company="${name}"]`).value.trim();
      const time = wrap.querySelector(`.new-visit-time[data-company="${name}"]`).value.trim();
      const type = wrap.querySelector(`.new-visit-type[data-company="${name}"]`).value;
      if(!dateStr){ alert("تاریخ بازدید را وارد کنید."); return; }
      addCompanyVisit(name, dateStr, time, type);
    });
  });
  wrap.querySelectorAll("[data-remove-visit]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const [name, idx] = btn.getAttribute("data-remove-visit").split("|");
      removeCompanyVisit(name, parseInt(idx));
    });
  });
  wrap.querySelectorAll(".editable-cell[data-section=\"companies\"]").forEach(td=>{
    td.addEventListener("blur", ()=>{
      commitCompanyVisitCell(td.getAttribute("data-company"), parseInt(td.getAttribute("data-idx")), td.getAttribute("data-field"), td.textContent.trim());
    });
  });
  wrap.querySelectorAll(".visit-type-select").forEach(sel=>{
    sel.addEventListener("change", ()=>{
      commitCompanyVisitCell(sel.getAttribute("data-company"), parseInt(sel.getAttribute("data-idx")), "type", sel.value);
      renderCompanies();
    });
  });
  /* مدادِ هر ردیف. برخلافِ بقیهٔ خانه‌ها، به «حذف/تغییر» بند نیست:
     نوشتنِ توضیح کارِ خطرناکی نیست و اگر پشتِ همان کلید باشد، کسی
     سراغش نمی‌رود. */
  wrap.querySelectorAll(".rn-btn[data-note-company]").forEach(b=>{
    b.addEventListener("click", ()=>{
      const name = b.getAttribute("data-note-company");
      const idx  = parseInt(b.getAttribute("data-note-idx"), 10);
      const row  = companiesData && companiesData.companies[name]
                 ? companiesData.companies[name][idx] : null;
      if(!row) return;
      ROWNOTE.open({
        title: "توضیحاتِ بازدید — " + name + "، " + (row.dateStr || "بی‌تاریخ"),
        text: row.note || "",
        onSave: v=>{
          commitCompanyVisitCell(name, idx, "note", v);
          renderCompanies();
        }
      });
    });
  });

  wrap.querySelectorAll(".edit-toggle-company").forEach(cb=>{
    cb.addEventListener("change", ()=>{
      const company = cb.getAttribute("data-company");
      editModeCompanies[company] = cb.checked;
      renderCompanies();
    });
  });
  const addCompanyBtn = document.getElementById("addCompanyBtn");
  if(addCompanyBtn) addCompanyBtn.addEventListener("click", ()=>{
    const name = document.getElementById("newCompanyName").value.trim();
    if(!name){ alert("نام شرکت را وارد کنید."); return; }
    addNewCompany(name);
  });
}

function setupCompanies(){
  /* در کارتابلِ عمومی این نما وجود ندارد */
  if(!document.getElementById("refreshDateBtn")) return;
  document.getElementById("refreshDateBtn").addEventListener("click", loadDatabase);
}

/* ---------------- Rendering: MVPN ---------------- */

/* ترتیبِ این دو شرط مهم است و یک بار اشتباه بود.
   مرحلهٔ واقعیِ یکی از خط‌ها این است:
     «حذف شود-از شرکت دیگه براشون فعال شده»
   چون «فعال شده» اول بررسی می‌شد، این خط سبزِ «فعال» می‌گرفت و در
   کارتِ بالا هم جزوِ فعال‌ها شمرده می‌شد — یعنی کل ۳۹، فعال ۳۹ و
   حذف‌شونده ۱، که با هم نمی‌خواند. «حذف» حرفِ آخر را می‌زند. */
function mvpnIsRemoved(stage){ return String(stage||"").includes("حذف"); }
function mvpnIsActive(stage){
  return !mvpnIsRemoved(stage) && String(stage||"").includes("فعال شده");
}
function stageBadgeClass(stage){
  if(mvpnIsRemoved(stage)) return "todo";
  if(mvpnIsActive(stage))  return "done";
  return "doing";
}

function applyMvpnFilters(lines){
  return lines.filter(l=>{
    for(const key of Object.keys(mvpnFilters)){
      const filters = mvpnFilters[key];
      if(!filters || filters.length===0) continue;
      const val = String(l[key]||"").toLowerCase();
      if(key==="stage" || key==="plan"){
        if(!filters.some(f=> f.toLowerCase()===val)) return false;
      } else {
        if(!filters.some(f=> val.includes(f.toLowerCase()))) return false;
      }
    }
    return true;
  });
}

function renderMvpn(){
  const cardsWrap = document.getElementById("mvpnCards");
  const body = document.getElementById("mvpnBody");
  if(!cardsWrap || !body) return;
  const mvToggle = document.getElementById("editToggleMvpn");
  if(mvToggle) mvToggle.checked = !!editMode.mvpn;

  const all = (mvpnData && mvpnData.lines) || [];
  const activeCount = all.filter(l=> mvpnIsActive(l.stage)).length;
  const removeCount = all.filter(l=> mvpnIsRemoved(l.stage)).length;

  cardsWrap.innerHTML = `
    <div class="stat plain"><div class="lbl">${navIcon('i-phone')} کل خطوط</div><div class="val">${fa(all.length)}</div></div>
    <div class="stat plain"><div class="lbl">${navIcon('i-done')} فعال</div><div class="val">${fa(activeCount)}</div></div>
    <div class="stat ${removeCount ? 'red' : 'plain'}"><div class="lbl">${navIcon('i-trash')} حذف‌شونده</div><div class="val">${fa(removeCount)}</div></div>
  `;

  const stageSel = document.getElementById("msfStage");
  const planSel = document.getElementById("msfPlan");
  if(stageSel) renderMultiFilter(stageSel, all.map(l=>l.stage), mvpnFilters, "stage", renderMvpn);
  if(planSel) renderMultiFilter(planSel, all.map(l=>l.plan), mvpnFilters, "plan", renderMvpn);

  const lines = applyMvpnFilters(all);
  const bodyRows = lines.map((l)=>{
    const idx = all.indexOf(l);
    return `
    <tr>
      <td>${fa(idx+1)}</td>
      ${editableTd(l.phone, idx, "phone", "mvpn")}
      ${editableTd(l.owner, idx, "owner", "mvpn")}
      <td><span class="badge ${stageBadgeClass(l.stage)}">${escapeHtml(l.stage)}</span></td>
      ${editableTd(l.ext, idx, "ext", "mvpn")}
      ${editableTd(l.plan, idx, "plan", "mvpn")}
      <td><button class="btn-del" data-remove-mvpn="${idx}" ${editMode.mvpn?'':'disabled'} title="حذف">✕</button></td>
    </tr>`;
  }).join("");

  const addRow = `
    <tr class="add-row">
      <td>＋</td>
      <td><input type="text" id="newMvpnPhone" placeholder="09xxxxxxxxx" style="width:100%;"></td>
      <td><input type="text" id="newMvpnOwner" placeholder="نام مالک" style="width:100%;"></td>
      <td><input type="text" id="newMvpnStage" placeholder="فعال شده" style="width:100%;"></td>
      <td><input type="text" id="newMvpnExt" placeholder="داخلی" style="width:100%;"></td>
      <td><input type="text" id="newMvpnPlan" placeholder="طرح" style="width:100%;"></td>
      <td><button class="btn btn-brass" id="addMvpnBtn" style="padding:4px 8px; font-size:12px;">افزودن</button></td>
    </tr>`;

  body.innerHTML = (bodyRows || `<tr><td colspan="6" style="color:var(--ink-faint);">موردی با این فیلتر پیدا نشد</td></tr>`) + addRow;
  XMap.paintExtras(body.closest("table"), bodyRows ? lines : []);

  body.querySelectorAll(".editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      commitMvpnCell(parseInt(td.getAttribute("data-idx")), td.getAttribute("data-field"), td.textContent.trim());
    });
  });
  body.querySelectorAll("[data-remove-mvpn]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const i = parseInt(btn.getAttribute("data-remove-mvpn"));
      const nm = ((mvpnData.lines[i]||{}).phone || "").trim();
      delRow(mvpnData.lines, i, nm ? `خطِ «${nm}»` : "این خط",
        ()=>{ saveMvpnSheet(); renderMvpn(); });
    });
  });
  const addBtn = document.getElementById("addMvpnBtn");
  if(addBtn) addBtn.addEventListener("click", ()=>{
    const phone = document.getElementById("newMvpnPhone").value.trim();
    if(!phone){ alert("شماره تماس را وارد کنید."); return; }
    addMvpnLine({
      phone, owner: document.getElementById("newMvpnOwner").value.trim(),
      stage: document.getElementById("newMvpnStage").value.trim(),
      ext: document.getElementById("newMvpnExt").value.trim(),
      plan: document.getElementById("newMvpnPlan").value.trim()
    });
  });
}

function setupMvpn(){
  /* در کارتابلِ عمومی این نما وجود ندارد */
  if(!document.getElementById("refreshMvpnBtn")) return;
  document.getElementById("refreshMvpnBtn").addEventListener("click", loadDatabase);
  document.querySelectorAll(".mvpn-filter").forEach(el=>{
    const evt = el.tagName==="SELECT" ? "change" : "input";
    el.addEventListener(evt, ()=>{
      if(el.tagName==="SELECT"){
        // For select (possibly multiple), get selected values
        mvpnFilters[el.getAttribute("data-key")] = Array.from(el.selectedOptions).map(o=>o.value).filter(v=>v!=="");
      } else {
        // For text input
        mvpnFilters[el.getAttribute("data-key")] = [el.value].filter(v=>v.trim()!=="");
      }
      renderMvpn();
    });
  });
  const delToggle = document.getElementById("editToggleMvpn");
  if(delToggle) delToggle.addEventListener("change", ()=>{
    editMode.mvpn = delToggle.checked;
    renderMvpn();
    updateEditableMode("mvpn");
  });
}

/* ---------------- Rendering: Remote checklist ---------------- */

function removeRemoteServer(server){
  if(!remoteBackupData) return;
  /* این یکی دو چیز می‌برد: ردیفِ سرور، و تیک‌هایی که برایش ثبت
     شده. برگرداندنش باید هر دو را برگرداند، وگرنه سرور برمی‌گردد
     و کارِ ثبت‌شده‌اش نه — که بدتر از نبودنش است. */
  const at = remoteBackupData.roster.findIndex(m=>m.server===server);
  if(at < 0) return;
  ASKDEL(`سرورِ «${server}»`, ()=>{
    const row = remoteBackupData.roster[at];
    if(!row || row.server !== server) return;
    const ticks = state.remoteChecks[server];
    remoteBackupData.roster.splice(at,1);
    delete state.remoteChecks[server];
    const after = ()=>{ saveRemoteChecklistSheet(); scheduleSave(); renderRemoteChecklist(); };
    after();
    try{
      UNDO.show(`سرورِ «${server}» حذف شد`, ()=>{
        remoteBackupData.roster.splice(at, 0, row);
        if(ticks !== undefined) state.remoteChecks[server] = ticks;
        after();
      });
    }catch(e){ console.error('[حذفِ سرورِ ریموت]', e); }
  });
}

function commitRemoteServerName(oldServer, newServer){
  if(!remoteBackupData || !newServer || newServer===oldServer) return;
  const m = remoteBackupData.roster.find(r=>r.server===oldServer);
  if(!m) return;
  if(remoteBackupData.roster.some(r=>r.server===newServer)){
    alert("سروری با این نام از قبل هست.");
    renderRemoteChecklist();
    return;
  }
  m.server = newServer;
  if(state.remoteChecks[oldServer]){
    state.remoteChecks[newServer] = state.remoteChecks[oldServer];
    delete state.remoteChecks[oldServer];
  }
  saveRemoteChecklistSheet();
  scheduleSave();
  renderRemoteChecklist();
}

function renderRemoteChecklist(){
  const wrap = document.getElementById("remoteChecklistWrap");
  if(!wrap) return;
  const roster = (remoteBackupData && remoteBackupData.roster) || [];
  const days = state.remoteCheckDates.length;
  const dayHeaders = Array.from({length:days}, (_,i)=>
    `<th><div class="remote-day-head">
      <input type="text" class="remote-date-header" data-idx="${i}" value="${escapeHtml(state.remoteCheckDates[i]||'')}" placeholder="${fa(i+1)}" ${editMode.remote?'':'disabled'}>
      <button type="button" class="remote-day-del" data-remove-day="${i}" ${editMode.remote?'':'disabled'} title="حذف این روز">✕</button>
    </div></th>`
  ).join("");
  const rows = roster.map(m=>{
    const checks = state.remoteChecks[m.server] || {};
    const count = Object.values(checks).filter(Boolean).length;
    const cells = Array.from({length:days}, (_,i)=>{
      const d = i+1;
      const on = !!checks[d];
      /* ۴۵ دکمه در این جدول بود و هیچ‌کدام نامی نداشتند: متنشان یا
         «✓» بود یا هیچ، پس صفحه‌خوان فقط می‌گفت «دکمه». حالا هرکدام
         می‌گوید مالِ کدام سرور و کدام روز است، و aria-pressed وضعش
         را — چون این دکمه نیست، کلیدِ دو حالته است. */
      const nm = `${m.server} — روز ${fa(d)}`;
      return `<td><button type="button" class="day-toggle ${on?'checked':''}" data-server="${escapeHtml(m.server)}" data-day="${d}" aria-pressed="${on?'true':'false'}" aria-label="${escapeHtml(nm)}" title="${escapeHtml(nm)}">${on?'✓':''}</button></td>`;
    }).join("");
    return `<tr data-idx="${roster.indexOf(m)}"><td class="server-name editable-cell" contenteditable="${editMode.remote?'true':'false'}" data-section="remote" data-server="${escapeHtml(m.server)}" style="opacity:${editMode.remote?'1':'0.85'}; cursor:${editMode.remote?'text':'default'};">${escapeHtml(m.server)}</td>${cells}<td class="remote-count-cell">${fa(count)}/${fa(days)}</td><td><button class="btn-del" data-remove-remote="${escapeHtml(m.server)}" ${editMode.remote?'':'disabled'} title="حذف">✕</button></td></tr>`;
  }).join("");

  wrap.innerHTML = `
    <div class="remote-grid-wrap tbl-wrap">
      <table class="remote-grid">
        <thead><tr>
          <th style="position:sticky; right:0; min-width:180px;">سرور</th>${dayHeaders}<th>تعداد</th>
          <th style="width:70px;">
            <label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">
              <span class="edit-switch"><input type="checkbox" id="editToggleRemote"><span class="track"></span></span>
              حذف/تغییر
            </label>
          </th>
        </tr></thead>
        <tbody id="remoteBody">${rows || `<tr><td colspan="${days+3}" style="color:var(--ink-faint);">فهرستی ثبت نشده — از فرم پایین سرور اضافه کنید.</td></tr>`}</tbody>
      </table>
    </div>
    <div class="visit-add-bar" style="margin-top:12px;">
      <input type="text" id="newRemoteServer" placeholder="نام سرور — مثل: قیر هرمزگان - 192.168.1.10" style="width:280px;">
      <button class="btn btn-brass btn-sm" id="addRemoteServerBtn">＋ افزودن سرور</button>
      <button class="btn btn-ghost btn-sm" id="addRemoteDayBtn">＋ افزودن روز</button>
    </div>`;

  wrap.querySelectorAll(".remote-date-header").forEach(inp=>{
    inp.addEventListener("input", ()=>{
      const idx = parseInt(inp.getAttribute("data-idx"));
      state.remoteCheckDates[idx] = inp.value;
      scheduleSave();
      saveRemoteChecklistSheet();
    });
  });

  wrap.querySelectorAll("[data-remove-day]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      if(!editMode.remote) return;
      const idx = parseInt(btn.getAttribute("data-remove-day"));
      removeRemoteDay(idx);
    });
  });

  wrap.querySelectorAll(".server-name.editable-cell").forEach(td=>{
    td.addEventListener("blur", ()=>{
      commitRemoteServerName(td.getAttribute("data-server"), td.textContent.trim());
    });
  });

  wrap.querySelectorAll("[data-remove-remote]").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      removeRemoteServer(btn.getAttribute("data-remove-remote"));
    });
  });

  const delToggle = document.getElementById("editToggleRemote");
  if(delToggle){
    delToggle.checked = !!editMode.remote;
    delToggle.addEventListener("change", ()=>{
      editMode.remote = delToggle.checked;
      renderRemoteChecklist();
    });
  }

  wrap.querySelectorAll(".day-toggle").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      const server = btn.getAttribute("data-server");
      const day = btn.getAttribute("data-day");
      if(!state.remoteChecks[server]) state.remoteChecks[server] = {};
      state.remoteChecks[server][day] = !state.remoteChecks[server][day];
      // به‌جای بازسازی کامل جدول (که باعث می‌شد اسکرول افقی جدول ناگهان به ابتدا برگردد
      // و ظاهراً «چپ‌وراست» شود)، فقط همین دکمه و شمارنده‌ی همان ردیف به‌روزرسانی می‌شود.
      const isOn = !!state.remoteChecks[server][day];
      btn.classList.toggle("checked", isOn);
      btn.textContent = isOn ? "✓" : "";
      const row = btn.closest("tr");
      if(row){
        const days = state.remoteCheckDates.length;
        const checks = state.remoteChecks[server] || {};
        const count = Object.values(checks).filter(Boolean).length;
        const countCell = row.children[row.children.length-2];
        if(countCell) countCell.textContent = fa(count)+"/"+fa(days);
      }
      scheduleSave();
      saveRemoteChecklistSheet();
    });
  });

  const addServerBtn = document.getElementById("addRemoteServerBtn");
  if(addServerBtn) addServerBtn.addEventListener("click", ()=>{
    const server = document.getElementById("newRemoteServer").value.trim();
    if(!server){ alert("نام سرور را وارد کنید."); return; }
    addRemoteServer(server);
  });
  const addDayBtn = document.getElementById("addRemoteDayBtn");
  if(addDayBtn) addDayBtn.addEventListener("click", ()=> addRemoteDay(""));
}

function setupRemote(){
  /* در کارتابلِ عمومی این نما وجود ندارد */
  if(!document.getElementById("refreshRemoteBtn")) return;
  document.getElementById("refreshRemoteBtn").addEventListener("click", loadDatabase);
}
{{PART:convert}}
{{PART:vault}}
function renderAll(){
  renderDashHero();
  renderCards();
  renderDeadlines();
  renderCharts();
  renderChecklist();
  renderDaily();
  renderRemindersBanner();
}

/* بعد از خواندن از فایل، هر جدولی که ممکن است عوض شده باشد از نو
   کشیده می‌شود — چه نمای باز باشد چه نباشد. تا دیروز فقط چهار تا از
   این‌ها صدا زده می‌شد و بقیه تا جابه‌جا شدنِ کاربر کهنه می‌ماندند. */
function refreshEverything(){
  const safe = f => { try{ if(typeof f === "function") f(); }catch(e){ console.error(e); } };
  safe(renderAll);
  safe(renderServers);
  safe(renderCompanies);
  safe(renderMvpn);
  safe(renderRemoteChecklist);
  safe(function(){ if(window.PING) PING.wire(); });
  safe(function(){ if(window.RESTORE) RESTORE.render(); });
  safe(function(){ if(window.SYSTEMS) SYSTEMS.render(); });
  safe(function(){ if(window.HEALTH) HEALTH.render(); });
  safe(function(){ if(window.LEDGER) LEDGER.renderAll(); });
  safe(function(){ if(window.STUDY) STUDY.render(); });
  safe(window.tableSizeSweep);
  safe(window.cellPopScan);
}
{{PART:noautofill}}
/* ---------------- نمودارهای داشبورد ----------------
   این دو فهرست تنها چیزی است که موتورِ «چیدنِ نمودارها» از کارتابل
   می‌خواهد: نمودارهای آماده‌اش، و جدول‌هایی که می‌شود از رویشان
   نمودار ساخت. موتور خودش در جزوِ chartcfg است و برای هر دو کارتابل
   یکی است. */
window.CHART_BUILT = [
  { id:"status",    canvas:"chartStatus",            label:"وضعیت وظایف ماه" },
  { id:"daily",     canvas:"chartDaily",             label:"وضعیت برنامه روزانه" },
  { id:"backup",    canvas:"chartBackupSuccessRate", label:"نرخ موفقیت بکاپ روزانه" },
  { id:"topco",     canvas:"chartTopCompanies",      label:"پربازدیدترین شرکت‌ها" },
  { id:"visittype", canvas:"chartVisitType",         label:"نسبت نوع بازدید شرکت‌ها" },
  { id:"mvpn",      canvas:"chartMvpnStage",         label:"وضعیت خطوط MVPN" },
  { id:"remote",    canvas:"chartRemoteStatus",      label:"وضعیت چک‌لیست ریموت" }
];

window.CHART_SRC = [
  { id:"tasks", label:"چک‌لیست ماهانه",
    rows:()=> (state && state.tasks) || [],
    fields:[{k:"category",label:"دسته‌بندی"},{k:"status",label:"وضعیت"},
            {k:"priority",label:"اولویت"},{k:"owner",label:"مسئول"},
            {k:"deadline",label:"روزِ مهلت"}],
    nums:[] },
  { id:"days", label:"برنامهٔ روزانه",
    rows:()=> (state && state.days) || [],
    fields:[{k:"status",label:"وضعیت"},{k:"company",label:"شرکت"},
            {k:"meet",label:"جلسه"},{k:"main",label:"کارِ اصلی"}],
    nums:[] },
  { id:"vm", label:"سرورها و بکاپ",
    rows:()=> (typeof backupData !== "undefined" && backupData && backupData.vm) || [],
    fields:[{k:"storage",label:"استوریج"},{k:"schedule",label:"زمان‌بندی"},
            {k:"location",label:"محل"},{k:"server",label:"نامِ سرور"}],
    nums:[{k:"sizeUsed",label:"حجمِ vbk"},{k:"sizeVib",label:"حجمِ vib"}] },
  { id:"mvpnlines", label:"خطوط MVPN",
    rows:()=> (typeof mvpnData !== "undefined" && mvpnData && mvpnData.lines) || [],
    fields:[{k:"stage",label:"مرحله"},{k:"owner",label:"تحویل‌گیرنده"},
            {k:"plan",label:"طرح"}],
    nums:[] }
];

/* ---------------- Navigation ---------------- */
function setupNav(){
  document.querySelectorAll(".navbtn").forEach(btn=>{
    btn.addEventListener("click", ()=>{
      document.querySelectorAll(".navbtn").forEach(b=>b.classList.remove("active"));
      btn.classList.add("active");
      const view = btn.getAttribute("data-view");
      document.querySelectorAll(".view").forEach(v=>v.classList.remove("active"));
      document.getElementById("view-"+view).classList.add("active");
      if(view==="dashboard"){ renderCharts(); renderRemindersBanner(); renderOverdueBar(); }
      if(view==="settings"){ renderChartSettings(); wireChartSettings(); }
      if(view==="servers"){ renderServers(); renderRemoteChecklist(); }
      if(view==="companies") renderCompanies();
      if(view==="mvpn") renderMvpn();
      if(view==="personal") renderPersonalView();
      if(view==="cal"){ try{ CAL.init(); CAL.render(); }catch(e){} }
      /* هر بار که باز می‌شود از نو می‌پرسد: گزارش هر ساعت عوض می‌شود و
         یک‌بار خواندن سرِ بارِ صفحه یعنی تا رفرشِ بعدی کهنه می‌ماند. */
      if(view==="veeam") loadVeeam();
      if(view==="portcheck"){ try{ PORTCHECK.wire(); }catch(e){} }
      if(view==="restore"){ try{ RESTORE.wire(); }catch(e){} }
      if(view==="systems"){ try{ SYSTEMS.wire(); }catch(e){} }
      if(view==="health"){ try{ HEALTH.wire(); }catch(e){} }
      if(view==="runbook"){ try{ RUNBOOK.wire(); }catch(e){} }
      if(view==="snip"){ try{ SNIP.wire(); }catch(e){} }
      if(view==="zip"){ try{ ZIPPER.wire(); }catch(e){} }
      if(view==="iban"){ try{ IBAN.wire(); }catch(e){} }
      /* قیمت‌ها فقط وقتی بیرون را می‌زنند که همین بخش باز باشد؛
         با رفتن از این‌جا تایمر همان لحظه می‌ایستد. */
      if(view==="rates"){ try{ RATES.open(); }catch(e){} }
      else { try{ RATES.stop(); }catch(e){} }
      /* هفت دفترِ تازه همه یک موتور دارند، پس یک خط بس است */
      if(window.LEDGER && LEDGER.has(view)) LEDGER.wire(view);
      if(view==="study"){ try{ STUDY.wire(); }catch(e){} }
    });
  });
}

{{PART:monthpopjs}}
function setupToolbar(){
  document.getElementById("addTaskBtn").addEventListener("click", ()=>{
    state.tasks.push({category:CATEGORIES[0], task:"وظیفه جدید", owner:"", deadline:1,
      status:"انجام نشده", priority:"متوسط", note:"",
      /* شناسه و ماهِ شروع، برای شمردنِ دوره‌های تکرار */
      rid:"t-"+Math.random().toString(36).slice(2,10), since: state.currentMonthKey || "", every:1});
    renderAll(); scheduleSave();
  });
  const bulk = document.getElementById("bulkAddBtn");
  if(bulk) bulk.addEventListener("click", ()=>{ if(window.BULKADD) BULKADD.open(); });
  const sortBtn = document.getElementById("sortTasksBtn");
  if(sortBtn) sortBtn.addEventListener("click", ()=>{ if(window.BULKADD) BULKADD.sortNow(); });
  document.getElementById("resetTasksBtn").addEventListener("click", ()=>{
    if(confirm("چک‌لیست به حالت پیش‌فرض بازنشانی شود؟ این کار قابل بازگشت نیست.")){
      state.tasks = deepClone(DEFAULT_STATE.tasks);
      renderAll(); scheduleSave();
    }
  });
  const addDayBtn = document.getElementById("addDayRowBtn");
  if(addDayBtn) addDayBtn.addEventListener("click", addDayRow);
}

function setupBackup(){
  document.getElementById("connectFolderBtn").addEventListener("click", connectFolder);
  /* نوشتن و خواندنِ فایلِ پشتیبان در هر دو کارتابل یکی است و در
     بخشِ مشترکِ bkfile نشسته. تا دیروز دو بار نوشته شده بود و
     نتیجه‌اش را دیدیم: یک باگ که باید دو جا درست می‌شد. */
  KBK_REDRAW = ()=>{ renderMeta(); renderAll(); };
  kbkWireButtons({
    fileName: "کارتابل-پشتیبان-" + new Date().toISOString().slice(0,10) + ".json",
    fullLabel: "همه‌چیز — برنامه، چک‌لیست، سرورها و تقویمِ بکاپ",
    halfLabel: "برنامه و چک‌لیست"
  });
}

/* =========================================================================
   ابزار تبدیل تاریخ و محاسبه‌ی فاصله‌ی بین دو تاریخ
   ========================================================================= */
function fillJalaliYearSelect(sel, curY){
  sel.innerHTML = "";
  for(let y=1370; y<=curY+10; y++) sel.innerHTML += `<option value="${y}" ${y===curY?"selected":""}>${fa(y)}</option>`;
}
function fillJalaliMonthSelect(sel, curM){
  sel.innerHTML = JALALI_MONTH_NAMES.map((m,i)=>`<option value="${i+1}" ${i+1===curM?"selected":""}>${m}</option>`).join("");
}
function formatJalaliLong(y,m,d){
  return `${fa(d)} ${JALALI_MONTH_NAMES[m-1]} ${fa(y)}`;
}
function formatGregorianLong(y,m,d){
  const names = ["January","February","March","April","May","June","July","August","September","October","November","December"];
  return `${d} ${names[m-1]} ${y}`;
}
{{PART:jalali}}
function dbSnapshot(){
  return {
    vm: backupData && backupData.vm || [],
    dailyLog: dailyLog,
    companies: companiesData && companiesData.companies || {},
    lines: mvpnData && mvpnData.lines || [],
    roster: remoteBackupData && remoteBackupData.roster || []
  };
}

/* ---------- منبع‌های «پروندهٔ طرف‌حساب» ----------
   شرکت‌ها این‌جا آرایه نیستند، یک شیء‌اند: نامِ شرکت کلید است و
   مقدارش فهرستِ بازدیدها. پس اول صافش می‌کنیم تا شکلِ همان ردیف‌هایی
   را بگیرد که پاره می‌فهمد. */
window.PARTY_SOURCES = function(){
  const visits = [];
  const cs = (companiesData && companiesData.companies) || {};
  Object.keys(cs).forEach(function(name){
    (cs[name] || []).forEach(function(v){
      visits.push({ company: name, dateStr: v.dateStr || "", time: v.time || "", type: v.type || "" });
    });
  });
  return [
    { key:"visits", label:"بازدیدها و پشتیبانی", rows: visits, name:["company"],
      cols:[["dateStr","تاریخ"],["time","ساعت"],["type","نوع"]] },
    { key:"lines", label:"خطوط MVPN", rows: (mvpnData && mvpnData.lines) || [], name:["owner"],
      cols:[["phone","شماره"],["owner","صاحب"],["stage","مرحله"],["ext","داخلی"],["plan","طرح"]] },
    { key:"vm", label:"سرورها", rows: (backupData && backupData.vm) || [], name:["location","server"],
      cols:[["server","سرور"],["location","محل"],["size","حجم"],
            ["lastFullBackup","آخرین بکاپِ کامل"],["lastRestore","آخرین تستِ ری‌استور"]] }
  ].filter(s => Array.isArray(s.rows) && s.rows.length);
};

function applyDbSnapshot(c){
  if(!c) return;
  backupData = { vm: c.vm || [] };
  dailyLog = c.dailyLog || { "روزانه یک‌بار": [], "روزانه دوبار": [] };
  companiesData = { companies: c.companies || {} };
  mvpnData = { lines: c.lines || [] };
  remoteBackupData = { roster: c.roster || [] };
}
{{PART:mergemonths}}
{{PART:cloudsync}}
      online = true; blocked = false;
      rev = srvRev;
      if(r.data.state){
        state = Object.assign(deepClone(DEFAULT_STATE), r.data.state);
        /* جای خالی را فقط وقتی با نمونه پر می‌کنیم که سرور اصلاً چیزی
           نداشته باشد؛ وگرنه ردیف‌های نمونه روی دادهٔ واقعی نوشته می‌شوند. */
        if(srvRev === 0){
          if(!state.tasks || !state.tasks.length) state.tasks = deepClone(DEFAULT_STATE.tasks);
          if(!state.days || !Array.isArray(state.days) || !state.days.length) state.days = deepClone(DEFAULT_STATE.days);
        }
        if(!Array.isArray(state.tasks)) state.tasks = [];
        if(!Array.isArray(state.days)) state.days = [];
        if(!state.remoteChecks || typeof state.remoteChecks !== "object") state.remoteChecks = {};
        if(!state.remoteCheckDates || !Array.isArray(state.remoteCheckDates) || !state.remoteCheckDates.length)
          state.remoteCheckDates = deepClone(DEFAULT_STATE.remoteCheckDates);
        ensureMonthsMigration();
        try{ localStorage.setItem(STORE_KEY, JSON.stringify(state)); }catch(e){}
      }
      if(r.data.db){
        applyDbSnapshot(r.data.db);
        try{ persistDbCacheLocal(); }catch(e){}
      }
      setCloudStatus(r.data.updated
        ? "آخرین همگام‌سازی: " + new Date(r.data.updated).toLocaleString("fa-IR")
        : "روی سرور هنوز چیزی ذخیره نشده.");
      return true;
    }catch(e){
      online = false;
      setCloudStatus("آفلاین — فعلاً روی همین مرورگر کار می‌کنید.");
      return false;
    }
  }

{{PART:cloudpush}}


/* ---------- تم روز و شب ----------
   انتخاب هر پلنر جداست و در حافظهٔ همان مرورگر می‌ماند. پیش‌فرض روز است
   تا چیزی بی‌خبر عوض نشود؛ تا وقتی دکمه را نزنید همان شکل قبلی می‌ماند. */
const THEME_KEY = STORE_KEY + ":theme";

function currentTheme(){
  return document.documentElement.getAttribute("data-theme") === "dark" ? "dark" : "light";
}

function redrawAfterTheme(){ renderAll(); }
{{PART:theme}}
/* ---------- دستیار هوشمند ----------
   گفتگو در حافظهٔ همین مرورگر می‌ماند (هر کارتابل کلیدِ خودش را دارد) و
   هر بار چند پیامِ آخر همراه سؤال بالا می‌رود تا دستیار رشتهٔ حرف را گم
   نکند. متنِ داده‌های کارتابل را سرور خودش می‌سازد؛ این‌جا فقط تاریخِ
   امروز را می‌فرستیم تا سررسیدگذشته‌ها را درست تشخیص بدهد. */
const AI_KEY = STORE_KEY + ":ai";
const AI_TIPS = ["این ماه چه کارهایی عقب افتاده؟",
  "وضعیت بکاپ سرورها را خلاصه کن",
  "کدام شرکت‌ها بیشترین بازدید را داشته‌اند؟",
  "خطوط MVPN که هنوز فعال نشده‌اند کدام‌اند؟",
  "یک ایمیل رسمی فارسی برای پیگیری یک تیکت بنویس"];
{{PART:xlsxmap}}
{{PART:datepick}}

/* ---------- نمونهٔ اکسل ----------
   «سطرِ اول باید نامِ ستون‌ها باشد» گفتنش آسان است، نوشتنش نه. هر بخش
   یک فایلِ آماده می‌دهد با همان سرستون‌ها و دو ردیفِ نمونه. کاربر پاکشان
   می‌کند، ردیف‌های خودش را می‌نویسد و همان را برمی‌گرداند. */
const XSAMPLE = {
  sampleServersBtn: { sheet:"Servers", schema:()=>XS_SERVERS, file:"نمونه-سرورها.xlsx", rows:[
    { location:"دیتاسنتر ۱", server:"SRV-APP-01", size:500, sizeUsed:220, sizeVib:35,
      schedule:"روزانه", lastRestore:"۱۴۰۵/۰۶/۲۰", lastFullBackup:"۱۴۰۵/۰۷/۰۱",
      time:"۰۲:۰۰", storage:"NAS" },
    { location:"دیتاسنتر ۲", server:"SRV-DB-01", size:1000, sizeUsed:640, sizeVib:120,
      schedule:"هفتگی", lastRestore:"۱۴۰۵/۰۵/۳۰", lastFullBackup:"۱۴۰۵/۰۶/۲۸",
      time:"۰۳:۳۰", storage:"Tape" }
  ]},
  sampleMvpnBtn: { sheet:"MVPN", schema:()=>XS_MVPN, file:"نمونه-خطوط-MVPN.xlsx", rows:[
    { phone:"09120000001", owner:"نام و نام خانوادگی", stage:"فعال شده",
      ext:"۱۰۱", extFull:"", plan:"سازمانی ۲۰ گیگ" },
    { phone:"09120000002", owner:"نام و نام خانوادگی", stage:"در حال حذف",
      ext:"۱۰۲", extFull:"", plan:"سازمانی ۱۰ گیگ" }
  ]},
  sampleCompaniesBtn: { sheet:"Companies", schema:()=>XS_COMPANIES, file:"نمونه-بازدید-شرکت‌ها.xlsx", rows:[
    { company:"شرکت نمونه", dateStr:"۱۴۰۵/۰۷/۰۲", time:"۲ ساعت", type:"Person",
      note:"تعویضِ سوییچِ طبقهٔ دوم. دفعهٔ بعد کابل‌های اضافه جمع شود." },
    { company:"شرکت نمونه", dateStr:"۱۴۰۵/۰۷/۱۸", time:"۱ ساعت", type:"Remote", note:"" }
  ]},
  sampleRemoteBtn: { sheet:"RemoteChecklist", schema:()=>[{k:"server", as:["Server","نام سرور"]}],
    file:"نمونه-چک‌لیست-ریموت.xlsx", rows:[{ server:"SRV-APP-01" }, { server:"SRV-DB-01" }],
    note:"ستونِ اول نامِ سرور است. برای هر روزِ بررسی یک ستونِ تازه با تاریخش " +
         "اضافه کنید و خانه‌های انجام‌شده را با * علامت بزنید." }
};

async function downloadSample(id){
  const spec = XSAMPLE[id];
  if(!spec) return;
  updateDbStatus("در حال ساختنِ فایلِ نمونه...");
  const ok = await ensureXlsxLib();
  if(!ok){ updateDbStatus("⚠️ کتابخانه‌ی اکسل بارگذاری نشد (اینترنت را بررسی کنید)."); return; }
  try{
    XMap.sample(spec.sheet, spec.schema(), spec.rows, spec.file);
    updateDbStatus("✓ «" + spec.file + "» دانلود شد. ردیف‌های نمونه را پاک کنید، " +
      "دادهٔ خودتان را بنویسید و با «خواندن از فایل اکسل» برگردانید." +
      (spec.note ? " — " + spec.note : ""));
  }catch(e){
    console.error(e);
    updateDbStatus("⚠️ ساختنِ فایلِ نمونه نشد.");
  }
}
Object.keys(XSAMPLE).forEach(id=>{
  const b = document.getElementById(id);
  if(b) b.addEventListener("click", ()=> downloadSample(id));
});

{{PART:cellpop}}
{{PART:rownote}}
{{PART:updown}}
{{PART:dellock}}
{{PART:dayexport}}
{{PART:navmobile}}
{{PART:dayjump}}
{{PART:daycal}}
{{PART:ktheme}}
/* جدول‌های غیرماهانه‌ای که جست‌وجوی سراسری باید ببیند. کلید همان کلیدِ
   dbSnapshot است؛ body برای این است که بعد از پریدن، ردیف پیدا شود. */
/* فهرست‌هایی که در خودِ کارتابل (state) می‌نشینند، نه در فایلِ
   دیتابیس. جست‌وجوی سراسری هر دو را با هم می‌گردد. */
window.SEARCH_STATE = [
  { key:"systems",   label:"سیستم‌ها",       view:"systems", body:"syBody", title:"name" },
  { key:"pingHosts", label:"پینگ دستگاه‌ها", view:"ping",    body:"",       title:"name" },
  { key:"snippets",  label:"اسکریپت‌خانه",   view:"snip",    body:"",       title:"t" },
  { key:"runbooks",  label:"رانبوک‌ها",      view:"runbook", body:"",       title:"t" },
  { key:"vpns",      label:"وی‌پی‌ان‌ها",      view:"vpn",       body:"", title:"name" },
  { key:"contracts", label:"قراردادها",      view:"contracts", body:"", title:"party" },
  { key:"vendors",   label:"تأمین‌کننده‌ها",  view:"vendors",   body:"", title:"name" },
  { key:"assets",    label:"دارایی‌ها",       view:"assets",    body:"", title:"item" },
  { key:"meetings",  label:"جلسات",           view:"meetings",  body:"", title:"subj" },
  { key:"training",  label:"آموزش",           view:"training",  body:"", title:"title" },
  { key:"feedback",  label:"بازخوردها",       view:"feedback",  body:"", title:"from" }
];
window.SEARCH_MAP = [
  { key:"vm",        label:"سرورها و بکاپ", view:"servers",   body:"serversBody", title:"server" },
  { key:"companies", label:"شرکت‌ها",       view:"companies", body:"",            title:"نام" },
  { key:"lines",     label:"سرویس MVPN",    view:"mvpn",      body:"mvpnBody",    title:"phone" }
];
{{PART:find}}
{{PART:rowsheet}}
{{PART:attach}}
{{PART:notes}}
{{PART:cal}}
{{PART:calevt}}
{{PART:news}}
{{PART:a11y}}
{{PART:tour}}
{{PART:demo}}
{{PART:remind}}
{{PART:bkfile}}
{{PART:navmore}}
{{PART:navgrp}}
{{PART:selchip}}
{{PART:undo}}
{{PART:overdue}}
{{PART:chartcfg}}
{{PART:pace}}
{{PART:printany}}
{{PART:scrollhint}}
{{PART:firstrun}}
{{PART:pwa}}
{{PART:bell}}
window.DIGEST_KIND = "it";
{{PART:digestlink}}
{{PART:readonly}}
{{PART:party}}
{{PART:monthcmp}}
{{PART:rowdrag}}
{{PART:tsort}}
{{PART:bulkadd}}
/* بخشِ پینگ با فهرستِ خالی بالا می‌آید و هرکس نشانی‌های خودش را
   می‌نویسد. پیش‌تر چهار نشانیِ آماده داشت و همان‌ها در کارتابلِ هر
   کسی که این بخش برایش باز می‌شد سبز می‌شدند — نشانیِ یک شرکتِ
   دیگر، در جدولِ یک آدمِ دیگر. */
{{PART:fasearch}}
{{PART:systems}}
{{PART:health}}
{{PART:subnet}}
{{PART:runbook}}
{{PART:ledger}}
{{PART:ledgers}}
{{PART:timepick}}
{{PART:study}}
{{PART:snip}}
{{PART:ibanjs}}
{{PART:rates}}
{{PART:tblxlsx}}
{{PART:zipperjs}}
{{PART:restore}}
{{PART:ping}}
{{PART:portcheck}}

/* ---------------- جابه‌جاییِ ردیف‌ها ----------------
   هر جدول این‌جا می‌گوید آرایه‌اش کجاست و بعد از جابه‌جایی چه باید
   صدا زد. خودِ کشیدن کارِ ROWDRAG است؛ این فهرست فقط نقشه است. */
if(window.ROWDRAG) ROWDRAG.register({
  checklistBody: { arr: ()=> state.tasks,
                   done: ()=>{ scheduleSave(); renderChecklist(); } },
  dailyBody:     { arr: ()=> state.days,
                   done: ()=>{ scheduleSave(); renderDaily(); } },
  serversBody:   { arr: ()=> (backupData && backupData.vm) || [],
                   done: ()=>{ saveServersSheet(); renderServers(); } },
  mvpnBody:      { arr: ()=> (mvpnData && mvpnData.lines) || [],
                   done: ()=>{ saveMvpnSheet(); renderMvpn(); } },
  /* سیستم‌ها: ترتیبش دستِ خودِ کاربر است — مثلاً به ترتیبِ اتاق‌ها. */
  syBody:        { arr: ()=> { try{ return SYSTEMS.rows(); }catch(e){ return []; } },
                   done: ()=>{ scheduleSave(); try{ SYSTEMS.render(); }catch(e){} } },
  /* چک‌لیست ریموت: ردیف‌هایش سرورند و ترتیبشان دستِ خودِ کاربر است */
  remoteBody:    { arr: ()=> (remoteBackupData && remoteBackupData.roster) || [],
                   done: ()=>{ saveRemoteChecklistSheet(); renderRemoteChecklist(); } },
  /* شرکت‌ها: هر شرکت جدولِ خودش را دارد، پس آرایه از روی همان جدول
     پیدا می‌شود. و چون تازه‌ترین بازدید بالا نشان داده می‌شود، rev. */
  companyVisits: { rev: true,
                   arr: tb => (companiesData && companiesData.companies &&
                               companiesData.companies[tb.getAttribute("data-company")]) || [],
                   done: ()=>{ saveCompaniesSheet(); renderCompanies(); } }
});


{{PART:reportjs}}
{{PART:veeamjs}}

{{PART:aiassist}}
async function init(){

  try{
    await loadState();
    loadCachedDatabase();
    /* نسخهٔ محلی فقط برای این است که صفحه فوری بالا بیاید؛ مرجع سرور
       است. منتظر می‌مانیم تا ورود قطعی شود، بعد داده را می‌گیریم. */
    try{ if(gateReady) await gateReady; }catch(e){}
    /* وقتی وارد نشده‌ایم، درخواست داده فقط یک ۴۰۱ بی‌فایده می‌سازد؛
       بعد از ورود، صفحه تازه می‌شود و همه‌چیز از سرور می‌آید. */
    if(signedIn){
      try{ await Cloud.pull(); }catch(e){ /* آفلاین — با نسخهٔ محلی ادامه */ }
    }
    /* هر کدام جدا: اگر یکی بخورد زمین، بقیهٔ کارتابل نباید با آن برود.
       یک‌بار همین اتفاق افتاد و نیمی از صفحه بی‌صدا راه نیفتاد. */
    [odAutoMonth, renderMeta, setupNav, setupMeta, setupToolbar, setupTheme, setupAssistant,
     setupAiSettings, showLastLogin, showExpiryWarning, setupBackup, setupServers, setupCompanies,
     setupMvpn, setupRemote, setupChartModal, setupDateTools, setupConvert, setupSettings,
     renderAll, renderServers, renderCompanies, renderMvpn, renderRemoteChecklist,
     renderPersonalView, setupShared, setupNoAutofill, requestNotifyPermission, checkAndFireReminders,
     ()=>{ try{ ATTACH.refresh(); }catch(e){} },
     ()=>{ try{ REMIND.init(); }catch(e){} },
     ()=>{ try{ CAL.init(); }catch(e){} },
     ()=>{ try{ NEWS.init(); }catch(e){} },
     ()=>{ try{ NOTES.init(); }catch(e){} },
     ()=>{ try{ TOUR.init(); }catch(e){} }
    ].forEach(fn=>{ try{ fn(); }catch(e){ console.error("راه‌اندازی "+fn.name+":", e); } });
    setInterval(checkAndFireReminders, 20*1000);
  }catch(e){
    console.error("خطا در راه‌اندازی کارتابل:", e);
    if(!state) state = deepClone(DEFAULT_STATE);
  }finally{
    document.getElementById("loadingScreen").style.display = "none";
  }
  try{ tryReconnectFolder(); }catch(e){ /* folder sync is optional */ }
}

init();
</script>
</body>
</html>
```
