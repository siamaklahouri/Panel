# کد ۱ — هستهٔ سرور

همهٔ ماژول‌های `src/`: مسیریاب، کارتابل، پنلِ ادمین، ربات‌ها، خلاصه، یادآور.

> بخشی از پشتیبانِ کاملِ کد. کامیت `35f0fa4`.

32 فایل · 17٬249 خط


## فهرست

- [`src/admin-planer.js`](#srcadmin-planerjs)
- [`src/chat.js`](#srcchatjs)
- [`src/digest-link.js`](#srcdigest-linkjs)
- [`src/files.js`](#srcfilesjs)
- [`src/index.js`](#srcindexjs)
- [`src/jobpage.js`](#srcjobpagejs)
- [`src/kartabl-ai.js`](#srckartabl-aijs)
- [`src/kartabl-diff.js`](#srckartabl-diffjs)
- [`src/kartabl-digest.js`](#srckartabl-digestjs)
- [`src/kartabl-jobs.js`](#srckartabl-jobsjs)
- [`src/kartabl-xlsx.js`](#srckartabl-xlsxjs)
- [`src/kartabl-zip.js`](#srckartabl-zipjs)
- [`src/kartabl.js`](#srckartabljs)
- [`src/multipart.js`](#srcmultipartjs)
- [`src/news.js`](#srcnewsjs)
- [`src/orgs.js`](#srcorgsjs)
- [`src/pageshell.js`](#srcpageshelljs)
- [`src/pass.js`](#srcpassjs)
- [`src/ping.js`](#srcpingjs)
- [`src/push.js`](#srcpushjs)
- [`src/rates.js`](#srcratesjs)
- [`src/sections.js`](#srcsectionsjs)
- [`src/seed.js`](#srcseedjs)
- [`src/shared.js`](#srcsharedjs)
- [`src/slnews.js`](#srcslnewsjs)
- [`src/sltech-bot.js`](#srcsltech-botjs)
- [`src/sltech-shop.js`](#srcsltech-shopjs)
- [`src/squeeze.js`](#srcsqueezejs)
- [`src/templates.js`](#srctemplatesjs)
- [`src/veeam.js`](#srcveeamjs)
- [`src/viewshare.js`](#srcviewsharejs)
- [`src/zipio.js`](#srczipiojs)

---


<a id="srcadmin-planerjs"></a>
## `src/admin-planer.js`

```js
/* پنل ادمینِ کارتابل‌ها — <دامنهٔ پنل>/login
   =================================================================
   از این‌جا کارتابل تازه ساخته می‌شود، هر دو رمزِ هر کاربر عوض می‌شود
   و فهرستِ بخش‌های «دیتای شخصی»‌اش تعیین می‌گردد.

   دربارهٔ رمزِ دیتای شخصی یک قاعده هست که این فایل هم می‌شکندش و هم
   نمی‌شکند: کلیدِ رمزگشاییِ آن صندوق هیچ‌وقت به سرور نمی‌رسد. برای
   اینکه ادمین بتواند بازش کند، مرورگرِ کاربر رمزش را با «کلید عمومیِ
   ادمین» می‌پیچد و همان بستهٔ پیچیده روی سرور می‌ماند. کلیدِ خصوصیِ
   ادمین هم روی سرور است، ولی خودش با رمزِ ادمین رمز شده — رمزی که
   برای باز کردنِ این کلید فقط در مرورگرِ ادمین تایپ می‌شود و هیچ‌وقت
   فرستاده نمی‌شود (سرور نسخهٔ PBKDF2-شده‌اش را دارد، نه خودش). یعنی
   سرور هر دو تکه را دارد و باز هم نمی‌تواند بخواند. */

import {
  json, bad, hashPassword, checkPassword, makeSession, readSession, cookieHeader,
  getSetting, setSetting, all, one, run, newPassword, panelBySlug, allPanels,
  PANELS, kartablBot, tgMessage, botMessage, botsReady, siteBots, FEATURES, VIEWS, isFeature, enabledViews, panelByUser,
  handleKartabl, buildAllBackup, sendAllBackup, BK_LAST, BOT_API, noteBadPass, badPassOf,
  waitMsg,
  loadKartabl
} from './kartabl.js';
import { JOBS } from './kartabl-jobs.js';
import { digestFor, DIGEST_LOG } from './kartabl-digest.js';
import { SL_SLUG } from './slnews.js';
import { setSlWebhook, recentMessages, toUser, SL_PF, slContact } from './sltech-bot.js';
import { listOrders, setOrder, listCoupons, saveCoupon, dropCoupon,
         VIEW_LABEL as SL_VIEW_LABEL, FREE_VIEWS as SL_FREE_VIEWS,
         DEFAULT_VIEW_PRICE as SL_DEFAULT_VIEW_PRICE,
         DEFAULT_PLANS as SL_DEFAULT_PLANS } from './sltech-shop.js';
import { SHARED_TYPES, EDIT_RULES, allBoxes, saveBox, dropBox, boxCounts, orgBoxCounts } from './shared.js';
import { allRooms, saveRoom, dropRoom } from './chat.js';
import { orgList, saveOrg, dropOrg, pathOf, isOrgId } from './orgs.js';
import { viewShareRows, saveViewShare, dropViewShare, shareableFor, specOf } from './viewshare.js';
import { SECTION_PRESETS } from './sections.js';
import { dropPlannerFiles } from './files.js';
import { dropPlannerPush, pushToAll } from './push.js';
import { listNews, saveNews, publishNews, unpublishNews, dropNews } from './news.js';

export const ADMIN_PAGE = '/login';
/* نشانیِ قبلی. با ۳۰۱ به «/login» می‌رود تا بوکمارک‌ها و لینک‌هایی که
   دست کاربرهاست از کار نیفتند. */
export const ADMIN_PAGE_OLD = '/admin.planer';

/* ادمین هم مثل کارتابل‌ها یک «پنل» است، فقط بی‌داده: همان ساز و کارِ
   کوکی و شمارهٔ نسل بدون نوشتنِ دوبارهٔ آن. */
const ADMIN = {
  id: 'admin.planer',
  cookie: 'kartabl_admin',
  keys: { pass: 'adminPlanerPassHash', gen: 'adminPlanerPassGen' },
  /* قفلِ «یک کارتابل، یک جا» مالِ کارتابل‌هاست نه این‌جا */
  solo: false
};

const SLUG_RE = /^[a-z0-9][a-z0-9-]{1,30}$/;
/* نام کاربری کمی بازتر از آدرس است — نقطه و زیرخط هم می‌گیرد — چون
   آدرس در URL می‌نشیند و این یکی فقط در فرمِ ورود. */
const USER_RE = /^[a-z0-9][a-z0-9._-]{1,30}$/;
const ADMIN_USER_KEY = 'adminPlanerUser';
const DEFAULT_ADMIN_USER = 'admin';
const adminUser = env => getSetting(env, ADMIN_USER_KEY, DEFAULT_ADMIN_USER);

/* نامِ کاربری نباید تکراری باشد؛ نه با کاربرِ دیگر، نه با خودِ ادمین.
   وگرنه یکی از آن دو دیگر نمی‌تواند وارد شود. */
async function userTaken(env, user, exceptSlug) {
  if (user === (await adminUser(env)).toLowerCase()) return true;
  const p = await panelByUser(env, user);
  return !!(p && p.slug !== exceptSlug);
}
/* آدرس‌هایی که قبلاً مالِ خودِ سایت‌اند و نباید کارتابل شوند */
const RESERVED = new Set(['admin', 'admin.planer', 'api', 'f', 'v', 'assets', 'cart',
  'checkout', 'shop', 'product', 'products', 'blog', 'about', 'contact', 'login',
  'logout', 'search', 'sitemap', 'robots', 'favicon', '_t', 'icon']);

const KINDS = new Set(['it', 'fin', 'gen']);
const VAULT_TYPES = new Set(['creds', 'inst', 'contacts', 'table', 'exp']);

/* ---------- ساختنِ تنظیماتِ یک کارتابلِ تازه ---------- */

function freshConfig(slug, name, kind, job, vault) {
  return {
    title: 'کارتابل ماهانه ' + name,
    api: slug,
    cookie: 'kartabl_' + slug,
    icon: '/icon-' + (kind === 'it' ? 'siamak' : kind === 'fin' ? 'sina' : 'reza') + '.2.png',
    store: slug + '-planner-v1',
    idb: slug + '-fs-db',
    dbcache: slug + '-db-cache-v1',
    filejson: 'کارتابل-' + name + '-داده.json',
    filexlsx: 'کارتابل-' + name + '-دیتابیس.xlsx',
    folder: 'کارتابل ' + name,
    zip: 'kartabl-' + slug + '-',
    job: job || '',
    user: slug,
    vault: vault,
    keys: {
      state: slug + ':state', db: slug + ':db',
      pass: slug + 'PassHash', gen: slug + 'PassGen',
      last: slug + 'LastBackup', reset: slug + 'PassReset'
    }
  };
}

function cleanVault(list) {
  const seen = new Set();
  return (Array.isArray(list) ? list : [])
    .filter(s => s && typeof s.id === 'string' && SLUG_RE.test(s.id) && VAULT_TYPES.has(s.type))
    .filter(s => !seen.has(s.id) && seen.add(s.id))
    .slice(0, 12)
    .map(s => ({
      id: s.id, type: s.type, title: String(s.title || s.id).slice(0, 60),
      ...(Array.isArray(s.cols)
        ? { cols: s.cols.map(c => String(c).slice(0, 40)).filter(Boolean).slice(0, 10) }
        : {})
    }));
}

const DEFAULT_VAULT = [{ id: 'creds', type: 'creds', title: 'شرکت‌های من' },
                       { id: 'inst', type: 'inst', title: 'اقساط' }];

/* ---------- کارتابلِ نمایشی ----------
   صفحهٔ اصلی یک دکمهٔ «همین حالا ببینم» دارد. تا وقتی کسی دستی
   کارتابلی با آدرسِ demo نساخته بود، آن دکمه به ۴۰۴ می‌رفت — و یک بار
   هم بدتر: به صفحهٔ آن یکی سایت. ساختنش کارِ دستی نیست، پس سرویس
   موقعِ بالا آمدن خودش می‌سازدش.

   چرا gen/sales: کارتابلِ عمومی همان چیزی است که بازدیدکننده اگر
   بخرد می‌گیرد، و «فروش و بازاریابی» را هر کسی می‌فهمد، حتی اگر کارش
   این نباشد. چک‌لیستِ ماهش از همان قالبِ آمادهٔ شغل می‌آید، پس صفحه
   از همان اولین باز شدن پُر است، نه یک جدولِ خالی.

   نوشتن در این کارتابل روی سرور نمی‌نشیند (isDemo) و رمز هم نمی‌خواهد؛
   رمزی که این‌جا ساخته می‌شود فقط برای این است که ردیفش مثلِ بقیه
   کامل باشد. اگر خودتان ساختیدش یا پاکش کردید، این تابع دیگر دست
   به آن نمی‌زند — فقط وقتی اصلاً نباشد می‌سازد. */
export async function ensureDemoPanel(env) {
  const SLUG = 'demo';
  if (!env.DB) return false;
  if (await one(env, 'SELECT slug FROM planners WHERE slug=?', SLUG)) return false;

  const job = 'sales';
  const kind = JOBS[job] ? JOBS[job].kind : 'gen';
  const name = 'نمایشی';
  const cfg = freshConfig(SLUG, name, kind, job, DEFAULT_VAULT);
  cfg.user = SLUG;
  cfg.demo = true;
  if (JOBS[job] && Array.isArray(JOBS[job].views)) cfg.views = JOBS[job].views.slice();
  await run(env, 'INSERT INTO planners(slug,name,kind,cfg,created) VALUES(?,?,?,?,?)',
    SLUG, name, kind, JSON.stringify(cfg), Date.now());
  await setSetting(env, cfg.keys.pass, await hashPassword(newPassword()));
  await setSetting(env, cfg.keys.gen, 1);
  return true;
}

/* ---------- پیام‌های پشتیبانیِ خوانده‌نشده ----------
   تا امروز پیامِ تازه هیچ نشانی در پنل نداشت: فقط به ربات می‌رفت و
   اگر آدم سراغِ تبِ «پیام‌ها» نمی‌رفت، خبردار نمی‌شد. حالا زنگوله
   می‌شمارد و با زدنش همان تب باز می‌شود.

   «خوانده» یعنی تبِ پیام‌ها باز شده؛ یک زمان ذخیره می‌شود و هرچه از
   آن تازه‌تر باشد نخوانده است. */
/* ---------- مهلتِ کارتابل ----------
   پنل تاریخِ پایان می‌فرستد (until، به میلی‌ثانیه) نه تعدادِ روز:
   «تا پانزدهم آذر» چیزی است که آدم در ذهن دارد، و «۳۷ روز» همان را
   با یک حسابِ دستی می‌گفت. عددِ روز هم پذیرفته می‌شود چون سفارش‌های
   فروشگاه با همان می‌آیند.

   خروجی: عددِ لحظهٔ پایان، ۰ یعنی بی‌مهلت، و رشته یعنی ایراد. */
const MAX_UNTIL = 3650 * 86400000;
function untilFrom(body) {
  if (body.until !== undefined && body.until !== null && body.until !== '') {
    const u = Number(body.until);
    if (!Number.isFinite(u) || u < 0) return 'تاریخِ مهلت درست نیست.';
    if (u === 0) return 0;
    if (u < Date.now() - 86400000) return 'تاریخِ مهلت باید از امروز جلوتر باشد.';
    if (u > Date.now() + MAX_UNTIL) return 'تاریخِ مهلت بیش از حد دور است.';
    return Math.round(u);
  }
  if (body.days !== undefined && body.days !== null && body.days !== '') {
    const d = Number(body.days);
    if (!Number.isFinite(d) || d < 0 || d > 3650)
      return 'تعداد روز باید عددی بین ۱ تا ۳۶۵۰ باشد.';
    return d > 0 ? Date.now() + Math.round(d) * 86400000 : 0;
  }
  return null;        /* چیزی نگفته — یعنی دست نزن */
}

const MSG_SEEN = 'msgSeen:admin';
async function msgNews(env) {
  try {
    const since = Number(await getSetting(env, MSG_SEEN, 0)) || 0;
    const r = await one(env,
      `SELECT COUNT(*) AS n, MAX(created) AS last FROM support_msgs
       WHERE dir='in' AND created > ?`, since);
    return { n: Number(r && r.n) || 0, last: Number(r && r.last) || 0, since };
  } catch (e) { return { n: 0, last: 0, since: 0 }; }
}

/* ---------- تنظیماتِ سایت ---------- */
const SITE_KEY = 'sltechSite';
const MAX_PLANS = 6;

/* ---------- فرستادنِ مشخصاتِ ورود ----------
   نام کاربری و رمز را تا حالا دستی جایی می‌نوشتیم و برای کاربر
   می‌فرستادیم. این چند تابع همان کار را از داخلِ پنل انجام می‌دهند،
   با رباتِ بله — همان رباتی که تنظیماتش در سربرگِ «سایت» است. */

/* رقمِ فارسی و عربی در شناسهٔ گفتگو و شمارهٔ موبایل زیاد پیش می‌آید
   (کسی که کیبوردِ فارسی دارد عدد را هم فارسی می‌زند) و بله «chat not
   found» می‌دهد. پس همان‌جا لاتین می‌شوند. */
const latinDigits = s => String(s == null ? '' : s)
  .replace(/[۰-۹]/g, d => String('۰۱۲۳۴۵۶۷۸۹'.indexOf(d)))
  .replace(/[٠-٩]/g, d => String('٠١٢٣٤٥٦٧٨٩'.indexOf(d)));

/* همان قاعدهٔ index.js: تلگرام و بله شماره را 98912… می‌دهند، ما
   09912… می‌خواهیم. */
function phoneOf(raw) {
  let d = latinDigits(raw).replace(/\D/g, '');
  if (d.startsWith('0098')) d = d.slice(4);
  else if (d.startsWith('98')) d = d.slice(2);
  if (d.startsWith('9') && d.length === 10) d = '0' + d;
  return /^09\d{9}$/.test(d) ? d : '';
}

/* شناسهٔ گفتگوی بله از روی شمارهٔ موبایل — فقط برای کسی که یک‌بار
   شماره‌اش را به رباتِ بله داده باشد. اگر جدول نبود (نصبِ تازه) این
   تابع هم «پیدا نشد» می‌گوید، نه خطای ۵۰۰. */
async function baleChatOf(env, phone) {
  if (!phone) return '';
  try {
    const r = await one(env,
      'SELECT chat_id FROM bot_chats WHERE platform=? AND phone=? ORDER BY created DESC LIMIT 1',
      'bale', phone);
    return r ? String(r.chat_id) : '';
  } catch (e) { return ''; }
}

/* متنِ پیام. همین‌جا یک جا نوشته شده تا پیش‌نمایشی که ادمین روی صفحه
   می‌بیند و چیزی که واقعاً می‌رود یکی باشد. */
export function credsText(user, pass) {
  return [
    'سلام دوست عزیز 🌹',
    '',
    'برای استفاده از سایت پلنر از لینک زیر وارد شو:',
    '',
    '🔗 https://sltech.ir/',
    '',
    '👤 یوزر: ' + user,
    '🔑 پسورد: ' + pass,
    '',
    '📱💻 سایت هم با گوشی و هم با کامپیوتر قابل استفاده‌ست.',
    '',
    'موفق باشی 😊'
  ].join('\n');
}

/* آنچه بیرون می‌رود: همه‌چیز جز توکن‌ها. */
const publicSite = st => ({
  /* اگر ادمین چیزی ننوشته، همان پیش‌فرضی که سایت نشان می‌دهد این‌جا
     هم دیده شود — وگرنه پنل خالی نشان می‌داد و سایت پُر. */
  ...slContact(st),
  phone: st.phone || '', email: st.email || '',
  card: st.card || '', cardName: st.cardName || '',
  /* هر ربات گفتگوی خودش را دارد: پشتیبان و پیام‌ها به هر دو می‌روند. */
  tgChat: st.tgChat || '', baleChat: st.baleChat || '',
  plans: Array.isArray(st.plans) ? st.plans : [],
  /* قیمتِ بخش‌هایی که جزو دیفالت نیستند. صفر یعنی «هنوز نگذاشته‌ام»،
     و سایت همان را نشان می‌دهد تا کسی سرِ قیمت غافلگیر نشود. */
  extraPrice: Number(st.extraPrice || 0),
  customPrice: Number(st.customPrice || 0),
  /* پیش‌فرض دوازده ساعت — ولی عددش دستِ ادمین است، نه دستِ ما. */
  ratesStaleHours: st.ratesStaleHours === undefined ? 12 : Number(st.ratesStaleHours),
  viewPrices: (st.viewPrices && typeof st.viewPrices === 'object') ? st.viewPrices : {},
  /* نامِ بخش‌ها و رایگان‌ها از همان جایی می‌آیند که صفحهٔ خرید
     می‌خواند — تا پنل و سایت یک فهرست داشته باشند. */
  viewLabels: SL_VIEW_LABEL,
  freeViews: SL_FREE_VIEWS,
  /* عددهای پیشنهادی. پنل آن‌ها را در کادرها می‌گذارد تا ادمین
     ببیندشان و با یک ذخیره قطعی‌شان کند — نه اینکه جایی پنهان
     بمانند و بعد سرِ فاکتور معلوم شوند. */
  viewPriceDefaults: SL_DEFAULT_VIEW_PRICE,
  planDefaults: SL_DEFAULT_PLANS
});

/* «هست یا نیست» و چهار رقمِ آخر — نه خودِ توکن. */
const tail = t => (typeof t === 'string' && t.length > 4) ? t.slice(-4) : '';
/* رباتِ قدیمیِ کارتابل کلیدِ خودش را دارد (kartablBotToken) و پشتیبان
   به آن هم می‌رود. تا وقتی این‌جا دیده نمی‌شد، یک توکنِ مرده بی‌صدا
   خطا می‌داد و هیچ جای پنل نمی‌شد برش داشت. */
const botState = (st, old) => ({
  telegram: { set: !!st.tgToken, tail: tail(st.tgToken) },
  bale: { set: !!st.baleToken, tail: tail(st.baleToken) },
  old: { set: !!(old && old.token), tail: tail(old && old.token),
         chat: (old && old.chat) || '' }
});

/* توکنِ رباتِ قدیمی و گفتگویش، همان‌جا که kartablBot می‌خواندشان */
const OLD_BOT = ['kartablBotToken', 'kartablChatId'];
const oldBot = async env => ({
  token: await getSetting(env, OLD_BOT[0], ''),
  chat: await getSetting(env, OLD_BOT[1], '')
});

function cleanSite(body, cur) {
  const site = Object.assign({}, cur);
  const txt = (v, n) => String(v == null ? '' : v).trim().slice(0, n);

  for (const [k, n] of [['telegram', 80], ['bale', 80], ['phone', 30],
                        ['email', 80], ['cardName', 60],
                        ['tgChat', 40], ['baleChat', 40]])
    if (body[k] !== undefined) site[k] = txt(body[k], n);

  if (body.card !== undefined) {
    /* فقط رقم نگه می‌داریم؛ فاصله و خط تیره‌ای که آدم وسطش می‌گذارد
       نباید در داده بماند. */
    const card = txt(body.card, 30).replace(/[^0-9]/g, '');
    if (card && card.length !== 16) return { error: 'شمارهٔ کارت باید ۱۶ رقم باشد.' };
    site.card = card;
  }

  /* ---------- پنجرهٔ قیمتِ کهنه ----------
     وقتی فیدِ بازار می‌افتد، بخش به‌جای خالی شدن آخرین قیمتِ سالم را
     نشان می‌دهد، با سنش. ولی «تا کِی هنوز به درد می‌خورد» قضاوتِ
     کسی است که با آن عدد کار می‌کند، نه قضاوتِ برنامه: برای یکی سه
     ساعت زیاد است، برای دیگری دوازده ساعت هم بهتر از هیچ.
     صفر یعنی «اصلاً قیمتِ کهنه نشان نده». */
  if (body.ratesStaleHours !== undefined) {
    const h = Number(body.ratesStaleHours);
    if (!Number.isFinite(h) || h < 0 || h > 48)
      return { error: 'پنجرهٔ قیمتِ کهنه باید عددی بین ۰ تا ۴۸ ساعت باشد.' };
    site.ratesStaleHours = Math.round(h * 10) / 10;
  }

  /* قیمتِ بخشِ اضافه و بخشِ سفارشی‌شده. یک بار این‌جا نوشته می‌شود و
     هم صفحهٔ خرید و هم حسابِ سرور از همین می‌خوانند — تا قیمتی که
     مشتری می‌بیند همان باشد که فاکتور می‌شود. */
  for (const key of ['extraPrice', 'customPrice']) {
    if (body[key] === undefined) continue;
    const v = Number(body[key]);
    if (!Number.isFinite(v) || v < 0 || v > 1e12)
      return { error: 'قیمتِ بخش‌ها درست نیست.' };
    site[key] = Math.round(v);
  }

  /* قیمتِ جدا برای هر بخش. خالی گذاشتن یعنی «همان قیمتِ عمومی» — پس
     لازم نیست برای همه عدد نوشت، فقط برای آن‌هایی که فرق دارند. */
  if (body.viewPrices !== undefined) {
    if (!body.viewPrices || typeof body.viewPrices !== 'object')
      return { error: 'قیمتِ بخش‌ها درست نیست.' };
    const out = {};
    for (const [k, raw] of Object.entries(body.viewPrices).slice(0, 60)) {
      const id = String(k).trim().slice(0, 30);
      if (!/^[a-z0-9_-]+$/i.test(id)) continue;
      if (raw === '' || raw === null || raw === undefined) continue;
      const v = Number(raw);
      if (!Number.isFinite(v) || v < 0 || v > 1e12)
        return { error: 'قیمتِ بخشِ «' + id + '» درست نیست.' };
      out[id] = Math.round(v);
    }
    site.viewPrices = out;
  }

  if (body.plans !== undefined) {
    if (!Array.isArray(body.plans)) return { error: 'فهرست پلن‌ها درست نیست.' };
    const plans = [];
    for (const raw of body.plans.slice(0, MAX_PLANS)) {
      const name = txt(raw && raw.name, 40);
      if (!name) continue;
      const price = Number(raw.price);
      const days = Number(raw.days);
      if (!Number.isFinite(price) || price < 0 || price > 1e12)
        return { error: 'قیمتِ «' + name + '» درست نیست.' };
      if (!Number.isFinite(days) || days < 0 || days > 3650)
        return { error: 'مدتِ «' + name + '» باید بین ۰ تا ۳۶۵۰ روز باشد.' };
      /* دو نوع پلن: «شخصی» که به ازای هر کارتابل حساب می‌شود، و
         «سازمانی» که تا تعدادِ پایه یک قیمتِ ثابت دارد و بعد از آن
         نفر به نفر. یک فرمول هر دو را می‌پوشاند:
             قیمت = price + max(۰، نفرات − baseSeats) × perSeat
         شخصی یعنی baseSeats=۱ و perSeat برابرِ price. */
      const tier = raw.tier === 'org' ? 'org' : 'personal';
      let baseSeats = Math.round(Number(raw.baseSeats));
      if (!Number.isFinite(baseSeats) || baseSeats < 1) baseSeats = tier === 'org' ? 2 : 1;
      if (baseSeats > 200) baseSeats = 200;
      let perSeat = Math.round(Number(raw.perSeat));
      if (!Number.isFinite(perSeat) || perSeat < 0) perSeat = tier === 'org' ? 0 : Math.round(price);
      if (perSeat > 1e12) return { error: 'قیمتِ هر نفرِ اضافهٔ «' + name + '» درست نیست.' };
      plans.push({ name, price: Math.round(price), days: Math.round(days),
                   tier, baseSeats, perSeat, note: txt(raw.note, 120) });
    }
    site.plans = plans;
  }

  /* توکن: خالی یعنی دست نزن، «-» یعنی پاکش کن. */
  for (const [field, key] of [['tgToken', 'tgToken'], ['baleToken', 'baleToken']]) {
    if (body[field] === undefined) continue;
    const v = String(body[field]).trim();
    if (!v) continue;
    if (v === '-') { delete site[key]; continue; }
    if (v.length < 20) return { error: 'توکنِ ربات کوتاه‌تر از آن است که درست باشد.' };
    site[key] = v.slice(0, 200);
  }
  return { site };
}

/* ---------- سیاههٔ کارها ----------
   هر کاری که ادمین می‌کند این‌جا می‌ماند. نه برای اینکه به کسی
   گزارش برود، برای اینکه اگر فردا چیزی سرِ جایش نبود بشود فهمید
   کِی و چه اتفاقی افتاده. */
const plannerSlugs = async env =>
  (await all(env, 'SELECT slug FROM planners')).map(r => r.slug);

async function log(env, what, slug, note) {
  try {
    await run(env, 'INSERT INTO admin_log(at, what, slug, note) VALUES(?,?,?,?)',
      Date.now(), what, slug || '', note || '');
  } catch (e) { /* جدول نبود؟ کارِ ادمین نباید بخاطرش بخوابد */ }
}

/* ---------- مسیرها ---------- */

export async function handleAdminPlaner(env, req, p, m, body, helpers) {
  const { rateLimit, clientIp } = helpers;

  /* ---------- اولین راه‌اندازی ----------
     تا وقتی رمزی نیست این پنل بی‌صاحب است، و هر کسی که آدرس را حدس بزند
     می‌تواند صاحبش شود. پس رمزِ اول با کدی گذاشته می‌شود که فقط به همان
     گفتگوی تلگرامی می‌رود که پشتیبان‌ها می‌روند — یعنی فقط کسی که به آن
     ربات دسترسی دارد. */
  if (p === '/setup-code' && m === 'POST') {
    if (await getSetting(env, ADMIN.keys.pass, ''))
      return bad('رمز ادمین از قبل تنظیم شده.', 409);
    const rl = await rateLimit(env, 'adminplaner-code:' + clientIp(req), 5, 3600);
    if (!rl.ok) return bad('درخواست‌ها زیاد شد. یک ساعت دیگر.', 429);
    if (!(await botsReady(env)))
      return bad('ربات وصل نیست، پس جایی برای فرستادن کد نیست.', 503);
    const code = newPassword(2, 4);
    await setSetting(env, 'adminPlanerSetupCode',
      { hash: await hashPassword(code), until: Date.now() + 15 * 60 * 1000 });
    const sent = await botMessage(env,
      '🛠 <b>راه‌اندازی پنل کارتابل‌ها</b>\n\n' +
      `<code>${code}</code>\n\n` +
      'این کد تا ۱۵ دقیقه معتبر است و فقط برای گذاشتنِ رمزِ اولِ پنل به کار می‌آید. ' +
      'اگر شما این درخواست را نداده‌اید، یعنی کسی آدرس پنل را پیدا کرده — ' +
      'همین حالا خودتان رمز را بگذارید.');
    if (!sent.ok) return bad('به ربات نرسید: ' + sent.error, 502);
    return json({ ok: true });
  }

  if (p === '/setup' && m === 'POST') {
    if (await getSetting(env, ADMIN.keys.pass, ''))
      return bad('رمز ادمین از قبل تنظیم شده. از همان استفاده کنید.', 409);
    const rl = await rateLimit(env, 'adminplaner-setup:' + clientIp(req), 10, 3600);
    if (!rl.ok) return bad('تلاش زیاد بود.', 429);
    const saved = await getSetting(env, 'adminPlanerSetupCode', null);
    if (!saved || !saved.hash) return bad('اول کدِ راه‌اندازی را بگیرید.', 403);
    if (!(saved.until > Date.now())) return bad('کد منقضی شده. یکی تازه بگیرید.', 403);
    const codeCheck = await checkPassword(String(body.code || '').trim(), saved.hash);
    if (!codeCheck.ok) return bad('کدِ راه‌اندازی درست نیست.', 403);
    const pass = String(body.password || '').trim();
    if (pass.length < 10) return bad('رمزِ ادمین دست‌کم ۱۰ حرف باشد.');
    /* نامِ کاربریِ ادمین هم همین‌جا انتخاب می‌شود؛ نگفته باشد «admin». */
    const user = (String(body.user || '').trim() || DEFAULT_ADMIN_USER).toLowerCase();
    if (!USER_RE.test(user))
      return bad('نام کاربری فقط حروف انگلیسی کوچک، عدد، نقطه، خط تیره و زیرخط — بین ۲ تا ۳۱ حرف.');
    if (await panelByUser(env, user)) return bad('این نام کاربری مالِ یکی از کارتابل‌هاست.');
    await setSetting(env, ADMIN_USER_KEY, user);
    await setSetting(env, ADMIN.keys.pass, await hashPassword(pass));
    await setSetting(env, ADMIN.keys.gen, 1);
    await setSetting(env, 'login:admin.planer', Date.now());
    await run(env, 'DELETE FROM settings WHERE k=?', 'adminPlanerSetupCode');
    await log(env, 'setup', '', '');
    return json({ ok: true, lastLogin: 0 }, 200,
      { 'Set-Cookie': cookieHeader(ADMIN, await makeSession(env, ADMIN, 1), 1) });
  }

  /* ---------- ورودِ مشترک ----------
     یک صفحهٔ ورود برای همه: کاربر نام کاربری و رمزش را می‌زند و به
     کارتابلِ خودش می‌رود؛ ادمین همان‌جا وارد پنل می‌شود. چون هر دو از
     یک فرم می‌آیند، پیامِ خطا هم یکی است — وگرنه همین صفحه می‌شد
     فهرستی از اینکه کدام نام کاربری روی سایت هست.

     نشستی هم که این‌جا ساخته می‌شود دقیقاً همان نشستِ خودِ کارتابل
     است (همان کوکی، همان نسلِ رمز)، پس عوض‌شدنِ رمز از هر جایی که
     باشد این ورود را هم باطل می‌کند. */
  /* کدِ گامِ دوم: شش رقم، ده دقیقه، پنج تلاش. خودِ کد ذخیره نمی‌شود —
     درهم‌سازی‌اش می‌نشیند، مثل هر رمزِ دیگری. */
  async function startAdminCode(env2, req2) {
    const bots = await siteBots(env2);
    if (!bots.length)
      return { error: 'ورودِ دومرحله‌ای روشن است ولی هیچ رباتی تنظیم نشده. ' +
                      'از روی سرور خاموشش کنید: node server/index.js --admin-2fa off', status: 503 };
    const code = String(Math.floor(100000 + Math.random() * 900000));
    await setSetting(env2, 'admin2fa:pending', {
      hash: await hashPassword(code), exp: Date.now() + 10 * 60 * 1000, tries: 0 });
    const r = await botMessage(env2,
      'کدِ ورود به پنلِ SLTech: <b>' + code + '</b>\nده دقیقه اعتبار دارد.' +
      '\nاگر خودتان وارد نشده‌اید، همین حالا رمزِ ادمین را عوض کنید.');
    if (!r.ok) return { error: 'کد فرستاده نشد: ' + (r.error || 'نامعلوم'), status: 502 };
    return { ok: true, to: r.to || [] };
  }

  /* گامِ دومِ ورودِ ادمین */
  if (p === '/signin/code' && m === 'POST') {
    const rl = await rateLimit(env, 'adminplaner-code:' + clientIp(req), 20, 900);
    if (!rl.ok) return bad('تلاش زیاد بود. چند دقیقه صبر کنید.', 429);
    const pend = await getSetting(env, 'admin2fa:pending', null);
    if (!pend || !pend.hash) return bad('کدی در جریان نیست. از اول وارد شوید.', 409);
    if (Date.now() > Number(pend.exp || 0)) {
      await setSetting(env, 'admin2fa:pending', null);
      return bad('کد منقضی شده. از اول وارد شوید.', 409);
    }
    if (Number(pend.tries || 0) >= 5) {
      await setSetting(env, 'admin2fa:pending', null);
      return bad('پنج بار اشتباه شد. از اول وارد شوید.', 429);
    }
    const code = String(body.code || '').replace(/[^0-9]/g, '');
    const okCode = code && (await checkPassword(code, pend.hash)).ok;
    if (!okCode) {
      await setSetting(env, 'admin2fa:pending',
        Object.assign({}, pend, { tries: Number(pend.tries || 0) + 1 }));
      return bad('کد درست نیست.', 401);
    }
    await setSetting(env, 'admin2fa:pending', null);
    const days = body.remember ? 7 : 1;
    const prev = await getSetting(env, 'login:admin.planer', 0);
    await setSetting(env, 'login:admin.planer', Date.now());
    await log(env, 'login', '', 'ورودِ مشترک (با کد)');
    return json({ ok: true, admin: true, name: 'ادمین', lastLogin: prev || 0 }, 200,
      { 'Set-Cookie': cookieHeader(ADMIN, await makeSession(env, ADMIN, days), days) });
  }

  /* روشن و خاموش کردنِ گامِ دوم — فقط از داخلِ پنل، یعنی کسی که همین
     حالا وارد است. */
  if (p === '/admin2fa' && m === 'POST') {
    const want = !!body.on;
    if (want && !(await siteBots(env)).length)
      return bad('اول در «تنظیمات سایت» رباتی تنظیم کنید؛ کد باید جایی برود.');
    await setSetting(env, 'admin2fa', want);
    await log(env, 'admin2fa', '', want ? 'روشن' : 'خاموش');
    return json({ ok: true, on: want });
  }

  if (p === '/signin' && m === 'POST') {
    /* سقف را دست‌ودل‌بازتر از یک کارتابلِ تنها گرفته‌ایم: این‌جا همهٔ
       کاربرها از یک فرم وارد می‌شوند و چند نفرشان می‌توانند پشتِ یک
       IP باشند. جلوی حدسِ پیاپیِ رمز را هم PBKDF2 و هم مکثِ خودِ
       بررسیِ رمز می‌گیرد. */
    const rl = await rateLimit(env, 'adminplaner-signin:' + clientIp(req), 12, 30);
    if (!rl.ok) return bad(waitMsg(rl.retry), 429);
    const rlh = await rateLimit(env, 'adminplaner-signinh:' + clientIp(req), 300, 3600);
    if (!rlh.ok) return bad('تلاش بیش از حد. یک ساعت دیگر.', 429);
    const user = String(body.user || '').trim().toLowerCase();
    const pass = String(body.password || '');
    const nope = () => bad('نام کاربری یا رمز درست نیست.', 401);
    if (!user || !pass) return nope();
    const days = body.remember ? 7 : 1;

    if (user === (await adminUser(env)).toLowerCase()) {
      const stored = await getSetting(env, ADMIN.keys.pass, '');
      if (!stored) return bad('هنوز رمزِ ادمین گذاشته نشده.', 409);
      const check = await checkPassword(pass, stored);
      if (!check.ok) {
        if (check.status === 401) await noteBadPass(env, 'admin.planer', clientIp(req));
        return check.status === 429 ? bad(check.error, 429) : nope();
      }
      /* ---------- گامِ دوم ----------
         پنلِ ادمین تا امروز فقط رمز داشت: هرکس رمز را می‌دانست —
         از روی یک مرورگرِ باز، یک کی‌لاگر، یا یک رمزِ تکراری — همه‌چیز
         را داشت. حالا اگر صاحبش خواسته باشد، یک کدِ شش‌رقمی هم به
         همان گفتگوی تلگرامی می‌رود که پشتیبان‌ها می‌روند.

         عمداً اختیاری است و پیش‌فرض خاموش: اگر ربات روزی از کار
         بیفتد، نباید صاحبِ سایت پشتِ درِ خودش بماند. راهِ خاموش کردنش
         هم از خودِ سرور هست (node server/index.js --admin-2fa off)،
         که دستِ کسی است که به سرور دسترسی دارد — یعنی همان کسی که
         اصلاً این قفل برای او نیست. */
      if (await getSetting(env, 'admin2fa', false)) {
        const r2 = await startAdminCode(env, req);
        if (r2.error) return bad(r2.error, r2.status || 503);
        return json({ needCode: true, to: r2.to });
      }
      const prev = await getSetting(env, 'login:admin.planer', 0);
      await setSetting(env, 'login:admin.planer', Date.now());
      await log(env, 'login', '', 'ورودِ مشترک');
      return json({ ok: true, admin: true, name: 'ادمین', lastLogin: prev || 0 }, 200,
        { 'Set-Cookie': cookieHeader(ADMIN, await makeSession(env, ADMIN, days), days) });
    }

    const panel = await panelByUser(env, user);
    if (!panel) return nope();
    const stored = await getSetting(env, panel.keys.pass, '');
    if (!stored) return nope();
    const check = await checkPassword(pass, stored);
    if (!check.ok) {
      if (check.status === 401) await noteBadPass(env, panel.slug, clientIp(req));
      return check.status === 429 ? bad(check.error, 429) : nope();
    }
    /* رمزِ درست را اول بررسی می‌کنیم و بعد می‌گوییم کارتابل بسته است:
       این‌طور کسی که رمز را ندارد از پیام هم چیزی نمی‌فهمد. */
    if (panel.disabled)
      return bad(panel.expired && !panel.manualOff
        ? 'مهلتِ استفاده از این کارتابل تمام شده. با مدیر تماس بگیرید.'
        : 'این کارتابل فعلاً بسته است. با مدیر تماس بگیرید.', 403);
    const loginKey = 'login:' + panel.slug;
    const prev = await getSetting(env, loginKey, 0);
    await setSetting(env, loginKey, Date.now());
    return json({ ok: true, admin: false, go: panel.page, name: panel.name,
                  lastLogin: prev || 0 }, 200,
      { 'Set-Cookie': cookieHeader(panel, await makeSession(env, panel, days), days) });
  }

  /* فراموشیِ رمز از همین صفحه: نام کاربری را می‌گیریم تا بفهمیم کدام
     کارتابل، و بقیه‌اش دقیقاً همان مسیرِ فراموشیِ خودِ کارتابل است —
     رمزِ تازه فقط به رباتِ پشتیبان می‌رود، نه به این صفحه. */
  if (p === '/forgot' && m === 'POST') {
    const rl = await rateLimit(env, 'adminplaner-forgot:' + clientIp(req), 6, 3600);
    if (!rl.ok) return bad('درخواست‌ها زیاد شد. یک ساعت دیگر.', 429);
    const user = String(body.user || '').trim().toLowerCase();
    if (!user) return bad('اول نام کاربری را بنویسید.');
    const panel = await panelByUser(env, user);
    if (!panel) return bad('چنین نام کاربری‌ای نیست.', 404);
    if (panel.disabled) return bad('این کارتابل فعلاً بسته است. با مدیر تماس بگیرید.', 403);
    return handleKartabl(env, req, panel, '/forgot', 'POST', body, helpers);
  }

  if (p === '/login' && m === 'POST') {
    const rl = await rateLimit(env, 'adminplaner-login:' + clientIp(req), 6, 30);
    if (!rl.ok) return bad(waitMsg(rl.retry), 429);
    const rlh = await rateLimit(env, 'adminplaner-loginh:' + clientIp(req), 100, 3600);
    if (!rlh.ok) return bad('تلاش بیش از حد. یک ساعت دیگر.', 429);
    const stored = await getSetting(env, ADMIN.keys.pass, '');
    const check = await checkPassword(String(body.password || ''), stored);
    if (!check.ok) return bad(check.error, check.status);
    const days = body.remember ? 7 : 1;
    const prev = await getSetting(env, 'login:admin.planer', 0);
    await setSetting(env, 'login:admin.planer', Date.now());
    await log(env, 'login', '', '');
    return json({ ok: true, lastLogin: prev || 0 }, 200,
      { 'Set-Cookie': cookieHeader(ADMIN, await makeSession(env, ADMIN, days), days) });
  }

  if (p === '/logout' && m === 'POST')
    return json({ ok: true }, 200, { 'Set-Cookie': cookieHeader(ADMIN, '', 0) });

  /* readSession برای نشستی که جایش را داده یک شیء برمی‌گرداند، نه
     null. این‌جا با solo:false هیچ‌وقت پیش نمی‌آید، ولی یک شرطِ حقیقی
     که فردا بی‌صدا به یک درِ باز تبدیل شود ارزشِ این دو خط را ندارد. */
  const raw = await readSession(env, ADMIN, req);
  const session = (raw && raw.taken) ? null : raw;
  if (p === '/me')
    return json(session
      ? { in: true, lastLogin: await getSetting(env, 'login:admin.planer', 0),
          user: await adminUser(env) }
      : { in: false, needsSetup: !(await getSetting(env, ADMIN.keys.pass, '')) });
  if (!session) return bad('وارد نشده‌اید.', 401);

  /* ---- فهرستِ کارتابل‌ها ---- */
  if (p === '/planners' && m === 'GET') {
    const rows = await all(env, 'SELECT slug, name, kind, cfg, created FROM planners ORDER BY created, slug');
    const known = new Set(rows.map(r => r.slug));
    const items = [];
    for (const r of rows) {
      let c = {};
      try { c = JSON.parse(r.cfg); } catch (e) { /* خرابش را هم نشان بده */ }
      items.push({
        slug: r.slug, name: r.name, kind: r.kind, job: c.job || '',
        user: String(c.user || r.slug).toLowerCase(),
        /* «disabled» یعنی ادمین با دست بسته؛ «closed» یعنی عملاً بسته
           است — چه با دست، چه چون مهلتش سر رسیده. */
        disabled: !!c.disabled,
        until: Number(c.until) || 0,
        closed: !!c.disabled || (Number(c.until) > 0 && Date.now() > Number(c.until)),
        off: (Array.isArray(c.off) ? c.off : []).filter(f => FEATURES.includes(f)),
        views: enabledViews(c, r.kind === 'it' ? 'it' : r.kind === 'fin' ? 'fin' : 'gen'),
        core: Object.values(PANELS).some(b => b.slug === r.slug),
        vault: Array.isArray(c.vault) ? c.vault : DEFAULT_VAULT,
        url: '/' + r.slug + '/', created: r.created,
        /* نامِ مسیرِ API — برای نشان دادنِ آدرسِ فرستندهٔ گزارشِ Veeam.
           همیشه برابرِ slug نیست: کارتابلِ سیامک «kartabl» است. */
        api: c.api || r.slug,
        /* مقصدِ بله که بارِ قبل کار کرد — تا دکمهٔ «ارسال مشخصات»
           دوباره نپرسد. رمز این‌جا نیست؛ آن هیچ‌جا ذخیره نمی‌شود. */
        phone: String(c.phone || ''), bale: String(c.bale || ''),
        /* خلاصهٔ صبحگاهی: شناسهٔ گفتگوی جداگانه (خالی یعنی به ربات‌های
           خودِ سایت) و خاموش‌بودنش. */
        digest: { chat: String((c.digest || {}).chat || ''), off: !!(c.digest || {}).off },
        hasPassword: !!(await getSetting(env, (c.keys || {}).pass || '', '')),
        hasReadOnly: !!(await getSetting(env, 'ropass:' + r.slug, '')),
        tfa: !!(await getSetting(env, 'tfa:' + r.slug, 0)),
        lastLogin: await getSetting(env, 'login:' + r.slug, 0),
        /* آخرین باری که این کارتابل واقعاً کار کرده — نه لحظهٔ زدنِ
           رمز. کسی که وارد مانده، «ورود»ش قدیمی است ولی این تازه. */
        lastSeen: await getSetting(env, 'seen:' + r.slug, 0),
        /* تلاشِ ناموفقِ ورود — تا ادمین ببیند کسی دمِ درِ کدام کارتابل
           ایستاده. خودِ رمزِ غلط ذخیره نمی‌شود. */
        badPass: await badPassOf(env, r.slug),
        /* آخرین نوبتِ پشتیبانِ خودِ این کارتابل — زنگوله از همین
           می‌فهمد که یک کانال نگرفته. تا امروز فقط در سربرگِ
           «گزارش» بود، که کسی سری‌به‌سری بازش نمی‌کند. */
        lastBackup: await getSetting(env, (c.keys || {}).last || '', null),
        hasEscrow: !!(await getSetting(env, 'escrow:' + r.slug, null)),
        builtin: false
      });
    }
    /* کارتابل‌هایی که هنوز فقط داخل کد هستند هم دیده شوند */
    for (const b of Object.values(PANELS))
      if (!known.has(b.slug))
        items.push({ slug: b.slug, name: b.name, kind: b.kind, job: '', vault: DEFAULT_VAULT,
                     user: b.user || b.slug,
                     disabled: false, closed: false, core: true, off: [], until: 0,
                     views: (VIEWS[b.kind] || []).map(v => v.id),
                     url: b.page, created: 0, builtin: true, api: b.api || b.slug,
                     phone: '', bale: '',
                     digest: { chat: '', off: false },
                     hasPassword: !!(await getSetting(env, b.keys.pass, '')),
                     hasReadOnly: !!(await getSetting(env, 'ropass:' + b.slug, '')),
                     tfa: !!(await getSetting(env, 'tfa:' + b.slug, 0)),
                     lastLogin: await getSetting(env, 'login:' + b.slug, 0),
                     lastSeen: await getSetting(env, 'seen:' + b.slug, 0),
                     badPass: await badPassOf(env, b.slug),
                     lastBackup: await getSetting(env, b.keys.last, null),
                     hasEscrow: !!(await getSetting(env, 'escrow:' + b.slug, null)) });
    return json({
      items,
      /* آخرین اجرای خلاصهٔ صبحگاهی. بی این، «هیچ پیامی نیامد» دو معنی
         دارد — «چیزی نبود» و «کار خراب است» — و از بیرون یکی به نظر
         می‌رسند. */
      digestLog: await getSetting(env, DIGEST_LOG, null),
      kinds: [
        { id: 'gen', label: 'عمومی', icon: 'folder',
          note: 'داشبورد، چک‌لیست ماهانه، برنامهٔ روزانه، دیتای شخصی، دستیار — برای هر شغلی' },
        { id: 'it', label: 'مدیر IT', icon: 'monitor',
          note: 'همهٔ بخش‌های عمومی، به‌علاوهٔ سرورها و بکاپ، شرکت‌ها، MVPN و تبدیل تاریخ' },
        { id: 'fin', label: 'مالی', icon: 'money',
          note: 'اسناد دریافتنی و پرداختنی، بدهی‌ها، منابع و مصارف، بانک، بودجه و طرف‌حساب‌ها' }
      ],
      /* پیشنهادِ هر شغل هم می‌رود، تا پنل با انتخابِ شغل تیک‌ها را
         همان‌جا جابه‌جا کند. */
      jobs: Object.entries(JOBS).map(([id, j]) => ({ id, label: j.label, views: j.views || [] })),
      vaultTypes: [{ id: 'creds', label: 'شرکت‌ها و رمزها' }, { id: 'inst', label: 'اقساط و وام' },
                   { id: 'contacts', label: 'دفتر تلفن' }, { id: 'exp', label: 'هزینه‌ها' },
                   { id: 'table', label: 'جدول دل‌خواه' }],
      features: [
        { id: 'pass', label: 'عوض کردن رمز ورود', note: 'کاربر بتواند رمز ورودِ خودش را عوض کند' },
        { id: 'backup', label: 'تنظیم رباتِ پشتیبان', note: 'ربات و گفتگوی پشتیبان و ارسال دستی' },
        { id: 'ai', label: 'دستیار هوشمند', note: 'خودِ دستیار — بخشش از نوار کنار برداشته می‌شود' },
        { id: 'aikey', label: 'تنظیم موتور دستیار', note: 'کاربر نتواند کلید هوش مصنوعی را عوض کند' },
        { id: 'vault', label: 'دیتای شخصی', note: 'بخش رمزدارِ شخصی کاربر' },
        { id: 'files', label: 'پشتیبان و بازیابی دستی', note: 'دکمه‌های گرفتن و برگرداندن فایل' },
        { id: 'xlsx', label: 'خواندن از اکسل', note: 'یک‌بار فایل را می‌خواند و داخل کارتابل می‌نشاند — بعدش دیگر به فایل کاری ندارد' },
        { id: 'folder', label: 'آینهٔ اکسل روی سیستم', note: 'اتصال همیشگی به پوشهٔ مشترک — با «خواندن از اکسل» فرق دارد' },
        { id: 'export', label: 'خروجیِ اکسل از جدول‌ها', note: 'دکمهٔ اکسل کنارِ سرتیترِ هر جدول، به‌علاوهٔ اکسل و PDFِ برنامهٔ ماه — دقیقاً همان چیزی که روی صفحه دیده می‌شود بیرون می‌آید، با جست‌وجو و فیلتر و ترتیبش' },
        { id: 'charts', label: 'چیدنِ نمودارهای داشبورد', note: 'کاربر نمودارهای آماده را خاموش و روشن کند و از جدول‌های خودش نمودار بسازد' }
      ],
      /* بخش‌های خودِ کارتابل، جدا برای هر نوع */
      views: VIEWS,
      escrowReady: !!(await getSetting(env, 'vaultEscrowPub', null)),
      adminBadPass: await badPassOf(env, 'admin.planer'),
      /* بدونِ توکنِ بله دکمهٔ «ارسال مشخصات» کاری از پیش نمی‌برد، پس
         همان‌جا می‌گوید اول کجا را پر کنند. */
      baleReady: !!String(((await getSetting(env, SITE_KEY, {})) || {}).baleToken || '').trim(),
      /* آخرین تلاشِ پشتیبانِ همگانی — تا اگر نرفته، همین‌جا دیده شود
         و لازم نباشد کسی حدس بزند چرا چیزی نیامده. */
      backupAll: await getSetting(env, BK_LAST, null),
      /* پیام‌های پشتیبانیِ خوانده‌نشده — زنگوله از همین خبر می‌دهد */
      msgNews: await msgNews(env),
      /* خطاهای برنامه در شبانه‌روزِ گذشته. سرویس خودش سرِ هر خطای تازه
         پیام می‌دهد، ولی پیام در انبوهِ گفتگو گم می‌شود؛ این‌جا همیشه
         جلوی چشم است تا کسی که وارد پنل می‌شود ببیند چیزی هست یا نه. */
      appErrors: await appErrorSummary(env)
    });
  }

  /* خلاصهٔ خطاهای برنامه. جزئیات در «ops.sh errors» است؛ این‌جا فقط
   باید بگوید «چیزی هست یا نه» و چه چیزی. */
async function appErrorSummary(env) {
  try {
    const since = Date.now() - 86400000;
    const rows = await all(env,
      `SELECT method, path, msg, n, last FROM app_errors
        WHERE last >= ? ORDER BY n DESC LIMIT 5`, since);
    if (!rows.length) return { kinds: 0, total: 0, top: [] };
    const sum = await one(env,
      'SELECT COUNT(*) k, COALESCE(SUM(n),0) n FROM app_errors WHERE last >= ?', since);
    return { kinds: Number(sum.k) || 0, total: Number(sum.n) || 0,
             top: rows.map(r => ({ method: r.method, path: r.path,
                                   msg: String(r.msg || '').slice(0, 120),
                                   n: Number(r.n) || 0, last: Number(r.last) || 0 })) };
  } catch (e) { return { kinds: 0, total: 0, top: [] }; }
}

/* ---- مقاله‌های دامنهٔ پنل ----
   متنش ساده است، نه HTML: هر خطِ خالی پاراگراف، «## » تیتر، «- »
   فهرست. چرایش در src/slnews.js. */
async function handleArticles(env, p, m, body) {
  if (p === '/articles' && m === 'GET') {
    const rows = await all(env,
      `SELECT slug, title, excerpt, created, updated, published,
              length(body) AS size FROM sl_articles ORDER BY created DESC`).catch(() => []);
    return json({ ok: true, articles: rows });
  }

  const one0 = /^\/articles\/([a-z0-9-]+)$/.exec(p);
  if (one0 && m === 'GET') {
    const row = await one(env, 'SELECT * FROM sl_articles WHERE slug=?', one0[1]);
    if (!row) return bad('مقاله پیدا نشد.', 404);
    return json({ ok: true, article: row });
  }

  if (p === '/articles' && m === 'POST') {
    const slug = String(body.slug || '').trim().toLowerCase();
    const title = String(body.title || '').trim().slice(0, 120);
    if (!SL_SLUG.test(slug))
      return bad('نشانی فقط حروف انگلیسی کوچک، عدد و خط تیره — بین ۲ تا ۴۸ حرف.');
    if (!title) return bad('عنوان لازم است.');
    if (slug === 'maghale') return bad('این نشانی مالِ خودِ فهرست است.');
    const now = Date.now();
    const cur = await one(env, 'SELECT created FROM sl_articles WHERE slug=?', slug);
    await run(env, `INSERT INTO sl_articles(slug,title,excerpt,body,created,updated,published)
      VALUES(?,?,?,?,?,?,?)
      ON CONFLICT(slug) DO UPDATE SET title=excluded.title, excerpt=excluded.excerpt,
        body=excluded.body, updated=excluded.updated, published=excluded.published`,
      slug, title, String(body.excerpt || '').trim().slice(0, 300),
      String(body.body || ''), (cur && cur.created) || now, now,
      body.published ? 1 : 0);
    await log(env, cur ? 'article-edit' : 'article-new', slug, title.slice(0, 40));
    return json({ ok: true, slug, url: '/maghale/' + slug + '/' });
  }

  if (one0 && m === 'DELETE') {
    await run(env, 'DELETE FROM sl_articles WHERE slug=?', one0[1]);
    await log(env, 'article-del', one0[1], '');
    return json({ ok: true });
  }
  return null;
}

/* ---- ساختنِ کارتابل ---- */
  {
    const r = await handleArticles(env, p, m, body);
    if (r) return r;
  }

  if (p === '/planners' && m === 'POST') {
    const name = String(body.name || '').trim().slice(0, 40);
    const slug = String(body.slug || '').trim().toLowerCase();
    const kind = String(body.kind || 'gen');
    const job = String(body.job || '');
    if (!name) return bad('نام شخص را بنویسید.');
    if (!SLUG_RE.test(slug))
      return bad('آدرس فقط حروف انگلیسی کوچک، عدد و خط تیره — بین ۲ تا ۳۱ حرف.');
    if (RESERVED.has(slug)) return bad('این آدرس مالِ خودِ سایت است. یکی دیگر انتخاب کنید.');
    if (!KINDS.has(kind)) return bad('نوع کارتابل درست نیست.');
    if (job && !JOBS[job]) return bad('شغل انتخاب‌شده را نمی‌شناسم.');
    if (await one(env, 'SELECT slug FROM planners WHERE slug=?', slug))
      return bad('کارتابلی با این آدرس هست.');
    if (Object.values(PANELS).some(b => b.slug === slug))
      return bad('کارتابلی با این آدرس هست.');

    /* نام کاربری: اگر چیزی نگفته باشد، همان آدرس. */
    const user = (String(body.user || '').trim() || slug).toLowerCase();
    if (!USER_RE.test(user))
      return bad('نام کاربری فقط حروف انگلیسی کوچک، عدد، نقطه، خط تیره و زیرخط — بین ۲ تا ۳۱ حرف.');
    if (await userTaken(env, user))
      return bad('این نام کاربری گرفته شده.');

    /* تیکِ ادمین در همان فرمِ ساخت هم خوانده می‌شود؛ اگر چیزی نگفته
       باشد، پیشنهادِ شغل می‌نشیند. */
    const allViews = (VIEWS[kind] || []).map(v => v.id);
    const views = Array.isArray(body.views)
      ? body.views.filter(v => allViews.includes(v)) : null;
    const vault = cleanVault(body.vault);
    const cfg = freshConfig(slug, name, kind, job, vault.length ? vault : DEFAULT_VAULT);
    cfg.user = user;
    /* مهلت را هم می‌شود همین‌جا گذاشت، نه اینکه اول بسازی و بعد ویرایش
       کنی — مخصوصاً وقتی کارتابل از روی یک سفارشِ چندروزه ساخته می‌شود. */
    const until0 = untilFrom(body);
    if (typeof until0 === 'string') return bad(until0);
    if (until0) cfg.until = until0;
    if (views) cfg.views = views;
    const pass = String(body.password || '').trim() || newPassword();
    await run(env, 'INSERT INTO planners(slug,name,kind,cfg,created) VALUES(?,?,?,?,?)',
      slug, name, kind, JSON.stringify(cfg), Date.now());
    await setSetting(env, cfg.keys.pass, await hashPassword(pass));
    await setSetting(env, cfg.keys.gen, 1);
    await log(env, 'create', slug, kind + (job ? '/' + job : ''));
    /* رمز فقط همین یک‌بار برمی‌گردد — جایی ذخیره نمی‌شود. */
    return json({ ok: true, slug, url: '/' + slug + '/', user, password: pass });
  }

  /* از این‌جا به بعد همه دربارهٔ یک کارتابلِ مشخص‌اند */
  const mSlug = p.match(/^\/planners\/([a-z0-9-]+)(\/[a-z-]+)?$/);
  if (mSlug) {
    const slug = mSlug[1];
    const sub = mSlug[2] || '';
    const panel = await panelBySlug(env, slug);
    if (!panel) return bad('چنین کارتابلی نیست.', 404);
    const row = await one(env, 'SELECT cfg, kind FROM planners WHERE slug=?', slug);
    const row0 = row || {};
    const builtin = !row;
    /* سه کارتابلِ اصلی داخلِ خودِ کد هم هستند: با پاک شدنِ ردیفشان
       دوباره سبز می‌شوند، ولی داده‌شان رفته. پس حذفشان اصلاً نباید
       شروع شود. غیرفعال‌کردنشان اشکالی ندارد، چون برگشت‌پذیر است. */
    const core = Object.values(PANELS).some(b => b.slug === slug);

    /* --- ویرایش: نام، شغل، بخش‌های شخصی --- */
    if (sub === '' && m === 'PUT') {
      if (builtin) return bad('این کارتابل هنوز در جدول نیست؛ یک‌بار مهاجرتش کنید.', 409);
      let cfg;
      try { cfg = JSON.parse(row.cfg); } catch (e) { return bad('تنظیماتِ این کارتابل خوانا نیست.', 500); }
      const name = String(body.name || '').trim().slice(0, 40);
      if (name) { cfg.title = 'کارتابل ماهانه ' + name; }
      if (typeof body.job === 'string') {
        if (body.job && !JOBS[body.job]) return bad('شغل انتخاب‌شده را نمی‌شناسم.');
        cfg.job = body.job;
      }
      if (typeof body.user === 'string' && body.user.trim()) {
        const user = body.user.trim().toLowerCase();
        if (!USER_RE.test(user))
          return bad('نام کاربری فقط حروف انگلیسی کوچک، عدد، نقطه، خط تیره و زیرخط — بین ۲ تا ۳۱ حرف.');
        if (await userTaken(env, user, slug)) return bad('این نام کاربری گرفته شده.');
        cfg.user = user;
      }
      if (body.until !== undefined || body.days !== undefined) {
        /* خالی یا صفر یعنی بی‌مهلت. سقفِ ده سال تا یک رقمِ اضافه
           تاریخ را پرت نکند. */
        const u = untilFrom(body);
        if (typeof u === 'string') return bad(u);
        if (u !== null) cfg.until = u;
        else cfg.until = 0;
      }
      if (body.off !== undefined) {
        if (!Array.isArray(body.off)) return bad('فهرست بخش‌های بسته درست نیست.');
        const bad_ = body.off.filter(f => !FEATURES.includes(f));
        if (bad_.length) return bad('بخشِ ناشناخته: ' + bad_.join('، '));
        cfg.off = [...new Set(body.off)];
      }
      if (body.views !== undefined) {
        if (!Array.isArray(body.views)) return bad('فهرست بخش‌های کارتابل درست نیست.');
        const kind = row0.kind === 'it' ? 'it' : row0.kind === 'fin' ? 'fin' : 'gen';
        const all = (VIEWS[kind] || []).map(v => v.id);
        const bad2 = body.views.filter(v => !all.includes(v));
        if (bad2.length) return bad('بخشِ ناشناخته: ' + bad2.join('، '));
        /* کفِ این فهرست یک است، نه صفر. فرمِ پنل این بلوک را شرطی
           می‌سازد و اگر رندر نشده باشد، صفرتا تیک می‌فرستاد — و یک
           ذخیرهٔ ساده (مثلاً عوض کردنِ نام) همهٔ بخش‌های کارتابل را
           می‌بست. داده‌ها سرِ جایشان می‌مانند، ولی کاربر صبح می‌بیند
           نصفِ کارتابلش نیست.
           کارتابلِ «عمومی» استثناست: پیش‌فرضش بسته است. */
        if (!body.views.length && kind !== 'gen')
          return bad('دست‌کم یک بخشِ کارتابل باید باز بماند.');
        cfg.views = [...new Set(body.views)];
      }
      if (body.digest !== undefined) {
        const d = body.digest && typeof body.digest === 'object' ? body.digest : {};
        /* شناسهٔ گفتگوی تلگرام عدد است و می‌تواند منفی باشد (گروه‌ها)؛
           «@name» هم قبول است برای کانالِ عمومی. هر چیزِ دیگری رد
           می‌شود، وگرنه خلاصه هر روز بی‌صدا به جایی نمی‌رسد. */
        const chat = String(d.chat == null ? '' : d.chat).trim();
        if (chat && !/^(-?\d{5,20}|@[A-Za-z][A-Za-z0-9_]{4,31})$/.test(chat))
          return bad('شناسهٔ گفتگو باید عدد باشد یا «@نام‌کانال».');
        cfg.digest = { chat, off: !!d.off };
      }
      if (body.vault !== undefined) {
        const v = cleanVault(body.vault);
        if (!v.length) return bad('دست‌کم یک بخش باید باز بماند.');
        cfg.vault = v;
      }
      await run(env, 'UPDATE planners SET name=COALESCE(NULLIF(?,\'\'), name), cfg=? WHERE slug=?',
        name, JSON.stringify(cfg), slug);
      await log(env, 'update', slug, Object.keys(body).join(','));
      return json({ ok: true });
    }

    /* --- حذف --- */
    if (sub === '' && m === 'DELETE') {
      if (builtin || core) return bad('کارتابل‌های اصلی حذف نمی‌شوند — می‌توانید غیرفعالشان کنید.', 403);
      /* سافاری خودش آدرسِ کامل را داخل کادر می‌ریزد و تأیید هیچ‌وقت
         نمی‌خواند. آخرین تکهٔ آدرس همان چیزی است که خواسته‌ایم. */
      const typed = String(body.confirm || '').trim().toLowerCase()
        .replace(/^https?:\/\//, '').replace(/[?#].*$/, '')
        .replace(/\/+$/, '').split('/').filter(Boolean).pop() || '';
      if (typed !== slug)
        return bad('برای حذف، آدرس کارتابل را دقیقاً تایپ کنید.');
      const keys = panel.keys || {};

      /* ---------- سنگِ قبر ----------
         حذف تا امروز هیچ راهِ برگشتی نداشت: ردیفِ کارتابل، داده،
         تنظیمات، و حتی تاریخچهٔ نسخه‌ها — که خودش شبکهٔ ایمنیِ
         «برگرد به دیروز» است — همه با هم می‌رفتند. تأیید داشت، ولی
         تأیید جلوی اشتباهِ مطمئن را نمی‌گیرد.
         حالا پیش از پاک کردن یک نسخهٔ کامل کنار می‌ماند. سی روز.
         چون در settings می‌نشیند، در پشتیبانِ شبانهٔ دیتابیس هم
         می‌آید — یعنی حتی اگر همین سی روز هم بگذرد، از آن‌جا
         درمی‌آید. */
      try {
        const row = await one(env, 'SELECT slug, name, kind, cfg, created FROM planners WHERE slug=?', slug);
        const d = await loadKartabl(env, panel).catch(() => ({ state: null, db: null }));
        await setSetting(env, 'tomb:' + slug, {
          at: Date.now(), row: row || null,
          state: d.state || null, db: d.db || null,
          /* رمز هم می‌ماند، همان‌طور که هست — درهم‌شده، نه خودش.
             بی این، کارتابلِ برگشته قفل است و باید رمزِ تازه بگذاری. */
          pass: await getSetting(env, keys.pass, ''),
          gen: await getSetting(env, keys.gen, 1)
        });
      } catch (e) { /* اگر سنگِ قبر نشد، حذف نباید بخوابد */ }

      await run(env, 'DELETE FROM planners WHERE slug=?', slug);
      await run(env, 'DELETE FROM kartabl WHERE k IN (?,?)', keys.state, keys.db);
      try { await run(env, 'DELETE FROM kartabl_hist WHERE k IN (?,?)', keys.state, keys.db); } catch (e) {}
      for (const k of [keys.pass, keys.gen, keys.last, keys.reset,
                       'login:' + slug, 'seen:' + slug, 'badpass:' + slug,
                       'escrow:' + slug])
        await run(env, 'DELETE FROM settings WHERE k=?', k);
      /* پیوست‌ها هم می‌روند: بایتشان روی دیسک می‌ماند و هیچ‌کس دیگر
         نمی‌داند مالِ چه بوده. */
      try { await dropPlannerFiles(env, slug); } catch (e) { }
      try { await dropPlannerPush(env, slug); } catch (e) { }
      await log(env, 'delete', slug, '');
      /* صفحه همین را به آدم می‌گوید: حذف شد، ولی تا سی روز برگشتنی
         است. بی این جمله، کسی که اشتباه کرده فکر می‌کند کار تمام است. */
      return json({ ok: true, undoDays: 30 });
    }

    /* --- غیرفعال یا فعال کردن ---
       برخلافِ حذف، این کار برگشت‌پذیر است: داده و رمز و تاریخچه سرِ
       جایشان می‌مانند، فقط در بسته می‌شود و پشتیبانِ خودکار هم برایش
       نمی‌رود. */
    if (sub === '/state' && m === 'POST') {
      if (builtin) return bad('این کارتابل هنوز در جدول نیست؛ یک‌بار مهاجرتش کنید.', 409);
      let cfg;
      try { cfg = JSON.parse(row.cfg); } catch (e) { return bad('تنظیماتِ این کارتابل خوانا نیست.', 500); }
      const off = !!body.disabled;
      cfg.disabled = off;
      /* روشن‌کردنِ کارتابلی که مهلتش گذشته، بدون برداشتنِ مهلت بی‌فایده
         است: لحظهٔ بعد دوباره خودش بسته می‌شود. */
      if (!off && Number(cfg.until) && Date.now() > Number(cfg.until)) {
        const u = untilFrom(body);
        if (typeof u === 'string') return bad(u);
        cfg.until = u || 0;
      }
      await run(env, 'UPDATE planners SET cfg=? WHERE slug=?', JSON.stringify(cfg), slug);
      /* هر دستگاهی که وارد مانده باید بیرون بیفتد، وگرنه تا وقتی کوکی
         دارد کارتابلِ بسته هم برایش باز می‌ماند. */
      if (off) await setSetting(env, panel.keys.gen, (await getSetting(env, panel.keys.gen, 1)) + 1);
      await log(env, off ? 'disable' : 'enable', slug, '');
      return json({ ok: true, disabled: off });
    }

    /* --- خلاصهٔ صبحگاهی، همین حالا ---
       بی این دکمه، چیزی که فقط ساعتِ هفتِ صبح اجرا می‌شود عملاً
       امتحان نمی‌شود: ادمین باید بتواند همین‌جا ببیند پیام می‌رود یا
       نه، و اگر نرفت چرا. */
    if (sub === '/digest' && m === 'POST') {
      const r = await digestFor(env, panel).catch(e => ({
        slug, ok: false, n: 0, sent: 0, quiet: false, skipped: '',
        error: e && e.message ? e.message : 'خطای ناشناخته' }));
      await log(env, 'digest', slug, r && r.ok ? 'ok' : (r && r.error) || '');
      if (r && r.quiet)
        return json({ ok: true, quiet: true,
          note: 'چیزی برای گفتن نبود، پس پیامی نرفت — نه کاری عقب است نه سررسیدی نزدیک.' });
      if (r && r.skipped) return json({ ok: true, note: 'این کارتابل خلاصه نمی‌گیرد (' + r.skipped + ').' });
      if (!r || !r.ok) return bad('خلاصه نرفت: ' + ((r && r.error) || 'دلیلش معلوم نشد'), 502);
      return json({ ok: true, n: r.n, note: 'خلاصه فرستاده شد.' });
    }

    /* --- رمزِ ورود به کارتابل --- */
    if (sub === '/password' && m === 'POST') {
      const pass = String(body.password || '').trim() || newPassword();
      if (pass.length < 8) return bad('رمز کوتاه است — دست‌کم ۸ حرف.');
      await setSetting(env, panel.keys.pass, await hashPassword(pass));
      /* شمارهٔ نسل بالا می‌رود: هر دستگاهی که وارد مانده بیرون می‌افتد. */
      await setSetting(env, panel.keys.gen, (await getSetting(env, panel.keys.gen, 1)) + 1);
      await log(env, 'password', slug, '');
      return json({ ok: true, password: pass });
    }

    /* --- رمزِ دومِ فقط‌خواندنی ---
       برای وقتی که باید جدولی را دستِ کسی داد بی‌آنکه بتواند چیزی
       را عوض کند. POST می‌گذارد یا عوض می‌کند، DELETE برش می‌دارد؛
       هر دو فقط نشست‌های خواننده‌ها را می‌بندند و به نشستِ خودِ
       صاحبِ کارتابل دست نمی‌زنند. */
    if (sub === '/ropassword') {
      const roKey = 'ropass:' + slug, roGen = 'rogen:' + slug;
      if (m === 'POST') {
        const pass = String(body.password || '').trim() || newPassword();
        if (pass.length < 8) return bad('رمز کوتاه است — دست‌کم ۸ حرف.');
        /* یکی بودنِ این دو یعنی صاحبِ کارتابل هم خواننده می‌شود. */
        const main = await getSetting(env, panel.keys.pass, '');
        if (main && (await checkPassword(pass, main)).ok)
          return bad('این همان رمزِ اصلی است؛ رمزِ خواندن باید جدا باشد.');
        await setSetting(env, roKey, await hashPassword(pass));
        await setSetting(env, roGen, (await getSetting(env, roGen, 1)) + 1);
        await log(env, 'ropassword', slug, '');
        return json({ ok: true, password: pass });
      }
      if (m === 'DELETE') {
        await run(env, 'DELETE FROM settings WHERE k=?', roKey);
        await setSetting(env, roGen, (await getSetting(env, roGen, 1)) + 1);
        await log(env, 'ropassword-off', slug, '');
        return json({ ok: true });
      }
    }

    /* --- تأیید دو مرحله‌ای: فقط خاموش‌کردن ---
       مدیر روشنش نمی‌کند، چون روشن‌کردن یعنی قفل‌کردنِ درِ کسِ دیگر
       بی‌آنکه معلوم باشد پیام به او می‌رسد یا نه. خودِ صاحبِ کارتابل
       روشنش می‌کند و همان‌جا یک پیامِ آزمایشی می‌رود.

       ولی خاموش‌کردن از این‌جا لازم است: اگر بله برای کسی از کار
       بیفتد یا گفتگویش را پاک کند، پشتِ در می‌ماند و این تنها راهِ
       برگشت است. */
    if (sub === '/tfa' && m === 'DELETE') {
      await run(env, 'DELETE FROM settings WHERE k=?', 'tfa:' + slug);
      await log(env, 'tfa-off', slug, '');
      return json({ ok: true });
    }

    /* --- فرستادنِ مشخصاتِ ورود با بله ---    /* --- فرستادنِ مشخصاتِ ورود با بله ---
       دو حالت دارد و هر دو صادق‌اند:
         • «همین رمز را بفرست» — رمزی که ادمین تایپ کرده با درهمِ
           ذخیره‌شده سنجیده می‌شود. اگر یکی نبود، پیام نمی‌رود. یعنی
           هیچ‌وقت رمزی که کار نمی‌کند فرستاده نمی‌شود، و کسی هم از
           کارتابلش بیرون نمی‌افتد.
         • «رمزِ تازه بگذار» — همان لحظه رمز گذاشته می‌شود و بعد پیام
           می‌رود، پس متنِ پیام حتماً درست است. بهایش این است که هر
           دستگاهی که وارد مانده بیرون می‌افتد — مثلِ دکمهٔ «رمز ورود».

       رمز هیچ‌جا ذخیره نمی‌شود: نه در تنظیمات، نه در لاگ. */
    if (sub === '/send-creds' && m === 'POST') {
      const st = (await getSetting(env, SITE_KEY, {})) || {};
      const token = String(st.baleToken || '').trim();
      if (!token) return bad('اول توکنِ رباتِ بله را در سربرگِ «سایت» بگذارید.');

      let cfg = null;
      if (!builtin) {
        try { cfg = JSON.parse(row.cfg); }
        catch (e) { return bad('تنظیماتِ این کارتابل خوانا نیست.', 500); }
      }
      const user = String((cfg && cfg.user) || panel.user || slug).toLowerCase();

      /* مقصد: یا شناسهٔ گفتگو، یا شمارهٔ موبایلی که همان آدم یک‌بار به
         رباتِ بله داده. شماره راحت‌تر است ولی فقط وقتی کار می‌کند که
         آن سلامِ اول را کرده باشد — وگرنه بله راهی برای رساندنِ پیام
         ندارد و باید شناسهٔ گفتگو را دستی داد. */
      const chatOf = v => latinDigits(v).replace(/[^\d-]/g, '');
      const askPhone = String(body.phone || '').trim();
      let chat = chatOf(body.chat);
      let phone = phoneOf(askPhone);
      if (askPhone && !phone)
        return bad('شمارهٔ موبایل درست نیست — مثلِ ۰۹۱۲۱۲۳۴۵۶۷.');
      /* چیزی ننوشته؟ همان چیزی که بارِ قبل کار کرد. */
      if (!chat && !phone) {
        chat = chatOf(cfg && cfg.bale);
        phone = phoneOf(cfg && cfg.phone);
      }
      if (!chat && phone) {
        chat = await baleChatOf(env, phone);
        if (!chat) return bad('این شماره هنوز به رباتِ بله سلام نکرده، پس بله راهی برای ' +
          'رساندنِ پیام ندارد. از خودش بخواهید یک‌بار رباتِ بله را باز کند و شماره‌اش ' +
          'را بدهد — یا شناسهٔ گفتگویش را همین‌جا بنویسید.');
      }
      if (!chat) return bad('شمارهٔ موبایل یا شناسهٔ گفتگوی بله را بنویسید.');

      const typed = String(body.password || '').trim();
      const fresh = !!body.reset;
      const pass = fresh ? (typed || newPassword()) : typed;
      if (!pass) return bad('رمز را بنویسید، یا گزینهٔ «رمزِ تازه بگذار» را بزنید.');
      if (fresh && pass.length < 8) return bad('رمز کوتاه است — دست‌کم ۸ حرف.');
      if (!fresh) {
        const stored = await getSetting(env, panel.keys.pass, '');
        if (!stored) return bad('این کارتابل هنوز رمزی ندارد؛ «رمزِ تازه بگذار» را بزنید.');
        /* checkPassword یک شیء برمی‌گرداند، نه بله/نه — و شیء همیشه
           راست است. پس باید .ok را خواند، وگرنه هر رمزی قبول می‌شود. */
        if (!(await checkPassword(pass, stored)).ok)
          return bad('این رمز با رمزِ فعلیِ کارتابل یکی نیست، پس پیامی نرفت. یا درستش را ' +
                     'بنویسید، یا «رمزِ تازه بگذار» را بزنید.');
      }

      /* ترتیب: اول رمز گذاشته شود، بعد پیام برود. برعکسش یعنی ممکن است
         پیامی برود که رمزش هنوز ننشسته. اگر پیام نرفت، رمزِ تازه در
         همین جواب برمی‌گردد تا ادمین دستی برساندش — وگرنه کاربر با
         رمزی می‌ماند که هیچ‌کس نمی‌داند. */
      if (fresh) {
        await setSetting(env, panel.keys.pass, await hashPassword(pass));
        await setSetting(env, panel.keys.gen, (await getSetting(env, panel.keys.gen, 1)) + 1);
        await log(env, 'password', slug, 'send-creds');
      }

      let sent = false, err = '';
      try {
        const r = await fetch(BOT_API.bale(token) + '/sendMessage', {
          method: 'POST', headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ chat_id: chat, text: credsText(user, pass) })
        });
        const d = await r.json().catch(() => ({}));
        if (d && d.ok) sent = true;
        else err = 'ربات نپذیرفت: ' + ((d && d.description) || 'پاسخِ نامفهوم');
      } catch (e) { err = 'به رباتِ بله نرسیدیم: ' + e.message; }

      /* مقصدی که کار کرد یادِ کارتابل می‌ماند تا بارِ بعد تایپ نشود.
         رمز نه — آن هیچ‌جا نمی‌نشیند. */
      if (sent && cfg) {
        if (chat) cfg.bale = chat;
        if (phone) cfg.phone = phone;
        await run(env, 'UPDATE planners SET cfg=? WHERE slug=?', JSON.stringify(cfg), slug);
      }
      if (!sent)
        return json({ error: err, password: fresh ? pass : undefined, reset: fresh }, 502);
      await log(env, 'send-creds', slug, 'bale');
      return json({ ok: true, chat, reset: fresh, password: fresh ? pass : undefined });
    }

    /* --- کلیدِ فرستندهٔ گزارشِ Veeam ---
       سرورِ sltech به شبکهٔ داخلیِ شرکت دسترسی ندارد، پس نمی‌تواند
       خودش سراغِ Veeam برود؛ یک اسکریپتِ کوچک آن طرف می‌نشیند و
       گزارش را می‌فرستد. این کلید فقط همان یک کار را می‌کند: با آن
       نمی‌شود کارتابل را خواند یا چیزی در آن نوشت.

       کلید درهم‌شده ذخیره می‌شود، نه خودش — همان قاعدهٔ رمزِ ورود.
       پس فقط همان یک بار که ساخته می‌شود دیده می‌شود؛ اگر گم شد یکی
       تازه بسازید و همان لحظه قبلی از کار می‌افتد. */
    if (sub === '/veeam-key' && m === 'GET') {
      const [has, rep] = await Promise.all([
        getSetting(env, 'veeamKey:' + slug, ''),
        getSetting(env, 'veeam:' + slug, null)
      ]);
      return json({ ok: true, set: !!has,
                    last: rep ? { at: rep.at || 0, host: rep.host || '',
                                  jobs: (rep.jobs || []).length,
                                  error: rep.error || '' } : null });
    }

    if (sub === '/veeam-key' && m === 'POST') {
      /* کلید را سرور می‌سازد، نه ادمین: کلیدی که آدم انتخاب کند،
         کلیدی است که آدم حدس می‌زند. */
      const ab = 'abcdefghijkmnpqrstuvwxyz23456789';
      let key = '';
      for (const x of crypto.getRandomValues(new Uint8Array(32))) key += ab[x % ab.length];
      await setSetting(env, 'veeamKey:' + slug, await hashPassword(key));
      await log(env, 'veeam-key', slug, '');
      return json({ ok: true, key });
    }

    if (sub === '/veeam-key' && m === 'DELETE') {
      await run(env, 'DELETE FROM settings WHERE k=?', 'veeamKey:' + slug);
      await log(env, 'veeam-key-del', slug, '');
      return json({ ok: true });
    }

    /* --- بستهٔ پیچیدهٔ رمزِ دیتای شخصی --- */
    if (sub === '/escrow' && m === 'GET') {
      const e = await getSetting(env, 'escrow:' + slug, null);
      if (!e) return bad('این کاربر هنوز رمزِ دیتای شخصی‌اش را به کلیدِ ادمین نسپرده.', 404);
      return json({ ok: true, escrow: e });
    }

    /* --- خواندن و نوشتنِ خودِ صندوق، برای عوض‌کردنِ رمزش --- */
    if (sub === '/vault' && m === 'GET') {
      const r = await one(env, 'SELECT v FROM kartabl WHERE k=?', panel.keys.state);
      if (!r) return bad('این کارتابل هنوز داده‌ای ندارد.', 404);
      let st;
      try { st = JSON.parse(r.v); } catch (e) { return bad('دادهٔ این کارتابل خوانا نیست.', 500); }
      return json({ ok: true, vault: st.personalVault || null,
                    recovery: st.personalRecovery || null });
    }

    if (sub === '/vault' && m === 'PUT') {
      if (!body.vault || !body.vault.cipher) return bad('صندوقِ تازه ناقص است.');
      const r = await one(env, 'SELECT v, rev FROM kartabl WHERE k=?', panel.keys.state);
      if (!r) return bad('این کارتابل هنوز داده‌ای ندارد.', 404);
      let st;
      try { st = JSON.parse(r.v); } catch (e) { return bad('دادهٔ این کارتابل خوانا نیست.', 500); }
      /* فقط همین سه کلید دست می‌خورد. بقیهٔ کارتابل حتی خوانده هم
         نمی‌شود که اشتباهی جایی برود. */
      st.personalVault = body.vault;
      st.personalRecovery = body.recovery || null;
      const rev = (r.rev || 0) + 1;
      await run(env, 'UPDATE kartabl SET v=?, rev=?, updated=? WHERE k=?',
        JSON.stringify(st), rev, Date.now(), panel.keys.state);
      if (body.escrow) await setSetting(env, 'escrow:' + slug, body.escrow);
      await log(env, 'vault-password', slug, '');
      return json({ ok: true, rev });
    }
  }

  /* ---- رمزِ خودِ ادمین ---- */
  /* ---- تنظیماتِ سایت ----
     چیزهایی که به کد ربطی ندارند و باید بدون انتشارِ تازه عوض شوند:
     راه‌های تماس، شمارهٔ کارت، پلن‌ها، و توکنِ ربات‌ها.

     توکن‌ها یک‌طرفه‌اند: نوشته می‌شوند ولی هیچ‌وقت برنمی‌گردند. پنل فقط
     می‌گوید «گذاشته شده یا نه» و چهار رقمِ آخر را نشان می‌دهد تا بشود
     تشخیص داد کدام است — وگرنه هر کسی که یک‌بار به پنل برسد می‌توانست
     توکن را بردارد و ببرد. */
  if (p === '/site' && m === 'GET') {
    const st = await getSetting(env, SITE_KEY, {});
    /* «توکن گذاشته شده» با «کانالِ زنده» فرق دارد: توکنِ بی‌شناسهٔ
       گفتگو کانال نیست. و همین چند خط پایین‌تر در صفحه نوشته می‌شود،
       چون کسی نباید لازم باشد یادش بماند که کدِ بازیابی از کجا
       می‌آید — یک بار همین فراموش شد. */
    return json({ ok: true, site: publicSite(st), bots: botState(st, await oldBot(env)),
                  botsLive: (await siteBots(env)).map(b => b.label || b.kind) });
  }

  if (p === '/site' && m === 'PUT') {
    const cur = await getSetting(env, SITE_KEY, {});
    const next = cleanSite(body, cur);
    if (next.error) return bad(next.error);
    await setSetting(env, SITE_KEY, next.site);
    /* «-» رباتِ قدیمی را برمی‌دارد — توکن و گفتگو با هم، چون نیمه‌اش
       فقط یک خطای دیگر است. */
    if (String(body.oldToken || '').trim() === '-')
      for (const k of OLD_BOT) await setSetting(env, k, '');
    await log(env, 'site', '', Object.keys(body || {}).join(','));
    return json({ ok: true, site: publicSite(next.site),
                  bots: botState(next.site, await oldBot(env)),
                  botsLive: (await siteBots(env)).map(b => b.label || b.kind) });
  }

  /* پیامِ آزمایشی، تا معلوم شود توکن درست است و ربات جواب می‌دهد */
  if (p === '/site/bot-test' && m === 'POST') {
    const st = await getSetting(env, SITE_KEY, {});
    const which = body.bot === 'bale' ? 'bale' : 'telegram';
    const token = which === 'bale' ? st.baleToken : st.tgToken;
    const chat = String(body.chat || '').trim() ||
                 (which === 'bale' ? st.baleChat : st.tgChat) || '';
    if (!token) return bad('اول توکنِ این ربات را بگذارید.');
    if (!chat) return bad('شناسهٔ گفتگو را بنویسید.');
    /* از همان جایی که بقیهٔ کد می‌رود، نه آدرسِ دستی — وگرنه این دکمه
       رله را دور می‌زند و روی سرورِ ایران «نرسیدیم» می‌دهد در حالی که
       خودِ ربات سالم است. */
    const base = BOT_API[which](token);
    try {
      const r = await fetch(base + '/sendMessage', {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ chat_id: chat, text: 'پیام آزمایشی از پنل SLTech — همه‌چیز درست است.' })
      });
      const d = await r.json().catch(() => ({}));
      if (!d.ok) return bad('ربات نپذیرفت: ' + (d.description || 'پاسخِ نامفهوم'), 502);
      return json({ ok: true });
    } catch (e) { return bad('به ربات نرسیدیم: ' + e.message, 502); }
  }

  /* ---- کدهای تخفیف ---- */
  if (p === '/coupons' && m === 'GET')
    return json({ ok: true, items: await listCoupons(env) });

  if (p === '/coupons' && m === 'POST') {
    const r = await saveCoupon(env, body);
    if (r.error) return bad(r.error);
    await log(env, 'coupon', '', r.code);
    return json({ ok: true, code: r.code });
  }

  const mCoupon = p.match(/^\/coupons\/([A-Za-z0-9-]{2,40})$/);
  if (mCoupon && m === 'DELETE') {
    await dropCoupon(env, mCoupon[1]);
    await log(env, 'coupon-del', '', mCoupon[1].toUpperCase());
    return json({ ok: true });
  }

  /* ---- سفارش‌ها ---- */
  if (p === '/orders' && m === 'GET')
    return json({ ok: true, items: await listOrders(env, 120) });

  const mOrder = p.match(/^\/orders\/([A-Z0-9-]{3,40})$/);
  if (mOrder && m === 'PUT') {
    const r = await setOrder(env, mOrder[1], body);
    if (r.error) return bad(r.error, r.status || 400);
    await log(env, 'order', mOrder[1], body.status || '');
    return json({ ok: true });
  }

  /* ---- بخش‌های مشترک ----
     ادمین می‌سازدشان و تعیین می‌کند کدام کارتابل‌ها عضو باشند. خودِ
     دادهٔ داخلشان از این‌جا دیده نمی‌شود؛ فقط شمارِ ردیف‌ها، تا معلوم
     باشد کدام بخش خالی است و کدام پر. */
  /* ---------- پشتیبانِ همهٔ کارتابل‌ها ----------
     یک زیپ، و داخلش یک پوشه به نامِ هر کارتابل. این‌جاست نه در
     مسیرهای خودِ کارتابل: هر کاربر فقط پشتیبانِ خودش را می‌گیرد و
     نباید به دادهٔ بقیه برسد. */
  if (p === '/backup/all' && m === 'GET') {
    const r = await buildAllBackup(env, req);
    if (r.error) return bad(r.error, 502);
    return new Response(r.zip, { headers: {
      'Content-Type': 'application/zip',
      'Content-Disposition': `attachment; filename*=UTF-8''${encodeURIComponent(r.name)}`,
      'Cache-Control': 'no-store', 'X-Robots-Tag': 'noindex' } });
  }
  if (p === '/backup/all' && m === 'POST') {
    const r = await sendAllBackup(env, req, 'دستی');
    /* حتی وقتی هیچ رباتی نگرفت، باید معلوم باشد صفحه‌ها ساخته شدند
       یا نه — دو ایرادِ جدا هستند و با هم قاتی می‌شدند. */
    if (!r.ok) return json({ ok: false, error: r.error, noHtml: r.noHtml || [] }, 502);
    await log(env, 'backup-all', String(r.count), String(r.size));
    return json(r);
  }

  if (p === '/shared-boxes' && m === 'GET') {
    const [boxes, counts] = await Promise.all([allBoxes(env), boxCounts(env)]);
    return json({ ok: true,
      items: boxes.map(b => Object.assign({}, b, { rows: counts[b.id] || 0 })),
      /* ستون‌ها با کلید و قاعدهٔ پیش‌فرضشان می‌روند، نه فقط با نام:
         پنل باید بتواند برای هر کدام قاعده انتخاب کند. */
      rules: EDIT_RULES,
      types: SHARED_TYPES.map(t => ({ id: t.id, label: t.label, icon: t.icon,
        /* نوعِ دلخواه ستون‌های ثابت ندارد؛ پنل خودش از آنچه ادمین
           می‌نویسد می‌سازدشان، و این‌ها فقط ستون‌فقرات‌اند. */
        custom: !!t.custom,
        cols: t.cols.map(c => ({ k: c.k || '', t: c.t, edit: c.edit || '' })) })),
      /* الگوهای آماده: پنل با یک کلیک ستون‌هایشان را می‌گذارد، تا
         لازم نباشد هشت ستون را دستی و هر بار از نو نوشت. */
      presets: Object.entries(SECTION_PRESETS).map(([id, p]) => ({
        id, label: p.label, hint: p.hint || '',
        cols: p.cols.map(c => ({ t: c.t, kind: c.kind, opts: c.opts || [] })) })) });
  }

  /* ---------- حالِ نگهداری ----------
     پشتیبان و نگهبانِ سرور نتیجه‌شان را در تنظیمات می‌گذارند؛ این‌جا
     فقط خوانده می‌شود. «آخرین پشتیبان: دو ساعت پیش» یک خط است و جای
     یک نگرانیِ همیشگی را می‌گیرد. */
  if (p === '/ops' && m === 'GET') {
    const [bk, hc, tf] = await Promise.all([
      getSetting(env, 'ops:backup', null),
      getSetting(env, 'ops:health', null),
      getSetting(env, 'admin2fa', false)
    ]);
    return json({ ok: true, backup: bk, health: hc, twofa: !!tf, now: Date.now() });
  }

  /* ---------- خبرِ تغییرها ----------
     تغییرهای تازهٔ خودِ کارتابل این‌جا به‌شکلِ پیش‌نویس می‌آیند. تا
     ادمین «ارسال» نزند، هیچ کاربری نمی‌بیندشان. */
  if (p === '/news' && m === 'GET')
    return json({ ok: true, items: await listNews(env) });

  if (p === '/news' && m === 'POST') {
    const r = await saveNews(env, String(body.id || ''), body);
    if (r.error) return bad(r.error);
    await log(env, r.created ? 'news-new' : 'news-edit', r.id, String(body.title || ''));
    return json(r);
  }

  const mNews = p.match(/^\/news\/([^/]+)\/(send|unsend)$/);
  if (mNews && m === 'POST') {
    const id = decodeURIComponent(mNews[1]);
    if (mNews[2] === 'unsend') {
      await unpublishNews(env, id);
      await log(env, 'news-unsend', id, '');
      return json({ ok: true });
    }
    const r = await publishNews(env, id);
    if (r.error) return bad(r.error);
    let pushed = 0;
    /* اعلانِ گوشی تیکِ جداگانه دارد: هر تغییرِ کوچکی ارزشِ لرزاندنِ
       گوشیِ کسی را ندارد. */
    if (body.push) {
      const row = (await listNews(env)).find(x => x.id === id);
      if (row) {
        const pr = await pushToAll(env, { id: id, title: (row.icon ? row.icon + ' ' : '') + row.title,
                                          body: row.body });
        pushed = pr.n || 0;
      }
    }
    await log(env, 'news-send', id, body.push ? 'با اعلان' : '');
    return json({ ok: true, already: !!r.already, pushed });
  }

  const mNewsDel = p.match(/^\/news\/([^/]+)$/);
  if (mNewsDel && m === 'DELETE') {
    await dropNews(env, decodeURIComponent(mNewsDel[1]));
    await log(env, 'news-del', decodeURIComponent(mNewsDel[1]), '');
    return json({ ok: true });
  }

  /* ---------- گروه‌های سازمانی ----------
     درخت کوچک است، پس یک‌جا می‌رود و پنل خودش می‌چیندش. */
  if (p === '/orgs' && m === 'GET') {
    const [list, used] = await Promise.all([orgList(env), orgBoxCounts(env)]);
    return json({ ok: true,
      items: list.map(o => Object.assign({}, o, { path: pathOf(list, o.id), boxes: used[o.id] || 0 })) });
  }

  if (p === '/orgs' && m === 'POST') {
    const r = await saveOrg(env, body, await plannerSlugs(env));
    if (r.error) return bad(r.error);
    await log(env, 'org', r.id, String(body.name || ''));
    return json({ ok: true, id: r.id, created: r.created });
  }

  const mOrg = p.match(/^\/orgs\/([^/]+)$/);
  if (mOrg && m === 'DELETE') {
    if (!isOrgId(mOrg[1])) return bad('شناسهٔ گروه درست نیست.');
    const r = await dropOrg(env, mOrg[1]);
    if (r.error) return bad(r.error);
    await log(env, 'org-del', mOrg[1], '');
    return json({ ok: true });
  }

  /* ---------- اتاق‌های گفت‌وگو ----------
     همان ساختارِ بخش‌های مشترک، بی‌ستون و بی‌قاعدهٔ دسترسی: در یک
     گفت‌وگو همه می‌نویسند و همه می‌خوانند، و تنها چیزی که ادمین تعیین
     می‌کند این است که چه کسانی داخلش‌اند. */
  if (p === '/chat-rooms' && m === 'GET')
    return json({ items: await allRooms(env) });

  if (p === '/chat-rooms' && m === 'POST') {
    const r = await saveRoom(env, body, await plannerSlugs(env));
    if (r.error) return bad(r.error);
    await log(env, 'chat-room', r.id, body.org || (body.members || []).join(','));
    return json({ ok: true, id: r.id, created: r.created });
  }

  const mRoom = p.match(/^\/chat-rooms\/([a-z0-9][a-z0-9-]{1,30})$/);
  if (mRoom && m === 'DELETE') {
    await dropRoom(env, mRoom[1]);
    await log(env, 'chat-room-del', mRoom[1], '');
    return json({ ok: true });
  }

  if (p === '/shared-boxes' && m === 'POST') {
    const r = await saveBox(env, body, await plannerSlugs(env));
    if (r.error) return bad(r.error);
    await log(env, 'shared-box', r.id, (body.members || []).join(','));
    return json({ ok: true, id: r.id, created: r.created });
  }

  const mBox = p.match(/^\/shared-boxes\/([a-z0-9][a-z0-9-]{1,30})$/);
  if (mBox && m === 'DELETE') {
    await dropBox(env, mBox[1]);
    await log(env, 'shared-box-del', mBox[1], '');
    return json({ ok: true });
  }

  /* ---------- اشتراکِ بخشِ یک کارتابل با یک گروه ----------
     فرقش با بخشِ مشترکِ بالا این است: آن یکی جدولی است که همین‌جا از
     صفر ساخته می‌شود و صاحبی ندارد؛ این یکی بخشِ خودِ کارتابلِ یک
     نفر است که با گروهی به اشتراک می‌رود. داده جابه‌جا نمی‌شود و
     مالک همان‌جا می‌بیندش.

     هر دو فهرست با هم می‌روند: پنل باید بداند هر کارتابل چه بخش‌هایی
     دارد تا بازشویِ دوم را درست پر کند. */
  if (p === '/view-shares' && m === 'GET') {
    const [rows, list, panels] = await Promise.all([
      viewShareRows(env), orgList(env), allPanels(env)
    ]);
    const nameOf = {}, kindOf = {};
    for (const x of panels) { nameOf[x.slug] = x.name; kindOf[x.slug] = x.kind; }
    return json({ ok: true,
      items: rows.map(r => {
        const sp = specOf(r.view);
        return { id: r.id, owner: r.owner, ownerName: nameOf[r.owner] || r.owner,
                 view: r.view, label: sp ? sp.label : r.view, icon: sp ? sp.icon : '',
                 org: r.org, orgPath: pathOf(list, r.org), w: !!r.w, created: r.created,
                 /* ردیفی که کارتابل یا گروهش پاک شده: در نوارِ کسی
                    ظاهر نمی‌شود، ولی در پنل دیده می‌شود تا ادمین
                    بتواند پاکش کند. */
                 orphan: nameOf[r.owner] === undefined || !list.some(o => o.id === r.org) || !sp };
      }),
      owners: panels.map(x => ({ slug: x.slug, name: x.name, kind: x.kind,
                                 views: shareableFor(x.kind, x.off) })),
      orgs: list.map(o => ({ id: o.id, path: pathOf(list, o.id), members: o.members.length })) });
  }

  if (p === '/view-shares' && m === 'POST') {
    const [list, panels] = await Promise.all([orgList(env), allPanels(env)]);
    const kinds = {};
    for (const x of panels) kinds[x.slug] = x.kind;
    const r = await saveViewShare(env, body, kinds, list.map(o => o.id));
    if (r.error) return bad(r.error);
    await log(env, 'view-share', r.id,
              String(body.owner || '') + '/' + String(body.view || '') + '→' + String(body.org || ''));
    return json({ ok: true, id: r.id });
  }

  const mVs = p.match(/^\/view-shares\/([a-z0-9]{6,16})$/);
  if (mVs && m === 'DELETE') {
    const r = await dropViewShare(env, mVs[1]);
    if (r.error) return bad(r.error);
    await log(env, 'view-share-del', mVs[1], '');
    return json({ ok: true });
  }

  /* ---- پیام‌های پشتیبانی ---- */
  if (p === '/messages' && m === 'GET')
    return json({ ok: true, items: await recentMessages(env, 80) });

  /* «پیام‌ها را دیدم» — تبِ پیام‌ها که باز شود، همین صدا زده می‌شود.
     زمانِ خودِ تازه‌ترین پیام ذخیره می‌شود، نه «همین حالا»: اگر وسطِ
     باز بودنِ تب پیامی برسد، خوانده حساب نمی‌شود. */
  if (p === '/messages/seen' && m === 'POST') {
    const upto = Number(body.upto) || Date.now();
    await setSetting(env, MSG_SEEN, upto);
    return json({ ok: true, upto });
  }

  /* جواب از داخلِ پنل — همان کاری که ریپلای در ربات می‌کند */
  if (p === '/messages/reply' && m === 'POST') {
    const pf = String(body.pf || '');
    const chat = String(body.chat || '').trim();
    const text = String(body.text || '').trim().slice(0, 2000);
    if (!chat || !text) return bad('گفتگو یا متن خالی است.');
    if (!Object.values(SL_PF).includes(pf))
      return bad('این پیام از فرمِ سایت آمده و گفتگویی ندارد؛ از همان راهِ تماسِ خودش جواب بدهید.');
    const sent = await toUser(env, pf, chat, text);
    if (!sent) return bad('نرسید — شاید آن گفتگو بسته شده.', 502);
    await log(env, 'reply', '', chat);
    return json({ ok: true });
  }

  /* وب‌هوک: تا این زده نشود، ربات پیامی به سایت نمی‌فرستد */
  if (p === '/messages/hook' && m === 'POST') {
    let secret = await getSetting(env, 'slBotSecret', '');
    if (!secret) { secret = newPassword(4, 6); await setSetting(env, 'slBotSecret', secret); }
    const host = env.PANEL_HOST || env.PUBLIC_HOST || new URL(req.url).host;

    /* بله از ایران به سرور می‌رسد؛ تلگرام نه. تا وقتی سایت روی
       کلادفلر بود هر دو یک آدرس داشتند و کار می‌کرد. حالا که سایت
       روی سرورِ خودمان است، وب‌هوکِ تلگرام باید از همان رله‌ای بیاید
       که پیام‌های بیرون‌رو از آن می‌روند — رله روی کلادفلر است و
       تلگرام به آن می‌رسد، و خودش /api/sl/bot/* را به سرور می‌دهد.

       آدرسِ رله را از TG_BASE درمی‌آوریم، نه از یک متغیرِ تازه: آن
       متغیر از قبل هست و اگر روزی عوض شود، این هم با آن عوض می‌شود.
       روی کلادفلر TG_BASE خالی است و هیچ چیز فرق نمی‌کند. */
    const hookBase = kind => {
      if (kind === 'telegram' && env.TG_BASE) {
        try { return 'https://' + new URL(env.TG_BASE).host; } catch (e) { /* بی‌خیال */ }
      }
      return 'https://' + host;
    };

    const out = {};
    for (const kind of ['telegram', 'bale'])
      out[kind] = await setSlWebhook(env, kind, hookBase(kind), secret);
    await log(env, 'bot-hook', '', Object.keys(out).filter(k => out[k].ok).join(','));
    return json({ ok: true, hooks: out });
  }

  /* ---- نام کاربریِ خودِ ادمین ---- */
  if (p === '/admin-user' && m === 'POST') {
    const user = String(body.user || '').trim().toLowerCase();
    if (!USER_RE.test(user))
      return bad('نام کاربری فقط حروف انگلیسی کوچک، عدد، نقطه، خط تیره و زیرخط — بین ۲ تا ۳۱ حرف.');
    if (user !== (await adminUser(env)).toLowerCase() && await panelByUser(env, user))
      return bad('این نام کاربری مالِ یکی از کارتابل‌هاست.');
    await setSetting(env, ADMIN_USER_KEY, user);
    await log(env, 'admin-user', '', user);
    return json({ ok: true, user });
  }

  /* رمزِ ادمین همان چیزی است که کلیدِ اضطراری را هم باز می‌کند، پس
     مرورگر باید بتواند پیش از پیچیدنِ کلید مطمئن شود درست تایپش کرده —
     وگرنه کلیدی ساخته می‌شود که هیچ‌وقت باز نمی‌شود. این مسیر فقط
     «درست است یا نه» می‌گوید و چیزی برنمی‌گرداند. */
  if (p === '/verify-password' && m === 'POST') {
    const rl = await rateLimit(env, 'adminplaner-verify:' + clientIp(req), 20, 900);
    if (!rl.ok) return bad('تلاش زیاد بود. چند دقیقه صبر کنید.', 429);
    const stored = await getSetting(env, ADMIN.keys.pass, '');
    const check = await checkPassword(String(body.password || ''), stored);
    if (!check.ok) return bad('رمز ادمین درست نیست.', check.status === 429 ? 429 : 401);
    return json({ ok: true });
  }

  if (p === '/password' && m === 'POST') {
    const stored = await getSetting(env, ADMIN.keys.pass, '');
    const check = await checkPassword(String(body.current || ''), stored);
    if (!check.ok) return bad('رمز فعلی درست نیست.', 401);
    const next = String(body.password || '').trim();
    if (next.length < 10) return bad('رمزِ ادمین دست‌کم ۱۰ حرف باشد.');
    /* اگر کلیدِ اضطراری هست، مرورگر آن را با رمزِ تازه دوباره پیچیده و
       همین‌جا می‌فرستد. هر دو با هم می‌نشینند تا رمز عوض نشود و کلید
       پشتِ رمزِ قدیمی جا نماند. */
    if (body.priv !== undefined) {
      if (!body.priv || !body.priv.cipher || !body.priv.salt || !body.priv.iv)
        return bad('بستهٔ کلیدِ اضطراری ناقص است.');
      if (!(await getSetting(env, 'vaultEscrowPriv', null)))
        return bad('کلیدِ اضطراری‌ای روی سرور نیست.', 409);
      await setSetting(env, 'vaultEscrowPriv', body.priv);
    }
    await setSetting(env, ADMIN.keys.pass, await hashPassword(next));
    const gen = (await getSetting(env, ADMIN.keys.gen, 1)) + 1;
    await setSetting(env, ADMIN.keys.gen, gen);
    await log(env, 'admin-password', '',
      body.priv ? 'کلید اضطراری هم دوباره پیچیده شد'
        : (await getSetting(env, 'vaultEscrowPriv', null))
          ? '⚠️ کلید اضطراری دوباره پیچیده نشد — پشتِ رمزِ قبلی ماند'
          : '');
    /* نشستِ خودِ ادمین هم باطل شد، پس یکی تازه می‌دهیم. */
    return json({ ok: true }, 200,
      { 'Set-Cookie': cookieHeader(ADMIN, await makeSession(env, ADMIN, 1), 1) });
  }

  /* ---- کلیدِ اضطراریِ ادمین ---- */
  if (p === '/escrow-key' && m === 'GET')
    return json({
      ok: true,
      pub: await getSetting(env, 'vaultEscrowPub', null),
      priv: await getSetting(env, 'vaultEscrowPriv', null)
    });

  /* ---- انتقالِ کلیدِ اضطراری به رمزِ ادمین ----
     همان جفت‌کلید می‌ماند و فقط پیچشِ کلیدِ خصوصی عوض می‌شود. «pub»
     دست نمی‌خورد، پس بسته‌های رمزِ کاربرها همه سرِ جایشان می‌مانند —
     برعکسِ ساختنِ کلیدِ تازه که آن‌ها را از دسترس خارج می‌کند.

     کلیدهایی که پیش از یکی‌شدنِ رمزها ساخته شده‌اند با عبارتِ جداگانهٔ
     قدیمی پیچیده‌اند؛ مرورگرِ ادمین آن را باز می‌کند، با رمزِ ادمین
     دوباره می‌پیچد و از همین مسیر می‌فرستد. */
  if (p === '/escrow-rewrap' && m === 'POST') {
    const rl = await rateLimit(env, 'adminplaner-rewrap:' + clientIp(req), 20, 900);
    if (!rl.ok) return bad('تلاش زیاد بود. چند دقیقه صبر کنید.', 429);
    const stored = await getSetting(env, ADMIN.keys.pass, '');
    const check = await checkPassword(String(body.password || ''), stored);
    if (!check.ok) return bad('رمز ادمین درست نیست.', check.status === 429 ? 429 : 401);
    if (!body.priv || !body.priv.cipher || !body.priv.salt || !body.priv.iv)
      return bad('بستهٔ کلیدِ اضطراری ناقص است.');
    if (!(await getSetting(env, 'vaultEscrowPriv', null)))
      return bad('کلیدِ اضطراری‌ای روی سرور نیست.', 409);
    await setSetting(env, 'vaultEscrowPriv', body.priv);
    await log(env, 'escrow-key', '', 'انتقال به رمز ادمین');
    return json({ ok: true });
  }

  if (p === '/escrow-key' && m === 'POST') {
    if (!body.pub || !body.priv || !body.priv.cipher)
      return bad('کلید ناقص است.');
    const had = await getSetting(env, 'vaultEscrowPub', null);
    if (had && !body.replace)
      return bad('کلید از قبل هست. برای جایگزینی باید صریح بگویید.', 409);
    await setSetting(env, 'vaultEscrowPub', body.pub);
    await setSetting(env, 'vaultEscrowPriv', body.priv);
    /* پاکت‌هایی که با کلیدِ قبلی پیچیده شده‌اند با کلیدِ تازه باز
       نمی‌شوند. نگه داشتنشان فقط پنل را دروغ‌گو می‌کرد («رمز شخصی نزد
       شما: بله») پس همین‌جا برداشته می‌شوند. کاربر هم لازم نیست کاری
       بکند: دفعهٔ بعد که صندوقش را باز کند، مرورگرش خودش پاکتِ تازه
       می‌سپارد. */
    let dropped = 0;
    if (had) {
      const rows = await all(env, "SELECT k FROM settings WHERE k LIKE 'escrow:%'");
      for (const r of rows) await run(env, 'DELETE FROM settings WHERE k=?', r.k);
      dropped = rows.length;
    }
    await log(env, 'escrow-key', '',
      (body.replace ? 'replace' : 'new') + (dropped ? ` — ${dropped} پاکتِ قدیمی برداشته شد` : ''));
    return json({ ok: true, dropped });
  }

  /* ---- گزارش ----
     همه‌چیز از همان جاهایی خوانده می‌شود که خودِ کارتابل‌ها می‌نویسند؛
     چیز تازه‌ای ذخیره نمی‌شود. محتوای کارتابل‌ها هم خوانده نمی‌شود،
     فقط اندازه و زمانِ آخرین تغییرشان. */
  if (p === '/report' && m === 'GET') {
    const list = await allPanels(env);
    const rows = await all(env, 'SELECT k, length(v) AS n, rev, updated FROM kartabl');
    const size = new Map(rows.map(r => [r.k, r]));
    let hist = new Map();
    try {
      const h = await all(env, 'SELECT k, COUNT(*) AS n FROM kartabl_hist GROUP BY k');
      hist = new Map(h.map(r => [r.k, r.n]));
    } catch (e) { /* تاریخچه هنوز نیست */ }

    const planners = [];
    for (const panel of list) {
      const st = size.get(panel.keys.state) || {};
      const db = size.get(panel.keys.db) || {};
      planners.push({
        slug: panel.slug, name: panel.name, kind: panel.kind,
        disabled: !!panel.manualOff,
        bytes: (st.n || 0) + (db.n || 0),
        rev: st.rev || 0,
        updated: Math.max(st.updated || 0, db.updated || 0),
        expired: !!panel.expired,
        snapshots: (hist.get(panel.keys.state) || 0) + (hist.get(panel.keys.db) || 0),
        lastLogin: await getSetting(env, 'login:' + panel.slug, 0),
        lastBackup: await getSetting(env, panel.keys.last, null)
      });
    }

    /* کارهای ادمین، روز به روز — برای اینکه معلوم باشد این پنل چقدر
       و کِی استفاده شده. */
    let activity = [];
    try {
      const day = 86400000;
      const from = Date.now() - 29 * day;
      const items = await all(env, 'SELECT at FROM admin_log WHERE at >= ?', from);
      const bucket = new Map();
      for (let i = 0; i < 30; i++) bucket.set(i, 0);
      for (const r of items) {
        const i = Math.floor((r.at - from) / day);
        if (i >= 0 && i < 30) bucket.set(i, bucket.get(i) + 1);
      }
      activity = [...bucket.entries()].map(([i, n]) => ({ at: from + i * day, n }));
    } catch (e) { /* سیاهه هنوز نیست */ }

    return json({ ok: true, planners, activity, now: Date.now() });
  }

  if (p === '/log' && m === 'GET') {
    try {
      const rows = await all(env, 'SELECT at, what, slug, note FROM admin_log ORDER BY at DESC LIMIT 100');
      return json({ ok: true, items: rows });
    } catch (e) { return json({ ok: true, items: [] }); }
  }

  return bad('مسیر پیدا نشد.', 404);
}
```


<a id="srcchatjs"></a>
## `src/chat.js`

```js
/* گفت‌وگوی درون‌برنامه‌ای
   =================================================================
   یک «اتاق» دقیقاً مثل بخشِ مشترک ساخته می‌شود — ادمین می‌سازدش و یا
   به یک گروهِ سازمانی وصلش می‌کند یا فهرستِ کارتابل‌ها را دستی
   می‌نویسد — ولی محتوایش جدول نیست، پیام است.

   چرا جدولِ جدا و نه یک نوعِ تازه در shared_boxes؟
   چون هر چیزی که آن‌جاست «ردیف»ی است که صاحب دارد و عوض می‌شود. پیام
   نه عوض می‌شود و نه صاحبِ ویرایش دارد: نوشته می‌شود و می‌ماند. با
   همان جدول، هر پیام یک ردیفِ قابلِ‌ویرایش می‌شد و «چه کسی گفت» به
   یک ستونِ معمولی تبدیل می‌شد که هر کسی می‌توانست عوضش کند.

   شناسهٔ پیام عددِ افزایشی است، نه زمان: دو پیام در یک میلی‌ثانیه
   ممکن است و آن وقت «از این به بعد» معنای روشنی نداشت. مرورگر همین
   عدد را نگه می‌دارد و می‌پرسد «بعد از این چه آمده؟».

   پاک کردن هم نرم است (ستون dead)، به همان دلیلِ بخش‌های مشترک: اگر
   سطر واقعاً برود، مرورگرِ آن یکی هیچ‌وقت نمی‌فهمد و تا بستنِ صفحه
   نشانش می‌دهد. */

/* مثل shared.js و orgs.js از kartabl.js چیزی وارد نمی‌شود تا حلقهٔ
   import درست نشود. */
import { orgList, orgsOf, membersOf, orgById, cleanSlugs, pathOf, ORG_ID_RE } from './orgs.js';

const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

const ROOM_ID_RE = /^[a-z0-9][a-z0-9-]{1,30}$/;
export const MSG_MAX = 1500;

let ready = false;
export async function ensureChat(env) {
  if (ready) return;
  await env.DB.batch([
    env.DB.prepare(`CREATE TABLE IF NOT EXISTS chat_rooms (
      id      TEXT PRIMARY KEY,
      title   TEXT NOT NULL DEFAULT '',
      org     TEXT NOT NULL DEFAULT '',
      members TEXT NOT NULL DEFAULT '[]',
      created INTEGER NOT NULL DEFAULT 0
    )`),
    env.DB.prepare(`CREATE TABLE IF NOT EXISTS chat_msgs (
      id   INTEGER PRIMARY KEY AUTOINCREMENT,
      room TEXT NOT NULL,
      who  TEXT NOT NULL DEFAULT '',
      body TEXT NOT NULL DEFAULT '',
      at   INTEGER NOT NULL DEFAULT 0,
      dead INTEGER NOT NULL DEFAULT 0,
      gone INTEGER NOT NULL DEFAULT 0
    )`),
    env.DB.prepare('CREATE INDEX IF NOT EXISTS chat_msgs_room_id ON chat_msgs(room, id)')
  ]);
  /* ستونی که بعداً اضافه شد. تکی فرستاده می‌شود، نه در دسته: دسته
     تراکنشی است و روی دیتابیسی که از قبل این ستون را دارد، خطایش
     بقیه را هم برمی‌گرداند. */
  try { await run(env, 'ALTER TABLE chat_msgs ADD COLUMN gone INTEGER NOT NULL DEFAULT 0'); }
  catch (e) { /* از قبل بود */ }
  ready = true;
}

const shape = r => ({
  id: r.id,
  title: r.title || r.id,
  org: r.org || '',
  members: (() => { try { return JSON.parse(r.members || '[]'); } catch (e) { return []; } })(),
  created: r.created || 0
});

/* نامِ آدم‌ها، یک پرسش برای همهٔ اتاق‌ها. بدونِ این، صفحه نامِ
   کارتابل‌ها را به شکلِ slug نشان می‌داد و در گفت‌وگو، نامِ فرستنده
   همان چیزی است که اول از همه خوانده می‌شود. */
async function withPeople(env, rooms) {
  const need = [];
  for (const r of rooms) for (const m of r.members) if (!need.includes(m)) need.push(m);
  let names = {};
  if (need.length) {
    try {
      const rows = await all(env,
        `SELECT slug, name FROM planners WHERE slug IN (${need.map(() => '?').join(',')})`, ...need);
      for (const x of rows) names[x.slug] = x.name || x.slug;
    } catch (e) { names = {}; }
  }
  for (const r of rooms) r.people = r.members.map(m => ({ slug: m, name: names[m] || m }));
  return rooms;
}

/* «احیا › فنی» — نامی که در نوارِ کنار دیده می‌شود. درختِ سازمان یک
   بار خوانده می‌شود، نه یک بار به ازای هر اتاق؛ و اگر گروه پاک شده
   باشد، اتاق بی‌عضو می‌ماند نه اینکه ناگهان مالِ همه شود. */
async function withOrgs(env, rooms) {
  if (!rooms.some(r => r.org)) return rooms;
  const list = await orgList(env);
  const by = {};
  for (const o of list) by[o.id] = o;
  for (const r of rooms) {
    if (!r.org) continue;
    const o = by[r.org];
    r.members = o ? o.members.slice() : [];
    r.orgPath = o ? pathOf(list, o.id) : '';
  }
  return rooms;
}

/* ---------- سمتِ ادمین ---------- */

export async function allRooms(env) {
  await ensureChat(env);
  const rows = await all(env, 'SELECT * FROM chat_rooms ORDER BY created, id');
  const rooms = rows.map(shape);
  /* شمارِ پیام‌ها در یک پرسش، نه یکی به ازای هر اتاق. */
  const counts = {};
  try {
    for (const c of await all(env,
      'SELECT room, COUNT(*) AS n FROM chat_msgs WHERE dead=0 AND gone=0 GROUP BY room'))
      counts[c.room] = c.n;
  } catch (e) { /* جدول هنوز خالی است */ }
  for (const r of rooms) r.msgs = counts[r.id] || 0;
  return withOrgs(env, rooms);
}

export async function saveRoom(env, body, knownSlugs) {
  await ensureChat(env);
  const id = String(body.id || '').trim().toLowerCase();
  if (!ROOM_ID_RE.test(id))
    return { error: 'شناسه فقط حروف کوچک انگلیسی، عدد و خط تیره — بین ۲ تا ۳۱ نویسه.' };
  const title = String(body.title || '').trim().slice(0, 60);
  if (!title) return { error: 'یک عنوان بنویسید.' };

  /* دو راهِ عضویت و هم‌زمان نمی‌شوند — همان قاعدهٔ بخش‌های مشترک: اگر
     هر دو بود، فردا معلوم نبود کدام حرفِ آخر را می‌زند. */
  const org = String(body.org || '').trim();
  if (org && !ORG_ID_RE.test(org)) return { error: 'گروه درست نیست.' };
  if (org && !(await orgById(env, org))) return { error: 'این گروه پیدا نشد.' };
  const members = org ? [] : cleanSlugs(body.members, knownSlugs, 50);
  if (!org && !members.length)
    return { error: 'یا یک گروه انتخاب کنید یا دست‌کم یک کارتابل.' };

  const cur = await one(env, 'SELECT id FROM chat_rooms WHERE id=?', id);
  await run(env,
    `INSERT INTO chat_rooms(id,title,org,members,created) VALUES(?,?,?,?,?)
     ON CONFLICT(id) DO UPDATE SET title=excluded.title, org=excluded.org,
                                   members=excluded.members`,
    id, title, org, JSON.stringify(members), Date.now());
  return { ok: true, id, created: !cur };
}

export async function dropRoom(env, id) {
  await ensureChat(env);
  const rid = String(id || '');
  await run(env, 'DELETE FROM chat_msgs WHERE room=?', rid);
  await run(env, 'DELETE FROM chat_rooms WHERE id=?', rid);
  return { ok: true };
}

/* ---------- سمتِ کارتابل ---------- */

/* اتاق‌هایی که این کارتابل عضوشان است. مثل بخش‌های مشترک: اول غربال،
   بعد پر کردن — تا کسی که هیچ اتاقِ گروهی ندارد هزینهٔ خواندنِ درختِ
   سازمان را ندهد. */
export async function roomsFor(env, slug) {
  await ensureChat(env);
  const [rows, mine] = await Promise.all([
    all(env, 'SELECT * FROM chat_rooms ORDER BY created, id'),
    orgsOf(env, slug)
  ]);
  const picked = rows.map(shape).filter(r => r.org ? mine.includes(r.org) : r.members.includes(slug));
  /* اعضای اتاقِ گروهی را خودِ withOrgs از همان درختی که خوانده پر
     می‌کند — یک پرسشِ دیگر به ازای هر اتاق لازم نیست. */
  return withPeople(env, await withOrgs(env, picked));
}

/* یک اتاق، برای بررسیِ عضویت پیش از خواندن یا نوشتن. عضویت هر بار از
   سرور خوانده می‌شود، نه از چیزی که مرورگر ادعا می‌کند. */
export async function getRoom(env, id) {
  await ensureChat(env);
  const r = await one(env, 'SELECT * FROM chat_rooms WHERE id=?', String(id || ''));
  if (!r) return null;
  const room = shape(r);
  if (room.org) room.members = await membersOf(env, room.org);
  return room;
}

/* «بعد از این شماره چه آمده؟» — و سنگِ قبرها هم با آن می‌آیند.
   اگر سطرِ پاک‌شده فقط ناپدید می‌شد، مرورگرِ آن یکی هیچ‌وقت نمی‌فهمید
   که رفته و تا بستنِ صفحه نشانش می‌داد. و چون شمارهٔ خودِ پیام از
   «since» عقب‌تر است، نشانه‌گذاریِ همان سطر هم کافی نبود: سنگِ قبر یک
   سطرِ تازه است با شمارهٔ تازه، که فقط می‌گوید «شمارهٔ فلان رفت». */
export async function msgsSince(env, room, since, limit) {
  await ensureChat(env);
  const n = Math.min(Math.max(1, limit || 200), 300);
  return all(env,
    `SELECT id, who, body, at, gone FROM chat_msgs
      WHERE room=? AND id>? AND (dead=0 OR gone>0) ORDER BY id LIMIT ?`,
    String(room), Math.max(0, Number(since) || 0), n);
}

/* آخرین n پیام — همان چیزی که با باز کردنِ اتاق دیده می‌شود. از ته
   خوانده می‌شود و بعد برمی‌گردد، وگرنه در اتاقی با ده‌هزار پیام،
   «اولین دویست‌تا» را می‌داد. */
export async function lastMsgs(env, room, limit) {
  await ensureChat(env);
  const n = Math.min(Math.max(1, limit || 80), 300);
  const rows = await all(env,
    'SELECT id, who, body, at FROM chat_msgs WHERE room=? AND dead=0 AND gone=0 ORDER BY id DESC LIMIT ?',
    String(room), n);
  return rows.reverse();
}

export async function postMsg(env, room, who, body) {
  await ensureChat(env);
  const text = String(body == null ? '' : body).replace(/\r\n/g, '\n').trim().slice(0, MSG_MAX);
  if (!text) return { error: 'پیام خالی است.' };
  const at = Date.now();
  await run(env, 'INSERT INTO chat_msgs(room,who,body,at,dead,gone) VALUES(?,?,?,?,0,0)',
    String(room), String(who), text, at);
  /* شناسهٔ همان سطر، تا مرورگرِ فرستنده دوباره از سرور نگیردش. */
  const r = await one(env,
    'SELECT id FROM chat_msgs WHERE room=? AND who=? AND at=? ORDER BY id DESC LIMIT 1',
    String(room), String(who), at);
  return { ok: true, msg: { id: r ? r.id : 0, who: String(who), body: text, at } };
}

/* پاک کردنِ پیامِ خود آدم. پیامِ دیگری دستِ کسی نیست — حتی مدیرِ گروه:
   گفت‌وگو نوشتهٔ خودِ آدم است و پاک کردنش به دستِ دیگری، همان چیزی
   است که آدم را از نوشتن می‌اندازد. */
export async function killMsg(env, room, id, who) {
  await ensureChat(env);
  const r = await one(env, 'SELECT id, who FROM chat_msgs WHERE room=? AND id=?',
    String(room), Number(id) || 0);
  if (!r) return { error: 'این پیام نیست.' };
  if (r.who !== who) return { error: 'فقط پیامِ خودتان.' };
  await run(env, 'UPDATE chat_msgs SET dead=1 WHERE room=? AND id=?', String(room), r.id);
  /* سنگِ قبر: سطری تازه با شمارهٔ تازه، تا مرورگرهایی که «بعد از فلان
     شماره» می‌پرسند خبردار شوند. خودش هم dead است، پس در فهرستِ
     معمولی دیده نمی‌شود. */
  await run(env, 'INSERT INTO chat_msgs(room,who,body,at,dead,gone) VALUES(?,?,?,?,1,?)',
    String(room), String(who), '', Date.now(), r.id);
  return { ok: true, id: r.id };
}

/* ---------- خبر ----------
   یک پرسش برای همهٔ اتاق‌ها. بدونِ این، صفحه باید برای هر اتاق جداگانه
   می‌پرسید و یک نفر با پنج اتاق، پنج برابرِ بقیه به سرور می‌زد. */
export async function chatNews(env, slug, since) {
  const rooms = await roomsFor(env, slug);
  if (!rooms.length) return { rooms: [], msgs: [], top: Number(since) || 0 };
  const ids = rooms.map(r => r.id);
  const rows = await all(env,
    `SELECT id, room, who, body, at, gone FROM chat_msgs
      WHERE id>? AND (dead=0 OR gone>0) AND room IN (${ids.map(() => '?').join(',')})
      ORDER BY id LIMIT 120`,
    Math.max(0, Number(since) || 0), ...ids);
  const top = rows.length ? rows[rows.length - 1].id : (Number(since) || 0);
  return { rooms, msgs: rows, top };
}

/* بالاترین شمارهٔ پیام — برای اولین باری که صفحه باز می‌شود و نباید
   همهٔ تاریخچه را به‌عنوان «خبرِ تازه» بشمارد. */
export async function chatTop(env) {
  await ensureChat(env);
  const r = await one(env, 'SELECT MAX(id) AS n FROM chat_msgs');
  return (r && r.n) || 0;
}
```


<a id="srcdigest-linkjs"></a>
## `src/digest-link.js`

```js
/* ---------- وصل‌کردنِ خبرهای کارتابل به پیام‌رسان ----------

   صاحبِ کارتابل نباید «شناسهٔ عددیِ گفتگو» را از جایی پیدا کند و در
   کادری بچسباند؛ کسی که بداند آن عدد کجاست، اصلاً به این دکمه نیاز
   ندارد. پس کار برعکس می‌شود: کارتابل یک کدِ یک‌بارمصرف می‌سازد، لینکِ
   «/start <کد>» را باز می‌کند، و خودِ ربات است که می‌گوید این گفتگو
   مالِ کیست.

   همان راهی است که ورودِ با ربات در فروشگاه و در SLTech از آن می‌آید؛
   این‌جا فقط پیشوندِ کد فرق می‌کند تا کدِ خبرها با کدِ ورود قاطی نشود.

   سه تصمیم:

   یک) کد ده دقیقه بیشتر زنده نیست و با اولین استفاده مصرف می‌شود. یک
   کدِ همیشگی یعنی هرکس آن را ببیند می‌تواند خبرهای کارتابلِ دیگری را
   به گفتگوی خودش وصل کند.

   دو) گفتگوی وصل‌شده در settings می‌نشیند، نه در cfgِ کارتابل. cfg را
   ادمین می‌نویسد و با هر ذخیره‌اش بازنویسی می‌شود؛ این یکی را خودِ
   کاربر وصل کرده و نباید با یک «ذخیره» در پنل بپرد. ضمناً سه کارتابلِ
   داخلِ کد هم ممکن است ردیفی در جدول نداشته باشند.

   سه) خودِ کاربر می‌تواند قطعش کند. هر چیزی که کاربر روشن می‌کند باید
   از همان‌جا خاموش هم بشود. */

import { getSetting, setSetting, all, run } from './kartabl.js';
import { slLoginOptions, SL_PF } from './sltech-bot.js';

/* پیشوندِ کدهای خبر. رباتِ SLTech کدهای ورود را با «sl» می‌شناسد، پس
   این یکی باید جدا باشد وگرنه هر کدام کدِ آن یکی را هم می‌پذیرفت. */
export const PAIR_PREFIX = 'kd';
const PAIR_TTL = 10 * 60 * 1000;
const PAIR_KEY = n => 'dpair:' + n;
const CHAT_KEY = slug => 'dchat:' + String(slug || '');

/* کد از crypto می‌آید نه از Math.random: این کدها اجازهٔ وصل‌شدن به
   خبرهای یک کارتابل‌اند و حدس‌زدنی نباید باشند. */
const rand = () => [...crypto.getRandomValues(new Uint8Array(10))]
  .map(b => b.toString(36).padStart(2, '0')).join('').slice(0, 16);
/* بیشتر از این گفتگو برای یک کارتابل یعنی چیزی غلط است، نه چیزی لازم:
   کسی سه چهار دستگاه دارد، نه بیست تا. */
const MAX_CHATS = 6;

const now = () => Date.now();

/* کدام پیام‌رسان‌ها آمادهٔ وصل‌شدن‌اند. هیچ کدی نمی‌سازد و همین مهم
   است: صفحه این را در هر بار باز شدن می‌پرسد، و نسخهٔ اولِ این فایل
   همان‌جا یک کد هم می‌ساخت — یعنی هر باز شدنِ کارتابل یک ردیفِ
   مصرف‌نشده در تنظیمات. */
export async function pairReady(env) {
  const opts = await slLoginOptions(env);
  const out = {};
  for (const k of Object.keys(opts)) out[k] = true;
  return { ok: !!Object.keys(out).length, bots: out,
           error: Object.keys(out).length ? '' : 'هنوز رباتی برای سایت تنظیم نشده.' };
}

/* ---------- ساختنِ کد و لینک‌ها ---------- */
export async function pairLinks(env, panel) {
  const opts = await slLoginOptions(env);
  const kinds = Object.keys(opts);
  if (!kinds.length) return { ok: false, error: 'هنوز رباتی برای سایت تنظیم نشده.', links: {} };
  const code = PAIR_PREFIX + rand();
  await setSetting(env, PAIR_KEY(code), { slug: panel.slug, at: now() });
  const links = {};
  if (opts.telegram) links.telegram = `https://t.me/${opts.telegram}?start=${code}`;
  if (opts.bale) links.bale = `https://ble.ir/${opts.bale}?start=${code}`;
  return { ok: true, code, links, ttl: PAIR_TTL };
}

/* ---------- ربات کد را آورد ----------
   خروجی یک متن است: همان چیزی که ربات باید همان‌جا جواب بدهد. null
   یعنی این کد مالِ خبرها نیست و رباتْ باید به کارِ بعدی‌اش برسد. */
export async function takePairCode(env, code, kind, chat) {
  const c = String(code || '').trim();
  if (!c.toLowerCase().startsWith(PAIR_PREFIX)) return null;
  const row = await getSetting(env, PAIR_KEY(c), null);
  if (!row || !row.slug) return 'این کد معتبر نیست. از خودِ کارتابل دوباره روی «وصل‌کردن» بزنید.';
  /* مصرف‌شدن پیش از هر کارِ دیگری: اگر دو پیام با یک کد برسد، فقط
     اولی باید بنشیند. */
  await run(env, 'DELETE FROM settings WHERE k=?', PAIR_KEY(c)).catch(() => {});
  if (now() - Number(row.at || 0) > PAIR_TTL)
    return 'این کد منقضی شده. از کارتابل یک کدِ تازه بگیرید.';
  const pf = SL_PF[kind] || kind;
  const list = (await getSetting(env, CHAT_KEY(row.slug), null)) || [];
  const kept = Array.isArray(list) ? list.filter(x => x && !(x.pf === pf && String(x.chat) === String(chat))) : [];
  kept.push({ pf, kind, chat: String(chat), at: now() });
  await setSetting(env, CHAT_KEY(row.slug), kept.slice(-MAX_CHATS));
  return 'وصل شد ✅\n\nاز فردا صبح، کارهای همان روز، جلسه‌ها و کارهای ' +
         'عقب‌افتادهٔ کارتابل همین‌جا برایتان می‌آید.\n\n' +
         'هر وقت نخواستید، از خودِ کارتابل در بخشِ تنظیمات قطعش کنید.';
}

/* ---------- گفتگوهای وصل‌شدهٔ یک کارتابل ---------- */
export async function pairedChats(env, slug) {
  const list = await getSetting(env, CHAT_KEY(slug), null);
  return Array.isArray(list) ? list.filter(x => x && x.chat) : [];
}

export async function unpair(env, slug, chat = '') {
  const list = await pairedChats(env, slug);
  const kept = chat ? list.filter(x => String(x.chat) !== String(chat)) : [];
  if (kept.length) await setSetting(env, CHAT_KEY(slug), kept);
  else await run(env, 'DELETE FROM settings WHERE k=?', CHAT_KEY(slug)).catch(() => {});
  return kept.length;
}

/* کدهای مصرف‌نشده برای همیشه می‌مانند اگر کسی پاکشان نکند. ده دقیقه
   عمرشان است و این‌جا هر چه از آن گذشته برداشته می‌شود. */
/* ---------- دکمهٔ قطع و وصل، داخلِ خودِ پیام ----------
   «چطور قطعش کنم؟» سؤالی است که سرِ هر پیامِ خودکار پیش می‌آید، و
   جوابش نباید «برو به تنظیماتِ کارتابل» باشد: آدمی که صبح در تلگرام
   پیام را می‌بیند، همان‌جا می‌خواهد تمامش کند.

   قطع آسان است و خطری هم ندارد: شناسهٔ گفتگو را از خودِ تلگرام
   می‌گیریم، نه از دکمه. پس بدترین کاری که یک دکمهٔ دست‌کاری‌شده
   می‌کند این است که گفتگوی خودِ فرستنده را — که اصلاً وصل نیست —
   قطع کند.

   وصلِ دوباره فرق دارد: اگر دکمه خودِ نامِ کارتابل را با خود می‌برد،
   هر کسی که آن نام را بداند می‌توانست گفتگوی خودش را به خلاصهٔ آن
   کارتابل وصل کند. پس دکمه یک نشانهٔ تصادفی می‌برد که سرور ساخته و
   فقط همان گفتگو را برمی‌گرداند. */
const BACK_PREFIX = 'db';
const BACK_TTL = 30 * 864e5;
const backKey = tok => 'dback:' + tok;

export const OFF_DATA = slug => 'dgoff:' + slug;
export const ON_DATA = tok => 'dgon:' + tok;

/* دکمه‌ای که زیرِ پیامِ خلاصه می‌نشیند. */
export const offButton = slug => ({
  inline_keyboard: [[{ text: '🔕 قطعِ خلاصهٔ روزانه', callback_data: OFF_DATA(slug) }]]
});

export async function digestOff(env, slug, kind, chat) {
  const had = (await pairedChats(env, slug)).some(
    c => String(c.chat) === String(chat) && (c.kind || 'telegram') === kind);
  if (!had) return { ok: false, token: '' };
  await unpair(env, slug, chat);
  const tok = BACK_PREFIX + rand();
  await setSetting(env, backKey(tok),
    { slug, kind, chat: String(chat), exp: Date.now() + BACK_TTL });
  return { ok: true, token: tok };
}

export async function digestOn(env, token, kind, chat) {
  const row = await getSetting(env, backKey(token), null);
  if (!row || typeof row !== 'object') return { ok: false, slug: '' };
  /* نشانه فقط همان گفتگویی را برمی‌گرداند که برایش ساخته شده. */
  if (String(row.chat) !== String(chat) || row.kind !== kind) return { ok: false, slug: '' };
  if (!(Number(row.exp) > Date.now())) {
    await run(env, 'DELETE FROM settings WHERE k=?', backKey(token));
    return { ok: false, slug: '' };
  }
  const chats = await pairedChats(env, row.slug);
  if (!chats.some(c => String(c.chat) === String(chat)))
    await setSetting(env, CHAT_KEY(row.slug),
      chats.concat([{ kind, chat: String(chat), at: Date.now() }]).slice(-MAX_CHATS));
  return { ok: true, slug: row.slug };
}

export async function prunePairCodes(env) {
  const rows = await all(env, "SELECT k, v FROM settings WHERE k LIKE 'dpair:%'").catch(() => []);
  let n = 0;
  for (const r of (rows || [])) {
    let at = 0;
    try { at = Number(JSON.parse(r.v).at) || 0; } catch { at = 0; }
    if (!at || now() - at > PAIR_TTL) {
      await run(env, 'DELETE FROM settings WHERE k=?', r.k).catch(() => {});
      n++;
    }
  }
  return n;
}
```


<a id="srcfilesjs"></a>
## `src/files.js`

```js
/* ==================== پیوستِ فایل ====================
   تا حالا هیچ راهی نبود که به یک وظیفه یا یک روزِ برنامه، تصویرِ
   فاکتور یا رسید یا یک کانفیگ چسبانده شود. آدم‌ها همین‌ها را در
   پیام‌رسان نگه می‌دارند و شش ماه بعد پیدا نمی‌کنند.

   دو تصمیمِ اصلی:

   یک) فایل داخلِ همان بلوبِ state نمی‌رود. state با هر ذخیره کامل
   بالا و پایین می‌رود؛ یک عکسِ دومگابایتی یعنی همان دو مگابایت در هر
   تایپ. پس جدولِ خودش را دارد و از راهِ خودش می‌آید و می‌رود.

   دو) جای خودِ بایت‌ها روی دیسکِ سرور است، نه داخلِ دیتابیس. پشتیبانِ
   ساعتیِ دیتابیس هر ساعت یک نسخهٔ کامل می‌گیرد؛ با فایل‌های داخلش،
   همان پشتیبان در یک هفته ده‌ها گیگ می‌شد. روی کلادفلر که دیسکی
   نیست، همان بایت‌ها در ستونِ blob می‌نشینند — کد یکی است، جایش فرق
   می‌کند. */

const MAX_FILE = 4 * 1024 * 1024;        /* هر فایل */
const QUOTA    = 40 * 1024 * 1024;       /* هر کارتابل روی هم */
export const FILE_LIMITS = { file: MAX_FILE, quota: QUOTA };

/* پسوند و نوعی که اجازه دارد. فهرستِ سفید است نه سیاه: چیزی که
   این‌جا نیست بالا نمی‌رود، و HTML و SVG عمداً نیستند — روی همین
   دامنه باز می‌شدند و اسکریپتشان همان‌جا اجرا می‌شد. */
const OK_TYPE = /^(image\/(png|jpeg|webp|gif|heic|heif)|application\/pdf|text\/plain|application\/(zip|x-zip-compressed|vnd\.openxmlformats-officedocument\.[a-z.]+|msword|vnd\.ms-excel))$/i;

const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

let ready = false;
export async function ensureFiles(env) {
  if (ready) return;
  await env.DB.batch([
    env.DB.prepare(`CREATE TABLE IF NOT EXISTS attachments (
      id      TEXT PRIMARY KEY,
      planner TEXT NOT NULL,
      ref     TEXT NOT NULL,
      name    TEXT NOT NULL DEFAULT '',
      type    TEXT NOT NULL DEFAULT '',
      size    INTEGER NOT NULL DEFAULT 0,
      blob    TEXT,
      created INTEGER NOT NULL DEFAULT 0
    )`),
    env.DB.prepare('CREATE INDEX IF NOT EXISTS attachments_ref ON attachments(planner, ref)')
  ]);
  ready = true;
}

const rid = () => {
  const a = new Uint8Array(12);
  crypto.getRandomValues(a);
  return [...a].map(x => x.toString(16).padStart(2, '0')).join('');
};

/* base64 → بایت، و برعکس. بی‌کتابخانه، چون هم ورکر و هم نود همین دو
   تابع را دارند. */
function fromB64(s) {
  const bin = atob(String(s || '').replace(/^data:[^,]*,/, ''));
  const out = new Uint8Array(bin.length);
  for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
  return out;
}
function toB64(bytes) {
  let s = '';
  for (let i = 0; i < bytes.length; i++) s += String.fromCharCode(bytes[i]);
  return btoa(s);
}

export async function listFiles(env, planner, ref) {
  await ensureFiles(env);
  return await all(env,
    'SELECT id,name,type,size,created FROM attachments WHERE planner=? AND ref=? ORDER BY created',
    planner, String(ref || ''));
}

export async function filesOfPlanner(env, planner) {
  await ensureFiles(env);
  return await all(env,
    'SELECT ref, COUNT(*) AS n FROM attachments WHERE planner=? GROUP BY ref', planner);
}

/* نامِ پیوست‌ها، برای جست‌وجوی سراسری. فقط نام و شناسهٔ ردیف —
   خودِ فایل این‌جا جایی ندارد. */
export async function fileNames(env, planner) {
  await ensureFiles(env);
  return await all(env,
    'SELECT id, ref, name FROM attachments WHERE planner=? ORDER BY created DESC LIMIT 500', planner);
}

export async function usedBytes(env, planner) {
  await ensureFiles(env);
  const r = await one(env, 'SELECT COALESCE(SUM(size),0) AS s FROM attachments WHERE planner=?', planner);
  return Number((r && r.s) || 0);
}

export async function putFile(env, planner, { ref, name, type, data }) {
  await ensureFiles(env);
  const bytes = fromB64(data);
  if (!bytes.length) return { error: 'فایلی نیامد.' };
  if (bytes.length > MAX_FILE)
    return { error: 'هر فایل تا ' + Math.round(MAX_FILE / 1048576) + ' مگابایت.' };
  const kind = String(type || '').split(';')[0].trim();
  if (!OK_TYPE.test(kind)) return { error: 'این نوع فایل پذیرفته نمی‌شود: ' + (kind || 'ناشناس') };
  const used = await usedBytes(env, planner);
  if (used + bytes.length > QUOTA)
    return { error: 'جای پیوست‌های این کارتابل پر است (' + Math.round(QUOTA / 1048576) + ' مگابایت).' };

  const id = rid();
  /* نامِ فایل فقط برای نشان دادن و دانلود است؛ مسیر از آن ساخته
     نمی‌شود. باز هم پاک می‌شود تا در هیچ هدری چیزی نشکند. */
  const safe = String(name || 'file').replace(/[\\/\r\n"]+/g, '_').slice(0, 120);
  let stored = null;
  if (env.FILES && env.FILES.put) await env.FILES.put(id, bytes);
  else stored = toB64(bytes);
  await run(env,
    'INSERT INTO attachments(id,planner,ref,name,type,size,blob,created) VALUES(?,?,?,?,?,?,?,?)',
    id, planner, String(ref || ''), safe, kind, bytes.length, stored, Date.now());
  return { ok: true, file: { id, name: safe, type: kind, size: bytes.length, created: Date.now() } };
}

export async function getFile(env, planner, id) {
  await ensureFiles(env);
  const row = await one(env, 'SELECT * FROM attachments WHERE id=? AND planner=?', String(id || ''), planner);
  if (!row) return null;
  let bytes = null;
  if (env.FILES && env.FILES.get) bytes = await env.FILES.get(row.id);
  else if (row.blob) bytes = fromB64(row.blob);
  if (!bytes) return null;
  return { bytes, name: row.name, type: row.type, size: row.size };
}

export async function delFile(env, planner, id) {
  await ensureFiles(env);
  const row = await one(env, 'SELECT id FROM attachments WHERE id=? AND planner=?', String(id || ''), planner);
  if (!row) return { error: 'پیدا نشد.', status: 404 };
  if (env.FILES && env.FILES.del) await env.FILES.del(row.id).catch(() => {});
  await run(env, 'DELETE FROM attachments WHERE id=?', row.id);
  return { ok: true };
}

/* وقتی کارتابلی پاک می‌شود، پیوست‌هایش هم باید بروند — وگرنه بایتش
   روی دیسک می‌ماند و هیچ‌کس دیگر نمی‌داند مالِ چه بوده. */
export async function dropPlannerFiles(env, planner) {
  await ensureFiles(env);
  const rows = await all(env, 'SELECT id FROM attachments WHERE planner=?', planner);
  if (env.FILES && env.FILES.del)
    for (const r of rows) await env.FILES.del(r.id).catch(() => {});
  await run(env, 'DELETE FROM attachments WHERE planner=?', planner);
  return rows.length;
}
```


<a id="srcindexjs"></a>
## `src/index.js`

```js
import Anthropic from '@anthropic-ai/sdk';
import { JOBS } from './kartabl-jobs.js';
import { jobPage, jobTiles, jobCount, hasJobPage, jobList } from './jobpage.js';
import { listPage as slListPage, articlePage as slArticlePage } from './slnews.js';
import { handleAdminPlaner, ADMIN_PAGE, ADMIN_PAGE_OLD } from './admin-planer.js';
import { handleSlUpdate, fromWeb, slContact,
         slLoginOptions, SL_NONCE } from './sltech-bot.js';
import { placeOrder, checkCoupon, planTotal, viewPrice as slViewPrice, FREE_VIEWS as SL_FREE_VIEWS, VIEW_LABEL as SL_VIEW_LABEL } from './sltech-shop.js';

/* ---------- دو سایتِ جدا، یک ورکر ----------
   فروشگاهِ سِنسا و کارتابل‌ها دو چیزِ جدا با دو برندِ جدا هستند و هر کدام
   دامنهٔ خودش را دارد. با این حال هر دو از همین یک ورکر سرو می‌شوند،
   چون داده در همان یک D1 است و دو ورکرِ جدا فقط رازها و استقرار را دو
   تا می‌کرد بی‌آنکه چیزی را جدا کند.

   پس تقسیم روی نامِ میزبان انجام می‌شود:
   • دامنهٔ فروشگاه: مسیرهای کارتابل این‌جا نیستند و با ۳۰۱ به دامنهٔ
     پنل می‌روند — تا نشانی‌های ذخیره‌شده و لینک‌های قبلی از کار نیفتند.
   • دامنهٔ پنل: «/» صفحهٔ ورود است، نه فروشگاه؛ و صفحه‌های فروشگاه به
     دامنهٔ خودشان برمی‌گردند.
   • هر میزبانِ دیگری (localhost، *.workers.dev، پیش‌نمایش‌ها) هر دو را
     سرو می‌کند، تا توسعه و آزمون مثل قبل کار کند. */
const bareHost = h => String(h || '').toLowerCase()
  .replace(/^www\./, '').replace(/:\d+$/, '');

function siteOf(env, host) {
  /* تا وقتی دامنهٔ پنل تنظیم نشده، تقسیمی در کار نیست و همه‌چیز مثل
     قبل روی همان یک دامنه سرو می‌شود.

     این شرط عمدی است، نه احتیاطِ اضافه: اگر تقسیم پیش از وصل‌شدنِ
     دامنهٔ تازه روشن می‌شد، کارتابل‌ها روی دامنهٔ قبلی ۳۰۱ می‌خوردند
     به دامنه‌ای که هنوز جواب نمی‌دهد — یعنی پنل یک‌شبه تاریک می‌شد.
     پس اول دامنه وصل می‌شود، بعد این متغیر پر می‌شود. */
  if (!env.PANEL_HOST) return 'both';
  const h = bareHost(host);
  if (!h) return 'both';
  if (h === bareHost(env.PANEL_HOST)) return 'panel';
  if (env.SHOP_HOST && h === bareHost(env.SHOP_HOST)) return 'shop';
  return 'both';
}

/* دامنهٔ خودِ همین سایت. پیش از این هر جا آدرسِ مطلق لازم بود
   PUBLIC_HOST نوشته می‌شد — یعنی درخواستی که به sltech.ir آمده بود
   آدرسِ sensacare.ir می‌گرفت: robots و sitemap دامنهٔ آن یکی را
   تبلیغ می‌کردند و /p/… با ۳۰۱ از دامنه بیرون می‌رفت.

   حالا هر سایت آدرسِ خودش را می‌دهد. وقتی هیچ‌کدام تنظیم نشده (محلی
   یا پیش‌نمایش) همان میزبانِ درخواست. */
function siteBase(env, url, site) {
  const host = site === 'panel' ? env.PANEL_HOST
             : site === 'shop' ? env.PUBLIC_HOST
             : '';
  return host ? `https://${host}` : `${url.protocol}//${url.host}`;
}

/* ۴۰۴ِ خودِ دامنهٔ پنل. پیش از این هر آدرسِ ناموجود روی sltech.ir
   صفحهٔ فروشگاه را نشان می‌داد — یعنی بازدیدکنندهٔ پنل یک‌دفعه وسطِ
   سِنسا می‌افتاد. این دو سایت هیچ‌جا نباید به هم برسند، پس این‌جا
   صفحهٔ سادهٔ خودِ پنل می‌آید با یک راهِ برگشت به خانهٔ همین سایت. */
function panelNotFoundPage() {
  return `<!DOCTYPE html><html lang="fa" dir="rtl"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="noindex, nofollow"><title>صفحه پیدا نشد</title>
<style>
 body{margin:0;min-height:100vh;display:flex;align-items:center;justify-content:center;
   background:#EEF2F6;color:#0B2545;font-family:Vazirmatn,Tahoma,Arial,sans-serif;padding:20px}
 @media (prefers-color-scheme:dark){body{background:#0D1620;color:#E6EDF3}
   .c{background:#131F2B!important;border-color:#22303E!important}}
 .c{background:#fff;border:1px solid #DCE3E9;border-radius:14px;padding:30px 26px;
   max-width:400px;text-align:center;box-shadow:0 6px 18px rgba(11,37,69,.06)}
 h1{font-size:17px;margin:0 0 10px} p{font-size:13px;line-height:2.1;margin:0 0 18px;color:#3E5164}
 @media (prefers-color-scheme:dark){p{color:#A9B7C6}}
 .i{font-size:34px;margin-bottom:10px}
 a{display:inline-block;background:#0B2545;color:#fff;text-decoration:none;
   border-radius:10px;padding:9px 20px;font-size:13px}
 @media (prefers-color-scheme:dark){a{background:#2B7FFF}}
</style></head><body><div class="c">
<div class="i">🔍</div>
<h1>این صفحه پیدا نشد</h1>
<p>نشانی را اشتباه زده‌اید یا این صفحه دیگر نیست.</p>
<a href="/">خانهٔ اس‌ال‌تک</a>
</div></body></html>`;
}

/* صفحه‌ای که به‌جای کارتابلِ غیرفعال نشان داده می‌شود. عمداً ساده و
   بی‌داده است: کسی که به این آدرس می‌رسد نباید چیزی جز همین بفهمد. */
function disabledPanelPage(panel) {
  const name = String(panel.name || '').replace(/[<>&"]/g, '');
  return `<!DOCTYPE html><html lang="fa" dir="rtl"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="robots" content="noindex, nofollow"><title>غیرفعال</title>
<style>
 body{margin:0;min-height:100vh;display:flex;align-items:center;justify-content:center;
   background:#EEF2F6;color:#0B2545;font-family:Vazirmatn,Tahoma,Arial,sans-serif;padding:20px}
 @media (prefers-color-scheme:dark){body{background:#0D1620;color:#E6EDF3}
   .c{background:#131F2B!important;border-color:#22303E!important}}
 .c{background:#fff;border:1px solid #DCE3E9;border-radius:14px;padding:30px 26px;
   max-width:400px;text-align:center;box-shadow:0 6px 18px rgba(11,37,69,.06)}
 h1{font-size:17px;margin:0 0 10px} p{font-size:13px;line-height:2.1;margin:0;color:#3E5164}
 @media (prefers-color-scheme:dark){p{color:#A9B7C6}}
 .i{font-size:34px;margin-bottom:10px}
</style></head><body><div class="c">
<div class="i">${panel.expired && !panel.manualOff ? "⏳" : "⏸"}</div>
<h1>کارتابل ${name} ${panel.expired && !panel.manualOff ? "مهلتش تمام شده" : "فعلاً غیرفعال است"}</h1>
<p>داده‌هایتان سرِ جایشان هستند و چیزی پاک نشده.<br>
برای باز شدنِ دوباره با مدیر سیستم تماس بگیرید.</p>
</div></body></html>`;
}

import { siteManifest, CSS_BLOBS, JS_BLOBS, liftAssets, scriptCsp,
  handleKartabl, nightlyKartablBackup, allPanels, panelBySlug, panelByApi,
         renderPanelPage, withParts, assetReq, useBundledTemplates,
         appManifest, isDemo, readSession, makeSession, cookieHeader } from './kartabl.js';
import { kartablDigest } from './kartabl-digest.js';
import { pairLinks, pairReady, pairedChats, unpair, takePairCode, prunePairCodes,
         digestOff, digestOn, ON_DATA } from './digest-link.js';
/* دستهٔ توابعِ وصل‌کردنِ خبرها، همان‌جا که rateLimit هم رد می‌شود. */
const DIGEST_HELPERS = { pairLinks, pairReady, pairedChats, unpair };

/* ---------- دکمهٔ «قطعِ خلاصهٔ روزانه»، زیرِ خودِ پیام ----------
   این‌جا نشسته و نه در sltech-bot.js، چون آن فایل نباید digest-link
   را وارد کند: digest-link خودش sltech-bot را می‌خوانَد و حلقه
   می‌شد. همان جایی که اتصالِ اولیه هم از آن تزریق شده است. */
async function digestButton(env, data, kind, chat) {
  if (data.startsWith('dgoff:')) {
    const slug = data.slice(6);
    const r = await digestOff(env, slug, kind, chat);
    if (!r.ok) return { toast: 'این گفتگو وصل نیست.' };
    return {
      toast: 'قطع شد',
      text: 'خلاصهٔ روزانه برای این گفتگو قطع شد؛ دیگر صبح‌ها پیامی نمی‌آید.\n\n' +
            'هر وقت خواستی، با همین دکمه برمی‌گردد.',
      markup: { inline_keyboard: [[{ text: '🔔 وصل کردنِ دوباره',
                                     callback_data: ON_DATA(r.token) }]] }
    };
  }
  if (data.startsWith('dgon:')) {
    const r = await digestOn(env, data.slice(5), kind, chat);
    if (!r.ok) return { toast: 'این دکمه دیگر کار نمی‌کند؛ از تنظیماتِ کارتابل وصل کن.' };
    return { toast: 'وصل شد', text: 'برگشت ✅ از فردا صبح دوباره خلاصه می‌آید.' };
  }
  return null;
}
/* ==========================================================
   سِنسا — نسخهٔ Cloudflare Workers + D1
   ========================================================== */
import { seedIfEmpty } from './seed.js';

/* قالب‌ها داخلِ باندل‌اند تا خواندنشان زیرْدرخواست خرج نکند؛ همین‌جا
   به kartabl.js معرفی می‌شوند. */
import { PARTS as BUNDLED_PARTS, PAGES as BUNDLED_PAGES } from './templates.js';
useBundledTemplates(BUNDLED_PARTS, BUNDLED_PAGES);

const json = (data, status = 200) =>
  new Response(JSON.stringify(data), {
    status,
    headers: {
      'Content-Type': 'application/json; charset=utf-8',
      /* robots.txt ما بعد از بلوک آمادهٔ کلادفلر می‌آید و خزندهٔ سخت‌گیر
         ممکن است فقط اولی را بخواند. این هدر به خودِ پاسخ می‌چسبد و
         وابسته به خوانده شدن robots.txt نیست. فقط روی پاسخ‌های API —
         صفحه‌های سایت باید حتماً در گوگل بمانند. */
      'X-Robots-Tag': 'noindex',
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
      'Access-Control-Allow-Methods': 'GET,POST,PATCH,DELETE,OPTIONS',
      'Cache-Control': 'no-store'
    }
  });
const bad = (msg, status = 400) => json({ error: msg }, status);

/* ---------- کمک‌کارهای دیتابیس ---------- */
const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

const getSetting = async (env, k, d = null) => {
  const r = await one(env, 'SELECT v FROM settings WHERE k=?', k);
  try { return r ? JSON.parse(r.v) : d; } catch { return d; }
};
const setSetting = (env, k, v) =>
  run(env, 'INSERT INTO settings(k,v) VALUES(?,?) ON CONFLICT(k) DO UPDATE SET v=excluded.v',
      k, JSON.stringify(v));

/* ---------- توکن ---------- */
const b64u = buf => btoa(String.fromCharCode(...new Uint8Array(buf)))
  .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
const enc = new TextEncoder();

async function hmac(secret, msg) {
  const key = await crypto.subtle.importKey('raw', enc.encode(secret),
    { name: 'HMAC', hash: 'SHA-256' }, false, ['sign']);
  return b64u(await crypto.subtle.sign('HMAC', key, enc.encode(msg)));
}
/* دو رشته را طوری مقایسه می‌کند که زمانِ کار به محتوایشان بستگی نداشته
   باشد؛ وگرنه مهاجم می‌توانست از تفاوتِ چند میکروثانیه‌ای، امضای توکن را
   حرف‌به‌حرف حدس بزند. */
function safeEqual(a, b) {
  a = String(a); b = String(b);
  if (a.length !== b.length) return false;
  let diff = 0;
  for (let i = 0; i < a.length; i++) diff |= a.charCodeAt(i) ^ b.charCodeAt(i);
  return diff === 0;
}
async function sign(env, payload, hours = 72) {
  const body = b64u(enc.encode(JSON.stringify({ ...payload, exp: Date.now() + hours * 36e5 })));
  return body + '.' + await hmac(env.JWT_SECRET || 'dev-secret-change-me', body);
}
async function verify(env, token) {
  if (!token || !token.includes('.')) return null;
  const [body, sig] = token.split('.');
  if (!safeEqual(sig, await hmac(env.JWT_SECRET || 'dev-secret-change-me', body))) return null;
  try {
    const pad = body.replace(/-/g, '+').replace(/_/g, '/');
    const p = JSON.parse(new TextDecoder().decode(
      Uint8Array.from(atob(pad + '==='.slice((pad.length + 3) % 4)), c => c.charCodeAt(0))));
    return p.exp > Date.now() ? p : null;
  } catch { return null; }
}
const bearer = req => (req.headers.get('authorization') || '').replace('Bearer ', '');
const asAdmin = async (env, req) => {
  const p = await verify(env, bearer(req));
  return p && p.role === 'admin' ? p : null;
};
const asUser = async (env, req) => {
  const p = await verify(env, bearer(req));
  return p && p.phone ? p : null;
};

/* ---------- پیامک ---------- */
/* تا وقتی سرویس پیامک وصل نشده، ورود کاربر باید بسته بماند.
   قبلاً کد تأیید در پاسخ برگردانده می‌شد و روی صفحه نشان داده می‌شد،
   یعنی هر کسی می‌توانست با شمارهٔ هر کس دیگری وارد شود و آدرس و
   سفارش‌هایش را ببیند. */
/* عکس محصولات در جدول جداگانه است و هیچ‌وقت داخل پاسخ فهرست محصولات
   نمی‌آید — وگرنه هر بازدیدکننده در هر بار باز شدن صفحه چند مگابایت
   دانلود می‌کرد. به‌جایش یک نشانی می‌فرستیم که لبهٔ کلادفلر کشش می‌کند. */
async function withImages(env, rows) {
  const stored = rows.filter(r => r.img === 'stored').map(r => r.id);
  if (!stored.length) return rows;
  const marks = stored.map(() => '?').join(',');
  const vers = Object.fromEntries(
    (await all(env, `SELECT product_id, updated FROM product_images WHERE product_id IN (${marks})`,
      ...stored)).map(r => [r.product_id, r.updated || 0]));
  return rows.map(r => r.img === 'stored'
    ? { ...r, img: `/api/img/${encodeURIComponent(r.id)}?v=${vers[r.id] || 0}` }
    : r);
}

const smsReady = env => !!(env.SMS_PROVIDER && env.SMS_API_KEY);

/* ورود با ربات: اگر توکن ربات و آی‌دی‌اش را داشته باشیم، مشتری می‌تواند
   به جای پیامک با تلگرام یا بله وارد شود. شماره‌ای که تلگرام می‌دهد
   خودش تأییدشده است، پس امنیتش از کد پیامکی کمتر نیست. */
async function botUser(env, pf) {
  const v = pf === 'telegram'
    ? (env.TELEGRAM_BOT_USER || await getSetting(env, 'tgUser', ''))
    : (env.BALE_BOT_USER || await getSetting(env, 'baleUser', ''));
  return String(v || '').replace(/^@/, '').trim();
}
async function botLoginOptions(env) {
  const out = {};
  for (const pf of ['telegram', 'bale']) {
    const [tok, user] = [await botToken(env, pf), await botUser(env, pf)];
    if (tok && user) out[pf] = user;
  }
  return out;
}

/* تلگرام شماره را به شکل 989121234567 می‌دهد؛ ما 09121234567 می‌خواهیم */
function normPhone(raw) {
  let d = String(raw || '').replace(/\D/g, '');
  if (d.startsWith('0098')) d = d.slice(4);
  else if (d.startsWith('98')) d = d.slice(2);
  if (d.startsWith('9') && d.length === 10) d = '0' + d;
  return /^09\d{9}$/.test(d) ? d : null;
}
const rndNonce = () =>
  [...crypto.getRandomValues(new Uint8Array(12))].map(b => b.toString(36)).join('').slice(0, 16);

async function sendSMS(env, phone, code) {
  const prov = env.SMS_PROVIDER, key = env.SMS_API_KEY, tpl = env.SMS_TEMPLATE;
  if (!prov || !key) return false;
  try {
    if (prov === 'kavenegar') {
      const r = await fetch(`https://api.kavenegar.com/v1/${key}/verify/lookup.json` +
        `?receptor=${phone}&token=${code}&template=${tpl}`);
      return r.ok;
    }
    if (prov === 'smsir') {
      const r = await fetch('https://api.sms.ir/v1/send/verify', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', 'x-api-key': key },
        body: JSON.stringify({ mobile: phone, templateId: Number(tpl) || 100000,
          parameters: [{ name: 'CODE', value: String(code) }] })
      });
      return r.ok;
    }
  } catch (e) { console.log('SMS error', e.message); }
  return false;
}



/* ==========================================================
   ربات‌های تلگرام و بله
   ========================================================== */
const PLATFORMS = {
  telegram: { api: t => (globalThis.__TGBASE || 'https://api.telegram.org') + `/bot${t}`, name: 'تلگرام' },
  bale:     { api: t => (globalThis.__BALEBASE || 'https://tapi.bale.ai') + `/bot${t}`,   name: 'بله' }
};

async function botToken(env, pf) {
  return pf === 'telegram'
    ? (env.TELEGRAM_BOT_TOKEN || await getSetting(env, 'tgToken', ''))
    : (env.BALE_BOT_TOKEN || await getSetting(env, 'baleToken', ''));
}

/* بله تگ‌های HTML تلگرام را نمی‌فهمد و خودِ <b> و <code> را نشان می‌دهد.
   پس برای بله متن را ساده می‌کنیم. */
function stripHtml(t) {
  return String(t || '')
    .replace(/<br\s*\/?>/gi, '\n')
    .replace(/<\/?[a-z][^>]*>/gi, '')
    .replace(/&nbsp;/g, ' ').replace(/&lt;/g, '<').replace(/&gt;/g, '>')
    .replace(/&quot;/g, '"').replace(/&#39;/g, "'").replace(/&amp;/g, '&');
}
function plainFor(pf, payload) {
  if (pf !== 'bale') return payload;
  const out = { ...payload };
  if (out.text) out.text = stripHtml(out.text);
  if (out.caption) out.caption = stripHtml(out.caption);
  delete out.parse_mode;
  return out;
}

async function botCall(env, pf, method, payload) {
  const token = await botToken(env, pf);
  if (!token) return { ok: false, skipped: true };
  payload = plainFor(pf, payload);
  try {
    const r = await fetch(`${PLATFORMS[pf].api(token)}/${method}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    });
    return await r.json().catch(() => ({ ok: false }));
  } catch (e) { return { ok: false, error: e.message }; }
}

/* هر پیامی که برای مدیر می‌رود، یک‌بار به ازای هر گفتگوی ثبت‌شده فرستاده
   می‌شود. اگر یک شناسه دوبار در فهرست بیاید — مثلاً هم در ربات ثبت شده
   باشد هم دستی در تنظیمات، با یک فاصلهٔ اضافه یا به شکل عدد — همان پیام
   دوبار می‌رفت. اینجا مرتب و یکتا می‌شود. */
async function adminChats(env, pf) {
  const rows = await all(env, 'SELECT chat_id FROM bot_chats WHERE platform=? AND role=?', pf, 'admin');
  const fixed = pf === 'telegram'
    ? (env.TELEGRAM_CHAT_ID || await getSetting(env, 'tgChat', ''))
    : (env.BALE_CHAT_ID || await getSetting(env, 'baleChat', ''));
  const clean = x => String(x == null ? '' : x).trim();
  const ids = rows.map(r => clean(r.chat_id)).filter(Boolean);
  if (clean(fixed)) ids.push(clean(fixed));
  return [...new Set(ids)];
}

/* برای پنل: هر گفتگوی مدیر با اینکه از کجا آمده — خودش در ربات ثبت
   کرده، یا دستی در تنظیمات نوشته شده، یا در متغیر سرور است. */
async function adminChatList(env) {
  const out = [];
  for (const pf of ['telegram', 'bale']) {
    const clean = x => String(x == null ? '' : x).trim();
    const rows = await all(env,
      'SELECT chat_id, created FROM bot_chats WHERE platform=? AND role=?', pf, 'admin');
    const envId = clean(pf === 'telegram' ? env.TELEGRAM_CHAT_ID : env.BALE_CHAT_ID);
    const setId = clean(await getSetting(env, pf === 'telegram' ? 'tgChat' : 'baleChat', ''));
    const seen = new Set();
    for (const r of rows) {
      const id = clean(r.chat_id);
      if (!id || seen.has(id)) continue;
      seen.add(id);
      out.push({ pf, id, from: 'bot', created: r.created || 0 });
    }
    for (const [id, from] of [[envId, 'env'], [setId, 'setting']]) {
      if (id && !seen.has(id)) { seen.add(id); out.push({ pf, id, from, created: 0 }); }
    }
  }
  return out;
}

/* ---------- کارهای شبانه فقط یک‌بار در روز ----------
   کلادفلر در موارد نادر یک رویداد زمان‌بندی را دوبار می‌رساند، و اگر
   روزی دو نسخه از ورکر روی یک دیتابیس باشند هم همین می‌شود. این قفل
   اتمی است: هرکس زودتر ردیف را ساخت، کار مال اوست و بقیه رد می‌شوند. */
async function claimOnce(env, key) {
  try {
    const r = await env.DB.prepare('INSERT OR IGNORE INTO job_runs(k,at) VALUES(?,?)')
      .bind(key, Date.now()).run();
    return (r?.meta?.changes ?? r?.changes ?? 1) > 0;
  } catch (e) { return true; }   /* اگر جدول نبود، جلوی کار شبانه را نگیر */
}

/* نوبت پیش از کار گرفته می‌شود (وگرنه دو اجرای هم‌زمان هر دو کار
   می‌کردند)، ولی اگر کار نگرفت باید پس داده شود — نه اینکه شکست، نوبت
   را مصرف کند و تا فردا هیچ اتفاقی نیفتد. */
async function releaseOnce(env, key) {
  try { await env.DB.prepare('DELETE FROM job_runs WHERE k=?').bind(key).run(); }
  catch (e) { /* پاک نشد؛ بدتر از این نمی‌شود */ }
}

/* فیش پرداخت را به‌صورت عکس برای مدیرها می‌فرستد.
   عکس جایی ذخیره نمی‌شود؛ همان‌جا در پیام‌رسان می‌ماند — همان جایی که
   قرار است دیده شود. */
async function photoToAdmins(env, bytes, caption, keyboard) {
  const out = [];
  for (const pf of ['telegram', 'bale']) {
    const token = await botToken(env, pf);
    if (!token) continue;
    for (const chat of await adminChats(env, pf)) {
      const fd = new FormData();
      fd.append('chat_id', String(chat));
      fd.append('caption', pf === 'bale' ? stripHtml(caption) : caption);
      if (pf !== 'bale') fd.append('parse_mode', 'HTML');
      if (keyboard) fd.append('reply_markup', JSON.stringify({ inline_keyboard: keyboard }));
      fd.append('photo', new Blob([bytes], { type: 'image/jpeg' }), 'receipt.jpg');
      try {
        const r = await fetch(`${PLATFORMS[pf].api(token)}/sendPhoto`, { method: 'POST', body: fd });
        const d = await r.json().catch(() => ({}));
        out.push({ pf, chat, ok: !!d.ok });
      } catch (e) { out.push({ pf, chat, ok: false, error: e.message }); }
    }
  }
  return out;
}

/* فایل (مثل پشتیبان) را برای مدیرها می‌فرستد */
async function fileToAdmins(env, bytes, filename, caption) {
  const out = [];
  for (const pf of ['telegram', 'bale']) {
    const token = await botToken(env, pf);
    if (!token) continue;
    for (const chat of await adminChats(env, pf)) {
      const fd = new FormData();
      fd.append('chat_id', String(chat));
      fd.append('caption', pf === 'bale' ? stripHtml(caption) : caption);
      if (pf !== 'bale') fd.append('parse_mode', 'HTML');
      fd.append('document', new Blob([bytes], { type: 'application/json' }), filename);
      try {
        const r = await fetch(`${PLATFORMS[pf].api(token)}/sendDocument`, { method: 'POST', body: fd });
        const d = await r.json().catch(() => ({}));
        out.push({ pf, chat, ok: !!d.ok, error: d.description });
      } catch (e) { out.push({ pf, chat, ok: false, error: e.message }); }
    }
  }
  return out;
}

/* پشتیبان کامل: هم به شکلی که پنل مدیریت می‌فهمد، هم دامپ خام همهٔ
   جدول‌ها تا هیچ چیزی جا نماند. */
async function buildBackup(env) {
  const T = {};
  for (const t of ['products', 'product_images', 'categories', 'menu', 'users', 'orders',
                   'order_items', 'feedback', 'articles', 'pages', 'settings', 'counters',
                   'bot_chats', 'order_extras'])
    T[t] = await all(env, `SELECT * FROM ${t}`);

  const settings = {};
  for (const r of T.settings) { try { settings[r.k] = JSON.parse(r.v); } catch { settings[r.k] = r.v; } }

  const byOrder = {};
  for (const it of T.order_items) (byOrder[it.order_id] ||= []).push(it);

  return {
    _meta: { at: new Date().toISOString(), version: 1, shop: settings.shopName || 'سِنسا' },
    /* این کلیدها را پنل مدیریت مستقیم می‌خواند */
    products: T.products,
    cats: T.categories,
    menu: await buildMenu(env),
    orders: T.orders.map(o => ({ ...o, items: byOrder[o.id] || [] })),
    users: T.users,
    feedback: T.feedback,
    settings,
    /* دامپ خام، برای بازگردانی کامل */
    _tables: T
  };
}

/* ---------- بازگرداندن پشتیبان ----------
   تا امروز پشتیبان یک‌طرفه بود: هر شب می‌رفت، ولی هیچ دری برای برگرداندنش
   نبود. پشتیبانی که نشود برگرداندش فقط حس امنیت می‌دهد.

   سه محافظ دارد، چون این کار کلِ فروشگاه را بازمی‌نویسد:
   ۱ — پیش از دست زدن به چیزی، یک پشتیبان تازه گرفته و فرستاده می‌شود.
        اگر نتواند برساندش، کار اصلاً شروع نمی‌شود.
   ۲ — نام جدول‌ها و ستون‌ها از خودِ دیتابیس خوانده می‌شود، نه از فایل.
        وگرنه یک فایل دستکاری‌شده می‌توانست هر چیزی را اجرا کند.
   ۳ — همه‌چیز در یک batch می‌رود، پس یا کامل می‌نشیند یا هیچ. */
const RESTORE_TABLES = ['products', 'product_images', 'categories', 'menu', 'users',
  'orders', 'order_items', 'feedback', 'articles', 'pages', 'settings', 'counters',
  'bot_chats', 'order_extras'];

async function restoreBackup(env, data, opts = {}) {
  const tables = data && data._tables;
  if (!tables || typeof tables !== 'object')
    throw new Error('این فایل پشتیبان سِنسا نیست — بخش _tables ندارد.');

  /* محافظ ۱: تور ایمنی، پیش از هر تغییری */
  let safety = null;
  if (!opts.skipSafety) {
    safety = await runBackup(env).catch(e => ({ sent: [], error: e.message }));
    if (!safety.sent.filter(x => x.ok).length)
      throw new Error('پیش از بازگرداندن، یک پشتیبان از وضعیت فعلی گرفته می‌شود و ' +
        'این یکی فرستاده نشد. اول ربات را درست کنید، یا اگر عمداً می‌خواهید بدون ' +
        'تور ایمنی جلو بروید، گزینهٔ اجبار را بزنید.');
  }

  const stmts = [], report = [];
  for (const t of RESTORE_TABLES) {
    const rows = tables[t];
    if (!Array.isArray(rows)) continue;

    /* محافظ ۲: ستون‌ها از خودِ دیتابیس، نه از فایل */
    const cols = (await all(env, `PRAGMA table_info(${t})`)).map(c => c.name);
    if (!cols.length) continue;

    stmts.push(env.DB.prepare(`DELETE FROM ${t}`));
    for (const row of rows) {
      const use = cols.filter(c => row[c] !== undefined);
      if (!use.length) continue;
      stmts.push(env.DB.prepare(
        `INSERT OR REPLACE INTO ${t} (${use.join(',')}) VALUES (${use.map(() => '?').join(',')})`
      ).bind(...use.map(c => row[c] ?? null)));
    }
    report.push({ table: t, rows: rows.length });
  }
  if (!report.length) throw new Error('هیچ جدول شناخته‌شده‌ای در این فایل نبود.');

  /* محافظ ۳: یا همه با هم، یا هیچ. D1 کلِ batch را در یک تراکنش می‌برد،
     پس اگر یک ردیف با ساختار جدول نخواند، هیچ‌چیز نوشته نمی‌شود و
     فروشگاه همان‌طور که بود می‌ماند. */
  try {
    await env.DB.batch(stmts);
  } catch (e) {
    throw new Error('این فایل با ساختار فعلی دیتابیس نمی‌خواند، پس هیچ‌چیز تغییر نکرد ' +
      'و فروشگاه دست‌نخورده است. شاید فایل از نسخهٔ خیلی قدیمی‌تری باشد. ' +
      `(${e.message})`);
  }
  return { restored: report, safetySent: safety ? safety.sent.filter(x => x.ok).length : 0,
           at: data._meta?.at || null };
}

async function runBackup(env) {
  const data = await buildBackup(env);
  const bytes = new TextEncoder().encode(JSON.stringify(data, null, 1));
  const d = new Date();
  const stamp = d.toISOString().slice(0, 16).replace(/[:T]/g, '-');
  const caption =
    `🗄 <b>پشتیبان روزانه</b>\n` +
    `${fa(data.orders.length)} سفارش · ${fa(data.users.length)} مشتری · ${fa(data.products.length)} محصول\n` +
    `حجم: ${fa(Math.round(bytes.length / 1024))} کیلوبایت\n\n` +
    `این فایل کل فروشگاه است. جای امنی نگهش دار.`;
  const sent = await fileToAdmins(env, bytes, `sensa-backup-${stamp}.json`, caption);
  const okCount = sent.filter(x => x.ok).length;

  /* نتیجه همیشه ثبت می‌شود، چه رفته باشد چه نه.

     پیش از این اگر هیچ گفتگوی مدیری ثبت نشده بود یا توکنی نبود،
     fileToAdmins یک آرایهٔ خالی برمی‌گرداند و شرطِ هشدار پایین
     (sent.length) هم برقرار نمی‌شد — یعنی پشتیبان هر شب ساخته می‌شد،
     هیچ‌جا نمی‌رفت، و هیچ ردی هم از خودش باقی نمی‌گذاشت. تنها راهِ
     فهمیدنش این بود که کسی خودش متوجه نرسیدن فایل شود.

     حالا نتیجه در تنظیمات می‌نشیند و پنل نشانش می‌دهد. */
  const why = !sent.length
    ? 'هیچ گفتگوی مدیری ثبت نشده — در ربات «/admin رمزعبور» را بفرستید'
    : (okCount ? '' : (sent.find(x => x.error)?.error || 'ارسال ناموفق'));
  await setSetting(env, 'backupLast', {
    at: Date.now(), ok: okCount > 0, size: bytes.length,
    tried: sent.length, sentOk: okCount, why
  }).catch(() => {});

  if (!okCount && sent.length)
    await notifyAdmins(env, '⚠️ پشتیبان روزانه ساخته شد ولی فرستاده نشد.');
  return { size: bytes.length, sent };
}

/* دستیار فروشگاه. هم صفحهٔ سایت از آن استفاده می‌کند، هم ربات تلگرام
   و بله — تا جواب‌ها یکی باشد و در یک جا نگهداری شود.
   اگر جوابی درنیامد null می‌دهد. */
/* کلیدِ کلاد برای دستیارِ فروشگاه.
   «shopAiKey» اولویت دارد و اگر نبود همان کلیدِ کارتابل: یک حساب است
   و یک صاحب، و مجبور کردنِ آدم به گذاشتنِ دو بارِ یک کلید فقط یک جای
   دیگر می‌سازد که یادش برود. */
const SHOP_AI_KEY = 'shopAiKey';
async function shopAiKey(env) {
  try {
    return (await getSetting(env, SHOP_AI_KEY, ''))
        || (await getSetting(env, 'kartablAiKey', ''));
  } catch (e) { return ''; }
}

/* همان کاری که kartabl-ai.js برای کارتابل می‌کند، برای فروشگاه.
   تا امروز این‌جا فقط env.AI بود — یعنی دستیارِ فروشگاه فقط روی
   کلادفلر کار می‌کرد و با آمدن به سرورِ خودمان خاموش می‌شد، بی‌آنکه
   کسی خبردار شود تا اولین مشتری بپرسد. */
async function askShopClaude(key, system, turns) {
  try {
    const client = new Anthropic({ apiKey: key });
    const msg = await client.messages.create({
      model: 'claude-sonnet-5-5', max_tokens: 700, system, messages: turns
    });
    const text = String((msg.content || [])
      .filter(b => b.type === 'text').map(b => b.text).join('\n')).trim();
    if (!text) return null;
    return { answer: text, model: msg.model || 'claude-sonnet-5-5' };
  } catch (e) {
    /* دستیار جزءِ اصلیِ فروشگاه نیست: اگر نشد null، و صفحه خودش
       پیامِ «در دسترس نیست» را می‌دهد. ولی در لاگ بماند. */
    console.log('shop-ai', (e && e.message) || e);
    return null;
  }
}

async function askAI(env, q, history = []) {
  const claudeKey = await shopAiKey(env);
  if (!claudeKey && !env.AI) return null;

  /* تاریخچهٔ کوتاه، تا گفتگو رشتهٔ حرف را گم نکند */
  const past = (Array.isArray(history) ? history : [])
    .slice(-6)
    .filter(x => x && (x.role === 'user' || x.role === 'assistant') && typeof x.content === 'string')
    .map(x => ({ role: x.role, content: String(x.content).slice(0, 700) }));

  /* محصولات واقعی فروشگاه را به دستیار می‌دهیم تا از روی همین‌ها
     پیشنهاد بدهد، نه از حافظهٔ خودش. */
  const rows = await all(env,
    `SELECT p.n, p.b, p.pr, p.d, p.size, p.thickness, p.material, p.lube, p.count,
            p.stock, c.name AS cat
       FROM products p LEFT JOIN categories c ON c.id = p.c
      WHERE p.active = 1 ORDER BY p.pos LIMIT 60`);
  const catalog = rows.map(r =>
    `- ${r.n}${r.b ? ` (${r.b})` : ''} | دستهٔ ${r.cat || '—'} | ${fa(r.pr)} تومان` +
    `${r.count ? ` | ${r.count}` : ''}${r.material ? ` | جنس ${r.material}` : ''}` +
    `${r.thickness ? ` | ضخامت ${r.thickness}` : ''}${r.stock > 0 ? '' : ' | ناموجود'}` +
    `${r.d ? `\n   ${String(r.d).slice(0, 110)}` : ''}`).join('\n');

  /* مقاله‌های مجله هم به دستیار داده می‌شوند. بدون این‌ها، دستیار برای
     سؤال‌هایی مثل «سایز ۵۲ برای من مناسبه؟» جواب کلی و گاهی بی‌ربط
     می‌داد، در حالی که جواب دقیقش همین‌جا در مجله نوشته شده. */
  let guides = '';
  try {
    const arts = await all(env,
      /* سقف باید از تعداد مقاله‌ها بیشتر بماند، وگرنه هر مقالهٔ تازه یک
         راهنمای قدیمی را از دید دستیار بیرون می‌اندازد. با ۱۲، افزودن
         چهار مقالهٔ تازه «اصالت» و «نازک» را می‌انداخت بیرون. */
      'SELECT title, excerpt, body, slug FROM articles WHERE published=1 ORDER BY created DESC LIMIT 16');
    guides = arts.map(a =>
      `### ${a.title}  (نشانی: /a/${a.slug})\n` +
      String(a.body || a.excerpt || '').replace(/\*\*/g, '').replace(/\n{2,}/g, '\n').slice(0, 1100)
    ).join('\n\n');
  } catch (e) { /* مقاله نبود؟ دستیار بدون آن هم کار می‌کند */ }

  const post = await getSetting(env, 'shipPost', 250000);
  const express = await getSetting(env, 'shipExpress', 400000);
  const freeOver = await getSetting(env, 'freeOver', 0);

  const system =
`تو دستیار فروشگاه اینترنتی «سِنسا» هستی؛ فروشگاه کاندوم، ژل و محصولات بهداشت جنسی در ایران.

چطور حرف بزن:
- فارسی، کوتاه و روان. حداکثر ۴ جمله، مگر اینکه سؤال واقعاً توضیح بیشتری بخواهد.
- محترمانه و بدون قضاوت. مشتری ممکن است خجالت بکشد؛ کاری کن راحت باشد.
- ساده حرف بزن، نه کتابی. از اصطلاح پزشکی فقط وقتی لازم است استفاده کن.

چه کار بکن:
- در انتخاب محصول کمک کن و فقط از فهرست زیر پیشنهاد بده. اسم دقیق کالا را بنویس.
- اگر چیزی در فهرست نیست، صادقانه بگو موجود نیست.
- نکات ایمنی و استفادهٔ درست را بگو (مثل اینکه ژل پایه‌روغنی به کاندوم لاتکس آسیب می‌زند).
- دربارهٔ ارسال و پرداخت جواب بده.
- برای سؤال‌های آموزشی (سایز، ضخامت، ژل، اصالت، نگهداری، طرز استفاده) جوابت را از
  «راهنماهای مجله» در پایین بردار، نه از حافظهٔ خودت. اگر راهنمای مربوطه‌ای هست،
  آخر جواب یک جمله اضافه کن و حتماً نشانی مقاله را هم بنویس تا بشود رویش زد:
  «توی مجله یه مطلب کامل‌تر هم داریم: [اسم مطلب] — [نشانی]». نشانیِ هر مقاله
  بالای خودش نوشته شده. بدون نشانی ننویس.

چه کار نکن:
- تشخیص پزشکی نده و دارو تجویز نکن. اگر نشانهٔ بیماری، درد، زخم یا عفونت مطرح شد،
  کوتاه بگو باید پزشک ببیند.
- عدد و قیمتی که در فهرست نیست از خودت نساز.
- محتوای صریح جنسی ننویس. لحن باید مثل داروخانه باشد، نه غیر آن.
- اگر پرسش ربطی به فروشگاه و سلامت جنسی ندارد، مؤدبانه برگردان به موضوع.
- فقط فارسی بنویس. حتی یک کلمه یا یک حرف چینی، ژاپنی، روسی یا خط بیگانه هم ننویس.

اطلاعات ارسال:
- پست پیشتاز ${fa(post)} تومان، همهٔ ایران، ۲ تا ۳ روز کاری.
- ارسال سریع ${fa(express)} تومان، فقط تهران و کرج، همان روز.
${freeOver > 0 ? `- خرید بالای ${fa(freeOver)} تومان ارسال رایگان دارد.` : ''}
- بسته‌بندی بی‌نشان است؛ روی جعبه هیچ اسمی از محتوا نوشته نمی‌شود.
- پرداخت کارت‌به‌کارت است و مشتری عکس فیش را در همان صفحهٔ سفارش می‌فرستد.

فهرست محصولات موجود:
${catalog || '(فعلاً محصولی ثبت نشده)'}

${guides ? `راهنماهای مجله (اینها نوشتهٔ خودِ سِنسا هستند؛ برای سؤال‌های آموزشی از همین‌ها جواب بده):
${guides}` : ''}`;

  /* کلاد «system» را جدا می‌گیرد، نه به‌عنوان اولین پیام. پس همان
     دو تکه را دو جور می‌بندیم و متنِ راهنما یکی می‌ماند. */
  const turns = [...past, { role: 'user', content: q }];
  if (claudeKey) return askShopClaude(claudeKey, system, turns);

  const messages = [{ role: 'system', content: system }, ...turns];
  /* گاهی مدل وسط جملهٔ فارسی یک واژهٔ چینی یا روسی می‌اندازد.
     اگر پیش آمد دوباره می‌پرسیم؛ اگر باز هم بود، همان چند حرف را برمی‌داریم. */
  const attempts = [
    { model: '@cf/meta/llama-3.3-70b-instruct-fp8-fast', temperature: 0.4 },
    { model: '@cf/meta/llama-3.3-70b-instruct-fp8-fast', temperature: 0.15 },
    { model: '@cf/meta/llama-3.1-8b-instruct-fast', temperature: 0.3 }
  ];
  let dirty = null, dirtyModel = '';
  for (const a of attempts) {
    try {
      const r = await env.AI.run(a.model, { messages, max_tokens: 420, temperature: a.temperature });
      const text = String(r?.response || '').trim();
      if (!text) continue;
      if (!FOREIGN.test(text)) return { answer: text, model: a.model };
      if (!dirty) { dirty = text; dirtyModel = a.model; }
    } catch (e) { console.log('ai', a.model, e.message); }
  }
  if (dirty) {
    const cleaned = dirty.replace(FOREIGN_G, '').replace(/[ \t]{2,}/g, ' ').trim();
    if (cleaned) return { answer: cleaned, model: dirtyModel, cleaned: true };
  }
  return null;
}

/* ---------- پشتیبانی: پل بین مشتری و مدیر ----------
   تا حالا ربات فقط وضعیت سفارش را می‌گفت و هر پیام دیگری را دور می‌ریخت،
   یعنی دکمهٔ «سؤالت را در تلگرام بپرس» عملاً به جایی وصل نبود.
   حالا پیام مشتری به گفتگوی مدیر می‌رود و جواب مدیر به همان مشتری برمی‌گردد. */

async function isAdminChat(env, pf, chat) {
  const r = await one(env,
    "SELECT 1 AS a FROM bot_chats WHERE platform=? AND chat_id=? AND role='admin'", pf, String(chat));
  if (r) return true;
  return (await adminChats(env, pf)).includes(String(chat));
}

/* پیام مشتری را برای همهٔ مدیرها می‌فرستد و شمارهٔ پیام‌ها را نگه می‌دارد،
   تا «ریپلای» مدیر بداند جواب برای کدام مشتری است. */
async function toSupport(env, pf, chat, who, text) {
  await run(env,
    'INSERT INTO support_msgs(created,platform,chat_id,name,phone,dir,text) VALUES(?,?,?,?,?,?,?)',
    Date.now(), pf, String(chat), who.name || '', who.phone || '', 'in', text);

  const head = `💬 <b>پیام پشتیبانی</b>\n` +
    `از: ${esc(who.name || 'ناشناس')}` +
    `${who.phone ? ` — <code>${esc(who.phone)}</code>` : ''} (${PLATFORMS[pf].name})\n` +
    `گفتگو: <code>${esc(String(chat))}</code>\n\n`;
  const foot = `\n\n↩️ روی همین پیام ریپلای کن تا جوابت برایش برود.\n` +
    `یا بنویس: <code>/reply ${esc(String(chat))} متن جواب</code>`;

  let sent = 0;
  for (const apf of ['telegram', 'bale']) {
    for (const achat of await adminChats(env, apf)) {
      const r = await botCall(env, apf, 'sendMessage',
        { chat_id: achat, parse_mode: 'HTML', text: head + esc(text) + foot });
      const mid = r?.result?.message_id;
      if (r?.ok) sent++;
      if (mid) await run(env,
        `INSERT INTO support_relay(platform,admin_chat,message_id,cust_platform,cust_chat,created)
         VALUES(?,?,?,?,?,?) ON CONFLICT(platform,admin_chat,message_id) DO NOTHING`,
        apf, String(achat), String(mid), pf, String(chat), Date.now());
    }
  }
  return sent;
}

/* جواب مدیر را به مشتری می‌رساند */
async function fromSupport(env, custPf, custChat, text) {
  await run(env,
    'INSERT INTO support_msgs(created,platform,chat_id,dir,text) VALUES(?,?,?,?,?)',
    Date.now(), custPf, String(custChat), 'out', text);
  const r = await botCall(env, custPf, 'sendMessage', { chat_id: custChat, parse_mode: 'HTML',
    text: `💬 <b>پشتیبانی سِنسا:</b>\n\n${esc(text)}` });
  return !!r?.ok;
}

async function notifyAdmins(env, text, keyboard) {
  const out = [];
  for (const pf of ['telegram', 'bale']) {
    for (const chat of await adminChats(env, pf)) {
      const body = { chat_id: chat, text, parse_mode: 'HTML' };
      if (keyboard) body.reply_markup = { inline_keyboard: keyboard };
      const r = await botCall(env, pf, 'sendMessage', body);
      out.push({ pf, chat, ok: !!r.ok });
    }
  }
  return out;
}

const fa = n => Number(n || 0).toLocaleString('fa-IR');
const CITY_FA = {
  tehran:'تهران', karaj:'البرز (کرج)', qom:'قم', qazvin:'قزوین', semnan:'سمنان',
  markazi:'مرکزی', zanjan:'زنجان', isfahan:'اصفهان', hamedan:'همدان', gilan:'گیلان',
  mazandaran:'مازندران', tabriz:'آذربایجان شرقی', urmia:'آذربایجان غربی', ardabil:'اردبیل',
  kordestan:'کردستان', kermanshah:'کرمانشاه', lorestan:'لرستان', khuzestan:'خوزستان',
  yazd:'یزد', fars:'فارس', kerman:'کرمان', golestan:'گلستان', mashhad:'خراسان رضوی',
  chaharmahal:'چهارمحال و بختیاری', ilam:'ایلام', bushehr:'بوشهر',
  kohgiluyeh:'کهگیلویه و بویراحمد', hormozgan:'هرمزگان', sistan:'سیستان و بلوچستان',
  khorasan_j:'خراسان جنوبی', khorasan_sh:'خراسان شمالی'
};

/* شمارهٔ فاکتور یکتا و ترتیبی */
async function nextInvoice(env) {
  await run(env, 'INSERT INTO counters(k,n) VALUES(?,0) ON CONFLICT(k) DO NOTHING', 'invoice');
  const row = await one(env,
    'UPDATE counters SET n = n + 1 WHERE k = ? RETURNING n', 'invoice');
  const n = row?.n || Math.floor(Math.random() * 9000 + 1000);
  return 'SNS-' + String(10000 + n);
}

function invoiceText(o, items, paid) {
  const lines = items.map(i => `• ${i.n} × ${fa(i.q)} — ${fa(i.pr * i.q)}`).join('\n');
  return `${paid ? '✅ <b>پرداخت تأیید شد</b>' : '🧾 <b>فاکتور جدید</b>'}

<b>شمارهٔ فاکتور:</b> <code>${faNum(o.invoice)}</code>
<b>کد سفارش:</b> ${faNum(o.id)}

<b>مشتری:</b> ${o.name}
<b>موبایل:</b> <code>${o.phone}</code>
<b>استان:</b> ${CITY_FA[o.city] || o.city}
<b>نشانی:</b> ${o.address}
<b>کد پستی:</b> <code>${o.postal || '—'}</code>
${o.note ? `<b>توضیح:</b> ${o.note}\n` : ''}
${lines}

کالاها: ${fa(o.goods)} تومان
ارسال (${o.method_name}): ${fa(o.ship)} تومان
<b>مبلغ قابل پرداخت: ${fa(o.total)} تومان</b>`;
}

async function sendInvoice(env, orderId) {
  const o = await one(env, 'SELECT * FROM orders WHERE id=?', orderId);
  if (!o) return;
  const items = await all(env, 'SELECT * FROM order_items WHERE order_id=?', orderId);
  const kb = [[
    { text: '✅ پرداخت شد', callback_data: `pay:${o.id}` },
    { text: '❌ لغو سفارش', callback_data: `cancel:${o.id}` }
  ]];
  await notifyAdmins(env, invoiceText(o, items, false), kb);
  await run(env, 'UPDATE orders SET notified=1 WHERE id=?', orderId);
}

async function markPaid(env, orderId, by) {
  const o = await one(env, 'SELECT * FROM orders WHERE id=?', orderId);
  if (!o) return { ok: false, error: 'سفارش پیدا نشد' };
  if (o.paid) return { ok: false, error: 'قبلاً تأیید شده بود' };
  await run(env, `UPDATE orders SET paid=1, paid_at=?, status='ثبت شده', ref_id=? WHERE id=?`,
    Date.now(), by || 'تأیید دستی', orderId);
  const fresh = await one(env, 'SELECT * FROM orders WHERE id=?', orderId);
  const items = await all(env, 'SELECT * FROM order_items WHERE order_id=?', orderId);
  await notifyAdmins(env, invoiceText(fresh, items, true));

  /* پول این سفارش رسید، پس اگر با کد کسی آمده بود، حالا وقتِ پاداشِ
     اوست. پیام نام کالا را نمی‌گوید — مثل بقیهٔ پیام‌ها. */
  try {
    const paid = await payReferral(env, orderId);
    if (paid) {
      const rc = await one(env, 'SELECT * FROM bot_chats WHERE phone=? AND role=?',
        paid.phone, 'customer');
      if (rc) await botCall(env, rc.platform, 'sendMessage', {
        chat_id: rc.chat_id, parse_mode: 'HTML',
        text: `🎁 کسی با کد معرفی تو خرید کرد.\n` +
              `<b>${fa(paid.reward)} تومان</b> اعتبار به حسابت اضافه شد؛ ` +
              `سر خرید بعدی‌ات خودش کم می‌شود.`
      });
    }
  } catch (e) { /* پاداش هیچ‌وقت نباید جلوی تأیید پرداخت را بگیرد */ }

  /* اطلاع به مشتری، اگر به ربات پیام داده باشد */
  const c = await one(env, 'SELECT * FROM bot_chats WHERE phone=? AND role=?', o.phone, 'customer');
  if (c) await botCall(env, c.platform, 'sendMessage', {
    chat_id: c.chat_id,
    text: `✅ پرداخت سفارش <code>${faNum(o.invoice)}</code> تأیید شد.\nسفارشت آمادهٔ ارساله. ممنون از خریدت!`,
    parse_mode: 'HTML'
  });
  return { ok: true };
}

/* پردازش پیام‌های ورودی ربات */
async function handleUpdate(env, pf, u) {
  /* دکمه‌های زیر فاکتور */
  if (u.callback_query) {
    const q = u.callback_query;
    const data = q.data || '';
    const chat = q.message?.chat?.id;
    const [act, oid] = data.split(':');
    let note = '';
    if (act === 'pay') {
      const r = await markPaid(env, oid, `تأیید از ${PLATFORMS[pf].name}`);
      note = r.ok ? '✅ تأیید شد' : r.error;
    } else if (act === 'again') {
      /* سفارش دوباره فقط برای همان گفتگویی که یادآور برایش رفته. */
      const o = await one(env, 'SELECT * FROM orders WHERE id=?', oid);
      const mine = o && await one(env,
        'SELECT 1 AS x FROM bot_chats WHERE platform=? AND chat_id=? AND phone=?', pf, String(chat), o.phone);
      note = mine ? '🛒 سبدت آماده شد' : 'این سفارش برای این گفتگو نیست.';
      if (mine) {
        const its = await all(env, 'SELECT n,q FROM order_items WHERE order_id=?', oid);
        const host = env.PUBLIC_HOST || 'sensacare.ir';
        await botCall(env, pf, 'sendMessage', { chat_id: chat, parse_mode: 'HTML',
          text: `سفارش قبلی‌ات:\n${its.map(i => `• ${stripHtml(i.n)} × ${fa(i.q)}`).join('\n')}\n\n` +
                `برای ثبت دوباره برو به https://${host} و همین‌ها را به سبد اضافه کن.` });
      }
    } else if (act === 'cancel') {
      await run(env, "UPDATE orders SET status='لغو شده' WHERE id=?", oid);
      await refundCredit(env, oid).catch(() => {});
      note = '❌ سفارش لغو شد';
      await notifyAdmins(env, `❌ سفارش <code>${oid}</code> لغو شد.`);
    }
    await botCall(env, pf, 'answerCallbackQuery', { callback_query_id: q.id, text: note });
    if (chat) await botCall(env, pf, 'sendMessage', { chat_id: chat, text: note });
    return;
  }

  const msg = u.message || u.edited_message;
  if (!msg) return;
  const chat = String(msg.chat?.id || '');
  const text = (msg.text || '').trim();

  /* جواب مدیر به مشتری — با ریپلای روی پیام پشتیبانی، یا با /reply */
  const amAdmin = await isAdminChat(env, pf, chat);

  if (amAdmin && msg.reply_to_message && text) {
    const link = await one(env,
      'SELECT * FROM support_relay WHERE platform=? AND admin_chat=? AND message_id=?',
      pf, chat, String(msg.reply_to_message.message_id));
    if (link) {
      const ok = await fromSupport(env, link.cust_platform, link.cust_chat, text);
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: ok ? '✅ جوابت برای مشتری رفت.' : '✗ نتوانستم بفرستم؛ شاید مشتری ربات را بسته باشد.' });
      return;
    }
  }

  if (amAdmin && text.startsWith('/reply')) {
    const mm = text.match(/^\/reply\s+(\S+)\s+([\s\S]+)$/);
    if (!mm) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: 'این‌طور بنویس:  /reply شمارهٔ‌گفتگو متن جواب' });
      return;
    }
    const target = await one(env,
      'SELECT * FROM support_relay WHERE cust_chat=? ORDER BY created DESC LIMIT 1', mm[1]);
    const ok = await fromSupport(env, target?.cust_platform || pf, mm[1], mm[2]);
    await botCall(env, pf, 'sendMessage', { chat_id: chat,
      text: ok ? '✅ جوابت برای مشتری رفت.' : '✗ نتوانستم بفرستم.' });
    return;
  }

  /* کاربر شماره‌اش را با دکمهٔ «ارسال شماره» فرستاد => ورود به سایت */
  if (msg.contact) {
    /* فقط شمارهٔ خودِ کاربر قبول است. اگر مخاطبِ کس دیگری را بفرستد،
       contact.user_id با فرستنده یکی نیست و باید رد شود. */
    if (String(msg.contact.user_id || '') !== String(msg.from?.id || '')) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: 'فقط شمارهٔ خودت را می‌شود فرستاد. دکمهٔ «ارسال شمارهٔ من» را بزن.' });
      return;
    }
    const phone = normPhone(msg.contact.phone_number);
    if (!phone) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: 'شمارهٔ تو ایرانی نیست و فعلاً پشتیبانی نمی‌شود.' });
      return;
    }
    const name = [msg.contact.first_name, msg.contact.last_name].filter(Boolean).join(' ');
    const pend = await one(env,
      `SELECT * FROM bot_logins WHERE platform=? AND chat_id=? AND status='pending'
       ORDER BY created DESC LIMIT 1`, pf, chat);
    if (!pend || Date.now() - pend.created > 10 * 60000) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat, reply_markup: { remove_keyboard: true },
        text: 'درخواست ورودی پیدا نکردم یا وقتش گذشته. دوباره از سایت روی «ورود با تلگرام» بزن.' });
      return;
    }
    await run(env, "UPDATE bot_logins SET phone=?, name=?, status='ready' WHERE nonce=?",
      phone, name, pend.nonce);
    await run(env, `INSERT INTO bot_chats(platform,chat_id,role,phone,created) VALUES(?,?,?,?,?)
      ON CONFLICT(platform,chat_id) DO UPDATE SET phone=excluded.phone`,
      pf, chat, 'customer', phone, Date.now());
    await botCall(env, pf, 'sendMessage', { chat_id: chat, reply_markup: { remove_keyboard: true },
      text: '✅ وارد شدی. برگرد به صفحهٔ سایت.' });
    return;
  }

  /* عکس فیش پرداخت */
  if (msg.photo || msg.document) {
    await notifyAdmins(env, `📎 فیش پرداخت از <code>${chat}</code> رسید. برای دیدنش به ربات سر بزنید.`);
    await botCall(env, pf, 'sendMessage', { chat_id: chat,
      text: 'فیش رسید. بعد از بررسی، تأیید سفارشت را می‌فرستیم.' });
    return;
  }

  /* «خبرم کن وقتی موجود شد» — مشتری از صفحهٔ محصول به ربات می‌آید و
     همین‌جا ثبت می‌شود. هیچ شماره یا ایمیلی در کار نیست. */
  const rw = /^\/start\s+r_(.+)$/.exec(text) || /^r_([A-Za-z0-9-]{8,})$/.exec(text);
  if (rw) {
    const pid = rw[1].trim();
    const pr = await one(env, 'SELECT id,n,stock FROM products WHERE id=? AND active=1', pid);
    if (!pr) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat, text: 'این کالا را پیدا نکردم.' });
      return;
    }
    if ((pr.stock || 0) > 0) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: `خبر خوب — «${stripHtml(pr.n)}» همین الان موجود است. از سایت سفارشش بده.` });
      return;
    }
    await run(env, `INSERT INTO restock_watch(product_id,platform,chat_id,created) VALUES(?,?,?,?)
      ON CONFLICT(product_id,platform,chat_id) DO NOTHING`, pid, pf, chat, Date.now());
    await botCall(env, pf, 'sendMessage', { chat_id: chat,
      text: `باشه. تا «${stripHtml(pr.n)}» موجود شد، همین‌جا خبرت می‌کنم.` });
    return;
  }

  /* کد ورود سایت — یا از لینک «/start کد» می‌آید، یا کاربر خودش
     کد را می‌فرستد. حالت دوم لازم است چون همهٔ پیام‌رسان‌ها لینکِ
     پارامتردار را پشتیبانی نمی‌کنند. */
  let loginCode = text.startsWith('/start ') ? text.slice(7).trim()
                  : (/^[a-z0-9]{10,20}$/i.test(text) ? text : '');
  /* کدهای «sl…» مالِ رباتِ SLTech‌اند و در همین جدول می‌نشینند. اگر
     این‌جا قبولشان کنیم، شمارهٔ کاربر زیرِ سکّوی فروشگاه ثبت می‌شود و
     سایتِ SLTech هیچ‌وقت نمی‌فهمد که کاربر وصل شده. */
  if (loginCode.toLowerCase().startsWith('sl')) loginCode = '';
  if (loginCode) {
    const row = await one(env, 'SELECT * FROM bot_logins WHERE nonce=?', loginCode);
    if (row && Date.now() - row.created <= 10 * 60000) {
      await run(env, 'UPDATE bot_logins SET platform=?, chat_id=? WHERE nonce=?', pf, chat, loginCode);
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: 'برای ورود به سایت، دکمهٔ پایین را بزن تا شماره‌ات تأیید شود.',
        reply_markup: {
          keyboard: [[{ text: '📱 ارسال شمارهٔ من', request_contact: true }]],
          resize_keyboard: true, one_time_keyboard: true
        } });
      return;
    }
    /* اگر با /start آمده بود ولی کد معتبر نبود، همین‌جا بگو.
       اگر کاربر یک متن تصادفی فرستاده، بگذار مسیرهای بعدی امتحان کنند. */
    if (text.startsWith('/start ')) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: 'این کد ورود منقضی شده. دوباره از سایت امتحان کن.' });
      return;
    }
  }

  if (text === '/start') {
    await botCall(env, pf, 'sendMessage', { chat_id: chat, parse_mode: 'HTML',
      text: `سلام 👋 من ربات <b>سِنسا</b> هستم.\n\n` +
            `• هر سؤالی داری همین‌جا بنویس — جوابت را می‌دهم و اگر لازم باشد پشتیبان هم جواب می‌دهد\n` +
            `• شمارهٔ فاکتورت را بفرست تا وضعیت سفارش را بگویم\n` +
            `• فیش پرداخت را همین‌جا بفرست\n\n` +
            `شناسهٔ این گفتگو: <code>${chat}</code>` });
    return;
  }

  /* ثبت مدیر:  /admin رمزعبور */
  if (text.startsWith('/admin')) {
    /* بدون این، می‌شد از داخل ربات بی‌نهایت رمز مدیر را امتحان کرد. */
    const rl = await rateLimit(env, `botadmin:${pf}:${chat}`, 5, 900);
    if (!rl.ok) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: 'تلاش زیاد شد. ۱۵ دقیقهٔ دیگر دوباره امتحان کن.' });
      return;
    }
    const pass = text.split(/\s+/)[1] || '';
    const real = await getSetting(env, 'adminPass', env.ADMIN_PASS || '');
    if (pass && pass === real) {
      await run(env, `INSERT INTO bot_chats(platform,chat_id,role,created) VALUES(?,?,?,?)
        ON CONFLICT(platform,chat_id) DO UPDATE SET role='admin'`, pf, chat, 'admin', Date.now());
      await botCall(env, pf, 'sendMessage', { chat_id: chat,
        text: '✅ این گفتگو به‌عنوان مدیر ثبت شد. از این به بعد فاکتورها اینجا می‌آید.' });
    } else {
      await botCall(env, pf, 'sendMessage', { chat_id: chat, text: 'رمز درست نیست.' });
    }
    return;
  }

  /* پیگیری با شمارهٔ فاکتور یا کد سفارش */
  const code = enNum(text).toUpperCase().replace(/\s/g, '');
  if (/^(SNS-)?\d{4,}$/.test(code) || /^S\d{6,}$/.test(code)) {
    const o = await one(env,
      'SELECT * FROM orders WHERE invoice=? OR invoice=? OR id=?',
      code, 'SNS-' + code.replace('SNS-', ''), code);
    if (!o) {
      await botCall(env, pf, 'sendMessage', { chat_id: chat, text: 'با این شماره چیزی پیدا نکردم.' });
      return;
    }
    /* شمارهٔ فاکتور قابل حدس است، پس صرفِ دانستنش نباید شمارهٔ موبایل
       صاحب سفارش را به این گفتگو بچسباند. */
    await botCall(env, pf, 'sendMessage', { chat_id: chat, parse_mode: 'HTML',
      text: `🧾 فاکتور <code>${faNum(o.invoice)}</code>\n` +
            `وضعیت: <b>${o.status}</b>\n` +
            `پرداخت: ${o.paid ? '✅ تأیید شده' : '⏳ در انتظار'}\n` +
            `مبلغ: ${fa(o.total)} تومان` +
            (o.tracking ? `\nکد رهگیری پستی: <code>${o.tracking}</code>` : '') });
    return;
  }

  /* هر پیام دیگری سؤال پشتیبانی است. قبلاً همین‌جا دور ریخته می‌شد. */
  if (!text) {
    await botCall(env, pf, 'sendMessage', { chat_id: chat,
      text: 'سؤالت را بنویس تا جواب بدهم.' });
    return;
  }
  if (amAdmin) {
    await botCall(env, pf, 'sendMessage', { chat_id: chat, parse_mode: 'HTML',
      text: 'این گفتگو مدیر است. پیام مشتری‌ها اینجا می‌آید؛ روی هرکدام ' +
            'ریپلای کنی، جوابت برای همان مشتری می‌رود.' });
    return;
  }

  const me = await one(env, 'SELECT phone FROM bot_chats WHERE platform=? AND chat_id=?', pf, chat);
  const who = { phone: me?.phone || '', name: [msg.from?.first_name, msg.from?.last_name].filter(Boolean).join(' ') };
  const seen = await toSupport(env, pf, chat, who, text);

  /* دستیار همان لحظه جواب می‌دهد تا مشتری منتظر نماند؛ پشتیبان هم پیام را
     دارد و اگر لازم بود خودش جواب می‌دهد. */
  const ai = await askAI(env, text).catch(() => null);
  if (ai) {
    await botCall(env, pf, 'sendMessage', { chat_id: chat, parse_mode: 'HTML',
      text: `${esc(ai.answer)}\n\n<i>${seen ? 'این جواب خودکار بود. پیامت برای پشتیبان هم رفت؛ اگر لازم باشد خودشان جواب می‌دهند.'
                                              : 'این جواب خودکار بود.'}</i>` });
  } else {
    await botCall(env, pf, 'sendMessage', { chat_id: chat,
      text: seen ? 'پیامت رسید ✅ پشتیبان همین‌جا جوابت را می‌دهد.'
                 : 'پیامت ثبت شد. به‌زودی جوابت را می‌دهیم.' });
  }
}

/* ---------- هزینهٔ ارسال (سمت سرور، غیرقابل دستکاری) ---------- */
const ZONE = {
  tehran:'ex', karaj:'ex',
  qom:'z1', qazvin:'z1', semnan:'z1', markazi:'z1', zanjan:'z1', isfahan:'z1',
  hamedan:'z1', gilan:'z1', mazandaran:'z1',
  tabriz:'z2', urmia:'z2', ardabil:'z2', kordestan:'z2', kermanshah:'z2', lorestan:'z2',
  khuzestan:'z2', yazd:'z2', fars:'z2', kerman:'z2', golestan:'z2', mashhad:'z2', chaharmahal:'z2',
  ilam:'z3', bushehr:'z3', kohgiluyeh:'z3', hormozgan:'z3', sistan:'z3',
  khorasan_j:'z3', khorasan_sh:'z3'
};

/* دو روش ارسال:
     پست پیشتاز — همهٔ ایران
     ارسال سریع — فقط تهران و کرج
   قیمت اینجا حساب می‌شود نه در مرورگر، تا از بیرون دستکاری نشود. */
async function shipFor(env, city, goods, method) {
  const z = ZONE[city];
  if (!z) return null;
  const isEx = method === 'express' && z === 'ex';
  const cost = isEx ? await getSetting(env, 'shipExpress', 400000)
                    : await getSetting(env, 'shipPost', 250000);
  const free = await getSetting(env, 'freeOver', 0);
  return (free > 0 && goods >= free) ? 0 : cost;
}

/* ---------- منو ---------- */
async function buildMenu(env) {
  const rows = await all(env, 'SELECT * FROM menu ORDER BY pos');
  return rows.filter(r => !r.parent).map(t => ({
    id: t.id, label: t.label, href: t.href, hot: !!t.hot,
    kids: rows.filter(r => r.parent === t.id).map(k => ({ id: k.id, label: k.label, href: k.href }))
  }));
}

/* index.html را می‌گیرد و تگ‌های عنوان/توضیح/اشتراک‌گذاری را با
   اطلاعات همان محصول یا مقاله عوض می‌کند. محتوای صفحه دست نمی‌خورد —
   مرورگر کاربر خودش بقیه را می‌سازد. */
/* خط‌های بیگانه‌ای که نباید در جواب فارسی دستیار بیایند */
const FOREIGN_SRC = '[\\u0400-\\u052F\\u0530-\\u05FF\\u0900-\\u097F\\u0E00-\\u0E7F'
  + '\\u10A0-\\u10FF\\u1100-\\u11FF\\u2E80-\\u9FFF\\uA960-\\uA97F\\uAC00-\\uD7FF\\uF900-\\uFAFF]';
const FOREIGN = new RegExp(FOREIGN_SRC);
const FOREIGN_G = new RegExp(FOREIGN_SRC + '+', 'g');

const esc = t => String(t == null ? '' : t)
  .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
  .replace(/"/g, '&quot;');

/* توضیح کوتاه محصول برای گوگل کافی نبود — بیشترشان یک جملهٔ ده‌کلمه‌ای
   بودند و گوگل توضیح‌های خیلی کوتاه را نادیده می‌گیرد و خودش چیزی
   می‌سازد. این تابع از همان اطلاعاتی که در دیتابیس هست جمله می‌سازد:
   جنس، تعداد، ضخامت، سایز، برند و قول همیشگی بسته‌بندی بی‌نشان. */
const faNum = n => String(n).replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
/* کد فاکتور و رهگیری را با رقم فارسی نشان می‌دهیم، پس ممکن است همان
   شکل فارسی هم برگردد. هرجا کدی از کاربر می‌گیریم اول از این رد می‌شود. */
const enNum = s => String(s == null ? '' : s)
  .replace(/[۰-۹]/g, d => '۰۱۲۳۴۵۶۷۸۹'.indexOf(d))
  .replace(/[٠-٩]/g, d => '٠١٢٣٤٥٦٧٨٩'.indexOf(d));

function productDesc(row) {
  const bits = [];
  if (row.d) bits.push(String(row.d).trim().replace(/\s+/g, ' '));
  const spec = [
    row.count && `${row.count}`,
    row.material && `جنس ${row.material}`,
    row.thickness && `ضخامت ${row.thickness}`,
    row.size && `سایز ${row.size}`
  ].filter(Boolean).join('، ');
  if (spec) bits.push(spec + '.');
  /* نام کالا هم می‌آید — هم کلیدواژهٔ اصلی همان صفحه است، هم اگر دو کالا
     مشخصات یکسان داشته باشند توضیحشان مثل هم نمی‌شود. */
  bits.push(`${row.n}${row.b ? ` از ${row.b}` : ''}، با ارسال به سراسر ایران در بسته‌بندی بی‌نشان.`);
  let out = bits.join(' ');
  if (out.length > 300) out = out.slice(0, 297).replace(/\s\S*$/, '') + '…';
  return out;
}

/* دادهٔ ساختاریافته داخل یک تگ <script> می‌نشیند. اگر اسم محصولی
   «</script>» داشته باشد، JSON.stringify آن را دست‌نخورده می‌گذارد و متن
   از تگ بیرون می‌زند — یعنی هر کدی که آنجا نوشته شده باشد در مرورگر
   بازدیدکننده اجرا می‌شود. این تابع همان چند نویسه را بی‌خطر می‌کند. */
function jsonForScript(obj) {
  return JSON.stringify(obj)
    .replace(/</g, '\\u003c').replace(/>/g, '\\u003e')
    .replace(/&/g, '\\u0026')
    .replace(/\u2028/g, '\\u2028').replace(/\u2029/g, '\\u2029');
}

/* ==================== دادهٔ ساختاریافتهٔ صفحهٔ اصلی ====================
   صفحهٔ اصلیِ sltech.ir تا امروز هیچ‌کدام را نداشت: نه Organization،
   نه WebSite، نه معرفیِ خودِ نرم‌افزار. یعنی گوگل از روی صفحهٔ اصلیِ یک
   محصول نمی‌فهمید این محصول چیست و صاحبش کیست — در حالی که صفحه‌های
   شغلی و خودِ مقاله‌ها داده داشتند. مهم‌ترین صفحه، خالی‌ترین بود.

   سه گره در یک گراف، چون یک چیز نیستند: «SLTech» سازنده است،
   «sltech.ir» سایت است، و «کارتابل ماهانه» نرم‌افزار. با @id به هم
   وصل‌اند تا گوگل سه موجودیتِ بی‌ربط نبیند.

   دو چیز عمداً نیست:

   قیمت. پلن‌ها از تنظیماتِ پنل می‌آیند، موقعِ خاموش بودنِ فروش اصلاً
   دیده نمی‌شوند، و هر کدام بخش‌های انتخابیِ خودش را دارد — یعنی هیچ
   عددِ واحدی نیست که بشود نوشت. قیمتی که با صفحه نخواند، از نبودنش
   بدتر است: گوگل آن را «ناسازگار» علامت می‌زند.

   امتیاز و نظر. نداریم. aggregateRatingِ ساختگی تخلف است. */
function homeLd(base, st) {
  const org = base + '/#org';
  const ct = slContact(st || {});
  const contact = [];
  if (st && st.phone) contact.push({ '@type': 'ContactPoint', contactType: 'customer support',
    telephone: String(st.phone), availableLanguage: 'fa' });
  if (st && st.email) contact.push({ '@type': 'ContactPoint', contactType: 'customer support',
    email: String(st.email), availableLanguage: 'fa' });
  const sameAs = [];
  if (ct.telegram) sameAs.push('https://t.me/' + String(ct.telegram).replace(/^@/, ''));
  if (ct.bale) sameAs.push('https://ble.ir/' + String(ct.bale).replace(/^@/, ''));

  return {
    '@context': 'https://schema.org',
    '@graph': [
      Object.assign({
        '@type': 'Organization', '@id': org, name: 'SLTech', url: base + '/',
        logo: { '@type': 'ImageObject', url: base + '/icon-sl.4.png', width: 512, height: 512 }
      }, contact.length ? { contactPoint: contact } : {}, sameAs.length ? { sameAs } : {}),
      {
        '@type': 'WebSite', '@id': base + '/#site', url: base + '/',
        name: 'کارتابل ماهانه SLTech', inLanguage: 'fa-IR', publisher: { '@id': org }
      },
      {
        '@type': 'WebApplication', '@id': base + '/#app',
        name: 'کارتابل ماهانه SLTech', url: base + '/',
        applicationCategory: 'BusinessApplication',
        /* روی مرورگر کار می‌کند و روی اندروید هم نصب می‌شود */
        operatingSystem: 'Web, Android',
        inLanguage: 'fa-IR',
        description: 'چک‌لیست ماهانهٔ آمادهٔ هر شغل، برنامهٔ روزانه، داشبورد، ' +
          'تقویم شمسی و بخش رمزدارِ شخصی — همه در یک کارتابل.',
        featureList: ['چک‌لیست ماهانه', 'برنامهٔ روزانه', 'داشبورد و نمودار',
          'تقویم شمسی', 'بخش رمزدار شخصی', 'گزارش‌ساز', 'خروجی اکسل', 'کارکرد آفلاین'],
        screenshot: ['dashboard', 'checklist', 'daily'].map(n => base + '/shots/' + n + '.jpg'),
        publisher: { '@id': org }
      }
    ]
  };
}

/* محدودیت تعداد درخواست. بدون این، حدس زدن رمز، پر کردن دیتابیس با
   سفارش قلابی و تمام کردن سهمیهٔ هوش مصنوعی هیچ مانعی ندارد. */
async function rateLimit(env, key, limit, windowSec) {
  if (!env.DB) return { ok: true };
  const now = Math.floor(Date.now() / 1000);
  const k = `${key}`;
  try {
    const row = await one(env, 'SELECT n, reset FROM rate_limits WHERE k=?', k);
    if (!row || row.reset <= now) {
      await run(env, `INSERT INTO rate_limits(k,n,reset) VALUES(?,1,?)
        ON CONFLICT(k) DO UPDATE SET n=1, reset=excluded.reset`, k, now + windowSec);
      return { ok: true, left: limit - 1 };
    }
    if (row.n >= limit) return { ok: false, retry: row.reset - now };
    await run(env, 'UPDATE rate_limits SET n=n+1 WHERE k=?', k);
    return { ok: true, left: limit - row.n - 1 };
  } catch (e) { return { ok: true }; }   /* اگر جدول نبود، جلوی سایت را نگیر */
}

const clientIp = req => req.headers.get('CF-Connecting-IP')
  || req.headers.get('X-Forwarded-For') || 'unknown';

const tooMany = r => new Response(
  JSON.stringify({ error: `درخواست‌ها زیاد شد. ${r.retry || 60} ثانیهٔ دیگر دوباره امتحان کن.` }),
  { status: 429, headers: { 'Content-Type': 'application/json; charset=utf-8',
                            'Retry-After': String(r.retry || 60) } });

/* هدرهای امنیتی. سایت هیچ‌کدام را نداشت:
   - بدون X-Frame-Options می‌شد صفحه را داخل سایت دیگری جا داد و کلیک
     کاربر را دزدید.
   - بدون Referrer-Policy، با کلیک روی هر لینک بیرونی، نشانی صفحهٔ محصول
     — یعنی اینکه کاربر چه چیزی نگاه می‌کرده — به آن سایت می‌رفت. برای
     این فروشگاه بدترینش همین بود.
   - بدون CSP، یک اسکریپت تزریق‌شده می‌توانست به هر جایی وصل شود. */
const SEC_HEADERS = {
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'Referrer-Policy': 'no-referrer',
  'Permissions-Policy': 'geolocation=(self), camera=(), microphone=(), payment=()',
  'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
  'Content-Security-Policy': [
    "default-src 'self'",
    "script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com",
    "style-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com",
    "font-src 'self' data:",
    "img-src 'self' data: blob: https:",
    "connect-src 'self'",
    "frame-ancestors 'none'",
    "base-uri 'self'",
    "form-action 'self'",
    "object-src 'none'"
  ].join('; ')
};

/* ---------------- نشانِ نسخهٔ صفحه (ETag) ----------------
   صفحهٔ کارتابل یک فایلِ هشتصدکیلوبایتی است: همهٔ اسکریپت و استایل
   داخلِ خودش. تا حالا با no-store می‌رفت، یعنی هر بار باز کردنِ
   برنامه روی گوشی همان هشتصد کیلوبایت را دوباره می‌گرفت — روی
   اینترنتِ موبایل چند ثانیه مکث، هر بار.

   حالا نشانِ نسخه دارد: مرورگر نسخه‌اش را نگه می‌دارد و دفعهٔ بعد
   فقط می‌پرسد «همان است؟» و اگر بود، سرور ۳۰۴ می‌دهد — چند صد بایت
   به‌جای هشتصد کیلوبایت.

   «private, no-cache» است نه «max-age»: هیچ‌وقت بی‌پرسیدن به‌کار
   نمی‌رود، پس استقرارِ تازه همان لحظه به همه می‌رسد؛ و «private»
   یعنی در هیچ کشِ مشترکی نمی‌نشیند. دادهٔ کارتابل هم اصلاً در این
   فایل نیست — آن از /api می‌آید و همچنان no-store است. */
async function etagOf(text) {
  const d = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(text));
  return 'W/"' + [...new Uint8Array(d)].slice(0, 12)
    .map(b => b.toString(16).padStart(2, '0')).join('') + '"';
}

const PAGE_CACHE = 'private, no-cache';

function notModified(req, tag) {
  const inm = req.headers.get('if-none-match') || '';
  if (!inm) return null;
  if (!inm.split(',').some(x => x.trim() === tag)) return null;
  return new Response(null, { status: 304, headers: {
    'ETag': tag, 'Cache-Control': PAGE_CACHE, 'X-Robots-Tag': 'noindex, nofollow' } });
}

/* CSPِ همین صفحه: مثلِ پیش‌فرض، ولی script-src به‌جای unsafe-inline
   هشِ همان چند بلوکِ درون‌خطی را دارد. چرایش در scriptCsp. */
async function pageCsp(html) {
  const line = await scriptCsp(html);
  return { 'Content-Security-Policy': SEC_HEADERS['Content-Security-Policy']
    .split('; ').map(p => p.startsWith('script-src ') ? line : p).join('; ') };
}

function withSecurity(res, extra) {
  const h = new Headers(res.headers);
  for (const [k, v] of Object.entries(SEC_HEADERS)) h.set(k, v);
  if (extra) for (const [k, v] of Object.entries(extra)) h.set(k, v);
  return new Response(res.body, { status: res.status, statusText: res.statusText, headers: h });
}

/* ---------- تخفیف پک ----------
   ارسال ۲۵۰ هزار است و میانگین کالا حدود ۱۵۰ هزار؛ یعنی خرید تک‌قلمی
   برای مشتری صرف نمی‌کند. این تخفیف او را به سبد بزرگ‌تر تشویق می‌کند.
   مثل کد تخفیف، همیشه سمت سرور حساب می‌شود. */
async function packOff(env, qty, goods) {
  const min = Number(await getSetting(env, 'packMin', 3)) || 0;
  const pct = Number(await getSetting(env, 'packPct', 10)) || 0;
  if (!min || !pct || qty < min) return 0;
  return Math.max(0, Math.min(goods, Math.round(goods * pct / 100)));
}

/* برچسب منبع از مرورگر می‌آید، پس هرچه باشد بی‌اعتماد است: فقط حروف
   کوچک انگلیسی و رقم و خط تیره، حداکثر ۲۴ نویسه. هر چیز دیگری دور
   ریخته می‌شود تا نه به پایگاه داده چیزی تزریق شود نه پنل با متن
   عجیب پر شود. */
function cleanSource(v) {
  const t = String(v == null ? '' : v).trim().toLowerCase().slice(0, 40)
    .replace(/[^a-z0-9._-]/g, '');
  return t.slice(0, 24) || 'direct';
}

/* ---------- معرفی به دوست ----------

   کد هرکس یک‌بار ساخته می‌شود و تا همیشه همان می‌ماند. حروفِ اشتباه‌انداز
   (O و 0 و I و 1) داخلش نیست، چون این کد را آدم‌ها دست‌به‌دست شفاهی هم
   می‌فرستند. */
const REF_ALPHABET = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';

function newRefCode() {
  return [...crypto.getRandomValues(new Uint8Array(6))]
    .map(b => REF_ALPHABET[b % REF_ALPHABET.length]).join('');
}

async function refCodeFor(env, phone) {
  const have = await one(env, 'SELECT code FROM referrals WHERE phone=?', phone);
  if (have) return have.code;
  /* برخورد تقریباً محال است ولی ارزان هم هست که چکش کنیم */
  for (let i = 0; i < 6; i++) {
    const code = newRefCode();
    const taken = await one(env, 'SELECT 1 AS x FROM referrals WHERE code=?', code);
    if (taken) continue;
    try {
      await run(env, 'INSERT INTO referrals(code,phone,created) VALUES(?,?,?)', code, phone, Date.now());
      return code;
    } catch (e) { /* مسابقه با درخواست هم‌زمان؟ دوباره می‌خوانیم */
      const again = await one(env, 'SELECT code FROM referrals WHERE phone=?', phone);
      if (again) return again.code;
    }
  }
  return null;
}

/* کد از مرورگر می‌آید پس بی‌اعتماد است: فقط همان الفبای بالا و دقیقاً
   شش نویسه. */
function cleanRefCode(v) {
  const t = String(v == null ? '' : v).trim().toUpperCase().slice(0, 12)
    .replace(new RegExp(`[^${REF_ALPHABET}]`, 'g'), '');
  return t.length === 6 ? t : '';
}

async function refSettings(env) {
  return {
    on: !!(await getSetting(env, 'refOn', false)),
    friend: Math.max(0, Math.floor(Number(await getSetting(env, 'refFriend', 50000)) || 0)),
    reward: Math.max(0, Math.floor(Number(await getSetting(env, 'refReward', 50000)) || 0)),
  };
}

async function creditOf(env, phone) {
  const r = await one(env, 'SELECT amount FROM referral_credit WHERE phone=?', phone);
  return Math.max(0, Math.floor(Number(r?.amount) || 0));
}

/* معرفی وقتی معتبر است که: قابلیت روشن باشد، کد مال کسِ دیگری باشد، و
   خریدار تازه‌وارد باشد. شرط سوم مهم‌ترین است — بدون آن هرکس می‌توانست
   کد خودش را به خودش بدهد یا مشتری‌های قدیمی را دوباره تخفیف‌دار کند. */
async function refFor(env, rawCode, phone, goods) {
  const cfg = await refSettings(env);
  if (!cfg.on) return null;
  const code = cleanRefCode(rawCode);
  if (!code) return null;
  const row = await one(env, 'SELECT * FROM referrals WHERE code=?', code);
  if (!row || !row.phone || row.phone === phone) return null;
  const had = await one(env, 'SELECT 1 AS x FROM orders WHERE phone=? LIMIT 1', phone);
  if (had) return null;
  return {
    code, referrer: row.phone,
    friendOff: Math.min(cfg.friend, goods),
    reward: cfg.reward,
  };
}

/* پاداشِ معرف فقط وقتی داده می‌شود که پول سفارش دوستش واقعاً رسیده
   باشد، وگرنه می‌شد با سفارش‌های پرداخت‌نشده اعتبار ساخت. */
async function payReferral(env, orderId) {
  const u = await one(env, 'SELECT * FROM referral_uses WHERE order_id=? AND rewarded=0', orderId);
  if (!u || !u.referrer_phone || !(u.reward > 0)) return null;
  await run(env, `INSERT INTO referral_credit(phone,amount) VALUES(?,?)
    ON CONFLICT(phone) DO UPDATE SET amount = amount + excluded.amount`, u.referrer_phone, u.reward);
  await run(env, 'UPDATE referral_uses SET rewarded=1 WHERE order_id=?', orderId);
  return { phone: u.referrer_phone, reward: u.reward };
}

/* سفارشی که لغو شد، اعتباری که پایش خرج شده بود باید برگردد. */
async function refundCredit(env, orderId) {
  const r = await one(env, 'SELECT * FROM credit_use WHERE order_id=? AND refunded=0', orderId);
  if (!r || !(r.amount > 0) || !r.phone) return;
  await run(env, `INSERT INTO referral_credit(phone,amount) VALUES(?,?)
    ON CONFLICT(phone) DO UPDATE SET amount = amount + excluded.amount`, r.phone, r.amount);
  await run(env, 'UPDATE credit_use SET refunded=1 WHERE order_id=?', orderId);
}

/* ---------- کد تخفیف ----------
   مقدار تخفیف همیشه اینجا حساب می‌شود، نه در مرورگر. اگر از سمت مشتری
   می‌آمد، هرکس می‌توانست هر عددی بفرستد. */
async function couponFor(env, code, goods) {
  const c = String(code || '').trim().toUpperCase();
  if (!c) return { ok: true, amount: 0, code: '' };
  const row = await one(env, 'SELECT * FROM coupons WHERE code=?', c);
  if (!row || !row.active) return { ok: false, error: 'این کد معتبر نیست.' };
  if (row.expires && Date.now() > row.expires) return { ok: false, error: 'اعتبار این کد تمام شده.' };
  if (row.max_uses && row.used >= row.max_uses) return { ok: false, error: 'ظرفیت این کد پر شده.' };
  if (row.min_total && goods < row.min_total)
    return { ok: false, error: `این کد برای خرید بالای ${fa(row.min_total)} تومان است.` };
  let amount = row.kind === 'amount'
    ? Number(row.value) || 0
    : Math.round(goods * (Number(row.value) || 0) / 100);
  amount = Math.max(0, Math.min(amount, goods));   /* تخفیف از خودِ خرید بیشتر نشود */
  return { ok: true, amount, code: c, kind: row.kind, value: row.value };
}

/* ---------- شمارش بازدید ----------
   فقط یک عدد در روز برای هر صفحه. نه آی‌پی، نه کوکی، نه شناسه — چیزی که
   بشود با آن کسی را دنبال کرد ذخیره نمی‌شود. */
function today() { return new Date().toISOString().slice(0, 10); }
async function countVisit(env, kind, key) {
  if (!env.DB) return;
  try {
    await run(env, `INSERT INTO visits(day,kind,key,n) VALUES(?,?,?,1)
      ON CONFLICT(day,kind,key) DO UPDATE SET n = n + 1`, today(), kind, String(key || '').slice(0, 120));
  } catch (e) { /* آمار هیچ‌وقت نباید جلوی باز شدن صفحه را بگیرد */ }
}

/* اگر بازدیدکننده حالت خلوت را روشن کرده، همین‌جا — پیش از اینکه صفحه از
   سرور بیرون برود — نام کالا از عنوان برداشته می‌شود. تنها راهِ رسیدن به
   صفرِ واقعی همین است: کد داخل صفحه هرچقدر هم زود اجرا شود، باز یک لحظه
   نام واقعی در تب نشسته. موتورهای جست‌وجو این کوکی را ندارند، پس عنوانِ
   درست را می‌گیرند و رتبهٔ سایت دست نمی‌خورد. */
const QUIET_TITLE = 'یادداشت‌ها';

/* پیش‌نمایشی که تلگرام و واتساپ از لینک کالا و دسته می‌سازند. عمداً هیچ
   نامی از کالا ندارد تا فرستادن لینک به کسی چیزی را لو ندهد. */
const SHARE_NEUTRAL = {
  title: 'سِنسا — ارسال محرمانه',
  desc: 'کاندوم، ژل و محصولات بهداشت جنسی اصل. بسته‌بندی بی‌نشان، ارسال به سراسر ایران.',
};
function wantsQuiet(req) {
  return /(?:^|;\s*)sq=1(?:;|$)/.test(req.headers.get('Cookie') || '');
}

/* میانگین امتیاز همهٔ محصولات در یک پرس‌وجو — وگرنه کارت‌ها باید برای هر
   کالا یک درخواست جدا بزنند. فقط نظرهای تأییدشده حساب می‌شوند. */
async function ratingMap(env) {
  try {
    const rows = await all(env,
      `SELECT product_id, COUNT(*) n, ROUND(AVG(rating),1) avg
         FROM reviews WHERE published=1 GROUP BY product_id`);
    return Object.fromEntries(rows.map(r => [r.product_id, { n: r.n, avg: r.avg }]));
  } catch (e) { return {}; }
}

async function injectMeta(env, req, meta) {
  const res = await env.ASSETS.fetch(assetReq(req, '/'));
  let html = await res.text();
  const quiet = wantsQuiet(req);

  const swap = (re, val) => { html = html.replace(re, val); };

  /* دو دسته برچسب داریم و مخاطبشان یکی نیست:

     title و description و canonical و ld+json را موتور جست‌وجو می‌خواند —
     اینها باید دقیق و کامل بمانند، وگرنه رتبهٔ صفحه می‌رود.

     برچسب‌های og: و twitter: را فقط تلگرام و واتساپ و بله می‌خوانند تا
     پیش‌نمایش لینک را بسازند. تا امروز اینها هم نام و عکس کالا را
     می‌گذاشتند، یعنی هرکس لینک یک کالا را در گروهی می‌فرستاد، «تأخیری
     کلاسیک ۱۲ عددی» با عکسش وسط گروه باز می‌شد. برای فروشگاهی که تمام
     حرفش بی‌نشان بودن است این هم خلاف قول است، هم جلوی تنها کانالی را
     می‌گیرد که برای این کالا واقعاً کار می‌کند: فرستادن لینک به یک نفر
     دیگر. گوگل رتبه را از title می‌گیرد نه از og:title، پس خنثی کردن
     اینها هیچ هزینهٔ سئویی ندارد. */
  const share = {
    title: meta.shareTitle || meta.title,
    desc:  meta.shareDesc  != null ? meta.shareDesc : meta.desc,
    image: meta.shareImage || meta.image,
  };

  swap(/<title>[\s\S]*?<\/title>/, `<title>${esc(quiet ? QUIET_TITLE : meta.title)}</title>`);
  swap(/<meta name="description" content="[^"]*">/,
       `<meta name="description" content="${esc(quiet ? '' : meta.desc)}">`);
  swap(/<link rel="canonical" href="[^"]*">/, `<link rel="canonical" href="${esc(meta.url)}">`);
  swap(/<meta property="og:title" content="[^"]*">/, `<meta property="og:title" content="${esc(share.title)}">`);
  swap(/<meta property="og:description" content="[^"]*">/, `<meta property="og:description" content="${esc(share.desc)}">`);
  swap(/<meta property="og:url" content="[^"]*">/, `<meta property="og:url" content="${esc(meta.url)}">`);
  swap(/<meta property="og:image" content="[^"]*">/, `<meta property="og:image" content="${esc(share.image)}">`);
  swap(/<meta name="twitter:title" content="[^"]*">/, `<meta name="twitter:title" content="${esc(share.title)}">`);
  swap(/<meta name="twitter:description" content="[^"]*">/, `<meta name="twitter:description" content="${esc(share.desc)}">`);
  swap(/<meta name="twitter:image" content="[^"]*">/, `<meta name="twitter:image" content="${esc(share.image)}">`);
  swap(/<meta property="og:type" content="[^"]*">/,
       `<meta property="og:type" content="${meta.ld && meta.ld['@type'] === 'Product' ? 'product' : 'article'}">`);

  /* دادهٔ پرسش‌های پرتکرار مالِ صفحهٔ اول است. این صفحه‌ها همان فایل را
     می‌گیرند، پس اگر برش نداریم گوگل همان پرسش‌ها را زیر هر کالا و هر
     مقاله هم می‌بیند و تکراری حسابش می‌کند. */
  html = html.replace(/(<script type="application\/ld\+json" id="baseLd">)([\s\S]*?)(<\/script>)/,
    (whole, open_, body, close) => {
      try {
        const d = JSON.parse(body);
        d['@graph'] = (d['@graph'] || []).filter(n => n['@type'] !== 'FAQPage');
        return open_ + JSON.stringify(d) + close;
      } catch (e) { return whole; }
    });

  if (meta.ld)
    html = html.replace('</head>',
      `<script type="application/ld+json">${jsonForScript(meta.ld)}</script>\n</head>`);

  /* نسخهٔ خلوت هیچ‌جا ذخیره نمی‌شود، وگرنه ممکن است دست کس دیگری برسد. */
  return withSecurity(new Response(html, { headers: {
    'Content-Type': 'text/html; charset=utf-8',
    'Cache-Control': quiet ? 'private, no-store' : 'public, max-age=300',
    'Vary': 'Cookie'
  } }));
}

const rnd6 = () => String(100000 + (crypto.getRandomValues(new Uint32Array(1))[0] % 900000));

/* وقتی کالایی از ناموجود به موجود برگردد، به هرکس که خواسته خبر می‌دهد
   و بعد فهرست را پاک می‌کند تا دوبار پیام نرود. */
async function tellRestock(env, pid) {
  const pr = await one(env, 'SELECT n, stock FROM products WHERE id=?', pid);
  if (!pr || (pr.stock || 0) <= 0) return 0;
  const rows = await all(env, 'SELECT platform, chat_id FROM restock_watch WHERE product_id=?', pid);
  let sent = 0;
  for (const r of rows) {
    const ok = await botCall(env, r.platform, 'sendMessage', { chat_id: r.chat_id,
      text: `«${stripHtml(pr.n)}» دوباره موجود شد. اگر هنوز می‌خواهی، از سایت سفارشش بده.` });
    if (ok?.ok) sent++;
  }
  if (rows.length) await run(env, 'DELETE FROM restock_watch WHERE product_id=?', pid);
  return sent;
}

/* یادآور خرید دوباره. کاندوم و ژل مصرفی‌اند؛ کسی که یک‌بار خریده دوباره
   لازمش می‌شود ولی معمولاً یادش می‌رود. هر شب سفارش‌های تحویل‌شدهٔ حدود
   یک ماه پیش را نگاه می‌کند و یک پیام می‌فرستد — فقط یک‌بار برای هر سفارش،
   و فقط به کسی که خودش قبلاً در ربات وارد شده. */
/* ---------- سلامت ربات ----------
   ورود مشتری و پرداخت هر دو از ربات می‌گذرند، پس اگر وب‌هوک بخورد،
   سفارش‌ها بی‌سروصدا می‌خوابند و ممکن است چند روز طول بکشد تا کسی
   بفهمد. هر شب وضعیت را می‌پرسیم؛ اگر یکی خراب بود، از طریق آن یکی
   خبر می‌دهیم و نتیجه را هم ذخیره می‌کنیم تا در پنل دیده شود. */
async function botHealth(env) {
  const out = {};
  for (const pf of ['telegram', 'bale']) {
    const token = await botToken(env, pf);
    if (!token) continue;
    let st = { ok: false, why: 'جواب نداد' };
    try {
      const r = await botCall(env, pf, 'getWebhookInfo', {});
      const info = r?.result || {};
      if (!r?.ok) st = { ok: false, why: 'ربات جواب نداد (شاید توکن عوض شده)' };
      else if (!info.url) st = { ok: false, why: 'وب‌هوک ثبت نشده — پیام‌ها به سایت نمی‌رسند' };
      else if (info.last_error_message)
        st = { ok: false, why: 'آخرین تحویل خطا داد: ' + String(info.last_error_message).slice(0, 120) };
      else st = { ok: true, why: '', pending: info.pending_update_count || 0 };
    } catch (e) { st = { ok: false, why: 'خطا: ' + e.message }; }
    out[pf] = st;
  }
  await setSetting(env, 'botHealth', { at: Date.now(), pf: out });

  const broken = Object.entries(out).filter(([, v]) => !v.ok);
  if (!broken.length) return 0;
  /* از رباتی خبر می‌دهیم که خودش سالم است — با ربات خراب نمی‌شود. */
  const alive = Object.entries(out).filter(([, v]) => v.ok).map(([k]) => k);
  if (!alive.length) return 0;
  const text = '🔴 <b>ربات مشکل دارد</b>\n\n' +
    broken.map(([k, v]) => `• ${PLATFORMS[k].name}: ${esc(v.why)}`).join('\n') +
    '\n\nتا وقتی درست نشده، ورود و پرداختِ مشتری از آن سمت کار نمی‌کند.';
  let sent = 0;
  for (const pf of alive)
    for (const chat of await adminChats(env, pf)) {
      const r = await botCall(env, pf, 'sendMessage', { chat_id: chat, text, parse_mode: 'HTML' });
      if (r?.ok) sent++;
    }
  return sent;
}

/* هر شب یک نگاه به انبار. چهل کالا را هیچ‌کس دستی نمی‌پاید و تا حالا
   تمام شدن یک کالا را از شکایت مشتری می‌فهمیدید. اگر همه‌چیز روبه‌راه
   بود، پیامی هم نمی‌آید. */
async function stockAlert(env) {
  const low = await getSetting(env, 'lowStock', 5);
  const rows = await all(env,
    'SELECT n, stock FROM products WHERE active=1 AND stock<=? ORDER BY stock, n LIMIT 30', low);
  if (!rows.length) return 0;
  const out = rows.filter(r => (r.stock || 0) <= 0);
  const few = rows.filter(r => (r.stock || 0) > 0);
  const lines = [];
  if (out.length) lines.push(`❌ <b>تمام شده (${faNum(out.length)})</b>\n` +
    out.map(r => `• ${esc(r.n)}`).join('\n'));
  if (few.length) lines.push(`⚠️ <b>کم مانده (${faNum(few.length)})</b>\n` +
    few.map(r => `• ${esc(r.n)} — ${faNum(r.stock)} تا`).join('\n'));
  const res = await notifyAdmins(env, '📦 <b>وضعیت انبار</b>\n\n' + lines.join('\n\n'));
  return res.filter(x => x.ok).length;
}

/* خلاصهٔ روز، تا برای فهمیدن اینکه چه خبر است مجبور نباشید پنل را باز
   کنید. روزی که هیچ اتفاقی نیفتاده، پیامی هم نمی‌رود. */
async function dailyDigest(env) {
  const from = Date.now() - 86400000;
  const g = async (sql, ...a) => { try { return await one(env, sql, ...a) } catch (e) { return null } };
  const ord = await g('SELECT COUNT(*) n, COALESCE(SUM(total),0) rev FROM orders WHERE created>=?', from);
  const unpaid = await g("SELECT COUNT(*) n, COALESCE(SUM(total),0) rev FROM orders WHERE status='در انتظار پرداخت'");
  const rev = await g('SELECT COUNT(*) n FROM reviews WHERE published=0');
  const qs = await g('SELECT COUNT(*) n FROM questions WHERE answered=0');
  const vis = await g("SELECT COALESCE(SUM(n),0) n FROM visits WHERE day=?", today());
  const nothing = !(ord?.n) && !(unpaid?.n) && !(rev?.n) && !(qs?.n);
  if (nothing) return 0;
  const L = [];
  L.push(`🧾 سفارش امروز: <b>${faNum(ord?.n || 0)}</b>` +
         (ord?.rev ? ` — ${fa(ord.rev)} تومان` : ''));
  if (vis?.n) L.push(`👀 بازدید امروز: ${faNum(vis.n)}`);
  if (unpaid?.n) L.push(`⏳ منتظر پرداخت: <b>${faNum(unpaid.n)}</b> فاکتور — ${fa(unpaid.rev)} تومان`);
  if (rev?.n) L.push(`⭐ نظر منتظر تأیید: <b>${faNum(rev.n)}</b>`);
  if (qs?.n) L.push(`❓ پرسش بی‌جواب: <b>${faNum(qs.n)}</b>`);
  const res = await notifyAdmins(env, '🌙 <b>خلاصهٔ امروز</b>\n\n' + L.join('\n'));
  return res.filter(x => x.ok).length;
}

/* سفارشی که ثبت شده ولی فیشی نیامده، پولِ از دست‌رفته است و هیچ‌کس
   یادش نمی‌انداخت. مثل سبد رهاشده، این هم نام کالا را نمی‌گوید. */
async function payNudges(env) {
  const hours = await getSetting(env, 'payNudgeHours', 8);
  if (!hours) return 0;
  const cut = Date.now() - hours * 3600000;
  const rows = await all(env,
    `SELECT o.id, o.phone, o.invoice, o.total FROM orders o
       LEFT JOIN pay_nudged p ON p.order_id = o.id
      WHERE o.status='در انتظار پرداخت' AND o.created < ? AND p.order_id IS NULL
      LIMIT 30`, cut);
  let sent = 0;
  for (const o of rows) {
    const chats = await all(env,
      "SELECT platform, chat_id FROM bot_chats WHERE phone=? AND role='customer'", o.phone);
    for (const c of chats) {
      const r = await botCall(env, c.platform, 'sendMessage', { chat_id: c.chat_id,
        text: `سفارش ${faNum(o.invoice || o.id)} هنوز پرداخت نشده.\n` +
              `مبلغ ${fa(o.total)} تومان. اگر واریز کردی، عکس فیش را همین‌جا بفرست.` });
      if (r?.ok) sent++;
    }
    await run(env, 'INSERT OR REPLACE INTO pay_nudged(order_id,sent) VALUES(?,?)', o.id, Date.now());
  }
  return sent;
}

/* سبد رهاشده. پیام عمداً نام کالا را نمی‌گوید: ممکن است کسی گوشی را دست
   بگیرد و همان قولی که روی جعبه داده‌ایم اینجا هم باید سرِ جایش باشد. */
async function cartNudges(env) {
  const hours = await getSetting(env, 'cartNudgeHours', 6);
  if (!hours) return 0;
  const cut = Date.now() - hours * 3600000;
  const old = Date.now() - 7 * 86400000;
  await run(env, 'DELETE FROM carts WHERE updated < ?', old);
  const rows = await all(env,
    'SELECT phone, items FROM carts WHERE nudged=0 AND updated < ? LIMIT 40', cut);
  const base = env.PUBLIC_HOST ? `https://${env.PUBLIC_HOST}` : '';
  let sent = 0;
  for (const row of rows) {
    let n = 0;
    try { n = (JSON.parse(row.items) || []).reduce((s, i) => s + (Number(i.q) || 0), 0); } catch (e) {}
    if (n > 0) {
      const chats = await all(env,
        "SELECT platform, chat_id FROM bot_chats WHERE phone=? AND role='customer'", row.phone);
      for (const c of chats) {
        const r = await botCall(env, c.platform, 'sendMessage', { chat_id: c.chat_id,
          text: `${faNum(n)} چیز توی سبدت مونده و ثبت نشده.` +
                (base ? `\nاگر هنوز می‌خوایش: ${base}` : '') });
        if (r?.ok) sent++;
      }
    }
    await run(env, 'UPDATE carts SET nudged=1 WHERE phone=?', row.phone);
  }
  return sent;
}

async function reorderReminders(env) {
  const days = await getSetting(env, 'reorderDays', 30);
  if (!days) return 0;
  const from = Date.now() - (days + 7) * 86400000;
  const to = Date.now() - days * 86400000;
  const rows = await all(env,
    `SELECT o.id, o.phone FROM orders o
      LEFT JOIN reorder_sent r ON r.order_id = o.id
      WHERE o.status='تحویل شده' AND o.created BETWEEN ? AND ? AND r.order_id IS NULL
      LIMIT 40`, from, to);
  let sent = 0;
  for (const o of rows) {
    const chats = await all(env,
      "SELECT platform, chat_id FROM bot_chats WHERE phone=? AND role='customer'", o.phone);
    for (const c of chats) {
      const r = await botCall(env, c.platform, 'sendMessage', { chat_id: c.chat_id, parse_mode: 'HTML',
        text: 'حدود یک ماه از سفارشت گذشته. اگر تمام شده، همان‌ها را دوباره برایت بفرستم؟',
        reply_markup: { inline_keyboard: [[{ text: '🛒 همان سفارش قبلی', callback_data: `again:${o.id}` }]] } });
      if (r?.ok) sent++;
    }
    await run(env, 'INSERT OR REPLACE INTO reorder_sent(order_id,sent) VALUES(?,?)', o.id, Date.now());
  }
  return sent;
}

/* ==========================================================
   مسیرها
   ========================================================== */
const worker = {
  /* هر شب یک بار: پشتیبان کامل را در تلگرام و بله می‌فرستد */
  async scheduled(event, env, ctx) {
    /* همان تنظیمِ آدرسِ ربات‌ها که در fetch هم هست. بدونِ این، کرون
       مستقیم سراغِ تلگرام می‌رفت — یعنی دقیقاً پشتیبان‌ها، که کارِ
       اصلیِ کرون‌اند، تنها چیزی می‌شدند که از رله رد نمی‌شوند. */
    if (env.TG_BASE) globalThis.__TGBASE = env.TG_BASE;
    if (env.BALE_BASE) globalThis.__BALEBASE = env.BALE_BASE;

    /* هرکدام جدا قفل می‌شود تا اگر یکی نشد، بقیه سرِ وقت انجام شوند. */
    const day = today();
    const once = (name, fn) => ctx.waitUntil((async () => {
      if (!(await claimOnce(env, `${name}:${day}`))) return;
      await fn(env);
    })().catch(e => console.log(name, e.message)));

    /* پشتیبانِ کارتابل‌ها چهار بار در روز می‌رود، پس قفلش نمی‌تواند فقط
       «امروز» باشد وگرنه نوبت‌های بعدی رد می‌شوند. نوبت خودِ ساعتِ
       گرینویچِ همین اجراست — چهار عددِ متفاوت، چهار قفلِ متفاوت. */
    const slot = String(new Date(event.scheduledTime || Date.now()).getUTCHours()).padStart(2, '0');
    /* کارِ روزانه‌ای که اگر نشد باید دوباره امتحان شود. «once» نوبت را
       پس نمی‌دهد — برای کارهایی که شکستشان هم یک‌بار در روز بس است —
       ولی کاری که پیام برای آدم می‌فرستد نباید به‌خاطرِ یک قطعیِ
       لحظه‌ای تا فردا بیفتد. */
    const retryable = (name, fn) => ctx.waitUntil((async () => {
      const key = `${name}:${day}`;
      if (!(await claimOnce(env, key))) return;
      let r;
      try { r = await fn(env); }
      catch (e) { await releaseOnce(env, key); throw e; }
      if (r && r.ok === false) {
        await releaseOnce(env, key);
        console.log(name, 'failed:', r.error || '');
      }
    })().catch(e => console.log(name, e.message)));

    const twice = (name, fn) => ctx.waitUntil((async () => {
      const key = `${name}:${day}:${slot}`;
      if (!(await claimOnce(env, key))) return;
      /* کاری که خودش خطا را می‌گیرد و {ok:false} برمی‌گرداند هم شکست
         است: نوبتش پس داده می‌شود تا اجرای بعدی دوباره تلاش کند. */
      let r;
      try { r = await fn(env, slot); }
      catch (e) { await releaseOnce(env, key); throw e; }
      if (r && r.ok === false) {
        await releaseOnce(env, key);
        console.log(name, 'failed:', r.error || '');
      }
    })().catch(e => console.log(name, e.message)));

    /* ---- کدام کارها مالِ این نسخه است؟ ----
       تا دیروز یک ورکر بود و همه‌چیز مالِ خودش. حالا دو جا همین کد را
       اجرا می‌کنند: ورکر برای sensacare.ir با دیتابیسِ D1، و سرورِ
       خودمان برای sltech.ir با SQLite.

       اگر هر دو همهٔ کارها را بکنند، ورکر از روی D1ِ یخ‌زده پشتیبانِ
       کارتابل می‌فرستد، و سرور از روی نسخه‌ای از دادهٔ فروشگاه که
       دیگر به‌روز نمی‌شود برای مشتری‌ها یادآوری می‌فرستد. دومی بدتر
       است: پیامِ تکراری و غلط به آدمِ بیرون.

       پس هر کدام کارِ خودش: روی ورکر KARTABL_JOBS=off و روی سرور
       SHOP_JOBS=off. نبودنِ متغیر یعنی روشن، تا جایی که چیزی تنظیم
       نشده رفتار عوض نشود. */
    if (env.KARTABL_JOBS !== 'off')
      twice('kartablBackup', nightlyKartablBackup);

    /* ---- خلاصهٔ صبحگاهیِ کارتابل‌ها ----
       روزی یک بار و صبح: نوبتِ ۰۳ گرینویچ یعنی ۰۶:۳۰ تهران و نوبتِ
       ۰۴ یعنی ۰۷:۳۰. از ۰۳ به بعد امتحان می‌شود تا اگر آن یکی نرسید،
       نوبتِ بعدی جایش را بگیرد — ولی قفلش روزانه است، پس در روز فقط
       یک بار می‌رود.

       مثلِ پشتیبان، شکستش نوبت را پس می‌دهد: اگر ساعتِ هفت تلگرام
       نگرفت، ساعتِ هشت دوباره امتحان می‌شود. بی این، یک قطعیِ پنج
       دقیقه‌ای یعنی خلاصهٔ آن روز اصلاً نرفتن. */
    if (env.KARTABL_JOBS !== 'off' && slot >= '03')
      retryable('kartablDigest', kartablDigest);

    /* و کارهای روزانه، که یکی‌شان برای آدم پیام می‌فرستد.
       کرون حالا ساعتی است، پس اولین نوبتِ روز ۰۰:۳۰ گرینویچ است —
       چهارِ صبحِ تهران. قفلشان روزانه است و همان اولین نوبت مصرفشان
       می‌کرد، یعنی خلاصهٔ روز سرِ صبحِ خواب می‌رسید. از نوبتِ ۰۲ به
       بعد امتحان می‌شوند تا مثل قبل ۰۲:۳۰ گرینویچ (ششِ صبحِ تهران)
       بروند، و نوبت‌های بعد هم اگر آن یکی نرسید جایش را بگیرند. */
    if (env.SHOP_JOBS !== 'off' && slot >= '02') {
      once('backup', runBackup);
      once('reorder', reorderReminders);
      once('cart', cartNudges);
      once('pay', payNudges);
      once('stock', stockAlert);
      once('digest', dailyDigest);
      once('bothealth', botHealth);
    }
    /* ---- ردیف‌های کهنه ----
       هر سه جدول فقط نوشته می‌شدند و هیچ‌وقت هرس نمی‌شدند. سیاههٔ کارها
       از همه بدتر: فقط با «LIMIT 100» خوانده می‌شود، پس هرچه بیش‌تر
       می‌شد کسی نمی‌دید — ولی در دیتابیس می‌ماند و در هر پشتیبان هم
       با خودش می‌رفت. (tarikhchهٔ نسخه‌های کارتابل از اول هرس می‌شد.)

       عددها از روی کاری که هر جدول می‌کند آمده‌اند: خطاها برای
       «الان چه خراب است» هستند و بعدِ یک ماه بی‌معنی‌اند؛ سیاههٔ
       کارها رد پای ادمین است و یک سال نگه داشتنش معقول است.

       نامِ ستونِ زمان در هر جدول یکی نیست: app_errors «last» دارد نه
       «at». بارِ اول برای هر سه «at» نوشتم و آن یکی بی‌صدا رد می‌شد —
       چون خطایش گرفته می‌شود و کسی خبردار نمی‌شد که هرس نشده. */
    const DAY = 86400000;
    for (const [table, col, days] of [['job_runs', 'at', 30],
                                      ['app_errors', 'last', 30],
                                      ['admin_log', 'at', 365]])
      ctx.waitUntil(run(env, 'DELETE FROM ' + table + ' WHERE ' + col + ' < ?',
                        Date.now() - days * DAY).catch(() => {}));
    /* کدهای وصل‌کردنِ خبرها ده دقیقه عمر دارند؛ آن‌هایی که کسی
       مصرفشان نکرده در تنظیمات می‌مانند و جمع می‌شوند. */
    ctx.waitUntil(prunePairCodes(env).catch(() => {}));

    /* سنگ‌قبرهای کهنه. عمداً با تأخیر: سی روز فرصتِ پشیمانی، و بعدش
       هم دادهٔ کارتابلِ حذف‌شده در پشتیبان‌های دیتابیس هست. */
    ctx.waitUntil((async () => {
      const olds = await all(env, "SELECT k, v FROM settings WHERE k LIKE 'tomb:%'").catch(() => []);
      for (const r of (olds || [])) {
        let at = 0; try { at = JSON.parse(r.v).at || 0; } catch (e) { at = 0; }
        if (at && Date.now() - at > 30 * DAY)
          await run(env, 'DELETE FROM settings WHERE k=?', r.k).catch(() => {});
      }
    })().catch(() => {}));
  },

  async fetch(req, env, ctx) {
    const url = new URL(req.url);
    const p = url.pathname;
    const m = req.method;

    if (m === 'OPTIONS') return json({});

    /* ---------------- HEAD ----------------
       مسیرهای صفحه فقط GET را می‌گرفتند و HEAD از همه‌شان رد می‌شد تا
       به ۴۰۴ برسد. یعنی `HEAD /` چهارصدوچهار می‌داد در حالی که
       `GET /` دویست بود — و هر سرویسِ پایشِ آپ‌تایمی که با HEAD چک
       می‌کند، سایت را «پایین» گزارش می‌داد. بعضی خزنده‌ها و ربات‌های
       پیش‌نمایشِ لینک هم اول HEAD می‌زنند.

       این‌جا، نه در تک‌تکِ مسیرها: اگر شرطِ هر مسیر جداگانه عوض شود،
       مسیرِ بعدی که اضافه شود دوباره جا می‌ماند. HEAD همان GET است،
       فقط بی‌بدنه — پس همین‌جا به GET سپرده می‌شود و بدنهٔ جوابش
       برداشته. درخواستِ تازه GET است، پس این شاخه دوباره صدا نمی‌زند.

       سربرگ‌ها دست‌نخورده می‌مانند: ETag و Content-Type و CSP همان
       چیزی است که GET می‌داد، که اصلاً نکتهٔ HEAD همین است. */
    if (m === 'HEAD') {
      const r = await worker.fetch(
        new Request(req.url, { method: 'GET', headers: req.headers }), env, ctx);
      return new Response(null, { status: r.status, statusText: r.statusText, headers: r.headers });
    }

    if (env.TG_BASE) globalThis.__TGBASE = env.TG_BASE;
    if (env.BALE_BASE) globalThis.__BALEBASE = env.BALE_BASE;

    /* کدام سایت؟ (بالا، کنارِ siteOf، توضیح داده شده) */
    const site = siteOf(env, url.host);

    /* ریشهٔ دامنهٔ پنل صفحهٔ معرفیِ خودش را دارد، نه فروشگاه را. فایل‌های
       ثابت پیش از ورکر سرو می‌شوند، پس «run_worker_first» در wrangler.toml
       این مسیر را به این‌جا می‌رساند. */
    if (site === 'panel' && m === 'GET' && (p === '/' || p === '/index.html')) {
      const res = await env.ASSETS.fetch(assetReq(req, '/_t/home.tpl'));
      if (res.ok) {
        /* دکمهٔ «کارتابل را همین حالا ببینم» تا وقتی کارتابلِ نمایشی
           ساخته نشده باشد نباید دیده شود: آدرسش ۴۰۴ می‌داد و بازدیدکننده
           به‌جای دمو، صفحهٔ خطا می‌دید. */
        const hasDemo = env.DB ? !!(await panelBySlug(env, 'demo').catch(() => null)) : false;
        const raw = await res.text();
        /* نبودنِ دمو با «hidden» حل نمی‌شود: display:inline-flexِ .btn از
           قاعدهٔ پیش‌فرضِ مرورگر قوی‌تر است و دکمه دیده می‌ماند. پس
           وقتی دمو نیست، خودِ نشانه‌ها از صفحه برداشته می‌شوند — هیچ
           قاعدهٔ CSS نمی‌تواند چیزی را که در صفحه نیست برگرداند. */
        let html = hasDemo
          ? raw.split('{{DEMO}}').join('').split('{{/DEMO}}').join('')
          : raw.replace(/\{\{DEMO\}\}[\s\S]*?\{\{\/DEMO\}\}/g, '');
        /* کاشی‌های شغل دستی در قالب نوشته شده بودند: شانزده‌تا، در
           حالی که بیست‌ودو شغل هست — و عنوان هم «شانزده شغل» مانده
           بود. حالا از خودِ داده می‌آیند، پس نمی‌توانند عقب بمانند،
           و هرکدام لینکِ صفحهٔ خودش است. */
        html = html.split('{{JOBTILES}}').join(jobTiles())
                   .split('{{JOBCOUNT}}').join(faNum(jobCount()));
        /* راه‌های تماس از همان تنظیماتی می‌آیند که خودِ صفحه نشانشان
           می‌دهد، پس داده و صفحه همیشه یکی‌اند. */
        const slSt = env.DB ? ((await getSetting(env, 'sltechSite', {}).catch(() => null)) || {}) : {};
        html = html.split('{{LD}}').join(
          '<script type="application/ld+json">' +
          jsonForScript(homeLd(siteBase(env, url, site), slSt)) + '</script>');
        /* نقشِ یکجای آیکن‌ها هم یک پارهٔ معمولی است و باید مثلِ صفحهٔ
           کارتابل و پنل از withParts رد شود — وگرنه <use href="#i-…">ها
           به هیچ‌چیز اشاره می‌کنند و همهٔ نشانه‌های صفحهٔ خانه خالی
           می‌مانند. یک بار همین شد و سی‌وهفت آیکن نیامد. */
        html = await withParts(env, req, html);
        if (html == null) return Response.redirect(new URL(ADMIN_PAGE, req.url).toString(), 302);
        html = await liftAssets(html, 'home');
        return withSecurity(new Response(html, { headers: {
          'Content-Type': 'text/html; charset=utf-8',
          'Cache-Control': 'public, max-age=300' } }), await pageCsp(html));
      }
      /* اگر قالب نیامد، دستِ‌کم کاربر را به صفحهٔ ورود برسان */
      return Response.redirect(new URL(ADMIN_PAGE, req.url).toString(), 302);
    }

    /* مسیرهای فروشگاه روی دامنهٔ پنل معنایی ندارند. پیش از این به
       دامنهٔ فروشگاه فرستاده می‌شدند؛ حالا به خانهٔ *همین* سایت
       می‌روند — هیچ آدرسی از sltech.ir نباید کاربر را به دامنهٔ دیگری
       ببرد. ۳۰۲ است نه ۳۰۱: این مسیرها این‌جا «جابه‌جا نشده‌اند»،
       اصلاً وجود ندارند، و ۳۰۱ در مرورگر می‌ماند.
       فقط صفحه‌ها؛ فایل‌های ثابت (نشان، فونت، اسکریپت) مشترک‌اند و
       همین‌جا سرو می‌شوند. */
    if (site === 'panel' && m === 'GET' && /^\/(admin\/?$|p\/|a\/|s\/|c\/)/.test(p))
      return Response.redirect(new URL('/', req.url).toString(), 302);
    /* ---------- صفحه‌های واقعی برای گوگل ----------
       سایت تک‌صفحه‌ای است، پس بدون این، گوگل فقط یک صفحه می‌بیند و
       محصولات و مقالات جای مستقلی در نتایج ندارند. اینجا همان index.html
       را می‌گیریم و عنوان، توضیحات و دادهٔ ساختاریافتهٔ همان مورد را
       داخلش می‌گذاریم. مرورگر کاربر بعداً خودش صفحه را کامل می‌کند. */
    const seoRoute = /^\/(p|a|s|c)\/([^/]+)\/?$/.exec(p);
    if (seoRoute && m === 'GET' && env.DB) {
      const [, kind, rawKey] = seoRoute;
      const key = decodeURIComponent(rawKey);
      /* همیشه دامنهٔ اصلی، حتی وقتی بازدیدکننده با www آمده باشد. وگرنه
         گوگل هر صفحه را دو بار می‌بیند: یکی روی sensacare.ir و یکی روی
         www — و اعتبار صفحه بین دوتا نصف می‌شود. */
      const base = env.PUBLIC_HOST ? `https://${env.PUBLIC_HOST}` : `${url.protocol}//${url.host}`;
      let meta = null;

      try {
        if (kind === 'p') {
          const row = await one(env, 'SELECT * FROM products WHERE id=? AND active=1', key);
          if (row) {
            const [withImg] = await withImages(env, [row]);
            const img = withImg.img
              ? (/^https?:/.test(withImg.img) ? withImg.img : base + withImg.img)
              : base + '/og.png';
            meta = {
              title: `${row.n} | سِنسا`,
              desc: productDesc(row),
              url: `${base}/p/${encodeURIComponent(row.id)}`,
              image: img,
              /* عنوان و عکس واقعی بالا می‌مانند چون گوگل همان‌ها را
                 می‌خواند؛ پیش‌نمایشِ پیام‌رسان‌ها خنثی می‌شود. */
              shareTitle: SHARE_NEUTRAL.title,
              shareDesc: SHARE_NEUTRAL.desc,
              shareImage: base + '/og.png',
              ld: {
                '@context': 'https://schema.org', '@type': 'Product',
                name: row.n, description: row.d || undefined, sku: row.id,
                image: img, brand: { '@type': 'Brand', name: row.b || 'سِنسا' },
                offers: {
                  '@type': 'Offer', price: String(row.pr), priceCurrency: 'IRR',
                  availability: row.stock > 0
                    ? 'https://schema.org/InStock' : 'https://schema.org/OutOfStock',
                  url: `${base}/p/${encodeURIComponent(row.id)}`,
                  seller: { '@type': 'Organization', name: 'سِنسا' }
                }
              }
            };
            /* امتیاز فقط وقتی به گوگل گفته می‌شود که واقعاً نظر تأییدشده
               وجود داشته باشد. ستارهٔ ساختگی هم خلاف قانون گوگل است هم
               اعتماد را خراب می‌کند. */
            const rv = (await ratingMap(env))[row.id];
            if (rv && rv.n > 0) meta.ld.aggregateRating = {
              '@type': 'AggregateRating',
              ratingValue: String(rv.avg), reviewCount: String(rv.n),
              bestRating: '5', worstRating: '1'
            };
          }
        } else if (kind === 'a') {
          const row = await one(env, 'SELECT * FROM articles WHERE slug=? AND published=1', key);
          if (row) meta = {
            title: `${row.title} | مجلهٔ سِنسا`,
            desc: (row.excerpt || row.title).slice(0, 300),
            url: `${base}/a/${encodeURIComponent(row.slug)}`,
            image: row.cover || base + '/og.png',
            ld: {
              '@context': 'https://schema.org', '@type': 'Article',
              headline: row.title, description: row.excerpt || undefined,
              datePublished: row.created ? new Date(row.created).toISOString() : undefined,
              mainEntityOfPage: `${base}/a/${encodeURIComponent(row.slug)}`,
              publisher: { '@type': 'Organization', name: 'سِنسا' }
            }
          };
        } else if (kind === 'c') {
          /* بیشترِ جست‌وجوهای خرید در گوگل دسته‌ای است («خرید کاندوم
             تأخیری»)، ولی دسته‌ها تا حالا آدرس خودشان را نداشتند و همه
             زیر یک صفحه با لنگر بودند — یعنی گوگل چیزی برای رتبه دادن
             نداشت. */
          const row = await one(env, 'SELECT * FROM categories WHERE id=?', key);
          if (row) {
            const list = await all(env,
              `SELECT id, n FROM products WHERE c=? AND active=1 ORDER BY pos LIMIT 30`, key);
            const names = list.slice(0, 6).map(x => x.n).join('، ');
            meta = {
              title: `خرید ${row.name}${row.sub ? ` — ${row.sub}` : ''} | سِنسا`,
              desc: `${row.name} اصل با ارسال محرمانه و بسته‌بندی بی‌نشان. ` +
                    (names ? `از جمله ${names}. ` : '') +
                    `${list.length ? `${faNum(list.length)} کالا` : ''} با تاریخ انقضای معتبر و کد رهگیری.`,
              url: `${base}/c/${encodeURIComponent(row.id)}`,
              image: base + '/og.png',
              shareTitle: SHARE_NEUTRAL.title,
              shareDesc: SHARE_NEUTRAL.desc,
              ld: {
                '@context': 'https://schema.org', '@type': 'CollectionPage',
                name: row.name, description: row.sub || undefined,
                url: `${base}/c/${encodeURIComponent(row.id)}`,
                mainEntity: {
                  '@type': 'ItemList',
                  numberOfItems: list.length,
                  itemListElement: list.map((x, i) => ({
                    '@type': 'ListItem', position: i + 1, name: x.n,
                    url: `${base}/p/${encodeURIComponent(x.id)}`
                  }))
                }
              }
            };
          }
        } else {
          const row = await one(env, 'SELECT * FROM pages WHERE slug=?', key);
          if (row) meta = {
            title: `${row.title} | سِنسا`,
            desc: String(row.body || row.title).replace(/[#*>\n]/g, ' ').trim().slice(0, 200),
            url: `${base}/s/${encodeURIComponent(row.slug)}`,
            image: base + '/og.png'
          };
        }
      } catch (e) { /* اگر دیتابیس جواب نداد، صفحهٔ عادی را بده */ }

      if (!meta) return Response.redirect(base + '/', 302);
      ctx.waitUntil(countVisit(env,
        kind === 'p' ? 'product' : kind === 'a' ? 'article' : kind === 'c' ? 'category' : 'page', key));
      return injectMeta(env, req, meta);
    }

    /* تا حالا سایت robots.txt خودش را نداشت و آنچه سرو می‌شد نسخهٔ آمادهٔ
       کلادفلر بود. آن نسخه نقشهٔ سایت را به گوگل معرفی نمی‌کند، یعنی
       گوگل باید همهٔ صفحه‌ها را خودش پیدا می‌کرد. */
    /* ---------------- نبضِ سرویس ----------------
       اگر سرویس بیفتد، از بیرون کسی خبردار نمی‌شود تا وقتی یک کاربر
       زنگ بزند. این آدرس همان چیزی است که نگهبانِ سرور (ops.sh) هر
       چند دقیقه می‌پرسد: اگر جواب ۲۰۰ بود یعنی هم سرویس بالاست و هم
       دیتابیس باز می‌شود.

       عمداً هیچ چیزِ به‌دردِ کسی در آن نیست — نه نسخه، نه نامِ
       کارتابل‌ها، نه شمارِ کاربر. فقط «آره». */
    if (p === '/healthz') {
      let db = false;
      try { db = !!(await env.DB.prepare('SELECT 1 AS a').first()); } catch (e) { db = false; }
      return json({ ok: db, db: db }, db ? 200 : 503);
    }

    /* پنل مدیریت دیگر دکمه‌ای در صفحه ندارد؛ فقط با زدن همین آدرس
       باز می‌شود. همان index.html داده می‌شود و خودِ صفحه پنل را
       بالا می‌آورد. */
    if (/^\/admin\/?$/.test(p)) {
      const res = await env.ASSETS.fetch(assetReq(req, '/'));
      return withSecurity(new Response(await res.text(), {
        headers: { 'Content-Type': 'text/html; charset=utf-8',
                   'X-Robots-Tag': 'noindex, nofollow',
                   'Cache-Control': 'no-store' } }));
    }

    /* کارتابل ماهانهٔ مدیر IT روی /siamak — صفحه‌ای جدا از فروشگاه، با قفل
       ورود خودش. اینجا کدی لازم ندارد: فایل‌های public پیش از رسیدن به این
       کد از لبهٔ کلادفلر سرو می‌شوند، پس /siamak خودش به /siamak/ می‌رود و
       public/siamak/index.html را می‌دهد. (مسیری مثل /admin کد می‌خواهد چون
       فایلی به آن اسم وجود ندارد و باید index.html فروشگاه را برگرداند.)
       هدر noindex آن در public/_headers است و خط Disallow پایین‌تر در
       robots.txt. دادهٔ کارتابل هیچ‌وقت به سرور نمی‌رسد. */

    /* تأیید مالکیت در سرچ کنسول گوگل.
       صفحهٔ اول مستقیم از لبهٔ کلادفلر سرو می‌شود و به این کد نمی‌رسد، پس
       روش «تگ متا» از اینجا شدنی نیست. روش «فایل HTML» شدنی است: کد را در
       پنل می‌گذارید و همین‌جا فایلش ساخته می‌شود — بدون استقرار تازه. */
    if (/^\/google[A-Za-z0-9_-]+\.html$/.test(p)) {
      /* هرچه در پنل گذاشته شده باشد را می‌فهمیم: نام فایل، بدون پسوند،
         با یا بدون google، حتی کل نشانی که از مرورگر کپی شده باشد. */
      const raw = String(await getSetting(env, 'gscToken', '')).trim();
      const tok = ((raw.match(/google([A-Za-z0-9_-]+)/) || [, ''])[1] ||
                   (/^[A-Za-z0-9_-]+$/.test(raw) ? raw : ''));
      if (tok && p === `/google${tok}.html`)
        return new Response(`google-site-verification: google${tok}.html`,
          { headers: { 'Content-Type': 'text/html; charset=utf-8' } });
      return new Response('not found', { status: 404 });
    }

    if (p === '/robots.txt') {
      /* دامنهٔ خودِ همین سایت — هر کدام sitemap خودش را می‌دهد. یک
         robots مشترک یعنی sltech.ir نقشهٔ فروشگاه را تبلیغ می‌کرد.

         کارتابل‌ها این‌جا نام برده نمی‌شوند: صفحه‌شان خودش سرصفحهٔ
         «noindex, nofollow» دارد، و فهرست کردنشان در یک فایلِ عمومی
         هم ناقص می‌شد (هر کارتابلِ تازه‌ای از قلم می‌افتاد) و هم
         نامشان را به هر کسی می‌گفت. */
      const base = siteBase(env, url, site);
      const rules = site === 'panel'
        ? 'Disallow: /api/\nDisallow: /login\nDisallow: /admin.planer\n'
        : 'Disallow: /api/\nDisallow: /admin\n';
      return new Response(
        `User-agent: *\nAllow: /\n${rules}\n` +
        `Sitemap: ${base}/sitemap.xml\n`,
        { headers: { 'Content-Type': 'text/plain; charset=utf-8', 'Cache-Control': 'max-age=3600' } });
    }

    /* ---------------- فیدِ مقاله‌ها ----------------
       بخشِ مقاله‌ها راهِ دنبال کردن نداشت: کسی که یک نوشته را می‌پسندید
       هیچ راهی نداشت جز اینکه هر چند وقت خودش سر بزند. فید همان راه
       است، و برای موتورها هم یک مسیرِ کشفِ دیگر کنارِ نقشهٔ سایت.

       پیش از سرو شدنِ فایل‌های ثابت می‌آید، وگرنه «.xml» از این شاخه
       رد می‌شود و ۴۰۴ می‌گیرد. */
    if (p === '/maghale/feed.xml' && site !== 'shop' && env.DB) {
      const base = siteBase(env, url, site);
      const x = t => String(t == null ? '' : t)
        .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
      const rows = await all(env,
        `SELECT slug, title, excerpt, created, updated FROM sl_articles
          WHERE published=1 ORDER BY created DESC LIMIT 30`).catch(() => []);
      const rfc = t => new Date(Number(t) || Date.now()).toUTCString();
      const body = '<?xml version="1.0" encoding="UTF-8"?>\n' +
        '<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom"><channel>' +
        `<title>مقاله‌های کارتابل ماهانه SLTech</title>` +
        `<link>${x(base)}/maghale/</link>` +
        `<description>نوشته‌هایی دربارهٔ برنامهٔ ماهانه، چک‌لیستِ کار و نظم دادن به کارهای تکرارشونده.</description>` +
        `<language>fa-ir</language>` +
        `<atom:link href="${x(base)}/maghale/feed.xml" rel="self" type="application/rss+xml"/>` +
        (rows.length ? `<lastBuildDate>${rfc(Math.max(...rows.map(r => r.updated || r.created)))}</lastBuildDate>` : '') +
        rows.map(r => '<item>' +
          `<title>${x(r.title)}</title>` +
          `<link>${x(base)}/maghale/${x(r.slug)}/</link>` +
          `<guid isPermaLink="true">${x(base)}/maghale/${x(r.slug)}/</guid>` +
          `<pubDate>${rfc(r.created)}</pubDate>` +
          (r.excerpt ? `<description>${x(r.excerpt)}</description>` : '') +
          '</item>').join('') +
        '</channel></rss>';
      const tag = await etagOf(body);
      const same = notModified(req, tag);
      if (same) return withSecurity(same);
      return withSecurity(new Response(body, { headers: {
        'Content-Type': 'application/rss+xml; charset=utf-8',
        'Cache-Control': 'public, max-age=900', 'ETag': tag } }));
    }

    if (p === '/sitemap.xml') {
      /* دامنهٔ خودِ همین سایت، نه همیشه فروشگاه: نقشهٔ sltech.ir پیش
         از این آدرس‌های sensacare.ir را فهرست می‌کرد — یعنی یک دامنه
         صفحه‌های دامنهٔ دیگر را به گوگل معرفی می‌کرد. */
      const base = siteBase(env, url, site);
      const esc = t => String(t).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
      const day = t => new Date(t || Date.now()).toISOString().slice(0, 10);
      const enc0 = t => encodeURIComponent(String(t));
      const urls = [`<url><loc>${base}/</loc><changefreq>daily</changefreq><priority>1.0</priority></url>`];
      /* دامنهٔ پنل: خودِ صفحهٔ معرفی و صفحهٔ هر شغل. کارتابل‌ها و
         صفحهٔ ورود noindex‌اند و جایی در نقشه ندارند. */
      if (site === 'panel' || site === 'both') {
        urls.push(`<url><loc>${base}/maghale/</loc><changefreq>weekly</changefreq>` +
                  `<priority>0.6</priority></url>`);
        for (const a of await all(env,
          'SELECT slug, updated FROM sl_articles WHERE published=1').catch(() => []))
          urls.push(`<url><loc>${base}/maghale/${enc0(a.slug)}/</loc>` +
                    `<lastmod>${day(a.updated)}</lastmod><priority>0.7</priority></url>`);
      }
      if (site === 'panel' || site === 'both')
        for (const j of jobList())
          urls.push(`<url><loc>${base}/kar/${j.id}/</loc><changefreq>monthly</changefreq>` +
                    `<priority>0.8</priority></url>`);
      if (site !== 'panel') try {
        const enc = t => encodeURIComponent(String(t));
        for (const pr of await all(env, 'SELECT id FROM products WHERE active=1'))
          urls.push(`<url><loc>${base}/p/${enc(pr.id)}</loc><changefreq>weekly</changefreq>` +
                    `<priority>0.8</priority></url>`);
        for (const c of await all(env, 'SELECT id FROM categories ORDER BY pos'))
          urls.push(`<url><loc>${base}/c/${enc(c.id)}</loc><changefreq>weekly</changefreq>` +
                    `<priority>0.9</priority></url>`);
        for (const a of await all(env, 'SELECT slug,created FROM articles WHERE published=1'))
          urls.push(`<url><loc>${base}/a/${enc(a.slug)}</loc><lastmod>${day(a.created)}</lastmod>` +
                    `<changefreq>monthly</changefreq><priority>0.7</priority></url>`);
        for (const g of await all(env, 'SELECT slug,updated FROM pages'))
          urls.push(`<url><loc>${base}/s/${enc(g.slug)}</loc><lastmod>${day(g.updated)}</lastmod>` +
                    `<changefreq>yearly</changefreq><priority>0.3</priority></url>`);
      } catch (e) { /* دیتابیس نبود؟ دست‌کم صفحهٔ اصلی را بده */ }
      return new Response(
        `<?xml version="1.0" encoding="UTF-8"?>\n<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">\n${urls.join('\n')}\n</urlset>`,
        { headers: { 'Content-Type': 'application/xml; charset=utf-8', 'Cache-Control': 'max-age=3600' } });
    }

    /* ---------------- صفحهٔ پنل ادمین ----------------
       با و بی اسلشِ آخر، هر دو. آدرسش نقطه دارد تا با هیچ کارتابلی
       اشتباه نشود و هیچ‌وقت هم در فهرستِ گوگل نمی‌رود. */
    /* نشانیِ قبلیِ همین صفحه — روی دامنهٔ پنل به «/login» می‌رود.
       روی دامنهٔ فروشگاه هیچ‌کاری نمی‌کند: ورودِ پنل آن‌جا وجود ندارد و
       نباید کسی را به دامنهٔ دیگر ببرد. */
    if ((p === ADMIN_PAGE_OLD || p === ADMIN_PAGE_OLD + '/') && req.method === 'GET'
        && site !== 'shop') {
      const next = new URL(req.url);
      next.pathname = ADMIN_PAGE;
      return Response.redirect(next.toString(), 301);
    }

    /* ورودِ پنل فقط روی دامنهٔ پنل. پیش از این روی دامنهٔ فروشگاه ۳۰۱
       می‌خورد به sltech.ir — یک پرشِ بین دو سایت که نباید باشد. */
    if ((p === ADMIN_PAGE || p === ADMIN_PAGE + '/') && req.method === 'GET'
        && site !== 'shop') {
      const res = await env.ASSETS.fetch(assetReq(req, '/_t/admin.tpl'));
      /* پنلِ مدیریت هم از همان پاره‌قالب‌ها استفاده می‌کند — فعلاً فقط
         ارقامِ فارسی — پس مثلِ صفحهٔ کارتابل از withParts رد می‌شود. */
      /* همان سبک‌سازیِ صفحهٔ کارتابل: پنل ادمین ۲۸۸ کیلوبایت بود و
         همه‌اش هر بار از نو می‌آمد. */
      const adminHtml = res.ok
        ? await liftAssets(await withParts(env, req, await res.text()), 'admin')
        : null;
      if (adminHtml) {
        const tag = await etagOf(adminHtml);
        const same = notModified(req, tag);
        if (same) return withSecurity(same, await pageCsp(adminHtml));
        return withSecurity(new Response(adminHtml, { headers: {
          'Content-Type': 'text/html; charset=utf-8',
          'Cache-Control': PAGE_CACHE,
          'ETag': tag,
          'X-Robots-Tag': 'noindex, nofollow' } }), await pageCsp(adminHtml));
      }
    }

    /* ---------------- مانیفستِ برنامهٔ اندروید ----------------
       /siamak/app.webmanifest — چون پسوند دارد، از شاخهٔ صفحهٔ کارتابل
       (که فقط آدرسِ بی‌پسوند را می‌گیرد) رد می‌شود و باید پیش از
       فایل‌های ثابت بیاید، وگرنه ۴۰۴ می‌گیرد. */
    /* ---------------- CSSِ بیرون‌کشیده ----------------
       نامِ فایل از روی محتوایش ساخته شده، پس اگر محتوا عوض شود نام هم
       عوض می‌شود و مرورگر خودش نسخهٔ تازه را می‌گیرد. به همین دلیل
       «immutable» و یک‌ساله است: هیچ‌وقت لازم نیست دوباره بپرسد.

       اگر سرور تازه بالا آمده و هنوز هیچ کارتابلی باز نشده، نقشه خالی
       است؛ یک بار صفحه را می‌سازیم تا پر شود. بی این، رفرشِ کسی که
       صفحه‌اش از قبل باز بوده، CSS نمی‌گرفت. */
    if ((m === 'GET' || m === 'HEAD') && /^\/_a\/[A-Za-z0-9._-]+\.(css|js)$/.test(p)) {
      const name = p.slice(4);
      const store = name.endsWith('.css') ? CSS_BLOBS : JS_BLOBS;
      let body = store.get(name);
      if (body === undefined && env.DB) {
        for (const pn of await allPanels(env).catch(() => [])) {
          await renderPanelPage(env, req, pn).catch(() => null);
          body = store.get(name);
          if (body !== undefined) break;
        }
      }
      if (body === undefined) return new Response('نیست', { status: 404,
        headers: { 'Content-Type': 'text/plain; charset=utf-8' } });
      const tag = await etagOf(body);
      const same = notModified(req, tag);
      if (same) return withSecurity(same);
      return withSecurity(new Response(body, { headers: {
        'Content-Type': (name.endsWith('.css') ? 'text/css' : 'text/javascript') + '; charset=utf-8',
        'Cache-Control': 'public, max-age=31536000, immutable',
        'ETag': tag } }));
    }

    /* ---------- /favicon.ico ----------
       صفحه‌ها نشانهٔ خودشان را با <link rel="icon"> می‌دهند، ولی
       مرورگرها، خزنده‌ها و بعضی خواننده‌های RSS این مسیر را جدا و
       بی‌توجه به HTML صدا می‌زنند — و تا امروز ۴۰۴ می‌گرفتند. یک
       تغییرِ مسیر به نشانهٔ واقعی، به‌جای یک فایلِ تکراریِ دیگر در
       مخزن.

       فقط برای دامنهٔ sltech: فروشگاه نشانهٔ فایلی ندارد و نشانی به
       فایلی که نیست، از ۴۰۴ هم بدتر است. */
    if (req.method === 'GET' && p === '/favicon.ico' && site !== 'shop')
      return withSecurity(new Response(null, { status: 301, headers: {
        Location: '/favicon-sl.4.png',
        'Cache-Control': 'public, max-age=86400' } }));

    /* مانیفستِ خودِ برنامه، بی‌بند به هیچ کارتابلی — پوستهٔ اندروید از
       همین ساخته می‌شود. چرایش در siteManifest توضیح داده شده. */
    if (req.method === 'GET' && p === '/app.webmanifest' && site !== 'shop')
      return withSecurity(new Response(JSON.stringify(siteManifest()), {
        headers: { 'Content-Type': 'application/manifest+json; charset=utf-8',
                   'Cache-Control': 'public, max-age=3600' } }));

    if (req.method === 'GET' && /^\/[A-Za-z0-9_-]+\/app\.webmanifest$/.test(p) && env.DB) {
      const panel = await panelBySlug(env, p.split('/')[1]).catch(() => null);
      if (panel && !panel.disabled)
        return withSecurity(new Response(JSON.stringify(appManifest(panel)), {
          headers: { 'Content-Type': 'application/manifest+json; charset=utf-8',
                     'Cache-Control': 'no-cache',
                     'X-Robots-Tag': 'noindex, nofollow' } }));
    }

    /* ---------------- مقاله‌های دامنهٔ پنل ----------------
       فهرست و خودِ مقاله. «/a/» مالِ فروشگاه است و روی این دامنه به
       خانه می‌رود، پس نشانیِ جدا لازم بود. */
    if (m === 'GET' && site !== 'shop' && /^\/maghale(\/[a-z0-9-]*)?\/?$/.test(p) && env.DB) {
      const base = siteBase(env, url, site);
      const mA = /^\/maghale\/([a-z0-9-]+)\/?$/.exec(p);
      if (mA) {
        if (!p.endsWith('/')) return Response.redirect(new URL(p + '/', req.url).toString(), 301);
        const row = await one(env,
          `SELECT *, length(body) AS size FROM sl_articles
            WHERE slug=? AND published=1`, mA[1]).catch(() => null);
        if (!row) return withSecurity(new Response(panelNotFoundPage(), { status: 404,
          headers: { 'Content-Type': 'text/html; charset=utf-8',
                     'X-Robots-Tag': 'noindex, nofollow' } }));
        /* چند نوشتهٔ دیگر، تا صفحه به دیوار ختم نشود */
        const others = await all(env,
          `SELECT slug, title, excerpt, created, length(body) AS size FROM sl_articles
            WHERE published=1 AND slug<>? ORDER BY created DESC LIMIT 2`,
          mA[1]).catch(() => []);
        const html = slArticlePage(row, base, others);
        const tag = await etagOf(html);
        const same = notModified(req, tag);
        if (same) return withSecurity(same, await pageCsp(html));
        return withSecurity(new Response(html, { headers: {
          'Content-Type': 'text/html; charset=utf-8',
          'Cache-Control': 'public, max-age=600', 'ETag': tag } }), await pageCsp(html));
      }
      if (p !== '/maghale/') return Response.redirect(new URL('/maghale/', req.url).toString(), 301);
      const rows = await all(env,
        `SELECT slug, title, excerpt, created, length(body) AS size FROM sl_articles
          WHERE published=1 ORDER BY created DESC LIMIT 60`).catch(() => []);
      const html = slListPage(rows, base);
      const tag = await etagOf(html);
      const same = notModified(req, tag);
      if (same) return withSecurity(same, await pageCsp(html));
      return withSecurity(new Response(html, { headers: {
        'Content-Type': 'text/html; charset=utf-8',
        'Cache-Control': 'public, max-age=300', 'ETag': tag } }), await pageCsp(html));
    }

    /* ---------------- صفحهٔ شغل ----------------
       چک‌لیستِ هر شغل از قبل در kartabl-jobs.js بود ولی هیچ صفحه‌ای
       نداشت، پس گوگل از کلِ این دامنه فقط یک صفحه می‌دید. حالا هر
       شغل صفحهٔ خودش را دارد، ساخته‌شده از همان داده. */
    const jobRoute = /^\/kar\/([a-z]+)\/?$/.exec(p);
    if (jobRoute && m === 'GET' && site !== 'shop') {
      const id = jobRoute[1];
      if (!hasJobPage(id)) return withSecurity(new Response(panelNotFoundPage(), {
        status: 404, headers: { 'Content-Type': 'text/html; charset=utf-8',
                                'X-Robots-Tag': 'noindex, nofollow' } }));
      /* بی اسلشِ آخر، همان صفحه با دو نشانی در فهرستِ گوگل می‌نشیند */
      if (!p.endsWith('/')) return Response.redirect(new URL(p + '/', req.url).toString(), 301);
      /* سه مقالهٔ تازه، تا صفحهٔ شغلی بن‌بست نباشد */
      const reads = env.DB ? await all(env,
        `SELECT slug, title, excerpt FROM sl_articles
          WHERE published=1 ORDER BY created DESC LIMIT 3`).catch(() => []) : [];
      const html = jobPage(id, siteBase(env, url, site), reads);
      const tag = await etagOf(html);
      const same = notModified(req, tag);
      if (same) return withSecurity(same);
      return withSecurity(new Response(html, { headers: {
        'Content-Type': 'text/html; charset=utf-8',
        'Cache-Control': 'public, max-age=900',
        'ETag': tag } }));
    }

    /* ---------------- صفحهٔ کارتابل ----------------
       آدرسِ هر کارتابل از فهرستِ دیتابیس می‌آید و صفحه‌اش همان‌جا از قالب
       ساخته می‌شود. این باید پیش از سرو کردنِ فایل‌های ثابت بیاید، وگرنه
       آدرسِ ناموجود به صفحهٔ فروشگاه می‌افتد. */
    if (!p.startsWith('/api/') && req.method === 'GET' && !/\.[a-z0-9]{2,5}$/i.test(p)) {
      const slug = p.replace(/^\/+|\/+$/g, '');
      if (slug && !slug.includes('/') && env.DB) {
        const panel = await panelBySlug(env, slug).catch(() => null);
        /* فقط روی دامنهٔ پنل. تا پیش از این، همین نشانی روی دامنهٔ
           فروشگاه با ۳۰۱ به sltech.ir می‌رفت؛ حالا نمی‌رود — این دو
           سایت از هیچ مسیری به هم وصل نمی‌شوند. روی فروشگاه این آدرس
           مثل هر نشانیِ ناموجودِ دیگرِ فروشگاه رفتار می‌کند. */
        if (panel && site !== 'shop') {
          /* بدون اسلشِ آخر، آدرس‌های نسبی داخل صفحه یک پله بالاتر می‌افتند */
          if (!p.endsWith('/')) return Response.redirect(new URL(p + '/', req.url).toString(), 301);
          /* غیرفعال: داده سرِ جایش است، ولی در باز نمی‌شود. یک صفحهٔ
             روشن بهتر از ۴۰۴ است، وگرنه صاحبش خیال می‌کند کارتابلش
             پاک شده. */
          if (panel.disabled) return withSecurity(new Response(disabledPanelPage(panel), {
            status: 403,
            headers: { 'Content-Type': 'text/html; charset=utf-8',
                       'Cache-Control': 'no-store',
                       'X-Robots-Tag': 'noindex, nofollow' } }));
          const html = await renderPanelPage(env, req, panel);
          if (html) {
            /* کارتابلِ نمایشی: نشست را همین‌جا می‌دهیم، نه با یک ورودِ
               جداگانه از داخلِ صفحه. آن راه یعنی صفحه یک بار بی‌نشست
               بالا می‌آمد، وارد می‌شد و خودش را دوباره باز می‌کرد —
               دو بار بارگذاری و یک پرشِ دیدنی، برای کسی که فقط آمده
               ببیند. این‌طور در همان درخواستِ اول باز است. */
            let demoCookie = null;
            if (isDemo(panel) && !(await readSession(env, panel, req)))
              demoCookie = cookieHeader(panel, await makeSession(env, panel, 1, req), 1);

            const tag = await etagOf(html);
            const same = demoCookie ? null : notModified(req, tag);
            if (same) return withSecurity(same, await pageCsp(html));
            const h = {
              'Content-Type': 'text/html; charset=utf-8',
              'Cache-Control': PAGE_CACHE,
              'ETag': tag,
              'X-Robots-Tag': 'noindex, nofollow' };
            if (demoCookie) h['Set-Cookie'] = demoCookie;
            return withSecurity(new Response(html, { headers: h }), await pageCsp(html));
          }
        }
      }
    }

    if (!p.startsWith('/api/')) {
      /* اگر تنظیم فایل‌های سایت به ورکر نرسیده باشد، به‌جای خطای گنگ ۱۱۰۱
         یک پیام روشن بده تا معلوم شود ایراد از کجاست. */
      if (!env.ASSETS) return new Response(
        'فایل‌های سایت به ورکر وصل نشده‌اند (ASSETS). خط assets در wrangler.toml ' +
        'باید بالاتر از همهٔ [بخش]ها باشد، وگرنه داخل بخش قبلی حساب می‌شود.',
        { status: 500, headers: { 'Content-Type': 'text/plain; charset=utf-8' } });
      /* روی دامنهٔ پنل حتی یک قلم از فروشگاه هم نباید سرو شود. تنها
         فایل‌های ثابتِ مشترک (نشان، فونت، اسکریپت، آیکن) اجازه دارند؛
         هر مسیرِ صفحه‌مانندی که به این‌جا رسیده یعنی وجود ندارد. */
      if (site === 'panel' && !/\.[a-z0-9]{2,5}$/i.test(p))
        return withSecurity(new Response(panelNotFoundPage(), { status: 404,
          headers: { 'Content-Type': 'text/html; charset=utf-8',
                     'X-Robots-Tag': 'noindex, nofollow' } }));
      try {
        const res = withSecurity(await env.ASSETS.fetch(req));
        /* آدرس اشتباه یا لینک خراب، صفحهٔ سفید کلادفلر را نشان می‌داد.
           به‌جایش خودِ فروشگاه باز می‌شود تا بازدیدکننده گم نشود — ولی
           با کد ۴۰۴، تا گوگل آن را صفحهٔ واقعی حساب نکند. روی دامنهٔ
           پنل این اتفاق نمی‌افتد (شرطِ بالا)، چون صفحهٔ آن یکی سایت
           است. */
        if (res.status === 404 && req.method === 'GET' && !/\.[a-z0-9]{2,5}$/i.test(p)) {
          if (site === 'panel') return withSecurity(new Response(panelNotFoundPage(),
            { status: 404, headers: { 'Content-Type': 'text/html; charset=utf-8',
                                      'X-Robots-Tag': 'noindex, nofollow' } }));
          const home = await env.ASSETS.fetch(assetReq(req, '/'));
          if (home.ok) return withSecurity(new Response(await home.text(), { status: 404,
            headers: { 'Content-Type': 'text/html; charset=utf-8' } }));
        }
        return res;
      }
      catch (e) { return new Response('خطا در خواندن فایل‌های سایت: ' + e.message,
        { status: 500, headers: { 'Content-Type': 'text/plain; charset=utf-8' } }); }
    }
    if (!env.DB) return bad('دیتابیس D1 وصل نشده است. wrangler.toml را بررسی کنید.', 500);

    /* DELETE هم بدنه دارد: تأییدِ حذف داخلش می‌آید. بدون این، تأیید
       هیچ‌وقت به سرور نمی‌رسید و حذف بی‌صدا رد می‌شد. */
    /* فشرده‌سازی بدنه‌اش خودِ فایل است، نه JSON. اگر این‌جا خوانده
       شود، جریان مصرف می‌شود و دستِ خودِ مسیر خالی می‌ماند. */
    const binBody = /\/squeeze$/.test(p);
    const body = (!binBody && ['POST', 'PATCH', 'PUT', 'DELETE'].includes(m))
      ? await req.json().catch(() => ({})) : {};

    try {
      /* ---------------- عمومی ---------------- */
      /* کارتابل‌ها — مدیر IT و مدیر مالی. بررسی ورودشان جداست و از کوکی
         خودشان می‌آید، نه از توکن پنل فروشگاه، پس پیش از بقیهٔ مسیرها
         جواب می‌گیرند. هر کدام کوکی و رمز خودش را دارد. */
      /* API را برنمی‌گردانیم، ۴۰۴ می‌دهیم: کوکیِ نشست به میزبان بسته
         است، پس یک درخواستِ ریدایرکت‌شده هم بی‌فایده بود — و ۳۰۱ روی
         POST بدنه را هم جاهایی می‌اندازد. صفحه‌ها که ریدایرکت می‌شوند،
         خودِ درخواست‌ها هم از همان‌جا به دامنهٔ درست می‌روند. */
      if (site === 'shop' && (p.startsWith('/api/admin.planer/') || p === '/api/admin.planer'))
        return bad('این بخش به دامنهٔ دیگری منتقل شده.', 404);

      if (p.startsWith('/api/admin.planer/'))
        return handleAdminPlaner(env, req, p.slice('/api/admin.planer'.length), m, body,
          { rateLimit, clientIp });

      if (p.startsWith('/api/')) {
        const seg = p.slice(5);
        const cut = seg.indexOf('/');
        if (cut > 0) {
          const panel = await panelByApi(env, seg.slice(0, cut)).catch(() => null);
          if (panel) {
            if (site === 'shop')
              return bad('این کارتابل به دامنهٔ دیگری منتقل شده.', 404);
            if (panel.disabled)
              return bad('این کارتابل موقتاً غیرفعال است. با مدیر سیستم تماس بگیرید.', 403);
            return handleKartabl(env, req, panel, seg.slice(cut), m, body,
              { rateLimit, clientIp, digest: DIGEST_HELPERS });
          }
        }
      }

      /* هرچه تا این‌جا رسیده و «/api/» است، مالِ فروشگاه است — روی
         دامنهٔ پنل جایی ندارد. جز «/api/sl/» که خودِ همین سایت است:
         فرمِ تماس و راه‌های تماسِ صفحهٔ اصلی از آن‌جا می‌آیند. */
      if (site === 'panel' && p.startsWith('/api/') && !p.startsWith('/api/sl/'))
        return bad('این مسیر مالِ فروشگاه است، نه پنل.', 404);

      if (p === '/api/bootstrap') {
        /* صفحهٔ اصلی مستقیم از لبهٔ کلادفلر سرو می‌شود و به این کد نمی‌رسد،
           پس بازدید را از همین درخواست می‌شماریم که هر بار باز شدن سایت
           یک‌بار صدا زده می‌شود. */
        ctx.waitUntil(countVisit(env, 'home', '/'));
        await seedIfEmpty(env);
        return json({
          ok: true,
          categories: await all(env, 'SELECT * FROM categories ORDER BY pos'),
          products: await withImages(env, await all(env, 'SELECT * FROM products WHERE active=1 ORDER BY pos')),
          menu: await buildMenu(env),
          articles: await all(env, 'SELECT id,slug,title,excerpt,cover,created FROM articles WHERE published=1 ORDER BY created DESC'),
          pages: await all(env, 'SELECT slug,title FROM pages'),
          settings: {
            freeOver: await getSetting(env, 'freeOver', 500000),
            shopName: await getSetting(env, 'shopName', 'سِنسا'),
            telegram: await getSetting(env, 'telegram', 'siamak_la'),
            shipExpress: await getSetting(env, 'shipExpress', 400000),
            shipPost: await getSetting(env, 'shipPost', 250000),
            shipZones: await getSetting(env, 'shipZones', { z1: 250000, z2: 320000, z3: 400000 }),
            trust: await getSetting(env, 'trust', {}),
            card: await getSetting(env, 'card', { number: '', holder: '', bank: '' }),
            contact: await getSetting(env, 'contact', { phone: '', email: '', hours: '' }),
            hero: await getSetting(env, 'hero', {}),
            texts: await getSetting(env, 'texts', {}),
            packMin: await getSetting(env, 'packMin', 3),
            packPct: await getSetting(env, 'packPct', 10),
            refOn: !!(await getSetting(env, 'refOn', false)),
            refFriend: await getSetting(env, 'refFriend', 50000),
            refReward: await getSetting(env, 'refReward', 50000),
            ratings: await ratingMap(env),
            articleProducts: Object.fromEntries(
              (await all(env, 'SELECT slug, ids FROM article_products')).map(r => [r.slug, r.ids || ''])),
            loginEnabled: smsReady(env) || Object.keys(await botLoginOptions(env)).length > 0,
            loginSms: smsReady(env),
            botLogin: await botLoginOptions(env)
          }
        });
      }

      if (p.startsWith('/api/products/') && m === 'GET') {
        const r = await one(env, 'SELECT * FROM products WHERE id=?', p.split('/')[3]);
        if (!r) return bad('پیدا نشد', 404);
        return json((await withImages(env, [r]))[0]);
      }

      /* عکس یک محصول — با کش طولانی، چون نشانی‌اش با هر تغییر عوض می‌شود */
      if (p.startsWith('/api/img/') && m === 'GET') {
        const id = decodeURIComponent(p.split('/')[3]);
        const row = await one(env, 'SELECT data FROM product_images WHERE product_id=?', id);
        const mm = row && /^data:(image\/[a-z+]+);base64,(.+)$/s.exec(row.data || '');
        if (!mm) return new Response('not found', { status: 404 });
        const bin = Uint8Array.from(atob(mm[2]), c => c.charCodeAt(0));
        return new Response(bin, { headers: {
          'Content-Type': mm[1],
          'Cache-Control': 'public, max-age=31536000, immutable',
          'Access-Control-Allow-Origin': '*'
        } });
      }
      if (p.startsWith('/api/articles/') && m === 'GET') {
        const slug = p.split('/')[3];
        const a = await one(env, 'SELECT * FROM articles WHERE slug=? AND published=1', slug);
        if (!a) return bad('پیدا نشد', 404);
        ctx.waitUntil(run(env, 'UPDATE articles SET views=views+1 WHERE id=?', a.id));
        return json(a);
      }
      if (p.startsWith('/api/pages/') && m === 'GET') {
        const r = await one(env, 'SELECT * FROM pages WHERE slug=?', p.split('/')[3]);
        return r ? json(r) : bad('پیدا نشد', 404);
      }

      /* ---------------- احراز هویت ---------------- */
      if (p === '/api/auth/request' && m === 'POST') {
        if (!smsReady(env))
          return bad('ورود با شمارهٔ موبایل فعلاً در دسترس نیست. برای ثبت سفارش نیازی به ورود نیست.', 503);
        const phone = String(body.phone || '').trim();
        if (!/^09\d{9}$/.test(phone)) return bad('شمارهٔ موبایل معتبر نیست');
        const prev = await one(env, 'SELECT sent FROM otps WHERE phone=?', phone);
        if (prev && Date.now() - prev.sent < 60000)
          return bad('یک دقیقه صبر کنید و دوباره تلاش کنید', 429);

        const code = rnd6();
        await run(env, `INSERT INTO otps(phone,code,expires,tries,sent) VALUES(?,?,?,0,?)
          ON CONFLICT(phone) DO UPDATE SET code=excluded.code,expires=excluded.expires,tries=0,sent=excluded.sent`,
          phone, code, Date.now() + 5 * 60000, Date.now());

        const sent = await sendSMS(env, phone, code);
        if (!sent) {
          await run(env, 'DELETE FROM otps WHERE phone=?', phone);
          return bad('پیامک ارسال نشد. کمی بعد دوباره تلاش کنید.', 502);
        }
        const known = !!(await one(env, 'SELECT 1 AS x FROM users WHERE phone=?', phone));
        return json({ ok: true, sent: true, known });
      }

      /* --- ورود با ربات: مرحلهٔ ۱، ساختن یک کد یک‌بارمصرف --- */
      if (p === '/api/auth/bot/start' && m === 'POST') {
        const opts = await botLoginOptions(env);
        if (!Object.keys(opts).length) return bad('ورود با ربات فعال نیست', 503);
        const nonce = rndNonce();
        await run(env, 'INSERT INTO bot_logins(nonce,created,status) VALUES(?,?,?)',
          nonce, Date.now(), 'pending');
        ctx.waitUntil(run(env, 'DELETE FROM bot_logins WHERE created < ?', Date.now() - 30 * 60000));
        const links = {};
        if (opts.telegram) links.telegram = `https://t.me/${opts.telegram}?start=${nonce}`;
        if (opts.bale) links.bale = `https://ble.ir/${opts.bale}?start=${nonce}`;
        return json({ ok: true, nonce, links });
      }

      /* --- ورود با ربات: مرحلهٔ ۲، سایت می‌پرسد تمام شد یا نه --- */
      if (p === '/api/auth/bot/check' && m === 'GET') {
        const nonce = url.searchParams.get('nonce') || '';
        const row = await one(env, 'SELECT * FROM bot_logins WHERE nonce=?', nonce);
        if (!row) return bad('این درخواست منقضی شده است', 410);
        if (Date.now() - row.created > 10 * 60000) {
          await run(env, 'DELETE FROM bot_logins WHERE nonce=?', nonce);
          return bad('این درخواست منقضی شده است', 410);
        }
        if (row.status !== 'ready' || !row.phone) return json({ ok: true, status: 'pending' });

        await run(env, 'DELETE FROM bot_logins WHERE nonce=?', nonce);
        let u = await one(env, 'SELECT * FROM users WHERE phone=?', row.phone);
        if (!u) {
          await run(env, 'INSERT INTO users(phone,name,created,last_login) VALUES(?,?,?,?)',
            row.phone, row.name || '', Date.now(), Date.now());
          u = await one(env, 'SELECT * FROM users WHERE phone=?', row.phone);
        } else {
          await run(env, 'UPDATE users SET last_login=? WHERE phone=?', Date.now(), row.phone);
        }
        return json({ ok: true, status: 'ready', user: u,
          token: await sign(env, { phone: row.phone }, 24 * 30) });
      }

      if (p === '/api/auth/verify' && m === 'POST') {
        const phone = String(body.phone || '').trim();
        const code = String(body.code || '').trim();
        const row = await one(env, 'SELECT * FROM otps WHERE phone=?', phone);
        if (!row || row.expires < Date.now()) return bad('کد منقضی شده است');
        if (row.tries >= 5) return bad('تلاش بیش از حد', 429);
        if (row.code !== code) {
          await run(env, 'UPDATE otps SET tries=tries+1 WHERE phone=?', phone);
          return bad('کد درست نیست');
        }
        await run(env, 'DELETE FROM otps WHERE phone=?', phone);
        let u = await one(env, 'SELECT * FROM users WHERE phone=?', phone);
        if (!u) {
          await run(env, 'INSERT INTO users(phone,name,created,last_login) VALUES(?,?,?,?)',
            phone, body.name || '', Date.now(), Date.now());
          u = await one(env, 'SELECT * FROM users WHERE phone=?', phone);
        } else {
          await run(env, 'UPDATE users SET last_login=? WHERE phone=?', Date.now(), phone);
          if (body.name) await run(env, 'UPDATE users SET name=? WHERE phone=?', body.name, phone);
        }
        return json({ ok: true, token: await sign(env, { phone }), user: u });
      }

      if (p === '/api/me') {
        const s = await asUser(env, req);
        if (!s) return bad('unauthorized', 401);
        if (m === 'GET') {
          const u = await one(env, 'SELECT * FROM users WHERE phone=?', s.phone);
          const orders = await all(env, 'SELECT * FROM orders WHERE phone=? ORDER BY created DESC', s.phone);
          for (const o of orders)
            o.items = await all(env, 'SELECT * FROM order_items WHERE order_id=?', o.id);
          return json({ user: u, orders });
        }
        if (m === 'PATCH') {
          await run(env, `UPDATE users SET name=COALESCE(?,name),city=COALESCE(?,city),
            address=COALESCE(?,address),postal=COALESCE(?,postal) WHERE phone=?`,
            body.name ?? null, body.city ?? null, body.address ?? null, body.postal ?? null, s.phone);
          return json({ ok: true });
        }
      }

      /* کد معرفیِ خودِ کاربر و اعتبارش. ورود لازم است، پس کسی نمی‌تواند
         کد دیگری را بخواند. شمارهٔ کسانی که دعوت شده‌اند هیچ‌جا برگردانده
         نمی‌شود — فقط تعدادشان. */
      /* فقط می‌گوید این کد وجود دارد یا نه و تخفیفش چقدر است — نه اینکه
         مال کیست. بدون این، کسی که با لینک دوستش آمده تا لحظهٔ ثبت
         سفارش نمی‌فهمد تخفیفی در کار هست، و همان‌جا می‌رود. */
      if (p === '/api/referral/check' && m === 'GET') {
        const rl = await rateLimit(env, 'refchk:' + clientIp(req), 30, 600);
        if (!rl.ok) return tooMany(rl);
        const cfg = await refSettings(env);
        const code = cleanRefCode(url.searchParams.get('code'));
        if (!cfg.on || !code) return json({ ok: false });
        const row = await one(env, 'SELECT 1 AS x FROM referrals WHERE code=?', code);
        return json({ ok: !!row, friend: row ? cfg.friend : 0 });
      }

      if (p === '/api/me/referral' && m === 'GET') {
        const s2 = await asUser(env, req);
        if (!s2) return bad('unauthorized', 401);
        const cfg = await refSettings(env);
        if (!cfg.on) return json({ on: false });
        const code = await refCodeFor(env, s2.phone);
        const host = env.PUBLIC_HOST || url.host;
        const stat = await one(env,
          `SELECT COUNT(*) used, COALESCE(SUM(rewarded),0) done
             FROM referral_uses WHERE referrer_phone=?`, s2.phone);
        return json({
          on: true, code,
          link: code ? `https://${host}/?ref=${code}` : '',
          credit: await creditOf(env, s2.phone),
          friend: cfg.friend, reward: cfg.reward,
          used: stat?.used || 0, done: stat?.done || 0
        });
      }

      /* ---------------- سفارش ---------------- */
      /* ---------- پرسش بی‌نام روی محصول ----------
         هیچ نام، شماره یا شناسه‌ای ذخیره نمی‌شود — فقط متن پرسش. تا وقتی
         مدیر تأیید نکند هم جایی نشان داده نمی‌شود، وگرنه صفحهٔ محصول
         می‌شد جای هر متنی. */
      if (p === '/api/questions' && m === 'POST') {
        const rl = await rateLimit(env, 'ask-q:' + clientIp(req), 5, 3600);
        if (!rl.ok) return tooMany(rl);
        const pid = String(body.product || '');
        const q = String(body.q || '').trim().slice(0, 500);
        if (q.length < 5) return bad('سؤالت را کامل‌تر بنویس');
        const pr = await one(env, 'SELECT n FROM products WHERE id=? AND active=1', pid);
        if (!pr) return bad('محصول پیدا نشد', 404);
        await run(env, 'INSERT INTO questions(product_id,q,created) VALUES(?,?,?)', pid, q, Date.now());
        ctx.waitUntil(notifyAdmins(env,
          `❓ <b>پرسش تازه</b>\nدربارهٔ: ${esc(pr.n)}\n\n${esc(q)}\n\nبرای جواب دادن به پنل سر بزنید.`)
          .catch(() => {}));
        return json({ ok: true });
      }

      /* سبد فقط برای کسی که خودش وارد شده نگه داشته می‌شود، و با ثبت
         سفارش پاک می‌شود. */
      if (p === '/api/cart/keep' && m === 'POST') {
        const sess = await asUser(env, req);
        if (!sess) return json({ ok: true });          /* مهمان؟ چیزی ذخیره نمی‌شود */
        const items = Array.isArray(body.items) ? body.items.slice(0, 30)
          .map(i => ({ id: String(i.id || '').slice(0, 60), q: Math.max(0, Math.min(20, Number(i.q) || 0)) }))
          .filter(i => i.id && i.q) : [];
        if (!items.length) { await run(env, 'DELETE FROM carts WHERE phone=?', sess.phone); return json({ ok: true }); }
        await run(env, `INSERT INTO carts(phone,items,updated,nudged) VALUES(?,?,?,0)
          ON CONFLICT(phone) DO UPDATE SET items=excluded.items, updated=excluded.updated, nudged=0`,
          sess.phone, JSON.stringify(items), Date.now());
        return json({ ok: true });
      }

      /* ---------- نظر و امتیاز ---------- */
      /* ---------- قیف فروش ----------
         تا حالا فقط بازدید صفحه‌ها شمرده می‌شد، پس معلوم نبود کسی که خرید
         نکرده کجا بی‌خیال شده. اینجا فقط «مرحله» ثبت می‌شود — نه نام کالا،
         نه شناسهٔ کاربر، نه شمارهٔ موبایل. همان قولی که به مشتری داده‌ایم. */
      if (p === '/api/ev' && m === 'POST') {
        const step = String(body.k || '');
        if (!['cart', 'checkout'].includes(step)) return json({ ok: true });
        const rl = await rateLimit(env, 'ev:' + clientIp(req), 60, 3600);
        if (!rl.ok) return json({ ok: true });   /* شمارش است، نه سفارش — خطا ندهیم */
        ctx.waitUntil(countVisit(env, 'step_' + step, '-'));
        return json({ ok: true });
      }

      /* ---------- دعوت به نوشتن نظر ----------
         با همان لینکی که بعد از تحویل در ربات رفته. توکن امضاشده است، پس
         بدون ورود هم معلوم است که این شخص واقعاً همین سفارش را گرفته. */
      if (p === '/api/review-invite' && m === 'GET') {
        const tk = await verify(env, url.searchParams.get('t') || '');
        if (!tk || !tk.rev) return bad('این لینک معتبر نیست یا تاریخش گذشته', 401);
        const o = await one(env, 'SELECT id, invoice, status FROM orders WHERE id=?', tk.rev);
        if (!o) return bad('سفارش پیدا نشد', 404);
        const items = await all(env,
          `SELECT i.product_id id, i.n, (d.order_id IS NOT NULL) done
             FROM order_items i
             LEFT JOIN review_done d ON d.order_id = i.order_id AND d.product_id = i.product_id
            WHERE i.order_id = ?`, o.id);
        return json({ ok: true, invoice: o.invoice || o.id, items });
      }

      if (p === '/api/reviews' && m === 'POST') {
        /* سفارش چندقلمی یعنی چند نظر پشت سر هم؛ با سقف ۳ تایی، نفر سوم
           به در بسته می‌خورد. همه‌شان هم تا تأیید مدیر جایی دیده نمی‌شوند. */
        const rl = await rateLimit(env, 'rev:' + clientIp(req), 8, 3600);
        if (!rl.ok) return tooMany(rl);
        const pid = String(body.product || '');
        const rating = Math.round(Number(body.rating) || 0);
        if (rating < 1 || rating > 5) return bad('امتیاز باید بین ۱ تا ۵ باشد');
        const text = String(body.body || '').trim().slice(0, 600);
        const pr = await one(env, 'SELECT n FROM products WHERE id=? AND active=1', pid);
        if (!pr) return bad('محصول پیدا نشد', 404);
        /* اگر با حساب خودش وارد شده و همین کالا را خریده، نشان «خریدار»
           می‌گیرد. شماره‌اش هیچ‌جا در نظر ذخیره نمی‌شود. */
        let buyer = 0, fromOrder = '';
        /* آمده از لینکِ پس از تحویل: خودِ لینک ثابت می‌کند که خریده. */
        if (body.t) {
          const tk = await verify(env, String(body.t));
          if (!tk || !tk.rev) return bad('این لینک معتبر نیست یا تاریخش گذشته', 401);
          const hit = await one(env,
            'SELECT 1 x FROM order_items WHERE order_id=? AND product_id=? LIMIT 1', tk.rev, pid);
          if (!hit) return bad('این کالا در آن سفارش نبوده', 403);
          const already = await one(env,
            'SELECT 1 x FROM review_done WHERE order_id=? AND product_id=?', tk.rev, pid);
          if (already) return bad('برای این کالا قبلاً نظر فرستاده‌ای. ممنون!', 409);
          buyer = 1; fromOrder = tk.rev;
        } else {
          try {
            const sess = await asUser(env, req);
            if (sess) {
              const hit = await one(env,
                `SELECT 1 x FROM order_items i JOIN orders o ON o.id=i.order_id
                  WHERE o.phone=? AND i.product_id=? LIMIT 1`, sess.phone, pid);
              if (hit) buyer = 1;
            }
          } catch (e) { /* نداشتنِ نشان، دلیل رد کردن نظر نیست */ }
        }
        await run(env, 'INSERT INTO reviews(product_id,rating,body,buyer,created) VALUES(?,?,?,?,?)',
          pid, rating, text, buyer, Date.now());
        if (fromOrder) await run(env,
          'INSERT OR IGNORE INTO review_done(order_id,product_id,created) VALUES(?,?,?)',
          fromOrder, pid, Date.now());
        ctx.waitUntil(notifyAdmins(env,
          `⭐ <b>نظر تازه</b> (${rating} از ۵)${buyer ? ' — خریدار' : ''}\nدربارهٔ: ${esc(pr.n)}` +
          (text ? `\n\n${esc(text)}` : '') + `\n\nبرای تأیید به پنل سر بزنید.`)
          .catch(() => {}));
        return json({ ok: true });
      }

      if (p.startsWith('/api/reviews/') && m === 'GET') {
        const pid = decodeURIComponent(p.split('/')[3]);
        const list = await all(env,
          `SELECT rating, body, buyer, created FROM reviews
            WHERE product_id=? AND published=1 ORDER BY created DESC LIMIT 30`, pid);
        const n = list.length;
        const avg = n ? Math.round(list.reduce((s, r) => s + r.rating, 0) / n * 10) / 10 : 0;
        return json({ ok: true, list, n, avg });
      }

      if (p.startsWith('/api/questions/') && m === 'GET') {
        const pid = decodeURIComponent(p.split('/')[3]);
        return json({ ok: true, list: await all(env,
          `SELECT q, a, created FROM questions
            WHERE product_id=? AND published=1 AND a IS NOT NULL AND a<>''
            ORDER BY created DESC LIMIT 20`, pid) });
      }

      /* ---------- خبرم کن وقتی موجود شد ----------
         هیچ راه تماسی از سایت گرفته نمی‌شود؛ مشتری در ربات دکمه می‌زند و
         خبر هم همان‌جا می‌آید. یعنی نه شماره‌ای ذخیره می‌شود نه ایمیلی. */
      if (p === '/api/restock/link' && m === 'POST') {
        const pid = String(body.product || '');
        const pr = await one(env, 'SELECT id FROM products WHERE id=? AND active=1', pid);
        if (!pr) return bad('محصول پیدا نشد', 404);
        const bots = await botLoginOptions(env);
        const links = {};
        if (bots.telegram) links.telegram = `https://t.me/${bots.telegram}?start=r_${pid}`;
        if (bots.bale) links.bale = `https://ble.ir/${bots.bale}?start=r_${pid}`;
        if (!Object.keys(links).length) return bad('فعلاً این امکان در دسترس نیست', 503);
        return json({ ok: true, links, code: 'r_' + pid });
      }

      /* مشتری کد را می‌زند و همان‌جا می‌بیند چقدر کم می‌شود. */
      if (p === '/api/coupon/check' && m === 'POST') {
        const rl = await rateLimit(env, 'coupon:' + clientIp(req), 25, 600);
        if (!rl.ok) return tooMany(rl);
        const goods = Math.max(0, Math.floor(Number(body.goods) || 0));
        const c = await couponFor(env, body.code, goods);
        if (!c.ok) return bad(c.error, 404);
        if (!c.amount) return bad('این کد معتبر نیست.', 404);
        return json({ ok: true, amount: c.amount, code: c.code });
      }

      if (p === '/api/orders' && m === 'POST') {
        const rl = await rateLimit(env, 'order:' + clientIp(req), 6, 900);
        if (!rl.ok) return tooMany(rl);
        if (!Array.isArray(body.items) || !body.items.length) return bad('سبد خالی است');
        if (!/^09\d{9}$/.test(String(body.phone || ''))) return bad('شمارهٔ موبایل معتبر نیست');
        /* نام و آدرس را مرورگر بررسی می‌کرد ولی سرور نه. یعنی سفارشی بدون
           گیرنده یا بدون آدرس هم ثبت می‌شد و کسی نمی‌توانست تحویلش بدهد. */
        if (String(body.name || '').trim().length < 3) return bad('نام گیرنده را بنویس');
        if (String(body.address || '').trim().length < 10) return bad('آدرس را کامل‌تر بنویس');

        let goods = 0; const items = [];
        for (const it of body.items) {
          const pr = await one(env, 'SELECT * FROM products WHERE id=? AND active=1', it.id);
          if (!pr) continue;
          /* اگر بیشتر از حد خواسته شد، بی‌صدا کمش نمی‌کنیم — وگرنه مشتری
             فکر می‌کند ۳۰ تا خریده و ۲۰ تا می‌گیرد. */
          const q = Math.floor(Number(it.q) || 1);
          if (!(q >= 1)) return bad('تعداد کالا درست نیست');
          if (q > 20) return bad(`از هر کالا حداکثر ۲۰ عدد در یک سفارش. برای «${pr.n}» بیشتر خواسته شده.`, 409);
          /* موجودی اینجا هم بررسی می‌شود، نه فقط در مرورگر — وگرنه
             می‌شد بیشتر از موجودی سفارش داد. */
          const have = Number(pr.stock ?? 0);
          if (have <= 0) return bad(`«${pr.n}» تمام شده است. لطفاً از سبد حذفش کن.`, 409);
          if (q > have) return bad(`از «${pr.n}» فقط ${fa(have)} عدد موجود است.`, 409);
          goods += pr.pr * q;
          items.push({ id: pr.id, n: pr.n, c: pr.c, pr: pr.pr, q });
        }
        if (!items.length) return bad('کالای معتبری در سبد نیست');

        /* روش و هزینهٔ ارسال از روی استان تعیین می‌شود، نه از مرورگر */
        const okMethods = ZONE[body.city] === 'ex'
          ? { post: 'پست پیشتاز', express: 'ارسال سریع' }
          : { post: 'پست پیشتاز' };
        const methodId = okMethods[body.method] ? body.method : 'post';
        const methodName = okMethods[methodId];
        const ship = await shipFor(env, body.city, goods, methodId);
        if (ship === null) return bad('استان انتخاب‌شده معتبر نیست');

        /* تخفیف سمت سرور حساب می‌شود؛ هر عددی که مرورگر بفرستد نادیده است. */
        const cp = await couponFor(env, body.coupon, goods);
        if (!cp.ok) return bad(cp.error, 409);
        const qty = items.reduce((n, i) => n + i.q, 0);
        const pack = await packOff(env, qty, goods);
        /* معرفی به دوست: تخفیفِ اولین خریدِ کسی که با کد دوستش آمده.
           این هم مثل کد تخفیف و تخفیف پک، در همان یک جایگاه می‌نشیند —
           هرکدام بیشتر بود، نه جمعشان. */
        const ref = await refFor(env, body.ref, body.phone, goods);
        /* کد تخفیف و تخفیف پک و تخفیف معرفی روی هم جمع نمی‌شوند. */
        const discount = Math.max(cp.amount || 0, pack, ref?.friendOff || 0);
        const usedCoupon = (cp.amount || 0) >= Math.max(pack, ref?.friendOff || 0) && cp.code ? cp.code : '';

        /* اعتبارِ خودِ خریدار (از معرفی‌های قبلی‌اش) جداست و روی تخفیف
           سوار می‌شود، چون پولی است که قبلاً برایش کار کرده. بیشتر از
           باقی‌ماندهٔ کالا خرج نمی‌شود تا جمع منفی نشود. */
        const roomForCredit = Math.max(0, goods - discount);
        const credit = Math.min(await creditOf(env, body.phone), roomForCredit);

        const total = Math.max(0, goods - discount - credit) + ship;
        /* شناسه قبلاً «S» + هشت رقمِ آخرِ ساعت بود، یعنی قابل حدس.
           هرکس می‌توانست شناسه‌ها را امتحان کند و ببیند دیگران چه خریده‌اند —
           برای فروشگاهی که تمام حرفش محرمانه بودن است، بدترین نشتی. */
        const id = 'S' + [...crypto.getRandomValues(new Uint8Array(9))]
          .map(b => b.toString(36).padStart(2, '0')).join('').slice(0, 16).toUpperCase();
        const invoice = await nextInvoice(env);
        await run(env, `INSERT INTO orders(id,created,phone,name,city,address,postal,note,lat,lng,
          method,method_name,ship,goods,total,status,guest,pay_method,invoice)
          VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)`,
          id, Date.now(), body.phone, body.name || '', body.city || '', body.address || '',
          body.postal || '', body.note || '', body.lat ?? null, body.lng ?? null,
          methodId, methodName, ship, goods, total,
          'در انتظار پرداخت',
          body.guest ? 1 : 0, 'card', invoice);

        const stmts = items.map(i => env.DB
          .prepare('INSERT INTO order_items(order_id,product_id,n,c,pr,q) VALUES(?,?,?,?,?,?)')
          .bind(id, i.id, i.n, i.c, i.pr, i.q));
        items.forEach(i => stmts.push(env.DB
          .prepare('UPDATE products SET stock=MAX(0,stock-?) WHERE id=?').bind(i.q, i.id)));
        await env.DB.batch(stmts);
        /* سفارش ثبت شد، پس دیگر سبدِ رهاشده‌ای در کار نیست */
        await run(env, 'DELETE FROM carts WHERE phone=?', body.phone).catch(() => {});

        const known = await one(env, 'SELECT 1 AS x FROM users WHERE phone=?', body.phone);
        if (!known)
          await run(env, `INSERT INTO users(phone,name,city,address,postal,created,last_login)
            VALUES(?,?,?,?,?,?,?)`, body.phone, body.name || '', body.city || '',
            body.address || '', body.postal || '', Date.now(), Date.now());
        else
          await run(env, 'UPDATE users SET name=?,city=?,address=?,postal=? WHERE phone=?',
            body.name || '', body.city || '', body.address || '', body.postal || '', body.phone);

        if (discount > 0) {
          await run(env, 'INSERT OR REPLACE INTO order_discounts(order_id,code,amount) VALUES(?,?,?)',
            id, usedCoupon || 'پک', discount);
          if (usedCoupon) await run(env, 'UPDATE coupons SET used = used + 1 WHERE code=?', usedCoupon);
        }

        /* معرفی و اعتبار، بعد از اینکه سفارش قطعی شد. */
        if (ref) await run(env, `INSERT OR REPLACE INTO referral_uses
          (order_id,code,referrer_phone,friend_phone,friend_off,reward,rewarded,created)
          VALUES(?,?,?,?,?,?,0,?)`,
          id, ref.code, ref.referrer, body.phone,
          discount === ref.friendOff ? ref.friendOff : 0, ref.reward, Date.now()).catch(() => {});

        if (credit > 0) {
          await run(env, 'UPDATE referral_credit SET amount = MAX(0, amount - ?) WHERE phone=?',
            credit, body.phone);
          await run(env, 'INSERT OR REPLACE INTO credit_use(order_id,phone,amount,refunded) VALUES(?,?,?,0)',
            id, body.phone, credit);
        }

        /* منبع سفارش. هیچ‌وقت نباید جلوی ثبت سفارش را بگیرد، پس خطایش
           بلعیده می‌شود. */
        await run(env, 'INSERT OR REPLACE INTO order_source(order_id,source,created) VALUES(?,?,?)',
          id, cleanSource(body.src), Date.now()).catch(() => {});

        if (body.wantsInvoice)
          await run(env, 'INSERT OR REPLACE INTO order_extras(order_id,wants_invoice) VALUES(?,1)', id);

        ctx.waitUntil(sendInvoice(env, id).catch(e => console.log('invoice', e.message)));
        return json({ ok: true, id, invoice, goods, ship, discount, credit,
          referral: ref ? ref.friendOff : 0,
          coupon: usedCoupon, pack: discount > 0 && !usedCoupon && !ref, total });
      }

      if (p.startsWith('/api/orders/') && m === 'GET') {
        /* شناسهٔ سفارش حالا تصادفی است، ولی محدودیت هم می‌گذاریم تا کسی
           نتواند شناسه‌ها را پشت‌سرهم اسکن کند. */
        const rlv = await rateLimit(env, 'ordview:' + clientIp(req), 40, 600);
        if (!rlv.ok) return tooMany(rlv);
        const o = await one(env, 'SELECT * FROM orders WHERE id=? OR invoice=?',
          enNum(decodeURIComponent(p.split('/')[3])).toUpperCase(),
          enNum(decodeURIComponent(p.split('/')[3])).toUpperCase());
        if (!o) return bad('سفارشی با این کد پیدا نشد', 404);
        o.items = await all(env, 'SELECT * FROM order_items WHERE order_id=?', o.id);
        return json({ id: o.id, invoice: o.invoice, created: o.created, status: o.status,
          tracking: o.tracking, method_name: o.method_name, total: o.total, items: o.items,
          paid: o.paid, pay_method: o.pay_method, ref_id: o.ref_id });
      }

      /* --- مشتری فیش پرداخت را از خود سایت می‌فرستد --- */
      if (/^\/api\/orders\/[^/]+\/receipt$/.test(p) && m === 'POST') {
        const rl = await rateLimit(env, 'receipt:' + clientIp(req), 10, 600);
        if (!rl.ok) return tooMany(rl);
        const key = enNum(decodeURIComponent(p.split('/')[3])).toUpperCase();
        const o = await one(env, 'SELECT * FROM orders WHERE id=? OR invoice=?', key, key);
        if (!o) return bad('سفارش پیدا نشد', 404);
        /* پیش از این هرکس شمارهٔ فاکتوری را می‌دانست می‌توانست عکس بفرستد و
           عکسش مستقیم در تلگرام فروشگاه بالا می‌آمد. حالا باید شمارهٔ همان
           سفارش را هم بداند. */
        const claim = String(body.phone || '').replace(/[\s-]/g, '');
        if (!claim || claim !== String(o.phone || '')) return bad('این سفارش با شمارهٔ تو ثبت نشده', 403);
        if (o.paid) return bad('این سفارش قبلاً تأیید شده است', 409);

        const img = String(body.image || '');
        const mm = /^data:image\/(jpeg|jpg|png|webp);base64,([A-Za-z0-9+/=]+)$/.exec(img);
        if (!mm) return bad('فایل باید عکس باشد');
        let bin;
        try { bin = Uint8Array.from(atob(mm[2]), c => c.charCodeAt(0)); }
        catch { return bad('عکس خوانده نشد'); }
        if (bin.length > 4 * 1024 * 1024) return bad('عکس بیش از حد بزرگ است');

        const kb = [[
          { text: '✅ پرداخت شد', callback_data: `pay:${o.id}` },
          { text: '❌ لغو سفارش', callback_data: `cancel:${o.id}` }
        ]];
        const caption = `📎 <b>فیش پرداخت رسید</b>\n` +
          `فاکتور <code>${faNum(o.invoice || o.id)}</code>\n` +
          `${o.name || ''} · ${o.phone || ''}\n` +
          `مبلغ: ${fa(o.total)} تومان`;
        const sent = await photoToAdmins(env, bin, caption, kb);
        const delivered = sent.filter(x => x.ok).length;

        await run(env, 'UPDATE orders SET receipt=? WHERE id=?', String(Date.now()), o.id);
        if (!delivered) {
          ctx.waitUntil(notifyAdmins(env,
            `📎 برای فاکتور <code>${faNum(o.invoice || o.id)}</code> فیش آمد ولی عکسش فرستاده نشد.`, kb));
        }
        return json({ ok: true, delivered });
      }

      /* --- دستیار فروشگاه --- */
      if (p === '/api/ask' && m === 'POST') {
        const rl = await rateLimit(env, 'ask:' + clientIp(req), 20, 600);
        if (!rl.ok) return tooMany(rl);
        /* حالا دو راه هست: کلیدِ کلاد یا AIِ کلادفلر. اگر هیچ‌کدام
           نبود، همان ۵۰۳. */
        if (!env.AI && !(await shopAiKey(env)))
          return bad('دستیار فعلاً در دسترس نیست', 503);
        const q = String(body.q || '').trim().slice(0, 500);
        if (!q) return bad('سؤالت را بنویس');
        const history = (Array.isArray(body.history) ? body.history : []).slice(-6);
        const r = await askAI(env, q, history);
        if (!r) return bad('دستیار الان جواب نمی‌دهد. کمی بعد دوباره بپرس.', 503);
        return json({ ok: true, ...r });
      }

      if (p === '/api/feedback' && m === 'POST') {
        const r = Number(body.rating);
        if (!(r >= 1 && r <= 5)) return bad('امتیاز معتبر نیست');
        await run(env, 'INSERT INTO feedback(created,rating,text,order_id,city,phone) VALUES(?,?,?,?,?,?)',
          Date.now(), r, String(body.text || '').slice(0, 800),
          body.order || '', body.city || '', body.phone || '');
        return json({ ok: true });
      }



      /* ---------------- ربات‌ها ---------------- */
      /* ---- ربات‌های SLTech ----
         جدا از ربات‌های فروشگاه‌اند و توکنشان از «تنظیمات سایت» می‌آید. */
      if (p === '/api/sl/bot/telegram' || p === '/api/sl/bot/bale') {
        const kind = p.endsWith('telegram') ? 'telegram' : 'bale';
        const secret = await getSetting(env, 'slBotSecret', '');
        if (secret && url.searchParams.get('s') !== secret) return bad('forbidden', 403);
        if (m !== 'POST') return json({ ok: true });
        ctx.waitUntil(handleSlUpdate(env, kind, body, takePairCode, digestButton)
          .catch(e => console.log('slbot', e.message)));
        return json({ ok: true });
      }

      /* راه‌های تماس برای صفحهٔ اصلی — فقط همین‌ها، نه چیزِ دیگری
         از تنظیمات (شمارهٔ کارت و توکن این‌جا کاری ندارند). */
      if (p === '/api/sl/site' && m === 'GET') {
        const st = (await getSetting(env, 'sltechSite', {})) || {};
        /* شغل‌ها و بخش‌هایشان از همان جایی می‌آیند که کارتابل از آن
           ساخته می‌شود، نه از فهرستی جدا در صفحه — وگرنه دو فهرست
           می‌شد و روزی یکی‌شان عقب می‌ماند. */
        const jobs = Object.entries(JOBS).map(([id, j]) => ({
          id, label: j.label || id, kind: j.kind || 'gen',
          views: [...(j.views || []), ...(j.extras || [])]
        }));
        /* قیمتِ هر بخش این‌جا حل می‌شود، نه در مرورگر.
           پیش از این خامِ st.viewPrices فرستاده می‌شد و صفحه فرمولِ
           خودش را داشت — ولی آن فرمول با فرمولِ سرور یکی نبود: سرور
           وقتی نه قیمتِ جدا هست نه extraPrice، به قیمتِ پیش‌فرضِ همان
           بخش برمی‌گشت و صفحه به صفر. یعنی کاربر «۰ تومان» می‌دید و
           فاکتور عددِ دیگری می‌زد. حالا یک فرمول هست و همان می‌رود. */
        const prices = {};
        for (const v of new Set(jobs.flatMap(j => j.views))) prices[v] = slViewPrice(st, v);
        return json({ ok: true, site: Object.assign({
          phone: st.phone || '', email: st.email || '',
          plans: Array.isArray(st.plans) ? st.plans : [],
          extraPrice: Number(st.extraPrice || 0),
          customPrice: Number(st.customPrice || 0),
          viewPrices: prices
        }, slContact(st)), jobs, freeViews: SL_FREE_VIEWS, viewLabels: SL_VIEW_LABEL });
      }

      /* سنجیدنِ کد تخفیف پیش از ثبت — فقط برای نشان دادنِ مبلغ.
         حسابِ نهایی باز هم موقعِ ثبتِ سفارش روی سرور انجام می‌شود. */
      /* --- اتصال به رباتِ SLTech: مرحلهٔ ۱، ساختنِ کد --- */
      if (p === '/api/sl/bot/start' && m === 'POST') {
        const opts = await slLoginOptions(env);
        if (!Object.keys(opts).length)
          return bad('اتصال به ربات هنوز آماده نیست. کمی بعد دوباره.', 503);
        const rl = await rateLimit(env, 'slbotstart:' + clientIp(req), 20, 900);
        if (!rl.ok) return bad('تلاش زیاد شد. چند دقیقه صبر کنید.', 429);
        const nonce = SL_NONCE + rndNonce();
        await run(env, 'INSERT INTO bot_logins(nonce,created,status) VALUES(?,?,?)',
          nonce, Date.now(), 'pending');
        ctx.waitUntil(run(env, 'DELETE FROM bot_logins WHERE created < ?', Date.now() - 30 * 60000));
        const links = {};
        if (opts.telegram) links.telegram = `https://t.me/${opts.telegram}?start=${nonce}`;
        if (opts.bale) links.bale = `https://ble.ir/${opts.bale}?start=${nonce}`;
        return json({ ok: true, nonce, links });
      }

      /* --- مرحلهٔ ۲: سایت می‌پرسد وصل شد یا نه ---
         ردیف پاک نمی‌شود: خودِ سفارش دوباره با همین کد سراغش می‌آید و
         شماره و گفتگو را از دیتابیس برمی‌دارد، نه از حرفِ مرورگر. */
      if (p === '/api/sl/bot/check' && m === 'GET') {
        const nonce = url.searchParams.get('nonce') || '';
        const row = await one(env, 'SELECT * FROM bot_logins WHERE nonce=?', nonce);
        if (!row) return bad('این درخواست منقضی شده است.', 410);
        if (Date.now() - row.created > 30 * 60000) {
          await run(env, 'DELETE FROM bot_logins WHERE nonce=?', nonce);
          return bad('این درخواست منقضی شده است.', 410);
        }
        if (row.status !== 'ready' || !row.phone) return json({ ok: true, status: 'pending' });
        return json({ ok: true, status: 'ready', name: row.name || '',
                      phone: row.phone, via: row.platform === 'slbale' ? 'bale' : 'telegram' });
      }

      if (p === '/api/sl/coupon' && m === 'POST') {
        const rl = await rateLimit(env, 'slcoupon:' + clientIp(req), 30, 3600);
        if (!rl.ok) return bad('تلاش زیاد شد. کمی بعد.', 429);
        const st = (await getSetting(env, 'sltechSite', {})) || {};
        const plans = Array.isArray(st.plans) ? st.plans : [];
        const plan = plans.find(x => x.name === String(body.plan || '').trim());
        if (!plan) return bad('این پلن را نمی‌شناسم.');
        const seats = Math.min(Math.max(parseInt(body.seats, 10) || 1, 1), 200);
        /* همان حسابِ ثبتِ سفارش، نه یک فرمولِ دوم — وگرنه تخفیف روی
           مبلغی سنجیده می‌شد که با فاکتور یکی نیست و کاربر عددِ
           دیگری می‌دید. */
        const { total } = planTotal(plan, st,
          { seats, views: body.views, customs: body.customs });
        const r = await checkCoupon(env, body.code, total);
        return r.error ? bad(r.error) : json({ ok: true, ...r, total });
      }

      /* ثبتِ سفارشِ کارتابل */
      if (p === '/api/sl/order' && m === 'POST') {
        /* سقف دست‌ودل‌بازتر از تعدادِ سفارشِ واقعی است، چون فرمِ ناقص
           هم شمرده می‌شود و کسی که دوبار اشتباه تایپ کند نباید یک
           ساعت پشتِ در بماند. */
        const rl = await rateLimit(env, 'slorder:' + clientIp(req), 20, 3600);
        if (!rl.ok) return bad('سفارش‌ها زیاد شد. یک ساعت دیگر.', 429);
        const r = await placeOrder(env, body);
        return r.error ? bad(r.error, r.status || 400) : json(r);
      }

      /* فرمِ تماسِ صفحهٔ اصلی */
      if (p === '/api/sl/contact' && m === 'POST') {
        const rl = await rateLimit(env, 'slcontact:' + clientIp(req), 6, 3600);
        if (!rl.ok) return bad('پیام‌ها زیاد شد. یک ساعت دیگر.', 429);
        const name = String(body.name || '').trim().slice(0, 60);
        const contact = String(body.contact || '').trim().slice(0, 80);
        const text = String(body.text || '').trim().slice(0, 1500);
        if (!text) return bad('متنِ پیام خالی است.');
        /* «-» یا «—» هم عملاً خالی است: مدیر بعداً پیام را می‌بیند و راهی
           برای جواب دادن ندارد. پس همین‌جا جلویش گرفته می‌شود. */
        if (!/[\p{L}\p{N}]/u.test(contact))
          return bad('یک راهِ تماس بنویسید، وگرنه جوابی نمی‌شود داد.');
        /* پیام همین‌جا ذخیره می‌شود و در پنل دیده می‌شود، چه ربات‌ها
           بگیرندش چه نگیرند. پس «رسید» درست است حتی اگر خبرِ تلگرامی‌اش
           نرفته باشد — وگرنه کسی که فرم را پر کرده بی‌دلیل دوباره
           می‌فرستاد. */
        const sent = await fromWeb(env, { name, contact, text });
        return json({ ok: true, delivered: sent > 0 });
      }

      if (p === '/api/bot/telegram' || p === '/api/bot/bale') {
        const pf = p.endsWith('telegram') ? 'telegram' : 'bale';
        const secret = await getSetting(env, 'botSecret', env.BOT_SECRET || '');
        if (secret && url.searchParams.get('s') !== secret) return bad('forbidden', 403);
        if (m !== 'POST') return json({ ok: true });
        ctx.waitUntil(handleUpdate(env, pf, body).catch(e => console.log('bot', e.message)));
        return json({ ok: true });
      }

      if (p === '/api/bot/test') {
        const adm = await asAdmin(env, req);
        if (!adm) return bad('unauthorized', 401);
        const res = await notifyAdmins(env, '🔔 پیام آزمایشی از فروشگاه سِنسا — همه‌چیز درست کار می‌کند.');
        return json({ ok: true, sent: res });
      }

      /* ---------------- مدیریت ---------------- */
      if (p === '/api/admin/login' && m === 'POST') {
        const rl = await rateLimit(env, 'login:' + clientIp(req), 8, 600);
        if (!rl.ok) return tooMany(rl);
        const u = await getSetting(env, 'adminUser', env.ADMIN_USER || 'admin');
        const pw = await getSetting(env, 'adminPass', env.ADMIN_PASS || '');
        /* رمزِ پیش‌فرضِ ثابت در کد نیست. اگر روی سرور رمزی تنظیم نشده،
           ورود اصلاً باز نمی‌شود تا کسی با رمز حدس‌زدنی وارد نشود. */
        if (!pw) return bad('رمز مدیر روی سرور تنظیم نشده است. با دستور wrangler secret put ADMIN_PASS آن را بگذارید.', 503);
        if (body.user !== u || !safeEqual(body.pass || '', pw)) return bad('نام کاربری یا رمز درست نیست', 401);
        return json({ ok: true, token: await sign(env, { role: 'admin' }, 12) });
      }

      if (p.startsWith('/api/admin/')) {
        const adm = await asAdmin(env, req);
        if (!adm) return bad('unauthorized', 401);

        if (p === '/api/admin/password' && m === 'POST') {
          if (!body.user || !body.pass || body.pass.length < 6) return bad('رمز حداقل ۶ کاراکتر');
          await setSetting(env, 'adminUser', body.user);
          await setSetting(env, 'adminPass', body.pass);
          return json({ ok: true });
        }

        if (p === '/api/admin/data') {
          const orders = await all(env, 'SELECT * FROM orders ORDER BY created DESC LIMIT 500');
          const wants = new Set((await all(env, 'SELECT order_id FROM order_extras WHERE wants_invoice=1'))
            .map(r => r.order_id));
          for (const o of orders) {
            o.items = await all(env, 'SELECT * FROM order_items WHERE order_id=?', o.id);
            o.wantsInvoice = wants.has(o.id) ? 1 : 0;
          }
          return json({
            products: await withImages(env, await all(env, 'SELECT * FROM products ORDER BY pos')),
            categories: await all(env, 'SELECT * FROM categories ORDER BY pos'),
            menu: await buildMenu(env),
            orders,
            users: await all(env, 'SELECT * FROM users ORDER BY created DESC'),
            feedback: await all(env, 'SELECT * FROM feedback ORDER BY created DESC'),
            articles: await all(env, 'SELECT * FROM articles ORDER BY created DESC'),
            pages: await all(env, 'SELECT * FROM pages'),
            coupons: await all(env, 'SELECT * FROM coupons ORDER BY created DESC'),
            reviews: await all(env, `SELECT r.*, p.n AS product FROM reviews r
              LEFT JOIN products p ON p.id=r.product_id ORDER BY r.created DESC LIMIT 200`),
            questions: await all(env, `SELECT q.*, p.n AS product FROM questions q
              LEFT JOIN products p ON p.id = q.product_id ORDER BY q.created DESC LIMIT 200`),
            articleProducts: await all(env, 'SELECT * FROM article_products'),
            settings: {
              freeOver: await getSetting(env, 'freeOver', 500000),
              shopName: await getSetting(env, 'shopName', 'سِنسا'),
              telegram: await getSetting(env, 'telegram', 'siamak_la'),
              shipExpress: await getSetting(env, 'shipExpress', 400000),
              shipPost: await getSetting(env, 'shipPost', 250000),
              card: await getSetting(env, 'card', { number: '', holder: '', bank: '' }),
              contact: await getSetting(env, 'contact', { phone: '', email: '', hours: '' }),
              hero: await getSetting(env, 'hero', {}),
            texts: await getSetting(env, 'texts', {}),
              botLogin: await botLoginOptions(env),
            shipZones: await getSetting(env, 'shipZones', { z1: 250000, z2: 320000, z3: 400000 }),
              trust: await getSetting(env, 'trust', {}),
              botHealth: await getSetting(env, 'botHealth', null),
              backupLast: await getSetting(env, 'backupLast', null),
              gscToken: await getSetting(env, 'gscToken', ''),
              /* هر پیام مدیر به همهٔ این گفتگوها می‌رود. اگر دو تا باشد،
                 هر چیزی دو بار می‌رسد — پس باید دیده شود. */
              adminChats: await adminChatList(env)
            }
          });
        }

        if (p === '/api/admin/products' && m === 'POST') {
          const x = { ...body };
          /* عکس اگر فایل آپلودی باشد، جدا ذخیره می‌شود تا فهرست محصولات
             سبک بماند. اگر نشانی اینترنتی باشد، همان‌طور می‌ماند. */
          const pid = x.id || crypto.randomUUID();
          x.id = pid;
          if (typeof x.img === 'string' && x.img.startsWith('data:')) {
            /* اندازه‌گیری شد: بالای ۵۲۴۲۸۸ نویسه، رشته در دیتابیس بریده
               می‌شد و عکس نصفه‌سیاه ذخیره می‌گشت — بدون هیچ خطایی. سقف قبلی
               ۶ مگابایت بود، یعنی خیلی بالاتر از جایی که واقعاً می‌شکست.
               حالا جلوتر از آن نقطه جلویش گرفته می‌شود تا هیچ‌وقت عکس
               نصفه ذخیره نشود. */
            if (x.img.length > 450000) return bad('عکس بیش از حد بزرگ است — از پنل دوباره انتخابش کنید تا خودش کوچک شود.');
            await run(env, `INSERT INTO product_images(product_id,data,updated) VALUES(?,?,?)
              ON CONFLICT(product_id) DO UPDATE SET data=excluded.data, updated=excluded.updated`,
              pid, x.img, Date.now());
            x.img = 'stored';
          } else if (x.img === 'stored' || /^\/api\/img\//.test(x.img || '')) {
            x.img = 'stored';   /* دست‌نخورده بماند */
          } else if (!x.img) {
            await run(env, 'DELETE FROM product_images WHERE product_id=?', pid);
            x.img = '';
          }
          await run(env, `INSERT INTO products(id,n,b,pr,old,d,c,tag,img,stock,size,thickness,count,
            material,lube,expiry,active,pos) VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)
            ON CONFLICT(id) DO UPDATE SET n=excluded.n,b=excluded.b,pr=excluded.pr,old=excluded.old,
            d=excluded.d,c=excluded.c,tag=excluded.tag,img=excluded.img,stock=excluded.stock,
            size=excluded.size,thickness=excluded.thickness,count=excluded.count,
            material=excluded.material,lube=excluded.lube,expiry=excluded.expiry,active=excluded.active`,
            x.id, x.n, x.b || '', Number(x.pr) || 0, Number(x.old) || 0,
            x.d || '', x.c || '', x.tag || '', x.img || '', Number(x.stock) || 0,
            x.size || '', x.thickness || '', x.count || '', x.material || '',
            x.lube || '', x.expiry || '', x.active === 0 ? 0 : 1, Number(x.pos) || 0);
          /* اگر کالا از ناموجود به موجود برگشت، به منتظرها خبر بده. */
          if ((Number(x.stock) || 0) > 0)
            ctx.waitUntil(tellRestock(env, pid).catch(() => {}));
          return json({ ok: true });
        }
        if (p.startsWith('/api/admin/products/') && m === 'DELETE') {
          const pid = decodeURIComponent(p.split('/')[4]);
          await run(env, 'DELETE FROM products WHERE id=?', pid);
          await run(env, 'DELETE FROM product_images WHERE product_id=?', pid);
          return json({ ok: true });
        }

        if (p === '/api/admin/categories' && m === 'POST') {
          const list = body.categories || [];
          const stmts = [env.DB.prepare('DELETE FROM categories')];
          list.forEach((c, i) => stmts.push(env.DB
            .prepare('INSERT INTO categories(id,name,sub,acc,tint,pos) VALUES(?,?,?,?,?,?)')
            .bind(c.id, c.name, c.sub || '', c.acc || '#E0164B', c.tint || '#FFE6EC', i)));
          await env.DB.batch(stmts);
          return json({ ok: true });
        }

        if (p === '/api/admin/menu' && m === 'POST') {
          const list = body.menu || [];
          const stmts = [env.DB.prepare('DELETE FROM menu')];
          list.forEach((mi, i) => {
            const id = mi.id || crypto.randomUUID();
            stmts.push(env.DB.prepare('INSERT INTO menu(id,label,href,hot,parent,pos) VALUES(?,?,?,?,?,?)')
              .bind(id, mi.label, mi.href, mi.hot ? 1 : 0, null, i));
            (mi.kids || []).forEach((k, j) => stmts.push(env.DB
              .prepare('INSERT INTO menu(id,label,href,hot,parent,pos) VALUES(?,?,?,?,?,?)')
              .bind(k.id || crypto.randomUUID(), k.label, k.href, 0, id, j)));
          });
          await env.DB.batch(stmts);
          return json({ ok: true });
        }

        if (p.startsWith('/api/admin/orders/') && m === 'PATCH') {
          const oid = p.split('/')[4];
          const before = await one(env, 'SELECT status, tracking, phone, invoice FROM orders WHERE id=?', oid);
          await run(env, 'UPDATE orders SET status=COALESCE(?,status), tracking=COALESCE(?,tracking) WHERE id=?',
            body.status ?? null, body.tracking ?? null, oid);

          /* لحظه‌ای که مشتری بیشترین کنجکاوی را دارد همین است، پس اگر
             به ربات پیام داده باشد خبرش می‌کنیم. */
          const newStatus = body.status ?? before?.status;
          /* اعتباری که پای این سفارش خرج شده بود، با لغو شدنش برمی‌گردد */
          if (newStatus === 'لغو شده' && before?.status !== 'لغو شده')
            await refundCredit(env, oid).catch(() => {});
          const newTrack = body.tracking ?? before?.tracking;
          const changed = before && (newStatus !== before.status || newTrack !== before.tracking);
          if (changed && before.phone) {
            const NOTE = {
              'در حال آماده‌سازی': '📦 سفارشت در حال آماده‌سازیه.',
              'ارسال شده': '🚚 سفارشت ارسال شد.',
              'تحویل شده': '✅ سفارشت تحویل داده شد. ممنون از خریدت!',
              'لغو شده': '❌ سفارشت لغو شد.'
            };
            const head = NOTE[newStatus];
            if (head) ctx.waitUntil((async () => {
              const c = await one(env, 'SELECT * FROM bot_chats WHERE phone=? AND role=?',
                before.phone, 'customer');
              if (!c) return;
              /* بعد از تحویل، بهترین وقت برای پرسیدن نظر است. لینک امضا
                 می‌شود تا بدون ورود هم بشود نظر داد و نشانِ «خریدار»
                 بگیرد. متنِ پیام نام کالا را نمی‌گوید — مثل بقیهٔ
                 یادآورها، چون ممکن است کسی گوشی را دست بگیرد. */
              let ask = '';
              if (newStatus === 'تحویل شده') {
                try {
                  const base = env.PUBLIC_HOST ? `https://${env.PUBLIC_HOST}` : `${url.protocol}//${url.host}`;
                  const t = await sign(env, { rev: oid }, 24 * 30);
                  ask = `\n\nاگر چند لحظه وقت داری، نظرت دربارهٔ خریدت را بنویس — ` +
                        `به بقیه خیلی کمک می‌کند:\n${base}/?r=${encodeURIComponent(t)}`;
                } catch (e) { /* نشد؟ همان تشکر برود */ }
              }
              await botCall(env, c.platform, 'sendMessage', {
                chat_id: c.chat_id, parse_mode: 'HTML',
                text: `${head}\nفاکتور <code>${faNum(before.invoice || oid)}</code>` +
                      (newStatus === 'ارسال شده' && newTrack
                        ? `\nکد رهگیری پستی: <code>${newTrack}</code>` : '') + ask
              });
            })().catch(e => console.log('notify', e.message)));
          }
          if (body.paid) { ctx.waitUntil(markPaid(env, oid, 'تأیید از پنل').catch(() => {})); }
          else if (body.paid === 0)
            await run(env, 'UPDATE orders SET paid=0, paid_at=NULL WHERE id=?', oid);
          return json({ ok: true });
        }

        if (p === '/api/admin/articles' && m === 'POST') {
          const a = body, id = a.id || crypto.randomUUID();
          await run(env, `INSERT INTO articles(id,slug,title,excerpt,body,cover,created,published)
            VALUES(?,?,?,?,?,?,?,?) ON CONFLICT(id) DO UPDATE SET slug=excluded.slug,
            title=excluded.title,excerpt=excluded.excerpt,body=excluded.body,
            cover=excluded.cover,published=excluded.published`,
            id, a.slug || id, a.title, a.excerpt || '', a.body || '', a.cover || '',
            a.created || Date.now(), a.published === 0 ? 0 : 1);
          return json({ ok: true, id });
        }
        if (p.startsWith('/api/admin/articles/') && m === 'DELETE') {
          await run(env, 'DELETE FROM articles WHERE id=?', p.split('/')[4]);
          return json({ ok: true });
        }

        if (p === '/api/admin/pages' && m === 'POST') {
          await run(env, `INSERT INTO pages(slug,title,body,updated) VALUES(?,?,?,?)
            ON CONFLICT(slug) DO UPDATE SET title=excluded.title,body=excluded.body,updated=excluded.updated`,
            body.slug, body.title, body.body || '', Date.now());
          return json({ ok: true });
        }

        if (p === '/api/admin/reviews' && m === 'POST') {
          const id = Number(body.id) || 0;
          if (body.delete) { await run(env, 'DELETE FROM reviews WHERE id=?', id); return json({ ok: true }); }
          await run(env, 'UPDATE reviews SET published=? WHERE id=?', body.published ? 1 : 0, id);
          return json({ ok: true });
        }

        if (p === '/api/admin/questions' && m === 'POST') {
          const id = Number(body.id) || 0;
          if (!id) return bad('شناسه لازم است');
          if (body.delete) { await run(env, 'DELETE FROM questions WHERE id=?', id); return json({ ok: true }); }
          const a = String(body.a || '').trim().slice(0, 1200);
          await run(env, `UPDATE questions SET a=?, answered=?, published=? WHERE id=?`,
            a, a ? 1 : 0, body.publish ? 1 : 0, id);
          return json({ ok: true });
        }

        if (p === '/api/admin/article-products' && m === 'POST') {
          const slug = String(body.slug || '').trim();
          if (!slug) return bad('نشانی مقاله لازم است');
          const ids = (Array.isArray(body.ids) ? body.ids : []).slice(0, 6)
            .map(x => String(x)).filter(Boolean).join(',');
          await run(env, `INSERT INTO article_products(slug,ids) VALUES(?,?)
            ON CONFLICT(slug) DO UPDATE SET ids=excluded.ids`, slug, ids);
          return json({ ok: true });
        }

        if (p === '/api/admin/coupons' && m === 'POST') {
          const code = String(body.code || '').trim().toUpperCase().replace(/\s+/g, '');
          if (!/^[A-Z0-9_-]{3,24}$/.test(code))
            return bad('کد باید ۳ تا ۲۴ نویسه و فقط حروف انگلیسی، عدد یا خط تیره باشد');
          const kind = body.kind === 'amount' ? 'amount' : 'percent';
          const value = Math.max(0, Math.floor(Number(body.value) || 0));
          if (!value) return bad('مقدار تخفیف را بنویس');
          if (kind === 'percent' && value > 90) return bad('درصد تخفیف بیشتر از ۹۰ نمی‌شود');
          await run(env, `INSERT INTO coupons(code,kind,value,min_total,max_uses,used,expires,active,created)
            VALUES(?,?,?,?,?,COALESCE((SELECT used FROM coupons WHERE code=?),0),?,?,?)
            ON CONFLICT(code) DO UPDATE SET kind=excluded.kind, value=excluded.value,
              min_total=excluded.min_total, max_uses=excluded.max_uses,
              expires=excluded.expires, active=excluded.active`,
            code, kind, value,
            Math.max(0, Math.floor(Number(body.minTotal) || 0)),
            Math.max(0, Math.floor(Number(body.maxUses) || 0)),
            code,
            Math.max(0, Math.floor(Number(body.expires) || 0)),
            body.active === false ? 0 : 1,
            Date.now());
          return json({ ok: true, code });
        }

        if (p.startsWith('/api/admin/coupons/') && m === 'DELETE') {
          await run(env, 'DELETE FROM coupons WHERE code=?',
            decodeURIComponent(p.split('/')[4]).toUpperCase());
          return json({ ok: true });
        }

        /* آمار بازدید — همه از دیتابیس خودمان، بدون سرویس بیرونی. */
        if (p === '/api/admin/stats') {
          const days = Math.min(90, Math.max(7, Number(url.searchParams.get('days')) || 30));
          const from = new Date(Date.now() - days * 86400000).toISOString().slice(0, 10);
          return json({
            /* رویدادهای قیف با step_ شروع می‌شوند و جزو بازدید نیستند؛
               اگر اینجا کنارشان نگذاریم، آمار بازدید الکی بالا می‌رود. */
            byDay: await all(env, `SELECT day, SUM(n) v FROM visits
              WHERE day>=? AND kind NOT LIKE 'step\\_%' ESCAPE '\\'
              GROUP BY day ORDER BY day`, from),
            byKind: await all(env, `SELECT kind, SUM(n) v FROM visits
              WHERE day>=? AND kind NOT LIKE 'step\\_%' ESCAPE '\\'
              GROUP BY kind ORDER BY v DESC`, from),
            funnel: {
              seen: (await one(env, `SELECT COALESCE(SUM(n),0) v FROM visits
                WHERE day>=? AND kind='home'`, from))?.v || 0,
              cart: (await one(env, `SELECT COALESCE(SUM(n),0) v FROM visits
                WHERE day>=? AND kind='step_cart'`, from))?.v || 0,
              checkout: (await one(env, `SELECT COALESCE(SUM(n),0) v FROM visits
                WHERE day>=? AND kind='step_checkout'`, from))?.v || 0,
              ordered: (await one(env, `SELECT COUNT(*) v FROM orders
                WHERE date(created/1000,'unixepoch')>=?`, from))?.v || 0
            },
            /* سفارش‌ها به تفکیک منبع: هر خرید از کدام لینک یا کدام
               ارجاع‌دهنده آمده، با درآمدش. سفارش‌های قدیمی‌تر از این
               قابلیت منبع ندارند و زیر «نامشخص» جمع می‌شوند. */
            bySource: await all(env, `SELECT COALESCE(NULLIF(s.source,''),'نامشخص') src,
              COUNT(*) n, COALESCE(SUM(o.total),0) rev
              FROM orders o LEFT JOIN order_source s ON s.order_id = o.id
              WHERE date(o.created/1000,'unixepoch')>=?
              GROUP BY src ORDER BY n DESC LIMIT 20`, from),
            topProducts: await all(env, `SELECT v.key AS k, SUM(v.n) v, p.n AS name
              FROM visits v LEFT JOIN products p ON p.id = v.key
              WHERE v.day>=? AND v.kind='product' GROUP BY v.key ORDER BY v DESC LIMIT 12`, from),
            orders: await all(env, `SELECT date(created/1000,'unixepoch') day, COUNT(*) n,
              COALESCE(SUM(total),0) rev FROM orders
              WHERE date(created/1000,'unixepoch')>=? GROUP BY day ORDER BY day`, from),
            couponUse: await all(env, `SELECT code, COUNT(*) n, COALESCE(SUM(amount),0) sum
              FROM order_discounts GROUP BY code ORDER BY n DESC LIMIT 12`)
          });
        }

        /* اگر یک گفتگو اضافی ثبت شده باشد، هر پیام مدیر دوبار می‌رسد.
           این همان را برمی‌دارد — چه در ربات ثبت شده باشد چه در تنظیمات. */
        if (p === '/api/admin/botchat/remove' && m === 'POST') {
          const pf = body.platform === 'bale' ? 'bale' : 'telegram';
          const id = String(body.chat || '').trim();
          if (!id) return bad('شناسهٔ گفتگو نیامده');
          await run(env, 'DELETE FROM bot_chats WHERE platform=? AND chat_id=? AND role=?',
            pf, id, 'admin');
          const key = pf === 'telegram' ? 'tgChat' : 'baleChat';
          if (String(await getSetting(env, key, '')).trim() === id) await setSetting(env, key, '');
          const envId = String((pf === 'telegram' ? env.TELEGRAM_CHAT_ID : env.BALE_CHAT_ID) || '').trim();
          /* متغیر سرور از اینجا پاک نمی‌شود؛ باید در کلادفلر برداشته شود. */
          return json({ ok: true, stillInEnv: envId === id, list: await adminChatList(env) });
        }

        if (p === '/api/admin/settings' && m === 'POST') {
          for (const [k, v] of Object.entries(body)) await setSetting(env, k, v);
          return json({ ok: true });
        }

        if (p.startsWith('/api/admin/users/') && m === 'DELETE') {
          await run(env, 'DELETE FROM users WHERE phone=?', decodeURIComponent(p.split('/')[4]));
          return json({ ok: true });
        }

        if (p === '/api/admin/restore' && m === 'POST') {
          /* عبارت تأیید را خودِ مدیر باید تایپ کند، تا کلیک اشتباهی
             کلِ فروشگاه را بازننویسد. */
          if (String(body.confirm || '').trim() !== 'بازگردانی')
            return bad('برای بازگرداندن باید عبارت تأیید را دقیق بنویسید.', 400);
          const rl = await rateLimit(env, 'restore:' + clientIp(req), 3, 3600);
          if (!rl.ok) return tooMany(rl);
          try {
            const r = await restoreBackup(env, body.backup, { skipSafety: !!body.force });
            ctx.waitUntil(notifyAdmins(env,
              '♻️ <b>پشتیبان بازگردانده شد</b>\n' +
              r.restored.map(x => `• ${esc(x.table)}: ${faNum(x.rows)} ردیف`).join('\n') +
              (r.at ? `\n\nاز نسخهٔ ${esc(r.at)}` : '')).catch(() => {}));
            return json({ ok: true, ...r });
          } catch (e) { return bad(e.message, 400); }
        }

        if (p === '/api/admin/backup' && m === 'POST') {
          const r = await runBackup(env);
          const okCount = r.sent.filter(x => x.ok).length;
          if (!okCount) return bad('پشتیبان ساخته شد ولی فرستاده نشد. اول /admin را در ربات بفرستید.', 502);
          return json({ ok: true, size: r.size, sent: okCount });
        }

        if (p === '/api/admin/report') {
          return json({
            totals: await one(env, 'SELECT COUNT(*) n, COALESCE(SUM(total),0) rev FROM orders'),
            byCity: await all(env, 'SELECT city k, SUM(total) v, COUNT(*) n FROM orders GROUP BY city ORDER BY v DESC'),
            byMethod: await all(env, 'SELECT method_name k, SUM(total) v, COUNT(*) n FROM orders GROUP BY method_name ORDER BY v DESC'),
            byCat: await all(env, 'SELECT c k, SUM(pr*q) v, SUM(q) n FROM order_items GROUP BY c ORDER BY v DESC'),
            topProducts: await all(env, 'SELECT n k, SUM(q) qty, SUM(pr*q) v FROM order_items GROUP BY n ORDER BY qty DESC LIMIT 12'),
            byDay: await all(env, `SELECT date(created/1000,'unixepoch') k, SUM(total) v, COUNT(*) n
              FROM orders GROUP BY k ORDER BY k DESC LIMIT 30`),
            users: await one(env, 'SELECT COUNT(*) n FROM users'),
            ratings: await all(env, 'SELECT rating k, COUNT(*) n FROM feedback GROUP BY rating')
          });
        }
      }

      return bad('مسیر پیدا نشد', 404);
    } catch (e) {
      return bad('خطای سرور: ' + e.message, 500);
    }
  }
};

export default worker;
```


<a id="srcjobpagejs"></a>
## `src/jobpage.js`

```js
/* ==================== صفحهٔ هر شغل ====================
   تا امروز کلِ sltech.ir برای گوگل یک صفحه بود: خودِ خانه. دمو هم
   noindex است. یعنی کسی که می‌گردد دنبالِ «چک‌لیست ماهانهٔ انبار»،
   هیچ راهی نداشت به این‌جا برسد — در حالی که همان چک‌لیست، با دسته و
   مسئول و مهلت، از قبل داخلِ kartabl-jobs.js نشسته بود.

   این فایل از همان داده، برای هر شغل یک صفحهٔ واقعی می‌سازد. چیزی
   دستی نوشته نمی‌شود: عنوان، توضیح، شمارِ وظیفه‌ها و خودِ فهرست همه
   از JOBS می‌آیند، پس اگر چک‌لیستی عوض شود صفحه‌اش هم همان لحظه عوض
   می‌شود و هیچ‌وقت با داده دوصدایی نمی‌شود.

   «blank» صفحه ندارد: چک‌لیستِ آماده‌ای ندارد که نشان داده شود. */

import { JOBS } from './kartabl-jobs.js';
import { page, esc, fa, crumbs } from './pageshell.js';

/* شغل‌هایی که صفحه دارند، به‌ترتیبِ خودِ فایل */
export function jobList() {
  return Object.entries(JOBS)
    .filter(([id, j]) => id !== 'blank' && Array.isArray(j.tasks) && j.tasks.length)
    .map(([id, j]) => ({
      id, label: j.label, icon: j.icon || '•',
      tasks: j.tasks.length, cats: (j.categories || []).length
    }));
}

export function hasJobPage(id) {
  return !!(JOBS[id] && id !== 'blank' && JOBS[id].tasks && JOBS[id].tasks.length);
}

/* کاشی‌های صفحهٔ خانه. پیش از این شانزده‌تا دستی در قالب نوشته شده
   بودند — در حالی که بیست‌ودو شغل هست و عنوان هم «شانزده شغل» مانده
   بود. حالا از خودِ داده ساخته می‌شوند و هر کاشی لینکِ صفحهٔ خودش
   است، نه یک div بی‌جان. */
export function jobTiles() {
  return jobList().map(j =>
    `<a class="job" href="/kar/${esc(j.id)}/">` +
    `<span class="e"><svg class="st-ic ic-${esc(j.icon)}" aria-hidden="true"><use href="#i-${esc(j.icon)}"></use></svg></span>` +
    `<span class="n">${esc(j.label)}</span>` +
    `<span class="c">${fa(j.tasks)} وظیفه</span></a>`
  ).join('\n      ');
}

export function jobCount() { return jobList().length; }

/* ---------- خودِ صفحه ---------- */
/* «articles» از دیتابیس می‌آید (مسیرِ /kar/ در index.js). خالی بودنش
   صفحه را خراب نمی‌کند — فقط بخشِ خواندن نمی‌آید. */
export function jobPage(id, base, articles = []) {
  const j = JOBS[id];
  if (!hasJobPage(id)) return null;

  const cats = j.categories || [];
  const title = `چک‌لیست ماهانهٔ ${j.label} — کارتابل ماهانه SLTech`;
  const desc = `چک‌لیستِ آمادهٔ ماهانه برای ${j.label}: ${fa(j.tasks.length)} وظیفه در ` +
    `${fa(cats.length)} دسته، هرکدام با مسئول و روزِ مهلت. از روزِ اول پر است و ` +
    `همه‌جایش قابلِ ویرایش.`;
  const url = `${base}/kar/${id}/`;

  /* گروه‌بندی بر اساس دسته — همان‌طور که در خودِ کارتابل دیده می‌شود */
  const byCat = new Map();
  for (const t of j.tasks) {
    if (!byCat.has(t.category)) byCat.set(t.category, []);
    byCat.get(t.category).push(t);
  }

  const rows = [...byCat.entries()].map(([cat, list]) =>
    `<tr class="cat"><th colspan="3">${esc(cat)}</th></tr>` +
    list.map(t =>
      `<tr><td>${esc(t.task)}</td><td class="who">${esc(t.owner)}</td>` +
      `<td class="day">روزِ ${fa(t.deadline)}</td></tr>`).join('')
  ).join('\n');

  /* پرسش‌های متداول از خودِ دادهٔ همین شغل ساخته می‌شوند، نه یک متنِ
     ثابتِ تکراری: عددها و نام‌ها واقعی‌اند و اگر چک‌لیست عوض شود،
     جواب‌ها هم همان لحظه عوض می‌شوند. گوگل هم این بخش را می‌فهمد و
     گاهی خودِ پرسش و پاسخ را در نتیجه نشان می‌دهد. */
  const firstCats = cats.slice(0, 4).join('، ');
  const early = j.tasks.filter(t => t.deadline <= 10).length;
  const faq = [
    [`چک‌لیست ماهانهٔ ${j.label} شاملِ چه کارهایی است؟`,
     `${fa(j.tasks.length)} کار در ${fa(cats.length)} دسته — از جمله ${esc(firstCats)}. ` +
     `هر کار مسئول و روزِ مهلتِ خودش را دارد و ${fa(early)} کار مهلتشان در ده روزِ اولِ ماه است.`],
    [`می‌توانم کارها را عوض کنم یا کارِ خودم را اضافه کنم؟`,
     `بله. این فهرست فقط دانهٔ اولیه است: از همان لحظهٔ ساختِ کارتابل، هر وظیفه را ` +
     `می‌توانید ویرایش کنید، پاک کنید یا کارِ تازه بنویسید. هیچ ردیفی قفل نیست.`],
    [`هر ماه باید از نو بنویسمشان؟`,
     `نه. ماهِ تازه که می‌سازید، کارهای تکرارشونده خودشان می‌آیند و ماه‌های گذشته هم ` +
     `سرِ جایشان می‌مانند تا هر وقت خواستید نگاهشان کنید.`],
    [`فقط همین چک‌لیست است؟`,
     `نه. کنارش برنامهٔ روزانه، داشبوردِ پیشرفتِ ماه، یک بخشِ رمزدار برای چیزهایی که ` +
     `نباید جایی نوشته شوند، و خروجیِ اکسل هست.`]
  ];
  const faqHtml = faq.map(([q, a]) =>
    `<details><summary>${esc(q)}</summary><p>${a}</p></details>`).join('\n');

  const others = jobList().filter(o => o.id !== id).map(o =>
    `<a href="/kar/${esc(o.id)}/">${o.icon} ${esc(o.label)}</a>`).join(' · ');

  /* تا امروز بینِ صفحه‌های شغلی و مقاله‌ها هیچ پیوندی نبود — نه یکی.
     بیست‌ودو صفحهٔ شغلی و چند مقاله که هیچ‌کدام دیگری را نمی‌شناخت:
     خواننده‌ای که «چک‌لیست ماهانه چیست» را خوانده راهی به چک‌لیستِ
     شغلِ خودش نداشت، و برعکس. */
  const readMore = articles.length
    ? `
  <h2>خواندنِ بیشتر</h2>
  <ul class="reads">${articles.map(a =>
      `<li><a href="/maghale/${esc(a.slug)}/">${esc(a.title)}</a>` +
      (a.excerpt ? `<span>${esc(String(a.excerpt).slice(0, 110))}</span>` : '') + '</li>').join('')}
  </ul>`
    : '';

  /* دادهٔ ساختاریافته: گوگل این را به‌شکلِ یک «راهنما» می‌فهمد و
     مرحله‌هایش را گاهی همان‌جا در نتیجه نشان می‌دهد. */
  const ld = {
    '@context': 'https://schema.org',
    '@type': 'HowTo',
    name: `چک‌لیست ماهانهٔ ${j.label}`,
    description: desc,
    url,
    inLanguage: 'fa-IR',
    step: j.tasks.map((t, i) => ({
      '@type': 'HowToStep', position: i + 1, name: t.task,
      text: `${t.category} — مسئول: ${t.owner} — مهلت: روزِ ${t.deadline} ماه`
    }))
  };

  const ldFaq = {
    '@context': 'https://schema.org',
    '@type': 'FAQPage',
    mainEntity: faq.map(([q, a]) => ({
      '@type': 'Question', name: q,
      acceptedAnswer: { '@type': 'Answer', text: a.replace(/<[^>]+>/g, '') }
    }))
  };

  return page({
    title, desc, url, width: '820px',
    ld: [ld, ldFaq, crumbs(base, [{ name: 'خانه', path: '/' }, { name: j.label, path: `/kar/${id}/` }])],
    extraTop: '<a class="btn hide-s" href="/#jobs">شغل‌های دیگر</a>',
    css: `
.meta{display:flex;gap:8px;flex-wrap:wrap;margin:0 0 28px}
table{width:100%;border-collapse:collapse;background:var(--white);
  border:1px solid var(--line);border-radius:var(--r);overflow:hidden;
  font-size:13.5px;box-shadow:var(--sh-1)}
th,td{padding:11px 15px;text-align:right;border-bottom:1px solid var(--line-soft)}
tr.cat th{background:var(--paper-2);font-size:11.5px;color:var(--ink-faint);
  font-weight:700;letter-spacing:.02em}
td.who,td.day{color:var(--ink-faint);white-space:nowrap;font-size:12.5px}
tbody tr:last-child td{border-bottom:none}
tbody tr:not(.cat):hover{background:var(--paper-2)}
.shot{margin:0 0 10px}
.shot img{width:100%;height:auto;display:block;border:1px solid var(--line);
  border-radius:var(--r);background:var(--white);box-shadow:var(--sh-1)}
.shot figcaption{margin-top:9px;font-size:12px;color:var(--ink-faint);text-align:center}
.faq details{background:var(--white);border:1px solid var(--line);border-radius:var(--r);
  padding:12px 17px;margin-bottom:9px;box-shadow:var(--sh-1)}
.faq details[open]{border-color:var(--brand)}
.faq summary{cursor:pointer;font-size:14px;font-weight:600;color:var(--ink)}
.faq p{margin:10px 0 2px;font-size:14px}
.cta{display:flex;gap:10px;flex-wrap:wrap;margin:30px 0}
.others{font-size:12.5px;color:var(--ink-faint);margin:36px 0 10px;line-height:2.6;
  padding-top:24px;border-top:1px solid var(--line-soft)}
.others a{color:var(--ink-soft);text-decoration:none}
.others a:hover{color:var(--brand)}
.reads{list-style:none;margin:0 0 10px;padding:0}
.reads li{padding:13px 0;border-bottom:1px solid var(--line-soft)}
.reads li:last-child{border-bottom:none}
.reads a{color:var(--brand);font-weight:600;font-size:15px;text-decoration:none}
.reads a:hover{text-decoration:underline}
.reads span{display:block;margin-top:4px;font-size:13px;color:var(--ink-soft);line-height:1.9}
`,
    body: `
  <h1>چک‌لیست ماهانهٔ ${esc(j.label)}</h1>
  <p class="lead">${esc(desc)}</p>
  <div class="meta chips">
    <span class="chip">${fa(j.tasks.length)} وظیفه</span>
    <span class="chip">${fa(cats.length)} دسته</span>
    <span class="chip">قابلِ ویرایش</span>
    <span class="chip">${j.icon} ${esc(j.label)}</span>
  </div>

  <h2>کارهای این ماه</h2>
  <table><tbody>
${rows}
  </tbody></table>

  <div class="cta">
    <a class="btn btn-main" href="/login">کارتابلِ خودم را بسازم</a>
    <a class="btn" href="/#jobs">شغل‌های دیگر</a>
  </div>

  <h2>کارتابل این شکلی است</h2>
  <figure class="shot">
    <a href="/shots/checklist.jpg" target="_blank" rel="noopener">
      <img src="/shots/checklist.jpg" width="1680" height="880" loading="lazy"
           alt="چک‌لیست ماهانه در کارتابل: دسته، وظیفه، مسئول، مهلت و وضعیت"></a>
    <figcaption>همین چک‌لیست، بعد از ساختنِ کارتابل</figcaption>
  </figure>

  <h2>پرسش‌های متداول</h2>
  <div class="faq">
${faqHtml}
  </div>

  <h2>این فهرست از کجا می‌آید؟</h2>
  <p>وقتی کارتابلِ تازه می‌سازید و شغلتان را انتخاب می‌کنید، دقیقاً همین
  ${fa(j.tasks.length)} وظیفه با همین دسته‌ها و مهلت‌ها داخلش نوشته می‌شود — نه یک
  جدولِ خالی. از همان لحظه هم هرکدامش را می‌توانید عوض کنید، پاک کنید یا کارِ خودتان
  را اضافه کنید. چیزی قفل نیست.</p>

${readMore}
  <div class="others"><strong>شغل‌های دیگر:</strong><br>${others}</div>`
  });
}
```


<a id="srckartabl-aijs"></a>
## `src/kartabl-ai.js`

```js
/* ---------- دستیار هوشمند کارتابل ----------

   دستیار روی Workers AI همان اکانت کلادفلری اجرا می‌شود که سایت رویش است،
   پس کلید جداگانه‌ای لازم ندارد و سهم رایگان روزانه دارد.

   کارِ اصلیِ این فایل جواب دادن نیست، خلاصه کردن است: مدل نباید کل JSON
   کارتابل را ببیند. اولاً جا نمی‌شود، ثانیاً مدل از توی JSON خام بد
   می‌فهمد و عدد اشتباه درمی‌آورد. پس این‌جا داده به یک متنِ فشرده و
   جدول‌مانند تبدیل می‌شود و هر جمعی که مدل در آن ضعیف است — جمع مبلغ‌ها،
   تعداد معوق‌ها — همین‌جا با حساب دقیق درمی‌آید و آماده به مدل می‌رسد.

   «دیتای شخصی» هیچ‌وقت وارد این متن نمی‌شود. آن بخش سمت مرورگر با رمز
   جداگانه رمزنگاری شده و سرور اصلاً بازش نمی‌کند؛ فرستادنش به مدل هم
   یعنی شکستنِ همان قولی که موقع ساختش داده شد. */

import Anthropic from '@anthropic-ai/sdk';

/* ---------- دو سرویس، یک دستیار ----------
   پیش‌فرض Workers AI رایگانِ کلادفلر است. اگر کلیدِ کلاد در تنظیمات گذاشته
   شود، همان لحظه جایش را می‌گیرد و دیگر سراغ مدل‌های رایگان نمی‌رویم.
   دلیلش کیفیت است: مدل‌های رایگان در فارسی متوسط‌اند و روی جدول‌های بلندِ
   کارتابل گیج می‌زنند. */
export const CLAUDE_MODEL = 'claude-opus-5';

/* همان مدل‌هایی که دستیارِ فروشگاه روی این اکانت با آن‌ها کار می‌کند، با
   همان ترتیب. دما را پایین گرفته‌ام چون این دستیار بیشتر باید از روی
   داده جواب بدهد تا از روی خیال. */
export const AI_ATTEMPTS = [
  { model: '@cf/meta/llama-3.3-70b-instruct-fp8-fast', temperature: 0.3 },
  { model: '@cf/meta/llama-3.3-70b-instruct-fp8-fast', temperature: 0.15 },
  { model: '@cf/meta/llama-3.1-8b-instruct-fast', temperature: 0.3 }
];

/* این مدل‌ها گاهی وسطِ جملهٔ فارسی یک واژهٔ چینی یا روسی می‌اندازند —
   همان دردسری که دستیارِ فروشگاه هم داشت. آن‌جا حرف‌های بیگانه را پاک
   می‌کنند، ولی این دستیار عمومی است و ممکن است کاربر واقعاً ترجمهٔ روسی
   یا متن چینی خواسته باشد؛ پاک کردن جواب را خراب می‌کند. پس فقط یک بار
   دوباره می‌پرسیم و اگر باز هم بود همان را دست‌نخورده تحویل می‌دهیم. */
const FOREIGN = new RegExp('[\\u0400-\\u052F\\u0530-\\u05FF\\u0900-\\u097F\\u0E00-\\u0E7F'
  + '\\u10A0-\\u10FF\\u1100-\\u11FF\\u2E80-\\u9FFF\\uA960-\\uA97F\\uAC00-\\uD7FF\\uF900-\\uFAFF]');

const MAX_CONTEXT = 14000;   /* کاراکترِ متنِ داده‌ها */
const MAX_ROWS = 50;         /* بیشتر از این از هر جدول نمی‌رود */
const MAX_TURNS = 12;        /* چند پیامِ آخرِ گفتگو */
/* با ۹۰۰ توکن، جوابِ کمی بلند وسط جمله بریده می‌شد و همان بریدگی به چشمِ
   «گیج زدن» می‌آمد، در حالی که مدل فقط جا کم آورده بود. */
const MAX_OUT = 1500;

const n0 = v => {
  const x = Number(v);
  return Number.isFinite(x) ? x : 0;
};
/* عددها با جداکنندهٔ هزارگان می‌روند؛ مدل این‌طوری کمتر رقم جا می‌اندازد */
const money = v => n0(v).toLocaleString('en-US');
const txt = v => String(v ?? '').replace(/\s+/g, ' ').trim();

/* تاریخ‌های کارتابل همه به شکل 1405/06/27 هستند، یعنی صفرِ ابتدایی دارند.
   پس مقایسهٔ رشته‌ای همان مقایسهٔ تاریخی است و به تبدیل تقویم نیاز نیست. */
const isPast = (due, today) => {
  const d = txt(due);
  return /^\d{4}\/\d{2}\/\d{2}$/.test(d) && !!today && d < today;
};

function table(rows, header) {
  if (!rows.length) return '(خالی)';
  const shown = rows.slice(0, MAX_ROWS).map(r => r.map(txt).join(' | '));
  const more = rows.length > MAX_ROWS ? `\n(… و ${rows.length - MAX_ROWS} ردیف دیگر که این‌جا نیامده)` : '';
  return header.join(' | ') + '\n' + shown.join('\n') + more;
}

const section = (title, body) => `\n## ${title}\n${body}\n`;

const monthLabel = key => String(key || '').split('|').reverse().join(' ');

/* ماهِ باز + ماه‌های بایگانی، همان‌طور که خودِ کارتابل می‌بیند */
function months(state) {
  const snap = Object.assign({}, state.monthsData || {});
  if (state.currentMonthKey)
    snap[state.currentMonthKey] = { tasks: state.tasks || [], days: state.days || [] };
  return snap;
}

function tasksPart(state, label) {
  const list = state.tasks || [];
  const by = s => list.filter(t => txt(t.status) === s).length;
  const head = `${list.length} ردیف — ${by('انجام شد')} انجام شده، ` +
               `${by('در حال انجام')} در حال انجام، ${by('انجام نشده')} انجام نشده`;
  return section(`${label} — ماه جاری (${head})`,
    table(list.map(t => [t.category, t.task, t.owner, t.deadline, t.status, t.priority, t.note]),
      ['دسته', 'عنوان', 'مسئول', 'مهلت', 'وضعیت', 'اولویت', 'یادداشت']));
}

function daysPart(state, companyLabel) {
  const list = state.days || [];
  return section(`برنامهٔ روزانه — ماه جاری (${list.length} روز)`,
    table(list.map(d => [d.day, d.createdDate, d.main, d.meet, d.company, d.status]),
      ['روز', 'تاریخ', 'کار اصلی', 'جلسه', companyLabel, 'وضعیت']));
}

function archivePart(state) {
  const snap = months(state);
  const keys = Object.keys(snap).filter(k => k !== state.currentMonthKey);
  if (!keys.length) return '';
  return section('ماه‌های بایگانی‌شده',
    table(keys.map(k => [monthLabel(k), (snap[k].tasks || []).length, (snap[k].days || []).length]),
      ['ماه', 'تعداد وظیفه', 'تعداد روز']));
}

/* ---------- کارتابل IT ---------- */
function itContext(state, db, today) {
  let s = '';
  s += tasksPart(state, 'چک‌لیست وظایف');
  s += daysPart(state, 'شرکت');

  const vm = db.vm || [];
  s += section(`سرورها (${vm.length})`,
    table(vm.map(m => [m.location, m.server, m.size, m.sizeUsed, m.sizeVib, m.schedule,
                       m.lastFullBackup, m.lastRestore, m.storage]),
      ['محل', 'سرور', 'حجم', 'حجم vbk', 'حجم vib', 'زمان‌بندی بکاپ',
       'آخرین بکاپ کامل', 'آخرین ری‌استور', 'استوریج']));

  const lines = db.lines || [];
  s += section(`خطوط MVPN (${lines.length})`,
    table(lines.map(l => [l.phone, l.owner, l.stage, l.ext, l.plan]),
      ['شماره', 'مالک', 'مرحله', 'داخلی', 'پلن']));

  const cs = db.companies || {};
  const names = Object.keys(cs);
  s += section(`شرکت‌ها و بازدیدها (${names.length} شرکت)`,
    table(names.map(nm => {
      const visits = cs[nm] || [];
      const last = visits[visits.length - 1] || {};
      return [nm, visits.length, last.dateStr, last.type];
    }), ['شرکت', 'تعداد بازدید', 'آخرین بازدید', 'نوع آخرین بازدید']));

  const dates = (state.remoteCheckDates || []).filter(d => txt(d));
  const roster = db.roster || [];
  if (roster.length) {
    const checks = state.remoteChecks || {};
    s += section(`چک‌لیست ریموت (${dates.length} روز ثبت‌شده)`,
      table(roster.map(m => {
        const c = checks[m.server] || {};
        const done = Object.keys(c).filter(k => c[k]).length;
        return [m.server, done, (state.remoteCheckDates || []).length];
      }), ['سرور', 'تعداد تیک‌خورده', 'تعداد روز']));
  }

  const log = db.dailyLog || {};
  const groups = Object.keys(log);
  if (groups.length)
    s += section('لاگ بکاپ روزانه', table(groups.map(g => {
      const e = log[g] || [];
      return [g, e.length, e.filter(x => x.done).length];
    }), ['گروه', 'تعداد ثبت', 'تعداد موفق']));

  s += archivePart(state);
  return s;
}

/* ---------- کارتابل مالی (سینا و رضا) ---------- */
function financeContext(state, db, today) {
  let s = '';
  s += tasksPart(state, 'چک‌لیست ماهانه');
  s += daysPart(state, 'طرف‌حساب');

  const inv = db.invoices || [];
  const invTotal = inv.reduce((a, x) => a + n0(x.amount), 0);
  const invPaid = inv.reduce((a, x) => a + n0(x.paid), 0);
  const invLate = inv.filter(x => isPast(x.dueDate, today) && n0(x.paid) < n0(x.amount));
  s += section(`فاکتورها / مطالبات از مشتری (${inv.length} ردیف — جمع کل ${money(invTotal)}، ` +
               `وصول‌شده ${money(invPaid)}، مانده ${money(invTotal - invPaid)}، ` +
               `${invLate.length} فاکتورِ سررسیدگذشته و وصول‌نشده)`,
    table(inv.map(x => [x.invoiceNo, x.customer, x.date, x.dueDate, money(x.amount), money(x.paid), x.status]),
      ['شماره', 'مشتری', 'تاریخ', 'سررسید', 'مبلغ', 'پرداخت‌شده', 'وضعیت']));

  const pay = db.payables || [];
  const payTotal = pay.reduce((a, x) => a + n0(x.amount), 0);
  const payLate = pay.filter(x => isPast(x.dueDate, today));
  s += section(`بدهی‌ها و پرداخت‌ها (${pay.length} ردیف — جمع ${money(payTotal)}، ` +
               `${payLate.length} ردیفِ سررسیدگذشته به مبلغ ${money(payLate.reduce((a, x) => a + n0(x.amount), 0))})`,
    table(pay.map(x => [x.beneficiary, x.project, x.dueDate, x.subject, money(x.amount)]),
      ['ذی‌نفع', 'پروژه', 'سررسید', 'موضوع', 'مبلغ']));

  const pn = db.payableNotes || [];
  s += section(`اسناد پرداختنی نزد دیگران (${pn.length} ردیف — جمع ${money(pn.reduce((a, x) => a + n0(x.amount), 0))})`,
    table(pn.map(x => [x.checkNo, x.dueDate, money(x.amount), x.beneficiary, x.subject]),
      ['شماره چک', 'سررسید', 'مبلغ', 'ذی‌نفع', 'موضوع']));

  const rn = db.receivableNotes || [];
  s += section(`اسناد دریافتنی به نفع شرکت (${rn.length} ردیف — جمع ${money(rn.reduce((a, x) => a + n0(x.amount), 0))})`,
    table(rn.map(x => [x.checkNo, x.dueDate, money(x.amount), x.buyer, x.subject]),
      ['شماره چک', 'سررسید', 'مبلغ', 'خریدار', 'موضوع']));

  const ex = db.expenses || [];
  const sources = ex.filter(x => txt(x.type).includes('منبع'));
  const uses = ex.filter(x => !txt(x.type).includes('منبع'));
  s += section(`منابع و مصارف (${ex.length} ردیف — جمع منابع ${money(sources.reduce((a, x) => a + n0(x.amount), 0))}، ` +
               `جمع مصارف ${money(uses.reduce((a, x) => a + n0(x.amount), 0))})`,
    table(ex.map(x => [x.date, x.type, x.category, x.description, money(x.amount), x.paymentMethod]),
      ['تاریخ', 'نوع', 'دسته', 'شرح', 'مبلغ', 'روش پرداخت']));

  const bank = db.bank || [];
  s += section(`حساب‌های بانکی (${bank.length} حساب — جمع نقدینگی ${money(bank.reduce((a, x) => a + n0(x.balance), 0))})`,
    table(bank.map(x => [x.accountName, x.bank, x.accountNumber, money(x.balance), x.note]),
      ['نام حساب', 'بانک', 'شماره حساب', 'موجودی', 'یادداشت']));

  const bud = db.budget || [];
  s += section(`بودجه‌بندی (${bud.length} ردیف)`,
    table(bud.map(x => [x.period, x.category, money(x.budgetAmount), money(x.actualAmount),
                        money(n0(x.actualAmount) - n0(x.budgetAmount))]),
      ['دوره', 'دسته', 'بودجه', 'واقعی', 'اختلاف']));

  const parties = db.parties || [];
  s += section(`طرف‌حساب‌ها (${parties.length})`,
    table(parties.map(x => [x.name, x.type, x.phone, x.contact, x.note]),
      ['نام', 'نوع', 'تلفن', 'مسئول تماس', 'یادداشت']));

  s += archivePart(state);
  return s;
}

/* ---------- سؤال به کارتابل ربط دارد یا نه؟ ----------
   مدل‌های کوچکِ رایگان با چند هزار کلمه جدولِ فارسی جلوی چشمشان، جوابِ
   سادهٔ یک سؤالِ بی‌ربط را هم خراب می‌کنند: می‌روند سراغ داده و از سؤال
   دور می‌افتند. پس وقتی سؤال ربطی به کارتابل ندارد فقط سرفصل‌ها را
   می‌فرستیم، نه جدول‌ها را. برای کلاد این کار را نمی‌کنیم؛ آن با متنِ
   بلند مشکلی ندارد و نبودنِ داده بیشتر ضرر دارد تا بودنش.

   فهرست عمداً دست‌ودل‌بازانه است و کلمه‌های عمومیِ «چقدر / چند / کدام /
   فهرست» را هم دارد. جهتِ خطا مهم است: اگر یک سؤالِ عمومی الکی داده
   بگیرد، نهایتاً کمی حواسِ مدل پرت می‌شود؛ ولی اگر یک سؤالِ کارتابلی
   داده نگیرد، جوابِ «در کارتابل نیست» می‌گیرد که غلط است. پس در شک،
   داده را می‌فرستیم. (اولین نسخه‌اش همین را نداشت و «وضعیت چطور است؟»
   را رد کرد.) */
const WORDS_COMMON = ['کارتابل','ماه','وظیفه','وظایف','چک‌لیست','چکلیست','برنامه',
  'روزانه','مهلت','سررسید','اولویت','عقب','معوق','بایگانی','داشبورد','مسئول','خلاصه',
  'وضعیت','چقدر','چند','تعداد','جمع','فهرست','لیست','کدام','بیشترین','کمترین',
  'مانده','پیگیری','گزارش','هفته'];
const WORDS_IT = ['سرور','بکاپ','پشتیبان','ری‌استور','ریستور','استوریج','شرکت','بازدید',
  'ریموت','حضوری','خط','داخلی','پلن','دیتاسنتر','لاگ','mvpn','vm','srv'];
const WORDS_FIN = ['فاکتور','مشتری','بدهی','طلب','مطالبات','پرداخت','چک','سند','اسناد',
  'هزینه','منابع','مصارف','بانک','حساب','موجودی','نقدینگی','بودجه','طرف‌حساب','تامین‌کننده',
  'تأمین‌کننده','ذی‌نفع','ذینفع','مبلغ','تومان','ریال','وصول','دریافتنی','پرداختنی','پروژه'];

export function looksPlannerRelated(messages, panelKind) {
  /* کارتابلِ عمومی هیچ حوزهٔ خاصی ندارد، پس فقط کلمه‌های مشترک. */
  const extra = panelKind === 'it' ? WORDS_IT : panelKind === 'fin' ? WORDS_FIN : [];
  const words = WORDS_COMMON.concat(extra);
  /* سه پیامِ آخرِ کاربر، نه فقط آخری: «آن‌ها را مرتب کن» به‌تنهایی هیچ
     کلمهٔ کارتابلی ندارد ولی دنبالهٔ سؤالِ قبلی است. */
  const recent = (Array.isArray(messages) ? messages : [])
    .filter(m => m && m.role === 'user').slice(-3)
    .map(m => txt(m.content).toLowerCase()).join(' ');
  return words.some(w => recent.includes(w));
}

/* کارتابلِ عمومی: فقط چک‌لیست و برنامهٔ روزانه — جدولِ تخصصی ندارد. */
function generalContext(state) {
  return tasksPart(state, 'چک‌لیست ماهانه') + daysPart(state, 'مربوط به');
}

/* ---------- ساختنِ متنِ داده‌ها ---------- */
export function buildAiContext(panel, state, db, today, detail = true) {
  const st = state || {};
  const database = db || {};
  let s = `# ${panel.title}\n`;
  if (today) s += `تاریخِ امروز: ${today}\n`;
  s += `ماهِ بازِ کارتابل: ${monthLabel(st.currentMonthKey) || '—'}\n`;

  if (detail) {
    /* بر اساس «نوع» تصمیم می‌گیریم نه شناسه: شناسه حالا اسمِ آدرس است
       (siamak) و می‌تواند هر چیزی باشد، ولی نوع همیشه it یا fin است. */
    s += panel.kind === 'it' ? itContext(st, database, today)
       : panel.kind === 'fin' ? financeContext(st, database, today)
       : generalContext(st);
  } else {
    /* حالتِ خلاصه: مدل بداند کارتابل چه دارد، بی‌آنکه جدول‌ها حواسش را پرت کنند */
    const c = panel.counts(st, database);
    s += '\n(این سؤال به نظر ربطی به کارتابل ندارد، پس فقط سرفصل‌ها آمده. اگر کاربر ' +
         'جزئیاتِ کارتابل را خواست، بگو با یک کلمهٔ روشن‌تر دوباره بپرسد تا داده‌ها را ببینی.)\n' +
         section('سرفصل‌های کارتابل',
           Object.entries(c).map(([k, v]) => k + ': ' + v).join(' · ') +
           '\nوظایف ماه جاری: ' + (st.tasks || []).length +
           ' · روزهای ثبت‌شده: ' + (st.days || []).length);
  }

  if (st.personalVault && st.personalVault.cipher)
    s += '\n## دیتای شخصی\nاین بخش با رمزِ جداگانه‌ای سمتِ مرورگر رمزنگاری شده و سرور کلیدش را ندارد، ' +
         'پس محتوایش این‌جا نیست و دستیار نمی‌تواند دربارهٔ آن جواب بدهد.\n';

  if (s.length > MAX_CONTEXT)
    s = s.slice(0, MAX_CONTEXT) + '\n\n(متنِ داده‌ها از این‌جا به بعد بریده شد چون بلند بود.)';
  return s;
}

/* ---------- دستور کارِ مدل ----------
   دستیار عمداً «دستیارِ کارتابل» نیست، «دستیارِ عمومی‌ای است که کارتابل را
   هم می‌بیند». اگر جور دیگری نوشته شود مدل خودش را حبس می‌کند توی داده‌ها و
   به سؤالِ بی‌ربط جواب نمی‌دهد یا می‌گوید «در کارتابل نیست» — که خواستهٔ
   کاربر نبود. پس اول آزادی‌اش گفته می‌شود، بعد سخت‌گیریِ عددی، و آن
   سخت‌گیری فقط به سؤال‌های خودِ کارتابل بند است. */
function systemPrompt(panel, context) {
  return [
    `تو دستیارِ هوشمندِ «${panel.title}» هستی. دو کار از تو برمی‌آید:`,
    '',
    '۱. به هر سؤالی جواب بدهی — ترجمه، نوشتن متن، توضیح یک موضوع، کد،',
    '   ایده دادن، هر چیز دیگری. در این کار هیچ محدودیتی نداری و لازم',
    '   نیست جوابت ربطی به کارتابل داشته باشد.',
    '۲. داده‌های همین کارتابل را هم می‌بینی (پایین آمده)، پس سؤال‌های',
    '   مربوط به خودِ کارتابل را هم جواب می‌دهی.',
    '',
    'قاعده‌ها:',
    '• فارسی جواب بده، مگر کاربر به زبان دیگری بپرسد.',
    '• کوتاه و روشن. فهرست را تیتروار بده، نه جدولِ بلند.',
    '• وقتی سؤال دربارهٔ خودِ کارتابل است: فقط از داده‌های پایین جواب بده.',
    '  اگر چیزی آن‌جا نیست صریح بگو «در کارتابل نیست» و عدد از خودت نساز.',
    '• جمع‌ها و شمارش‌هایی که در عنوانِ هر بخشِ داده‌ها آمده دقیق حساب',
    '  شده‌اند؛ همان‌ها را بگو و دوباره خودت جمع نزن.',
    '• وقتی سؤال ربطی به کارتابل ندارد، آزادانه و کامل جواب بده و خودت را',
    '  به این داده‌ها محدود نکن. نگو «در کارتابل نیست» — آن جمله فقط برای',
    '  سؤال‌هایی است که واقعاً دربارهٔ کارتابل‌اند.',
    '',
    '--- داده‌های کارتابل ---',
    context
  ].join('\n');
}

/* ---------- کلاد ----------
   وقتی کلید هست از این‌جا می‌رود. استریم می‌گیریم نه برای اینکه تکه‌تکه
   نشان بدهیم — مرورگر یک جواب کامل می‌خواهد — بلکه چون با سقفِ توکنِ بالا
   درخواستِ معمولی ممکن است به مهلتِ HTTP بخورد.

   fallbacks روشن است: اگر طبقه‌بندِ ایمنیِ کلاد درخواستی را رد کند، خودِ
   سرورِ آنتروپیک همان درخواست را روی مدل دیگری اجرا می‌کند و جوابش را
   می‌دهد، به‌جای اینکه کاربر یک ردِ خشک ببیند. */
async function askClaude(key, panel, turns, context) {
  const client = new Anthropic({ apiKey: key });
  try {
    const stream = client.beta.messages.stream({
      model: CLAUDE_MODEL,
      max_tokens: 16000,
      output_config: { effort: 'medium' },
      betas: ['server-side-fallback-2026-07-01'],
      fallbacks: 'default',
      system: systemPrompt(panel, context),
      messages: turns
    });
    const msg = await stream.finalMessage();
    /* رد شدن، خطا نیست: پاسخ ۲۰۰ برمی‌گردد با stop_reason: "refusal" و
       content که می‌تواند خالی باشد. پس اول همین را نگاه می‌کنیم. */
    if (msg.stop_reason === 'refusal')
      return { ok: false, status: 502,
        error: 'کلاد به این درخواست جواب نداد. جور دیگری بپرسید.' };
    const reply = txt(msg.content.filter(b => b.type === 'text').map(b => b.text).join('\n'));
    if (!reply) return { ok: false, error: 'کلاد جوابِ خالی داد.', status: 502 };
    return { ok: true, reply, model: msg.model || CLAUDE_MODEL, via: 'claude' };
  } catch (e) {
    const m = (e && e.message) || String(e);
    /* کلیدِ غلط یا تمام‌شدنِ اعتبار را جدا می‌گوییم، وگرنه کاربر دنبالِ
       ایرادِ کارتابل می‌گردد در حالی که مشکل از حسابِ آنتروپیک است. */
    if (e && (e.status === 401 || e.status === 403))
      return { ok: false, status: 502, error: 'کلیدِ کلاد پذیرفته نشد. در تنظیمات دوباره بگذاریدش.' };
    if (e && e.status === 429)
      return { ok: false, status: 502, error: 'کلاد فعلاً شلوغ است یا اعتبار حساب تمام شده. کمی بعد.' };
    return { ok: false, status: 502, error: 'کلاد جواب نداد — ' + m };
  }
}

/* ---------- صدا زدن مدل ---------- */
export async function askKartablAI(env, panel, messages, context, opts = {}) {
  const claudeKey = txt(opts.claudeKey);
  const attempts = opts.attempts || AI_ATTEMPTS;
  if (!claudeKey && !env.AI)
    return { ok: false, error: 'دستیار فعلاً در دسترس نیست.', status: 503 };

  const turns = (Array.isArray(messages) ? messages : [])
    .filter(m => m && (m.role === 'user' || m.role === 'assistant') && txt(m.content))
    .slice(-MAX_TURNS)
    .map(m => ({ role: m.role, content: String(m.content).slice(0, 4000) }));
  if (!turns.length || turns[turns.length - 1].role !== 'user')
    return { ok: false, error: 'پیامی برای جواب دادن نیامد.', status: 400 };

  if (claudeKey) return askClaude(claudeKey, panel, turns, context);

  /* اگر خودِ کاربر به خطِ بیگانه نوشته یا خواسته، جوابِ بیگانه اشکالی ندارد */
  const userForeign = turns.some(t => t.role === 'user' && FOREIGN.test(t.content));

  const payload = {
    messages: [{ role: 'system', content: systemPrompt(panel, context) }, ...turns],
    max_tokens: MAX_OUT
  };

  let dirty = null, dirtyModel = '';
  let last = 'مدلی جواب نداد.';
  for (const a of attempts) {
    try {
      const r = await env.AI.run(a.model, Object.assign({ temperature: a.temperature }, payload));
      const reply = txt(r && (r.response ?? r.result ?? ''));
      if (!reply) { last = 'مدل جوابِ خالی داد.'; continue; }
      if (userForeign || !FOREIGN.test(reply)) return { ok: true, reply, model: a.model, via: 'workers-ai' };
      /* آلوده بود: نگهش می‌داریم و یک بار دیگر می‌پرسیم */
      if (!dirty) { dirty = reply; dirtyModel = a.model; }
    } catch (e) {
      last = (e && e.message) || String(e);
    }
  }
  if (dirty) return { ok: true, reply: dirty, model: dirtyModel, via: 'workers-ai' };
  /* پیامِ فنی را نگه می‌داریم ولی جلویش یک جملهٔ فارسی می‌گذاریم، وگرنه
     کاربر یک خط انگلیسیِ خام می‌بیند که چیزی از آن دستگیرش نمی‌شود. */
  return { ok: false, error: 'دستیار جواب نداد — ' + last, status: 502 };
}
```


<a id="srckartabl-diffjs"></a>
## `src/kartabl-diff.js`

```js
/* ==================== تاریخچهٔ ردیفی ====================

   کارتابل از قبل «نسخه‌های پیشین» داشت، ولی هر نسخه یک عکسِ کاملِ
   کارتابل بود و بس. یعنی برای فهمیدنِ «چه کسی مبلغِ این فاکتور را
   عوض کرد؟» تنها راه این بود که نسخهٔ قدیمی را برگردانی، نگاه کنی،
   و بعد دوباره نسخهٔ تازه را برگردانی — یعنی برای *دیدن* باید
   دادهٔ زنده را دستکاری می‌کردی. عملاً هیچ‌کس این کار را نمی‌کرد.

   این فایل همان عکس‌ها را کنار هم می‌گذارد و می‌گوید دقیقاً کدام
   ردیف و کدام خانه عوض شده. هیچ جدولِ تازه‌ای لازم ندارد و هیچ
   چیزی هم به حجمِ کارتابل اضافه نمی‌کند.

   یک سختیِ واقعی این وسط هست که باید صادقانه گفته شود: ردیف‌های
   کارتابل شناسهٔ ثابت ندارند. یک آرایه‌اند و بس. پس اگر کسی ردیفِ
   سوم را پاک کند، همهٔ ردیف‌های بعدی یک پله بالا می‌آیند و مقایسهٔ
   «ردیفِ چهارم با ردیفِ چهارم» می‌گوید همهٔ ردیف‌ها عوض شده‌اند.

   راهش این است: هر جدول یک «ستونِ شناسه» دارد — شمارهٔ فاکتور، نامِ
   سرور، شمارهٔ خط — و ردیف‌ها با همان جفت می‌شوند، نه با جایشان.
   آن‌جا که چنین ستونی نیست یا تکراری است، به ناچار با جا جفت
   می‌شوند و این را هم می‌گوییم تا کسی به جوابِ مبهم اعتمادِ بی‌جا
   نکند. */

/* ستونی که هر جدول را با آن می‌شناسیم. ترتیب مهم است: اولین ستونی
   که در ردیف پر باشد انتخاب می‌شود. */
const KEY_FIELDS = {
  vm: ['server'],
  lines: ['phone', 'extFull', 'ext'],
  parties: ['name'],
  invoices: ['invoiceNo', 'customer'],
  payables: ['beneficiary', 'project'],
  payableNotes: ['checkNo'],
  receivableNotes: ['checkNo'],
  expenses: ['description'],
  bank: ['accountNumber', 'accountName'],
  budget: ['category'],
  roster: ['name', 'server'],
};

/* ستون‌هایی که اگر نامشان را ندانیم، باز هم حدسِ خوبی‌اند. */
const GENERIC_KEYS = ['server', 'invoiceNo', 'checkNo', 'name', 'title', 'phone',
                      'host', 'beneficiary', 'accountNumber', 'no', 'number', 'code'];

/* نامِ فارسیِ ستون‌ها — همان‌هایی که در خروجیِ اکسل هم همین‌اند.
   هرچه این‌جا نباشد با نامِ خامِ خودش نشان داده می‌شود؛ نامِ خام از
   هیچ بهتر است و دروغ هم نمی‌گوید. */
const FIELD_LABEL = {
  server: 'سرور', location: 'محل', size: 'حجم', sizeUsed: 'حجمِ مصرفی',
  sizeVib: 'حجمِ بکاپ', schedule: 'زمان‌بندی', lastRestore: 'آخرین تستِ ری‌استور',
  lastFullBackup: 'آخرین بکاپِ کامل', time: 'ساعت', storage: 'مخزن',
  phone: 'شماره', owner: 'صاحب', stage: 'مرحله', ext: 'داخلی',
  extFull: 'داخلیِ کامل', plan: 'طرح',
  name: 'نام', type: 'نوع', contact: 'مسئول تماس', note: 'یادداشت',
  enteredBy: 'واردکننده',
  invoiceNo: 'شمارهٔ فاکتور', customer: 'مشتری', date: 'تاریخ',
  dueDate: 'سررسید', amount: 'مبلغ', paid: 'پرداخت‌شده', status: 'وضعیت',
  supplier: 'تأمین‌کننده', vendor: 'فروشنده', payee: 'در وجه', payer: 'پرداخت‌کننده',
  no: 'شماره', number: 'شماره', serial: 'سریال', account: 'حساب',
  accountNo: 'شمارهٔ حساب', title: 'عنوان', desc: 'شرح',
  beneficiary: 'ذی‌نفع', project: 'پروژه', subject: 'شرح', checkNo: 'شمارهٔ چک',
  buyer: 'خریدار', category: 'دسته', description: 'شرح', paymentMethod: 'روشِ پرداخت',
  accountName: 'نامِ حساب', accountNumber: 'شمارهٔ حساب', bank: 'بانک',
  balance: 'موجودی', period: 'دوره', budgetAmount: 'بودجه', actualAmount: 'عملکرد',
  deadline: 'مهلت', done: 'انجام شد', task: 'وظیفه', day: 'روز',
};

const LABEL = {
  vm: 'سرورها', lines: 'خطوط MVPN', roster: 'چک‌لیست ریموت',
  parties: 'طرف‌حساب‌ها', invoices: 'فاکتورها', payables: 'بدهی‌ها',
  payableNotes: 'اسناد پرداختنی', receivableNotes: 'اسناد دریافتنی',
  expenses: 'هزینه‌ها', bank: 'حساب‌های بانکی', budget: 'بودجه',
  companies: 'شرکت‌ها', dailyLog: 'بکاپ روزانه',
};

export const fieldLabel = f => FIELD_LABEL[f] || f;
export const tableLabel = k => LABEL[k] || k;

const isRow = x => x && typeof x === 'object' && !Array.isArray(x);
const txt = v => v === null || v === undefined ? '' : String(v);

/* ستونی که ردیف‌های این آرایه را با آن جفت می‌کنیم — یا هیچ، که
   یعنی ناچاریم با جا جفت کنیم. */
function keyFieldOf(table, A, B) {
  const want = (KEY_FIELDS[table] || []).concat(GENERIC_KEYS);
  /* یکتایی باید *در هر نسخه جداگانه* سنجیده شود، نه روی دو نسخهٔ
     به‌هم‌چسبیده. نسخهٔ اول این کار را می‌کرد و نتیجه‌اش این بود که
     هر ردیفی که در هر دو نسخه بود «تکراری» حساب می‌شد — یعنی دقیقاً
     ردیف‌های دست‌نخورده، که بیشترِ ردیف‌ها همان‌اند. پس ستونِ شناسه
     تقریباً هیچ‌وقت انتخاب نمی‌شد و همه‌چیز با جا جفت می‌شد: همان
     چیزی که این فایل برای درست‌کردنش نوشته شده بود. */
  const okIn = (rows, f) => {
    if (!rows.length) return true;
    const vals = rows.map(r => txt(isRow(r) ? r[f] : '').trim()).filter(Boolean);
    return vals.length >= Math.max(1, Math.floor(rows.length * 0.8)) &&
           new Set(vals).size === vals.length;
  };
  for (const f of want) {
    /* دست‌کم یک طرف باید ردیف داشته باشد، وگرنه «هر دو خالی» هر
       ستونی را قبول می‌کرد. */
    if (!A.length && !B.length) return '';
    if (okIn(A, f) && okIn(B, f)) return f;
  }
  return '';
}

/* دو ردیف، خانه به خانه. کلیدهایی که با _ شروع می‌شوند مالِ خودِ
   صفحه‌اند (مثلِ _x که جای ردیف در فایلِ اکسل را نگه می‌دارد) و
   تغییرشان برای آدم معنایی ندارد. */
function rowFields(a, b) {
  const out = [];
  const keys = [...new Set(Object.keys(a || {}).concat(Object.keys(b || {})))]
    .filter(k => !k.startsWith('_'));
  for (const k of keys) {
    const x = txt(a ? a[k] : ''), y = txt(b ? b[k] : '');
    if (x !== y) out.push({ f: k, label: fieldLabel(k), from: x, to: y });
  }
  return out;
}

const rowName = (r, kf) => kf ? txt(r[kf]).trim()
  : (txt(r.name) || txt(r.server) || txt(r.title) || txt(r.invoiceNo) || '').trim();

/* یک آرایه از ردیف‌ها، قبل و بعد. */
function diffRows(table, before, after) {
  const A = Array.isArray(before) ? before.filter(isRow) : [];
  const B = Array.isArray(after) ? after.filter(isRow) : [];
  const kf = keyFieldOf(table, A, B);
  const g = { table, label: tableLabel(table), by: kf ? fieldLabel(kf) : '',
              exact: !!kf, added: [], removed: [], changed: [] };

  if (kf) {
    const mapOf = rows => { const m = new Map();
      for (const r of rows) { const k = txt(r[kf]).trim(); if (k && !m.has(k)) m.set(k, r); }
      return m; };
    const ma = mapOf(A), mb = mapOf(B);
    for (const [k, r] of mb) if (!ma.has(k)) g.added.push({ name: k, row: r });
    for (const [k, r] of ma) if (!mb.has(k)) g.removed.push({ name: k, row: r });
    for (const [k, r] of ma) {
      if (!mb.has(k)) continue;
      const fields = rowFields(r, mb.get(k));
      if (fields.length) g.changed.push({ name: k, fields });
    }
  } else {
    /* بی‌ستونِ شناسه: جفت‌کردن با جا. اگر ردیفی از وسط پاک شده باشد
       این جواب شلوغ می‌شود، و exact:false همین را می‌گوید. */
    const n = Math.max(A.length, B.length);
    for (let i = 0; i < n; i++) {
      const a = A[i], b = B[i];
      if (a && !b) { g.removed.push({ name: rowName(a, '') || ('ردیفِ ' + (i + 1)), row: a }); continue; }
      if (!a && b) { g.added.push({ name: rowName(b, '') || ('ردیفِ ' + (i + 1)), row: b }); continue; }
      if (!a || !b) continue;
      const fields = rowFields(a, b);
      if (fields.length)
        g.changed.push({ name: rowName(a, '') || ('ردیفِ ' + (i + 1)), fields });
    }
  }
  g.n = g.added.length + g.removed.length + g.changed.length;
  return g;
}

/* ---------- کلِ یک بلوب ----------
   درخت را می‌گردد و هر آرایه‌ای از ردیف‌ها را که پیدا کرد مقایسه
   می‌کند. هم «db» (جدول‌ها) و هم «state» (ماه‌ها و چک‌لیست‌ها) از
   همین راه می‌گذرند، چون هر دو همین شکل‌اند: شیءهایی که آرایه‌هایی
   از ردیف دارند. */
function walk(before, after, path, groups, depth) {
  if (depth > 4) return;
  const keys = [...new Set(Object.keys(before || {}).concat(Object.keys(after || {})))];
  for (const k of keys) {
    if (k.startsWith('_')) continue;
    const a = before ? before[k] : undefined, b = after ? after[k] : undefined;
    const here = path ? path + ' › ' + (LABEL[k] || k) : (LABEL[k] || k);
    if (Array.isArray(a) || Array.isArray(b)) {
      const g = diffRows(k, a, b);
      if (g.n) { g.path = here; groups.push(g); }
    } else if (isRow(a) || isRow(b)) {
      walk(isRow(a) ? a : {}, isRow(b) ? b : {}, here, groups, depth + 1);
    } else {
      const x = txt(a), y = txt(b);
      if (x !== y) {
        /* یک خانهٔ تکی، نه ردیف. مثلِ نامِ ماهِ جاری. */
        groups.push({ table: k, label: LABEL[k] || k, path: here, exact: true,
                      by: '', added: [], removed: [], n: 1,
                      changed: [{ name: '', fields: [{ f: k, label: fieldLabel(k), from: x, to: y }] }] });
      }
    }
  }
}

/* «دیتای شخصی» رمزگشایی نمی‌شود و نباید هم بشود؛ تغییرش فقط به
   صورتِ «عوض شد» دیده می‌شود، نه محتوایش. */
const SECRET = new Set(['vault', 'vaultData', 'personal']);

export function diffBlobs(before, after) {
  const groups = [];
  const a = isRow(before) ? before : {}, b = isRow(after) ? after : {};
  const strip = o => { const c = {}; for (const [k, v] of Object.entries(o))
    if (!SECRET.has(k)) c[k] = v; return c; };
  walk(strip(a), strip(b), '', groups, 0);

  for (const k of SECRET) {
    if (!(k in a) && !(k in b)) continue;
    if (JSON.stringify(a[k] || null) !== JSON.stringify(b[k] || null))
      groups.push({ table: k, label: 'دیتای شخصی', path: 'دیتای شخصی', exact: true,
                    by: '', added: [], removed: [], n: 1, secret: true,
                    changed: [{ name: '', fields: [{ f: k, label: 'دیتای شخصی',
                      from: '—', to: 'عوض شد (محتوایش رمزگذاری‌شده است)' }] }] });
  }

  groups.sort((x, y) => y.n - x.n);
  return { groups, n: groups.reduce((s, g) => s + g.n, 0) };
}
```


<a id="srckartabl-digestjs"></a>
## `src/kartabl-digest.js`

```js
/* ---------- خلاصهٔ صبحگاهیِ کارتابل ----------

   تا امروز کارتابل فقط «کشیدنی» بود: چکی که فردا سررسید دارد، تستِ
   ری‌استوری که سه ماه است انجام نشده و کارِ عقب‌افتادهٔ چک‌لیست همه
   در خودِ صفحه دیده می‌شدند و بیرون نمی‌آمدند. زنگولهٔ کنارِ ساعت هم
   همین‌طور: تا کسی کارتابل را باز نکند، هیچ خبری به او نمی‌رسد.

   این فایل همان خبرها را صبح‌ها می‌فرستد.

   سه قاعده، و هر سه عمدی‌اند:

   یک) قاعده‌ها همان قاعده‌های زنگوله‌اند (public/_t/p/bell.tpl): کارِ
   عقب‌افتاده یعنی «مهلتش گذشته و انجام نشده»، نه چیز دیگر. اگر این دو
   جا با هم فرق می‌کردند، کاربر یک عدد در پیام می‌دید و عددِ دیگری در
   صفحه — و آن‌وقت به هیچ‌کدام اعتماد نمی‌کرد.

   دو) «دیتای شخصی» اصلاً این‌جا نمی‌آید. سرور آن را رمزگشایی نمی‌کند و
   نمی‌تواند هم بکند؛ حتی تعدادِ موردهایش هم از این‌جا درنمی‌آید. همان
   قولی که سرِ ساختنش داده شد.

   سه) اگر چیزی برای گفتن نباشد، هیچ پیامی نمی‌رود. صبحِ ساکت یعنی
   چیزی سرِ جایش نیست‌ نمانده. برای اینکه «ساکت» با «خراب» اشتباه
   نشود، هر اجرا در تنظیمات ثبت می‌شود و پنل ادمین نشانش می‌دهد.

   خودِ ساختنِ متن یک تابعِ خالص است (buildDigest): نه دیتابیس می‌خواهد
   نه شبکه، پس می‌شود مستقیم آزمودش. */

import { getSetting, setSetting, allPanels, loadKartabl, siteBots,
         BOT_API } from './kartabl.js';
import { pairedChats, offButton } from './digest-link.js';

/* ---------- تاریخ ----------
   همان شکلی که getTodayJalaliStr در صفحه می‌سازد: رقمِ انگلیسی،
   «۱۴۰۵/۱۰/۰۵». با رقمِ انگلیسی و صفرِ ابتدایی، مقایسهٔ رشته‌ای همان
   مقایسهٔ تاریخی است و به تبدیلِ تقویم نیاز نیست.

   منطقهٔ زمانی صریح است و تهران: سرور با گرینویچ کار می‌کند و شب‌ها
   تاریخِ گرینویچ یک روز از تهران عقب است. بی این، خلاصهٔ ساعتِ چهارِ
   صبح دربارهٔ «دیروز» حرف می‌زد. */
export function jalali(ms) {
  try {
    const g = {};
    new Intl.DateTimeFormat('en-u-ca-persian-nu-latn',
      { timeZone: 'Asia/Tehran', year: 'numeric', month: '2-digit', day: '2-digit' })
      .formatToParts(new Date(ms))
      .forEach(x => { g[x.type] = x.value; });
    if (!g.year) return '';
    return `${String(g.year).padStart(4, '0')}/${g.month}/${g.day}`;
  } catch { return ''; }
}

/* «n روزِ دیگر» بدون تبدیلِ تقویم: همان لحظه را n روز جلو می‌بریم و
   دوباره شمسی‌اش می‌کنیم. این‌طور مرزِ ماه و سال و سالِ کبیسه خودبه‌خود
   درست درمی‌آید. */
export const jalaliPlus = (ms, days) => jalali(ms + days * 86400000);

const DATE_RE = /^\d{4}\/\d{2}\/\d{2}$/;
const FA_DIGIT = '۰۱۲۳۴۵۶۷۸۹';

/* رقم‌های فارسی و عربی را لاتین می‌کند — عینِ latin() در زنگوله. دادهٔ
   قدیمیِ کارتابل هر دو شکل را دارد و بی این، نصفِ تاریخ‌ها از قلم
   می‌افتادند. */
export function latin(v) {
  return String(v == null ? '' : v)
    .replace(/[۰-۹]/g, d => String('۰۱۲۳۴۵۶۷۸۹'.indexOf(d)))
    .replace(/[٠-٩]/g, d => String('٠١٢٣٤٥٦٧٨٩'.indexOf(d)))
    .trim();
}

/* تاریخِ قابلِ مقایسه، یا رشتهٔ خالی. هر چیزِ دیگری — «نامشخص»، «—»،
   تاریخِ نصفه — خالی حساب می‌شود و در هیچ شمارشی نمی‌آید. سکوت بهتر از
   عددِ غلط است. */
export const asDate = v => { const d = latin(v); return DATE_RE.test(d) ? d : ''; };

const faN = v => String(v).replace(/\d/g, d => FA_DIGIT[+d]);
const money = v => {
  const x = Number(v);
  return faN((Number.isFinite(x) ? Math.round(x) : 0).toLocaleString('en-US'))
    .replace(/,/g, '٬');
};
const txt = v => String(v ?? '').replace(/\s+/g, ' ').trim();
const n0 = v => { const x = Number(v); return Number.isFinite(x) ? x : 0; };
const isDone = v => txt(v) === 'انجام شد';

/* چند نمونه از هر فهرست در پیام می‌آید، نه همه‌اش: پیامِ صبح باید در یک
   نگاه خوانده شود. بقیه با «و n موردِ دیگر» شمرده می‌شوند. */
const SHOW = 4;
/* واحدِ پول فقط یک بار، روی سرخطِ هر دسته می‌آید — همان‌جا که جمعِ
   دسته نوشته می‌شود. گذاشتنش روی تکِ ردیف‌ها هم، خطی را که اسم و مبلغ
   و تاریخ دارد سه‌برابر شلوغ می‌کرد. خودِ کارتابل هم «تومان» می‌نویسد
   (public/_t/fin.tpl)، پس واحدی اختراع نشده. */
const some = list => {
  const head = list.slice(0, SHOW).map(s => ' • ' + s);
  if (list.length > SHOW) head.push(' • و ' + faN(list.length - SHOW) + ' موردِ دیگر');
  return head.join('\n');
};

/* چند روزِ آینده «نزدیک» است. یک هفته: کمتر از آن برای جورکردنِ پولِ یک
   چک دیر است و بیشتر از آن هر روز همان فهرست را تکرار می‌کند. */
export const SOON_DAYS = 7;
/* ری‌استورِ تست‌نشده و بکاپِ کامل. عددها از روی همان چیزی است که در
   «تست ری‌استور» و «سرورها» معمول است، نه از روی سلیقه. */
export const RESTORE_DAYS = 90;
export const FULLBACKUP_DAYS = 7;

/* ---------- چک‌لیست و برنامهٔ روزانه: مشترکِ هر سه نوع کارتابل ---------- */
/* ---------- کاربر خودش می‌گوید چه چیزی بیاید ----------
   تا امروز خلاصه یک بستهٔ ثابت بود. ولی «چه چیزی برایم مهم است» را
   فقط خودِ صاحبِ کارتابل می‌داند: یکی چک‌لیست می‌خواهد و جلسه‌ها را
   نه، یکی برعکس. پیش‌فرض همه روشن است — کسی که هیچ‌وقت سراغِ این
   تنظیم نرود، همان خلاصهٔ کاملِ قبلی را می‌گیرد. */
export const DIGEST_KEYS = ['late', 'today', 'daily', 'cal', 'star', 'fin', 'it'];

export function pickOf(state) {
  const raw = state && typeof state.digestPick === 'object' && state.digestPick
    ? state.digestPick : {};
  const o = {};
  /* فقط «false»ِ صریح یعنی خاموش. کلیدِ نبوده یعنی کاربر هنوز سراغش
     نرفته، و آن‌وقت روشن است. */
  for (const k of DIGEST_KEYS) o[k] = raw[k] !== false;
  return o;
}

/* ---------- مناسبت‌های تقویم ----------
   همان قاعدهٔ public/_t/p/calevt.tpl، این‌بار روی سرور: مناسبتِ
   تکرارشونده وقتی روی این روز می‌افتد که فاصلهٔ ماه‌ها بر دوره‌اش
   بخش‌پذیر باشد و روزش همان باشد.

   یک لبه که آن‌جا هم جداگانه سنجیده شده: ۳۱ اسفند در سالِ غیرکبیسه
   وجود ندارد، پس مناسبتی که آن روز ثبت شده باید روی آخرین روزِ
   اسفند بیفتد، نه گم شود. */
const JLEAP = jy => {
  /* همان حسابِ کبیسهٔ ۳۳ساله که در خودِ کارتابل هم هست. */
  const r = [1, 5, 9, 13, 17, 22, 26, 30];
  return r.indexOf(((jy - 474) % 2820 + 2820) % 2820 % 33) !== -1;
};
const jDays = (jy, jm) => jm <= 6 ? 31 : jm <= 11 ? 30 : (JLEAP(jy) ? 30 : 29);
const clampDay = (jy, jm, jd) => Math.min(jd, jDays(jy, jm));

function calParts(state, today, L) {
  const evts = Array.isArray(state.calEvt) ? state.calEvt : [];
  if (!evts.length) return { cal: 0 };
  const p = String(today).split('/');
  const jy = +p[0] || 0, jm = +p[1] || 0, jd = +p[2] || 0;
  if (!jy) return { cal: 0 };

  const hits = evts.filter(e => {
    const q = String(e && e.d || '').split('/');
    const qy = +q[0] || 0, qm = +q[1] || 0, qd = +q[2] || 0;
    if (!qy) return false;
    const rep = Number(e.r);
    /* «y:1»ِ قدیمی یعنی سالانه؛ خودِ صفحه هم همین را می‌پذیرد. */
    const months = isFinite(rep) && rep > 0 ? rep
      : (e.r === 'y' || (e.r && e.r.y === 1)) ? 12 : 0;
    if (!months) return String(e.d) === String(today);
    if (clampDay(jy, jm, qd) !== jd) return false;
    const diff = (jy * 12 + (jm - 1)) - (qy * 12 + (qm - 1));
    return diff >= 0 && diff % months === 0;
  });

  if (hits.length) {
    L.push('🎉 ' + (hits.length === 1 ? 'مناسبتِ امروز' : faN(hits.length) + ' مناسبتِ امروز'));
    L.push(some(hits.map(e => (txt(e.n) || 'بی‌نام') +
      (txt(e.h) ? ' — ساعت ' + faN(txt(e.h)) : ''))));
  }
  return { cal: hits.length };
}

/* ---------- ردیف‌های ستاره‌دار ----------
   ستاره در برنامهٔ روزانه از قبل یادآورِ روی صفحه و وب‌پوش را روشن
   می‌کرد. حالا کنارش یک گزینهٔ دوم هست: «در پیام‌رسان هم بفرست». این
   بخش همان‌هایی را می‌آورد که یادآوری‌شان برای *امروز* است — نه همهٔ
   ستاره‌دارها، وگرنه هر روز صبح یک فهرستِ تکراری می‌آمد. */
function starParts(state, today, L) {
  const days = Array.isArray(state.days) ? state.days : [];
  const hits = days.filter(d => {
    if (!d || !d.digestSend || !d.reminderAt) return false;
    const t = Date.parse(d.reminderAt);
    if (!isFinite(t)) return false;
    return jalali(t) === today;
  });
  if (hits.length) {
    L.push('⭐ ' + faN(hits.length) + ' یادآوریِ ستاره‌دارِ امروز');
    L.push(some(hits.map(d => {
      const what = txt(d.main) || txt(d.meet) || ('روزِ ' + faN(txt(d.day)));
      const hm = new Date(Date.parse(d.reminderAt));
      const hh = String(hm.getHours()).padStart(2, '0');
      const mm = String(hm.getMinutes()).padStart(2, '0');
      return what + ' — ساعت ' + faN(hh + ':' + mm);
    })));
  }
  return { star: hits.length };
}

function commonParts(state, today, L, pick) {
  const tasks = Array.isArray(state.tasks) ? state.tasks : [];

  const late = tasks.filter(t => {
    const d = asDate(t && t.deadline);
    return d && d < today && !isDone(t && t.status);
  });
  if (late.length && pick.late) {
    L.push('⚠️ ' + faN(late.length) + ' کارِ عقب‌افتاده');
    L.push(some(late.map(t => (txt(t.task) || 'بی‌عنوان') +
      ' — مهلت ' + faN(asDate(t.deadline)))));
  }

  const now = tasks.filter(t => asDate(t && t.deadline) === today && !isDone(t && t.status));
  if (now.length && pick.today) {
    L.push('📌 ' + faN(now.length) + ' کارِ امروز');
    L.push(some(now.map(t => txt(t.task) || 'بی‌عنوان')));
  }

  /* ردیفِ امروزِ برنامهٔ روزانه، اگر نوشته شده باشد. این خبر نیست،
     یادآوری است: آدم صبح یادش می‌رود دیشب برای امروز چه نوشته. */
  const days = Array.isArray(state.days) ? state.days : [];
  const mine = days.find(d => d && asDate(d.createdDate) === today);
  if (pick.daily && mine && (txt(mine.main) || txt(mine.meet))) {
    const bits = [];
    if (txt(mine.main)) bits.push(txt(mine.main));
    if (txt(mine.meet)) bits.push('جلسه: ' + txt(mine.meet));
    L.push('🗓 برنامهٔ امروز: ' + bits.join(' — '));
  }
  return { late: pick.late ? late.length : 0,
           now: pick.today ? now.length : 0 };
}

/* ---------- کارتابل IT ---------- */
function itParts(db, today, now, L) {
  const vm = Array.isArray(db.vm) ? db.vm : [];
  const restoreCut = jalaliPlus(now, -RESTORE_DAYS);
  const backupCut = jalaliPlus(now, -FULLBACKUP_DAYS);

  /* سروری که تاریخِ ری‌استورش خالی است هم این‌جا می‌آید: «هیچ‌وقت» از
     «خیلی وقت پیش» بدتر است، نه بهتر. ولی ردیفی که اصلاً نامِ سرور
     ندارد ردیفِ خالیِ جدول است و شمرده نمی‌شود. */
  const named = vm.filter(m => txt(m && m.server));
  const noRestore = named.filter(m => {
    const d = asDate(m.lastRestore);
    return !d || d < restoreCut;
  });
  if (noRestore.length) {
    L.push('🧪 ' + faN(noRestore.length) + ' سرور که ' + faN(RESTORE_DAYS) +
           ' روز است ری‌استورش تست نشده');
    L.push(some(noRestore.map(m => txt(m.server) +
      (asDate(m.lastRestore) ? ' — آخرین تست ' + faN(asDate(m.lastRestore)) : ' — هیچ‌وقت'))));
  }

  const oldBackup = named.filter(m => {
    const d = asDate(m.lastFullBackup);
    return d && d < backupCut;
  });
  if (oldBackup.length) {
    L.push('💾 ' + faN(oldBackup.length) + ' سرور که بکاپِ کاملش از ' +
           faN(FULLBACKUP_DAYS) + ' روز گذشته عقب‌تر است');
    L.push(some(oldBackup.map(m => txt(m.server) + ' — ' + faN(asDate(m.lastFullBackup)))));
  }
  return { restore: noRestore.length, backup: oldBackup.length };
}

/* ---------- کارتابل مالی ---------- */
function finParts(db, today, now, L) {
  const soon = jalaliPlus(now, SOON_DAYS);
  const sum = rows => rows.reduce((a, x) => a + n0(x.amount), 0);

  /* فاکتورِ وصول‌نشده: همان قاعدهٔ دستیار — سررسید گذشته و هنوز کاملاً
     پرداخت نشده. */
  const inv = (Array.isArray(db.invoices) ? db.invoices : [])
    .filter(x => { const d = asDate(x && x.dueDate); return d && d < today && n0(x.paid) < n0(x.amount); });
  if (inv.length) {
    L.push('🧾 ' + faN(inv.length) + ' فاکتورِ سررسیدگذشته و وصول‌نشده — ' +
           money(inv.reduce((a, x) => a + (n0(x.amount) - n0(x.paid)), 0)) + ' تومان');
    L.push(some(inv.map(x => (txt(x.customer) || 'بی‌نام') + ' — ' +
      money(n0(x.amount) - n0(x.paid)) + ' — سررسید ' + faN(asDate(x.dueDate)))));
  }

  const pay = (Array.isArray(db.payables) ? db.payables : [])
    .filter(x => { const d = asDate(x && x.dueDate); return d && d < today; });
  if (pay.length) {
    L.push('💸 ' + faN(pay.length) + ' بدهیِ سررسیدگذشته — ' + money(sum(pay)) + ' تومان');
    L.push(some(pay.map(x => (txt(x.beneficiary) || 'بی‌نام') + ' — ' + money(x.amount) +
      ' — سررسید ' + faN(asDate(x.dueDate)))));
  }

  /* چک‌ها: پرداختنی و دریافتنی جدا می‌مانند. یکی پول می‌خواهد و آن یکی
     پول می‌آورد؛ در یک عدد جمع‌کردنشان پیام را بی‌معنی می‌کند. */
  const notes = (rows, label, icon, who) => {
    const list = Array.isArray(rows) ? rows : [];
    const late = list.filter(x => { const d = asDate(x && x.dueDate); return d && d < today; });
    const near = list.filter(x => { const d = asDate(x && x.dueDate); return d && d >= today && d <= soon; });
    if (late.length) {
      L.push(icon + ' ' + faN(late.length) + ' ' + label + 'ِ سررسیدگذشته — ' +
             money(sum(late)) + ' تومان');
      L.push(some(late.map(x => (txt(x[who]) || 'بی‌نام') + ' — ' + money(x.amount) +
        ' — سررسید ' + faN(asDate(x.dueDate)))));
    }
    if (near.length) {
      L.push(icon + ' ' + faN(near.length) + ' ' + label + ' تا ' + faN(SOON_DAYS) +
             ' روزِ آینده — ' + money(sum(near)) + ' تومان');
      L.push(some(near.map(x => (txt(x[who]) || 'بی‌نام') + ' — ' + money(x.amount) +
        ' — ' + faN(asDate(x.dueDate)))));
    }
    return late.length + near.length;
  };
  const pn = notes(db.payableNotes, 'چکِ پرداختنی', '📤', 'beneficiary');
  const rn = notes(db.receivableNotes, 'چکِ دریافتنی', '📥', 'buyer');
  return { inv: inv.length, pay: pay.length, notes: pn + rn };
}

/* ---------- متنِ خلاصه ----------
   خروجی {text, n}: اگر n صفر باشد هیچ پیامی نباید برود.

   «now» پارامتر است و از ساعتِ سیستم خوانده نمی‌شود. بارِ اول
   Date.now() را مستقیم صدا می‌زد و همین یک خط تابع را ناخالص کرده
   بود: «تا هفت روزِ آینده» نسبت به ساعتِ واقعی حساب می‌شد و نسبت به
   today که به تابع داده شده بود نه — یعنی آزمون با تاریخِ ساختگی
   جوابِ دیگری می‌گرفت تا اجرای واقعی. */
export function buildDigest(panel, state, db, today, now = Date.now()) {
  const st = state || {};
  const base = db || {};
  const L = [];
  const pick = pickOf(st);
  const c = commonParts(st, today, L, pick);
  /* ترتیب عمدی است و همان ترتیبی است که آدم صبح می‌خواهد بخواند:
     اول آن‌چه عقب مانده، بعد کارِ امروز و برنامه، بعد مناسبت و
     یادآوریِ ستاره‌دار، و آخر عددهای کارتابلِ تخصصی. */
  const cal = pick.cal ? calParts(st, today, L) : {};
  const star = pick.star ? starParts(st, today, L) : {};
  const extra = (panel && panel.kind === 'it' && pick.it) ? itParts(base, today, now, L)
              : (panel && panel.kind === 'fin' && pick.fin) ? finParts(base, today, now, L)
              : {};
  const n = Object.values(c).concat(Object.values(cal), Object.values(star),
                                    Object.values(extra))
    .reduce((a, x) => a + (Number(x) || 0), 0);
  if (!n) return { text: '', n: 0 };
  const name = txt(panel && (panel.name || panel.slug)) || 'کارتابل';
  const head = '🌅 خلاصهٔ امروزِ کارتابل ' + name + ' — ' + faN(today);
  return { text: head + '\n\n' + L.join('\n'), n };
}

/* ---------- فرستادن ----------
   سه مقصد، به همین ترتیب:

   ۱) گفتگوهایی که خودِ صاحبِ کارتابل وصل کرده (دکمهٔ «وصل‌کردن» در
      تنظیمات). این بهترین حالت است: پیام به خودِ آدم می‌رسد، نه به
      ادمین، و هیچ‌کس هم لازم نبوده شناسهٔ عددی پیدا کند.
   ۲) شناسه‌ای که ادمین در پنل دستی گذاشته — راهِ کمکی، برای وقتی
      کاربر به ربات دسترسی ندارد.
   ۳) ربات‌های خودِ سایت، یعنی همان گفتگویی که پشتیبانِ شبانه هم به
      آن می‌رود. این‌طور روزِ اول بی‌هیچ تنظیمی کار می‌کند.

   اولین مقصدی که وجود داشته باشد انتخاب می‌شود، نه همه‌شان: وگرنه
   کسی که گفتگوی خودش را وصل کرده، پیام را در گفتگوی ادمین هم
   می‌دید. */
async function sendOne(env, kind, chat, text, markup = null) {
  const st = await siteBots(env);
  const bot = st.find(b => b.kind === kind) || st[0];
  if (!bot) return { ok: false, error: 'هیچ رباتی تنظیم نشده' };
  try {
    const r = await fetch(`${BOT_API[bot.kind](bot.token)}/sendMessage`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(Object.assign(
        { chat_id: chat, text, disable_web_page_preview: true },
        markup ? { reply_markup: markup } : {}))
    });
    const d = await r.json().catch(() => ({}));
    if (d && d.ok) return { ok: true, error: '' };
    return { ok: false, error: (d && d.description) || ('HTTP ' + r.status) };
  } catch (e) { return { ok: false, error: e && e.message ? e.message : 'خطای ناشناخته' }; }
}

async function sendTo(env, slug, chatOverride, text) {
  const bots = await siteBots(env);
  if (!bots.length) return { ok: false, sent: 0, error: 'هیچ رباتی تنظیم نشده' };

  const linked = await pairedChats(env, slug).catch(() => []);
  const targets = linked.length
    ? linked.map(c => ({ kind: c.kind || 'telegram', chat: String(c.chat) }))
    : chatOverride
      ? [{ kind: 'telegram', chat: chatOverride }]
      /* بی‌مقصدِ مشخص، هر رباتِ سایت گفتگوی خودش را دارد، پس تکراری
         نیست و به همه‌شان می‌رود. */
      : bots.map(b => ({ kind: b.kind, chat: b.chat }));

  /* دکمهٔ «قطع» فقط زیرِ پیامی می‌آید که به گفتگوی وصل‌شدهٔ خودِ
     کاربر می‌رود. زیرِ گفتگویی که ادمین دستی گذاشته یا زیرِ گفتگوی
     خودِ رباتِ سایت، این دکمه هیچ کاری نمی‌کرد — و دکمه‌ای که کار
     نمی‌کند بدتر از نبودنش است. */
  const withButton = linked.length > 0;
  const markup = withButton ? offButton(slug) : null;

  let sent = 0, last = '';
  for (const t of targets) {
    const r = await sendOne(env, t.kind, t.chat, text, markup);
    if (r.ok) sent++; else last = r.error;
  }
  return { ok: sent > 0, sent, error: sent ? '' : (last || 'نرفت') };
}

export const DIGEST_LOG = 'kartablDigestLog';

/* یک کارتابل، همین حالا. دکمهٔ «ارسالِ آزمایشی» در پنل هم از همین
   می‌آید: چیزی که فقط ساعتِ هفتِ صبح امتحان شود، امتحان نمی‌شود. */
export async function digestFor(env, panel, now = Date.now()) {
  /* همیشه یک شکل برمی‌گردد. اولین نسخه برای هر حالت یک شیءِ متفاوت
     می‌داد و هر کسی که خواندش باید حدس می‌زد کدام کلید هست و کدام
     نیست. */
  const out = { slug: panel.slug, ok: false, n: 0, sent: 0,
                quiet: false, skipped: '', error: '' };
  const today = jalali(now);
  if (!today) { out.error = 'تاریخِ امروز ساخته نشد'; return out; }
  const cfg = (panel.digest && typeof panel.digest === 'object') ? panel.digest : {};
  if (cfg.off) { out.ok = true; out.skipped = 'خاموش'; return out; }
  const d = await loadKartabl(env, panel);
  const built = buildDigest(panel, d.state, d.db, today, now);
  if (!built.n) { out.ok = true; out.quiet = true; return out; }
  const r = await sendTo(env, panel.slug, txt(cfg.chat), built.text);
  out.n = built.n; out.ok = r.ok; out.sent = r.sent; out.error = r.error;
  return out;
}

/* کارِ روزانه. خطای یک کارتابل جلوی بقیه را نمی‌گیرد. */
export async function kartablDigest(env, now = Date.now()) {
  const panels = await allPanels(env).catch(() => []);
  const out = [];
  for (const panel of panels) {
    /* کارتابلِ بسته خلاصه نمی‌گیرد — مثلِ پشتیبانش. کسی که مهلتش تمام
       شده یا ادمین بسته‌اش، نباید هر صبح خبرِ کارهایش را بگیرد. */
    if (panel.disabled) {
      out.push({ slug: panel.slug, ok: true, n: 0, sent: 0,
                 quiet: false, skipped: 'بسته', error: '' });
      continue;
    }
    try { out.push(await digestFor(env, panel, now)); }
    catch (e) {
      out.push({ slug: panel.slug, ok: false, n: 0, sent: 0, quiet: false,
                 skipped: '', error: e && e.message ? e.message : 'خطا' });
    }
  }
  /* ثبتِ اجرا، تا «صبحِ ساکت» با «کارِ خراب» اشتباه نشود. فقط آخرین
     اجرا نگه داشته می‌شود؛ تاریخچه‌اش به درد نمی‌خورد. */
  await setSetting(env, DIGEST_LOG, {
    at: now, day: jalali(now),
    rows: out.map(r => ({ slug: r.slug, ok: !!r.ok, n: r.n || 0,
                          quiet: !!r.quiet, skipped: r.skipped || '', error: r.error || '' }))
  }).catch(() => {});
  /* اگر هیچ‌کدام نرفت و دست‌کم یکی چیزی برای گفتن داشت، شکست است:
     نوبتِ امروز پس داده می‌شود تا اجرای بعدی دوباره تلاش کند. */
  const wanted = out.filter(r => r.n);
  if (wanted.length && !wanted.some(r => r.ok))
    return { ok: false, error: wanted[0].error || 'هیچ خلاصه‌ای نرفت' };
  return { ok: true, sent: out.filter(r => r.ok && r.n).length };
}
```


<a id="srckartabl-jobsjs"></a>
## `src/kartabl-jobs.js`

```js
/* شغل‌های آماده برای کارتابلِ عمومی
   -------------------------------------------------------------
   کارتابلِ تازه باید از روزِ اول چیزی برای دیدن داشته باشد، وگرنه
   کاربر با یک جدولِ خالی تنها می‌ماند. هر شغل یک چک‌لیستِ ماهانهٔ
   پیش‌فرض و دسته‌بندی‌های خودش را می‌آورد؛ از همان لحظه هم قابلِ
   ویرایش است و هیچ‌جا قفل نیست.

   این‌ها فقط دانهٔ اولیه‌اند: بعد از اولین ذخیره، داده مالِ کاربر است
   و این فایل دیگر به آن دست نمی‌زند. */

const t = (category, task, owner, deadline, priority) =>
  ({ category, task, owner, deadline, status: 'انجام نشده', priority, note: '' });

export const JOBS = {
  hr: {
    label: 'منابع انسانی',
    icon: 'users',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['contracts', 'training', 'meetings', 'feedback'],
    categories: ['جذب و استخدام', 'حقوق و دستمزد', 'آموزش', 'ارزیابی عملکرد',
                 'روابط کارکنان', 'امور اداری', 'قوانین و بیمه', 'سایر'],
    tasks: [
      t('حقوق و دستمزد', 'بستن کارکرد ماه و ارسال لیست حقوق', 'کارشناس جبران خدمات', 25, 'بالا'),
      t('حقوق و دستمزد', 'بررسی اضافه‌کاری، مرخصی و کسورات', 'کارشناس جبران خدمات', 23, 'بالا'),
      t('قوانین و بیمه', 'ارسال لیست بیمه و مالیات حقوق', 'کارشناس اداری', 28, 'بالا'),
      t('جذب و استخدام', 'بازبینی جایگاه‌های باز و اولویت‌بندی جذب', 'مدیر منابع انسانی', 5, 'بالا'),
      t('جذب و استخدام', 'مصاحبه با متقاضیان و جمع‌بندی نتایج', 'مدیر منابع انسانی', 12, 'متوسط'),
      t('جذب و استخدام', 'پیگیری فرایند ورود همکاران تازه', 'کارشناس اداری', 8, 'متوسط'),
      t('آموزش', 'برنامهٔ آموزشی ماه و ثبت‌نام شرکت‌کنندگان', 'کارشناس آموزش', 7, 'متوسط'),
      t('آموزش', 'جمع‌آوری بازخورد دوره‌های برگزارشده', 'کارشناس آموزش', 20, 'پایین'),
      t('ارزیابی عملکرد', 'پیگیری اهداف فصلی واحدها', 'مدیر منابع انسانی', 15, 'متوسط'),
      t('ارزیابی عملکرد', 'جلسهٔ بازخورد با مدیران واحدها', 'مدیر منابع انسانی', 18, 'متوسط'),
      t('روابط کارکنان', 'بررسی درخواست‌ها و شکایت‌های کارکنان', 'مدیر منابع انسانی', 10, 'بالا'),
      t('روابط کارکنان', 'برنامهٔ انگیزشی/مناسبتی ماه', 'کارشناس اداری', 22, 'پایین'),
      t('امور اداری', 'به‌روزرسانی پرونده‌های پرسنلی', 'کارشناس اداری', 26, 'پایین'),
      t('امور اداری', 'کنترل حضور و غیاب و مرخصی‌های مانده', 'کارشناس اداری', 3, 'متوسط'),
      t('قوانین و بیمه', 'بررسی قراردادهای رو به اتمام', 'مدیر منابع انسانی', 14, 'بالا')
    ]
  },

  sales: {
    label: 'فروش و بازاریابی',
    icon: 'trend-up',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['contracts', 'meetings', 'feedback'],
    categories: ['هدف‌گذاری و گزارش', 'مشتریان فعلی', 'مشتریان جدید', 'قیمت و تخفیف',
                 'بازاریابی و تبلیغات', 'رقبا و بازار', 'وصول مطالبات', 'سایر'],
    tasks: [
      t('هدف‌گذاری و گزارش', 'بستن گزارش فروش ماه گذشته', 'مدیر فروش', 3, 'بالا'),
      t('هدف‌گذاری و گزارش', 'تعیین هدف فروش ماه و تقسیم بین تیم', 'مدیر فروش', 5, 'بالا'),
      t('هدف‌گذاری و گزارش', 'جلسهٔ هفتگی بررسی پایپ‌لاین فروش', 'مدیر فروش', 7, 'متوسط'),
      t('مشتریان فعلی', 'تماس دوره‌ای با مشتریان کلیدی', 'کارشناس فروش', 10, 'بالا'),
      t('مشتریان فعلی', 'پیگیری سفارش‌های باز و زمان تحویل', 'کارشناس فروش', 12, 'بالا'),
      t('مشتریان فعلی', 'بررسی مشتریانِ خاموش و علتِ توقف خرید', 'مدیر فروش', 18, 'متوسط'),
      t('مشتریان جدید', 'فهرست سرنخ‌های تازه و تقسیم بین تیم', 'کارشناس فروش', 8, 'متوسط'),
      t('مشتریان جدید', 'ارسال پیشنهاد قیمت و پیگیری آن', 'کارشناس فروش', 15, 'بالا'),
      t('قیمت و تخفیف', 'بازبینی لیست قیمت و سقف تخفیف', 'مدیر فروش', 20, 'متوسط'),
      t('بازاریابی و تبلیغات', 'برنامهٔ محتوا و تبلیغات ماه', 'کارشناس بازاریابی', 6, 'متوسط'),
      t('بازاریابی و تبلیغات', 'سنجش نتیجهٔ کمپین ماه گذشته', 'کارشناس بازاریابی', 9, 'متوسط'),
      t('رقبا و بازار', 'رصد قیمت و اقدام‌های رقبا', 'کارشناس بازاریابی', 16, 'پایین'),
      t('وصول مطالبات', 'پیگیری چک‌ها و مطالبات سررسیدشده', 'کارشناس فروش', 22, 'بالا'),
      t('وصول مطالبات', 'هماهنگی با مالی برای مشتریان بدحساب', 'مدیر فروش', 24, 'بالا')
    ]
  },

  wh: {
    label: 'انبار و تدارکات',
    icon: 'box',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['vendors', 'assets'],
    categories: ['موجودی و شمارش', 'خرید و تأمین', 'ورود و خروج کالا', 'انبارش و چیدمان',
                 'کیفیت و مرجوعی', 'ایمنی', 'مستندات', 'سایر'],
    tasks: [
      t('موجودی و شمارش', 'شمارش دوره‌ای اقلام پرگردش', 'انباردار', 5, 'بالا'),
      t('موجودی و شمارش', 'تطبیق موجودی سیستم با موجودی فیزیکی', 'انباردار', 25, 'بالا'),
      t('موجودی و شمارش', 'گزارش اقلام زیر نقطهٔ سفارش', 'مسئول انبار', 3, 'بالا'),
      t('خرید و تأمین', 'جمع‌بندی درخواست‌های خرید واحدها', 'کارشناس تدارکات', 7, 'بالا'),
      t('خرید و تأمین', 'استعلام قیمت از حداقل سه تأمین‌کننده', 'کارشناس تدارکات', 10, 'متوسط'),
      t('خرید و تأمین', 'پیگیری سفارش‌های باز و زمان تحویل', 'کارشناس تدارکات', 14, 'بالا'),
      t('خرید و تأمین', 'ارزیابی عملکرد تأمین‌کنندگان', 'مسئول انبار', 22, 'پایین'),
      t('ورود و خروج کالا', 'ثبت رسید و حوالهٔ انبار بدون تأخیر', 'انباردار', 2, 'بالا'),
      t('ورود و خروج کالا', 'کنترل بارهای دریافتی با فاکتور', 'انباردار', 12, 'بالا'),
      t('انبارش و چیدمان', 'بازبینی چیدمان و کدگذاری قفسه‌ها', 'انباردار', 18, 'پایین'),
      t('انبارش و چیدمان', 'شناسایی کالای راکد و کندگردش', 'مسئول انبار', 20, 'متوسط'),
      t('کیفیت و مرجوعی', 'پیگیری مرجوعی‌ها و کالای معیوب', 'مسئول انبار', 16, 'متوسط'),
      t('ایمنی', 'بازدید ایمنی انبار و تجهیزات اطفا', 'مسئول انبار', 26, 'بالا'),
      t('مستندات', 'بایگانی اسناد انبار و صورت‌جلسه‌ها', 'انباردار', 28, 'پایین')
    ]
  },

  ceo: {
    label: 'مدیرعامل / مدیریت کلان',
    icon: 'building',
    kind: 'gen',
    views: ['companies', 'servers', 'datetools', 'report'],
    extras: ['contracts', 'meetings', 'assets'],
    categories: ['مالی و بودجه', 'فروش و بازار', 'عملیات', 'منابع انسانی',
                 'جلسات و تصمیم‌ها', 'پروژه‌ها', 'حقوقی و قراردادها', 'سایر'],
    tasks: [
      t('مالی و بودجه', 'بررسی صورت‌های مالی و نقدینگی ماه', 'مدیر مالی', 5, 'بالا'),
      t('مالی و بودجه', 'مقایسهٔ بودجه با عملکرد واقعی', 'مدیر مالی', 8, 'بالا'),
      t('مالی و بودجه', 'تأیید هزینه‌های بالای سقف اختیار', 'مدیرعامل', 12, 'بالا'),
      t('فروش و بازار', 'بررسی گزارش فروش و سهم بازار', 'مدیر فروش', 6, 'بالا'),
      t('فروش و بازار', 'بازبینی قیمت‌گذاری و شرایط رقابتی', 'مدیرعامل', 18, 'متوسط'),
      t('عملیات', 'بررسی شاخص‌های کلیدی واحدها', 'مدیرعامل', 10, 'بالا'),
      t('عملیات', 'پیگیری گلوگاه‌های عملیاتی ماه گذشته', 'مدیرعامل', 15, 'متوسط'),
      t('منابع انسانی', 'بررسی نیروی انسانی و جایگاه‌های کلیدی', 'مدیر منابع انسانی', 20, 'متوسط'),
      t('جلسات و تصمیم‌ها', 'جلسهٔ هیئت‌مدیره و صورت‌جلسه', 'مدیرعامل', 2, 'بالا'),
      t('جلسات و تصمیم‌ها', 'جلسهٔ هفتگی مدیران', 'مدیرعامل', 7, 'بالا'),
      t('جلسات و تصمیم‌ها', 'پیگیری مصوبه‌های جلسهٔ قبل', 'مدیرعامل', 14, 'بالا'),
      t('پروژه‌ها', 'بررسی پیشرفت پروژه‌های جاری', 'مدیرعامل', 16, 'متوسط'),
      t('حقوقی و قراردادها', 'بازبینی قراردادهای در دست امضا', 'مدیرعامل', 22, 'بالا'),
      t('حقوقی و قراردادها', 'پیگیری پرونده‌های حقوقی باز', 'مشاور حقوقی', 24, 'متوسط')
    ]
  },

  acc: {
    label: 'حسابداری',
    icon: 'receipt',
    kind: 'fin',
    views: ['invoices', 'payables', 'payablenotes', 'receivablenotes', 'expenses', 'bank', 'budget', 'parties', 'datetools', 'report'],
    extras: ['contracts', 'vendors'],
    categories: ['ثبت اسناد', 'مغایرت‌گیری', 'مالیات و بیمه', 'حقوق و دستمزد',
                 'خزانه و بانک', 'انبار و بهای تمام‌شده', 'گزارش‌ها', 'سایر'],
    tasks: [
      t('ثبت اسناد', 'ثبت اسناد خرید و فروش ماه', 'حسابدار', 5, 'بالا'),
      t('ثبت اسناد', 'کنترل فاکتورهای ثبت‌نشده', 'حسابدار', 8, 'بالا'),
      t('مغایرت‌گیری', 'مغایرت‌گیری بانکی همهٔ حساب‌ها', 'حسابدار', 10, 'بالا'),
      t('مغایرت‌گیری', 'تطبیق حساب‌های دریافتنی و پرداختنی', 'حسابدار', 12, 'بالا'),
      t('مالیات و بیمه', 'ارسال لیست مالیات حقوق', 'حسابدار', 25, 'بالا'),
      t('مالیات و بیمه', 'ارسال لیست بیمهٔ تأمین اجتماعی', 'حسابدار', 28, 'بالا'),
      t('مالیات و بیمه', 'صورت معاملات فصلی (در ماه‌های مربوطه)', 'مدیر مالی', 20, 'بالا'),
      t('حقوق و دستمزد', 'محاسبه و ثبت سند حقوق ماه', 'حسابدار', 24, 'بالا'),
      t('خزانه و بانک', 'کنترل چک‌های سررسیدشده و برگشتی', 'خزانه‌دار', 3, 'بالا'),
      t('خزانه و بانک', 'گزارش موجودی نقد و پیش‌بینی هفتهٔ آینده', 'خزانه‌دار', 7, 'متوسط'),
      t('انبار و بهای تمام‌شده', 'تطبیق موجودی انبار با کاردکس', 'حسابدار انبار', 18, 'متوسط'),
      t('انبار و بهای تمام‌شده', 'به‌روزرسانی بهای تمام‌شدهٔ کالا', 'حسابدار صنعتی', 22, 'متوسط'),
      t('گزارش‌ها', 'تهیهٔ تراز آزمایشی ماه', 'حسابدار', 26, 'بالا'),
      t('گزارش‌ها', 'گزارش سود و زیان و ارائه به مدیریت', 'مدیر مالی', 30, 'بالا'),
      t('سایر', 'بایگانی اسناد و پیوست‌ها', 'حسابدار', 29, 'پایین')
    ]
  },

  support: {
    label: 'پشتیبانی فنی و هلپ‌دسک',
    icon: 'tools',
    kind: 'gen',
    views: ['servers', 'companies', 'mvpn', 'datetools', 'report'],
    extras: ['assets', 'feedback', 'vendors', 'vpn'],
    categories: ['تیکت‌ها', 'تماس و پیگیری', 'نصب و راه‌اندازی', 'آموزش کاربر',
                 'مستندسازی', 'گزارش و کیفیت', 'سایر'],
    tasks: [
      t('تیکت‌ها', 'بررسی تیکت‌های باز و اولویت‌بندی', 'کارشناس پشتیبانی', 1, 'بالا'),
      t('تیکت‌ها', 'بستن تیکت‌های معوق بیش از یک هفته', 'کارشناس پشتیبانی', 5, 'بالا'),
      t('تیکت‌ها', 'بررسی تیکت‌های تکراری و ریشه‌یابی علت', 'مسئول پشتیبانی', 15, 'متوسط'),
      t('تماس و پیگیری', 'تماس پیگیری با مشتریانی که مشکلشان حل شده', 'کارشناس پشتیبانی', 10, 'متوسط'),
      t('تماس و پیگیری', 'پاسخ به پیام‌های شبکه‌های اجتماعی و واتساپ', 'کارشناس پشتیبانی', 2, 'بالا'),
      t('نصب و راه‌اندازی', 'برنامهٔ نصب‌های این ماه و هماهنگی با مشتری', 'کارشناس فنی', 7, 'بالا'),
      t('نصب و راه‌اندازی', 'تحویل و تست نهایی نصب‌های انجام‌شده', 'کارشناس فنی', 20, 'بالا'),
      t('آموزش کاربر', 'برگزاری جلسهٔ آموزشی برای مشتریان تازه', 'کارشناس پشتیبانی', 12, 'متوسط'),
      t('مستندسازی', 'به‌روزرسانی راهنمای سؤالات پرتکرار', 'مسئول پشتیبانی', 22, 'پایین'),
      t('مستندسازی', 'ثبت راه‌حل مشکلات تازه در پایگاه دانش', 'کارشناس پشتیبانی', 25, 'متوسط'),
      t('گزارش و کیفیت', 'گزارش تعداد و نوع تیکت‌های ماه', 'مسئول پشتیبانی', 28, 'متوسط'),
      t('گزارش و کیفیت', 'سنجش رضایت مشتری و بررسی نمرات پایین', 'مسئول پشتیبانی', 26, 'بالا'),
      t('سایر', 'جلسهٔ هفتگی تیم پشتیبانی', 'مسئول پشتیبانی', 3, 'پایین')
    ]
  },

  marketing: {
    label: 'بازاریابی دیجیتال و محتوا',
    icon: 'mega',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['contracts', 'meetings', 'feedback'],
    categories: ['تقویم محتوا', 'شبکه‌های اجتماعی', 'تبلیغات', 'سایت و سئو',
                 'ایمیل و پیامک', 'تحلیل و گزارش', 'سایر'],
    tasks: [
      t('تقویم محتوا', 'تدوین تقویم محتوای ماه', 'کارشناس محتوا', 2, 'بالا'),
      t('تقویم محتوا', 'تولید و تأیید محتوای هفتهٔ پیش رو', 'کارشناس محتوا', 6, 'بالا'),
      t('شبکه‌های اجتماعی', 'زمان‌بندی پست‌ها و استوری‌های ماه', 'ادمین شبکه‌های اجتماعی', 4, 'بالا'),
      t('شبکه‌های اجتماعی', 'پاسخ به کامنت‌ها و دایرکت‌ها', 'ادمین شبکه‌های اجتماعی', 1, 'بالا'),
      t('شبکه‌های اجتماعی', 'بررسی رشد فالوور و نرخ تعامل', 'کارشناس بازاریابی', 27, 'متوسط'),
      t('تبلیغات', 'برنامهٔ کمپین ماه و تعیین بودجه', 'مدیر بازاریابی', 5, 'بالا'),
      t('تبلیغات', 'بهینه‌سازی کمپین‌های در حال اجرا', 'کارشناس تبلیغات', 14, 'بالا'),
      t('تبلیغات', 'گزارش هزینه به ازای جذب مشتری', 'کارشناس تبلیغات', 28, 'بالا'),
      t('سایت و سئو', 'بررسی رتبهٔ کلمات کلیدی', 'کارشناس سئو', 10, 'متوسط'),
      t('سایت و سئو', 'انتشار مقالهٔ تازه روی سایت', 'کارشناس محتوا', 16, 'متوسط'),
      t('سایت و سئو', 'بررسی سرعت سایت و لینک‌های شکسته', 'کارشناس سئو', 20, 'پایین'),
      t('ایمیل و پیامک', 'ارسال خبرنامه/پیامک ماهانه', 'کارشناس بازاریابی', 18, 'متوسط'),
      t('تحلیل و گزارش', 'گزارش ترافیک سایت و مسیر کاربران', 'کارشناس بازاریابی', 29, 'متوسط'),
      t('سایر', 'رصد محتوای رقبا', 'کارشناس بازاریابی', 22, 'پایین')
    ]
  },

  pm: {
    label: 'مدیریت پروژه',
    icon: 'report',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['contracts', 'meetings', 'vendors'],
    categories: ['برنامه‌ریزی', 'اجرا و پیگیری', 'تیم و منابع', 'ریسک و مسائل',
                 'کارفرما و ذی‌نفعان', 'کیفیت و تحویل', 'مستندات', 'سایر'],
    tasks: [
      t('برنامه‌ریزی', 'به‌روزرسانی زمان‌بندی پروژه‌ها', 'مدیر پروژه', 3, 'بالا'),
      t('برنامه‌ریزی', 'تعیین اولویت‌های این ماه با تیم', 'مدیر پروژه', 5, 'بالا'),
      t('اجرا و پیگیری', 'جلسهٔ هفتگی پیشرفت پروژه', 'مدیر پروژه', 7, 'بالا'),
      t('اجرا و پیگیری', 'بررسی کارهای عقب‌افتاده و علتشان', 'مدیر پروژه', 12, 'بالا'),
      t('اجرا و پیگیری', 'به‌روزرسانی درصد پیشرفت هر فاز', 'مدیر پروژه', 25, 'متوسط'),
      t('تیم و منابع', 'بررسی بار کاری اعضای تیم', 'مدیر پروژه', 10, 'متوسط'),
      t('تیم و منابع', 'هماهنگی منابع و تجهیزات موردنیاز', 'مدیر پروژه', 8, 'متوسط'),
      t('ریسک و مسائل', 'به‌روزرسانی فهرست ریسک‌ها', 'مدیر پروژه', 15, 'بالا'),
      t('ریسک و مسائل', 'پیگیری مسائلِ باز تا بسته شدن', 'مدیر پروژه', 18, 'بالا'),
      t('کارفرما و ذی‌نفعان', 'ارسال گزارش پیشرفت به کارفرما', 'مدیر پروژه', 28, 'بالا'),
      t('کارفرما و ذی‌نفعان', 'پیگیری تأییدیه‌ها و امضاهای معوق', 'مدیر پروژه', 20, 'بالا'),
      t('کیفیت و تحویل', 'بازبینی خروجی‌های آمادهٔ تحویل', 'مدیر پروژه', 22, 'بالا'),
      t('مستندات', 'به‌روزرسانی مستندات و صورت‌جلسه‌ها', 'مدیر پروژه', 26, 'پایین'),
      t('سایر', 'جمع‌بندی درس‌آموخته‌های ماه', 'مدیر پروژه', 30, 'پایین')
    ]
  },

  prod: {
    label: 'تولید و کارخانه',
    icon: 'factory',
    kind: 'gen',
    views: ['servers', 'companies', 'datetools', 'report'],
    extras: ['assets', 'vendors', 'training'],
    categories: ['برنامهٔ تولید', 'ماشین‌آلات', 'مواد اولیه', 'نیروی انسانی',
                 'کیفیت', 'ایمنی و محیط زیست', 'گزارش‌ها', 'سایر'],
    tasks: [
      t('برنامهٔ تولید', 'تدوین برنامهٔ تولید ماه', 'مدیر تولید', 2, 'بالا'),
      t('برنامهٔ تولید', 'پیگیری تحقق برنامه و علت انحراف‌ها', 'مدیر تولید', 15, 'بالا'),
      t('برنامهٔ تولید', 'هماهنگی با فروش برای سفارش‌های فوری', 'مدیر تولید', 8, 'متوسط'),
      t('ماشین‌آلات', 'نگهداری پیشگیرانهٔ دستگاه‌ها', 'سرپرست نگهداری', 5, 'بالا'),
      t('ماشین‌آلات', 'بررسی توقفات خط و ریشه‌یابی', 'مدیر تولید', 12, 'بالا'),
      t('ماشین‌آلات', 'کنترل موجودی قطعات یدکی حیاتی', 'سرپرست نگهداری', 20, 'متوسط'),
      t('مواد اولیه', 'بررسی موجودی مواد و اعلام کسری', 'انباردار', 3, 'بالا'),
      t('مواد اولیه', 'پیگیری سفارش‌های خرید باز', 'کارشناس تدارکات', 10, 'بالا'),
      t('نیروی انسانی', 'برنامهٔ شیفت و اضافه‌کاری', 'سرپرست تولید', 25, 'متوسط'),
      t('کیفیت', 'بررسی گزارش ضایعات و دوباره‌کاری', 'مسئول کیفیت', 18, 'بالا'),
      t('کیفیت', 'کالیبراسیون ابزارهای اندازه‌گیری', 'مسئول کیفیت', 22, 'متوسط'),
      t('ایمنی و محیط زیست', 'بازدید ایمنی و رفع موارد ناایمن', 'مسئول HSE', 7, 'بالا'),
      t('ایمنی و محیط زیست', 'آموزش ایمنی ماهانهٔ پرسنل', 'مسئول HSE', 14, 'متوسط'),
      t('گزارش‌ها', 'گزارش تولید، ضایعات و بهره‌وری ماه', 'مدیر تولید', 29, 'بالا')
    ]
  },

  qc: {
    label: 'کنترل کیفیت',
    icon: 'lab',
    kind: 'gen',
    views: ['servers', 'companies', 'datetools', 'report'],
    extras: ['assets', 'feedback', 'training'],
    categories: ['بازرسی ورودی', 'کنترل حین تولید', 'بازرسی نهایی', 'شکایات مشتری',
                 'کالیبراسیون', 'مستندات و استاندارد', 'اقدام اصلاحی', 'سایر'],
    tasks: [
      t('بازرسی ورودی', 'بازرسی محموله‌های ورودی مواد اولیه', 'بازرس کیفیت', 4, 'بالا'),
      t('بازرسی ورودی', 'گزارش عدم انطباق تأمین‌کنندگان', 'مسئول کیفیت', 12, 'بالا'),
      t('کنترل حین تولید', 'نمونه‌برداری دوره‌ای از خط تولید', 'بازرس کیفیت', 2, 'بالا'),
      t('کنترل حین تولید', 'بررسی روند نمودارهای کنترلی', 'مسئول کیفیت', 16, 'متوسط'),
      t('بازرسی نهایی', 'بازرسی نهایی محصولات آمادهٔ ارسال', 'بازرس کیفیت', 6, 'بالا'),
      t('بازرسی نهایی', 'صدور گواهی کیفیت محموله‌ها', 'مسئول کیفیت', 10, 'بالا'),
      t('شکایات مشتری', 'بررسی شکایات دریافتی و ریشه‌یابی', 'مسئول کیفیت', 8, 'بالا'),
      t('شکایات مشتری', 'پاسخ رسمی به مشتری و پیگیری رضایت', 'مسئول کیفیت', 18, 'بالا'),
      t('کالیبراسیون', 'کالیبراسیون تجهیزات طبق برنامه', 'بازرس کیفیت', 20, 'متوسط'),
      t('مستندات و استاندارد', 'به‌روزرسانی دستورالعمل‌های کنترل', 'مسئول کیفیت', 24, 'پایین'),
      t('مستندات و استاندارد', 'آماده‌سازی مدارک ممیزی', 'مسئول کیفیت', 26, 'متوسط'),
      t('اقدام اصلاحی', 'پیگیری اقدامات اصلاحی باز تا بسته شدن', 'مسئول کیفیت', 22, 'بالا'),
      t('گزارش‌ها', 'گزارش شاخص‌های کیفیت ماه', 'مسئول کیفیت', 29, 'متوسط')
    ]
  },

  logistics: {
    label: 'حمل‌ونقل و توزیع',
    icon: 'truck',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['vendors', 'assets', 'contracts'],
    categories: ['برنامهٔ ارسال', 'ناوگان و رانندگان', 'هزینه‌ها', 'مشتری و تحویل',
                 'مرجوعی', 'اسناد', 'سایر'],
    tasks: [
      t('برنامهٔ ارسال', 'برنامه‌ریزی مسیرهای توزیع هفته', 'مسئول توزیع', 2, 'بالا'),
      t('برنامهٔ ارسال', 'پیگیری محموله‌های در راه', 'کارشناس حمل', 1, 'بالا'),
      t('برنامهٔ ارسال', 'هماهنگی ارسال‌های شهرستان', 'کارشناس حمل', 8, 'متوسط'),
      t('ناوگان و رانندگان', 'بررسی وضعیت فنی و بیمهٔ خودروها', 'مسئول ناوگان', 10, 'بالا'),
      t('ناوگان و رانندگان', 'کنترل کارکرد و سوخت رانندگان', 'مسئول ناوگان', 25, 'متوسط'),
      t('هزینه‌ها', 'تطبیق کرایه‌ها با فاکتور شرکت حمل', 'کارشناس حمل', 20, 'بالا'),
      t('هزینه‌ها', 'گزارش هزینهٔ حمل به ازای هر ارسال', 'مسئول توزیع', 28, 'متوسط'),
      t('مشتری و تحویل', 'پیگیری تحویل‌های ناموفق', 'کارشناس حمل', 5, 'بالا'),
      t('مشتری و تحویل', 'بررسی زمان تحویل و تأخیرها', 'مسئول توزیع', 15, 'بالا'),
      t('مرجوعی', 'پیگیری مرجوعی‌ها و برگشت به انبار', 'کارشناس حمل', 18, 'متوسط'),
      t('اسناد', 'جمع‌آوری رسیدهای تحویل امضاشده', 'کارشناس حمل', 22, 'متوسط'),
      t('اسناد', 'بایگانی بارنامه‌ها و اسناد حمل', 'کارشناس حمل', 27, 'پایین')
    ]
  },

  procure: {
    label: 'خرید خارجی و ترخیص',
    icon: 'globe',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['vendors', 'contracts', 'assets'],
    categories: ['استعلام و سفارش', 'ثبت سفارش و ارز', 'حمل بین‌الملل', 'گمرک و ترخیص',
                 'تأمین‌کنندگان', 'هزینه و قیمت تمام‌شده', 'مدارک', 'سایر'],
    tasks: [
      t('استعلام و سفارش', 'استعلام از تأمین‌کنندگان خارجی', 'کارشناس بازرگانی', 4, 'بالا'),
      t('استعلام و سفارش', 'نهایی‌کردن پیش‌فاکتور و شرایط پرداخت', 'مدیر بازرگانی', 8, 'بالا'),
      t('ثبت سفارش و ارز', 'پیگیری ثبت سفارش و تخصیص ارز', 'کارشناس بازرگانی', 10, 'بالا'),
      t('ثبت سفارش و ارز', 'هماهنگی حواله و پرداخت ارزی', 'مدیر مالی', 12, 'بالا'),
      t('حمل بین‌الملل', 'رزرو حمل و دریافت بارنامه', 'کارشناس بازرگانی', 15, 'بالا'),
      t('حمل بین‌الملل', 'پیگیری موقعیت محموله‌های در راه', 'کارشناس بازرگانی', 3, 'بالا'),
      t('گمرک و ترخیص', 'آماده‌سازی مدارک ترخیص', 'کارشناس ترخیص', 18, 'بالا'),
      t('گمرک و ترخیص', 'پیگیری اظهار و پرداخت حقوق گمرکی', 'کارشناس ترخیص', 20, 'بالا'),
      t('گمرک و ترخیص', 'پیگیری محموله‌های مانده در گمرک', 'مدیر بازرگانی', 22, 'بالا'),
      t('تأمین‌کنندگان', 'ارزیابی عملکرد تأمین‌کنندگان', 'مدیر بازرگانی', 25, 'متوسط'),
      t('هزینه و قیمت تمام‌شده', 'محاسبهٔ قیمت تمام‌شدهٔ کالای وارداتی', 'کارشناس بازرگانی', 27, 'بالا'),
      t('مدارک', 'بایگانی اسناد گمرکی و مجوزها', 'کارشناس بازرگانی', 29, 'پایین')
    ]
  },

  clinic: {
    label: 'مطب و کلینیک',
    icon: 'health',
    kind: 'fin',
    views: ['invoices', 'receivablenotes', 'expenses', 'bank', 'parties', 'datetools', 'report'],
    extras: ['assets', 'feedback', 'training'],
    categories: ['نوبت‌دهی', 'بیماران', 'دارو و تجهیزات', 'مالی و بیمه',
                 'پرسنل', 'بهداشت و ایمنی', 'مجوزها', 'سایر'],
    tasks: [
      t('نوبت‌دهی', 'تنظیم برنامهٔ نوبت‌دهی ماه', 'منشی', 1, 'بالا'),
      t('نوبت‌دهی', 'یادآوری نوبت به بیماران', 'منشی', 2, 'بالا'),
      t('نوبت‌دهی', 'پیگیری نوبت‌های لغوشده و جایگزینی', 'منشی', 6, 'متوسط'),
      t('بیماران', 'پیگیری بیماران نیازمند ویزیت مجدد', 'منشی', 10, 'بالا'),
      t('بیماران', 'به‌روزرسانی پرونده‌های الکترونیک', 'منشی', 20, 'متوسط'),
      t('دارو و تجهیزات', 'کنترل موجودی دارو و لوازم مصرفی', 'مسئول فنی', 5, 'بالا'),
      t('دارو و تجهیزات', 'بررسی تاریخ انقضای اقلام', 'مسئول فنی', 15, 'بالا'),
      t('دارو و تجهیزات', 'سرویس و کالیبراسیون تجهیزات', 'مسئول فنی', 22, 'متوسط'),
      t('مالی و بیمه', 'ارسال اسناد بیمه و پیگیری وصول', 'حسابدار', 25, 'بالا'),
      t('مالی و بیمه', 'تسویهٔ حساب روزانه و گزارش ماه', 'حسابدار', 28, 'بالا'),
      t('پرسنل', 'برنامهٔ شیفت پرسنل', 'مدیر داخلی', 27, 'متوسط'),
      t('بهداشت و ایمنی', 'ضدعفونی و کنترل عفونت طبق دستورالعمل', 'مسئول فنی', 8, 'بالا'),
      t('مجوزها', 'بررسی اعتبار مجوزها و پروانه‌ها', 'مدیر داخلی', 18, 'متوسط')
    ]
  },

  retail: {
    label: 'فروشگاه و خرده‌فروشی',
    icon: 'cart',
    kind: 'fin',
    views: ['invoices', 'expenses', 'bank', 'budget', 'parties', 'datetools', 'report'],
    extras: ['vendors', 'feedback', 'assets'],
    categories: ['موجودی و سفارش', 'فروش و صندوق', 'چیدمان و ویترین', 'مشتریان',
                 'پرسنل', 'نظافت و نگهداری', 'گزارش‌ها', 'سایر'],
    tasks: [
      t('موجودی و سفارش', 'شمارش اقلام پرفروش', 'مسئول فروشگاه', 3, 'بالا'),
      t('موجودی و سفارش', 'سفارش کالاهای رو به اتمام', 'مسئول فروشگاه', 5, 'بالا'),
      t('موجودی و سفارش', 'بررسی تاریخ انقضا و اقلام راکد', 'مسئول فروشگاه', 15, 'بالا'),
      t('فروش و صندوق', 'تطبیق صندوق و کارت‌خوان با فروش روز', 'صندوق‌دار', 1, 'بالا'),
      t('فروش و صندوق', 'بررسی فروش هفتگی و مقایسه با هدف', 'مسئول فروشگاه', 10, 'بالا'),
      t('چیدمان و ویترین', 'تغییر ویترین و چیدمان مناسبتی', 'مسئول فروشگاه', 8, 'متوسط'),
      t('چیدمان و ویترین', 'کنترل برچسب قیمت‌ها', 'فروشنده', 12, 'متوسط'),
      t('مشتریان', 'پیگیری سفارش‌های ویژه و رزروها', 'فروشنده', 7, 'متوسط'),
      t('مشتریان', 'جمع‌آوری بازخورد و رسیدگی به شکایات', 'مسئول فروشگاه', 18, 'بالا'),
      t('پرسنل', 'برنامهٔ شیفت فروشندگان', 'مسئول فروشگاه', 26, 'متوسط'),
      t('نظافت و نگهداری', 'بازدید نظافت، یخچال‌ها و روشنایی', 'مسئول فروشگاه', 20, 'متوسط'),
      t('گزارش‌ها', 'گزارش فروش، ضایعات و سود ماه', 'مسئول فروشگاه', 29, 'بالا')
    ]
  },

  legal: {
    label: 'حقوقی و قراردادها',
    icon: 'scale',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['contracts', 'meetings'],
    categories: ['قراردادها', 'پرونده‌ها', 'مطالبات', 'انطباق و مقررات',
                 'مشاوره داخلی', 'مدارک', 'سایر'],
    tasks: [
      t('قراردادها', 'بازبینی قراردادهای در دست امضا', 'کارشناس حقوقی', 5, 'بالا'),
      t('قراردادها', 'پیگیری قراردادهای رو به انقضا', 'کارشناس حقوقی', 12, 'بالا'),
      t('قراردادها', 'به‌روزرسانی نمونه‌قراردادهای شرکت', 'مشاور حقوقی', 25, 'پایین'),
      t('پرونده‌ها', 'پیگیری پرونده‌های باز در مراجع قضایی', 'مشاور حقوقی', 8, 'بالا'),
      t('پرونده‌ها', 'آماده‌سازی لوایح و مدارک جلسات', 'مشاور حقوقی', 15, 'بالا'),
      t('مطالبات', 'ارسال اظهارنامه برای بدهکاران', 'کارشناس حقوقی', 18, 'بالا'),
      t('مطالبات', 'پیگیری چک‌های برگشتی', 'کارشناس حقوقی', 10, 'بالا'),
      t('انطباق و مقررات', 'بررسی تغییرات قوانین مرتبط', 'مشاور حقوقی', 20, 'متوسط'),
      t('انطباق و مقررات', 'کنترل انطباق رویه‌های شرکت', 'مشاور حقوقی', 22, 'متوسط'),
      t('مشاوره داخلی', 'پاسخ به استعلام‌های حقوقی واحدها', 'کارشناس حقوقی', 3, 'متوسط'),
      t('مدارک', 'به‌روزرسانی مدارک ثبتی و روزنامهٔ رسمی', 'کارشناس حقوقی', 27, 'پایین'),
      t('مدارک', 'بایگانی قراردادها و اسناد امضاشده', 'کارشناس حقوقی', 29, 'پایین')
    ]
  },

  office: {
    label: 'امور اداری و دفتری',
    icon: 'folder',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['contracts', 'assets', 'meetings'],
    categories: ['مکاتبات', 'تدارکات دفتر', 'جلسات', 'ساختمان و خدمات',
                 'بایگانی', 'هماهنگی‌ها', 'سایر'],
    tasks: [
      t('مکاتبات', 'ثبت و پیگیری نامه‌های وارده و صادره', 'مسئول دفتر', 1, 'بالا'),
      t('مکاتبات', 'پیگیری نامه‌های بی‌پاسخ', 'مسئول دفتر', 12, 'متوسط'),
      t('تدارکات دفتر', 'کنترل ملزومات اداری و سفارش کسری', 'مسئول دفتر', 5, 'متوسط'),
      t('تدارکات دفتر', 'پیگیری قراردادهای خدماتی (نظافت، پذیرایی)', 'مسئول دفتر', 20, 'متوسط'),
      t('جلسات', 'هماهنگی و رزرو اتاق جلسات', 'مسئول دفتر', 2, 'متوسط'),
      t('جلسات', 'تهیهٔ صورت‌جلسه و ارسال به شرکت‌کنندگان', 'مسئول دفتر', 8, 'بالا'),
      t('ساختمان و خدمات', 'بررسی تأسیسات، برق و تهویه', 'مسئول دفتر', 15, 'متوسط'),
      t('ساختمان و خدمات', 'پیگیری قبوض و پرداخت به‌موقع', 'مسئول دفتر', 22, 'بالا'),
      t('بایگانی', 'مرتب‌سازی و بایگانی اسناد ماه', 'مسئول دفتر', 27, 'پایین'),
      t('هماهنگی‌ها', 'هماهنگی سفرها و مأموریت‌ها', 'مسئول دفتر', 10, 'متوسط'),
      t('هماهنگی‌ها', 'پیگیری امضاها و تأییدیه‌های مدیریت', 'مسئول دفتر', 18, 'بالا'),
      t('سایر', 'به‌روزرسانی دفترچهٔ تلفن و تماس‌ها', 'مسئول دفتر', 29, 'پایین')
    ]
  },

  it: {
    label: 'مدیر IT و زیرساخت',
    icon: 'monitor',
    kind: 'gen',
    views: ['servers', 'companies', 'mvpn', 'datetools', 'report'],
    extras: ['assets', 'vendors', 'contracts', 'vpn'],
    categories: ['سرور و شبکه', 'پشتیبان‌گیری', 'امنیت', 'کاربران و دسترسی',
                 'تجهیزات', 'قراردادها و سرویس', 'سایر'],
    tasks: [
      t('پشتیبان‌گیری', 'بررسی سلامت بکاپ‌های شب و گزارش خطاها', 'مدیر زیرساخت', 3, 'بالا'),
      t('پشتیبان‌گیری', 'آزمایش بازیابی از روی یک نسخهٔ پشتیبان', 'کارشناس سیستم', 15, 'بالا'),
      t('سرور و شبکه', 'کنترل فضای دیسک و منابع سرورها', 'کارشناس سیستم', 5, 'بالا'),
      t('سرور و شبکه', 'بررسی لاگ خطاها و سرویس‌های خوابیده', 'کارشناس سیستم', 8, 'متوسط'),
      t('امنیت', 'نصب به‌روزرسانی‌های امنیتی', 'مدیر زیرساخت', 10, 'بالا'),
      t('امنیت', 'بازبینی قوانین فایروال و پورت‌های باز', 'مدیر زیرساخت', 20, 'متوسط'),
      t('کاربران و دسترسی', 'حذف دسترسی همکارانِ رفته', 'کارشناس سیستم', 6, 'بالا'),
      t('کاربران و دسترسی', 'بازبینی دسترسی‌های مدیریتی', 'مدیر زیرساخت', 22, 'متوسط'),
      t('تجهیزات', 'فهرست تجهیزات و وضعیت گارانتی', 'کارشناس پشتیبانی', 25, 'پایین'),
      t('قراردادها و سرویس', 'پیگیری تمدید سرویس‌ها و دامنه‌ها', 'مدیر زیرساخت', 12, 'بالا')
    ]
  },

  edu: {
    label: 'آموزشگاه و مدرسه',
    icon: 'cap',
    kind: 'gen',
    views: ['companies', 'datetools', 'report'],
    extras: ['training', 'meetings', 'feedback', 'contracts'],
    categories: ['برنامهٔ کلاس‌ها', 'ثبت‌نام', 'مدرسان', 'آزمون و ارزیابی',
                 'ارتباط با خانواده', 'امور مالی', 'سایر'],
    tasks: [
      t('برنامهٔ کلاس‌ها', 'بستن برنامهٔ کلاس‌های ماه', 'مدیر آموزش', 2, 'بالا'),
      t('ثبت‌نام', 'پیگیری ثبت‌نام‌های ناتمام', 'کارشناس ثبت‌نام', 7, 'بالا'),
      t('مدرسان', 'هماهنگی ساعت و جایگزینِ مدرسانِ غایب', 'مدیر آموزش', 10, 'بالا'),
      t('آزمون و ارزیابی', 'برگزاری و تصحیح آزمون دوره', 'مدیر آموزش', 20, 'متوسط'),
      t('ارتباط با خانواده', 'گزارش پیشرفت برای والدین', 'کارشناس آموزش', 24, 'متوسط'),
      t('امور مالی', 'پیگیری شهریه‌های پرداخت‌نشده', 'مسئول مالی', 26, 'بالا')
    ]
  },

  estate: {
    label: 'املاک و مستغلات',
    icon: 'homes',
    kind: 'fin',
    views: ['invoices', 'receivablenotes', 'parties', 'bank', 'datetools', 'report'],
    extras: ['contracts', 'meetings', 'feedback'],
    categories: ['فایل‌ها و ملک‌ها', 'بازدیدها', 'مذاکره و قرارداد',
                 'مالکان', 'تبلیغات', 'وصول و اقساط', 'سایر'],
    tasks: [
      t('فایل‌ها و ملک‌ها', 'به‌روزرسانی فهرست فایل‌های فعال', 'کارشناس املاک', 4, 'بالا'),
      t('بازدیدها', 'هماهنگی بازدیدهای هفته', 'کارشناس املاک', 7, 'بالا'),
      t('مذاکره و قرارداد', 'پیگیری معاملاتِ در جریان', 'مدیر دفتر', 12, 'بالا'),
      t('مالکان', 'تماس دوره‌ای با مالکانِ فایل‌های قدیمی', 'کارشناس املاک', 18, 'متوسط'),
      t('تبلیغات', 'انتشار آگهی‌های تازه', 'کارشناس بازاریابی', 9, 'متوسط'),
      t('وصول و اقساط', 'پیگیری اقساط و چک‌های سررسیدشده', 'مسئول مالی', 25, 'بالا')
    ]
  },

  rest: {
    label: 'رستوران و کافه',
    icon: 'food',
    kind: 'fin',
    views: ['expenses', 'bank', 'parties', 'budget', 'datetools', 'report'],
    extras: ['vendors', 'assets', 'feedback'],
    categories: ['خرید و انبار', 'منو و قیمت', 'بهداشت', 'پرسنل',
                 'مشتری و نظرات', 'مالی روزانه', 'سایر'],
    tasks: [
      t('خرید و انبار', 'سفارش اقلام رو به اتمام', 'مسئول انبار', 3, 'بالا'),
      t('خرید و انبار', 'شمارش موجودی پایان ماه', 'مسئول انبار', 28, 'متوسط'),
      t('منو و قیمت', 'بازبینی قیمت‌ها بر اساس بهای تمام‌شده', 'مدیر', 10, 'بالا'),
      t('بهداشت', 'بازرسی بهداشتی آشپزخانه و انبار', 'مسئول بهداشت', 14, 'بالا'),
      t('پرسنل', 'برنامهٔ شیفت ماه', 'مدیر', 1, 'بالا'),
      t('مشتری و نظرات', 'بررسی نظرات آنلاین و پاسخ به آن‌ها', 'مدیر', 20, 'متوسط'),
      t('مالی روزانه', 'تطبیق فروش روزانه با صندوق', 'مسئول مالی', 30, 'بالا')
    ]
  },

  build: {
    label: 'پیمانکاری و ساختمان',
    icon: 'crane',
    kind: 'fin',
    views: ['payables', 'payablenotes', 'parties', 'budget', 'expenses',
            'datetools', 'report'],
    extras: ['contracts', 'vendors', 'assets', 'meetings'],
    categories: ['پیشرفت پروژه', 'مصالح', 'پیمانکاران جزء', 'ایمنی',
                 'صورت‌وضعیت', 'مجوزها', 'سایر'],
    tasks: [
      t('پیشرفت پروژه', 'گزارش پیشرفت ماهانهٔ کارگاه', 'سرپرست کارگاه', 28, 'بالا'),
      t('مصالح', 'برآورد و سفارش مصالح ماه بعد', 'مسئول تدارکات', 5, 'بالا'),
      t('پیمانکاران جزء', 'تسویه و پیگیری قراردادهای جزء', 'مدیر پروژه', 15, 'بالا'),
      t('ایمنی', 'بازدید ایمنی کارگاه', 'مسئول HSE', 10, 'بالا'),
      t('صورت‌وضعیت', 'تهیه و ارسال صورت‌وضعیت', 'دفتر فنی', 25, 'بالا'),
      t('مجوزها', 'پیگیری مجوزها و تأییدیه‌ها', 'مدیر پروژه', 20, 'متوسط')
    ]
  },

  freelance: {
    label: 'فریلنسر و کسب‌وکار تک‌نفره',
    icon: 'laptop',
    kind: 'fin',
    views: ['invoices', 'receivablenotes', 'expenses', 'parties',
            'datetools', 'report'],
    extras: ['contracts', 'meetings'],
    categories: ['پروژه‌های جاری', 'مشتریان', 'پیشنهاد و قرارداد',
                 'صورتحساب و وصول', 'یادگیری', 'سایر'],
    tasks: [
      t('پروژه‌های جاری', 'مرور وضعیت پروژه‌ها و مهلت‌ها', 'خودم', 1, 'بالا'),
      t('مشتریان', 'تماس با مشتریانِ قدیمی برای کار تازه', 'خودم', 12, 'متوسط'),
      t('پیشنهاد و قرارداد', 'ارسال پیشنهاد قیمت‌های معلق', 'خودم', 8, 'بالا'),
      t('صورتحساب و وصول', 'صدور صورتحساب ماه', 'خودم', 25, 'بالا'),
      t('صورتحساب و وصول', 'پیگیری پرداخت‌های عقب‌افتاده', 'خودم', 28, 'بالا'),
      t('یادگیری', 'یک مهارت تازه یا دوره در این ماه', 'خودم', 20, 'پایین')
    ]
  },

  blank: {
    label: 'بدون چک‌لیست آماده',
    icon: 'file',
    kind: 'gen',
    views: ['datetools', 'report'],
    extras: ['contracts', 'assets', 'vendors', 'meetings', 'feedback', 'training'],
    categories: ['کارهای ماه', 'پیگیری‌ها', 'جلسات', 'سایر'],
    tasks: []
  }
};

/* متنی که داخلِ صفحه گذاشته می‌شود. برای شغل‌های ناشناخته یا وقتی
   شغلی انتخاب نشده، null برمی‌گردد و قالب سراغِ پیش‌فرضِ خودش می‌رود. */
export function jobSeed(jobId) {
  const j = JOBS[jobId];
  if (!j) return 'null';
  return JSON.stringify({ label: j.label, categories: j.categories, tasks: j.tasks })
    .replace(/</g, '\\u003c');   /* تا رشته نتواند از <script> بیرون بزند */
}
```


<a id="srckartabl-xlsxjs"></a>
## `src/kartabl-xlsx.js`

```js
/* ---------- ساختن فایل اکسل کارتابل داخل ورکر ----------
   پشتیبان شبانه باید همان «کارتابل-IT-دیتابیس.xlsx» باشد که خودِ کارتابل
   روی سیستم می‌سازد — همان هشت برگه با همان سرستون‌ها — تا فایل پشتیبان و
   فایل کارِ روزمره با هم فرق نکنند.

   SheetJS را به ورکر نیاوردم: بستهٔ npm آن مسیرهای مخصوص Node دارد و
   حجمش هم زیاد است. فایل xlsx خودش یک zip از چند XML است و چون زیپ‌ساز
   را برای خودِ پشتیبان لازم داشتیم، نوشتن همین چند XML ساده‌تر و سبک‌تر
   درآمد. رشته‌ها inline نوشته می‌شوند تا sharedStrings لازم نباشد.

   هشدار: سرستون‌ها باید دقیقاً با همان‌هایی که در public/siamak/index.html
   هست یکی بمانند، وگرنه فایل پشتیبان با کارتابل نمی‌خواند. */

import { makeZip } from './kartabl-zip.js';

const esc = s => String(s)
  .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
  /* کاراکترهای کنترلی در XML مجاز نیستند و فایل را خراب می‌کنند */
  .replace(/[\x00-\x08\x0B\x0C\x0E-\x1F]/g, '');

function colName(n) {
  let s = '';
  for (n++; n > 0; n = Math.floor((n - 1) / 26)) s = String.fromCharCode(65 + (n - 1) % 26) + s;
  return s;
}

function sheetXml(aoa) {
  const rows = aoa.map((row, r) => {
    const cells = (row || []).map((v, c) => {
      if (v === null || v === undefined || v === '') return '';
      const ref = colName(c) + (r + 1);
      if (typeof v === 'number' && Number.isFinite(v))
        return `<c r="${ref}"><v>${v}</v></c>`;
      return `<c r="${ref}" t="inlineStr"><is><t xml:space="preserve">${esc(v)}</t></is></c>`;
    }).join('');
    return `<row r="${r + 1}">${cells}</row>`;
  }).join('');
  return `<?xml version="1.0" encoding="UTF-8" standalone="yes"?>` +
    `<worksheet xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main">` +
    `<sheetData>${rows}</sheetData></worksheet>`;
}

/* sheets: [{ name, aoa }] → بایت‌های فایل xlsx */
export async function buildXlsx(sheets) {
  const files = [
    { name: '[Content_Types].xml', data:
      `<?xml version="1.0" encoding="UTF-8" standalone="yes"?>` +
      `<Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types">` +
      `<Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/>` +
      `<Default Extension="xml" ContentType="application/xml"/>` +
      `<Override PartName="/xl/workbook.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet.main+xml"/>` +
      sheets.map((_, i) => `<Override PartName="/xl/worksheets/sheet${i + 1}.xml" ` +
        `ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.worksheet+xml"/>`).join('') +
      `</Types>` },
    { name: '_rels/.rels', data:
      `<?xml version="1.0" encoding="UTF-8" standalone="yes"?>` +
      `<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">` +
      `<Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument" Target="xl/workbook.xml"/>` +
      `</Relationships>` },
    { name: 'xl/workbook.xml', data:
      `<?xml version="1.0" encoding="UTF-8" standalone="yes"?>` +
      `<workbook xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main" ` +
      `xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships"><sheets>` +
      sheets.map((s, i) => `<sheet name="${esc(s.name)}" sheetId="${i + 1}" r:id="rId${i + 1}"/>`).join('') +
      `</sheets></workbook>` },
    { name: 'xl/_rels/workbook.xml.rels', data:
      `<?xml version="1.0" encoding="UTF-8" standalone="yes"?>` +
      `<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">` +
      sheets.map((_, i) => `<Relationship Id="rId${i + 1}" ` +
        `Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/worksheet" ` +
        `Target="worksheets/sheet${i + 1}.xml"/>`).join('') +
      `</Relationships>` },
    ...sheets.map((s, i) => ({ name: `xl/worksheets/sheet${i + 1}.xml`, data: sheetXml(s.aoa) }))
  ];
  return makeZip(files);
}

/* ---------- برگه‌ها ----------
   این‌ها آینهٔ همان تابع‌های ...ToAOA در public/siamak/index.html هستند،
   فقط به‌جای متغیرهای سراسری، داده را ورودی می‌گیرند. */

const monthLabelOf = key => String(key || '').split('|').reverse().join(' ');

/* همهٔ ماه‌ها: ماه‌های بایگانی‌شده به‌علاوهٔ ماهی که همین حالا باز است */
function allMonths(state) {
  const snap = Object.assign({}, state.monthsData || {});
  if (state.currentMonthKey)
    snap[state.currentMonthKey] = { tasks: state.tasks || [], days: state.days || [] };
  return snap;
}

export function tasksToAOA(state) {
  const rows = [];
  const snap = allMonths(state);
  for (const key of Object.keys(snap)) {
    const label = monthLabelOf(key);
    for (const t of snap[key].tasks || [])
      rows.push([label, t.category || '', t.task || '', t.owner || '', t.deadline || '',
                 t.status || '', t.priority || '', t.note || '']);
  }
  return [['Month', 'Category', 'Task', 'Owner', 'Deadline', 'Status', 'Priority', 'Note'], ...rows];
}

export function daysToAOA(state) {
  const rows = [];
  const snap = allMonths(state);
  for (const key of Object.keys(snap)) {
    const label = monthLabelOf(key);
    for (const d of snap[key].days || [])
      rows.push([label, d.day || '', d.createdDate || '', d.main || '', d.meet || '',
                 d.company || '', d.status || '']);
  }
  return [['Month', 'Day', 'CreatedDate', 'Main', 'Meet', 'Company', 'Status'], ...rows];
}

export function serversToAOA(db) {
  /* «SizeUsed» حجمِ vbk است. نامش عمداً عوض نشد: فایل‌های پشتیبانِ
     قبلی با همین سرستون نوشته شده‌اند و اگر کسی یکی‌شان را برگرداند،
     باید ستونش سرِ جایش بنشیند. */
  const rows = (db.vm || []).map(m => [m.location || '', m.server || '', m.size || 0,
    m.sizeUsed || 0, m.sizeVib || 0, m.schedule || '', m.lastRestore || '',
    m.lastFullBackup || '', m.time || '', m.storage || '']);
  return [['Location', 'Server', 'Size', 'SizeUsed', 'SizeVib', 'ScheduleBackup',
           'LastRestore', 'LastFullBackup', 'Time', 'Storage'], ...rows];
}

export function dailyLogToAOA(db) {
  const rows = [];
  const log = db.dailyLog || {};
  for (const group of Object.keys(log))
    for (const e of log[group] || [])
      rows.push([group, e.year, e.month, e.day, e.done ? 'TRUE' : 'FALSE']);
  return [['Group', 'Year', 'Month', 'Day', 'Done'], ...rows];
}

export function companiesToAOA(db) {
  const rows = [];
  const cs = db.companies || {};
  for (const name of Object.keys(cs))
    for (const e of cs[name] || []) rows.push([name, e.dateStr, e.time, e.type]);
  return [['Company', 'Date', 'Time', 'Type'], ...rows];
}

export function mvpnToAOA(db) {
  const rows = (db.lines || []).map(l => [l.phone || '', l.owner || '', l.stage || '',
    l.ext || '', l.extFull || '', l.plan || '']);
  return [['Phone', 'Owner', 'Stage', 'Ext', 'ExtFull', 'Plan'], ...rows];
}

export function remoteChecklistToAOA(state, db) {
  const dates = state.remoteCheckDates || [];
  const header = ['Server', ...dates.map((d, i) => (d && d.trim()) ? d : ('Day ' + (i + 1)))];
  const rows = (db.roster || []).map(m => {
    const checks = (state.remoteChecks || {})[m.server] || {};
    return [m.server, ...dates.map((_, i) => checks[i + 1] ? '*' : '')];
  });
  return [header, ...rows];
}

/* بخش شخصی همان‌طور که هست — رمزنگاری‌شده — منتقل می‌شود. سرور کلیدش را
   ندارد و نمی‌تواند بازش کند؛ این عمدی است، نه کمبود. */
export function personalVaultToAOA(state) {
  return [['EncryptedBlob'], [state.personalVault ? JSON.stringify(state.personalVault) : '']];
}

export function buildKartablWorkbook(state, db) {
  return buildXlsx([
    { name: 'Servers',        aoa: serversToAOA(db) },
    { name: 'DailyBackupLog', aoa: dailyLogToAOA(db) },
    { name: 'Companies',      aoa: companiesToAOA(db) },
    { name: 'MVPN',           aoa: mvpnToAOA(db) },
    { name: 'RemoteChecklist',aoa: remoteChecklistToAOA(state, db) },
    { name: 'Tasks',          aoa: tasksToAOA(state) },
    { name: 'DailyPlan',      aoa: daysToAOA(state) },
    { name: 'PersonalVault',  aoa: personalVaultToAOA(state) }
  ]);
}

/* ---------- کارتابل عمومی ----------
   همان چک‌لیست و برنامهٔ روزانه، بدون برگه‌های مخصوص IT. */

export function buildGeneralWorkbook(state) {
  return buildXlsx([
    { name: 'Tasks',         aoa: tasksToAOA(state) },
    { name: 'DailyPlan',     aoa: daysToAOA(state) },
    { name: 'PersonalVault', aoa: personalVaultToAOA(state) }
  ]);
}

/* ---------- کارتابل مدیر مالی ----------
   ده برگه، آینهٔ همان تابع‌های ...ToAOA در public/sina/index.html.
   سرستون‌ها باید دقیقاً یکی بمانند، وگرنه فایل پشتیبان با کارتابل
   نمی‌خواند. */

const asRows = (arr, fields) => (arr || []).map(o => fields.map(f => o[f] ?? (typeof o[f] === 'number' ? 0 : '')));

export function partiesToAOA(db) {
  return [['نام', 'نوع', 'تلفن', 'مسئول تماس', 'یادداشت', 'واردکننده'],
    ...asRows(db.parties, ['name', 'type', 'phone', 'contact', 'note', 'enteredBy'])];
}
export function invoicesToAOA(db) {
  return [['شماره فاکتور', 'مشتری', 'تاریخ', 'سررسید', 'مبلغ کل', 'پرداخت‌شده', 'وضعیت', 'واردکننده'],
    ...asRows(db.invoices, ['invoiceNo', 'customer', 'date', 'dueDate', 'amount', 'paid', 'status', 'enteredBy'])];
}
export function payablesToAOA(db) {
  return [['ذینفع/تامین‌کننده', 'پروژه', 'تاریخ سررسید', 'موضوع', 'مبلغ', 'واردکننده'],
    ...asRows(db.payables, ['beneficiary', 'project', 'dueDate', 'subject', 'amount', 'enteredBy'])];
}
export function payableNotesToAOA(db) {
  return [['شماره چک', 'تاریخ سررسید چک', 'مبلغ', 'ذینفع', 'موضوع', 'واردکننده'],
    ...asRows(db.payableNotes, ['checkNo', 'dueDate', 'amount', 'beneficiary', 'subject', 'enteredBy'])];
}
export function receivableNotesToAOA(db) {
  return [['شماره چک', 'تاریخ سررسید چک', 'مبلغ', 'خریدار', 'موضوع', 'واردکننده'],
    ...asRows(db.receivableNotes, ['checkNo', 'dueDate', 'amount', 'buyer', 'subject', 'enteredBy'])];
}
export function expensesToAOA(db) {
  return [['تاریخ', 'نوع', 'دسته‌بندی', 'شرح', 'مبلغ', 'روش پرداخت', 'واردکننده'],
    ...asRows(db.expenses, ['date', 'type', 'category', 'description', 'amount', 'paymentMethod', 'enteredBy'])];
}
export function bankToAOA(db) {
  return [['نام حساب', 'بانک', 'شماره حساب', 'موجودی', 'یادداشت', 'واردکننده'],
    ...asRows(db.bank, ['accountName', 'bank', 'accountNumber', 'balance', 'note', 'enteredBy'])];
}
export function budgetToAOA(db) {
  return [['دوره', 'دسته‌بندی', 'بودجه', 'هزینه‌ی واقعی', 'واردکننده'],
    ...asRows(db.budget, ['period', 'category', 'budgetAmount', 'actualAmount', 'enteredBy'])];
}

/* چک‌لیست و برنامهٔ روزانه همان ساختار کارتابل IT را دارند، فقط
   سرستون‌هایشان فارسی است و ستون «شرکت» اینجا «طرف‌حساب» شده. */
export function sinaTasksToAOA(state) {
  const rows = tasksToAOA(state).slice(1);
  return [['ماه', 'دسته‌بندی', 'وظیفه', 'مسئول', 'مهلت', 'وضعیت', 'اولویت', 'یادداشت'], ...rows];
}
export function sinaDaysToAOA(state) {
  const rows = daysToAOA(state).slice(1);
  return [['ماه', 'روز', 'تاریخ ثبت', 'وظایف اصلی', 'توضیحات', 'طرف‌حساب', 'وضعیت'], ...rows];
}

export function buildSinaWorkbook(state, db) {
  return buildXlsx([
    { name: 'طرف‌حساب‌ها',              aoa: partiesToAOA(db) },
    { name: 'اسناد دریافتنی از مشتری', aoa: invoicesToAOA(db) },
    { name: 'بدهی و پرداخت',            aoa: payablesToAOA(db) },
    { name: 'اسناد پرداختنی نزد دیگران', aoa: payableNotesToAOA(db) },
    { name: 'اسناد دریافتنی شرکت',      aoa: receivableNotesToAOA(db) },
    { name: 'منابع و مصارف',            aoa: expensesToAOA(db) },
    { name: 'حساب‌های بانکی',           aoa: bankToAOA(db) },
    { name: 'بودجه‌بندی',               aoa: budgetToAOA(db) },
    { name: 'چک‌لیست ماهانه',           aoa: sinaTasksToAOA(state) },
    { name: 'برنامه روزانه',            aoa: sinaDaysToAOA(state) },
    /* بخش شخصی در کارتابل IT هم همین‌طور است: فقط متن رمزشده. */
    { name: 'PersonalVault',            aoa: personalVaultToAOA(state) }
  ]);
}
```


<a id="srckartabl-zipjs"></a>
## `src/kartabl-zip.js`

```js
/* ---------- ساختن فایل zip داخل ورکر ----------
   پشتیبان کارتابل باید یک زیپ با سه فایل باشد (JSON و اکسل و HTML)، و
   خودِ فایل اکسل هم ذاتاً یک زیپ است. پس هر دو از همین‌جا ساخته می‌شوند.

   کتابخانه‌ای لازم نشد: فشرده‌سازی را CompressionStream('deflate-raw') که
   در خودِ ورکر هست انجام می‌دهد — همان الگوریتمی که zip استفاده می‌کند.
   اگر روزی در دسترس نبود، فایل بدون فشرده‌سازی (method 0) ذخیره می‌شود
   که باز هم زیپِ درستی است، فقط بزرگ‌تر. */

const CRC_TABLE = (() => {
  const t = new Uint32Array(256);
  for (let i = 0; i < 256; i++) {
    let c = i;
    for (let k = 0; k < 8; k++) c = c & 1 ? 0xEDB88320 ^ (c >>> 1) : c >>> 1;
    t[i] = c >>> 0;
  }
  return t;
})();

function crc32(bytes) {
  let c = 0xFFFFFFFF;
  for (let i = 0; i < bytes.length; i++) c = CRC_TABLE[(c ^ bytes[i]) & 0xFF] ^ (c >>> 8);
  return (c ^ 0xFFFFFFFF) >>> 0;
}

async function deflateRaw(bytes) {
  try {
    const cs = new CompressionStream('deflate-raw');
    const buf = await new Response(new Blob([bytes]).stream().pipeThrough(cs)).arrayBuffer();
    return new Uint8Array(buf);
  } catch (e) { return null; }   /* در دسترس نبود → بدون فشرده‌سازی */
}

/* تاریخ و ساعت به شکلی که zip می‌فهمد (فرمت قدیمی MS-DOS) */
function dosDateTime(d) {
  const year = Math.max(1980, d.getUTCFullYear());
  return {
    time: (d.getUTCHours() << 11) | (d.getUTCMinutes() << 5) | (d.getUTCSeconds() >> 1),
    date: ((year - 1980) << 9) | ((d.getUTCMonth() + 1) << 5) | d.getUTCDate()
  };
}

/* entries: [{ name, data: Uint8Array|string }] → Uint8Array یک فایل zip */
export async function makeZip(entries, when = new Date()) {
  const enc = new TextEncoder();
  const { time, date } = dosDateTime(when);
  const locals = [], centrals = [];
  let offset = 0;

  for (const e of entries) {
    const nameBytes = enc.encode(e.name);
    const raw = typeof e.data === 'string' ? enc.encode(e.data) : e.data;
    const packed = e.store ? null : await deflateRaw(raw);
    const useDeflate = !!packed && packed.length < raw.length;
    const body = useDeflate ? packed : raw;
    const crc = crc32(raw);

    /* هدر محلی، درست پیش از خودِ فایل */
    const local = new Uint8Array(30 + nameBytes.length);
    const lv = new DataView(local.buffer);
    lv.setUint32(0, 0x04034b50, true);
    lv.setUint16(4, 20, true);                     /* نسخهٔ لازم */
    lv.setUint16(6, 0x0800, true);                 /* نام فایل UTF-8 است */
    lv.setUint16(8, useDeflate ? 8 : 0, true);     /* روش فشرده‌سازی */
    lv.setUint16(10, time, true);
    lv.setUint16(12, date, true);
    lv.setUint32(14, crc, true);
    lv.setUint32(18, body.length, true);
    lv.setUint32(22, raw.length, true);
    lv.setUint16(26, nameBytes.length, true);
    local.set(nameBytes, 30);
    locals.push(local, body);

    /* فهرست مرکزی، ته فایل — همان اطلاعات به‌علاوهٔ جای شروع */
    const central = new Uint8Array(46 + nameBytes.length);
    const cv = new DataView(central.buffer);
    cv.setUint32(0, 0x02014b50, true);
    cv.setUint16(4, 20, true);
    cv.setUint16(6, 20, true);
    cv.setUint16(8, 0x0800, true);
    cv.setUint16(10, useDeflate ? 8 : 0, true);
    cv.setUint16(12, time, true);
    cv.setUint16(14, date, true);
    cv.setUint32(16, crc, true);
    cv.setUint32(20, body.length, true);
    cv.setUint32(24, raw.length, true);
    cv.setUint16(28, nameBytes.length, true);
    cv.setUint32(42, offset, true);
    central.set(nameBytes, 46);
    centrals.push(central);

    offset += local.length + body.length;
  }

  const centralSize = centrals.reduce((n, c) => n + c.length, 0);
  const end = new Uint8Array(22);
  const ev = new DataView(end.buffer);
  ev.setUint32(0, 0x06054b50, true);
  ev.setUint16(8, entries.length, true);
  ev.setUint16(10, entries.length, true);
  ev.setUint32(12, centralSize, true);
  ev.setUint32(16, offset, true);

  const parts = [...locals, ...centrals, end];
  const total = parts.reduce((n, p) => n + p.length, 0);
  const out = new Uint8Array(total);
  let at = 0;
  for (const p of parts) { out.set(p, at); at += p.length; }
  return out;
}
```


<a id="srckartabljs"></a>
## `src/kartabl.js`

```js
/* ---------- کارتابل‌ها: داده روی سرور، پشتیبان شبانه در تلگرام ----------

   تا دیروز کارتابل هیچ داده‌ای روی سرور نداشت و همه‌چیز در حافظهٔ مرورگر
   می‌ماند. به همین دلیل قفلِ سمتِ مرورگر کافی بود: هر کسی آدرس را باز
   می‌کرد فقط یک کارتابل خالی می‌دید.

   حالا که داده روی سرور می‌نشیند، آن قفل دیگر کافی نیست — کسی که کد صفحه
   را دور بزند به خودِ داده می‌رسد، نه به صفحهٔ خالی. پس ورود از این‌جا
   بررسی می‌شود: رمز با PBKDF2 (۱۰۰٬۰۰۰ دور، SHA-256 — سقف کلادفلر) نگه داشته می‌شود،
   نشست با همان JWT_SECRET فروشگاه امضا می‌شود، و هیچ مسیری داده نمی‌دهد
   مگر کوکی معتبر داشته باشد.

   «دیتای شخصی» همچنان با رمز جداگانهٔ خودش سمت مرورگر رمزنگاری می‌شود و
   سرور فقط متن رمزشده را نگه می‌دارد. این عمدی است: اگر سرور هم روزی لو
   برود، آن بخش باز نمی‌شود. */

import { buildKartablWorkbook, buildSinaWorkbook, buildGeneralWorkbook } from './kartabl-xlsx.js';
import { diffBlobs } from './kartabl-diff.js';
import { hashPassword, checkPassword, newPassword, b64, unb64, constantEqual } from './pass.js';
import { jobSeed, JOBS } from './kartabl-jobs.js';
import { makeZip } from './kartabl-zip.js';
import { buildAiContext, askKartablAI, looksPlannerRelated, CLAUDE_MODEL } from './kartabl-ai.js';
import { boxesFor, getBox, rowsSince, newsFor, putRow, killRow, latinNum } from './shared.js';
import { roomsFor, getRoom, lastMsgs, msgsSince, postMsg, killMsg, chatNews, chatTop } from './chat.js';
import { withSessionResults } from './veeam.js';
import { getRates } from './rates.js';
import { orgsOf, orgList, pathOf } from './orgs.js';
import { sharesFor, viewShareById, specOf, readViewRows, writeViewRows,
         editViewCell, addViewRow, killViewRow, moveViewRow } from './viewshare.js';
import { listFiles, putFile, getFile, delFile, usedBytes, filesOfPlanner, fileNames,
         FILE_LIMITS } from './files.js';
import { publicKey as pushKey, addSub, dropSub, subCount, setQueue, dueFor } from './push.js';
import { squeeze, tools as squeezeTools, SQ_MAX } from './squeeze.js';
import { probe, telnet, telnetStream, okHost, okPort,
         manyPorts, parsePorts, MAX_PORTS } from './ping.js';
import { newsFor as releaseNews } from './news.js';
import { multipart } from './multipart.js';

/* ---------- کارتابل‌ها ----------
   سه کارتابل داریم و هر سه از همین کد استفاده می‌کنند: سیامک روی
   /siamak، سینا روی /sina و رضا روی /reza. هر کدام رمز، نشست و دادهٔ
   کاملاً جداگانه دارد — ورود به یکی به آن یکی دسترسی نمی‌دهد — ولی
   پشتیبان شبانهٔ هر سه به همان یک ربات تلگرام می‌رود.

   کلیدهای کارتابل IT عمداً همان‌های قبلی ماندند («state»، «db»،
   «kartablPassHash»)، وگرنه دادهٔ زنده‌اش باید جابه‌جا می‌شد. */
export const PANELS = {
  it: {
    id: 'siamak', slug: 'siamak', user: 'siamak', name: 'سیامک', kind: 'it', api: 'kartabl',
    tpl: { title: 'کارتابل ماهانه سیامک', name: 'سیامک', api: '/api/kartabl',
           icon: '/icon-siamak.2.png', store: 'it-manager-planner-v1', idb: 'planner-fs-db',
           dbcache: 'it-manager-db-cache-v19', filejson: 'کارتابل-IT-داده.json',
           filexlsx: 'کارتابل-IT-دیتابیس.xlsx' },
    title: 'کارتابل ماهانه سیامک', page: '/siamak/', cookie: 'kartabl_s',
    keys: { state: 'state', db: 'db', pass: 'kartablPassHash', gen: 'kartablPassGen', last: 'kartablLastBackup',
            reset: 'kartablPassReset' },
    folder: 'It',
    files: { json: 'کارتابل-IT-داده.json', xlsx: 'کارتابل-IT-دیتابیس.xlsx', html: 'کارتابل مدیر IT.html' },
    icon: 'icon-siamak.2.png',
    zip: stamp => `کارتابل-IT-پشتیبان-${stamp}.zip`,
    workbook: buildKartablWorkbook,
    counts: (st, db) => ({
      سرور: (db.vm || []).length, شرکت: Object.keys(db.companies || {}).length,
      'خط MVPN': (db.lines || []).length
    })
  },
  sina: {
    id: 'sina', slug: 'sina', user: 'sina', name: 'سینا', kind: 'fin', api: 'sina',
    tpl: { title: 'کارتابل ماهانه سینا', name: 'سینا', api: '/api/sina',
           icon: '/icon-sina.2.png', store: 'finance-planner-v1', idb: 'finance-fs-db',
           dbcache: 'finance-db-cache-v1', filejson: 'کارتابل-مالی-داده.json',
           filexlsx: 'کارتابل-مالی-دیتابیس.xlsx' },
    title: 'کارتابل ماهانه سینا', page: '/sina/', cookie: 'sina_s',
    keys: { state: 'sina:state', db: 'sina:db', pass: 'sinaPassHash', gen: 'sinaPassGen', last: 'sinaLastBackup',
            reset: 'sinaPassReset' },
    folder: 'Mali',
    files: { json: 'کارتابل-مالی-داده.json', xlsx: 'کارتابل-مالی-دیتابیس.xlsx', html: 'کارتابل مدیر مالی.html' },
    icon: 'icon-sina.2.png',
    zip: stamp => `کارتابل-مالی-پشتیبان-${stamp}.zip`,
    workbook: buildSinaWorkbook,
    counts: (st, db) => ({
      'طرف‌حساب': (db.parties || []).length, فاکتور: (db.invoices || []).length,
      'حساب بانکی': (db.bank || []).length
    })
  },
  reza: {
    id: 'reza', slug: 'reza', user: 'reza', name: 'رضا', kind: 'fin', api: 'reza',
    tpl: { title: 'کارتابل ماهانه رضا', name: 'رضا', api: '/api/reza',
           icon: '/icon-reza.2.png', store: 'reza-planner-v1', idb: 'reza-fs-db',
           dbcache: 'reza-db-cache-v1', filejson: 'کارتابل-رضا-داده.json',
           filexlsx: 'کارتابل-رضا-دیتابیس.xlsx' },
    title: 'کارتابل ماهانه رضا', page: '/reza/', cookie: 'reza_s',
    keys: { state: 'reza:state', db: 'reza:db', pass: 'rezaPassHash', gen: 'rezaPassGen', last: 'rezaLastBackup',
            reset: 'rezaPassReset' },
    folder: 'Reza',
    files: { json: 'کارتابل-رضا-داده.json', xlsx: 'کارتابل-رضا-دیتابیس.xlsx', html: 'کارتابل ماهانه رضا.html' },
    icon: 'icon-reza.2.png',
    zip: stamp => `کارتابل-رضا-پشتیبان-${stamp}.zip`,
    /* ساختارش همان کارتابل مالی است، پس همان سازندهٔ برگه‌ها */
    workbook: buildSinaWorkbook,
    counts: (st, db) => ({
      'طرف‌حساب': (db.parties || []).length, فاکتور: (db.invoices || []).length,
      'حساب بانکی': (db.bank || []).length
    })
  }
};

/* ---------- کارتابل‌ها از روی دیتابیس ----------
   سه کارتابلِ اول داخل همین فایل نوشته شده‌اند (بالا) و همان‌ها پیش‌فرض
   می‌مانند: اگر جدولِ planners نباشد یا خوانده نشود، سایت سرِ پا می‌ماند.
   هرچه در جدول باشد روی آن‌ها می‌نشیند و کارتابل‌های تازه هم از همان‌جا
   می‌آیند. */

const WORKBOOKS = { it: buildKartablWorkbook, fin: buildSinaWorkbook, gen: buildGeneralWorkbook };
/* «عمومی» فایل جدایی ندارد: همان قالبِ IT است که تکه‌های مخصوصِ IT
   از آن برداشته می‌شود. یک فایل کمتر یعنی یک فایل کمتر برای عقب‌ماندن. */
const TEMPLATES = { it: 'it', fin: 'fin', gen: 'it' };

/* بخش‌هایی که می‌شود برای هر کاربر باز یا بسته گذاشت.
   «همگام‌سازی» عمداً این‌جا نیست: بدونش کارتابل اصلاً کار نمی‌کند. */
/* «xlsx» خواندنِ یک‌بارهٔ فایل اکسل است و «folder» آینهٔ همیشگی روی
   سیستم. دوتا چیزِ جدا: اولی فایل را می‌خواند و رها می‌کند، دومی به
   یک پوشه بند است. ادمین هر کدام را جدا می‌دهد و پس می‌گیرد. */
export const FEATURES = ['pass', 'ai', 'aikey', 'backup', 'folder', 'xlsx', 'vault', 'files', 'export', 'charts'];

/* بخش‌های خودِ کارتابل که می‌شود برای هر کاربر برداشت. داشبورد،
   چک‌لیست، برنامهٔ روزانه، راهنما و تنظیمات این‌جا نیستند: ستون‌فقراتِ
   کارتابل‌اند. «دیتای شخصی» و «دستیار» هم قبلاً بالا آمده‌اند. */
export const VIEWS = {
  it: [
    { id: 'servers',   label: 'سرورها و بکاپ' },
    { id: 'companies', label: 'شرکت‌ها' },
    { id: 'mvpn',      label: 'سرویس MVPN' },
    { id: 'systems',   label: 'سیستم‌ها' },
    { id: 'datetools', label: 'تبدیل' },
    { id: 'report',    label: 'گزارش‌ساز' },
    /* گزارشِ Veeam از اسکریپتی روی شبکهٔ شرکت می‌آید، نه از خودِ
       کارتابل: سرورِ ما به شبکهٔ داخلی دسترسی ندارد. بخشش این‌جاست تا
       ادمین بتواند بدهد یا پس بگیرد، مثل بقیهٔ بخش‌ها. */
    { id: 'veeam',     label: 'VeeamBackup' },
    { id: 'restore',   label: 'تست ری‌استور' },
    { id: 'ping',      label: 'پینگ دستگاه‌ها' },
    { id: 'portcheck', label: 'پورت‌چکر' },
    { id: 'health',    label: 'گزارش سلامت ماهانه' },
    { id: 'runbook',   label: 'رانبوک‌ها' },
    { id: 'snip',      label: 'اسکریپت‌خانه' },
    { id: 'zip',       label: 'فشرده‌ساز فایل' },
    { id: 'iban',      label: 'شبا و بانک' },
    { id: 'rates',     label: 'قیمت بازار' },
    { id: 'study',     label: 'برنامهٔ درسی' },
    { id: 'vpn',       label: 'وی‌پی‌ان‌های سازمان' },
    /* شش بخشِ زیر تا دیروز فقط در فهرستِ «extras»ِ شغل‌ها وعده داده
       شده بودند و صفحهٔ فروش هم اجازه می‌داد سفارش داده شوند، ولی
       هیچ‌کدام بخشی نداشتند — یعنی خریدار می‌توانست یکی را بخرد و
       هیچ نگیرد. حالا ساخته شده‌اند و مثلِ بقیه با تیکِ ادمین داده
       یا پس گرفته می‌شوند. */
    { id: 'contracts', label: 'قراردادها' },
    { id: 'vendors',   label: 'تأمین‌کننده‌ها' },
    { id: 'assets',    label: 'دارایی‌ها و امانت' },
    { id: 'meetings',  label: 'جلسات و صورت‌جلسه' },
    { id: 'training',  label: 'آموزش' },
    { id: 'feedback',  label: 'بازخوردها' }
  ],
  fin: [
    { id: 'invoices',        label: 'سررسید اسناد دریافتنی' },
    { id: 'payables',        label: 'بدهی‌ها و پرداخت‌ها' },
    { id: 'payablenotes',    label: 'اسناد پرداختنی' },
    { id: 'receivablenotes', label: 'اسناد دریافتنی' },
    { id: 'expenses',        label: 'منابع و مصارف' },
    { id: 'bank',            label: 'حساب‌های بانکی' },
    { id: 'budget',          label: 'بودجه‌بندی ماهانه' },
    { id: 'parties',         label: 'طرف‌حساب‌ها' },
    { id: 'datetools',       label: 'تبدیل' },
    { id: 'report',          label: 'گزارش‌ساز' },
    { id: 'restore',         label: 'تست ری‌استور' },
    { id: 'ping',            label: 'پینگ دستگاه‌ها' },
    { id: 'portcheck',       label: 'پورت‌چکر' },
    { id: 'zip',             label: 'فشرده‌ساز فایل' },
    { id: 'iban',            label: 'شبا و بانک' },
    { id: 'rates',           label: 'قیمت بازار' },
    { id: 'study',           label: 'برنامهٔ درسی' },
    { id: 'contracts',       label: 'قراردادها' },
    { id: 'vendors',         label: 'تأمین‌کننده‌ها' },
    { id: 'assets',          label: 'دارایی‌ها و امانت' },
    { id: 'meetings',        label: 'جلسات و صورت‌جلسه' },
    { id: 'training',        label: 'آموزش' },
    { id: 'feedback',        label: 'بازخوردها' }
  ],
  /* «عمومی» از همان قالبِ IT ساخته می‌شود، پس همان بخش‌ها را هم
     می‌تواند داشته باشد — مثلاً هلپ‌دسکی که به سرورها و MVPN کار دارد.
     فرقش این است که این‌جا پیش‌فرض بسته است و شغل تعیین می‌کند کدام
     پیشنهاد شود. */
  gen: null
};
VIEWS.gen = VIEWS.it;

const ALL_VIEWS = new Set(Object.values(VIEWS).flat().map(v => v.id));

/* نامِ معتبر: یا یکی از بخش‌های بالا، یا «view:» به‌علاوهٔ نامِ نمایی
   که می‌شناسیم. هر چیزِ دیگری دور ریخته می‌شود. */
export const isFeature = f => typeof f === 'string' &&
  (FEATURES.includes(f) || (f.startsWith('view:') && ALL_VIEWS.has(f.slice(5))));

/* کدام بخش‌های خودِ کارتابل برای این کاربر باز است.
   ترتیبِ حرف: اول تیکِ صریحِ ادمین، بعد پیشنهادِ شغل، و اگر هیچ‌کدام
   نبود همهٔ بخش‌های آن نوع — مگر «عمومی» که پیش‌فرضش بسته است. */
export function enabledViews(cfg, kind) {
  const all = (VIEWS[kind] || []).map(v => v.id);
  if (Array.isArray(cfg.views)) return cfg.views.filter(v => all.includes(v));
  const job = JOBS[cfg.job];
  if (kind === 'gen') return job ? (job.views || []).filter(v => all.includes(v)) : [];
  return all;
}

/* فهرستِ نهاییِ «بسته‌ها» که به صفحه می‌رسد: هم بخش‌های عمومی، هم
   نماهایی که باز نیستند. صفحه فقط همین یک فهرست را می‌فهمد. */
export function effectiveOff(cfg, kind) {
  const off = (Array.isArray(cfg.off) ? cfg.off : []).filter(isFeature);
  const on = new Set(enabledViews(cfg, kind));
  for (const v of (VIEWS[kind] || []))
    if (!on.has(v.id) && !off.includes('view:' + v.id)) off.push('view:' + v.id);
  return off;
}

/* هر مسیرِ API زیرِ کدام بخش است. پنهان‌کردنِ دکمه کافی نیست؛ کسی که
   درخواست را دستی بفرستد باید همین‌جا جواب رد بگیرد. */
const FEATURE_ROUTES = [
  [/^\/password$/, 'pass'],
  /* تنظیمِ موتور جدا از خودِ دستیار است: می‌شود دستیار باز باشد ولی
     کاربر نتواند کلیدِ هوش مصنوعی را دست بزند. ترتیب مهم است — اگر
     «aikey» باز باشد، همین مسیر با قاعدهٔ بعدی سنجیده می‌شود. */
  [/^\/ai\/settings$/, 'aikey'],
  [/^\/ai(\/|$)/, 'ai'],
  [/^\/backup(\/|$)/, 'backup'],
  [/^\/(vault|escrow)(\/|$)/, 'vault'],
  [/^\/escrow-pub$/, 'vault'],
  /* فقط خودِ «/veeam». «/veeam/push» عمداً بیرون می‌ماند: آن یکی پیش
     از نشست است و با کلیدِ خودش می‌آید، نه از مرورگرِ این کاربر. */
  [/^\/veeam$/, 'view:veeam'],
  [/^\/squeeze(\/|$)/, 'view:zip']
];

/* نشانهٔ کلیدِ عمومیِ اضطراری: تکهٔ آخرِ modulus. نه رمز است نه
   امضا — فقط برای اینکه بفهمیم کلید همان کلیدِ قبلی است یا عوض شده. */
export const pubFingerprint = pub =>
  pub && typeof pub.n === 'string' ? pub.n.slice(-24) : '';

export function featureOff(panel, p) {
  if (!panel.off || !panel.off.length) return null;
  for (const [re, f] of FEATURE_ROUTES)
    if (re.test(p) && panel.off.includes(f)) return f;
  return null;
}
const COUNTS = {
  it: (st, db) => ({ سرور: (db.vm || []).length, شرکت: Object.keys(db.companies || {}).length,
                     'خط MVPN': (db.lines || []).length }),
  fin: (st, db) => ({ 'طرف‌حساب': (db.parties || []).length, فاکتور: (db.invoices || []).length,
                      'حساب بانکی': (db.bank || []).length }),
  gen: (st) => ({ وظیفه: (st.tasks || []).length, 'روز برنامه': (st.days || []).length })
};

export function panelFromRow(row) {
  let c;
  try { c = JSON.parse(row.cfg); } catch (e) { return null; }
  /* نوعِ ناشناخته به «عمومی» می‌افتد، نه اینکه صفحه بالا نیاید. */
  const kind = TEMPLATES[row.kind] ? row.kind : 'gen';
  /* مهلت: از این تاریخ به بعد کارتابل خودش بسته می‌شود. صفر یعنی بی‌مهلت. */
  const until = Number(c.until) || 0;
  const expired = until > 0 && Date.now() > until;
  return {
    id: row.slug, slug: row.slug, name: row.name, kind,
    /* نامِ کاربری برای صفحهٔ ورودِ مشترک. پیش‌فرضش همان آدرسِ کارتابل
       است، ولی ادمین می‌تواند چیزِ دیگری بگذارد. */
    user: String(c.user || row.slug).toLowerCase(),
    title: c.title, page: '/' + row.slug + '/', api: c.api || row.slug,
    cookie: c.cookie, icon: (c.icon || '').replace(/^\//, ''),
    tpl: { title: c.title, name: row.name, api: '/api/' + (c.api || row.slug),
           icon: c.icon, store: c.store, idb: c.idb, dbcache: c.dbcache,
           filejson: c.filejson, filexlsx: c.filexlsx },
    keys: c.keys,
    /* غیرفعال یعنی همه‌چیزش سرِ جایش هست ولی در باز نمی‌شود و
       پشتیبانی هم برایش نمی‌رود. برگرداندنش یک کلیک است. */
    /* دو جور بسته بودن: یکی را ادمین با دست زده، آن یکی خودش سر رسیده.
       هر دو یک نتیجه دارند، ولی پیامشان به کاربر فرق می‌کند. */
    disabled: !!c.disabled || expired,
    manualOff: !!c.disabled,
    until, expired,
    /* بخش‌هایی که ادمین برای این کاربر بسته است. فقط اسمِ بخش‌های
       شناخته‌شده رد می‌شود تا یک مقدارِ عجیب چیزی را باز نکند. */
    off: effectiveOff(c, kind),
    job: c.job || '',
    /* خلاصهٔ صبحگاهی: {chat, off}. نبودنش یعنی روشن و بی‌شناسهٔ
       جداگانه — یعنی به همان ربات‌های سایت می‌رود. */
    digest: (c.digest && typeof c.digest === 'object') ? c.digest : null,
    vault: Array.isArray(c.vault) ? c.vault : null,
    folder: c.folder,
    /* کارتابل‌هایی که از پنل ساخته می‌شوند «filehtml» ندارند و تا
       حالا صفحه‌شان با نامِ «undefined» و بدونِ پسوند داخلِ زیپ
       می‌رفت — یعنی فایلی که با دوبار کلیک باز نمی‌شد. نامِ خودِ
       کارتابل جایش را می‌گیرد. */
    files: { json: c.filejson, xlsx: c.filexlsx,
             html: c.filehtml || ((c.title || row.name || row.slug) + '.html') },
    zip: stamp => `${c.zip}${stamp}.zip`,
    workbook: WORKBOOKS[kind],
    counts: COUNTS[kind]
  };
}

/* فهرستِ کامل: پیش‌فرض‌های داخل کد + هرچه در جدول هست */
export async function allPanels(env) {
  const out = new Map();
  for (const p of Object.values(PANELS)) out.set(p.slug, p);
  try {
    const rows = await all(env, 'SELECT slug, name, kind, cfg FROM planners ORDER BY created, slug');
    for (const r of rows) {
      const p = panelFromRow(r);
      if (p) out.set(p.slug, p);
    }
  } catch (e) { /* جدول نبود — همان سه تای داخل کد */ }
  return [...out.values()];
}

/* ---------- تلاشِ ناموفقِ ورود ----------
   رمزِ اشتباه تا امروز بی‌صدا رد می‌شد: فقط سقفِ تعدادِ تلاش جلویش را
   می‌گرفت و هیچ‌کس خبردار نمی‌شد. حالا شمرده می‌شود و در زنگولهٔ خبرها
   می‌آید — هم برای صاحبِ کارتابل، هم برای ادمین.

   خودِ رمزِ تایپ‌شده جایی نوشته نمی‌شود؛ فقط شمار، زمان، و نشانیِ
   اینترنتی. نگه‌داشتنِ رمزِ غلط هم بی‌فایده است هم خطرناک: آدم‌ها
   رمزِ *درستِ* جای دیگرشان را اشتباهی این‌جا می‌زنند. */
/* «سی ثانیه صبر کنید» را با رقمِ فارسی و با عددِ واقعی می‌گوییم، نه
   «چند دقیقه»: کسی که نمی‌داند چند، دو دقیقه بعد دوباره می‌زند و
   دوباره می‌بندد. */
export const waitMsg = sec => 'تلاش زیاد بود. ' +
  String(Math.max(1, Number(sec) || 30)).replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[+d]) +
  ' ثانیه صبر کنید.';

export async function noteBadPass(env, slug, ip) {
  const k = 'badpass:' + String(slug || '');
  const cur = (await getSetting(env, k, null)) || {};
  const next = { n: (Number(cur.n) || 0) + 1, at: Date.now(),
                 ip: String(ip || '').slice(0, 45) };
  await setSetting(env, k, next);
  return next;
}
export const badPassOf = (env, slug) => getSetting(env, 'badpass:' + String(slug || ''), null);

export async function panelBySlug(env, slug) {
  return (await allPanels(env)).find(p => p.slug === slug) || null;
}

/* ورودِ مشترک با نام کاربری: یک صفحهٔ ورود برای همه، و هر کس به
   کارتابلِ خودش می‌رسد. */
export async function panelByUser(env, user) {
  const u = String(user || '').trim().toLowerCase();
  if (!u) return null;
  return (await allPanels(env)).find(p => (p.user || p.slug) === u) || null;
}

export async function panelByApi(env, api) {
  return (await allPanels(env)).find(p => (p.api || p.id) === api) || null;
}

/* ---------- ساختنِ صفحهٔ کارتابل از قالب ----------
   قالب یک فایل ثابت است و جاهای خالی‌اش با مشخصاتِ همین کارتابل پر
   می‌شود. اسم و عنوان را آدمِ ادمین وارد می‌کند، پس پیش از نشستن در
   HTML فرار داده می‌شوند. */
const esc = t => String(t == null ? '' : t)
  .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
  .replace(/"/g, '&quot;').replace(/'/g, '&#39;');

/* فهرستِ بخش‌های دیتای شخصی، به شکلی که داخلِ <script> بنشیند.
   فقط نوع‌های شناخته‌شده رد می‌شوند تا صفحه با یک مقدارِ عجیب نشکند. */
const VAULT_TYPES = ['creds', 'inst', 'contacts', 'table', 'exp'];
const VAULT_FALLBACK = [{ id: 'creds', type: 'creds', title: 'شرکت‌های من' },
                        { id: 'inst', type: 'inst', title: 'اقساط' }];

export function vaultSeed(list) {
  const clean = (Array.isArray(list) ? list : [])
    .filter(s => s && typeof s.id === 'string' && VAULT_TYPES.includes(s.type))
    .map(s => ({ id: s.id, type: s.type, title: String(s.title || s.id),
                 ...(Array.isArray(s.cols) ? { cols: s.cols.map(String) } : {}) }));
  return JSON.stringify(clean.length ? clean : VAULT_FALLBACK).replace(/</g, '\\u003c');
}

/* ---------- تکه‌های مشترکِ دو قالب ----------
   کارتابلِ فنی و مالی حدودِ یک‌سومِ متنشان مو‌به‌مو یکی است — از صندوقِ
   رمزدار تا دستیار و شیوه‌نامهٔ مشترک. دو نسخه یعنی هر اصلاح باید دو
   بار انجام شود، و همین چند بار پیش آمده که یکی‌شان جا مانده.

   حالا آن تکه‌ها یک فایل‌اند و همین‌جا، سمتِ سرور، سرِ جایشان می‌نشینند.
   خروجی دقیقاً همان HTMLِ قبلی است — صفحه چیزی از بیرون بار نمی‌کند و
   پشتیبانِ آفلاین هم مثلِ قبل کامل باز می‌شود.

   تکه‌ای که پیدا نشود صفحه را نصفه‌نیمه نمی‌کند: null برمی‌گردد و
   صدازننده می‌فهمد که قالب نیامده. */
const PART_RE = /\{\{PART:([a-z0-9_-]{1,32})\}\}/g;

/* قالبِ سرِهم‌شده تا استقرارِ بعدی عوض نمی‌شود، پس همان‌جا در ایزوله
   می‌ماند و هر استقرار ایزولهٔ تازه می‌آورد. بدونِ این، چون صفحهٔ کارتابل
   no-store است و واقعاً هر بار از نو ساخته می‌شود، هر بار باز کردنش
   نوزده فایل را دوباره می‌خواند — پیش از تکه‌ها یکی بود. با این، بعد از
   اولین درخواستِ هر ایزوله هیچ‌کدام. */
/* خواندنِ یک فایلِ ایستا از دلِ ورکر.
   این‌جا عمداً *درخواستِ اصلی را پاس نمی‌دهیم*. با
   `new Request(url, req)` بدنهٔ درخواست هم کپی می‌شود، و بدنه یک
   جریان است که فقط یک بار خوانده می‌شود. روی یک GET بی‌بدنه به چشم
   نمی‌آمد، ولی دکمهٔ «پشتیبان الان» POST می‌فرستد و بدنه‌اش پیش از
   مسیریابی خوانده شده: اولین کپی هم شکست می‌خورد و بقیه هم، با
   «This ReadableStream is disturbed». نتیجه‌اش پشتیبانی بود که همهٔ
   کارتابل‌هایش بی‌صفحهٔ HTML می‌رفت.
   فایلِ ایستا هیچ‌کدام از سربرگ‌های تماس‌گیرنده را لازم ندارد؛ فقط
   نشانی‌اش را. */
export const assetReq = (req, path) => new Request(new URL(path, req.url));

/* قالب‌های داخلِ باندل را ورکر هنگامِ بالا آمدن این‌جا ثبت می‌کند
   (src/index.js). عمداً این‌جا import نمی‌شوند: import کردنِ .tpl فقط
   از راهِ باندلر ممکن است و آن‌وقت این فایل با نودِ خالی بالا نمی‌آمد —
   یعنی هر آزمونی که چیزی از همین‌جا می‌خواهد می‌شکست.
   ثبت‌نشده یعنی خالی، و خالی یعنی همان راهِ قبلی از ASSETS. */
let PARTS = new Map(), PAGES = new Map();
export function useBundledTemplates(parts, pages) {
  if (parts) PARTS = parts;
  if (pages) PAGES = pages;
}

const TPL_CACHE = new Map();

export async function withParts(env, req, html) {
  const names = [...new Set([...html.matchAll(PART_RE)].map(m => m[1]))];
  if (!names.length) return html;
  /* پاره‌ای که داخلِ باندل هست هیچ زیرْدرخواستی خرج نمی‌کند؛ بقیه
     مثلِ قبل از ASSETS خوانده می‌شوند. */
  const got = await Promise.all(names.map(async n => {
    const bundled = PARTS.get(n);
    if (bundled != null) return [n, bundled];
    const r = await env.ASSETS.fetch(assetReq(req, '/_t/p/' + n + '.tpl'));
    return [n, r.ok ? await r.text() : null];
  }));
  const map = new Map(got);
  if (got.some(([, v]) => v === null)) return null;
  return html.replace(PART_RE, (m, n) => map.get(n));
}

/* ---------- برنامهٔ اندروید ----------
   کارتابل روی گوشی همان صفحهٔ وب است، ولی با این فایل اندروید اجازه
   می‌دهد «نصب» شود: نشانه‌اش روی صفحهٔ خانه می‌نشیند، بی‌نوارِ آدرس و
   بی‌تبِ مرورگر باز می‌شود، و اسمِ زیرِ نشانه SLTech است.

   برای هر کارتابل جداگانه ساخته می‌شود چون «scope» و «start_url» باید
   همان مسیرِ خودش باشد (/siamak/)؛ یک فایلِ ثابت روی ریشه، کارتابلِ
   دیگری را باز می‌کرد.

   نشانه سه‌تاست و عمدی: ۱۹۲ و ۵۱۲ برای خودِ اندروید، و یکی maskable
   که زمینهٔ سرمه‌ای دارد — گوشی‌هایی که نشانه را گرد یا شش‌ضلعی
   می‌بُرند، لبهٔ لوگو را نمی‌خورند. */
/* مانیفستِ خودِ برنامه (نه یک کارتابلِ مشخص).
   پوستهٔ اندروید (TWA) از روی یک مانیفست ساخته می‌شود، و تا امروز آن
   مانیفست «/siamak/app.webmanifest» بود: scope‌اش «/siamak/» و
   start_url‌اش هم همان. ولی برنامه از «/login» باز می‌شود — یعنی
   بیرونِ scope. اندروید در آن حالت برنامه را «بیرونِ محدوده» می‌بیند و
   نوارِ آدرس را بالای صفحه می‌گذارد؛ یعنی برای هر کسی جز صاحبِ همان
   یک کارتابل، برنامه شبیهِ مرورگر می‌شد.

   این مانیفست به هیچ کارتابلی بند نیست: از ورود شروع می‌شود و
   محدوده‌اش کلِ دامنه است، پس هر کاربری بعد از ورود داخلِ برنامه
   می‌ماند. */
/* ---------- تصویرهای پنجرهٔ نصب ----------
   بی اینها کروم موقعِ نصب فقط یک نوارِ یک‌خطی نشان می‌دهد؛ با اینها
   کارتی با پیش‌نمایش و نام و توضیح. یعنی کسی که تا دمِ نصب آمده،
   می‌بیند چه چیزی را دارد نصب می‌کند.

   «narrow» برای گوشی لازم است و «wide» برای دسکتاپ: اگر فقط wide
   بدهی، روی گوشی همان نوارِ ساده می‌ماند — و گوشی همان جایی است که
   نصب اتفاق می‌افتد. */
const SHOTS = [
  { src: '/shots/phone.jpg', sizes: '780x1688', type: 'image/jpeg',
    form_factor: 'narrow', label: 'چک‌لیست ماهانه روی گوشی' },
  { src: '/shots/dashboard.jpg', sizes: '1680x880', type: 'image/jpeg',
    form_factor: 'wide', label: 'داشبورد ماهانه' },
  { src: '/shots/checklist.jpg', sizes: '1680x880', type: 'image/jpeg',
    form_factor: 'wide', label: 'چک‌لیست وظایف ماهانه' },
  { src: '/shots/daily.jpg', sizes: '1680x880', type: 'image/jpeg',
    form_factor: 'wide', label: 'برنامهٔ روزانهٔ ماه' }
];

/* کارتابل در یک پنجره باز می‌شود، نه چندتا: زدنِ نشانه وقتی برنامه از
   قبل باز است باید همان را جلو بیاورد. بی این، اندروید پنجرهٔ تازه
   می‌سازد و دو نسخه از یک کارتابل هم‌زمان باز می‌ماند — که با همگام‌سازیِ
   تک‌نشستی یعنی یکی‌شان بی‌کار می‌شود. */
const LAUNCH = { client_mode: 'navigate-existing' };

export function siteManifest() {
  const icons = [
    { src: '/app-icon-192.2.png', sizes: '192x192', type: 'image/png', purpose: 'any' },
    { src: '/icon-sl.4.png', sizes: '512x512', type: 'image/png', purpose: 'any' },
    { src: '/app-icon-mask.2.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' }
  ];
  return {
    id: '/',
    name: 'SLTech',
    short_name: 'SLTech',
    description: 'کارتابل ماهانه',
    lang: 'fa', dir: 'rtl',
    start_url: '/login', scope: '/',
    display: 'standalone',
    display_override: ['standalone', 'minimal-ui'],
    orientation: 'any',
    background_color: '#EEF2F6',
    theme_color: '#EEF2F6',
    categories: ['productivity', 'business'],
    /* میان‌بُرها: فشارِ طولانی روی نشانهٔ برنامه. کارتابل‌ها از اول
       داشتند، پنل نه — و پنل همان جایی است که آدم مدام سه‌چهار جای
       مشخص را باز می‌کند. */
    shortcuts: [
      { name: 'کارتابل‌ها', short_name: 'کارتابل‌ها', url: '/login#list',
        icons: [{ src: '/app-icon-192.2.png', sizes: '192x192', type: 'image/png' }] },
      { name: 'گزارش', short_name: 'گزارش', url: '/login#report',
        icons: [{ src: '/app-icon-192.2.png', sizes: '192x192', type: 'image/png' }] },
      { name: 'تنظیمات سایت', short_name: 'تنظیمات', url: '/login#site',
        icons: [{ src: '/app-icon-192.2.png', sizes: '192x192', type: 'image/png' }] }
    ],
    launch_handler: LAUNCH,
    screenshots: SHOTS,
    icons
  };
}

export function appManifest(panel) {
  const base = panel.page || ('/' + panel.id + '/');
  const icons = [
    { src: '/app-icon-192.2.png', sizes: '192x192', type: 'image/png', purpose: 'any' },
    { src: '/icon-sl.4.png', sizes: '512x512', type: 'image/png', purpose: 'any' },
    { src: '/app-icon-mask.2.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' }
  ];
  const cut = (name, short, view) => ({
    name, short_name: short, url: base + '#' + view,
    icons: [{ src: '/app-icon-192.2.png', sizes: '192x192', type: 'image/png' }]
  });
  return {
    id: base,
    name: 'SLTech',
    short_name: 'SLTech',
    description: panel.title || 'کارتابل ماهانه',
    lang: 'fa', dir: 'rtl',
    start_url: base, scope: base,
    display: 'standalone',
    display_override: ['standalone', 'minimal-ui'],
    orientation: 'any',
    background_color: '#EEF2F6',
    theme_color: '#EEF2F6',
    categories: ['productivity', 'business'],
    launch_handler: LAUNCH,
    screenshots: SHOTS,
    icons,
    /* نگه داشتنِ نشانه روی صفحهٔ خانه، فهرستِ کوتاه می‌آورد */
    shortcuts: [cut('برنامهٔ روزانه', 'روزانه', 'daily'),
                cut('چک‌لیست ماهانه', 'چک‌لیست', 'checklist'),
                cut('داشبورد', 'داشبورد', 'dashboard')]
  };
}

/* ---------- کارتابلِ نمایشی ----------
   کسی که می‌خواهد ببیند این کارتابل چیست، تا امروز باید می‌پرسید یا
   می‌خرید. حالا یک کارتابل می‌تواند «نمایشی» باشد: بی‌رمز باز می‌شود،
   هرچه داخلش نوشته شود روی سرور نمی‌نشیند (فقط در همان مرورگر
   می‌ماند) و دفعهٔ بعد همان دادهٔ نمونه سرِ جایش است.

   نمایشی بودن یا از cfg می‌آید یا از خودِ نامِ کارتابل: هر کارتابلی
   که آدرسش «demo» باشد، نمایشی است. این‌طور ساختنش در پنلِ ادمین یک
   کارِ معمولی است، نه یک تنظیمِ پنهان. */
export const isDemo = panel =>
  !!(panel && (panel.demo === true || panel.slug === 'demo' || panel.id === 'demo'));

/* ==================== بیرون بردنِ CSS از خودِ صفحه ====================
   صفحهٔ کارتابل ۷۷۴ کیلوبایت است و ۱۷۹ کیلوبایتش CSS است که داخلِ خودِ
   HTML نشسته. با ETag، بازدیدِ دومِ همان نسخه ۳۰۴ می‌گیرد و تقریباً
   مجانی است — ولی هر استقرار همه‌اش را باطل می‌کند، و روی موبایل
   یعنی هر بار از نو.

   این CSS هیچ جایگاهِ سروری ندارد (نه {{SLUG}} نه چیزِ دیگر) و برای
   همهٔ کارتابل‌های یک نوع عینِ هم است. پس یک بار ساخته می‌شود، نامش
   از روی محتوایش می‌آید و یک سال در مرورگر می‌ماند؛ استقرارِ بعدی
   اگر CSS را دست نزده باشد، همان فایل را دوباره نمی‌فرستد.

   «<style» داخلِ رشته‌های جاوااسکریپت هم هست (سندِ چاپ خودش یکی
   می‌سازد). آن‌ها نباید برداشته شوند، پس اول ناحیه‌های <script> در
   می‌آیند و هر بلوکی که داخلشان باشد دست‌نخورده می‌ماند. */
export const CSS_BLOBS = new Map();
export const JS_BLOBS = new Map();

async function sha8(text) {
  const buf = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(text));
  return [...new Uint8Array(buf)].slice(0, 5)
    .map(b => b.toString(16).padStart(2, '0')).join('');
}

/* قاعده‌ای که خودش جلوی خطا را می‌گیرد: هر بلوکی که هنوز جایگاهِ
   سروری دارد ({{...}}) سرِ جای خودش می‌ماند، چون متنش برای هر کارتابل
   فرق می‌کند. بقیه بیرون می‌روند. یعنی اگر فردا کسی جایگاهِ تازه‌ای
   داخلِ بدنهٔ اصلی بگذارد، آن بدنه خودبه‌خود دوباره درون‌خطی می‌شود و
   چیزی خراب نمی‌شود — فقط صفحه بزرگ‌تر. */
const hasPlaceholder = t => /\{\{[A-Z][A-Z0-9_]*\}\}/.test(t);

/* توضیح‌های CSS برای کسی است که کد را می‌خواند؛ مرورگر فقط
   دانلودشان می‌کند. شیوه‌نامهٔ کارتابل ۲۹۳ کیلوبایت بود و یک چهارمش
   همین توضیح‌ها. از خودِ پرونده‌ها برداشته نمی‌شوند — فقط از آن چیزی
   که به مرورگر می‌رود.

   رشته‌ها دست‌نخورده می‌مانند: «content:"/*"» توضیح نیست. */
export function dropCssComments(css) {
  let out = '', i = 0;
  const n = css.length;
  while (i < n) {
    const c = css[i];
    if (c === '"' || c === "'") {
      let j = i + 1;
      while (j < n && css[j] !== c) { if (css[j] === '\\') j++; j++; }
      out += css.slice(i, Math.min(j + 1, n));
      i = j + 1;
      continue;
    }
    if (c === '/' && css[i + 1] === '*') {
      const e = css.indexOf('*/', i + 2);
      i = e < 0 ? n : e + 2;
      continue;
    }
    out += c;
    i++;
  }
  /* و سطرهای خالی‌ای که جای توضیح‌ها مانده */
  return out.replace(/[ \t]*\n(?:[ \t]*\n)+/g, '\n');
}

async function lift(html, kind, tag, ext, store, makeRef) {
  /* «<style» و «<script» داخلِ رشته‌های جاوااسکریپت هم هست (سندِ چاپ
     خودش یکی می‌سازد). آن‌ها نباید برداشته شوند، پس ناحیه‌های اسکریپت
     در می‌آیند و بلوک‌های داخلشان کنار گذاشته می‌شوند. */
  const skip = [];
  if (tag === 'style')
    for (const m of html.matchAll(/<script[\s\S]*?<\/script>/g))
      skip.push([m.index, m.index + m[0].length]);

  const re = new RegExp('<' + tag + '(?![^>]*\\bsrc=)[^>]*>([\\s\\S]*?)<\\/' + tag + '>', 'g');
  const picked = [];
  for (const m of html.matchAll(re)) {
    if (skip.some(([a, b]) => m.index >= a && m.index < b)) continue;
    if (hasPlaceholder(m[0])) continue;
    /* «<script type="application/ld+json">» اسکریپت نیست، داده است:
       مرورگر اجرایش نمی‌کند و گوگل از داخلِ همان صفحه می‌خواندش. اگر
       مثلِ بقیه بیرون کشیده شود، سر از یک فایلِ .js درمی‌آورد و از
       صفحه غیب می‌شود — یعنی دادهٔ ساختاریافته بی‌صدا ناپدید.
       هر type‌ای که جاوااسکریپت نباشد همین حکم را دارد. */
    if (tag === 'script') {
      /* فقط خودِ تگِ باز، نه بدنه. اولین نسخه روی کلِ متن می‌گشت و
         چون در هفتصد کیلوبایت جاوااسکریپتِ کارتابل جایی «type="text"»
         نوشته شده بود، هر اسکریپتی «نوعِ ناشناخته» به حساب می‌آمد و
         هیچ‌کدام بیرون کشیده نمی‌شدند: صفحه از ۶۰ کیلوبایت به ۷۴۱
         پرید. سرِ هر چیزی که روی HTML الگو می‌گذارد باید پرسید کجای
         متن را می‌خواند. */
      const open = m[0].slice(0, m[0].indexOf('>') + 1);
      const t = (open.match(/\btype="([^"]*)"/i) || ['', ''])[1].toLowerCase();
      if (t && t !== 'text/javascript' && t !== 'application/javascript') continue;
    }
    picked.push(m);
  }
  if (!picked.length) return html;

  /* بینِ دو تکه جاوااسکریپت یک «;» لازم است تا اگر تکهٔ اول بی‌نقطه‌ویرگول
     تمام شده باشد، به تکهٔ بعدی نچسبد. CSS چنین چیزی نمی‌خواهد. */
  let body = picked.map(m => m[1]).join(tag === 'style' ? '\n' : '\n;\n');
  if (tag === 'style') body = dropCssComments(body);
  const name = `k-${kind}-${await sha8(body)}.${ext}`;
  store.set(name, body);

  /* اولی جایش ارجاع می‌گیرد و بقیه برداشته می‌شوند. ترتیبِ خودِ متن
     نگه داشته شده، پس هم آبشارِ CSS و هم ترتیبِ اجرای اسکریپت همان
     است که بود. */
  let out = '', last = 0;
  picked.forEach((m, i) => {
    out += html.slice(last, m.index);
    if (i === 0) out += makeRef(name);
    last = m.index + m[0].length;
  });
  return out + html.slice(last);
}

/* ==================== CSPِ بی‌«unsafe-inline» برای اسکریپت ====================
   تا دیروز ناگزیر بود: کلِ جاوااسکریپتِ صفحه درون‌خطی بود و بی
   unsafe-inline هیچ‌چیز اجرا نمی‌شد. یعنی اگر جایی متنی از کاربر بی
   پالایش داخلِ صفحه می‌نشست، مرورگر هیچ محافظی نداشت — و این صفحه
   رمز و دیتای شخصی دارد.

   حالا که بدنه‌های بزرگ فایلِ جداگانه‌اند، فقط چند بلوکِ کوچک درون‌خطی
   مانده (تمِ پیش از رسم، و مقدارهای همین کارتابل). برای همان‌ها هشِ
   خودشان در هدر می‌آید: هر اسکریپتِ دیگری که کسی تزریق کند، چون هشش
   در فهرست نیست، اجرا نمی‌شود.

   هش — نه nonce — عمدی است: nonce هر بار عوض می‌شود و با ۳۰۴ جور
   درنمی‌آید (مرورگر بدنهٔ کهنه را با هدرِ تازه می‌گیرد و صفحه می‌شکند).
   هش از خودِ متن می‌آید، پس تا وقتی متن همان است، همان می‌ماند.

   style هنوز unsafe-inline دارد: صفت‌های style="..." در سرتاسرِ قالب
   هستند و برداشتنشان کارِ این دور نیست. خطرِ اصلی هم اسکریپت است. */
export async function scriptCsp(html) {
  const hashes = [];
  for (const m of html.matchAll(/<script(?![^>]*\bsrc=)[^>]*>([\s\S]*?)<\/script>/g)) {
    const buf = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(m[1]));
    hashes.push("'sha256-" + btoa(String.fromCharCode(...new Uint8Array(buf))) + "'");
  }
  return ["script-src 'self'", ...hashes, 'https://cdnjs.cloudflare.com'].join(' ');
}

/* ==================== بیرون بردنِ CSS و JS از خودِ صفحه ====================
   صفحهٔ کارتابل حدودِ ۷۷۰ کیلوبایت بود و فقط ۴۵ کیلوبایتش خودِ HTML؛
   بقیه CSS و جاوااسکریپتی بود که داخلِ همان صفحه نشسته بود. با ETag،
   بازدیدِ دومِ همان نسخه ۳۰۴ می‌گرفت و تقریباً مجانی بود — ولی هر
   استقرار همه‌اش را باطل می‌کرد، و روی موبایل یعنی هر بار از نو.

   حالا نامِ هر فایل از روی محتوایش ساخته می‌شود و یک سال در مرورگر
   می‌ماند. استقراری که CSS را دست نزده باشد، همان فایل را دوباره
   نمی‌فرستد؛ و استقراری که دست زده باشد، نامِ تازه می‌دهد و مرورگر
   خودش می‌فهمد. */
export async function liftAssets(html, kind) {
  html = await lift(html, kind, 'style', 'css', CSS_BLOBS,
    n => `<link rel="stylesheet" href="/_a/${n}">`);
  /* defer تا ترتیب حفظ شود و اجرا بعد از ساخته شدنِ صفحه باشد —
     همان‌جایی که اسکریپتِ درون‌خطیِ تهِ صفحه اجرا می‌شد. */
  html = await lift(html, kind, 'script', 'js', JS_BLOBS,
    n => `<script src="/_a/${n}" defer></script>`);
  return html;
}

/* ---------- پاره‌های هر بخش ----------
   کدِ یک بخش تا امروز برای همه فرستاده می‌شد، حتی برای کسی که آن
   بخش را نداشت. باندل یک سال کش می‌شود، پس هزینه‌اش یک‌باره است —
   ولی کاربری با دو بخش، کدِ بیست‌وچهار بخش را می‌گرفت.

   این نقشه عمداً دستی و محافظه‌کارانه است. فقط پاره‌هایی این‌جا
   آمده‌اند که:
     — نامشان با نامِ بخش یکی است (هیچ حدسی در کار نیست)، و
     — همهٔ صدا زدن‌هایشان از بیرون داخلِ try یا safe است.
   هر پارهٔ مشترک — مثلِ ledger که هفت دفتر از آن می‌خوانند —
   این‌جا نیست و برای همه می‌رود. نبودنِ یک پاره خطای زمانِ اجراست؛
   ماندنش فقط چند کیلوبایت. انتخاب روشن است.

   آزمونِ server/bundle.test.mjs چند ترکیب را باز می‌کند و می‌سنجد
   که هیچ خطای جاوااسکریپتی در نیاید. */
const VIEW_PARTS = {
  zip:       ['zipper', 'zippercss', 'zipperjs'],
  report:    ['report', 'reportjs'],
  health:    ['health', 'healthcss'],
  study:     ['study', 'studycss', 'studyview'],
  systems:   ['systems', 'systemscss'],
  veeam:     ['veeam', 'veeamcss', 'veeamjs'],
  ping:      ['ping', 'pingcss'],
  restore:   ['restore', 'restorecss'],
  portcheck: ['portcheck', 'portcheckcss'],
  snip:      ['snip', 'snipcss'],
  runbook:   ['runbook', 'runbookcss'],
  iban:      ['iban', 'ibancss', 'ibanjs'],
  rates:     ['rates', 'ratescss', 'ratesview']
};

/* همین برای دسترسی‌ها (نه بخش‌ها): کاربری که دسترسیِ خروجیِ اکسل
   را ندارد، کدِ خروجی‌گرفتن را هم دانلود نمی‌کند. فقط پاره‌هایی
   اینجا می‌آیند که تنها کارشان همان دسترسی است. */
const FEAT_PARTS = {
  export: ['tblxlsx', 'tblxlsxcss']
};

/* پاره‌هایی که برای این کارتابل لازم نیستند. */
export function deadParts(off) {
  const out = new Set();
  for (const f of off || []) {
    const name = String(f);
    const parts = name.startsWith('view:')
      ? VIEW_PARTS[name.slice(5)]
      : FEAT_PARTS[name];
    if (parts) parts.forEach(x => out.add(x));
  }
  return out;
}

export async function renderPanelPage(env, req, panel) {
  /* پسوندِ .tpl عمدی است: با .html تنظیمِ auto-trailing-slash آدرس را
     ریدایرکت می‌کرد و خواندنش از داخلِ ورکر ۳۰۷ می‌گرفت. */
  const file = '/_t/' + (TEMPLATES[panel.kind] || 'fin') + '.tpl';
  /* کش به ترکیبِ بخش‌های بسته هم کلید می‌خورد: دو کارتابل با دو
     ترکیبِ متفاوت، دو صفحهٔ متفاوت دارند. بی این، نسخهٔ یکی به
     دیگری می‌رسید — و آن یکی بخشی را می‌دید که ندارد، یا بدتر،
     نمی‌دید که دارد. */
  const dead = deadParts(panel.off || []);
  const key = file + (dead.size ? '|' + [...dead].sort().join(',') : '');
  let html = TPL_CACHE.get(key);
  if (html === undefined) {
    let raw = PAGES.get(file);
    if (raw == null) {
      const res = await env.ASSETS.fetch(assetReq(req, file));
      if (!res.ok) return null;
      raw = await res.text();
    }
    /* پارهٔ بخشِ بسته اصلاً خوانده نمی‌شود. */
    if (dead.size)
      raw = raw.replace(/\{\{PART:([a-z0-9_-]{1,32})\}\}/g,
                        (m, n) => (dead.has(n) ? '' : m));
    html = await withParts(env, req, raw);
    if (html === null) return null;
    html = await liftAssets(html, panel.kind || 'gen');
    TPL_CACHE.set(key, html);
  }
  /* <!--IT-->…<!--/IT--> فقط برای کارتابلِ IT می‌ماند و <!--GEN-->…<!--/GEN-->
     فقط برای بقیه. تکه‌های جاوااسکریپتِ IT سرِ جایشان می‌مانند؛ همه‌شان
     پیش از دست‌زدن به صفحه وجودِ عنصر را بررسی می‌کنند. */
  const drop = panel.kind === 'it' ? 'GEN' : 'IT';
  html = html.replace(new RegExp('<!--' + drop + '-->[\\s\\S]*?<!--/' + drop + '-->', 'g'), '');
  html = html.replace(/<!--\/?(?:IT|GEN)-->/g, '');
  const t = panel.tpl;
  /* دانهٔ چک‌لیست جداگانه جاسازی می‌شود چون JSON است، نه متنِ ساده:
     از esc() رد نمی‌شود وگرنه گیومه‌هایش خراب می‌شود. */
  html = html.replaceAll('{{JOBSEED}}', jobSeed(panel.job));
  html = html.replaceAll('{{VAULTSECS}}', vaultSeed(panel.vault));
  html = html.replaceAll('{{FEATOFF}}', JSON.stringify(panel.off || []).replace(/</g, '\\u003c'));
  /* و قابِ بسته‌ها اصلاً فرستاده نشود (بالا، کنارِ stripClosed). */
  html = stripClosed(html, panel.off || []);
  html = html.replaceAll('{{UNTIL}}', String(Number(panel.until) || 0));
  html = html.replaceAll('{{DEMO}}', isDemo(panel) ? '1' : '0');
  /* نامِ خودِ کارتابل، برای ستونِ «آخرین تغییر» در بخش‌های مشترک:
     صفحه باید بفهمد کدام ردیف را خودش عوض کرده و کدام را آن یکی. */
  html = html.replaceAll('{{SLUG}}', esc(panel.id));
  for (const [k, v] of [['TITLE', t.title], ['NAME', t.name], ['API', t.api],
                        ['ICON', t.icon], ['STORE', t.store], ['IDB', t.idb],
                        ['DBCACHE', t.dbcache], ['FILEJSON', t.filejson],
                        ['FILEXLSX', t.filexlsx]])
    html = html.replaceAll('{{' + k + '}}', esc(v));
  return html;
}

/* ---------- برداشتنِ بخش‌های بسته، پیش از فرستادن ----------
   تیکِ ادمین تا امروز فقط در مرورگر کار می‌کرد: صفحه کاملِ کامل
   می‌رفت و آن‌جا hideClosedFeatures() قابِ بسته‌ها را پاک می‌کرد.
   یعنی کارتابلی با پنج بخشِ فعال همان دو مگابایتی را می‌گرفت که
   کارتابلِ بیست‌وپنج‌بخشی — و بودجهٔ وزن فقط بالا می‌رفت، چون هر
   بخشِ تازه برای همه فرستاده می‌شد، حتی برای کسی که نداشتش.

   این‌جا همان کار سمتِ سرور انجام می‌شود. محتاطانه:

   — فقط عنصری برداشته می‌شود که تگِ بازش خودش data-feat دارد و آن
     نام در فهرستِ بسته‌هاست. هیچ حدسی در کار نیست.
   — تگِ هم‌نام شمرده می‌شود، پس <div> تودرتو درست بسته می‌شود و
     برداشتن از وسطِ یک عنصرِ دیگر در نمی‌آید.
   — تگِ خودبسته و عنصرِ بی‌جفت رد می‌شود.
   — اگر جفتِ بسته پیدا نشد، هیچ‌چیز برداشته نمی‌شود: صفحهٔ سنگین
     بهتر از صفحهٔ نصفه است.

   hideClosedFeatures() هم سرِ جایش می‌ماند. آن یکی بسته‌هایی را هم
   می‌گیرد که قابِ جدا ندارند (دکمه‌ای وسطِ یک نوار)، و اگر روزی این
   تابع چیزی را جا بگذارد، صفحه باز هم درست است. */
const VOID_TAGS = new Set(['input', 'img', 'br', 'hr', 'meta', 'link', 'source', 'use', 'path']);

function stripClosed(html, off) {
  const want = new Set((off || []).filter(Boolean));
  if (!want.size) return html;

  let out = html, guard = 0;
  /* هر دور یک عنصر؛ تا وقتی چیزی برای برداشتن هست. */
  while (guard++ < 400) {
    const m = /<([a-zA-Z][\w-]*)\b[^>]*\sdata-feat="([^"]+)"[^>]*>/.exec(out);
    if (!m) break;
    const [open, tag, feat] = m;
    const at = m.index;
    if (!want.has(feat)) {
      /* این یکی باز است — از رویش رد شو و بقیه را بگرد. */
      const rest = stripClosed(out.slice(at + open.length), off);
      return out.slice(0, at + open.length) + rest;
    }
    const low = tag.toLowerCase();
    if (VOID_TAGS.has(low) || open.endsWith('/>')) {
      out = out.slice(0, at) + out.slice(at + open.length);
      continue;
    }
    /* جفتِ بسته، با شمردنِ تگِ هم‌نام. */
    const re = new RegExp('<' + low + '\\b[^>]*>|</' + low + '\\s*>', 'gi');
    re.lastIndex = at + open.length;
    let depth = 1, end = -1, x;
    while ((x = re.exec(out))) {
      if (x[0][1] === '/') { depth--; if (!depth) { end = x.index + x[0].length; break; } }
      else if (!x[0].endsWith('/>')) depth++;
    }
    if (end < 0) {
      /* جفتش پیدا نشد: دست نزن و برو سراغِ بعدی. */
      const rest = stripClosed(out.slice(at + open.length), off);
      return out.slice(0, at + open.length) + rest;
    }
    out = out.slice(0, at) + out.slice(end);
  }
  return out;
}

const enc = new TextEncoder();

export const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
export const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
export const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

export const getSetting = async (env, k, d = null) => {
  const r = await one(env, 'SELECT v FROM settings WHERE k=?', k);
  try { return r ? JSON.parse(r.v) : d; } catch { return d; }
};
export const setSetting = (env, k, v) =>
  run(env, 'INSERT INTO settings(k,v) VALUES(?,?) ON CONFLICT(k) DO UPDATE SET v=excluded.v',
      k, JSON.stringify(v));

export const json = (data, status = 200, extra = {}) => new Response(JSON.stringify(data), {
  status, headers: { 'Content-Type': 'application/json; charset=utf-8',
                     'Cache-Control': 'no-store', 'X-Robots-Tag': 'noindex', ...extra } });
export const bad = (msg, status = 400) => json({ error: msg }, status);

/* ---------- رمز عبور ----------
   مقایسه با زمان ثابت انجام می‌شود تا از روی مدتِ پاسخ نشود حدس زد چند
   کاراکتر اول درست بوده. */

/* ---------- نشست ----------
   کوکی HttpOnly است، پس کد صفحه (و هر اسکریپت تزریق‌شده‌ای) نمی‌تواند
   بخواندش. امضا با همان کلیدی است که فروشگاه استفاده می‌کند. */

async function hmac(env, body) {
  const key = await crypto.subtle.importKey('raw', enc.encode(env.JWT_SECRET || 'dev-secret-change-me'),
    { name: 'HMAC', hash: 'SHA-256' }, false, ['sign']);
  return b64(await crypto.subtle.sign('HMAC', key, enc.encode(body)))
    .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
}

/* ---------- یک کارتابل، یک جا ----------
   هر ورود یک شناسهٔ تازه می‌سازد و همان را به‌عنوان «نشستِ زنده» ثبت
   می‌کند. هر درخواستی که شناسه‌اش با این یکی نخواند، از دستگاهی است که
   جایش را به یکی دیگر داده. کلید از روی slug ساخته می‌شود نه از
   panel.keys، چون آن از پیکربندیِ ذخیره‌شدهٔ هر کارتابل می‌آید و
   کارتابل‌های موجود چنین کلیدی ندارند.

   دو تب روی یک مرورگر یک کوکی دارند، پس یک شناسه — و هر دو کار
   می‌کنند. چیزی که کنار گذاشته می‌شود «دستگاهِ دیگر» است، نه «تبِ
   دیگر». */
const sidKey = panel => 'sid:' + panel.id;

/* ---------- رمزِ دومِ فقط‌خواندنی ----------
   تا امروز یک کارتابل یک رمز داشت و بس. یعنی برای نشان دادنِ جدولِ
   دارایی‌ها به یک همکار، یا باید رمزِ خودت را می‌دادی — که یعنی
   اجازهٔ پاک کردنِ همه‌چیز — یا هیچ.

   این رمزِ دوم فقط می‌خوانَد. سه قید دارد و هر سه عمدی‌اند:

   یک) در جدولِ settings زیرِ نامِ خودِ کارتابل می‌نشیند، نه در
   cfg.keys. سه کارتابلِ داخلِ کد کلیدهای ثابتی دارند که عوض‌کردنشان
   یعنی جابه‌جا کردنِ دادهٔ زنده؛ این یکی به آن‌ها دست نمی‌زند.

   دو) نشستش «تک‌نشست» نیست. کارتابل عمداً یک نشستِ زنده بیشتر ندارد
   (solo) تا اگر رمزت جایی رفت، بفهمی. ولی اگر خواننده هم همان صف را
   می‌گرفت، هر بار که او باز می‌کرد صاحبِ کارتابل بیرون می‌افتاد —
   یعنی همین امکان، کارتابل را غیرقابل‌استفاده می‌کرد.

   سه) نسلِ جداگانه دارد. برداشتنِ رمزِ خواندن باید همهٔ نشست‌های
   خواننده‌ها را ببندد، بی‌آنکه خودِ صاحبِ کارتابل بیرون بیفتد. */
/* ---------- تأیید دو مرحله‌ای ----------
   رمز که درست بود، یک کدِ شش‌رقمی به همان گفتگویی می‌رود که کاربر
   خودش با ربات جفت کرده (dchat:<slug>، همان که خلاصهٔ صبحگاهی از آن
   می‌رود). تا کد وارد نشود، نشستی ساخته نمی‌شود.

   سه تصمیم که عمدی‌اند:

   • روشن‌کردنش فقط وقتی ممکن است که یک پیامِ آزمایشی *واقعاً* رسیده
     باشد. همان قاعدهٔ «فراموشی رمز» چند خط پایین‌تر: اول پیام، بعد
     تغییر. وگرنه کسی که ربات را درست وصل نکرده، در را روی خودش قفل
     می‌کرد — و بله و تلگرام تضمینی نیستند.

   • اگر روزی ۲FA روشن باشد ولی هیچ گفتگویی جفت نمانده باشد، خودش
     خاموش می‌شود و ورود عادی انجام می‌شود. این سوراخ نیست: جدا کردنِ
     گفتگو فقط از داخلِ کارتابل ممکن است، یعنی کسی که فقط رمز را دارد
     نمی‌تواند آن را بردارد. ولی اگر این نبود، یک پاک‌شدنِ تصادفی یعنی
     قفلِ همیشگی.

   • کد فقط از **بله** می‌رود، نه تلگرام. تلگرام در ایران قطع و وصل
     می‌شود و خلاصهٔ صبحگاهی که دیر برسد چیزی را خراب نمی‌کند، ولی کدِ
     ورودی که نرسد یعنی پشتِ در ماندن. پس تلگرام برای خلاصه می‌ماند و
     درِ ورود به کانالِ پایدارتر بسته می‌شود.

   • رمزِ فقط‌خواندنی کد نمی‌خواهد. آن رمز برای همکاری است که قرار است
     فقط ببیند، و تلگرامِ صاحبِ کارتابل دستش نیست؛ اگر کد می‌خواست،
     هر بار باید صاحبِ کارتابل گوشی‌اش را درمی‌آورد و عملاً آن امکان
     بی‌استفاده می‌شد. همان استدلالِ صفِ تک‌نشست. */
const tfaKey = panel => 'tfa:' + panel.slug;
const txKey = id => 'tfatx:' + id;
const TFA_CHAN = 'bale';         /* کدِ ورود فقط از بله */
const TFA_TTL = 5 * 60 * 1000;   /* کد پنج دقیقه زنده است */
const TFA_TRIES = 5;             /* شش رقم با پنج تلاش، یعنی حدس بی‌معنی است */

const sixDigits = () => {
  const a = new Uint32Array(1);
  crypto.getRandomValues(a);
  return String(a[0] % 1000000).padStart(6, '0');
};

/* کد خودش در جدول نمی‌نشیند. شش رقم را با PBKDF2 درهم کردن بی‌معنی
   است (فضای حدس کوچک است و مکث هم چیزی را نجات نمی‌دهد)، ولی نشستنِ
   کدِ برهنه در settings هم لازم نیست: اگر کسی روزی به آن جدول برسد،
   کدِ آمادهٔ ورود پیدا نکند. نمکش شناسهٔ همان تراکنش است. */
async function tfaHash(id, code) {
  const buf = new TextEncoder().encode(id + ':' + code);
  const d = await crypto.subtle.digest('SHA-256', buf);
  return [...new Uint8Array(d)].map(b => b.toString(16).padStart(2, '0')).join('');
}

/* گفتگوهایی که خودِ کاربر جفت کرده. digest-link.js همین کلید را
   می‌نویسد؛ این فایل آن را وارد نمی‌کند تا حلقهٔ ایمپورت نسازد. */
async function pairedChats(env, slug) {
  const list = await getSetting(env, 'dchat:' + slug, []);
  return Array.isArray(list) ? list.filter(x => x && x.chat) : [];
}

/* پیام به همان گفتگوها. خروجی نامِ جاهایی است که رسید، تا صفحه
   بتواند بگوید «به بله رفت» و حدس نزند. */
async function pairedMessage(env, slug, text, only = '') {
  let chats = await pairedChats(env, slug);
  if (only) chats = chats.filter(c => (c.kind === 'bale' ? 'bale' : 'telegram') === only);
  if (!chats.length)
    return { ok: false, to: [], error: only === 'bale'
      ? 'بله به این کارتابل وصل نیست.' : 'هیچ گفتگویی به ربات وصل نیست.' };
  const bots = await siteBots(env);
  const to = [];
  let last = '';
  for (const c of chats) {
    const kind = c.kind === 'bale' ? 'bale' : 'telegram';
    const bot = bots.find(b => b.kind === kind);
    if (!bot) { last = 'رباتِ ' + (kind === 'bale' ? 'بله' : 'تلگرام') + ' تنظیم نشده.'; continue; }
    try {
      const r = await fetch(`${BOT_API[kind](bot.token)}/sendMessage`, {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ chat_id: String(c.chat), text,
                               disable_web_page_preview: true })
      });
      const d = await r.json().catch(() => ({}));
      if (d && d.ok) to.push(bot.label || kind);
      else last = (d && d.description) || ('HTTP ' + r.status);
    } catch (e) { last = (e && e.message) || 'خطای ناشناخته'; }
  }
  return to.length ? { ok: true, to, error: '' }
                   : { ok: false, to: [], error: last || 'به ربات نرسید.' };
}

const roPassKey = panel => 'ropass:' + panel.slug;
const roGenKey = panel => 'rogen:' + panel.slug;

/* پنلِ ادمین صریحاً بیرونِ این قفل است (solo:false). خواسته «هر
   کارتابل یک جا» بود، نه پنلِ مدیریت — و کسی که کارتابل‌ها را می‌سازد
   باید بتواند هم‌زمان از گوشی نگاهی بیندازد. */
const solo = panel => panel.solo !== false;

/* برچسبِ کوتاهِ دستگاه، فقط برای اینکه آن طرف بفهمد از کجا باز شده.
   نه ذخیرهٔ User-Agent خام، نه چیزی که بشود با آن کسی را ردیابی کرد. */
export function deviceLabel(req) {
  const ua = String(req.headers.get('User-Agent') || '');
  const os = /iPhone|iPad/i.test(ua) ? 'آیفون'
           : /Android/i.test(ua) ? 'اندروید'
           : /Macintosh|Mac OS/i.test(ua) ? 'مک'
           : /Windows/i.test(ua) ? 'ویندوز'
           : /Linux/i.test(ua) ? 'لینوکس' : '';
  const br = /Edg\//i.test(ua) ? 'Edge'
           : /OPR\/|Opera/i.test(ua) ? 'Opera'
           : /Firefox/i.test(ua) ? 'Firefox'
           : /Chrome/i.test(ua) ? 'Chrome'
           : /Safari/i.test(ua) ? 'Safari' : '';
  return [br, os].filter(Boolean).join(' روی ') || 'یک دستگاه';
}

export async function makeSession(env, panel, days = 30, req = null, ro = false) {
  /* شمارهٔ نسل رمز داخل توکن است: با هر بار عوض شدن رمز بالا می‌رود و
     همهٔ نشست‌های قبلی — روی هر دستگاهی — از کار می‌افتند. */
  const gen = ro ? await getSetting(env, roGenKey(panel), 1)
                 : await getSetting(env, panel.keys.gen, 1);
  let sid = '';
  /* خواننده صفِ تک‌نشست را نمی‌گیرد: وگرنه هر بار که او کارتابل را
     باز می‌کرد، صاحبش بیرون می‌افتاد. */
  if (solo(panel) && !ro) {
    sid = b64(crypto.getRandomValues(new Uint8Array(12)))
      .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
    await setSetting(env, sidKey(panel), {
      sid, at: Date.now(), dev: req ? deviceLabel(req) : ''
    });
  }
  const body = b64(enc.encode(JSON.stringify({ k: panel.id, gen, sid,
    ...(ro ? { ro: 1 } : {}), exp: Date.now() + days * 864e5 })))
    .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
  return body + '.' + await hmac(env, body);
}

/* نشستی که جایش را به دستگاهِ دیگری داده. از null جداست تا پیامِ
   کاربر فرق کند: «وارد نشده‌اید» چیزِ دیگری است. */
export const TAKEN = Object.freeze({ taken: true });

export async function readSession(env, panel, req) {
  const raw = (req.headers.get('Cookie') || '').split(';')
    .map(c => c.trim()).find(c => c.startsWith(panel.cookie + '='));
  if (!raw) return null;
  const token = raw.slice(panel.cookie.length + 1);
  if (!token.includes('.')) return null;
  const [body, sig] = token.split('.');
  if (!constantEqual(sig, await hmac(env, body))) return null;
  try {
    const pad = body.replace(/-/g, '+').replace(/_/g, '/');
    const p = JSON.parse(new TextDecoder().decode(
      Uint8Array.from(atob(pad + '==='.slice((pad.length + 3) % 4)), c => c.charCodeAt(0))));
    if (!(p.exp > Date.now())) return null;
    /* نشستِ خواننده نسلِ خودش را دارد: برداشتنِ رمزِ خواندن نباید
       صاحبِ کارتابل را بیرون بیندازد، و عوض‌کردنِ رمزِ اصلی هم نباید
       بی‌سر‌و‌صدا دستِ خواننده را باز بگذارد — پس هر کدام جدا. */
    if (p.ro) {
      if (p.gen !== await getSetting(env, roGenKey(panel), 1)) return null;
      /* رمزِ خواندن که برداشته شد، دیگر نشستی هم نیست */
      if (!(await getSetting(env, roPassKey(panel), ''))) return null;
    } else if (p.gen !== await getSetting(env, panel.keys.gen, 1)) return null;
    /* کوکیِ یک کارتابل نباید درِ آن یکی را باز کند */
    if (p.k !== panel.id) return null;
    /* نشستِ زنده یکی است. تا پیش از اولین ورودِ بعد از این تغییر چیزی
       ثبت نشده، و آن وقت هیچ‌کس بی‌دلیل بیرون انداخته نمی‌شود. */
    if (solo(panel) && !p.ro) {
      const live = await getSetting(env, sidKey(panel), null);
      if (live && live.sid && p.sid !== live.sid) return TAKEN;
    }
    return p;
  } catch (e) { return null; }
}

export const cookieHeader = (panel, value, days) =>
  `${panel.cookie}=${value}; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=${days * 86400}`;

/* ---------- داده ----------
   دو تکه نگه داشته می‌شود، دقیقاً همان دو تکه‌ای که خودِ کارتابل دارد:
   «state» (وظایف، برنامهٔ روزانه، ماه‌ها، بخش شخصیِ رمزشده) و «db»
   (سرورها، شرکت‌ها، MVPN، لاگ بکاپ روزانه، فهرست ریموت).

   هر تکه به شکل یک JSON در یک ردیف می‌نشیند، نه جدولِ ستون‌بندی‌شده. دلیلش
   این است که ساختار کارتابل مدام تغییر می‌کند و هر تغییر یک migration
   می‌خواست؛ این‌طوری داده همان چیزی می‌ماند که صفحه می‌فهمد. */

const REV_CONFLICT = 409;

/* مسیرهای غیرِ GET که برای خواننده هم باز می‌مانند. هیچ‌کدام چیزی از
   کارتابل را عوض نمی‌کنند:
     • logout — بستنِ درِ خودش
     • ai — فقط می‌خوانَد و جواب می‌دهد
     • ping/portcheck/telnet — ابزارِ شبکه‌اند و به دادهٔ کارتابل
       دست نمی‌زنند
     • squeeze — فشرده‌سازِ متن، بی‌ردِ پا */
const RO_POST_OK = new Set(['/logout', '/ai', '/ping', '/portcheck',
                            '/telnet', '/telnet/live', '/squeeze']);

export async function loadKartabl(env, panel) {
  const rows = await all(env, 'SELECT k, v, rev, updated FROM kartabl WHERE k IN (?,?)',
    panel.keys.state, panel.keys.db);
  const out = { state: null, db: null, rev: 0, updated: 0, broken: null, rows: rows.length };
  for (const r of rows) {
    const which = r.k === panel.keys.state ? 'state' : 'db';
    /* اگر ردیف هست ولی خوانده نمی‌شود، «خالی» گزارش نمی‌کنیم. این دقیقاً
       همان تله است: صفحه خیال می‌کند سرور چیزی ندارد، نسخهٔ قدیمیِ خودش
       را نگه می‌دارد و با اولین ویرایش رویش می‌نویسد. */
    try { out[which] = JSON.parse(r.v); }
    catch (e) { out[which] = null; out.broken = (out.broken || []).concat(which); }
    out.rev = Math.max(out.rev, r.rev || 0);
    out.updated = Math.max(out.updated, r.updated || 0);
  }
  return out;
}

/* ---------- محافظِ نوشتنِ ویرانگر ----------
   سرور نباید به کلاینت اعتماد کند. یک بار یک مرورگر نسخهٔ کهنهٔ خودش را
   روی کارِ یک روز نوشت و چون سرور فقط «هرچه فرستادی می‌نویسم» بود، هیچ‌جا
   جلویش را نگرفت.

   حالا پیش از نوشتن، اندازهٔ محتوا سنجیده می‌شود: شمارِ ماه‌ها و شمارِ
   خانه‌های پُرِ جدول‌ها. اگر نوشتنِ تازه بخش بزرگی از محتوا را ببرد، رد
   می‌شود و صفحه باید صریح بپرسد. حذف‌های واقعی هم ممکن‌اند، پس رد کردن
   نهایی نیست — فقط بی‌صدا نیست. */
const LOSS_LIMIT = 0.4;     /* بیش از چهل درصدِ محتوا؟ بپرس */

/* چند سطر ناپدید شود تا بپرسیم.

   این عدد عمداً درصد نیست. چهار بار داده رفت و هر چهار بار من یک
   درصدِ تازه گذاشتم و بارِ بعد از کنارِ همان رد شد. آخرین‌بار ماهی که
   ۵۰۷ خانه داشت به ۲۰۷ رسید — ۴۱٪ ماند و آستانهٔ ۲۵٪ ساکت ماند. درصد
   همیشه یک شکاف دارد، چون معنایش به اندازهٔ ماه بستگی دارد.

   شمارِ سطر این وابستگی را ندارد. کاربر سطرها را یکی‌یکی پاک می‌کند،
   پس رفتنِ شش سطرِ دارای محتوا در یک ذخیره نه در ماهی با ده سطر کارِ
   عادی است نه در ماهی با پانصد سطر. و ویرایشِ سلول این عدد را تکان
   نمی‌دهد، پس هشدارِ الکی هم نمی‌دهد. */
const ROW_LOSS = 5;

function countFilled(rows) {
  let n = 0;
  for (const row of Array.isArray(rows) ? rows : []) {
    if (!row || typeof row !== 'object') continue;
    for (const v of Object.values(row))
      if (v !== '' && v !== null && v !== undefined && v !== false && v !== 0) n++;
  }
  return n;
}

/* کلیدهایی که خودِ صفحه می‌گذارد، نه کاربر. سطرِ تازه‌ای که کاربر با
   دکمهٔ «+» می‌سازد شمارهٔ روز و تاریخِ امروز را از همان اول دارد، پس
   اگر این‌ها را محتوا حساب کنیم، ساختن و بعد پاک کردنِ شش سطرِ خالی
   هشدار می‌داد — و هشدارِ بی‌جا آدم را عادت می‌دهد که بی‌خواندن
   «بله» بزند. همان چیزی که این محافظ را بی‌فایده می‌کند. */
const ROW_META = new Set(['day', 'createdDate', 'id', 'rid', 'idx', 'order',
                          'important', 'reminderAt', 'reminderFired']);

/* سطرهایی که کاربر چیزی در آن‌ها نوشته. */
function countRows(rows) {
  let n = 0;
  for (const row of Array.isArray(rows) ? rows : []) {
    if (!row || typeof row !== 'object') continue;
    for (const [k, v] of Object.entries(row)) {
      if (ROW_META.has(k)) continue;
      if (v !== '' && v !== null && v !== undefined && v !== false && v !== 0) { n++; break; }
    }
  }
  return n;
}

function monthMap(st) {
  const s = st && typeof st === 'object' ? st : {};
  const months = Object.assign({}, s.monthsData || {});
  if (s.currentMonthKey) months[s.currentMonthKey] = { tasks: s.tasks, days: s.days };
  return months;
}

function stateStats(st) {
  const s = st && typeof st === 'object' ? st : {};
  const months = monthMap(s);
  const per = {}, rows = {};
  let filled = 0;
  for (const [k, m] of Object.entries(months)) {
    per[k] = countFilled(m && m.tasks) + countFilled(m && m.days);
    rows[k] = countRows(m && m.tasks) + countRows(m && m.days);
    filled += per[k];
  }
  filled += countFilled(s.remoteCheckDates ? [Object.assign({}, s.remoteCheckDates)] : []);
  return { months: Object.keys(months).length, filled, per, rows,
           vault: !!(s.personalVault && s.personalVault.cipher) };
}

const monthLabel = key => String(key || '').split('|').reverse().join(' ');

/* نامِ خواندنیِ هر بخشِ دیتابیس، برای پیامِ هشدار */
const DB_SECTIONS = [
  ['vm', 'سرورها'], ['lines', 'خطوط MVPN'], ['roster', 'چک‌لیست ریموت'],
  ['parties', 'طرف‌حساب‌ها'], ['invoices', 'فاکتورها'], ['payables', 'بدهی‌ها'],
  ['payableNotes', 'اسناد پرداختنی'], ['receivableNotes', 'اسناد دریافتنی'],
  ['expenses', 'هزینه‌ها'], ['bank', 'حساب‌های بانکی'], ['budget', 'بودجه']
];

function dbStats(d) {
  const c = d && typeof d === 'object' ? d : {};
  const per = {}, rows = {};
  let filled = 0;
  for (const [k] of DB_SECTIONS) {
    per[k] = countFilled(c[k]); rows[k] = countRows(c[k]); filled += per[k];
  }
  per.companies = 0; rows.companies = 0;
  for (const v of Object.values(c.companies || {})) {
    per.companies += countFilled(v); rows.companies += countRows(v);
  }
  per.dailyLog = 0; rows.dailyLog = 0;
  for (const v of Object.values(c.dailyLog || {})) {
    per.dailyLog += countFilled(v); rows.dailyLog += countRows(v);
  }
  filled += per.companies + per.dailyLog;
  return { filled, per, rows, groups: Object.keys(c.companies || {}).length };
}

const DB_LABEL = Object.assign(
  { companies: 'شرکت‌ها', dailyLog: 'بکاپ روزانه' },
  Object.fromEntries(DB_SECTIONS));

/* برمی‌گرداند: پیام، اگر این نوشتن ویرانگر باشد */
function lossReason(before, after, kind) {
  const b = kind === 'state' ? stateStats(before) : dbStats(before);
  const a = kind === 'state' ? stateStats(after)  : dbStats(after);
  if (kind === 'state') {
    if (b.months && a.months < b.months)
      return `${b.months - a.months} ماه از کارتابل کم می‌شود`;
    if (b.vault && !a.vault)
      return 'بخش «دیتای شخصی» پاک می‌شود';
    /* تغییرِ نامِ ماه از این‌جا شبیهِ پاک شدن دیده می‌شود: کلیدِ قدیمی
       می‌رود و کلیدی تازه با همان محتوا می‌آید — چون کلید خودش از نام و
       سالِ ماه ساخته شده. پس اول کلیدهای رفته را با کلیدهای تازه‌آمده
       جفت می‌کنیم؛ هر جفتی که محتوایش تقریباً یکی باشد، تغییرِ نام است
       نه از دست رفتن.
       جفت‌کردن با نزدیک‌ترین پرشدگی انجام می‌شود، نه با اولین کلید:
       اگر دو ماه هم‌زمان جابه‌جا شده باشند، نباید اشتباهی جفت شوند. */
    const gone = Object.keys(b.per || {}).filter(k => !((a.per || {})[k] > 0));
    const born = Object.keys(a.per || {}).filter(k => !((b.per || {})[k] > 0));
    const taken = new Set();
    const renamed = new Set();
    for (const g of gone) {
      const bf = b.per[g];
      let best = null, bestGap = Infinity;
      for (const n of born) {
        if (taken.has(n)) continue;
        const gap = Math.abs(a.per[n] - bf);
        if (gap < bestGap) { bestGap = gap; best = n; }
      }
      /* «تقریباً یکی» یعنی محتوا سرِ جایش است. اگر کسی هم‌زمان با عوض
         کردنِ نام، نصفِ ماه را هم پاک کند، همان هشدار باید بیاید. */
      if (best && a.per[best] >= bf * 0.75) { taken.add(best); renamed.add(g); }
    }

    /* مهم‌ترین حالت و همانی که یک بار اتفاق افتاد: ماه‌ها سرِ جایشان
       می‌مانند ولی محتوای یکی‌شان خالی می‌شود. جمعِ کل آن‌قدر نمی‌افتد که
       آستانهٔ کلی را رد کند، پس هر ماه را جدا می‌سنجیم. */
    for (const [key, bf] of Object.entries(b.per || {})) {
      if (renamed.has(key)) continue;
      const af = (a.per || {})[key] || 0;
      /* شمارِ سطر اول سنجیده می‌شود، چون این همانی است که درصد از
         کنارش رد شد: ماهِ شهریورِ کارتابلِ سیامک ۵۰ سطر از دست داد و
         هنوز ۴۱٪ خانه‌هایش مانده بود. */
      const br = (b.rows || {})[key] || 0, ar = (a.rows || {})[key] || 0;
      if (br - ar > ROW_LOSS)
        return `${br - ar} سطر از ماه «${monthLabel(key)}» ناپدید می‌شود (${br} سطر به ${ar} می‌رسد)`;
      if (bf >= 10 && af < bf * 0.25)
        return `محتوای ماه «${monthLabel(key)}» تقریباً خالی می‌شود (${bf} خانه به ${af} می‌رسد)`;
    }
  }
  /* همان درسی که برای ماه‌ها گرفته شد، این‌جا گرفته نشده بود: یک بخشِ
     دیتابیس می‌توانست کامل خالی شود بی‌آنکه جمعِ کل آستانه را رد کند.
     خطوط MVPN دو بار همین‌طور بی‌صدا رفتند — بقیهٔ بخش‌ها سرِ جایشان
     بودند و افتِ کل زیرِ چهل درصد می‌ماند. پس هر بخش جدا سنجیده
     می‌شود، دقیقاً مثل ماه‌ها. */
  if (kind === 'db') {
    for (const [key, bf] of Object.entries(b.per || {})) {
      const af = (a.per || {})[key] || 0;
      const br = (b.rows || {})[key] || 0, ar = (a.rows || {})[key] || 0;
      if (br - ar > ROW_LOSS)
        return `${br - ar} سطر از بخش «${DB_LABEL[key] || key}» ناپدید می‌شود (${br} سطر به ${ar} می‌رسد)`;
      if (bf >= 10 && af < bf * 0.25)
        return `بخش «${DB_LABEL[key] || key}» تقریباً خالی می‌شود (${bf} خانه به ${af} می‌رسد)`;
    }
  }

  if (b.filled >= 20 && a.filled < b.filled * (1 - LOSS_LIMIT))
    return `${b.filled - a.filled} خانهٔ پرشده از ${b.filled} تا حذف می‌شود`;
  return null;
}

async function saveKartabl(env, panel, { state, db, baseRev, force }) {
  const current = await loadKartabl(env, panel);

  /* ردیفی که خوانده نمی‌شود یعنی یک جای کار خراب است. تا وقتی آدم خبردار
     نشده، اجازهٔ نوشتن رویش را نمی‌دهیم. */
  if (current.broken && !force)
    return { broken: current.broken, rev: current.rev, updated: current.updated };
  /* اگر از دستگاه دیگری چیزی ذخیره شده که این مرورگر ندیده، بی‌صدا
     رویش نمی‌نویسیم — صفحه خبردار می‌شود و تازه‌اش را می‌گیرد. */
  if (baseRev != null && current.rev && Number(baseRev) !== current.rev)
    return { conflict: true, rev: current.rev, updated: current.updated };

  if (!force) {
    for (const [kind, before, after] of [['state', current.state, state], ['db', current.db, db]]) {
      if (after === undefined || before == null) continue;
      const why = lossReason(before, after, kind);
      if (why) return { loss: why, kind, rev: current.rev, updated: current.updated };
    }
  }

  const rev = current.rev + 1;
  const now = Date.now();
  const stmts = [];
  /* حجمِ داده: کلِ کارتابل یک بلابِ JSON است و هر ذخیره همه‌اش را بالا
     می‌فرستد. الان کوچک است، ولی با چند سال بایگانی و یادداشت بزرگ
     می‌شود و روزی می‌رسد که هر تایپ یک مِگ رفت‌وآمد است. جلویش گرفته
     نمی‌شود — جلوی ذخیرهٔ کاربر ایستادن یعنی از دست رفتنِ کار — ولی
     عدد برمی‌گردد تا هم صفحه بتواند بگوید و هم پنلِ ادمین ببیند. */
  let bytes = 0;
  for (const [k, v] of [[panel.keys.state, state], [panel.keys.db, db]]) {
    if (v === undefined) continue;
    stmts.push(env.DB.prepare(
      `INSERT INTO kartabl(k,v,rev,updated) VALUES(?,?,?,?)
       ON CONFLICT(k) DO UPDATE SET v=excluded.v, rev=excluded.rev, updated=excluded.updated`
    ).bind(k, JSON.stringify(v ?? null), rev, now));
    if (k === panel.keys.state) bytes = JSON.stringify(v ?? null).length;
  }
  if (stmts.length) {
    /* عکسِ نسخهٔ قبلی را پیش از بازنویسی نگه می‌داریم — ولی جدا، نه در
       همان batch. اگر جدولِ تاریخچه نباشد یا نوشتنش بگیرد، نباید ذخیرهٔ
       خودِ کاربر را بشکند: مکانیزمِ پشتیبان هیچ‌وقت نباید مسیرِ اصلی را
       زمین بزند. نبودنِ یک عکس بد است، از کار افتادنِ ذخیره فاجعه. */
    try {
      /* وقتی کاربر هشدارِ از دست رفتن را دیده و باز گفته «بنویس»،
         فاصلهٔ ده‌دقیقه‌ای کنار می‌رود. دقیقاً همان ذخیره‌ای که ممکن
         است بعداً پشیمانی بیاورد، نباید همانی باشد که عکسش گرفته
         نشد. */
      const h = await histStatements(env, panel, current, now, force);
      if (h.length) await env.DB.batch(h);
    } catch (e) { console.log('kartabl-hist', e.message); }
    await env.DB.batch(stmts);
  }
  if (bytes) {
    /* برای پنلِ ادمین. نوشتنش نباید ذخیره را زمین بزند. */
    try { await setSetting(env, 'size:' + panel.slug, { at: now, bytes: bytes }); } catch (e) { }
  }
  return { rev, updated: now, bytes: bytes || undefined };
}

/* ---------- تاریخچه ----------
   یک بار دادهٔ یک کارتابل روی سرور بازنویسی شد و تنها راهِ برگرداندنش
   پشتیبانِ شبانه بود که تا ۲۴ ساعت عقب است. حالا پیش از هر بازنویسی،
   نسخهٔ قبلی این‌جا می‌ماند.

   هر ذخیره عکس نمی‌گیرد: تایپ کردن در جدول هر چند ثانیه یک ذخیره
   می‌سازد و جدول را پر می‌کرد. پس فاصلهٔ حداقلی می‌گذاریم و در عوض
   عمقِ تاریخچه را بیشتر نگه می‌داریم. */
/* از این حجم به بعد، صفحه به کاربر می‌گوید. چهار مگابایت جایی است که
   هر ذخیره روی اینترنتِ موبایل محسوس می‌شود. */
export const STATE_WARN = 4 * 1024 * 1024;

const HIST_GAP  = 10 * 60 * 1000;   /* دست‌کم ده دقیقه بین دو عکس */
const HIST_KEEP = 120;              /* آخرین صد و بیست عکسِ هر کلید */

async function histStatements(env, panel, current, now, always) {
  const out = [];
  for (const [k, v] of [[panel.keys.state, current.state], [panel.keys.db, current.db]]) {
    if (v == null) continue;            /* چیزی نبوده که عکسش را بگیریم */
    if (!always) {
      const last = await one(env, 'SELECT at FROM kartabl_hist WHERE k=? ORDER BY at DESC LIMIT 1', k);
      if (last && now - last.at < HIST_GAP) continue;
    }
    out.push(env.DB.prepare('INSERT INTO kartabl_hist(k,v,rev,at) VALUES(?,?,?,?)')
      .bind(k, JSON.stringify(v), current.rev, now));
    out.push(env.DB.prepare(
      `DELETE FROM kartabl_hist WHERE k=? AND id NOT IN
         (SELECT id FROM kartabl_hist WHERE k=? ORDER BY at DESC LIMIT ?)`
    ).bind(k, k, HIST_KEEP));
  }
  return out;
}

/* فهرستِ عکس‌ها و برگرداندنِ یکی از آن‌ها */
export async function listKartablHistory(env, panel) {
  try {
    return await historyRows(env, panel);
  } catch (e) { return []; }      /* جدول نبود؟ فهرست خالی، نه خطا */
}

async function historyRows(env, panel) {
  /* خودِ محتوا هم خوانده می‌شود تا بشود گفت داخلِ هر عکس چه بوده.
     بدونِ این، آدم فقط یک فهرستِ تاریخ می‌بیند و باید حدس بزند کدام
     نسخه همانی است که دنبالش می‌گردد — و برای برگرداندنِ داده، حدس
     زدن بدترین کار است. چهل تا بس است؛ ده دقیقه فاصلهٔ هر عکس یعنی
     این چند روز را پوشش می‌دهد. */
  const rows = await all(env,
    `SELECT id, k, rev, at, length(v) AS size, v FROM kartabl_hist
     WHERE k IN (?,?) ORDER BY at DESC LIMIT 40`, panel.keys.state, panel.keys.db);
  return rows.map(r => {
    const which = r.k === panel.keys.state ? 'state' : 'db';
    let sum = null;
    try {
      const v = JSON.parse(r.v);
      sum = which === 'state'
        ? (() => { const st = stateStats(v);
                   return { ماه: st.months, خانه: st.filled,
                            ...(st.vault ? { 'دیتای شخصی': 1 } : {}) }; })()
        : (() => { const d = dbStats(v), o = {};
                   for (const [k, label] of Object.entries(DB_LABEL))
                     if (d.per[k]) o[label] = d.per[k];
                   return o; })();
    } catch (e) { /* عکسِ ناخوانا: بی‌خلاصه، ولی در فهرست می‌ماند */ }
    /* نامِ ماه‌های داخلِ عکس: برای برگرداندنِ یک ماه، صفحه باید بداند
       در هر نسخه چه ماه‌هایی هست. */
    let months = null;
    if (which === 'state') {
      try {
        const v = JSON.parse(r.v);
        const md = (v && v.monthsData) || {};
        months = Object.keys(md).sort().reverse().slice(0, 24);
      } catch (e) { months = null; }
    }
    return { id: r.id, which, rev: r.rev, at: r.at, size: r.size, sum, months };
  });
}

/* ---------- مقایسهٔ دو عکسِ پیاپی ----------
   عکس‌ها *پیش از* هر نوشتن گرفته می‌شوند، پس عکسِ شمارهٔ n حالِ
   کارتابل را پیش از نوشتنِ n نگه داشته. برای اینکه بگوییم «این
   نوشتن چه کرد»، عکس را با چیزی که *بعدش* آمده می‌سنجیم: عکسِ
   تازه‌تر، و اگر تازه‌ترین عکس باشد، با دادهٔ زندهٔ همین حالا. */
export async function kartablDiff(env, panel, id) {
  const keys = [panel.keys.state, panel.keys.db];

  if (!id) {
    /* از تازه‌ترین عکس تا حالا — پرکاربردترین حالت: «از دیروز تا
       الان چه عوض شد؟» */
    const live = await loadKartabl(env, panel);
    const out = { ok: true, from: 0, at: 0, to: 'حالا', groups: [], n: 0 };
    for (const [k, cur] of [[panel.keys.state, live.state], [panel.keys.db, live.db]]) {
      const row = await one(env,
        'SELECT id, at, v FROM kartabl_hist WHERE k=? ORDER BY at DESC LIMIT 1', k);
      if (!row) continue;
      let old = null;
      try { old = JSON.parse(row.v); } catch (e) { continue; }
      const d = diffBlobs(old, cur);
      if (d.n) { out.groups = out.groups.concat(d.groups); out.n += d.n; }
      if (!out.at || row.at > out.at) { out.at = row.at; out.from = row.id; }
    }
    out.groups.sort((x, y) => y.n - x.n);
    return out;
  }

  const row = await one(env, 'SELECT id, k, at, v FROM kartabl_hist WHERE id=?', id);
  if (!row) return { ok: false, error: 'این نسخه پیدا نشد.' };
  if (!keys.includes(row.k)) return { ok: false, error: 'این نسخه مالِ این کارتابل نیست.' };

  const next = await one(env,
    'SELECT id, at, v FROM kartabl_hist WHERE k=? AND at>? ORDER BY at ASC LIMIT 1',
    row.k, row.at);
  let before = null, after = null;
  try { before = JSON.parse(row.v); } catch (e) { return { ok: false, error: 'این نسخه خوانا نیست.' }; }
  if (next) {
    try { after = JSON.parse(next.v); } catch (e) { return { ok: false, error: 'نسخهٔ بعدی خوانا نیست.' }; }
  } else {
    /* تازه‌ترین عکسِ همین کلید: طرفِ دیگرِ مقایسه دادهٔ زنده است. */
    const live = await loadKartabl(env, panel);
    after = row.k === panel.keys.state ? live.state : live.db;
  }
  const d = diffBlobs(before, after);
  return { ok: true, from: row.id, at: row.at, which: row.k === panel.keys.state ? 'state' : 'db',
           to: next ? next.id : 0, toAt: next ? next.at : 0,
           groups: d.groups, n: d.n };
}

export async function restoreKartablSnapshot(env, panel, id, month) {
  const row = await one(env, 'SELECT k, v FROM kartabl_hist WHERE id=?', id);
  if (!row) return { ok: false, error: 'این نسخه پیدا نشد.' };
  if (row.k !== panel.keys.state && row.k !== panel.keys.db)
    return { ok: false, error: 'این نسخه مالِ این کارتابل نیست.' };
  let value;
  try { value = JSON.parse(row.v); } catch (e) { return { ok: false, error: 'این نسخه خوانا نیست.' }; }
  /* بدون baseRev می‌نویسیم — خودِ همین نوشتن هم از نسخهٔ فعلی عکس می‌گیرد،
     پس اگر اشتباهی برگرداندید، برگشتنش هم ممکن است.

     و با force: برگرداندنِ نسخهٔ قدیمی تقریباً همیشه یعنی کم شدنِ
     محتوا، و محافظِ نوشتن درست همان را می‌گیرد. تا امروز این‌جا force
     نبود، و نتیجه‌اش از رد شدن بدتر بود: saveKartabl چیزی نمی‌نوشت و
     {loss} برمی‌گرداند، ولی این تابع بی‌آنکه نگاهش کند {ok:true}
     می‌داد. صفحه می‌گفت «✓ برگشت»، خودش را دوباره باز می‌کرد، و همان
     دادهٔ قبلی سرِ جایش بود. یعنی دکمهٔ بازیابی بی‌صدا کار نمی‌کرد —
     دقیقاً همان‌جا که آدم بیش از هر وقت به آن نیاز دارد.

     force این‌جا بی‌احتیاطی نیست: کاربر خودش نسخه را از فهرست انتخاب
     کرده، و عکسِ وضعِ فعلی هم پیش از نوشتن گرفته می‌شود. */
  const which = row.k === panel.keys.state ? 'state' : 'db';

  /* ---------- برگرداندنِ یک ماه ----------
     تا امروز بازیابی یعنی «همه‌چیز». ولی آدم معمولاً یک ماه را خراب
     می‌کند، نه یک سال را — و برای برگرداندنِ آن یک ماه مجبور بود کلِ
     کارِ بعدش را هم قربانی کند. حالا اگر نامِ ماه بیاید، فقط همان ماه
     از نسخهٔ قدیمی برمی‌گردد و بقیهٔ کارتابل دست نمی‌خورد.

     ماهی که در نسخهٔ قدیمی نبوده، پاک نمی‌شود: برگرداندنِ یک ماه
     نباید ماهِ دیگری را ببرد. */
  if (month && which === 'state') {
    const cur = await loadKartabl(env, panel);
    const live = cur.state && typeof cur.state === 'object' ? cur.state : null;
    if (!live) return { ok: false, error: 'دادهٔ فعلی خوانا نیست.' };
    const oldMonths = (value && value.monthsData) || {};
    if (!oldMonths[month])
      return { ok: false, error: 'این ماه در آن نسخه نیست.' };
    const next = JSON.parse(JSON.stringify(live));
    if (!next.monthsData || typeof next.monthsData !== 'object') next.monthsData = {};
    next.monthsData[month] = JSON.parse(JSON.stringify(oldMonths[month]));
    /* اگر همان ماهِ باز است، نسخهٔ در دستِ کار هم باید همان شود —
       وگرنه صفحه با نسخهٔ قدیمیِ حافظه‌اش رویش می‌نویسد. */
    if (String(next.currentMonthKey || '') === month) {
      next.tasks = next.monthsData[month].tasks || [];
      next.days  = next.monthsData[month].days || [];
    }
    const rm = await saveKartabl(env, panel, { state: next, force: true });
    if (rm.loss)  return { ok: false, error: rm.loss };
    if (!rm.rev)  return { ok: false, error: 'نوشتن انجام نشد.' };
    return { ok: true, which, month, rev: rm.rev };
  }

  const r = await saveKartabl(env, panel, { [which]: value, force: true });
  if (r.broken)   return { ok: false, error: 'دادهٔ روی سرور خوانا نیست؛ تا روشن نشدنش نوشتنی انجام نمی‌شود.' };
  if (r.conflict) return { ok: false, error: 'همین حالا از جای دیگری ذخیره شد. دوباره امتحان کنید.' };
  if (r.loss)     return { ok: false, error: r.loss };
  if (!r.rev)     return { ok: false, error: 'نوشتن انجام نشد.' };
  return { ok: true, which, rev: r.rev };
}

/* ---------- پشتیبان کامل ----------
   همان سه فایلی که کارتابل روی سیستم می‌سازد: دادهٔ JSON، فایل اکسل، و
   خودِ صفحهٔ کارتابل. با همین سه تا، پشتیبان بدون هیچ سرور و اینترنتی
   باز می‌شود — فایل HTML را باز می‌کنی و JSON را «بازیابی» می‌زنی. */

function faDigits(n) {
  return String(n).replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
}

/* opts.sharedDir: در پشتیبانِ «همه با هم»، فایل‌های مشترک (فونت،
   کتابخانهٔ نمودار، آیکن) یک بار در ریشهٔ زیپ می‌نشینند و هر پوشه از
   کنارِ خودش با «../» به آن‌ها اشاره می‌کند. بدونش هر کارتابل نسخهٔ
   خودش را می‌برد و زیپ چند برابر می‌شد.
   opts.entriesOnly: فهرستِ فایل‌ها را بده، زیپ نساز — صدازننده خودش
   همه را با هم در یک زیپ می‌گذارد. */
export async function buildKartablBackup(env, req, panel, opts = {}) {
  const { state, db, updated } = await loadKartabl(env, panel);
  const st = state || {};
  const database = db || {};

  const stamp = new Date().toISOString().slice(0, 16).replace(/[:T]/g, '-');
  /* فایلِ پشتیبان تا امروز فقط «state» بود. ولی نیمِ کارتابل در «db»
     است: فهرستِ سرورها، تقویمِ بکاپ، شرکت‌ها، خطوطِ MVPN و فهرستِ
     بررسیِ ریموت. یعنی هرکس از این فایل بازیابی می‌کرد، آن نیم را
     خالی تحویل می‌گرفت — بی هیچ خطایی، چون فایل سالم بود و بازیابی
     هم «با موفقیت انجام شد» می‌گفت.
     (دادهٔ کامل در خودِ صفحهٔ HTMLِ داخلِ زیپ و در فایلِ اکسل هست، پس
     چیزی از دست نرفته؛ ولی فایلی که اسمش «پشتیبان» است باید کامل
     باشد، نه اینکه آدم بداند کدام یکی از سه تا را بردارد.)

     شکلِ تازه یک پوششِ ساده است. فایل‌های قدیمی — که خودشان همان
     stateِ لُخت‌اند — همچنان باز می‌شوند؛ بازیابی از روی وجودِ کلیدِ
     «state» تشخیص می‌دهد با کدام طرف است. */
  const stateJson = JSON.stringify({
    kartabl: 2, panel: panel.slug, stamp: Date.now(),
    state: st, db: database
  }, null, 1);
  const xlsx = await panel.workbook(st, database);

  /* خودِ صفحهٔ کارتابل هم داخل زیپ می‌رود تا پشتیبان کامل باشد.

     آدرس با اسلش گرفته می‌شود، نه /siamak/index.html: کلادفلر آدرس‌های
     ختم‌به‑.html را با ۳۰۷ به نسخهٔ بدون پسوند می‌فرستد و آن ۳۰۷ اینجا
     «ناموفق» حساب می‌شد — یک بار فایل HTML از پشتیبان جا ماند.

     آدرس‌های نسبیِ کتابخانه‌ها هم مطلق می‌شوند، وگرنه فایلِ بازشده روی
     سیستم نمودارها را بالا نمی‌آورد. */
  /* پشتیبان باید بدون هیچ اینترنتی کامل باز شود، پس کتابخانه‌ها و فونت
     هم داخلش می‌روند و صفحه به‌جای آدرس‌های مطلق، کنار خودش را نگاه
     می‌کند. بار اول که این را نگذاشتم، فایلِ آفلاین باز می‌شد ولی
     نمودارها روی «در حال بارگذاری» می‌ماندند. */
  /* فونت و کتابخانهٔ نمودار برای همهٔ کارتابل‌ها یکی است. پیش از این
     هر کارتابل همان دوازده فایل را دوباره از ASSETS می‌گرفت — با ده
     کارتابل یعنی صد و بیست درخواست به‌جای دوازده، و هر درخواست یک
     سهم از بودجهٔ ورکر. حالا buildAllBackup یک حافظه می‌دهد و هر فایل
     یک بار خوانده می‌شود. */
  const cache = opts.cache || null;
  const grab = async path => {
    if (cache && cache.has(path)) return cache.get(path);
    let out = null;
    /* «/_a/…» فایلی روی دیسک نیست: همان CSS و جاوااسکریپتی است که این
       ورکر از خودِ صفحه بیرون کشیده و در حافظه نگه داشته. ASSETS
       پیدایش نمی‌کند و null برمی‌گرداند — بی‌صدا. نتیجه‌اش این بود که
       فایلِ HTMLِ پشتیبان بی هیچ استایل و اسکریپتی باز می‌شد. */
    const lifted = path.match(/^\/_a\/([A-Za-z0-9._-]+\.(css|js))$/);
    if (lifted) {
      const body = (lifted[2] === 'css' ? CSS_BLOBS : JS_BLOBS).get(lifted[1]);
      out = body === undefined ? null : new TextEncoder().encode(body);
    } else {
      try {
        const r = await env.ASSETS.fetch(assetReq(req, path));
        out = r.ok ? new Uint8Array(await r.arrayBuffer()) : null;
      } catch (e) { out = null; }
    }
    if (cache) cache.set(path, out);
    return out;
  };

  const F = panel.folder;
  const SH = opts.sharedDir || '';

  /* صفحه را از همان کدی می‌گیریم که به مرورگر می‌دهد، نه با یک درخواستِ
     HTTP به آدرسِ خودمان. آن راه به مسیریابی و ریدایرکت وابسته بود و
     اگر یک روز عوض می‌شد، پشتیبان بی‌صدا بدونِ HTML می‌رفت. */
  /* پشتیبانِ بدونِ صفحه نصفه است. اگر صفحه ساخته نشد، دلیلش باید
     بیرون برود — پیش از این این‌جا بی‌صدا خالی می‌ماند و کاربر فقط
     می‌دید که «بعضی پوشه‌ها HTML ندارند». */
  let html = '', htmlErr = '';
  try {
    html = (await renderPanelPage(env, req, panel)) || '';
    if (!html) htmlErr = 'قالب یا یکی از پاره‌هایش خوانده نشد';
  } catch (e) { htmlErr = (e && e.message) || 'خطای ناشناخته'; }

  const extras = [];
  if (html) {
    /* دادهٔ کارتابل داخلِ خودِ صفحه می‌نشیند. تا حالا فایلِ پشتیبان خالی
       باز می‌شد و آدم باید می‌فهمید که باید «⬆ بازیابی» بزند و کدام
       فایل را بدهد — یعنی پشتیبانی که بدونِ راهنما باز نمی‌شد.
       «<» فرار داده می‌شود وگرنه یک </script> وسطِ داده صفحه را می‌بندد. */
    const seed = JSON.stringify({ stamp, state: st, db: database })
      .replace(/</g, '\\u003c');
    /* نسخهٔ داخل پشتیبان نباید سراغ سرور برود: نه ورود می‌خواهد و نه
       همگام‌سازی. بدون این پرچم، فایلِ بازشده روی سیستم منتظر جوابی
       می‌ماند که هیچ‌وقت نمی‌آید. */
    html = html.replace('<head>', () => '<head>\n<script>window.KARTABL_OFFLINE = true;\n' +
                        'window.KARTABL_SEED = ' + seed + ';<\/script>');

    /* ---------- صفحه را خودکفا کن ----------
       CSS و جاوااسکریپت برمی‌گردند داخلِ خودِ صفحه، همان‌جایی که پیش
       از «سبک‌سازی» بودند.

       چرا، با اینکه فایلِ کنارش هم کار می‌کرد: کسی که زیپ را باز
       می‌کند لازم نیست اول اکسترکتش کند. ویندوز اجازه می‌دهد فایلِ
       داخلِ زیپ را دوبار کلیک کنی و آن را تنها در یک پوشهٔ موقت باز
       می‌کند — بی هیچ‌کدام از فایل‌های کناری. آن‌وقت همان صفحهٔ
       بی‌استایل دوباره ظاهر می‌شود، این بار بی آنکه چیزی خراب باشد.
       پشتیبان نباید به این بستگی داشته باشد که آدم چطور بازش می‌کند.

       قلم و کتابخانهٔ نمودار همچنان فایلِ کنارند: درون‌خطی‌کردنشان
       (data:) حجم را چند برابر می‌کند و نبودنشان صفحه را ناخوانا
       نمی‌کند — قلم به Tahoma برمی‌گردد و نمودار نمی‌آید، ولی
       همه‌چیز خوانده می‌شود. اکسترکت که بشود، آن‌ها هم سرِ جایشان‌اند.

       اگر بلوکی پیدا نشد، ارجاعِ «/_a/…» سرِ جایش می‌ماند و پایین‌تر
       مثل هر فایلِ دیگری برداشته می‌شود — نرده، نه مسیرِ اصلی. */
    html = html.replace(/<link rel="stylesheet" href="\/_a\/([A-Za-z0-9._-]+\.css)">/g,
      (m, n) => { const b = CSS_BLOBS.get(n); return b === undefined ? m : '<style>\n' + b + '\n</style>'; });
    html = html.replace(/<script src="\/_a\/([A-Za-z0-9._-]+\.js)"[^>]*><\/script>/g,
      (m, n) => { const b = JS_BLOBS.get(n); return b === undefined ? m : '<script>\n' + b + '\n<\/script>'; });

    /* ---------- و بقیه‌اش هم داخلِ خودِ صفحه ----------
       مرحلهٔ قبل CSS و جاوااسکریپت را برگرداند داخل، ولی قلم و
       کتابخانهٔ نمودار را فایلِ کنار گذاشت. استدلالم این بود که
       «نبودنشان صفحه را ناخوانا نمی‌کند» — و در همان دقیقهٔ اول
       کسی پرسید «این چه قلمی است؟». درست هم بود: صفحه‌ای که با
       قلمِ پیش‌فرضِ ویندوز و سه نمودارِ «در حال بارگذاری» باز شود،
       همان حسِ خراب بودن را می‌دهد، چه فنی خراب باشد چه نباشد.

       پس هرچه صفحه لازم دارد می‌رود داخلش: قلم‌ها و تصویرها به شکلِ
       data:، و دو کتابخانه به شکلِ اسکریپتِ درون‌خطی. بعدش فایل به
       هیچ‌چیزِ کنارش بند نیست — از داخلِ زیپ، از دسکتاپ، از فلش،
       هر جا.

       «</script» در متنِ کتابخانه‌ها فرار داده می‌شود: داخلِ رشته‌های
       جاوااسکریپت چنین چیزی هست و بی فرار دادن، همان‌جا تگ بسته
       می‌شود و بقیهٔ فایل متنِ صفحه می‌شود. */
    const b64 = bytes => {
      let s = '';
      for (let i = 0; i < bytes.length; i += 0x8000)
        s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
      return btoa(s);
    };
    const MIME = { woff2: 'font/woff2', png: 'image/png', svg: 'image/svg+xml',
                   ico: 'image/x-icon', webp: 'image/webp', jpg: 'image/jpeg' };
    const inlined = new Map();
    const asData = async url => {
      if (inlined.has(url)) return inlined.get(url);
      const ext = (url.match(/\.([a-z0-9]+)$/i) || ['', ''])[1].toLowerCase();
      const bytes = MIME[ext] ? await grab(url) : null;
      const out = bytes ? 'data:' + MIME[ext] + ';base64,' + b64(bytes) : null;
      inlined.set(url, out);
      return out;
    };

    /* قلم و تصویر، هرجای صفحه که باشند */
    {
      const seen = new Set();
      for (const m of html.matchAll(/["'(](\/[A-Za-z0-9_./-]+\.(?:woff2|png|svg|ico|webp|jpg))["')]/g))
        seen.add(m[1]);
      for (const url of seen) {
        const d = await asData(url);
        if (d) html = html.split(url).join(d);
      }
    }

    /* نمودار و اکسل: هر دو «typeof X === undefined» را می‌سنجند و
       اگر از قبل تعریف شده باشد سراغِ شبکه نمی‌روند. */
    {
      let pre = '';
      for (const u of ['/v/chart.umd.min.js', '/v/xlsx.full.min.js']) {
        const bytes = await grab(u);
        if (!bytes) continue;
        pre += '<script>' + new TextDecoder().decode(bytes).split('</script').join('<\\/script') + '<\/script>\n';
      }
      /* تابع، نه رشته: در جایگزینِ رشته‌ای، «$&» و «$'» معنای ویژه
         دارند و جاوااسکریپتِ فشرده پر از «$» است. یک بار همین
         کتابخانهٔ اکسل را وسطِ کار قیچی کرد. */
      if (pre) html = html.replace('</head>', () => pre + '</head>');
    }

    /* فایل‌های همراه از خودِ صفحه درمی‌آیند، نه از یک فهرستِ دستی.
       فهرستِ دستی سایهٔ قالب بود و مثل هر سایه‌ای عقب می‌افتاد: یک بار
       با اسمِ ثابتِ «siamak» پشتیبانِ بقیه کتابخانه‌هایش را گم کرد، و
       لوگوی SLTech هم اصلاً در فهرست نبود و روی سیستم شکسته می‌ماند.
       حالا هر آدرسِ مطلقی که صفحه به آن تکیه دارد پیدا، برداشته و
       نسبی می‌شود — پس فایلِ تازه‌ای که فردا اضافه شود هم خودش می‌آید. */
    const wanted = new Map();          /* آدرسِ روی سرور → نامِ داخلِ زیپ */
    /* نقطه داخلِ نامِ فایل مجاز است: «icon-siamak.2.png» شمارهٔ نسخه را
       وسطِ نامش دارد و بدونِ این، همان لوگو از قلم می‌افتاد. */
    /* «/_a/k-it-….css» دو بخش دارد و در هیچ‌کدام از دو شاخهٔ قبلی
       نمی‌افتاد: نه زیرِ /v/ و /f/ است و نه یک نامِ تک‌بخشیِ ریشه. پس
       از ۳ آبان که CSS و JS از صفحه بیرون کشیده شدند، بی‌صدا از
       پشتیبان جا می‌ماند. */
    const ASSET = /(["'(])(\/_a\/[A-Za-z0-9_.-]+\.(?:css|js)|(?:\/[a-z0-9_-]{1,32})?\/(?:v|f)\/[A-Za-z0-9_.-]+|\/[A-Za-z0-9_.-]+\.(?:png|svg|ico|webp|js|css))(["')])/g;
    html = html.replace(ASSET, (m, open, url, close) => {
      /* نامِ کارتابل اگر جلوی /v/ یا /f/ چسبیده بود برداشته می‌شود:
         روی سرور هر دو به یک فایل می‌رسند، ولی کنارِ فایل فقط یکی. */
      const rel = url.replace(/^\/[a-z0-9_-]{1,32}(?=\/(?:v|f)\/)/, '').replace(/^\//, '');
      wanted.set('/' + rel, SH ? SH + '/' + rel : F + '/' + rel);
      /* «../_files/…» بعد از اکسترکت هم درست است، چون پوشهٔ مشترک
         کنارِ پوشهٔ همین کارتابل می‌نشیند. */
      return open + (SH ? '../' + SH + '/' + rel : rel) + close;
    });

    /* ---------- یک لایه عمیق‌تر ----------
       فایل‌های بیرون‌کشیده خودشان ارجاع دارند: CSS به پنج وزنِ فونت و
       لوگو، و JS به کتابخانهٔ نمودار و اکسل و چند اسکریپتِ کناری. آن
       ارجاع‌ها داخلِ همان فایل‌اند نه داخلِ HTML، پس بازنویسیِ بالا
       نمی‌بیندشان و فایلِ پشتیبان با CSSِ درست ولی بی‌فونت باز می‌شد.

       تا پیش از بیرون‌کشیدن، همهٔ این‌ها داخلِ خودِ صفحه بودند و همین
       الگو می‌گرفتشان. حالا یک بار هم روی خودِ فایل‌ها اجرا می‌شود.

       و پیشوندِ این دو یکی نیست، که یک بار گولم زد: نشانیِ داخلِ CSS
       نسبت به خودِ فایلِ CSS حل می‌شود (پس «../» یعنی پوشهٔ مشترک)،
       ولی نشانی‌ای که جاوااسکریپت در زمانِ اجرا می‌سازد نسبت به
       «سند» حل می‌شود — یعنی همان پیشوندی را می‌خواهد که خودِ HTML
       گرفت. با «../» کتابخانهٔ نمودار سر از کنارِ پوشهٔ کارتابل
       درمی‌آورد و پیدا نمی‌شد. */
    const rewritten = new Map();
    for (const [from, to] of [...wanted]) {
      if (!/^\/_a\//.test(from)) continue;
      const raw = await grab(from);
      if (!raw) continue;
      const css = from.endsWith('.css');
      rewritten.set(to, new TextDecoder().decode(raw).replace(ASSET, (m, open, url, close) => {
        const rel = url.replace(/^\/[a-z0-9_-]{1,32}(?=\/(?:v|f)\/)/, '').replace(/^\//, '');
        wanted.set('/' + rel, SH ? SH + '/' + rel : F + '/' + rel);
        const to2 = css ? '../' + rel : (SH ? '../' + SH + '/' + rel : rel);
        return open + to2 + close;
      }));
    }

    /* فروشگاه و کارتابل‌ها روی یک ورکرند ولی دو چیزِ جدا. هیچ فایلی از
       فروشگاه نباید داخلِ پشتیبانِ کارتابل برود. چون فهرست از خودِ
       صفحهٔ کارتابل درمی‌آید این عملاً ممکن نیست، ولی نرده‌اش گذاشته
       می‌شود تا اگر فردا قالب به چیزی از فروشگاه ارجاع داد، بی‌صدا
       همراهش نرود. */
    const SHOP_ONLY = /^\/(index\.html|admin\.js|og\.png|logo(-mark)?(-mono|-white)?\.svg)$/;
    for (const [from, to] of wanted) {
      if (SHOP_ONLY.test(from)) continue;
      /* هیچ اسکریپتِ بیرونی‌ای بار نمی‌شود: کتابخانه‌ها از قبل داخلِ
         صفحه‌اند و chat.js و sw.js و امثالشان در حالتِ آفلاین اصلاً
         صدا زده نمی‌شوند. نامشان فقط به‌عنوان رشته در کد مانده. */
      if (/\.js$/.test(from)) continue;
      /* نسخهٔ بازنویسی‌شده، نه خامِ روی سرور */
      if (rewritten.has(to)) { extras.push({ name: to, data: rewritten.get(to) }); continue; }
      const data = await grab(from);
      /* woff2 و png خودشان فشرده‌اند؛ دوباره فشردنشان فقط وقت می‌برد */
      if (data) extras.push({ name: to, data, store: /\.(woff2|png|webp|ico)$/.test(to) });
    }
  }

  const entries = [
    { name: F + '/' + panel.files.json, data: stateJson },
    { name: F + '/' + panel.files.xlsx, data: xlsx, store: true }  /* خودش زیپ است */
  ];
  if (html) { entries.push({ name: F + '/' + panel.files.html, data: html }); entries.push(...extras); }

  const counts = {
    months: Object.keys(st.monthsData || {}).length + (st.currentMonthKey ? 1 : 0),
    vault: !!(st.personalVault && st.personalVault.cipher),
    own: panel.counts(st, database)
  };
  if (opts.entriesOnly) return { entries, counts, html: !!html, htmlErr, updated };
  const zip = await makeZip(entries);
  return { zip, name: panel.zip(stamp), counts, html: !!html, htmlErr, updated };
}

/* ---------- فرستادن به ربات ----------
   ربات کارتابل از ربات فروشگاه جداست، پس توکن و شناسهٔ گفتگویش هم جداست.
   توکن در تنظیمات دیتابیس می‌نشیند، نه در مخزن گیت‌هاب — مخزن عمومی است. */

/* یکی برای هر سه کارتابل، مثل توکنِ ربات — یک کلید بس است */
const AI_KEY_SETTING = 'kartablAiKey';

/* آدرسِ پایهٔ ربات‌ها، در یک جا.
   روی کلادفلر همان آدرسِ خودشان است. روی سرورِ ایرانی، تلگرام بسته
   است و باید از یک رله رد شود؛ TG_BASE در تنظیمات همین را عوض می‌کند.
   پیش از این، آدرس چهار جای جدا نوشته شده بود و فقط یکی‌شان این
   تنظیم را می‌خواند — یعنی پشتیبان و «آزمایشِ ربات» مستقیم می‌رفتند و
   روی سرورِ ایران می‌شکستند. حالا همه از همین دو تابع می‌گذرند. */
export const tgBase   = () => globalThis.__TGBASE   || 'https://api.telegram.org';
export const baleBase = () => globalThis.__BALEBASE || 'https://tapi.bale.ai';

const TG = t => `${tgBase()}/bot${t}`;

export async function kartablBot(env) {
  return { token: await getSetting(env, 'kartablBotToken', ''),
           chat: await getSetting(env, 'kartablChatId', '') };
}

/* ---------- ربات‌های SLTech ----------
   پشتیبان و پیام‌ها به هر دو می‌روند: تلگرام و بله. تنظیماتشان از
   همان جایی می‌آید که پنل مدیر می‌نویسد.

   ربات قدیمیِ کارتابل هم اگر تنظیم باشد سرِ جایش می‌ماند، وگرنه با
   این تغییر پشتیبانِ کسی که هنوز تنظیمات تازه را پر نکرده قطع می‌شد. */
export const BOT_API = {
  telegram: t => `${tgBase()}/bot` + t,
  bale: t => `${baleBase()}/bot` + t
};

/* شناسهٔ گفتگو عددی است که تلگرام می‌فهمد، پس باید لاتین باشد. کادرش
   در پنل با data-ascii نشان شده، ولی اگر روزی مقداری با رقمِ فارسی
   ذخیره شده باشد، این‌جا هم برمی‌گردد — وگرنه ربات «chat not found»
   می‌دهد و پشتیبان بی‌صدا نمی‌رود. */
const chatId = v => latinNum(String(v == null ? '' : v)).replace(/\s+/g, '');

export async function siteBots(env) {
  const st = await getSetting(env, 'sltechSite', {}) || {};
  const out = [];
  /* نامِ فارسی همراهِ خودِ ربات می‌آید، نه جایی که پیام ساخته می‌شود:
     وقتی می‌خواهیم بگوییم «به کدام نرسید»، «telegram» جوابِ کسی را
     نمی‌دهد. دو رباتِ تلگرامی هم ممکن است باشد — رباتِ سایت و رباتِ
     قدیمیِ کارتابل — و باید از هم جدا شوند. */
  if (st.tgToken && st.tgChat)
    out.push({ kind: 'telegram', label: 'تلگرام',
               token: String(st.tgToken).trim(), chat: chatId(st.tgChat) });
  if (st.baleToken && st.baleChat)
    out.push({ kind: 'bale', label: 'بله',
               token: String(st.baleToken).trim(), chat: chatId(st.baleChat) });
  const old = await kartablBot(env);
  /* همان گفتگوی قبلی دوباره حساب نشود */
  if (old.token && old.chat &&
      !out.some(b => b.kind === 'telegram' && b.token === old.token && b.chat === chatId(old.chat)))
    out.push({ kind: 'telegram',
               label: out.some(b => b.kind === 'telegram') ? 'تلگرامِ قدیمی' : 'تلگرام',
               token: String(old.token).trim(), chat: chatId(old.chat) });
  return out;
}

/* یک پیام، به هر رباتی که تنظیم است. «ok» یعنی دست‌کم به یکی رسید —
   چون رسیدن به یکی از هیچ بهتر است و کاربر نباید بخاطر قطعیِ یکی از
   دو ربات پشتِ در بماند. */
export const botsReady = async env => (await siteBots(env)).length > 0;

/* ---------- چرا نرفت ----------
   «fetch failed» تمامِ چیزی است که Node می‌گوید و تقریباً هیچ است:
   قطعِ ارتباط، تمام‌شدنِ مهلت، DNS، و گواهیِ بد همه همین یک جمله را
   می‌دهند. علتِ واقعی زیرِ «cause» نشسته و ما ثبتش نمی‌کردیم — پس
   گزارشِ «تلگرام — fetch failed» ما را یک روز عقب انداخت.

   حالا کدِ زیرین هم می‌آید: ECONNRESET، UND_ERR_BODY_TIMEOUT،
   ETIMEDOUT — هرکدام یک تشخیصِ متفاوت است. */
function why(e) {
  var bits = [];
  var m = (e && e.message) || String(e);
  if (m) bits.push(m);
  var c = e && e.cause;
  for (var i = 0; i < 3 && c; i++) {
    var t = c.code || c.message || '';
    if (t && bits.indexOf(t) < 0) bits.push(t);
    c = c.cause;
  }
  return bits.join(' ← ');
}

export async function botMessage(env, text) {
  const bots = await siteBots(env);
  /* «تنظیم نشده» با «نپذیرفت» فرق دارد: اولی ۵۰۳ است و دومی ۵۰۲،
     و پیامشان هم به کاربر باید فرق کند. */
  if (!bots.length) return { ok: false, configured: false,
    error: 'هیچ رباتی تنظیم نشده. از پنل مدیر، «تنظیمات سایت» را پر کنید.' };
  const sent = [], failed = [];
  for (const bot of bots) {
    const body = { chat_id: bot.chat, text: bot.kind === 'bale' ? plainText(text) : text };
    if (bot.kind !== 'bale') body.parse_mode = 'HTML';
    try {
      const r = await fetch(`${BOT_API[bot.kind](bot.token)}/sendMessage`, {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(body)
      });
      const d = await r.json().catch(() => ({}));
      /* نامِ خوانا، نه 'tg' و 'bale': این فهرست به صفحه می‌رسد و
         صفحه باید بتواند بگوید «به بله رفت»، نه «به bale رفت». */
      if (d.ok) sent.push(bot.label || bot.kind);
      else failed.push((bot.label || bot.kind) + ': ' + (d.description || 'نپذیرفت'));
    } catch (e) { failed.push((bot.label || bot.kind) + ': ' + why(e)); }
  }
  return sent.length ? { ok: true, to: sent, failed }
                     : { ok: false, error: failed.join(' — ') || 'هیچ رباتی نگرفت.' };
}

export async function tgMessage(token, chat, text) {
  try {
    const r = await fetch(`${TG(token)}/sendMessage`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ chat_id: String(chat), text, parse_mode: 'HTML' })
    });
    const d = await r.json().catch(() => ({}));
    return d.ok ? { ok: true } : { ok: false, error: d.description || 'تلگرام پیام را نپذیرفت.' };
  } catch (e) {
    return { ok: false, error: e.message };
  }
}

/* ---------- فرستادنِ یک فایل به ربات‌ها ----------
   این تابع یکی است و باید یکی بماند. پیش از این دو نسخه بود —
   یکی برای پشتیبانِ یک کارتابل و یکی برای پشتیبانِ همه — و وقتی
   مهلت و تلاشِ دوباره اضافه شد، فقط به یکی‌شان رسید. یعنی همان
   مسیری که هر شب کار می‌کند بی‌مهلت ماند.

   مهلت و تکرار از اندازه‌گیریِ روی سرورِ واقعی آمده‌اند: همان فایل
   یک بار در پنج ثانیه می‌رود و بار دیگر یک دقیقه هیچ جوابی نمی‌آید.
   نود ثانیه دو برابرِ بدترین زمانِ سالمی است که دیدیم.

   ردِ صریح تکرار نمی‌شود: «chat not found» یا توکنِ ردشده با تلاشِ
   دوم درست نمی‌شود و فقط وقت تلف می‌کند. */
const SEND_TRY = 3, SEND_WAIT = 90000;

async function sendDocToBots(bots, { zip, name, caption }) {
  const sent = [], failed = [], okBots = [];
  for (const bot of bots) {
    const m = multipart({
      chat_id: bot.chat,
      caption: bot.kind === 'bale' ? plainText(caption) : caption,
      parse_mode: bot.kind === 'bale' ? null : 'HTML'
    }, { field: 'document', name, type: 'application/zip', data: zip });

    let lastErr = '';
    for (let n = 1; n <= SEND_TRY; n++) {
      try {
        const r = await fetch(`${BOT_API[bot.kind](bot.token)}/sendDocument`,
          { method: 'POST', body: m.body, headers: m.headers,
            signal: AbortSignal.timeout(SEND_WAIT) });
        const d = await r.json().catch(() => ({}));
        if (d.ok) { sent.push(bot.label || bot.kind); okBots.push(bot); lastErr = ''; break; }
        lastErr = d.description || 'نپذیرفت';
        break;
      } catch (e) {
        const timedOut = e && (e.name === 'TimeoutError' || e.name === 'AbortError');
        lastErr = (timedOut ? 'جوابی نیامد (' + (SEND_WAIT / 1000) + ' ثانیه)' : why(e)) +
                  (n > 1 ? ' — تلاشِ ' + n : '');
        if (n < SEND_TRY) await new Promise(r2 => setTimeout(r2, 2000 * n));
      }
    }
    if (lastErr) failed.push((bot.label || bot.kind) + ' — ' + lastErr);
  }
  return { sent, failed, okBots };
}

export async function sendKartablBackup(env, req, panel, note = '') {
  const bots = await siteBots(env);
  if (!bots.length) return { ok: false,
    error: 'هیچ رباتی تنظیم نشده. از پنل مدیر، سربرگ «تنظیمات سایت»، توکن و شناسهٔ گفتگو را بگذارید.' };

  const { zip, name, counts, html } = await buildKartablBackup(env, req, panel);
  const own = Object.entries(counts.own).map(([k, v]) => `${faDigits(v)} ${k}`).join(' · ');
  const caption =
    `🗂 <b>پشتیبان ${panel.title}</b>${note ? ' — ' + note : ''}\n` +
    `${own} · ${faDigits(counts.months)} ماه\n` +
    `حجم: ${faDigits(Math.round(zip.length / 1024))} کیلوبایت\n\n` +
    `داخل زیپ: فایل داده، فایل اکسل${html ? '، و خودِ صفحهٔ کارتابل' : ''}.\n` +
    (counts.vault ? 'بخش شخصی رمزنگاری‌شده داخلش هست — با رمز خودش باز می‌شود.\n' : '') +
    (html
      /* دیگر «بازیابی بزن» نمی‌گوید: داده داخلِ خودِ صفحه است و همان
         بار اول پُر باز می‌شود. گفتنِ کارِ اضافه‌ای که لازم نیست، آدم
         را دنبالِ نخود سیاه می‌فرستد. */
      ? 'فایلِ HTML داخلِ زیپ را باز کن — پُر و آفلاین بالا می‌آید، بدون اینترنت و بدون رمز. اکسترکت هم لازم نیست.'
      : '⚠️ این بار صفحهٔ کارتابل داخلِ زیپ نیست. برای برگرداندن: صفحه را باز کن و «⬆ بازیابی» را با فایل JSON بزن.');

  /* به هر ربات جداگانه. اگر یکی نگرفت، آن یکی نباید قربانی شود —
     پشتیبانی که به یک جا رسیده باشد از هیچ بهتر است. */
  const { sent, failed, okBots } = await sendDocToBots(bots, { zip, name, caption });
  if (!sent.length) {
    /* با « — » به هم می‌چسبیدند و از «تلگرام — chat not found — بله —
       chat not found» کسی سر در نمی‌آورد کدام جمله مالِ کدام ربات است. */
    const error = failed.join(' / ') || 'هیچ رباتی نگرفت.';
    /* بی این سطر، شکستِ کامل هیچ‌جا ثبت نمی‌شد و نشانِ سبزِ نوبتِ قبل
       سرِ جایش می‌ماند — یعنی جدولِ پنل می‌گفت پشتیبان رفته، در حالی
       که نرفته بود. خبرِ سوخته از بی‌خبری بدتر است. */
    await setSetting(env, panel.keys.last,
      { at: Date.now(), ok: false, error, failed }).catch(() => {});
    await tellBackupFailed(env, error, panel.title);
    return { ok: false, error };
  }
  await setSetting(env, panel.keys.last,
    { at: Date.now(), size: zip.length, ok: true, partial: failed.length > 0,
      to: sent, failed });
  /* پشتیبانِ همگانی وقتی فقط به بخشی از ربات‌ها می‌رسید خبر می‌داد،
     این یکی نه — و این‌جا همان‌قدر مهم است: کسی که دکمهٔ پشتیبان را
     زده، پیامِ موفقیت را در یک کانال می‌بیند و خیالش راحت می‌شود،
     بی‌آنکه بداند کانالِ دیگر نگرفته. */
  if (failed.length) await tellBackupPartial(env, okBots, failed, panel.title);
  return { ok: true, partial: failed.length > 0, size: zip.length, name, counts, to: sent, failed };
}

/* بله تگ‌های HTML را نمی‌فهمد و خودشان را نشان می‌دهد. */
function plainText(t) {
  return String(t || '')
    .replace(/<br\s*\/?>/gi, '\n')
    .replace(/<\/?[a-z][^>]*>/gi, '')
    .replace(/&nbsp;/g, ' ').replace(/&lt;/g, '<')
    .replace(/&gt;/g, '>').replace(/&amp;/g, '&');
}

/* هر شب همراه پشتیبان فروشگاه صدا زده می‌شود — برای هر دو کارتابل */
/* ---------- پشتیبانِ همهٔ کارتابل‌ها در یک زیپ ----------
   یک فایل، و داخلش یک پوشه به نامِ هر کارتابل. فایل‌های مشترک — فونت،
   کتابخانهٔ نمودار، آیکن — یک بار در «_files» می‌نشینند و هر پوشه از
   کنارِ خودش به آن‌ها اشاره می‌کند؛ وگرنه با چند کارتابل، زیپ چند
   برابر می‌شد بدونِ اینکه چیزِ تازه‌ای داخلش باشد.

   کارتابلِ غیرفعال داخلش نمی‌رود. اگر ساختنِ یکی‌شان نشد، بقیه
   می‌روند و همان یکی در «راهنما.txt» گزارش می‌شود — پشتیبانی که
   نُه‌دهمش رسیده باشد از هیچ بهتر است. */
export async function buildAllBackup(env, req) {
  const stamp = new Date().toISOString().slice(0, 16).replace(/[:T]/g, '-');
  const byName = new Map();      /* نامِ داخلِ زیپ → فایل، برای یکی‌کردنِ مشترک‌ها */
  const parts = [], failed = [];

  /* فونت و کتابخانهٔ نمودار برای همهٔ کارتابل‌ها یکی است: یک بار خوانده
     می‌شود، نه یک بار برای هر کدام. با ده کارتابل این صد و هشت درخواستِ
     تکراری کم می‌کند، و هر درخواست یک سهم از بودجهٔ ورکر است. */
  const cache = new Map();
  for (const panel of await allPanels(env)) {
    if (panel.disabled) continue;
    try {
      const r = await buildKartablBackup(env, req, panel,
        { sharedDir: '_files', entriesOnly: true, cache });
      for (const e of r.entries) if (!byName.has(e.name)) byName.set(e.name, e);
      parts.push({ panel, counts: r.counts, html: r.html, htmlErr: r.htmlErr });
    } catch (e) {
      failed.push(panel.title + ' (' + (e.message || 'نشد') + ')');
    }
  }
  if (!parts.length) return { error: failed.length ? failed.join(' — ') : 'هیچ کارتابلِ فعالی نیست.' };

  const lines = [
    'پشتیبانِ کارتابل‌های SLTech — ' + stamp.replace(/-/g, ':').replace(/^(.{10}):/, '$1 '),
    '',
    'هر پوشه مالِ یک کارتابل است. داخلِ هر پوشه فایل داده (JSON)، فایل',
    'اکسل، و خودِ صفحهٔ کارتابل (HTML) هست. زیپ را اکسترکت کنید و فایلِ',
    'HTML را باز کنید — پُر و آفلاین بالا می‌آید، بدون اینترنت و بدون رمز.',
    '',
    'پوشهٔ «_files» فایل‌های مشترک است (فونت و کتابخانهٔ نمودار). پاکش',
    'نکنید، وگرنه صفحه‌ها بدون فونت و نمودار باز می‌شوند.',
    ''
  ];
  for (const x of parts) {
    const own = Object.entries(x.counts.own).map(([k, v]) => v + ' ' + k).join(' · ');
    lines.push('• ' + x.panel.folder + '/  — ' + x.panel.title);
    lines.push('    ' + own + ' · ' + x.counts.months + ' ماه' +
               (x.counts.vault ? ' · بخش شخصیِ رمزدار' : '') +
               (x.html ? '' : ' · ⚠ بدونِ صفحهٔ HTML' +
                              (x.htmlErr ? ' (' + x.htmlErr + ')' : '')));
  }
  if (failed.length) {
    lines.push('', '⚠ این کارتابل‌ها ساخته نشدند:');
    for (const f of failed) lines.push('  • ' + f);
  }
  byName.set('راهنما.txt', { name: 'راهنما.txt', data: lines.join('\n') });

  const zip = await makeZip([...byName.values()]);
  return { zip, name: 'sltech-backup-' + stamp + '.zip', parts, failed, stamp };
}

/* آخرین تلاشِ پشتیبانِ همگانی — موفق یا ناموفق — یک‌جا ثبت می‌شود.
   پیش از این، سه راهِ خروج بی‌صدا بود: ربات تنظیم نبود، زیپ ساخته
   نمی‌شد، یا استثنایی می‌افتاد. هر سه چیزی ننوشته برمی‌گشتند و کسی
   خبردار نمی‌شد که پشتیبان نرفته. */
export const BK_LAST = 'kartablBackupAll';

async function markBackup(env, v) {
  try { await setSetting(env, BK_LAST, v); } catch (e) { /* ثبت نشد، ولی کار متوقف نشود */ }
  return v;
}

/* وقتی پشتیبان نمی‌رود، دست‌کم خبرش برود. متنِ کوتاه سبک است و
   همان‌جایی می‌رسد که خودِ پشتیبان قرار بود برسد. */
async function tellBackupFailed(env, why, note) {
  try {
    const bots = await siteBots(env);
    for (const bot of bots) {
      const text = '⚠️ پشتیبانِ کارتابل‌ها فرستاده نشد' + (note ? ' (' + note + ')' : '') +
                   '\n\n' + why;
      await fetch(`${BOT_API[bot.kind](bot.token)}/sendMessage`, {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ chat_id: bot.chat, text })
      }).catch(() => {});
    }
  } catch (e) { /* اگر خبر هم نرفت، ثبتِ بالا سرِ جایش هست */ }
}

/* پشتیبان رفت، ولی نه به همه‌جا.
   تا امروز این حالت بی‌صدا بود: کد فقط وقتی شکست اعلام می‌کرد که
   هیچ رباتی نگیرد، پس اگر بله می‌گرفت و تلگرام نه، همه‌چیز سبز بود و
   کسی که در تلگرام نگاه می‌کرد چیزی نمی‌دید. حالا همان‌هایی که گرفتند
   خبر می‌دهند کدام نگرفت — فرستادن به رباتِ خراب فایده‌ای ندارد. */
async function tellBackupPartial(env, okBots, bad, note) {
  if (!okBots.length || !bad.length) return;
  const text = '⚠️ پشتیبان به همهٔ ربات‌ها نرسید' + (note ? ' (' + note + ')' : '') +
    '\n\nرسید به: ' + okBots.map(b => b.label || b.kind).join('، ') +
    '\nنرسید به: ' + bad.join('\n            ') +
    '\n\nفایل سالم است و همین‌جا فرستاده شد؛ فقط آن یکی نگرفت. ' +
    'اگر تکرار شد، توکن و شناسهٔ گفتگویش را در «تنظیمات سایت» ببینید.';
  for (const bot of okBots) {
    await fetch(`${BOT_API[bot.kind](bot.token)}/sendMessage`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ chat_id: bot.chat, text })
    }).catch(() => {});
  }
}

export async function sendAllBackup(env, req, note = '') {
  const at = Date.now();
  const bots = await siteBots(env);
  if (!bots.length) {
    const error = 'هیچ رباتی تنظیم نشده. از پنل مدیر، سربرگ «تنظیمات سایت»، توکن و شناسهٔ گفتگو را بگذارید.';
    await markBackup(env, { at, ok: false, error, note });
    return { ok: false, error };
  }

  const built = await buildAllBackup(env, req);
  if (built.error) {
    await markBackup(env, { at, ok: false, error: built.error, note });
    await tellBackupFailed(env, built.error, note);
    return { ok: false, error: built.error };
  }
  const { zip, name, parts, failed } = built;

  const caption =
    `🗂 <b>پشتیبانِ کارتابل‌های SLTech</b>${note ? ' — ' + note : ''}\n` +
    `${faDigits(parts.length)} کارتابل · ${faDigits(Math.round(zip.length / 1024))} کیلوبایت\n\n` +
    parts.map(x => `• ${x.panel.title}${x.html ? '' : ' ⚠ بدونِ HTML'}`).join('\n') +
    (parts.some(x => !x.html)
      ? `\n\n⚠️ صفحهٔ HTML ` +
        (parts.filter(x => !x.html).length === 1 ? 'این یکی' : 'این‌ها') + ` ساخته نشد: ` +
        parts.filter(x => !x.html)
          .map(x => x.panel.title + (x.htmlErr ? ' — ' + x.htmlErr : '')).join(' / ')
      : '') +
    (failed.length ? `\n\n⚠️ ساخته نشد: ${failed.join(' — ')}` : '') +
    `\n\nداخلِ زیپ یک پوشه برای هر کارتابل است. فایلِ HTML هر پوشه را ` +
    `باز کن — پُر و آفلاین بالا می‌آید، بدون اینترنت و بدون رمز. اکسترکت هم لازم نیست.`;

  /* همان تابعی که پشتیبانِ تکی استفاده می‌کند — با مهلت و تلاشِ
     دوباره. این‌جا مهم‌تر است، چون همین مسیر است که هر شب می‌رود. */
  const r0 = await sendDocToBots(bots, { zip, name, caption });
  const sent = r0.sent, bad = r0.failed, okBots = r0.okBots;
  /* هر کارتابل وضعیتِ خودش را نگه می‌دارد، تا پنل مثل قبل بتواند
     بگوید آخرین پشتیبانِ هرکدام کِی رفت. همان «at»ِ ابتدای تلاش، تا
     ثبتِ هر کارتابل و ثبتِ کلی یک زمان داشته باشند. */
  for (const x of parts)
    await setSetting(env, x.panel.keys.last,
      sent.length ? { at, size: zip.length, ok: true, partial: bad.length > 0,
                      to: sent, failed: bad, all: true }
                  : { at, ok: false, error: bad.join(' — ') || 'هیچ رباتی نگرفت.' });
  /* کدام کارتابل صفحه نگرفت — در خودِ پاسخ، نه فقط در کپشنِ ربات.
     تا وقتی این فقط داخلِ کپشن بود، تنها راهِ فهمیدنش این بود که کسی
     پیامِ ربات را بخواند؛ آزمون هم نمی‌توانست ببیندش. */
  const noHtml = parts.filter(x => !x.html).map(x => x.panel.title);
  if (!sent.length) {
    const error = bad.join(' — ') || 'هیچ رباتی نگرفت.';
    await markBackup(env, { at, ok: false, error, note, size: zip.length, count: parts.length });
    await tellBackupFailed(env, error, note);
    return { ok: false, error, noHtml };
  }
  /* «نیمه» یعنی رفت ولی نه به همه‌جا — نه موفقِ تمام است نه ناموفق،
     و پنل و آزمون باید بتوانند همین را ببینند، نه اینکه از خالی نبودنِ
     failed حدسش بزنند. */
  const partial = bad.length > 0;
  await markBackup(env, { at, ok: true, partial, note, size: zip.length, name,
                          count: parts.length, to: sent, failed: bad, noHtml });
  if (partial) await tellBackupPartial(env, okBots, bad, note);
  return { ok: true, partial, size: zip.length, name, count: parts.length,
           to: sent, failed: bad, noHtml };
}

/* چهار نوبت در شبانه‌روز، هر شش ساعت. نامِ نوبت از ساعتِ تهران
   می‌آید نه گرینویچ، چون همان است که در پیام دیده می‌شود. */
/* نامِ نوبت. چهار اسم برای چهار نوبت بس بود؛ حالا بیست‌وچهارتاست و
   اسم‌های «صبح» و «ظهر» دیگر چیزی را روشن نمی‌کنند. ساعتِ تهران را
   می‌نویسیم که بشود دو نسخهٔ پشتِ هم را از هم جدا کرد.

   نوبت‌ها سرِ دقیقهٔ سیِ گرینویچ‌اند و تهران ۳:۳۰ جلوتر است، پس
   ساعتِ H گرینویچ می‌شود سرِ ساعتِ H+4 تهران. */
const slotName = slot => {
  const h = Number(slot);
  if (!Number.isInteger(h) || h < 0 || h > 23) return String(slot || '');
  const t = String((h + 4) % 24).padStart(2, '0') + ':00';
  return t.replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
};

export async function nightlyKartablBackup(env, slot) {
  /* ورکر در cron درخواستی ندارد، ولی برای گرفتن فایل HTML از ASSETS یک
     Request لازم است. یکی می‌سازیم. */
  const req = new Request('https://' + (env.PANEL_HOST || env.PUBLIC_HOST || 'sltech.ir') + '/');
  const when = slot ? slotName(slot) : '';
  const note = 'خودکار' + (when ? ' — ' + when : '');
  /* استثنا هم باید همان‌قدر دیده شود که «نپذیرفت»: پیش از این این‌جا
     بی‌صدا به یک شیء تبدیل می‌شد و دور ریخته می‌شد. */
  const r = await sendAllBackup(env, req, note).catch(async e => {
    const error = e && e.message ? e.message : 'خطای ناشناخته';
    await markBackup(env, { at: Date.now(), ok: false, error, note });
    await tellBackupFailed(env, error, note);
    return { ok: false, error };
  });
  /* خروجی به بالا می‌رود تا نوبت را در صورتِ شکست آزاد کند */
  return r;
}

/* ---------- مسیرها ---------- */

/* مقایسهٔ دو رشته در زمانِ ثابت. مقایسهٔ معمولی سرِ اولین حرفِ ناجور
   برمی‌گردد، و همان تفاوتِ زمان کافی است تا کسی کلید را حرف‌به‌حرف
   حدس بزند. */
/* اشتراک‌هایی که این کارتابل باید ببیند، با هر چیزی که برای نشان
   دادنشان لازم است: نامِ مسیرِ گروه و نامِ صاحبِ بخش.

   یک تابع، چون هم فهرستِ نوار از این‌جا می‌آید و هم نگهبانِ هر
   درخواستِ داده — دو جا نوشتنش یعنی یک روز یکی‌شان سخت‌گیرتر از آن
   یکی می‌شود. */
async function myShares(env, panel) {
  const orgs = await orgsOf(env, panel.id);
  if (!orgs.length) return [];
  const rows = await sharesFor(env, panel.id, orgs);
  if (!rows.length) return [];
  const [list, panels] = await Promise.all([orgList(env), allPanels(env)]);
  const nameOf = {};
  for (const x of panels) nameOf[x.slug] = x.name;
  return rows
    /* کارتابلی که پاک شده، بخشش هم نیست. ردیفِ اشتراکش بی‌صاحب
       می‌ماند ولی در نوارِ کسی ظاهر نمی‌شود. */
    .filter(r => nameOf[r.owner] !== undefined)
    .map(r => ({ id: r.id, owner: r.owner, ownerName: nameOf[r.owner] || r.owner,
                 view: r.view, org: r.org, orgPath: pathOf(list, r.org), w: !!r.w,
                 spec: specOf(r.view) }))
    .filter(r => r.spec);
}

export async function handleKartabl(env, req, panel, p, m, body, helpers) {
  const { rateLimit, clientIp } = helpers;

  /* ورود */
  if (p === '/login' && m === 'POST') {
    /* پنجره کوتاه است و نه بلند: پیشترش ده تلاش در ربعِ ساعت بود،
       یعنی کسی که رمزش را چندبار غلط می‌زد تا پانزده دقیقه بیرون
       می‌ماند — و آن آدم تقریباً همیشه خودِ صاحبِ کارتابل است، نه
       مهاجم. حالا سی ثانیه، و پیام هم می‌گوید چند ثانیه.
       جلوی حدسِ پیاپی را دو چیزِ دیگر می‌گیرد که سرِ جایشان‌اند:
       مکثِ خودِ PBKDF2، و سقفِ ساعتی که پایین است و دستِ یک آدمِ
       معمولی هیچ‌وقت به آن نمی‌رسد. */
    const rl = await rateLimit(env, `${panel.id}-login:` + clientIp(req), 6, 30);
    if (!rl.ok) return bad(waitMsg(rl.retry), 429);
    const rlh = await rateLimit(env, `${panel.id}-loginh:` + clientIp(req), 150, 3600);
    if (!rlh.ok) return bad('تلاش بیش از حد. یک ساعت دیگر.', 429);
    /* نمایشی: رمز ندارد. سقفِ تلاش بالاست و می‌ماند — یک آدرسِ بی‌رمز
       نباید راهی برای خسته کردنِ سرور باشد. */
    if (isDemo(panel)) {
      return json({ ok: true, demo: true, lastLogin: 0 }, 200,
        { 'Set-Cookie': cookieHeader(panel, await makeSession(env, panel, 1, req), 1) });
    }
    const typed = String(body.password || '');
    const stored = await getSetting(env, panel.keys.pass, '');
    const check = await checkPassword(typed, stored);
    /* رمزِ فقط‌خواندنی فقط وقتی امتحان می‌شود که رمزِ اصلی نخورده
       باشد. ترتیبش مهم است: اگر برعکس بود و کسی هر دو را یکی
       می‌گذاشت، خودِ صاحبِ کارتابل هم خواننده می‌شد. */
    let ro = false;
    if (!check.ok && check.status === 401) {
      const roStored = await getSetting(env, roPassKey(panel), '');
      if (roStored) {
        const roCheck = await checkPassword(typed, roStored);
        if (roCheck.ok) ro = true;
      }
    }
    if (!check.ok && !ro) {
      /* ۵۰۳ و ۵۰۰ یعنی ایرادِ خودِ سرور، نه رمزِ غلط — آن‌ها را به پای
         کسی نمی‌نویسیم. */
      if (check.status === 401) await noteBadPass(env, panel.slug, clientIp(req));
      return bad(check.error, check.status);
    }
    if (ro) {
      /* ورودِ خواننده در «آخرین ورود» ثبت نمی‌شود: آن عدد برای این
         است که صاحبِ کارتابل بفهمد کسِ دیگری با رمزِ *او* وارد شده،
         و خراب‌کردنش با ورودهای خواننده همان فایده را از بین می‌برد. */
      const days0 = body.remember ? 30 : 1;
      return json({ ok: true, ro: true, lastLogin: 0 }, 200,
        { 'Set-Cookie': cookieHeader(panel,
            await makeSession(env, panel, days0, req, true), days0) });
    }
    const days = body.remember ? 30 : 1;

    /* ---------- گامِ دوم ----------
       رمز درست بود؛ اگر تأیید دو مرحله‌ای روشن است، هنوز نشستی ساخته
       نمی‌شود. */
    if (await getSetting(env, tfaKey(panel), 0)) {
      const chats = (await pairedChats(env, panel.slug))
        .filter(c => (c.kind === 'bale' ? 'bale' : 'telegram') === TFA_CHAN);
      if (!chats.length) {
        /* روشن بوده ولی دیگر جایی برای فرستادن نیست. در را قفل
           نمی‌کنیم: خودش خاموش می‌شود و ورود عادی انجام می‌شود. */
        await setSetting(env, tfaKey(panel), 0);
      } else {
        /* سقف روی *فرستادن*، نه روی ورود: کسی که رمز را دارد نباید
           بتواند با زدنِ پیاپیِ دکمه گوشیِ صاحبِ کارتابل را پر کند. */
        const rl2 = await rateLimit(env, `${panel.id}-tfasend:` + clientIp(req), 6, 900);
        if (!rl2.ok) return bad(waitMsg(rl2.retry), 429);

        const code = sixDigits();
        const id = crypto.randomUUID();
        const sent = await pairedMessage(env, panel.slug,
          'کدِ ورود به ' + panel.title + '\n\n' + code +
          '\n\nپنج دقیقه اعتبار دارد. اگر خودتان وارد نمی‌شوید، یعنی کسی ' +
          'رمزتان را دارد: همین حالا از «تنظیمات ← رمز ورود» عوضش کنید.',
          TFA_CHAN);

        /* یک نسخه هم برای مدیر. دلیلش کارِ روزمره است: پیام‌رسان‌ها
           قطع می‌شوند و کاربر زنگ می‌زند «کد نیامد» — مدیر باید
           بتواند همان لحظه بخواندش، نه اینکه کاربر پشتِ در بماند.

           اختیارِ تازه‌ای به مدیر نمی‌دهد: مدیر از پنلِ خودش رمزِ هر
           کارتابلی را می‌تواند عوض کند، پس از قبل هم می‌توانست وارد
           شود. ولی در خودِ پیام نوشته می‌شود که برای چه کارتابلی است
           و چه ساعتی، تا در تاریخچهٔ گفتگو ردش بماند. */
        const toAdmin = await botMessage(env,
          `🔐 <b>کدِ ورودِ ${panel.title}</b>\n\n<code>${code}</code>\n\n` +
          `کسی با رمزِ درست وارد این کارتابل می‌شود و کد به بله‌اش ` +
          `${sent.ok ? 'رفت' : '<b>نرفت</b>'}. اگر تماس گرفت و گفت کد نیامده، ` +
          `همین را بخوانید. پنج دقیقه اعتبار دارد.`);

        /* اول پیام، بعد تراکنش: اگر هیچ‌کدام نرفت، چیزی در جدول
           نمی‌ماند و کاربر پیامِ روشن می‌گیرد، نه صفحه‌ای که منتظرِ
           کدی است که هیچ‌وقت نمی‌آید. ولی اگر دستِ‌کم به مدیر رسید،
           ورود ادامه پیدا می‌کند — راهش هست، فقط یک تماس می‌خواهد. */
        if (!sent.ok && !toAdmin.ok)
          return bad('کدِ ورود فرستاده نشد: ' + sent.error, 502);
        await setSetting(env, txKey(id), {
          slug: panel.slug, h: await tfaHash(id, code),
          exp: Date.now() + TFA_TTL, tries: 0, days
        });
        return json({ ok: true, need2fa: true, tx: id,
                      to: sent.to, viaAdmin: !sent.ok });
      }
    }

    /* ورودِ قبلی را برمی‌گردانیم، نه همین یکی: فایدهٔ این عدد این است که
       صاحبِ کارتابل ببیند آخرین بار کِی وارد شده و اگر یادش نمی‌آید،
       بفهمد کسِ دیگری وارد شده. */
    const loginKey = 'login:' + panel.slug;
    const prev = await getSetting(env, loginKey, 0);
    await setSetting(env, loginKey, Date.now());
    return json({ ok: true, lastLogin: prev || 0 }, 200,
      { 'Set-Cookie': cookieHeader(panel, await makeSession(env, panel, days, req), days) });
  }

  /* ---------- گامِ دوم: خودِ کد ----------
     شناسهٔ تراکنش به‌تنهایی هیچ‌کاری نمی‌کند — بی کد نشستی ساخته
     نمی‌شود — ولی باز هم بررسی می‌شود که مالِ همین کارتابل باشد،
     وگرنه شناسهٔ کارتابلِ دیگری این‌جا پذیرفته می‌شد. */
  if (p === '/login/2fa' && m === 'POST') {
    const rl = await rateLimit(env, `${panel.id}-tfa:` + clientIp(req), 12, 300);
    if (!rl.ok) return bad(waitMsg(rl.retry), 429);

    const id = String(body.tx || '');
    const code = String(body.code || '').replace(/[^0-9]/g, '');
    if (!id || code.length !== 6) return bad('کد شش رقم است.', 400);

    const tx = await getSetting(env, txKey(id), null);
    if (!tx || tx.slug !== panel.slug || !tx.exp || tx.exp < Date.now()) {
      if (tx) await setSetting(env, txKey(id), null);
      return bad('این کد منقضی شده. دوباره رمز را وارد کنید تا کدِ تازه بیاید.', 410);
    }

    if ((await tfaHash(id, code)) !== tx.h) {
      const tries = (tx.tries || 0) + 1;
      if (tries >= TFA_TRIES) {
        await setSetting(env, txKey(id), null);
        return bad('کد چند بار غلط وارد شد. دوباره رمز را وارد کنید.', 429);
      }
      await setSetting(env, txKey(id), Object.assign({}, tx, { tries }));
      return bad('کد درست نیست. ' + faDigits(TFA_TRIES - tries) + ' تلاش مانده.', 401);
    }

    /* یک‌بارمصرف: پیش از ساختنِ نشست پاک می‌شود، نه بعدش. */
    await setSetting(env, txKey(id), null);
    const days2 = tx.days || 1;
    const loginKey2 = 'login:' + panel.slug;
    const prev2 = await getSetting(env, loginKey2, 0);
    await setSetting(env, loginKey2, Date.now());
    return json({ ok: true, lastLogin: prev2 || 0 }, 200,
      { 'Set-Cookie': cookieHeader(panel, await makeSession(env, panel, days2, req), days2) });
  }

  if (p === '/logout' && m === 'POST')
    return json({ ok: true }, 200,
      { 'Set-Cookie': `${panel.cookie}=; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=0` });

  /* ---------- فراموشی رمز ----------
     تنها مسیری است که بدون ورود رمز را عوض می‌کند، پس چند چیز نگهش می‌دارد:

     • رمزِ تازه در پاسخِ HTTP نمی‌آید. فقط به همان گفتگوی تلگرامی می‌رود که
       پشتیبان‌ها می‌روند. یعنی زدنِ این دکمه به‌تنهایی به کسی رمز نمی‌دهد؛
       باید به آن گفتگو هم دسترسی داشته باشد.
     • اول به تلگرام فرستاده می‌شود، بعد رمز عوض می‌شود. اگر تلگرام جواب
       ندهد هیچ‌چیز دست نمی‌خورد — وگرنه یک قطعیِ تلگرام می‌توانست شما را
       بیرونِ کارتابلِ خودتان جا بگذارد.
     • بین دو ریست پانزده دقیقه فاصله است و هر IP در ساعت پنج بار. بدون
       این، هر کسی که آدرس را می‌داند می‌توانست با زدنِ پیاپیِ دکمه رمز را
       مدام عوض کند و عملاً قفلتان کند. */
  if (p === '/forgot' && m === 'POST') {
    const rl = await rateLimit(env, `${panel.id}-forgot:` + clientIp(req), 5, 3600);
    if (!rl.ok) return bad('درخواست‌ها زیاد شد. یک ساعت دیگر.', 429);

    const gap = 15 * 60 * 1000;
    const wait = (await getSetting(env, panel.keys.reset, 0)) + gap - Date.now();
    if (wait > 0)
      return bad(`همین چند دقیقه پیش رمز تازه فرستاده شد. پیام ربات را ببینید، یا ${faDigits(Math.ceil(wait / 60000))} دقیقهٔ دیگر دوباره بزنید.`, 429);

    if (!(await botsReady(env)))
      return bad('ربات به کارتابل وصل نیست، پس جایی برای فرستادن رمز تازه نیست.', 503);

    const next = newPassword();
    const sent = await botMessage(env,
      `🔑 <b>رمز تازهٔ ${panel.title}</b>\n\n` +
      `<code>${next}</code>\n\n` +
      `از همین حالا رمز قبلی کار نمی‌کند و هر دستگاهی که وارد مانده بود بیرون افتاد.\n` +
      `بعد از ورود، از «تنظیمات ← رمز ورود» به چیزی که خودتان می‌پسندید عوضش کنید.\n\n` +
      `اگر این را شما نخواسته‌اید: کسی رمز را ندارد، فقط دکمهٔ «رمز را فراموش کرده‌ام» را زده. ` +
      `همین رمز تازه را وارد کنید و عوضش کنید.`);
    if (!sent.ok) return bad('به ربات نرسید، پس رمز هم عوض نشد: ' + sent.error, 502);

    await setSetting(env, panel.keys.pass, await hashPassword(next));
    await setSetting(env, panel.keys.gen, (await getSetting(env, panel.keys.gen, 1)) + 1);
    await setSetting(env, panel.keys.reset, Date.now());
    return json({ ok: true, to: sent.to || [] });
  }

  /* ---------- گزارشِ Veeam ----------
     این یکی عمداً پیش از نشست است: فرستنده‌اش یک اسکریپت روی شبکهٔ
     شرکت است، نه مرورگرِ کسی. سرورِ sltech به شبکهٔ داخلیِ شرکت
     دسترسی ندارد، پس نمی‌تواند خودش سراغِ Veeam برود؛ اسکریپت از آن
     طرف می‌فرستد.

     کلیدش جداست و فقط همین یک کار را می‌کند: با آن نمی‌شود کارتابل را
     خواند یا چیزی در آن نوشت. اگر لو رفت، ادمین در پنل یکی تازه
     می‌سازد و هیچ‌چیزِ دیگری دست نمی‌خورد.

     کلید مثل رمزِ ورود درهم‌شده نگه داشته می‌شود، نه خودش: اگر روزی
     کسی به جدولِ تنظیمات برسد، کلیدِ آماده‌ای برای فرستادنِ گزارشِ
     جعلی پیدا نمی‌کند. */
  if (p === '/veeam/push' && m === 'POST') {
    const rl = await rateLimit(env, `${panel.id}-veeam:` + clientIp(req), 120, 3600);
    if (!rl.ok) return bad('تلاش زیاد بود.', 429);
    const want = String(await getSetting(env, 'veeamKey:' + panel.slug, '') || '');
    const got = String(req.headers.get('x-veeam-key') || body.key || '');
    if (!want || !got) return bad('کلید درست نیست.', 403);
    const k = await checkPassword(got, want);
    if (!k.ok) return bad('کلید درست نیست.', 403);

    /* فهرستِ ماشین‌های یک جاب. PowerShell آرایهٔ تک‌عضوی را گاهی باز
       می‌کند و همان یک رشته را می‌فرستد، پس هر دو شکل پذیرفته می‌شود —
       وگرنه جابی که فقط یک ماشین دارد، بی‌ماشین دیده می‌شد. */
    const vmList = v => (Array.isArray(v) ? v : (v ? [v] : []))
      .slice(0, 80).map(x => String(x || '').slice(0, 120)).filter(Boolean);
    const jobs = Array.isArray(body.jobs) ? body.jobs.slice(0, 200).map(j => ({
      name:   String(j && j.name || '').slice(0, 120),
      type:   String(j && j.type || '').slice(0, 60),
      result: String(j && j.result || '').slice(0, 40),
      state:  String(j && j.state || '').slice(0, 40),
      last:   String(j && j.last || '').slice(0, 40),
      next:   String(j && j.next || '').slice(0, 40),
      objects: String(j && j.objects || '').slice(0, 40),
      note:   String(j && j.note || '').slice(0, 200),
      id:     String(j && j.id || '').slice(0, 60),
      /* پیامِ خودِ Veeam دربارهٔ آخرین اجرا. بریده می‌شود چون این
         گزارش تمامش در یک خانهٔ تنظیمات می‌نشیند و یک جابِ پرخطا
         می‌تواند چند صفحه متن بفرستد — ۶۰۰ نویسه برای فهمیدنِ علت
         بس است و برای خفه‌کردنِ جدول کم. */
      message: String(j && j.message || '').slice(0, 600),
      /* نامِ اجرایی که نتیجه از آن درآمده. وقتی کنسولِ Veeam چیزی
         می‌گوید و این ستون چیزِ دیگری، اولین پرسش همیشه «کدام اجرا را
         خوانده‌ای؟» است — پس جواب همراهِ جواب می‌آید. */
      via:    String(j && j.via || '').slice(0, 120),
      vms:    vmList(j && j.vms),
      /* چیزی که جاب به آن اشاره می‌کند وقتی ماشین نیست: یک هاستِ ESXi،
         یک کلاستر، یک پوشه. جدا از ماشین‌ها نگه داشته می‌شود چون «این
         جاب کلِ هاست X را می‌گیرد» و «این دوازده ماشین داخلش هستند»
         دو جوابِ متفاوت‌اند. */
      scope:  vmList(j && j.scope)
    })) : [];
    /* مخزن‌ها و اجراهای اخیر. هر دو اختیاری‌اند: بیلدی که این مسیرها
       را ندارد، همان جاب‌هایش را می‌فرستد و بخش با همان کار می‌کند. */
    const repos = Array.isArray(body.repos) ? body.repos.slice(0, 100).map(r => ({
      name:     String(r && r.name || '').slice(0, 120),
      type:     String(r && r.type || '').slice(0, 60),
      capacity: String(r && r.capacity || '').slice(0, 20),
      free:     String(r && r.free || '').slice(0, 20),
      used:     String(r && r.used || '').slice(0, 20),
      pct:      String(r && r.pct || '').slice(0, 5)
    })) : [];
    const sessions = Array.isArray(body.sessions) ? body.sessions.slice(0, 100).map(x => ({
      name:   String(x && x.name || '').slice(0, 120),
      type:   String(x && x.type || '').slice(0, 60),
      result: String(x && x.result || '').slice(0, 40),
      state:  String(x && x.state || '').slice(0, 40),
      start:  String(x && x.start || '').slice(0, 40),
      end:    String(x && x.end || '').slice(0, 40),
      mins:   String(x && x.mins || '').slice(0, 10),
      message: String(x && x.message || '').slice(0, 600),
      /* فقط برای تطبیقِ جاب با اجرایش به کار می‌آید و به صفحه هم
         می‌رسد؛ کوتاه است و چیزی لو نمی‌دهد. */
      jobId:  String(x && x.jobId || '').slice(0, 60)
    })) : [];

    /* زمانِ گزارشِ قبلی نگه داشته می‌شود تا صفحه بفهمد اسکریپت هر چند
       وقت یک بار می‌فرستد. بدونِ این، «کهنه» یک عددِ ثابت بود و هر بار
       که فاصلهٔ ارسال عوض می‌شد باید دستی تنظیم می‌شد. */
    const before = await getSetting(env, 'veeam:' + panel.slug, null);
    await setSetting(env, 'veeam:' + panel.slug, {
      at: Date.now(),
      prev: Number(before && before.at) || 0,
      host: String(body.host || '').slice(0, 120),
      agent: String(body.agent || '').slice(0, 60),
      error: String(body.error || '').slice(0, 300),
      jobs, repos, sessions
    });
    return json({ ok: true, jobs: jobs.length, repos: repos.length, sessions: sessions.length });
  }

  /* از این‌جا به بعد بدون نشست معتبر هیچ‌چیز */
  const session = await readSession(env, panel, req);
  /* این کارتابل جای دیگری باز شده. کوکی همان‌جا پاک می‌شود تا این
     مرورگر دوباره و دوباره نپرسد، و «taken» به صفحه می‌گوید پیامِ
     درست را نشان بدهد — نه «وارد نشده‌اید» که گیج‌کننده است. */
  if (session === TAKEN) {
    const live = await getSetting(env, sidKey(panel), null);
    return json({ error: 'این کارتابل روی دستگاه دیگری باز شد.', taken: true,
                  dev: (live && live.dev) || '', at: (live && live.at) || 0 }, 401,
      { 'Set-Cookie': `${panel.cookie}=; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=0` });
  }
  if (p === '/me')
    /* زمانِ آخرین ورود فقط برای کسی که وارد شده. بیرونِ در، این عدد
       به هر کسی که آدرس را دارد می‌گفت این کارتابل کِی استفاده شده. */
    return json(session
      ? { in: true, ro: !!session.ro,
          /* خواننده نباید ببیند کِی و چند بار رمزِ صاحبِ کارتابل
             اشتباه زده شده؛ آن خبر مالِ خودِ اوست. */
          lastLogin: session.ro ? 0 : await getSetting(env, 'login:' + panel.slug, 0),
          badPass: session.ro ? null : await badPassOf(env, panel.slug) }
      : { in: false });
  if (!session) return bad('وارد نشده‌اید.', 401);

  /* ---------- نگهبانِ خواننده ----------
     خانهٔ خاکستری در مرورگر ادب است، قفل نیست: هر کسی می‌تواند
     مستقیم به API بزند. پس حرفِ آخر این‌جاست.

     قاعده برعکسِ معمول است و باید هم باشد: هرچه GET نیست بسته است،
     مگر چند مسیری که این‌جا نام برده شده‌اند. فهرستِ «چه چیزی ممنوع
     است» با هر مسیرِ تازه‌ای یک سوراخِ تازه پیدا می‌کرد. */
  if (session.ro && m !== 'GET' && !RO_POST_OK.has(p))
    return bad('این دسترسی فقط‌خواندنی است.', 403);

  /* ---------- آخرین استفاده ----------
     «آخرین ورود» فقط لحظهٔ زدنِ رمز است؛ کسی که با «مرا به خاطر
     بسپار» وارد مانده ممکن است هر روز کار کند و آن عدد ماه‌ها عقب
     بماند. این یکی هر بار که کارتابل واقعاً کاری می‌کند تازه می‌شود.

     دو قید دارد، هر دو عمدی:
       • خبرگیرهای پس‌زمینه (‎*-news) حساب نمی‌شوند. آن‌ها هر چند
         ثانیه یک‌بار می‌آیند حتی اگر آدم رفته باشد سرِ کارِ دیگر؛
         با آن‌ها این عدد یعنی «تب باز بود»، نه «استفاده شد».
       • بیش از هر پنج دقیقه یک‌بار نوشته نمی‌شود: نوشتنِ هر درخواست
         هم دیتابیس را می‌ساید و هم چیزی به کسی نمی‌گوید. */
  /* ---------- وصل‌کردنِ خلاصهٔ صبحگاهی به پیام‌رسان ----------
     پشتِ ورود است و باید هم باشد: این مسیر اجازه می‌دهد خبرهای این
     کارتابل به یک گفتگو وصل شود، پس فقط صاحبِ خودش. */
  /* توابعِ وصل‌کردن از بیرون می‌آیند، نه با import: وگرنه
     kartabl → digest-link → sltech-bot → kartabl یک حلقه می‌شد و
     باندلر می‌تواند ترتیبش را جوری بچیند که یکی از این سه موقعِ
     ارزیابی هنوز خالی باشد. همان درگاهی که rateLimit از آن می‌آید. */
  if (p === '/digest/link') {
    const dl = helpers.digest;
    if (!dl) return bad('این نسخه وصل‌کردنِ خبرها را ندارد.', 501);
    const { pairLinks, pairReady, pairedChats, unpair } = dl;
    /* GET فقط می‌خواند: کد وقتی ساخته می‌شود که کاربر واقعاً دکمه را
       بزند، نه هر بار که صفحه باز می‌شود. */
    if (m === 'GET') {
      const [chats, ready] = await Promise.all([
        pairedChats(env, panel.slug),
        pairReady(env)
      ]);
      /* اگر ادمین خلاصه را برای این کارتابل خاموش کرده باشد، صفحه
         باید بگوید — وگرنه کاربر «وصل است» می‌بیند و هر روز صبح
         منتظرِ پیامی می‌ماند که هیچ‌وقت نمی‌آید. */
      return json({ ok: true, chats: chats.map(c => ({ kind: c.kind || '', chat: c.chat })),
                    bots: ready.bots || {}, off: !!((panel.digest || {}).off),
                    error: ready.error || '' });
    }
    if (m === 'POST') {
      /* کدِ تازه هر بار ساخته می‌شود، ولی نه بی‌حساب: هر کد ده دقیقه
         زنده است و ساختنِ پیاپی‌شان یعنی ردیف‌های بی‌مصرف در تنظیمات. */
      const rl = await rateLimit(env, `${panel.id}-dlink:` + clientIp(req), 12, 600);
      if (!rl.ok) return bad(waitMsg(rl.retry), 429);
      const r = await pairLinks(env, panel);
      if (!r.ok) return bad(r.error || 'فعلاً نشد.', 503);
      return json({ ok: true, links: r.links, ttl: r.ttl });
    }
    if (m === 'DELETE') {
      const url = new URL(req.url);
      const left = await unpair(env, panel.slug, url.searchParams.get('chat') || '');
      return json({ ok: true, left });
    }
  }

  if (!/^\/(shared|chat)-news$/.test(p)) {
    const seenKey = 'seen:' + panel.slug;
    const now = Date.now();
    const was = Number(await getSetting(env, seenKey, 0)) || 0;
    if (now - was > 5 * 60000) await setSetting(env, seenKey, now);
  }

  /* بخشی که ادمین بسته، حتی با نشستِ معتبر هم باز نمی‌شود. */
  {
    const f = featureOff(panel, p);
    if (f) return bad('این بخش برای شما بسته است. با مدیر سیستم تماس بگیرید.', 403);
  }

  /* ---------- کم‌کردنِ حجمِ فایل ----------
     کارِ اصلی این‌جا انجام می‌شود، نه در مرورگر. چرایش در
     src/squeeze.js نوشته شده: آن‌چه حجمِ یک فایلِ واقعی را گرفته —
     عکسِ emf داخلِ ورد، تصویرِ اسکنِ داخلِ PDF — چیزی است که مرورگر
     اصلاً نمی‌تواند بازش کند.

     فایل روی دیسکِ موقت می‌نشیند، کارش که تمام شد پاک می‌شود، و
     هیچ‌جا ثبت نمی‌شود: نه نامش، نه محتوایش. */
  if (p === '/squeeze/caps' && m === 'GET') {
    const cap = await squeezeTools();
    return json({ ok: true, ...cap, max: SQ_MAX });
  }

  if (p === '/squeeze' && m === 'POST') {
    /* سقفِ ساعتی هست تا یک تبِ گیرکرده، CPU سرور را تا شب نچرخاند. */
    const rl = await rateLimit(env, `${panel.id}-sq:` + clientIp(req), 120, 3600);
    if (!rl.ok) return bad('فشرده‌سازی‌های این ساعت زیاد شد. کمی بعد.', 429);

    const u = new URL(req.url);
    const ext = String(u.searchParams.get('ext') || '')
      .toLowerCase().replace(/[^a-z0-9]/g, '').slice(0, 5);
    const pre = String(u.searchParams.get('pre') || 'mid');
    const len = Number(req.headers.get('content-length') || 0);
    if (len > SQ_MAX)
      return bad('این فایل برای فشرده‌سازی روی سرور بزرگ است. سقف ' +
                 Math.round(SQ_MAX / 1048576) + ' مگابایت است.', 413);

    let bytes;
    try { bytes = new Uint8Array(await req.arrayBuffer()); }
    catch (e) { return bad('فایل کامل نرسید.', 400); }
    if (!bytes.length) return bad('فایلی نرسید.', 400);
    if (bytes.length > SQ_MAX)
      return bad('این فایل برای فشرده‌سازی روی سرور بزرگ است.', 413);

    const r = await squeeze(bytes, ext, pre);
    if (r && r.data)
      return new Response(r.data, { status: 200, headers: {
        'Content-Type': 'application/octet-stream',
        'Content-Length': String(r.data.length),
        'X-Squeeze': 'ok',
        'X-Squeeze-Kind': r.kind || '',
        'X-Squeeze-Ext': String(r.name || '').split('.').pop() || ext,
        'Cache-Control': 'no-store' } });
    return json({ ok: false, skip: (r && r.skip) || 'failed', kind: (r && r.kind) || '' });
  }

  /* ---------- بخش‌های مشترک ----------
     این‌ها دادهٔ این کارتابل نیستند؛ جدول‌هایی‌اند که ادمین بین چند
     کارتابل مشترک کرده. عضویت هر بار از سرور خوانده می‌شود، نه از
     چیزی که مرورگر ادعا می‌کند: اگر فردا ادمین کسی را بردارد، همان
     لحظه دستش کوتاه می‌شود.

     این مسیرها زیرِ featureOff نمی‌افتند، چون بخشِ مشترک اصلاً در
     فهرستِ بخش‌های همین کارتابل نیست که بشود خاموشش کرد؛ اگر عضو
     نباشی، عضو نیستی و همین. */
  if (p === '/shared' && m === 'GET')
    return json({ boxes: await boxesFor(env, panel.id) });

  /* یک درخواست برای همهٔ بخش‌ها. عمداً «/shared-news» است نه
     «/shared/news»: دومی را الگوی زیر به‌عنوان بخشی به نامِ news
     می‌گرفت و اگر روزی کسی بخشی با همین نام می‌ساخت، بی‌صدا
     سایه می‌افتاد رویش. */
  if (p === '/shared-news' && m === 'GET') {
    const since = Math.max(0, parseInt(new URL(req.url).searchParams.get('since'), 10) || 0);
    return json({ rows: await newsFor(env, panel.id, since), now: Date.now() });
  }

  const mShared = p.match(/^\/shared\/([a-z0-9][a-z0-9-]{1,30})(\/row|\/del)?$/);
  if (mShared) {
    const box = await getBox(env, mShared[1]);
    if (!box || !box.members.includes(panel.id))
      return bad('این بخش مالِ شما نیست.', 404);

    if (!mShared[2] && m === 'GET') {
      const since = Math.max(0, parseInt(new URL(req.url).searchParams.get('since'), 10) || 0);
      return json({ rows: await rowsSince(env, box.id, since), now: Date.now(),
                    title: box.title, type: box.type, cols: box.cols });
    }
    if (mShared[2] === '/row' && m === 'POST') {
      const r = await putRow(env, box, body.rid, body.v, panel.id);
      return r.error ? bad(r.error) : json(r);
    }
    if (mShared[2] === '/del' && m === 'POST') {
      const r = await killRow(env, box, body.rid, panel.id);
      return r.error ? bad(r.error) : json(r);
    }
  }

  /* ---------- گفت‌وگو ----------
     اتاق‌ها را ادمین می‌سازد، مثل بخش‌های مشترک. عضویت هر بار از سرور
     خوانده می‌شود، نه از چیزی که مرورگر ادعا می‌کند: اگر ادمین همین
     حالا کسی را از گروه بردارد، درخواستِ بعدی‌اش رد می‌شود. */
  if (p === '/chat' && m === 'GET')
    return json({ rooms: await roomsFor(env, panel.id), top: await chatTop(env) });

  if (p === '/chat-news' && m === 'GET') {
    const since = Math.max(0, parseInt(new URL(req.url).searchParams.get('since'), 10) || 0);
    const r = await chatNews(env, panel.id, since);
    /* فهرستِ اعضا در این مسیر به کار نمی‌آید و هر چند ثانیه تکرار
       می‌شود؛ فقط آن‌چه صفحه لازم دارد. */
    return json({ msgs: r.msgs, top: r.top,
                  rooms: r.rooms.map(x => ({ id: x.id, title: x.title })) });
  }

  const mChat = p.match(/^\/chat\/([a-z0-9][a-z0-9-]{1,30})(\/send|\/del)?$/);
  if (mChat) {
    const room = await getRoom(env, mChat[1]);
    if (!room || !room.members.includes(panel.id))
      return bad('این گفت‌وگو مالِ شما نیست.', 404);

    if (!mChat[2] && m === 'GET') {
      const u = new URL(req.url).searchParams;
      const since = parseInt(u.get('since'), 10);
      /* «since» که داده شده یعنی «بعد از این چه آمده؟»؛ نبودش یعنی
         اولین باز کردن، پس آخرین صفحهٔ گفت‌وگو. */
      const msgs = Number.isFinite(since) && since >= 0
        ? await msgsSince(env, room.id, since, 200)
        : await lastMsgs(env, room.id, 80);
      return json({ msgs, title: room.title });
    }
    if (mChat[2] === '/send' && m === 'POST') {
      const rl = await rateLimit(env, `${panel.id}-chat:` + panel.id, 60, 60);
      if (!rl.ok) return bad('کمی آرام‌تر — یک دقیقه صبر کنید.', 429);
      const r = await postMsg(env, room.id, panel.id, body.body);
      return r.error ? bad(r.error) : json(r);
    }
    if (mChat[2] === '/del' && m === 'POST') {
      const r = await killMsg(env, room.id, body.id, panel.id);
      return r.error ? bad(r.error) : json(r);
    }
  }

  /* ---------- بخش‌های به‌اشتراک‌گذاشته‌شدهٔ کارتابل‌های دیگر ----------
     این‌ها بخشِ مشترکِ ادمین‌ساخته نیستند؛ بخشِ خودِ کارتابلِ یک نفرِ
     دیگرند که ادمین با گروهِ ما به اشتراک گذاشته. داده همان‌جا می‌ماند
     و این مسیرها فقط یک پنجره به آن‌اند.

     عضویت هر بار از سرور خوانده می‌شود، نه از چیزی که مرورگر ادعا
     می‌کند: اگر ادمین همین حالا ما را از گروه بردارد، درخواستِ بعدی
     رد می‌شود. زیرِ featureOff هم نمی‌افتد، چون این بخش در فهرستِ
     بخش‌های کارتابلِ ما نیست که بشود خاموشش کرد.

     «/vshare» عمداً نامِ جداست و زیرِ «/shared» نرفته، تا الگویِ
     بخش‌های مشترک آن را به‌عنوان بخشی به نامِ vshare نگیرد. */
  if (p === '/vshare' && m === 'GET') {
    const mine = await myShares(env, panel);
    return json({ shares: mine.map(s => ({
      /* بخشی که فقط دیدنی است، حتی اگر ادمین «اجازهٔ تغییر» داده
         باشد: دادهٔ «مصرف اینترنت» در خودِ کارتابل نیست که بشود
         نوشتش. زیرنویسِ صفحه هم از همین می‌آید. */
      id: s.id, view: s.view, w: s.spec.readOnly ? false : !!s.w,
      org: s.org, orgPath: s.orgPath,
      owner: s.owner, ownerName: s.ownerName,
      label: s.spec.label, icon: s.spec.icon, cols: s.spec.cols
    })) });
  }

  const mV = p.match(/^\/vshare\/([a-z0-9]{6,16})(\/row|\/cell|\/del|\/move)?$/);
  if (mV) {
    const sh = (await myShares(env, panel)).find(x => x.id === mV[1]);
    if (!sh) return bad('این بخش مالِ شما نیست.', 404);
    const owner = await panelBySlug(env, sh.owner);
    if (!owner) return bad('کارتابلِ صاحبِ این بخش دیگر نیست.', 404);

    const d = await loadKartabl(env, owner);
    if (d.broken) return bad('دادهٔ این کارتابل روی سرور خوانده نشد.', 409);
    const rows = readViewRows(d, sh.spec);

    if (!mV[2] && m === 'GET')
      return json({ rows, rev: d.rev, updated: d.updated,
                    w: sh.spec.readOnly ? false : !!sh.w,
                    label: sh.spec.label, cols: sh.spec.cols,
                    owner: sh.owner, ownerName: sh.ownerName, orgPath: sh.orgPath });

    if (m !== 'POST') return bad('این درخواست را نمی‌شناسم.', 405);
    /* بخشی که فقط دیدنی است، از همین‌جا جواب رد می‌گیرد — حتی اگر
       ادمین اشتباهی «اجازهٔ تغییر» داده باشد. */
    if (sh.spec.readOnly) return bad('این بخش فقط دیدنی است.', 403);
    /* اجازهٔ نوشتن را فقط ادمین می‌دهد و این‌جا از دیتابیس خوانده
       می‌شود — نه از بدنهٔ درخواست. */
    if (!sh.w) return bad('این بخش را فقط می‌توانید ببینید.', 403);
    /* شمارهٔ ردیف شناسهٔ ثابتی نیست: اگر مالک بین خواندن و نوشتنِ ما
       ردیفی کم یا زیاد کرده، نوشتن روی ردیفِ اشتباهی می‌نشست. */
    const baseRev = Number(body.baseRev);
    if (!Number.isFinite(baseRev) || baseRev !== d.rev)
      return json({ conflict: true, rev: d.rev, updated: d.updated, rows }, REV_CONFLICT);

    let r;
    if (mV[2] === '/row')  r = addViewRow(rows, sh.spec, body.v);
    if (mV[2] === '/cell') r = editViewCell(rows, sh.spec, body.ix, body.k, body.v);
    if (mV[2] === '/del')  r = killViewRow(rows, body.ix);
    if (mV[2] === '/move') r = moveViewRow(rows, body.from, body.to);
    if (!r) return bad('این درخواست را نمی‌شناسم.', 405);
    if (r.error) return bad(r.error);

    const next = writeViewRows(d, sh.spec, r.rows);
    const w = await saveKartabl(env, owner, { state: next.state, db: next.db, baseRev: d.rev });
    if (w.conflict) return json({ conflict: true, rev: w.rev, updated: w.updated }, REV_CONFLICT);
    if (w.broken)  return bad('دادهٔ این کارتابل روی سرور خوانده نشد.', 409);
    return json({ ok: true, rows: r.rows, rev: w.rev, updated: w.updated });
  }

  /* گزارشِ Veeam برای خودِ صفحه. فقط خواندن — نوشتنش فقط از راهِ
     اسکریپت و با کلیدِ جداست. */
  /* گزارش خام ذخیره می‌شود و نتیجهٔ هر جاب همین‌جا، لحظهٔ خواندن،
     از روی اجراهایش درمی‌آید. چرا نه موقعِ ذخیره: آن وقت یک اصلاح در
     قاعدهٔ تطبیق، گزارشِ ذخیره‌شده را درست نمی‌کرد و باید منتظر
     ارسالِ بعدی می‌ماندیم. این‌طوری با همان update.sh، همان لحظه
     درست می‌شود. */
  if (p === '/veeam' && m === 'GET') {
    const rep = await getSetting(env, 'veeam:' + panel.slug, null);
    if (rep && Array.isArray(rep.jobs))
      rep.jobs = withSessionResults(rep.jobs, Array.isArray(rep.sessions) ? rep.sessions : []);
    return json({ report: rep });
  }

  /* ---------- پینگ ----------
     صفحه نمی‌تواند پینگ بگیرد، پس این‌جا می‌گیریم. یکی‌یکی، چون
     «پینگِ گروهی» در صفحه یعنی چند درخواستِ هم‌زمان و هر ردیف به
     محضِ رسیدن جوابش تازه می‌شود — بهتر از یک درخواستِ بزرگ که تا
     آخرین دستگاه هیچ خبری نمی‌دهد. */
  if (p === '/ping' && m === 'POST') {
    const host = String(body.host || '').trim();
    if (!okHost(host)) return bad('نشانی درست نیست', 400);
    const raw = body.port;
    const port = (raw === '' || raw === null || raw === undefined) ? 0 : parseInt(raw, 10);
    if (port && !okPort(port)) return bad('پورت درست نیست', 400);
    return json(await probe(host, port, 2500));
  }

  /* ---------- پورت‌چکر ----------
     «این پورت از بیرون باز است یا نه؟» — همان کاری که سایت‌های
     port checker می‌کنند، از روی سرورِ خودمان. چون سرورِ ما بیرونِ
     شبکهٔ شماست، جوابش دقیقاً همان چیزی است که دنیا می‌بیند.

     فقط با کلیکِ آدم کار می‌کند و سقف دارد: حداکثر سی‌ودو پورت در
     هر بار، و شمارش هم محدود است. جاروکردنِ یک شبکه کارِ این نیست. */
  if (p === '/portcheck' && m === 'POST') {
    const rl = await rateLimit(env, `${panel.id}-pc:` + clientIp(req), 120, 3600);
    if (!rl.ok) return bad('بررسی‌های زیادی پشتِ هم. کمی بعد.', 429);
    const host = String(body.host || '').trim();
    if (!okHost(host)) return bad('نشانی درست نیست', 400);
    const ports = Array.isArray(body.ports) ? body.ports : parsePorts(body.ports);
    if (!ports.length) return bad('پورتی برای بررسی ننوشته‌اید', 400);
    const r = await manyPorts(host, ports, { ms: 1800, wide: 12 });
    if (!r.ok) return bad(r.error, 400);
    return json({ ...r, max: MAX_PORTS });
  }

  /* نشانیِ خودِ کاربر، همان‌طور که سرور می‌بیندش: نقطهٔ شروعِ
     پورت‌چکر، چون آدم معمولاً می‌خواهد پورت‌های خودش را ببیند. */
  if (p === '/myip' && m === 'GET') return json({ ip: clientIp(req) });

  /* تلنتِ زنده: هرچه دستگاه می‌گوید، همان لحظه می‌رسد.
     «X-Accel-Buffering: no» برای پروکسی‌هایی است که وگرنه تا پایانِ
     پاسخ همه‌چیز را نگه می‌دارند — و آن‌وقت «زنده» بودنش از بین
     می‌رفت. */
  if (p === '/telnet/live' && m === 'POST') {
    const host = String(body.host || '').trim();
    if (!okHost(host)) return bad('نشانی درست نیست', 400);
    const port = parseInt(body.port, 10);
    if (!okPort(port)) return bad('پورت درست نیست', 400);
    return new Response(telnetStream(host, port, body.send, { idle: 12000 }), {
      headers: { 'Content-Type': 'text/plain; charset=utf-8',
                 'Cache-Control': 'no-store', 'X-Robots-Tag': 'noindex',
                 'X-Accel-Buffering': 'no' }
    });
  }

  /* تلنت: یک رفت‌وبرگشت، نه یک پایانهٔ زنده. */
  if (p === '/telnet' && m === 'POST') {
    const host = String(body.host || '').trim();
    if (!okHost(host)) return bad('نشانی درست نیست', 400);
    const port = parseInt(body.port, 10);
    if (!okPort(port)) return bad('پورت درست نیست', 400);
    return json(await telnet(host, port, body.send, 2500));
  }

  if (p === '/state' && m === 'GET') {
    const d = await loadKartabl(env, panel);
    return json({ state: d.state, db: d.db, rev: d.rev, updated: d.updated });
  }

  /* ---------- پیوستِ فایل ----------
     «ref» شناسهٔ همان ردیفِ چک‌لیست یا برنامهٔ روزانه است که خودِ
     صفحه می‌سازد — شمارهٔ ردیف به‌کار نمی‌آید، چون با افزودن و حذف
     جابه‌جا می‌شود و پیوست می‌افتاد روی ردیفِ دیگری. */
  if (p === '/files' && m === 'GET') {
    const qs = new URL(req.url).searchParams;
    const ref = qs.get('ref') || '';
    if (ref) return json({ files: await listFiles(env, panel.slug, ref) });
    /* فقط نام‌ها: جست‌وجوی سراسری با همین یک درخواست پیوست‌ها را هم
       می‌گردد، بی‌آنکه خودِ فایل‌ها جابه‌جا شوند. */
    if (qs.get('names')) return json({ items: await fileNames(env, panel.slug) });
    /* بی‌ref: فقط شمارشِ هر ردیف، برای نشانِ 📎 روی جدول */
    const rows = await filesOfPlanner(env, panel.slug);
    const counts = {};
    rows.forEach(r => { counts[r.ref] = Number(r.n) || 0; });
    return json({ counts, used: await usedBytes(env, panel.slug), limits: FILE_LIMITS });
  }

  if (p === '/files' && m === 'POST') {
    const r = await putFile(env, panel.slug, {
      ref: body.ref, name: body.name, type: body.type, data: body.data });
    if (r.error) return bad(r.error, 400);
    return json(r);
  }

  if (p.startsWith('/files/') && m === 'GET') {
    const f = await getFile(env, panel.slug, p.slice(7));
    if (!f) return bad('پیدا نشد.', 404);
    /* همیشه «پیوست»: هیچ فایلی روی این دامنه باز نمی‌شود، حتی اگر
       نوعش بازشدنی باشد. */
    return new Response(f.bytes, { headers: {
      'Content-Type': f.type || 'application/octet-stream',
      'Content-Length': String(f.size),
      'Content-Disposition': 'attachment; filename*=UTF-8\'\'' + encodeURIComponent(f.name),
      'Cache-Control': 'private, max-age=600',
      'X-Content-Type-Options': 'nosniff',
      'X-Robots-Tag': 'noindex' } });
  }

  if (p.startsWith('/files/') && m === 'DELETE') {
    const r = await delFile(env, panel.slug, p.slice(7));
    if (r.error) return bad(r.error, r.status || 400);
    return json(r);
  }

  /* ---------- یادآورِ وقتی برنامه بسته است ----------
     صفحه صف را می‌سازد (فقط خودش می‌تواند تاریخ‌های شمسی و صندوقِ
     رمزشده را بخواند) و سرور هر دقیقه سررسیده‌ها را می‌فرستد. */
  if (p === '/push/key' && m === 'GET')
    return json({ key: await pushKey(env), subs: await subCount(env, panel.slug) });

  if (p === '/push/subscribe' && m === 'POST') {
    const r = await addSub(env, panel.slug, body.sub || body);
    if (r.error) return bad(r.error, 400);
    return json(r);
  }

  if (p === '/push/unsubscribe' && m === 'POST')
    return json(await dropSub(env, panel.slug, body.endpoint));

  if (p === '/reminders' && (m === 'PUT' || m === 'POST'))
    return json(await setQueue(env, panel.slug, body.items));

  if (p === '/reminders/due' && m === 'GET')
    return json({ due: await dueFor(env, panel.slug) });

  /* ---------- قیمتِ بازار ----------
     هیچ‌چیز در پس‌زمینه نمی‌دود: فقط وقتی صفحه‌ای باز است و پرسیده،
     یک درخواست بیرون می‌رود — و آن هم کش می‌شود، پس تعدادِ کاربر
     فشارِ بیرونی را زیاد نمی‌کند. (توضیحِ کامل در src/rates.js) */
  if (p === '/rates' && m === 'GET') {
    /* «تا کِی قیمتِ کهنه هنوز به درد می‌خورد» قضاوتِ کسی است که با آن
       عدد کار می‌کند. پس از تنظیماتِ پنل می‌آید، نه از کد. */
    let staleMs;
    try {
      const st = (await getSetting(env, 'sltechSite', {})) || {};
      if (st.ratesStaleHours !== undefined) staleMs = Number(st.ratesStaleHours) * 3600000;
    } catch (e) { }
    const r = await getRates(new URL(req.url).searchParams.get('force') === '1', staleMs);
    /* فید مالِ ما نیست و روزی شکلش عوض می‌شود. تا امروز فقط بخش خطا
       می‌داد و کسی خبردار نمی‌شد جز وقتی کاربر بگوید. حالا همان زنگی
       که خطاهای سرور از آن می‌روند این را هم می‌برد — ساعتی یک بار،
       نه بیشتر (سقفش داخلِ خودِ rates.js است). */
    if (r.alarm) { try { await botMessage(env, r.alarm); } catch (e) { } }
    if (!r.ok) return bad(r.error, 503);
    delete r.alarm;
    return json(r);
  }

  /* خبرِ تغییرها — فقط آن‌هایی که ادمین فرستاده. متنش یکی است برای
     همه و هیچ‌چیزِ این کارتابل در آن نیست. */
  if (p === '/news' && m === 'GET')
    return json({ news: await releaseNews(env) });

  if (p === '/state' && (m === 'PUT' || m === 'POST')) {
    if (body.state === undefined && body.db === undefined) return bad('داده‌ای نیامد.');
    /* نمایشی: وانمود می‌کنیم ذخیره شد. رد کردنش یعنی صفحه مدام
       «ذخیره نشد» بدهد و دمو شکسته به‌نظر برسد؛ این‌طور هرکس داخلش
       کار می‌کند و چیزی هم جایی نمی‌ماند. */
    if (isDemo(panel))
      return json({ ok: true, demo: true, rev: (Number(body.baseRev) || 0) + 1, updated: Date.now() });
    const r = await saveKartabl(env, panel, { state: body.state, db: body.db,
                                              baseRev: body.baseRev, force: !!body.force });
    if (r.conflict) return json({ conflict: true, rev: r.rev, updated: r.updated }, REV_CONFLICT);
    /* ردیفِ ناخوانا روی سرور: نوشتن رویش قفل است تا آدم خبردار شود */
    if (r.broken) return json({ broken: r.broken, rev: r.rev, updated: r.updated }, REV_CONFLICT);
    /* نوشتنِ ویرانگر: رد نمی‌شود، ولی بی‌صدا هم انجام نمی‌شود */
    if (r.loss) return json({ loss: r.loss, kind: r.kind, rev: r.rev, updated: r.updated }, REV_CONFLICT);
    /* حجم فقط وقتی برمی‌گردد که از آستانه گذشته باشد: جوابِ هر ذخیره
       نباید یک عددِ بی‌مصرف با خودش ببرد. */
    return json({ ok: true, rev: r.rev, updated: r.updated,
                  big: (r.bytes && r.bytes > STATE_WARN) ? r.bytes : undefined });
  }

  /* ---------- دستیار هوشمند ----------
     پشتِ همان قفلِ ورود است، و متنِ داده‌هایی که به مدل می‌رود را خودِ سرور
     از روی دادهٔ همین کارتابل می‌سازد — نه از چیزی که مرورگر فرستاده. پس
     دستیارِ یک کارتابل به دادهٔ آن دو تای دیگر نمی‌رسد، حتی اگر کسی بدنهٔ
     درخواست را دست‌کاری کند. تنها چیزی که از مرورگر می‌گیریم تاریخِ امروز
     است (برای تشخیص سررسیدگذشته) و آن هم اول شکلش بررسی می‌شود. */
  if (p === '/ai' && m === 'POST') {
    const rl = await rateLimit(env, `${panel.id}-ai:` + clientIp(req), 80, 3600);
    if (!rl.ok) return bad('سؤال‌ها زیاد شد. کمی بعد دوباره بپرسید.', 429);
    const today = /^\d{4}\/\d{2}\/\d{2}$/.test(String(body.today || '')) ? String(body.today) : '';
    const claudeKey = await getSetting(env, AI_KEY_SETTING, '');
    const d = await loadKartabl(env, panel);
    /* کلاد متنِ کامل را می‌گیرد. مدل‌های رایگان فقط وقتی سؤال به کارتابل
       می‌خورد، وگرنه جدول‌ها حواسشان را از سؤال پرت می‌کند. */
    const detail = !!claudeKey || looksPlannerRelated(body.messages, panel.kind);
    const ctx = buildAiContext(panel, d.state, d.db, today, detail);
    const r = await askKartablAI(env, panel, body.messages, ctx, { claudeKey });
    return r.ok ? json({ reply: r.reply, model: r.model, via: r.via }) : bad(r.error, r.status || 502);
  }

  /* ---------- نسخه‌های قبلی ----------
     پیش از هر بازنویسی یک عکس از نسخهٔ قبلی نگه داشته می‌شود؛ این دو
     مسیر همان‌ها را نشان می‌دهند و برمی‌گردانند. */
  if (p === '/state/history' && m === 'GET')
    return json({ items: await listKartablHistory(env, panel) });

  /* ---------- چه چیزی عوض شد؟ ----------
     همان عکس‌ها، ردیف‌به‌ردیف. id عکسی است که می‌خواهیم بدانیم تا
     نسخهٔ بعدی چه بر سرش آمده؛ id=0 یعنی «از تازه‌ترین عکس تا همین
     حالا». */
  /* ---------- روشن و خاموش کردنِ تأیید دو مرحله‌ای ----------
     روشن‌کردن یک پیامِ آزمایشی می‌فرستد و فقط اگر *رسید* روشن می‌شود.
     همان قاعدهٔ «فراموشی رمز»: اول پیام، بعد تغییر. بی این، کسی که
     ربات را درست وصل نکرده در را روی خودش قفل می‌کرد. */
  if (p === '/tfa' && m === 'GET') {
    const chats = (await pairedChats(env, panel.slug))
      .filter(c => (c.kind === 'bale' ? 'bale' : 'telegram') === TFA_CHAN);
    return json({ ok: true,
      on: !!(await getSetting(env, tfaKey(panel), 0)),
      can: chats.length > 0,
      chan: TFA_CHAN });
  }

  if (p === '/tfa' && m === 'POST') {
    const want = !!body.on;
    if (!want) {
      await setSetting(env, tfaKey(panel), 0);
      return json({ ok: true, on: false });
    }
    if (await getSetting(env, tfaKey(panel), 0)) return json({ ok: true, on: true });

    const rl = await rateLimit(env, `${panel.id}-tfaset:` + clientIp(req), 8, 900);
    if (!rl.ok) return bad(waitMsg(rl.retry), 429);

    const sent = await pairedMessage(env, panel.slug,
      'تأیید دو مرحله‌ای برای ' + panel.title + ' روشن شد.\n\n' +
      'از این به بعد بعد از رمز، یک کدِ شش‌رقمی همین‌جا می‌آید.\n' +
      'این پیامِ آزمایشی است تا مطمئن شویم پیام‌ها می‌رسند؛ اگر نمی‌رسید، ' +
      'روشن نمی‌شد.', TFA_CHAN);
    if (!sent.ok)
      return bad('پیامِ آزمایشی نرسید، پس روشن هم نشد: ' + sent.error, 502);

    await setSetting(env, tfaKey(panel), 1);
    return json({ ok: true, on: true, to: sent.to });
  }

  if (p === '/state/diff' && m === 'GET') {
    const dq = new URL(req.url).searchParams;
    const id = parseInt(dq.get('id') || '0', 10) || 0;
    const r = await kartablDiff(env, panel, id);
    return r.ok ? json(r) : bad(r.error, 404);
  }

  if (p === '/state/restore' && m === 'POST') {
    const id = parseInt(body.id, 10);
    if (!id) return bad('کدام نسخه؟');
    const r = await restoreKartablSnapshot(env, panel, id,
      String(body.month || '').slice(0, 40));
    return r.ok ? json(r) : bad(r.error, 400);
  }

  /* عوض کردن رمز — رمز فعلی لازم است، و همهٔ نشست‌های دیگر بسته می‌شوند */
  if (p === '/password' && m === 'POST') {
    const stored = await getSetting(env, panel.keys.pass, '');
    const check = await checkPassword(String(body.current || ''), stored);
    if (!check.ok) return bad(check.status === 401 ? 'رمز فعلی درست نیست.' : check.error, check.status);
    const next = String(body.next || '');
    if (next.length < 8) return bad('رمز تازه باید دست‌کم ۸ کاراکتر باشد.');
    await setSetting(env, panel.keys.pass, await hashPassword(next));
    await setSetting(env, panel.keys.gen, (await getSetting(env, panel.keys.gen, 1)) + 1);
    /* نشست خودِ این مرورگر با نسل تازه دوباره ساخته می‌شود تا کاربر
       وسط کار بیرون نیفتد؛ بقیه باید دوباره وارد شوند. */
    return json({ ok: true }, 200,
      { 'Set-Cookie': cookieHeader(panel, await makeSession(env, panel, 30, req), 30) });
  }

  /* ---------- کلیدِ اضطراریِ ادمین ----------
     ادمین یک جفت کلید دارد: عمومی روی سرور و خصوصی هم روی سرور ولی
     قفل‌شده با عبارتی که فقط در مرورگرِ خودش تایپ می‌شود. این‌جا
     مرورگرِ کاربر کلیدِ عمومی را می‌گیرد، رمزِ دیتای شخصی‌اش را با آن
     می‌پیچد و بستهٔ پیچیده را پس می‌فرستد.

     نتیجه‌اش این است: سرور هر دو تکه را دارد و باز هم نمی‌تواند بخواند؛
     ادمین با رمزِ خودش می‌تواند. */
  /* «fp» نشانهٔ کلیدِ عمومیِ فعلی است — تکه‌ای از خودِ کلید، نه چیزی
     محرمانه. کارش فقط این است که مرورگرِ کاربر بفهمد پاکتی که قبلاً
     سپرده با همین کلید پیچیده شده یا با کلیدِ قبلیِ ادمین. اگر ادمین
     کلید را عوض کرده باشد، پاکتِ قدیمی به کارِ کسی نمی‌آید و باید
     تازه شود. */
  if (p === '/escrow-pub' && m === 'GET') {
    const pub = await getSetting(env, 'vaultEscrowPub', null);
    const mine = await getSetting(env, 'escrow:' + panel.slug, null);
    return json({ ok: true, pub, fp: pubFingerprint(pub),
                  mine: mine ? { at: Number(mine.at) || 0, fp: String(mine.fp || '') } : null });
  }

  if (p === '/escrow' && m === 'POST') {
    if (!body.bundle || !body.bundle.cipher) return bad('بستهٔ کلید ناقص است.');
    await setSetting(env, 'escrow:' + panel.slug, {
      cipher: String(body.bundle.cipher),
      at: Number(body.bundle.at) || Date.now(),
      fp: String(body.bundle.fp || '').slice(0, 64)
    });
    return json({ ok: true });
  }

  /* ---------- کد بازیابیِ «دیتای شخصی» ----------
     این بخش سمتِ مرورگر رمز می‌شود و کلیدش هیچ‌وقت به سرور نمی‌رسد، پس
     برخلافِ رمزِ ورود، سرور نمی‌تواند رمزِ تازه بسازد — هر رمزِ تازه‌ای
     فقط یک صندوقِ خالی باز می‌کند.

     راهِ بازیابی این است: مرورگر یک کد می‌سازد، رمزِ فعلی را با همان کد
     قفل می‌کند، و پاکتِ قفل‌شده کنار بقیهٔ داده می‌ماند. کارِ سرور فقط
     همین است که کد را یک بار به تلگرام برساند — نه می‌سازدش نه نگهش
     می‌دارد. یعنی کسی که به دادهٔ سرور برسد پاکت را دارد ولی کلیدش را نه. */
  if (p === '/vault/recovery' && m === 'POST') {
    const rl = await rateLimit(env, `${panel.id}-vaultrec:` + clientIp(req), 10, 3600);
    if (!rl.ok) return bad('درخواست‌ها زیاد شد. یک ساعت دیگر.', 429);
    const code = String(body.code || '').trim();
    /* کد داخل پیامِ HTMLی تلگرام می‌نشیند، پس فقط همین حروف اجازه دارند */
    if (!/^[A-Za-z0-9-]{8,64}$/.test(code)) return bad('کد بازیابی خوانا نیست.');
    if (!(await botsReady(env)))
      return bad('ربات به کارتابل وصل نیست، پس جایی برای فرستادن کد نیست.', 503);
    const sent = await botMessage(env,
      `🔐 <b>کد بازیابیِ دیتای شخصی — ${panel.title}</b>\n\n` +
      `<code>${code}</code>\n\n` +
      `این کد جایگزینِ رمز نیست. فقط اگر رمزِ «دیتای شخصی» را فراموش کردید، ` +
      `با همین کد باز می‌شود و داده‌ها سرِ جایشان می‌مانند.\n` +
      `این پیام را پاک نکنید. اگر قبلاً کدی داشتید، آن یکی دیگر کار نمی‌کند.`);
    if (!sent.ok) return bad('به ربات نرسید: ' + sent.error, 502);
    /* مقصد هم برمی‌گردد: صفحه باید بگوید کد کجا رفته. تا امروز
       می‌گفت «در تلگرام ببین» — و روزی که تلگرام از تنظیمات برداشته
       شد، همان جمله آدم را دنبالِ نخودِ سیاه می‌فرستاد. */
    return json({ ok: true, to: sent.to || [] });
  }

  /* ---------- انتخابِ سرویسِ دستیار ----------
     کلید مثل توکنِ ربات در تنظیماتِ دیتابیس می‌نشیند، نه در مخزن گیت‌هاب.
     خودِ کلید هیچ‌وقت به مرورگر برنگردانده نمی‌شود؛ فقط چند حرف اولش تا
     معلوم باشد کدام کلید نشسته. */
  if (p === '/ai/settings' && m === 'GET') {
    const key = await getSetting(env, AI_KEY_SETTING, '');
    return json({
      provider: key ? 'claude' : 'workers-ai',
      model: key ? CLAUDE_MODEL : 'Workers AI (رایگان)',
      hint: key ? key.slice(0, 11) + '…' + key.slice(-4) : ''
    });
  }

  if (p === '/ai/settings' && m === 'POST') {
    const key = String(body.key || '').trim();
    if (!key) {
      await setSetting(env, AI_KEY_SETTING, '');
      return json({ ok: true, provider: 'workers-ai', model: 'Workers AI (رایگان)', hint: '' });
    }
    if (!/^sk-ant-\S{20,}$/.test(key)) return bad('این شکلِ کلید آنتروپیک نیست.');
    /* همان‌جا امتحانش می‌کنیم، وگرنه کلیدِ غلط تا اولین سؤال معلوم نمی‌شود */
    const t = await askKartablAI(env, panel, [{ role: 'user', content: 'فقط بنویس: باشد' }],
      'آزمایشِ کلید است؛ داده‌ای لازم نیست.', { claudeKey: key });
    if (!t.ok) return bad(t.error, 502);
    await setSetting(env, AI_KEY_SETTING, key);
    return json({ ok: true, provider: 'claude', model: CLAUDE_MODEL,
                  hint: key.slice(0, 11) + '…' + key.slice(-4) });
  }

  /* تنظیمات ربات و پشتیبان */
  if (p === '/backup/settings' && m === 'GET') {
    const { token, chat } = await kartablBot(env);
    let botName = '';
    if (token) {
      try {
        const d = await (await fetch(`${TG(token)}/getMe`)).json();
        botName = d.ok ? d.result.username : '';
      } catch (e) { /* اینترنت نبود — فقط اسم ربات را نشان نمی‌دهیم */ }
    }
    return json({ hasToken: !!token, botName, chat: chat || '',
                  last: await getSetting(env, panel.keys.last, null) });
  }

  if (p === '/backup/settings' && m === 'POST') {
    const token = String(body.token || '').trim();
    if (!token) return bad('توکن خالی است.');
    if (!/^\d+:[\w-]{20,}$/.test(token)) return bad('این شکلِ توکن ربات تلگرام نیست.');
    let d;
    try { d = await (await fetch(`${TG(token)}/getMe`)).json(); }
    catch (e) { return bad('به تلگرام نرسیدم: ' + e.message, 502); }
    if (!d.ok) return bad('تلگرام این توکن را نپذیرفت.', 400);
    await setSetting(env, 'kartablBotToken', token);
    return json({ ok: true, botName: d.result.username });
  }

  /* پیدا کردن شناسهٔ گفتگو: بعد از اینکه در ربات /start زد */
  if (p === '/backup/connect' && m === 'POST') {
    const { token } = await kartablBot(env);
    if (!token) return bad('اول توکن ربات را بگذارید.');
    let d;
    try { d = await (await fetch(`${TG(token)}/getUpdates?limit=20`)).json(); }
    catch (e) { return bad('به تلگرام نرسیدم: ' + e.message, 502); }
    if (!d.ok) return bad(d.description || 'تلگرام جواب نداد.', 502);
    const chats = [];
    for (const u of d.result || []) {
      const c = u.message?.chat || u.channel_post?.chat;
      if (c && !chats.find(x => x.id === c.id))
        chats.push({ id: c.id, name: [c.first_name, c.last_name].filter(Boolean).join(' ')
                     || c.title || c.username || String(c.id) });
    }
    if (!chats.length) return bad('هنوز پیامی به ربات نرسیده. در تلگرام ربات را باز کنید و /start بزنید، بعد دوباره همین دکمه را بزنید.', 404);
    const pick = chats[chats.length - 1];
    await setSetting(env, 'kartablChatId', String(pick.id));
    try {
      await fetch(`${TG(token)}/sendMessage`, { method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ chat_id: pick.id,
          text: `✅ ${panel.title} به این گفتگو وصل شد. از امشب هر شب پشتیبان کامل همین‌جا می‌آید.` }) });
    } catch (e) { /* پیام خوش‌آمد اختیاری است */ }
    return json({ ok: true, chat: String(pick.id), name: pick.name, found: chats.length });
  }

  if (p === '/backup/now' && m === 'POST') {
    const rl = await rateLimit(env, `${panel.id}-backup:` + clientIp(req), 6, 3600);
    if (!rl.ok) return bad('فعلاً بس است. یک ساعت دیگر.', 429);
    const r = await sendKartablBackup(env, req, panel, 'دستی');
    return r.ok ? json(r) : bad(r.error, 502);
  }

  /* گرفتن همان زیپ مستقیم از مرورگر */
  if (p === '/backup/download' && m === 'GET') {
    const { zip, name } = await buildKartablBackup(env, req, panel);
    return new Response(zip, { headers: {
      'Content-Type': 'application/zip',
      'Content-Disposition': `attachment; filename*=UTF-8''${encodeURIComponent(name)}`,
      'Cache-Control': 'no-store', 'X-Robots-Tag': 'noindex' } });
  }

  return bad('این مسیر کارتابل وجود ندارد.', 404);
}

/* همان‌جایی که بود صادر می‌شود، تا جای دیگری عوض نشود. */
export { hashPassword, checkPassword, newPassword };
```


<a id="srcmultipartjs"></a>
## `src/multipart.js`

```js
/* ==================== بدنهٔ multipart، دستی ====================

   چرا دستی و نه FormData؟

   پشتیبانِ تلگرام با «fetch failed» می‌افتاد در حالی که همان فایل با
   curl از همان رله و همان توکن در دو ثانیه می‌رفت. تفاوت در خودِ
   بدنه بود: fetch وقتی FormData می‌گیرد، بدنه را به‌صورت جریانِ
   تکه‌تکه (Transfer-Encoding: chunked) می‌فرستد و طولش را از پیش
   نمی‌گوید. curl بدنه را یک‌جا با Content-Length می‌فرستد.

   بعضی واسطه‌ها — و رلهٔ ما یکی‌شان است — با بدنهٔ تکه‌تکهٔ چندمگابایتی
   کنار نمی‌آیند و وسطِ کار ارتباط را می‌بندند. سمتِ ما این‌طور دیده
   می‌شود: «fetch failed» و هیچ توضیحِ دیگری.

   این‌جا بدنه را خودمان می‌سازیم: یک Buffer کامل، با مرزِ مشخص و
   طولِ معلوم. برای فایلِ چند مگابایتی که از قبل در حافظه است، هیچ
   چیزی از دست نمی‌رود — زیپ همین حالا هم یک Uint8Array در حافظه است.

   اگر روزی فایل‌ها آن‌قدر بزرگ شدند که یک‌جا در حافظه جا نشوند، آن
   وقت راهِ درست جریانِ واقعی است، نه برگشتن به FormData. */

const CRLF = '\r\n';

/* نامِ فایل در هدر: فقط ASCII. نامِ غیرلاتین را بعضی سرورها نمی‌پذیرند
   و بعضی به‌هم‌ریخته ثبت می‌کنند. نامِ زیپ‌های ما لاتین است، ولی این
   محافظ می‌ماند چون هزینه‌ای ندارد. */
const safeName = n => String(n || 'file')
  .replace(/[\r\n"\\]/g, '')
  .replace(/[^\x20-\x7E]/g, '_') || 'file';

/* fields: شیء از نام→مقدارِ متنی.
   file:   { field, name, type, data }  — data یک Uint8Array/Buffer.
   خروجی:  { body, headers } آمادهٔ fetch. */
export function multipart(fields, file) {
  const boundary = '----sltech' + Date.now().toString(36) +
    Math.random().toString(36).slice(2, 10);
  const head = [];

  for (const [k, v] of Object.entries(fields || {})) {
    if (v == null) continue;
    head.push(
      '--' + boundary + CRLF +
      'Content-Disposition: form-data; name="' + k + '"' + CRLF + CRLF +
      String(v) + CRLF
    );
  }

  const pre = Buffer.from(head.join('') +
    '--' + boundary + CRLF +
    'Content-Disposition: form-data; name="' + file.field + '"; ' +
      'filename="' + safeName(file.name) + '"' + CRLF +
    'Content-Type: ' + (file.type || 'application/octet-stream') + CRLF + CRLF,
    'utf8');
  const post = Buffer.from(CRLF + '--' + boundary + '--' + CRLF, 'utf8');
  const body = Buffer.concat([pre, Buffer.from(file.data), post]);

  return {
    body,
    headers: {
      'Content-Type': 'multipart/form-data; boundary=' + boundary,
      /* همین سطر تمامِ ماجراست: طولِ معلوم، نه بدنهٔ تکه‌تکه. */
      'Content-Length': String(body.length)
    }
  };
}
```


<a id="srcnewsjs"></a>
## `src/news.js`

```js
/* ==================== خبرِ تغییرها ====================
   هر بخشِ تازه‌ای که به کارتابل اضافه می‌شد، تا وقتی کسی اتفاقی
   نمی‌دیدش کشف نمی‌شد. آدم‌ها هم که معمولاً نوارِ کنار را از بالا تا
   پایین نمی‌خوانند؛ کارشان را می‌کنند و می‌روند.

   حالا هر تغییر یک خبر است. ولی خبر خودش نمی‌رود:

   یک) متنِ خبر همین‌جا در کد می‌نشیند (RELEASES) و با هر استقرار، هر
   کدام که تازه باشد به‌شکلِ «پیش‌نویس» در پنلِ ادمین ظاهر می‌شود. پس
   هیچ خبری بی‌آنکه آدمی دیده باشدش به کسی نمی‌رسد.

   دو) ادمین می‌تواند متنش را عوض کند، یا خبرِ از خودش بنویسد، و تا
   «ارسال به همه» را نزند هیچ کاربری نمی‌بیندش. این همان چیزی است که
   خواسته شده بود: اول پنلِ ادمین، بعد بقیه.

   سه) فرستادن یعنی «در کارتابلشان دیده شود» — زنگوله و یک پنجرهٔ
   «تازه چه خبر؟». اعلانِ گوشی جداست و تیکِ خودش را دارد: هر تغییرِ
   کوچکی ارزشِ لرزاندنِ گوشیِ کسی را ندارد. */

const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

/* ---------- خودِ تغییرها ----------
   تازه‌ترین بالا. «ver» شناسه است و باید یکتا بماند: اگر عوضش کنید،
   همان خبر دوباره به‌شکلِ پیش‌نویس برمی‌گردد. */
export const RELEASES = [
  { ver: '1405.07-cal', icon: '📆', title: 'تقویم آمد',
    body: 'یک بخشِ تازه در نوارِ کنار: کارهای هر روز روی تقویمِ ماه، تعطیلی‌ها به‌رنگ، ' +
          'و برای هر روز می‌شود یادداشت گذاشت. هر ماه هم رنگِ خودش را دارد.' },
  { ver: '1405.07-remind', icon: '🔔', title: 'یادآور، حتی وقتی برنامه بسته است',
    body: 'تا حالا یادآورها فقط وقتی می‌آمدند که کارتابل باز بود. حالا از ' +
          '«تنظیمات ← یادآور» که روشنش کنید، مهلت‌ها و یادآورها به گوشی‌تان می‌رسند.' },
  { ver: '1405.07-files', icon: '📎', title: 'پیوستِ فایل سرِ هر ردیف',
    body: 'عکسِ فاکتور، رسید یا هر فایلی را می‌شود به خودِ ردیفِ چک‌لیست یا برنامهٔ روزانه چسباند.' },
  { ver: '1405.07-find', icon: '🔍', title: 'جست‌وجوی سراسری',
    body: 'با Ctrl+K یا ذره‌بینِ نوارِ بالا، بینِ همهٔ ماه‌ها و جدول‌ها بگردید.' },
  { ver: '1405.07-repeat', icon: '🔁', title: 'وظیفه‌های تکرارشونده',
    body: 'ستونِ 🔁 در چک‌لیست: هر وظیفه‌ای که تیک داشته باشد، ماهِ بعد خودش می‌آید.' }
];

let ready = false;
export async function ensureNews(env) {
  if (ready) return;
  await env.DB.batch([
    env.DB.prepare(`CREATE TABLE IF NOT EXISTS news (
      id      TEXT PRIMARY KEY,
      ver     TEXT NOT NULL DEFAULT '',
      icon    TEXT NOT NULL DEFAULT '',
      title   TEXT NOT NULL DEFAULT '',
      body    TEXT NOT NULL DEFAULT '',
      created INTEGER NOT NULL DEFAULT 0,
      status  TEXT NOT NULL DEFAULT 'draft',
      sent_at INTEGER NOT NULL DEFAULT 0
    )`),
    env.DB.prepare('CREATE INDEX IF NOT EXISTS news_status ON news(status, sent_at)')
  ]);
  ready = true;
  /* تغییرهای تازه، به‌شکلِ پیش‌نویس. ترتیب برعکس می‌رود تا تازه‌ترین
     بزرگ‌ترین created را بگیرد و بالای فهرست بنشیند. */
  const now = Date.now();
  for (let i = RELEASES.length - 1; i >= 0; i--) {
    const r = RELEASES[i];
    const id = 'rel:' + r.ver;
    const has = await one(env, 'SELECT id FROM news WHERE id=?', id);
    if (has) continue;
    await run(env,
      'INSERT INTO news(id,ver,icon,title,body,created,status,sent_at) VALUES(?,?,?,?,?,?,?,0)',
      id, r.ver, r.icon || '', r.title || '', r.body || '',
      now - i * 1000, 'draft');
  }
}

const clean = (s, n) => String(s == null ? '' : s).replace(/\s+/g, ' ').trim().slice(0, n);

export async function listNews(env) {
  await ensureNews(env);
  return await all(env,
    'SELECT id,ver,icon,title,body,created,status,sent_at FROM news ORDER BY created DESC LIMIT 60');
}

export async function saveNews(env, id, data) {
  await ensureNews(env);
  const title = clean(data.title, 90);
  const bodyT = clean(data.body, 700);
  if (!title) return { error: 'عنوان لازم است.' };
  if (id) {
    const row = await one(env, 'SELECT id FROM news WHERE id=?', id);
    if (!row) return { error: 'این خبر پیدا نشد.' };
    await run(env, 'UPDATE news SET icon=?, title=?, body=? WHERE id=?',
      clean(data.icon, 8), title, bodyT, id);
    return { ok: true, id };
  }
  const nid = 'own:' + Math.random().toString(36).slice(2, 10) + Date.now().toString(36);
  await run(env,
    'INSERT INTO news(id,ver,icon,title,body,created,status,sent_at) VALUES(?,?,?,?,?,?,?,0)',
    nid, '', clean(data.icon, 8) || '📣', title, bodyT, Date.now(), 'draft');
  return { ok: true, id: nid, created: true };
}

/* فرستادن فقط وضعیت را عوض می‌کند. از همین لحظه کارتابل‌ها خبر را
   می‌بینند — نه زودتر. */
export async function publishNews(env, id) {
  await ensureNews(env);
  const row = await one(env, 'SELECT id,status FROM news WHERE id=?', id);
  if (!row) return { error: 'این خبر پیدا نشد.' };
  if (row.status === 'sent') return { ok: true, already: true };
  await run(env, "UPDATE news SET status='sent', sent_at=? WHERE id=?", Date.now(), id);
  return { ok: true };
}

/* پس گرفتن: خبر از کارتابل‌ها برمی‌گردد به پیش‌نویس. آن‌هایی که
   دیده‌اندش دیگر نمی‌بینند، ولی جلوی بقیه گرفته می‌شود. */
export async function unpublishNews(env, id) {
  await ensureNews(env);
  await run(env, "UPDATE news SET status='draft', sent_at=0 WHERE id=?", id);
  return { ok: true };
}

export async function dropNews(env, id) {
  await ensureNews(env);
  await run(env, 'DELETE FROM news WHERE id=?', id);
  return { ok: true };
}

/* آنچه یک کارتابل می‌بیند: فقط فرستاده‌شده‌ها، تازه‌ترین بالا. */
export async function newsFor(env) {
  await ensureNews(env);
  return await all(env,
    "SELECT id,icon,title,body,sent_at FROM news WHERE status='sent' ORDER BY sent_at DESC LIMIT 12");
}
```


<a id="srcorgsjs"></a>
## `src/orgs.js`

```js
/* گروه‌های سازمانی — شرکت، بخش، زیربخش
   =================================================================
   تا حالا بخشِ مشترک فهرستی از اسم‌ها بود: برای هر جدول باید تک‌تک
   کارتابل‌ها را تیک می‌زدید، و اگر کسی می‌آمد یا می‌رفت باید همهٔ
   جدول‌ها را دستی می‌گشتید.

   گروه همان فهرست است، ولی یک بار. «احیا › مالی» را یک جا تعریف
   می‌کنید و جدول‌ها به آن وصل می‌شوند؛ بعد هر کس را به مالی اضافه
   کنید، همان لحظه همهٔ جدول‌های مالی را می‌گیرد و هر کس را بردارید،
   دستش از همه‌شان کوتاه می‌شود.

   ارث‌بری عمداً نیست: عضوِ «احیا» جدول‌های «مالی» را نمی‌بیند مگر
   عضوِ مالی هم باشد. ارث‌بری اولش راحت به نظر می‌رسد ولی بعدِ سه لایه
   هیچ‌کس نمی‌تواند بگوید چه کسی چه چیزی را می‌بیند — و دسترسی‌ای که
   معلوم نباشد، دسترسیِ درستی نیست.

   مثل shared.js عمداً از kartabl.js چیزی وارد نمی‌شود تا حلقهٔ import
   درست نشود. */

const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

let ready = false;
export async function ensureOrgs(env) {
  if (ready) return;
  try {
    /* سه دستور در یک رفت‌وبرگشت. هر «IF NOT EXISTS» است، پس هیچ‌کدام
       خطا نمی‌دهد و دسته‌ای فرستادنشان بی‌خطر است. */
    await env.DB.batch([
      env.DB.prepare(`CREATE TABLE IF NOT EXISTS orgs (
        id      TEXT PRIMARY KEY,
        name    TEXT NOT NULL DEFAULT '',
        parent  TEXT NOT NULL DEFAULT '',
        created INTEGER NOT NULL DEFAULT 0
      )`),
      env.DB.prepare(`CREATE TABLE IF NOT EXISTS org_members (
        org  TEXT NOT NULL,
        slug TEXT NOT NULL,
        PRIMARY KEY (org, slug)
      )`),
      env.DB.prepare('CREATE INDEX IF NOT EXISTS org_members_slug ON org_members(slug)'),
      /* مدیرِ گروه، جدا از اعضا. یک ستونِ mgr روی خودِ گروه هم می‌شد،
         ولی گروه می‌تواند بیش از یک مدیر داشته باشد و آن وقت یک رشتهٔ
         JSON می‌شد که نمی‌شود روی آن پرسش زد. */
      env.DB.prepare(`CREATE TABLE IF NOT EXISTS org_mgrs (
        org  TEXT NOT NULL,
        slug TEXT NOT NULL,
        PRIMARY KEY (org, slug)
      )`),
      env.DB.prepare('CREATE INDEX IF NOT EXISTS org_mgrs_slug ON org_mgrs(slug)')
    ]);
    ready = true;
  } catch (e) { /* مسیرها خودشان خطا می‌دهند */ }
}

/* شکلِ شناسهٔ گروه یک جا تعریف می‌شود. سه‌جا نوشتنش یعنی یک روز یکی‌شان
   عوض می‌شود و آن دو تا نه. */
export const ORG_ID_RE = /^[a-z0-9]{6,16}$/;
export const isOrgId = x => ORG_ID_RE.test(String(x || ''));
const ID_RE = ORG_ID_RE;
const newId = () => {
  const a = 'abcdefghijklmnopqrstuvwxyz0123456789';
  const b = crypto.getRandomValues(new Uint8Array(10));
  let s = '';
  for (const x of b) s += a[x % a.length];
  return s;
};

/* ---------- خواندن ---------- */

/* همهٔ گروه‌ها با اعضاشان. فهرست کوچک است (چند ده تا)، پس یک‌جا خوانده
   می‌شود و درخت در حافظه ساخته می‌شود — نه یک پرسش برای هر گره. */
export async function orgList(env) {
  await ensureOrgs(env);
  const [rows, mem, mgr] = await Promise.all([
    all(env, 'SELECT * FROM orgs ORDER BY created, id'),
    all(env, 'SELECT org, slug FROM org_members'),
    all(env, 'SELECT org, slug FROM org_mgrs').catch(() => [])
  ]);
  const byOrg = {}, mgrOf = {};
  for (const m of mem) (byOrg[m.org] = byOrg[m.org] || []).push(m.slug);
  for (const m of mgr) (mgrOf[m.org] = mgrOf[m.org] || []).push(m.slug);
  return rows.map(r => ({ id: r.id, name: r.name, parent: r.parent || '',
                          created: r.created, members: byOrg[r.id] || [],
                          mgrs: mgrOf[r.id] || [] }));
}

/* «احیا › مالی» — چیزی که در نوار کنارِ کارتابل دیده می‌شود. اگر حلقه‌ای
   در پدرها بود (که نباید باشد) هم این‌جا بی‌نهایت نمی‌چرخد. */
export function pathOf(list, id) {
  const by = {};
  for (const o of list) by[o.id] = o;
  const out = [];
  let cur = by[id], guard = 0;
  while (cur && guard++ < 20) { out.unshift(cur.name); cur = cur.parent ? by[cur.parent] : null; }
  return out.join(' › ');
}

export async function orgsOf(env, slug) {
  await ensureOrgs(env);
  const rows = await all(env, 'SELECT org FROM org_members WHERE slug=?', String(slug || ''));
  return rows.map(r => r.org);
}

export async function orgById(env, id) {
  await ensureOrgs(env);
  return await one(env, 'SELECT * FROM orgs WHERE id=?', String(id || ''));
}

/* پاک کردنِ فهرستِ نامِ کارتابل‌ها: خالی‌ها بیرون، تکراری‌ها یکی، و
   فقط آن‌هایی که واقعاً وجود دارند. سه جا همین کار را می‌کرد (اعضای
   بخش، مدیرها، اعضای گروه) و هر سه کپیِ هم بودند. */
export function cleanSlugs(list, known, max) {
  return (Array.isArray(list) ? list : [])
    .map(x => String(x || '').trim().toLowerCase())
    .filter((x, i, a) => x && a.indexOf(x) === i && known.includes(x))
    .slice(0, max);
}

export async function mgrsOf(env, id) {
  await ensureOrgs(env);
  try {
    const rows = await all(env, 'SELECT slug FROM org_mgrs WHERE org=?', String(id || ''));
    return rows.map(r => r.slug);
  } catch (e) { return []; }
}

export async function membersOf(env, id) {
  await ensureOrgs(env);
  const rows = await all(env, 'SELECT slug FROM org_members WHERE org=?', String(id || ''));
  return rows.map(r => r.slug);
}

/* ---------- نوشتن ---------- */
export async function saveOrg(env, body, knownSlugs) {
  await ensureOrgs(env);
  const name = String(body.name || '').trim().slice(0, 60);
  if (!name) return { error: 'یک نام بنویسید.' };

  const id = String(body.id || '').trim();
  const isNew = !id;
  if (!isNew && !ID_RE.test(id)) return { error: 'شناسهٔ گروه درست نیست.' };

  const parent = String(body.parent || '').trim();
  if (parent && !ID_RE.test(parent)) return { error: 'گروهِ بالادست درست نیست.' };
  if (parent && parent === id) return { error: 'یک گروه نمی‌تواند زیرمجموعهٔ خودش باشد.' };

  const list = await orgList(env);
  const by = {};
  for (const o of list) by[o.id] = o;
  if (parent && !by[parent]) return { error: 'گروهِ بالادست پیدا نشد.' };
  if (!isNew && !by[id]) return { error: 'این گروه دیگر نیست.' };

  /* جابه‌جایی نباید حلقه بسازد: اگر پدرِ تازه خودش جایی زیرِ همین گروه
     باشد، درخت به خودش برمی‌گردد و هیچ مسیری به ریشه نمی‌رسد. */
  if (!isNew && parent) {
    let cur = by[parent], guard = 0;
    while (cur && guard++ < 50) {
      if (cur.id === id) return { error: 'این گروه بالای همان گروهی است که می‌خواهید زیرش ببرید.' };
      cur = cur.parent ? by[cur.parent] : null;
    }
  }

  const members = cleanSlugs(body.members, knownSlugs, 200);
  /* مدیر باید خودش عضو باشد؛ مدیری که گروه را نمی‌بیند مدیرِ چیزی
     نیست و فقط یک اسمِ گمراه‌کننده در تنظیمات می‌ماند. */
  const mgrs = cleanSlugs(body.mgrs, members, 10);

  const oid = isNew ? newId() : id;

  /* اعضا از نو نوشته می‌شوند. تفاضل گرفتن کوتاه‌تر بود ولی اگر وسطش
     چیزی می‌شکست، گروه نیمه‌عضو می‌ماند.
     همه در یک دسته می‌روند: یک ردیف‌به‌ردیف INSERT یعنی برای بخشی با
     سی نفر، سی‌ویک رفت‌وبرگشت پشتِ هم به دیتابیس. */
  const stmts = [
    env.DB.prepare(
      `INSERT INTO orgs(id,name,parent,created) VALUES(?,?,?,?)
       ON CONFLICT(id) DO UPDATE SET name=excluded.name, parent=excluded.parent`
    ).bind(oid, name, parent, Date.now()),
    env.DB.prepare('DELETE FROM org_members WHERE org=?').bind(oid),
    env.DB.prepare('DELETE FROM org_mgrs WHERE org=?').bind(oid)
  ];
  const fill = (table, list) => {
    if (!list.length) return;
    stmts.push(env.DB.prepare(
      'INSERT OR IGNORE INTO ' + table + '(org,slug) VALUES ' +
      list.map(() => '(?,?)').join(',')
    ).bind(...list.flatMap(m => [oid, m])));
  };
  fill('org_members', members);
  fill('org_mgrs', mgrs);
  await env.DB.batch(stmts);

  return { ok: true, id: oid, created: isNew };
}

/* گروهی که زیرمجموعه یا جدول دارد پاک نمی‌شود. می‌شد زیرمجموعه‌ها را
   بالا کشید و جدول‌ها را بی‌صاحب کرد، ولی آن وقت یک کلیک، دسترسیِ چند
   نفر را بی‌صدا عوض می‌کرد. */
export async function dropOrg(env, id) {
  await ensureOrgs(env);
  const oid = String(id || '');
  /* هر دو نگهبان هم‌شکل‌اند و خودشان می‌پرسند. قبلاً فهرستِ بخش‌ها را
     صدازننده باید آماده می‌کرد — یعنی برای یک جوابِ بله/خیر، همهٔ
     بخش‌ها و کلِ درختِ سازمان خوانده می‌شد. */
  const [kid, box] = await Promise.all([
    one(env, 'SELECT id FROM orgs WHERE parent=?', oid),
    one(env, "SELECT id FROM shared_boxes WHERE org=? LIMIT 1", oid).catch(() => null)
  ]);
  if (kid) return { error: 'این گروه زیرمجموعه دارد. اول آن‌ها را جابه‌جا یا پاک کنید.' };
  if (box) return { error: 'یک بخشِ مشترک به این گروه وصل است. اول آن را جدا کنید.' };
  await env.DB.batch([
    env.DB.prepare('DELETE FROM org_members WHERE org=?').bind(oid),
    env.DB.prepare('DELETE FROM org_mgrs WHERE org=?').bind(oid),
    env.DB.prepare('DELETE FROM orgs WHERE id=?').bind(oid)
  ]);
  return { ok: true };
}
```


<a id="srcpageshelljs"></a>
## `src/pageshell.js`

```js
/* ==================== پوستهٔ مشترکِ صفحه‌های فرعی ====================
   صفحه‌های شغلی و مقاله‌ها ظاهرِ خودشان را داشتند: رنگ‌های نزدیک، ولی
   نه همان رنگ‌ها، و از همه بدتر فونتِ سایت را اصلاً بار نمی‌کردند —
   یعنی روی Tahoma می‌افتادند در حالی که بقیهٔ sltech.ir وزیرمتن است.
   کسی که از خانه به آن صفحه‌ها می‌رفت، حس می‌کرد جای دیگری رفته.

   این‌جا همان متغیرها و همان فونتِ صفحهٔ اصلی است، یک بار نوشته شده
   و از هر دو جا خوانده می‌شود. اگر فردا رنگِ سایت عوض شود، این‌جا هم
   همان لحظه عوض می‌شود. */

export const esc = s => String(s == null ? '' : s)
  .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
  .replace(/"/g, '&quot;');

const FA = '۰۱۲۳۴۵۶۷۸۹';
export const fa = n => String(n).replace(/\d/g, d => FA[+d]);

/* فونت و رنگ‌ها، عینِ صفحهٔ اصلی */
export const BASE_CSS = `
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:400;font-display:swap;
  src:url(/f/Vazirmatn-Regular.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:500;font-display:swap;
  src:url(/f/Vazirmatn-Medium.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:600;font-display:swap;
  src:url(/f/Vazirmatn-SemiBold.2.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:700;font-display:swap;
  src:url(/f/Vazirmatn-Bold.2.woff2) format("woff2")}

:root{
  --paper:#EDF1F6; --paper-2:#F7F9FB; --white:#FFFFFF;
  --ink:#0B2545; --ink-soft:#43586D; --ink-faint:#8697A8;
  --brand:#1A4FA3; --brand-deep:#123E80; --brand-soft:#E4EAF7; --brand-ink:#14458F;
  --line:#DCE3EA; --line-soft:#E9EEF3;
  --r-lg:20px; --r:14px; --r-sm:10px;
  --sh-1:0 1px 2px rgba(11,37,69,.04), 0 2px 10px rgba(11,37,69,.05);
  --sh-2:0 2px 6px rgba(11,37,69,.06), 0 14px 36px rgba(11,37,69,.09);
  --gut:20px;
}
@media (prefers-color-scheme:dark){ :root{
  --paper:#0B141D; --paper-2:#101C27; --white:#121E29;
  --ink:#E7EEF4; --ink-soft:#AAB9C7; --ink-faint:#78899A;
  --brand:#6AA3FF; --brand-deep:#4C88EE; --brand-soft:#11213C; --brand-ink:#9BC4FF;
  --line:#1F2C38; --line-soft:#182430;
  --sh-1:0 1px 2px rgba(0,0,0,.3), 0 2px 10px rgba(0,0,0,.26);
  --sh-2:0 2px 6px rgba(0,0,0,.32), 0 14px 36px rgba(0,0,0,.38);
}}
@media (max-width:560px){ :root{ --gut:15px; } }

*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{font-family:Vazirmatn, Tahoma, "Segoe UI", Arial, sans-serif;
  background:var(--paper); color:var(--ink); line-height:2; font-size:15px;
  -webkit-font-smoothing:antialiased}

.wrap{max-width:var(--w, 860px); margin:0 auto; padding:0 var(--gut)}

/* نوارِ بالا — همان شکلِ نوارِ صفحهٔ اصلی */
.top{position:sticky; top:0; z-index:9; background:color-mix(in srgb, var(--white) 86%, transparent);
  backdrop-filter:saturate(1.4) blur(10px); border-bottom:1px solid var(--line-soft)}
.top .wrap{display:flex; align-items:center; gap:10px; padding-block:11px}
.top .brand{display:flex; align-items:center; gap:9px; text-decoration:none; color:var(--ink)}
.top .brand img{width:26px; height:26px; border-radius:7px}
.top .brand b{font-size:14.5px; font-weight:700}
.top .sp{flex:1}

.btn{display:inline-flex; align-items:center; justify-content:center; gap:6px;
  border:1px solid var(--line); border-radius:var(--r-sm); padding:8px 15px;
  text-decoration:none; color:var(--ink); font-size:13px; background:var(--white);
  transition:border-color .15s, box-shadow .15s, transform .15s}
.btn:hover{border-color:var(--brand); box-shadow:var(--sh-1)}
.btn-main{background:var(--brand); color:#fff; border-color:transparent}
.btn-main:hover{background:var(--brand-deep); color:#fff}
@media (max-width:560px){ .btn.hide-s{display:none} }

h1{font-size:26px; line-height:1.7; margin:30px 0 10px; letter-spacing:-.01em}
h2{font-size:18px; margin:32px 0 10px}
p{margin:0 0 15px; color:var(--ink-soft); font-size:14.5px}
a{color:var(--brand)}

.lead{font-size:15.5px; color:var(--ink-soft); margin-bottom:22px}
.chips{display:flex; gap:8px; flex-wrap:wrap; margin:0 0 26px}
.chip{background:var(--white); border:1px solid var(--line); border-radius:999px;
  padding:5px 14px; font-size:12px; color:var(--ink-soft); box-shadow:var(--sh-1)}

footer.foot{border-top:1px solid var(--line-soft); margin-top:48px; padding:22px 0 34px;
  font-size:12.5px; color:var(--ink-faint); background:var(--paper-2)}
footer.foot a{color:inherit; text-decoration:none; border-bottom:1px solid currentColor}
`;

/* نوارِ بالا و پایینِ مشترک. «back» لینکِ برگشت است، اگر لازم باشد. */
export const topBar = (extra = '') => `
<header class="top"><div class="wrap">
  <a class="brand" href="/"><img src="/icon-sl-144.1.png" alt=""><b>کارتابل ماهانه SLTech</b></a>
  <span class="sp"></span>
  ${extra}
  <a class="btn btn-main" href="/login">ورود به کارتابل</a>
</div></header>`;

export const footBar = () => `
<footer class="foot"><div class="wrap">
  <a href="/">کارتابل ماهانه SLTech</a> — برنامهٔ ماهِ هر شغلی، یک‌جا ·
  <a href="/maghale/">مقاله‌ها</a> · <a href="/#jobs">شغل‌ها</a> ·
  <a href="/maghale/feed.xml">فید</a>
</div></footer>`;

/* صفحهٔ کامل. head را یک جا می‌سازد تا عنوان و توضیح و canonical در
   هر دو صفحه یک‌شکل باشند و چیزی جا نیفتد. */
/* ---------- خرده‌نان ----------
   «این صفحه کجای سایت است» را هم به گوگل می‌گوید (زیرِ نتیجه به‌جای
   نشانیِ خام، مسیر نشان داده می‌شود) و هم خودش یک سنجهٔ سلامتِ ساختار
   است: صفحه‌ای که نمی‌شود مسیرش را نوشت، احتمالاً جایش هم معلوم نیست.

   نشانی‌ها همه واقعی‌اند؛ لنگرِ «#» این‌جا نمی‌آید، چون خرده‌نانی که به
   یک تکه از صفحهٔ دیگر اشاره کند، مسیر نیست. */
export const crumbs = (base, items) => ({
  '@context': 'https://schema.org', '@type': 'BreadcrumbList',
  itemListElement: items.map((it, i) => ({
    '@type': 'ListItem', position: i + 1, name: it.name, item: base + it.path
  }))
});

/* کارتِ هم‌رسانیِ خودِ SLTech. پیش از این «/og.png» بود، که کارتِ
   فروشگاه سنساست — هر دو سایت از یک پوشهٔ public سرو می‌شوند، پس نامِ
   یکسان یعنی فایلِ یکسان، و هر لینکِ اشتراکیِ sltech آگهیِ آن یکی را
   نشان می‌داد. */
const OG_CARD = '/og-sl.2.jpg';

export function page({ title, desc, url, css = '', body, ld = [], extraTop = '', width, hero = '',
                       ogType = 'article' }) {
  const head = ld.map(j => `<script type="application/ld+json">${JSON.stringify(j)}</script>`).join('\n');
  return `<!DOCTYPE html><html lang="fa" dir="rtl"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>${esc(title)}</title>
<meta name="description" content="${esc(desc)}">
<link rel="canonical" href="${esc(url)}">
<meta property="og:type" content="${esc(ogType)}">
<meta property="og:title" content="${esc(title)}">
<meta property="og:description" content="${esc(desc)}">
<meta property="og:url" content="${esc(url)}">
<meta property="og:image" content="${esc(url.replace(/^(https?:\/\/[^/]+).*$/, '$1'))}${OG_CARD}">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:site_name" content="SLTech">
<meta property="og:locale" content="fa_IR">
<meta name="twitter:card" content="summary_large_image">
<link rel="icon" href="/favicon-sl.4.png">
<link rel="alternate" type="application/rss+xml" title="مقاله‌های SLTech" href="/maghale/feed.xml">
<style>${BASE_CSS}${width ? `\n.wrap{--w:${width}}` : ''}${css}</style>
${head}
</head><body>
${topBar(extraTop)}
${hero ? `<div class="hero"><div class="wrap">${hero}</div></div>` : ''}
<div class="wrap">${body}</div>
${footBar()}
</body></html>`;
}
```


<a id="srcpassjs"></a>
## `src/pass.js`

```js
/* ==================== رمزِ عبور ====================
   جدا از kartabl.js، چون آن‌جا قالب‌ها را هم وارد می‌کند و قالب‌ها فقط
   با باندلر خوانده می‌شوند. این‌جا چیزی جز crypto لازم نیست، پس با
   نودِ خالی هم بالا می‌آید — و آزمون‌ها می‌توانند همین را وارد کنند
   به‌جای اینکه نصفِ سرور را با خودشان بکشند. */

const enc = new TextEncoder();

/* کلادفلر بیشتر از ۱۰۰٬۰۰۰ دور را رد می‌کند:
     «Pbkdf2 failed: iteration counts above 100000 are not supported»
   نکتهٔ خطرناکش این بود که wrangler dev --local این سقف را اعمال نمی‌کند،
   پس محلی کار می‌کرد و فقط روی سایت زنده شکست می‌خورد. */
const PBKDF2_ROUNDS = 100000;

/* base64 هم همین‌جا می‌ماند: امضای نشست در kartabl.js از همین‌ها
   استفاده می‌کند و دو نسخه یعنی یک روز یکی‌شان عوض می‌شود. */
export const b64 = buf => btoa(String.fromCharCode(...new Uint8Array(buf)));
export const unb64 = s => Uint8Array.from(atob(s), c => c.charCodeAt(0));

async function derive(password, salt, rounds) {
  const base = await crypto.subtle.importKey('raw', enc.encode(password), 'PBKDF2', false, ['deriveBits']);
  return b64(await crypto.subtle.deriveBits(
    { name: 'PBKDF2', salt, iterations: rounds, hash: 'SHA-256' }, base, 256));
}

export async function hashPassword(password) {
  const salt = crypto.getRandomValues(new Uint8Array(16));
  return `pbkdf2$${PBKDF2_ROUNDS}$${b64(salt)}$${await derive(password, salt, PBKDF2_ROUNDS)}`;
}

/* رمزِ تازه را باید از روی صفحهٔ تلگرام دستی تایپ کرد، پس حرف‌هایی که
   به هم می‌آیند (O و 0، I و l و 1) داخلش نیست. بیست حرف از این الفبا
   حدود ۱۱۶ بیت است — برای چیزی که چند دقیقه بعد عوضش می‌کنید بیش از کافی. */
const PW_ALPHABET = 'ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789';

export function newPassword(groups = 4, per = 5) {
  const need = groups * per;
  /* باقی‌ماندهٔ ساده (b % 56) شانسِ حرف‌های اول را کمی بیشتر می‌کند؛
     بایت‌های بالای این حد را دور می‌ریزیم تا همه برابر باشند. */
  const limit = 256 - (256 % PW_ALPHABET.length);
  const out = [];
  while (out.length < need) {
    for (const b of crypto.getRandomValues(new Uint8Array(need))) {
      if (b >= limit) continue;
      out.push(PW_ALPHABET[b % PW_ALPHABET.length]);
      if (out.length === need) break;
    }
  }
  const parts = [];
  for (let i = 0; i < groups; i++) parts.push(out.slice(i * per, (i + 1) * per).join(''));
  return parts.join('-');
}

/* امضای نشست در kartabl.js هم با همین مقایسه می‌شود. */
export function constantEqual(a, b) {
  if (a.length !== b.length) return false;
  let diff = 0;
  for (let i = 0; i < a.length; i++) diff |= a.charCodeAt(i) ^ b.charCodeAt(i);
  return diff === 0;
}

/* { ok } یا { error } برمی‌گرداند. اگر خودِ محاسبه شکست بخورد، «رمز اشتباه
   است» جواب نمی‌دهیم: یک بار همین قورت دادنِ خطا باعث شد ساعت‌ها دنبال
   رمزِ درست بگردیم، درحالی‌که ایراد از جای دیگری بود. */
export async function checkPassword(password, stored) {
  if (!stored || typeof stored !== 'string') return { error: 'رمز کارتابل روی سرور تنظیم نشده است.', status: 503 };
  const [kind, rounds, salt, want] = stored.split('$');
  if (kind !== 'pbkdf2' || !salt || !want)
    return { error: 'رمزِ ذخیره‌شده روی سرور خوانا نیست.', status: 500 };
  let got;
  try {
    got = await derive(password, unb64(salt), parseInt(rounds, 10) || PBKDF2_ROUNDS);
  } catch (e) {
    return { error: 'بررسی رمز روی سرور انجام نشد: ' + (e.name || '') + ' ' + (e.message || ''), status: 500 };
  }
  return constantEqual(got, want) ? { ok: true } : { error: 'رمز عبور اشتباه است.', status: 401 };
}
```


<a id="srcpingjs"></a>
## `src/ping.js`

```js
/* ==================== پینگ ====================
   مرورگر نمی‌تواند پینگ بگیرد: ICMP در جاوااسکریپتِ صفحه وجود ندارد
   و fetch به یک آی‌پیِ بی‌وب‌سرور فقط خطای شبکه می‌دهد که از «خاموش
   است» قابلِ تشخیص نیست. پس سرور این کار را می‌کند.

   دو جور بررسی، و انتخاب خودکار است:

   • اگر پورت داده شده باشد، یک اتصالِ TCP باز می‌شود. برای این
     دستگاه‌ها همین درست‌تر است: دستگاهِ حضور و غیاب روی ۴۳۷۰ گوش
     می‌دهد، و «روشن بودنِ دستگاه» یعنی همان پورت جواب بدهد — نه
     اینکه ICMP برگردد (خیلی از فایروال‌ها ICMP را می‌اندازند و
     دستگاه سالم را مُرده نشان می‌دهند).

   • بی پورت، همان ping سیستم با یک بسته.

   دو قیدِ امنیتی که از اول گذاشته شد:
   یک) نشانی با الگوی سخت سنجیده می‌شود. این رشته به خطِ فرمان
       می‌رود و «8.8.8.8; rm -rf /» نباید حتی به آن‌جا برسد.
   دو) ping با execFile صدا زده می‌شود، نه exec — یعنی بی پوسته.
       حتی اگر الگو روزی سوراخ شود، آرگومان آرگومان می‌ماند. */
import net from 'node:net';
import { execFile } from 'node:child_process';
import { lookup } from 'node:dns';

/* آی‌پیِ نسخهٔ ۴، یا نامِ میزبان. نقطه‌ها و خط تیره مجازند، بس. */
const HOST_RE = /^[A-Za-z0-9](?:[A-Za-z0-9.\-]{0,119})$/;

export function okHost(h) {
  const s = String(h == null ? '' : h).trim();
  if (!s || s.length > 120) return false;
  if (s.indexOf('..') >= 0) return false;
  return HOST_RE.test(s);
}

export function okPort(p) {
  const n = parseInt(p, 10);
  return Number.isFinite(n) && n >= 1 && n <= 65535;
}

/* کدِ خطای شبکه، به زبانی که روی صفحه خوانده شود.

   «ECONNREFUSED» به‌ویژه مهم است و با «نرسیدن» فرق دارد: یعنی خودِ
   دستگاه جواب داده ولی پشتِ آن پورت کسی نیست. برای دستگاهِ حضور و
   غیاب این خبرِ خوبی است — شبکه سالم است، سرویس بالا نیست. */
function why(code) {
  const map = {
    ECONNREFUSED: 'در دسترس است، ولی پورت بسته است',
    EHOSTUNREACH: 'نشانی در دسترس نیست',
    ENETUNREACH: 'شبکه‌اش در دسترس نیست',
    ENOTFOUND: 'نام پیدا نشد',
    ETIMEDOUT: 'پاسخی نداد',
    EACCES: 'اجازهٔ اتصال نبود'
  };
  return map[code] || (code ? String(code) : 'خطا');
}

/* اتصالِ TCP: باز شد یعنی زنده. */
export function tcpProbe(host, port, ms) {
  const wait = Math.min(Math.max(parseInt(ms, 10) || 2500, 300), 5000);
  return new Promise(resolve => {
    const t0 = Date.now();
    let done = false;
    const end = (ok, error) => {
      if (done) return;
      done = true;
      try { sock.destroy(); } catch (e) { }
      resolve({ ok, ms: Date.now() - t0, how: 'tcp', error: error || '' });
    };
    const sock = net.connect({ host, port, family: 4 });
    sock.setTimeout(wait);
    sock.on('connect', () => end(true, ''));
    sock.on('timeout', () => end(false, 'پاسخی نداد'));
    sock.on('error', e => end(false, why((e && e.code) || '')));
  });
}

/* و بی پورت، همان ping سیستم — یک بسته، دو ثانیه صبر. */
export function icmpProbe(host, ms) {
  const wait = Math.min(Math.max(parseInt(ms, 10) || 2500, 300), 5000);
  const sec = Math.max(1, Math.round(wait / 1000));
  return new Promise(resolve => {
    const t0 = Date.now();
    execFile('ping', ['-n', '-c', '1', '-W', String(sec), host],
      { timeout: wait + 800 }, (err, out) => {
        const took = Date.now() - t0;
        if (!err) {
          /* زمانِ خودِ ping دقیق‌تر از زمانِ ماست */
          const m = String(out || '').match(/time[=<]\s*([\d.]+)\s*ms/i);
          return resolve({ ok: true, ms: m ? Math.round(parseFloat(m[1])) : took,
                           how: 'icmp', error: '' });
        }
        resolve({ ok: false, ms: took, how: 'icmp', error: 'پاسخی نداد' });
      });
  });
}

export async function probe(host, port, ms) {
  if (!okHost(host)) return { ok: false, ms: 0, how: '', error: 'نشانی درست نیست' };
  if (port === 0 || port === '' || port === null || port === undefined)
    return icmpProbe(host, ms);
  if (!okPort(port)) return { ok: false, ms: 0, how: '', error: 'پورت درست نیست' };
  return tcpProbe(host, parseInt(port, 10), ms);
}

/* ==================== تلنت ====================
   «telnet IP PORT» در عمل یعنی: وصل شو، شاید یک خط بفرست، و ببین
   آن‌طرف چه می‌گوید. برای عیب‌یابیِ دستگاه همین کافی است — بنرِ
   SSH، جوابِ HTTP، یا سکوتِ یک پورتِ باز.

   این یک پایانهٔ واقعی نیست و عمداً هم نیست: پایانهٔ زنده یعنی
   نشستِ باز روی سرور، و برای «ببینم این پورت چه می‌گوید» گران و
   خطرناک است. یک رفت‌وبرگشت، سقفِ دو کیلوبایت، و قطع.

   پاسخ متنی است و ممکن است هر بایتی داشته باشد؛ نویسه‌های کنترلی
   برداشته می‌شوند تا صفحه را به هم نریزند. */
export function telnet(host, port, send, ms) {
  const wait = Math.min(Math.max(parseInt(ms, 10) || 2500, 500), 6000);
  const line = String(send == null ? '' : send).slice(0, 200);
  return new Promise(resolve => {
    const t0 = Date.now();
    let out = Buffer.alloc(0);
    let done = false;
    const end = (ok, error) => {
      if (done) return;
      done = true;
      clearTimeout(timer);
      try { sock.destroy(); } catch (e) { }
      /* بایت‌ها را به متن می‌آوریم و نویسه‌های کنترلی را برمی‌داریم،
         جز خطِ تازه و تب که خودِ متن‌اند. */
      const text = out.toString('utf8')
        .replace(/[\u0000-\u0008\u000B\u000C\u000E-\u001F\u007F]/g, '')
        .slice(0, 2000);
      resolve({ ok, ms: Date.now() - t0, text, bytes: out.length, error: error || '' });
    };
    const sock = net.connect({ host, port, family: 4 });
    sock.setTimeout(wait);
    /* حتی اگر دستگاه ساکت بماند، «وصل شد» خودش یک خبر است. */
    const timer = setTimeout(() => end(true, ''), wait);
    sock.on('connect', () => {
      if (!line) return;
      /* درخواستِ HTTP با یک خطِ خالی تمام می‌شود، وگرنه وب‌سرور تا
         ابد منتظرِ بقیهٔ سرآیندها می‌ماند و هیچ نمی‌گوید. برای
         پروتکل‌های خطی یک خطِ خالیِ اضافه بی‌ضرر است، ولی بی‌دلیل
         هم نمی‌فرستیمش. */
      var tail = /HTTP\/\d/i.test(line) ? '\r\n\r\n' : '\r\n';
      try { sock.write(line + tail); } catch (e) { }
    });
    sock.on('data', d => {
      out = Buffer.concat([out, d]).subarray(0, 2048);
      if (out.length >= 2048) end(true, '');
    });
    sock.on('timeout', () => end(out.length > 0, out.length ? '' : 'پاسخی نداد'));
    sock.on('error', e => end(false, why((e && e.code) || '')));
    sock.on('close', () => end(out.length > 0, out.length ? '' : ''));
  });
}

/* ---------- تلنتِ زنده، مرحله‌به‌مرحله ----------
   کاربر گفت «می‌خواهم مراحلش را ببینم؛ ببینم تا کجا می‌رود یا کجا
   گیر می‌کند». پس این جریان دو چیز می‌فرستد:

   • خطِ خامِ خودِ دستگاه، همان لحظه که می‌آید.
   • و کنارش مرحله‌ها: نام پیدا شد، در حال اتصال، وصل شد، این خط
     رفت، در انتظارِ پاسخ، اولین پاسخ رسید، ... هرکدام با زمانِ
     خودش از لحظهٔ صفر.

   مرحله‌ها با نویسهٔ ۰x1E شروع می‌شوند و بدنه‌شان JSON است. این
   نویسه هرگز از خودِ دستگاه رد نمی‌شود، چون نویسه‌های کنترلی از
   دادهٔ دستگاه برداشته می‌شوند — پس مرز قاطع است و قاطی نمی‌شود.

   سه مرز مثلِ قبل: سقفِ ۶۴ کیلوبایت، دوازده ثانیه سکوت، و قطعِ
   کاربر. یکی هم تازه است: اگر اتصال خودش باز نشود، هشت ثانیه
   بیشتر منتظر نمی‌مانیم و همان‌جا می‌گوییم کجا ماند — وگرنه
   «گیر کردن» از «دیر جواب دادن» پیدا نبود. */
const IP4_RE = /^\d{1,3}(?:\.\d{1,3}){3}$/;

/* شمارِ بایت و ثانیه با رقمِ فارسی می‌رود، مثلِ بقیهٔ صفحه. نشانی و
   کدِ خطا نه: «۱۲۷.۰.۰.۱» نشانی نیست. */
const faN = n => String(n).replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[+d]);

export function telnetStream(host, port, send, opt) {
  const o = opt || {};
  const idle = Math.min(Math.max(parseInt(o.idle, 10) || 12000, 1000), 30000);
  const connMs = Math.min(Math.max(parseInt(o.connect, 10) || 8000, 500), 20000);
  const cap = 64 * 1024;
  const line = String(send == null ? '' : send).slice(0, 200);

  return new ReadableStream({
    start(ctrl) {
      const enc = new TextEncoder();
      const dec = new TextDecoder('utf-8');
      const t0 = Date.now();
      let got = 0, done = false, sock = null, tConn = null, lastRecv = 0;

      const put = txt => {
        try { ctrl.enqueue(enc.encode(txt)); } catch (e) { }
      };
      /* یک مرحله: کدام مرحله، در چه حالی، با چه متنی، در چندم. */
      const step = (id, st, t, note) => {
        if (done) return;
        put('\u001e' + JSON.stringify({ id, st, t, ms: Date.now() - t0,
                                        note: note == null ? '' : String(note) }) + '\n');
      };
      const say = txt => { if (!done && txt) put(txt); };
      const fin = (st, id, t, note) => {
        if (done) return;
        clearTimeout(tConn);
        step(id, st, t, note);
        done = true;
        try { ctrl.close(); } catch (e) { }
        try { if (sock) sock.destroy(); } catch (e) { }
      };

      step('addr', 'ok', 'نشانی پذیرفته شد', host + ':' + port);

      const connect = ip => {
        step('conn', 'run', 'در حال اتصال به ' + ip + ':' + port);
        tConn = setTimeout(function () {
          fin('bad', 'conn', 'اتصال باز نشد',
            'هشت ثانیه هیچ جوابی نیامد — یا فایروال وسط است یا دستگاه خاموش');
        }, connMs);

        sock = net.connect({ host: ip, port, family: 4 });
        sock.setTimeout(idle);

        sock.on('connect', () => {
          clearTimeout(tConn);
          step('conn', 'ok', 'وصل شد');
          if (line) {
            const tail = /HTTP\/\d/i.test(line) ? '\r\n\r\n' : '\r\n';
            try { sock.write(line + tail); } catch (e) { }
            step('send', 'ok', 'این خط فرستاده شد', line);
          } else {
            step('send', 'skip', 'چیزی فرستاده نشد', 'فقط گوش می‌دهیم که دستگاه خودش چه می‌گوید');
          }
          step('wait', 'run', 'در انتظارِ پاسخِ دستگاه…');
        });

        sock.on('data', d => {
          const first = got === 0;
          got += d.length;
          if (first) step('wait', 'ok', 'اولین پاسخ رسید', faN(d.length) + ' بایت');
          say(dec.decode(d, { stream: true })
            .replace(/[\u0000-\u0008\u000B\u000C\u000E-\u001F\u007F]/g, ''));
          /* هر تکه یک مرحله نشود؛ ده بار در ثانیه بس است. */
          const now = Date.now();
          if (!first && now - lastRecv > 100) {
            lastRecv = now;
            step('recv', 'run', 'در حال دریافت', faN(got) + ' بایت');
          }
          if (got >= cap) fin('ok', 'recv', 'به سقفِ ۶۴ کیلوبایت رسید', faN(got) + ' بایت');
        });

        sock.on('timeout', () => {
          if (got) fin('ok', 'recv', 'دستگاه ساکت شد',
            faN(got) + ' بایت گرفته شد، بعد ' + faN(Math.round(idle / 1000)) + ' ثانیه حرفی نزد');
          else fin('bad', 'wait', 'وصل شد، ولی دستگاه چیزی نگفت',
            faN(Math.round(idle / 1000)) + ' ثانیه سکوت — شاید منتظرِ فرمان است');
        });

        sock.on('error', e => {
          const code = (e && e.code) || '';
          fin('bad', got ? 'recv' : 'conn', why(code), code);
        });

        sock.on('close', () => {
          if (got) fin('ok', 'recv', 'اتصال از آن‌طرف بسته شد', faN(got) + ' بایت');
          else fin('bad', 'conn', 'اتصال بسته شد', 'بی آنکه چیزی بیاید');
        });
      };

      /* نامِ میزبان جدا از اتصال حل می‌شود، تا اگر همین‌جا بماند
         معلوم باشد که گیرِ کار DNS است، نه دستگاه. */
      if (IP4_RE.test(host)) {
        connect(host);
      } else {
        step('dns', 'run', 'در حال یافتنِ نشانیِ ' + host);
        lookup(host, { family: 4 }, (err, addr) => {
          if (done) return;
          if (err || !addr) {
            fin('bad', 'dns', 'نام پیدا نشد', (err && err.code) || '');
            return;
          }
          step('dns', 'ok', 'نام پیدا شد', addr);
          connect(addr);
        });
      }

      this._stop = () => {
        if (done) return;
        clearTimeout(tConn);
        done = true;
        try { ctrl.close(); } catch (e) { }
        try { if (sock) sock.destroy(); } catch (e) { }
      };
    },
    cancel() { if (this._stop) this._stop(); }
  });
}

/* ---------- چند پورت، یک نشانی ----------
   «این پورت از بیرون باز است یا نه؟» — همان کاری که سایت‌های
   port checker می‌کنند، از روی سرورِ خودمان.

   دو مرز عمدی: سقفِ شمارِ پورت‌ها، و موازیِ محدود. این ابزار برای
   دیدنِ چند پورتِ مشخص است، نه برای جاروکردنِ یک شبکه — و همان
   جاروکردن بود که یک بار شبکهٔ شرکت را خواباند. */
export const PORT_NAMES = {
  20: 'FTP (داده)', 21: 'FTP', 22: 'SSH', 23: 'تلنت', 25: 'ایمیل (SMTP)',
  53: 'DNS', 80: 'وب', 110: 'ایمیل (POP3)', 143: 'ایمیل (IMAP)',
  161: 'SNMP', 389: 'LDAP', 443: 'وبِ امن', 445: 'اشتراکِ ویندوز',
  465: 'ایمیل امن (SMTPS)', 587: 'ایمیل (ارسال)', 993: 'IMAP امن',
  995: 'POP3 امن', 1194: 'OpenVPN', 1433: 'SQL Server', 1723: 'PPTP',
  3306: 'MySQL', 3389: 'ریموت دسکتاپ', 4370: 'حضور و غیاب',
  5060: 'تلفنِ تحتِ شبکه (SIP)', 5432: 'PostgreSQL', 5900: 'VNC',
  8080: 'وب (جایگزین)', 8291: 'وین‌باکس (میکروتیک)', 8443: 'وبِ امن (جایگزین)',
  8728: 'API میکروتیک', 9100: 'چاپگر', 27017: 'MongoDB'
};

export const MAX_PORTS = 32;

export async function manyPorts(host, ports, opt) {
  const o = opt || {};
  const ms = Math.min(Math.max(parseInt(o.ms, 10) || 1800, 300), 5000);
  const wide = Math.min(Math.max(parseInt(o.wide, 10) || 12, 1), 24);
  if (!okHost(host)) return { ok: false, error: 'نشانی درست نیست' };

  const list = [];
  for (const p of (Array.isArray(ports) ? ports : [])) {
    const n = parseInt(p, 10);
    if (okPort(n) && list.indexOf(n) < 0) list.push(n);
    if (list.length >= MAX_PORTS) break;
  }
  if (!list.length) return { ok: false, error: 'پورتی برای بررسی نیست' };

  const out = [];
  let i = 0;
  const one = async () => {
    for (;;) {
      const ix = i++;
      if (ix >= list.length) return;
      const p = list[ix];
      let r = null;
      try { r = await tcpProbe(host, p, ms); } catch (e) { }
      out.push({ port: p, name: PORT_NAMES[p] || '',
                 open: !!(r && r.ok), ms: (r && r.ms) || 0,
                 why: (r && r.error) || '' });
    }
  };
  await Promise.all(Array.from({ length: Math.min(wide, list.length) }, one));
  out.sort((a, b) => a.port - b.port);
  return { ok: true, host, rows: out, open: out.filter(x => x.open).length };
}

/* «۸۰، ۴۴۳، ۸۰۰۰-۸۰۱۰» → فهرستِ عددها. رقمِ فارسی هم می‌فهمد. */
export function parsePorts(txt) {
  const s = String(txt == null ? '' : txt)
    .replace(/[۰-۹]/g, d => '۰۱۲۳۴۵۶۷۸۹'.indexOf(d))
    .replace(/[٠-٩]/g, d => '٠١٢٣٤٥٦٧٨٩'.indexOf(d));
  const out = [];
  for (const part of s.split(/[,،\s]+/)) {
    if (!part) continue;
    const m = /^(\d{1,5})-(\d{1,5})$/.exec(part);
    if (m) {
      const a = parseInt(m[1], 10), b = parseInt(m[2], 10);
      if (!okPort(a) || !okPort(b) || b < a) continue;
      /* بازهٔ بلند به سقف بریده می‌شود، نه اینکه رد شود */
      for (let p = a; p <= b && out.length < MAX_PORTS; p++)
        if (out.indexOf(p) < 0) out.push(p);
      continue;
    }
    const n = parseInt(part, 10);
    if (okPort(n) && out.indexOf(n) < 0 && out.length < MAX_PORTS) out.push(n);
  }
  return out;
}
```


<a id="srcpushjs"></a>
## `src/push.js`

```js
/* ==================== یادآورِ بسته‌بودنِ برنامه ====================
   یادآورها تا حالا فقط وقتی کار می‌کردند که کارتابل باز بود: یک
   setInterval داخلِ صفحه هر بیست ثانیه نگاه می‌کرد. یعنی «۲ روز قبل
   از قسط خبر بده» اگر آن روز کارتابل را باز نمی‌کردی، اصلاً نمی‌آمد.
   قولی بود که نیمه‌کاره مانده بود.

   حالا صف روی سرور است و سرور خودش هر دقیقه نگاه می‌کند.

   چرا پیامِ «بی‌محتوا»: در Web Push، محتوا باید با کلیدِ خودِ مرورگر
   رمز شود (RFC 8291) — یعنی ECDH و HKDF و AES-GCM با دستِ خالی. ولی
   پیامِ بی‌محتوا هم مرورگر را بیدار می‌کند. پس سرور فقط «بیدار شو»
   می‌فرستد و سرویس‌ورکر خودش صفِ سررسیده را از همین‌جا می‌خواند.
   نتیجه یکی است و رمزنگاریِ دست‌سازی در کار نیست — که بهترین
   رمزنگاریِ دست‌ساز است.

   چه چیزی از متنِ یادآور روی سرور می‌نشیند: همان چیزی که از قبل در
   state هست (نامِ کار). برای دیتای شخصی، صفحه عمداً متنِ کلی
   می‌فرستد («یک سررسید نزدیک است») — رمزِ صندوق به سرور نمی‌رسد و
   نباید هم برسد. */

const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

const b64url = buf => btoa(String.fromCharCode(...new Uint8Array(buf)))
  .replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
const fromB64url = s => {
  const t = String(s || '').replace(/-/g, '+').replace(/_/g, '/');
  const bin = atob(t + '='.repeat((4 - t.length % 4) % 4));
  const out = new Uint8Array(bin.length);
  for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
  return out;
};

let ready = false;
export async function ensurePush(env) {
  if (ready) return;
  await env.DB.batch([
    env.DB.prepare(`CREATE TABLE IF NOT EXISTS push_subs (
      id       TEXT PRIMARY KEY,
      planner  TEXT NOT NULL,
      endpoint TEXT NOT NULL,
      created  INTEGER NOT NULL DEFAULT 0
    )`),
    env.DB.prepare('CREATE INDEX IF NOT EXISTS push_subs_planner ON push_subs(planner)'),
    env.DB.prepare(`CREATE TABLE IF NOT EXISTS reminders (
      id      TEXT PRIMARY KEY,
      planner TEXT NOT NULL,
      at      INTEGER NOT NULL DEFAULT 0,
      title   TEXT NOT NULL DEFAULT '',
      body    TEXT NOT NULL DEFAULT '',
      tag     TEXT NOT NULL DEFAULT '',
      sent    INTEGER NOT NULL DEFAULT 0,
      shown   INTEGER NOT NULL DEFAULT 0
    )`),
    env.DB.prepare('CREATE INDEX IF NOT EXISTS reminders_due ON reminders(sent, at)')
  ]);
  /* ستونِ «در پیام‌رسان هم بفرست» بعداً آمد؛ جدولِ موجود باید
     همین‌جا به‌روز شود، وگرنه در کارتابل‌های قدیمی هر نوشتن با
     «no such column» می‌افتد. خطا نادیده گرفته می‌شود چون بارِ دوم
     یعنی ستون از قبل هست. */
  try { await run(env, 'ALTER TABLE reminders ADD COLUMN bot INTEGER NOT NULL DEFAULT 0'); }
  catch (e) { /* از قبل هست */ }
  ready = true;
}

/* ---------- کلیدِ VAPID ----------
   یک بار ساخته می‌شود و در settings می‌ماند. عوض شدنش یعنی همهٔ
   اشتراک‌های موجود باطل‌اند، پس عمداً هیچ‌جا دوباره ساخته نمی‌شود. */
async function vapid(env) {
  const { getSetting, setSetting } = await import('./kartabl.js');
  let kp = await getSetting(env, 'push:vapid', null);
  if (!kp) {
    const k = await crypto.subtle.generateKey({ name: 'ECDSA', namedCurve: 'P-256' }, true,
      ['sign', 'verify']);
    const pub = await crypto.subtle.exportKey('raw', k.publicKey);
    const priv = await crypto.subtle.exportKey('jwk', k.privateKey);
    kp = { pub: b64url(pub), priv };
    await setSetting(env, 'push:vapid', kp);
  }
  return kp;
}

export async function publicKey(env) { return (await vapid(env)).pub; }

async function jwtFor(env, endpoint) {
  const kp = await vapid(env);
  const aud = new URL(endpoint).origin;
  const head = b64url(new TextEncoder().encode(JSON.stringify({ typ: 'JWT', alg: 'ES256' })));
  const body = b64url(new TextEncoder().encode(JSON.stringify({
    aud, exp: Math.floor(Date.now() / 1000) + 10 * 3600,
    sub: 'mailto:' + (env.PUSH_CONTACT || 'admin@sltech.ir')
  })));
  const key = await crypto.subtle.importKey('jwk', kp.priv,
    { name: 'ECDSA', namedCurve: 'P-256' }, false, ['sign']);
  const sig = await crypto.subtle.sign({ name: 'ECDSA', hash: 'SHA-256' }, key,
    new TextEncoder().encode(head + '.' + body));
  return { jwt: head + '.' + body + '.' + b64url(sig), pub: kp.pub };
}

/* ---------- اشتراک‌ها ---------- */
export async function addSub(env, planner, sub) {
  await ensurePush(env);
  const ep = String((sub && sub.endpoint) || '');
  if (!/^https:\/\//.test(ep)) return { error: 'اشتراکِ نامعتبر.' };
  const id = b64url(await crypto.subtle.digest('SHA-256', new TextEncoder().encode(ep))).slice(0, 32);
  await run(env, 'INSERT OR REPLACE INTO push_subs(id,planner,endpoint,created) VALUES(?,?,?,?)',
    id, planner, ep, Date.now());
  return { ok: true, id };
}

export async function dropSub(env, planner, endpoint) {
  await ensurePush(env);
  await run(env, 'DELETE FROM push_subs WHERE planner=? AND endpoint=?', planner, String(endpoint || ''));
  return { ok: true };
}

export async function subCount(env, planner) {
  await ensurePush(env);
  const r = await one(env, 'SELECT COUNT(*) AS n FROM push_subs WHERE planner=?', planner);
  return Number((r && r.n) || 0);
}

/* ---------- صفِ یادآورها ----------
   صفحه کلِ صف را می‌فرستد، نه تکه‌تکه: حساب کردنِ «کدام عوض شده» سمتِ
   صفحه سخت‌تر از فرستادنِ دوبارهٔ یک فهرستِ کوچک است، و این‌طوری
   یادآورِ پاک‌شده هم خودبه‌خود می‌رود. آن‌هایی که از قبل فرستاده
   شده‌اند دست نمی‌خورند تا دوباره نیایند. */
export async function setQueue(env, planner, items) {
  await ensurePush(env);
  const keep = await all(env, 'SELECT id FROM reminders WHERE planner=? AND sent=1', planner);
  const kept = new Set(keep.map(r => r.id));
  await run(env, 'DELETE FROM reminders WHERE planner=? AND sent=0', planner);
  let n = 0;
  for (const it of (Array.isArray(items) ? items : []).slice(0, 200)) {
    const id = planner + ':' + String(it.id || '').slice(0, 80);
    if (!it.id || kept.has(id)) continue;
    const at = Number(it.at) || 0;
    if (!at || at > Date.now() + 400 * 86400000) continue;
    await run(env,
      'INSERT OR REPLACE INTO reminders(id,planner,at,title,body,tag,bot,sent,shown) VALUES(?,?,?,?,?,?,?,0,0)',
      id, planner, at, String(it.title || '').slice(0, 120),
      String(it.body || '').slice(0, 300), String(it.tag || '').slice(0, 60),
      it.bot ? 1 : 0);
    n++;
  }
  return { ok: true, n };
}

/* آنچه سرویس‌ورکر باید همین حالا نشان بدهد. خوانده که شد، «نشان
   داده شد» علامت می‌خورد تا دو بار نیاید. */
export async function dueFor(env, planner) {
  await ensurePush(env);
  const rows = await all(env,
    'SELECT id,title,body,tag,at FROM reminders WHERE planner=? AND sent=1 AND shown=0 ORDER BY at',
    planner);
  if (rows.length)
    await run(env, 'UPDATE reminders SET shown=1 WHERE planner=? AND sent=1 AND shown=0', planner);
  return rows;
}

/* ---------- خودِ فرستادن ----------
   یک پیامِ بی‌محتوا به هر اشتراکِ آن کارتابل. ۴۰۴ و ۴۱۰ یعنی مرورگر
   اشتراک را دور انداخته؛ همان‌جا از جدول هم می‌رود. */
async function wake(env, planner) {
  const subs = await all(env, 'SELECT id,endpoint FROM push_subs WHERE planner=?', planner);
  let ok = 0;
  for (const s of subs) {
    try {
      const { jwt, pub } = await jwtFor(env, s.endpoint);
      const r = await fetch(s.endpoint, { method: 'POST', headers: {
        'TTL': '86400',
        'Urgency': 'high',
        'Content-Length': '0',
        'Authorization': 'vapid t=' + jwt + ', k=' + pub
      } });
      if (r.status === 404 || r.status === 410)
        await run(env, 'DELETE FROM push_subs WHERE id=?', s.id);
      else if (r.ok || r.status === 201 || r.status === 202) ok++;
    } catch (e) { /* یک اشتراکِ خراب نباید بقیه را بخواباند */ }
  }
  return ok;
}

/* ---------- یادآور در تلگرام یا بله ----------
   ستارهٔ برنامهٔ روزانه گزینه‌ای دارد که همین یادآوری را در پیام‌رسان
   هم بفرستد. این‌جا سرِ *همان دقیقه* می‌رود، نه در خلاصهٔ صبح: نسخهٔ
   اول فقط سوارِ خلاصهٔ صبحگاهی بود و یعنی یادآورِ ساعتِ یازده، فردا
   صبح می‌رسید — که دیگر یادآور نیست.

   گفتگوها همان‌هایی‌اند که کاربر خودش با ربات وصل کرده (dchat:<slug>
   در digest-link.js). این فایل آن را وارد نمی‌کند تا حلقهٔ ایمپورت
   نسازد؛ تنظیمات را مستقیم می‌خواند. */
async function chatsOf(env, planner) {
  const row = await env.DB.prepare('SELECT v FROM settings WHERE k=?')
    .bind('dchat:' + planner).first().catch(() => null);
  if (!row) return [];
  let list = null;
  try { list = JSON.parse(String(row.v)); } catch (e) { return []; }
  return Array.isArray(list) ? list.filter(x => x && x.chat) : [];
}

async function siteBotsOf(env) {
  const row = await env.DB.prepare('SELECT v FROM settings WHERE k=?')
    .bind('sltechSite').first().catch(() => null);
  if (!row) return {};
  try { return JSON.parse(String(row.v)) || {}; } catch (e) { return {}; }
}

/* همان پایه‌ای که kartabl.js دارد، با همان درِ پشتیِ آزمون
   (__TGBASE/__BALEBASE): اگر این‌جا نشانی را سفت می‌نوشتیم،
   آزمون‌ها نمی‌توانستند جلویش را بگیرند و هر اجرا واقعاً به تلگرام
   می‌زد. این فایل kartabl.js را وارد نمی‌کند تا حلقهٔ ایمپورت نسازد. */
const BOT_BASE = {
  telegram: t => (globalThis.__TGBASE || 'https://api.telegram.org') + '/bot' + t,
  bale: t => (globalThis.__BALEBASE || 'https://tapi.bale.ai') + '/bot' + t
};

async function sendToChats(env, rem) {
  const chats = await chatsOf(env, rem.planner);
  if (!chats.length) return false;
  const st = await siteBotsOf(env);
  const token = { telegram: String(st.tgToken || ''), bale: String(st.baleToken || '') };

  /* ساعت باید ساعتِ *تهران* باشد، نه ساعتِ سرور. سرور UTC است، پس
     getHours() سه ساعت و نیم عقب می‌داد — یعنی پیامِ یادآورِ یازده
     می‌گفت «ساعت ۰۷:۳۰». همان کاری که kartabl-digest.js برای تاریخ
     می‌کند: منطقه صریح نوشته می‌شود. رقم‌ها هم فارسی‌اند تا با بقیهٔ
     پیام‌ها یکی باشد. */
  const when = new Date(Number(rem.at) || Date.now());
  const hm = new Intl.DateTimeFormat('fa-IR', {
    timeZone: 'Asia/Tehran', hour: '2-digit', minute: '2-digit', hour12: false
  }).format(when);
  const text = '⏰ یادآوری — ساعت ' + hm + '\n\n' +
    (String(rem.title || '').trim() || 'یادآوری') +
    (String(rem.body || '').trim() ? '\n' + String(rem.body).trim() : '');

  let ok = 0;
  for (const c of chats) {
    const kind = c.kind === 'bale' ? 'bale' : 'telegram';
    if (!token[kind]) continue;
    try {
      const r = await fetch(BOT_BASE[kind](token[kind]) + '/sendMessage', {
        method: 'POST', headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ chat_id: String(c.chat), text,
                               disable_web_page_preview: true })
      });
      const d = await r.json().catch(() => ({}));
      if (d && d.ok) ok++;
    } catch (e) { /* همان گفتگو نرفت؛ بقیه را امتحان می‌کنیم */ }
  }
  return ok > 0;
}

/* هر دقیقه: هرچه سررسیده، «فرستاده» علامت می‌خورد و مرورگر بیدار
   می‌شود. علامت پیش از فرستادن می‌خورد، نه بعدش — وگرنه یک خطای شبکه
   یعنی همان یادآور دقیقهٔ بعد دوباره فرستاده می‌شود. */
export async function tick(env) {
  await ensurePush(env);
  const now = Date.now();
  /* یادآوری‌هایی که باید به پیام‌رسان هم بروند، *پیش از* علامت‌خوردن
     خوانده می‌شوند — بعدش دیگر پیدایشان نمی‌کنیم. */
  const bots = await all(env,
    'SELECT id,planner,title,body,at FROM reminders WHERE sent=0 AND bot=1 AND at<=?', now);
  const due = await all(env,
    'SELECT DISTINCT planner FROM reminders WHERE sent=0 AND at<=?', now);
  if (!due.length) return { planners: 0, bots: 0 };
  for (const d of due) {
    await run(env, 'UPDATE reminders SET sent=1 WHERE planner=? AND sent=0 AND at<=?',
      d.planner, now);
    await wake(env, d.planner);
  }
  /* و حالا پیام‌رسان. بعد از علامت‌خوردن است، پس یک خطای شبکه یعنی
     آن یادآور در پیام‌رسان از دست می‌رود — ولی وب‌پوشش رفته و در
     خودِ کارتابل هم هست. برعکسش بدتر بود: یک خطا یعنی هر دقیقه
     دوباره همان پیام. */
  let sent = 0;
  for (const r of bots) {
    try { if (await sendToChats(env, r)) sent++; }
    catch (e) { /* یکی که نرفت نباید بقیه را بخواباند */ }
  }
  /* کهنه‌ها پاک می‌شوند: جدول نباید برای همیشه رشد کند. شرط روی
     «at» است و نه روی «نشان داده شد» — یادآوری که فرستاده شد و کاربر
     هیچ‌وقت برنامه را باز نکرد هم بالاخره باید برود. سه ماه هم برای
     یادِ «این را قبلاً فرستاده‌ام» بیش از کافی است. */
  await run(env, 'DELETE FROM reminders WHERE at < ?', now - 90 * 86400000);
  return { planners: due.length, bots: sent };
}

/* یک خبر برای همهٔ کسانی که اعلانِ گوشی را روشن کرده‌اند. ردیف در
   همان صفِ یادآورها می‌نشیند و تیکِ هر دقیقه‌ای خودش می‌فرستدش — نه
   مسیرِ تازه‌ای، همان مسیرِ آزموده. کسی که اعلان را روشن نکرده، چیزی
   نمی‌گیرد؛ خبر را در خودِ کارتابل می‌بیند. */
export async function pushToAll(env, { id, title, body }) {
  await ensurePush(env);
  const who = await all(env, 'SELECT DISTINCT planner FROM push_subs');
  let n = 0;
  for (const w of who) {
    await run(env,
      'INSERT OR REPLACE INTO reminders(id,planner,at,title,body,tag,sent,shown) VALUES(?,?,?,?,?,?,0,0)',
      w.planner + ':news-' + String(id || '').slice(0, 60), w.planner, Date.now(),
      String(title || 'خبرِ تازه').slice(0, 120), String(body || '').slice(0, 300),
      'news');
    n++;
  }
  return { ok: true, n };
}

export async function dropPlannerPush(env, planner) {
  await ensurePush(env);
  await run(env, 'DELETE FROM push_subs WHERE planner=?', planner);
  await run(env, 'DELETE FROM reminders WHERE planner=?', planner);
}
```


<a id="srcratesjs"></a>
## `src/rates.js`

```js
/* ==================== قیمتِ لحظه‌ایِ بازار ====================
   طلا، سکه، ارز و اونس — همان چیزی که آدم روز را با نگاه‌کردن به آن
   شروع می‌کند.

   سه تصمیم، و هر سه به‌خاطرِ درسی که یک بار گران تمام شد:

   یک) هیچ‌چیز در پس‌زمینه اجرا نمی‌شود. نه کرون، نه تایمرِ سرور.
       فقط وقتی کسی صفحه را باز کرده و خواسته، یک درخواست بیرون
       می‌رود. برنامه‌ای که خودش مدام بیرون را می‌زند، یک بار شبکهٔ
       همین مجموعه را خواباند و دیگر این کار را نمی‌کنیم.

   دوم) نتیجه روی خودِ سرور کش می‌شود. ده نفر هم که هم‌زمان باز
       کرده باشند، در هر بازهٔ TTL فقط یک درخواست بیرون می‌رود. پس
       تعدادِ کاربر هیچ ربطی به فشارِ بیرونی ندارد.

   سوم) اگر بیرون جواب نداد، آخرین قیمتِ سالم با سنِ خودش برمی‌گردد
       و صفحه می‌گوید «مالِ چند دقیقه پیش». خطای شبکه نباید بخشی را
       سفید کند.

   منبع: همان فیدی که خودِ tgju.org صفحه‌اش را با آن پر می‌کند.
   کلید نمی‌خواهد و عمومی است. */

const SRC = 'https://call.tgju.org/ajax.json';

/* کمتر از این فاصله، دوباره بیرون نمی‌رویم.

   صفحه هر ۵ ثانیه می‌پرسد، پس کش هم باید ۵ ثانیه باشد — وگرنه صفحه
   ده بار همان عددِ کش‌شده را می‌گیرد و «آنلاین» بودنش دروغ است.

   یعنی حداکثر دوازده درخواست در دقیقه به یک میزبان، و فقط تا وقتی
   کسی واقعاً آن بخش را باز گذاشته. این یک درخواستِ معمولیِ وب است،
   نه گشتِ شبکه؛ و مهم‌تر از عددش این است که «چه یک کارتابل باز باشد
   چه بیست‌تا» عوض نمی‌شود — کش روی سرور است، نه روی مرورگر. */
const TTL_MS = 5 * 1000;
/* بیرون که کُند شد، نباید درخواستِ کاربر معطل بماند. */
const TIMEOUT_MS = 8000;
/* ---------- وقتی بازار جواب نمی‌دهد ----------
   یک منبع داریم و این واقعیت است: منبعِ دومی که فقط ارز دارد و نه
   طلا و سکه و اونس — یعنی همان چیزی که این بخش برایش ساخته شد —
   وابستگیِ تازه‌ای است بی‌آن‌که مسئله را حل کند.

   مسئلهٔ واقعی این نیست که منبع یکی است؛ این است که وقتی می‌افتد،
   بخش تاریک می‌شود. پس به‌جای منبعِ دوم، آخرین قیمتِ سالم تا
   دوازده ساعت نگه داشته می‌شود — با سنش، صریح و درشت.

   قیمتِ سه ساعت پیشِ طلا، وقتی گفته شود سه ساعت پیش است، هنوز به
   کار می‌آید: نظم بازار در سه ساعت زیر و رو نمی‌شود. چیزی که به کار
   نمی‌آید، صفحهٔ خالی است. و زنگِ خطر هم در همان ساعتِ اول خورده،
   پس کسی هم خبر دارد.

   بیشتر از دوازده ساعت دیگر نه — قیمتِ دیروز را امروز نشان دادن،
   حتی با برچسب، گمراه‌کننده است. */
const STALE_DEFAULT_MS = 12 * 60 * 60 * 1000;

/* و خودِ فید هم ردیفِ مرده دارد: «zinc» در همین فید تاریخش ۲۰۲۱ است و
   همان عددِ چهار سال پیش را می‌دهد، بی‌آنکه چیزی بگوید. پس ردیفی که
   تاریخش از این کهنه‌تر باشد اصلاً نشان داده نمی‌شود — نبودنِ یک
   قیمت بهتر از قیمتِ دروغ است. */
const ROW_MAX_AGE_MS = 7 * 24 * 60 * 60 * 1000;

/* چه چیزهایی و به چه ترتیبی. «rial: true» یعنی عددِ منبع ریال است و
   ما تومان نشان می‌دهیم؛ بقیه دلارِ جهانی‌اند و دست نمی‌خورند. */
const ROWS = [
  { k: 'price_dollar_rl', t: 'دلار آمریکا',      g: 'ارز',  rial: true },
  { k: 'price_eur',       t: 'یورو',             g: 'ارز',  rial: true },
  { k: 'price_gbp',       t: 'پوند انگلیس',      g: 'ارز',  rial: true },
  { k: 'price_aed',       t: 'درهم امارات',      g: 'ارز',  rial: true },
  { k: 'price_try',       t: 'لیر ترکیه',        g: 'ارز',  rial: true },

  { k: 'geram18',         t: 'طلای ۱۸ عیار',     g: 'طلا',  rial: true },
  { k: 'geram24',         t: 'طلای ۲۴ عیار',     g: 'طلا',  rial: true },
  { k: 'mesghal',         t: 'مثقال طلا',        g: 'طلا',  rial: true },
  { k: 'ons',             t: 'اونس جهانی',       g: 'طلا',  usd: true },
  { k: 'silver',          t: 'نقره (اونس)',      g: 'طلا',  usd: true },

  { k: 'sekee',           t: 'سکه امامی',        g: 'سکه',  rial: true },
  { k: 'sekeb',           t: 'سکه بهار آزادی',   g: 'سکه',  rial: true },
  { k: 'nim',             t: 'نیم‌سکه',          g: 'سکه',  rial: true },
  { k: 'rob',             t: 'ربع‌سکه',          g: 'سکه',  rial: true },
  { k: 'gerami',          t: 'سکه گرمی',         g: 'سکه',  rial: true },

  { k: 'crypto-bitcoin',  t: 'بیت‌کوین',          g: 'رمزارز', usd: true }
];

/* «2,920,000» → 2920000. منبع رشته می‌دهد و گاهی خالی. */
function num(v) {
  if (v == null) return null;
  const n = Number(String(v).replace(/[,\s]/g, ''));
  return Number.isFinite(n) ? n : null;
}

/* کشِ درون‌حافظه‌ای. روی هر ایزوله یکی است و با هر استقرار تازه
   می‌شود — همان چیزی که می‌خواهیم. */
let CACHE = { at: 0, rows: null, src: null };
let INFLIGHT = null;

/* ---------- وقتی شکلِ فید عوض می‌شود ----------
   این فید مالِ ما نیست. روزی نامِ کلیدها یا جای «current» عوض می‌شود
   و بخش تمیز خطا می‌دهد — ولی هیچ‌کس خبردار نمی‌شود جز وقتی کاربر
   بگوید «قیمت‌ها نمی‌آید». تا آن موقع ممکن است روزها گذشته باشد.

   پس خودِ ماژول می‌گوید که چه دید، و مسیر آن را به همان زنگی می‌دهد
   که خطاهای سرور از آن می‌روند. ساعتی یک بار، وگرنه یک فیدِ خرابْ
   ربات را هم خفه می‌کند. */
const ALARM_QUIET = 60 * 60 * 1000;
let lastAlarm = 0;
/* کمتر از این تعداد ردیف یعنی فید هست ولی دیگر آن چیزی نیست که بود. */
const MIN_ROWS = Math.ceil(ROWS.length / 2);

/* سنِ قیمت به حرفِ آدمیزاد — صفحه همین را نشان می‌دهد. */
function ageWord(ms) {
  const m = Math.round(ms / 60000);
  if (m < 2) return 'همین حالا';
  if (m < 60) return 'قیمتِ ' + m + ' دقیقه پیش';
  const h = Math.round(m / 60);
  return 'قیمتِ ' + h + ' ساعت پیش — بازار در دسترس نیست';
}

function alarm(what) {
  const now = Date.now();
  if (now - lastAlarm < ALARM_QUIET) return null;
  lastAlarm = now;
  return '\u26A0\uFE0F فیدِ قیمتِ بازار عوض شده\n' + SRC + '\n' + what +
         '\nبخشِ «قیمت بازار» تا درست شدنش چیزی نشان نمی‌دهد.';
}

async function pull() {
  const ctl = new AbortController();
  const timer = setTimeout(() => ctl.abort(), TIMEOUT_MS);
  try {
    const r = await fetch(SRC, {
      signal: ctl.signal,
      headers: { 'User-Agent': 'Mozilla/5.0', 'Accept': 'application/json' }
    });
    if (!r.ok) throw new Error('HTTP ' + r.status);
    const j = await r.json();
    const cur = j && j.current;
    if (!cur) { const e = new Error('کلیدِ «current» در پاسخ نیست'); e.shape = 1; throw e; }

    const rows = [];
    for (const d of ROWS) {
      const x = cur[d.k];
      if (!x) continue;
      const p = num(x.p), ch = num(x.d);
      if (p == null) continue;
      /* ریال → تومان. تقسیم بر ده، چون همهٔ کارتابل تومان است و دو
         واحد روی یک صفحه، بدترین نوعِ اشتباه را می‌سازد. */
      /* ردیفِ مرده را رد کن (بالا، کنارِ ROW_MAX_AGE_MS). */
      const ts = x.ts ? Date.parse(String(x.ts).replace(' ', 'T') + 'Z') : NaN;
      if (Number.isFinite(ts) && Date.now() - ts > ROW_MAX_AGE_MS) continue;

      const div = d.rial ? 10 : 1;
      rows.push({
        k: d.k, t: d.t, g: d.g,
        unit: d.rial ? 'تومان' : 'دلار',
        p: p / div,
        d: ch == null ? null : ch / div,
        dp: typeof x.dp === 'number' ? x.dp : num(x.dp),
        dir: x.dt === 'high' ? 1 : (x.dt === 'low' ? -1 : 0),
        h: num(x.h) == null ? null : num(x.h) / div,
        l: num(x.l) == null ? null : num(x.l) / div,
        at: x.ts || null
      });
    }
    if (!rows.length) {
      const e = new Error('هیچ‌کدام از ' + ROWS.length + ' کلیدِ شناخته‌شده پیدا نشد');
      e.shape = 1; throw e;
    }
    /* فید جواب داد ولی نصفِ ردیف‌ها نیامد: یعنی چیزی عوض شده، حتی اگر
       بخش هنوز چیزی برای نشان دادن داشته باشد. */
    const miss = rows.length < MIN_ROWS
      ? alarm('فقط ' + rows.length + ' قیمت از ' + ROWS.length + ' خوانده شد.')
      : null;
    CACHE = { at: Date.now(), rows, src: 'tgju', alarm: miss };
    return CACHE;
  } finally {
    clearTimeout(timer);
  }
}

/* یک درخواستِ بیرونی در هر لحظه. اگر ده نفر هم‌زمان بزنند، همه
   منتظرِ همان یکی می‌مانند و ده‌تا نمی‌شود. */
export async function getRates(force, staleMs) {
  /* پنجره از تنظیماتِ پنل می‌آید؛ نبودنش یعنی همان پیش‌فرض. */
  const STALE_MAX_MS = Number.isFinite(staleMs) && staleMs >= 0 ? staleMs : STALE_DEFAULT_MS;
  const age = Date.now() - CACHE.at;
  if (CACHE.rows && !force && age < TTL_MS)
    return { ok: true, cached: true, age, rows: CACHE.rows, at: CACHE.at };

  if (!INFLIGHT) {
    INFLIGHT = pull().catch(e => { throw e; }).finally(() => { INFLIGHT = null; });
  }
  try {
    const c = await INFLIGHT;
    const out = { ok: true, cached: false, age: 0, rows: c.rows, at: c.at };
    if (c.alarm) { out.alarm = c.alarm; c.alarm = null; }
    return out;
  } catch (e) {
    /* بیرون نشد. آخرین قیمتِ سالم، اگر خیلی کهنه نیست. */
    /* خطای شکل، خطای شبکه نیست: شبکه خودش درست می‌شود، این یکی نه. */
    const bell = e && e.shape ? alarm(e.message) : null;
    const old = Date.now() - CACHE.at;
    if (CACHE.rows && old < STALE_MAX_MS) {
      const out = { ok: true, cached: true, stale: true, age: old, rows: CACHE.rows,
                    at: CACHE.at, note: ageWord(old) };
      if (bell) out.alarm = bell;
      return out;
    }
    const out = { ok: false, error: 'قیمت‌ها از بازار گرفته نشد: ' + (e && e.message ? e.message : 'خطای شبکه') };
    if (bell) out.alarm = bell;
    return out;
  }
}

export const RATE_GROUPS = ['ارز', 'طلا', 'سکه', 'رمزارز'];
```


<a id="srcsectionsjs"></a>
## `src/sections.js`

```js
/* ==================== بخش‌های آماده ====================
   سیزده بخشِ اصلی داخلِ خودِ قالبِ کارتابل نوشته شده‌اند — هرکدام
   یک صفحهٔ کاملِ دست‌ساز با جدول و فرم و فیلترِ خودش. ساختنِ بخشِ
   تازه از آن راه یعنی نوشتنِ همهٔ آن‌ها از نو، برای هر بخش.

   ولی کارتابل از قبل یک موتورِ «جدولِ سفارشی» دارد که بخش‌های مشترک
   از آن ساخته می‌شوند: ستون‌هایش تعریف‌شدنی است و افزودن و ویرایش و
   حذف و فیلتر را خودش می‌دهد. این‌جا از همان استفاده می‌شود.

   پس هر «بخشِ آماده» یک مجموعهٔ ستون است، نه یک صفحهٔ تازه. نتیجه
   برای کاربر یکی است — یک بخش با جدولِ درست — ولی ساختنش یک تعریف
   است نه یک بازنویسی، و اضافه کردنِ بخشِ بعدی چند خط می‌شود.

   نوع‌های ستون همان‌هایی‌اند که موتور می‌فهمد:
     text · long · num · money · date · pick (با opts) · who (شخص) */

const c = (k, t, kind, opts) => (opts ? { k, t, kind, opts } : { k, t, kind });

export const SECTION_PRESETS = {
  contracts: {
    label: 'قراردادها',
    hint: 'طرفِ قرارداد، موضوع، تاریخ شروع و پایان، مبلغ و وضعیت',
    cols: [
      c('c1', 'طرفِ قرارداد', 'text'),
      c('c2', 'موضوع', 'text'),
      c('c3', 'شروع', 'date'),
      c('c4', 'پایان', 'date'),
      c('c5', 'مبلغ', 'money'),
      c('c6', 'وضعیت', 'pick', ['در انتظار امضا', 'جاری', 'تمام‌شده', 'فسخ‌شده']),
      c('c7', 'مسئول', 'who'),
      c('c8', 'یادداشت', 'long')
    ]
  },

  assets: {
    label: 'تجهیزات و دارایی‌ها',
    hint: 'دستگاه، سریال، محل، تحویل‌گیرنده، گارانتی و وضعیت',
    cols: [
      c('c1', 'نام دستگاه', 'text'),
      c('c2', 'کد / سریال', 'text'),
      c('c3', 'محل', 'text'),
      c('c4', 'تحویل‌گیرنده', 'who'),
      c('c5', 'تاریخ خرید', 'date'),
      c('c6', 'پایان گارانتی', 'date'),
      c('c7', 'وضعیت', 'pick', ['سالم', 'نیاز به تعمیر', 'در تعمیر', 'اسقاط']),
      c('c8', 'یادداشت', 'long')
    ]
  },

  vendors: {
    label: 'تأمین‌کنندگان',
    hint: 'تأمین‌کننده، کالا یا خدمت، تماس، مهلت تحویل و امتیاز',
    cols: [
      c('c1', 'تأمین‌کننده', 'text'),
      c('c2', 'کالا / خدمت', 'text'),
      c('c3', 'تلفن', 'text'),
      c('c4', 'مسئولِ ما', 'who'),
      c('c5', 'مهلت تحویل (روز)', 'num'),
      c('c6', 'امتیاز', 'pick', ['عالی', 'خوب', 'متوسط', 'ضعیف']),
      c('c7', 'آخرین خرید', 'date'),
      c('c8', 'یادداشت', 'long')
    ]
  },

  meetings: {
    label: 'جلسات و مصوبات',
    hint: 'موضوع جلسه، مصوبه، مسئولِ پیگیری و مهلت',
    cols: [
      c('c1', 'موضوع', 'text'),
      c('c2', 'تاریخ', 'date'),
      c('c3', 'شرکت‌کنندگان', 'text'),
      c('c4', 'مصوبه', 'long'),
      c('c5', 'مسئولِ پیگیری', 'who'),
      c('c6', 'مهلت', 'date'),
      c('c7', 'وضعیت', 'pick', ['باز', 'در حال انجام', 'انجام شد', 'منتفی'])
    ]
  },

  feedback: {
    label: 'شکایات و بازخورد',
    hint: 'شکایت یا بازخورد، شدت، مسئول رسیدگی و اقدامِ انجام‌شده',
    cols: [
      c('c1', 'از طرفِ', 'text'),
      c('c2', 'موضوع', 'text'),
      c('c3', 'تاریخ', 'date'),
      c('c4', 'شدت', 'pick', ['کم', 'متوسط', 'زیاد', 'بحرانی']),
      c('c5', 'مسئولِ رسیدگی', 'who'),
      c('c6', 'اقدام', 'long'),
      c('c7', 'وضعیت', 'pick', ['باز', 'در حال بررسی', 'حل شد', 'بسته'])
    ]
  },

  training: {
    label: 'آموزش و مهارت',
    hint: 'دوره، فراگیر، تاریخ، هزینه و نتیجه',
    cols: [
      c('c1', 'عنوان دوره', 'text'),
      c('c2', 'فراگیر', 'who'),
      c('c3', 'تاریخ', 'date'),
      c('c4', 'مدت (ساعت)', 'num'),
      c('c5', 'هزینه', 'money'),
      c('c6', 'وضعیت', 'pick', ['برنامه‌ریزی‌شده', 'در حال برگزاری', 'گذرانده', 'لغو شد']),
      c('c7', 'یادداشت', 'long')
    ]
  }
};

/* نامِ فارسی — برای صفحهٔ خرید، فاکتور و پنل. */
export const PRESET_LABEL = Object.fromEntries(
  Object.entries(SECTION_PRESETS).map(([k, v]) => [k, v.label]));

export const isPreset = id => Object.prototype.hasOwnProperty.call(SECTION_PRESETS, id);
```


<a id="srcseedjs"></a>
## `src/seed.js`

```js
/* دادهٔ اولیه — فقط بار اول که دیتابیس خالی است اجرا می‌شود */
const uid = () => crypto.randomUUID();

export async function seedIfEmpty(env) {
  const has = await env.DB.prepare('SELECT COUNT(*) n FROM categories').first();
  if (has && has.n > 0) return false;

  const cats = [
    ['delay', 'کاندوم تأخیری', 'برای طولانی‌تر شدن زمان', '#E0164B', '#FFE6EC'],
    ['dot', 'خاردار و شیاردار', 'بافت برجسته برای تحریک بیشتر', '#FF6A2B', '#FFEDE3'],
    ['thin', 'نازک و حساس', 'حس طبیعی‌تر، ضخامت کمتر', '#DB2777', '#FCE7F3'],
    ['gel', 'ژل و روان‌کننده', 'مکمل هر خرید', '#7C3AED', '#F1E9FE']
  ];
  const P = (n, b, pr, old, d, c, tag, extra = {}) => ({
    id: uid(), n, b, pr, old, d, c, tag, img: '', stock: 40,
    size: extra.size || 'استاندارد ۵۲ میلی‌متر', thickness: extra.thickness || '۰٫۰۶ میلی‌متر',
    count: extra.count || '۱۲ عددی', material: extra.material || 'لاتکس طبیعی',
    lube: extra.lube || 'سیلیکونی، پایه آبی سازگار', expiry: extra.expiry || '۴ سال از تاریخ تولید'
  });

  const products = [
    P('تأخیری کلاسیک ۱۲ عددی', 'کدکس', 145000, 178000, 'بی‌حس‌کنندهٔ ملایم، برای استفادهٔ هر روز.', 'delay', 'پرفروش'),
    P('تأخیری قوی ۱۲ عددی', 'ایکس‌دریم', 168000, 0, 'دوز بالاتر، تأخیرش رو خوب حس می‌کنی.', 'delay', ''),
    P('تأخیری خنک ۱۲ عددی', 'رید', 152000, 185000, 'منتول و بی‌حس‌کننده با هم — خنکی خوبی داره.', 'delay', '۱۸٪ تخفیف'),
    P('تأخیری دوبل ۱۲ عددی', 'ناچ', 189000, 0, 'دو لایه پوشش، بیشترین تأخیری که داریم.', 'delay', ''),
    P('تأخیری نرم ۱۲ عددی', 'شلوِن', 134000, 0, 'اثرش ملایمه، حس رو زیاد نمی‌گیره.', 'delay', ''),
    P('تأخیری با رایحه ۱۲ عددی', 'وانورا', 129000, 0, 'بوی وانیل می‌ده، نه بوی لاتکس.', 'delay', ''),
    P('تأخیری سایز بزرگ ۱۰ عددی', 'کدکس', 176000, 0, 'برای وقتی که سایز استاندارد تنگه.', 'delay', '', { size: 'بزرگ ۵۶ میلی‌متر', count: '۱۰ عددی' }),
    P('تأخیری اسپایک ۱۲ عددی', 'ایکس‌دریم', 163000, 0, 'هم تأخیری، هم بافت برجسته.', 'delay', ''),
    P('تأخیری تک‌بسته ۳ عددی', 'رید', 49000, 0, 'بستهٔ کوچیک، برای اینکه اول امتحانش کنی.', 'delay', '', { count: '۳ عددی' }),
    P('پک تأخیری ۲۴ عددی', 'ناچ', 298000, 349000, 'نسبت به تکی خیلی به‌صرفه‌تره.', 'delay', 'بسته اقتصادی', { count: '۲۴ عددی' }),

    P('خاردار برجسته ۱۲ عددی', 'ایکس‌دریم', 149000, 0, 'خارهای درشت توی تمام طولش.', 'dot', 'پرفروش'),
    P('شیاردار حلقه‌ای ۱۲ عددی', 'کدکس', 142000, 0, 'حلقه‌های عرضی برای حس بیشتر.', 'dot', ''),
    P('خاردار و شیاردار ۱۲ عددی', 'رید', 158000, 189000, 'هم خاردار، هم شیاردار — هر دو با هم.', 'dot', '۱۶٪ تخفیف'),
    P('مهره‌ای سه‌بعدی ۱۰ عددی', 'ناچ', 171000, 0, 'برجستگی‌هاش از معمولی درشت‌تره.', 'dot', '', { count: '۱۰ عددی' }),
    P('خاردار خنک ۱۲ عددی', 'شلوِن', 146000, 0, 'بافت برجسته به‌علاوهٔ ژل منتول.', 'dot', ''),
    P('اسپیرال پیچشی ۱۲ عددی', 'وانورا', 153000, 0, 'شیارهای مارپیچ توی بدنه.', 'dot', ''),
    P('خاردار نرم ۱۲ عددی', 'کدکس', 138000, 0, 'خارهاش ریز و ملایمه، برای شروع خوبه.', 'dot', ''),
    P('حلقه‌ای دوبل ۱۰ عددی', 'ایکس‌دریم', 165000, 0, 'دو ردیف حلقهٔ برجسته داره.', 'dot', '', { count: '۱۰ عددی' }),
    P('خاردار تک‌بسته ۳ عددی', 'رید', 46000, 0, 'بستهٔ کوچیک که راحت همراهت باشه.', 'dot', '', { count: '۳ عددی' }),
    P('پک بافت‌دار ۲۴ عددی', 'ناچ', 289000, 335000, 'چهار بافت مختلف توی یه جعبه.', 'dot', 'بسته اقتصادی', { count: '۲۴ عددی' }),

    P('فوق‌نازک ۰٫۰۳ ۱۲ عددی', 'کدکس', 159000, 0, 'نازکه، حس طبیعی‌تری داره.', 'thin', 'پرفروش', { thickness: '۰٫۰۳ میلی‌متر' }),
    P('فوق‌نازک ۰٫۰۲ ۱۰ عددی', 'ایکس‌دریم', 198000, 235000, 'نازک‌ترین چیزی که داریم.', 'thin', '۱۵٪ تخفیف', { thickness: '۰٫۰۲ میلی‌متر', count: '۱۰ عددی' }),
    P('نازک شفاف ۱۲ عددی', 'رید', 132000, 0, 'لاتکس بی‌رنگ با روان‌کنندهٔ زیاد.', 'thin', '', { thickness: '۰٫۰۴ میلی‌متر' }),
    P('نازک بدون بو ۱۲ عددی', 'ناچ', 144000, 0, 'بوی لاتکس نمی‌ده، برای آدمای حساس خوبه.', 'thin', ''),
    P('حساس با روان‌کنندهٔ زیاد ۱۲ عددی', 'شلوِن', 137000, 0, 'دو برابر بقیه روان‌کننده داره.', 'thin', ''),
    P('نازک سایز کوچک ۱۰ عددی', 'وانورا', 126000, 0, 'برای وقتی که استاندارد گشاده.', 'thin', '', { size: 'کوچک ۴۹ میلی‌متر', count: '۱۰ عددی' }),
    P('نازک سایز بزرگ ۱۰ عددی', 'کدکس', 168000, 0, 'روی سایزهای بزرگ‌تر فشار نمیاره.', 'thin', '', { size: 'بزرگ ۵۶ میلی‌متر', count: '۱۰ عددی' }),
    P('لاتکس‌فری ۱۰ عددی', 'ایکس‌دریم', 214000, 0, 'برای آلرژی به لاتکس.', 'thin', 'بدون لاتکس', { material: 'پلی‌ایزوپرن', count: '۱۰ عددی' }),
    P('نازک تک‌بسته ۳ عددی', 'رید', 44000, 0, 'بستهٔ کوچیک که راحت همراهت باشه.', 'thin', '', { count: '۳ عددی' }),
    P('پک نازک ۲۴ عددی', 'ناچ', 312000, 365000, 'عمده بگیری ارزون‌تر درمیاد.', 'thin', 'بسته اقتصادی', { count: '۲۴ عددی' }),

    P('ژل پایه آبی ۱۰۰ میلی', 'سِنسا', 98000, 0, 'با کاندوم می‌سازه، چسبناک هم نیست.', 'gel', 'پرفروش', { material: 'پایه آبی', count: '۱۰۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('ژل پایه آبی ۲۰۰ میلی', 'سِنسا', 149000, 179000, 'حجم بیشتر، قیمت هر میلی کمتر.', 'gel', '۱۷٪ تخفیف', { material: 'پایه آبی', count: '۲۰۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('ژل سیلیکونی ۵۰ میلی', 'لومه', 187000, 0, 'خیلی دووم میاره، توی آب هم کار می‌کنه.', 'gel', '', { material: 'سیلیکونی', count: '۵۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('ژل خنک‌کننده ۱۰۰ میلی', 'لومه', 112000, 0, 'عصارهٔ نعنا داره، خنک می‌کنه.', 'gel', '', { material: 'پایه آبی', count: '۱۰۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('ژل گرم‌کننده ۱۰۰ میلی', 'وانورا', 118000, 0, 'با تماس و اصطکاک گرم می‌شه.', 'gel', '', { material: 'پایه آبی', count: '۱۰۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('ژل آلوئه‌ورا ۱۰۰ میلی', 'سِنسا', 105000, 0, 'برای پوست حساس و خشکی خوبه.', 'gel', '', { material: 'پایه آبی', count: '۱۰۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('ژل بدون عطر و طعم ۱۵۰ میلی', 'لومه', 124000, 0, 'کاملاً خنثی، هیچ افزودنی نداره.', 'gel', '', { material: 'پایه آبی', count: '۱۵۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('ژل ماساژ ۲۰۰ میلی', 'وانورا', 163000, 0, 'غلیظ‌تره، مخصوص ماساژ.', 'gel', '', { material: 'پایه آبی', count: '۲۰۰ میلی‌لیتر', size: '—', thickness: '—', lube: '—' }),
    P('دستمال مرطوب بهداشتی ۲۰ عددی', 'سِنسا', 67000, 0, 'بدون الکل، pH متعادل.', 'gel', '', { material: '—', count: '۲۰ عددی', size: '—', thickness: '—', lube: '—' }),
    P('پک ژل + دستمال', 'سِنسا', 152000, 178000, 'ژل ۱۰۰ میلی به‌علاوهٔ دستمال، با هم ارزون‌تر.', 'gel', 'پک ترکیبی', { material: '—', count: 'پک', size: '—', thickness: '—', lube: '—' })
  ];

  const A = (slug, title, excerpt, body) => ({ id: uid(), slug, title, excerpt, body });

  const articles = [
    A('size-guide', 'سایزت رو چطور پیدا کنی؟',
      'مهم‌ترین چیز موقع انتخاب کاندومه و بیشتر آدما اشتباه انتخابش می‌کنن.',
      `بذار از یه چیز شروع کنم که خیلی‌ها نمی‌دونن: ملاک انتخاب سایز، **دور** آلته، نه طولش. تقریباً همهٔ کاندوم‌ها از نظر طول برای همه کافی‌ان. چیزی که فرق می‌کنه، عرضشونه.

## چطور اندازه بگیری
یه متر خیاطی یا حتی یه نخ بردار، دور قسمت میانی آلت در حالت نعوظ بپیچ و عددش رو یادداشت کن. همین.

- زیر ۱۱ سانت ← سایز کوچیک، عرض حدود ۴۹ میلی‌متر
- بین ۱۱ تا ۱۳ سانت ← استاندارد، عرض ۵۲ تا ۵۴
- بالای ۱۳ سانت ← بزرگ، عرض ۵۶ به بالا

## چرا اینقدر مهمه
کاندوم تنگ فشار میاره، حس رو کم می‌کنه و احتمال پارگیش بالاست. کاندوم گشاد هم وسط کار سُر می‌خوره و ممکنه در بیاد. هر دوش یعنی محافظت کمتر — پس این یکی رو جدی بگیر.

## اگه مطمئن نیستی
بستهٔ سه‌عددی توی دو سایز مختلف بگیر و امتحان کن. کاندوم درست باید بدون فشار بشینه و بدون کشیدن هم جدا نشه. همین دو تا نشونه کافیه.`),

    A('delay-condoms', 'کاندوم تأخیری واقعاً کار می‌کنه؟',
      'چطور کار می‌کنه، ملایم بگیری یا قوی، و یه نکته که خیلی‌ها یادشون می‌ره.',
      `کاندوم تأخیری توی سطح داخلیش یه مقدار کم مادهٔ بی‌حس‌کننده داره. این ماده حساسیت رو یه‌کم کم می‌کنه و در نتیجه زمان بیشتر می‌شه. بله، کار می‌کنه — ولی معجزه نیست.

## ملایم بگیرم یا قوی؟
اگه تا حالا امتحان نکردی، از ملایم شروع کن. نوع قوی برای بعضیا حس رو اونقدر کم می‌کنه که کل ماجرا بی‌مزه می‌شه. همیشه می‌تونی بعداً بری سراغ قوی‌تر، ولی برعکسش سخته.

## نکته‌ای که خیلی‌ها یادشون می‌ره
بعد از اینکه بسته رو باز کردی و کاندوم رو گذاشتی، **دستت رو بشور**. مادهٔ بی‌حس‌کننده روی انگشتات می‌مونه و اگه به پوست طرف مقابل برسه، حس اون هم کم می‌شه. این یکی رو خیلی‌ها نمی‌دونن.

## کِی جواب نمی‌ده
اگه انزال زودرس مداوم و آزاردهنده داری، کاندوم تأخیری فقط یه مسکن موقتیه. توی این حالت بهتره با پزشک یا مشاور حرف بزنی — علت‌هایی داره که واقعاً درمان می‌شن. خجالت هم نداره.`),

    A('lube-guide', 'ژل آبی یا سیلیکونی؟ کدوم رو برداری',
      'فرقشون چیه، کدوم با کاندوم می‌سازه، و یه اشتباه که کاندوم رو خراب می‌کنه.',
      `## ژل پایه آبی
گزینهٔ مطمئن و پیش‌فرض. با لاتکس هیچ مشکلی نداره، راحت شسته می‌شه و لک نمی‌ذاره. تنها ایرادش اینه که زودتر خشک می‌شه، ولی با یه‌کم آب دوباره راه میفته.

## ژل سیلیکونی
خیلی بیشتر دووم میاره و توی آب هم کار می‌کنه. با لاتکس می‌سازه، ولی **با اسباب‌بازی سیلیکونی نه** — سطحش رو خراب می‌کنه.

## این اشتباه رو نکن
روغن، وازلین، کرم بدن یا روغن بچه رو هیچ‌وقت با کاندوم لاتکس استفاده نکن. اینا ساختار لاتکس رو تجزیه می‌کنن و کاندوم توی چند دقیقه ضعیف و آمادهٔ پارگی می‌شه. خیلی مهمه.

## ژل فقط برای «مشکل» نیست
خشکی توی دوره‌های مختلف زندگی کاملاً طبیعیه و هیچ ربطی به میل جنسی نداره. ژل اصطکاک رو کم می‌کنه، جلوی درد و ساییدگی رو می‌گیره و حتی احتمال پارگی کاندوم رو هم میاره پایین. خیلی‌ها فقط برای اینکه حس بهتری داشته باشن ازش استفاده می‌کنن.`),

    A('latex-allergy', 'اگه بعدش خارش گرفتی، این رو بخون',
      'علائم حساسیت به لاتکس، چطور مطمئن شی، و چه جایگزینی داری.',
      `## علائم چیه
خارش، قرمزی، سوزش یا تورم توی محل تماس — معمولاً بین چند دقیقه تا چند ساعت بعدش. اگه این‌ها رو تجربه کردی، ممکنه به لاتکس حساس باشی.

## اول مطمئن شو
همیشه تقصیر لاتکس نیست. گاهی علتش اسپرم‌کش یا عطریه که توی کاندوم هست. یه کاندوم لاتکسی ساده و بدون افزودنی امتحان کن — اگه مشکلی نبود، یعنی مقصر لاتکس نبوده.

## جایگزین چی داری
کاندوم پلی‌ایزوپرن حس و کشسانیش خیلی نزدیک به لاتکسه ولی اون پروتئین حساسیت‌زا رو نداره. از نظر پیشگیری هم دقیقاً به اندازهٔ لاتکس مؤثره. توی همین فروشگاه هست.

## این رو جدی بگیر
اگه علائمت شدید بود یا نفس کشیدنت سخت شد، حتماً برو پیش پزشک. این مطلب برای آشناییه، جای تشخیص پزشک رو نمی‌گیره.`),

    A('storage-mistakes', '۵ اشتباهی که تقریباً همه می‌کنن',
      'جیب شلوار، داشبورد ماشین، و کارایی که محافظت رو کم می‌کنن.',
      `## ۱. نگه داشتن توی کیف پول یا جیب شلوار
گرما و فشار مداوم به لاتکس آسیب می‌زنه. کاندومی که ماه‌ها توی کیف پولت بوده، دیگه قابل اعتماد نیست. این شایع‌ترین اشتباهه.

## ۲. داشبورد ماشین
تابستون دمای داخل ماشین وحشتناک بالا می‌ره. کاندوم رو جای خنک و دور از نور نگه دار.

## ۳. باز کردن بسته با دندون یا ناخن
احتمال یه پارگی ریز که چشمت نمی‌بینتش رو بالا می‌بره. از همون لبهٔ دندونه‌دار و با انگشت بازش کن.

## ۴. خالی نکردن هوای نوک کاندوم
نوکش باید بین دو انگشت فشرده شه تا هواش بره بیرون. هوای حبس‌شده، شایع‌ترین علت پارگیه.

## ۵. نگاه نکردن به تاریخ انقضا
لاتکس با گذشت زمان شکننده می‌شه. قبل استفاده تاریخ روی بسته رو ببین، و اگه بسته باد کرده یا چسبناک بود، بندازش دور — ارزشش رو نداره.`)
  ];

  const pages = [
    ['terms', 'قوانین و مقررات',
`با ثبت سفارش در این فروشگاه، شرایط زیر را می‌پذیرید.

## شرایط خرید
- فروش این محصولات صرفاً به افراد بالای ۱۸ سال انجام می‌شود.
- قیمت‌ها به تومان و شامل مالیات بر ارزش افزوده است.
- تصاویر محصولات جنبهٔ نمایشی دارند؛ ملاک، مشخصات درج‌شده در صفحهٔ هر کالاست.

## ثبت و تأیید سفارش
پرداخت به‌صورت کارت‌به‌کارت انجام می‌شود. پس از ثبت سفارش، شمارهٔ کارت و مبلغ به شما نشان داده می‌شود و تصویر رسید را در همان صفحه بارگذاری می‌کنید. سفارش پس از بررسی رسید تأیید می‌شود. پرداخت اینترنتی و پرداخت در محل ارائه نمی‌شود. پس از تأیید پرداخت، برای هماهنگی نشانی و زمان تحویل با شما تماس گرفته می‌شود. سفارش‌هایی که تا ۲۴ ساعت پرداخت نشوند به‌طور خودکار لغو می‌شوند.

## ارسال
- تهران و کرج: پیک، با تحویل در همان روز برای سفارش‌های تا ساعت ۱۶.
- سایر شهرها: پست پیشتاز، ۲ تا ۳ روز کاری.
- بسته‌بندی در تمام روش‌ها بدون درج نام کالا انجام می‌شود.

## مرجوعی و انصراف
به دلیل ماهیت بهداشتی این کالاها، امکان مرجوع کردن بسته‌های باز شده وجود ندارد. کالای پلمب‌نشده، آسیب‌دیده یا مغایر با سفارش، تا ۷ روز پس از تحویل قابل مرجوع است و هزینهٔ ارسال مرجوعی بر عهدهٔ فروشگاه است.

## اصالت کالا
تمام محصولات دارای کد رهگیری وارداتی و تاریخ انقضای معتبرند. در صورت مشاهدهٔ هرگونه مغایرت، وجه به‌طور کامل بازگردانده می‌شود.`],

    ['privacy', 'حریم خصوصی',
`حفظ خصوصی بودن خرید شما، اصل اول این فروشگاه است.

## چه اطلاعاتی جمع‌آوری می‌شود
نام، شمارهٔ موبایل، نشانی و کد پستی — فقط به اندازه‌ای که برای ارسال سفارش لازم است. موقعیت مکانی تنها در صورتی ثبت می‌شود که خودتان روی نقشه انتخاب کنید.

## این اطلاعات کجا می‌رود
- در اختیار هیچ شرکت تبلیغاتی یا شخص ثالثی قرار نمی‌گیرد.
- فقط نام، نشانی و شمارهٔ تماس به شرکت حمل‌ونقل داده می‌شود، بدون ذکر محتویات بسته.
- سابقهٔ خرید شما در حساب کاربری‌تان قابل مشاهده است و در تبلیغات استفاده نمی‌شود.

## بسته‌بندی و پیامک
روی کارتن، فاکتور و پیامک‌های پیگیری، هیچ اشاره‌ای به نوع کالا وجود ندارد. نام فرستنده یک عنوان خنثی است.

## حذف اطلاعات
هر زمان بخواهید، می‌توانید حذف کامل حساب و اطلاعاتتان را درخواست کنید. این کار حداکثر ظرف ۴۸ ساعت انجام می‌شود.

## امنیت
ارتباط سایت رمزنگاری‌شده است و اطلاعات پرداخت هرگز روی سرورهای ما ذخیره نمی‌شود.`],

    ['contact', 'راه‌های ارتباط',
`## پشتیبانی
سؤالتان را در تلگرام یا بله برای ربات فروشگاه بفرستید: @sensacare_bot
هر پیامی که بنویسید به پشتیبانی می‌رسد و همان‌جا جوابتان را می‌دهیم.
هر روز از ساعت ۹ تا ۱۸

## پیگیری سفارش
شمارهٔ فاکتورتان را برای همان ربات بفرستید تا وضعیت سفارش را بگوید.

## ایمیل
sensacareinfo@gmail.com`]
  ];

  const stmts = [];

  cats.forEach((c, i) => stmts.push(env.DB
    .prepare('INSERT INTO categories(id,name,sub,acc,tint,pos) VALUES(?,?,?,?,?,?)')
    .bind(c[0], c[1], c[2], c[3], c[4], i)));

  products.forEach((p, i) => stmts.push(env.DB
    .prepare(`INSERT INTO products(id,n,b,pr,old,d,c,tag,img,stock,size,thickness,count,
      material,lube,expiry,active,pos) VALUES(?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)`)
    .bind(p.id, p.n, p.b, p.pr, p.old, p.d, p.c, p.tag, p.img, p.stock, p.size,
          p.thickness, p.count, p.material, p.lube, p.expiry, 1, i)));

  const mid = uid();
  const menu = [
    [uid(), 'پیشنهاد ویژه', '#deals', 1, null, 0],
    [uid(), 'پرفروش‌ها', '#best', 0, null, 1],
    [mid, 'کاندوم', '#c-delay', 0, null, 2],
    [uid(), 'تأخیری', '#c-delay', 0, mid, 0],
    [uid(), 'خاردار و شیاردار', '#c-dot', 0, mid, 1],
    [uid(), 'نازک و حساس', '#c-thin', 0, mid, 2],
    [uid(), 'ژل و روان‌کننده', '#c-gel', 0, null, 3],
    [uid(), 'مجله', '#blog', 0, null, 4],
    [uid(), 'راهنما', '#faq', 0, null, 5]
  ];
  menu.forEach(x => stmts.push(env.DB
    .prepare('INSERT INTO menu(id,label,href,hot,parent,pos) VALUES(?,?,?,?,?,?)').bind(...x)));

  articles.forEach((a, i) => stmts.push(env.DB
    .prepare(`INSERT INTO articles(id,slug,title,excerpt,body,cover,created,published)
      VALUES(?,?,?,?,?,?,?,1)`)
    .bind(a.id, a.slug, a.title, a.excerpt, a.body, '', Date.now() - i * 864e5)));

  pages.forEach(p => stmts.push(env.DB
    .prepare('INSERT INTO pages(slug,title,body,updated) VALUES(?,?,?,?)')
    .bind(p[0], p[1], p[2], Date.now())));

  stmts.push(env.DB.prepare('INSERT INTO settings(k,v) VALUES(?,?)').bind('freeOver', '0'));
  stmts.push(env.DB.prepare('INSERT INTO settings(k,v) VALUES(?,?)').bind('shipExpress', '400000'));
  stmts.push(env.DB.prepare('INSERT INTO settings(k,v) VALUES(?,?)')
    .bind('shipZones', JSON.stringify({ z1: 250000, z2: 320000, z3: 400000 })));
  stmts.push(env.DB.prepare('INSERT INTO settings(k,v) VALUES(?,?)').bind('telegram', '"siamak_la"'));
  stmts.push(env.DB.prepare('INSERT INTO settings(k,v) VALUES(?,?)').bind('shopName', '"سِنسا"'));
  stmts.push(env.DB.prepare('INSERT INTO settings(k,v) VALUES(?,?)')
    .bind('trust', JSON.stringify({ enamad: '', samandehi: '', union: '' })));

  await env.DB.batch(stmts);
  return true;
}
```


<a id="srcsharedjs"></a>
## `src/shared.js`

```js
/* بخش‌های مشترک بین چند کارتابل
   =================================================================
   تا حالا دادهٔ هر کارتابل مالِ خودش بود: دو تکه JSON در جدول kartabl
   که با شمارهٔ نسخه نوشته می‌شدند. این‌جا چیزِ سومی اضافه می‌شود —
   جدول‌هایی که چند کارتابل با هم دارند و هر کدام می‌توانند عوضش کنند.

   چرا ردیف‌به‌ردیف، نه یک تکهٔ JSON مثل بقیه؟
   چون بقیهٔ داده‌ها یک صاحب دارند و «آخرین نوشته برنده» مشکلی نمی‌سازد.
   این‌جا دو نفر هم‌زمان باز کرده‌اند؛ اگر کلِ جدول را بفرستند، آن‌که
   دیرتر ذخیره کرده کارِ اولی را پاک می‌کند. پس هر ردیف یک سطر است و
   هر کس فقط سطرِ خودش را می‌نویسد.

   حذف هم «نرم» است (ستون dead): اگر ردیف را واقعاً پاک کنیم، مرورگرِ
   آن یکی که هر چند ثانیه «چه چیزی عوض شده؟» می‌پرسد هیچ‌وقت نمی‌فهمد
   ردیف رفته و تا وقتی صفحه را نبندد نشانش می‌دهد.

   «دیتای شخصی» عمداً این‌جا نیست: محتوایش با کلیدِ خودِ کاربر در
   مرورگر رمز می‌شود و سرور فقط متنِ رمزشده را می‌بیند. مشترک کردنش
   یعنی پخش کردنِ کلید بین چند نفر، که کلِ آن لایه را بی‌معنی می‌کند. */

/* عمداً از kartabl.js چیزی وارد نمی‌شود: آن فایل خودش این‌جا را وارد
   می‌کند و حلقهٔ import، هرچند در ESM معمولاً کار می‌کند، یک روز سرِ
   ترتیبِ ارزیابی ما را زمین می‌زند. سه خطِ زیر همان سه‌تاست. */
import { orgList, orgsOf, membersOf, mgrsOf, orgById, cleanSlugs, pathOf, ORG_ID_RE } from './orgs.js';

const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();
const run = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).run();

/* ---------- انواعِ جدول ----------
   هر نوع یک فهرست ستون دارد. «kind» شکلِ خانه را می‌گوید:
     text  یک خطی | long متنِ بلند | num عدد | money مبلغ (تومان)
     date  تاریخ شمسی به شکل ۱۴۰۴/۰۷/۰۱ | pick فهرستِ بسته
   عرضِ ستون‌ها را صفحه از همین‌جا می‌گیرد، نه از CSS. */
/* ستون‌فقرتِ جدولِ دلخواه — همان دو ستونی که «کارهای تیمی» را کار
   می‌اندازند. کلیدهایشان با c1..cN قاطی نمی‌شود. */
const CUSTOM_SPINE = [
  { k: 'who', t: 'مسئول',     kind: 'who',  w: 130, edit: 'any' },
  {           t: 'تاریخ ثبت', kind: 'made', w: 110, edit: 'never' }
];

export const SHARED_TYPES = [
  { id: 'companies', label: 'شرکت‌ها', icon: '🏢', cols: [
    { k: 'name',  t: 'نام شرکت',    kind: 'text', w: 170 },
    { k: 'person',t: 'رابط',        kind: 'text', w: 130 },
    { k: 'phone', t: 'تلفن',        kind: 'text', w: 120, ltr: true },
    { k: 'addr',  t: 'نشانی',       kind: 'text', w: 200 },
    { k: 'note',  t: 'یادداشت',     kind: 'long' }
  ]},
  { id: 'servers', label: 'سرورها', icon: '🖥️', cols: [
    { k: 'name', t: 'نام سرور', kind: 'text', w: 150 },
    { k: 'ip',   t: 'آدرس',     kind: 'text', w: 130, ltr: true },
    { k: 'role', t: 'نقش',      kind: 'text', w: 130 },
    { k: 'stat', t: 'وضعیت',    kind: 'pick', w: 110, opts: ['فعال', 'خاموش', 'در حال کار'] },
    { k: 'note', t: 'یادداشت',  kind: 'long' }
  ]},
  { id: 'mvpn', label: 'خطوط MVPN', icon: '📱', cols: [
    { k: 'line',  t: 'شماره خط', kind: 'text', w: 130, ltr: true },
    { k: 'co',    t: 'شرکت',     kind: 'text', w: 160 },
    { k: 'stage', t: 'مرحله',    kind: 'pick', w: 130, opts: ['درخواست', 'در جریان', 'فعال', 'لغو'] },
    { k: 'date',  t: 'تاریخ',    kind: 'date', w: 120 },
    { k: 'note',  t: 'یادداشت',  kind: 'long' }
  ]},
  { id: 'tasks', label: 'کارها و چک‌لیست', icon: '✅', cols: [
    { k: 'task', t: 'کار',       kind: 'text', w: 220 },
    { k: 'cat',  t: 'دسته',      kind: 'text', w: 130 },
    { k: 'who',  t: 'مسئول',     kind: 'text', w: 120 },
    { k: 'due',  t: 'مهلت',      kind: 'date', w: 120 },
    { k: 'stat', t: 'وضعیت',     kind: 'pick', w: 120, opts: ['انجام نشده', 'در حال انجام', 'انجام شد'] },
    /* مثل «کارهای تیمی»: سرور می‌زندش، نه کاربر */
    { k: 'done', t: 'تاریخ انجام', kind: 'date', w: 115, edit: 'never' },
    { k: 'pri',  t: 'اولویت',    kind: 'pick', w: 100, opts: ['بالا', 'متوسط', 'پایین'] },
    { k: 'note', t: 'یادداشت',   kind: 'long' }
  ]},
  /* «کارهای تیمی» با بقیهٔ جدول‌ها یک فرق بنیادی دارد: هر ستون صاحبِ
     خودش را دارد. متنِ کار دستِ کسی است که نوشته، مسئول و مهلت دستِ
     مدیر، و تاریخِ انجام دستِ همان کسی که باید انجامش بدهد. تاریخِ ثبت
     اصلاً ستونِ داده نیست — همان لحظه‌ای است که ردیف ساخته شده و
     سرور نگهش داشته، پس کسی نمی‌تواند عقب‌وجلویش کند. */
  { id: 'team', label: 'کارهای تیمی', icon: '🎯', cols: [
    { k: 'task', t: 'کار',         kind: 'text', w: 230, edit: 'mgr' },
    /* مسئول را هر عضوی می‌گذارد، نه فقط مدیر: در عمل خودِ آدم‌ها بهتر
       می‌دانند کارِ تازه دستِ کیست و منتظر ماندن برای مدیر فقط کار را
       عقب می‌انداخت. اگر جایی خواستید فقط مدیر باشد، در پنل همین ستون
       را روی «فقط مدیر» بگذارید. */
    { k: 'who',  t: 'مسئول',       kind: 'who',  w: 130, edit: 'any' },
    {            t: 'تاریخ ثبت',   kind: 'made', w: 110, edit: 'never' },
    { k: 'due',  t: 'مهلت',        kind: 'date', w: 115, edit: 'mgr' },
    /* دستِ کسی نیست: وقتی وضعیت «انجام شد» می‌خورد، سرور همان روز
       را می‌زند. پیش از این دستِ «مسئول» بود و هر تاریخی می‌شد داد. */
    { k: 'done', t: 'تاریخ انجام', kind: 'date', w: 115, edit: 'never' },
    { k: 'stat', t: 'وضعیت',       kind: 'pick', w: 125, edit: 'doer',
      opts: ['انجام نشده', 'در حال انجام', 'انجام شد', 'متوقف'] },
    { k: 'pri',  t: 'اولویت',      kind: 'pick', w: 105, edit: 'mgr',
      opts: ['بالا', 'متوسط', 'پایین'] },
    { k: 'note', t: 'یادداشت',     kind: 'long', edit: 'mgrdoer' }
  ]},
  { id: 'invoices', label: 'فاکتورها', icon: '🧾', cols: [
    { k: 'no',   t: 'شماره',      kind: 'text',  w: 110, ltr: true },
    { k: 'who',  t: 'مشتری',      kind: 'text',  w: 170 },
    { k: 'date', t: 'تاریخ',      kind: 'date',  w: 115 },
    { k: 'due',  t: 'سررسید',     kind: 'date',  w: 115 },
    { k: 'amt',  t: 'مبلغ',       kind: 'money', w: 130 },
    { k: 'paid', t: 'پرداخت‌شده', kind: 'money', w: 130 },
    { k: 'stat', t: 'وضعیت',      kind: 'pick',  w: 120, opts: ['باز', 'نیمه', 'تسویه', 'معوق'] }
  ]},
  { id: 'payables', label: 'بدهی‌ها و پرداخت‌ها', icon: '💳', cols: [
    { k: 'who',  t: 'تأمین‌کننده', kind: 'text',  w: 170 },
    { k: 'what', t: 'بابت',        kind: 'text',  w: 190 },
    { k: 'due',  t: 'سررسید',      kind: 'date',  w: 115 },
    { k: 'amt',  t: 'مبلغ',        kind: 'money', w: 130 },
    { k: 'stat', t: 'وضعیت',       kind: 'pick',  w: 120, opts: ['باز', 'نیمه', 'تسویه', 'معوق'] }
  ]},
  { id: 'expenses', label: 'هزینه‌ها', icon: '🧮', cols: [
    { k: 'date', t: 'تاریخ',   kind: 'date',  w: 115 },
    { k: 'cat',  t: 'دسته',    kind: 'text',  w: 140 },
    { k: 'what', t: 'شرح',     kind: 'text',  w: 220 },
    { k: 'amt',  t: 'مبلغ',    kind: 'money', w: 130 }
  ]},
  { id: 'banks', label: 'حساب‌های بانکی', icon: '🏦', cols: [
    { k: 'bank', t: 'بانک',       kind: 'text',  w: 150 },
    { k: 'no',   t: 'شماره حساب', kind: 'text',  w: 180, ltr: true },
    { k: 'bal',  t: 'موجودی',     kind: 'money', w: 140 },
    { k: 'note', t: 'یادداشت',    kind: 'long' }
  ]},
  { id: 'contacts', label: 'طرف‌حساب‌ها', icon: '👥', cols: [
    { k: 'name',  t: 'نام',     kind: 'text', w: 170 },
    { k: 'role',  t: 'نسبت',    kind: 'text', w: 130 },
    { k: 'phone', t: 'تلفن',    kind: 'text', w: 130, ltr: true },
    { k: 'mail',  t: 'ایمیل',   kind: 'text', w: 170, ltr: true },
    { k: 'note',  t: 'یادداشت', kind: 'long' }
  ]},
  /* جدولِ دلخواه: ستون‌هایش را خودِ ادمین می‌نویسد. چیزی که این‌جا
     به‌عنوان cols می‌ماند فقط «ستون‌فقرات» است — مسئول و تاریخِ ثبت —
     که به هر جدولِ دلخواهی اضافه می‌شود. ستون‌های خودِ ادمین در
     shapeBox جلوی این‌ها می‌نشینند.

     چرا مسئول همیشه هست: خبرِ «کاری به شما سپرده شد»، فیلترِ «وظایفِ
     من»، نمای مدیر و قاعده‌های doer/mgrdoer همه از همین یک ستون
     می‌آیند. بدونش جدولِ دلخواه یک جدولِ ساده می‌شد، نه چیزی شبیه
     کارهای تیمی. */
  { id: 'custom', label: 'دلخواه — ستون‌هایش را خودم می‌نویسم', icon: '🧩',
    custom: true, cols: CUSTOM_SPINE },
  { id: 'notes', label: 'یادداشت‌های مشترک', icon: '📝', cols: [
    { k: 'title', t: 'موضوع', kind: 'text', w: 200 },
    { k: 'body',  t: 'متن',   kind: 'long' },
    { k: 'stat',  t: 'وضعیت', kind: 'pick', w: 120, opts: ['باز', 'بسته'] }
  ]}
];

export const typeById = id => SHARED_TYPES.find(t => t.id === id) || null;

/* چه کسانی می‌توانند یک ستون را عوض کنند. همین فهرست هم در پنل به
   ادمین نشان داده می‌شود، پس نامِ فارسی‌اش هم این‌جاست — دو فهرستِ
   جدا یعنی یک روز یکی‌شان گزینه‌ای می‌گیرد که آن یکی نمی‌شناسد. */
export const EDIT_RULES = [
  { id: 'mgr',     label: 'فقط مدیر' },
  { id: 'owner',   label: 'فقط سازندهٔ ردیف' },
  { id: 'doer',    label: 'فقط مسئولِ کار' },
  { id: 'mgrdoer', label: 'مدیر و مسئول' },
  { id: 'any',     label: 'همهٔ اعضا' },
  { id: 'never',   label: 'هیچ‌کس — فقط دیده می‌شود' }
];
const RULE_IDS = EDIT_RULES.map(r => r.id);

/* ---------- ساختِ جدول‌ها ----------
   در migrations هم هست؛ این‌جا هم می‌ماند تا اگر روی یک دیتابیسِ
   قدیمی‌تر اجرا شد، اولین درخواست خودش راه بیندازدش. */
let ready = false;
export async function ensureShared(env) {
  if (ready) return;
  try {
    await env.DB.batch([
      env.DB.prepare(`CREATE TABLE IF NOT EXISTS shared_boxes (
        id      TEXT PRIMARY KEY,
        title   TEXT NOT NULL DEFAULT '',
        type    TEXT NOT NULL DEFAULT 'notes',
        members TEXT NOT NULL DEFAULT '[]',
        created INTEGER NOT NULL DEFAULT 0
      )`),
      env.DB.prepare(`CREATE TABLE IF NOT EXISTS shared_rows (
        box     TEXT NOT NULL,
        rid     TEXT NOT NULL,
        v       TEXT NOT NULL DEFAULT '{}',
        updated INTEGER NOT NULL DEFAULT 0,
        by      TEXT NOT NULL DEFAULT '',
        dead    INTEGER NOT NULL DEFAULT 0,
        PRIMARY KEY (box, rid)
      )`),
      env.DB.prepare('CREATE INDEX IF NOT EXISTS shared_rows_box_upd ON shared_rows(box, updated)')
    ]);

    /* ستون‌هایی که بعداً اضافه شدند. اول می‌پرسیم چه ستون‌هایی هست و
       فقط نداشته‌ها را اضافه می‌کنیم. قبلاً هر پنج ALTER کورکورانه
       فرستاده می‌شد و روی هر دیتابیسِ به‌روز هر پنج‌تا خطا می‌خوردند —
       و چون ready فقط برای همین ایزوله است، این با هر بار بالا آمدنِ
       یک ایزولهٔ تازه دوباره تکرار می‌شد.

       ALTERها دسته‌ای فرستاده نمی‌شوند: دسته تراکنشی است و اگر یکی
       بخورد بقیه هم برمی‌گردند، پس اضافه شدنِ تدریجی از بین می‌رفت. */
    const cols = async t => {
      try { return new Set((await all(env, `PRAGMA table_info(${t})`)).map(r => r.name)); }
      catch (e) { return null; }
    };
    const [bx, rw] = await Promise.all([cols('shared_boxes'), cols('shared_rows')]);
    for (const [have, q, name] of [
      [bx, "ALTER TABLE shared_boxes ADD COLUMN mgrs TEXT NOT NULL DEFAULT '[]'", 'mgrs'],
      /* پیش‌فرضِ ۰ عمدی است: بخش‌هایی که از قبل ساخته شده‌اند نباید یک
         روز صبح خودبه‌خود قفل شوند و کسی نفهمد چرا دیگر نمی‌تواند
         ردیفِ همکارش را درست کند. بخشِ تازه با کلیدِ روشن ساخته
         می‌شود؛ قدیمی‌ها را خودِ ادمین وقتی خواست روشن می‌کند. */
      [bx, 'ALTER TABLE shared_boxes ADD COLUMN rowlock INTEGER NOT NULL DEFAULT 0', 'rowlock'],
      [bx, "ALTER TABLE shared_boxes ADD COLUMN org TEXT NOT NULL DEFAULT ''", 'org'],
      [bx, "ALTER TABLE shared_boxes ADD COLUMN perms TEXT NOT NULL DEFAULT '{}'", 'perms'],
      [bx, "ALTER TABLE shared_boxes ADD COLUMN cols TEXT NOT NULL DEFAULT ''", 'cols'],
      [rw, "ALTER TABLE shared_rows ADD COLUMN owner TEXT NOT NULL DEFAULT ''", 'owner'],
      [rw, 'ALTER TABLE shared_rows ADD COLUMN created INTEGER NOT NULL DEFAULT 0', 'created']
    ]) {
      if (have && have.has(name)) continue;
      try { await run(env, q); } catch (e) { /* از قبل هست */ }
    }
    ready = true;
  } catch (e) { /* اگر ساخته نشد، مسیرها خودشان خطا می‌دهند */ }
}

/* ---------- ستون‌های جدولِ دلخواه ----------
   ادمین اسم‌ها را با کاما (یا «،»، نقطه‌ویرگول، خطِ تیرهٔ فاصله‌دار، یا
   خطِ تازه) جدا می‌نویسد. نوعِ هر ستون اختیاری است و بعد از دونقطه
   می‌آید؛ ننوشتنش یعنی متنِ یک‌خطی:

     مشتری, مبلغ:مبلغ, سررسید:تاریخ, وضعیت:باز/بسته, شرح:بلند

   خطِ تیره فقط وقتی جداکننده است که دو طرفش فاصله باشد، وگرنه اسمی
   مثل «پیش‌فاکتور - ۲» وسطش نصف می‌شد. */
const CUSTOM_MAX = 12;
const KIND_WORDS = [
  ['بلند', 'long'], ['متن بلند', 'long'], ['توضیح', 'long'], ['یادداشت', 'long'],
  ['تاریخ', 'date'], ['مبلغ', 'money'], ['پول', 'money'],
  ['عدد', 'num'], ['رقم', 'num'], ['متن', 'text']
];
const KIND_W = { text: 150, long: 0, date: 115, money: 130, num: 110, pick: 125 };

/* پنل ستون‌ها را یکی‌یکی می‌سازد و همین شکل می‌فرستدشان. متنِ
   جداشده‌با‌کاما هم هنوز پذیرفته می‌شود (برای چیزی که از قبل ذخیره
   شده)، ولی راهِ اصلی این است: نامِ ستون هیچ‌وقت وسطِ یک جداکننده
   نصف نمی‌شود، چون اصلاً جداکننده‌ای در کار نیست. */
const KINDS_OK = ['text', 'long', 'date', 'money', 'num', 'pick'];

export function cleanCustomCols(list) {
  const out = [];
  for (const raw of (Array.isArray(list) ? list : [])) {
    const t = String((raw && raw.t) || '').trim().slice(0, 30);
    if (!t) continue;
    const kind = KINDS_OK.includes(raw && raw.kind) ? raw.kind : 'text';
    const col = { t, kind };
    if (kind === 'pick') {
      col.opts = (Array.isArray(raw.opts) ? raw.opts : String(raw.opts || '').split('/'))
        .map(o => String(o).trim().slice(0, 24)).filter(Boolean).slice(0, 12);
      /* کشویی بدونِ گزینه یعنی خانه‌ای که هیچ‌وقت پُر نمی‌شود */
      if (!col.opts.length) { col.kind = 'text'; delete col.opts; }
    }
    const w = KIND_W[col.kind];
    if (w) col.w = w;
    out.push(col);
    if (out.length >= CUSTOM_MAX) break;
  }
  return out;
}

export function parseCustomCols(raw) {
  const out = [];
  for (const piece of String(raw || '').split(/[,،;؛\n]+|\s+-\s+/)) {
    const line = piece.trim();
    if (!line) continue;
    const at = line.search(/[:：]/);
    const name = (at < 0 ? line : line.slice(0, at)).trim().slice(0, 30);
    if (!name) continue;
    const spec = at < 0 ? '' : line.slice(at + 1).trim();
    const col = { t: name };
    if (spec.includes('/')) {
      /* «باز/بسته/معوق» یعنی کشویی با همین گزینه‌ها */
      col.kind = 'pick';
      col.opts = spec.split('/').map(o => o.trim().slice(0, 24)).filter(Boolean).slice(0, 12);
      if (!col.opts.length) { col.kind = 'text'; delete col.opts; }
    } else {
      const hit = KIND_WORDS.find(([w]) => w === spec);
      col.kind = hit ? hit[1] : 'text';
    }
    const w = KIND_W[col.kind];
    if (w) col.w = w;
    out.push(col);
    if (out.length >= CUSTOM_MAX) break;
  }
  return out;
}

/* کلیدها c1..cN‌اند و به جایگاه بسته نیستند: وقتی ادمین فهرست را عوض
   می‌کند، ستونی که نامش همان مانده کلیدِ قبلی‌اش را نگه می‌دارد. وگرنه
   جابه‌جا کردنِ دو ستون، دادهٔ همهٔ ردیف‌ها را با هم عوض می‌کرد. */
export function keyCustomCols(cols, prev) {
  const byName = {};
  for (const c of (prev || [])) if (c.k && c.t) byName[c.t] = c.k;
  const used = new Set();
  const out = cols.map(c => {
    const k = byName[c.t];
    if (k && !used.has(k)) { used.add(k); return { ...c, k }; }
    return { ...c };
  });
  let n = 1;
  for (const c of out) {
    if (c.k) continue;
    while (used.has('c' + n)) n++;
    c.k = 'c' + n; used.add(c.k);
  }
  return out;
}

const readCustom = raw => { try { const a = JSON.parse(raw); return Array.isArray(a) ? a : []; } catch { return []; } };

/* ستون‌های خودِ ادمین جلو، ستون‌فقرات آخر */
const customCols = raw => [...readCustom(raw), ...CUSTOM_SPINE];

const parseMembers = s => { try { const a = JSON.parse(s); return Array.isArray(a) ? a : []; } catch { return []; } };

/* ادمین می‌تواند برای هر ستون بگوید چه کسی عوضش کند. آنچه ذخیره شده
   روی پیش‌فرضِ خودِ نوع می‌نشیند، نه جایش را می‌گیرد: ستونی که ادمین
   دربارهٔ آن حرفی نزده، همان رفتارِ همیشگی‌اش را دارد. */
const applyPerms = (cols, raw) => {
  let p = {};
  try { p = JSON.parse(raw || '{}') || {}; } catch { p = {}; }
  /* «__off» فهرستِ ستون‌هایی است که ادمین از این بخش برداشته. برداشتن
     یعنی از جدول می‌رود، نه اینکه داده‌اش پاک شود: اگر فردا برش
     گرداند، همان مقدارها سرِ جایشان‌اند. mergeRow هم هر کلیدِ ناشناسی
     را دست‌نخورده نگه می‌دارد، وگرنه اولین ویرایشِ بعدی پاکشان
     می‌کرد. */
  const off = Array.isArray(p.__off) ? p.__off : [];
  return cols
    .filter(c => !(c.k && off.includes(c.k)))
    /* «تاریخ انجام» از این قاعده بیرون است: دیگر یک انتخابِ دسترسی
       نیست، یک چیزی است که سرور خودش می‌نویسد. اگر ادمین پیش‌تر
       رویش قاعده‌ای گذاشته بود (در «کارهای تیمی» پیش‌فرضش «مسئول»
       بود)، همان قاعدهٔ کهنه در پایگاه‌داده مانده و بی این شرط
       دوباره بازش می‌کرد. */
    .map(c => (c.k && c.k !== 'done' && RULE_IDS.includes(p[c.k])) ? { ...c, edit: p[c.k] } : c);
};

const shapeBox = r => {
  const t = typeById(r.type);
  return { id: r.id, title: r.title, type: r.type,
           label: t ? t.label : r.type, icon: t ? t.icon : '📋',
           cols: t ? applyPerms(t.custom ? customCols(r.cols) : t.cols, r.perms) : [],
           /* متنی که ادمین نوشته، برای برگرداندن در فرمِ پنل */
           colspec: t && t.custom ? readCustom(r.cols) : null,
           members: parseMembers(r.members),
           mgrs: parseMembers(r.mgrs), rowlock: Number(r.rowlock || 0),
           org: r.org || '', orgPath: '',
           /* خامش هم می‌رود تا پنل بداند ادمین کدام ستون را دست زده و
              کدام هنوز پیش‌فرضِ نوع است. */
           perms: (() => { try { return JSON.parse(r.perms || '{}') || {}; } catch { return {}; } })(),
           off: (() => { try { const q = JSON.parse(r.perms || '{}') || {};
                               return Array.isArray(q.__off) ? q.__off : []; } catch { return []; } })(),
           created: r.created };
};

/* ---------- خواندن ----------
   بخشی که به گروه وصل است فهرستِ اعضای خودش را ندارد؛ اعضایش همان
   اعضای گروه‌اند. این‌جا جایگزین می‌شود تا بقیهٔ کد — قفل، مدیر، فهرستِ
   مسئول — فرقی بین این دو نبیند. */
async function withOrgs(env, boxes) {
  if (!boxes.some(b => b.org)) return boxes;
  const list = await orgList(env);
  const by = {};
  for (const o of list) by[o.id] = o;
  for (const b of boxes) {
    if (!b.org) continue;
    const o = by[b.org];
    /* گروهی که پاک شده: بخش بی‌عضو می‌ماند، نه اینکه ناگهان مالِ همه
       شود. ادمین در پنل می‌بیند که کسی نمی‌بیندش. */
    b.members = o ? o.members.slice() : [];
    b.orgPath = o ? pathOf(list, o.id) : '';
    /* مدیرِ گروه، مدیرِ همهٔ بخش‌های همان گروه هم هست. بخش می‌تواند
       مدیرِ خودش را هم داشته باشد — این دو با هم جمع می‌شوند، نه اینکه
       یکی جای آن یکی را بگیرد. */
    b.mgrs = [...new Set([...(o ? o.mgrs : []), ...b.mgrs])]
      .filter(m => b.members.includes(m));
  }
  return boxes;
}

export async function boxesFor(env, slug) {
  await ensureShared(env);
  /* دو پرسشِ مستقل، پس با هم. */
  const [rows, mine] = await Promise.all([
    all(env, 'SELECT * FROM shared_boxes ORDER BY created, id'),
    orgsOf(env, slug)
  ]);
  /* اول غربال، بعد پر کردن. برعکسش یعنی اگر فقط یک بخش در کلِ سیستم به
     گروهی وصل باشد، هر کاربری — حتی کسی که هیچ بخشِ گروهی ندارد —
     هزینهٔ خواندنِ درختِ سازمان را می‌داد. غربال کردن این‌جا امن است
     چون شاخهٔ گروه فقط b.org را می‌خواند، نه اعضا را. */
  const mineBoxes = rows.map(shapeBox)
    .filter(b => b.org ? mine.includes(b.org) : b.members.includes(slug));
  return withPeople(env, await withOrgs(env, mineBoxes));
}

/* ستونِ «مسئول» باید اسمِ آدم‌ها را نشان بدهد نه slug را. اسم‌ها یک بار
   خوانده می‌شوند، نه یک‌بار برای هر بخش. */
async function withPeople(env, boxes) {
  const need = [];
  for (const b of boxes) for (const m of b.members) if (!need.includes(m)) need.push(m);
  let names = {};
  if (need.length) {
    try {
      const rows = await all(env,
        `SELECT slug, name FROM planners WHERE slug IN (${need.map(() => '?').join(',')})`, ...need);
      for (const r of rows) names[r.slug] = r.name || r.slug;
    } catch (e) { names = {}; }
  }
  for (const b of boxes)
    b.people = b.members.map(m => ({ slug: m, name: names[m] || m }));
  return boxes;
}

export async function allBoxes(env) {
  await ensureShared(env);
  const rows = await all(env, 'SELECT * FROM shared_boxes ORDER BY created, id');
  return withOrgs(env, rows.map(shapeBox));
}

export async function getBox(env, id) {
  await ensureShared(env);
  const r = await one(env, 'SELECT * FROM shared_boxes WHERE id=?', String(id || ''));
  if (!r) return null;
  const b = shapeBox(r);
  /* یک بخش، پس کلِ درختِ سازمان خوانده نمی‌شود — فقط اعضای همین گروه.
     این مسیر هر شش ثانیه صدا زده می‌شود و با هر ویرایش و هر حذف، پس
     یک پرسشِ اضافه این‌جا ضرب می‌شود در تعدادِ آدم‌ها و ساعت‌ها.
     «مسیرِ گروه» هم این‌جا به کار نمی‌آید و فرستاده نمی‌شود. */
  if (b.org) {
    const [mem, mgr] = await Promise.all([membersOf(env, b.org), mgrsOf(env, b.org)]);
    b.members = mem;
    b.mgrs = [...new Set([...mgr, ...b.mgrs])].filter(m => mem.includes(m));
  }
  return b;
}

/* ---------- خبرِ کارهای تازه ----------
   تازه‌سازیِ عادی فقط وقتی کار می‌کند که همان بخش باز باشد، وگرنه یک
   کارتابلِ رهاشده تا ابد به سرور می‌زند. ولی خبر دقیقاً وقتی لازم است
   که آدم جای دیگری از کارتابلش نشسته — پس این مسیر هست: پس‌زمینه هر
   نیم‌دقیقه یک بار می‌پرسد «چیزی تازه هست؟».

   عمداً از boxesFor استفاده نمی‌کند: آن اسمِ آدم‌ها و درختِ گروه را هم
   می‌آورد که این‌جا به کار نمی‌آید و چهار-پنج پرسش خرج دارد. این‌جا سه
   پرسش است، هر چند بخش که باشد — نه یکی به‌ازای هر بخش. D1 روی شبکه
   است و پرسشِ داخلِ حلقه گران تمام می‌شود.

   سقفِ شصت ردیف عمدی است: کسی که یک هفته نیامده، شصت خبر هم برایش
   همان‌قدر بی‌معناست که ششصد تا. */
export async function newsFor(env, slug, since = 0) {
  await ensureShared(env);
  const [rows, mine] = await Promise.all([
    all(env, 'SELECT id, members, org FROM shared_boxes'),
    orgsOf(env, slug)
  ]);
  const ids = rows
    .filter(r => r.org ? mine.includes(r.org) : parseMembers(r.members).includes(slug))
    .map(r => r.id);
  if (!ids.length) return [];
  const got = await all(env,
    `SELECT box, rid, v, updated, by, owner FROM shared_rows
      WHERE box IN (${ids.map(() => '?').join(',')}) AND updated>? AND dead=0
      ORDER BY updated LIMIT 60`, ...ids, Number(since) || 0);
  return got.map(r => {
    let v = {};
    try { v = JSON.parse(r.v) || {}; } catch { v = {}; }
    return { box: r.box, rid: r.rid, v, updated: r.updated,
             by: r.by, owner: r.owner || r.by || '' };
  });
}

/* «since» یعنی: از این لحظه به بعد چه چیزی عوض شده؟ صفحه همین را هر
   چند ثانیه می‌پرسد، پس جوابش معمولاً خالی است و ارزان تمام می‌شود.
   ردیف‌های حذف‌شده هم می‌آیند (با dead=1) تا آن طرف بداند بردارد. */
export async function rowsSince(env, boxId, since = 0) {
  await ensureShared(env);
  const rows = await all(env,
    `SELECT rid, v, updated, by, dead, owner, created FROM shared_rows
      WHERE box=? AND updated>? ORDER BY updated`,
    String(boxId), Number(since) || 0);
  return rows.map(r => {
    let v = {};
    try { v = JSON.parse(r.v) || {}; } catch { v = {}; }
    /* ردیف‌های قدیمی صاحب ندارند؛ «آخرین کسی که دست زد» نزدیک‌ترین
       چیزی است که داریم و بهتر از بی‌صاحب گذاشتنشان است. */
    return { rid: r.rid, v, updated: r.updated, by: r.by, dead: !!r.dead,
             owner: r.owner || r.by || '', created: r.created || r.updated || 0 };
  });
}

/* ---------- نوشتن ----------
   مقدارها همین‌جا تمیز می‌شوند، نه در مرورگر: فقط ستون‌هایی که این نوع
   دارد نگه داشته می‌شوند و هر خانه سقفِ طول دارد. پس اگر کسی مستقیم
   به API بزند هم چیزی بیرون از شکلِ جدول ننشیند. */
const MAX_CELL = 4000;
const MAX_ROWS = 2000;

/* ستون‌ها از خودِ بخش می‌آیند، نه از نوعش: نوعِ «دلخواه» ستون‌های
   ثابت ندارد و ستون‌هایش روی همان بخش نشسته‌اند. تا وقتی این‌جا از نوع
   خوانده می‌شد، هر چیزی که ادمین خودش ساخته بود بی‌صدا دور ریخته
   می‌شد — ردیف ذخیره می‌شد ولی خانه‌هایش خالی. */
/* ارقامِ فارسی/عربی → لاتین، به‌علاوهٔ جداکنندهٔ هزارگان و ممیزِ فارسی */
export const latinNum = s => String(s)
  .replace(/[\u06F0-\u06F9\u0660-\u0669]/g, c => {
    const n = c.charCodeAt(0);
    return String(n >= 0x6F0 ? n - 0x6F0 : n - 0x660);
  })
  .replace(/\u066C/g, '')
  .replace(/\u066B/g, '.');

export function cleanRow(cols, v) {
  const out = {};
  for (const c of (cols || [])) {
    if (!c.k) continue;          /* ستونِ نمایشی مثل «تاریخ ثبت» داده ندارد */
    let x = v && v[c.k];
    if (x === undefined || x === null) continue;
    if (c.kind === 'num' || c.kind === 'money') {
      /* رقمِ فارسی و عربی هم عدد است. کارتابل عددها را فارسی نشان
         می‌دهد و کاربر هم فارسی تایپ می‌کند؛ اگر این‌جا ترجمه نشود،
         Number روی «۲۵٬۰۰۰» NaN می‌دهد و مبلغ صفر ذخیره می‌شود. */
      const n = Number(latinNum(String(x)).replace(/[,\s]/g, ''));
      out[c.k] = Number.isFinite(n) ? n : 0;
    } else {
      out[c.k] = String(x).slice(0, c.kind === 'long' ? MAX_CELL : 300);
    }
  }
  return out;
}

/* تاریخِ شمسیِ امروز، به همان شکلی که خانه‌های تاریخ در صفحه نشان
   می‌دهند: «۱۴۰۵/۰۷/۱۳».

   عمداً با تقویمِ لاتین حساب می‌شود و بعد رقم‌ها فارسی می‌شوند، نه با
   «fa-IR» مستقیم: شمارهٔ رقم‌های fa-IR به تنظیماتِ محیط بند است و روی
   یک سرور می‌تواند لاتین دربیاید و روی سرورِ دیگر فارسی. آن‌وقت دو
   ردیف با دو شکلِ متفاوت ذخیره می‌شدند و هیچ پالایه‌ای رویشان کار
   نمی‌کرد. */
export function todayShamsi(now) {
  try {
    const g = {};
    new Intl.DateTimeFormat('en-u-ca-persian-nu-latn',
      { year: 'numeric', month: '2-digit', day: '2-digit' })
      .formatToParts(new Date(now || Date.now()))
      .forEach(x => { g[x.type] = x.value; });
    if (!g.year) return '';
    const s2 = `${g.year}/${g.month}/${g.day}`;
    return s2.replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
  } catch { return ''; }
}

/* ستونی که «تاریخ انجام» است. از روی کلیدش شناخته می‌شود، نه از روی
   عنوانش: ادمین می‌تواند عنوان را عوض کند و آن‌وقت این از کار
   می‌افتاد. */
function doneDateCol(box) {
  return (box.cols || []).find(c => c.k === 'done' && c.kind === 'date') || null;
}

const RID_RE = /^[a-z0-9]{6,32}$/;

/* ---------- چه کسی چه ستونی را می‌تواند عوض کند ----------
   این‌جا روی سرور است، نه در صفحه. خانهٔ خاکستریِ مرورگر ادب است، قفل
   نیست: هر کسی می‌تواند مستقیم به API بزند. پس صفحه هم همین را نشان
   می‌دهد و سرور هم همین را اعمال می‌کند، و حرفِ آخر مالِ سرور است.

   قاعده‌ها:
     any    هر عضوی
     owner  فقط کسی که ردیف را ساخته
     mgr    فقط مدیرِ این بخش
     doer   فقط کسی که مسئولِ این کار است (تا وقتی مسئولی نیست، سازنده)
     never  هیچ‌کس — سرور خودش پرش می‌کند

   ستونی که قاعده ندارد از کلیدِ «قفلِ مالکیت»ِ خودِ بخش پیروی می‌کند:
   روشن یعنی فقط صاحبِ ردیف، خاموش یعنی هر عضوی. جدولِ سرورها قفل
   نمی‌خواهد، یادداشتِ مشترک می‌خواهد. */
const isMgr = (box, by) => !!by && (box.mgrs || []).includes(by);

/* کاری که «انجام شد» خورده، بسته است. واژه‌اش را از خودِ ستونِ وضعیت
   می‌خوانیم نه از فهرستی دستی، چون هر نوعِ جدول واژهٔ خودش را دارد.

   یک درِ پشتی می‌ماند و عمدی است: مدیرِ همان بخش می‌تواند وضعیت را
   برگرداند. بدونِ آن، یک کلیکِ اشتباه کار را برای همیشه دست‌نخوردنی
   می‌کرد و هیچ راهی برای بازکردنش نبود. */
export function rowDone(box, row) {
  const c = (box.cols || []).find(x => x.k === 'stat' && Array.isArray(x.opts));
  if (!c) return false;
  const v = row && row.v ? String(row.v[c.k] == null ? '' : row.v[c.k]) : '';
  return /^انجام شد/.test(v.trim());
}

export function canEdit(box, col, by, row) {
  const rule = col.edit || (box.rowlock ? 'owner' : 'any');
  if (rule === 'never') return false;
  if (rowDone(box, row)) return isMgr(box, by) && col.k === 'stat';
  if (rule === 'any') return true;
  /* مدیر بقیهٔ قفل‌ها را باز می‌کند — وگرنه اگر کسی شرکت را ترک کند،
     ردیف‌هایش برای همیشه دست‌نخوردنی می‌مانند. */
  if (isMgr(box, by)) return true;
  const owner = row && row.owner;
  if (rule === 'owner') return !owner || owner === by;
  if (rule === 'doer' || rule === 'mgrdoer') {
    /* مدیر بالاتر رد شده، پس این‌جا mgrdoer و doer یک کار می‌کنند.
       تا وقتی مسئولی انتخاب نشده، سازندهٔ ردیف همان نقش را دارد —
       وگرنه کارِ تازه‌نوشته تا انتخابِ مسئول دست‌نخوردنی می‌ماند. */
    const who = row && row.v && row.v.who;
    return who ? who === by : (!owner || owner === by);
  }
  return false;
}

/* آنچه فرستاده شده با آنچه بود ادغام می‌شود: هر خانه‌ای که این آدم
   اجازه‌اش را ندارد، مقدارِ قبلی‌اش سرِ جایش می‌ماند. عمداً خطا
   نمی‌دهیم و کلِ ذخیره را رد نمی‌کنیم — وگرنه یک خانهٔ قفل، نوشتنِ
   خانه‌های مجاز را هم می‌خوابانَد. اسمِ خانه‌های ردشده برمی‌گردد تا
   صفحه بتواند بگوید چه چیزی نوشته نشد. */
/* بیرون داده می‌شود تا بشود قاعده‌هایش را جدا سنجید؛ هیچ‌جای دیگری
   از آن استفاده نمی‌کند. */
export function mergeRow(box, by, old, incoming) {
  const clean = cleanRow(box.cols, incoming);
  const out = {};
  const kept = [];
  /* ستون‌های خودِ این بخش، نه ستون‌های خامِ نوع: قاعده‌هایی که ادمین
     عوض کرده روی همین‌ها نشسته‌اند. */
  /* ستونی که ادمین برداشته دیگر در box.cols نیست، پس حلقهٔ زیر به آن
     نمی‌رسد و مقدارش در out نمی‌افتد — یعنی اولین ویرایشِ بعدی پاکش
     می‌کرد. این‌جا اول همه‌چیزِ قبلی برداشته می‌شود و حلقه فقط
     ستون‌های امروزی را روی آن می‌نویسد. */
  if (old && old.v) for (const k in old.v) out[k] = old.v[k];
  for (const c of (box.cols || [])) {
    if (!c.k) continue;
    const prev = old && old.v ? old.v[c.k] : undefined;
    const keep = () => { if (prev !== undefined) out[c.k] = prev; };
    if (!(c.k in clean)) { keep(); continue; }
    let x = clean[c.k];
    /* «مسئول» باید یکی از اعضای همین بخش باشد؛ وگرنه فردا یک اسمِ
       غریبه در ستون می‌ماند و هیچ‌کس نمی‌تواند آن ردیف را جلو ببرد. */
    if (c.kind === 'who' && x && !(box.members || []).includes(x)) { keep(); kept.push(c.t); continue; }
    if (!canEdit(box, c, by, old)) {
      keep();
      if (String(prev == null ? '' : prev) !== String(x)) kept.push(c.t);
      continue;
    }
    out[c.k] = x;
  }

  /* تاریخِ انجام دستِ کسی نیست — خودِ سرور می‌زندش.

     کاربر گفت: «وقتی کاربر میزنه انجام شد و کار بسته میشه برام تاریخِ
     همون روز بنداز، کاربر نتونه عوض بکنه دیگه.»

     چرا این‌جا و نه در صفحه؟ چون خانهٔ خاکستریِ مرورگر ادب است، قفل
     نیست؛ هر کسی می‌تواند مستقیم به API بزند. و چرا در همین ادغام؟
     چون در همان درخواستی که وضعیت «انجام شد» می‌شود، ردیف هنوز از دیدِ
     canEdit باز است — یعنی کاربر می‌توانست در همان یک حرکت هر تاریخی
     که خواست بگذارد و از آن به بعد قفل شود.

     و وقتی مدیر کار را دوباره باز می‌کند، تاریخ پاک می‌شود: ماندنش
     یعنی کاری که هنوز تمام نشده یک تاریخِ انجام دارد، و چون بعدش قفل
     است هیچ‌کس هم نمی‌تواند درستش کند. */
  const dc = doneDateCol(box);
  if (dc) {
    /* این ستون قفل است، پس حلقهٔ بالا اسمش را در «نوشته نشد» گذاشته.
       ولی نوشته می‌شود — فقط نه با مقداری که کاربر فرستاده. ماندنش در
       آن فهرست یعنی صفحه بی‌خود هشدار می‌دهد. */
    const ix = kept.indexOf(dc.t);
    if (ix >= 0) kept.splice(ix, 1);
    const wasDone = rowDone(box, old);
    const nowDone = rowDone(box, { v: out });
    if (nowDone && !wasDone) out[dc.k] = todayShamsi();
    else if (!nowDone && wasDone) out[dc.k] = '';
    else if (wasDone) out[dc.k] = (old && old.v ? old.v[dc.k] : '') || '';
  }

  return { v: out, kept };
}

const sameRow = (a, b) => JSON.stringify(a) === JSON.stringify(b);

export async function putRow(env, box, rid, v, by) {
  await ensureShared(env);
  const id = String(rid || '');
  if (!RID_RE.test(id)) return { error: 'شناسهٔ ردیف درست نیست.' };
  const me = String(by || '').slice(0, 40);
  const now = Date.now();

  const prev = await one(env,
    'SELECT v, owner, created, updated FROM shared_rows WHERE box=? AND rid=?', box.id, id);
  let oldV = {};
  if (prev) { try { oldV = JSON.parse(prev.v) || {}; } catch { oldV = {}; } }
  const old = prev
    ? { v: oldV, owner: prev.owner || '', created: prev.created || now }
    : { v: {}, owner: me, created: now };

  if (!prev) {
    const n = await one(env, 'SELECT COUNT(*) AS n FROM shared_rows WHERE box=? AND dead=0', box.id);
    if ((n && n.n || 0) >= MAX_ROWS) return { error: 'این جدول پر شده است.' };
  }

  const m = mergeRow(box, me, old, v);

  /* اگر هیچ‌چیز واقعاً عوض نشد، ننویس. وگرنه هر بار که کسی روی یک
     خانهٔ قفل کلیک کند، updated جلو می‌رود و مرورگرِ بقیه بی‌دلیل
     ردیف را از نو می‌کشد و وسطِ تایپشان می‌پرد. */
  if (prev && sameRow(m.v, oldV))
    return { ok: true, rid: id, updated: prev.updated || now, v: oldV,
             owner: old.owner, created: old.created, kept: m.kept };

  await run(env,
    `INSERT INTO shared_rows(box,rid,v,updated,by,dead,owner,created)
     VALUES(?,?,?,?,?,0,?,?)
     ON CONFLICT(box,rid) DO UPDATE SET v=excluded.v, updated=excluded.updated,
                                        by=excluded.by, dead=0`,
    box.id, id, JSON.stringify(m.v), now, me, old.owner, old.created);
  return { ok: true, rid: id, updated: now, v: m.v,
           owner: old.owner, created: old.created, kept: m.kept };
}

export async function killRow(env, box, rid, by) {
  await ensureShared(env);
  const id = String(rid || '');
  if (!RID_RE.test(id)) return { error: 'شناسهٔ ردیف درست نیست.' };
  const me = String(by || '').slice(0, 40);
  /* کارِ تمام‌شده بسته است: نه ویرایش، نه برداشتن. فقط مدیرِ همان
     بخش. وگرنه قفلِ ویرایش دور زده می‌شد — کافی بود ردیف را پاک کنند
     و دوباره بنویسند. */
  {
    const r = await one(env, 'SELECT v FROM shared_rows WHERE box=? AND rid=?', box.id, id);
    let v = null;
    try { v = r ? JSON.parse(r.v) : null; } catch (e) { v = null; }
    if (v && rowDone(box, { v }) && !isMgr(box, me))
      return { error: 'این کار «انجام شد» خورده و بسته است؛ فقط مدیرِ این بخش می‌تواند بازش کند.' };
  }
  /* برداشتن از هر ویرایشی سنگین‌تر است: چیزی که رفت برنمی‌گردد. پس
     وقتی قفلِ مالکیت روشن است، فقط صاحبِ ردیف یا مدیر. */
  if (box.rowlock) {
    const r = await one(env, 'SELECT owner, by FROM shared_rows WHERE box=? AND rid=?', box.id, id);
    const owner = r ? (r.owner || r.by || '') : '';
    if (owner && owner !== me && !isMgr(box, me))
      return { error: 'این ردیف را کسی دیگر ساخته؛ فقط خودش یا مدیرِ این بخش می‌تواند برش دارد.' };
  }
  const now = Date.now();
  await run(env,
    'UPDATE shared_rows SET dead=1, updated=?, by=? WHERE box=? AND rid=?',
    now, me, box.id, id);
  return { ok: true, rid: id, updated: now };
}

/* ---------- کارهای ادمین ---------- */
const BOX_ID_RE = /^[a-z0-9][a-z0-9-]{1,30}$/;

export async function saveBox(env, body, knownSlugs) {
  await ensureShared(env);
  const id = String(body.id || '').trim().toLowerCase();
  if (!BOX_ID_RE.test(id))
    return { error: 'شناسه فقط حروف کوچک انگلیسی، عدد و خط تیره — بین ۲ تا ۳۱ نویسه.' };
  const title = String(body.title || '').trim().slice(0, 60);
  if (!title) return { error: 'یک عنوان بنویسید.' };
  const type = String(body.type || '');
  if (!typeById(type)) return { error: 'این نوع جدول را نمی‌شناسم.' };

  /* دو راهِ عضویت، و هم‌زمان نمی‌شوند: یا فهرستِ دستیِ اسم‌ها، یا یک
     گروه. اگر هر دو بود، فردا معلوم نبود کدام حرفِ آخر را می‌زند. */
  const org = String(body.org || '').trim();
  if (org && !ORG_ID_RE.test(org)) return { error: 'گروه درست نیست.' };

  /* فقط کارتابل‌هایی که واقعاً هستند؛ وگرنه فردا یک اسمِ غلط در
     فهرستِ اعضا می‌ماند و کسی نمی‌فهمد چرا آن یکی بخش را نمی‌بیند. */
  const members = org ? [] : cleanSlugs(body.members, knownSlugs, 50);

  /* مدیر باید خودش عضو باشد؛ مدیری که بخش را نمی‌بیند مدیرِ چیزی نیست
     و فقط یک اسمِ گمراه‌کننده در تنظیمات می‌ماند. */
  /* سه پرسشی که به هم کاری ندارند، با هم می‌روند. */
  const [orgRow, orgMem, cur] = await Promise.all([
    org ? orgById(env, org) : null,
    org ? membersOf(env, org) : [],
    one(env, 'SELECT id, type, cols FROM shared_boxes WHERE id=?', id)
  ]);
  if (org && !orgRow) return { error: 'این گروه پیدا نشد.' };

  const eff = org ? orgMem : members;
  const mgrs = cleanSlugs(body.mgrs, eff, 10);

  /* نوعِ «کارهای تیمی» بدونِ قفل بی‌معنی است: کلِ حرفش این است که کارِ
     هر کس دستِ خودش باشد. پس کلید برایش همیشه روشن. */
  const rowlock = type === 'team' ? 1 : (body.rowlock ? 1 : 0);

  /* قاعدهٔ دسترسیِ هر ستون. فقط کلیدهایی که این نوع واقعاً دارد و فقط
     قاعده‌هایی که می‌شناسیم — وگرنه یک کلیدِ غلط در تنظیمات می‌ماند و
     کسی نمی‌فهمد چرا آن ستون رفتارِ عجیبی دارد.
     ستونِ نمایشی (بی‌کلید، مثل «تاریخ ثبت») قاعده نمی‌گیرد. */
  /* ستون‌های جدولِ دلخواه را همین‌جا می‌سازیم، چون هم قاعده‌ها روی
     همین‌ها بسته می‌شوند و هم خودشان باید ذخیره شوند. */
  const tDef = typeById(type) || { cols: [] };
  let cols = '';
  let tCols = tDef.cols;
  if (tDef.custom) {
    const parsed = Array.isArray(body.cols)
      ? cleanCustomCols(body.cols)
      : parseCustomCols(body.cols);
    if (!parsed.length) return { error: 'دست‌کم یک ستون بنویسید — با کاما یا خطِ تازه جدایشان کنید.' };
    const keyed = keyCustomCols(parsed, cur ? readCustom(cur.cols) : []);
    cols = JSON.stringify(keyed);
    tCols = [...keyed, ...CUSTOM_SPINE];
  }
  const perms = {};
  const pin = (body.perms && typeof body.perms === 'object') ? body.perms : {};
  /* ستون‌هایی که ادمین برداشته. فقط کلیدهایی که این نوع واقعاً دارد، و
     ستونِ نمایشی (بی‌کلید) اصلاً برداشتنی نیست. */
  const offIn = Array.isArray(body.off) ? body.off.map(String) : [];
  const off = tCols
    .filter(c => c.k && (offIn.includes(c.k) || offIn.includes('@' + c.t)))
    .map(c => c.k);
  if (off.length) perms.__off = off;
  for (const c of tCols) {
    if (!c.k || c.edit === 'never') continue;
    /* پنل ستون‌های دلخواه را با «@نام» می‌فرستد، چون کلیدِ واقعی را
       همین‌جا می‌سازیم و آن‌طرف هنوز نمی‌داندش. */
    const r = String(pin[c.k] || pin['@' + c.t] || '');
    if (RULE_IDS.includes(r) && r !== (c.edit || '')) perms[c.k] = r;
  }

  /* عوض کردنِ نوعِ یک جدولِ پر یعنی ستون‌هایش دیگر نمی‌خوانند و داده
     بی‌صدا ناپدید می‌شود. جلویش گرفته می‌شود. */
  if (cur && cur.type !== type) {
    const n = await one(env, 'SELECT COUNT(*) AS n FROM shared_rows WHERE box=? AND dead=0', id);
    if (n && n.n > 0)
      return { error: 'این جدول داده دارد، پس نوعش عوض نمی‌شود. یک بخشِ تازه بسازید.' };
  }

  await run(env,
    `INSERT INTO shared_boxes(id,title,type,members,created,mgrs,rowlock,org,perms,cols)
     VALUES(?,?,?,?,?,?,?,?,?,?)
     ON CONFLICT(id) DO UPDATE SET title=excluded.title, type=excluded.type,
                                   members=excluded.members, mgrs=excluded.mgrs,
                                   rowlock=excluded.rowlock, org=excluded.org,
                                   perms=excluded.perms, cols=excluded.cols`,
    id, title, type, JSON.stringify(members), Date.now(), JSON.stringify(mgrs), rowlock, org,
    JSON.stringify(perms), cols);
  return { ok: true, id, created: !cur };
}

export async function dropBox(env, id) {
  await ensureShared(env);
  const bid = String(id || '');
  await run(env, 'DELETE FROM shared_rows WHERE box=?', bid);
  await run(env, 'DELETE FROM shared_boxes WHERE id=?', bid);
  return { ok: true };
}

/* چند بخشِ مشترک به هر گروه وصل است — برای درختِ سازمان در پنل.
   قبلاً برای همین عدد، همهٔ بخش‌ها خوانده و شکل داده می‌شدند و درختِ
   سازمان بارِ دوم از دیتابیس درمی‌آمد. */
export async function orgBoxCounts(env) {
  await ensureShared(env);
  try {
    const rows = await all(env,
      "SELECT org, COUNT(*) AS n FROM shared_boxes WHERE org <> '' GROUP BY org");
    const out = {};
    for (const r of rows) out[r.org] = r.n;
    return out;
  } catch (e) { return {}; }
}

/* شمارِ ردیف‌های زندهٔ هر بخش — برای نشان دادن در پنل */
export async function boxCounts(env) {
  await ensureShared(env);
  try {
    const rows = await all(env,
      'SELECT box, COUNT(*) AS n FROM shared_rows WHERE dead=0 GROUP BY box');
    const out = {};
    for (const r of rows) out[r.box] = r.n;
    return out;
  } catch (e) { return {}; }
}
```


<a id="srcslnewsjs"></a>
## `src/slnews.js`

```js
import { page, esc, fa, crumbs } from './pageshell.js';
import { jobList } from './jobpage.js';
/* ==================== مقاله‌های دامنهٔ پنل ====================
   مقاله‌های فروشگاه در جدولِ articles هستند و از پنلِ فروشگاه اداره
   می‌شوند. حالا که دو سایت کاملاً جدا شده‌اند، sltech.ir نمی‌تواند از
   آن‌ها استفاده کند — و خودش هیچ محتوایی جز بیست‌ودو صفحهٔ شغلی
   نداشت. این فایل همان را برایش می‌سازد.

   متن ساده نوشته می‌شود، نه HTML: هر خطِ خالی یک پاراگراف، خطی که با
   «## » شروع شود یک تیتر، و «- » فهرست. دلیلش امنیت است — متنی که از
   پنل می‌آید نباید بتواند تگ یا اسکریپت داخلِ صفحه بگذارد — و دلیلِ
   دومش این است که نوشتن نباید HTML بلد بودن بخواهد. */

export const SL_SLUG = /^[a-z0-9][a-z0-9-]{1,47}$/;

/* تاریخ شمسی بی‌کتابخانه: Intl خودش بلد است */
export function faDate(ms) {
  try {
    return new Intl.DateTimeFormat('fa-IR', { year: 'numeric', month: 'long', day: 'numeric' })
      .format(new Date(ms));
  } catch (e) { return ''; }
}

/* متنِ ساده → HTML. هیچ تگی از ورودی رد نمی‌شود. */
export function render(body) {
  const out = [];
  let list = null, para = null;

  /* خطِ خالی پاراگراف را تمام می‌کند، نه هر خط. پیش از این هر خطِ
     غیرخالی یک پاراگرافِ جدا می‌شد — یعنی نویسنده‌ای که متنش را برای
     خوانایی در ویرایشگر می‌شکست، روی سایت یک متنِ پاره‌پاره می‌دید.
     حالا خطوطِ پشتِ هم یک پاراگراف‌اند، همان‌طور که انتظار می‌رود. */
  const endPara = () => { if (para) { out.push('<p>' + para.join(' ') + '</p>'); para = null; } };
  const endList = () => { if (list) { out.push('<ul>' + list.join('') + '</ul>'); list = null; } };

  for (const raw of String(body || '').split('\n')) {
    const line = raw.trim();
    if (!line) { endPara(); endList(); continue; }
    if (line.startsWith('## ')) {
      endPara(); endList();
      out.push('<h2>' + esc(line.slice(3)) + '</h2>');
    } else if (line.startsWith('- ')) {
      endPara();
      (list = list || []).push('<li>' + esc(line.slice(2)) + '</li>');
    } else {
      endList();
      (para = para || []).push(esc(line));
    }
  }
  endPara(); endList();
  return out.join('\n');
}

/* ظاهرِ خاصِ همین دو صفحه. بقیه از پوستهٔ مشترک می‌آید.

   فهرست و خودِ مقاله دو نیازِ متفاوت دارند و نباید یک پهنا داشته
   باشند: متنِ مقاله هرچه باریک‌تر، خواناتر (حدودِ ۷۰ نویسه در خط)،
   ولی فهرست اگر باریک بماند روی نمایشگرِ بزرگ یک نوارِ لاغر وسطِ
   صفحه می‌شود با دو طرفِ خالی. پس فهرست دو ستونه می‌شود و مقاله
   باریک می‌ماند. */
const CSS = `
/* ---- سربرگِ هر دو صفحه ---- */
.hero{background:var(--paper-2); border-bottom:1px solid var(--line-soft);
  margin-bottom:34px; padding:40px 0 34px}
.hero .wrap{padding-top:0}
.hero h1{margin:0 0 10px}
.hero .lead{margin:0; max-width:620px}

/* ---- فهرست ---- */
.grid{display:grid; gap:14px; grid-template-columns:1fr}
@media (min-width:820px){ .grid{grid-template-columns:1fr 1fr}
  .grid .card.big{grid-column:1 / -1} }

.card{display:flex; flex-direction:column; background:var(--white);
  border:1px solid var(--line); border-radius:var(--r); padding:20px 22px;
  text-decoration:none; color:inherit; box-shadow:var(--sh-1);
  transition:border-color .15s, box-shadow .15s, transform .15s}
.card:hover{border-color:var(--brand); box-shadow:var(--sh-2); transform:translateY(-2px)}
.card b{font-size:17px; font-weight:700; line-height:1.9; margin-bottom:8px}
.card.big b{font-size:21px}
.card span.ex{font-size:14px; color:var(--ink-soft); line-height:2; flex:1}
.card .meta{display:flex; align-items:center; gap:10px; margin-top:14px;
  padding-top:13px; border-top:1px solid var(--line-soft);
  font-size:12px; color:var(--ink-faint)}
.card .meta .go{margin-inline-start:auto; color:var(--brand); font-weight:600}
.card:hover .meta .go{text-decoration:underline}
.kick{display:inline-block; background:var(--brand-soft); color:var(--brand-ink);
  border-radius:999px; padding:3px 11px; font-size:11px; font-weight:600;
  margin-bottom:11px; align-self:flex-start}

.empty{background:var(--white); border:1px dashed var(--line); border-radius:var(--r);
  padding:48px 24px; text-align:center; color:var(--ink-faint); font-size:14px}

/* ---- خودِ مقاله ---- */
.when{font-size:12.5px; color:var(--ink-faint)}
/* ستونِ متن عرضِ خودش را از قابِ صفحه می‌گیرد، نه کمتر: اگر باریک‌تر
   از قاب باشد، در راست‌چین به لبهٔ راست می‌چسبد و سمتِ چپ خالی
   می‌ماند — همان چیزی که «نوشته فقط یک طرفِ صفحه» به نظر می‌رسد.
   پس خودِ قاب برای صفحهٔ مقاله باریک است (۷۶۰) و متن تمامش را
   می‌گیرد، یعنی حاشیه‌ها قرینه‌اند. */
article p{font-size:15.5px; line-height:2.3}
article h2{font-size:20px; margin:38px 0 13px}
article ul{margin:0 0 18px; padding-inline-start:20px; color:var(--ink-soft); font-size:15px}
article li{margin-bottom:9px}
article li::marker{color:var(--brand)}
.cta{display:flex; gap:10px; flex-wrap:wrap; margin:40px 0 0;
  padding-top:28px; border-top:1px solid var(--line-soft)}
.more{margin-top:46px}
.more h2{font-size:17px; margin:0 0 14px}
.jobs{margin-top:44px; padding-top:28px; border-top:1px solid var(--line-soft)}
.jobs h2{font-size:17px; margin:0 0 14px}
.jobs .chips{display:flex; flex-wrap:wrap; gap:8px}
.jobs .chips a{display:inline-flex; align-items:center; gap:6px;
  padding:8px 14px; border-radius:999px; font-size:13.5px; text-decoration:none;
  color:var(--ink-soft); background:var(--white);
  border:1px solid var(--line); transition:border-color .15s, color .15s}
.jobs .chips a:hover{border-color:var(--brand); color:var(--brand)}
.jobs .chips .more-j{border-style:dashed; color:var(--brand)}
`;

/* زمانِ تقریبیِ خواندن. عددِ دقیقی نیست و نباید باشد — فقط به خواننده
   می‌گوید چند دقیقه وقت می‌خواهد. حدودِ ۹۰۰ نویسهٔ فارسی در دقیقه. */
const mins = size => Math.max(1, Math.round((Number(size) || 0) / 900));

/* راهی از نوشته به کار. مقاله‌ها عمومی‌اند («چک‌لیست ماهانه چیست»)
   و صفحه‌های شغلی جایی‌اند که خواننده واقعاً چیزی به دست می‌آورد —
   ولی تا امروز هیچ پیوندی بینشان نبود، نه یکی. هشت‌تا نشان داده
   می‌شود و بقیه پشتِ یک لینک: بیست‌ودو لینک تهِ هر مقاله، خودش یک
   جور شلوغی است. */
const jobRow = () => {
  const all = jobList();
  const some = all.slice(0, 8);
  return `<div class="jobs">
    <h2>چک‌لیستِ آمادهٔ شغلِ خودتان</h2>
    <div class="chips">${some.map(j =>
      `<a href="/kar/${esc(j.id)}/">${j.icon} ${esc(j.label)}</a>`).join('')}` +
    (all.length > some.length
      ? `<a class="more-j" href="/#jobs">همهٔ ${fa(all.length)} شغل ←</a>` : '') +
    `</div></div>`;
};

const card = (r, big) =>
  `<a class="card${big ? ' big' : ''}" href="/maghale/${esc(r.slug)}/">` +
  (big ? '<span class="kick">تازه‌ترین</span>' : '') +
  `<b>${esc(r.title)}</b>` +
  (r.excerpt ? `<span class="ex">${esc(r.excerpt)}</span>` : '') +
  `<span class="meta">${esc(faDate(r.created))}` +
  /* «·» بینِ ارقامِ فارسی شبیهِ صفر دیده می‌شود؛ خطِ تیره ابهام ندارد */
  (r.size ? ` — ${fa(mins(r.size))} دقیقه خواندن` : '') +
  `<span class="go">خواندن ←</span></span></a>`;

export function listPage(rows, base) {
  const body = rows.length
    /* کارتِ بزرگ وقتی معنا دارد که پشتش چیزی باشد. با دو نوشته،
       ردیفِ دوم نصفه می‌ماند و صفحه خلوت‌تر به نظر می‌رسد تا هست. */
    ? `<div class="grid">${rows.map((r, n) => card(r, n === 0 && rows.length > 2)).join('\n')}</div>`
    : '<div class="empty">هنوز مقاله‌ای نوشته نشده.</div>';
  /* فهرست تا امروز هیچ دادهٔ ساختاریافته‌ای نداشت: گوگل می‌دید چند
     لینک کنار هم است ولی نمی‌دانست این یک وبلاگ است و این‌ها نوشته‌های
     آن. «Blog» می‌گوید این‌جا چیست و «ItemList» ترتیبِ نوشته‌ها را —
     همان ترتیبی که در صفحه هم هست، نه ترتیبی دیگر. */
  const ld = [{
    '@context': 'https://schema.org', '@type': 'Blog',
    '@id': base + '/maghale/#blog',
    name: 'مقاله‌های کارتابل ماهانه SLTech',
    description: 'نوشته‌هایی دربارهٔ برنامهٔ ماهانه، چک‌لیستِ کار و نظم دادن به کارهای تکرارشونده.',
    url: base + '/maghale/', inLanguage: 'fa-IR',
    publisher: { '@type': 'Organization', name: 'SLTech', url: base + '/' }
  }];
  if (rows.length) ld.push({
    '@context': 'https://schema.org', '@type': 'ItemList',
    itemListOrder: 'https://schema.org/ItemListOrderDescending',
    numberOfItems: rows.length,
    itemListElement: rows.map((r, i) => ({
      '@type': 'ListItem', position: i + 1, url: `${base}/maghale/${r.slug}/`, name: r.title
    }))
  });
  ld.push(crumbs(base, [{ name: 'خانه', path: '/' }, { name: 'مقاله‌ها', path: '/maghale/' }]));

  return page({
    title: 'مقاله‌ها — کارتابل ماهانه SLTech',
    desc: 'نوشته‌هایی دربارهٔ برنامهٔ ماهانه، چک‌لیستِ کار و نظم دادن به کارهای تکرارشونده.',
    url: base + '/maghale/',
    css: CSS, ld,
    /* فهرست یک صفحه است، نه یک نوشته — og:type هم باید همین را بگوید */
    ogType: 'website',
    width: '1040px',
    extraTop: '<a class="btn hide-s" href="/#jobs">شغل‌ها</a>',
    hero: `<h1>مقاله‌ها</h1>
      <p class="lead">دربارهٔ برنامهٔ ماهانه، چک‌لیستِ کار، و اینکه چطور کارهای
      تکرارشونده را یک بار بنویسیم و هر ماه از نو به یادشان نیاوریم.</p>`,
    body
  });
}

export function articlePage(row, base, others = []) {
  const url = `${base}/maghale/${row.slug}/`;
  const desc = String(row.excerpt || '').slice(0, 180) ||
    String(row.body || '').replace(/\s+/g, ' ').slice(0, 180);
  const ld = {
    '@context': 'https://schema.org', '@type': 'Article',
    headline: row.title, description: desc, url, inLanguage: 'fa-IR',
    datePublished: new Date(row.created).toISOString(),
    dateModified: new Date(row.updated || row.created).toISOString(),
    publisher: { '@type': 'Organization', name: 'SLTech' }
  };
  /* نوشتهٔ تمام‌شده نباید به دیوار برسد: چند مقالهٔ دیگر زیرش می‌آید
     تا خواننده‌ای که تا آخر آمده، راهِ بعدی‌اش را ببیند. */
  const more = others.length
    ? `<div class="more"><h2>خواندنِ بعدی</h2>
        <div class="grid">${others.map(o => card(o)).join('\n')}</div></div>`
    : '';
  return page({
    title: row.title + ' — کارتابل ماهانه SLTech',
    desc, url, css: CSS, width: '760px',
    ld: [ld, crumbs(base, [{ name: 'خانه', path: '/' }, { name: 'مقاله‌ها', path: '/maghale/' },
                           { name: row.title, path: `/maghale/${row.slug}/` }])],
    extraTop: '<a class="btn hide-s" href="/maghale/">مقاله‌ها</a>',
    hero: `<h1>${esc(row.title)}</h1>
      <p class="when">${esc(faDate(row.created))}` +
      (row.size ? ` — ${fa(mins(row.size))} دقیقه خواندن` : '') + `</p>`,
    body: `<article>${render(row.body)}</article>
      <div class="cta">
        <a class="btn btn-main" href="/login">کارتابلِ خودم را بسازم</a>
        <a class="btn" href="/maghale/">همهٔ مقاله‌ها</a>
      </div>
      ${jobRow()}
      ${more}`
  });
}
```


<a id="srcsltech-botjs"></a>
## `src/sltech-bot.js`

```js
/* ربات‌های SLTech — پیام‌های پشتیبانی روی تلگرام و بله
   =================================================================
   همان کاری که فروشگاه می‌کند، این‌بار برای کارتابل: هر کسی که به
   ربات پیام بدهد، پیامش برای مدیر می‌رود — به هر دو ربات — و جوابِ
   مدیر به همان آدم برمی‌گردد.

   جواب دادن دو راه دارد و هر دو کار می‌کنند:
   • روی خودِ پیام «ریپلای» کن.
   • یا بنویس: /reply <شناسهٔ گفتگو> متنِ جواب

   ریپلای راحت‌تر است ولی همیشه در دسترس نیست (بعضی کلاینت‌های بله
   شمارهٔ پیام را برنمی‌گردانند)، پس آن دستور هم هست.

   ردیف‌های این‌جا با «sltg» و «slbale» علامت می‌خورند تا با گفتگوهای
   فروشگاه — که در همان جدول‌ها می‌نشینند — قاطی نشوند. */

import { json, bad, getSetting, setSetting, all, one, run, BOT_API } from './kartabl.js';

/* نامِ سکّویی که در جدول‌ها می‌نشیند، جدا از فروشگاه */
export const SL_PF = { telegram: 'sltg', bale: 'slbale' };

/* ---------- نشانیِ پشتیبانی ----------
   یک شناسه، هر دو پیام‌رسان. این‌جا پیش‌فرض است نه قفل: هر چه در پنل
   ← «تنظیمات سایت» نوشته شود جایش را می‌گیرد. بودنِ پیش‌فرض یعنی
   سایت از همان اول راهِ تماس دارد، حتی اگر کسی هنوز سراغِ آن صفحه
   نرفته باشد — و تا امروز نرفته بود، پس بخشِ «راه‌های تماس» خالی
   می‌ماند و روی فاکتور هم نمی‌گفت فیش را کجا بفرستند. */
export const SL_SUPPORT = 'sltechinfo';
export const slContact = st => ({
  telegram: (st && st.telegram) || SL_SUPPORT,
  bale: (st && st.bale) || SL_SUPPORT
});
const KIND_OF = { sltg: 'telegram', slbale: 'bale' };
const LABEL = { telegram: 'تلگرام', bale: 'بله' };

const esc = t => String(t == null ? '' : t)
  .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');

/* «—» یا «-» یا «...» راهِ تماس نیست. اگر در آنچه کاربر نوشته هیچ حرف و
   رقمی نباشد، چیزی برای تماس گرفتن وجود ندارد و نباید وانمود کنیم هست —
   وگرنه پیام می‌گوید «از همین راه جواب بده» و یک خط تیره نشان می‌دهد. */
const hasContact = t => /[\p{L}\p{N}]/u.test(String(t || ''));

const plain = t => String(t || '')
  .replace(/<br\s*\/?>/gi, '\n').replace(/<\/?[a-z][^>]*>/gi, '')
  .replace(/&nbsp;/g, ' ').replace(/&lt;/g, '<')
  .replace(/&gt;/g, '>').replace(/&amp;/g, '&');

async function site(env) { return (await getSetting(env, 'sltechSite', {})) || {}; }

/* توکن و گفتگوی مدیر برای یک سکّو */
async function botOf(env, kind) {
  const st = await site(env);
  return kind === 'bale'
    ? { token: st.baleToken || '', admin: String(st.baleChat || '') }
    : { token: st.tgToken || '', admin: String(st.tgChat || '') };
}

/* نشانهٔ کدهای ورودِ SLTech. رباتِ فروشگاه و رباتِ این‌جا هر دو از
   جدولِ bot_logins استفاده می‌کنند؛ بدونِ این پیشوند، رباتِ فروشگاه
   کدِ این‌جا را هم قبول می‌کرد و شمارهٔ کاربر جای اشتباه می‌نشست. */
export const SL_NONCE = 'sl';

/* شمارهٔ ایرانی، همان‌طور که فروشگاه هم می‌شناسد. */
export function slPhone(raw) {
  let d = String(raw || '').replace(/\D/g, '');
  if (d.startsWith('0098')) d = d.slice(4);
  else if (d.startsWith('98')) d = d.slice(2);
  if (d.startsWith('9') && d.length === 10) d = '0' + d;
  return /^09\d{9}$/.test(d) ? d : null;
}

/* نامِ کاربریِ ربات — برای ساختنِ لینکِ «t.me/…?start=کد».
   یک بار از getMe گرفته می‌شود و کنارِ توکن می‌ماند، وگرنه هر بار که
   کسی دکمهٔ اتصال را بزند یک درخواستِ اضافه به تلگرام می‌رفت. */
export async function slBotUser(env, kind) {
  const st = await site(env);
  const key = kind === 'bale' ? 'baleBotUser' : 'tgBotUser';
  if (st[key]) return st[key];
  const { token } = await botOf(env, kind);
  if (!token) return '';
  try {
    const r = await fetch(`${BOT_API[kind](token)}/getMe`);
    const d = await r.json();
    const u = d && d.ok && d.result && d.result.username;
    if (!u) return '';
    st[key] = u;
    await setSetting(env, 'sltechSite', st);
    return u;
  } catch (e) { return ''; }
}

/* کدام پیام‌رسان‌ها آمادهٔ اتصال‌اند: توکن دارند و نامِ کاربری‌شان
   شناخته شده. */
export async function slLoginOptions(env) {
  const out = {};
  for (const kind of ['telegram', 'bale']) {
    const u = await slBotUser(env, kind);
    if (u) out[kind] = u;
  }
  return out;
}

/* method را هم می‌گیرد چون فیشِ پرداخت عکس است نه متن، و sendMessage
   عکس را نمی‌پذیرد — پیش از این بی‌صدا رد می‌شد. */
export async function slSend(env, kind, payload, method = 'sendMessage') {
  const { token } = await botOf(env, kind);
  if (!token) return { ok: false, skipped: true };
  const body = Object.assign({}, payload);
  if (kind === 'bale') {
    if (body.text != null) body.text = plain(body.text);
    if (body.caption != null) body.caption = plain(body.caption);
    delete body.parse_mode;
  }
  try {
    const r = await fetch(`${BOT_API[kind](token)}/${method}`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body)
    });
    return await r.json().catch(() => ({ ok: false }));
  } catch (e) { return { ok: false, error: e.message }; }
}

/* ---------- پیام به مدیر ----------
   به هر دو ربات می‌رود، و شمارهٔ هر پیام نگه داشته می‌شود تا ریپلایِ
   مدیر بداند جواب برای کیست. */
export async function toAdmin(env, from, text, note = '') {
  await run(env, 'INSERT INTO support_msgs(created,platform,chat_id,name,phone,dir,text) VALUES(?,?,?,?,?,?,?)',
    Date.now(), from.pf, String(from.chat), from.name || '', from.phone || '', 'in', text);

  const head = `💬 <b>پیام تازه — SLTech</b>${note ? ' · ' + esc(note) : ''}\n` +
    `از: ${esc(from.name || 'ناشناس')}` +
    `${hasContact(from.phone) ? ` — <code>${esc(from.phone)}</code>` : ''}` +
    ` (${LABEL[KIND_OF[from.pf]] || 'وب'})\n` +
    `گفتگو: <code>${esc(String(from.chat))}</code>\n\n`;
  /* پیامِ فرمِ سایت را نباید با «ریپلای کن» تمام کرد؛ ریپلای برایش
     کار نمی‌کند و آدم را سرِ کار می‌گذارد. */
  const foot = from.pf === 'slweb'
    ? `\n\n📄 این از فرمِ سایت آمده و گفتگوی تلگرامی ندارد.\n` +
      `جواب را از همان راهِ تماسِ بالا بفرست — ریپلای این‌جا به جایی نمی‌رسد.`
    : `\n\n↩️ روی همین پیام ریپلای کن تا جوابت برایش برود.\n` +
      `یا بنویس: <code>/reply ${esc(String(from.chat))} متن جواب</code>`;

  let sent = 0;
  for (const kind of ['telegram', 'bale']) {
    const { token, admin } = await botOf(env, kind);
    if (!token || !admin) continue;
    const r = await slSend(env, kind, { chat_id: admin, parse_mode: 'HTML',
      text: head + esc(text) + foot });
    if (r && r.ok) sent++;
    const mid = r && r.result && r.result.message_id;
    if (mid) await run(env,
      `INSERT INTO support_relay(platform,admin_chat,message_id,cust_platform,cust_chat,created)
       VALUES(?,?,?,?,?,?) ON CONFLICT(platform,admin_chat,message_id) DO NOTHING`,
      SL_PF[kind], String(admin), String(mid), from.pf, String(from.chat), Date.now());
  }
  return sent;
}

/* کسی که فرمِ سایت را پر کرده گفتگویی ندارد؛ راهِ تماسش همان چیزی
   است که خودش نوشته و کنارِ پیام ذخیره شده. */
async function webContact(env, chat) {
  try {
    const r = await one(env,
      `SELECT name, phone FROM support_msgs
        WHERE platform='slweb' AND chat_id=? AND dir='in'
        ORDER BY created DESC LIMIT 1`, String(chat));
    return r ? { name: r.name || '',
                 contact: hasContact(r.phone) ? r.phone : '' } : null;
  } catch (e) { return null; }
}

/* ---------- جوابِ مدیر به کاربر ---------- */
export async function toUser(env, pf, chat, text) {
  const kind = KIND_OF[pf];
  if (!kind) return false;   /* از وب آمده و گفتگویی ندارد */
  await run(env, 'INSERT INTO support_msgs(created,platform,chat_id,dir,text) VALUES(?,?,?,?,?)',
    Date.now(), pf, String(chat), 'out', text);
  const r = await slSend(env, kind, { chat_id: chat, parse_mode: 'HTML',
    text: `💬 <b>پشتیبانی SLTech:</b>\n\n${esc(text)}` });
  return !!(r && r.ok);
}

/* ---------- وب‌هوک ---------- */
/* «onPair» از بیرون تزریق می‌شود، نه با import: اگر این فایل
   digest-link را وارد می‌کرد، حلقهٔ digest-link → sltech-bot →
   digest-link بسته می‌شد. همان کاری که مسیرِ کارتابل هم با helpers
   می‌کند. */
export async function handleSlUpdate(env, kind, update, onPair = null, onButton = null) {
  /* --- کلیکِ دکمهٔ زیرِ پیام ---
     پیشِ همهٔ گاردها می‌آید، چون این «پیام» اصلاً message ندارد.
     جوابِ answerCallbackQuery هم لازم است، وگرنه دکمه در تلگرام
     تا چند ثانیه چرخانِ انتظار نشان می‌دهد. */
  const cbq = update && update.callback_query;
  if (cbq) {
    if (!onButton) return;
    const cchat = String(cbq.message && cbq.message.chat && cbq.message.chat.id || '');
    const data = String(cbq.data || '');
    if (!cchat || !data) return;
    const out = await onButton(env, data, kind, cchat);
    await slSend(env, kind, { callback_query_id: cbq.id,
      text: (out && out.toast) || '', show_alert: false }, 'answerCallbackQuery');
    if (out && out.text)
      await slSend(env, kind, Object.assign({ chat_id: cchat, text: out.text },
        out.markup ? { reply_markup: out.markup } : {}));
    return;
  }

  const msg = update && (update.message || update.edited_message);
  if (!msg) return;
  const chat = String(msg.chat && msg.chat.id || '');
  if (!chat) return;
  const text = String(msg.text || '').trim();

  /* --- شماره‌ای که کاربر با دکمهٔ «ارسال شمارهٔ من» می‌فرستد ---
     پیشِ گاردِ متن می‌آید، چون این پیام اصلاً متن ندارد. */
  if (msg.contact && msg.contact.phone_number) {
    await slTakeContact(env, kind, chat, msg);
    return;
  }

  /* --- فیشِ پرداخت --- */
  if (msg.photo || msg.document) {
    await slTakeReceipt(env, kind, chat, msg);
    return;
  }
  if (!text) return;

  /* --- کدِ اتصالِ خبرهای کارتابل: «/start kd…» ---
     پیش از کدِ ورود بررسی می‌شود چون پیشوندشان فرق دارد و هر کدام
     فقط مالِ خودش را قبول می‌کند. */
  if (onPair) {
    const dcode = text.startsWith('/start ') ? text.slice(7).trim()
                : (/^kd[a-z0-9]{8,24}$/i.test(text) ? text : '');
    if (dcode) {
      const say = await onPair(env, dcode, kind, chat);
      if (say) { await slSend(env, kind, { chat_id: chat, text: say }); return; }
    }
  }

  /* --- کدِ اتصال از سایت: «/start sl…» یا خودِ کد --- */
  const code = text.startsWith('/start ') ? text.slice(7).trim()
             : (new RegExp('^' + SL_NONCE + '[a-z0-9]{8,24}$', 'i').test(text) ? text : '');
  if (code && code.toLowerCase().startsWith(SL_NONCE)) {
    const row = await one(env, 'SELECT * FROM bot_logins WHERE nonce=?', code);
    if (row && Date.now() - row.created <= 10 * 60000) {
      await run(env, 'UPDATE bot_logins SET platform=?, chat_id=? WHERE nonce=?',
        SL_PF[kind], chat, code);
      await slSend(env, kind, { chat_id: chat,
        text: 'برای ثبتِ سفارش، دکمهٔ پایین را بزن تا شماره‌ات تأیید شود.',
        reply_markup: {
          keyboard: [[{ text: '📱 ارسال شمارهٔ من', request_contact: true }]],
          resize_keyboard: true, one_time_keyboard: true
        } });
      return;
    }
    await slSend(env, kind, { chat_id: chat,
      text: 'این کد منقضی شده. دوباره از سایت روی دکمهٔ اتصال بزن.' });
    return;
  }

  const pf = SL_PF[kind];
  const { admin } = await botOf(env, kind);
  const isAdmin = admin && chat === admin;

  /* --- مدیر جواب می‌دهد --- */
  if (isAdmin) {
    /* ۱) ریپلای روی همان پیامی که برایش آمده بود */
    const rep = msg.reply_to_message && msg.reply_to_message.message_id;
    if (rep) {
      const row = await one(env,
        'SELECT * FROM support_relay WHERE platform=? AND admin_chat=? AND message_id=?',
        pf, chat, String(rep));
      if (row) {
        /* پیامِ فرمِ سایت اصلاً گفتگو ندارد که جواب به آن برود. قبلاً
           همان «شاید آن گفتگو بسته شده» را می‌گفت، که گمراه‌کننده بود:
           آدم دنبالِ خرابی می‌گشت، در حالی که چیزی خراب نبود. حالا
           صریح می‌گوید چرا، و راهِ تماسِ خودِ طرف را هم می‌دهد. */
        if (row.cust_platform === 'slweb') {
          const w = await webContact(env, row.cust_chat);
          await slSend(env, kind, { chat_id: chat, parse_mode: 'HTML',
            text: '📄 <b>این پیام از فرمِ سایت آمده، نه از گفتگوی تلگرام.</b>\n\n' +
                  'پس جوابی که این‌جا بنویسی جایی نمی‌رود — چون فرستنده‌اش ' +
                  'اصلاً گفتگویی با این ربات ندارد.\n\n' +
                  (w && w.contact
                    ? 'از همین راهی که خودش گذاشته جواب بده:\n' +
                      (w.name ? esc(w.name) + ' — ' : '') + '<code>' + esc(w.contact) + '</code>'
                    : 'راهِ تماسی هم همراهش نبود؛ در پنل، بخشِ «پیام‌ها» را ببین.') });
          return;
        }
        const okSent = await toUser(env, row.cust_platform, row.cust_chat, text);
        await slSend(env, kind, { chat_id: chat,
          text: okSent ? '✅ جوابت رفت.'
                       : '⚠️ نرسید. شاید طرف ربات را بلاک کرده یا گفتگو را پاک کرده.' });
        return;
      }
      /* ریپلای روی پیامی که گفتگوی ثبت‌شده‌ای ندارد — معمولاً وقتی مدیر
         روی پیامِ خودِ ربات جواب می‌دهد، نه روی پیامِ کاربر. تا حالا
         ربات ساکت می‌ماند و آدم فکر می‌کرد خراب شده. سکوت بدترین جواب
         است: نه می‌گوید رسید، نه می‌گوید نرسید.
         اگر متن خودش دستورِ /reply باشد کاری نمی‌کنیم و می‌گذاریم
         همان دستور کارش را بکند. */
      if (!/^\/reply\s/.test(text)) {
        await slSend(env, kind, { chat_id: chat, parse_mode: 'HTML',
          text: '↩️ <b>این پیام گفتگوی ثبت‌شده‌ای ندارد.</b>\n\n' +
                'معمولاً یعنی روی پیامِ خودِ ربات ریپلای کرده‌ای، نه روی پیامِ کاربر.\n\n' +
                'روی همان پیامی ریپلای کن که با «💬 پیام تازه — SLTech» شروع می‌شود، ' +
                'یا بنویس:\n<code>/reply شناسهٔ‌گفتگو متن</code>' });
        return;
      }
    }
    /* ۲) یا دستورِ صریح، وقتی ریپلای در دسترس نیست */
    const mm = text.match(/^\/reply\s+(\S+)\s+([\s\S]+)$/);
    if (mm) {
      const row = await one(env,
        'SELECT * FROM support_relay WHERE cust_chat=? ORDER BY created DESC LIMIT 1', mm[1]);
      const custPf = row ? row.cust_platform : pf;
      if (custPf === 'slweb') {
        const w = await webContact(env, mm[1]);
        await slSend(env, kind, { chat_id: chat, parse_mode: 'HTML',
          text: '📄 <b>آن پیام از فرمِ سایت آمده و گفتگوی تلگرامی ندارد.</b>\n\n' +
                (w && w.contact ? 'راهِ تماسش: <code>' + esc(w.contact) + '</code>'
                                : 'راهِ تماسی همراهش نبود؛ در پنل ببین.') });
        return;
      }
      const okSent = await toUser(env, custPf, mm[1], mm[2]);
      await slSend(env, kind, { chat_id: chat,
        text: okSent ? '✅ جوابت رفت.' : '⚠️ نرسید. شناسهٔ گفتگو را درست نوشتی؟' });
      return;
    }
    if (text.startsWith('/')) {
      await slSend(env, kind, { chat_id: chat, parse_mode: 'HTML',
        text: 'این‌جا گفتگوی مدیرِ SLTech است.\n\n' +
              'برای جواب دادن روی پیام ریپلای کن، یا بنویس:\n' +
              '<code>/reply شناسهٔ‌گفتگو متن</code>' });
      return;
    }
    return;   /* حرفِ مدیر با خودش، نه پیامی برای کسی */
  }

  /* --- کاربرِ عادی --- */
  if (text === '/start') {
    await slSend(env, kind, { chat_id: chat, parse_mode: 'HTML',
      text: '👋 <b>سلام! این‌جا پشتیبانیِ کارتابل SLTech است.</b>\n\n' +
            'هر سؤالی دربارهٔ کارتابل داری همین‌جا بنویس — می‌رسد دستمان و جواب می‌دهیم.\n\n' +
            'اگر کارتابل می‌خواهی، بنویس چه کاری می‌کنی و چند نفرید.' });
    return;
  }

  const who = {
    pf, chat,
    name: [msg.from && msg.from.first_name, msg.from && msg.from.last_name]
      .filter(Boolean).join(' ') || (msg.from && msg.from.username) || '',
    phone: ''
  };
  const sent = await toAdmin(env, who, text);
  await slSend(env, kind, { chat_id: chat,
    text: sent ? '✅ پیامت رسید. به‌زودی جواب می‌دهیم.'
               : '⚠️ فعلاً نتوانستیم پیامت را برسانیم. کمی بعد دوباره بفرست.' });
}

/* ---------- فیشِ پرداخت ----------
   عکسی که خریدار می‌فرستد به آخرین سفارشِ خودش می‌چسبد و همان‌جا
   برای مدیر فرستاده می‌شود. اگر سفارشی نداشته باشد، عکس را مثل هر
   پیامِ دیگری به پشتیبانی می‌دهیم، نه اینکه بی‌جواب بماند. */
async function slTakeReceipt(env, kind, chat, msg) {
  const pf = SL_PF[kind];
  const fileId = msg.photo
    ? msg.photo[msg.photo.length - 1].file_id
    : (msg.document && msg.document.file_id);
  const row = await one(env,
    `SELECT id, plan, price FROM sl_orders WHERE pf=? AND chat=?
     ORDER BY created DESC LIMIT 1`, pf, chat).catch(() => null);
  const who = {
    pf, chat,
    name: [msg.from && msg.from.first_name, msg.from && msg.from.last_name]
      .filter(Boolean).join(' ') || '',
    phone: ''
  };
  const cap = String(msg.caption || '').trim();
  await toAdmin(env, who,
    (row ? `🧾 فیشِ پرداخت برای فاکتور ${row.id} — ${row.plan}` : '🧾 فیشِ پرداخت')
    + (cap ? `\n\n${cap}` : ''), 'فیش');
  /* خودِ عکس هم برای مدیر می‌رود، وگرنه مدیر فقط خبرش را داشت. */
  const { admin } = await botOf(env, kind);
  if (admin && fileId) {
    await slSend(env, kind, msg.photo
      ? { chat_id: admin, photo: fileId,
          caption: row ? `فیشِ فاکتور ${row.id}` : 'فیشِ پرداخت' }
      : { chat_id: admin, document: fileId,
          caption: row ? `فیشِ فاکتور ${row.id}` : 'فیشِ پرداخت' },
      msg.photo ? 'sendPhoto' : 'sendDocument');
  }
  if (row) {
    await run(env, "UPDATE sl_orders SET status='paid', updated=? WHERE id=? AND status='new'",
      Date.now(), row.id).catch(() => {});
  }
  await slSend(env, kind, { chat_id: chat,
    text: row ? `✅ فیش برای فاکتور ${row.id} رسید. بررسی می‌کنیم و کارتابلت را همین‌جا می‌دهیم.`
              : '✅ رسید. بررسی می‌کنیم.' });
}

/* ---------- شمارهٔ کاربر، از دکمهٔ «ارسال شمارهٔ من» ----------
   فقط وقتی پذیرفته می‌شود که همین گفتگو چند دقیقه پیش کدی از سایت
   گرفته باشد. بدونِ آن، هر کسی می‌توانست شماره بفرستد و سفارشی که
   منتظرِ تأیید است را به نامِ خودش تمام کند. */
async function slTakeContact(env, kind, chat, msg) {
  const pf = SL_PF[kind];
  const phone = slPhone(msg.contact.phone_number);
  if (!phone) {
    await slSend(env, kind, { chat_id: chat, reply_markup: { remove_keyboard: true },
      text: 'شماره‌ات ایرانی نیست و فعلاً پشتیبانی نمی‌شود.' });
    return;
  }
  /* شمارهٔ کسِ دیگر به درد نمی‌خورد: دکمهٔ تلگرام شمارهٔ خودِ فرستنده
     را می‌دهد، ولی کاربر می‌تواند مخاطبِ دیگری را هم دستی بفرستد. */
  const own = !msg.contact.user_id ||
              String(msg.contact.user_id) === String(msg.from && msg.from.id);
  if (!own) {
    await slSend(env, kind, { chat_id: chat, reply_markup: { remove_keyboard: true },
      text: 'این شمارهٔ خودت نیست. دکمهٔ «ارسال شمارهٔ من» را بزن.' });
    return;
  }
  const pend = await one(env,
    `SELECT * FROM bot_logins WHERE platform=? AND chat_id=? AND status='pending'
     ORDER BY created DESC LIMIT 1`, pf, chat);
  if (!pend || Date.now() - pend.created > 10 * 60000) {
    await slSend(env, kind, { chat_id: chat, reply_markup: { remove_keyboard: true },
      text: 'درخواستی پیدا نکردم یا وقتش گذشته. دوباره از سایت دکمهٔ اتصال را بزن.' });
    return;
  }
  const name = [msg.contact.first_name, msg.contact.last_name].filter(Boolean).join(' ');
  await run(env, "UPDATE bot_logins SET phone=?, name=?, status='ready' WHERE nonce=?",
    phone, name, pend.nonce);
  /* گفتگو ثبت می‌شود تا فاکتور و خبرِ سفارش به همین‌جا برگردد. */
  await run(env, `INSERT INTO bot_chats(platform,chat_id,role,phone,created) VALUES(?,?,?,?,?)
    ON CONFLICT(platform,chat_id) DO UPDATE SET phone=excluded.phone`,
    pf, chat, 'customer', phone, Date.now());
  await slSend(env, kind, { chat_id: chat, reply_markup: { remove_keyboard: true },
    text: '✅ وصل شدی. برگرد به صفحهٔ سایت — سفارشت را همان‌جا تمام کن.' });
}

/* ---------- پیامِ فرمِ سایت ----------
   کسی که در سایت فرم را پر می‌کند گفتگویی ندارد، پس جوابش از راه
   همان تماسی می‌رود که خودش گذاشته. این را صادقانه در پیام می‌نویسیم
   تا مدیر دنبالِ ریپلای نگردد. */
export async function fromWeb(env, { name, contact, text }) {
  const who = { pf: 'slweb', chat: 'web:' + Date.now().toString(36),
                name: name || '', phone: contact || '' };
  return toAdmin(env, who, text, 'از فرمِ سایت — جواب را از همان راه تماس بفرست');
}

/* ---------- ثبتِ وب‌هوک ---------- */
export async function setSlWebhook(env, kind, base, secret) {
  const { token } = await botOf(env, kind);
  if (!token) return { ok: false, error: 'توکنِ این ربات هنوز گذاشته نشده.' };
  const hook = `${base}/api/sl/bot/${kind}?s=${encodeURIComponent(secret)}`;
  try {
    const r = await fetch(`${BOT_API[kind](token)}/setWebhook`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ url: hook })
    });
    const d = await r.json().catch(() => ({}));
    return d.ok ? { ok: true, hook } : { ok: false, error: d.description || 'ربات نپذیرفت.' };
  } catch (e) { return { ok: false, error: e.message }; }
}

/* گفتگوهای اخیر، برای نشان دادن در پنل */
export async function recentMessages(env, limit = 60) {
  try {
    return await all(env,
      `SELECT created, platform, chat_id, name, phone, dir, text FROM support_msgs
       WHERE platform IN ('sltg','slbale','slweb') ORDER BY created DESC LIMIT ?`, limit);
  } catch (e) { return []; }
}
```


<a id="srcsltech-shopjs"></a>
## `src/sltech-shop.js`

```js
/* فروشِ کارتابل روی sltech.ir
   =================================================================
   همان شیوه‌ای که فروشگاهِ سِنسا دارد، ولی به اندازهٔ این کار: یک پلن،
   یک خریدار، یک شمارهٔ فاکتور. سبد و کرایه این‌جا معنا ندارد.

   مسیرِ کار:
     ۱. خریدار پلن را انتخاب می‌کند و فرم را پر.
     ۲. شمارهٔ فاکتور و شمارهٔ کارت به او داده می‌شود.
     ۳. کارت‌به‌کارت می‌کند و فیش را با همان شمارهٔ فاکتور برای ربات
        می‌فرستد — که از راهِ همان پیام‌رسانِ پشتیبانی به مدیر می‌رسد.
     ۴. مدیر در پنل «پرداخت شد» می‌زند و کارتابل را می‌سازد.

   پرداختِ آنلاین عمداً نیست: درگاه می‌خواهد و نماد و قرارداد، و تا
   آن روز کارت‌به‌کارت همان کاری را می‌کند که لازم است. */

import { getSetting, all, one, run, VIEWS } from './kartabl.js';
import { toAdmin, slContact, slSend, SL_PF } from './sltech-bot.js';
import { JOBS } from './kartabl-jobs.js';
import { PRESET_LABEL } from './sections.js';

const KINDS = { gen: 'عمومی', it: 'مدیر IT', fin: 'مالی' };

/* بخش‌هایی که در قیمتِ پایه هستند و پول نمی‌گیرند. بقیهٔ بخش‌های هر
   شغل، هرکدام جداگانه حساب می‌شوند. «تبدیل» این‌جاست چون در همهٔ
   شغل‌ها هست و رایگان است؛ «گزارش‌ساز» نیست، پس اضافه حساب می‌شود. */
export const FREE_VIEWS = ['datetools'];

/* نامِ فارسیِ بخش‌ها، برای صفحهٔ خرید و فاکتور و پیامِ مدیر.

   این فهرست دستی نوشته نمی‌شود: از VIEWS خوانده می‌شود، یعنی همان
   جایی که نامِ بخش‌ها در خودِ کارتابل از آن می‌آید. تا دیروز دستی
   بود و چند جا از هم جدا افتاده بودند — صفحهٔ خرید «تأمین‌کنندگان»
   می‌گفت و کارتابل «تأمین‌کننده‌ها»، «تجهیزات و دارایی‌ها» در برابر
   «دارایی‌ها و امانت». کسی که فاکتور را با صفحهٔ کارتابل مقایسه
   می‌کند، نمی‌فهمد همان است یا چیزِ دیگری.

   الگوهای بخشِ مشترک اول می‌نشینند و بعد خودِ کارتابل رویشان:
   شناسه‌ای که هر دو جا هست، نامِ کارتابل را می‌گیرد. */
export const VIEW_LABEL = {};
Object.assign(VIEW_LABEL, PRESET_LABEL);
for (const list of Object.values(VIEWS || {}))
  for (const v of (list || []))
    if (v && v.id) VIEW_LABEL[v.id] = v.label;
const viewName = v => VIEW_LABEL[v] || v;

/* شمارهٔ فاکتور: کوتاه و بی‌ابهام. حرف‌های هم‌شکل (I, O, ۰, ۱) نیستند
   چون این شماره را آدم با دست در پیام می‌نویسد. */
const ALPHABET = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
function newInvoice() {
  const r = crypto.getRandomValues(new Uint8Array(6));
  return 'SL-' + [...r].map(b => ALPHABET[b % ALPHABET.length]).join('');
}

const fa = n => String(n).replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
/* متنِ فاکتور با parse_mode=HTML می‌رود، پس هر چه از کاربر آمده باید
   بی‌خطر شود — وگرنه یک «<» در نامِ پلن کلِ پیام را می‌شکند. */
const esc = t => String(t == null ? '' : t)
  .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
const money = n => fa(Number(n || 0).toLocaleString('en-US')) + ' تومان';

/* جدول ممکن است هنوز ساخته نشده باشد (مهاجرت نرفته). در آن حالت
   به‌جای خطای گنگ، همان را می‌گوییم. */
async function ensure(env) {
  try {
    await run(env, `CREATE TABLE IF NOT EXISTS sl_orders (
      id TEXT PRIMARY KEY, created INTEGER NOT NULL, plan TEXT NOT NULL DEFAULT '',
      price INTEGER NOT NULL DEFAULT 0, days INTEGER NOT NULL DEFAULT 0,
      kind TEXT NOT NULL DEFAULT 'gen', job TEXT NOT NULL DEFAULT '',
      name TEXT NOT NULL DEFAULT '', contact TEXT NOT NULL DEFAULT '',
      seats INTEGER NOT NULL DEFAULT 1, note TEXT NOT NULL DEFAULT '',
      status TEXT NOT NULL DEFAULT 'new', slug TEXT NOT NULL DEFAULT '',
      updated INTEGER NOT NULL DEFAULT 0)`);
  } catch (e) { /* بود، یا نمی‌شود ساخت — پایین‌تر معلوم می‌شود */ }

  /* دو ستونِ تخفیف. «ADD COLUMN» بارِ دوم خطا می‌دهد و SQLite هم
     «IF NOT EXISTS» ندارد، پس خطایش را می‌بلعیم — همان بار اول
     می‌نشیند و بعدش بی‌اثر است. */
  for (const sql of [
    "ALTER TABLE sl_orders ADD COLUMN coupon TEXT NOT NULL DEFAULT ''",
    'ALTER TABLE sl_orders ADD COLUMN discount INTEGER NOT NULL DEFAULT 0',
    /* گفتگوی خریدار در ربات: فاکتور و خبرِ وضعیت به همین‌جا برمی‌گردد،
       و فیشی که می‌فرستد به همین سفارش می‌چسبد. */
    "ALTER TABLE sl_orders ADD COLUMN pf TEXT NOT NULL DEFAULT ''",
    "ALTER TABLE sl_orders ADD COLUMN chat TEXT NOT NULL DEFAULT ''",
    /* نوعِ پلن، بخش‌های انتخابی، و — برای سفارشِ سازمانی — نامِ سازمان
       و توضیحِ بخشِ مشترک. بدونِ این‌ها فاکتور می‌گفت «چند نفر» ولی
       نمی‌گفت «چه چیزی». */
    "ALTER TABLE sl_orders ADD COLUMN tier TEXT NOT NULL DEFAULT 'personal'",
    "ALTER TABLE sl_orders ADD COLUMN views TEXT NOT NULL DEFAULT '[]'",
    "ALTER TABLE sl_orders ADD COLUMN customs TEXT NOT NULL DEFAULT '[]'",
    "ALTER TABLE sl_orders ADD COLUMN orgname TEXT NOT NULL DEFAULT ''",
    "ALTER TABLE sl_orders ADD COLUMN sharednote TEXT NOT NULL DEFAULT ''",
    /* سفارشِ سازمانی یک شغل نیست، چند شغل است با تعدادِ خودش:
       «۱ مدیرعامل، ۵ حسابدار، ۲ دفتردار…». ستونِ job یکی بیشتر
       نمی‌گیرد، پس ردیف‌ها این‌جا می‌نشینند. */
    "ALTER TABLE sl_orders ADD COLUMN lines TEXT NOT NULL DEFAULT '[]'"
  ]) { try { await run(env, sql); } catch (e) { /* از قبل بود */ } }

  try {
    await run(env, `CREATE TABLE IF NOT EXISTS sl_coupons (
      code TEXT PRIMARY KEY, kind TEXT NOT NULL DEFAULT 'percent',
      value INTEGER NOT NULL DEFAULT 0, min_total INTEGER NOT NULL DEFAULT 0,
      max_uses INTEGER NOT NULL DEFAULT 0, used INTEGER NOT NULL DEFAULT 0,
      expires INTEGER NOT NULL DEFAULT 0, active INTEGER NOT NULL DEFAULT 1,
      note TEXT NOT NULL DEFAULT '', created INTEGER NOT NULL DEFAULT 0)`);
  } catch (e) { /* بود */ }
}

/* ---------- کد تخفیف ----------
   کد از مرورگر می‌آید ولی حساب‌وکتابش این‌جاست. هیچ‌وقت به عددی که
   مرورگر فرستاده اعتماد نمی‌کنیم — مرورگر فقط می‌گوید «این کد را
   زده‌ام»، بقیه‌اش کارِ سرور است. */
export async function checkCoupon(env, rawCode, total) {
  const code = String(rawCode || '').trim().toUpperCase().slice(0, 40);
  if (!code) return { off: 0, code: '' };
  await ensure(env);
  const c = await one(env, 'SELECT * FROM sl_coupons WHERE code=?', code);
  if (!c || !c.active) return { error: 'این کد معتبر نیست.' };
  if (c.expires && Date.now() > c.expires) return { error: 'تاریخِ این کد گذشته.' };
  if (c.max_uses && c.used >= c.max_uses) return { error: 'سقفِ استفاده از این کد پر شده.' };
  if (c.min_total && total < c.min_total)
    return { error: 'این کد از ' + money(c.min_total) + ' به بالا کار می‌کند.' };

  /* تخفیف از خودِ مبلغ بیشتر نمی‌شود — وگرنه فاکتورِ منفی می‌ساخت. */
  const raw = c.kind === 'amount'
    ? Number(c.value || 0)
    : Math.round(total * Number(c.value || 0) / 100);
  const off = Math.max(0, Math.min(raw, total));
  return { off, code, kind: c.kind, value: Number(c.value || 0), final: total - off };
}

/* ---------- حسابِ قیمت ----------
   یک فرمول برای هر دو نوعِ پلن:

     پایه   = price + max(۰، نفرات − baseSeats) × perSeat
     اضافه  = تعدادِ بخش‌های غیرِ دیفالت × extraPrice
     سفارشی = تعدادِ بخش‌هایی که کاستوم می‌شوند × customPrice

   «شخصی» یعنی baseSeats=۱ و perSeat=price، پس همان «هر کارتابل یک
   قیمت» می‌شود. «سازمانی» تا تعدادِ پایه ثابت است و بعد نفر به نفر.

   این‌جا و در صفحهٔ خرید یک حساب اجرا می‌شود؛ ولی آن‌که فاکتور را
   می‌سازد همین است، نه مرورگر. */
/* قیمتِ یک بخش. اگر برایش قیمتِ جدا گذاشته شده باشد همان، وگرنه
   قیمتِ عمومیِ بخش‌ها. این‌طور می‌شود «شرکت‌ها» را ارزان و «گزارش‌ساز»
   را گران گذاشت، بدونِ اینکه لازم باشد برای همه عدد نوشت. */
/* قیمتِ پیشنهادیِ چند بخش، تا سایت از روزِ اول عددِ معقول نشان دهد
   حتی پیش از آنکه ادمین چیزی نوشته باشد. هر کدام در پنل قابلِ
   عوض کردن است و عددِ پنل همیشه می‌چربد. */
/* دو پلنِ پیشنهادی. پنل با یک دکمه همین‌ها را در فرم می‌گذارد تا
   لازم نباشد هفت خانه را دستی و بی‌اشتباه پر کرد. عددها همان‌هایی‌اند
   که قرار شد؛ هر کدام در پنل قابلِ عوض کردن است. */
export const DEFAULT_PLANS = [
  { name: 'پلنر شخصی', tier: 'personal',
    price: 1000000, baseSeats: 1, perSeat: 1000000, days: 30,
    note: 'برای یک نفر — هر شغلی' },
  { name: 'سازمانی', tier: 'org',
    price: 4000000, baseSeats: 2, perSeat: 750000, days: 30,
    note: 'از دو نفر به بالا' }
];

export const DEFAULT_VIEW_PRICE = {
  report: 450000,
  contracts: 350000, assets: 300000, vendors: 300000,
  meetings: 250000, feedback: 250000, training: 250000
};

export function viewPrice(st, v) {
  const map = (st && st.viewPrices) || {};
  const own = Number(map[v]);
  if (Number.isFinite(own) && own >= 0) return Math.round(own);
  const std = Number(st && st.extraPrice);
  if (Number.isFinite(std) && std > 0) return Math.round(std);
  return Math.max(0, Math.round(DEFAULT_VIEW_PRICE[v] || 0));
}

export function planTotal(plan, st, { seats = 1, views = [], customs = [], lines = [] } = {}) {
  const base = Math.max(0, Number(plan.price || 0));
  const baseSeats = Math.max(1, Math.round(Number(plan.baseSeats) || 1));
  const perSeat = Math.max(0, Math.round(Number(plan.perSeat) || 0));
  const arr = v => Array.isArray(v) ? v : [];
  /* سفارشِ سازمانی چند ردیف دارد و هر ردیف شغل و تعدادِ خودش:
     «۱ مدیرعامل، ۵ حسابدار، ۴ فنی». تعدادِ نفرات جمعِ ردیف‌هاست و
     بخش‌های اضافه هم ردیف‌به‌ردیف حساب می‌شوند — چون هر شغل بخش‌های
     خودش را دارد و حسابدار بابتِ «VeeamBackup» پول نمی‌دهد. */
  const rows = arr(lines).filter(r => r && Number(r.count) > 0);
  const n = rows.length
    ? Math.max(1, rows.reduce((t, r) => t + Math.max(1, Math.round(Number(r.count) || 1)), 0))
    : Math.max(1, Math.round(Number(seats) || 1));

  const seatPart = base + Math.max(0, n - baseSeats) * perSeat;
  /* هر بخش قیمتِ خودش. پیش از این همه یک عدد بودند و نمی‌شد گفت
     «این یکی گران‌تر است».

     و قیمتِ هر بخش «به ازای هر نفر» است، نه یک‌بار برای کلِ سازمان:
     بخش را همهٔ کارتابل‌ها می‌گیرند، پس مثلِ خودِ پلن نفر به نفر
     حساب می‌شود. پیش از این ضرب نمی‌شد، یعنی سازمانِ پنجاه‌نفره
     بابتِ گزارش‌ساز همان‌قدر می‌داد که سازمانِ دونفره. */
  const extraPart = rows.length
    ? rows.reduce((t, r) => t + Math.max(1, Math.round(Number(r.count) || 1)) *
        arr(r.views).reduce((s2, v) => s2 + viewPrice(st, v), 0), 0)
    : n * arr(views).reduce((t, v) => t + viewPrice(st, v), 0);
  /* ولی سفارشی‌سازی ضرب نمی‌شود: آن هزینهٔ یک‌بارِ ساختنِ آن بخش است،
     نه اجازهٔ استفاده‌اش. ضرب کردنش یعنی بابتِ یک کارِ توسعه، به
     تعدادِ نفرات پول گرفتن. */
  /* سفارشی‌سازی یک‌بار است، پس در حالتِ چندردیفی هم تکراری‌ها یکی
     شمرده می‌شوند: دو شغل که هر دو همان بخشِ سفارشی را خواسته‌اند،
     یک کارِ توسعه است نه دو تا. */
  const customSet = rows.length
    ? new Set(rows.flatMap(r => arr(r.customs)))
    : new Set(arr(customs));
  const customPart = customSet.size *
                     Math.max(0, Math.round(Number(st && st.customPrice) || 0));

  return { seatPart, extraPart, customPart, total: seatPart + extraPart + customPart };
}

/* ---------- ثبت سفارش ---------- */
export async function placeOrder(env, body) {
  const st = (await getSetting(env, 'sltechSite', {})) || {};
  const plans = Array.isArray(st.plans) ? st.plans : [];
  if (!plans.length) return { error: 'فعلاً پلنی برای فروش تعریف نشده.', status: 503 };

  const txt = (v, n) => String(v == null ? '' : v).trim().slice(0, n);
  /* خریدار باید به رباتِ خودِ SLTech وصل شده باشد. شماره و گفتگو از
     همان ردیفی خوانده می‌شود که ربات پر کرده، نه از حرفِ مرورگر —
     وگرنه هر کسی می‌توانست شمارهٔ دیگری را به سفارش بچسباند. */
  const nonce = txt(body.nonce, 40);
  const login = nonce
    ? await one(env, "SELECT * FROM bot_logins WHERE nonce=? AND status='ready'", nonce)
    : null;
  if (!login || !login.phone)
    return { error: 'اول با تلگرام یا بله وصل شوید تا شماره‌تان تأیید شود.', status: 401 };
  if (Date.now() - login.created > 30 * 60000)
    return { error: 'وقتِ اتصال گذشت. دوباره وصل شوید.', status: 410 };

  const name = txt(body.name, 60) || txt(login.name, 60);
  const contact = login.phone;
  const job = txt(body.job, 30);
  const kind = KINDS[body.kind] ? body.kind : 'gen';
  const note = txt(body.note, 500);
  let rawSeats = Math.min(Math.max(parseInt(body.seats, 10) || 1, 1), 200);

  if (!name) return { error: 'نامتان را بنویسید.' };
  if (job && !JOBS[job]) return { error: 'شغلِ انتخاب‌شده را نمی‌شناسم.' };

  /* بخش‌هایی که خریدار خواسته. فقط آن‌هایی پذیرفته می‌شوند که واقعاً
     بخشی از همین شغل‌اند — وگرنه کسی می‌توانست بخشی را سفارش دهد که
     در قالبِ کارتابلش اصلاً وجود ندارد و بعد پولش را داده باشد. */
  /* آنچه می‌شود سفارش داد: بخش‌های خودِ قالب، به‌علاوهٔ بخش‌های آماده
     که از روی الگو ساخته می‌شوند. */
  const j = job && JOBS[job] ? JOBS[job] : null;
  const jobViews = j ? [...(j.views || []), ...(j.extras || [])] : [];
  const pickList = (v, pool) => {
    const seen = new Set();
    return (Array.isArray(v) ? v : [])
      .map(x => txt(x, 30))
      .filter(x => x && pool.includes(x) && !seen.has(x) && seen.add(x))
      .slice(0, 30);
  };
  const views = pickList(body.views, jobViews.filter(v => !FREE_VIEWS.includes(v)));
  const customs = pickList(body.customs, views);

  /* ---------- ردیف‌های سفارشِ سازمانی ----------
     یک سازمان یک شغل نیست. «۱۵ کاربر» یعنی مثلاً ۱ مدیرعامل، ۵
     حسابدار، ۲ دفتردار، ۳ بازرگانی و ۴ فنی — و هر کدام قالبِ کارتابلِ
     خودش را می‌خواهد. تا امروز فرم فقط یک شغل می‌گرفت و بقیه باید
     دستی هماهنگ می‌شد.

     هر ردیف این‌جا از نو سنجیده می‌شود، نه از روی حرفِ مرورگر: شغل
     باید واقعاً وجود داشته باشد و بخش‌های خواسته‌شده باید بخشی از
     همان شغل باشند — وگرنه می‌شد بخشی را خرید که در قالبِ آن شغل
     اصلاً نیست. */
  const rawLines = Array.isArray(body.lines) ? body.lines.slice(0, 20) : [];
  const lines = [];
  for (const L of rawLines) {
    const lj = txt(L && L.job, 30);
    if (!lj || !JOBS[lj]) continue;
    const cnt = Math.min(Math.max(parseInt(L.count, 10) || 0, 1), 200);
    const lv = [...(JOBS[lj].views || []), ...(JOBS[lj].extras || [])];
    const picked = pickList(L.views, lv.filter(v => !FREE_VIEWS.includes(v)));
    /* یک شغل دو بار نیاید؛ تعدادش جمع شود */
    const had = lines.find(x => x.job === lj);
    if (had) { had.count = Math.min(200, had.count + cnt); continue; }
    lines.push({ job: lj, kind: JOBS[lj].kind || 'gen', count: cnt,
                 views: picked, customs: pickList(L.customs, picked) });
  }
  const lineSeats = lines.reduce((t, r) => t + r.count, 0);
  const orgName = txt(body.orgName, 80);
  const sharedNote = txt(body.sharedNote, 300);

  /* پلن با نامش می‌آید ولی قیمت از سرور خوانده می‌شود، نه از مرورگر —
     وگرنه هر کسی می‌توانست قیمتِ دلخواهش را بفرستد. */
  const plan = plans.find(p => p.name === txt(body.plan, 40));
  if (!plan) return { error: 'این پلن را نمی‌شناسم.' };

  /* پلنِ سازمانی از تعدادِ پایه شروع می‌شود و کمتر از آن معنا ندارد.
     صفحه هم همین را می‌گذارد، ولی حرفِ مرورگر سند نیست: بی این،
     می‌شد سفارشِ «سازمانی، ۱ نفر» فرستاد و فاکتور همان را می‌نوشت. */
  /* وقتی ردیف هست، تعدادِ نفرات از جمعشان می‌آید نه از کادرِ تعداد —
     دو عدد که بتوانند با هم نخوانند، روزی نمی‌خوانند. */
  if (lines.length) rawSeats = Math.min(200, Math.max(1, lineSeats));
  const minSeats = Math.max(1, Math.round(Number(plan.baseSeats) || 1));
  if (rawSeats < minSeats)
    return { error: 'این پلن از ' + fa(minSeats) + ' نفر به بالاست.' };
  const seats = rawSeats;

  await ensure(env);
  const id = newInvoice();
  const now = Date.now();
  const bill = planTotal(plan, st, { seats, views, customs, lines });
  const full = bill.total;

  /* کدِ نامعتبر سفارش را رد نمی‌کند، فقط تخفیف نمی‌دهد و همان را
     می‌گوید — وگرنه کسی که کدِ منقضی داشته، کلِ خریدش می‌پرید. */
  const cp = await checkCoupon(env, body.coupon, full);
  const off = cp.error ? 0 : (cp.off || 0);
  const price = full - off;
  try {
    await run(env,
      `INSERT INTO sl_orders(id,created,plan,price,days,kind,job,name,contact,seats,note,status,updated,coupon,discount,pf,chat,tier,views,customs,orgname,sharednote,lines)
       VALUES(?,?,?,?,?,?,?,?,?,?,?, 'new', ?,?,?,?,?,?,?,?,?,?,?)`,
      id, now, plan.name, price, Number(plan.days || 0), kind, job, name, contact, seats, note, now,
      off ? cp.code : '', off, login.platform || '', String(login.chat_id || ''),
      plan.tier === 'org' ? 'org' : 'personal',
      JSON.stringify(views), JSON.stringify(customs), orgName, sharedNote,
      JSON.stringify(lines));
    if (off) await run(env, 'UPDATE sl_coupons SET used = used + 1 WHERE code=?', cp.code);
  } catch (e) {
    return { error: 'سفارش ثبت نشد: ' + e.message, status: 500 };
  }

  /* خبرش به هر دو ربات — همان‌جایی که فیش هم قرار است بیاید. */
  const unit = plan.tier === 'org' ? 'نفر' : 'کارتابل';
  /* نامش «lines» نیست چون در همین تابع ردیف‌های سفارش همین نام را
     دارند و قاطی شدنشان یعنی فاکتورِ غلط. */
  const msg =
    `پلن: ${plan.name}${seats > 1 ? ` × ${fa(seats)} ${unit}` : ''}\n` +
    (orgName ? `سازمان: ${orgName}\n` : '') +
    /* سفارشِ چندشغله: هر ردیف با تعداد و بخش‌های خودش، تا مدیر بداند
       چند کارتابل از چه قالبی باید بسازد. */
    (lines.length
      ? 'شغل‌ها:\n' + lines.map(r =>
          `  • ${JOBS[r.job] ? JOBS[r.job].label : r.job} × ${fa(r.count)} ${unit}` +
          (r.views.length ? ` — ${r.views.map(viewName).join('، ')}` : '') + '\n').join('')
      : `شغل: ${job && JOBS[job] ? JOBS[job].label : KINDS[kind]}\n`) +
    (!lines.length && views.length
      ? `بخش‌های اضافه: ${views.map(viewName).join('، ')}\n` +
        (customs.length ? `سفارشی‌سازی: ${customs.map(viewName).join('، ')}\n` : '')
      : '') +
    (sharedNote ? `بخشِ مشترک: ${sharedNote}\n` : '') +
    `مدت: ${plan.days ? fa(plan.days) + ' روز' : 'بی‌مهلت'}\n\n` +
    `پایه: ${money(bill.seatPart)}\n` +
    /* «× چند نفر» در فاکتور می‌آید، وگرنه عدد با قیمتی که کنارِ هر
       بخش دیده بود نمی‌خواند و به نظرش اشتباه می‌رسد. */
    (bill.extraPart
      ? `بخش‌های اضافه${lines.length ? '' : ` (${fa(seats)} ${unit})`}: ${money(bill.extraPart)}\n`
      : '') +
    (bill.customPart ? `سفارشی‌سازی (یک‌بار): ${money(bill.customPart)}\n` : '') +
    (off ? `جمع: ${money(full)}\nتخفیف (${cp.code}): ${money(off)}\nقابل پرداخت: ${money(price)}\n`
         : `قابل پرداخت: ${money(price)}\n`) +
    (note ? `\nتوضیح خریدار:\n${note}\n` : '');
  /* خبر به مدیر — با گفتگوی واقعیِ خریدار، پس ریپلای هم به خودش
     می‌رسد؛ برخلافِ پیامِ فرمِ سایت که گفتگویی نداشت. */
  await toAdmin(env,
    { pf: login.platform || 'slweb', chat: String(login.chat_id || 'order:' + id),
      name, phone: contact },
    `🧾 سفارشِ تازه — فاکتور ${id}\n\n${msg}`,
    'سفارش');

  /* و فاکتور برای خودِ خریدار، در همان گفتگویی که با آن وصل شده. */
  const kindOf = { sltg: 'telegram', slbale: 'bale' };
  const myKind = kindOf[login.platform];
  if (myKind && login.chat_id) {
    const ct = slContact(st);
    await slSend(env, myKind, { chat_id: String(login.chat_id), parse_mode: 'HTML',
      text: `🧾 <b>فاکتور ${esc(id)}</b>\n\n${esc(msg)}\n` +
            (st.card ? `💳 کارت: <code>${esc(st.card)}</code>` +
                       (st.cardName ? `\n به نامِ ${esc(st.cardName)}` : '') + '\n\n' : '') +
            `مبلغ را کارت‌به‌کارت کن و <b>عکسِ فیش را همین‌جا بفرست</b>.\n` +
            `بعدش کارتابلت ساخته می‌شود و آدرس و رمزش را همین‌جا می‌گیری.\n\n` +
            `سؤالی بود همین‌جا بنویس — یا ${esc('@' + (ct.telegram || ''))}` });
  }

  return {
    ok: true, id,
    price, full, discount: off, coupon: off ? cp.code : '',
    couponError: cp.error || '',
    plan: plan.name, days: Number(plan.days || 0),
    card: st.card || '', cardName: st.cardName || '',
    ...slContact(st)
  };
}

/* ---------- برای پنل ---------- */
export async function listOrders(env, limit = 100) {
  await ensure(env);
  try {
    return await all(env,
      `SELECT id, created, plan, price, days, kind, job, name, contact, seats, note,
              status, slug, updated, coupon, discount, orgname, lines
         FROM sl_orders ORDER BY created DESC LIMIT ?`, limit);
  } catch (e) { return []; }
}

const STATUS = new Set(['new', 'paid', 'done', 'canceled']);

export async function setOrder(env, id, patch) {
  await ensure(env);
  const row = await one(env, 'SELECT id FROM sl_orders WHERE id=?', id);
  if (!row) return { error: 'چنین فاکتوری نیست.', status: 404 };
  const status = patch.status;
  if (status !== undefined && !STATUS.has(status)) return { error: 'وضعیت درست نیست.' };
  const slug = patch.slug === undefined ? null : String(patch.slug || '').slice(0, 40);
  await run(env,
    `UPDATE sl_orders SET status = COALESCE(?, status),
                          slug = COALESCE(?, slug),
                          updated = ? WHERE id = ?`,
    status === undefined ? null : status, slug, Date.now(), id);
  return { ok: true };
}


/* ---------- کدها، برای پنل ---------- */
export async function listCoupons(env) {
  await ensure(env);
  try {
    return await all(env,
      `SELECT code, kind, value, min_total, max_uses, used, expires, active, note, created
         FROM sl_coupons ORDER BY created DESC LIMIT 200`);
  } catch (e) { return []; }
}

const CODE_RE = /^[A-Z0-9][A-Z0-9-]{1,30}$/;

export async function saveCoupon(env, body) {
  await ensure(env);
  const code = String(body.code || '').trim().toUpperCase().slice(0, 40);
  if (!CODE_RE.test(code))
    return { error: 'کد فقط حروف انگلیسی، عدد و خط تیره — بین ۲ تا ۳۱ حرف.' };
  const kind = body.kind === 'amount' ? 'amount' : 'percent';
  const value = Number(body.value);
  if (!Number.isFinite(value) || value <= 0)
    return { error: 'مقدارِ تخفیف باید عددی بزرگ‌تر از صفر باشد.' };
  if (kind === 'percent' && value > 100)
    return { error: 'درصد نمی‌تواند از ۱۰۰ بیشتر باشد.' };
  const minTotal = Math.max(0, Number(body.min_total) || 0);
  const maxUses = Math.max(0, Number(body.max_uses) || 0);
  /* مهلت به روز گرفته می‌شود، مثل مهلتِ خودِ کارتابل‌ها. */
  const days = Number(body.days);
  const expires = Number.isFinite(days) && days > 0
    ? Date.now() + Math.round(days) * 86400000 : 0;

  await run(env,
    `INSERT INTO sl_coupons(code,kind,value,min_total,max_uses,used,expires,active,note,created)
     VALUES(?,?,?,?,?, COALESCE((SELECT used FROM sl_coupons WHERE code=?),0), ?,?,?,?)
     ON CONFLICT(code) DO UPDATE SET kind=excluded.kind, value=excluded.value,
       min_total=excluded.min_total, max_uses=excluded.max_uses,
       expires=excluded.expires, active=excluded.active, note=excluded.note`,
    code, kind, Math.round(value), minTotal, maxUses, code, expires,
    body.active === false ? 0 : 1, String(body.note || '').slice(0, 120), Date.now());
  return { ok: true, code };
}

export async function dropCoupon(env, code) {
  await ensure(env);
  await run(env, 'DELETE FROM sl_coupons WHERE code=?', String(code || '').toUpperCase());
  return { ok: true };
}
```


<a id="srcsqueezejs"></a>
## `src/squeeze.js`

```js
/* ==================== کم‌کردنِ حجمِ فایل، روی سرور ====================
   اولین نسخهٔ این بخش همه‌اش در مرورگر بود و برای عکس خوب کار می‌کرد.
   ولی اولین فایلِ واقعی یک وردِ نودودو مگابایتی بود و نودودو مگابایت
   ماند. علتش روشن است: حجمِ چنین فایلی از عکس‌هایی است که مرورگر
   نمی‌تواند بازشان کند — emf و wmf که از آفیس کپی شده‌اند، tiff،
   bmp — و از PDFی که فقط ابزارِ واقعی می‌تواند بازنویسی‌اش کند.

   همان سایت‌هایی هم که این کار را می‌کنند، در مرورگر نمی‌کنند: فایل
   را می‌برند روی سرور و با Ghostscript و ImageMagick و LibreOffice
   کار می‌کنند. این‌جا هم همان، با این فرق که سرور خودِ سرورِ همین
   کارتابل است و فایل جایی بیرون نمی‌رود.

   چهار مرز که این فایل را از یک دهانهٔ باز جدا می‌کند:

   یک) هیچ رشته‌ای از کاربر به پوسته نمی‌رسد. execFile با فهرستِ
   آرگومان صدا زده می‌شود، نه shell، و نامِ فایل هیچ‌وقت نمی‌شود مسیر:
   پسوند از یک فهرستِ بسته انتخاب می‌شود و نامِ روی دیسک را خودمان
   می‌سازیم.

   دو) یک کار در هر زمان. سه نفر که هم‌زمان ویدیو بفرستند، CPU سرور
   را می‌خوابانند و بقیهٔ کارتابل‌ها هم با آن می‌خوابند.

   سه) هر کار مهلت دارد و سرِ مهلت کشته می‌شود. فایلِ خراب می‌تواند
   gs را تا ابد بچرخاند.

   چهار) پوشهٔ موقت در finally پاک می‌شود، حتی وقتی کار شکست. فایلِ
   کسی روی سرور نمی‌ماند. */
import { execFile } from 'node:child_process';
import { mkdtemp, rm, readFile, writeFile, stat, access } from 'node:fs/promises';
import { constants } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { readZip, writeZip } from './zipio.js';

/* سقفِ یک فایل. بالاتر از این، خواندنش در حافظه خودش یک مشکل
   می‌شود و سرورِ کارتابل سرورِ تبدیلِ ویدیو نیست. */
export const SQ_MAX = 150 * 1024 * 1024;

const KINDS = {
  image:  /^(jpe?g|png|webp|bmp|tiff?)$/i,
  pdf:    /^pdf$/i,
  /* فقط docx و xlsx و pptx نبود: یک شرکت پر است از docm (با ماکرو)
     و dotx (قالب) و odt. همه‌شان zip‌اند با همان ساختار، و همه‌شان
     همان عکس‌های درشت را داخل دارند. */
  office: /^(docx|docm|dotx|dotm|xlsx|xlsm|xltx|pptx|pptm|potx|ppsx|odt|ods|odp)$/i,
  video:  /^(mp4|mkv|mov|avi|webm|wmv|m4v)$/i
};

export function kindOf(ext) {
  const e = String(ext || '').replace(/^\./, '').toLowerCase();
  for (const k of Object.keys(KINDS)) if (KINDS[k].test(e)) return k;
  return null;
}

export const PRESETS = {
  small: { side: 1280, q: 60, pdf: '/screen',  crf: 32, vh: 720,  dpi: 110 },
  mid:   { side: 1920, q: 80, pdf: '/ebook',   crf: 28, vh: 1080, dpi: 150 },
  fine:  { side: 3840, q: 92, pdf: '/printer', crf: 23, vh: 0,    dpi: 300 }
};
const preOf = p => PRESETS[String(p || 'mid')] || PRESETS.mid;

/* ---------- اجرای یک ابزار، با مهلت ---------- */
function run(cmd, args, ms) {
  return new Promise(resolve => {
    let done = false;
    const ch = execFile(cmd, args, { timeout: ms, maxBuffer: 1 << 20 },
      (err, out, errOut) => {
        if (done) return;
        done = true;
        resolve({ ok: !err, out: String(out || ''), err: String((err && err.message) || errOut || '') });
      });
    ch.on('error', () => {
      if (done) return;
      done = true;
      resolve({ ok: false, out: '', err: 'نشد اجرا شود' });
    });
  });
}

/* ---------- کدام ابزارها روی این سرور هستند ---------- */
let caps = null;

/* هست یا نیست را از PATH می‌پرسیم، نه با اجرا کردنش.

   اولین نسخه هر چهار ابزار را با «--version» صدا می‌زد. سه‌تایشان
   فوری جواب می‌دهند و LibreOffice بارِ اول حدودِ بیست ثانیه: پروفایلِ
   کاربری می‌سازد و بعد جواب می‌دهد. نتیجه‌اش این شد که اولین
   بازکردنِ کارتابل بیست ثانیه معلق ماند — آزمون‌ها هم همان‌جا روی
   «networkidle» وقت تمام کردند. بودنِ فایلِ اجرایی همان چیزی است که
   می‌خواهیم بدانیم، و خواندنش یک میلی‌ثانیه است. */
async function onPath(name) {
  const dirs = String(process.env.PATH || '/usr/local/bin:/usr/bin:/bin').split(':');
  for (const d of dirs) {
    if (!d) continue;
    try {
      await access(join(d, name), constants.X_OK);
      return true;
    } catch (e) { }
  }
  return false;
}

export async function tools() {
  if (caps) return caps;
  const [gs, im, so, ff] = await Promise.all([
    onPath('gs'), onPath('convert'), onPath('soffice'), onPath('ffmpeg')
  ]);
  caps = { gs, convert: im, soffice: so, ffmpeg: ff };
  return caps;
}
export function capsNow() { return caps; }

/* ---------- عکس ---------- */
/* «کانالِ شفافیت دارد» با «شفافیت دارد» یکی نیست، و این فرق چند
   برابرِ حجم است: هر عکسی که از اسکرین‌شات یا از بومِ مرورگر آمده
   کانالِ آلفا دارد ولی تمامش مات است. اگر به کانال نگاه کنیم،
   این‌ها png می‌مانند و png روی عکسِ واقعی چند برابرِ jpeg حجم
   می‌گیرد — یک bmpِ شش‌مگابایتی به‌جای ۲۷۰ کیلوبایت، یک‌ونیم مگابایت
   می‌شد.

   پس خودِ تصویر را می‌پرسیم، نه قالبش را: اگر تمامش مات است، jpeg. */
async function needsAlpha(path) {
  const r = await run('identify', ['-format', '%[opaque]', path], 15000);
  if (r.ok && /^\s*(true|false)\s*$/i.test(r.out)) return /false/i.test(r.out);
  /* نشد بفهمیم: محافظه‌کار باش و قالبِ بی‌افت را نگه دار. */
  const a = await run('identify', ['-format', '%A', path], 15000);
  return a.ok && /true|blend/i.test(a.out);
}

async function doImage(inPath, dir, P) {
  const cap = await tools();
  if (cap.convert) {
    const alpha = await needsAlpha(inPath);
    const out = join(dir, alpha ? 'out.png' : 'out.jpg');
    const args = [inPath, '-auto-orient', '-strip',
                  '-resize', P.side + 'x' + P.side + '>'];
    if (!alpha) args.push('-quality', String(P.q), '-interlace', 'none',
                          '-sampling-factor', '4:2:0');
    else args.push('-define', 'png:compression-level=9');
    args.push(out);
    const r = await run('convert', args, 120000);
    if (r.ok) return out;
    return null;
  }
  /* ImageMagick نبود. ffmpeg هم عکس می‌خوانَد و می‌نویسد — نه به
     خوبیِ آن، ولی تفاوتِ «نود مگابایت ماند» و «نود مگابایت شد سه
     مگابایت» از تفاوتِ این دو ابزار خیلی بزرگ‌تر است.

     «decrease» یعنی عکسِ کوچک‌تر از سقف بزرگ نشود، و qscale دو تا
     سی‌ویک است که برعکسِ کیفیتِ ImageMagick می‌شمارد. */
  if (cap.ffmpeg) {
    const out = join(dir, 'out.jpg');
    const q = Math.max(2, Math.min(31, Math.round(31 - (P.q / 100) * 29)));
    const r = await run('ffmpeg', ['-y', '-v', 'error', '-i', inPath,
      '-vf', "scale='min(" + P.side + ",iw)':-2:force_original_aspect_ratio=decrease",
      '-q:v', String(q), out], 120000);
    if (r.ok) return out;
  }
  return null;
}

/* ---------- PDF ----------
   Ghostscript متن و فونت را نگه می‌دارد و فقط تصویرها را بازنویسی
   می‌کند — یعنی برعکسِ تصویری‌کردنِ صفحه، سندِ قابلِ جست‌وجو همان
   می‌ماند. */
async function doPdf(inPath, dir, P) {
  const out = join(dir, 'out.pdf');
  const r = await run('gs', [
    '-sDEVICE=pdfwrite', '-dCompatibilityLevel=1.5',
    '-dPDFSETTINGS=' + P.pdf, '-dNOPAUSE', '-dQUIET', '-dBATCH', '-dSAFER',
    '-dDetectDuplicateImages=true', '-dCompressFonts=true',
    '-dColorImageDownsampleType=/Bicubic', '-dColorImageResolution=' + P.dpi,
    '-dGrayImageDownsampleType=/Bicubic', '-dGrayImageResolution=' + P.dpi,
    '-dMonoImageDownsampleType=/Subsample', '-dMonoImageResolution=' + (P.dpi * 2),
    '-sOutputFile=' + out, inPath
  ], 240000);
  return r.ok ? out : null;
}

/* ---------- ویدیو ---------- */
async function doVideo(inPath, dir, P) {
  const out = join(dir, 'out.mp4');
  const args = ['-y', '-i', inPath, '-c:v', 'libx264', '-preset', 'veryfast',
                '-crf', String(P.crf), '-pix_fmt', 'yuv420p'];
  if (P.vh) args.push('-vf', 'scale=-2:min(' + P.vh + '\\,ih)');
  args.push('-c:a', 'aac', '-b:a', '128k', '-movflags', '+faststart', out);
  const r = await run('ffmpeg', args, 900000);
  return r.ok ? out : null;
}

/* ---------- فایلِ آفیس ----------
   داخلش گشته می‌شود و هر عکسِ درشت دوباره ساخته می‌شود. نامِ ورودی
   اگر عوض شود (bmp که jpeg می‌شود) ارجاع‌هایش هم همان‌جا درست
   می‌شوند، وگرنه ورد فایل را خراب می‌خواند. */
const MEDIA = /(^|\/)(media|embeddings|pictures)\/[^/]+$/i;
const RASTER = /\.(jpe?g|png|bmp|tiff?|gif|webp)$/i;
const VECTOR = /\.(emf|wmf)$/i;
const SMALL = 60 * 1024;

async function doOffice(inPath, dir, P, cap) {
  const buf = await readFile(inPath);
  const ents = readZip(buf);
  if (!ents) return null;

  const renames = [];
  let changed = 0, k = 0;

  for (const e of ents) {
    if (!MEDIA.test(e.name) || !e.data || e.data.length < SMALL) continue;
    const raster = RASTER.test(e.name), vector = VECTOR.test(e.name);
    if (!raster && !vector) continue;
    if (vector && !cap.soffice) continue;
    if (++k > 400) break;                       /* سندِ عجیب: بس است */

    const ext = (e.name.match(/\.([a-z0-9]+)$/i) || [, 'bin'])[1].toLowerCase();
    const src = join(dir, 'm' + k + '.' + ext);
    await writeFile(src, e.data);

    let pic = src;
    if (vector) {
      /* emf و wmf را ImageMagick نمی‌خواند؛ LibreOffice می‌خواند. */
      const r = await run('soffice', ['--headless', '--norestore',
        '--convert-to', 'png', '--outdir', dir, src], 120000);
      const png = join(dir, 'm' + k + '.png');
      if (!r.ok) continue;
      try { await stat(png); } catch (err) { continue; }
      pic = png;
    }

    const out = await doImage(pic, dir, P);
    if (!out) continue;
    let nb;
    try { nb = await readFile(out); } catch (err) { continue; }
    await rm(out, { force: true });
    if (nb.length >= e.data.length) continue;

    const newExt = out.endsWith('.png') ? 'png' : 'jpeg';
    const base = e.name.replace(/\.[a-z0-9]+$/i, '');
    const newName = base + '.' + newExt;
    if (newName !== e.name) renames.push([e.name.split('/').pop(), newName.split('/').pop()]);
    e.name = newName;
    e.data = nb;
    changed++;
  }

  if (!changed) return null;

  /* ارجاع‌ها و فهرستِ نوع‌ها */
  if (renames.length) {
    for (const e of ents) {
      if (!/\.(rels|xml)$/i.test(e.name) || !e.data) continue;
      let txt = e.data.toString('utf8');
      let hit = false;
      for (const [from, to] of renames) {
        if (txt.includes(from)) { txt = txt.split(from).join(to); hit = true; }
      }
      if (hit) e.data = Buffer.from(txt, 'utf8');
    }
  }
  const ct = ents.find(e => e.name === '[Content_Types].xml');
  if (ct && ct.data) {
    let txt = ct.data.toString('utf8');
    for (const [ext, type] of [['jpeg', 'image/jpeg'], ['png', 'image/png']]) {
      if (!new RegExp('Extension="' + ext + '"', 'i').test(txt))
        txt = txt.replace(/(<Types[^>]*>)/i,
          '$1<Default Extension="' + ext + '" ContentType="' + type + '"/>');
    }
    ct.data = Buffer.from(txt, 'utf8');
  }

  const out = join(dir, 'out.' + (inPath.match(/\.([a-z0-9]+)$/i) || [, 'docx'])[1]);
  await writeFile(out, writeZip(ents));
  return out;
}

/* ---------- خودِ کار ----------
   یک کار در هر زمان: صفی که نوبت می‌دهد، نه قفلی که رد می‌کند. */
let queue = Promise.resolve();
function lane(fn) {
  const next = queue.then(fn, fn);
  queue = next.catch(() => { });
  return next;
}

/* فایل باید واقعاً همانی باشد که پسوندش می‌گوید.

   بی این، یک فایلِ خراب با پسوندِ pdf را Ghostscript «سبک» می‌کرد:
   چیزی از آن در نمی‌آورد ولی یک PDFِ کوچکِ تقریباً خالی می‌ساخت، و
   چون کوچک‌تر بود جایش را می‌گرفت. کاربر فایلِ خودش را می‌داد و یک
   پوستهٔ خالی می‌گرفت. دو بایتِ اولِ فایل جلوی همهٔ این را می‌گیرد. */
function looksLike(bytes, kind) {
  const b = bytes;
  if (!b || b.length < 8) return false;
  if (kind === 'pdf')
    return b[0] === 0x25 && b[1] === 0x50 && b[2] === 0x44 && b[3] === 0x46;   /* %PDF */
  if (kind === 'office')
    return b[0] === 0x50 && b[1] === 0x4b;                                      /* PK */
  return true;   /* عکس و ویدیو را خودِ ابزار می‌فهمد و بی‌صدا چیزی نمی‌سازد */
}

export async function squeeze(bytes, ext, preset) {
  const cap = await tools();
  const kind = kindOf(ext);
  if (!kind) return { skip: 'kind' };
  const pic = cap.convert || cap.ffmpeg;
  if (kind === 'image' && !pic) return { skip: 'tool' };
  if (kind === 'pdf' && !cap.gs) return { skip: 'tool' };
  if (kind === 'office' && !pic) return { skip: 'tool' };
  if (kind === 'video' && !cap.ffmpeg) return { skip: 'tool' };

  if (!looksLike(bytes, kind)) return { skip: 'broken', kind };

  const P = preOf(preset);
  const safe = String(ext).replace(/^\./, '').toLowerCase().replace(/[^a-z0-9]/g, '');

  return lane(async () => {
    const dir = await mkdtemp(join(tmpdir(), 'sq-'));
    try {
      const inPath = join(dir, 'in.' + safe);
      await writeFile(inPath, bytes);

      let out = null;
      if (kind === 'image') out = await doImage(inPath, dir, P);
      else if (kind === 'pdf') out = await doPdf(inPath, dir, P);
      else if (kind === 'office') out = await doOffice(inPath, dir, P, cap);
      else if (kind === 'video') out = await doVideo(inPath, dir, P);
      if (!out) return { skip: 'failed', kind };

      const data = await readFile(out);
      /* اگر سبک‌تر نشد، همان اصلی بهتر است: کیفیتی رفته و چیزی
         به‌دست نیامده. */
      if (data.length >= bytes.length) return { skip: 'nogain', kind };
      return { data, kind, name: out.split('/').pop() };
    } catch (e) {
      return { skip: 'failed', kind, why: String((e && e.message) || e) };
    } finally {
      await rm(dir, { recursive: true, force: true }).catch(() => { });
    }
  });
}
```


<a id="srctemplatesjs"></a>
## `src/templates.js`

```js
/* ==================== قالب‌ها، داخلِ خودِ ورکر ====================
   قالب‌ها و پاره‌هایشان در زمانِ ساخت داخلِ باندل می‌نشینند، نه اینکه
   هنگامِ اجرا از ASSETS خوانده شوند.

   چرا: هر خواندن از ASSETS یک زیرْدرخواست است و ورکر در هر فراخوانی
   سقف دارد. پشتیبانِ همگانی هر دو قالب را می‌سازد، یعنی ۲ قالب + ۴۶
   پاره + ۱۲ فایلِ مشترک = ۶۰ زیرْدرخواست در یک فراخوانی — و از سقف
   می‌زد بیرون: «Too many subrequests by single Worker invocation».

   این‌طوری قالب‌ها صفر زیرْدرخواست خرج می‌کنند و مسئلهٔ «اولین اجرا
   بعدِ استقرار» هم ندارد، چون باندل خودش همان استقرار است.

   هر چه این‌جا نباشد، مثلِ قبل از ASSETS خوانده می‌شود؛ پس پاره‌ای
   که فردا اضافه شود صفحه را نمی‌شکند، فقط ارزان نیست. */

import p_aiassist from '../public/_t/p/aiassist.tpl';
import p_cellpop from '../public/_t/p/cellpop.tpl';
import p_colorcss from '../public/_t/p/colorcss.tpl';
import p_convert from '../public/_t/p/convert.tpl';
import p_dellock from '../public/_t/p/dellock.tpl';
import p_dayexport from '../public/_t/p/dayexport.tpl';
import p_dayjump from '../public/_t/p/dayjump.tpl';
import p_bell from '../public/_t/p/bell.tpl';
import p_bellcss from '../public/_t/p/bellcss.tpl';
import p_rowdrag from '../public/_t/p/rowdrag.tpl';
import p_rowdragcss from '../public/_t/p/rowdragcss.tpl';
import p_convertcss from '../public/_t/p/convertcss.tpl';
import p_cellpopcss from '../public/_t/p/cellpopcss.tpl';
import p_chartlib from '../public/_t/p/chartlib.tpl';
import p_charttone from '../public/_t/p/charttone.tpl';
import p_cloudpush from '../public/_t/p/cloudpush.tpl';
import p_cloudsync from '../public/_t/p/cloudsync.tpl';
import p_datepick from '../public/_t/p/datepick.tpl';
import p_datepickcss from '../public/_t/p/datepickcss.tpl';
import p_daycal from '../public/_t/p/daycal.tpl';
import p_daycalcss from '../public/_t/p/daycalcss.tpl';
import p_ktheme from '../public/_t/p/ktheme.tpl';
import p_kthemecss from '../public/_t/p/kthemecss.tpl';
import p_bkfile from '../public/_t/p/bkfile.tpl';
import p_navmore from '../public/_t/p/navmore.tpl';
import p_undo from '../public/_t/p/undo.tpl';
import p_undocss from '../public/_t/p/undocss.tpl';
import p_polishcss from '../public/_t/p/polishcss.tpl';
import p_tidycss from '../public/_t/p/tidycss.tpl';
import p_overdue from '../public/_t/p/overdue.tpl';
import p_overduecss from '../public/_t/p/overduecss.tpl';
import p_chartcfg from '../public/_t/p/chartcfg.tpl';
import p_chartcfgcss from '../public/_t/p/chartcfgcss.tpl';
import p_pace from '../public/_t/p/pace.tpl';
import p_pacecss from '../public/_t/p/pacecss.tpl';
import p_printany from '../public/_t/p/printany.tpl';
import p_printanycss from '../public/_t/p/printanycss.tpl';
import p_selchip from '../public/_t/p/selchip.tpl';
import p_selchipcss from '../public/_t/p/selchipcss.tpl';
import p_find from '../public/_t/p/find.tpl';
import p_findcss from '../public/_t/p/findcss.tpl';
import p_fadigits from '../public/_t/p/fadigits.tpl';
import p_tsort from '../public/_t/p/tsort.tpl';
import p_bulkadd from '../public/_t/p/bulkadd.tpl';
import p_ping from '../public/_t/p/ping.tpl';
import p_restore from '../public/_t/p/restore.tpl';
import p_restorecss from '../public/_t/p/restorecss.tpl';
import p_portcheck from '../public/_t/p/portcheck.tpl';
import p_portcheckcss from '../public/_t/p/portcheckcss.tpl';
import p_fasearch from '../public/_t/p/fasearch.tpl';
import p_snip from '../public/_t/p/snip.tpl';
import p_snipcss from '../public/_t/p/snipcss.tpl';
import p_runbook from '../public/_t/p/runbook.tpl';
import p_plural from '../public/_t/p/plural.tpl';
import p_iban from '../public/_t/p/iban.tpl';
import p_firstrun from '../public/_t/p/firstrun.tpl';
import p_firstruncss from '../public/_t/p/firstruncss.tpl';
import p_tblxlsx from '../public/_t/p/tblxlsx.tpl';
import p_tblxlsxcss from '../public/_t/p/tblxlsxcss.tpl';
import p_rates from '../public/_t/p/rates.tpl';
import p_ratescss from '../public/_t/p/ratescss.tpl';
import p_ratesview from '../public/_t/p/ratesview.tpl';
import p_ibanjs from '../public/_t/p/ibanjs.tpl';
import p_ibancss from '../public/_t/p/ibancss.tpl';
import p_zipper from '../public/_t/p/zipper.tpl';
import p_zipperjs from '../public/_t/p/zipperjs.tpl';
import p_zippercss from '../public/_t/p/zippercss.tpl';
import p_runbookcss from '../public/_t/p/runbookcss.tpl';
import p_ledger from '../public/_t/p/ledger.tpl';
import p_ledgers from '../public/_t/p/ledgers.tpl';
import p_ledgercss from '../public/_t/p/ledgercss.tpl';
import p_ledgerviews from '../public/_t/p/ledgerviews.tpl';
import p_study from '../public/_t/p/study.tpl';
import p_studycss from '../public/_t/p/studycss.tpl';
import p_studyview from '../public/_t/p/studyview.tpl';
import p_timepick from '../public/_t/p/timepick.tpl';
import p_timepickcss from '../public/_t/p/timepickcss.tpl';
import p_navicons from '../public/_t/p/navicons.tpl';
import p_scrollhint from '../public/_t/p/scrollhint.tpl';
import p_scrollhintcss from '../public/_t/p/scrollhintcss.tpl';
import p_navgrp from '../public/_t/p/navgrp.tpl';
import p_navgrpcss from '../public/_t/p/navgrpcss.tpl';
import p_subnet from '../public/_t/p/subnet.tpl';
import p_subnetcss from '../public/_t/p/subnetcss.tpl';
import p_health from '../public/_t/p/health.tpl';
import p_healthcss from '../public/_t/p/healthcss.tpl';
import p_systems from '../public/_t/p/systems.tpl';
import p_systemscss from '../public/_t/p/systemscss.tpl';
import p_pingcss from '../public/_t/p/pingcss.tpl';
import p_bulkaddcss from '../public/_t/p/bulkaddcss.tpl';
import p_tsortcss from '../public/_t/p/tsortcss.tpl';
import p_gatecss from '../public/_t/p/gatecss.tpl';
import p_gatejs from '../public/_t/p/gatejs.tpl';
import p_idb from '../public/_t/p/idb.tpl';
import p_jalali from '../public/_t/p/jalali.tpl';
import p_mobilecss from '../public/_t/p/mobilecss.tpl';
import p_navmobile from '../public/_t/p/navmobile.tpl';
import p_monthpop from '../public/_t/p/monthpop.tpl';
import p_navcss from '../public/_t/p/navcss.tpl';
import p_noautofill from '../public/_t/p/noautofill.tpl';
import p_pwa from '../public/_t/p/pwa.tpl';
import p_pwacss from '../public/_t/p/pwacss.tpl';
import p_attach from '../public/_t/p/attach.tpl';
import p_attachcss from '../public/_t/p/attachcss.tpl';
import p_rowsheet from '../public/_t/p/rowsheet.tpl';
import p_rowsheetcss from '../public/_t/p/rowsheetcss.tpl';
import p_remind from '../public/_t/p/remind.tpl';
import p_cal from '../public/_t/p/cal.tpl';
import p_calevt from '../public/_t/p/calevt.tpl';
import p_calevtcss from '../public/_t/p/calevtcss.tpl';
import p_news from '../public/_t/p/news.tpl';
import p_a11y from '../public/_t/p/a11y.tpl';
import p_demo from '../public/_t/p/demo.tpl';
import p_democss from '../public/_t/p/democss.tpl';
import p_monthcmp from '../public/_t/p/monthcmp.tpl';
import p_monthcmpcss from '../public/_t/p/monthcmpcss.tpl';
import p_party from '../public/_t/p/party.tpl';
import p_partycss from '../public/_t/p/partycss.tpl';
import p_readonly from '../public/_t/p/readonly.tpl';
import p_readonlycss from '../public/_t/p/readonlycss.tpl';
import p_digestlink from '../public/_t/p/digestlink.tpl';
import p_digestlinkcss from '../public/_t/p/digestlinkcss.tpl';
import p_tour from '../public/_t/p/tour.tpl';
import p_tourcss from '../public/_t/p/tourcss.tpl';
import p_notes from '../public/_t/p/notes.tpl';
import p_notescss from '../public/_t/p/notescss.tpl';
import p_daypick from '../public/_t/p/daypick.tpl';
import p_daypickcss from '../public/_t/p/daypickcss.tpl';
import p_newscss from '../public/_t/p/newscss.tpl';
import p_calcss from '../public/_t/p/calcss.tpl';
import p_report from '../public/_t/p/report.tpl';
import p_reportjs from '../public/_t/p/reportjs.tpl';
import p_settings from '../public/_t/p/settings.tpl';
import p_tablecss from '../public/_t/p/tablecss.tpl';
import p_theme from '../public/_t/p/theme.tpl';
import p_vault from '../public/_t/p/vault.tpl';
import p_xlsxmap from '../public/_t/p/xlsxmap.tpl';
import p_vaultcss from '../public/_t/p/vaultcss.tpl';
import p_themecss from '../public/_t/p/themecss.tpl';
import p_veeam from '../public/_t/p/veeam.tpl';
import p_veeamcss from '../public/_t/p/veeamcss.tpl';
import p_veeamjs from '../public/_t/p/veeamjs.tpl';
import p_monthpopjs from '../public/_t/p/monthpopjs.tpl';
import p_datetools from '../public/_t/p/datetools.tpl';
import p_untilwarn from '../public/_t/p/untilwarn.tpl';
import p_multifilter from '../public/_t/p/multifilter.tpl';
import p_chartboxcss from '../public/_t/p/chartboxcss.tpl';
import p_multifiltercss from '../public/_t/p/multifiltercss.tpl';
import p_mergemonths from '../public/_t/p/mergemonths.tpl';
import p_jalalicore from '../public/_t/p/jalalicore.tpl';
import p_jalalicore2 from '../public/_t/p/jalalicore2.tpl';
import p_bkdata from '../public/_t/p/bkdata.tpl';
import p_delbtncss from '../public/_t/p/delbtncss.tpl';
import p_rownote from '../public/_t/p/rownote.tpl';
import p_rownotecss from '../public/_t/p/rownotecss.tpl';
import p_updown from '../public/_t/p/updown.tpl';
import p_updowncss from '../public/_t/p/updowncss.tpl';

import t_it from '../public/_t/it.tpl';
import t_fin from '../public/_t/fin.tpl';
import t_admin from '../public/_t/admin.tpl';
import t_home from '../public/_t/home.tpl';

/* نامِ پاره → متنش. همان نامی که در {{PART:...}} می‌آید. */
export const PARTS = new Map([
  ['rownote', p_rownote],
  ['updown', p_updown],
  ['updowncss', p_updowncss],
  ['rownotecss', p_rownotecss],
  ['jalalicore', p_jalalicore],
  ['jalalicore2', p_jalalicore2],
  ['bkdata', p_bkdata],
  ['delbtncss', p_delbtncss],
  ['mergemonths', p_mergemonths],
  ['monthpopjs', p_monthpopjs],
  ['datetools', p_datetools],
  ['untilwarn', p_untilwarn],
  ['multifilter', p_multifilter],
  ['chartboxcss', p_chartboxcss],
  ['multifiltercss', p_multifiltercss],
  ['aiassist', p_aiassist],
  ['cellpop', p_cellpop],
  ['colorcss', p_colorcss],
  ['convert', p_convert],
  ['dellock', p_dellock],
  ['dayexport', p_dayexport],
  ['rowdrag', p_rowdrag],
  ['rowdragcss', p_rowdragcss],
  ['convertcss', p_convertcss],
  ['cellpopcss', p_cellpopcss],
  ['chartlib', p_chartlib],
  ['charttone', p_charttone],
  ['cloudpush', p_cloudpush],
  ['cloudsync', p_cloudsync],
  ['datepick', p_datepick],
  ['datepickcss', p_datepickcss],
  ['daycal', p_daycal],
  ['daycalcss', p_daycalcss],
  ['ktheme', p_ktheme],
  ['kthemecss', p_kthemecss],
  ['bkfile', p_bkfile],
  ['navmore', p_navmore],
  ['undo', p_undo],
  ['undocss', p_undocss],
  ['polishcss', p_polishcss],
  ['tidycss', p_tidycss],
  ['overdue', p_overdue],
  ['overduecss', p_overduecss],
  ['chartcfg', p_chartcfg],
  ['chartcfgcss', p_chartcfgcss],
  ['pace', p_pace],
  ['pacecss', p_pacecss],
  ['printany', p_printany],
  ['printanycss', p_printanycss],
  ['selchip', p_selchip],
  ['selchipcss', p_selchipcss],
  ['find', p_find],
  ['findcss', p_findcss],
  ['fadigits', p_fadigits],
  ['tsort', p_tsort],
  ['bulkadd', p_bulkadd],
  ['ping', p_ping],
  ['restore', p_restore],
  ['restorecss', p_restorecss],
  ['portcheck', p_portcheck],
  ['portcheckcss', p_portcheckcss],
  ['fasearch', p_fasearch],
  ['snip', p_snip],
  ['snipcss', p_snipcss],
  ['runbook', p_runbook],
  ['plural', p_plural],
  ['iban', p_iban],
  ['firstrun', p_firstrun],
  ['firstruncss', p_firstruncss],
  ['tblxlsx', p_tblxlsx],
  ['tblxlsxcss', p_tblxlsxcss],
  ['rates', p_rates],
  ['ratescss', p_ratescss],
  ['ratesview', p_ratesview],
  ['ibanjs', p_ibanjs],
  ['ibancss', p_ibancss],
  ['zipper', p_zipper],
  ['zipperjs', p_zipperjs],
  ['zippercss', p_zippercss],
  ['runbookcss', p_runbookcss],
  ['ledger', p_ledger],
  ['ledgers', p_ledgers],
  ['ledgercss', p_ledgercss],
  ['ledgerviews', p_ledgerviews],
  ['study', p_study],
  ['studycss', p_studycss],
  ['studyview', p_studyview],
  ['timepick', p_timepick],
  ['timepickcss', p_timepickcss],
  ['navicons', p_navicons],
  ['scrollhint', p_scrollhint],
  ['scrollhintcss', p_scrollhintcss],
  ['navgrp', p_navgrp],
  ['navgrpcss', p_navgrpcss],
  ['subnet', p_subnet],
  ['subnetcss', p_subnetcss],
  ['health', p_health],
  ['healthcss', p_healthcss],
  ['systems', p_systems],
  ['systemscss', p_systemscss],
  ['pingcss', p_pingcss],
  ['bulkaddcss', p_bulkaddcss],
  ['tsortcss', p_tsortcss],
  ['gatecss', p_gatecss],
  ['gatejs', p_gatejs],
  ['idb', p_idb],
  ['jalali', p_jalali],
  ['mobilecss', p_mobilecss],
  ['navmobile', p_navmobile],
  ['dayjump', p_dayjump],
  ['monthcmp', p_monthcmp],
  ['monthcmpcss', p_monthcmpcss],
  ['party', p_party],
  ['partycss', p_partycss],
  ['readonly', p_readonly],
  ['readonlycss', p_readonlycss],
  ['digestlink', p_digestlink],
  ['digestlinkcss', p_digestlinkcss],
  ['bell', p_bell],
  ['bellcss', p_bellcss],
  ['monthpop', p_monthpop],
  ['navcss', p_navcss],
  ['noautofill', p_noautofill],
  ['pwa', p_pwa],
  ['pwacss', p_pwacss],
  ['attach', p_attach],
  ['attachcss', p_attachcss],
  ['rowsheet', p_rowsheet],
  ['rowsheetcss', p_rowsheetcss],
  ['remind', p_remind],
  ['cal', p_cal],
  ['calevt', p_calevt],
  ['calevtcss', p_calevtcss],
  ['news', p_news],
  ['a11y', p_a11y],
  ['demo', p_demo],
  ['democss', p_democss],
  ['tour', p_tour],
  ['tourcss', p_tourcss],
  ['notes', p_notes],
  ['notescss', p_notescss],
  ['daypick', p_daypick],
  ['daypickcss', p_daypickcss],
  ['newscss', p_newscss],
  ['calcss', p_calcss],
  ['report', p_report],
  ['reportjs', p_reportjs],
  ['settings', p_settings],
  ['tablecss', p_tablecss],
  ['theme', p_theme],
  ['vault', p_vault],
  ['xlsxmap', p_xlsxmap],
  ['vaultcss', p_vaultcss],
  ['themecss', p_themecss],
  ['veeam', p_veeam],
  ['veeamcss', p_veeamcss],
  ['veeamjs', p_veeamjs],
]);

/* مسیرِ قالب → متنش، با همان مسیری که renderPanelPage می‌سازد. */
export const PAGES = new Map([
  ['/_t/it.tpl', t_it],
  ['/_t/fin.tpl', t_fin],
  ['/_t/admin.tpl', t_admin],
  ['/_t/home.tpl', t_home],
]);
```


<a id="srcveeamjs"></a>
## `src/veeam.js`

```js
/* نتیجهٔ هر جابِ Veeam، از روی اجراهایش
   =================================================================
   این کار تا امروز روی خودِ ویندوزِ کنارِ Veeam انجام می‌شد، داخلِ
   veeam-push.ps1. و همان‌جا بود که دو بار اشتباه درآمد — چون هر
   اصلاح، یعنی کسی باید می‌رفت سرِ آن ویندوز، فایل را عوض می‌کرد و
   دستی اجرا می‌کرد. تا آن لحظه، کارتابل عددِ غلط را نشان می‌داد.

   پس منطق آمد این‌جا. اسکریپت فقط آن‌چه Veeam می‌گوید را خام
   می‌فرستد — جاب‌ها و اجراها — و تصمیم با سرور است. از این به بعد هر
   اصلاحی با یک `update.sh` روی خودِ سرور پخش می‌شود و دستِ هیچ‌کس به
   آن ویندوز نمی‌خورد.

   قاعده، در یک جمله: نتیجهٔ یک جاب، نتیجهٔ همان اجرایی است که آخر از
   همه تمام شده. سه تله در همین یک جمله هست و هر سه را یک بار خورده‌ایم:

   یک) Veeam اجرای معمولی را با پسوندِ نوعِ بکاپ می‌نامد — «Once a Day
   (Incremental)» — ولی «تلاشِ دوباره» را با نامِ خالیِ جاب. اگر اول
   نامِ دقیق را امتحان کنی و همان‌جا بایستی، تلاشِ دوبارهٔ دو روزِ پیش
   اجرای موفقِ دیشب را کنار می‌زند.

   دو) اجرایی که هنوز تمام نشده نتیجه ندارد. اگر «تازه‌تر» را با زمانِ
   شروع بسنجی، همان اجرای در حالِ انجام برنده می‌شود و ستونِ نتیجه
   خالی (یا بدتر، قرمز) می‌شود.

   سه) پسوند باید پرانتزِ خودِ Veeam باشد، نه هر چیزی. وگرنه جابِ
   «Backup» اجرای جابِ «Backup Copy» را به تن می‌کند. */

/* آیا این اجرا، اجرای این جاب است؟ */
export function sessionOfJob(session, jobName) {
  const sn = String((session && session.name) || '');
  const jn = String(jobName || '');
  if (!sn || !jn) return false;
  if (sn === jn) return true;
  if (sn.length <= jn.length) return false;
  if (sn.slice(0, jn.length).toLowerCase() !== jn.toLowerCase()) return false;
  return /^\s*\(.+\)\s*$/.test(sn.slice(jn.length));
}

/* «None» نتیجه نیست، نبودنِ نتیجه است: Veeam تا پایانِ اجرا همین را
   می‌نویسد. */
const verdict = s => {
  const r = String((s && s.result) || '').trim();
  return r.toLowerCase() === 'none' ? '' : r;
};
const finished = s => !!(s && String(s.end || '').trim() && verdict(s));
const stamp = s => String((s && (s.end || s.start)) || '');

/* تمام‌شده همیشه بر نیمه‌کاره مقدم است؛ بینِ دو تمام‌شده، آن‌که دیرتر
   تمام شده. زمان‌ها «yyyy-MM-dd HH:mm» هستند، پس مقایسهٔ رشته‌ای همان
   مقایسهٔ زمانی است. */
function newer(a, b) {
  if (!a) return true;
  const fa = finished(a), fb = finished(b);
  if (fa !== fb) return fb;
  return stamp(b) > stamp(a);
}

export function bestSession(sessions, job) {
  let best = null;
  const jid = String((job && job.id) || '');
  if (jid) {
    for (const s of sessions)
      if (String(s.jobId || '') === jid && newer(best, s)) best = s;
    if (best) return best;
  }
  const jn = String((job && job.name) || '');
  for (const s of sessions) if (sessionOfJob(s, jn) && newer(best, s)) best = s;
  return best;
}

/* جاب‌ها با نتیجه‌ای که از اجراهایشان درمی‌آید. آن‌چه اسکریپت خودش
   حساب کرده بود دور ریخته می‌شود — نه از بی‌اعتمادی، بلکه چون آن
   نسخه روی ویندوزِ مشتری قفل است و این یکی با هر استقرار تازه می‌شود.
   اگر هیچ اجرایی پیدا نشد، هرچه اسکریپت گفته بود می‌ماند. */
export function withSessionResults(jobs, sessions) {
  if (!Array.isArray(jobs) || !Array.isArray(sessions) || !sessions.length) return jobs;
  return jobs.map(j => {
    const s = bestSession(sessions, j);
    if (!s) return j;
    /* پیامِ همان اجرا مقدم است — چون نتیجه هم از همان اجرا آمده. ولی
       اگر آن اجرا پیامی نداشت، پیامی که اسکریپت برای خودِ جاب فرستاده
       دور ریخته نمی‌شود: نداشتنِ پیام دلیلِ پاک کردنِ پیامِ موجود
       نیست. */
    const msg = String(s.message || '').trim() || String(j.message || '').trim();
    return Object.assign({}, j, {
      result: verdict(s) || j.result || '',
      state: String(s.state || j.state || ''),
      last: String(s.start || j.last || ''),
      /* پیامی که فقط خودِ نتیجه را تکرار می‌کند حرفی ندارد */
      message: (msg && msg.toLowerCase() !== verdict(s).toLowerCase()) ? msg : '',
      /* نتیجه از کدام اجرا آمده. وقتی کنسولِ Veeam چیزی می‌گوید و این
         ستون چیزِ دیگری، اولین پرسش همیشه همین است. */
      via: String(s.name || '')
    });
  });
}
```


<a id="srcviewsharejs"></a>
## `src/viewshare.js`

```js
/* اشتراکِ یک بخشِ کارتابل با یک گروه
   =================================================================
   بخشِ مشترک (shared.js) جدولی است که ادمین از صفر می‌سازد و هیچ‌کس
   مالکش نیست. این‌جا چیزِ دیگری است: سیامک «سرورها و بکاپ» را که
   بخشِ خودِ کارتابلِ خودش است، با گروهِ «احیا › فنی» به اشتراک
   می‌گذارد. دادهٔ همان یکی است — همان ردیف‌هایی که خودش می‌بیند —
   نه رونوشتی که از فردا با آن درمی‌رود.

   سه تصمیم که عمدی‌اند:

   ۱. اشتراک را فقط ادمین از پنل می‌سازد. کاربر نمی‌تواند بخشی از
      کارتابلش را خودش بدهد یا پس بگیرد؛ وگرنه معلوم نیست چه کسی چه
      چیزی را می‌بیند، و دسترسی‌ای که معلوم نباشد دسترسیِ درستی نیست.

   ۲. گیرنده یک گروه است، نه یک نفر. هر کس به گروه اضافه شود همان
      لحظه بخش را می‌گیرد و هر کس برداشته شود دستش کوتاه می‌شود —
      همان قاعدهٔ orgs.js، نه یک فهرستِ دومِ موازی.

   ۳. دادهٔ بخش جابه‌جا نمی‌شود. هر خواندن و نوشتن روی همان کلیدِ
      کارتابلِ مالک انجام می‌شود. پس مالک در صفحهٔ خودش همان چیزی را
      می‌بیند که عضوِ گروه نوشته، بدونِ هیچ هم‌گام‌سازیِ جداگانه.

   مثل shared.js و orgs.js از kartabl.js چیزی وارد نمی‌شود تا حلقهٔ
   import درست نشود: این فایل فقط با عکسِ دادهٔ `{state, db}` کار
   می‌کند و خواندن و نوشتنش کارِ صدازننده است. */

const all = async (env, sql, ...b) => (await env.DB.prepare(sql).bind(...b).all()).results || [];
const one = async (env, sql, ...b) => await env.DB.prepare(sql).bind(...b).first();

let ready = false;
export async function ensureViewShares(env) {
  if (ready) return;
  try {
    await env.DB.batch([
      env.DB.prepare(`CREATE TABLE IF NOT EXISTS view_shares (
        id      TEXT PRIMARY KEY,
        owner   TEXT NOT NULL DEFAULT '',
        view    TEXT NOT NULL DEFAULT '',
        org     TEXT NOT NULL DEFAULT '',
        w       INTEGER NOT NULL DEFAULT 0,
        created INTEGER NOT NULL DEFAULT 0
      )`),
      /* یک بخش از یک کارتابل، یک بار به یک گروه. دو ردیفِ تکراری
         یعنی یک گروه دو تا از همان جدول در نوارش می‌بیند. */
      env.DB.prepare('CREATE UNIQUE INDEX IF NOT EXISTS view_shares_u ON view_shares(owner, view, org)'),
      env.DB.prepare('CREATE INDEX IF NOT EXISTS view_shares_org ON view_shares(org)')
    ]);
    ready = true;
  } catch (e) { /* مسیرها خودشان خطا می‌دهند */ }
}

/* ---------- کدام بخش‌ها اشتراکی می‌شوند ----------
   هر بخشِ داده‌دارِ کارتابل. داشبورد و گزارش‌ساز و تبدیل این‌جا
   نیستند: آن‌ها جدولِ خودشان را ندارند و از همین داده‌ها ساخته
   می‌شوند. «دیتای شخصی» هم عمداً نیست — کلیدش روی سرور نیست و
   هیچ‌کس جز خودش نمی‌تواند بازش کند، حتی ادمین.

   `src` می‌گوید داده در `state` است یا `db`، و `path` نامِ آرایه.
   ستون‌ها همان ستون‌های جدولِ خودِ کارتابل‌اند تا عضوِ گروه همان
   چیزی را ببیند که مالک می‌بیند. */

const STATUS   = ['انجام نشده', 'در حال انجام', 'انجام شد'];
const PRIORITY = ['بالا', 'متوسط', 'پایین'];
const PARTY_TYPES = ['مشتری', 'تامین‌کننده'];
const INVOICE_STATUS = ['پرداخت‌شده', 'جزئی', 'معوق'];
const PAYMENT_METHODS = ['نقدی', 'کارت بانکی', 'چک', 'انتقال بانکی'];
const SOURCE_USE_TYPES = ['منبع', 'مصرف'];
const EXPENSE_CATEGORIES = ['اجاره', 'حقوق و دستمزد', 'قبوض (آب/برق/گاز/تلفن)',
  'نرم‌افزار و لایسنس', 'تجهیزات و تعمیرات', 'حمل‌ونقل', 'بازاریابی و تبلیغات',
  'مالیات و بیمه', 'متفرقه'];

export const SHAREABLE = {
  /* --- هر دو قالب --- */
  checklist: {
    kinds: ['it', 'fin', 'gen'], label: 'چک‌لیست ماهانه', icon: 'i-done',
    src: 'state', path: 'tasks', month: true,
    cols: [
      { k: 'category', t: 'دسته‌بندی', kind: 'text' },
      { k: 'task',     t: 'وظیفه',     kind: 'text' },
      { k: 'owner',    t: 'مسئول',     kind: 'text' },
      { k: 'deadline', t: 'مهلت (روز از ماه)', kind: 'num' },
      { k: 'status',   t: 'وضعیت',     kind: 'pick', opts: STATUS },
      { k: 'priority', t: 'اولویت',    kind: 'pick', opts: PRIORITY }
    ]
  },
  daily: {
    kinds: ['it', 'fin', 'gen'], label: 'برنامه روزانه', icon: 'i-cal',
    src: 'state', path: 'days', month: true,
    cols: [
      { k: 'createdDate', t: 'تاریخ',       kind: 'date', edit: 'never' },
      { k: 'main',        t: 'وظایف اصلی',  kind: 'text' },
      { k: 'meet',        t: 'توضیحات',     kind: 'text' },
      { k: 'company',     t: 'طرف‌حساب',    kind: 'text' },
      { k: 'status',      t: 'وضعیت',       kind: 'pick', opts: STATUS }
    ]
  },

  /* --- قالبِ IT --- */
  servers: {
    kinds: ['it', 'gen'], label: 'سرورها و بکاپ', icon: 'i-monitor',
    src: 'db', path: 'vm',
    cols: [
      { k: 'server',         t: 'نام سرور',          kind: 'text' },
      { k: 'location',       t: 'IP/محل',            kind: 'text' },
      { k: 'sizeUsed',       t: 'حجم vbk (GB)',      kind: 'num' },
      { k: 'sizeVib',        t: 'حجم vib (GB)',      kind: 'num' },
      { k: 'schedule',       t: 'زمان‌بندی',         kind: 'text' },
      { k: 'lastRestore',    t: 'آخرین ری‌استور',    kind: 'date' },
      { k: 'lastFullBackup', t: 'آخرین بکاپ کامل',   kind: 'date' },
      { k: 'storage',        t: 'محل ذخیره',         kind: 'text' }
    ]
  },
  /* نشانی‌های پینگ: جدولِ خودِ صفحه است و در state می‌نشیند، پس مثلِ
     بقیه به اشتراک می‌رود. */
  ping: {
    kinds: ['it', 'fin', 'gen'], label: 'پینگ دستگاه‌ها', icon: 'i-wifi',
    src: 'state', path: 'pingHosts',
    cols: [
      { k: 'name', t: 'نام',   kind: 'text' },
      { k: 'host', t: 'نشانی', kind: 'text' },
      { k: 'port', t: 'پورت',  kind: 'num' }
    ]
  },

  /* رانبوک‌ها و اسکریپت‌خانه: این‌ها هم در state می‌نشینند. گام‌های
     رانبوک آرایه‌اند و در جدولِ بیننده جا نمی‌شوند، پس فقط عنوان و
     دسته‌اش می‌رود — خودِ گام‌ها مالِ کسی است که کار را می‌کند. */
  runbooks: {
    kinds: ['it', 'gen'], label: 'رانبوک‌ها', icon: 'i-book',
    src: 'state', path: 'runbooks',
    cols: [
      { k: 't',   t: 'عنوان', kind: 'text' },
      { k: 'tag', t: 'دسته',  kind: 'text' }
    ]
  },

  snippets: {
    kinds: ['it', 'gen'], label: 'اسکریپت‌خانه', icon: 'i-term',
    src: 'state', path: 'snippets',
    cols: [
      { k: 't',    t: 'عنوان', kind: 'text' },
      { k: 'tag',  t: 'دسته',  kind: 'text' },
      { k: 'body', t: 'دستور', kind: 'text' }
    ]
  },

  /* سیستم‌ها: جدولِ خودِ صفحه است و در state می‌نشیند. */
  systems: {
    kinds: ['it', 'gen'], label: 'سیستم‌ها', icon: 'i-monitor',
    src: 'state', path: 'systems',
    cols: [
      { k: 'person', t: 'شخص',          kind: 'text' },
      { k: 'user',   t: 'یوزر',         kind: 'text' },
      { k: 'name',   t: 'اسمِ سیستم',   kind: 'text' },
      { k: 'email',  t: 'ایمیل',        kind: 'text' },
      { k: 'ip',     t: 'آی‌پی',        kind: 'text' },
      { k: 'cpu',    t: 'مدلِ پردازنده', kind: 'text' },
      { k: 'ram',    t: 'رم (GB)',      kind: 'num'  }
    ]
  },

  mvpn: {
    kinds: ['it', 'gen'], label: 'سرویس MVPN', icon: 'i-phone',
    src: 'db', path: 'lines',
    cols: [
      { k: 'phone', t: 'شماره',  kind: 'text' },
      { k: 'owner', t: 'مالک',   kind: 'text' },
      { k: 'stage', t: 'وضعیت',  kind: 'text' },
      { k: 'ext',   t: 'داخلی',  kind: 'text' },
      { k: 'plan',  t: 'طرح',    kind: 'text' }
    ]
  },
  companies: {
    kinds: ['it', 'gen'], label: 'شرکت‌ها', icon: 'i-building',
    /* این یکی آرایه نیست: نقشه‌ای است از نامِ شرکت به فهرستِ
       مراجعه‌ها. برای نمایش صاف می‌شود و برای نوشتن از نو نقشه
       می‌شود — نامِ شرکت خودش یک ستون است. */
    src: 'db', path: 'companies', shape: 'map', mapKey: 'company',
    cols: [
      { k: 'company', t: 'شرکت',   kind: 'text' },
      { k: 'dateStr', t: 'تاریخ',  kind: 'date' },
      { k: 'time',    t: 'ساعت',   kind: 'text' },
      { k: 'type',    t: 'نوع',    kind: 'text' }
    ]
  },

  /* --- قالبِ مالی --- */
  invoices: {
    kinds: ['fin'], label: 'سررسید اسناد دریافتنی', icon: 'i-receipt',
    src: 'db', path: 'invoices',
    cols: [
      { k: 'invoiceNo',  t: 'شماره فاکتور', kind: 'text' },
      { k: 'customer',   t: 'مشتری',        kind: 'text' },
      { k: 'date',       t: 'تاریخ',        kind: 'date' },
      { k: 'dueDate',    t: 'سررسید',       kind: 'date' },
      { k: 'amount',     t: 'مبلغ کل',      kind: 'money' },
      { k: 'paid',       t: 'پرداخت‌شده',   kind: 'money' },
      { k: 'status',     t: 'وضعیت',        kind: 'pick', opts: INVOICE_STATUS },
      { k: 'enteredBy',  t: 'واردکننده',    kind: 'text' }
    ]
  },
  payables: {
    kinds: ['fin'], label: 'بدهی‌ها و پرداخت‌ها', icon: 'i-card',
    src: 'db', path: 'payables',
    cols: [
      { k: 'beneficiary', t: 'ذینفع/تامین‌کننده', kind: 'text' },
      { k: 'project',     t: 'پروژه',             kind: 'text' },
      { k: 'dueDate',     t: 'تاریخ سررسید',      kind: 'date' },
      { k: 'subject',     t: 'موضوع',             kind: 'text' },
      { k: 'amount',      t: 'مبلغ',              kind: 'money' },
      { k: 'enteredBy',   t: 'واردکننده',         kind: 'text' }
    ]
  },
  payablenotes: {
    kinds: ['fin'], label: 'اسناد پرداختنی', icon: 'i-file',
    src: 'db', path: 'payableNotes',
    cols: [
      { k: 'checkNo',     t: 'شماره چک',        kind: 'text' },
      { k: 'dueDate',     t: 'تاریخ سررسید چک', kind: 'date' },
      { k: 'amount',      t: 'مبلغ',            kind: 'money' },
      { k: 'beneficiary', t: 'ذینفع',           kind: 'text' },
      { k: 'subject',     t: 'موضوع',           kind: 'text' },
      { k: 'enteredBy',   t: 'واردکننده',       kind: 'text' }
    ]
  },
  receivablenotes: {
    kinds: ['fin'], label: 'اسناد دریافتنی', icon: 'i-file',
    src: 'db', path: 'receivableNotes',
    cols: [
      { k: 'checkNo',   t: 'شماره چک',        kind: 'text' },
      { k: 'dueDate',   t: 'تاریخ سررسید چک', kind: 'date' },
      { k: 'amount',    t: 'مبلغ',            kind: 'money' },
      { k: 'buyer',     t: 'خریدار',          kind: 'text' },
      { k: 'subject',   t: 'موضوع',           kind: 'text' },
      { k: 'enteredBy', t: 'واردکننده',       kind: 'text' }
    ]
  },
  expenses: {
    kinds: ['fin'], label: 'منابع و مصارف', icon: 'i-calc',
    src: 'db', path: 'expenses',
    cols: [
      { k: 'date',          t: 'تاریخ',       kind: 'date' },
      { k: 'type',          t: 'نوع',         kind: 'pick', opts: SOURCE_USE_TYPES },
      { k: 'category',      t: 'دسته‌بندی',   kind: 'pick', opts: EXPENSE_CATEGORIES },
      { k: 'description',   t: 'شرح',         kind: 'text' },
      { k: 'amount',        t: 'مبلغ',        kind: 'money' },
      { k: 'paymentMethod', t: 'روش پرداخت',  kind: 'pick', opts: PAYMENT_METHODS },
      { k: 'enteredBy',     t: 'واردکننده',   kind: 'text' }
    ]
  },
  bank: {
    kinds: ['fin'], label: 'حساب‌های بانکی', icon: 'i-bank',
    src: 'db', path: 'bank',
    cols: [
      { k: 'accountName',   t: 'نام حساب',    kind: 'text' },
      { k: 'bank',          t: 'بانک',        kind: 'text' },
      { k: 'accountNumber', t: 'شماره حساب',  kind: 'text' },
      { k: 'balance',       t: 'موجودی',      kind: 'money' },
      { k: 'note',          t: 'یادداشت',     kind: 'text' },
      { k: 'enteredBy',     t: 'واردکننده',   kind: 'text' }
    ]
  },
  budget: {
    kinds: ['fin'], label: 'بودجه‌بندی ماهانه', icon: 'i-scale',
    src: 'db', path: 'budget',
    cols: [
      { k: 'period',       t: 'دوره',          kind: 'text' },
      { k: 'category',     t: 'دسته‌بندی',     kind: 'text' },
      { k: 'budgetAmount', t: 'بودجه',         kind: 'money' },
      { k: 'actualAmount', t: 'هزینهٔ واقعی',  kind: 'money' },
      { k: 'enteredBy',    t: 'واردکننده',     kind: 'text' }
    ]
  },
  parties: {
    kinds: ['fin'], label: 'طرف‌حساب‌ها', icon: 'i-users',
    src: 'db', path: 'parties',
    cols: [
      { k: 'name',      t: 'نام',          kind: 'text' },
      { k: 'type',      t: 'نوع',          kind: 'pick', opts: PARTY_TYPES },
      { k: 'phone',     t: 'تلفن',         kind: 'text' },
      { k: 'contact',   t: 'مسئول تماس',   kind: 'text' },
      { k: 'note',      t: 'یادداشت',      kind: 'text' },
      { k: 'enteredBy', t: 'واردکننده',    kind: 'text' }
    ]
  },

  /* --- دفترهای مشترکِ هر دو قالب ---
     هر هفت‌تا یک موتور دارند (public/_t/p/ledger.tpl) و داده‌شان یک
     آرایهٔ ساده در state است، پس اشتراکشان همان قاعدهٔ سیستم‌ها و
     رانبوک‌هاست. کلیدِ این‌ها عمداً همان شناسهٔ نماست («vpn» نه
     «vpns»)، چون shareableFor همین را با فهرستِ بسته‌ها می‌سنجد. */
  vpn: {
    kinds: ['it', 'gen'], label: 'وی‌پی‌ان‌های سازمان', icon: 'i-vpn',
    src: 'state', path: 'vpns',
    cols: [
      { k: 'name', t: 'نام یا کاربرد', kind: 'text' },
      { k: 'kind', t: 'نوع',           kind: 'pick',
        opts: ['IPsec', 'L2TP/IPsec', 'OpenVPN', 'WireGuard', 'SSL-VPN',
               'AnyConnect', 'SSTP', 'PPTP', 'دیگر'] },
      { k: 'host', t: 'سرور یا دامنه', kind: 'text' },
      { k: 'user', t: 'کاربر',         kind: 'text' },
      { k: 'who',  t: 'برای کی',       kind: 'text' },
      { k: 'co',   t: 'شرکت یا شعبه',  kind: 'text' },
      { k: 'to',   t: 'انقضا',         kind: 'date' },
      { k: 'st',   t: 'وضعیت',         kind: 'pick', opts: ['فعال', 'غیرفعال', 'آزمایشی'] }
    ]
  },

  contracts: {
    kinds: ['it', 'fin', 'gen'], label: 'قراردادها', icon: 'i-file',
    src: 'state', path: 'contracts',
    cols: [
      { k: 'party',  t: 'طرفِ قرارداد', kind: 'text' },
      { k: 'subj',   t: 'موضوع',        kind: 'text' },
      { k: 'no',     t: 'شماره',        kind: 'text' },
      { k: 'amount', t: 'مبلغ',         kind: 'money' },
      { k: 'st',     t: 'وضعیت',        kind: 'pick',
        opts: ['جاری', 'در دستِ امضا', 'تمدید شده', 'پایان‌یافته', 'لغو شده'] },
      { k: 'owner',  t: 'مسئول',        kind: 'text' }
    ]
  },

  vendors: {
    kinds: ['it', 'fin', 'gen'], label: 'تأمین‌کننده‌ها', icon: 'i-users',
    src: 'state', path: 'vendors',
    cols: [
      { k: 'name',    t: 'نام',       kind: 'text' },
      { k: 'field',   t: 'زمینه',     kind: 'text' },
      { k: 'contact', t: 'شخصِ رابط', kind: 'text' },
      { k: 'tel',     t: 'تلفن',      kind: 'text' },
      { k: 'email',   t: 'ایمیل',     kind: 'text' },
      { k: 'city',    t: 'شهر',       kind: 'text' },
      { k: 'grade',   t: 'درجه',      kind: 'pick', opts: ['الف', 'ب', 'ج'] },
      { k: 'st',      t: 'وضعیت',     kind: 'pick', opts: ['فعال', 'آزمایشی', 'کنار گذاشته'] }
    ]
  },

  assets: {
    kinds: ['it', 'fin', 'gen'], label: 'دارایی‌ها و امانت', icon: 'i-box',
    src: 'state', path: 'assets',
    cols: [
      { k: 'item',   t: 'دارایی',      kind: 'text' },
      { k: 'sn',     t: 'کد / سریال',  kind: 'text' },
      { k: 'holder', t: 'دستِ کی',     kind: 'text' },
      { k: 'dept',   t: 'واحد',        kind: 'text' },
      { k: 'given',  t: 'تحویل',       kind: 'date' },
      { k: 'back',   t: 'موعدِ تسویه', kind: 'date' },
      { k: 'st',     t: 'وضعیت',       kind: 'pick',
        opts: ['دستِ کاربر', 'در انبار', 'در تعمیر', 'مرجوع شد', 'از رده خارج'] }
    ]
  },

  meetings: {
    kinds: ['it', 'fin', 'gen'], label: 'جلسات و صورت‌جلسه', icon: 'i-talk',
    src: 'state', path: 'meetings',
    cols: [
      { k: 'subj',  t: 'موضوع',        kind: 'text' },
      { k: 'date',  t: 'تاریخ',        kind: 'date' },
      { k: 'time',  t: 'ساعت',         kind: 'text' },
      { k: 'who',   t: 'حاضران',       kind: 'text' },
      { k: 'owner', t: 'پیگیری با',    kind: 'text' },
      { k: 'due',   t: 'موعدِ پیگیری', kind: 'date' },
      { k: 'st',    t: 'وضعیت',        kind: 'pick', opts: ['در پیش', 'برگزار شد', 'لغو شد'] }
    ]
  },

  training: {
    kinds: ['it', 'fin', 'gen'], label: 'آموزش', icon: 'i-cap',
    src: 'state', path: 'training',
    cols: [
      { k: 'title', t: 'دوره',          kind: 'text' },
      { k: 'by',    t: 'مدرس یا مرجع',  kind: 'text' },
      { k: 'who',   t: 'شرکت‌کننده',   kind: 'text' },
      { k: 'date',  t: 'تاریخ',         kind: 'date' },
      { k: 'hrs',   t: 'ساعت',          kind: 'num' },
      { k: 'st',    t: 'وضعیت',         kind: 'pick',
        opts: ['برنامه‌ریزی‌شده', 'برگزار شد', 'لغو شد'] },
      { k: 'cert',  t: 'گواهی',         kind: 'pick', opts: ['دارد', 'ندارد'] }
    ]
  },

  feedback: {
    kinds: ['it', 'fin', 'gen'], label: 'بازخوردها', icon: 'i-chat',
    src: 'state', path: 'feedback',
    cols: [
      { k: 'from',  t: 'از طرفِ', kind: 'text' },
      { k: 'cat',   t: 'دسته',    kind: 'pick',
        opts: ['شکایت', 'پیشنهاد', 'تشکر', 'گزارشِ خطا'] },
      { k: 'subj',  t: 'موضوع',   kind: 'text' },
      { k: 'date',  t: 'تاریخ',   kind: 'date' },
      { k: 'pr',    t: 'اولویت',  kind: 'pick', opts: ['بالا', 'متوسط', 'پایین'] },
      { k: 'st',    t: 'وضعیت',   kind: 'pick', opts: ['باز', 'در بررسی', 'بسته'] },
      { k: 'owner', t: 'مسئول',   kind: 'text' }
    ]
  }
};

/* بخش‌هایی که این کارتابل دارد — برای فهرستِ بازشویِ پنل.

   تا دیروز فقط نوعِ کارتابل سنجیده می‌شد، یعنی فهرست برای هر دو
   کارتابلِ فنی یکی بود. ولی بخش‌ها برای هر کس جداگانه باز و بسته
   می‌شوند: کسی که «سرویس MVPN» را ندارد، نباید در فهرستِ اشتراکش
   دیده شود — ادمین انتخابش می‌کرد و سرور رد می‌کرد، بی‌آنکه معلوم
   شود چرا.

   `off` همان فهرستِ بسته‌های خودِ کارتابل است («view:mvpn» و مانندش).
   چک‌لیست و برنامهٔ روزانه در آن نیستند، چون ستون‌فقراتِ کارتابل‌اند و
   بسته نمی‌شوند. */
export function shareableFor(kind, off) {
  const k = String(kind || '');
  const shut = new Set((Array.isArray(off) ? off : [])
    .filter(f => typeof f === 'string' && f.indexOf('view:') === 0)
    .map(f => f.slice(5)));
  return Object.entries(SHAREABLE)
    .filter(([, s]) => s.kinds.includes(k))
    .map(([id, s]) => ({ id, label: s.label, icon: s.icon, shut: shut.has(id) }));
}

export const specOf = view => SHAREABLE[String(view || '')] || null;

/* ---------- خواندن ---------- */

export async function viewShareRows(env) {
  await ensureViewShares(env);
  try {
    return await all(env, 'SELECT * FROM view_shares ORDER BY created, id');
  } catch (e) { return []; }
}

export async function viewShareById(env, id) {
  await ensureViewShares(env);
  try { return await one(env, 'SELECT * FROM view_shares WHERE id=?', String(id || '')); }
  catch (e) { return null; }
}

/* اشتراک‌هایی که این کارتابل باید ببیند: عضوِ گروه باشد و خودش مالک
   نباشد. مالک بخشش را در جای همیشگی‌اش دارد؛ یک نسخهٔ دومش در نوار،
   فقط آدم را سر کار می‌گذارد. */
export async function sharesFor(env, slug, orgIds) {
  await ensureViewShares(env);
  const me = String(slug || '');
  const orgs = (orgIds || []).map(String).filter(Boolean);
  if (!me || !orgs.length) return [];
  try {
    const rows = await all(env,
      'SELECT * FROM view_shares WHERE org IN (' + orgs.map(() => '?').join(',') + ') AND owner<>?',
      ...orgs, me);
    return rows.filter(r => specOf(r.view));
  } catch (e) { return []; }
}

/* ---------- نوشتنِ خودِ اشتراک (فقط ادمین) ---------- */

const ID_RE = /^[a-z0-9]{6,16}$/;
const newId = () => {
  const a = 'abcdefghijklmnopqrstuvwxyz0123456789';
  const b = crypto.getRandomValues(new Uint8Array(10));
  let s = '';
  for (const x of b) s += a[x % a.length];
  return s;
};

/* `kinds` نقشه‌ای است از نامِ کارتابل به قالبش. فهرستِ نام‌ها تنها
   کافی نبود: بخشِ «حساب‌های بانکی» را می‌شد به کارتابلِ فنی بست و
   هیچ‌کس نمی‌فهمید، چون آن کارتابل اصلاً چنین بخشی ندارد — عضوِ گروه
   یک جدولِ همیشه‌خالی می‌دید. */
export async function saveViewShare(env, body, kinds, knownOrgs) {
  await ensureViewShares(env);
  const id = String(body.id || '').trim();
  if (id && !ID_RE.test(id)) return { error: 'شناسهٔ اشتراک درست نیست.' };

  const owner = String(body.owner || '').trim().toLowerCase();
  const kind = kinds ? kinds[owner] : undefined;
  if (!owner || kind === undefined) return { error: 'کارتابلِ صاحبِ بخش را انتخاب کنید.' };

  const view = String(body.view || '').trim();
  const spec = specOf(view);
  if (!spec) return { error: 'این بخش اشتراکی نمی‌شود.' };
  if (!spec.kinds.includes(kind))
    return { error: 'کارتابلِ «' + owner + '» بخشی به نامِ «' + spec.label + '» ندارد.' };

  const org = String(body.org || '').trim();
  if (!org || !knownOrgs.includes(org)) return { error: 'گروهِ گیرنده را انتخاب کنید.' };

  const w = body.w ? 1 : 0;

  /* ادمین یک بخش را دو بار به یک گروه نمی‌دهد. اگر دوباره داد، همان
     ردیفِ قبلی است که دسترسی‌اش عوض می‌شود — نه یک ردیفِ دوم. */
  try {
    await env.DB.prepare(
      `INSERT INTO view_shares(id,owner,view,org,w,created) VALUES(?,?,?,?,?,?)
       ON CONFLICT(owner,view,org) DO UPDATE SET w=excluded.w`
    ).bind(id || newId(), owner, view, org, w, Date.now()).run();
  } catch (e) { return { error: 'ذخیره نشد: ' + (e && e.message || e) }; }

  const row = await one(env, 'SELECT id FROM view_shares WHERE owner=? AND view=? AND org=?',
                        owner, view, org);
  return { ok: true, id: row ? row.id : (id || '') };
}

export async function dropViewShare(env, id) {
  await ensureViewShares(env);
  try { await env.DB.prepare('DELETE FROM view_shares WHERE id=?').bind(String(id || '')).run(); }
  catch (e) { return { error: 'پاک نشد.' }; }
  return { ok: true };
}

/* ---------- داده: خواندن و نوشتنِ آرایهٔ بخش ----------
   هر دو تابع روی عکسِ `{state, db}` کار می‌کنند. چیزی را خودشان
   ذخیره نمی‌کنند؛ صدازننده با saveKartabl و baseRev می‌نویسد تا اگر
   مالک همان لحظه داشت چیزی عوض می‌کرد، نوشتن رویش نرود. */

const cleanStr = (v, n) => String(v == null ? '' : v).slice(0, n || 400);

/* صاف کردنِ نقشهٔ شرکت‌ها. ترتیب از خودِ نقشه می‌آید تا دو بار
   خواندن، دو ترتیبِ مختلف ندهد. */
function mapToRows(obj, spec) {
  const out = [];
  for (const name of Object.keys(obj || {}))
    for (const e of (obj[name] || []))
      out.push(Object.assign({ [spec.mapKey]: name }, e));
  return out;
}

function rowsToMap(rows, spec) {
  const out = {};
  for (const r of rows) {
    const name = cleanStr(r[spec.mapKey], 120).trim();
    if (!name) continue;
    const e = {};
    for (const c of spec.cols) if (c.k !== spec.mapKey) e[c.k] = r[c.k] == null ? '' : r[c.k];
    (out[name] = out[name] || []).push(e);
  }
  return out;
}

export function readViewRows(d, spec) {
  const src = (spec.src === 'state' ? d && d.state : d && d.db) || {};
  const raw = src[spec.path];
  if (spec.shape === 'map') return mapToRows(raw, spec);
  return Array.isArray(raw) ? raw : [];
}

/* نوشتنِ آرایهٔ تازه در جای خودش. دو نکته:

   ۱. اگر `state` یا `db` نبود ساخته می‌شود، ولی بقیهٔ کلیدها دست
      نمی‌خورند — این‌جا فقط همین یک بخش نوشته می‌شود.

   ۲. چک‌لیست و برنامهٔ روزانه دو جا هستند: یکی `state.tasks` که
      نسخهٔ کاریِ ماهِ جاری است و یکی `state.monthsData[ماهِ جاری]`.
      صفحه هر دو را به یک شیء وصل می‌کند، ولی روی سرور که JSON
      می‌شوند دو رونوشتِ جدا می‌شوند. اگر فقط یکی نوشته شود، صفحه
      دفعهٔ بعد ماه را عوض می‌کند و نوشتهٔ عضوِ گروه ناپدید می‌شود. */
export function writeViewRows(d, spec, rows) {
  const out = { state: d && d.state ? d.state : null, db: d && d.db ? d.db : null };
  const key = spec.src === 'state' ? 'state' : 'db';
  const box = out[key] = Object.assign({}, out[key] || {});
  box[spec.path] = spec.shape === 'map' ? rowsToMap(rows, spec) : rows;

  if (spec.src === 'state' && spec.month) {
    const mk = box.currentMonthKey;
    if (mk && box.monthsData && typeof box.monthsData === 'object' && box.monthsData[mk]) {
      const md = Object.assign({}, box.monthsData);
      md[mk] = Object.assign({}, md[mk], { [spec.path]: box[spec.path] });
      box.monthsData = md;
    }
  }
  return out;
}

/* ---------- کارهای ردیف ----------
   شناسهٔ ردیف همان شمارهٔ جایش در آرایه است، چون خودِ کارتابل هم
   همین‌طور کار می‌کند و آرایه‌ها شناسهٔ ثابتی ندارند. برای همین هر
   نوشتن `baseRev` می‌خواهد: اگر بین خواندن و نوشتن کسی ردیفی اضافه
   یا کم کرده، درخواست رد می‌شود و صفحه از نو می‌خواند — نه اینکه
   ردیفِ اشتباهی عوض شود. */

function fits(col, v) {
  if (col.kind === 'pick') return !col.opts || col.opts.includes(v) || v === '';
  return true;
}

function coerce(col, v) {
  if (col.kind === 'num' || col.kind === 'money') {
    const s = String(v == null ? '' : v)
      .replace(/[۰-۹]/g, c => String(c.charCodeAt(0) - 0x06F0))
      .replace(/[٠-٩]/g, c => String(c.charCodeAt(0) - 0x0660))
      .replace(/[,\s]/g, '');
    if (s === '') return '';
    const n = Number(s);
    return Number.isFinite(n) ? n : '';
  }
  return cleanStr(v, col.kind === 'text' ? 400 : 60);
}

export function editViewCell(rows, spec, ix, k, v) {
  const i = Number(ix);
  if (!Number.isInteger(i) || i < 0 || i >= rows.length) return { error: 'این ردیف دیگر نیست. صفحه را تازه کنید.' };
  const col = spec.cols.find(c => c.k === String(k));
  if (!col) return { error: 'این ستون را نمی‌شناسم.' };
  if (col.edit === 'never') return { error: 'این ستون دستِ کسی نیست.' };
  const val = coerce(col, v);
  if (!fits(col, val)) return { error: 'این مقدار برای این ستون نیست.' };
  const next = rows.slice();
  next[i] = Object.assign({}, next[i], { [col.k]: val });
  return { rows: next };
}

export function addViewRow(rows, spec, v) {
  if (rows.length >= 5000) return { error: 'این جدول پر است.' };
  const row = {};
  for (const c of spec.cols) {
    const raw = v && v[c.k] != null ? v[c.k] : '';
    const val = coerce(c, raw);
    if (!fits(c, val)) return { error: 'مقدارِ ستونِ «' + c.t + '» درست نیست.' };
    row[c.k] = val;
  }
  /* کلیدهای کمکی که خودِ صفحه می‌سازد و ستون نیستند */
  if (spec.path === 'days') row.day = rows.length + 1;
  return { rows: rows.concat([row]) };
}

export function killViewRow(rows, ix) {
  const i = Number(ix);
  if (!Number.isInteger(i) || i < 0 || i >= rows.length) return { error: 'این ردیف دیگر نیست. صفحه را تازه کنید.' };
  const next = rows.slice();
  next.splice(i, 1);
  return { rows: next };
}

export function moveViewRow(rows, from, to) {
  const a = Number(from), b = Number(to);
  if (!Number.isInteger(a) || !Number.isInteger(b)) return { error: 'جابه‌جایی درست نیست.' };
  if (a < 0 || a >= rows.length || b < 0 || b >= rows.length) return { error: 'این ردیف دیگر نیست. صفحه را تازه کنید.' };
  const next = rows.slice();
  next.splice(b, 0, next.splice(a, 1)[0]);
  return { rows: next };
}
```


<a id="srczipiojs"></a>
## `src/zipio.js`

```js
/* ==================== خواندن و نوشتنِ zip، سمتِ سرور ====================
   فایلِ ورد و اکسل و پاورپوینت خودشان zip‌اند و برای کم‌کردنِ حجمشان
   باید بازشان کرد، عکسِ داخلشان را عوض کرد و دوباره بست.

   چرا با unzip و zip این کار را نمی‌کنیم: نامِ ورودی‌ها باید
   بیت‌به‌بیت همان بماند و ترتیب و روشِ فشرده‌سازی هم دستِ خودمان
   باشد. unzip نامِ غیرِانگلیسی را گاهی عوض می‌کند و zip هم پوشهٔ خالی
   و ترتیب را همان‌طور که گرفته برنمی‌گرداند. ورد به ارجاع‌های داخلیِ
   خودش حساس است و یک نامِ عوض‌شده یعنی فایلِ خراب، پس این‌جا خودمان
   می‌خوانیم و خودمان می‌نویسیم.

   ZIP64 را دست نمی‌زنیم: فایلِ آفیسِ معمولی هیچ‌وقت آن‌جا نمی‌رسد و
   نیمه‌کاره پشتیبانی‌کردنش از پشتیبانی‌نکردن بدتر است. */
import { inflateRawSync, deflateRawSync, crc32 } from 'node:zlib';

const u16 = (b, i) => b.readUInt16LE(i);
const u32 = (b, i) => b.readUInt32LE(i);

/* CRC32 خودِ zlib در نسخه‌های تازهٔ نود هست؛ اگر نبود، دستی. */
let crc = crc32;
if (typeof crc !== 'function') {
  const T = new Uint32Array(256);
  for (let i = 0; i < 256; i++) {
    let c = i;
    for (let k = 0; k < 8; k++) c = (c & 1) ? (0xEDB88320 ^ (c >>> 1)) : (c >>> 1);
    T[i] = c >>> 0;
  }
  crc = buf => {
    let c = 0xFFFFFFFF;
    for (let i = 0; i < buf.length; i++) c = T[(c ^ buf[i]) & 0xFF] ^ (c >>> 8);
    return (c ^ 0xFFFFFFFF) >>> 0;
  };
}

/* فهرستِ ورودی‌ها از «دفترِ مرکزی» خوانده می‌شود، نه از هدرِ خودِ هر
   ورودی: بعضی zip‌سازها اندازه را در هدر صفر می‌گذارند و بعدِ داده
   می‌نویسند. */
export function readZip(buf) {
  const lim = Math.max(0, buf.length - 66000);
  let end = -1;
  for (let i = buf.length - 22; i >= lim; i--) {
    if (buf[i] === 0x50 && buf[i + 1] === 0x4b && buf[i + 2] === 0x05 && buf[i + 3] === 0x06) {
      end = i;
      break;
    }
  }
  if (end < 0) return null;
  const n = u16(buf, end + 10), cdOff = u32(buf, end + 16);
  if (!n || n === 0xFFFF || cdOff === 0xFFFFFFFF) return null;

  const out = [];
  let p = cdOff;
  for (let k = 0; k < n; k++) {
    if (u32(buf, p) !== 0x02014b50) return null;
    const nl = u16(buf, p + 28), el = u16(buf, p + 30), cl = u16(buf, p + 32);
    const e = {
      name: buf.subarray(p + 46, p + 46 + nl).toString('utf8'),
      flags: u16(buf, p + 8),
      method: u16(buf, p + 10),
      time: u16(buf, p + 12),
      date: u16(buf, p + 14),
      csize: u32(buf, p + 20),
      usize: u32(buf, p + 24),
      lo: u32(buf, p + 42)
    };
    out.push(e);
    p += 46 + nl + el + cl;
  }

  for (const e of out) {
    if (u32(buf, e.lo) !== 0x04034b50) return null;
    const at = e.lo + 30 + u16(buf, e.lo + 26) + u16(buf, e.lo + 28);
    if (at + e.csize > buf.length) return null;
    const raw = buf.subarray(at, at + e.csize);
    if (e.method === 0) e.data = raw;
    else if (e.method === 8) {
      try { e.data = inflateRawSync(raw); } catch (err) { return null; }
    } else return null;          /* روشی که نمی‌شناسیم: کلِ فایل دست‌نخورده */
  }
  return out;
}

/* فایل‌هایی که از قبل فشرده‌اند دوباره فشرده نمی‌شوند: روی یک jpeg
   چند صدم درصد کم می‌کند و وقتِ CPU را می‌خورَد. */
const PACKED = /\.(jpe?g|png|gif|webp|avif|heic|mp3|m4a|aac|ogg|mp4|mkv|mov|avi|wmv|webm|zip|rar|7z|gz|xz|bz2|pdf|docx|xlsx|pptx)$/i;

export function writeZip(entries) {
  const locals = [], central = [];
  let off = 0;

  for (const e of entries) {
    const name = Buffer.from(e.name, 'utf8');
    const raw = e.data || Buffer.alloc(0);
    const c = crc(raw) >>> 0;
    let method = 0, body = raw;
    if (raw.length && !PACKED.test(e.name)) {
      const z = deflateRawSync(raw, { level: 9 });
      if (z.length < raw.length) { method = 8; body = z; }
    }

    const lh = Buffer.alloc(30);
    lh.writeUInt32LE(0x04034b50, 0);
    lh.writeUInt16LE(20, 4);
    lh.writeUInt16LE(0x0800, 6);
    lh.writeUInt16LE(method, 8);
    lh.writeUInt16LE(e.time || 0, 10);
    lh.writeUInt16LE(e.date || 0x21, 12);
    lh.writeUInt32LE(c, 14);
    lh.writeUInt32LE(body.length, 18);
    lh.writeUInt32LE(raw.length, 22);
    lh.writeUInt16LE(name.length, 26);
    locals.push(lh, name, body);

    const ch = Buffer.alloc(46);
    ch.writeUInt32LE(0x02014b50, 0);
    ch.writeUInt16LE(20, 4);
    ch.writeUInt16LE(20, 6);
    ch.writeUInt16LE(0x0800, 8);
    ch.writeUInt16LE(method, 10);
    ch.writeUInt16LE(e.time || 0, 12);
    ch.writeUInt16LE(e.date || 0x21, 14);
    ch.writeUInt32LE(c, 16);
    ch.writeUInt32LE(body.length, 20);
    ch.writeUInt32LE(raw.length, 24);
    ch.writeUInt16LE(name.length, 28);
    ch.writeUInt32LE(off, 42);
    central.push(ch, name);

    off += 30 + name.length + body.length;
  }

  const cd = Buffer.concat(central);
  const end = Buffer.alloc(22);
  end.writeUInt32LE(0x06054b50, 0);
  end.writeUInt16LE(entries.length, 8);
  end.writeUInt16LE(entries.length, 10);
  end.writeUInt32LE(cd.length, 12);
  end.writeUInt32LE(off, 16);

  return Buffer.concat([Buffer.concat(locals), cd, end]);
}
```
