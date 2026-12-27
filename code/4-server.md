# کد ۴ — سرورِ محلی، اسکریپت‌ها، فروشگاه

میزبانِ Node، اسکریپت‌های عملیات و استقرار، شِما، و سمتِ کاربرِ فروشگاه.

> بخشی از پشتیبانِ کاملِ کد. کامیت `35f0fa4`.

23 فایل · 13٬495 خط


## فهرست

- [`server/index.js`](#serverindexjs)
- [`server/backup.sh`](#serverbackupsh)
- [`server/ci-setup.sh`](#serverci-setupsh)
- [`server/go.sh`](#servergosh)
- [`server/logins.sh`](#serverloginssh)
- [`server/nginx-squeeze.sh`](#servernginx-squeezesh)
- [`server/ops.sh`](#serveropssh)
- [`server/rollback.sh`](#serverrollbacksh)
- [`server/run-tests.sh`](#serverrun-testssh)
- [`server/squeeze-tools.sh`](#serversqueeze-toolssh)
- [`server/typecheck.sh`](#servertypechecksh)
- [`server/update.sh`](#serverupdatesh)
- [`server/veeam-dump.sh`](#serverveeam-dumpsh)
- [`server/verify.sh`](#serververifysh)
- [`server/views.sh`](#serverviewssh)
- [`migrations.sql`](#migrationssql)
- [`schema.sql`](#schemasql)
- [`public/admin.js`](#publicadminjs)
- [`public/chat.js`](#publicchatjs)
- [`public/shared.js`](#publicsharedjs)
- [`public/sw.js`](#publicswjs)
- [`public/viewshare.js`](#publicviewsharejs)
- [`public/index.html`](#publicindexhtml)

---


<a id="serverindexjs"></a>
## `server/index.js`

```js
/* ==================== میزبانِ ورکر روی نود ====================
   کلادفلر خودش درخواست را به worker.fetch(req, env, ctx) می‌دهد و
   جوابش را به مرورگر برمی‌گرداند، و سرِ ساعت worker.scheduled را صدا
   می‌زند. این فایل همان دو کار را روی یک سرورِ معمولی انجام می‌دهد.

   هیچ‌چیز در src/ عوض نشده: همان فایل‌ها هم روی کلادفلر کار می‌کنند
   هم این‌جا. تفاوت فقط در چیزی است که به‌عنوانِ env به آن‌ها داده
   می‌شود — دیتابیس، فایل‌ها، و کلیدها. */

import './tplhook.js';

import { createServer } from 'node:http';
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';
import { createGzip, createBrotliCompress, constants as zlibConst } from 'node:zlib';
import { readFileSync, existsSync, mkdirSync } from 'node:fs';
import { dirname, join, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

import { openDB } from './d1.js';
import { makeAssets } from './assets.js';
import { makeFiles } from './files-fs.js';

const HERE = dirname(fileURLToPath(import.meta.url));
const ROOT = resolve(HERE, '..');

/* ---------- تنظیمات ----------
   کلیدها از فایلِ /etc/sltech/env می‌آیند، نه از داخلِ کد و نه از
   داخلِ مخزن. متغیرهای خودِ سیستم بر فایل می‌چربند. */
function loadEnvFile(file) {
  const out = {};
  if (!file || !existsSync(file)) return out;
  for (const raw of readFileSync(file, 'utf8').split('\n')) {
    const line = raw.trim();
    if (!line || line.startsWith('#')) continue;
    const i = line.indexOf('=');
    if (i < 0) continue;
    let v = line.slice(i + 1).trim();
    if ((v.startsWith('"') && v.endsWith('"')) || (v.startsWith("'") && v.endsWith("'")))
      v = v.slice(1, -1);
    out[line.slice(0, i).trim()] = v;
  }
  return out;
}

const cfg = { ...loadEnvFile(process.env.SLTECH_ENV || '/etc/sltech/env'), ...process.env };

const PORT     = Number(cfg.PORT || 8787);
const BIND     = cfg.BIND || '127.0.0.1';
const DB_FILE  = cfg.DB_FILE || '/var/lib/sltech/sltech.db';
const PUBLIC   = cfg.PUBLIC_DIR || join(ROOT, 'public');

mkdirSync(dirname(DB_FILE), { recursive: true });

/* ---------- بایندینگ‌ها ----------
   همان نام‌هایی که کد انتظار دارد: DB، ASSETS و بقیهٔ کلیدها. */
const DB = openDB(DB_FILE);
/* پیوست‌ها کنارِ دیتابیس می‌نشینند، نه داخلش — چرایش در src/files.js */
const FILES_DIR = cfg.FILES_DIR || join(dirname(DB_FILE), 'files');
const env = { ...cfg, DB, ASSETS: makeAssets(PUBLIC), FILES: makeFiles(FILES_DIR) };

/* env.AI فقط روی کلادفلر وجود دارد. این‌جا نیست، و کد خودش برای
   نبودنش پیام روشن دارد؛ پس چیزی نمی‌شکند، فقط دستیار خاموش است. */
delete env.AI;

/* ---------- IPv4 اول ----------
   این یک خط، یک روز گشتن را پشتِ سر دارد و دلیلش را باید نوشت.

   پشتیبانِ تلگرام نمی‌رسید: پیامِ متنی می‌رفت ولی فایلِ شش مگابایتی
   «fetch failed» می‌داد. مسیر سالم بود — همان فایل با curl از همان
   رله در دو ثانیه می‌رفت. پروتکل هم سالم بود: curl با HTTP/2 و
   HTTP/1.1 هر دو می‌رفت.

   تهش این بود: میزبانِ رله هم رکوردِ IPv4 دارد هم IPv6، و مسیرِ
   IPv6ِ این سرور یک چاهِ سیاه است — بستهٔ کوچک رد می‌شود ولی انتقالِ
   بزرگ وسطِ راه می‌خوابد. آزمونش روشن بود: با «-4» پاسخ در ۱٫۲
   ثانیه، با «-6» شصت ثانیه سکوت.

   و Node از نسخهٔ ۲۰ خودش بین دو خانواده انتخاب می‌کند، ولی فقط
   *برقراریِ اتصال* را مسابقه می‌دهد نه انتقال را. اتصالِ IPv6 برقرار
   می‌شد — پس پیامِ کوتاه می‌رفت و فایل معلق می‌ماند. curl تصادفاً
   IPv4 گرفته بود و برای همین همیشه کار می‌کرد.

   «ipv4first» یعنی اگر آدرسِ IPv4 هست، همان اول. IPv6 حذف نمی‌شود:
   میزبانی که فقط IPv6 دارد باز هم کار می‌کند.

   اگر روزی مسیرِ IPv6 درست شد یا جایی لازم شد، DNS_ORDER=verbatim
   رفتارِ پیش‌فرضِ Node را برمی‌گرداند. */
try {
  const { setDefaultResultOrder } = await import('node:dns');
  setDefaultResultOrder(cfg.DNS_ORDER === 'verbatim' ? 'verbatim' : 'ipv4first');
} catch (e) { console.error('ترتیبِ DNS تنظیم نشد:', e?.message || e); }

/* گزارشِ همین تنظیم، برای آزمون و برای وقتی که کسی شک می‌کند. */
if (process.argv.includes('--dns-order')) {
  const { getDefaultResultOrder } = await import('node:dns');
  console.log('ترتیبِ آدرس: ' + getDefaultResultOrder());
  DB.close();
  process.exit(0);
}

/* ---------- راهِ ربات‌ها، همین اول ----------
   این دو خط داخلِ worker.fetch و worker.scheduled هم هستند — آن‌جا
   لازم‌اند چون روی کلادفلر پروسه‌ای نیست که پیش از درخواست چیزی
   بچیند. ولی این‌جا بودنشان فقط آن‌جا یک سوراخ می‌گذاشت: هر دستورِ
   خط‌فرمانی که پیام می‌فرستد پیش از اولین درخواست اجرا می‌شود، پس
   __TGBASE خالی بود و مستقیم سراغِ api.telegram.org می‌رفت — همان
   میزبانی که از این سرور باز نمی‌شود. یعنی «سنجیدنِ کانال» از راهی
   می‌رفت که پشتیبانِ واقعی از آن نمی‌رود، و درست وقتی به جوابش
   احتیاج داشتیم دروغ می‌گفت.

   حالا یک بار، سرِ بالا آمدنِ پروسه. */
if (cfg.TG_BASE) globalThis.__TGBASE = cfg.TG_BASE;
if (cfg.BALE_BASE) globalThis.__BALEBASE = cfg.BALE_BASE;

const worker = (await import('../src/index.js')).default;

/* ---------- ctx ----------
   waitUntil روی کلادفلر کارِ پس از پاسخ را زنده نگه می‌دارد. این‌جا
   پروسه خودش زنده است؛ تنها کاری که لازم است گرفتنِ خطاست، وگرنه یک
   خطای رهاشده کلِ سرویس را می‌خواباند. */
const inflight = new Set();
const ctx = {
  waitUntil(p) {
    const t = Promise.resolve(p)
      .catch(e => console.error('[waitUntil]', e?.stack || e?.message || e))
      .finally(() => inflight.delete(t));
    inflight.add(t);
  },
  passThroughOnException() {},
};

/* ---------- پلِ نود <-> وب ---------- */
function toRequest(nreq) {
  const xfProto = String(nreq.headers['x-forwarded-proto'] || '').split(',')[0].trim();
  const scheme  = xfProto || (cfg.SCHEME || 'https');
  const host    = nreq.headers['host'] || cfg.PANEL_HOST || 'localhost';
  const url     = new URL(nreq.url, `${scheme}://${host}`);

  const headers = new Headers();
  for (let i = 0; i < nreq.rawHeaders.length; i += 2) {
    try { headers.append(nreq.rawHeaders[i], nreq.rawHeaders[i + 1]); } catch {}
  }

  const hasBody = nreq.method !== 'GET' && nreq.method !== 'HEAD';
  return new Request(url, {
    method: nreq.method,
    headers,
    body: hasBody ? Readable.toWeb(nreq) : undefined,
    duplex: hasBody ? 'half' : undefined,
  });
}

/* ---------- فشرده‌سازی ----------
   روی کلادفلر این کار خودکار انجام می‌شد و کسی حواسش نبود؛ روی
   سرورِ خودمان هیچ‌کس انجامش نمی‌داد. بستهٔ جاوااسکریپتِ کارتابل
   نهصد کیلوبایت است و دست‌نخورده از سیم رد می‌شد — روی اینترنتِ
   خانگی یعنی چند ثانیه نگاه کردن به صفحهٔ سفید.

   سه مرز:
   یک) فقط چیزی که فشرده‌شدنی است (متن، جاوااسکریپت، CSS، JSON).
   تصویر و فونت و zip از قبل فشرده‌اند و فشردنِ دوباره فقط CPU
   می‌خورَد.
   دو) فقط اگر مرورگر گفته باشد می‌فهمد، و فقط وقتی پاسخ از قبل
   فشرده نشده باشد.
   سه) چیزهای ریز (زیرِ یک کیلوبایت) را رها می‌کنیم: سربارِ قالبِ
   gzip خودش از صرفه‌جویی بیشتر است. */
const ZIP_OK = /^(?:text\/|application\/(?:javascript|json|manifest\+json|xml|xhtml\+xml)|image\/svg)/i;

function zipFor(accept, type, status, headers) {
  if (!accept || status === 204 || status === 304) return null;
  if (headers['content-encoding']) return null;
  /* پاسخِ زنده فشرده نمی‌شود. gzip و brotli تا پایانِ جریان نگه
     می‌دارند و «تکه‌تکه رسیدن» از بین می‌رود: پورت‌چکر مرحله‌هایش را
     یکی‌یکی می‌فرستد و با فشرده‌سازی، همه‌اش یک‌جا آخرِ کار می‌رسید —
     صفحه دوازده ثانیه بی‌حرکت می‌ماند و بعد پُر می‌شد.
     علامتش همان هدری است که به پراکسی هم می‌گوید بافر نکن. */
  if (/^no$/i.test(String(headers['x-accel-buffering'] || ''))) return null;
  if (/event-stream/i.test(String(type || ''))) return null;
  if (!ZIP_OK.test(String(type || ''))) return null;
  const n = parseInt(headers['content-length'] || '0', 10);
  if (n && n < 1024) return null;
  const a = String(accept).toLowerCase();
  /* بروتلی برای فایل‌های ثابتِ /_a/ که یک سال کش می‌شوند و یک بار
     بیشتر گرفته نمی‌شوند؛ کیفیتِ ۵ چون بالاتر از آن، وقتِ CPU را
     می‌خورَد و چند کیلوبایت بیشتر نمی‌دهد. */
  if (a.includes('br'))
    return { enc: 'br', make: () => createBrotliCompress({
      params: { [zlibConst.BROTLI_PARAM_QUALITY]: 5 } }) };
  if (a.includes('gzip')) return { enc: 'gzip', make: () => createGzip({ level: 6 }) };
  return null;
}

async function send(nres, wres, accept) {
  const headers = {};
  for (const [k, v] of wres.headers) {
    if (k.toLowerCase() === 'set-cookie') continue;
    headers[k] = v;
  }
  /* چند کوکی در یک هدر جمع نمی‌شوند؛ باید جدا بروند وگرنه مرورگر
     فقط یکی را می‌گیرد و ورود و خروج به هم می‌ریزد. */
  const cookies = typeof wres.headers.getSetCookie === 'function' ? wres.headers.getSetCookie() : [];
  if (cookies.length) headers['set-cookie'] = cookies;

  const zip = zipFor(accept, headers['content-type'], wres.status, headers);
  if (zip) {
    headers['content-encoding'] = zip.enc;
    /* طول عوض می‌شود، پس هدرِ قبلی باید برود — وگرنه مرورگر وسطِ
       پاسخ قطعش می‌کند. */
    delete headers['content-length'];
    headers['vary'] = headers['vary'] ? headers['vary'] + ', Accept-Encoding' : 'Accept-Encoding';
  }

  nres.writeHead(wres.status, headers);
  if (!wres.body || wres.status === 204 || wres.status === 304) return nres.end();
  if (zip) await pipeline(Readable.fromWeb(wres.body), zip.make(), nres);
  else await pipeline(Readable.fromWeb(wres.body), nres);
}

/* ---------- خطاهای سرور ----------
   تا امروز خطای ۵۰۰ فقط در journald می‌نشست. یعنی اگر یک مسیر برای
   یک کاربر می‌شکست، تنها راهِ فهمیدنش این بود که خودش شکایت کند —
   و تا آن موقع، چند نفرِ دیگر هم خورده بودند.

   این‌جا هر دو جورِ خطا از یک نقطه رد می‌شود: استثنایی که ورکر
   می‌اندازد، و پاسخی که خودش با کدِ ۵۰۰ یا بالاتر برمی‌گردد.

   هر خطا با امضایش یک ردیف است، نه یک ردیف در هر بار: یک حلقهٔ خراب
   می‌تواند هزاران بار بیفتد. پیام هم ساعتی یک بار می‌رود، وگرنه
   همان حلقه، ربات را هم خفه می‌کند.

   در پیام نه پرسمان (query) می‌آید نه بدنهٔ درخواست: آن‌ها همان‌جایی
   هستند که رمز و شمارهٔ کاربر رد می‌شود. فقط روش، مسیر و متنِ خطا. */
const ERR_QUIET = 60 * 60 * 1000;

async function noteError(method, rawPath, msg) {
  try {
    let path = String(rawPath || '').split('?')[0].slice(0, 120);
    const text = String(msg || '').split('\n')[0].slice(0, 200);
    const sig = method + ' ' + path + ' | ' + text;
    const now = Date.now();
    const { all, run } = await import('../src/kartabl.js');
    const row = (await all(env,
      'SELECT last, n, notified FROM app_errors WHERE sig=?', sig))[0];
    if (row) {
      await run(env, 'UPDATE app_errors SET last=?, n=n+1 WHERE sig=?', now, sig);
    } else {
      await run(env, `INSERT INTO app_errors(sig,first,last,n,method,path,msg,notified)
        VALUES(?,?,?,1,?,?,?,0)`, sig, now, now, method, path, text);
    }
    const quiet = row ? now - (row.notified || 0) < ERR_QUIET : false;
    if (quiet) return;
    await run(env, 'UPDATE app_errors SET notified=? WHERE sig=?', now, sig);
    const n = row ? row.n + 1 : 1;
    const { botMessage } = await import('../src/kartabl.js');
    await botMessage(env, '⚠️ خطای سرور SLTech\n' +
      method + ' ' + path + '\n' + text + (n > 1 ? `\n(${n} بار)` : ''));
  } catch (e) {
    /* خودِ گزارشِ خطا نباید درخواست را بخواباند */
    console.error('[noteError]', e?.message || e);
  }
}

/* ---------- کاربری که رفت، خطای سرور نیست ----------
   «Premature close» روی GET /api/kartabl/me هر چند وقت یک بار هشدار
   می‌داد. دنبالش که رفتم، ایرادِ سرور نبود: pipeline وقتی مقصدش —
   سوکتِ مرورگر — نیمهٔ راه بسته شود همین را می‌اندازد. یعنی کاربر
   تب را بست یا شبکه‌اش قطع شد وسطِ پاسخ. هیچ‌کس خطایی ندید، چیزی
   خراب نشد، ولی ربات هشدار داد.

   هشدارِ دروغ بدتر از نبودنِ هشدار است: چند بار که بیاید، آدم دیگر
   بازش نمی‌کند، و آن روزی که خطای واقعی بیاید هم همان‌جا می‌ماند.

   ولی «قطع شد» را نمی‌شود فقط از متنِ خطا فهمید: همین خطا وقتی هم
   می‌آید که خودِ ما جریان را نیمه‌کاره رها کرده باشیم، و آن ایرادِ
   ماست و باید گزارش شود. فرقشان یک چیزِ ساده است — اگر سوکت واقعاً
   رفته باشد، کاربر رفته؛ اگر نه، ما شکسته‌ایم. */
const GONE_CODES = new Set([
  'ERR_STREAM_PREMATURE_CLOSE', 'ECONNRESET', 'EPIPE',
  'ERR_STREAM_DESTROYED', 'ERR_STREAM_WRITE_AFTER_END', 'ABORT_ERR',
]);

function clientGone(e, nreq, nres) {
  const code = e?.code || e?.cause?.code;
  const msg  = String(e?.message || e?.cause?.message || '');
  const known = GONE_CODES.has(code) ||
    /premature close|socket hang up|aborted|ECONNRESET|EPIPE/i.test(msg);
  if (!known) return false;
  return !!(nres?.destroyed || nres?.socket?.destroyed ||
            nreq?.destroyed || nreq?.aborted);
}

/* شمارنده در همین فرایند می‌ماند و کنارِ هر خط چاپ می‌شود، تا اگر
   روزی عددش تند بالا رفت — مثلاً پروکسی وسطِ اتصال‌ها را ببرد — در
   journald دیده شود. پیامی به ربات نمی‌رود؛ این خطا نیست. */
let goneCount = 0;

const server = createServer(async (nreq, nres) => {
  try {
    const wres = await worker.fetch(toRequest(nreq), env, ctx);
    if (wres.status >= 500)
      ctx.waitUntil(noteError(nreq.method, nreq.url, 'پاسخ ' + wres.status));
    await send(nres, wres, nreq.headers['accept-encoding']);
  } catch (e) {
    if (clientGone(e, nreq, nres)) {
      goneCount++;
      /* پرسمان نمی‌آید: همان‌جایی است که رمز رد می‌شود. */
      console.log('[قطعِ کاربر]', nreq.method,
        String(nreq.url || '').split('?')[0].slice(0, 120), '#' + goneCount);
      try { nres.destroyed || nres.destroy(); } catch {}
      return;
    }
    console.error('[fetch]', nreq.method, nreq.url, e?.stack || e?.message || e);
    ctx.waitUntil(noteError(nreq.method, nreq.url, e?.message || String(e)));
    if (!nres.headersSent) {
      nres.writeHead(500, { 'Content-Type': 'text/plain; charset=utf-8' });
      nres.end('خطای داخلی سرور');
    } else { try { nres.end(); } catch {} }
  }
});

server.keepAliveTimeout = 65000;
server.headersTimeout   = 70000;

/* ---------- کرون ----------
   همان چیزی که در wrangler.toml است: هر ساعت، سرِ دقیقهٔ سی گرینویچ.
   کارهای روزانه خودشان قفلِ روزانه دارند و در src/index.js از نوبتِ
   ۰۲ به بعد امتحان می‌شوند، پس این‌جا چیزی جدا لازم نیست.

   CRON_UTC اگر تنظیم شده باشد بر این می‌چربد، و «-» یعنی هیچ. */
const HOURLY = Array.from({ length: 24 }, (_, h) => h + ':30').join(',');
const SLOTS = (cfg.CRON_UTC || HOURLY)
  .split(',').map(s => s.trim().split(':').map(Number))
  .filter(a => a.length === 2 && a.every(Number.isInteger));

let lastFired = '';
async function fireScheduled(now = new Date()) {
  console.log('[cron] شروع', now.toISOString());
  try {
    await worker.scheduled({ scheduledTime: now.getTime(), cron: 'node' }, env, ctx);
    await Promise.allSettled([...inflight]);
    console.log('[cron] پایان');
  } catch (e) { console.error('[cron]', e?.stack || e?.message || e); }
}

function cronTick() {
  const d = new Date();
  if (!SLOTS.some(([h, m]) => h === d.getUTCHours() && m === d.getUTCMinutes())) return;
  const key = d.toISOString().slice(0, 16);      /* دقتِ دقیقه: دوبار در یک نوبت نمی‌رود */
  if (key === lastFired) return;
  lastFired = key;
  fireScheduled(d);
}

/* ---------- یادآورها ----------
   جدا از کرونِ ساعتی: یادآور اگر یک ساعت دیر بیاید، یادآور نیست. */
const { tick: pushTick } = await import('../src/push.js');
let pushBusy = false;
async function remindTick() {
  if (pushBusy || cfg.PUSH_OFF === '1') return;
  pushBusy = true;
  try { await pushTick(env); }
  catch (e) { console.error('[یادآور]', e?.stack || e?.message || e); }
  finally { pushBusy = false; }
}

/* ---------- راه‌اندازی ---------- */
/* ---------- کلیدِ گامِ دومِ ادمین ----------
   اگر ربات از کار بیفتد، صاحبِ سایت نباید پشتِ درِ خودش بماند:

     node server/index.js --admin-2fa off
     node server/index.js --admin-2fa on

   دستش به سرور می‌رسد، یعنی این قفل اصلاً برای او نبوده. */
if (process.argv.includes('--admin-2fa')) {
  const i = process.argv.indexOf('--admin-2fa');
  const want = String(process.argv[i + 1] || '').toLowerCase();
  if (want !== 'on' && want !== 'off') {
    console.error('[ادمین] on یا off؟');
    DB.close(); process.exit(2);
  }
  const { setSetting } = await import('../src/kartabl.js');
  await setSetting(env, 'admin2fa', want === 'on');
  await setSetting(env, 'admin2fa:pending', null);
  console.log('[ادمین] ورودِ دومرحله‌ای ' + (want === 'on' ? 'روشن شد' : 'خاموش شد'));
  DB.close();
  process.exit(0);
}

/* ---------- یادداشتِ نگهداری ----------
   اسکریپت‌های پشتیبان و نگهبان نتیجه‌شان را این‌جا می‌گذارند تا پنلِ
   ادمین بتواند نشانش بدهد:

     node server/index.js --ops-note backup '{"at":1700,"size":"18M"}'

   چرا در جدولِ تنظیمات و نه یک فایل: پنل از همان دیتابیس می‌خواند و
   لازم نیست کدِ سایت به فایل‌سیستم دست بزند — همان کد روی ورکر هم
   باید کار کند. */
if (process.argv.includes('--ops-note')) {
  const i = process.argv.indexOf('--ops-note');
  const key = String(process.argv[i + 1] || '').replace(/[^a-z0-9_-]/gi, '');
  let val = null;
  try { val = JSON.parse(process.argv.slice(i + 2).join(' ') || 'null'); } catch (e) { val = null; }
  if (!key || val === null) { console.error('[نگهداری] ورودی درست نبود.'); DB.close(); process.exit(2); }
  const { setSetting } = await import('../src/kartabl.js');
  await setSetting(env, 'ops:' + key, Object.assign({ at: Date.now() }, val));
  console.log('[نگهداری] ثبت شد: ' + key);
  DB.close();
  process.exit(0);
}

/* ---------- پیام از خطِ فرمان ----------
   اسکریپت‌های نگهداری (پشتیبان، چکِ سلامت) باید بتوانند خبر بدهند.
   به‌جای اینکه هر کدام توکن را از env دربیاورد و خودش به تلگرام وصل
   شود — یعنی چهار جا که باید درست بمانند — همین‌جا از همان راهی
   می‌رود که بقیهٔ پیام‌های سایت می‌روند:

     node server/index.js --notify "متنِ پیام"

   توکن همان‌جایی می‌ماند که هست و در هیچ اسکریپتی تکرار نمی‌شود. */
if (process.argv.includes('--notify')) {
  const i = process.argv.indexOf('--notify');
  const text = process.argv.slice(i + 1).join(' ').trim();
  if (!text) { console.error('[خبر] متنی نیامد.'); DB.close(); process.exit(2); }
  const { botMessage } = await import('../src/kartabl.js');
  const r = await botMessage(env, text);
  console.log(r.ok ? '[خبر] رفت' + (r.to ? ' به ' + r.to.join(' و ') : '')
                   : '[خبر] نرفت — ' + (r.error || 'نامعلوم'));
  DB.close();
  process.exit(r.ok ? 0 : 1);
}

/* ---------- کارتابلِ حذف‌شده: دیدن و برگرداندن ----------
   حذف حالا پیش از پاک کردن یک نسخهٔ کامل کنار می‌گذارد («سنگِ قبر»)،
   سی روز. این‌جا دیده و برگردانده می‌شود:

     node server/index.js --deleted             # چه چیزی برگشتنی است
     node server/index.js --undelete <نشانی>    # برگردانش

   چرا دستور و نه دکمه در پنل: کسی که همین الان اشتباهی حذف کرده،
   نباید برای برگرداندنش دنبالِ سربرگ بگردد؛ و این مسیر را می‌شود
   آزمود. دکمه‌اش بعداً، اگر لازم شد. */
if (process.argv.includes('--deleted') || process.argv.includes('--undelete')) {
  const { getSetting, setSetting, all, one, run } = await import('../src/kartabl.js');
  const env2 = env;
  const rows = await all(env2, "SELECT k, v FROM settings WHERE k LIKE 'tomb:%'").catch(() => []);
  const tombs = (rows || []).map(r => {
    let v = null; try { v = JSON.parse(r.v); } catch (e) {}
    return { slug: String(r.k).slice(5), t: v };
  }).filter(x => x.t && x.t.row);

  const show = () => {
    if (!tombs.length) { console.log('[حذف‌شده‌ها] چیزی برای برگرداندن نیست.'); return; }
    for (const x of tombs) {
      const days = Math.floor((Date.now() - (x.t.at || 0)) / 86400000);
      const st = JSON.stringify(x.t.state || {}).length;
      const db = JSON.stringify(x.t.db || {}).length;
      /* «۰KB» شبیهِ «خالی» است و آدم را می‌ترساند؛ زیرِ یک کیلوبایت
         خودِ بایت را می‌گوییم. */
      const size = (st + db) < 1024 ? (st + db) + ' بایت'
                                    : Math.round((st + db) / 1024) + ' کیلوبایت';
      console.log('  ' + (x.slug + '  ').padEnd(20) + ((x.t.row.name || '') + '  ').padEnd(26) +
        days + ' روز پیش · داده ' + size +
        (days >= 30 ? '  ⚠️ از سی روز گذشته، نوبتِ بعدیِ نظافت پاکش می‌کند' : ''));
      void size;
    }
  };

  if (!process.argv.includes('--undelete')) {
    console.log('[حذف‌شده‌ها]');
    show();
    DB.close();
    process.exit(0);
  }

  const want = String(process.argv[process.argv.indexOf('--undelete') + 1] || '').trim();
  const hit = tombs.find(x => x.slug === want);
  if (!want || !hit) {
    console.error('[حذف‌شده‌ها] «' + (want || '—') + '» پیدا نشد. برگشتنی‌ها:');
    show();
    DB.close();
    process.exit(2);
  }
  /* اگر کارتابلی با همین نشانی دوباره ساخته شده باشد، رویش
     نمی‌نویسیم: دادهٔ زنده از دادهٔ حذف‌شده مهم‌تر است. */
  const busy = await one(env2, 'SELECT slug FROM planners WHERE slug=?', want);
  if (busy) {
    console.error('[حذف‌شده‌ها] «' + want + '» الان وجود دارد. اول آن را ' +
                  'جابه‌جا یا حذف کنید، بعد برگردانید — رویش نمی‌نویسم.');
    DB.close();
    process.exit(3);
  }
  const r = hit.t.row;
  await run(env2, 'INSERT INTO planners(slug,name,kind,cfg,created) VALUES(?,?,?,?,?)',
    r.slug, r.name, r.kind, r.cfg, r.created || Date.now());
  const { panelBySlug } = await import('../src/kartabl.js');
  const panel = await panelBySlug(env2, want);
  const keys = (panel && panel.keys) || {};
  /* داده در جدولِ «kartabl» می‌نشیند، نه «settings». بارِ اول با
     setSetting نوشتمش و کارتابل خالی برمی‌گشت — بی هیچ خطایی، چون
     ردیف جایی نشسته بود که کسی نمی‌خوانَدش. */
  const putK = async (k, v) => run(env2,
    `INSERT INTO kartabl(k,v,rev,updated) VALUES(?,?,1,?)
     ON CONFLICT(k) DO UPDATE SET v=excluded.v, rev=kartabl.rev+1, updated=excluded.updated`,
    k, JSON.stringify(v), Date.now());
  if (hit.t.state != null) await putK(keys.state, hit.t.state);
  if (hit.t.db != null) await putK(keys.db, hit.t.db);
  if (hit.t.pass) await setSetting(env2, keys.pass, hit.t.pass);
  if (hit.t.gen) await setSetting(env2, keys.gen, hit.t.gen);
  await run(env2, 'DELETE FROM settings WHERE k=?', 'tomb:' + want);
  console.log('[حذف‌شده‌ها] «' + want + '» برگشت — با داده و رمزِ خودش.');
  console.log('   تاریخچهٔ نسخه‌هایش برنمی‌گردد؛ آن با حذف رفت.');
  DB.close();
  process.exit(0);
}

/* ---------- ربات‌های پشتیبان: دیدن و برداشتن ----------

     node server/index.js --bots           # چه چیزی تنظیم است
     node server/index.js --bot-off tg     # هر کانالِ تلگرامی را بردار
     node server/index.js --bot-off bale   # بله را بردار
     node server/index.js --bot-off old    # فقط رباتِ قدیمیِ کارتابل

   توکن هیچ‌وقت چاپ نمی‌شود — فقط چهار رقمِ آخرش.

   نسخهٔ اولِ این دستور سه جا را دو جا می‌دید: فهرستش فقط
   sltechSite را می‌خواند، ولی شمارنده‌اش از siteBots می‌آمد که رباتِ
   قدیمیِ کارتابل را هم حساب می‌کند. نتیجه این شد که گفت «تلگرام
   برداشته شد» و در خطِ بعد «پشتیبان به ۲ کانال می‌رود» — و آن کانالِ
   دوم همان تلگرامی بود که باید می‌رفت. حالا فهرست از خودِ siteBots
   ساخته می‌شود، پس نمی‌تواند با شمارنده اختلاف پیدا کند. */
const BOT_SLOTS = [
  { id: 'tg',   label: 'تلگرامِ سایت',  kind: 'telegram',
    where: 'sltechSite', keys: ['tgToken', 'tgChat'] },
  { id: 'bale', label: 'بله',            kind: 'bale',
    where: 'sltechSite', keys: ['baleToken', 'baleChat'] },
  { id: 'old',  label: 'تلگرامِ قدیمیِ کارتابل', kind: 'telegram',
    where: 'settings',   keys: ['kartablBotToken', 'kartablChatId'] }
];

if (process.argv.includes('--bots') || process.argv.includes('--bot-off') ||
    process.argv.includes('--bot-on') || process.argv.includes('--bot-test')) {
  const { getSetting, setSetting, siteBots, BOT_API } = await import('../src/kartabl.js');
  const tail = t => { const x = String(t || ''); return x ? '…' + x.slice(-4) : '—'; };

  const slotValues = async (slot) => {
    if (slot.where === 'sltechSite') {
      const st = (await getSetting(env, 'sltechSite', {})) || {};
      return [st[slot.keys[0]] || '', st[slot.keys[1]] || ''];
    }
    return [await getSetting(env, slot.keys[0], ''),
            await getSetting(env, slot.keys[1], '')];
  };

  const show = async () => {
    /* اول خامِ هر خانه — چه چیزی نوشته شده */
    for (const slot of BOT_SLOTS) {
      const [tk, ch] = await slotValues(slot);
      console.log('  ' + (slot.label + '  ').padEnd(26) +
        (tk ? 'توکن ' + tail(tk) : 'توکن ندارد') + ' · ' +
        (ch ? 'گفتگو ' + ch : 'گفتگو ندارد') +
        (tk && !ch ? '  ← ناقص، پس کانالِ فعالی نیست' : ''));
    }
    /* بعد آن‌چه پشتیبان واقعاً به آن می‌رود. اگر این دو با هم نخوانند،
       همین‌جا دیده می‌شود، نه سرِ نوبتِ بعدیِ پشتیبان. */
    const live = await siteBots(env);
    console.log('  ——');
    console.log('  پشتیبان الان به ' + live.length + ' کانال می‌رود' +
                (live.length ? ': ' + live.map(b => b.label).join('، ') : ''));
    /* و از کدام راه. وقتی تلگرام ساکت می‌شود این اولین سؤال است، و
       تا حالا جوابش فقط در لاگِ بالا آمدنِ سرویس بود — جایی که کسی
       سرِ خرابی سراغش نمی‌رود. فقط نامِ میزبان: رمزِ رله داخلِ مسیرِ
       TG_BASE است. */
    if (live.some(b => b.kind === 'telegram')) {
      let via = 'api.telegram.org (مستقیم — از سرورِ ایران باز نمی‌شود)';
      if (cfg.TG_BASE) {
        try { via = new URL(cfg.TG_BASE).host + ' (رله)'; } catch { via = 'رله'; }
      }
      console.log('  تلگرام از راهِ: ' + via);
    }
  };

  const slotById = id => BOT_SLOTS.find(x => x.id === id) || null;

  const writeSlot = async (slot, token, chat) => {
    if (slot.where === 'sltechSite') {
      const st = (await getSetting(env, 'sltechSite', {})) || {};
      st[slot.keys[0]] = token; st[slot.keys[1]] = chat;
      await setSetting(env, 'sltechSite', st);
    } else {
      await setSetting(env, slot.keys[0], token);
      await setSetting(env, slot.keys[1], chat);
    }
  };

  /* ---------- روشن کردنِ یک کانال ----------
     از خطِ فرمان، نه از پنل: توکن نباید در هیچ فایلی از مخزن بنشیند و
     کادرِ وب هم روی گوشی و با چسباندنِ یک رشتهٔ ۴۶ نویسه‌ای کارِ راحتی
     نیست. چاپ هم نمی‌شود — فقط چهار رقمِ آخر.

     و توکن به‌جای آرگومان می‌تواند از ورودیِ استاندارد بیاید («-»):
     آرگومان در تاریخِ شل می‌ماند و در «ps» هم دیده می‌شود، یعنی روی
     سروری که چند نفر دسترسی دارند یک رمز لو رفته است. */
  if (process.argv.includes('--bot-on')) {
    const i = process.argv.indexOf('--bot-on');
    const which = String(process.argv[i + 1] || '').toLowerCase();
    let token = String(process.argv[i + 2] || '').trim();
    const chat  = String(process.argv[i + 3] || '').trim();
    if (token === '-') {
      const chunks = [];
      for await (const c of process.stdin) chunks.push(c);
      token = Buffer.concat(chunks).toString('utf8').trim();
    }
    const slot = which === 'tg' || which === 'telegram' ? slotById('tg')
               : which === 'bale' ? slotById('bale')
               : which === 'old' ? slotById('old') : null;
    if (!slot || !token || !chat) {
      console.error('[ربات‌ها] روشن کردن: --bot-on <tg|bale|old> <توکن> <شناسهٔ گفتگو>');
      console.error('          مثال: node server/index.js --bot-on tg 123456:AA… -1001234567890');
      console.error('          یا بی آنکه توکن در تاریخِ شل بماند، با «-» و ورودیِ استاندارد:');
      console.error('          printf %s "123456:AA…" | node server/index.js --bot-on tg - -1001234567890');
      DB.close();
      process.exit(2);
    }
    /* شناسهٔ گفتگو عددی است (گروه با منفی شروع می‌شود). اگر کسی نامِ
       کاربری بدهد، تلگرام «chat not found» می‌دهد و پشتیبان بی‌صدا
       نمی‌رود — پس همین‌جا جلویش گرفته می‌شود. */
    if (!/^-?[0-9]+$/.test(chat)) {
      console.error('[ربات‌ها] شناسهٔ گفتگو باید عدد باشد (گروه با «-» شروع می‌شود)، نه «' + chat + '».');
      DB.close();
      process.exit(2);
    }
    if (!/:/.test(token) || token.length < 20) {
      console.error('[ربات‌ها] این توکن به توکنِ ربات نمی‌خورد؛ شکلش «۱۲۳۴۵۶:AA…» است.');
      DB.close();
      process.exit(2);
    }
    await writeSlot(slot, token, chat);
    console.log('[ربات‌ها] ' + slot.label + ': گذاشته شد (توکن …' + token.slice(-4) +
                ' · گفتگو ' + chat + ').');
    await show();
    console.log('  ——');
    console.log('  حالا درستی‌اش را بسنج:  node server/index.js --bot-test ' + slot.id);
    DB.close();
    process.exit(0);
  }

  /* ---------- سنجیدنِ کانال ----------
     «سکوت» چند علت دارد و از بیرون همه یکی‌اند. این دستور از همان
     مسیرِ واقعیِ پشتیبان می‌رود — همان BOT_API، همان رله — و اگر نشد
     می‌گوید چه چیزی نشد: راه بسته بود، توکن رد شد، یا گفتگو پیدا نشد. */
  if (process.argv.includes('--bot-test')) {
    const which = String(process.argv[process.argv.indexOf('--bot-test') + 1] || 'all').toLowerCase();
    const live = await siteBots(env);
    const pick = which === 'all' ? live
      : which === 'tg' || which === 'telegram' ? live.filter(b => b.kind === 'telegram')
      : which === 'bale' ? live.filter(b => b.kind === 'bale') : null;
    if (!pick) {
      console.error('[ربات‌ها] کدام کانال؟ tg، bale، یا all.');
      DB.close();
      process.exit(2);
    }
    if (!pick.length) {
      console.error('[ربات‌ها] این کانال تنظیم نیست. اول: --bot-on ' +
                    (which === 'all' ? '<tg|bale>' : which) + ' <توکن> <گفتگو>');
      DB.close();
      process.exit(1);
    }
    /* نامِ میزبان بس است. رمزِ رله داخلِ مسیرِ TG_BASE است و این خروجی
       جایی است که کپی می‌شود و دست‌به‌دست می‌گردد. */
    const hostOf = u => { try { return new URL(u).host; } catch { return '؟'; } };
    let bad = 0;
    for (const bot of pick) {
      const base = BOT_API[bot.kind](bot.token);
      const via = hostOf(base);
      const relay = bot.kind === 'telegram' && via !== 'api.telegram.org';
      console.log('[ربات‌ها] ' + (bot.label || bot.kind) + ' — از راهِ ' + via +
                  (relay ? ' (رله)' : bot.kind === 'telegram' ? ' (مستقیم)' : ''));
      try {
        const r = await fetch(base + '/sendMessage', {
          method: 'POST', headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ chat_id: bot.chat,
            text: 'آزمونِ کانال — ' + new Date().toLocaleString('fa-IR') +
                  '\nاگر این را می‌بینی، پشتیبان هم از همین راه می‌رود.' })
        });
        const d = await r.json().catch(() => ({}));
        if (d.ok) { console.log('   ✓ رسید.'); continue; }
        bad++;
        console.log('   ✗ نپذیرفت: ' + (d.description || ('HTTP ' + r.status)));
        if (/chat not found/i.test(d.description || ''))
          console.log('     شناسهٔ گفتگو درست نیست، یا ربات هنوز به آن گروه اضافه نشده.');
        if (/unauthorized/i.test(d.description || ''))
          console.log('     توکن رد شد. از BotFather دوباره بگیرید و --bot-on را دوباره بزنید.');
      } catch (e) {
        bad++;
        console.log('   ✗ راه بسته است: ' + (e.message || e));
        if (bot.kind === 'telegram' && !relay)
          console.log('     api.telegram.org از این سرور باز نمی‌شود. TG_BASE در ' +
                      '/etc/sltech/env باید به رله اشاره کند.');
        else
          console.log('     میزبانِ ' + via + ' از این سرور جواب نداد.');
      }
    }
    DB.close();
    process.exit(bad ? 1 : 0);
  }

  if (!process.argv.includes('--bot-off')) {
    console.log('[ربات‌ها]');
    await show();
    DB.close();
    process.exit(0);
  }

  const which = String(process.argv[process.argv.indexOf('--bot-off') + 1] || '').toLowerCase();
  /* «tg» یعنی تلگرام، و تلگرام دو خانه دارد. کسی که می‌گوید تلگرام را
     بردار، منظورش «یکی از دو تلگرام» نیست. */
  const targets =
    which === 'tg' || which === 'telegram' ? BOT_SLOTS.filter(x => x.kind === 'telegram') :
    which === 'bale' ? BOT_SLOTS.filter(x => x.id === 'bale') :
    which === 'old' ? BOT_SLOTS.filter(x => x.id === 'old') : null;
  if (!targets) {
    console.error('[ربات‌ها] کدام کانال؟ tg (هر دو تلگرام)، bale، یا old (فقط رباتِ قدیمی).');
    DB.close();
    process.exit(2);
  }

  let touched = 0;
  for (const slot of targets) {
    const [tk, ch] = await slotValues(slot);
    if (!tk && !ch) { console.log('[ربات‌ها] ' + slot.label + ': از قبل تنظیم نبود.'); continue; }
    if (slot.where === 'sltechSite') {
      const st = (await getSetting(env, 'sltechSite', {})) || {};
      delete st[slot.keys[0]]; delete st[slot.keys[1]];
      await setSetting(env, 'sltechSite', st);
    } else {
      for (const k of slot.keys) await setSetting(env, k, '');
    }
    console.log('[ربات‌ها] ' + slot.label + ': برداشته شد.');
    touched++;
  }
  if (!touched) console.log('[ربات‌ها] چیزی عوض نشد.');
  await show();
  if (!(await siteBots(env)).length)
    console.log('⚠️  حالا هیچ کانالی نمانده: پشتیبان ساخته می‌شود ولی جایی ' +
                'نمی‌رود. در پنل، زنگوله همین را خواهد گفت.');
  DB.close();
  process.exit(0);
}

/* یک نوبتِ یادآور با دست — برای وقتی که باید دید چه می‌رود، بی
   انتظارِ شصت ثانیه */
if (process.argv.includes('--remind-now')) {
  const r = await (await import('../src/push.js')).tick(env);
  console.log('[یادآور] کارتابل‌های سررسیده: ' + r.planners);
  DB.close();
  process.exit(0);
}

if (process.argv.includes('--cron-now')) {
  await fireScheduled();
  DB.close();
  process.exit(0);
}

/* کارتابلِ نمایشی باید باشد، وگرنه دکمهٔ «همین حالا ببینم» در صفحهٔ
   اصلی به جایی نمی‌رسد. فقط وقتی اصلاً نباشد ساخته می‌شود؛ اگر
   خودتان ساختید یا پاکش کردید، دست نمی‌خورد. */
try {
  const { ensureDemoPanel } = await import('../src/admin-planer.js');
  if (await ensureDemoPanel(env)) console.log('کارتابلِ نمایشی ساخته شد: /demo/');
} catch (e) { console.error('کارتابلِ نمایشی ساخته نشد:', e?.message || e); }

server.listen(PORT, BIND, () => {
  console.log(`sltech روی http://${BIND}:${PORT}`);
  console.log(`دیتابیس: ${DB_FILE}`);
  console.log(`فایل‌ها: ${PUBLIC}`);
  console.log(SLOTS.length === 24 ? 'کرون: هر ساعت، سرِ دقیقهٔ سی گرینویچ'
    : SLOTS.length ? `کرون (UTC): ${SLOTS.map(s => s.join(':')).join('، ')}`
    : 'کرون: خاموش');
  /* فقط نامِ میزبان، نه کلِ آدرس: رمزِ رله داخلِ مسیرِ TG_BASE است و
     لاگ جایی است که کپی می‌شود و دست‌به‌دست می‌گردد. */
  let tgWhere = 'api.telegram.org (مستقیم)';
  if (cfg.TG_BASE) {
    try { tgWhere = new URL(cfg.TG_BASE).host + ' (رله)'; } catch { tgWhere = 'رله'; }
  }
  console.log(`تلگرام از راهِ: ${tgWhere}`);
  setInterval(cronTick, 20000);
  if (cfg.PUSH_OFF !== '1') setInterval(remindTick, 60000);
});

for (const sig of ['SIGTERM', 'SIGINT']) {
  process.on(sig, () => {
    console.log('خاموش می‌شود…');
    server.close(() => { DB.close(); process.exit(0); });
    setTimeout(() => { DB.close(); process.exit(0); }, 8000).unref();
  });
}

process.on('unhandledRejection', e => console.error('[unhandledRejection]', e?.stack || e));
```


<a id="serverbackupsh"></a>
## `server/backup.sh`

```bash
#!/bin/bash
# ==================== پشتیبانِ دیتابیس ====================
# روی کلادفلر دیتابیس مدیریت‌شده بود و پشتیبانش کارِ ما نبود. روی
# سرورِ خودمان هست، و این همان چیزی است که از اول گفتم یکی از سه
# هزینهٔ واقعیِ این جابه‌جایی است.
#
# «cp» کافی نیست: دیتابیس ممکن است وسطِ نوشتن باشد و کپی نیمه‌کاره
# دربیاید. «‎.backup‎» از خودِ SQLite نسخه‌ای می‌گیرد که همیشه سالم
# است، حتی وقتی سرویس در حالِ نوشتن است.
#
# هر ساعت یک نسخه. روزی یک بار هم همان نسخه در پوشهٔ «daily» کپی
# می‌شود.
#
# دو دورهٔ نگه‌داری، چون دو جور از دست دادن هست: یکی که همان ساعت
# می‌فهمی و یکی که یک هفته بعد. نسخه‌های ساعتی هفت روز می‌مانند و
# روزانه‌ها سی روز — وگرنه یا دیسک پر می‌شد یا تاریخچه کوتاه.

set -u
DB="${DB_FILE:-/var/lib/sltech/sltech.db}"
OUT="${BACKUP_DIR:-/var/backups/sltech}"
KEEP="${BACKUP_KEEP_HOURLY_DAYS:-7}"
KEEPD="${BACKUP_KEEP_DAYS:-30}"
# پیوست‌ها کنارِ دیتابیس‌اند، نه داخلش (چرایش در src/files.js). پس
# پشتیبانشان هم جداست: یک آینه، نه یک نسخه در هر ساعت — فایل‌ها
# عوض نمی‌شوند، فقط اضافه و کم می‌شوند. «--delete» عمداً نیست: اگر
# کسی فایلی را پاک کند، نسخهٔ آینه می‌ماند.
FILES="${FILES_DIR:-/var/lib/sltech/files}"
MIRROR="${BACKUP_FILES_DIR:-$OUT/files}"

STAMP=$(date +%Y-%m-%d_%H%M)
DAY=$(date +%Y-%m-%d)
# شمارهٔ پروسه در نامِ فایلِ موقت: اگر کسی دستی اجرا کند درست وقتی
# زمان‌سنج هم می‌رود، دو نسخه روی یک فایلِ موقت نمی‌نویسند.
TMP="$OUT/.tmp-$STAMP-$$.db"
FINAL="$OUT/sltech-$STAMP.db.gz"
DAILY="$OUT/daily/sltech-$DAY.db.gz"

mkdir -p "$OUT/daily"
chmod 700 "$OUT" "$OUT/daily"

if [ ! -f "$DB" ]; then
  echo "دیتابیس پیدا نشد: $DB" >&2
  exit 1
fi

# نسخهٔ سالم، بدونِ خواباندنِ سرویس
if ! sqlite3 "$DB" ".backup '$TMP'" 2>/dev/null; then
  echo "گرفتنِ نسخه نشد" >&2
  rm -f "$TMP"
  exit 1
fi

# سالم است؟ نسخهٔ خرابی که کنار گذاشته شود، از نبودنش بدتر است،
# چون آدم خیال می‌کند پشتیبان دارد.
if ! sqlite3 "$TMP" "PRAGMA integrity_check;" 2>/dev/null | grep -q '^ok$'; then
  echo "نسخه سالم نیست، دور ریخته شد" >&2
  rm -f "$TMP"
  exit 1
fi

gzip -9 -c "$TMP" > "$FINAL"
rm -f "$TMP"
chmod 600 "$FINAL"

# نسخهٔ روزانه: اولین نسخهٔ هر روز کپی می‌شود و بس. «-f» یعنی اگر
# امروز از قبل هست، دست نمی‌خورد.
[ -f "$DAILY" ] || cp -f "$FINAL" "$DAILY"

# قدیمی‌ها — هر کدام با دورهٔ خودش
find "$OUT" -maxdepth 1 -name 'sltech-*.db.gz' -type f -mtime "+$KEEP" -delete 2>/dev/null
find "$OUT/daily" -name 'sltech-*.db.gz' -type f -mtime "+$KEEPD" -delete 2>/dev/null

# آینهٔ پیوست‌ها. rsync اگر نبود، cp -a همان کار را می‌کند (کندتر).
if [ -d "$FILES" ]; then
  mkdir -p "$MIRROR"
  if command -v rsync >/dev/null 2>&1; then
    rsync -a "$FILES/" "$MIRROR/" 2>/dev/null
  else
    cp -a "$FILES/." "$MIRROR/" 2>/dev/null
  fi
  NF=$(find "$MIRROR" -type f | wc -l)
else
  NF=0
fi

SIZE=$(du -h "$FINAL" | cut -f1)
NH=$(find "$OUT" -maxdepth 1 -name 'sltech-*.db.gz' -type f | wc -l)
ND=$(find "$OUT/daily" -name 'sltech-*.db.gz' -type f | wc -l)
echo "پشتیبان: $FINAL ($SIZE) — $NH نسخهٔ ساعتی، $ND نسخهٔ روزانه، $NF پیوست"

# ---------- گزارش ----------
# تا حالا همین‌جا تمام می‌شد: یک خط چاپ می‌شد و کرون آن را جایی
# می‌ریخت که کسی نمی‌خواند. حالا نتیجه در خودِ پنل دیده می‌شود، و
# اگر نسخه‌ای ساخته نشده باشد خبرش می‌رود.
APP="${APP:-/opt/sltech/app}"
BYTES=$(stat -c %s "$FINAL" 2>/dev/null || echo 0)
if [ "${BYTES:-0}" -lt 1024 ]; then
  node "$APP/server/index.js" --notify "⚠️ پشتیبانِ SLTech ساخته نشد یا خالی است — $FINAL" >/dev/null 2>&1
  node "$APP/server/index.js" --ops-note backup "{\"ok\":false,\"size\":\"$SIZE\",\"hourly\":$NH,\"daily\":$ND,\"files\":$NF}" >/dev/null 2>&1
  exit 1
fi
node "$APP/server/index.js" --ops-note backup "{\"ok\":true,\"size\":\"$SIZE\",\"hourly\":$NH,\"daily\":$ND,\"files\":$NF}" >/dev/null 2>&1
```


<a id="serverci-setupsh"></a>
## `server/ci-setup.sh`

```bash
#!/usr/bin/env bash
# سرورِ آزمون را از صفر بالا می‌آورد — همان کاری که در
# server/vshare.setup.md دستی نوشته شده بود، یک‌جا و بی‌دست.
# گیت‌هاب‌اکشن از همین استفاده می‌کند، و روی هر ماشینِ دیگری هم کار
# می‌کند:
#
#   bash server/ci-setup.sh /tmp/vs 8911
#
# چیزی که می‌سازد: یک دیتابیسِ خالی با جدول‌ها، رمزِ ادمین، دو
# کارتابلِ آزمون، و سرویسی که روی همان پورت جواب می‌دهد.
set -u
D="${1:-/tmp/vs}"
PORT="${2:-8911}"
APP="$(cd "$(dirname "$0")/.." && pwd)"

# پورت باید آزاد باشد. اگر سرورِ اجرای قبلی هنوز زنده باشد، سرورِ
# تازه نمی‌تواند بنشیند و بی‌صدا می‌میرد — ولی curlِ پایین از همان
# سرورِ قدیمی ۲۰۰ می‌گیرد و اسکریپت می‌گوید «بالا آمد». آن‌وقت کلِ
# مجموعه روی کدِ قدیمی اجرا می‌شود و نتیجه‌اش دروغ است. یک بار همین
# شد و یک اجرای کامل هدر رفت.
if curl -s -o /dev/null --max-time 2 "http://127.0.0.1:$PORT/login" 2>/dev/null; then
  echo "پورت $PORT از قبل گرفته است — سرورِ اجرای قبلی هنوز زنده است."
  echo "اول آن را ببند، وگرنه آزمون‌ها روی کدِ قدیمی اجرا می‌شوند."
  exit 1
fi

rm -rf "$D"; mkdir -p "$D"
cat > "$D/env" <<EOT
PORT=$PORT
BIND=127.0.0.1
DB_FILE=$D/t.db
ADMIN_USER=admin
ADMIN_PASS=adminadminadmin
JWT_SECRET=testsecrettestsecrettestsecret12
PANEL_HOST=sltech.ir
SHOP_HOST=sensacare.ir
PUSH_OFF=1
BALE_BASE=http://127.0.0.1:8913
EOT

cd "$APP"
node -e "
const {DatabaseSync}=require('node:sqlite'), fs=require('fs');
const db=new DatabaseSync(process.argv[1]);
for(const f of ['schema.sql','migrations.sql']) db.exec(fs.readFileSync(f,'utf8'));
" "$D/t.db"

node --input-type=module -e "
import { hashPassword } from './src/pass.js';
import { DatabaseSync } from 'node:sqlite';
const db = new DatabaseSync(process.argv[1]);
const put = (k,v)=> db.prepare('INSERT INTO settings(k,v) VALUES(?,?) ON CONFLICT(k) DO UPDATE SET v=excluded.v').run(k, JSON.stringify(v));
put('adminPlanerUser','admin');
put('adminPlanerPassHash', await hashPassword('adminadminadmin'));
put('adminPlanerPassGen', 1);
" "$D/t.db"

(set -a; . "$D/env"; set +a; nohup node server/index.js > "$D/log" 2>&1 &)

for i in $(seq 1 60); do
  code=$(curl -s -o /dev/null --max-time 2 -w '%{http_code}' "http://127.0.0.1:$PORT/login" 2>/dev/null)
  [ "$code" = "200" ] && { echo "سرورِ آزمون بالا آمد روی $PORT"; break; }
  sleep 0.5
done
[ "${code:-}" = "200" ] || { echo "بالا نیامد:"; tail -20 "$D/log"; exit 1; }

# کارتابل‌های آزمون. اسکریپت بار دوم هم باید کار کند، پس «از قبل هست»
# خطا نیست.
mk(){
  curl -s -c "$D/ck" -X POST "http://127.0.0.1:$PORT/api/admin.planer/signin" \
    -H 'Content-Type: application/json' \
    -d '{"user":"admin","password":"adminadminadmin"}' >/dev/null
  curl -s -b "$D/ck" -X POST "http://127.0.0.1:$PORT/api/admin.planer/planners" \
    -H 'Content-Type: application/json' -d "$1" >/dev/null
}
mk '{"slug":"siamak","name":"سیامک","kind":"it","user":"siamak"}'
mk '{"slug":"sina","name":"سینا","kind":"fin","user":"sina"}'
curl -s -b "$D/ck" -X POST "http://127.0.0.1:$PORT/api/admin.planer/planners/siamak/password" \
  -H 'Content-Type: application/json' -d '{"password":"siamaksiamak"}' >/dev/null
curl -s -b "$D/ck" -X POST "http://127.0.0.1:$PORT/api/admin.planer/planners/sina/password" \
  -H 'Content-Type: application/json' -d '{"password":"sinasinasina"}' >/dev/null

# ---------- بخش‌های اشتراکی ----------
# vshare-ui.test.mjs یک گروه، دو اشتراک و سه سرورِ نمونه می‌خواهد.
# این تکه در vshare.setup.md دستی نوشته شده بود و این‌جا جا مانده
# بود — نتیجه‌اش این شد که آن آزمون روی هر ماشینی جز لپ‌تاپِ کسی که
# یک بار دستی راهش انداخته بود قرمز می‌شد، و روی CI هم همین‌طور.
j(){ curl -s -b "$D/ck" -H 'Content-Type: application/json' "$@"; }
API="http://127.0.0.1:$PORT/api/admin.planer"

j -X POST "$API/orgs" -d '{"name":"گروه آزمون","members":["siamak","sina"]}' >/dev/null
ORG=$(j "$API/orgs" | node -e "
let s='';process.stdin.on('data',d=>s+=d).on('end',()=>{
  try{ const j=JSON.parse(s); process.stdout.write(String((j.items&&j.items[0]&&j.items[0].id)||'')); }
  catch(e){ process.stdout.write(''); }});")
if [ -n "$ORG" ]; then
  j -X POST "$API/view-shares" -d "{\"owner\":\"siamak\",\"view\":\"servers\",\"org\":\"$ORG\",\"w\":true}"  >/dev/null
  j -X POST "$API/view-shares" -d "{\"owner\":\"siamak\",\"view\":\"checklist\",\"org\":\"$ORG\",\"w\":false}" >/dev/null
  echo "گروه و دو بخشِ اشتراکی ساخته شد."
else
  echo "⚠️  شناسهٔ گروه خوانده نشد — آزمونِ بخش‌های اشتراکی خواهد افتاد."
fi

# سه سرورِ نمونه در دادهٔ سیامک. آزمون انتظارِ srv-a تا srv-c دارد.
node -e '
const {DatabaseSync}=require("node:sqlite");
const db=new DatabaseSync(process.argv[1]);
const vm=[["srv-a","10.0.0.11",120,12],["srv-b","10.0.0.12",240,20],["srv-c","10.0.0.13",80,8]]
  .map(([server,location,sizeUsed,sizeVib])=>({ server, location, sizeUsed, sizeVib,
      schedule:"هر شب", lastRestore:"۱۴۰۵/۰۶/۰۱", lastFullBackup:"۱۴۰۵/۰۷/۰۱", storage:"NAS" }));
const cur=db.prepare("SELECT v FROM kartabl WHERE k=?").get("db");
const obj=cur&&cur.v?JSON.parse(cur.v):{}; obj.vm=vm;
db.prepare("INSERT INTO kartabl(k,v,rev,updated) VALUES(?,?,1,?) ON CONFLICT(k) DO UPDATE SET v=excluded.v, rev=kartabl.rev+1, updated=excluded.updated")
  .run("db", JSON.stringify(obj), Date.now());
' "$D/t.db"


# ---------- دادهٔ پایه ----------
# چند آزمون به داده‌ای تکیه می‌کنند که هیچ‌جا در کد نبود و فقط روی
# دیتابیسِ لپ‌تاپِ کسی که یک بار دستی ساخته بودش وجود داشت:
# چک‌لیستِ ریموت (aria)، شرکت‌ها و یادداشتِ بازدید (rownote). نتیجه‌اش
# این شد که CI ماه‌ها قرمز بود و محلی سبز — و قرمزِ همیشگی یعنی کسی
# دیگر نگاهش نمی‌کند.
node -e '
const {DatabaseSync}=require("node:sqlite");
const db=new DatabaseSync(process.argv[1]);
const get=k=>{ const r=db.prepare("SELECT v FROM kartabl WHERE k=?").get(k); return r&&r.v?JSON.parse(r.v):{}; };
const put=(k,o)=> db.prepare("INSERT INTO kartabl(k,v,rev,updated) VALUES(?,?,1,?) ON CONFLICT(k) DO UPDATE SET v=excluded.v, rev=kartabl.rev+1, updated=excluded.updated")
  .run(k, JSON.stringify(o), Date.now());

const st=get("state");
/* پانزده ستونِ تقویمِ بررسیِ ریموت. خالی‌اند، همان‌طور که در کارتابلِ
   واقعی هم تا وقتی کسی تاریخ نگذاشته خالی‌اند؛ خانه‌های جدول از
   همین تعداد ساخته می‌شوند. */
if(!Array.isArray(st.remoteCheckDates) || !st.remoteCheckDates.length)
  st.remoteCheckDates = Array.from({length:15}, ()=> "");
if(!st.remoteChecks || typeof st.remoteChecks!=="object") st.remoteChecks={};
put("state", st);

const d=get("db");
if(!Array.isArray(d.roster) || !d.roster.length)
  d.roster = [{server:"srv-ا"},{server:"srv-ب"},{server:"srv-ج"}];
/* یک شرکت با سه بازدید، که یکی‌شان یادداشت دارد: rownote هم وجودِ
   مداد را می‌سنجد و هم حالتِ «یادداشت دارد» را. */
if(!d.companies || !Object.keys(d.companies).length)
  d.companies = { "احیا": [
    {dateStr:"۱۴۰۴.۰۱.۰۱", time:"۱۰m", type:"onsite"},
    {dateStr:"۱۴۰۴.۰۲.۰۲", time:"۲۰m", type:"remote"},
    {dateStr:"۱۴۰۴.۰۳.۰۳", time:"۳۰m", type:"onsite", note:"سوییچِ طبقهٔ دوم عوض شد."}
  ] };
put("db", d);
' "$D/t.db"
echo "دادهٔ پایه نشست: چک‌لیستِ ریموت، شرکت‌ها."

echo "کارتابل‌های آزمون آماده‌اند." 
```


<a id="servergosh"></a>
## `server/go.sh`

```bash
#!/bin/bash
# ==================== جابه‌جاییِ sltech.ir ====================
# هر مرحله یک دستور. روی سرور، با کاربرِ root:
#
#   bash /opt/sltech/app/server/go.sh 1     سرویس و پشتیبانِ ساعتی
#   bash /opt/sltech/app/server/go.sh 2     گواهیِ sltech.ir و www
#   bash /opt/sltech/app/server/go.sh 3     nginx (هنوز چیزی عوض نمی‌شود)
#   bash /opt/sltech/app/server/go.sh 4     تازه کردنِ داده از D1
#   bash /opt/sltech/app/server/go.sh 5     بعد از عوض کردنِ DNS
#
# و آوردنِ فروشگاه روی همین سرور، جدا از کارتابل:
#
#   bash /opt/sltech/app/server/go.sh 6     سرویس و دیتابیسِ جدای فروشگاه
#   bash /opt/sltech/app/server/go.sh 7     گواهیِ sensacare.ir و www
#   bash /opt/sltech/app/server/go.sh 8     nginx (هنوز چیزی عوض نمی‌شود)
#   bash /opt/sltech/app/server/go.sh 9     دادهٔ تازه، درست پیش از تعویض
#   bash /opt/sltech/app/server/go.sh 10    بعد از عوض کردنِ DNS
#
# «set -e» عمداً نیست: یک بار جلسهٔ SSH را بست. به‌جایش هر قدم خودش
# بررسی می‌شود و اسکریپت با پیامِ روشن می‌ایستد.

APP=/opt/sltech/app
ENVF=/etc/sltech/env
DBF=/var/lib/sltech/sltech.db
CFINI=/root/.secrets/cf.ini
CERT=new.sltech.ir
DOMAINS="-d new.sltech.ir -d sltech.ir -d www.sltech.ir"

# --- فروشگاه ---
SENVF=/etc/sensa/env
SDBF=/var/lib/sensa/sensa.db
SCERT=sensacare.ir
SDOMAINS="-d sensacare.ir -d www.sensacare.ir"
SPORT=8788

say()  { printf '\n\033[1m== %s\033[0m\n' "$*"; }
ok()   { printf '   \033[32mok\033[0m   %s\n' "$*"; }
bad()  { printf '   \033[31mBAD\033[0m  %s\n' "$*"; }
note() { printf '        %s\n' "$*"; }
die()  { printf '\n\033[31m%s\033[0m\n\n' "$*"; exit 1; }

# شمردنِ سطرهای یک جدول، در ROWS.
#
# جوابش تصمیم می‌گیرد که کاری دوباره انجام شود یا نه، و «صفر» یعنی
# انجام شده. پس اگر شمردن نشود — sqlite3 نباشد، فایل قفل باشد، جدول
# نباشد — نباید صفر برگرداند: با آن صفرِ دروغین، جدا کردنِ دیتابیسِ
# کارتابل بی‌صدا رد می‌شد و دو سایت روی یک داده می‌ماندند. پس فقط
# «فایل نیست» صفرِ واقعی است؛ بقیه ایستادنِ کار است.
#
# و در ROWS، نه با echo: die داخلِ $( ) فقط زیرپوسته را می‌کشد و
# کارِ اصلی با دستِ خالی جلو می‌رود.
# curl، ولی صبور: تا کدِ خواسته‌شده بیاید یا مهلت تمام شود. کد را
# چاپ می‌کند و اگر نرسید ۱ برمی‌گرداند.
#
# «systemctl reload nginx» فوری نیست؛ چند لحظه کارگرهای قدیمی با
# تنظیماتِ قبلی جواب می‌دهند. در آن چند لحظه دامنه‌ای که بلوکش تازه
# اضافه شده بلوکِ خودش را ندارد و می‌افتد به اولین بلوکِ ۴۴۳ — که
# اتفاقاً بلوکِ www است و ۳۰۱ می‌دهد. یک بار همین، مرحلهٔ ۸ را واداشت
# که سایتِ سالم را «خراب» اعلام کند.
waitfor() {
  local want=$1 tries=$2; shift 2
  local i code=000
  for i in $(seq 1 "$tries"); do
    code=$(curl -sk --max-time 10 -o /dev/null -w '%{http_code}' "$@")
    if [ "$code" = "$want" ]; then echo "$code"; return 0; fi
    sleep 1
  done
  echo "$code"
  return 1
}

# یک توکن برای دو کار لازم است و هر بار یکی‌اش کم بود: بارِ اول
# دسترسیِ zone فروشگاه نبود و certbot افتاد، بارِ دوم توکنِ تازه
# دسترسیِ D1 نداشت و wrangler افتاد. متنِ خطای wrangler هم فقط
# می‌گوید «Authentication error». پس خودمان می‌گوییم چه کم است.
d1hint() {
  bad "توکنِ کلادفلر دسترسیِ D1 ندارد."
  note "My Profile → API Tokens → همان توکن → Edit"
  note "در Permissions یک ردیف اضافه کن:  Account → D1 → Edit"
  note "ردیفِ Zone → DNS → Edit را هم نگه دار؛ هر دو لازم است."
  note "توکن عوض نمی‌شود، پس $CFINI دست‌نخورده می‌ماند."
  die "دسترسی را اضافه کن و همین مرحله را دوباره بزن."
}

# نام‌های داخلِ گواهیِ فروشگاه — چه با توکن گرفته باشیم چه دستی.
#   certnames <نامِ گواهی> <دامنه> ...
certnames() {
  local cert=$1; shift
  local names d
  names=$(openssl x509 -in "/etc/letsencrypt/live/$cert/fullchain.pem" -noout -text \
          | grep -A1 'Subject Alternative Name' | tail -1 | tr -d ' ')
  note "$names"
  for d in "$@"; do
    case "$names" in *"DNS:$d"*) ok "$d پوشش دارد" ;; *) bad "$d در گواهی نیست" ;; esac
  done
}

# دامنه باید به همین سرور برسد، وگرنه webroot بی‌معنی است.
resolves() {
  local ip; ip=$(getent ahostsv4 "$1" | awk '{print $1}' | head -1)
  [ "$ip" = "185.231.112.152" ] || die "$1 به $ip می‌رسد، نه به این سرور."
}

# بردنِ یک گواهی از روشِ کلادفلری به webroot:
#   towebroot <نامِ گواهی> "<آرگومان‌های -d>" <دامنه> ...
#
# تا وقتی گواهی‌ها با dns-cloudflare تازه می‌شوند، سرور به توکنِ
# کلادفلر بند است. حالا که هر دو دامنه روی همین سرورند، خودش جوابِ
# ACME را می‌دهد و توکن دیگر لازم نیست.
towebroot() {
  local cert=$1 doms=$2; shift 2
  install -d /var/www/acme
  # --force-renewal لازم است: بی آن certbot می‌بیند گواهی هنوز تازه
  # است، کاری نمی‌کند، و روشِ تازه‌شوی در پرونده همان قبلی می‌ماند.
  certbot certonly --webroot -w /var/www/acme \
    --cert-name "$cert" $doms \
    --non-interactive --agree-tos --force-renewal \
    || die "گواهیِ $cert با روشِ webroot گرفته نشد. متنِ خطا را بفرست."

  certnames "$cert" "$@"
  if grep -q 'authenticator = webroot' "/etc/letsencrypt/renewal/$cert.conf"
    then ok "$cert از این پس خودکار تازه می‌شود"
    else bad "روشِ تازه‌شویِ $cert عوض نشد"
  fi
  certbot renew --cert-name "$cert" --dry-run >/dev/null 2>&1 \
    && ok "تازه‌شویِ آزمایشیِ $cert گرفت" || bad "تازه‌شویِ آزمایشیِ $cert رد شد"
}

ROWS=0
rows() {
  ROWS=0
  [ -s "$1" ] || return 0
  local n
  n=$(sqlite3 "$1" "SELECT COUNT(*) FROM \"$2\";" 2>/dev/null)
  case "$n" in
    '' | *[!0-9]*) die "شمردنِ جدولِ «$2» در $1 نشد. sqlite3 نصب است؟ فایل قفل نیست؟" ;;
  esac
  ROWS=$n
}

[ "$(id -u)" = 0 ] || die "با کاربرِ root اجرا کن."
[ -d "$APP" ]      || die "برنامه در $APP نیست."

STEP="${1:-}"

# ---------------------------------------------------------------
step1() {
  say "۱ · کد و سرویس"
  git -C "$APP" pull --ff-only || die "git pull نشد. خروجی‌اش را بفرست."
  ok "کد به‌روز شد: $(git -C "$APP" log --oneline -1)"

  # کرونِ سرور تا پیش از جابه‌جاییِ دامنه باید خاموش بماند، وگرنه از
  # روی دیتابیسِ کهنه پشتیبان می‌فرستد و با نسخه‌های کلادفلر قاطی می‌شود.
  if grep -q '^CRON_UTC=-' "$ENVF" 2>/dev/null; then
    ok "کرونِ برنامه خاموش است (درست — تا مرحلهٔ ۵ همین‌طور می‌ماند)"
  else
    printf 'CRON_UTC=-\n' >> "$ENVF"
    ok "کرونِ برنامه خاموش شد تا وقتِ جابه‌جایی"
  fi

  systemctl restart sltech
  sleep 3
  if [ "$(systemctl is-active sltech)" = active ]; then ok "سرویس بالاست"
  else bad "سرویس بالا نیامد"; journalctl -u sltech -n 20 --no-pager; exit 1; fi

  local code
  code=$(curl -s -o /dev/null -w '%{http_code}' -H 'Host: sltech.ir' http://127.0.0.1:8787/)
  [ "$code" = 200 ] && ok "خودِ برنامه جواب می‌دهد ($code)" || bad "برنامه $code داد"

  code=$(curl -s -o /dev/null -w '%{http_code}' https://new.sltech.ir/)
  [ "$code" = 200 ] && ok "از بیرون هم ($code)" || bad "new.sltech.ir -> $code"

  say "۲ · پشتیبانِ ساعتیِ دیتابیس"
  install -d -m 700 -o sltech -g sltech /var/backups/sltech /var/backups/sltech/daily
  install -m 644 "$APP/server/sltech-backup.service" /etc/systemd/system/
  install -m 644 "$APP/server/sltech-backup.timer"   /etc/systemd/system/
  chmod +x "$APP/server/backup.sh"
  systemctl daemon-reload
  systemctl enable --now sltech-backup.timer >/dev/null 2>&1
  ok "زمان‌سنج نصب و روشن شد"

  systemctl start sltech-backup.service
  sleep 6
  if ls /var/backups/sltech/*.db.gz >/dev/null 2>&1; then
    ok "یک نسخه همین حالا گرفته شد"
    ls -lh /var/backups/sltech/*.db.gz | tail -3 | while read -r l; do note "$l"; done
  else
    bad "نسخه‌ای ساخته نشد"; journalctl -u sltech-backup -n 15 --no-pager
  fi
  systemctl list-timers sltech-backup --no-pager | head -3 | while read -r l; do note "$l"; done

  say "تمام شد. حالا مرحلهٔ ۲."
  note "برای مرحلهٔ ۲ یک توکنِ کلادفلر لازم است، با دو دسترسی:"
  note "  Zone  -> DNS      -> Edit   روی sltech.ir"
  note "  Account -> D1     -> Edit"
  note "بسازش و بگذارش در $CFINI به این شکل (فقط همین یک خط):"
  note "  dns_cloudflare_api_token = ..."
  note "دستورش:  install -d -m 700 /root/.secrets && nano $CFINI"
}

# ---------------------------------------------------------------
step2() {
  say "گواهی برای sltech.ir و www"
  [ -s "$CFINI" ] || die "$CFINI نیست یا خالی است. اول توکن را آن‌جا بگذار."
  chmod 600 "$CFINI"
  grep -q 'dns_cloudflare_api_token' "$CFINI" || die "$CFINI باید خطِ dns_cloudflare_api_token داشته باشد."

  if ! command -v certbot >/dev/null; then
    apt-get update -qq && apt-get install -y -qq certbot || die "certbot نصب نشد."
  fi
  if ! python3 -c 'import certbot_dns_cloudflare' 2>/dev/null; then
    apt-get install -y -qq python3-certbot-dns-cloudflare || die "افزونهٔ کلادفلر نصب نشد."
  fi
  ok "certbot و افزونهٔ کلادفلر آماده‌اند"

  # روشِ فایلی (HTTP-01) این‌جا کار نمی‌کند: تا رکورد عوض نشده،
  # sltech.ir به ورکر می‌رود نه به این سرور. پس DNS-01.
  say "گرفتنِ گواهی (یکی دو دقیقه طول می‌کشد)"
  certbot certonly --dns-cloudflare \
    --dns-cloudflare-credentials "$CFINI" \
    --dns-cloudflare-propagation-seconds 30 \
    --cert-name "$CERT" $DOMAINS \
    --non-interactive --agree-tos --keep-until-expiring \
    --expand || die "گواهی گرفته نشد. متنِ خطا را بفرست."

  local names
  names=$(openssl x509 -in "/etc/letsencrypt/live/$CERT/fullchain.pem" -noout -text \
          | grep -A1 'Subject Alternative Name' | tail -1 | tr -d ' ')
  note "$names"
  for d in new.sltech.ir sltech.ir www.sltech.ir; do
    case "$names" in *"DNS:$d"*) ok "$d پوشش دارد" ;; *) bad "$d در گواهی نیست" ;; esac
  done
  say "تمام شد. حالا مرحلهٔ ۳."
}

# ---------------------------------------------------------------
step3() {
  say "nginx"
  [ -f "/etc/letsencrypt/live/$CERT/fullchain.pem" ] || die "گواهی نیست. اول مرحلهٔ ۲."
  install -d /var/www/acme
  local bak="/etc/nginx/sites-available/sltech.bak.$(date +%s)"
  cp -f /etc/nginx/sites-available/sltech "$bak" 2>/dev/null
  install -m 644 "$APP/server/nginx-sltech.conf" /etc/nginx/sites-available/sltech
  ln -sf /etc/nginx/sites-available/sltech /etc/nginx/sites-enabled/sltech
  rm -f /etc/nginx/sites-enabled/default

  # اگر تنظیمات ایراد داشت، فایلِ معیوب نباید بماند. nginxِ در حالِ
  # کار با تنظیماتِ قبلی زنده است و چیزی نمی‌افتد، ولی اولین restart —
  # حتی یکی که certbot موقعِ تمدید می‌زند — سایت را می‌خواباند. پس
  # همان‌جا برمی‌گردانیم.
  if ! nginx -t; then
    if [ -f "$bak" ]; then
      cp -f "$bak" /etc/nginx/sites-available/sltech
      bad "تنظیماتِ تازه برگردانده شد؛ فایلِ قبلی دوباره سرِ جایش است."
    else
      rm -f /etc/nginx/sites-enabled/sltech
      bad "تنظیماتِ تازه برداشته شد."
    fi
    die "تنظیماتِ nginx ایراد دارد. متنِ بالا را بفرست."
  fi
  systemctl reload nginx
  ok "nginx بارگذاری شد"

  local code loc
  code=$(waitfor 200 15 https://new.sltech.ir/) \
    && ok "new.sltech.ir هنوز ۲۰۰ می‌دهد" || bad "new.sltech.ir -> $code"
  code=$(waitfor 200 15 --resolve sltech.ir:443:127.0.0.1 https://sltech.ir/) \
    && ok "sltech.ir روی همین سرور جواب می‌دهد ($code)" || bad "sltech.ir -> $code"
  # مقصدِ ۳۰۱ سنجیده می‌شود نه خودش: هر بلوکِ ناشناسی هم ۳۰۱ می‌دهد.
  loc=$(curl -sk --max-time 10 --resolve www.sltech.ir:443:127.0.0.1 \
        -o /dev/null -w '%{redirect_url}' https://www.sltech.ir/)
  [ "$loc" = "https://sltech.ir/" ] \
    && ok "www به بدونِ www می‌رود ($loc)" || bad "www می‌رود به $loc"

  note "برای کاربران هنوز هیچ چیز عوض نشده — DNS هنوز به کلادفلر است."
  say "تمام شد. حالا مرحلهٔ ۴."
}

# ---------------------------------------------------------------
step4() {
  say "تازه کردنِ داده از D1"
  [ -s "$CFINI" ] || die "$CFINI نیست."
  local tok
  tok=$(sed -n 's/^dns_cloudflare_api_token *= *//p' "$CFINI" | head -1)
  [ -n "$tok" ] || die "توکن در $CFINI خوانده نشد."

  local out=/var/lib/sltech/d1-$(date +%Y%m%d-%H%M).sql
  say "خروجی گرفتن از D1 (چند دقیقه)"
  # از داخلِ خودِ پوشه اجرا می‌شود تا wrangler.toml را پیدا کند، و با
  # همان نسخه‌ای که در package.json هست — نه «latest»، که یک روز
  # می‌تواند رفتارش عوض شود.
  ( cd "$APP" && CLOUDFLARE_API_TOKEN="$tok" \
    npx --yes wrangler@4 d1 export sensa-db --remote --output "$out" ) \
    || d1hint
  [ -s "$out" ] || die "فایلِ خروجی خالی است."
  ok "گرفته شد: $out ($(du -h "$out" | cut -f1))"

  say "ریختن داخلِ دیتابیسِ سرور"
  systemctl stop sltech
  node "$APP/server/import-d1.js" "$out" || { systemctl start sltech; die "وارد کردن نشد. دیتابیسِ قبلی دست‌نخورده است."; }
  chown sltech:sltech "$DBF"
  systemctl start sltech
  sleep 3
  [ "$(systemctl is-active sltech)" = active ] && ok "سرویس دوباره بالا آمد" || bad "سرویس بالا نیامد"

  local code
  code=$(curl -s -o /dev/null -w '%{http_code}' https://new.sltech.ir/)
  [ "$code" = 200 ] && ok "و جواب می‌دهد ($code)" || bad "new.sltech.ir -> $code"
  systemctl start sltech-backup.service
  ok "یک پشتیبان از دادهٔ تازه هم گرفته شد"

  say "حالا نوبتِ DNS — این تنها قدمی است که کاربران می‌بینند"
  note "در کلادفلر، DNS دامنهٔ sltech.ir:"
  note "  ۱) رکوردهای Worker برای «sltech.ir» و «www» را پاک کن"
  note "  ۲) به‌جایشان دو رکوردِ A بگذار به 185.231.112.152"
  note "  ۳) هر دو خاکستری (DNS only)، نه نارنجی"
  note "رکوردهای «new» و «tg» دست نخورند."
  note "بعدش:  bash $APP/server/go.sh 5"
}

# ---------------------------------------------------------------
step5() {
  say "بعد از DNS"
  local ip code
  ip=$(getent ahostsv4 sltech.ir | awk '{print $1}' | head -1)
  note "sltech.ir الان به $ip می‌رسد"
  if [ "$ip" != "185.231.112.152" ]; then
    bad "هنوز به این سرور نرسیده. چند دقیقه صبر کن و دوباره بزن."
    exit 1
  fi
  ok "روی همین سرور نشست"

  # تا پیش از جابه‌جایی، PANEL_HOST روی دامنهٔ آزمایشی بود — وگرنه
  # new.sltech.ir صفحهٔ کارتابل را نشان نمی‌داد. حالا که دامنهٔ اصلی
  # به این سرور رسیده، باید همان باشد، وگرنه برنامه sltech.ir را
  # «دامنهٔ ناشناس» می‌بیند و فروشگاه را سرو می‌کند. یک بار همین اتفاق
  # افتاد و سایت با آدرسِ درست، محتوای آن یکی سایت را نشان داد.
  if grep -q '^PANEL_HOST=sltech\.ir$' "$ENVF"; then
    ok "PANEL_HOST درست است"
  else
    if grep -q '^PANEL_HOST=' "$ENVF"; then
      sed -i 's|^PANEL_HOST=.*|PANEL_HOST=sltech.ir|' "$ENVF"
    else
      printf '\nPANEL_HOST=sltech.ir\n' >> "$ENVF"
    fi
    ok "PANEL_HOST روی sltech.ir تنظیم شد"
  fi

  say "روشن کردنِ کرون"
  sed -i '/^CRON_UTC=-$/d' "$ENVF"
  systemctl restart sltech
  sleep 3
  systemctl is-active sltech >/dev/null && ok "سرویس با کرونِ ساعتی بالا آمد" || bad "سرویس بالا نیامد"

  for u in https://sltech.ir/ https://sltech.ir/login https://www.sltech.ir/; do
    code=$(curl -s -o /dev/null -w '%{http_code}' "$u")
    case "$code" in 200|301) ok "$u -> $code" ;; *) bad "$u -> $code" ;; esac
  done

  # ۲۰۰ گرفتن کافی نیست: وقتی PANEL_HOST غلط بود، sltech.ir هم ۲۰۰
  # می‌داد — فقط محتوایش مالِ آن یکی سایت بود. پس محتوا سنجیده می‌شود.
  if curl -s -H 'Host: sltech.ir' http://127.0.0.1:8787/ | grep -q planList; then
    ok "و محتوایش واقعاً صفحهٔ SLTech است، نه فروشگاه"
  else
    bad "روی sltech.ir محتوای درست سرو نمی‌شود — PANEL_HOST را ببین"
  fi
  journalctl -u sltech -n 6 --no-pager | grep -i 'کرون' | while read -r l; do note "$l"; done

  say "تمام"
  note "یک نوبتِ پشتیبان را صبر کن (سرِ دقیقهٔ ۳۰) و ببین زیپ در تلگرام آمد."
  note "و در پنل مدیر، «وصل کردن ربات‌ها به سایت» را بزن."
}

# ===================================================================
#                       فروشگاه — sensacare.ir
# ===================================================================

# ---------------------------------------------------------------
step6() {
  say "۶ · سرویس و دیتابیسِ جدای فروشگاه"
  [ -s "$CFINI" ] || die "$CFINI نیست. همان توکنِ کلادفلر لازم است."
  local tok; tok=$(sed -n 's/^dns_cloudflare_api_token *= *//p' "$CFINI" | head -1)
  [ -n "$tok" ] || die "توکن در $CFINI خوانده نشد."

  install -d -m 755 /etc/sensa
  install -d -m 700 -o sltech -g sltech /var/lib/sensa /var/backups/sensa /var/backups/sensa/daily

  # این مرحله باید بشود دوباره زد. بارِ اول همین‌جا تا نیمه رفت و روی
  # فایلِ تنظیمات افتاد؛ اگر کلِ کار را از نو می‌کرد، یعنی یک خروجیِ
  # دیگر از D1 و یک بار دیگر خواباندنِ کارتابل، بی‌هیچ سودی. دادهٔ تازه
  # هم مهم نیست: مرحلهٔ ۹ درست پیش از تعویضِ DNS دوباره می‌گیرد.
  rows "$SDBF" products
  local have=$ROWS
  if [ "$have" -gt 0 ]; then
    ok "دیتابیسِ فروشگاه از قبل هست ($have محصول) — دوباره نمی‌گیریم"
  else
    say "خروجی گرفتن از D1"
    local out=/var/lib/sensa/d1-$(date +%Y%m%d-%H%M).sql
    ( cd "$APP" && CLOUDFLARE_API_TOKEN="$tok" \
      npx --yes wrangler@4 d1 export sensa-db --remote --output "$out" ) \
      || d1hint
    [ -s "$out" ] || die "فایلِ خروجی خالی است."
    ok "گرفته شد ($(du -h "$out" | cut -f1))"

    say "ساختنِ دیتابیسِ فروشگاه"
    DB_FILE="$SDBF" node "$APP/server/import-d1.js" "$out" || die "وارد کردن نشد."

    say "جدا کردنِ داده — جدول‌های کارتابل از این نسخه می‌روند"
    node "$APP/server/split-db.js" "$SDBF" shop --yes || die "جدا کردن نشد."
  fi

  rows "$DBF" products
  if [ "$ROWS" -eq 0 ]; then
    ok "سمتِ کارتابل از قبل جدا شده — دست نمی‌زنیم"
  else
    say "و از سمتِ کارتابل، جدول‌های فروشگاه"
    systemctl stop sltech
    node "$APP/server/split-db.js" "$DBF" panel --yes || { systemctl start sltech; die "جدا کردن نشد."; }
    chown sltech:sltech "$DBF"
    systemctl start sltech
    sleep 3
    [ "$(systemctl is-active sltech)" = active ] && ok "کارتابل دوباره بالا آمد" || die "کارتابل بالا نیامد"
  fi

  say "تنظیماتِ سرویسِ فروشگاه"
  if [ ! -f "$SENVF" ]; then
    {
      printf 'PORT=%s\nBIND=127.0.0.1\n' "$SPORT"
      printf 'DB_FILE=%s\n' "$SDBF"
      printf 'PUBLIC_HOST=sensacare.ir\nSHOP_HOST=sensacare.ir\n'
      # کارهای کارتابل مالِ آن یکی سرویس است.
      printf 'KARTABL_JOBS=off\n'
      # تا پیش از تعویضِ دامنه، کرون خاموش: وگرنه از روی نسخه‌ای که
      # هنوز زنده نیست برای مشتری‌ها پیام می‌رود.
      printf 'CRON_UTC=-\n'
      # کلیدهایی که از تنظیماتِ کارتابل برمی‌داریم — رله و رمزها.
      grep -E '^(TG_BASE|BALE_BASE|JWT_SECRET|SMS_|ADMIN_|BOT_SECRET)' "$ENVF" 2>/dev/null
    } > "$SENVF"
    ok "$SENVF ساخته شد"
  else
    ok "$SENVF از قبل هست، دست نخورد"
  fi

  # سرویس با کاربرِ sltech بالا می‌آید، نه root. اگر این فایل ۶۰۰ و مالِ
  # root بماند، سرویس با EACCES می‌افتد — همان چیزی که یک بار خورد.
  # گروهش sltech و حالتش ۶۴۰: سرویس می‌خواند، بقیه نه.
  chown root:sltech "$SENVF"
  chmod 640 "$SENVF"
  if command -v runuser >/dev/null 2>&1; then
    runuser -u sltech -- test -r "$SENVF" \
      || die "کاربرِ sltech نمی‌تواند $SENVF را بخواند"
    ok "برای کاربرِ sltech خواندنی است"
  else
    note "runuser نبود؛ خواندنی بودنِ $SENVF چک نشد"
  fi

  chown sltech:sltech "$SDBF"

  install -m 644 "$APP/server/sensa.service" /etc/systemd/system/
  systemctl daemon-reload
  systemctl enable --now sensa >/dev/null 2>&1
  sleep 3
  if [ "$(systemctl is-active sensa)" = active ]; then ok "سرویسِ فروشگاه بالاست"
  else bad "بالا نیامد"; journalctl -u sensa -n 20 --no-pager; exit 1; fi

  local code
  code=$(curl -s -o /dev/null -w '%{http_code}' -H 'Host: sensacare.ir' "http://127.0.0.1:$SPORT/")
  [ "$code" = 200 ] && ok "و جواب می‌دهد ($code)" || bad "فروشگاه $code داد"
  if curl -s -H 'Host: sensacare.ir' "http://127.0.0.1:$SPORT/" | grep -q planList; then
    bad "محتوایش اس‌ال‌تک است، نه فروشگاه — PANEL_HOST را در $SENVF ببین"
  else
    ok "و محتوایش فروشگاه است"
  fi

  say "تمام شد. حالا مرحلهٔ ۷."
}

# ---------------------------------------------------------------
step7() {
  say "۷ · گواهی برای sensacare.ir"
  [ -s "$CFINI" ] || die "$CFINI نیست."
  # توکنی که برای sltech.ir ساخته شده بود فقط همان zone را می‌دید، و
  # certbot با «Unable to determine zone_id» می‌افتاد — پیامی که معلوم
  # نمی‌کند اشکال از توکن است. پس اول خودمان می‌پرسیم.
  local tok zones
  tok=$(sed -n 's/^dns_cloudflare_api_token *= *//p' "$CFINI" | head -1)
  [ -n "$tok" ] || die "توکنی در $CFINI نیست."
  zones=$(curl -s -H "Authorization: Bearer $tok" \
    'https://api.cloudflare.com/client/v4/zones?name=sensacare.ir' \
    | grep -o '"id":"[0-9a-f]\{32\}"' | head -1)
  if [ -z "$zones" ]; then
    bad "توکنِ کلادفلر دامنهٔ sensacare.ir را نمی‌بیند."
    note "در کلادفلر → My Profile → API Tokens توکن را Edit کن و"
    note "در Zone Resources، هم sltech.ir و هم sensacare.ir را بده"
    note "(یا All zones). دسترسی: Zone → DNS → Edit."
    note "بعد توکنِ تازه را در $CFINI بگذار و همین مرحله را دوباره بزن."
    exit 1
  fi
  ok "توکن، zone فروشگاه را می‌بیند"

  # روشِ فایلی کار نمی‌کند: تا رکورد عوض نشده، sensacare.ir به ورکر
  # می‌رود نه به این سرور. پس DNS-01، مثل دفعهٔ قبل.
  certbot certonly --dns-cloudflare \
    --dns-cloudflare-credentials "$CFINI" \
    --dns-cloudflare-propagation-seconds 30 \
    --cert-name "$SCERT" $SDOMAINS \
    --non-interactive --agree-tos --keep-until-expiring --expand \
    || die "گواهی گرفته نشد. متنِ خطا را بفرست."

  certnames "$SCERT" sensacare.ir www.sensacare.ir
  say "تمام شد. حالا مرحلهٔ ۸."
}

# ---------------------------------------------------------------
# ۷م · همان گواهی، بدونِ هیچ توکنی
#
# توکنِ کلادفلر فقط zone اس‌ال‌تک را می‌دید و درست کردنش گیر کرد. این
# راه از توکن رد می‌شود: certbot مقدارِ TXT را می‌دهد، تو در پنلِ
# کلادفلر می‌گذاری. برای گرفتنِ گواهی پیش از تعویضِ DNS همین بس است.
#
# اما این گواهی خودش تازه نمی‌شود، و گواهی‌ای که تازه نشود سه ماهِ بعد
# سایت را می‌خواباند. پس بعد از تعویضِ DNS، مرحلهٔ ۷ه آن را به روشِ
# webroot برمی‌گرداند: از آن لحظه دامنه روی همین سرور است، پس خودِ
# سرور جواب می‌دهد و دیگر نه توکن لازم است نه دستِ تو.
step7m() {
  say "۷م · گواهی برای sensacare.ir، با رکوردِ دستی"
  note "certbot یک یا دو مقدارِ TXT می‌دهد. هر کدام را در کلادفلر،"
  note "دامنهٔ sensacare.ir، با همان نامی که خودش می‌گوید"
  note "(_acme-challenge یا _acme-challenge.www) ثبت کن، Save کن،"
  note "چند ثانیه صبر کن، بعد Enter. تا تمام نشده پنجره را نبند."
  note ""
  certbot certonly --manual --preferred-challenges dns \
    --cert-name "$SCERT" $SDOMAINS \
    --agree-tos --expand \
    || die "گواهی گرفته نشد. متنِ خطا را بفرست."

  certnames "$SCERT" sensacare.ir www.sensacare.ir
  note "این گواهی خودکار تازه نمی‌شود."
  note "بعد از تعویضِ DNS حتماً:  bash $APP/server/go.sh 7h"
  say "تمام شد. حالا مرحلهٔ ۸."
}

# ---------------------------------------------------------------
step7h() {
  say "۷ه · گواهیِ فروشگاه، به تازه‌شویِ خودکار"
  resolves sensacare.ir
  [ -f "/etc/letsencrypt/live/$SCERT/fullchain.pem" ] || die "گواهی نیست. اول مرحلهٔ ۷ یا ۷م."
  towebroot "$SCERT" "$SDOMAINS" sensacare.ir www.sensacare.ir
  systemctl reload nginx
  ok "nginx با گواهیِ تازه بارگذاری شد"
  say "تمام شد."
}

# ---------------------------------------------------------------
# ۱۳ · رمزِ تازه برای رله
#
# RELAY_SECRET در خروجیِ یکی از ابزارها چاپ شد، پس سوخته است. این رمز
# فقط جهتِ بیرون‌رو را می‌بندد (سایت → تلگرام)؛ جهتِ ورودی رمزِ خودش
# را دارد. با آن، هر کسی می‌تواند از رلهٔ ما به تلگرام درخواست بفرستد.
#
# عوض کردنش سه جا را همزمان می‌خواهد: ورکرِ رله، و TG_BASE در هر دو
# فایلِ تنظیمات. اگر یکی جا بماند، پیام‌های بیرون‌روِ آن سرویس ۴۰۳
# می‌گیرند و — مثلِ همیشه — بی‌صدا.
#
# نسخهٔ اولِ این مرحله رمز را روی سرور می‌ساخت و چاپش می‌کرد، با یک
# اخطار که در چت نفرستش. همان جمله کافی نبود و نباید هم می‌بود:
# خروجیِ ترمینال چیزی است که آدم یک‌جا کپی می‌کند و می‌فرستد، و رمزی
# که چاپ شود دیر یا زود جایی می‌رود که نباید. دو رمز همین‌طور سوختند.
#
# پس حالا هیچ رمزی چاپ نمی‌شود و هیچ رمزی روی دیسک نمی‌نشیند. رمز را
# خودت در کلادفلر می‌گذاری و همین‌جا می‌چسبانی؛ ورودی نمایش داده
# نمی‌شود و در تاریخچهٔ پوسته هم نمی‌ماند.
# ---------------------------------------------------------------
# ۱۴ · چرا پشتیبان نیامد؟
#
# دو پشتیبانِ جدا هست و وقتی چیزی نمی‌رسد اول باید معلوم شود کدام:
#
#   فایلِ روی دیسک   تایمرِ systemd می‌گیردش
#   زیپی که می‌رسد   کرونِ خودِ برنامه می‌سازد و ربات می‌فرستد
#
# اگر فایل‌ها تازه‌اند و فقط زیپ نرسیده، اشکال در ارسال است نه در
# گرفتن — یعنی دادهٔ کسی در خطر نیست. برعکسش نگران‌کننده است.
#
# نوبتِ کرون سرِ دقیقهٔ ۳۰ گرینویچ است که با اختلافِ ۳:۳۰ می‌شود سرِ
# ساعتِ تهران. پس «پشتیبانِ ساعتِ ۱۰» یعنی نوبتِ ۰۶:۳۰ گرینویچ.
fa_ago() {
  if [ "$1" -lt 60 ]; then echo "$1 دقیقه پیش"
  else echo "$(( $1 / 60 )) ساعت و $(( $1 % 60 )) دقیقه پیش"; fi
}

newest() {
  local d=$1 f age
  f=$(ls -t "$d"/*.gz 2>/dev/null | head -1)
  if [ -z "$f" ]; then bad "$d — هیچ فایلی نیست"; return; fi
  age=$(( ( $(date +%s) - $(stat -c %Y "$f") ) / 60 ))
  if [ "$age" -le 75 ]; then ok "$(basename "$f")  ($(fa_ago $age))"
  else bad "$(basename "$f")  ($(fa_ago $age)) — باید کمتر از یک ساعت باشد"; fi
}

# «نوبت ثبت شد» یعنی دستِ‌کم یک ربات گرفته، نه هر دو. این تابع همان
# تفکیک را نشان می‌دهد. حالا خودِ کد هم وقتی یکی نگیرد به همان‌هایی که
# گرفتند خبر می‌دهد و «partial» را ثبت می‌کند، پس این‌جا دیگر تنها راهِ
# فهمیدن نیست — ولی جای سرکشیِ بی‌سروصدا سرِ جایش می‌ماند.
step14_lastbackup() {
  sqlite3 "$DBF" "SELECT v FROM settings WHERE k='kartablBackupAll';" 2>/dev/null \
  | node -e '
      let s = ""; process.stdin.on("data", d => s += d).on("end", () => {
        if (!s.trim()) return console.log("        هیچ رکوردی نیست");
        let v; try { v = JSON.parse(s); } catch (e) { return console.log("        " + s.trim().slice(0,200)); }
        const t = v.at ? new Date(v.at + 3.5 * 3600e3).toISOString().replace("T", " ").slice(0, 16) : "?";
        console.log("        زمان   : " + t + "  (تهران)");
        console.log("        نوبت   : " + (v.note || "-"));
        const f = v.failed || [];
        const half = v.ok && (v.partial || f.length);
        console.log("        نتیجه  : " + (v.ok ? (half ? "نیمه — رفت ولی نه به همه‌جا" : "موفق") : "ناموفق"));
        console.log("        رسید به: " + ((v.to || []).join("، ") || "هیچ‌کدام"));
        console.log("        نرسید  : " + (f.length ? f.join(" | ") : "-"));
        if (v.error) console.log("        خطا    : " + v.error);
      });' 2>/dev/null
}

step14() {
  say "۱۴ · وضعیتِ پشتیبان"
  note "الان: $(date '+%Y-%m-%d %H:%M %Z')"

  say "فایل‌های روی دیسک"
  newest /var/backups/sltech
  newest /var/backups/sensa

  say "تایمرها"
  systemctl list-timers --all --no-pager 2>/dev/null \
    | grep -i backup | while read -r l; do note "$l"; done

  say "کرونِ برنامه"
  local e
  for e in "$ENVF" "$SENVF"; do
    if grep -q '^CRON_UTC=-' "$e" 2>/dev/null
      then bad "$e — کرون خاموش است (CRON_UTC=-)"
      else ok "$e — کرون روشن"
    fi
  done
  # اگر کارهای فروشگاه روی سرویسِ کارتابل خاموش نباشد، یک اجرای دستی
  # می‌تواند برای مشتری‌ها پیام بفرستد. پس همین‌جا گفته می‌شود.
  if grep -q '^SHOP_JOBS=off' "$ENVF" 2>/dev/null
    then ok "کارهای فروشگاه روی سرویسِ کارتابل خاموش است"
    else bad "SHOP_JOBS=off در $ENVF نیست — اجرای دستی ممکن است به مشتری پیام بدهد"
  fi

  say "آخرین پشتیبان، و اینکه به کدام ربات رسید"
  step14_lastbackup

  say "نوبت‌های ثبت‌شده (به وقتِ تهران)"
  sqlite3 "$DBF" \
    "SELECT k || '   ' || datetime(at/1000,'unixepoch','+3 hours','+30 minutes')
       FROM job_runs WHERE k LIKE 'kartablBackup%' ORDER BY at DESC LIMIT 6;" \
    2>/dev/null | while read -r l; do note "$l"; done

  say "لاگ"
  journalctl -u sltech --since '5 hours ago' --no-pager 2>/dev/null \
    | grep -iE 'cron|backup|پشتیبان|failed' | tail -12 | while read -r l; do note "$l"; done

  say "اگر خواستی همین حالا یک نوبت بگیری"
  note "bash $APP/server/go.sh 14n"
}

# ۱۴ن · همین حالا یک نوبت
step14n() {
  say "۱۴ن · اجرای دستیِ پشتیبانِ کارتابل"
  grep -q '^SHOP_JOBS=off' "$ENVF" \
    || die "SHOP_JOBS=off در $ENVF نیست. اجرای دستی کارهای فروشگاه را هم راه می‌اندازد و ممکن است برای مشتری‌ها پیام برود. اول آن را بگذار."
  ok "کارهای فروشگاه خاموش است، پس فقط کارِ کارتابل می‌رود"

  # بارِ اول این مرحله سه ثانیه طول کشید و هیچ کاری نکرد، و هیچ هم
  # نگفت. چون نوبتِ این ساعت از قبل ثبت شده بود و قفل — که برای
  # جلوگیری از اجرای دوتایی است — بی‌صدا ردش کرد. یک ابزارِ دستی که
  # در سکوت هیچ کاری نکند از نبودنش بدتر است.
  #
  # پس نوبتِ همین ساعت آزاد می‌شود تا اجرا واقعاً انجام شود. ردیفِ
  # روزهای قبل با همین ساعت هم پاک می‌شود و بی‌اثر است: آن روز دیگر
  # برنمی‌گردد.
  local hh n
  hh=$(date -u +%H)
  n=$(sqlite3 "$DBF" "SELECT COUNT(*) FROM job_runs WHERE k LIKE 'kartablBackup:%:$hh';" 2>/dev/null || echo 0)
  if [ "${n:-0}" -gt 0 ]; then
    sqlite3 "$DBF" "DELETE FROM job_runs WHERE k LIKE 'kartablBackup:%:$hh';" 2>/dev/null \
      && ok "نوبتِ ساعتِ $hh گرینویچ آزاد شد ($n ردیف)" \
      || bad "آزاد کردنِ نوبت نشد — ممکن است اجرا بی‌اثر باشد"
  else
    ok "نوبتی برای این ساعت ثبت نشده بود"
  fi

  runuser -u sltech -- env SLTECH_ENV="$ENVF" node "$APP/server/index.js" --cron-now

  say "نتیجه"
  step14_lastbackup
  note "اگر «رسید به» هر دو ربات را داشت، مسیر سالم است."
}

# ---------------------------------------------------------------
# ۱۳ت · کدام طرف عقب مانده؟
#
# وقتی رمزِ رله نخواند، getMe جوابِ خالی می‌دهد و از آن معلوم نیست
# اشکال از رمز است یا از خودِ رله. این‌جا با یک توکنِ قلابی صدا زده
# می‌شود و کدِ جواب همه‌چیز را می‌گوید.
#
# نکته‌ای که اولش اشتباه نوشتم و یک بار رمزِ درست را «نامنتظر» خواند:
# رله فقط ۴۰۳ و ۴۰۴ و ۵۰۳ از خودش می‌دهد و ۴۰۱ هرگز. پس ۴۰۱ حتماً از
# تلگرام آمده، یعنی رله رمز را پذیرفت و درخواست را رد کرد — و تلگرام
# توکنِ قلابیِ ما را نپذیرفت. همین است نشانهٔ رمزِ درست.
#
#   ۴۰۳       رله خودش رد کرد -> رمز با کلادفلر یکی نیست
#   ۴۰۱، ۴۰۴  از تلگرام آمده  -> رله پذیرفت، رمز درست است
#
# و همین را روی نسخهٔ .bak هم می‌زند. هیچ رمزی چاپ نمی‌شود.
FAKETOKEN='111111:AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA'

# آیا این کد یعنی رله رمز را پذیرفت؟
relayok() { case "$1" in 401|404) return 0 ;; *) return 1 ;; esac; }

probe() {
  local f=$1 label=$2 b c
  [ -f "$f" ] || { note "$label: فایل نیست"; return; }
  b=$(sed -n 's|^TG_BASE=||p' "$f" | head -1)
  [ -n "$b" ] || { note "$label: TG_BASE ندارد"; return; }
  c=$(curl -s --max-time 20 -o /dev/null -w '%{http_code}' \
      "${b%/}/bot$FAKETOKEN/getMe")
  if relayok "$c"; then ok "$label: رمزش را رله می‌پذیرد ($c)"
  elif [ "$c" = 403 ]; then bad "$label: رله ردش می‌کند ($c) — با کلادفلر یکی نیست"
  else bad "$label: جوابِ نامنتظر ($c)"; fi
}

step13t() {
  say "۱۳ت · رمزِ کدام طرف عقب مانده؟"
  local c
  c=$(curl -s --max-time 20 -o /dev/null -w '%{http_code}' https://tg.sltech.ir/health)
  [ "$c" = 200 ] && ok "خودِ رله بالاست ($c)" || bad "رله جواب نداد ($c)"

  say "رمزِ فعلی"
  probe "$ENVF"  "اس‌ال‌تک"
  probe "$SENVF" "فروشگاه"

  say "رمزِ پیش از مرحلهٔ ۱۳"
  probe "$ENVF.bak"  "اس‌ال‌تک (قدیمی)"
  probe "$SENVF.bak" "فروشگاه (قدیمی)"

  say "یعنی چه"
  note "اگر قدیمی ۴۰۴ و فعلی ۴۰۳ است: کلادفلر عوض نشده یا Deploy نخورده."
  note "  یا همان‌جا درستش کن و دوباره ۱۳ را بزن،"
  note "  یا برگرد به رمزِ قبلی:  bash $APP/server/go.sh 13r"
  note "اگر هر دو ۴۰۳ است: رمزِ کلادفلر چیزِ سومی است."
}

# ۱۳ر · برگشت به رمزِ قبلی
step13r() {
  say "۱۳ر · برگرداندنِ تنظیماتِ پیش از مرحلهٔ ۱۳"
  local e own mode
  for e in "$ENVF" "$SENVF"; do
    [ -s "$e.bak" ] || die "$e.bak نیست."
  done
  for e in "$ENVF" "$SENVF"; do
    own=$(stat -c '%U:%G' "$e"); mode=$(stat -c '%a' "$e")
    cp -f "$e.bak" "$e"
    chown "$own" "$e"; chmod "$mode" "$e"
    ok "$e برگشت"
  done
  systemctl restart sltech sensa
  sleep 4
  local svc
  for svc in sltech sensa; do
    [ "$(systemctl is-active "$svc")" = active ] && ok "$svc بالاست" \
      || { journalctl -u "$svc" -n 20 --no-pager; die "$svc بالا نیامد."; }
  done
  say "و ربات‌ها؟"
  SLTECH_ENV="$ENVF"  node "$APP/server/botcheck.js" || bad "اس‌ال‌تک هنوز ایراد دارد"
  SLTECH_ENV="$SENVF" node "$APP/server/botcheck.js" || bad "فروشگاه هنوز ایراد دارد"
  note "رمزِ سوخته دوباره سرِ جایش است. هر وقت توانستی، ۱۳ را درست بزن."
}

step13() {
  say "۱۳ · رمزِ تازهٔ رله"
  note "این رمز جهتِ بیرون‌روِ رله را می‌بندد (سایت ← تلگرام)."
  note ""
  note "۱. در کلادفلر:  Workers & Pages ← sltech-relay ← Settings"
  note "   ← Variables and Secrets ← RELAY_SECRET را Edit کن."
  note "   مقدارش را با یک رشتهٔ تصادفیِ تازه عوض کن — از رمزسازِ"
  note "   مرورگر یا برنامهٔ رمزهایت، نه از این ترمینال. دستِ‌کم ۱۶"
  note "   نویسه، بی فاصله و بی اسلش."
  note "   بعد Deploy بزن."
  note ""
  note "۲. بعد همان مقدار را این‌جا بچسبان. نه نشان داده می‌شود، نه"
  note "   جایی ذخیره می‌شود."
  echo

  local s1 s2
  printf '        رمز: '
  IFS= read -r -s s1 || die "ورودی خوانده نشد."
  echo
  printf '     دوباره: '
  IFS= read -r -s s2 || die "ورودی خوانده نشد."
  echo
  echo

  [ -n "$s1" ]        || die "خالی بود."
  [ "$s1" = "$s2" ]   || die "دو بار یکی نبود. دوباره بزن."
  [ "${#s1}" -ge 16 ] || die "فقط ${#s1} نویسه است. دستِ‌کم ۱۶ بگذار."
  case "$s1" in
    */*) die "اسلش در رمز، مسیرِ رله را می‌شکند. بی اسلش بساز." ;;
    *' '*) die "فاصله در رمز دردسر می‌شود. بی فاصله بساز." ;;
  esac
  ok "گرفته شد (${#s1} نویسه)"

  local s=$s1

  # میزبانِ رله از تنظیماتِ فعلی درمی‌آید، نه از حافظهٔ من.
  local host
  host=$(sed -n 's|^TG_BASE=https://\([^/]*\)/.*|\1|p' "$ENVF" | head -1)
  [ -n "$host" ] || die "TG_BASE در $ENVF پیدا نشد؛ میزبانِ رله معلوم نیست."
  ok "میزبانِ رله: $host"

  # اول بپرس، بعد بنویس.
  #
  # نسخهٔ قبل رمز را در هر دو فایل می‌نوشت، سرویس‌ها را بالا می‌آورد و
  # تازه آخرِ کار می‌فهمید که کلادفلر این رمز را قبول ندارد — یعنی
  # برای فهمیدنِ یک «نه»، دو سرویس را می‌خواباند. و برگرداندن هم
  # کمکی نکرد، چون رمزِ قدیمی دیگر در کلادفلر نبود.
  #
  # خودِ رله جواب را دارد: با یک توکنِ قلابی صدایش می‌زنیم. اگر ۴۰۳
  # داد یعنی رمز را نپذیرفت و هیچ فایلی دست نمی‌خورد.
  say "اول از خودِ رله می‌پرسیم"
  local c
  c=$(curl -s --max-time 20 -o /dev/null -w '%{http_code}' \
      "https://$host/tg/$s/bot$FAKETOKEN/getMe")
  if relayok "$c"; then
    ok "رله این رمز را می‌پذیرد ($c از تلگرام، یعنی رد شد و رفت)"
  elif [ "$c" = 403 ]; then
    bad "رله این رمز را نپذیرفت ($c)."
    note "یعنی آنچه در کلادفلر نشسته با این یکی نیست."
    note "هیچ فایلی دست نخورد و سرویس‌ها همان‌اند که بودند."
    note "در کلادفلر RELAY_SECRET را دوباره بگذار و Deploy بزن،"
    note "بعد همان مقدار را این‌جا بچسبان."
    die "چیزی عوض نشد."
  else
    bad "جوابِ نامنتظر از رله ($c)."
    note "هیچ فایلی دست نخورد."
    die "اول با «go.sh 13t» ببین رله چه می‌گوید."
  fi

  local e own mode
  for e in "$ENVF" "$SENVF"; do
    if [ ! -f "$e" ]; then note "$e نیست، رد شد"; continue; fi
    own=$(stat -c '%U:%G' "$e"); mode=$(stat -c '%a' "$e")
    cp -f "$e" "$e.bak"; chmod 600 "$e.bak"
    sed -i '/^TG_BASE=/d' "$e"
    printf 'TG_BASE=https://%s/tg/%s\n' "$host" "$s" >> "$e"
    # sed -i فایل را جایگزین می‌کند؛ مالک و حالت را برمی‌گردانیم،
    # وگرنه سرویس با کاربرِ sltech دیگر نمی‌تواند بخواندش.
    chown "$own" "$e"; chmod "$mode" "$e"
    ok "$e به‌روز شد (مالک $own، حالت $mode)"
  done

  systemctl restart sltech sensa
  sleep 4
  local svc
  for svc in sltech sensa; do
    if [ "$(systemctl is-active "$svc")" = active ]; then ok "$svc بالاست"
    else journalctl -u "$svc" -n 20 --no-pager; die "$svc بالا نیامد."; fi
  done

  # حالا مهم‌ترین چک: آیا واقعاً از رله رد می‌شود؟ botcheck برای هر
  # ربات getMe را از همان راهِ خروج صدا می‌زند، پس اگر رمز نخواند
  # همان‌جا معلوم می‌شود.
  say "و آیا از رله رد می‌شود؟"
  local sick=0
  SLTECH_ENV="$ENVF"  node "$APP/server/botcheck.js" || sick=1
  SLTECH_ENV="$SENVF" node "$APP/server/botcheck.js" || sick=1
  if [ "$sick" = 1 ]; then
    bad "چیزی نخواند. اگر getMe رد شد، یعنی رمزِ کلادفلر با این یکی نیست."
    note "نسخهٔ قبلیِ تنظیمات: $ENVF.bak و $SENVF.bak"
    die "رمز را در کلادفلر چک کن و دوباره ۱۳ را بزن."
  fi

  note "نسخهٔ قبلیِ تنظیمات در $ENVF.bak و $SENVF.bak ماند — رمزِ قدیمی"
  note "در آن‌هاست، پس وقتی خیالت راحت شد:  shred -u $ENVF.bak $SENVF.bak"
  say "تمام شد."
}

# ---------------------------------------------------------------
# ۱۲ · بستنِ آخرین وصل‌بودنِ دو دیتابیس
#
# مرحلهٔ ۶ جدول‌ها را جدا کرد، ولی جدول‌های مشترک را دست‌نخورده
# گذاشت. نتیجه‌اش این شد که دیتابیسِ فروشگاه توکنِ زندهٔ ربات‌های
# اس‌ال‌تک را داشت، و هر کدام شمارهٔ تلفنِ مشتری‌های آن یکی را.
#
# ۱۲گ فقط گزارش می‌دهد و چیزی نمی‌نویسد. اول آن، بعد ۱۲.
splitdeep() {
  local svc=$1 dbf=$2 sd=$3
  systemctl stop "$svc"
  node "$APP/server/split-db.js" "$dbf" "$sd" --yes \
    || { systemctl start "$svc"; die "جدا کردنِ $dbf نشد."; }
  chown sltech:sltech "$dbf"
  systemctl start "$svc"
  sleep 3
  if [ "$(systemctl is-active "$svc")" != active ]; then
    journalctl -u "$svc" -n 20 --no-pager
    die "$svc بالا نیامد. نسخهٔ قبلی با پسوندِ .bak کنارِ $dbf است."
  fi
  ok "$svc دوباره بالا آمد"
}

step12d() {
  say "۱۲گ · گزارش — هیچ چیز نوشته نمی‌شود"
  node "$APP/server/split-db.js" "$SDBF" shop
  node "$APP/server/split-db.js" "$DBF"  panel
  say "اگر درست بود:  bash $APP/server/go.sh 12"
}

step12() {
  say "۱۲ · ردِ هر سایت از دیتابیسِ آن یکی پاک می‌شود"
  splitdeep sensa  "$SDBF" shop
  splitdeep sltech "$DBF"  panel

  local code
  code=$(waitfor 200 15 https://sensacare.ir/) && ok "sensacare.ir -> $code" || bad "sensacare.ir -> $code"
  code=$(waitfor 200 15 https://sltech.ir/)    && ok "sltech.ir -> $code"    || bad "sltech.ir -> $code"

  # مهم‌ترین چک: ربات‌ها باید همان‌طور کار کنند. اگر کلیدی را اشتباه
  # پاک کرده باشیم، این‌جا معلوم می‌شود نه یک هفتهٔ بعد.
  say "و ربات‌ها؟"
  SLTECH_ENV="$SENVF" node "$APP/server/botcheck.js" || bad "ربات‌های فروشگاه ایراد دارند"
  SLTECH_ENV="$ENVF"  node "$APP/server/botcheck.js" || bad "ربات‌های اس‌ال‌تک ایراد دارند"
  say "تمام شد."
}

# ---------------------------------------------------------------
# ۱۱ · بریدنِ آخرین بندِ سرور به کلادفلر
#
# هر دو گواهی با dns-cloudflare گرفته شده‌اند، یعنی تا ابد برای
# تازه شدن به آن توکن نیاز دارند. و آن توکن در گفت‌وگو فاش شد، پس
# باید حذف شود — ولی تا وقتی گواهی‌ها به آن بندند، حذفش یعنی سه ماهِ
# بعد هر دو سایت با گواهیِ منقضی بخوابند.
#
# حالا هر دو دامنه روی همین سرورند، پس خودِ سرور می‌تواند جوابِ ACME
# را بدهد. این مرحله هر دو را به webroot می‌برد و با یک تازه‌شویِ
# آزمایشی ثابت می‌کند که واقعاً کار می‌کند — بعد توکن دور ریختنی است.
step11() {
  say "۱۱ · هر دو گواهی، بی‌نیاز از کلادفلر"
  local d code
  for d in sltech.ir www.sltech.ir new.sltech.ir sensacare.ir www.sensacare.ir; do
    resolves "$d"
  done
  ok "هر پنج نام به همین سرور می‌رسند"

  say "گواهیِ اس‌ال‌تک"
  towebroot "$CERT" "$DOMAINS" new.sltech.ir sltech.ir www.sltech.ir

  say "گواهیِ فروشگاه"
  towebroot "$SCERT" "$SDOMAINS" sensacare.ir www.sensacare.ir

  systemctl reload nginx
  ok "nginx بارگذاری شد"

  code=$(waitfor 200 15 https://sltech.ir/)    && ok "sltech.ir -> $code"    || bad "sltech.ir -> $code"
  code=$(waitfor 200 15 https://sensacare.ir/) && ok "sensacare.ir -> $code" || bad "sensacare.ir -> $code"

  if grep -rq 'dns_cloudflare' /etc/letsencrypt/renewal/ 2>/dev/null; then
    bad "هنوز گواهی‌ای به کلادفلر بند است:"
    grep -rl 'dns_cloudflare' /etc/letsencrypt/renewal/ | while read -r f; do note "$f"; done
  else
    ok "هیچ گواهی‌ای دیگر به کلادفلر بند نیست"
    say "حالا توکن دور ریختنی است"
    note "در کلادفلر → My Profile → API Tokens → آن توکن → Delete"
    note "و بعد روی سرور:   shred -u $CFINI"
    note "تا وقتی حذف نکرده‌ای، آن توکن هر کاری با DNS هر دو دامنه می‌تواند بکند."
  fi
  say "تمام شد."
}

# ---------------------------------------------------------------
step8() {
  say "۸ · nginx برای فروشگاه"
  [ -f "/etc/letsencrypt/live/$SCERT/fullchain.pem" ] || die "گواهی نیست. اول مرحلهٔ ۷."
  local bak="/etc/nginx/sites-available/sensa.bak.$(date +%s)"
  cp -f /etc/nginx/sites-available/sensa "$bak" 2>/dev/null
  install -m 644 "$APP/server/nginx-sensa.conf" /etc/nginx/sites-available/sensa
  ln -sf /etc/nginx/sites-available/sensa /etc/nginx/sites-enabled/sensa

  if ! nginx -t; then
    if [ -f "$bak" ]; then cp -f "$bak" /etc/nginx/sites-available/sensa
    else rm -f /etc/nginx/sites-enabled/sensa; fi
    die "تنظیماتِ nginx ایراد دارد. متنِ بالا را بفرست."
  fi
  systemctl reload nginx
  ok "nginx بارگذاری شد"

  local code loc
  code=$(waitfor 200 15 --resolve sensacare.ir:443:127.0.0.1 https://sensacare.ir/) \
    && ok "sensacare.ir روی همین سرور جواب می‌دهد ($code)" \
    || bad "sensacare.ir -> $code"

  # این‌جا «۳۰۱ گرفتیم» کافی نیست: اولین بلوکِ ۴۴۳ هم ۳۰۱ می‌دهد، پس
  # اگر بلوکِ www هنوز زنده نشده باشد همین چک به دلیلِ غلط سبز می‌شود.
  # مقصدِ ۳۰۱ را می‌سنجیم، نه خودش را.
  loc=$(curl -sk --max-time 10 --resolve www.sensacare.ir:443:127.0.0.1 \
        -o /dev/null -w '%{redirect_url}' https://www.sensacare.ir/)
  [ "$loc" = "https://sensacare.ir/" ] \
    && ok "www به بدونِ www می‌رود ($loc)" || bad "www می‌رود به $loc"

  code=$(waitfor 200 10 https://sltech.ir/) \
    && ok "و اس‌ال‌تک دست‌نخورده است ($code)" || bad "sltech.ir -> $code"

  note "برای کاربران هنوز هیچ چیز عوض نشده — DNS هنوز به کلادفلر است."
  say "تمام شد. حالا مرحلهٔ ۹."
}

# ---------------------------------------------------------------
step9() {
  say "۹ · دادهٔ تازه، درست پیش از تعویض"
  note "هر سفارشی که بینِ این لحظه و عوض کردنِ رکورد ثبت شود از دست می‌رود."
  note "پس صفحهٔ DNS کلادفلر را همین حالا در تبِ دیگر باز کن."
  [ -s "$CFINI" ] || die "$CFINI نیست."
  local tok; tok=$(sed -n 's/^dns_cloudflare_api_token *= *//p' "$CFINI" | head -1)

  local out=/var/lib/sensa/d1-$(date +%Y%m%d-%H%M).sql
  ( cd "$APP" && CLOUDFLARE_API_TOKEN="$tok" \
    npx --yes wrangler@4 d1 export sensa-db --remote --output "$out" ) || d1hint
  [ -s "$out" ] || die "فایلِ خروجی خالی است."
  ok "گرفته شد ($(du -h "$out" | cut -f1))"

  systemctl stop sensa
  DB_FILE="$SDBF" node "$APP/server/import-d1.js" "$out" || { systemctl start sensa; die "وارد کردن نشد."; }
  node "$APP/server/split-db.js" "$SDBF" shop --yes || { systemctl start sensa; die "جدا کردن نشد."; }
  chown sltech:sltech "$SDBF"
  systemctl start sensa
  sleep 3
  # اینجا دیگر bad بس نیست. قدمِ بعدی تعویضِ DNS است؛ اگر سرویس بالا
  # نیامده باشد و ما دستورِ DNS را چاپ کنیم، فروشگاه را با دستِ خودمان
  # از دسترسِ مشتری در می‌آوریم. پس تا سالم نشود، از اینجا جلوتر نمی‌رود.
  if [ "$(systemctl is-active sensa)" != active ]; then
    journalctl -u sensa -n 20 --no-pager
    die "سرویسِ فروشگاه بالا نیامد — DNS را عوض نکن."
  fi
  ok "سرویس دوباره بالا آمد"

  local code
  code=$(curl -s -o /dev/null -w '%{http_code}' -H 'Host: sensacare.ir' "http://127.0.0.1:$SPORT/")
  [ "$code" = 200 ] || die "فروشگاه $code داد نه ۲۰۰ — DNS را عوض نکن."
  if curl -s -H 'Host: sensacare.ir' "http://127.0.0.1:$SPORT/" | grep -q planList; then
    die "محتوا اس‌ال‌تک است نه فروشگاه — DNS را عوض نکن."
  fi
  ok "و با دادهٔ تازه، فروشگاه را می‌دهد ($code)"

  say "حالا DNS — این تنها قدمی است که مشتری‌ها می‌بینند"
  note "در کلادفلر، دامنهٔ sensacare.ir:"
  note "  اگر رکوردها از نوعِ Worker بودند، اول در ورکرِ sensa"
  note "  بخشِ Domains & Routes آن دو دامنه را Remove کن."
  note "  بعد دو رکوردِ A به 185.231.112.152، هر دو خاکستری."
  note "بعدش:  bash $APP/server/go.sh 10"
}

# ---------------------------------------------------------------
step10() {
  say "۱۰ · بعد از DNS"
  local ip code
  ip=$(getent ahostsv4 sensacare.ir | awk '{print $1}' | head -1)
  note "sensacare.ir الان به $ip می‌رسد"
  [ "$ip" = "185.231.112.152" ] || { bad "هنوز نرسیده. چند دقیقه صبر کن."; exit 1; }
  ok "روی همین سرور نشست"

  # «۲۰۰ یا ۳۰۱، هر کدام» چکِ نرمی بود که هیچ‌وقت چیزی نمی‌گرفت: اولین
  # بلوکِ ۴۴۳ به هر نامِ ناشناسی ۳۰۱ می‌دهد و آن ۳۰۱ این چک را سبز
  # می‌کرد. این‌جا، یک قدم بعد از تعویضِ DNS، دقیقاً همان جایی است که
  # نباید چیزی را اشتباه سبز ببینیم. پس هر کدام جوابِ خودش را بدهد.
  local loc
  code=$(waitfor 200 20 https://sensacare.ir/) \
    && ok "sensacare.ir -> $code" || bad "sensacare.ir -> $code"
  if curl -s --max-time 15 https://sensacare.ir/ | grep -q planList
    then bad "sensacare.ir محتوای اس‌ال‌تک را می‌دهد"
    else ok "و محتوایش فروشگاه است"
  fi

  loc=$(curl -s --max-time 15 -o /dev/null -w '%{redirect_url}' https://www.sensacare.ir/)
  [ "$loc" = "https://sensacare.ir/" ] \
    && ok "www.sensacare.ir -> $loc" || bad "www.sensacare.ir می‌رود به $loc"

  code=$(waitfor 200 10 https://sltech.ir/) \
    && ok "sltech.ir -> $code" || bad "sltech.ir -> $code"
  if curl -s --max-time 15 https://sltech.ir/ | grep -q planList
    then ok "و اس‌ال‌تک هم صفحهٔ خودش را می‌دهد"
    else bad "sltech.ir صفحهٔ خودش را نمی‌دهد"
  fi

  say "روشن کردنِ کرونِ فروشگاه"
  sed -i '/^CRON_UTC=-$/d' "$SENVF"
  systemctl restart sensa
  sleep 3
  systemctl is-active sensa >/dev/null && ok "سرویسِ فروشگاه با کرون بالا آمد" || bad "بالا نیامد"

  say "پشتیبانِ ساعتیِ فروشگاه"
  sed -e 's|/var/lib/sltech/sltech.db|/var/lib/sensa/sensa.db|' \
      -e 's|/var/backups/sltech|/var/backups/sensa|' \
      -e 's|SLTech database backup|SensaCare database backup|' \
      "$APP/server/sltech-backup.service" > /etc/systemd/system/sensa-backup.service
  sed 's|SLTech database backup|SensaCare database backup|' \
      "$APP/server/sltech-backup.timer" > /etc/systemd/system/sensa-backup.timer
  systemctl daemon-reload
  systemctl enable --now sensa-backup.timer >/dev/null 2>&1
  systemctl start sensa-backup.service
  sleep 6
  if ls /var/backups/sensa/*.db.gz >/dev/null 2>&1; then
    ok "اولین پشتیبانِ فروشگاه گرفته شد"
    ls -lh /var/backups/sensa/*.db.gz | tail -2 | while read -r l; do note "$l"; done
  else
    bad "نسخه‌ای ساخته نشد"; journalctl -u sensa-backup -n 12 --no-pager
  fi

  say "تمام — دو سایت، یک سرور، دو دیتابیس"
  note "در پنلِ فروشگاه «وصل کردن ربات‌ها» را بزن تا وب‌هوکِ تلگرام از رله برود."
  note "و در ورکرِ رله، متغیرِ SHOP_ORIGIN را روی https://sensacare.ir بگذار."
}

case "$STEP" in
  1) step1 ;;
  2) step2 ;;
  3) step3 ;;
  4) step4 ;;
  5) step5 ;;
  6) step6 ;;
  7) step7 ;;
  7m) step7m ;;
  7h) step7h ;;
  8) step8 ;;
  9) step9 ;;
  10) step10 ;;
  11) step11 ;;
  12d) step12d ;;
  12) step12 ;;
  13) step13 ;;
  13t) step13t ;;
  13r) step13r ;;
  14) step14 ;;
  14n) step14n ;;
  *) die "کدام مرحله؟  bash $0 1   (۱ تا ۵ کارتابل، ۶ تا ۱۰ فروشگاه، 7m گواهیِ دستی، 7h برگرداندنش به خودکار)" ;;
esac
```


<a id="serverloginssh"></a>
## `server/logins.sh`

```bash
#!/usr/bin/env bash
# آخرین ورودِ هر کارتابل — همان عددی که پنلِ ادمین نشان می‌دهد، ولی
# این‌بار از خودِ دیتابیس و با تاریخِ خوانا.
#
#   bash server/logins.sh
#   DB_FILE=/path/to/other.db bash server/logins.sh
#
# فقط می‌خواند؛ چیزی نمی‌نویسد.
set -u
DB="${DB_FILE:-/var/lib/sltech/sltech.db}"
[ -f "$DB" ] || { echo "دیتابیس پیدا نشد: $DB"; exit 1; }

node --no-warnings --input-type=module -e '
import { DatabaseSync } from "node:sqlite";
const db = new DatabaseSync(process.argv[1]);
const TZ = "Asia/Tehran";
const fa = ms => {
  const d = new Date(Number(ms));
  const day = new Intl.DateTimeFormat("fa-IR-u-ca-persian",
    { year:"numeric", month:"long", day:"numeric", timeZone:TZ }).format(d);
  const hm = new Intl.DateTimeFormat("fa-IR",
    { hour:"2-digit", minute:"2-digit", hourCycle:"h23", timeZone:TZ }).format(d);
  return day + " — " + hm;
};
const fd = n => String(n).replace(/[0-9]/g, d => "\u06F0\u06F1\u06F2\u06F3\u06F4\u06F5\u06F6\u06F7\u06F8\u06F9"[+d]);
const ago = ms => {
  const s = Math.round((Date.now() - Number(ms)) / 1000);
  if (s < 0) return "در آینده!";
  if (s < 3600) return fd(Math.round(s/60)) + " دقیقه پیش";
  if (s < 86400) return fd(Math.round(s/3600)) + " ساعت پیش";
  return fd(Math.round(s/86400)) + " روز پیش";
};
const get = k => { try {
  const r = db.prepare("SELECT v FROM settings WHERE k=?").get(k);
  if (!r) return null;
  try { return JSON.parse(r.v); } catch (e) { return r.v; }
} catch (e) { return null; } };

/* کارتابل‌های داخلِ جدول، به‌علاوهٔ هر کلیدِ login: که در تنظیمات هست —
   تا کارتابل‌های داخلِ کد (siamak و…) هم بیفتند. */
const rows = db.prepare("SELECT slug, name, created FROM planners ORDER BY created, slug").all();
const keys = db.prepare("SELECT k FROM settings WHERE k LIKE ?").all("login:%").map(r=>r.k);
const slugs = [...new Set(rows.map(r=>r.slug).concat(keys.map(k=>k.slice(6))))];
const nameOf = {}; for (const r of rows) nameOf[r.slug] = r.name;

console.log("");
console.log("کارتابل".padEnd(14), "آخرین ورود با رمز".padEnd(30),
            "آخرین استفاده".padEnd(26), "نام");
console.log("-".repeat(96));
let bad = 0;
for (const s of slugs) {
  const v = get("login:" + s), sv = get("seen:" + s);
  const nm = (nameOf[s] || (s === "admin.planer" ? "پنلِ ادمین" : "—"));
  const cell = x => {
    if (x === null || x === 0 || x === "") return "—";
    const n = Number(x);
    if (!(Number.isFinite(n) && n > 1600000000000 && n < Date.now() + 60000)) {
      bad++; return "مشکوک: " + JSON.stringify(x);
    }
    return fa(n) + "  (" + ago(n) + ")";
  };
  console.log(s.padEnd(14), cell(v).padEnd(30), cell(sv).padEnd(26), nm);
}
console.log("");
console.log("نکته: «ورود با رمز» لحظهٔ زدنِ رمز است؛ کسی که وارد مانده تا وقتی");
console.log("      دوباره رمز نزند آن تاریخ برایش عوض نمی‌شود. «آخرین استفاده»");
console.log("      هر بار که کارتابل واقعاً کاری می‌کند تازه می‌شود (حداکثر هر");
console.log("      پنج دقیقه یک‌بار نوشته می‌شود، و خبرگیرهای پس‌زمینه حساب نیستند).");
if (bad) { console.log(""); console.log("‼ " + bad + " مقدارِ غیرعادی پیدا شد."); }
console.log("");
/* ساعتِ خودِ سرور هم کنارش، چون اگر ساعتِ سرور عقب باشد همهٔ این
   تاریخ‌ها عقب‌اند و ایراد از این‌جا نیست. */
console.log("ساعتِ همین سرور:", fa(Date.now()), " (UTC: " + new Date().toISOString() + ")");
' "$DB"
```


<a id="servernginx-squeezesh"></a>
## `server/nginx-squeeze.sh`

```bash
#!/usr/bin/env bash
# سقفِ آپلود را درست می‌کند: فقط برای مسیرِ فشرده‌سازی، نه کلِ سایت.
#
#   bash /opt/sltech/app/server/nginx-squeeze.sh
#
# چرا این اسکریپت، و نه کپی‌کردنِ server/nginx-sltech.conf روی فایلِ
# زنده: فایلِ زندهٔ سرور ممکن است با مخزن فرق کرده باشد — مسیرِ
# گواهیِ TLS، یک دامنهٔ تازه، چیزی که certbot دست‌کاری کرده. کپیِ
# کامل آن‌ها را می‌برد و سایت بالا نمی‌آید. پس فقط همان دو چیز عوض
# می‌شود و بقیهٔ فایل دست‌نخورده می‌ماند.
#
# چه می‌کند:
#   ۱) اگر سقف و مهلتِ کلِ سایت را دستی بالا برده‌ای (۱۶۰ مگابایت /
#      ۹۰۰ ثانیه)، برشان می‌گرداند به ۲۵ مگابایت و ۱۲۰ ثانیه. سقفِ
#      باز برای کلِ سایت یعنی هر کسی از هر مسیری می‌تواند دیسک را
#      پر کند.
#   ۲) یک بلوک برای «‎/api/<کارتابل>/squeeze» اضافه می‌کند با سقفِ
#      ۱۶۰ مگابایت، مهلتِ پانزده دقیقه، و ردکردنِ مستقیمِ بدنه
#      به‌جای جمع‌کردنش روی دیسکِ nginx.
#   ۳) «nginx -t» می‌گیرد. اگر نخواند، فایلِ قبلی را برمی‌گرداند و
#      هیچ‌چیز عوض نمی‌شود.
#
# دوباره اجرا کردنش بی‌خطر است: اگر بلوک از قبل باشد، دست نمی‌زند.
set -u

CONF="${1:-/etc/nginx/sites-available/sltech}"

say() { printf '%s\n' "$*"; }
die() { printf '\n✗ %s\n' "$*" >&2; exit 1; }

[ -f "$CONF" ] || die "فایلِ nginx پیدا نشد: $CONF
اگر جای دیگری است، مسیرش را بده:  bash $0 /path/to/conf"
command -v nginx >/dev/null 2>&1 || die "nginx روی این ماشین نیست."
command -v python3 >/dev/null 2>&1 || die "python3 لازم است و نیست."

BAK="$CONF.bak-$(date +%Y%m%d-%H%M%S)"
cp -p "$CONF" "$BAK" || die "نسخهٔ پشتیبان ساخته نشد."
say "پشتیبان: $BAK"

python3 - "$CONF" <<'PY'
import re, sys

path = sys.argv[1]
src = open(path, encoding='utf-8').read()
lines = src.split('\n')

SQ = re.compile(r'^\s*location\s+~\s+\^/api/\[\^/\]\+/squeeze\$')

# ---------- کجا داخلِ بلوکِ فشرده‌سازی هستیم ----------
inside, depth, has_block = [], 0, False
for ln in lines:
    if SQ.search(ln):
        has_block = True
        inside.append(True)
        depth = 1 + ln.count('{') - ln.count('}') - 1
        depth = ln.count('{') - ln.count('}')
        continue
    if depth > 0:
        inside.append(True)
        depth += ln.count('{') - ln.count('}')
    else:
        inside.append(False)
inside.insert(0, False) if len(inside) < len(lines) else None
while len(inside) < len(lines):
    inside.append(False)

# ---------- یک: سقفِ کلِ سایت برگردد سرِ جایش ----------
back = 0
for i, ln in enumerate(lines):
    if inside[i]:
        continue
    new = ln
    new = re.sub(r'(client_max_body_size\s+)160m\s*;', r'\g<1>25m;', new)
    new = re.sub(r'(proxy_read_timeout\s+)900s\s*;', r'\g<1>120s;', new)
    new = re.sub(r'(proxy_send_timeout\s+)900s\s*;', r'\g<1>120s;', new)
    if new != ln:
        lines[i] = new
        back += 1

# ---------- دو: بلوک، اگر نیست ----------
BLOCK = '''    # فشرده‌سازیِ فایل، و فقط همین یک مسیر.
    #
    # سقفِ بیست‌وپنج مگابایتیِ بالا برای کلِ سایت درست است: جایی جز
    # این‌جا فایلِ بزرگ بالا نمی‌رود. ولی این‌جا کاربر یک وردِ
    # نودمگابایتی می‌دهد تا کوچکش کنیم، و nginx پیش از آن‌که بایتی
    # برسد ۴۱۳ می‌داد.
    #
    # «~» یعنی این بلوک بر «location /» می‌چربد، پس هدرهای پراکسی
    # باید دوباره نوشته شوند؛ ارث نمی‌رسند.
    location ~ ^/api/[^/]+/squeeze$ {
        client_max_body_size 160m;
        proxy_read_timeout 900s;
        proxy_send_timeout 900s;
        proxy_request_buffering off;

        proxy_pass PROXYTARGET;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection        "";
    }
'''

added = False
if not has_block:
    # «location /»ی که واقعاً پراکسی می‌کند، نه آن یکی که ۳۰۱ می‌دهد.
    spot, target = -1, ''
    for i, ln in enumerate(lines):
        if not re.match(r'^\s*location\s+/\s*\{', ln):
            continue
        look = '\n'.join(lines[i:i + 14])
        m = re.search(r'proxy_pass\s+([^;]+);', look)
        if m:
            spot, target = i, m.group(1).strip()
            break
    if spot < 0:
        print('NOSPOT')
        sys.exit(3)
    lines.insert(spot, BLOCK.replace('PROXYTARGET', target))
    added = True

open(path, 'w', encoding='utf-8').write('\n'.join(lines))
print('BACK=%d ADDED=%d HAD=%d' % (back, 1 if added else 0, 1 if has_block else 0))
PY
rc=$?

if [ "$rc" = "3" ]; then
  cp -p "$BAK" "$CONF"
  die "جای مناسبی برای بلوک پیدا نشد (هیچ «location /»ی با proxy_pass نبود).
فایل دست‌نخورده ماند."
fi
[ "$rc" = "0" ] || { cp -p "$BAK" "$CONF"; die "ویرایش انجام نشد. فایل برگردانده شد."; }

say ""
say "آزمونِ nginx…"
if nginx -t; then
  say ""
  if systemctl reload nginx 2>/dev/null; then
    say "✓ انجام شد و nginx دوباره خوانده شد."
  else
    say "✓ فایل درست است. خودت nginx را reload کن:  systemctl reload nginx"
  fi
  say ""
  say "سقفِ کلِ سایت:"
  grep -n "client_max_body_size" "$CONF" | sed 's/^/   /'
else
  cp -p "$BAK" "$CONF"
  die "nginx فایلِ تازه را نپذیرفت. فایلِ قبلی برگردانده شد و چیزی عوض نشد."
fi
```


<a id="serveropssh"></a>
## `server/ops.sh`

```bash
#!/usr/bin/env bash
# ==================== نگهبانِ سرور ====================
# پشتیبان گرفتن یک کار است؛ مطمئن شدن از اینکه گرفته شده، کارِ دیگر.
# تا امروز backup.sh هر ساعت کارش را می‌کرد و یک خط چاپ می‌کرد — و اگر
# کرون می‌خوابید، دیسک پر می‌شد یا مجوزی عوض می‌شد، هیچ‌کس خبردار
# نمی‌شد تا روزی که به پشتیبان احتیاج شود. همان روز بدترین روز برای
# فهمیدن است.
#
# این اسکریپت چند چکِ ساده است که هر کدام یا «آره» است یا «نه»، و اگر
# «نه» بود خبر می‌دهد. خبر از همان راهی می‌رود که بقیهٔ پیام‌های سایت
# می‌روند (node server/index.js --notify)، پس هیچ توکنی این‌جا نیست.
#
#   bash server/ops.sh check     پشتیبان تازه است؟ دیسک جا دارد؟ سرویس بالاست؟
#   bash server/ops.sh restore   آخرین پشتیبان واقعاً باز می‌شود؟
#   bash server/ops.sh env       نسخهٔ رمزشده از فایلِ کلیدها
#   bash server/ops.sh all       هر سه
#
# در کرون:
#   */10 * * * * bash /opt/sltech/app/server/ops.sh check  >/dev/null 2>&1
#   17 4 * * *   bash /opt/sltech/app/server/ops.sh restore >/dev/null 2>&1

set -u
APP="${APP:-/opt/sltech/app}"
ENVF="${SLTECH_ENV:-/etc/sltech/env}"
DB="${DB_FILE:-/var/lib/sltech/sltech.db}"
# کلیدِ امضای اندروید. در مخزن نیست و نباید باشد.
KEYSTORE="${KEYSTORE:-/root/android.keystore}"
OUT="${BACKUP_DIR:-/var/backups/sltech}"
PORT="${PORT:-8787}"
STATE="${OPS_STATE:-/var/lib/sltech/ops}"
# ۳ ساعت و خرده‌ای: کرونِ ساعتی یک نوبت که جا بیندازد، هنوز خبر نمی‌دهیم
MAX_AGE_MIN="${OPS_BACKUP_MAX_AGE:-200}"
DISK_PCT="${OPS_DISK_PCT:-85}"

mkdir -p "$STATE" 2>/dev/null

say(){ echo "$1"; }
notify(){
  node "$APP/server/index.js" --notify "$1" >/dev/null 2>&1 ||
    echo "  (خبر نرفت — تنظیماتِ ربات را ببینید)"
}

# یک خبر دوبار پشتِ سرِ هم نمی‌رود: اولین بار می‌گوید، و تا درست نشود
# ساکت می‌ماند. وگرنه یک دیسکِ پر یعنی صد پیام در روز و بعدش کسی
# پیام‌ها را نمی‌خواند.
once(){
  local key="$1" msg="$2" f="$STATE/$1"
  if [ ! -f "$f" ]; then
    : > "$f"
    notify "$msg"
  fi
}
clear_once(){ rm -f "$STATE/$1" 2>/dev/null; }

fails=0
bad(){ say "  ❌ $2"; fails=$((fails+1)); once "$1" "⚠️ سرور SLTech — $2"; }
good(){ say "  ✅ $2"; clear_once "$1"; }

check(){
  say "— چکِ سرور —"

  # ۱) تازه‌ترین پشتیبان
  local last age
  last=$(ls -t "$OUT"/sltech-*.db.gz 2>/dev/null | head -1)
  if [ -z "$last" ]; then
    bad backup-missing "هیچ پشتیبانی در $OUT نیست."
  else
    age=$(( ( $(date +%s) - $(stat -c %Y "$last") ) / 60 ))
    if [ "$age" -gt "$MAX_AGE_MIN" ]; then
      bad backup-stale "تازه‌ترین پشتیبان $age دقیقه پیش است — کرونِ پشتیبان کار نمی‌کند."
    elif [ "$(stat -c %s "$last")" -lt 1024 ]; then
      bad backup-tiny "پشتیبانِ آخر کمتر از یک کیلوبایت است — یعنی خالی است."
    else
      good backup-stale "پشتیبان: $age دقیقه پیش، $(du -h "$last" | cut -f1)"
      clear_once backup-missing; clear_once backup-tiny
    fi
  fi

  # ۲) جای دیسک
  local pct
  pct=$(df -P "$OUT" 2>/dev/null | awk 'NR==2{gsub("%","",$5); print $5}')
  if [ -n "${pct:-}" ] && [ "$pct" -ge "$DISK_PCT" ]; then
    bad disk "دیسک ${pct}٪ پر است — پشتیبان‌ها و پیوست‌ها جا کم می‌آورند."
  else
    good disk "دیسک: ${pct:-?}٪ پر"
  fi

  # ۳) خودِ سرویس. دو بار می‌پرسیم: یک نرسیدن می‌تواند یک لحظهٔ
  #    بازنشانی باشد، نه خرابی.
  local code=0
  code=$(curl -s -o /dev/null -m 5 -w '%{http_code}' "http://127.0.0.1:$PORT/healthz" 2>/dev/null)
  if [ "$code" != "200" ]; then
    sleep 5
    code=$(curl -s -o /dev/null -m 5 -w '%{http_code}' "http://127.0.0.1:$PORT/healthz" 2>/dev/null)
  fi
  if [ "$code" = "200" ]; then
    good service "سرویس بالاست"
  else
    bad service "سرویس جواب نمی‌دهد (کدِ $code) — systemctl status sltech"
  fi

  # ۴) خطاهای برنامه در شبانه‌روزِ گذشته. خودِ سرویس سرِ هر خطا پیام
  #    می‌دهد (ساعتی یک بار برای هر امضا)؛ این‌جا جمعش را می‌بینیم،
  #    تا خطایی که پیامش رفته و فراموش شده هم دیده شود.
  local errs
  errs=$(node -e "
const {DatabaseSync}=require('node:sqlite');
try{
  const db=new DatabaseSync(process.argv[1]);
  const since=Date.now()-86400000;
  const r=db.prepare('SELECT COUNT(*) k, COALESCE(SUM(n),0) n FROM app_errors WHERE last>=?').get(since);
  const top=db.prepare('SELECT method,path,msg,n FROM app_errors WHERE last>=? ORDER BY n DESC LIMIT 3').all(since);
  console.log(JSON.stringify({k:r.k, n:r.n, top}));
}catch(e){ console.log(JSON.stringify({k:0,n:0,top:[]})); }
" "$DB" 2>/dev/null)
  local kinds
  kinds=$(echo "$errs" | sed 's/.*"k":\([0-9]*\).*/\1/')
  if [ "${kinds:-0}" -gt 0 ]; then
    local total
    total=$(echo "$errs" | sed 's/.*"n":\([0-9]*\).*/\1/')
    bad apperrors "$kinds جور خطا در ۲۴ ساعت گذشته ($total بار) — ops.sh errors"
  else
    good apperrors "خطای برنامه‌ای در ۲۴ ساعت گذشته نبوده"
  fi

  # ۵) سطحِ عمومیِ سایت: چند مقاله منتشر شده و نقشهٔ سایت چند نشانی
  #    دارد. چرا این‌جا: یک بار سرچ کنسول ۲۴ نشانی نشان داد و ۲۴ دقیقاً
  #    «خانه + فهرستِ مقاله‌ها + ۲۲ صفحهٔ شغلی» است — یعنی هیچ مقاله‌ای
  #    در نقشه نبود و هیچ‌کس خبر نداشت. مقاله‌ای که پیش‌نویس مانده،
  #    نوشته نشده حساب می‌شود، و این تنها جایی است که هر روز نگاه
  #    می‌شود.
  local arts pub locs
  arts=$(node -e "
const {DatabaseSync}=require('node:sqlite');
try{
  const db=new DatabaseSync(process.argv[1]);
  const r=db.prepare('SELECT COUNT(*) t, COALESCE(SUM(published),0) p FROM sl_articles').get();
  console.log(r.t+' '+r.p);
}catch(e){ console.log('- -'); }
" "$DB" 2>/dev/null)
  pub=${arts##* }
  arts=${arts%% *}
  locs=$(curl -s -m 5 -H 'Host: sltech.ir' "http://127.0.0.1:$PORT/sitemap.xml" 2>/dev/null |
         grep -c '<loc>' || true)
  if [ "${locs:-0}" -lt 2 ]; then
    bad sitemap "نقشهٔ سایت خالی است (${locs:-0} نشانی) — گوگل چیزی برای خزیدن ندارد."
  else
    good sitemap "نقشهٔ سایت: $locs نشانی"
  fi
  if [ "$arts" = "-" ]; then
    say "  مقاله‌ها خوانده نشد."
  elif [ "${pub:-0}" -lt "${arts:-0}" ]; then
    say "  ℹ️  مقاله: $arts نوشته، $pub منتشرشده — بقیه پیش‌نویس‌اند و در سایت نیستند."
  else
    say "  ✅ مقاله: هر $arts نوشته منتشر شده‌اند"
  fi
}

# ---------- فهرستِ خطاها ----------
# برای وقتی که پیام آمده و باید دید دقیقاً چه بوده.
errors(){
  say "— خطاهای برنامه —"
  node -e "
const {DatabaseSync}=require('node:sqlite');
const db=new DatabaseSync(process.argv[1]);
const rows=db.prepare('SELECT method,path,msg,n,first,last FROM app_errors ORDER BY last DESC LIMIT 40').all();
if(!rows.length){ console.log('  چیزی ثبت نشده.'); }
for(const r of rows){
  const d=new Date(r.last).toISOString().slice(0,16).replace('T',' ');
  console.log('  ['+d+'] x'+r.n+'  '+r.method+' '+r.path);
  console.log('      '+r.msg);
}
" "$DB" 2>/dev/null || say "  خوانده نشد."
}

# ---------- آزمونِ بازیابی ----------
# پشتیبانی که باز نشود پشتیبان نیست. شبی یک بار آخرین نسخه در یک
# فایلِ موقت باز می‌شود، سلامتش چک می‌شود و جدول‌های اصلی شمرده
# می‌شوند. اگر صفر درآمد، یعنی نسخه به درد نمی‌خورد.
restore(){
  say "— آزمونِ بازیابی —"
  local last tmp
  last=$(ls -t "$OUT"/sltech-*.db.gz 2>/dev/null | head -1)
  if [ -z "$last" ]; then bad restore "پشتیبانی برای آزمودن نیست."; return; fi
  tmp=$(mktemp -d)
  if ! gunzip -c "$last" > "$tmp/t.db" 2>/dev/null; then
    bad restore "پشتیبانِ آخر باز نشد (gunzip) — $(basename "$last")"
    rm -rf "$tmp"; return
  fi
  local out
  out=$(node -e "
const {DatabaseSync}=require('node:sqlite');
try{
  const db=new DatabaseSync(process.argv[1]);
  const ok=db.prepare('PRAGMA integrity_check').get();
  const n=t=>{ try{ return db.prepare('SELECT COUNT(*) c FROM '+t).get().c; }catch(e){ return -1; } };
  console.log(JSON.stringify({ ok:Object.values(ok)[0], panels:n('panels'), kartabl:n('kartabl') }));
}catch(e){ console.log(JSON.stringify({ ok:'باز نشد: '+e.message })); }
" "$tmp/t.db" 2>/dev/null)
  rm -rf "$tmp"
  case "$out" in
    *'"ok":"ok"'*)
      local p k
      p=$(echo "$out" | sed 's/.*"panels":\([-0-9]*\).*/\1/')
      k=$(echo "$out" | sed 's/.*"kartabl":\([-0-9]*\).*/\1/')
      if [ "${p:-0}" -gt 0 ]; then
        good restore "پشتیبانِ $(basename "$last") سالم است — $p کارتابل، $k ردیفِ داده"
      else
        bad restore "پشتیبان باز شد ولی خالی است — $out"
      fi;;
    *) bad restore "پشتیبانِ آخر سالم نیست — $out";;
  esac
}

# ---------- پشتیبانِ فایلِ کلیدها ----------
# دیتابیس پشتیبان دارد، ولی /etc/sltech/env نه. اگر سرور از دست برود،
# داده هست و توکن‌ها نیستند — و بعضی‌شان دیگر ساخته نمی‌شوند.
#
# رمز لازم است و از خودِ آدم پرسیده می‌شود (یا OPS_ENV_PASS). بی‌رمز
# کپی نمی‌گیریم: یک فایلِ متنیِ پر از توکن کنارِ پشتیبان‌ها، خودش یک
# در است.
env_backup(){
  say "— پشتیبانِ فایلِ کلیدها —"
  [ -f "$ENVF" ] || { say "  ❌ $ENVF نیست."; fails=$((fails+1)); return; }
  command -v openssl >/dev/null 2>&1 || { say "  ❌ openssl نصب نیست."; fails=$((fails+1)); return; }
  local pass="${OPS_ENV_PASS:-}"
  if [ -z "$pass" ]; then
    printf '  رمز برای فایلِ رمزشده: '
    read -rs pass; echo
  fi
  [ -n "$pass" ] || { say "  ❌ رمز خالی بود."; fails=$((fails+1)); return; }
  mkdir -p "$OUT/env"
  local stamp; stamp=$(date +%Y%m%d-%H%M)
  local f="$OUT/env/env-$stamp.enc"
  if OPS_PASS="$pass" openssl enc -aes-256-cbc -pbkdf2 -iter 200000 -salt \
       -in "$ENVF" -out "$f" -pass env:OPS_PASS 2>/dev/null; then
    chmod 600 "$f"
    say "  ✅ $f"
    say "  این فایل را جایی بیرونِ همین سرور نگه دارید."
    say "  برگرداندن:  openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -in $f -out env"
  else
    say "  ❌ رمزگذاری نشد."; fails=$((fails+1))
  fi

  # کلیدِ امضای برنامهٔ اندروید. یک بار گم شد و نسخهٔ تازهٔ برنامه
  # دیگر «همان برنامه» حساب نمی‌شد — یعنی هر کاربری باید اول قبلی را
  # پاک می‌کرد. این فایل در مخزن نیست و نباید باشد، پس تنها جایش همین
  # سرور است و تنها پشتیبانش همین‌جا ساخته می‌شود.
  if [ -f "$KEYSTORE" ]; then
    local kf="$OUT/env/keystore-$stamp.enc"
    if OPS_PASS="$pass" openssl enc -aes-256-cbc -pbkdf2 -iter 200000 -salt \
         -in "$KEYSTORE" -out "$kf" -pass env:OPS_PASS 2>/dev/null; then
      chmod 600 "$kf"
      say "  ✅ $kf"
      say "  رمزِ خودِ کلید جدا از این است و جایی ذخیره نمی‌شود — آن را"
      say "  در مدیرِ رمزتان نگه دارید، وگرنه این فایل هم به درد نمی‌خورد."
    else
      say "  ❌ کلیدِ اندروید رمزگذاری نشد."; fails=$((fails+1))
    fi
  else
    say "  ℹ️ کلیدِ اندروید ($KEYSTORE) نیست — رد شد."
  fi
}

case "${1:-check}" in
  check)   check;;
  errors)  errors;;
  restore) restore;;
  env)     env_backup;;
  all)     check; restore;;
  *) echo "استفاده: bash server/ops.sh [check|errors|restore|env|all]"; exit 2;;
esac

[ "$fails" -eq 0 ] && say "— همه‌چیز سرِ جایش —" || say "— $fails مورد ایراد داشت —"
exit 0
```


<a id="serverrollbacksh"></a>
## `server/rollback.sh`

```bash
#!/bin/bash
# ==================== برگشت به نسخهٔ قبل ====================
# استقرار یک دستور است (update.sh) و برگشت هیچ دستوری نداشت — یعنی
# شبی که استقراری خراب از آب دربیاید، باید همان شب دستوراتش را از نو
# سرِهم می‌کردیم. بدترین وقتِ یاد گرفتن.
#
#   bash /opt/sltech/app/server/rollback.sh          یک قدم عقب
#   bash /opt/sltech/app/server/rollback.sh <sha>    به همان نسخه
#   bash /opt/sltech/app/server/rollback.sh --list   نسخه‌های اخیر
#
# کاری که می‌کند: کدِ همان نسخه را می‌گذارد، سرویس را بالا می‌آورد و
# می‌سنجد که جواب می‌دهد. دیتابیس دست نمی‌خورد — برگشتِ داده کارِ
# پشتیبان است، نه این.

APP=${APP:-/opt/sltech/app}
PORT=${PORT:-8787}

say()  { printf '\n\033[1m== %s\033[0m\n' "$*"; }
ok()   { printf '   \033[32mok\033[0m   %s\n' "$*"; }
bad()  { printf '   \033[31mBAD\033[0m  %s\n' "$*"; }
die()  { printf '\n\033[31m%s\033[0m\n\n' "$*"; exit 1; }

[ "$(id -u)" = 0 ] || die "با کاربرِ root اجرا کن."
[ -d "$APP/.git" ] || die "برنامه در $APP نیست."

if [ "${1:-}" = "--list" ]; then
  git -C "$APP" log --oneline -15
  exit 0
fi

NOW=$(git -C "$APP" rev-parse --short HEAD)
TARGET="${1:-}"
[ -n "$TARGET" ] || TARGET=$(git -C "$APP" rev-parse --short HEAD~1 2>/dev/null)
[ -n "$TARGET" ] || die "نسخهٔ قبلی پیدا نشد."

git -C "$APP" cat-file -e "$TARGET^{commit}" 2>/dev/null || die "«$TARGET» نسخهٔ معتبری نیست."

say "برگشت از $NOW به $TARGET"
git -C "$APP" log --oneline -1 "$TARGET" | sed 's/^/   /'

if [ -n "$(git -C "$APP" status --porcelain)" ]; then
  bad "روی سرور فایلِ دست‌خورده هست:"
  git -C "$APP" status --short
  die "اول تکلیفشان روشن شود."
fi

# شاخه رها می‌شود (detached) — عمدی است: تا وقتی روی نسخهٔ قدیمی
# هستیم، update.sh خودش می‌گوید که روی شاخه نیستیم و اشتباهی pull
# نمی‌کند.
git -C "$APP" checkout --quiet "$TARGET" || die "checkout نشد."
ok "کد برگشت"

# اگر وابستگی‌ها بینِ این دو نسخه عوض شده‌اند، باید دوباره نصب شوند
if git -C "$APP" diff --name-only "$TARGET" "$NOW" 2>/dev/null | grep -q '^package.*\.json$'; then
  (cd "$APP" && npm install --omit=dev --no-audit --no-fund) || bad "npm install نشد — ولی ادامه می‌دهیم."
fi

say "سرویس"
systemctl restart sltech || die "سرویس راه نیفتاد."
sleep 3
[ "$(systemctl is-active sltech)" = active ] || {
  journalctl -u sltech -n 25 --no-pager
  die "نسخهٔ قبلی هم بالا نیامد — یعنی ایراد از کد نیست."
}
ok "سرویس بالاست"

CODE=$(curl -s -o /dev/null -w '%{http_code}' -H 'Host: sltech.ir' "http://127.0.0.1:$PORT/")
[ "$CODE" = 200 ] && ok "صفحهٔ اصلی $CODE" || { bad "صفحهٔ اصلی $CODE داد"; journalctl -u sltech -n 20 --no-pager; }

node "$APP/server/index.js" --notify "↩️ SLTech به نسخهٔ $TARGET برگشت (از $NOW)" >/dev/null 2>&1

cat <<EOT

تمام. روی نسخهٔ $TARGET هستیم و شاخه رها شده است.

برای برگشت به آخرین نسخه، وقتی ایراد درست شد:
  git -C $APP checkout claude/dazzling-dirac-a5e75m && bash $APP/server/update.sh

EOT
```


<a id="serverrun-testssh"></a>
## `server/run-tests.sh`

```bash
#!/usr/bin/env bash
# همهٔ آزمون‌های مرورگری، پشتِ سر هم.
#
# چرا یک اسکریپت و نه «node *.test.mjs»: سقفِ تعدادِ ورود سمتِ سرور،
# یک اجرای پشتِ سر هم را با ۴۲۹ می‌خواباند. آن سقف برای کاربرِ واقعی
# درست است و دست نمی‌خورد؛ این‌جا فقط پیش از شروع پاک می‌شود.
set -u
DB="${DB_FILE:?DB_FILE را بدهید — همان که سرورِ محلی با آن بالا آمده}"
BASE="${VS_BASE:-http://127.0.0.1:8911}"

clear_limits(){
  node -e "
const {DatabaseSync}=require('node:sqlite');
try{ new DatabaseSync(process.argv[1]).prepare('DELETE FROM rate_limits').run(); }catch(e){}
" "$DB" 2>/dev/null
}
clear_limits

cd "$(dirname "$0")"
fail=0

# ---------- ردهٔ «دودِ سریع» ----------
# مجموعهٔ کامل بیست‌وپنج دقیقه است. این برای پیش از استقرار درست
# است، ولی برای «همین الان یک چیزی عوض کردم، چیزی نشکسته؟» نه —
# و وقتی بازخورد بیست‌وپنج دقیقه باشد، آدم آن را نمی‌گیرد و امیدوار
# می‌ماند.
#
# «bash server/run-tests.sh smoke» همان آزمون‌هایی را می‌گیرد که اگر
# بشکنند یعنی چیزِ بنیادی شکسته: صفحه بالا می‌آید، سرِهم می‌شود،
# ورود کار می‌کند، داشبورد و جدول‌ها می‌آیند، و آیکن و قالب سالم‌اند.
# دو دقیقه. سبز بودنش «همه‌چیز درست است» نیست؛ «چیزی به‌کل نشکسته»
# است — و همین، بیست‌وپنج دقیقه زودتر.
#
# و یک کارِ دوم هم می‌کند که اولش منظور نبود: چون زیرمجموعه‌ای از
# مجموعه را روی دیتابیسِ تازه اجرا می‌کند، هر آزمونی که به حالتِ
# به‌جامانده از آزمونِ قبلی تکیه کرده باشد همین‌جا لو می‌رود.
# «uniform» همین‌طور پیدا شد: انتظار داشت گروه‌های نوار باز باشند،
# در حالی که خودش بازشان نمی‌کرد. حالا می‌کند.
#
# پس هر چه در این فهرست است باید تنها هم اجرا شود. اگر فایلی این‌جا
# افتاد، اول خودِ آزمون را نگاه کن، نه کد را.
SMOKE="
  tplcheck.test.mjs claim.test.mjs guard.test.mjs theme.test.mjs uniform.test.mjs
  icons.test.mjs views.test.mjs chat.test.mjs charts.test.mjs
  systems.test.mjs rates.test.mjs pwa.test.mjs narrow.test.mjs
  overdue.test.mjs undo.test.mjs find.test.mjs digest.test.mjs
  dlink.test.mjs digestui.test.mjs ro.test.mjs roui.test.mjs diff.test.mjs party.test.mjs monthcmp.test.mjs botremind.test.mjs starqueue.test.mjs tfa.test.mjs stray.test.mjs
"
MODE="${1:-full}"
# ترتیب مهم است: چند آزمون روی کارتابلِ نمونه‌ای که قبلی ساخته
# حساب می‌کنند. فهرست یک‌جاست تا نگهبانِ پایینِ فایل هم از همین
# بخواند و بتواند بگوید چه فایلی جا افتاده.
LIST="
  theme.test.mjs serversize.test.mjs vshare.test.mjs vshare-ui.test.mjs
  veeam.test.mjs veeam-ui.test.mjs rowdrag-all.test.mjs donedate.test.mjs
  mobile-shared.test.mjs chat.test.mjs views.test.mjs veeam-match.test.mjs
  sendcreds.test.mjs sendcreds-ui.test.mjs dayjump.test.mjs
  vaultexp.test.mjs lastseen.test.mjs daydone.test.mjs bell.test.mjs
  badpass.test.mjs instplus.test.mjs bellgo.test.mjs until.test.mjs
  noscroll.test.mjs daycal.test.mjs ktheme.test.mjs datefill.test.mjs
  pwa.test.mjs repeat.test.mjs find.test.mjs rowsheet.test.mjs
  attach.test.mjs push.test.mjs cal.test.mjs news.test.mjs pickcal.test.mjs
  notes.test.mjs guard.test.mjs split.test.mjs addbelow.test.mjs
  addrow-chip.test.mjs admin-autofill.test.mjs backup-partial.test.mjs
  date-lands.test.mjs datepick.test.mjs dayexport.test.mjs
  editmode-kept.test.mjs longcell.test.mjs nav-nomove.test.mjs
  notes-persist.test.mjs row-appears.test.mjs rowdrag.test.mjs
  site-anim.test.mjs site-anim2.test.mjs win-icons.test.mjs
  xlsx-import.test.mjs xlsx-import-fin.test.mjs xlsx-sample.test.mjs
  merge.test.mjs apperr.test.mjs maghale.test.mjs rownote.test.mjs
  updown.test.mjs seo.test.mjs aria.test.mjs narrow.test.mjs orgroles.test.mjs
  duesoon.test.mjs icons.test.mjs adminnarrow.test.mjs bkhtml.test.mjs bkseen.test.mjs bkfixzip.test.mjs bots.test.mjs schedcolor.test.mjs restore.test.mjs bkbtn.test.mjs undelete.test.mjs panelkb.test.mjs prune.test.mjs weight.test.mjs xlsxout.test.mjs appmeta.test.mjs chips.test.mjs printbtn.test.mjs bottg.test.mjs esm.test.mjs munasebat.test.mjs bkbody.test.mjs contrast.test.mjs pace.test.mjs gone.test.mjs charts.test.mjs overdue.test.mjs monthkey.test.mjs tourpos.test.mjs carry.test.mjs latemoney.test.mjs tidy.test.mjs polish.test.mjs printorient.test.mjs undo.test.mjs money.test.mjs tsort.test.mjs donepick.test.mjs bulkadd.test.mjs printpaper.test.mjs ping.test.mjs finprint.test.mjs portcheck.test.mjs rsdue.test.mjs systems.test.mjs health.test.mjs uniform.test.mjs snip.test.mjs runbook.test.mjs compfa.test.mjs zipper.test.mjs plural.test.mjs loginwait.test.mjs zipoffice.test.mjs zippdf.test.mjs squeeze.test.mjs iban.test.mjs report.test.mjs ledger.test.mjs study.test.mjs calevt.test.mjs tplcheck.test.mjs claim.test.mjs rates.test.mjs strip.test.mjs bundle.test.mjs tblxlsx.test.mjs digest.test.mjs dlink.test.mjs digestui.test.mjs ro.test.mjs roui.test.mjs diff.test.mjs party.test.mjs monthcmp.test.mjs botremind.test.mjs starqueue.test.mjs tfa.test.mjs stray.test.mjs"

RUN="$LIST"
if [ "$MODE" = "smoke" ]; then
  RUN="$SMOKE"
  echo "— دودِ سریع: $(echo $SMOKE | wc -w) فایل از $(echo $LIST | wc -w). برای همه: بدونِ «smoke»."
fi

for f in $RUN; do
  [ -f "$f" ] || continue
  printf '%-24s ' "$f"
  # پیش از هر فایل، نه فقط یک بار سرِ شروع: مجموعه که بزرگ شد، سقفِ
  # ورود وسطِ اجرا پر می‌شد و آزمونِ ششم با ۴۲۹ می‌افتاد — ایرادِ
  # مجموعه، نه ایرادِ کد.
  clear_limits
  # DB_FILE هم می‌رود: چند آزمون باید ردیفی را که از راهِ ربات
  # می‌آید (مثلِ گفتگوی بله) خودشان در جدول بگذارند.
  out=$(VS_BASE="$BASE" DB_FILE="$DB" node "$f" 2>&1); rc=$?
  echo "$out" | tail -1
  # کدِ خروج، نه خطِ آخر. تا امروز این‌جا فقط دنبالِ الگوی «N bad» در
  # خطِ آخر می‌گشت — و خطِ آخرِ آزمونی که کرش کرده «Node.js v22.x»
  # است، که با آن الگو نمی‌خواند. یعنی آزمونی که اصلاً اجرا نشده بود
  # «قبول» حساب می‌شد.
  #
  # یک بار همین شد: سرورِ محلی خوابیده بود، هر آزمونِ مرورگری کرش
  # کرد، و مجموعه «۰ bad» و خروجِ صفر داد. مجموعه‌ای که نتواند
  # نیفتادن را از نرسیدن جدا کند، از نبودنش بدتر است — چون به آن
  # اعتماد می‌شود.
  #
  # هر آزمون با «process.exit(bad ? 1 : 0)» تمام می‌شود، پس کدِ خروج
  # هم شکستِ سنجه‌ها را می‌گوید و هم کرش را.
  if [ "$rc" -ne 0 ]; then
    fail=1
    bads=$(echo "$out" | grep -E '^ +BAD')
    if [ -n "$bads" ]; then
      # خطِ آخر می‌گوید «افتاد»، نه «چرا».
      echo "$bads" | sed 's/^/    /'
    else
      # هیچ سنجه‌ای نیفتاده ولی کد خروجِ غیرصفر داده: یعنی کرش.
      echo "    ⚠️  اجرا نشد (کدِ خروج $rc) — چند خطِ آخر:"
      echo "$out" | tail -8 | sed 's/^/      /'
    fi
  fi
done
# فایلی که در این فهرست نیست، اجرا نمی‌شود — و چون اجرا نمی‌شود،
# خراب‌شدنش هم دیده نمی‌شود. یک بار نوزده آزمون همین‌طور خاموش ماندند
# و کسی خبر نداشت. این‌جا هر فایلی که جا افتاده باشد نام برده می‌شود.
missing=""
# بی‌نقل‌قول، تا خطِ تازه هم فاصله حساب شود — وگرنه نامِ اول و آخرِ هر
# خط هیچ‌وقت پیدا نمی‌شد و نگهبان بی‌صدا رد می‌شد.
flat=" $(echo $LIST) "
for f in *.test.mjs; do
  case "$flat" in *" $f "*) ;; *) missing="$missing $f";; esac
done
if [ -n "$missing" ]; then
  echo
  echo "⚠️  این آزمون‌ها در فهرست نیستند و اجرا نشدند:$missing"
  echo "    یا به فهرستِ بالا اضافه‌شان کن، یا پاکشان کن."
  fail=1
fi

exit $fail
```


<a id="serversqueeze-toolssh"></a>
## `server/squeeze-tools.sh`

```bash
#!/usr/bin/env bash
# نصبِ ابزارهای فشرده‌سازی روی سرورِ کارتابل.
#
# یک بار اجرا می‌شود و تمام. تا وقتی این‌ها نباشند، بخشِ «فشرده‌ساز
# فایل» همان کارِ کم‌جانِ داخلِ مرورگر را می‌کند و حجمِ فایلِ ورد و
# PDF را کم نمی‌کند.
#
#   bash /opt/sltech/app/server/squeeze-tools.sh
#
# چه نصب می‌شود و چرا:
#   ghostscript  — PDF را بازنویسی می‌کند و تصویرهایش را سبک، بی‌آنکه
#                  متن و فونت و قابلیتِ جست‌وجو را از بین ببرد.
#   imagemagick  — عکس، و عکس‌های داخلِ فایلِ ورد و اکسل و پاورپوینت.
#   libreoffice  — فقط برای emf و wmf، یعنی عکسی که از خودِ آفیس کپی
#                  شده. سنگین‌ترینشان است (حدود ۴۰۰ مگابایت)؛ اگر جا
#                  نداری با NO_OFFICE=1 ردش کن.
#   ffmpeg       — ویدیو. با NO_VIDEO=1 رد می‌شود.
set -u

say() { printf '\n\033[1m%s\033[0m\n' "$*"; }

PKGS="ghostscript imagemagick"
[ "${NO_OFFICE:-0}" = "1" ] || PKGS="$PKGS libreoffice-core libreoffice-draw"
[ "${NO_VIDEO:-0}" = "1" ]  || PKGS="$PKGS ffmpeg"

say "نصب: $PKGS"
if command -v apt-get >/dev/null 2>&1; then
  export DEBIAN_FRONTEND=noninteractive
  apt-get update -qq || true
  # shellcheck disable=SC2086
  apt-get install -y --no-install-recommends $PKGS
elif command -v dnf >/dev/null 2>&1; then
  # shellcheck disable=SC2086
  dnf install -y $PKGS
elif command -v yum >/dev/null 2>&1; then
  # shellcheck disable=SC2086
  yum install -y $PKGS
else
  echo "مدیرِ بسته‌ای پیدا نشد. دستی نصب کن: $PKGS"
  exit 1
fi

say "بررسی"
ok=1
for c in gs convert soffice ffmpeg; do
  if command -v "$c" >/dev/null 2>&1; then
    printf '  ✓ %-10s %s\n' "$c" "$(command -v "$c")"
  else
    printf '  ✗ %-10s نیست\n' "$c"
    [ "$c" = "soffice" ] && [ "${NO_OFFICE:-0}" = "1" ] && continue
    [ "$c" = "ffmpeg" ] && [ "${NO_VIDEO:-0}" = "1" ] && continue
    ok=0
  fi
done

# ImageMagick روی اوبونتو PDF را به‌خاطرِ یک آسیب‌پذیریِ قدیمیِ
# Ghostscript بسته نگه می‌دارد. ما PDF را با خودِ gs می‌دهیم، نه با
# ImageMagick، پس این بسته‌بودن مشکلی نیست و بازش نمی‌کنیم.

say "راه‌اندازیِ دوبارهٔ سرویس"
if command -v systemctl >/dev/null 2>&1 && systemctl is-active --quiet sltech; then
  systemctl restart sltech && echo "  ✓ sltech دوباره راه افتاد"
else
  echo "  — سرویس خودش را دوباره راه بینداز"
fi

if [ "$ok" = "1" ]; then
  say "آماده است. بخشِ فشرده‌ساز از این به بعد کارِ اصلی را روی سرور می‌کند."
else
  say "بعضی ابزارها نصب نشدند؛ همان‌ها کار نمی‌کنند و بقیه کار می‌کنند."
  exit 1
fi
```


<a id="servertypechecksh"></a>
## `server/typecheck.sh`

```bash
#!/usr/bin/env bash
# ==================== بررسیِ نوعی ====================
# کدِ ماژول‌های src/ جاوااسکریپتِ بی‌نوع است و تنها تورِ ایمنی‌اش
# صد و سی فایلِ آزمونِ مرورگری است. آن‌ها رفتار را می‌گیرند، ولی
# «r.cpu» در برابر «r.c5» را نه — آن یکی فقط وقتی معلوم می‌شود که
# کسی آن مسیر را اجرا کند.
#
# tsc با checkJs همین را می‌گیرد، بی‌آن‌که یک خط کد عوض شود.
#
# ولی امروز صد و نود و شش خطا دارد و هیچ‌کدامشان باگ نیستند: حدسِ
# نوع روی اصطلاح‌های معمولِ جاوااسکریپت است (آرایه‌ای که tsc
# «string|number» می‌بیند و در زمانِ اجرا همیشه عدد است). پاک کردنِ
# همهٔ آن‌ها یعنی بازنویسیِ کدِ سالم برای راضی کردنِ ابزار.
#
# پس خطِ پایه: همین‌ها ثبت می‌شوند و فقط خطای *تازه* می‌افتد. یعنی
# از امروز هیچ خطای نوعیِ تازه‌ای بی‌صدا وارد نمی‌شود، بی‌آن‌که امروز
# چیزی بازنویسی شود.
#
#   bash server/typecheck.sh            سنجیدن
#   bash server/typecheck.sh --save     ثبتِ خطِ پایهٔ تازه
set -u
cd "$(dirname "$0")/.."
BASE="server/typecheck.baseline.txt"
TSC="node_modules/.bin/tsc"

[ -x "$TSC" ] || { echo "tsc نیست — «npm install» بزنید."; exit 0; }

# شماره خط و ستون در امضا نمی‌آید: افزودنِ یک خط به بالای فایل
# نباید کلِ خطِ پایه را عوض کند.
sig(){ sed -E 's/\(([0-9]+),([0-9]+)\)//' | grep -E 'error TS' | sort -u; }

now=$("$TSC" -p tsconfig.json 2>&1 | sig)

if [ "${1:-}" = "--save" ]; then
  printf '%s\n' "$now" > "$BASE"
  echo "خطِ پایه ثبت شد: $(printf '%s\n' "$now" | grep -c . ) امضا"
  exit 0
fi

[ -f "$BASE" ] || { echo "خطِ پایه نیست. یک بار «bash server/typecheck.sh --save» بزنید."; exit 1; }

new=$(comm -23 <(printf '%s\n' "$now") <(sort -u "$BASE"))
gone=$(comm -13 <(printf '%s\n' "$now") <(sort -u "$BASE"))

if [ -n "$gone" ]; then
  echo "— $(printf '%s\n' "$gone" | grep -c .) خطای قدیمی رفت. اگر عمدی بود، «--save» بزنید."
fi

if [ -n "$new" ]; then
  echo
  echo "⚠️  خطای نوعیِ تازه:"
  printf '%s\n' "$new" | sed 's/^/    /'
  echo
  echo "    اگر واقعاً باگ است، درستش کن. اگر حدسِ غلطِ tsc است و"
  echo "    کد سالم است، «bash server/typecheck.sh --save» بزن."
  exit 1
fi

echo "بی‌خطای نوعیِ تازه ($(printf '%s\n' "$now" | grep -c .) امضا در خطِ پایه)."
```


<a id="serverupdatesh"></a>
## `server/update.sh`

```bash
#!/bin/bash
# ==================== به‌روز کردنِ سرور ====================
# کدِ تازه را می‌گیرد، سرویس را دوباره بالا می‌آورد و می‌سنجد که
# واقعاً جواب می‌دهد. روی سرور، با کاربرِ root:
#
#   bash /opt/sltech/app/server/update.sh
#
# چرا جدا از go.sh؟ چون go.sh برای دورانِ جابه‌جاییِ دامنه نوشته شده
# بود و مرحلهٔ یکش کرونِ پشتیبان را خاموش می‌کند. آن کار همان موقع
# درست بود و حالا نیست — کسی که فقط می‌خواهد کدِ تازه را بیاورد،
# نباید مجبور باشد یادش بماند که آن خط را رد کند.
#
# «set -e» عمداً نیست: یک بار جلسهٔ SSH را بست. هر قدم خودش بررسی
# می‌شود و با پیامِ روشن می‌ایستد.

# این دو را می‌شود از بیرون داد تا بشود اسکریپت را جای دیگری هم آزمود
APP=${APP:-/opt/sltech/app}
PORT=${PORT:-8787}

# سه حالت:
#   bash server/update.sh            به‌روزرسانیِ معمولی
#   bash server/update.sh --try      نسخهٔ تازه را جدا بالا می‌آورد و
#                                    می‌سنجد، بی‌آن‌که تولید را دست بزند
#   bash server/update.sh --back     برگشت به آخرین نسخه‌ای که سالم بالا آمد
MODE=""
case "${1:-}" in
  --try|--back) MODE="$1" ;;
  "")           MODE="" ;;
  *) echo "حالتِ ناشناخته: $1  (--try یا --back یا هیچ)"; exit 2 ;;
esac

# دفترِ نسخه‌های سالم. هر استقرار که تا آخر برود این‌جا ثبت می‌شود،
# پس «--back» می‌داند به کجا برگردد — نه به کامیتِ قبلی، که ممکن است
# خودش خراب بوده باشد، بلکه به آخرین نسخه‌ای که واقعاً جواب داد.
GOOD="$APP/.deploy-good"
PORT_TRY=${PORT_TRY:-8799}

say()  { printf '\n\033[1m== %s\033[0m\n' "$*"; }
ok()   { printf '   \033[32mok\033[0m   %s\n' "$*"; }
bad()  { printf '   \033[31mBAD\033[0m  %s\n' "$*"; }
die()  { printf '\n\033[31m%s\033[0m\n\n' "$*"; exit 1; }

[ "$(id -u)" = 0 ] || die "با کاربرِ root اجرا کن."
[ -d "$APP/.git" ] || die "برنامه در $APP نیست."

# ==================== پیش‌آزمایش ====================
# استقرار مستقیم روی تولید است و تنها چیزی که پیش از آن اجرا می‌شود
# نگهبانِ قالب‌هاست. او «صفحه بالا نمی‌آید» را می‌گیرد، ولی رفتار را
# نه — و روی دادهٔ واقعی چیزهایی پیدا می‌شود که روی دادهٔ آزمون نه.
#
# «--try» کدِ تازه را در یک پوشهٔ جدا، روی پورتی جدا، با یک «کپیِ»
# دیتابیسِ واقعی بالا می‌آورد و می‌سنجد. تولید حتی لمس نمی‌شود:
# نه سرویسش ری‌استارت می‌شود، نه دیتابیسش باز می‌شود برای نوشتن.
if [ "$MODE" = "--try" ]; then
  say "پیش‌آزمایش — تولید دست نمی‌خورد"
  TRYDIR=${TRYDIR:-/tmp/sltech-try}
  SRCDB=${DB_FILE:-/var/lib/sltech/sltech.db}
  [ -f "$SRCDB" ] || die "دیتابیس پیدا نشد: $SRCDB  (با DB_FILE=... بدهید)"

  rm -rf "$TRYDIR"; mkdir -p "$TRYDIR"
  git -C "$APP" fetch --quiet origin || die "fetch نشد."
  BR=$(git -C "$APP" rev-parse --abbrev-ref HEAD)
  git clone --quiet --shared --branch "$BR" "$APP" "$TRYDIR/app" || die "کلونِ محلی نشد."
  git -C "$TRYDIR/app" reset --quiet --hard "origin/$BR" || die "رفتن روی نسخهٔ تازه نشد."
  echo "   نسخهٔ آزمایشی: $(git -C "$TRYDIR/app" log --oneline -1)"

  # کپیِ امنِ دیتابیسِ زنده. «.backup» قفل را رعایت می‌کند؛ cp ساده
  # وسطِ یک نوشتن، فایلِ نیمه‌کاره می‌دهد.
  if command -v sqlite3 >/dev/null 2>&1; then
    sqlite3 "$SRCDB" ".backup '$TRYDIR/t.db'" || die "کپیِ دیتابیس نشد."
  else
    cp "$SRCDB" "$TRYDIR/t.db" || die "کپیِ دیتابیس نشد."
  fi
  ok "کپیِ دیتابیس ($(du -h "$TRYDIR/t.db" | cut -f1))"

  (cd "$TRYDIR/app" && npm install --omit=dev --no-audit --no-fund) >/dev/null 2>&1 \
    || die "npm install در نسخهٔ آزمایشی نشد."

  if (cd "$TRYDIR/app" && node server/tplcheck.mjs); then ok "قالب‌ها سالم‌اند"
  else die "قالب‌ها خراب‌اند — همین‌جا بایست، تولید دست‌نخورده است."; fi

  if (cd "$TRYDIR/app" && node server/claim.mjs >/dev/null); then ok "پرس‌وجوها با شما می‌خوانند"
  else die "پرس‌وجویی به ستونی ارجاع می‌دهد که نیست — همین‌جا بایست."; fi

  (cd "$TRYDIR/app" && node server/migrate.js) >/dev/null 2>&1 \
    && ok "مهاجرت‌ها روی کپی اجرا شدند" \
    || bad "مهاجرت‌ها روی کپی نگرفتند — پیش از استقرار نگاهش کن"

  cat > "$TRYDIR/env" <<EOT
PORT=$PORT_TRY
BIND=127.0.0.1
DB_FILE=$TRYDIR/t.db
PANEL_HOST=sltech.ir
SHOP_HOST=sensacare.ir
PUSH_OFF=1
EOT
  # هر سه ورودی/خروجی بسته می‌شود، نه فقط دوتا. وگرنه سرورِ آزمایشی
  # لولهٔ خروجیِ همین اسکریپت را باز نگه می‌دارد و اگر کسی خروجی را
  # «| tail» کند، انگار اسکریپت هنگ کرده — در حالی که تمام شده.
  (set -a; . "$TRYDIR/env"; set +a; cd "$TRYDIR/app" \
     && nohup node server/index.js > "$TRYDIR/log" 2>&1 < /dev/null &) >/dev/null 2>&1
  UP=""
  for i in $(seq 1 30); do
    c=$(curl -s -o /dev/null -m 2 -w '%{http_code}' -H 'Host: sltech.ir' "http://127.0.0.1:$PORT_TRY/" 2>/dev/null)
    [ "$c" = 200 ] && { UP=1; break; }; sleep 1
  done
  if [ -z "$UP" ]; then tail -30 "$TRYDIR/log"; die "نسخهٔ آزمایشی بالا نیامد. تولید دست‌نخورده است."; fi
  ok "نسخهٔ آزمایشی روی پورتِ $PORT_TRY بالاست، با کپیِ دادهٔ واقعی"

  # چند صفحهٔ اصلی، با دادهٔ واقعی. خطای ۵۰۰ این‌جا یعنی همان خطا
  # روی تولید هم می‌افتاد.
  fail=0
  for path in / /login; do
    c=$(curl -s -o /dev/null -m 10 -w '%{http_code}' -H 'Host: sltech.ir' "http://127.0.0.1:$PORT_TRY$path")
    if [ "$c" = 200 ]; then ok "$path → $c"; else bad "$path → $c"; fail=1; fi
  done
  # نامِ کارتابل‌ها از خودِ دیتابیس. sqlite3 ممکن است روی سرور نباشد،
  # ولی نود هست — وگرنه این برنامه اصلاً اجرا نمی‌شد.
  # کارتابلِ غیرفعال عمداً ۴۰۳ می‌دهد (با یک صفحهٔ روشن، نه ۴۰۴). پس
  # انتظارِ درست را از خودِ دیتابیس می‌گیریم: فعال یعنی ۲۰۰، غیرفعال
  # یعنی ۴۰۳. پیش از این هر کارتابلی که مدیر بسته بود، این‌جا قرمز
  # می‌شد و استقرارِ سالم را «نکن» اعلام می‌کرد — و گیتی که بی‌دلیل
  # قرمز شود، دیگر خوانده نمی‌شود.
  # «غیرفعال» ستونِ جدول نیست؛ داخلِ cfg نشسته. با SELECT ستونی، این
  # پرس‌وجو بی‌صدا خطا می‌داد و SLUGS خالی می‌شد — یعنی هیچ کارتابلی
  # آزمایش نمی‌شد و --try با خیالِ راحت سبز می‌گفت. پس هم از cfg
  # می‌خوانیم، هم خالی‌بودنِ فهرست خودش یک قرمزِ صریح است.
  SLUGS=$(node -e "
const {DatabaseSync}=require('node:sqlite');
try{ const d=new DatabaseSync(process.argv[1]);
  process.stdout.write(d.prepare('SELECT slug, cfg FROM planners LIMIT 8').all().map(r=>{
    let off=false; try{ off=!!JSON.parse(r.cfg||'{}').disabled; }catch(e){}
    return r.slug+':'+(off?403:200); }).join(' ')); }
catch(e){}
" "$TRYDIR/t.db" 2>/dev/null)
  if [ -z "$SLUGS" ]; then
    bad "فهرستِ کارتابل‌ها از دیتابیس خوانده نشد — هیچ کارتابلی آزمایش نشد"
    fail=1
  fi
  for item in $SLUGS; do
    slug=${item%:*}; want=${item##*:}
    c=$(curl -s -o /dev/null -m 10 -w '%{http_code}' -H 'Host: sltech.ir' "http://127.0.0.1:$PORT_TRY/$slug/")
    if [ "$c" = "$want" ]; then
      if [ "$want" = 403 ]; then ok "/$slug/ → $c (بستهٔ مدیر، درست)"
      else ok "/$slug/ → $c"; fi
    else bad "/$slug/ → $c (انتظار $want)"; fail=1; fi
  done

  pkill -f "$TRYDIR/app/server/index.js" 2>/dev/null
  echo
  if [ "$fail" = 0 ]; then
    printf '\033[32mنسخهٔ تازه با دادهٔ واقعیِ شما سالم بالا می‌آید.\033[0m\n'
    printf 'برای استقرار: bash %s/server/update.sh\n\n' "$APP"
  else
    printf '\033[31mنسخهٔ تازه روی دادهٔ واقعی مشکل دارد — مستقرش نکن.\033[0m\n'
    printf 'لاگ: %s/log\n\n' "$TRYDIR"
  fi
  exit $fail
fi

# ==================== برگشت ====================
# نگهبانِ قالب‌ها جلوی «صفحه اصلاً بالا نمی‌آید» را می‌گیرد. چیزی که
# نمی‌گیرد رگرسیونِ رفتاری است: کدی که از همهٔ آزمون‌ها رد می‌شود و
# بعد روی دادهٔ واقعی خودش را نشان می‌دهد — معمولاً هم شبانه.
#
# تا امروز راهِ برگشت فقط یک جملهٔ راهنما بود در پیامِ خطا. حالا یک
# دستور است. و به کامیتِ قبلی برنمی‌گردد — به آخرین نسخه‌ای که
# واقعاً تا آخر بالا آمد؛ ممکن است کامیتِ قبلی خودش خراب بوده باشد.
if [ "$MODE" = "--back" ]; then
  say "برگشت"
  [ -s "$GOOD" ] || die "دفترِ نسخه‌های سالم خالی است. دستی: git -C $APP log --oneline"
  NOW=$(git -C "$APP" rev-parse --short HEAD)
  # آخرین خطی که با نسخهٔ فعلی یکی نیست
  TARGET=$(grep -vE "^$NOW( |$)" "$GOOD" | tail -1 | awk '{print $1}')
  [ -n "$TARGET" ] || die "نسخهٔ سالمِ دیگری ثبت نشده. دستی: git -C $APP log --oneline"
  echo "   از $NOW به $TARGET"
  git -C "$APP" log --oneline -1 "$TARGET" | sed 's/^/        /'
  git -C "$APP" checkout -q "$TARGET" || die "checkout نشد."
  (cd "$APP" && npm install --omit=dev --no-audit --no-fund) >/dev/null 2>&1
  if [ -z "${SKIP_SVC:-}" ]; then
    systemctl restart sltech || die "سرویس راه نیفتاد."
    for i in $(seq 1 30); do
      c=$(curl -s -o /dev/null -m 2 -w '%{http_code}' -H 'Host: sltech.ir' "http://127.0.0.1:$PORT/" 2>/dev/null)
      [ "$c" = 200 ] && break; sleep 1
    done
    [ "$c" = 200 ] || { journalctl -u sltech -n 25 --no-pager; die "برگشت هم بالا نیامد."; }
  fi
  ok "برگشت به $TARGET و سرویس بالاست"
  printf '\nشاخه حالا جداست (detached). برای ادامهٔ کار:\n'
  printf '  git -C %s checkout %s\n\n' "$APP" "$(git -C "$APP" rev-parse --abbrev-ref '@{-1}' 2>/dev/null || echo main)"
  exit 0
fi

say "۱ · کدِ تازه"
# اگر خودِ این اسکریپت را pull عوض کرده باشد، دورِ دوم با نسخهٔ تازه
# اجرا می‌شود و نقطهٔ شروع را از این‌جا تحویل می‌گیرد (پایین‌تر).
BEFORE=${UPD_BEFORE:-$(git -C "$APP" rev-parse --short HEAD 2>/dev/null)}
BRANCH=$(git -C "$APP" rev-parse --abbrev-ref HEAD 2>/dev/null)
echo "   شاخه: $BRANCH"

# قدمِ ۲ همین اسکریپت «npm install» می‌زند و npm خودش package-lock.json
# را بازنویسی می‌کند. نتیجه این بود که هر به‌روزرسانی، به‌روزرسانیِ
# بعدی را می‌بست — با پیامی که مثلِ یک دست‌کاریِ مشکوک به نظر می‌رسید.
# این فایل ساختهٔ npm است، نه کارِ کسی؛ پس اگر تنها همین دست‌خورده
# باشد، برمی‌گردانیمش و رد می‌شویم. هر فایلِ دیگری همان‌طور که بود
# جلوی به‌روزرسانی را می‌گیرد.
if [ "$(git -C "$APP" status --porcelain)" = " M package-lock.json" ]; then
  git -C "$APP" checkout -- package-lock.json \
    && ok "package-lock.json که npm عوضش کرده بود، برگشت"
fi

# هر تغییرِ دست‌نخورده‌ای روی سرور، pull را می‌شکند. بهتر است همین‌جا
# با پیامِ روشن بایستد تا نصفه‌کاره جلو برود.
# .deploy-good را خودِ همین اسکریپت می‌نویسد؛ در .gitignore هم هست،
# ولی مخزنی که هنوز آن نسخه را نگرفته آن را «دست‌خورده» می‌بیند و
# استقرار را می‌بندد — یعنی همان فایلی که برای امنیت ساخته شد، جلوی
# به‌روزرسانی را بگیرد. پس این‌جا صریح نادیده گرفته می‌شود.
DIRTY=$(git -C "$APP" status --porcelain | grep -vE '^\?\? \.deploy-good$')
if [ -n "$DIRTY" ]; then
  bad "روی سرور فایلِ دست‌خورده هست. اول ببین چه چیزی عوض شده:"
  printf '%s\n' "$DIRTY"
  die "تا تکلیفِ این‌ها روشن نشود، به‌روزرسانی انجام نمی‌شود."
fi

git -C "$APP" pull --ff-only || die "git pull نشد. خروجی‌اش را بفرست."
AFTER=$(git -C "$APP" rev-parse --short HEAD)

# bash اسکریپت را تکه‌تکه از روی دیسک می‌خواند، نه یک‌جا توی حافظه. و
# همین pull که همین الان انجام شد، می‌تواند خودِ همین فایل را عوض کرده
# باشد — یعنی ادامهٔ اجرا از جای غلطِ فایلِ تازه خوانده شود. تا امروز
# شانس آوردیم چون فایل کوچک بود؛ ولی هر قدمِ تازه‌ای که این بالا اضافه
# شود، شانس را کمتر می‌کند.
#
# پس اگر خودِ update.sh عوض شده، همین‌جا با نسخهٔ تازه از نو شروع
# می‌کنیم. pullِ دورِ دوم چیزی برای آوردن ندارد و فقط می‌گوید «از قبل
# به‌روز بود»، پس تکرارش بی‌خطر است.
if [ -z "${UPD_REEXEC:-}" ] && [ "$BEFORE" != "$AFTER" ] &&
   git -C "$APP" diff --name-only "$BEFORE" "$AFTER" 2>/dev/null | grep -q '^server/update\.sh$'; then
  ok "خودِ این اسکریپت هم تازه شد — با نسخهٔ تازه از نو"
  UPD_REEXEC=1 UPD_BEFORE="$BEFORE" exec bash "$APP/server/update.sh"
fi

if [ "$BEFORE" = "$AFTER" ]; then
  ok "از قبل به‌روز بود ($AFTER)"
else
  ok "$BEFORE → $AFTER"
  git -C "$APP" log --oneline "$BEFORE..$AFTER" | sed 's/^/        /'
fi

say "۲ · وابستگی‌ها"
if git -C "$APP" diff --name-only "$BEFORE" "$AFTER" 2>/dev/null | grep -q '^package.*\.json$'; then
  (cd "$APP" && npm install --omit=dev --no-audit --no-fund) || die "npm install نشد."
  ok "وابستگی‌ها تازه شدند"
else
  ok "دست‌نخورده‌اند، نصبِ دوباره لازم نیست"
fi

say "۳ · دیتابیس"
# migrations.sql تکرارپذیر است (همه‌جا IF NOT EXISTS)، پس هر بار
# اجرایش بی‌خطر است. تا امروز اصلاً اجرا نمی‌شد: جدولِ تازه‌ای که با
# کد می‌آمد روی سرور ساخته نمی‌شد و قابلیتش بی‌صدا کار نمی‌کرد —
# دقیقاً همین سرِ جدولِ خطاها پیش آمد. سرویس هنوز بالاست و این
# دستور چیزی را نمی‌اندازد، فقط نبوده‌ها را می‌سازد.
if (cd "$APP" && node server/migrate.js); then
  ok "مهاجرت‌ها اجرا شدند"
else
  die "مهاجرت‌ها اجرا نشدند. خروجی‌اش را بفرست."
fi

say "۴ · قالب‌ها سالم‌اند؟"
# یک خطِ خرابِ جاوااسکریپت در یکی از پاره‌های قالب، تمامِ صفحهٔ کارتابل
# را می‌کُشد: همهٔ پاره‌ها داخلِ یک <script> می‌نشینند و مرورگر از
# اولین خطای نحوی به بعد هیچ‌چیز را اجرا نمی‌کند. صفحه بالا می‌آید،
# ظاهرش سالم است، و هیچ دکمه‌ای کار نمی‌کند — یک بار دقیقاً همین شد.
# سرویسِ قبلی هنوز بالاست، پس اگر این‌جا بایستیم هیچ‌چیز قطع نشده.
if (cd "$APP" && node server/tplcheck.mjs); then
  ok "هر چهار صفحه سالم سرِهم می‌شوند"
else
  bad "قالب‌ها خراب‌اند — سرویس دست‌نخورده روی نسخهٔ قبلی ماند."
  die "برای برگشت: bash $APP/server/update.sh --back"
fi

# و پرس‌وجوها: ستونی که در شما نیست، خطای بی‌صدا می‌دهد — نه صفحهٔ سفید،
# نه لاگ. یک بار «SELECT slug, disabled FROM planners» نوشته شد و چون
# بی‌صدا خطا می‌داد، فهرستِ کارتابل‌ها خالی می‌شد و پیش‌آزمایش بدونِ
# آزمودنِ هیچ کارتابلی سبز می‌گفت.
if (cd "$APP" && node server/claim.mjs); then
  :
else
  bad "پرس‌وجویی به ستونی ارجاع می‌دهد که در شما نیست."
  die "برای برگشت: bash $APP/server/update.sh --back"
fi

say "۵ · سرویس"
if [ -n "$SKIP_SVC" ]; then ok "راه‌اندازیِ سرویس رد شد (آزمون)"; else
systemctl restart sltech || die "سرویس راه نیفتاد."
# «active» یعنی پراسس شروع شده، نه این‌که پورت را گرفته. یک بار
# همین‌جا گیر کرد: سرویس ساعت ۱۱:۲۸:۰۶ راه افتاد و ۱۱:۲۸:۱۰ پورت را
# گرفت، ولی curlِ قدمِ بعد ثانیهٔ نهم زده شد و «000» گرفت — یعنی
# «وصل نشدم»، نه «خطا داد». پس به‌جای خوابِ ثابت، منتظرِ خودِ پورت
# می‌مانیم.
UP=""
for i in $(seq 1 30); do
  if [ "$(systemctl is-active sltech)" != active ]; then
    bad "سرویس بالا نیامد:"
    journalctl -u sltech -n 25 --no-pager
    die "کدِ تازه بالا نیامد."
  fi
  if curl -s -o /dev/null --max-time 2 -H 'Host: sltech.ir' "http://127.0.0.1:$PORT/"; then
    UP="$i"; break
  fi
  sleep 1
done
if [ -n "$UP" ]; then ok "سرویس بالاست (بعد از ${UP} ثانیه)"
else
  bad "سرویس تا ۳۰ ثانیه پورت را نگرفت:"
  journalctl -u sltech -n 25 --no-pager
  die "کدِ تازه بالا نیامد."
fi
fi

say "۶ · واقعاً جواب می‌دهد؟"
if [ -n "$SKIP_SVC" ]; then CODE=200; else
CODE=$(curl -s -o /dev/null -w '%{http_code}' -H 'Host: sltech.ir' "http://127.0.0.1:$PORT/"); fi
if [ "$CODE" = 200 ]; then ok "صفحهٔ اصلی $CODE"
else bad "صفحهٔ اصلی $CODE داد"; journalctl -u sltech -n 25 --no-pager; die "بالا نیامد."; fi

# سرویسِ فروشگاه جداست و فقط اگر روی همین سرور باشد
if [ -z "$SKIP_SVC" ] && systemctl list-unit-files 2>/dev/null | grep -q '^sensa\.service'; then
  systemctl restart sensa && sleep 2
  if [ "$(systemctl is-active sensa)" = active ]; then ok "فروشگاه هم بالاست"
  else bad "فروشگاه بالا نیامد"; journalctl -u sensa -n 20 --no-pager; fi
fi

# تا این‌جا که رسیده، یعنی قالب‌ها سالم بودند، سرویس بالا آمد و
# صفحه ۲۰۰ داد. همین می‌شود نسخه‌ای که «--back» به آن برمی‌گردد.
printf '%s  %s\n' "$(git -C "$APP" rev-parse --short HEAD)" "$(date '+%Y-%m-%d %H:%M')" >> "$GOOD"
# بیست خطِ آخر بس است؛ دفتری که بی‌انتها رشد کند خودش دردسر است.
tail -20 "$GOOD" > "$GOOD.tmp" && mv "$GOOD.tmp" "$GOOD"

say "تمام. نسخهٔ روی سرور: $(git -C "$APP" log --oneline -1)"
printf '\nدر مرورگر یک بار Ctrl+Shift+R بزن تا نسخهٔ کَش‌شده کنار برود.\n\n'
```


<a id="serverveeam-dumpsh"></a>
## `server/veeam-dump.sh`

```bash
#!/usr/bin/env bash
# چه چیزی از Veeam روی سرور ذخیره شده — بی‌واسطه، از خودِ دیتابیس.
#
# وقتی جدولِ کارتابل چیزی می‌گوید که با کنسولِ Veeam نمی‌خواند، حدس زدن
# بی‌فایده است: این‌جا هر جاب و هر اجرا همان‌طور که ذخیره شده چاپ
# می‌شود، و زیرش نشان داده می‌شود که نتیجهٔ هر جاب از کدام اجرا درآمده.
set -u
DB=${DB_FILE:-/var/lib/sltech/sltech.db}
SLUG=${SLUG:-siamak}
[ -f "$DB" ] || { echo "دیتابیس پیدا نشد: $DB"; exit 1; }

APP=$(cd "$(dirname "$0")/.." && pwd)
node --input-type=module -e '
const { DatabaseSync } = await import("node:sqlite");
/* همان قاعده‌ای که صفحه می‌بیند — وگرنه این خروجی و آن جدول دو چیزِ
   متفاوت می‌گفتند و همین، نیمِ روز را می‌برد. */
const { withSessionResults } = await import(process.argv[3] + "/src/veeam.js");
const db = new DatabaseSync(process.argv[1]);
const row = db.prepare("SELECT v FROM settings WHERE k=?").get("veeam:" + process.argv[2]);
if (!row) { console.log("هیچ گزارشی ذخیره نشده (کلیدِ veeam:" + process.argv[2] + " نیست)."); process.exit(0); }
let r; try { r = JSON.parse(row.v); } catch (e) { console.log("ذخیره شده ولی خوانده نشد:", String(e)); process.exit(0); }

if (Array.isArray(r.jobs)) r.jobs = withSessionResults(r.jobs, r.sessions || []);

const age = r.at ? Math.round((Date.now() - r.at) / 60000) : null;
const gap = (r.at && r.prev) ? Math.round((r.at - r.prev) / 60000) : null;
console.log("زمانِ گزارش : " + (r.at ? new Date(r.at).toLocaleString("fa-IR") + "  (" + age + " دقیقه پیش)" : "—"));
console.log("فاصلهٔ ارسال: " + (gap ? gap + " دقیقه" : "— (هنوز فقط یک گزارش رسیده)"));
console.log("سرورِ Veeam : " + (r.host || "—"));
console.log("فرستنده     : " + (r.agent || "—"));
console.log("خطا         : " + (r.error || "—"));

const n = a => Array.isArray(a) ? a.length : 0;
console.log("\nجاب‌ها " + n(r.jobs) + "  •  مخزن‌ها " + n(r.repos) + "  •  اجراها " + n(r.sessions));

const pad = (s, w) => { s = String(s === undefined || s === null ? "" : s); 
  return s.length >= w ? s.slice(0, w) : s + " ".repeat(w - s.length); };

if (n(r.jobs)) {
  console.log("\n— جاب‌ها —");
  console.log("  " + pad("نام", 28) + pad("نتیجه", 10) + pad("وضعیت", 10) +
              pad("آخرین اجرا", 18) + pad("ماشین", 7) + pad("دامنه", 7) + "از اجرای");
  for (const j of r.jobs) {
    console.log("  " + pad(j.name, 28) + pad(j.result || "—", 10) + pad(j.state || "—", 10) +
      pad(j.last || "—", 18) + pad(n(j.vms), 7) + pad(n(j.scope), 7) + (j.via || "—"));
  }
  for (const j of r.jobs) {
    if (n(j.vms)) console.log("    ماشین‌های «" + j.name + "»: " + j.vms.join(", "));
    if (n(j.scope)) console.log("    دامنهٔ «" + j.name + "»: " + j.scope.join(", "));
    if (j.message) console.log("    پیامِ «" + j.name + "»: " + String(j.message).replace(/\s+/g, " ").slice(0, 160));
  }
} else {
  console.log("\n⚠ فهرستِ جاب‌ها خالی است — پس صفحه هم خالی نشان می‌دهد.");
}

if (n(r.sessions)) {
  console.log("\n— اجراها (به همان ترتیبی که رسیده‌اند) —");
  console.log("  " + pad("نام", 34) + pad("نتیجه", 10) + pad("وضعیت", 10) +
              pad("شروع", 18) + "پایان");
  for (const x of r.sessions) {
    console.log("  " + pad(x.name, 34) + pad(x.result || "—", 10) + pad(x.state || "—", 10) +
      pad(x.start || "—", 18) + (x.end || "—"));
  }
  /* همین‌جا معلوم می‌شود که نتیجهٔ هر جاب از کجا آمده: اگر جابی نتیجهٔ
     اجرای جابِ دیگری را پوشیده باشد، در همین دو ستون دیده می‌شود. */
  const jn = new Set((r.jobs || []).map(j => j.name));
  const orphan = [...new Set(r.sessions.map(x => x.name).filter(x => x && !jn.has(x)))];
  if (orphan.length) {
    console.log("\n  نامِ اجراهایی که عیناً با هیچ جابی یکی نیستند:");
    for (const x of orphan) console.log("    " + x);
  }
}
' "$DB" "$SLUG" "$APP"
```


<a id="serververifysh"></a>
## `server/verify.sh`

```bash
#!/usr/bin/env bash
# چک کردنِ اینکه آن‌چه مستقر شده همان است که باید باشد.
#
# از بیرون نمی‌شود این را سنجید؛ از خودِ سرور می‌شود. هر خط یک «آره یا
# نه»ِ ساده است، نه یک حدس: صفحه‌ها را از همان سرویسی می‌گیرد که به
# کاربر جواب می‌دهد و داخلشان را می‌گردد.
set -u
APP=${APP:-/opt/sltech/app}
PORT=${PORT:-8787}
HOST=${HOST:-sltech.ir}
ok=0; bad=0; dunno=0
say(){ if [ "$1" = 1 ]; then echo "  ✅ $2"; ok=$((ok+1)); else echo "  ❌ $2"; bad=$((bad+1)); fi; }
# چیزی که نتوانستیم بپرسیم، «خراب» نیست. گفتنش بهتر از یک تیکِ قلابی
# یا یک ضربدرِ بی‌جاست.
hm(){ echo "  ❔ $1"; dunno=$((dunno+1)); }

echo "— کدی که روی سرور نشسته —"
cd "$APP" || { echo "پوشهٔ $APP نیست."; exit 1; }
git log --oneline -1
BR=$(git rev-parse --abbrev-ref HEAD)
echo "  شاخه: $BR"
if git fetch -q origin "$BR" 2>/dev/null; then
  BEHIND=$(git rev-list --count "HEAD..origin/$BR" 2>/dev/null || echo "?")
  case "$BEHIND" in
    0) say 1 "آخرین نسخه است" ;;
    ?*[0-9]*|[0-9]*) say 0 "$BEHIND کامیت عقب است — update.sh را دوباره بزنید" ;;
    *) hm "نتوانستم با گیت‌هاب مقایسه کنم" ;;
  esac
else
  hm "به گیت‌هاب نرسیدم، پس عقب‌افتادگی را نمی‌دانم"
fi

echo
echo "— سرویس —"
if command -v systemctl >/dev/null 2>&1 && systemctl list-units >/dev/null 2>&1; then
  systemctl is-active --quiet sltech && say 1 "سرویس sltech بالاست" || say 0 "سرویس sltech بالا نیست"
else
  hm "systemd این‌جا نیست، پس وضعیتِ سرویس را نپرسیدم"
fi

get(){ curl -s --max-time 20 -H "Host: $HOST" "http://127.0.0.1:$PORT$1"; }
has(){ echo "$2" | grep -qF "$1"; }

echo
echo "— پوستهٔ مشترک، در هر کارتابل —"
for slug in siamak sina reza; do
  P=$(get "/$slug/")
  n=$(printf '%s' "$P" | wc -c)
  if [ "$n" -lt 20000 ]; then say 0 "$slug: صفحه نیامد ($n بایت)"; continue; fi
  m=0
  has 'radius:14px' "$P" && m=$((m+1))
  has ':root:not([data-theme="dark"])' "$P" && m=$((m+1))
  has 'radial-gradient(1200px 500px at 100% -5%' "$P" && m=$((m+1))
  has 'border-radius:11px' "$P" && m=$((m+1))
  say "$([ $m = 4 ] && echo 1 || echo 0)" "$slug: پوستهٔ مشترک آمده ($m از ۴ نشانه)"
  has 'PART:' "$P" && say 0 "$slug: یک {{PART}} باز نشده مانده" || true
  # کدام بخش‌های این کارتابل بسته‌اند. خودِ صفحه این فهرست را دارد، پس
  # لازم نیست کسی تا فردا صبح نفهمد که بخشی غیب شده.
  SHUT=$(printf '%s' "$P" | grep -o 'KARTABL_OFF = \[[^]]*\]' | grep -o '"view:[a-z]*"' | tr -d '"' | sed 's/view://' | tr '\n' ' ')
  if [ -n "$SHUT" ]; then say 0 "$slug: این بخش‌ها بسته‌اند → $SHUT  (bash server/views.sh $slug)"
  else say 1 "$slug: همهٔ بخش‌هایش باز است"; fi
done

echo
echo "— بخش‌های تازه —"
S=$(get /siamak/)
has 'حجم vbk (GB)' "$S" && say 1 "ستونِ «حجم vbk» در سرورها" || say 0 "ستونِ «حجم vbk» نیامده"
has 'حجم vib (GB)' "$S" && say 1 "ستونِ «حجم vib» در سرورها"  || say 0 "ستونِ «حجم vib» نیامده"
has 'data-view="veeam"' "$S" && say 1 "بخشِ VeeamBackup در نوار" || say 0 "بخشِ VeeamBackup نیامده (تیکش را در «ویرایش» زده‌اید؟)"
has 'id="remoteBody"' "$S" && say 1 "چک‌لیست ریموت آمادهٔ کشیدنِ ردیف" || say 0 "چک‌لیست ریموت هنوز شناسه ندارد"
has 'data-rd="companyVisits"' "$S" && say 1 "شرکت‌ها آمادهٔ کشیدنِ ردیف" || say 0 "شرکت‌ها هنوز علامت ندارد"
has 'id="veeamPop"' "$S" && say 1 "پنجرهٔ پیام و ماشین‌های هر جاب" || say 0 "پنجرهٔ پیامِ جاب‌ها نیامده"
has 'ماشین‌های بکاپ‌شده' "$S" && say 1 "و فهرستِ ماشین‌ها داخلش" || say 0 "فهرستِ ماشین‌ها در پنجره نیست"
has 'دامنهٔ جاب' "$S" && say 1 "و دامنهٔ جاب جدا از ماشین‌ها" || say 0 "«دامنهٔ جاب» نیامده"

has 'nav-toggle' "$S" && say 1 "منوی تاشوی گوشی" || say 0 "منوی گوشی نیامده"
# ترتیبِ بارگذاری: چیدمانِ صفحهٔ باریک باید بعد از پوستهٔ مشترک بیاید،
# وگرنه «flex:0 0 216px» قدِ نوار را روی گوشی قفل می‌کند.
TI=$(printf '%s' "$S" | grep -ob 'flex:0 0 216px' | head -1 | cut -d: -f1)
MI=$(printf '%s' "$S" | grep -ob 'max-width:860px' | head -1 | cut -d: -f1)
if [ -n "$TI" ] && [ -n "$MI" ]; then
  [ "$MI" -gt "$TI" ] && say 1 "و بعد از پوستهٔ مشترک بار می‌شود" \
                      || say 0 "چیدمانِ گوشی زودتر از پوسته آمده — پس بی‌اثر است"
else
  hm "ترتیبِ شیوه‌نامه‌ها را پیدا نکردم"
fi

A=$(get /login)
for f in /viewshare.js /shared.js; do
  J=$(get "$f")
  echo "$J" | grep -q 'navAnchor' && say 1 "$f: جای تازهٔ بخش‌ها در نوار" || say 0 "$f: هنوز نسخهٔ قدیمی است"
done
J=$(get /chat.js)
echo "$J" | grep -q 'initChat' && say 1 "فایلِ گفت‌وگو سرو می‌شود" || say 0 "/chat.js نیامد"
echo "$J" | grep -q 'triangle' && say 1 "و صدایش با صدای خبرِ کارها فرق دارد" \
                              || say 0 "صدای گفت‌وگو همان صدای قبلی است"
echo "$J" | grep -q 'ch-fab-wrap' && say 1 "و دکمهٔ شناورِ گفت‌وگو دارد" \
                                  || say 0 "دکمهٔ شناور نیامده"
has 'گفت‌وگوها' "$A" && say 1 "ساختِ گفت‌وگو در پنل" || say 0 "بخشِ گفت‌وگو در پنل نیامده"

J=$(get /shared.js)
echo "$J" | grep -q 'sh-shut>td{background' && say 1 "ردیفِ کارِ تمام‌شده کلاً رنگ عوض می‌کند" \
                                            || say 0 "ردیفِ تمام‌شده هنوز فقط خط‌خورده است"

echo
echo "— پنل —"
has 'اشتراکِ بخشِ یک کارتابل با یک گروه' "$A" && say 1 "فرمِ اشتراکِ بخش در پنل" || say 0 "فرمِ اشتراکِ بخش نیامده"
has 'کلید Veeam' "$A" && say 1 "دکمهٔ کلید Veeam در پنل" || say 0 "دکمهٔ کلید Veeam نیامده"

echo
X=""
[ $dunno -gt 0 ] && X="  ($dunno مورد را نشد پرسید)"
if [ $bad = 0 ]; then echo "همه درست — $ok تا.$X"; else echo "$bad مورد درست نیست (از $((ok+bad))).$X"; fi
exit $([ $bad = 0 ] && echo 0 || echo 1)
```


<a id="serverviewssh"></a>
## `server/views.sh`

```bash
#!/usr/bin/env bash
# کدام بخش‌های هر کارتابل باز است — و اگر بسته شده، برگرداندنش.
#
# «بسته» یعنی فقط پنهان: دادهٔ همان بخش دست‌نخورده در دیتابیس می‌ماند و
# با باز کردنِ دوباره، همان‌طور که بود برمی‌گردد. این اسکریپت هم همین
# را نشان می‌دهد — هم فهرستِ بخش‌ها، هم اینکه چند ردیف داده پشتِ هر
# کدام هست — تا لازم نباشد کسی حدس بزند.
#
#   bash server/views.sh                 همهٔ کارتابل‌ها
#   bash server/views.sh siamak          یکی
#   bash server/views.sh siamak --open   و همهٔ بخش‌هایش را باز کن
set -u
DB=${DB_FILE:-/var/lib/sltech/sltech.db}
WHO=${1:-}
ACT=${2:-}
[ -f "$DB" ] || { echo "دیتابیس پیدا نشد: $DB"; exit 1; }

node -e '
const { DatabaseSync } = require("node:sqlite");
const db = new DatabaseSync(process.argv[1]);
const who = process.argv[2] || "";
const open = process.argv[3] === "--open";

/* همان فهرستی که سرور می‌شناسد. اگر روزی بخشی اضافه شد، این‌جا هم
   باید اضافه شود — ولی چون فقط برای نمایش و بازکردن است، نبودنِ یکی
   چیزی را خراب نمی‌کند. */
const VIEWS = {
  it: [["servers","سرورها و بکاپ"],["companies","شرکت‌ها"],["mvpn","سرویس MVPN"],
       ["datetools","تبدیل"],["report","گزارش‌ساز"],["veeam","VeeamBackup"]],
  fin: [["invoices","سررسید اسناد دریافتنی"],["payables","بدهی‌ها و پرداخت‌ها"],
        ["payablenotes","اسناد پرداختنی"],["receivablenotes","اسناد دریافتنی"],
        ["expenses","منابع و مصارف"],["bank","حساب‌های بانکی"],
        ["budget","بودجه‌بندی ماهانه"],["parties","طرف‌حساب‌ها"],
        ["datetools","تبدیل"],["report","گزارش‌ساز"]]
};
VIEWS.gen = VIEWS.it;

/* چند ردیف داده پشتِ هر بخش هست. فقط برای اینکه سیاه روی سفید معلوم
   باشد بستنِ یک بخش، داده‌اش را نبرده. */
const COUNT = {
  mvpn:      d => (d.lines || []).length,
  servers:   d => (d.vm || []).length,
  companies: d => Object.values(d.companies || {}).reduce((n,v)=> n + (v||[]).length, 0)
};

const rows = db.prepare("SELECT slug,name,kind,cfg FROM planners ORDER BY slug").all();
let any = false;
for (const r of rows) {
  if (who && r.slug !== who) continue;
  any = true;
  let cfg = {}; try { cfg = JSON.parse(r.cfg || "{}"); } catch (e) {}
  const kind = r.kind === "it" ? "it" : r.kind === "fin" ? "fin" : "gen";
  const all = VIEWS[kind] || [];
  const explicit = Array.isArray(cfg.views);
  const on = new Set(explicit ? cfg.views : all.map(v => v[0]));
  /* دو قفلِ جدا، و هر کدام به‌تنهایی بخش را پنهان می‌کند:
       ۱) نبودن در فهرستِ «views»
       ۲) بودن در فهرستِ «off» به شکلِ «view:<نام>»
     دفعهٔ پیش فقط اولی را باز می‌کردم و بخش همچنان پیدا نمی‌شد. */
  const off = new Set((Array.isArray(cfg.off) ? cfg.off : [])
    .filter(f => String(f).startsWith("view:")).map(f => String(f).slice(5)));

  /* دادهٔ خودِ کارتابل در جدولِ kartabl نشسته، با کلیدِ «<slug>:db» —
     مگر کارتابلِ سیامک که از روزِ اول «db» خالی بوده و همان مانده. */
  let data = {};
  for (const key of [r.slug + ":db", "db"]) {
    try {
      const d = db.prepare("SELECT v FROM kartabl WHERE k=?").get(key);
      if (d && d.v) { data = JSON.parse(d.v) || {}; break; }
    } catch (e) { /* خوانده نشد؛ بعدی */ }
  }

  console.log("\n" + r.slug + "  (" + (r.name || "—") + ", " + kind + ")");
  console.log("  فهرستِ بخش‌ها: " + (explicit
    ? "صریح — هرچه این‌جا نباشد بسته است"
    : "تعیین نشده — یعنی همه باز است"));
  for (const [id, label] of all) {
    const n = COUNT[id] ? COUNT[id](data) : null;
    const open_ = on.has(id) && !off.has(id);
    const why = open_ ? ""
      : (!on.has(id) && off.has(id)) ? "  ← هم از فهرست افتاده، هم بسته شده"
      : !on.has(id) ? "  ← در فهرستِ بخش‌ها نیست"
      : "  ← در فهرستِ «بسته‌ها»ست";
    console.log("   " + (open_ ? "✅" : "⛔") + " " + label.padEnd(22) +
      (n === null ? "" : "  (" + n + " ردیف داده" + (open_ ? "" : " — سرِ جایش") + ")") + why);
  }
  const shut = all.filter(v => !on.has(v[0]) || off.has(v[0]));
  if (shut.length && !open)
    console.log("  برای باز کردنشان:  bash server/views.sh " + r.slug + " --open");

  if (open && who === r.slug) {
    cfg.views = all.map(v => v[0]);
    /* و قفلِ دوم. فقط «view:*»ها برداشته می‌شوند — بقیهٔ بسته‌ها
       (پشتیبان، هوش مصنوعی، …) تصمیمِ شماست و دست نمی‌خورد. */
    cfg.off = (Array.isArray(cfg.off) ? cfg.off : [])
      .filter(f => !String(f).startsWith("view:"));
    db.prepare("UPDATE planners SET cfg=? WHERE slug=?").run(JSON.stringify(cfg), r.slug);
    console.log("  ← هر دو قفل باز شد (هم فهرستِ بخش‌ها، هم «بسته‌ها»).");
    console.log("    صفحه را با Ctrl+Shift+R تازه کنید.");
  }
}
if (!any) console.log("کارتابلی با این نام نیست: " + who);
' "$DB" "$WHO" "$ACT"
```


<a id="migrationssql"></a>
## `migrations.sql`

```sql
-- مهاجرت‌های امن.
-- این فایل هر بار موقع استقرار اجرا می‌شود، پس فقط چیزهایی اینجا می‌آید
-- که اجرای دوباره‌شان بی‌خطر باشد. هیچ‌وقت DROP یا DELETE اینجا ننویسید —
-- برای ساخت اولیهٔ دیتابیس، schema.sql هست.

-- ورود با ربات تلگرام/بله
CREATE TABLE IF NOT EXISTS bot_logins(
  nonce TEXT PRIMARY KEY,
  created INTEGER,
  platform TEXT,
  chat_id TEXT,
  phone TEXT,
  name TEXT,
  status TEXT DEFAULT 'pending');

CREATE INDEX IF NOT EXISTS idx_bot_logins_created ON bot_logins(created);

-- مشتری در مرحلهٔ سفارش می‌تواند بخواهد فاکتور چاپی داخل بسته باشد
CREATE TABLE IF NOT EXISTS order_extras(
  order_id TEXT PRIMARY KEY,
  wants_invoice INTEGER DEFAULT 0);

-- عکس محصولات جدا از جدول محصولات نگهداری می‌شود، تا در هر بار باز شدن
-- صفحه همراه فهرست محصولات فرستاده نشود.
CREATE TABLE IF NOT EXISTS product_images(
  product_id TEXT PRIMARY KEY,
  data TEXT,
  updated INTEGER);

-- گفتگوی پشتیبانی: پیام مشتری در ربات به مدیر می‌رسد و جواب مدیر
-- به همان مشتری برمی‌گردد.
CREATE TABLE IF NOT EXISTS support_msgs(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  created INTEGER,
  platform TEXT,
  chat_id TEXT,
  name TEXT,
  phone TEXT,
  dir TEXT,                       -- in: از مشتری، out: جواب پشتیبان
  text TEXT);

CREATE INDEX IF NOT EXISTS idx_support_created ON support_msgs(created);

-- وقتی پیام مشتری برای مدیر فرستاده می‌شود، شمارهٔ همان پیام اینجا
-- می‌ماند تا اگر مدیر رویش «ریپلای» کرد، بدانیم جواب برای کیست.
CREATE TABLE IF NOT EXISTS support_relay(
  platform TEXT,
  admin_chat TEXT,
  message_id TEXT,
  cust_platform TEXT,
  cust_chat TEXT,
  created INTEGER,
  PRIMARY KEY(platform, admin_chat, message_id));

-- شمارندهٔ محدودیت درخواست. هر ردیف یک پنجرهٔ زمانی برای یک کلید است.
CREATE TABLE IF NOT EXISTS rate_limits(
  k TEXT PRIMARY KEY,
  n INTEGER DEFAULT 0,
  reset INTEGER);
CREATE INDEX IF NOT EXISTS idx_rate_reset ON rate_limits(reset);

-- کد تخفیف. مقدار و شرط‌ها اینجا می‌مانند و همیشه سمت سرور حساب می‌شوند،
-- تا از مرورگر قابل دستکاری نباشد.
CREATE TABLE IF NOT EXISTS coupons(
  code TEXT PRIMARY KEY,            -- همیشه با حروف بزرگ ذخیره می‌شود
  kind TEXT DEFAULT 'percent',      -- percent یا amount
  value INTEGER DEFAULT 0,          -- درصد، یا مبلغ به تومان
  min_total INTEGER DEFAULT 0,      -- حداقل خرید لازم
  max_uses INTEGER DEFAULT 0,       -- ۰ یعنی بی‌نهایت
  used INTEGER DEFAULT 0,
  expires INTEGER DEFAULT 0,        -- ۰ یعنی بدون تاریخ انقضا
  active INTEGER DEFAULT 1,
  created INTEGER);

-- آمار بازدید. فقط شمارش روزانه نگه داشته می‌شود — نه آی‌پی، نه شناسهٔ
-- کاربر، نه هیچ چیزی که بشود با آن کسی را دنبال کرد. هیچ سرویس بیرونی
-- هم در کار نیست، چون فرستادن رفتار بازدیدکنندهٔ این فروشگاه به شرکت
-- دیگری با قول محرمانگی جور درنمی‌آید.
CREATE TABLE IF NOT EXISTS visits(
  day TEXT,                         -- YYYY-MM-DD
  kind TEXT,                        -- home | product | article | page | other
  key TEXT,                         -- شناسهٔ محصول یا نشانی صفحه
  n INTEGER DEFAULT 0,
  PRIMARY KEY(day, kind, key));
CREATE INDEX IF NOT EXISTS idx_visits_day ON visits(day);

-- تخفیفِ هر سفارش در جدول خودش می‌ماند. ALTER TABLE اینجا نمی‌آید چون این
-- فایل هر بار موقع استقرار اجرا می‌شود و بار دوم خطا می‌داد و کل استقرار
-- را می‌خواباند.
CREATE TABLE IF NOT EXISTS order_discounts(
  order_id TEXT PRIMARY KEY,
  code TEXT,
  amount INTEGER DEFAULT 0);

-- ۴ پرسش بی‌نام روی صفحهٔ محصول. هیچ نام و شماره‌ای ذخیره نمی‌شود؛ فقط
-- خودِ متن. تا وقتی مدیر تأیید نکند، نمایش داده نمی‌شود.
CREATE TABLE IF NOT EXISTS questions(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  product_id TEXT,
  q TEXT,
  a TEXT,
  created INTEGER,
  answered INTEGER DEFAULT 0,
  published INTEGER DEFAULT 0);
CREATE INDEX IF NOT EXISTS idx_q_product ON questions(product_id, published);

-- ۵ «خبرم کن» وقتی کالا موجود شد. به گفتگوی ربات وصل است، نه به شماره.
CREATE TABLE IF NOT EXISTS restock_watch(
  product_id TEXT,
  platform TEXT,
  chat_id TEXT,
  created INTEGER,
  PRIMARY KEY(product_id, platform, chat_id));

-- ۲ یادآور خرید دوباره — تا برای یک سفارش دوبار فرستاده نشود.
CREATE TABLE IF NOT EXISTS reorder_sent(
  order_id TEXT PRIMARY KEY,
  sent INTEGER);

-- ۷ محصول‌های مرتبط با هر مقاله (چند شناسه با ویرگول)
CREATE TABLE IF NOT EXISTS article_products(
  slug TEXT PRIMARY KEY,
  ids TEXT);

/* آستانهٔ ارسال رایگان روی ۶۰۰ هزار تومان. ارسال ۲۵۰ تا ۴۰۰ هزار است و
   میانگین قیمت کالا حدود ۱۵۰ هزار، یعنی خریدِ تک‌قلمی برای مشتری صرف
   نمی‌کرد. فقط یک‌بار اجرا می‌شود؛ بعد از آن هر عددی که در پنل بگذارید
   دست‌نخورده می‌ماند، حتی اگر صفر باشد. */
UPDATE settings SET v='600000'
  WHERE k='freeOver'
    AND NOT EXISTS (SELECT 1 FROM settings WHERE k='freeOverSet');
INSERT OR IGNORE INTO settings(k,v) VALUES('freeOverSet','1');

/* ۱۲ نظر و امتیاز بی‌نام روی محصول.
   در این دسته کسی با اسم خودش نظر نمی‌دهد، پس نه نامی گرفته می‌شود نه
   شماره‌ای — فقط ستاره و متن. اگر نظردهنده با حساب خودش وارد شده باشد و
   همان کالا را واقعاً خریده باشد، نشانِ «خریدار» می‌گیرد؛ شماره‌اش
   ذخیره نمی‌شود، فقط همین یک بیت. */
CREATE TABLE IF NOT EXISTS reviews(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  product_id TEXT,
  rating INTEGER,
  body TEXT,
  buyer INTEGER DEFAULT 0,
  created INTEGER,
  published INTEGER DEFAULT 0);
CREATE INDEX IF NOT EXISTS idx_rv_product ON reviews(product_id, published);

/* ۱۳ سبد رهاشده.
   فقط برای کسی که خودش با ربات وارد شده، یعنی از قبل پذیرفته که در ربات
   با او حرف بزنیم. پیام یادآوری هیچ‌وقت نام کالا را نمی‌گوید — همان قولی
   که روی جعبه و فاکتور و پیامک داده‌ایم، اینجا هم باید سرِ جایش باشد،
   چون ممکن است کسی گوشی را دست بگیرد. سبد بعد از یادآوری یا بعد از ۷ روز
   پاک می‌شود. */
CREATE TABLE IF NOT EXISTS carts(
  phone TEXT PRIMARY KEY,
  items TEXT,
  updated INTEGER,
  nudged INTEGER DEFAULT 0);

/* ۱۴ پنج مقالهٔ تازه برای مجله.
   با id ثابت اضافه می‌شوند، پس اجرای دوبارهٔ این فایل چیزی را تکراری
   نمی‌کند و اگر بعداً در پنل ویرایششان کنید، استقرار بعدی رویشان
   نمی‌نویسد. */
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-thin-condoms','thin-condoms','نازک، فوق‌نازک، ۰٫۰۲ — واقعاً چه فرقی می‌کنن؟','عددها چی می‌گن، نازک‌تر یعنی ضعیف‌تر یا نه، و برای کی می‌ارزه.','روی جعبه‌ها عددهایی می‌بینی مثل ۰٫۰۶ یا ۰٫۰۳ یا حتی ۰٫۰۲. این‌ها ضخامت دیوارهٔ کاندومه، به میلی‌متر. هرچی کمتر، حس طبیعی‌تر.

## عددها یعنی چی
- **۰٫۰۶ میلی‌متر** — ضخامت معمول. بیشتر کاندوم‌های بازار همینن.
- **۰٫۰۴ تا ۰٫۰۵** — نازک. تفاوتش محسوسه ولی نه چشمگیر.
- **۰٫۰۳** — فوق‌نازک. اینجا دیگه فرق رو واقعاً حس می‌کنی.
- **۰٫۰۲** — نازک‌ترین چیزی که ساخته می‌شه. گرون‌تره و همه‌جا پیدا نمی‌شه.

## نازک‌تر یعنی ضعیف‌تر؟
این سؤالیه که تقریباً همه می‌پرسن و جوابش **نه** است.

هر کاندومی که اجازهٔ فروش داره، باید از آزمون‌های استاندارد رد بشه — از جمله آزمون فشار هوا و آزمون نشت. یه کاندوم فوق‌نازک هم دقیقاً همون آزمون‌ها رو می‌ده که یه کاندوم معمولی. نازک بودن از جنس بهتر و تولید دقیق‌تر میاد، نه از کم گذاشتن.

چیزی که واقعاً باعث پارگی می‌شه، ضخامت نیست: سایز غلط، نبود ژل کافی، روغن، و باز کردن بسته با دندونه.

## برای کی می‌ارزه
اگه شکایتت اینه که «اصلاً حسی ندارم» یا «انگار یه دیوار وسطه»، فوق‌نازک دقیقاً برای توئه. فرقش رو از همون بار اول می‌فهمی.

ولی اگه دنبال تأخیر بیشتری، نازک‌تر ماجرا رو سریع‌تر می‌کنه نه کندتر. اون‌وقت تأخیری بهتر جواب می‌ده.

## یه نکتهٔ عملی
با کاندوم نازک، ژل پایه آبی رو جدی بگیر. اصطکاک خشک بزرگ‌ترین دشمن هر کاندومیه و روی نازک‌ها بیشتر خودش رو نشون می‌ده. یه لایهٔ کم بیرونِ کاندوم کافیه.','',1787704000000,1);
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-authenticity','authenticity','از کجا بفهمی کاندومی که خریدی اصله؟','کد رهگیری، تاریخ، بسته‌بندی — و نشانه‌هایی که باید شک‌برانگیز باشن.','این یکی از اون چیزاییه که تقلبیش واقعاً خطرناکه. یه کاندوم تقلبی ممکنه از موادی باشه که آزمون نداده، یا انبارش اونقدر بد بوده که لاتکسش پوسیده. ظاهرش هم هیچ فرقی نمی‌کنه.

## اولین کاری که باید بکنی
روی جعبهٔ هر کالای وارداتی بهداشتی، **کد رهگیری** هست. این کد رو توی سامانهٔ اصالت کالا وارد کن. اگه جواب داد و مشخصات با چیزی که خریدی جور بود، خیالت راحت. اگه کد نداشت یا جواب نداد، همون‌جا تمومه.

## نشانه‌هایی که باید شک کنی
- قیمتی که خیلی از بقیه پایین‌تره. هیچ‌کس زیر قیمت تمام‌شده نمی‌فروشه.
- جعبه‌ای که چاپش تار یا کج‌وکوله‌ست، یا رنگش با عکس‌های رسمی فرق داره.
- نبودِ برچسب فارسی واردکننده.
- نبودِ تاریخ تولید و انقضا، یا تاریخی که با مُهر دستی زده شده.
- بسته‌ای که باد نداره. هر کاندوم توی یه بستهٔ کوچیک با کمی هوا بسته‌بندی می‌شه؛ اگه بسته شل و بی‌باده، یعنی سوراخ شده.

## تاریخ انقضا رو جدی بگیر
کاندوم لاتکس معمولاً چهار تا پنج سال از تاریخ تولید اعتبار داره. لاتکس با گذشت زمان خشک و شکننده می‌شه — کاندوم منقضی ممکنه سالم به نظر برسه ولی موقع کشیده شدن پاره بشه.

## کِی خودت باید یه چیزی رو دور بریزی
اگه بسته پاره یا سوراخ شده، اگه کاندوم چسبناک یا سفت شده، اگه رنگش تغییر کرده، یا اگه بوی عجیبی می‌ده — دور بندازش. چند هزار تومن ارزش ریسکش رو نداره.','',1787963200000,1);
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-dotted-ribbed','dotted-ribbed','خاردار و شیاردار برای کیه؟','فرقشون چیه، برای چه کسی خوبه و برای چه کسی نه.','این دو تا شبیه هم به نظر می‌رسن ولی کارشون فرق داره.

## شیاردار
دور تا دور کاندوم خط‌های برجستهٔ حلقه‌ای داره. این شیارها موقع حرکت، تماس رو متغیر می‌کنن. اثرش ملایمه و بیشتر آدما ازش خوششون میاد.

## خاردار
برجستگی‌های نقطه‌ای داره، مثل دونه‌های ریز. اثرش قوی‌تر و مشخص‌تره. بعضی‌ها عاشقشن و بعضی‌ها اصلاً دوستش ندارن — این کاملاً سلیقه‌ایه و هیچ‌کدوم غلط نیست.

## اگه اولین باره
از **شیاردار** یا خاردارِ با دونه‌های ریز شروع کن. مدل‌هایی که برجستگی درشت دارن برای بار اول ممکنه به‌جای لذت، آزاردهنده باشن.

و یه چیز مهم: با این مدل‌ها ژل رو فراموش نکن. بافت برجسته یعنی اصطکاک بیشتر، و اصطکاک بیشتر بدون ژل یعنی هم ناراحتی هم احتمال پارگی بالاتر. ژل پایه آبی، یه لایهٔ کم، بیرونِ کاندوم.

## اگه اذیت کرد
یعنی این مدل برای شما جواب نمی‌ده. ساده‌ست. برگرد سراغ مدل صاف یا نازک — هیچ اجباری نیست که چیزی که بقیه دوست دارن، تو هم دوست داشته باشی.

## یه پیشنهاد
اگه نمی‌دونی کدوم، بستهٔ کوچیک بگیر و امتحان کن. تجربهٔ خودت خیلی معتبرتر از هر توضیحیه که اینجا نوشتیم.','',1788222400000,1);
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-usage-mistakes','usage-mistakes','۶ کاری که کاندوم رو بی‌اثر می‌کنه','بیشتر شکست‌ها از خود کاندوم نیست، از این شش تاست.','وقتی می‌گن «کاندوم پاره شد»، تقریباً همیشه یکی از این شش تا پشتشه. هیچ‌کدوم هم سخت نیست.

## ۱ — باز کردن بسته با دندون یا ناخن
یه بریدگی ریز که اصلاً نمی‌بینیش کافیه. بسته کنارهٔ دندانه‌دار داره؛ با دست پاره‌اش کن و انگشتت رو هم از لبه دور نگه دار.

## ۲ — هوا نگرفتنِ نوک کاندوم
نوک کاندوم یه فضای کوچیک داره برای مایع. اگه قبل از گذاشتن، نوکش رو با دو انگشت فشار ندی تا هواش خالی بشه، اون هوا گیر می‌افته و موقع انزال فشار میاره — و همون‌جا پاره می‌شه. این شایع‌ترین دلیله.

## ۳ — دیر گذاشتنش
کاندوم باید **قبل از هر تماسی** گذاشته بشه، نه وسط کار. مایع پیش از انزال هم می‌تونه هم بارداری بیاره هم بیماری منتقل کنه.

## ۴ — دو تا با هم
خیلی‌ها فکر می‌کنن دو تا یعنی دو برابر امن. دقیقاً برعکسه: دو لایه لاتکس روی هم می‌سابن و هر دوشون پاره می‌شن. همیشه فقط یکی.

## ۵ — روغن، وازلین، کرم بدن
هر چیزی که پایهٔ روغنی داره، لاتکس رو در عرض چند دقیقه سست می‌کنه. روغن بچه، وازلین، کرم دست، روغن ماساژ — هیچ‌کدوم. فقط ژل **پایه آبی** (یا سیلیکونی، البته نه با اسباب‌بازی سیلیکونی).

## ۶ — دوباره استفاده کردن
هیچ‌وقت. حتی اگه به نظر سالم باشه، حتی اگه شسته باشیش. هر کاندوم یک بار.

## یه چیز که جزو شش‌تا نیست ولی مهمه
بعد از انزال، لبهٔ کاندوم رو نگه دار و همون موقع بیرون بیار. اگه صبر کنی تا نعوظ بخوابه، کاندوم شل می‌شه و محتویاتش می‌ریزه.','',1788481600000,1);
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-first-time','first-time','اولین باره می‌خوای بخری؟ این‌ها رو بدون','از کجا شروع کنی، چی بگیری، و اینکه نگرانی‌هات چقدر بی‌مورده.','بذار با واضح‌ترین چیز شروع کنیم: خریدن این‌ها هیچ فرقی با خریدن خمیردندون نداره. یه کالای بهداشتیه. اگه کمی معذبی، طبیعیه — ولی دلیلی نداره.

## چی بگیری
اگه اولین باره، ساده‌ترین انتخاب رو بکن:

- **سایز استاندارد** (عرض ۵۲ تا ۵۴ میلی‌متر). برای بیشتر آدما جواب می‌ده. اگه بعداً دیدی تنگه یا شل، عوضش کن.
- **بستهٔ کوچیک**، مثلاً سه یا ده عددی. تا وقتی نفهمیدی کدوم مدل با تو جوره، بستهٔ بزرگ نگیر.
- **یه ژل پایه آبی**. این یکی رو تقریباً هیچ‌کس بار اول نمی‌گیره و تقریباً همه بعداً می‌فهمن که باید می‌گرفتن.

مدل تأخیری و خاردار و فوق‌نازک باشه برای بعد. اول یه چیز معمولی رو تجربه کن تا مبنایی داشته باشی برای مقایسه.

## قبل از استفاده
بسته رو با دست باز کن نه با دندون. نوک کاندوم رو با دو انگشت فشار بده تا هواش بره، بعد بذارش. همین دو تا کار، بیشتر مشکلات رو حل می‌کنه.

## کجا نگهش داری
جای خشک و خنک. **نه** توی جیب شلوار، **نه** توی کیف پول، **نه** توی داشبورد ماشین. گرما و فشار و اصطکاک، لاتکس رو خراب می‌کنن.

## چطور می‌رسه دستت
توی یه کارتن ساده و بی‌نشون. روی جعبه هیچ اسمی از اینجا و هیچ اشاره‌ای به محتویاتش نیست. روی فاکتور و پیامک هم همین‌طور. کسی که بسته رو تحویل می‌ده هم نمی‌دونه داخلش چیه.

## اگه سؤالی داری
زیر هر محصول می‌تونی بی‌نام سؤال بپرسی — نه اسمت رو می‌پرسیم نه شماره‌ات. جوابش همون‌جا میاد.','',1788740800000,1);

/* ۱۵ یادآور سفارشی که ثبت شده ولی پولش نیامده. فقط یک‌بار برای هر سفارش. */
CREATE TABLE IF NOT EXISTS pay_nudged(
  order_id TEXT PRIMARY KEY,
  sent INTEGER);

/* ۱۶ ساعت پشتیبانی از ۲۱ به ۱۸ رسید. فقط همان یک عبارت عوض می‌شود، پس
   اگر خودتان صفحه را ویرایش کرده باشید بقیه‌اش دست‌نخورده می‌ماند، و
   اجرای دوباره هم کاری نمی‌کند. */
UPDATE pages SET body = REPLACE(body, 'ساعت ۹ تا ۲۱', 'ساعت ۹ تا ۱۸')
  WHERE body LIKE '%ساعت ۹ تا ۲۱%';

/* ۱۷ نسخهٔ قدیمیِ «راه‌های ارتباط» یک شمارهٔ تلفن نمونه و یک یادداشت
   دربارهٔ ای‌نماد داشت. روی سایت اصلی این صفحه قبلاً عوض شده، پس اینجا
   کاری نمی‌کند؛ برای نصب‌های قدیمی‌تر است. فقط همان دو تکه برداشته
   می‌شود و بقیهٔ صفحه دست‌نخورده می‌ماند. */
UPDATE pages SET body = REPLACE(body, 'تلفن: ۰۲۱–۹۱۰۰۰۰۰۰
', '') WHERE body LIKE '%۰۲۱–۹۱۰۰۰۰۰۰%';
UPDATE pages SET body = REPLACE(body,
  '> این اطلاعات را قبل از راه‌اندازی نهایی با اطلاعات واقعی کسب‌وکار خود جایگزین کنید. برای دریافت نماد اعتماد الکترونیکی، درج نشانی و تلفن ثابت واقعی الزامی است.',
  '') WHERE body LIKE '%نماد اعتماد الکترونیکی%';

/* ۱۸ صفحهٔ «راه‌های ارتباط» روی سرور علامتِ ## عنوان‌ها را از دست داده
   بود و به‌جای تیتر، خطِ ساده دیده می‌شد. همان سه عنوان را برمی‌گردانیم.
   چون متنِ بعدِ هر عنوان یکتاست، اشتباه جای دیگری را نمی‌گیرد و اجرای
   دوباره هم بی‌اثر است (بعد از اصلاح دیگر با فاصلهٔ تنها جور درنمی‌آید). */
UPDATE pages SET body = REPLACE(body,
  ' پشتیبانی' || char(10) || 'سؤالتان',
  '## پشتیبانی' || char(10) || 'سؤالتان')
  WHERE slug='contact';
UPDATE pages SET body = REPLACE(body,
  ' پیگیری سفارش' || char(10) || 'شمارهٔ',
  '## پیگیری سفارش' || char(10) || 'شمارهٔ')
  WHERE slug='contact';
UPDATE pages SET body = REPLACE(body,
  ' ایمیل' || char(10) || 'sensacareinfo',
  '## ایمیل' || char(10) || 'sensacareinfo')
  WHERE slug='contact';

/* ۱۹ نظرهایی که از دعوتنامهٔ پس از تحویل آمده‌اند. فقط برای اینکه یک
   سفارش دوبار برای یک کالا نظر نفرستد؛ متن نظر اینجا نیست. */
CREATE TABLE IF NOT EXISTS review_done(
  order_id   TEXT,
  product_id TEXT,
  created    INTEGER,
  PRIMARY KEY(order_id, product_id));

/* ۲۰ قفلِ کارهای شبانه، تا اگر رویداد زمان‌بندی دوبار برسد پشتیبان و
   یادآورها هم دوبار نروند. هر ردیف یعنی «این کار در این روز انجام شد». */
CREATE TABLE IF NOT EXISTS job_runs(
  k  TEXT PRIMARY KEY,
  at INTEGER);

/* ۲۱ کارتابل مدیر IT. داده‌اش تا حالا فقط در حافظهٔ مرورگر بود و با عوض
   کردن دستگاه از دست می‌رفت؛ حالا اینجا می‌نشیند تا همه‌جا یکی باشد و
   پشتیبان شبانه هم چیزی برای فرستادن داشته باشد.

   دو ردیف بیشتر ندارد: 'state' (وظایف، برنامهٔ روزانه، ماه‌ها، بخش شخصیِ
   رمزشده) و 'db' (سرورها، شرکت‌ها، MVPN، لاگ بکاپ، فهرست ریموت). هر کدام
   یک JSON است، نه ستون‌بندی‌شده — ساختار کارتابل مدام عوض می‌شود و این‌طور
   هر تغییر یک مهاجرت تازه نمی‌خواهد. rev شمارهٔ نسخه است تا اگر دو دستگاه
   هم‌زمان ذخیره کنند، دومی بی‌صدا روی اولی ننویسد. */
CREATE TABLE IF NOT EXISTS kartabl(
  k       TEXT PRIMARY KEY,
  v       TEXT,
  rev     INTEGER DEFAULT 0,
  updated INTEGER);

/* رمز ورود کارتابل. PBKDF2 با ۳۱۰٬۰۰۰ دور — خودِ رمز اینجا نیست و از روی
   این رشته هم درنمی‌آید. DO NOTHING یعنی اگر بعداً از داخل پنل عوضش کرد،
   استقرار بعدی رمزش را به حالت اول برنمی‌گرداند. */
INSERT INTO settings(k,v) VALUES
  ('kartablPassHash', '"pbkdf2$100000$4+bBvtXypoT7wrOX0S9iTA==$58+9ZNsDOrtkKgH3hWv/RtlNDYP4LRfx+n9a/6D+IYE="')
  ON CONFLICT(k) DO NOTHING;
INSERT INTO settings(k,v) VALUES ('kartablPassGen', '1') ON CONFLICT(k) DO NOTHING;

/* ۲۲ رمز کارتابل با ۳۱۰٬۰۰۰ دور ذخیره شده بود و کلادفلر بیشتر از ۱۰۰٬۰۰۰
   را رد می‌کند، پس ورود روی سایت زنده اصلاً انجام نمی‌شد. همان رمز با
   عدد مجاز دوباره حساب شد. فقط ردیفی عوض می‌شود که هنوز همان مقدار
   خراب را دارد — اگر رمز از داخل پنل عوض شده باشد، دست نمی‌خورد. */
UPDATE settings SET v='"pbkdf2$100000$4+bBvtXypoT7wrOX0S9iTA==$58+9ZNsDOrtkKgH3hWv/RtlNDYP4LRfx+n9a/6D+IYE="'
  WHERE k='kartablPassHash' AND v='"pbkdf2$310000$4+bBvtXypoT7wrOX0S9iTA==$OSqLKk/gfOS9h5Rcs3AZiBaTRCUFLvfur+1vc6AKSjg="';

/* ۲۳ کارتابل مدیر مالی روی /sina. رمز و نشستش از کارتابل IT جداست —
   ورود به یکی به آن یکی دسترسی نمی‌دهد. دادهٔ هر دو در همان جدول
   kartabl می‌نشیند، با کلیدهای «sina:state» و «sina:db». */
INSERT INTO settings(k,v) VALUES
  ('sinaPassHash', '"pbkdf2$100000$YRhjRzwkPz0O0wmtdRSAqQ==$cXItsnHMEObIVc80W4jLyJi1LZpYTq/GXhBtSJz2wL8="')
  ON CONFLICT(k) DO NOTHING;
INSERT INTO settings(k,v) VALUES ('sinaPassGen', '1') ON CONFLICT(k) DO NOTHING;

/* ۲۴ چهار مقالهٔ تازه برای مجله.

   انتخاب موضوع‌ها از روی چیزی که واقعاً نبود، نه از روی حدس: ده مقالهٔ
   موجود هیچ‌کدام نمی‌گفتند بعد از پاره شدن کاندوم چه باید کرد، بستهٔ
   ما چطور می‌رسد، ژل‌های حس‌دار برای کی‌اند، و کدام اندازهٔ بسته را
   باید برداشت — در حالی که هر چهارتا سؤالِ واقعیِ همین خریدارند و
   سه‌تایشان مستقیم به چیزی که در انبار داریم وصل می‌شوند.

   مثل دستهٔ قبلی با id ثابت و INSERT OR IGNORE می‌آیند، پس اجرای
   دوبارهٔ این فایل چیزی را تکراری نمی‌کند و اگر بعداً در پنل
   ویرایششان کنید، استقرار بعدی رویشان نمی‌نویسد. */
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-after-breakage','after-breakage','کاندوم پاره شد یا سُر خورد — حالا چی؟','کاری که همون لحظه باید بکنی، کاری که نباید بکنی، و اینکه چرا اتفاق افتاده.','اول از همه: این برای خیلی‌ها پیش میاد و آخر دنیا نیست. ولی چند تا کار هست که هرچه زودتر انجامشون بدی بهتره، پس بذار مرتب بریم جلو.

## همون لحظه
جدا شو و کاندوم رو با احتیاط در بیار. بعد نگاهش کن — می‌خوای بفهمی **پاره شده یا سُر خورده**، چون علت این دو تا فرق داره و کار بعدی‌ات هم فرق می‌کنه.

اگه کاندوم توی بدن مونده، با آرامش بیرونش بیار؛ عجله و فشار فقط کار رو سخت‌تر می‌کنه. اگه بیرون نیومد، این یکی رو باید پزشک ببینه.

## کاری که نباید بکنی
شست‌وشوی داخلی ماجرا رو بهتر نمی‌کنه. نه جلوی بارداری رو می‌گیره، نه جلوی عفونت رو — در عوض تعادل طبیعی اون‌جا رو به هم می‌زنه و می‌تونه تحریک و التهاب بسازه. شست‌وشوی بیرونی با آب ولرم کافیه.

و کاندوم دوم رو هم روی این ماجرا حساب نکن؛ اون یکی کارش تموم شده.

## اگه احتمال بارداری هست
**قرص اورژانسی** وجود داره و توی داروخانه می‌گیری. مهم‌ترین نکته‌اش اینه که هرچه زودتر، مؤثرتر — پس این کاریه که همین امروز باید بکنی، نه فردا.

نوع و نحوهٔ مصرفش رو از داروساز بپرس، نه از حافظهٔ خودت یا حرف این و اون. اگه دارویی مصرف می‌کنی، مشکل زمینه‌ای داری یا شیر می‌دی، همون‌جا بگو.

## اگه نگران عفونتی
اگه از وضعیت طرف مقابل مطمئن نیستی، بی‌خیالش نشو — ولی هول هم نکن. یه نکته که خیلی‌ها نمی‌دونن: **آزمایشِ همون روز چیزی رو رد نمی‌کنه.** بیشتر عفونت‌ها یه فاصلهٔ زمانی دارن تا توی آزمایش دیده بشن، و برای بعضی‌هاشون این فاصله چند هفته‌ست.

پس کار درست اینه که بری پیش پزشک و بذاری اون بگه چه آزمایشی و چه زمانی. برای بعضی موقعیت‌ها اقدام پیشگیرانه هم هست که باز هم زودتر یعنی بهتر — این یکی رو حتماً از پزشک بپرس، نه از اینترنت.

و اگه بعدش سوزش، ترشح غیرعادی، زخم یا تب دیدی، همون موقع برو.

## حالا بریم سراغ اینکه چرا شد
چون اگه علتش رو پیدا نکنی، دوباره تکرار می‌شه.

**اگه پاره شده،** معمولاً یکی از این‌هاست: هوای نوک کاندوم خالی نشده، ژل کم بوده، سایز تنگ بوده، یا بسته با دندون باز شده. توی «۶ کاری که کاندوم رو بی‌اثر می‌کنه» هر شش تاش رو نوشتیم.

**اگه سُر خورده،** تقریباً همیشه یعنی سایز گشاده — یا اینکه بعد از انزال صبر کردی تا نعوظ بخوابه. دفعهٔ بعد لبهٔ کاندوم رو نگه دار و همون موقع بیرون بیار. برای سایز هم «سایزت رو چطور پیدا کنی؟» رو ببین.

## آخرش
هیچ‌کدوم از این‌ها جای پزشک رو نمی‌گیره. این مطلب فقط برای اینه که بدونی اولویت چیه و وقت از دست ندی. اگه نگرانی، رفتن پیش پزشک هیچ چیزی ازت کم نمی‌کنه.','',1789668000000,1);
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-discreet-delivery','discreet-delivery','بسته چطور به دستت می‌رسه','روی کارتن چی نوشته می‌شه، پیک چی می‌دونه، و توی پیام‌ها چی می‌آد.','اگه تنها چیزی که جلوی خریدت رو گرفته اینه که «نکنه کسی بفهمه»، این مطلب دقیقاً برای توئه. بذار دقیق بگیم چی می‌بینی و کی چی می‌دونه.

## روی کارتن چی نوشته می‌شه
یه کارتن سادهٔ پلمب‌شده، بدون هیچ چاپ و طرحی. روی برچسبش فقط **اسم و آدرس خودته**. نه اسمی از سِنسا روش هست، نه هیچ اشاره‌ای به اینکه داخلش چیه.

از بیرون هیچ فرقی با یه بستهٔ معمولی نداره، و هیچ‌کس با دیدنش نمی‌تونه حدس بزنه از کجا اومده.

## کسی که بسته رو تحویل می‌ده چی می‌دونه
هیچی. پیک فقط یه کارتن پلمب‌شده با یه آدرس دستشه. محتویات بسته نه روی برچسبه، نه توی سیستمی که اون می‌بینه.

## توی پیام‌ها چی می‌آد
پیام‌هایی که از ما می‌گیری — تأیید سفارش، وضعیت، یادآوری — **نام کالا رو نمی‌گن**. این تصمیم عمدیه: ممکنه گوشیت دست کسی باشه، یا پیام روی صفحهٔ قفل بیاد بالا.

پرداخت هم کارت به کارته. بعد از ثبت سفارش یه شمارهٔ فاکتور می‌گیری و همون رو توی تلگرام یا بله می‌فرستی تا شمارهٔ کارت بیاد. توی صورت‌حساب بانکیت هم چیزی جز یه انتقال کارت به کارت معمولی ثبت نمی‌شه.

## وقتی سایت رو باز کردی و کسی کنارته
بالای صفحه یه دکمه هست به اسم **حالت خلوت**. روشنش که کنی، عکس‌ها و نام‌ها محو می‌شن و حتی عنوان تب مرورگر هم عوض می‌شه — چون همون عنوان توی فهرست برنامه‌های باز گوشی هم دیده می‌شه و همون هم لو می‌ده.

خاموش و روشن کردنش یه ضربه‌ست و همیشه دم دسته.

## اگه سؤالی داری ولی نمی‌خوای بپرسی
زیر هر محصول می‌تونی **بی‌نام** سؤال بپرسی. نه اسمت رو می‌پرسیم، نه شماره‌ات. جواب هم همون‌جا زیر همون محصول می‌آد، پس لازم نیست جایی ثبت‌نام کنی یا منتظر تماسی باشی.

## چقدر طول می‌کشه
تهران و کرج با پیک، همون روز. بقیهٔ استان‌ها با پست پیشتاز، معمولاً دو تا سه روز کاری. موقع انتخاب استان، هزینه و زمان دقیقش رو خودت می‌بینی.

## و اگه پشیمون شدی
چون کالا بهداشتیه، فقط بسته‌هایی که باز نشدن یا آسیب دیدن تا هفت روز برگشت می‌خورن. این محدودیت به نفع خودته: یعنی چیزی که به دستت می‌رسه هم قبلاً دست کسی نبوده.

## حرف آخر
محرمانه بودن اینجا یه شعار تبلیغاتی نیست، شرط اصلی کاره. اگه جایی از این مسیر چیزی دیدی که با این حرف جور نبود، همون‌جا بی‌نام بهمون بگو.','',1789581600000,1);
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-gel-types','gel-types','خنک، گرم، آلوئه‌ورا، بدون عطر — کدوم ژل برای کی؟','فرق ژل‌های حس‌دار با ژل ساده، و اینکه کدومشون برای پوست حساس امن‌تره.','ژل فقط دو مدل نیست. وقتی قفسه رو نگاه می‌کنی خنک‌کننده و گرم‌کننده و آلوئه‌ورا و بدون عطر می‌بینی و معلوم نیست فرقشون چیه. بذار ساده‌اش کنیم.

## اول پایه، بعد حس
هر ژلی دو تا مشخصه داره: **پایه‌اش** (آبی یا سیلیکونی) و **حسی** که اضافه می‌کنه.

پایه چیزیه که با کاندوم سر و کار داره: پایه آبی گزینهٔ مطمئن و پیش‌فرضه. سیلیکونی هم با لاتکس می‌سازه ولی با اسباب‌بازی سیلیکونی نه. این بخش رو کامل توی «ژل آبی یا سیلیکونی؟ کدوم رو برداری» نوشتیم.

حس، چیزیه که پوست حس می‌کنه — و همین‌جاست که انتخاب‌ها فرق می‌کنن.

## ژل ساده و بدون عطر
هیچ افزودنی‌ای نداره. اگه پوستت حساسه، اگه قبلاً بعد از استفاده سوزش یا خارش گرفتی، یا اگه اصلاً نمی‌دونی کدوم رو برداری، **این گزینهٔ درسته**.

نکته‌ای که خیلی‌ها نمی‌دونن: تحریکی که بعد از رابطه می‌گیرن همیشه تقصیر کاندوم نیست؛ گاهی عطر یا طعم همون ژله. اگه این برات پیش اومده، «اگه بعدش خارش گرفتی، این رو بخون» رو ببین.

## آلوئه‌ورا
ملایمه و حس مرطوب‌کنندگیش بیشتره. برای کسی که خشکی داره یا پوست نازک و زودرنجی داره انتخاب راحتیه. اگه بین ساده و آلوئه‌ورا مردد بودی، هیچ‌کدوم غلط نیست.

## خنک‌کننده
یه مادهٔ خنک‌کننده داره که بعد از چند لحظه حس خنکی می‌ده. بعضی‌ها عاشقشن، بعضی‌ها اصلاً دوستش ندارن — کاملاً سلیقه‌ایه.

فقط یه قاعده: **اولین بار کم بزن.** اگه پوستت حساس باشه، حس خنکی می‌تونه به سوزش تبدیل بشه و اون‌وقت وسط کار باید بشوریش.

## گرم‌کننده
دقیقاً برعکسش، حس گرمی می‌ده. همون قاعدهٔ بالا اینجا هم صادقه و حتی مهم‌تر: اول کم.

## ژل ماساژ
این یکی برای ماساژ بیرون بدن ساخته شده، نه لزوماً برای کنار کاندوم. اگه می‌خوای هر دو کار رو بکنه، روی بسته دنبال **پایه آبی** بگرد و اگه ننوشته بود، حسابش نکن.

## امتحان یک‌دقیقه‌ای
قبل از اینکه ژل تازه‌ای رو جدی استفاده کنی، یه ذره‌اش رو روی پوست داخل ساعدت بزن و ده دقیقه صبر کن. اگه قرمزی یا سوزش نداد، خیالت راحت‌تره. این کار برای ژل‌های حس‌دار بیشتر می‌ارزه.

## اگه اذیت کرد
بشورش و برگرد سراغ ژل ساده و بدون عطر. اگه سوزش ادامه داشت یا شدید بود، این دیگه موضوع پزشکه نه انتخاب ژل — برو ببین.

## و یه چیز که ربطی به حس نداره
ژل فقط برای «مشکل» نیست. اصطکاک خشک بزرگ‌ترین علت پارگی کاندومه، پس حتی اگه هیچ‌کدوم از این حس‌ها رو نخوای، یه ژل پایه آبی سادهٔ کنار دستت به درد می‌خوره.','',1789495200000,1);
INSERT OR IGNORE INTO articles(id,slug,title,excerpt,body,cover,created,published)
  VALUES('art-pack-size','pack-size','سه‌تایی بخرم یا بیست‌وچهارتایی؟','کِی بستهٔ کوچیک منطقیه، کِی بزرگ، و چرا تاریخ انقضا نگرانی نداره.','بستهٔ سه‌عددی و ده و دوازده و بیست‌وچهار عددی می‌بینی و نمی‌دونی کدوم منطقیه. جوابش به یه چیز بستگی داره: **مدلش رو امتحان کردی یا نه.**

## بستهٔ سه‌عددی — وقتی داری امتحان می‌کنی
هر بار که مدل تازه‌ای رو اولین بار می‌گیری — تأخیری، خاردار، فوق‌نازک، یا یه سایز دیگه — کوچیک‌ترین بسته رو بگیر.

دلیلش ساده‌ست: ممکنه ازش خوشت نیاد. خاردار برای بعضی‌ها لذت‌بخشه و برای بعضی‌ها آزاردهنده. تأخیری قوی برای بعضی‌ها حس رو زیادی کم می‌کنه. بستهٔ بزرگی که ازش خوشت نیومده، یعنی پولی که هدر رفته.

## ده و دوازده عددی — حالت معمول
وقتی می‌دونی چی می‌خوای، این اندازه منطقی‌ترینه. نه اونقدر کمه که هی لازم باشه دوباره سفارش بدی، نه اونقدر زیاد که ماه‌ها بمونه.

## بیست‌وچهار عددی — وقتی مطمئنی
قیمت هر عدد توی بستهٔ بزرگ‌تر پایین‌تره، پس اگه مدلت رو پیدا کردی و مصرف منظمی داری، این بهترین انتخابه. فقط وقتی برو سراغش که قبلاً همون مدل رو امتحان کرده باشی.

## نگران تاریخ انقضا نباش
این سؤالیه که پشت خرید بستهٔ بزرگ همیشه هست. کاندوم لاتکس معمولاً **حدود چهار سال** از تاریخ تولید اعتبار داره.

یعنی حتی بستهٔ بیست‌وچهارتایی با مصرف کم هم خیلی قبل از انقضا تموم می‌شه. فقط موقع تحویل یه نگاه به تاریخ روی جعبه بنداز — همین.

## ولی نگهداری‌اش مهمه
بستهٔ بزرگ یعنی مدت بیشتری نگهش می‌داری، پس جای نگهداری مهم‌تر می‌شه. کل بسته رو جای خشک و خنک و دور از نور بذار، و فقط یکی دو تا رو همراهت بردار.

و همون قاعدهٔ همیشگی: **نه کیف پول، نه جیب شلوار، نه داشبورد ماشین.** توی «۵ اشتباهی که تقریباً همه می‌کنن» دلیلش رو نوشتیم.

## یه راه میانه
لازم نیست همه‌شون یک مدل باشن. می‌تونی دو سه بستهٔ کوچیک از مدل‌های مختلف بگیری و توی یک سفارش امتحانشون کنی. این از گرفتن یک بستهٔ بزرگ از مدلی که نمی‌شناسی خیلی عاقلانه‌تره.

## اگه نزدیک ارسال رایگانی
به‌جای اینکه بستهٔ بزرگ‌تری بگیری فقط برای رسیدن به آستانه، یه ژل پایه آبی اضافه کن. هم ارزونه، هم چیزیه که تقریباً همه بعداً می‌فهمن باید می‌گرفتن، هم بی‌مصرف نمی‌مونه.','',1789408800000,1);

/* ۲۵ سه اصلاح روی مقاله‌های موجود.

   هر سه با شرطِ «اگر متن قدیمی هنوز همان است» اجرا می‌شوند، پس هم
   اجرای دوبارهٔ این فایل بی‌اثر است، هم اگر خودتان در پنل همان تکه را
   عوض کرده باشید، نوشتهٔ شما دست نمی‌خورد.

   شرط با instr نوشته شده نه LIKE: الگوی فارسیِ بلند در D1 خطای
   «LIKE or GLOB pattern too complex» می‌دهد و بقیهٔ فایل را هم
   می‌خواباند. instr سقف طول ندارد. */

/* ۱ — راهنمای سایز به «بستهٔ سه‌عددی در دو سایز مختلف» ارجاع می‌داد، در
   حالی که بستهٔ سه‌عددیِ ما فقط در سایز استاندارد هست. یعنی توصیه‌ای
   که خواننده نمی‌توانست همین‌جا انجامش بدهد. */
UPDATE articles SET body = replace(body, 'بستهٔ سه‌عددی توی دو سایز مختلف بگیر و امتحان کن. کاندوم درست باید بدون فشار بشینه و بدون کشیدن هم جدا نشه. همین دو تا نشونه کافیه.', 'کوچیک‌ترین بسته‌ای که از اون سایز هست رو بگیر و امتحان کن، نه بستهٔ بزرگ. کاندوم درست باید بدون فشار بشینه و بدون کشیدن هم جدا نشه — همین دو تا نشونه کافیه.

و اگه عددت دقیقاً روی مرز افتاد، اول استاندارد رو امتحان کن؛ بیشترین تنوع مدل هم همون‌جاست.')
 WHERE slug = 'size-guide'
   AND instr(body, 'بستهٔ سه‌عددی توی دو سایز مختلف بگیر') > 0;

/* ۲ — راهنمای ژل می‌گفت کدام ژل را بردار ولی نمی‌گفت چقدر و کجا بزن،
   در حالی که همین دو تا هم حس را عوض می‌کنند هم جلوی پارگی را
   می‌گیرند. سه مقالهٔ دیگر به «یه لایهٔ کم» ارجاع می‌دادند بی‌آنکه
   جایی توضیحش داده باشیم. */
UPDATE articles SET body = body || '

## چقدر و کجا بزنم
دو جا، و هر دوش کم:

- **یه قطره داخل نوک کاندوم**، قبل از اینکه بذاریش. این حس رو واقعاً بهتر می‌کنه و کمتر کسی می‌دونه. فقط یه قطره — بیشترش باعث سُر خوردن کاندوم می‌شه.
- **یه لایهٔ نازک بیرون کاندوم**، بعد از گذاشتنش.

اگه وسط کار خشک شد، دوباره بزن. ژل پایه آبی با یه‌کم آب هم دوباره راه میفته. خشکی رو تحمل نکن — اصطکاک خشک شایع‌ترین علت پارگیه.'
 WHERE slug = 'lube-guide' AND instr(body, '## چقدر و کجا بزنم') = 0;

/* ۳ — مقالهٔ حساسیت فقط لاتکس و اسپرم‌کش را مظنون می‌دانست. ژل عطردار
   و ژل حس‌دار هم همین کار را می‌کنند و هر دو را در همین فروشگاه
   داریم، پس خواننده راه‌حلش را هم همین‌جا پیدا می‌کند. */
UPDATE articles SET body = body || '

## یه مظنون دیگه: خود ژل
اگه کاندوم سادهٔ بدون افزودنی رو امتحان کردی و باز هم اذیت شدی، سراغ ژلت برو. عطر، طعم و افزودنی‌های حس‌دار — مثل خنک‌کننده و گرم‌کننده — روی پوست حساس تحریک می‌سازن و خیلی‌ها این رو به گردن کاندوم می‌ندازن. یه ژل پایه آبی بدون عطر و طعم امتحان کن و ببین فرق می‌کنه یا نه.'
 WHERE slug = 'latex-allergy' AND instr(body, '## یه مظنون دیگه') = 0;

/* ۲۵ کارتابل سوم روی /reza — کپی ساختار کارتابل مالی، ولی داده و رمز و
   نشستش کاملاً جداست (کلیدهای «reza:state» و «reza:db»). */
INSERT INTO settings(k,v) VALUES
  ('rezaPassHash', '"pbkdf2$100000$AFgRjojVxT4ePH6p6tAXKw==$3zOiPHVregzu2bvX5A0xc1ypJsLDeFSGA00mUXdEoTU="')
  ON CONFLICT(k) DO NOTHING;
INSERT INTO settings(k,v) VALUES ('rezaPassGen', '1') ON CONFLICT(k) DO NOTHING;

/* ۲۷ منبعِ هر سفارش — «این خرید از کجا آمد؟»

   تا امروز هیچ‌جا ثبت نمی‌شد. یعنی اگر جایی تبلیغ یا معرفی می‌شد، هیچ
   راهی نبود که بفهمیم کدامش به فروش رسید و کدام فقط بازدید آورد.

   ستون تازه به orders اضافه نمی‌کنیم چون این فایل هر بار موقع استقرار
   اجرا می‌شود و ALTER TABLE بار دوم کل استقرار را می‌خواباند؛ مثل
   order_discounts در جدول خودش می‌نشیند.

   مقدارش یا برچسبی است که خودمان در لینک گذاشته‌ایم (?s=telegram) یا
   دامنهٔ ارجاع‌دهنده (google) یا direct. هیچ شناسهٔ شخصی‌ای اینجا
   نمی‌آید — فقط همین یک کلمه. */
CREATE TABLE IF NOT EXISTS order_source(
  order_id TEXT PRIMARY KEY,
  source TEXT,
  created INTEGER);
CREATE INDEX IF NOT EXISTS idx_order_source_src ON order_source(source);

/* ۲۸ معرفی به دوست.

   برای این کالا، توصیهٔ خصوصیِ یک نفر به یک نفر بهترین کانال است — و
   تنها کانالی که نه بسته می‌شود نه هزینه دارد. تا امروز هیچ راهی برایش
   نبود.

   سه جدول، چون ستون تازه به users و orders اضافه نمی‌کنیم (این فایل هر
   بار موقع استقرار اجرا می‌شود و ALTER TABLE بار دوم کل استقرار را
   می‌خواباند):

   referrals        کدِ هرکس. یک کد برای هر شماره، برای همیشه.
   referral_uses    هر سفارشی که با کد کسی ثبت شده، و اینکه پاداشش
                    داده شده یا نه. پاداش فقط وقتی داده می‌شود که
                    پول آن سفارش واقعاً رسیده باشد.
   referral_credit  اعتبار هرکس، به تومان. سر خرید بعدی‌اش خرج می‌شود.

   credit_use جداست تا اگر سفارشی لغو شد، اعتباری که خرج شده بود
   برگردد و پول کسی نسوزد. */
CREATE TABLE IF NOT EXISTS referrals(
  code TEXT PRIMARY KEY,
  phone TEXT,
  created INTEGER);
CREATE INDEX IF NOT EXISTS idx_referrals_phone ON referrals(phone);

CREATE TABLE IF NOT EXISTS referral_uses(
  order_id TEXT PRIMARY KEY,
  code TEXT,
  referrer_phone TEXT,
  friend_phone TEXT,
  friend_off INTEGER DEFAULT 0,
  reward INTEGER DEFAULT 0,
  rewarded INTEGER DEFAULT 0,
  created INTEGER);
CREATE INDEX IF NOT EXISTS idx_referral_uses_ref ON referral_uses(referrer_phone);

CREATE TABLE IF NOT EXISTS referral_credit(
  phone TEXT PRIMARY KEY,
  amount INTEGER DEFAULT 0);

CREATE TABLE IF NOT EXISTS credit_use(
  order_id TEXT PRIMARY KEY,
  phone TEXT,
  amount INTEGER DEFAULT 0,
  refunded INTEGER DEFAULT 0);

/* ۲۹ روشن کردن «معرفی به دوست» روی سرور.

   DO NOTHING عمدی است و مهم: این فایل هر بار موقع استقرار اجرا می‌شود.
   اگر UPDATE می‌نوشتیم، هر بار که بعداً از پنل خاموشش می‌کردید،
   استقرار بعدی دوباره روشنش می‌کرد. با این شکل، فقط همان یک‌بارِ اول
   که کلید اصلاً وجود ندارد نوشته می‌شود و از آن به بعد هرچه در پنل
   انتخاب کنید همان می‌ماند.

   مبلغ‌ها هم همین‌طور — پیش‌فرض ۵۰ هزار، و تغییرشان از پنل. */
INSERT INTO settings(k,v) VALUES ('refOn', 'true')   ON CONFLICT(k) DO NOTHING;
INSERT INTO settings(k,v) VALUES ('refFriend', '50000') ON CONFLICT(k) DO NOTHING;
INSERT INTO settings(k,v) VALUES ('refReward', '50000') ON CONFLICT(k) DO NOTHING;

-- ۲۷ | تاریخچهٔ نسخه‌های کارتابل
-- یک بار دادهٔ یک کارتابل روی سرور بازنویسی شد و هیچ راهی برای برگرداندنش
-- نبود جز پشتیبانِ شبانه که تا ۲۴ ساعت عقب بود. حالا پیش از هر بازنویسی،
-- نسخهٔ قبلی این‌جا می‌ماند. فقط هر چند دقیقه یک بار عکس گرفته می‌شود تا
-- ذخیره‌های پیاپیِ تایپ کردن جدول را پر نکند.
CREATE TABLE IF NOT EXISTS kartabl_hist(
  id      INTEGER PRIMARY KEY AUTOINCREMENT,
  k       TEXT NOT NULL,
  v       TEXT NOT NULL,
  rev     INTEGER,
  at      INTEGER NOT NULL
);
CREATE INDEX IF NOT EXISTS kartabl_hist_k_at ON kartabl_hist(k, at DESC);

-- ۲۸ | فهرست کارتابل‌ها
-- تا حالا سه کارتابل داخل کد نوشته شده بودند و ساختنِ چهارمی یعنی دیپلوی.
-- حالا فهرستشان این‌جاست و صفحه از یک قالب ساخته می‌شود. cfg همان چیزی است
-- که جای جاهای خالیِ قالب می‌نشیند؛ برای این سه تا عیناً همان مقدارهای
-- فعلی است تا نه آدرسشان عوض شود نه دادهٔ ذخیره‌شده‌شان.
CREATE TABLE IF NOT EXISTS planners(
  slug    TEXT PRIMARY KEY,
  name    TEXT NOT NULL,
  kind    TEXT NOT NULL,
  cfg     TEXT NOT NULL,
  created INTEGER NOT NULL
);

INSERT OR IGNORE INTO planners(slug,name,kind,cfg,created) VALUES
 ('siamak','سیامک','it', json_object(
    'title','کارتابل ماهانه سیامک','api','kartabl','cookie','kartabl_s',
    'icon','/icon-siamak.2.png','store','it-manager-planner-v1','idb','planner-fs-db',
    'dbcache','it-manager-db-cache-v19','filejson','کارتابل-IT-داده.json',
    'filexlsx','کارتابل-IT-دیتابیس.xlsx','filehtml','کارتابل مدیر IT.html',
    'folder','It','zip','کارتابل-IT-پشتیبان-',
    'keys', json_object('state','state','db','db','pass','kartablPassHash',
      'gen','kartablPassGen','last','kartablLastBackup','reset','kartablPassReset')
  ), 0),
 ('sina','سینا','fin', json_object(
    'title','کارتابل ماهانه سینا','api','sina','cookie','sina_s',
    'icon','/icon-sina.2.png','store','finance-planner-v1','idb','finance-fs-db',
    'dbcache','finance-db-cache-v1','filejson','کارتابل-مالی-داده.json',
    'filexlsx','کارتابل-مالی-دیتابیس.xlsx','filehtml','کارتابل مدیر مالی.html',
    'folder','Mali','zip','کارتابل-مالی-پشتیبان-',
    'keys', json_object('state','sina:state','db','sina:db','pass','sinaPassHash',
      'gen','sinaPassGen','last','sinaLastBackup','reset','sinaPassReset')
  ), 0),
 ('reza','رضا','fin', json_object(
    'title','کارتابل ماهانه رضا','api','reza','cookie','reza_s',
    'icon','/icon-reza.2.png','store','reza-planner-v1','idb','reza-fs-db',
    'dbcache','reza-db-cache-v1','filejson','کارتابل-رضا-داده.json',
    'filexlsx','کارتابل-رضا-دیتابیس.xlsx','filehtml','کارتابل ماهانه رضا.html',
    'folder','Reza','zip','کارتابل-رضا-پشتیبان-',
    'keys', json_object('state','reza:state','db','reza:db','pass','rezaPassHash',
      'gen','rezaPassGen','last','rezaLastBackup','reset','rezaPassReset')
  ), 0);

-- ۲۹ | بخش‌های «دیتای شخصی» هر کارتابل
-- فهرستِ بخش‌ها تنظیمات است نه محتوا، پس رمزنگاری نمی‌شود و ادمین
-- تعیینش می‌کند؛ محتوای هر بخش همچنان با رمزِ خودِ کاربر قفل است.
-- هر بخش یک «نوع» دارد (شکلِ جدول) و یک «عنوان» دلخواه.
-- کارتابل‌های فعلی همان دو بخشِ قبلی را می‌گیرند تا چیزی عوض نشود.
UPDATE planners SET cfg = json_set(cfg, '$.vault', json_array(
  json_object('id','creds','type','creds','title','شرکت‌های من'),
  json_object('id','inst', 'type','inst', 'title','اقساط')
)) WHERE json_extract(cfg, '$.vault') IS NULL;

-- ۳۰ | سیاههٔ کارهای پنل ادمین
-- نه برای گزارش به کسی؛ برای اینکه اگر فردا چیزی سرِ جایش نبود بشود
-- فهمید کِی و چه اتفاقی افتاده.
CREATE TABLE IF NOT EXISTS admin_log (
  id   INTEGER PRIMARY KEY AUTOINCREMENT,
  at   INTEGER NOT NULL,
  what TEXT NOT NULL,
  slug TEXT NOT NULL DEFAULT '',
  note TEXT NOT NULL DEFAULT ''
);
CREATE INDEX IF NOT EXISTS admin_log_at ON admin_log(at DESC);

-- ۳۱ | سفارش‌های کارتابل (sltech.ir)
-- فروشگاهِ سِنسا جدول‌های خودش را دارد و این‌جا کاری با آن‌ها نداریم:
-- سفارشِ کارتابل یک پلن است و یک خریدار، نه سبد و کرایه و تخفیف.
-- شمارهٔ فاکتور همان کلید است، چون همان چیزی است که خریدار موقع
-- فرستادنِ فیش می‌نویسد.
CREATE TABLE IF NOT EXISTS sl_orders (
  id       TEXT PRIMARY KEY,
  created  INTEGER NOT NULL,
  plan     TEXT NOT NULL DEFAULT '',
  price    INTEGER NOT NULL DEFAULT 0,
  days     INTEGER NOT NULL DEFAULT 0,
  kind     TEXT NOT NULL DEFAULT 'gen',
  job      TEXT NOT NULL DEFAULT '',
  name     TEXT NOT NULL DEFAULT '',
  contact  TEXT NOT NULL DEFAULT '',
  seats    INTEGER NOT NULL DEFAULT 1,
  note     TEXT NOT NULL DEFAULT '',
  status   TEXT NOT NULL DEFAULT 'new',   -- new | paid | done | canceled
  slug     TEXT NOT NULL DEFAULT '',      -- کارتابلی که برایش ساخته شد
  updated  INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS sl_orders_created ON sl_orders(created DESC);

-- ۳۲ | کدهای تخفیفِ کارتابل
-- جدولِ «coupons» مالِ فروشگاهِ سِنساست و همان‌جا می‌ماند: دو کسب‌وکارِ
-- جدا، پس کدِ یکی نباید روی آن یکی کار کند.
CREATE TABLE IF NOT EXISTS sl_coupons (
  code    TEXT PRIMARY KEY,            -- همیشه با حروف بزرگ ذخیره می‌شود
  kind    TEXT NOT NULL DEFAULT 'percent',  -- percent یا amount
  value   INTEGER NOT NULL DEFAULT 0,  -- درصد، یا مبلغ به تومان
  min_total INTEGER NOT NULL DEFAULT 0,
  max_uses  INTEGER NOT NULL DEFAULT 0,     -- ۰ یعنی بی‌نهایت
  used    INTEGER NOT NULL DEFAULT 0,
  expires INTEGER NOT NULL DEFAULT 0,       -- ۰ یعنی بی‌تاریخ
  active  INTEGER NOT NULL DEFAULT 1,
  note    TEXT NOT NULL DEFAULT '',
  created INTEGER NOT NULL DEFAULT 0
);

-- سفارش باید بداند با کدام کد و چقدر تخفیف بسته شده، وگرنه فردا
-- معلوم نیست چرا مبلغش با قیمتِ پلن نمی‌خواند. این دو ستون عمداً
-- این‌جا با ALTER اضافه نمی‌شوند: «ADD COLUMN» دوبار اجرا نمی‌شود و
-- این فایل هر بار استقرار دوباره اجرا می‌گردد — یک خطایش کلِ استقرار
-- را می‌خواباند. به‌جایش sltech-shop.js موقع کار خودش می‌سازدشان.

-- ۳۳ | بخش‌های مشترک بین چند کارتابل
-- دادهٔ هر کارتابل تا حالا مالِ خودش بود. این دو جدول برای چیزهایی است
-- که چند کارتابل با هم دارند و هر کدام می‌توانند عوضش کنند.
--
-- چرا ردیف‌به‌ردیف و نه یک تکهٔ JSON مثل بقیه؟ بقیهٔ داده‌ها یک صاحب
-- دارند و «آخرین نوشته برنده» مشکلی نمی‌سازد. این‌جا دو نفر هم‌زمان
-- باز کرده‌اند؛ اگر کلِ جدول را بفرستند، آن‌که دیرتر ذخیره کرده کارِ
-- اولی را پاک می‌کند.
--
-- «dead» یعنی حذفِ نرم: اگر ردیف را واقعاً پاک کنیم، مرورگرِ آن یکی که
-- هر چند ثانیه «از فلان لحظه چه چیزی عوض شده؟» می‌پرسد هیچ‌وقت نمی‌فهمد
-- ردیف رفته است.
CREATE TABLE IF NOT EXISTS shared_boxes (
  id      TEXT PRIMARY KEY,
  title   TEXT NOT NULL DEFAULT '',
  type    TEXT NOT NULL DEFAULT 'notes',
  members TEXT NOT NULL DEFAULT '[]',   -- آرایهٔ JSON از slugِ کارتابل‌ها
  created INTEGER NOT NULL DEFAULT 0,
  mgrs    TEXT NOT NULL DEFAULT '[]',   -- مدیرهای این بخش (زیرمجموعهٔ اعضا)
  rowlock INTEGER NOT NULL DEFAULT 0,   -- ۱ یعنی هر کس فقط ردیفِ خودش
  perms   TEXT NOT NULL DEFAULT '{}',   -- قاعدهٔ دسترسیِ هر ستون، به انتخابِ ادمین
  cols    TEXT NOT NULL DEFAULT ''     -- ستون‌های جدولِ دلخواه (آرایهٔ JSON)؛ بقیهٔ نوع‌ها خالی
);

CREATE TABLE IF NOT EXISTS shared_rows (
  box     TEXT NOT NULL,
  rid     TEXT NOT NULL,
  v       TEXT NOT NULL DEFAULT '{}',
  updated INTEGER NOT NULL DEFAULT 0,
  by      TEXT NOT NULL DEFAULT '',     -- کدام کارتابل آخرین بار دست زد
  dead    INTEGER NOT NULL DEFAULT 0,
  owner   TEXT NOT NULL DEFAULT '',     -- کدام کارتابل ساخته‌اش؛ قفل به این بسته است
  created INTEGER NOT NULL DEFAULT 0,   -- تاریخِ ثبت؛ ستونِ داده نیست که کسی عوضش کند
  PRIMARY KEY (box, rid)
);

-- ۳۴ | صاحبِ ردیف و مدیرِ بخش
-- پنج ستونِ بالا بعداً اضافه شدند. این‌جا ALTER TABLE نمی‌آید چون این
-- فایل هر بار موقع استقرار اجرا می‌شود و بارِ دوم کلِ استقرار را
-- می‌خواباند. به‌جایش ensureShared در src/shared.js اولین باری که
-- درخواستی برسد خودش اضافه‌شان می‌کند — همان‌جا داخلِ try، پس اگر از
-- قبل باشند چیزی نمی‌شکند. روی یک دیتابیسِ نو، همین CREATE بالا
-- کارشان را کرده و آن ALTERها بی‌صدا رد می‌شوند.

-- پرسشِ همیشگیِ صفحه «از این لحظه به بعد چه عوض شده؟» است، پس همین
-- دو ستون با هم ایندکس می‌شوند.
CREATE INDEX IF NOT EXISTS shared_rows_box_upd ON shared_rows(box, updated);

-- ۳۵ | گروه‌های سازمانی
-- بخشِ مشترک تا حالا فهرستی از اسم‌ها بود: برای هر جدول باید تک‌تک
-- کارتابل‌ها تیک می‌خوردند، و با آمدن و رفتنِ هر نفر باید همهٔ جدول‌ها
-- دستی گشته می‌شد.
--
-- گروه همان فهرست است، ولی یک بار. «احیا › مالی» یک جا تعریف می‌شود و
-- جدول‌ها به آن وصل می‌شوند. parent خالی یعنی ریشه — با همین یک ستون
-- هر عمقی از زیرمجموعه ساخته می‌شود.
--
-- ارث‌بری عمداً نیست: عضوِ «احیا» جدول‌های «مالی» را نمی‌بیند مگر عضوِ
-- مالی هم باشد. بعدِ سه لایه ارث‌بری، هیچ‌کس نمی‌تواند بگوید چه کسی چه
-- چیزی را می‌بیند.
CREATE TABLE IF NOT EXISTS orgs (
  id      TEXT PRIMARY KEY,
  name    TEXT NOT NULL DEFAULT '',
  parent  TEXT NOT NULL DEFAULT '',   -- خالی یعنی ریشه
  created INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE IF NOT EXISTS org_members (
  org  TEXT NOT NULL,
  slug TEXT NOT NULL,
  PRIMARY KEY (org, slug)
);

-- پرسشِ هر ورود «این کارتابل عضوِ کدام گروه‌هاست؟» است.
CREATE INDEX IF NOT EXISTS org_members_slug ON org_members(slug);

-- ۳۶ | مدیرِ گروه
-- جدا از اعضا، و جدولِ خودش نه یک ستونِ JSON روی orgs: یک گروه می‌تواند
-- بیش از یک مدیر داشته باشد و روی رشتهٔ JSON نمی‌شود پرسش زد.
-- مدیرِ گروه، مدیرِ همهٔ بخش‌های مشترکِ همان گروه هم هست.
CREATE TABLE IF NOT EXISTS org_mgrs (
  org  TEXT NOT NULL,
  slug TEXT NOT NULL,
  PRIMARY KEY (org, slug)
);
CREATE INDEX IF NOT EXISTS org_mgrs_slug ON org_mgrs(slug);

-- ۳۷ | خطاهای سرور
-- تا امروز خطای ۵۰۰ فقط در journald می‌نشست: نه شمرده می‌شد، نه کسی
-- خبردار می‌شد. یعنی اگر یک مسیر برای یک کاربر می‌شکست، تنها راهِ
-- فهمیدنش شکایتِ خودش بود.
-- هر خطا با «امضا»یش (روش + مسیر + پیام) یک ردیف است، نه یک ردیف در
-- هر بار: یک حلقهٔ خراب می‌تواند هزاران بار بیفتد و جدول نباید از آن
-- پر شود. «notified» جلوی پیامِ تکراری را می‌گیرد.
CREATE TABLE IF NOT EXISTS app_errors (
  sig      TEXT PRIMARY KEY,
  first    INTEGER NOT NULL,
  last     INTEGER NOT NULL,
  n        INTEGER NOT NULL DEFAULT 1,
  method   TEXT,
  path     TEXT,
  msg      TEXT,
  notified INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS app_errors_last ON app_errors(last DESC);

-- ۳۸ | مقاله‌های دامنهٔ پنل
-- مقاله‌های فروشگاه در جدولِ articles هستند و از پنلِ فروشگاه اداره
-- می‌شوند. حالا که دو سایت از هم جدا شده‌اند، sltech.ir نمی‌تواند از
-- آن‌ها استفاده کند و خودش چیزی نداشت: کلِ دامنه بیست‌ودو صفحهٔ شغلی
-- بود و بس. این جدول مالِ خودِ پنل است و از پنلِ خودش پر می‌شود.
CREATE TABLE IF NOT EXISTS sl_articles (
  slug      TEXT PRIMARY KEY,
  title     TEXT NOT NULL,
  excerpt   TEXT,
  body      TEXT,
  created   INTEGER NOT NULL,
  updated   INTEGER NOT NULL,
  published INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS sl_articles_pub ON sl_articles(published, created DESC);
```


<a id="schemasql"></a>
## `schema.sql`

```sql
DROP TABLE IF EXISTS categories;
DROP TABLE IF EXISTS products;
DROP TABLE IF EXISTS menu;
DROP TABLE IF EXISTS users;
DROP TABLE IF EXISTS otps;
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS order_items;
DROP TABLE IF EXISTS feedback;
DROP TABLE IF EXISTS articles;
DROP TABLE IF EXISTS pages;
DROP TABLE IF EXISTS settings;
DROP TABLE IF EXISTS counters;
DROP TABLE IF EXISTS bot_chats;
DROP TABLE IF EXISTS bot_logins;

CREATE TABLE categories(
  id TEXT PRIMARY KEY, name TEXT, sub TEXT, acc TEXT, tint TEXT, pos INTEGER DEFAULT 0);

CREATE TABLE products(
  id TEXT PRIMARY KEY, n TEXT NOT NULL, b TEXT, pr INTEGER NOT NULL, old INTEGER DEFAULT 0,
  d TEXT, c TEXT, tag TEXT, img TEXT, stock INTEGER DEFAULT 50,
  size TEXT, thickness TEXT, count TEXT, material TEXT, lube TEXT, expiry TEXT,
  active INTEGER DEFAULT 1, pos INTEGER DEFAULT 0);

CREATE TABLE menu(
  id TEXT PRIMARY KEY, label TEXT, href TEXT, hot INTEGER DEFAULT 0,
  parent TEXT, pos INTEGER DEFAULT 0);

CREATE TABLE users(
  phone TEXT PRIMARY KEY, name TEXT, city TEXT, address TEXT, postal TEXT,
  created INTEGER, last_login INTEGER);

CREATE TABLE otps(
  phone TEXT PRIMARY KEY, code TEXT, expires INTEGER, tries INTEGER DEFAULT 0, sent INTEGER);

CREATE TABLE orders(
  id TEXT PRIMARY KEY, created INTEGER, phone TEXT, name TEXT, city TEXT,
  address TEXT, postal TEXT, note TEXT, lat REAL, lng REAL,
  method TEXT, method_name TEXT, ship INTEGER, goods INTEGER, total INTEGER,
  status TEXT DEFAULT 'ثبت شده', tracking TEXT, guest INTEGER DEFAULT 0,
  pay_method TEXT DEFAULT 'cash', paid INTEGER DEFAULT 0,
  authority TEXT, ref_id TEXT, paid_at INTEGER,
  invoice TEXT, receipt TEXT, notified INTEGER DEFAULT 0);

CREATE TABLE order_items(
  order_id TEXT, product_id TEXT, n TEXT, c TEXT, pr INTEGER, q INTEGER);

CREATE TABLE feedback(
  id INTEGER PRIMARY KEY AUTOINCREMENT, created INTEGER, rating INTEGER,
  text TEXT, order_id TEXT, city TEXT, phone TEXT);

CREATE TABLE articles(
  id TEXT PRIMARY KEY, slug TEXT, title TEXT, excerpt TEXT, body TEXT,
  cover TEXT, created INTEGER, published INTEGER DEFAULT 1, views INTEGER DEFAULT 0);

CREATE TABLE pages(slug TEXT PRIMARY KEY, title TEXT, body TEXT, updated INTEGER);

CREATE TABLE settings(k TEXT PRIMARY KEY, v TEXT);

CREATE TABLE counters(k TEXT PRIMARY KEY, n INTEGER DEFAULT 0);

CREATE TABLE bot_chats(
  platform TEXT, chat_id TEXT, role TEXT, phone TEXT, created INTEGER,
  PRIMARY KEY(platform, chat_id));

CREATE TABLE bot_logins(
  nonce TEXT PRIMARY KEY, created INTEGER, platform TEXT, chat_id TEXT,
  phone TEXT, name TEXT, status TEXT DEFAULT 'pending');

CREATE INDEX idx_orders_phone ON orders(phone);
CREATE INDEX idx_orders_created ON orders(created);
CREATE INDEX idx_items_order ON order_items(order_id);
CREATE INDEX idx_products_cat ON products(c);
CREATE INDEX idx_orders_invoice ON orders(invoice);
```


<a id="publicadminjs"></a>
## `public/admin.js`

```js
/* پنل مدیریت سِنسا — فقط وقتی وارد پنل می‌شوید بار می‌شود.
   به متغیرهای سطح‌بالای صفحهٔ اصلی دسترسی دارد، چون هر دو اسکریپت
   معمولی‌اند و مرورگر دامنهٔ سطح‌بالا را بینشان مشترک می‌بیند. */

async function pullAdminData(){
  if(!ONLINE && bootDone) return;    /* واقعاً آفلاین است */
  try{
    const d=await req('/api/admin/data',{asAdmin:true});
    ONLINE = true;                   /* جواب داد، پس وصلیم */
    if(d.products) products=d.products;
    if(d.categories) cats=d.categories;
    if(d.menu) menu=d.menu;
    if(d.orders) orders=d.orders.map(o=>({...o,at:o.created,methodName:o.method_name}));
    if(d.users) users=d.users.map(u=>({...u,at:u.created,lastLogin:u.last_login}));
    if(d.feedback) feedback=d.feedback.map(f=>({...f,at:f.created,order:f.order_id}));
    if(d.articles) articles=d.articles;
    if(d.pages) pages=d.pages;
    Object.assign(settings,d.settings||{});
    render();
  }catch(e){ toast('اطلاعات سرور خوانده نشد.') }
}
async function openPanel(){
  panel.classList.add('open');
  drawPanel();                 /* چیزی نشان بده تا صفحه خالی نماند */
  try{ await bootReady }catch(_){}   /* حالا معلوم است وصل هستیم یا نه */
  couponsLoaded=false; qLoaded=false;
  drawPanel();
  await pullAdminData();
  drawPanel();
}
$('ptabs').onclick=e=>{const b=e.target.closest('button[data-t]');if(!b)return;
  ptab=b.dataset.t;[...$('ptabs').children].forEach(x=>x.classList.toggle('on',x===b));drawPanel()};
function drawPanel(){
  const mt=$('modeTag');
  if(mt){
    if(!bootDone){ mt.className='mode'; mt.textContent='در حال بررسی اتصال…' }
    else { mt.className='mode '+(ONLINE?'on2':'off2');
      mt.textContent=ONLINE?'متصل به سرور':'حالت محلی — فقط این مرورگر' }
  }
({dash:repDash,prod:repProd,menu:repMenu,orders:repOrders,users:repUsers,blog:repBlog,fb:repFb,qa:repQA,coupon:repCoupon,stats:repStats,rev:repRev,texts:repTexts,set:repSet})[ptab]()}
const C=$('pContent');
const bar=(label,val,max,color)=>`<div class="brow"><span>${esc(label)}</span>
  <span class="btrack"><span class="bfill" style="width:${max?Math.round(val/max*100):0}%;background:${color||'var(--red)'}"></span></span>
  <b>${money(val)}</b></div>`;

/* --- نظرها --- */
let reviews=[], rvLoaded=false;
async function repRev(){
  if(!rvLoaded && ONLINE){
    try{ const d=await req('/api/admin/data',{asAdmin:true}); reviews=d.reviews||[]; rvLoaded=true }catch(e){}
  }
  const when=t=>new Date(t).toLocaleDateString('fa-IR');
  const wait=reviews.filter(r=>!r.published), live=reviews.filter(r=>r.published);
  const row=r=>`<tr>
    <td style="white-space:nowrap">${starsHTML(r.rating)}</td>
    <td>${esc(r.product||'—')}</td>
    <td>${esc(r.body||'—')}</td>
    <td style="white-space:nowrap">${r.buyer?'<span class="rv-buyer">خریدار</span>':'—'}</td>
    <td style="white-space:nowrap">${when(r.created)}</td>
    <td style="white-space:nowrap">
      <button class="mini" data-rv="${r.id}" data-pub="${r.published?0:1}">${r.published?'پنهان کن':'تأیید'}</button>
      <button class="mini del" data-rvdel="${r.id}">حذف</button></td></tr>`;
  C.innerHTML=`
    <div class="box"><h3>نظرها</h3>
      <p class="sub">نظرها بی‌نام‌اند و تا تأیید نکنید روی سایت دیده نمی‌شوند.
        «خریدار» یعنی نظردهنده با حساب خودش وارد بوده و همان کالا را واقعاً خریده.</p>
      ${!ONLINE?'<p class="hint">فقط وقتی به سرور وصل باشید کار می‌کند.</p>':''}</div>
    <div class="box"><h3>در انتظار تأیید (${fa(wait.length)})</h3>
      ${wait.length?`<table><thead><tr><th>امتیاز</th><th>کالا</th><th>متن</th><th></th><th>تاریخ</th><th></th></tr></thead>
        <tbody>${wait.map(row).join('')}</tbody></table>`:'<p class="hint">چیزی در انتظار نیست.</p>'}</div>
    <div class="box"><h3>روی سایت (${fa(live.length)})</h3>
      ${live.length?`<table><thead><tr><th>امتیاز</th><th>کالا</th><th>متن</th><th></th><th>تاریخ</th><th></th></tr></thead>
        <tbody>${live.map(row).join('')}</tbody></table>`:'<p class="hint">هنوز نظری تأیید نشده.</p>'}</div>`;
  C.onclick=async e=>{
    const pub=e.target.closest('[data-rv]'), del=e.target.closest('[data-rvdel]');
    if(!pub&&!del) return;
    try{
      if(del){ if(!confirm('این نظر حذف شود؟')) return;
        await req('/api/admin/reviews',{method:'POST',asAdmin:true,body:{id:+del.dataset.rvdel,delete:1}});
        reviews=reviews.filter(r=>r.id!=del.dataset.rvdel);
      }else{
        const on=+pub.dataset.pub;
        await req('/api/admin/reviews',{method:'POST',asAdmin:true,body:{id:+pub.dataset.rv,published:on}});
        const r=reviews.find(x=>x.id==pub.dataset.rv); if(r) r.published=on;
      }
      repRev(); toast('انجام شد.');
      try{ const d=await req('/api/bootstrap'); settings.ratings=d.settings.ratings||{}; render() }catch(_){}
    }catch(err){ toast(err.message||'انجام نشد') }
  };
}

/* --- نوشته‌ها و دکمه‌ها --- */
function repTexts(){
  const groups = {};
  Object.entries(TX).forEach(([k,[g,label,def]])=>{ (groups[g]=groups[g]||[]).push([k,label,def]) });
  const field = (k,label,def) => {
    const cur = texts[k]!=null ? texts[k] : '';
    const long = def.length > 55;
    const box = long
      ? `<textarea data-txin="${k}" rows="${def.length>160?4:2}" placeholder="${esc(def)}">${esc(cur)}</textarea>`
      : `<input data-txin="${k}" value="${esc(cur)}" placeholder="${esc(def)}">`;
    return `<div class="txrow" data-find="${esc((label+' '+def+' '+cur).toLowerCase())}">
      <label>${esc(label)}</label>
      <div class="txbox">${box}<button class="mini" data-txrst="${k}" title="برگرداندن به حالت اولیه">اولیه</button></div>
      <p class="hint">اکنون روی سایت: <b>${esc(T(k))}</b></p></div>`;
  };
  C.innerHTML = `
  <div class="box"><h3>نوشته‌ها و دکمه‌های سایت</h3>
    <p class="sub">هرکدام را که عوض کنید، همان‌جای سایت عوض می‌شود. خالی بگذارید تا به حالت اولیه برگردد.
      متن‌های بلندِ صفحهٔ اول (تیتر و زیرتیتر) در «تنظیمات» است و مقاله‌ها و صفحه‌ها در «مجله و صفحات».</p>
    <input id="txFind" placeholder="جست‌وجو بین نوشته‌ها…" style="margin-top:10px">
    <div style="display:flex;gap:9px;margin-top:12px;flex-wrap:wrap">
      <button class="btn-main" id="txSave" style="padding:11px 24px">ذخیره</button>
      <button class="mini del" id="txAllRst" style="padding:11px 18px">همه به حالت اولیه</button></div></div>
  ${Object.entries(groups).map(([g,items])=>`
    <div class="box txgrp"><h3>${esc(g)}</h3>${items.map(i=>field(...i)).join('')}</div>`).join('')}`;

  const collect = () => {
    C.querySelectorAll('[data-txin]').forEach(el=>{
      const v = el.value.trim();
      if(v) texts[el.dataset.txin] = v; else delete texts[el.dataset.txin];
    });
  };
  const push = () => {
    saveTexts(); applyTexts(); render(); renderArticles(); updateCart();
    if(ONLINE) req('/api/admin/settings',{method:'POST',asAdmin:true,body:{texts}})
      .catch(()=>toast('روی سرور ذخیره نشد.'));
  };
  $('txSave').onclick = ()=>{ collect(); push(); repTexts(); toast('نوشته‌ها ذخیره شد.') };
  $('txAllRst').onclick = ()=>{
    if(!confirm('همهٔ نوشته‌ها به حالت اولیه برگردد؟')) return;
    texts = {}; push(); repTexts(); toast('همه به حالت اولیه برگشت.');
  };
  C.onclick = e => {
    const r = e.target.closest('[data-txrst]'); if(!r) return;
    collect(); delete texts[r.dataset.txrst]; push(); repTexts();
  };
  $('txFind').oninput = e => {
    const q = e.target.value.trim().toLowerCase();
    C.querySelectorAll('.txrow').forEach(row=>{
      row.hidden = !!q && !row.dataset.find.includes(q);
    });
    C.querySelectorAll('.txgrp').forEach(g=>{
      g.hidden = ![...g.querySelectorAll('.txrow')].some(r=>!r.hidden);
    });
  };
}

/* --- داشبورد و گزارش --- */
/* ---------- سلامت ربات ----------
   ورود مشتری و پرداخت هر دو از ربات می‌گذرند. اگر وب‌هوک بخورد،
   سفارش‌ها بی‌سروصدا می‌خوابند — پس وقتی مشکلی هست، اول چیزی که در
   پنل می‌بینید همین باشد. */
function botHealthBox(){
  const h = settings.botHealth;
  if(!h || !h.pf) return '';
  const NAME = {telegram:'تلگرام', bale:'بله'};
  const bad = Object.entries(h.pf).filter(([,v])=>!v.ok);
  if(!bad.length) return '';
  const when = new Date(h.at).toLocaleString('fa-IR');
  return `<div class="box" style="border:1px solid var(--red);background:#FFF1F4">
    <h3 style="color:var(--red)">ربات مشکل دارد</h3>
    ${bad.map(([k,v])=>`<p style="font-size:13.5px;margin:6px 0">
       <b>${NAME[k]||k}</b> — ${esc(v.why||'جواب نداد')}</p>`).join('')}
    <p class="hint">تا وقتی درست نشده، ورود و پرداختِ مشتری از آن سمت کار نمی‌کند.
      آخرین بررسی: ${esc(when)}</p></div>`;
}

/* وضعیت آخرین پشتیبان.

   پشتیبان هر شب ساخته می‌شود ولی اگر جایی برای فرستادنش نباشد، تا
   دیروز بی‌صدا هیچ‌کاری نمی‌کرد. حالا اگر نرفته باشد، همین بالای
   داشبورد می‌گوید چرا و چه باید کرد. */
function backupBox(){
  const b = settings.backupLast;
  if(!b) return `<div class="box" style="border:1px solid var(--red);background:#FFF1F4">
    <h3 style="color:var(--red)">پشتیبان: هنوز گزارشی نیست</h3>
    <p class="hint">یا هنوز نوبت شبانه نرسیده، یا کار شبانه اصلاً اجرا نشده.
      اگر یک روز کامل گذشته و باز هم این پیام هست، یعنی زمان‌بندی اجرا نمی‌شود.</p></div>`;
  const when = new Date(b.at).toLocaleString('fa-IR');
  if(b.ok) return `<div class="box"><h3>پشتیبان روزانه</h3>
    <p style="font-size:13.5px;margin:6px 0">آخرین بار <b>${esc(when)}</b> فرستاده شد
      — ${fa(Math.round((b.size||0)/1024))} کیلوبایت، به ${fa(b.sentOk||0)} گفتگو.</p></div>`;
  return `<div class="box" style="border:1px solid var(--red);background:#FFF1F4">
    <h3 style="color:var(--red)">پشتیبان فرستاده نشد</h3>
    <p style="font-size:13.5px;margin:6px 0">${esc(b.why||'دلیلش معلوم نیست')}</p>
    <p class="hint">فایل ساخته شد (${fa(Math.round((b.size||0)/1024))} کیلوبایت) ولی به دست کسی نرسید.
      آخرین تلاش: ${esc(when)}</p></div>`;
}

function repDash(){
  const n=orders.length, rev=orders.reduce((s,o)=>s+o.total,0);
  const items=orders.reduce((s,o)=>s+o.items.reduce((a,i)=>a+i.q,0),0);
  const avg=n?rev/n:0;
  const week=Array.from({length:7},(_,i)=>{const d=new Date();d.setDate(d.getDate()-(6-i));d.setHours(0,0,0,0);
    const e=d.getTime()+86400000;
    return{lab:d.toLocaleDateString('fa-IR',{weekday:'short'}),v:orders.filter(o=>o.at>=d.getTime()&&o.at<e).reduce((s,o)=>s+o.total,0)}});
  const wMax=Math.max(1,...week.map(w=>w.v));
  const byCity={},byCat={},byShip={};
  orders.forEach(o=>{byCity[o.city]=(byCity[o.city]||0)+o.total; byShip[o.methodName]=(byShip[o.methodName]||0)+o.total;
    o.items.forEach(i=>byCat[i.c]=(byCat[i.c]||0)+i.pr*i.q)});
  const top={};
  orders.forEach(o=>o.items.forEach(i=>{top[i.n]=(top[i.n]||0)+i.q}));
  const topArr=Object.entries(top).sort((a,b)=>b[1]-a[1]).slice(0,6);
  const avgFb=feedback.length?(feedback.reduce((s,f)=>s+f.rating,0)/feedback.length):0;
  const mx=o=>Math.max(1,...Object.values(o));
  C.innerHTML=`
  ${botHealthBox()}
  ${backupBox()}
  <div class="stats">
    <div class="stat"><b>${fa(n)}</b>سفارش ثبت‌شده</div>
    <div class="stat"><b>${money(rev)}</b>فروش کل</div>
    <div class="stat"><b>${money(avg)}</b>میانگین سبد</div>
    <div class="stat"><b>${fa(items)}</b>تعداد اقلام فروخته‌شده</div>
    <div class="stat"><b>${avgFb?avgFb.toFixed(1).replace(/\d/g,d=>'۰۱۲۳۴۵۶۷۸۹'[d]):'—'}</b>میانگین رضایت ${feedback.length?`<i>${fa(feedback.length)} نظر</i>`:''}</div>
  </div>
  ${n?'':'<div class="rep" style="border-color:var(--red);background:var(--red-2)"><h4>هنوز سفارشی ثبت نشده</h4><p style="font-size:13.5px;color:var(--body)">برای اینکه ببینید گزارش‌ها چطور کار می‌کنند، دادهٔ نمونه بسازید. هر وقت خواستید پاکش کنید.</p><button class="mini" id="seed" style="margin-top:12px;background:var(--red);color:#fff;border-color:var(--red)">ساخت ۲۵ سفارش نمونه</button></div>'}
  <div class="rep"><h4>فروش ۷ روز اخیر</h4><div class="spark">
    ${week.map(w=>`<div style="height:${Math.round(w.v/wMax*100)}%" title="${money(w.v)}"><span>${w.lab}</span></div>`).join('')}
  </div><div style="height:26px"></div></div>
  <div class="rep"><h4>فروش بر اساس شهر</h4>
    ${Object.keys(byCity).length?Object.entries(byCity).sort((a,b)=>b[1]-a[1]).map(([k,v])=>bar(CITY_NAME[k]||k,v,mx(byCity))).join(''):'<p class="empty">داده‌ای نیست.</p>'}</div>
  <div class="rep"><h4>فروش بر اساس دسته‌بندی</h4>
    ${Object.keys(byCat).length?Object.entries(byCat).sort((a,b)=>b[1]-a[1]).map(([k,v])=>bar(catOf(k).name,v,mx(byCat),catOf(k).acc)).join(''):'<p class="empty">داده‌ای نیست.</p>'}</div>
  <div class="rep"><h4>سهم روش‌های ارسال</h4>
    ${Object.keys(byShip).length?Object.entries(byShip).sort((a,b)=>b[1]-a[1]).map(([k,v])=>bar(k,v,mx(byShip),'#FF6A2B')).join(''):'<p class="empty">داده‌ای نیست.</p>'}</div>
  <div class="rep"><h4>پرفروش‌ترین محصولات</h4>
    ${topArr.length?`<table><thead><tr><th>محصول</th><th>تعداد فروش</th></tr></thead><tbody>
      ${topArr.map(([k,v])=>`<tr><td>${esc(k)}</td><td>${fa(v)} عدد</td></tr>`).join('')}</tbody></table>`:'<p class="empty">داده‌ای نیست.</p>'}</div>`;
  if($('seed'))$('seed').onclick=seed;
}
function seed(){
  const cities=['tehran','tehran','tehran','karaj','mashhad','isfahan','shiraz','other'];
  for(let i=0;i<25;i++){
    const city=cities[Math.floor(Math.random()*cities.length)];
    const opts=availableMethods(city), pick=opts[Math.floor(Math.random()*opts.length)];
    const its=[];let goods=0;
    for(let j=0;j<1+Math.floor(Math.random()*3);j++){
      const p=products[Math.floor(Math.random()*products.length)], q=1+Math.floor(Math.random()*2);
      its.push({id:p.id,n:p.n,c:p.c,pr:p.pr,q}); goods+=p.pr*q;
    }
    const at=Date.now()-Math.floor(Math.random()*7)*86400000-Math.floor(Math.random()*8e7);
    orders.push({id:'S'+(at+i).toString().slice(-8),at,name:'مشتری نمونه',phone:'09120000000',city,
      address:'نشانی نمونه',postal:'1234567890',note:'',pin:null,method:pick.m.id,methodName:pick.m.name,
      ship:pick.cost,items:its,goods,total:goods+pick.cost,status:'تحویل شده'});
    if(Math.random()>.45) feedback.push({at,rating:3+Math.floor(Math.random()*3),
      text:['ارسال سریع بود','بسته‌بندی واقعاً محرمانه بود','قیمت مناسب','کاش تنوع بیشتری داشت',''][Math.floor(Math.random()*5)],order:'',city});
  }
  saveOrders();saveFb();repDash();toast('دادهٔ نمونه ساخته شد.');
}

/* --- محصولات --- */
function repProd(){
  C.innerHTML=`<div style="display:flex;gap:9px;margin-bottom:16px;flex-wrap:wrap">
      <button class="mini" id="addNew" style="background:var(--red);color:#fff;border-color:var(--red)">+ محصول جدید</button></div>
    <div id="editorSlot"></div>
    <table><thead><tr><th>عکس</th><th>نام</th><th>برند</th><th>دسته</th><th>قیمت</th><th>برچسب</th><th></th></tr></thead>
    <tbody id="adminBody">${products.map(p=>`<tr>
      <td>${p.img?`<img src="${esc(p.img)}" alt="">`:`<span class="ph"></span>`}</td>
      <td>${esc(p.n)}</td><td>${esc(p.b)}</td><td>${esc(catOf(p.c).name)}</td>
      <td>${money(p.pr)}</td><td>${esc(p.tag)||'—'}</td>
      <td style="white-space:nowrap"><button class="mini" data-edit="${p.id}">ویرایش</button>
      <button class="mini del" data-del="${p.id}">حذف</button></td></tr>`).join('')}</tbody></table>`;
  $('addNew').onclick=()=>editor(null);
  $('adminBody').onclick=e=>{
    const ed=e.target.closest('[data-edit]'),dl=e.target.closest('[data-del]');
    if(ed)editor(products.find(p=>p.id===ed.dataset.edit));
    if(dl){const p=products.find(x=>x.id===dl.dataset.del);
      if(confirm(`«${p.n}» حذف شود؟`)){products=products.filter(x=>x.id!==p.id);save();repProd();render();updateCart();
        if(ONLINE) req('/api/admin/products/'+p.id,{method:'DELETE',asAdmin:true}).catch(()=>{});
        toast('حذف شد.')}}};
}
function editor(p){
  const isNew=!p;
  p=p||{id:'',n:'',b:'',pr:'',old:0,d:'',c:cats[0].id,tag:'',img:''};
  $('editorSlot').innerHTML=`<div class="box">
    <h3>${isNew?'محصول جدید':'ویرایش محصول'}</h3>
    <div class="f2">
      <div><label>نام محصول</label><input id="f_n" value="${esc(p.n)}"></div>
      <div><label>برند</label><input id="f_b" value="${esc(p.b)}"></div>
      <div><label>قیمت (تومان)</label><input id="f_pr" type="number" value="${p.pr}"></div>
      <div><label>قیمت قبل از تخفیف (۰ = ندارد)</label><input id="f_old" type="number" value="${p.old||0}"></div>
      <div><label>دسته‌بندی</label><select id="f_c">${cats.map(c=>`<option value="${c.id}" ${c.id===p.c?'selected':''}>${esc(c.name)}</option>`).join('')}</select></div>
      <div><label>برچسب</label><input id="f_tag" value="${esc(p.tag)}" placeholder="مثلاً پرفروش"></div>
      <div><label>موجودی انبار</label><input id="f_stock" type="number" value="${p.stock===undefined?40:p.stock}"></div>
      <div><label>تعداد در بسته</label><input id="f_count" value="${esc(p.count||'')}" placeholder="۱۲ عددی"></div>
      <div><label>سایز</label><input id="f_size" value="${esc(p.size||'')}" placeholder="استاندارد ۵۲ میلی‌متر"></div>
      <div><label>ضخامت</label><input id="f_th" value="${esc(p.thickness||'')}" placeholder="۰٫۰۶ میلی‌متر"></div>
      <div><label>جنس</label><input id="f_mat" value="${esc(p.material||'')}" placeholder="لاتکس طبیعی"></div>
      <div><label>روان‌کننده</label><input id="f_lube" value="${esc(p.lube||'')}" placeholder="سیلیکونی"></div>
      <div class="full"><label>توضیح کوتاه</label><textarea id="f_d">${esc(p.d)}</textarea></div>
      <div class="full"><label>عکس محصول</label>
        <input id="f_img" placeholder="آدرس عکس یا خالی" value="${/^data:/.test(p.img||'')?'':esc(p.img)}">
        <p class="hint">یا فایل از دستگاه خودتان — هر اندازه‌ای باشد خودش کوچک می‌شود:</p>
        <input type="file" id="f_file" accept="image/*" style="margin-top:6px;padding:8px">
        <p class="hint" id="f_hint"></p>
        <img class="preview" id="f_prev" src="${esc(p.img)}" alt="" onerror="this.removeAttribute('src')"></div>
    </div>
    <div style="display:flex;gap:10px;margin-top:18px">
      <button class="btn-main" id="f_save" style="padding:12px 28px">ذخیره</button>
      <button class="mini" id="f_cancel" style="padding:12px 22px">انصراف</button></div></div>`;
  $('editorSlot').scrollIntoView({behavior:'smooth',block:'start'});
  const img=$('f_img'),prev=$('f_prev');
  /* دادهٔ خود عکس در یک متغیر می‌ماند، نه داخل ورودی متنی. */
  let picked = /^data:/.test(p.img||'') ? p.img : '';
  img.oninput=()=>{ picked=''; prev.src=img.value };
  const imgHint=$('f_hint');
  $('f_file').onchange=async e=>{
    const f=e.target.files[0]; if(!f) return;
    imgHint.textContent='در حال آماده‌سازی عکس…';
    try{
      const out=await squareImage(f);
      picked=out.url; img.value=''; prev.src=out.url;
      imgHint.textContent=`آماده شد — از ${fa(Math.round(f.size/1024))} به ${fa(out.kb)} کیلوبایت`;
    }catch(err){ imgHint.textContent=err.message; toast(err.message) }
    e.target.value='';
  };
  $('f_cancel').onclick=()=>$('editorSlot').innerHTML='';
  $('f_save').onclick=()=>{
    const v=id=>$(id).value.trim();
    if(!v('f_n')||!v('f_pr')){toast('نام و قیمت الزامی است.');return}
    const data={n:v('f_n'),b:v('f_b'),pr:+v('f_pr'),old:+v('f_old')||0,d:v('f_d'),c:v('f_c'),
      tag:v('f_tag'),img:picked||v('f_img'),stock:+v('f_stock')||0,count:v('f_count'),size:v('f_size'),
      thickness:v('f_th'),material:v('f_mat'),lube:v('f_lube')};
    let saved;
    if(isNew){ saved={id:uid(),...data}; products.push(saved) }
    else { saved=Object.assign(products.find(x=>x.id===p.id),data) }
    save();repProd();render();updateCart();toast('ذخیره شد.');
    if(ONLINE) req('/api/admin/products',{method:'POST',asAdmin:true,body:saved}).catch(()=>toast('روی سرور ذخیره نشد.'));
  };
}

/* --- منو و دسته‌ها --- */
function repMenu(){
  C.innerHTML=`
  <div class="box"><h3>منوی بالای سایت</h3>
    <p class="sub">با فلش‌ها جابه‌جا کنید، متن و لینک را همین‌جا ویرایش کنید. زیرمنو باعث می‌شود منو کشویی شود.</p>
    <div id="menuList"></div>
    <button class="mini" id="addMenu" style="margin-top:12px;background:var(--red);color:#fff;border-color:var(--red)">+ افزودن گزینهٔ منو</button>
  </div>
  <div class="box"><h3>دسته‌بندی محصولات</h3>
    <p class="sub">هر دسته یک ردیف در صفحهٔ اصلی می‌سازد. رنگ دسته روی برچسب، قیمت و دکمه‌ها اثر می‌گذارد.</p>
    <div id="catList"></div>
    <button class="mini" id="addCat" style="margin-top:12px;background:var(--red);color:#fff;border-color:var(--red)">+ افزودن دسته</button>
  </div>`;
  paintMenuList(); paintCatList();
  $('addMenu').onclick=()=>{menu.push({id:uid(),label:'گزینهٔ جدید',href:'#',kids:[]});saveMenu();paintMenuList();renderMenu()};
  $('addCat').onclick=()=>{
    const id='c'+Math.random().toString(36).slice(2,7);
    cats.push({id,name:'دستهٔ جدید',sub:'توضیح کوتاه',acc:'#E0164B',tint:'#FFE6EC'});
    saveCats();paintCatList();render();toast('دسته اضافه شد.')};
}
function paintMenuList(){
  $('menuList').innerHTML=menu.map((m,i)=>`
    <div class="mrow" data-i="${i}">
      <div class="mv"><button data-up="${i}" ${i===0?'disabled':''}>↑</button><button data-dn="${i}" ${i===menu.length-1?'disabled':''}>↓</button></div>
      <input data-lab="${i}" value="${esc(m.label)}" style="flex:1.2" placeholder="عنوان">
      <input data-href="${i}" value="${esc(m.href)}" style="flex:1" placeholder="#c-delay">
      <button class="mini" data-kid="${i}">+ زیرمنو</button>
      <button class="mini del" data-rm="${i}">حذف</button>
    </div>
    ${(m.kids||[]).map((k,j)=>`<div class="mrow subrow" >
      <input data-klab="${i}-${j}" value="${esc(k.label)}" style="flex:1.2" placeholder="عنوان زیرمنو">
      <input data-khref="${i}-${j}" value="${esc(k.href)}" style="flex:1" placeholder="#c-dot">
      <button class="mini del" data-krm="${i}-${j}">حذف</button></div>`).join('')}`).join('');
  const L=$('menuList');
  L.oninput=e=>{
    const t=e.target;
    if(t.dataset.lab!==undefined)menu[+t.dataset.lab].label=t.value;
    if(t.dataset.href!==undefined)menu[+t.dataset.href].href=t.value;
    if(t.dataset.klab){const[i,j]=t.dataset.klab.split('-').map(Number);menu[i].kids[j].label=t.value}
    if(t.dataset.khref){const[i,j]=t.dataset.khref.split('-').map(Number);menu[i].kids[j].href=t.value}
    saveMenu();renderMenu();
  };
  L.onclick=e=>{
    const b=e.target.closest('button');if(!b)return;
    const d=b.dataset;
    if(d.up!==undefined){const i=+d.up;[menu[i-1],menu[i]]=[menu[i],menu[i-1]]}
    else if(d.dn!==undefined){const i=+d.dn;[menu[i+1],menu[i]]=[menu[i],menu[i+1]]}
    else if(d.rm!==undefined){if(!confirm('این گزینهٔ منو حذف شود؟'))return;menu.splice(+d.rm,1)}
    else if(d.kid!==undefined){menu[+d.kid].kids=menu[+d.kid].kids||[];menu[+d.kid].kids.push({id:uid(),label:'زیرمنو',href:'#'})}
    else if(d.krm){const[i,j]=d.krm.split('-').map(Number);menu[i].kids.splice(j,1)}
    else return;
    saveMenu();paintMenuList();renderMenu();
  };
}
function paintCatList(){
  $('catList').innerHTML=cats.map((c,i)=>`
    <div class="mrow">
      <div class="mv"><button data-cup="${i}" ${i===0?'disabled':''}>↑</button><button data-cdn="${i}" ${i===cats.length-1?'disabled':''}>↓</button></div>
      <input data-cn="${i}" value="${esc(c.name)}" style="flex:1.1" placeholder="نام دسته">
      <input data-cs="${i}" value="${esc(c.sub)}" style="flex:1.3" placeholder="توضیح کوتاه">
      <input type="color" data-cc="${i}" value="${c.acc}" style="width:46px;padding:3px;flex:none">
      <span class="hint" style="margin:0">${fa(products.filter(p=>p.c===c.id).length)} کالا</span>
      <button class="mini del" data-crm="${i}">حذف</button>
    </div>`).join('');
  const L=$('catList');
  L.oninput=e=>{const t=e.target;
    if(t.dataset.cn!==undefined)cats[+t.dataset.cn].name=t.value;
    if(t.dataset.cs!==undefined)cats[+t.dataset.cs].sub=t.value;
    if(t.dataset.cc!==undefined){const c=cats[+t.dataset.cc];c.acc=t.value;c.tint=t.value+'1F'}
    saveCats();render()};
  L.onclick=e=>{const b=e.target.closest('button');if(!b)return;const d=b.dataset;
    if(d.cup!==undefined){const i=+d.cup;[cats[i-1],cats[i]]=[cats[i],cats[i-1]]}
    else if(d.cdn!==undefined){const i=+d.cdn;[cats[i+1],cats[i]]=[cats[i],cats[i+1]]}
    else if(d.crm!==undefined){const i=+d.crm, n=products.filter(p=>p.c===cats[i].id).length;
      if(n&&!confirm(`${fa(n)} محصول در این دسته هست و بدون دسته می‌ماند. حذف شود؟`))return;
      if(!n&&!confirm('این دسته حذف شود؟'))return; cats.splice(i,1)}
    else return;
    saveCats();paintCatList();render()};
}

/* --- سفارش‌ها --- */
/* برچسب ارسال.
   این کاغذ روی بسته می‌چسبد و دست آدم‌های زیادی می‌گردد، پس فقط چیزی
   رویش می‌آید که پیک برای رساندن بسته لازم دارد:
   گیرنده، تلفن، نشانی، و مبلغی که باید بگیرد.

   عمداً روی برچسب نمی‌آید: نام فروشگاه، لوگو، شعار، آدرس سایت، و
   مهم‌تر از همه نام کالاها. اگر این‌ها بیایند، هر کسی که بسته را
   جابه‌جا می‌کند می‌فهمد داخلش چیست — و کل قول «بسته‌بندی بی‌نشان»
   بی‌معنی می‌شود. */
/* فاکتور فروش — داخل بسته گذاشته می‌شود، نه رویش.
   چون مشتری خودش خواسته و کسی جز او بازش نمی‌کند، اینجا نام کالاها
   و نام فروشگاه می‌آید. برچسب بیرونی همچنان چیزی لو نمی‌دهد. */
function printInvoice(o){
  const items=(o.items||[]);
  const goods=items.reduce((s,i)=>s+(+i.pr||0)*(+i.q||0),0);
  const ship=(+o.ship||0);
  const rows=items.map((i,n)=>`<tr>
      <td class="c">${fa(n+1)}</td>
      <td>${esc(i.n)}</td>
      <td class="c">${fa(i.q)}</td>
      <td class="l">${money(i.pr)}</td>
      <td class="l">${money((+i.pr||0)*(+i.q||0))}</td></tr>`).join('');
  const html=`<!doctype html><html lang="fa" dir="rtl"><head><meta charset="utf-8">
<title>فاکتور ${esc(faN(o.invoice||o.id))}</title>
<style>@font-face{font-family:Vazirmatn;font-style:normal;font-weight:400;font-display:swap;
  src:url(/f/Vazirmatn-Regular.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:500;font-display:swap;
  src:url(/f/Vazirmatn-Medium.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:600;font-display:swap;
  src:url(/f/Vazirmatn-SemiBold.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:700;font-display:swap;
  src:url(/f/Vazirmatn-Bold.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:800;font-display:swap;
  src:url(/f/Vazirmatn-ExtraBold.woff2) format("woff2")}</style>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Vazirmatn,Tahoma,system-ui,sans-serif;color:#0B0B0C;padding:9mm 8mm;
     font-size:8.4pt;line-height:1.6;-webkit-font-smoothing:antialiased;font-variant-numeric:tabular-nums}
.hd{display:flex;justify-content:space-between;align-items:flex-start;
    border-bottom:1.5pt solid #0B0B0C;padding-bottom:7px;margin-bottom:11px}
.shop{font-size:16pt;font-weight:800;letter-spacing:-.5px}
.sub{font-size:7.6pt;color:#6B6B73;margin-top:1px}
.ttl{text-align:left}
.ttl b{font-size:9pt;display:block}
.ttl .no{font-size:12.5pt;font-weight:800;direction:ltr;letter-spacing:.8px}
.ttl .dt{font-size:7.6pt;color:#6B6B73}
.who{border:1pt solid #C9C9D0;border-radius:8px;padding:8px 11px;margin-bottom:10px}
.cap{font-size:7pt;font-weight:800;color:#8A8A92;letter-spacing:1.2px;margin-bottom:3px}
.who .nm{font-size:10.5pt;font-weight:700}
.who .ln{font-size:8.4pt;margin-top:2px}
table{width:100%;border-collapse:collapse}
th,td{border:.8pt solid #C9C9D0;padding:5px 7px}
th{background:#F3F3F6;font-size:7.6pt;font-weight:800;color:#3A3A42}
td.c{text-align:center;width:32px}td.l{text-align:left;white-space:nowrap}
tfoot td{border:none;padding:4px 7px}
tfoot .k{text-align:left;color:#55555E}
tfoot .v{text-align:left;font-weight:700;white-space:nowrap;width:112px}
tfoot .tot .k,tfoot .tot .v{font-size:10.5pt;font-weight:800;border-top:1.5pt solid #0B0B0C;padding-top:7px}
.pay{margin-top:10px;border:1.2pt solid #0B0B0C;border-radius:8px;padding:7px 11px;
     display:flex;justify-content:space-between;font-size:9pt;font-weight:700}
.ft{margin-top:13px;padding-top:7px;border-top:.8pt solid #E6E6EB;
    font-size:7.4pt;color:#8A8A92;text-align:center;line-height:1.7}
@page{size:A5;margin:0}
@media print{th{background:#F3F3F6 !important;-webkit-print-color-adjust:exact;print-color-adjust:exact}}
</style></head><body>

<div class="hd">
  <div><div class="shop">${esc(settings.shopName||'سِنسا')}</div>
       <div class="sub">فاکتور فروش</div></div>
  <div class="ttl"><b>شمارهٔ فاکتور</b>
    <div class="no">${esc(faN(o.invoice||o.id))}</div>
    <div class="dt">${new Date(o.created||o.at).toLocaleDateString('fa-IR')}</div></div>
</div>

<div class="who">
  <div class="cap">خریدار</div>
  <div class="nm">${esc(o.name||'—')}</div>
  <div class="ln" dir="ltr" style="text-align:right">${faN(o.phone||'')}</div>
  <div class="ln">${esc(CITY_NAME[o.city]||o.city||'')}${o.address?' — '+esc(o.address):''}</div>
  ${o.postal?`<div class="ln">کد پستی: ${faN(o.postal)}</div>`:''}
</div>

<table>
  <thead><tr><th>ردیف</th><th>شرح کالا</th><th>تعداد</th><th>قیمت واحد</th><th>مبلغ</th></tr></thead>
  <tbody>${rows||'<tr><td colspan="5" style="text-align:center">—</td></tr>'}</tbody>
  <tfoot>
    <tr><td colspan="3"></td><td class="k">جمع کالاها</td><td class="v">${money(goods)}</td></tr>
    <tr><td colspan="3"></td><td class="k">هزینهٔ ارسال (${esc(o.method_name||o.methodName||'—')})</td>
        <td class="v">${ship?money(ship):'رایگان'}</td></tr>
    <tr class="tot"><td colspan="3"></td><td class="k">مبلغ کل</td><td class="v">${money(o.total)}</td></tr>
  </tfoot>
</table>

<div class="pay">
  <span>وضعیت پرداخت</span>
  <span>${o.paid?'پرداخت شده':'پرداخت نشده — '+money(o.total)}</span>
</div>

<div class="ft">این فاکتور به درخواست خریدار صادر شده است.<br>
از خرید شما سپاسگزاریم.</div>
</body></html>`;
  printSheet(html);
}

/* چاپ در یک قاب پنهان — تا مسدودکنندهٔ پنجره‌ها جلویش را نگیرد،
   و تا وقتی فونت نیامده چاپ شروع نشود. */
function printSheet(html){
  const fr=document.createElement('iframe');
  fr.style.cssText='position:fixed;right:-10000px;top:0;width:0;height:0;border:0';
  document.body.appendChild(fr);
  fr.onload=()=>{
    const w=fr.contentWindow;
    const go=()=>{ try{ w.focus(); w.print() }catch(e){ toast('چاپ ممکن نشد.') }
                   setTimeout(()=>fr.remove(), 60000) };
    (w.document.fonts ? w.document.fonts.ready : Promise.resolve())
      .then(()=>setTimeout(go,150)).catch(()=>go());
  };
  fr.srcdoc=html;
}

function printLabel(o){
  const due = o.paid ? 0 : o.total;
  const html=`<!doctype html><html lang="fa" dir="rtl"><head><meta charset="utf-8">
<title>${esc(faN(o.invoice||o.id))}</title>
<style>@font-face{font-family:Vazirmatn;font-style:normal;font-weight:400;font-display:swap;
  src:url(/f/Vazirmatn-Regular.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:500;font-display:swap;
  src:url(/f/Vazirmatn-Medium.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:600;font-display:swap;
  src:url(/f/Vazirmatn-SemiBold.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:700;font-display:swap;
  src:url(/f/Vazirmatn-Bold.woff2) format("woff2")}
@font-face{font-family:Vazirmatn;font-style:normal;font-weight:800;font-display:swap;
  src:url(/f/Vazirmatn-ExtraBold.woff2) format("woff2")}</style>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Vazirmatn,Tahoma,system-ui,sans-serif;color:#0B0B0C;padding:11mm 10mm;
     -webkit-font-smoothing:antialiased;font-variant-numeric:tabular-nums}

.card{border:1.5pt solid #0B0B0C;border-radius:14px;overflow:hidden}
.sec{padding:15px 20px}
.sec + .sec{border-top:1pt solid #C9C9D0}

.hd{display:flex;justify-content:space-between;align-items:baseline;padding:11px 20px 10px}
.code{font-size:11.5pt;font-weight:800;color:#0B0B0C;direction:ltr;letter-spacing:1.2px}
.date{font-size:10pt;color:#8A8A92}

.cap{font-size:9pt;font-weight:800;color:#8A8A92;letter-spacing:1.6px;margin-bottom:8px}
.nm{font-size:27pt;font-weight:800;letter-spacing:-.7px;line-height:1.2}
.ph{font-size:22pt;font-weight:700;direction:ltr;letter-spacing:3px;margin-top:7px}
.rule{height:1pt;background:#E6E6EB;margin:14px 0 13px}
.ad{font-size:15pt;line-height:1.85;font-weight:500}
.pc{font-size:12.5pt;color:#55555E;margin-top:10px;direction:ltr;letter-spacing:1.4px}

.due{text-align:center;padding:16px 20px}
.due .t{font-size:10pt;font-weight:800;color:#8A8A92;letter-spacing:1.4px}
.due .n{font-size:29pt;font-weight:800;letter-spacing:-.8px;margin-top:5px;line-height:1.1}
.due.ok .n{font-size:15pt;font-weight:700;color:#3A3A42;letter-spacing:0}

.note{font-size:13pt;line-height:1.8}

@page{size:A5;margin:0}
</style></head><body>
<div class="card">

  <div class="hd">
    <div class="code">${esc(faN(o.invoice||o.id))}</div>
    <div class="date">${new Date(o.created||o.at).toLocaleDateString('fa-IR')}</div>
  </div>

  <div class="sec" style="border-top:1pt solid #C9C9D0">
    <div class="cap">گیرنده</div>
    <div class="nm">${esc(o.name||'—')}</div>
    <div class="ph">${faN(o.phone||'')}</div>
    <div class="rule"></div>
    <div class="ad">${esc(CITY_NAME[o.city]||o.city||'')}${o.address?' — '+esc(o.address):''}</div>
    ${o.postal?`<div class="pc">کد پستی &nbsp;${faN(o.postal)}</div>`:''}
  </div>

  <div class="sec due ${due?'':'ok'}">
    ${due
      ? `<div class="t">مبلغ قابل دریافت از گیرنده</div><div class="n">${money(due)}</div>`
      : `<div class="n">پرداخت شده — وجهی دریافت نشود</div>`}
  </div>

  ${o.note?`<div class="sec"><div class="cap">توضیح تحویل</div><div class="note">${esc(o.note)}</div></div>`:''}

</div>
</body></html>`;

  printSheet(html);
}

function repOrders(){
  const list=[...orders].sort((a,b)=>(b.created||b.at)-(a.created||a.at));
  const counts={};
  STATUS.forEach(st=>counts[st]=list.filter(o=>o.status===st).length);
  C.innerHTML=`<div class="stats">
      ${STATUS.map(st=>`<div class="stat"><b>${fa(counts[st])}</b>${st}</div>`).join('')}
    </div>
    <div style="display:flex;gap:9px;margin-bottom:14px;flex-wrap:wrap">
      <button class="mini" id="xl2" style="background:#166534;color:#fff;border-color:#166534">خروجی اکسل</button>
      <button class="mini" id="csv">خروجی CSV</button>
      <button class="mini del" id="clearO">پاک کردن همهٔ سفارش‌ها</button></div>
    ${list.length?`<table><thead><tr><th>شمارهٔ فاکتور</th><th>تاریخ</th><th>مشتری</th><th>شهر</th>
      <th>ارسال</th><th>مبلغ</th><th>پرداخت</th><th>وضعیت</th><th>کد رهگیری پستی</th><th>چاپ</th></tr></thead>
    <tbody>${list.map(o=>`<tr>
      <td><b>${esc(faN(o.invoice||o.id))}</b><br><small style="color:var(--body)">${faN(o.id)}</small></td>
      <td>${new Date(o.created||o.at).toLocaleDateString('fa-IR')}</td>
      <td>${esc(o.name)}<br><small style="color:var(--body);direction:ltr;display:inline-block">${faN(o.phone)}</small></td>
      <td>${CITY_NAME[o.city]||o.city}</td><td>${esc(o.method_name||o.methodName||'')}</td>
      <td>${money(o.total)}</td>
      <td>${o.paid
        ? `<span class="paid-badge">${(o.pay_method||o.payMethod)==='card'?'کارت‌به‌کارت ✓':'آنلاین ✓'}</span>`
        : `<button class="mini" data-mark="${o.id}" style="border-color:#16A34A;color:#166534">تأیید پرداخت</button>`}</td>
      <td><select data-ost="${o.id}" style="padding:6px 9px;font-size:12.5px;border-radius:9px">
        ${STATUS.map(st=>`<option ${((o.status||'ثبت شده')===st)?'selected':''}>${st}</option>`).join('')}
      </select></td>
      <td><input data-otr="${o.id}" value="${esc(o.tracking||'')}" placeholder="اختیاری"
        style="padding:6px 9px;font-size:12.5px;width:130px;direction:ltr"></td>
      <td style="white-space:nowrap">
        <button class="mini" data-print="${o.id}">🖨 برچسب</button>
        <button class="mini" data-inv="${o.id}" title="${o.wantsInvoice?'مشتری فاکتور خواسته':'مشتری فاکتور نخواسته'}"
          style="margin-inline-start:5px${o.wantsInvoice?';border-color:#16A34A;color:#166534;font-weight:800':''}"
          >🧾 فاکتور${o.wantsInvoice?' ●':''}</button></td></tr>`).join('')}
    </tbody></table>`:'<p class="empty">هنوز سفارشی ثبت نشده است.</p>'}`;
  $('xl2').onclick=exportXLSX;
  $('csv').onclick=()=>{
    const rows=[['کد','تاریخ','نام','موبایل','شهر','نشانی','کدپستی','روش ارسال','هزینه ارسال','مبلغ کل','وضعیت']]
      .concat(list.map(o=>[o.id,new Date(o.created||o.at).toLocaleDateString('fa-IR'),o.name,o.phone,
        CITY_NAME[o.city]||o.city,o.address,o.postal,o.method_name||o.methodName,o.ship,o.total,o.status]));
    const csv='\uFEFF'+rows.map(r=>r.map(c=>`"${String(c).replace(/"/g,'""')}"`).join(',')).join('\n');
    const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));
    a.download='sensa-orders.csv';a.click()};
  $('clearO').onclick=()=>{if(confirm('همهٔ سفارش‌ها پاک شود؟')){orders=[];saveOrders();repOrders();toast('پاک شد.')}};
  C.querySelectorAll('[data-ost]').forEach(sel=>sel.onchange=async()=>{
    const o=orders.find(x=>x.id===sel.dataset.ost); if(!o)return;
    o.status=sel.value; saveOrders();
    if(ONLINE){ try{ await req('/api/admin/orders/'+o.id,{method:'PATCH',asAdmin:true,body:{status:o.status}}) }catch(e){} }
    toast('وضعیت به «'+o.status+'» تغییر کرد.');
  });
  C.querySelectorAll('[data-print]').forEach(b=>b.onclick=()=>{
    const o=orders.find(x=>x.id===b.dataset.print); if(o) printLabel(o) });
  C.querySelectorAll('[data-inv]').forEach(b=>b.onclick=()=>{
    const o=orders.find(x=>x.id===b.dataset.inv); if(o) printInvoice(o) });
  C.querySelectorAll('[data-mark]').forEach(b=>b.onclick=async()=>{
    const o=orders.find(x=>x.id===b.dataset.mark); if(!o)return;
    if(!confirm(`پرداخت سفارش ${o.id} به مبلغ ${money(o.total)} دریافت شد؟`))return;
    o.paid=1; if(o.status==='در انتظار پرداخت') o.status='ثبت شده';
    saveOrders();
    if(ONLINE){ try{ await req('/api/admin/orders/'+o.id,{method:'PATCH',asAdmin:true,
      body:{paid:1,status:o.status}}) }catch(e){} }
    repOrders(); toast('پرداخت تأیید شد.');
  });
  C.querySelectorAll('[data-otr]').forEach(inp=>inp.onchange=async()=>{
    const o=orders.find(x=>x.id===inp.dataset.otr); if(!o)return;
    o.tracking=inp.value.trim(); saveOrders();
    if(ONLINE){ try{ await req('/api/admin/orders/'+o.id,{method:'PATCH',asAdmin:true,body:{tracking:o.tracking}}) }catch(e){} }
    toast('کد رهگیری ذخیره شد.');
  });
}

/* --- کاربران --- */
function repUsers(){
  const list=[...users].map(u=>{
    const mine=orders.filter(o=>o.phone===u.phone);
    return {...u, n:mine.length, sum:mine.reduce((t,o)=>t+o.total,0),
            last:mine.length?Math.max(...mine.map(o=>o.at)):u.lastLogin||u.at};
  }).sort((a,b)=>b.last-a.last);
  const buyers=list.filter(u=>u.n>0);
  const rev=list.reduce((t,u)=>t+u.sum,0);
  C.innerHTML=`
    <div class="stats">
      <div class="stat"><b>${fa(list.length)}</b>کاربر ثبت‌نام‌کرده</div>
      <div class="stat"><b>${fa(buyers.length)}</b>کاربر خریدکرده</div>
      <div class="stat"><b>${fa(list.length-buyers.length)}</b>ثبت‌نام بدون خرید</div>
      <div class="stat"><b>${money(buyers.length?rev/buyers.length:0)}</b>میانگین خرید هر کاربر</div>
    </div>
    <div style="display:flex;gap:9px;margin-bottom:14px;flex-wrap:wrap">
      <button class="mini" id="uxl" style="background:#166534;color:#fff;border-color:#166534">خروجی اکسل کاربران</button>
      <button class="mini" id="uPhones">کپی همهٔ شماره‌ها</button>
      <button class="mini del" id="uClear">پاک کردن همهٔ کاربران</button>
    </div>
    ${list.length?`<table><thead><tr><th>نام</th><th>موبایل</th><th>تاریخ ثبت‌نام</th><th>شهر</th>
      <th>تعداد سفارش</th><th>مجموع خرید</th><th>آخرین فعالیت</th><th></th></tr></thead><tbody>
      ${list.map(u=>`<tr>
        <td>${esc(u.name)}</td><td style="direction:ltr;text-align:right">${faN(u.phone)}</td>
        <td>${new Date(u.at).toLocaleDateString('fa-IR')}</td>
        <td>${CITY_NAME[u.city]||'—'}</td><td>${fa(u.n)}</td><td>${money(u.sum)}</td>
        <td>${new Date(u.last).toLocaleDateString('fa-IR')}</td>
        <td><button class="mini del" data-urm="${u.phone}">حذف</button></td></tr>`).join('')}
      </tbody></table>`:'<p class="empty">هنوز کاربری ثبت‌نام نکرده است.</p>'}
    <div class="box" style="margin-top:18px"><h3>سرویس پیامک</h3>
      <p class="sub">الان کد تأیید داخل خود صفحه به کاربر نشان داده می‌شود (حالت آزمایشی). برای ارسال واقعی پیامک،
      در فایل تابع <code style="background:var(--soft);padding:2px 7px;border-radius:6px">sendOTP</code> را پیدا کنید؛
      نمونهٔ کد اتصال همان‌جا نوشته شده. کلید سرویس باید روی سرور خودتان بماند، نه داخل این فایل.</p></div>`;
  if($('uxl'))$('uxl').onclick=exportXLSX;
  if($('uPhones'))$('uPhones').onclick=()=>{
    const t=list.map(u=>u.phone).join('\n');
    navigator.clipboard?.writeText(t).then(()=>toast('شماره‌ها کپی شد.'),()=>toast('کپی نشد.'))};
  if($('uClear'))$('uClear').onclick=()=>{
    if(confirm('همهٔ کاربران پاک شوند؟ سفارش‌ها دست‌نخورده می‌مانند.')){
      const gone=users.map(u=>u.phone);
      users=[];saveUsers();store.del('sensa_user');paintAcctBtn();repUsers();
      if(ONLINE) Promise.all(gone.map(ph=>
        req('/api/admin/users/'+encodeURIComponent(ph),{method:'DELETE',asAdmin:true}).catch(()=>null)))
        .then(()=>toast('پاک شد.'));
      else toast('پاک شد.')}};
  C.querySelectorAll('[data-urm]').forEach(b=>b.onclick=()=>{
    if(confirm('این کاربر حذف شود؟')){
      const ph=b.dataset.urm;
      users=users.filter(u=>u.phone!==ph);saveUsers();repUsers();
      if(ONLINE) req('/api/admin/users/'+encodeURIComponent(ph),{method:'DELETE',asAdmin:true})
        .catch(()=>toast('روی سرور حذف نشد.'))}});
}


/* --- مجله و صفحات --- */
function repBlog(){
  C.innerHTML=`
  <div class="box"><h3>مقاله‌های مجله</h3>
    <p class="sub">این مطلب‌ها هم به مشتری کمک می‌کنند و هم از گوگل بازدیدکنندهٔ رایگان می‌آورند.</p>
    <button class="mini" id="addArt" style="background:var(--red);color:#fff;border-color:var(--red);margin-bottom:12px">+ مقالهٔ جدید</button>
    <div id="artList"></div><div id="artEd"></div></div>
  <div class="box"><h3>صفحات قانونی</h3>
    <p class="sub">این سه صفحه قانوناً لازم‌اند و مشتری هم قبل از خرید سراغشان می‌آید. حتماً اطلاعات واقعی کسب‌وکارتان را جایگزین کنید.</p>
    <div id="pageList"></div><div id="pageEd"></div></div>`;
  paintArts(); paintPages();
  $('addArt').onclick=()=>artEditor(null);
}
function allArticles(){ return articles.length?articles:LOCAL_ARTICLES }
function paintArts(){
  $('artList').innerHTML=allArticles().map((a,i)=>`
    <div class="mrow"><span style="flex:1;font-weight:600;font-size:13.5px">${esc(a.title)}</span>
      <span class="hint" style="margin:0">${new Date(a.created||Date.now()).toLocaleDateString('fa-IR')}</span>
      <button class="mini" data-aed="${i}">ویرایش</button>
      <button class="mini del" data-arm="${i}">حذف</button></div>`).join('')
    ||'<p class="empty">مقاله‌ای نیست.</p>';
  $('artList').onclick=e=>{const b=e.target.closest('button');if(!b)return;
    if(b.dataset.aed!==undefined) artEditor(allArticles()[+b.dataset.aed]);
    if(b.dataset.arm!==undefined){ if(!confirm('این مقاله حذف شود؟'))return;
      const a=allArticles()[+b.dataset.arm];
      articles=allArticles().filter(x=>x!==a); store.set('sensa_articles',articles);
      if(ONLINE&&a.id) req('/api/admin/articles/'+a.id,{method:'DELETE',asAdmin:true}).catch(()=>{});
      paintArts(); renderArticles(); toast('حذف شد.')}};
}
function artEditor(a){
  const isNew=!a;
  a=a||{slug:'',title:'',excerpt:'',body:'',created:Date.now()};
  $('artEd').innerHTML=`<div class="box" style="margin-top:14px">
    <h3>${isNew?'مقالهٔ جدید':'ویرایش مقاله'}</h3>
    <div class="f2">
      <div><label>عنوان</label><input id="a_t" value="${esc(a.title)}"></div>
      <div><label>نشانی صفحه (انگلیسی)</label><input id="a_s" value="${esc(a.slug)}" placeholder="size-guide" dir="ltr"></div>
      <div class="full"><label>خلاصه</label><input id="a_e" value="${esc(a.excerpt)}"></div>
      <div class="full"><label>متن مقاله</label>
        <textarea id="a_b" style="min-height:240px">${esc(a.body)}</textarea>
        <p class="hint">برای تیتر از ## در ابتدای خط، برای فهرست از - و برای نقل‌قول از &gt; استفاده کنید. بین پاراگراف‌ها یک خط خالی بگذارید.</p></div>
    </div>
    <div style="display:flex;gap:10px;margin-top:16px">
      <button class="btn-main" id="a_save" style="padding:12px 26px">ذخیره</button>
      <button class="mini" id="a_cancel" style="padding:12px 22px">انصراف</button></div></div>`;
  $('a_cancel').onclick=()=>$('artEd').innerHTML='';
  $('a_save').onclick=async()=>{
    const t=$('a_t').value.trim(); if(!t){toast('عنوان الزامی است.');return}
    const obj={id:a.id||uid(), slug:$('a_s').value.trim()||('post-'+Date.now()), title:t,
      excerpt:$('a_e').value.trim(), body:$('a_b').value, created:a.created||Date.now(), published:1};
    if(isNew) articles=[obj,...allArticles()];
    else { articles=allArticles().map(x=>x===a?obj:x) }
    store.set('sensa_articles',articles);
    if(ONLINE){ try{ await req('/api/admin/articles',{method:'POST',asAdmin:true,body:obj}) }catch(e){} }
    $('artEd').innerHTML=''; paintArts(); renderArticles(); toast('ذخیره شد.');
  };
  $('artEd').scrollIntoView({behavior:'smooth',block:'start'});
}
function paintPages(){
  const list=LOCAL_PAGES.map(lp=>{
    const stored=(pages||[]).find(p=>p.slug===lp.slug);
    return stored&&stored.body!==undefined?stored:lp;
  });
  $('pageList').innerHTML=list.map((p,i)=>`
    <div class="mrow"><span style="flex:1;font-weight:600;font-size:13.5px">${esc(p.title)}</span>
      <span class="hint" style="margin:0;direction:ltr">/${esc(p.slug)}</span>
      <button class="mini" data-ped="${i}">ویرایش</button></div>`).join('');
  $('pageList').onclick=e=>{const b=e.target.closest('[data-ped]');if(b)pageEditor(list[+b.dataset.ped])};
}
function pageEditor(p){
  $('pageEd').innerHTML=`<div class="box" style="margin-top:14px">
    <h3>ویرایش «${esc(p.title)}»</h3>
    <label>عنوان</label><input id="p_t" value="${esc(p.title)}">
    <label>متن صفحه</label><textarea id="p_b" style="min-height:280px">${esc(p.body||'')}</textarea>
    <div style="display:flex;gap:10px;margin-top:16px">
      <button class="btn-main" id="p_save" style="padding:12px 26px">ذخیره</button>
      <button class="mini" id="p_cancel" style="padding:12px 22px">انصراف</button></div></div>`;
  $('p_cancel').onclick=()=>$('pageEd').innerHTML='';
  $('p_save').onclick=async()=>{
    const obj={slug:p.slug,title:$('p_t').value.trim()||p.title,body:$('p_b').value};
    pages=LOCAL_PAGES.map(lp=>{
      const cur=(pages||[]).find(x=>x.slug===lp.slug);
      return lp.slug===obj.slug?obj:(cur&&cur.body!==undefined?cur:lp);
    });
    store.set('sensa_pages',pages);
    if(ONLINE){ try{ await req('/api/admin/pages',{method:'POST',asAdmin:true,body:obj}) }catch(e){} }
    $('pageEd').innerHTML=''; paintPages(); toast('ذخیره شد.');
  };
  $('pageEd').scrollIntoView({behavior:'smooth',block:'start'});
}

/* --- بازخوردها --- */
function repFb(){
  const list=[...feedback].sort((a,b)=>b.at-a.at);
  const avg=list.length?list.reduce((s,f)=>s+f.rating,0)/list.length:0;
  const dist=[5,4,3,2,1].map(r=>({r,n:list.filter(f=>f.rating===r).length}));
  const mx=Math.max(1,...dist.map(d=>d.n));
  C.innerHTML=`<div class="stats">
      <div class="stat"><b>${avg?faN(avg.toFixed(1)):'—'}</b>میانگین امتیاز</div>
      <div class="stat"><b>${fa(list.length)}</b>تعداد بازخورد</div>
      <div class="stat"><b>${fa(list.filter(f=>f.rating<=3).length)}</b>نیازمند پیگیری</div></div>
    <div class="rep"><h4>توزیع امتیازها</h4>
      ${dist.map(d=>`<div class="brow"><span>${fa(d.r)} ستاره</span>
        <span class="btrack"><span class="bfill" style="width:${Math.round(d.n/mx*100)}%;background:var(--gold)"></span></span>
        <b>${fa(d.n)} نظر</b></div>`).join('')}</div>
    <div class="rep"><h4>آخرین نظرها</h4>
      ${list.length?list.slice(0,30).map(f=>`<div style="border-bottom:1px solid var(--line);padding:11px 0">
        <div style="color:var(--gold);font-size:14px">${'★'.repeat(f.rating)}<span style="color:var(--line)">${'★'.repeat(5-f.rating)}</span>
        <span style="color:var(--body);font-size:12px;margin-inline-start:8px">${new Date(f.at).toLocaleDateString('fa-IR')} · ${CITY_NAME[f.city]||'—'}</span></div>
        <p style="font-size:13.5px;margin-top:4px">${esc(f.text)||'<span style="color:var(--body)">بدون متن</span>'}</p></div>`).join('')
      :'<p class="empty">هنوز بازخوردی ثبت نشده است.</p>'}</div>`;
}
/* --- پرسش‌های مشتری‌ها --- */
let qList=[], qLoaded=false;
function repQA(){
  if(!qLoaded && ONLINE){ qLoaded=true;
    req('/api/admin/data',{asAdmin:true}).then(d=>{ qList=d.questions||[]; if(ptab==='qa') repQA() }).catch(()=>{}); }
  const pend=qList.filter(q=>!q.answered), done=qList.filter(q=>q.answered);
  const row=q=>`<div class="box" style="padding:14px">
    <div style="font-size:12px;color:var(--body)">${esc(q.product||'—')} · ${new Date(q.created).toLocaleDateString('fa-IR')}</div>
    <b style="display:block;margin:6px 0;font-size:14px">${esc(q.q)}</b>
    <textarea data-qa="${q.id}" placeholder="جوابت را اینجا بنویس…" style="min-height:70px">${esc(q.a||'')}</textarea>
    <label style="display:flex;align-items:center;gap:7px;margin-top:8px;font-size:13px">
      <input type="checkbox" data-qp="${q.id}" ${q.published?'checked':''} style="width:auto">
      روی صفحهٔ محصول نشان داده شود</label>
    <div style="display:flex;gap:8px;margin-top:10px">
      <button class="mini" data-qsave="${q.id}">ذخیره</button>
      <button class="mini del" data-qdel="${q.id}">حذف</button></div></div>`;
  C.innerHTML=`<div class="box"><h3>پرسش‌های بی‌جواب ${pend.length?`(${fa(pend.length)})`:''}</h3>
      ${pend.length?pend.map(row).join(''):'<p class="empty">پرسش بی‌جوابی نیست.</p>'}</div>
    <div class="box"><h3>جواب‌داده‌شده‌ها</h3>
      ${done.length?done.map(row).join(''):'<p class="empty">هنوز چیزی جواب نداده‌اید.</p>'}</div>`;
  const send=async(id,extra)=>{
    const a=C.querySelector(`[data-qa="${id}"]`), pub=C.querySelector(`[data-qp="${id}"]`);
    try{ await req('/api/admin/questions',{method:'POST',asAdmin:true,
        body:{id:+id, a:a?a.value:'', publish:pub?pub.checked:false, ...extra}});
      const d=await req('/api/admin/data',{asAdmin:true}); qList=d.questions||[]; repQA(); toast('ذخیره شد.');
    }catch(e){ toast(e.message) }
  };
  C.querySelectorAll('[data-qsave]').forEach(b=>b.onclick=()=>send(b.dataset.qsave));
  C.querySelectorAll('[data-qdel]').forEach(b=>b.onclick=()=>{
    if(confirm('این پرسش حذف شود؟')) send(b.dataset.qdel,{delete:true}) });
}

/* --- کد تخفیف --- */
let coupons=[];
const faDate=t=>t?new Date(t).toLocaleDateString('fa-IR'):'—';
let couponsLoaded=false;
function repCoupon(){
  /* اولین بار که این بخش باز می‌شود، فهرست را از سرور می‌گیریم. */
  if(!couponsLoaded && ONLINE){
    couponsLoaded=true;
    loadCoupons().then(()=>{ if(ptab==='coupon') repCoupon() });
  }
  C.innerHTML=`<div class="box"><h3>ساخت کد تخفیف</h3>
    <div class="f2">
      <div><label>کد</label><input id="k_code" dir="ltr" placeholder="مثلاً WELCOME10" style="text-transform:uppercase">
        <p class="hint">حروف انگلیسی، عدد یا خط تیره. همین را به مشتری می‌دهید.</p></div>
      <div><label>نوع تخفیف</label>
        <select id="k_kind"><option value="percent">درصدی</option><option value="amount">مبلغ ثابت</option></select></div>
      <div><label>مقدار</label><input id="k_value" type="number" placeholder="۱۰">
        <p class="hint">اگر درصدی است عدد درصد، اگر مبلغ ثابت است تومان.</p></div>
      <div><label>مدت اعتبار (روز)</label><input id="k_days" type="number" placeholder="۳۰">
        <p class="hint">خالی یا صفر یعنی بدون تاریخ انقضا.</p></div>
      <div><label>چند بار قابل استفاده</label><input id="k_uses" type="number" placeholder="۱۰۰">
        <p class="hint">خالی یا صفر یعنی بی‌نهایت.</p></div>
      <div><label>حداقل خرید (تومان)</label><input id="k_min" type="number" placeholder="۰">
        <p class="hint">اگر بگذارید، کد فقط برای خریدهای بالاتر از این مبلغ کار می‌کند.</p></div>
    </div>
    <button class="btn-main" id="k_save" style="margin-top:16px;padding:12px 28px">ذخیرهٔ کد</button></div>

    <div class="box"><h3>کدهای ساخته‌شده</h3>
    ${coupons.length?`<div style="overflow-x:auto"><table><thead><tr>
      <th>کد</th><th>تخفیف</th><th>حداقل خرید</th><th>استفاده</th><th>انقضا</th><th>وضعیت</th><th></th>
      </tr></thead><tbody>${coupons.map(c=>{
        const dead=(c.expires&&Date.now()>c.expires)||(c.max_uses&&c.used>=c.max_uses)||!c.active;
        return `<tr${dead?' style="opacity:.5"':''}>
        <td><code style="font-weight:700">${esc(c.code)}</code></td>
        <td>${c.kind==='amount'?money(c.value):fa(c.value)+'٪'}</td>
        <td>${c.min_total?money(c.min_total):'—'}</td>
        <td>${fa(c.used||0)}${c.max_uses?' از '+fa(c.max_uses):''}</td>
        <td>${c.expires?faDate(c.expires):'بدون انقضا'}</td>
        <td>${dead?'<span style="color:var(--red)">تمام‌شده</span>':'<span style="color:#166534">فعال</span>'}</td>
        <td><button class="mini del" data-kdel="${esc(c.code)}">حذف</button></td></tr>`}).join('')}
      </tbody></table></div>`
    :'<p class="empty">هنوز کدی نساخته‌اید.</p>'}</div>`;

  $('k_save').onclick=async()=>{
    const code=$('k_code').value.trim().toUpperCase();
    const days=+$('k_days').value||0;
    const body={ code, kind:$('k_kind').value, value:+$('k_value').value||0,
      minTotal:+$('k_min').value||0, maxUses:+$('k_uses').value||0,
      expires: days>0 ? Date.now()+days*86400000 : 0 };
    if(!ONLINE){ toast('برای ساخت کد باید به سرور وصل باشید.'); return }
    try{
      await req('/api/admin/coupons',{method:'POST',asAdmin:true,body});
      toast('کد ذخیره شد.'); await loadCoupons(); repCoupon();
    }catch(e){ toast(e.message||'ذخیره نشد') }
  };
  C.querySelectorAll('[data-kdel]').forEach(b=>b.onclick=async()=>{
    const c=b.dataset.kdel;
    if(!confirm(`کد «${c}» حذف شود؟`))return;
    try{ await req('/api/admin/coupons/'+encodeURIComponent(c),{method:'DELETE',asAdmin:true});
      await loadCoupons(); repCoupon(); toast('حذف شد.') }catch(e){ toast(e.message) }
  });
}
async function loadCoupons(){
  if(!ONLINE) return;
  try{ const d=await req('/api/admin/data',{asAdmin:true}); coupons=d.coupons||[] }catch(e){}
}

/* --- آمار بازدید --- */
function statBar(rows, label, val){
  if(!rows.length) return '<p class="empty">هنوز چیزی ثبت نشده.</p>';
  const top=Math.max(1,...rows.map(val));
  return `<div style="display:grid;gap:7px">${rows.map(r=>`
    <div style="display:grid;grid-template-columns:1fr auto;gap:10px;align-items:center">
      <div style="min-width:0">
        <div style="font-size:12.5px;margin-bottom:3px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">${esc(label(r))}</div>
        <div style="height:7px;border-radius:9px;background:var(--line)">
          <div style="height:100%;border-radius:9px;background:var(--red);width:${Math.round(val(r)/top*100)}%"></div></div>
      </div>
      <b style="font-size:13px">${fa(val(r))}</b></div>`).join('')}</div>`;
}
/* ---------- قیف فروش ----------
   عددِ «چند نفر آمدند» و «چند نفر خریدند» را داشتیم، ولی بینشان خالی بود.
   این چهار پله نشان می‌دهد ریزش کجاست: کسی که وارد شده ولی چیزی به سبد
   نگذاشته، با کسی که سبد پر کرده و سرِ ثبت سفارش بی‌خیال شده، دو مشکل
   کاملاً متفاوت‌اند و راه‌حلشان هم یکی نیست. */
function funnelBox(f){
  if(!f) return '';
  const steps = [
    ['وارد صفحهٔ اول شدند', f.seen,     'سراغ سایت آمدند'],
    ['چیزی به سبد گذاشتند', f.cart,     'یعنی کالا به دردشان خورد'],
    ['ثبت سفارش را شروع کردند', f.checkout, 'یعنی قیمت و کرایه قانعشان کرد'],
    ['سفارش دادند',        f.ordered,  'تا آخر رفتند']
  ];
  const top = Math.max(1, f.seen || 0);
  const rows = steps.map(([label, v, note], i) => {
    v = v || 0;
    const prev = i ? (steps[i-1][1] || 0) : v;
    const drop = i && prev > v ? prev - v : 0;
    const pct  = Math.round(v / top * 100);
    return `<div style="margin-bottom:12px">
      <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:5px">
        <span>${label} <span style="color:var(--body)">· ${note}</span></span>
        <b>${fa(v)}</b></div>
      <div style="background:var(--soft);border-radius:7px;height:11px;overflow:hidden">
        <div style="width:${Math.max(pct,1)}%;height:100%;background:var(--red);border-radius:7px"></div></div>
      ${drop ? `<p class="hint" style="margin-top:4px">${fa(drop)} نفر اینجا بی‌خیال شدند</p>` : ''}
    </div>`;
  }).join('');
  const none = !(f.seen || f.cart || f.checkout || f.ordered);
  /* سفارش‌ها از خودِ جدول سفارش‌ها شمرده می‌شوند، پس روزهای اول ممکن است
     از «شروع ثبت سفارش» بیشتر باشند — آن‌ها از قبلِ شروعِ این شمارش‌اند. */
  const odd = (f.ordered || 0) > (f.checkout || 0);
  return `<div class="box"><h3>مسیر خرید — کجا بی‌خیال می‌شوند</h3>
    ${none
      ? '<p class="empty">هنوز داده‌ای جمع نشده. از امروز به بعد پر می‌شود.</p>'
      : rows + (odd ? `<p class="hint" style="color:var(--red)">سه پلهٔ اول از امروز به بعد
          شمرده می‌شوند، ولی «سفارش دادند» از خودِ سفارش‌ها می‌آید و سفارش‌های قبلی را هم
          دارد. چند روز که بگذرد، هم‌تراز می‌شوند.</p>` : '') +
        `<p class="hint">شمارش از هر بازدید فقط یک‌بار است و هیچ‌چیزی دربارهٔ اینکه
          چه کسی چه کالایی دیده ذخیره نمی‌شود — فقط خودِ مرحله.</p>`}
  </div>`;
}

/* ---------- سفارش‌ها به تفکیک منبع ----------
   «این خرید از کجا آمد؟» تا حالا جوابی نداشت. حالا هر سفارش با یک کلمه
   ثبت می‌شود: برچسبی که خودمان در لینک گذاشته‌ایم، یا دامنهٔ سایتی که
   مشتری از آن آمده، یا direct.

   ستون درآمد مهم‌تر از ستون تعداد است: کانالی که ده سفارش کوچک می‌آورد
   با کانالی که سه سفارش بزرگ می‌آورد یکی نیست. */
const SRC_NAME={direct:'مستقیم',telegram:'تلگرام','t.me':'تلگرام',instagram:'اینستاگرام',
  'google.com':'گوگل','www.google.com':'گوگل',bale:'بله','web.bale.ai':'بله',
  whatsapp:'واتساپ','api.whatsapp.com':'واتساپ','نامشخص':'نامشخص (پیش از این قابلیت)'};
function sourceBox(rows){
  rows=rows||[];
  const totalN=rows.reduce((a,r)=>a+r.n,0);
  return `<div class="box"><h3>سفارش‌ها از کجا آمدند</h3>
    ${rows.length
      ? `<table><thead><tr><th>منبع</th><th>سفارش</th><th>سهم</th><th>فروش</th></tr></thead><tbody>
         ${rows.map(r=>`<tr><td>${esc(SRC_NAME[r.src]||r.src)}</td><td>${fa(r.n)}</td>
           <td>${fa(totalN?Math.round(r.n/totalN*100):0)}٪</td><td>${money(r.rev)}</td></tr>`).join('')}
         </tbody></table>`
      : '<p class="empty">هنوز سفارشی ثبت نشده.</p>'}
    <p class="hint" style="margin-top:10px">برای اینکه یک کانال را جدا بسنجید، لینکش را با
      برچسب بفرستید — مثلاً <code>sensacare.ir/?s=telegram</code> یا <code>?s=post-mordad</code>.
      برچسب همان اولین بار ذخیره می‌شود، پس اگر مشتری بعداً مستقیم برگردد و بخرد،
      باز هم به حساب همان کانال نوشته می‌شود.</p>
  </div>`;
}

function repStats(){
  C.innerHTML='<div class="box"><p class="empty">در حال خواندن آمار…</p></div>';
  if(!ONLINE){ C.innerHTML='<div class="box"><p class="empty">آمار فقط وقتی به سرور وصل باشید کار می‌کند.</p></div>'; return }
  req('/api/admin/stats?days=30',{asAdmin:true}).then(d=>{
    const KIND={home:'صفحهٔ اصلی',product:'صفحهٔ محصول',article:'مقاله',page:'صفحهٔ ثابت'};
    const totalV=(d.byKind||[]).reduce((s,x)=>s+x.v,0);
    const totalO=(d.orders||[]).reduce((s,x)=>s+x.n,0);
    const rev=(d.orders||[]).reduce((s,x)=>s+x.rev,0);
    const rate=totalV?(totalO/totalV*100):0;
    C.innerHTML=`
      <div class="stats">
        <div class="stat"><span>بازدید ۳۰ روز</span><b>${fa(totalV)}</b></div>
        <div class="stat"><span>سفارش ۳۰ روز</span><b>${fa(totalO)}</b></div>
        <div class="stat"><span>فروش ۳۰ روز</span><b>${money(rev)}</b></div>
        <div class="stat"><span>از هر ۱۰۰ بازدید</span><b>${fa(rate.toFixed(1))} سفارش</b></div>
      </div>
      ${funnelBox(d.funnel)}
      <div class="box"><h3>بازدید روزانه</h3>
        ${statBar((d.byDay||[]).slice(-14), r=>new Date(r.day).toLocaleDateString('fa-IR'), r=>r.v)}</div>
      <div class="box"><h3>کدام صفحه‌ها</h3>
        ${statBar(d.byKind||[], r=>KIND[r.kind]||r.kind, r=>r.v)}</div>
      ${sourceBox(d.bySource)}
      <div class="box"><h3>پربازدیدترین محصولات</h3>
        ${statBar(d.topProducts||[], r=>r.name||r.k, r=>r.v)}</div>
      <div class="box"><h3>استفاده از کدهای تخفیف</h3>
        ${(d.couponUse||[]).length
          ? `<table><thead><tr><th>کد</th><th>چند بار</th><th>جمع تخفیف</th></tr></thead><tbody>
             ${d.couponUse.map(c=>`<tr><td><code>${esc(c.code)}</code></td><td>${fa(c.n)}</td><td>${money(c.sum)}</td></tr>`).join('')}
             </tbody></table>`
          : '<p class="empty">هنوز کسی از کد تخفیف استفاده نکرده.</p>'}</div>
      <p class="hint" style="margin-top:14px">شمارش روی سرور خودمان انجام می‌شود — نه آی‌پی ذخیره می‌شود، نه کوکی، و هیچ سرویس بیرونی‌ای در کار نیست.</p>`;
  }).catch(e=>{ C.innerHTML=`<div class="box"><p class="empty">آمار خوانده نشد: ${esc(e.message)}</p></div>` });
}

/* ---------- گفتگوهای مدیر ----------
   هر پیامی که برای مدیر می‌رود — پشتیبان شبانه، فاکتور هر سفارش، خلاصهٔ
   روز — یک‌بار به ازای هر گفتگوی این فهرست فرستاده می‌شود. اگر چیزی دو
   بار به دستتان می‌رسد، جوابش همین‌جاست. */
function adminChatsBox(){
  const list = settings.adminChats || [];
  const NAME = {telegram:'تلگرام', bale:'بله'};
  const FROM = {bot:'خودتان در ربات ثبت کرده‌اید', setting:'دستی در تنظیمات',
                env:'در متغیرهای سرور'};
  const many = list.length > 1;
  return `<div style="border-top:1px solid var(--line);margin-top:18px;padding-top:16px">
    <h3 style="font-size:15px">گفتگوهایی که پیام مدیر به آن‌ها می‌رود</h3>
    ${list.length ? `
      <p class="sub">هر پیام — پشتیبان شبانه، فاکتور، خلاصهٔ روز — یک‌بار به هرکدام
        می‌رود. ${many ? `<b style="color:var(--red)">الان ${fa(list.length)} تاست، پس هر چیزی
        ${fa(list.length)} بار می‌رسد.</b> اگر اضافی است، برش دارید.` : ''}</p>
      <table style="margin-top:10px"><thead><tr><th>پیام‌رسان</th><th>شناسهٔ گفتگو</th>
        <th>از کجا</th><th></th></tr></thead><tbody>
        ${list.map(c=>`<tr>
          <td>${NAME[c.pf]||c.pf}</td>
          <td dir="ltr" style="font-variant-numeric:tabular-nums">${esc(c.id)}</td>
          <td style="font-size:12.5px;color:var(--body)">${FROM[c.from]||c.from}</td>
          <td>${c.from==='env'
            ? '<span class="hint">باید در کلادفلر برداشته شود</span>'
            : `<button class="mini del" data-rmchat="${esc(c.id)}" data-pf="${esc(c.pf)}"
                 style="padding:7px 14px">بردار</button>`}</td></tr>`).join('')}
      </tbody></table>`
    : '<p class="empty">هنوز هیچ گفتگویی به‌عنوان مدیر ثبت نشده.</p>'}
  </div>`;
}

/* --- تنظیمات --- */
function repSet(){
  C.innerHTML=`<div class="box"><h3>تنظیمات فروشگاه</h3>
    <div class="f2">
      <div><label>پست پیشتاز — همهٔ ایران (تومان)</label>
        <input id="s_post" type="number" value="${postCost()}">
        <p class="hint">این نرخ برای همهٔ استان‌ها یکی است، تهران و کرج هم شامل می‌شود.</p></div>
      <div><label>ارسال سریع — فقط تهران و کرج (تومان)</label>
        <input id="s_ex" type="number" value="${expressCost()}">
        <p class="hint">در بقیهٔ استان‌ها این گزینه اصلاً به مشتری نشان داده نمی‌شود.</p></div>
      <div><label>سقف ارسال رایگان (۰ = غیرفعال)</label>
        <input id="s_free" type="number" value="${settings.freeOver||0}">
        <p class="hint">اگر مبلغ خرید از این عدد بیشتر شود، هزینهٔ ارسال صفر می‌شود.</p></div>
      <div><label>تخفیف پک — از چند قلم به بالا</label>
        <input id="s_packmin" type="number" value="${settings.packMin??3}">
        <p class="hint">ارسال ۲۵۰ هزار است و میانگین کالا حدود ۱۵۰ هزار؛ خرید تک‌قلمی برای مشتری صرف نمی‌کند. ۰ = غیرفعال.</p></div>
      <div><label>تخفیف پک — چند درصد</label>
        <input id="s_packpct" type="number" value="${settings.packPct??10}">
        <p class="hint">با کد تخفیف جمع نمی‌شود؛ هرکدام بیشتر بود اعمال می‌شود.</p></div>
      <div><label>معرفی به دوست</label>
        <select id="s_refon">
          <option value="0"${settings.refOn?'':' selected'}>خاموش</option>
          <option value="1"${settings.refOn?' selected':''}>روشن</option>
        </select>
        <p class="hint">هر مشتری یک کد می‌گیرد. برای این کالا توصیهٔ خصوصی بهترین کانال است، چون نه بسته می‌شود نه هزینه دارد.</p></div>
      <div><label>معرفی — تخفیف دوست (تومان)</label>
        <input id="s_reffriend" type="number" value="${settings.refFriend??50000}">
        <p class="hint">فقط روی <b>اولین</b> سفارش کسی که تا حالا از اینجا نخریده. با کد تخفیف و تخفیف پک جمع نمی‌شود؛ هرکدام بیشتر بود.</p></div>
      <div><label>معرفی — اعتبار معرف (تومان)</label>
        <input id="s_refreward" type="number" value="${settings.refReward??50000}">
        <p class="hint">فقط وقتی داده می‌شود که پول سفارش دوستش را <b>تأیید کرده باشید</b> — وگرنه می‌شد با سفارش‌های پرداخت‌نشده اعتبار ساخت.</p></div>
      <div><label>نام فروشگاه</label><input id="s_name" value="${esc(settings.shopName)}"></div>
      <div style="grid-column:1/-1"><label>نوار بالای تیتر (صفحهٔ اصلی)</label>
        <input id="s_hpill" value="${esc((settings.hero||{}).pill||HERO_DEFAULT.pill)}">
        <p class="hint">همان قابِ کوچک بالای تیتر. اگر خالی بگذارید، متن پیش‌فرض می‌ماند.</p></div>
      <div style="grid-column:1/-1"><label>تیتر اصلی</label>
        <input id="s_htitle" value="${esc((settings.hero||{}).title||HERO_DEFAULT.title)}">
        <p class="hint">هرچه بین دو ستاره بگذارید زیرخط‌دار می‌شود. مثال: می‌رسه دستت، *بدون اینکه کسی بفهمه* چی سفارش دادی.</p></div>
      <div style="grid-column:1/-1"><label>متن زیر تیتر</label>
        <textarea id="s_hsub" style="min-height:80px">${esc((settings.hero||{}).sub||HERO_DEFAULT.sub)}</textarea></div>
      <div><label>شمارهٔ کارت برای کارت‌به‌کارت</label>
        <input id="s_card" value="${esc((settings.card||{}).number||'')}" dir="ltr" inputmode="numeric"
               placeholder="6037-9911-2233-4455">
        <p class="hint">بعد از ثبت سفارش، همین شماره به مشتری نشان داده می‌شود.</p></div>
      <div><label>نام صاحب کارت</label>
        <input id="s_cardholder" value="${esc((settings.card||{}).holder||'')}" placeholder="نام و نام خانوادگی"></div>
      <div><label>نام بانک (اختیاری)</label>
        <input id="s_cardbank" value="${esc((settings.card||{}).bank||'')}" placeholder="مثلاً ملت"></div>
      <div><label>شمارهٔ تماس (اختیاری)</label>
        <input id="s_phone" value="${esc((settings.contact||{}).phone||'')}" dir="ltr" placeholder="۰۲۱۱۲۳۴۵۶۷۸">
        <p class="hint">اگر خالی بگذارید، در پاورقی فقط ربات‌ها نشان داده می‌شوند.</p></div>
      <div><label>ایمیل (اختیاری)</label>
        <input id="s_email" value="${esc((settings.contact||{}).email||'')}" dir="ltr" placeholder="info@sensacare.ir"></div>
      <div><label>ساعت پاسخ‌گویی (اختیاری)</label>
        <input id="s_hours" value="${esc((settings.contact||{}).hours||'')}" placeholder="هر روز ۹ تا ۱۸"></div>
      <div><label>آی‌دی تلگرام برای کارت به کارت</label>
        <input id="s_tg" value="${esc(settings.telegram||'siamak_la')}" dir="ltr" placeholder="siamak_la">
        <p class="hint">بدون @ بنویسید. مشتری بعد از ثبت سفارش به این آی‌دی هدایت می‌شود.</p></div>
      <div class="full"><label>کد نماد اعتماد الکترونیکی (کد HTML از پنل اینماد)</label>
        <textarea id="s_enamad" style="min-height:70px" dir="ltr">${esc((settings.trust||{}).enamad||'')}</textarea>
        <p class="hint">بعد از تأیید اینماد، کد نمایش نماد را اینجا بگذارید تا در فوتر سایت نشان داده شود.</p></div>
      <div class="full"><label>کد نماد ساماندهی</label>
        <textarea id="s_saman" style="min-height:70px" dir="ltr">${esc((settings.trust||{}).samandehi||'')}</textarea></div>
      <div class="full"><label>کلید API دستیار هوشمند (اختیاری)</label>
        <input id="s_key" value="${esc(settings.aiKey||'')}" placeholder="لازم نیست — دستیار از هوش مصنوعی کلادفلر استفاده می‌کند" disabled style="opacity:.55">
        <p class="hint">بدون کلید، دستیار با دانش داخلی سایت جواب می‌دهد و کاملاً کار می‌کند. اگر کلید بگذارید، از هوش مصنوعی استفاده می‌شود — ولی توجه کنید که کلید در مرورگر کاربران قابل دیدن است، پس برای فروشگاه واقعی باید روی سرور خودتان قرار بگیرد.</p></div>
    </div>
    <button class="btn-main" id="s_save" style="margin-top:16px;padding:12px 28px">ذخیره</button></div>
  <div class="box"><h3>ربات تلگرام و بله</h3>
    <p class="sub">فاکتور هر سفارش خودکار به هر دو پیام‌رسان می‌رود. زیر پیام دو دکمه هست:
    «پرداخت شد» و «لغو سفارش». با زدن دکمهٔ تأیید، سفارش در سایت هم تأیید می‌شود و به مشتری خبر می‌رود.</p>
    <div class="f2">
      <div><label>توکن ربات تلگرام</label>
        <input id="s_tgtok" value="${esc(settings.tgToken||'')}" dir="ltr" placeholder="از @BotFather"></div>
      <div><label>توکن ربات بله</label>
        <input id="s_baletok" value="${esc(settings.baleToken||'')}" dir="ltr" placeholder="از @BotFather در بله"></div>
      <div class="full"><p class="hint">بعد از ذخیره، در هر دو ربات پیام
      <code style="background:var(--soft);padding:2px 7px;border-radius:6px" dir="ltr">/admin رمزشما</code>
      را بفرستید تا آن گفتگو به‌عنوان مدیر ثبت شود و فاکتورها آنجا بیاید.</p></div>
    </div>
    <div style="display:flex;gap:10px;margin-top:14px;flex-wrap:wrap">
      <button class="btn-main" id="s_bots" style="padding:12px 24px">ذخیرهٔ توکن‌ها</button>
      <button class="mini" id="s_bottest" style="padding:12px 20px">ارسال پیام آزمایشی</button>
    </div>
    ${adminChatsBox()}
  </div>
  <div class="box"><h3>سرچ کنسول گوگل</h3>
    <p class="sub">برای اینکه ببینید گوگل سایت را چطور می‌بیند و مردم با چه کلماتی پیدایتان
      می‌کنند، باید مالکیت سایت را تأیید کنید. در
      <a href="https://search.google.com/search-console" target="_blank" rel="noopener"
         style="color:var(--red)">سرچ کنسول</a> روش <b>HTML file</b> را بزنید، اسم فایلی که
      می‌دهد (مثل <code>google1a2b3c.html</code>) را اینجا بگذارید و ذخیره کنید — بعد در گوگل
      دکمهٔ Verify را بزنید. نیازی به استقرار دوباره نیست.</p>
    <div class="f2">
      <div class="full"><label>نام فایل تأیید</label>
        <input id="s_gsc" value="${esc(settings.gscToken||'')}" dir="ltr"
               placeholder="google1a2b3c4d5e.html"></div>
    </div>
    ${settings.gscToken?`<p class="hint">آدرس فایل:
      <code dir="ltr">/${esc(String(settings.gscToken).replace(/^\//,''))}</code></p>`:''}
    <button class="btn-main" id="s_gscSave" style="padding:12px 24px;margin-top:12px">ذخیره</button>
  </div>
  <div class="box"><h3>نرخ ارسال</h3><p class="sub">نرخ‌های پایه برای محاسبهٔ هزینه. برای اتصال واقعی به الوپیک یا اسنپ‌موتور باید از سمت سرور به API آن‌ها وصل شوید.</p>
    <table><thead><tr><th>مقصد</th><th>روش</th><th>هزینه</th><th>زمان</th></tr></thead><tbody>
      <tr><td>تهران و کرج</td><td>🛵 پیک، الوپیک، اسنپ</td>
        <td>${money(settings.shipExpress||400000)}</td><td>همان روز</td></tr>
      <tr><td>استان‌های نزدیک</td><td>📮 پست پیشتاز</td>
        <td>${money((settings.shipZones||{}).z1||250000)}</td><td>۲ تا ۳ روز</td></tr>
      <tr><td>استان‌های متوسط</td><td>📮 پست پیشتاز</td>
        <td>${money((settings.shipZones||{}).z2||320000)}</td><td>۲ تا ۳ روز</td></tr>
      <tr><td>استان‌های دور</td><td>📮 پست پیشتاز</td>
        <td>${money((settings.shipZones||{}).z3||400000)}</td><td>۳ روز</td></tr>
    </tbody></table>
    <p class="hint">این نرخ‌ها سمت سرور هم اعمال می‌شوند، پس با دستکاری صفحه قابل تغییر نیستند.</p></div>
  <div class="box"><h3>بازنشانی</h3><p class="sub">محصولات به حالت اولیه برمی‌گردند. سفارش‌ها و بازخوردها دست‌نخورده می‌مانند.</p>
    <button class="mini del" id="resetBtn" style="padding:11px 20px">بازگردانی محصولات اولیه</button></div>`;
  $('s_bots').onclick=async()=>{
    settings.tgToken=$('s_tgtok').value.trim();
    settings.baleToken=$('s_baletok').value.trim();
    saveSet();
    if(ONLINE){ try{ await req('/api/admin/settings',{method:'POST',asAdmin:true,
      body:{tgToken:settings.tgToken, baleToken:settings.baleToken}});
      toast('ذخیره شد. حالا در ربات /admin رمزتان را بفرستید.') }
      catch(e){ toast('ذخیره روی سرور انجام نشد.') } }
    else toast('برای فعال شدن ربات، سایت باید روی سرور باشد.');
  };
  /* برداشتن گفتگوی اضافی — همان که باعث می‌شد هر پیام دوبار برسد */
  C.addEventListener('click', async e=>{
    const b=e.target.closest('[data-rmchat]'); if(!b) return;
    const id=b.dataset.rmchat, pf=b.dataset.pf;
    if(!confirm(`دیگر هیچ پیامی به این گفتگو (${id}) فرستاده نشود؟`)) return;
    b.disabled=true;
    try{
      const r=await req('/api/admin/botchat/remove',{method:'POST',asAdmin:true,
        body:{platform:pf, chat:id}});
      settings.adminChats=r.list||[]; saveSet();
      toast(r.stillInEnv
        ? 'از دیتابیس برداشته شد، ولی هنوز در متغیرهای سرور هست.'
        : 'برداشته شد.');
      repSet();
    }catch(err){ b.disabled=false; toast('برداشته نشد: '+err.message) }
  });

  $('s_gscSave').onclick=async()=>{
    settings.gscToken=$('s_gsc').value.trim(); saveSet();
    if(!ONLINE){ toast('فقط روی سرور کار می‌کند.'); return }
    try{
      await req('/api/admin/settings',{method:'POST',asAdmin:true,body:{gscToken:settings.gscToken}});
      toast(settings.gscToken?'ذخیره شد. حالا در گوگل Verify را بزنید.':'برداشته شد.');
      repSet();
    }catch(e){ toast('ذخیره نشد: '+e.message) }
  };

  $('s_bottest').onclick=async()=>{
    if(!ONLINE){toast('فقط روی سرور کار می‌کند.');return}
    try{
      const r=await req('/api/bot/test',{asAdmin:true});
      const okCount=(r.sent||[]).filter(x=>x.ok).length;
      toast(okCount?`پیام به ${fa(okCount)} گفتگو رفت.`:'هیچ گفتگویی ثبت نشده — اول /admin را در ربات بفرستید.');
    }catch(e){ toast('ارسال نشد: '+e.message) }
  };
  $('s_save').onclick=()=>{
    settings.freeOver=+$('s_free').value||0;
    settings.shipExpress=+$('s_ex').value||SHIP_EXPRESS;
    settings.shipPost=+$('s_post').value||SHIP_POST;
    settings.shopName=$('s_name').value.trim()||'سِنسا';
    settings.hero={pill:$('s_hpill').value.trim(), title:$('s_htitle').value.trim(),
                   sub:$('s_hsub').value.trim()};
    settings.packMin=Math.max(0,+$('s_packmin').value||0);
    settings.packPct=Math.max(0,Math.min(90,+$('s_packpct').value||0));
    settings.refOn=$('s_refon').value==='1';
    settings.refFriend=Math.max(0,+$('s_reffriend').value||0);
    settings.refReward=Math.max(0,+$('s_refreward').value||0);
    settings.aiKey=$('s_key').value.trim();
    settings.telegram=$('s_tg').value.trim().replace('@','')||'siamak_la';
    settings.trust={enamad:$('s_enamad').value.trim(),samandehi:$('s_saman').value.trim()};
    settings.card={number:enN($('s_card').value).replace(/[\s-]/g,''),
                   holder:$('s_cardholder').value.trim(), bank:$('s_cardbank').value.trim()};
    settings.contact={phone:$('s_phone').value.trim(), email:$('s_email').value.trim(),
                      hours:$('s_hours').value.trim()};
    saveSet(); paintBadges(); paintContact(); paintHero();
    if(ONLINE) req('/api/admin/settings',{method:'POST',asAdmin:true,
      body:{freeOver:settings.freeOver,shopName:settings.shopName,telegram:settings.telegram,
            shipExpress:settings.shipExpress,shipPost:settings.shipPost,trust:settings.trust,
            card:settings.card, contact:settings.contact, hero:settings.hero,
            packMin:settings.packMin, packPct:settings.packPct,
            refOn:settings.refOn, refFriend:settings.refFriend,
            refReward:settings.refReward}}).catch(()=>{});
    toast('تنظیمات ذخیره شد.')};
  $('resetBtn').onclick=()=>{if(confirm('محصولات به حالت اولیه برگردد؟')){
    products=JSON.parse(JSON.stringify(DEFAULTS));save();render();updateCart();toast('بازگردانی شد.')}};
}

/* --- خروجی اکسل --- */
async function exportXLSX(){
  if(!window.XLSX){
    toast('در حال آماده کردن فایل…');
    try{ await loadXLSX() }
    catch(e){ toast('کتابخانهٔ اکسل بارگذاری نشد. اینترنت را بررسی کنید.'); return }
  }
  if(!window.XLSX){toast('کتابخانهٔ اکسل بارگذاری نشد.');return}
  const wb=XLSX.utils.book_new();
  wb.Workbook={Views:[{RTL:true}]};
  const add=(name,rows,widths)=>{
    const ws=XLSX.utils.aoa_to_sheet(rows);
    ws['!cols']=(widths||[]).map(w=>({wch:w}));
    ws['!freeze']={xSplit:0,ySplit:1};
    XLSX.utils.book_append_sheet(wb,ws,name);
  };
  const d=t=>new Date(t).toLocaleDateString('fa-IR');
  const dt=t=>new Date(t).toLocaleString('fa-IR');

  /* ۱ سفارش‌ها */
  const ord=[...orders].sort((a,b)=>b.at-a.at);
  add('سفارش‌ها',[
    ['کد سفارش','تاریخ','ساعت','نام مشتری','موبایل','شهر','نشانی','کد پستی','توضیح','روش ارسال',
     'مبلغ کالاها','هزینه ارسال','مبلغ کل','تعداد اقلام','وضعیت','کد رهگیری پستی','عرض جغرافیایی','طول جغرافیایی'],
    ...ord.map(o=>[o.id,d(o.at),new Date(o.at).toLocaleTimeString('fa-IR',{hour:'2-digit',minute:'2-digit'}),
      o.name,o.phone,CITY_NAME[o.city]||o.city,o.address,o.postal,o.note||'',o.methodName,
      o.goods,o.ship,o.total,o.items.reduce((s,i)=>s+i.q,0),o.status,o.tracking||'',
      o.lat?Number(o.lat).toFixed(5):(o.pin?o.pin.lat.toFixed(5):''),
      o.lng?Number(o.lng).toFixed(5):(o.pin?o.pin.lng.toFixed(5):'')])
  ],[13,12,8,20,14,12,38,13,20,18,14,13,14,10,14,16,12,12]);

  /* ۲ اقلام سفارش */
  const lines=[];
  ord.forEach(o=>o.items.forEach(i=>lines.push([o.id,d(o.at),CITY_NAME[o.city]||o.city,
    i.n,catOf(i.c).name,i.pr,i.q,i.pr*i.q])));
  add('اقلام سفارش',[['کد سفارش','تاریخ','شهر','محصول','دسته','قیمت واحد','تعداد','جمع'],...lines],
    [13,12,12,34,18,13,8,14]);

  /* ۳ گزارش فروش */
  const byCity={},byCat={},byShip={},byProd={},byDay={};
  ord.forEach(o=>{
    byCity[CITY_NAME[o.city]||o.city]=(byCity[CITY_NAME[o.city]||o.city]||0)+o.total;
    byShip[o.methodName]=(byShip[o.methodName]||0)+o.total;
    byDay[d(o.at)]=(byDay[d(o.at)]||0)+o.total;
    o.items.forEach(i=>{byCat[catOf(i.c).name]=(byCat[catOf(i.c).name]||0)+i.pr*i.q;
      byProd[i.n]=byProd[i.n]||{q:0,s:0}; byProd[i.n].q+=i.q; byProd[i.n].s+=i.pr*i.q})});
  const rev=ord.reduce((s,o)=>s+o.total,0);
  const sec=(t,obj)=>[[t,'مبلغ فروش','سهم'],...Object.entries(obj).sort((a,b)=>b[1]-a[1])
    .map(([k,v])=>[k,v,rev?Math.round(v/rev*100)/100:0]),[]];
  add('گزارش فروش',[
    ['شاخص','مقدار'],
    ['تعداد سفارش',ord.length],
    ['فروش کل (تومان)',rev],
    ['میانگین سبد',ord.length?Math.round(rev/ord.length):0],
    ['تعداد اقلام فروخته‌شده',ord.reduce((s,o)=>s+o.items.reduce((a,i)=>a+i.q,0),0)],
    ['میانگین رضایت',feedback.length?Math.round(feedback.reduce((s,f)=>s+f.rating,0)/feedback.length*10)/10:''],
    ['تاریخ گزارش',dt(Date.now())],[],
    ...sec('فروش بر اساس شهر',byCity),
    ...sec('فروش بر اساس دسته',byCat),
    ...sec('فروش بر اساس روش ارسال',byShip),
    ...sec('فروش روزانه',byDay)
  ],[30,18,10]);

  /* ۴ پرفروش‌ها */
  add('پرفروش‌ترین محصولات',[['محصول','تعداد فروش','مبلغ فروش'],
    ...Object.entries(byProd).sort((a,b)=>b[1].q-a[1].q).map(([k,v])=>[k,v.q,v.s])],[36,13,16]);

  /* ۵ کاربران */
  const uinfo=[...users].map(u=>{
    const mine=orders.filter(o=>o.phone===u.phone);
    return [u.name, u.phone, d(u.at), u.lastLogin?d(u.lastLogin):'', CITY_NAME[u.city]||'',
            u.address||'', u.postal||'', mine.length, mine.reduce((t,o)=>t+o.total,0),
            mine.length?d(Math.max(...mine.map(o=>o.at))):'—'];
  }).sort((a,b)=>b[8]-a[8]);
  add('کاربران',[['نام و نام خانوادگی','موبایل','تاریخ ثبت‌نام','آخرین ورود','شهر','نشانی',
                  'کد پستی','تعداد سفارش','مجموع خرید','تاریخ آخرین سفارش'],...uinfo],
      [24,15,14,14,12,38,13,12,16,16]);

  /* ۶ بازخوردها */
  add('بازخوردها',[['تاریخ','امتیاز','شهر','کد سفارش','متن نظر'],
    ...[...feedback].sort((a,b)=>b.at-a.at).map(f=>[d(f.at),f.rating,CITY_NAME[f.city]||'',f.order||'',f.text||''])],
    [13,9,12,13,50]);

  /* ۷ محصولات */
  add('محصولات',[['نام','برند','دسته','قیمت','قیمت قبل از تخفیف','درصد تخفیف','موجودی',
      'تعداد در بسته','سایز','ضخامت','جنس','برچسب','توضیح'],
    ...products.map(p=>[p.n,p.b,catOf(p.c).name,p.pr,p.old||'',
      p.old&&p.old>p.pr?Math.round((p.old-p.pr)/p.old*100):'',p.stock??'',
      p.count||'',p.size||'',p.thickness||'',p.material||'',p.tag||'',p.d])],
    [34,14,18,13,17,11,10,14,20,14,16,14,45]);

  const stamp=new Date().toLocaleDateString('fa-IR').replace(/\//g,'-');
  XLSX.writeFile(wb,`سنسا-گزارش-${stamp}.xlsx`);
  toast('فایل اکسل ساخته شد.');
}
$('xlsxBtn').onclick=exportXLSX;

/* --- پشتیبان --- */
$('exportBtn').onclick=()=>{
  const data={products,cats,menu,orders,users,feedback,settings};
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify(data,null,2)],{type:'application/json'}));
  a.download='sensa-backup.json';a.click()};
$('tgBackupBtn').onclick=async()=>{
  const b=$('tgBackupBtn'), old=b.textContent;
  b.disabled=true; b.textContent='در حال فرستادن…';
  try{
    const r=await req('/api/admin/backup',{method:'POST',asAdmin:true,body:{}});
    toast(`پشتیبان فرستاده شد (${fa(Math.round(r.size/1024))} کیلوبایت).`);
  }catch(e){ toast(e.message) }
  b.disabled=false; b.textContent=old;
};
$('importBtn').onclick=()=>$('jsonFile').click();
$('jsonFile').onchange=e=>{
  const f=e.target.files[0];if(!f)return;
  const r=new FileReader();
  r.onload=async()=>{
    let d; try{ d=JSON.parse(r.result) }catch(err){ toast('فایل معتبر نیست.'); return }

    /* اگر فایل دامپ کامل است و به سرور وصلیم، واقعاً روی سرور برگردانش —
       تا امروز این دکمه فقط نسخهٔ داخل مرورگر را عوض می‌کرد و دیتابیس
       دست‌نخورده می‌ماند، یعنی پشتیبان عملاً راه بازگشتی نداشت. */
    if(ONLINE && d && d._tables){
      const n=Object.values(d._tables).reduce((a,x)=>a+(Array.isArray(x)?x.length:0),0);
      const when=d._meta&&d._meta.at ? new Date(d._meta.at).toLocaleString('fa-IR') : 'نامعلوم';
      if(!confirm(`این کار همهٔ داده‌های فعلی فروشگاه را با این فایل جایگزین می‌کند.\n\n`+
                  `تاریخ فایل: ${when}\nتعداد ردیف: ${fa(n)}\n\n`+
                  `پیش از شروع، یک پشتیبان از وضعیت فعلی گرفته و در ربات فرستاده می‌شود.\n`+
                  `ادامه بدهم؟`)) { e.target.value=''; return }
      const typed=prompt('برای تأیید نهایی، کلمهٔ «بازگردانی» را بنویسید:');
      if((typed||'').trim()!=='بازگردانی'){ toast('لغو شد.'); e.target.value=''; return }
      toast('در حال بازگرداندن…');
      try{
        const res=await req('/api/admin/restore',{method:'POST',asAdmin:true,
          body:{confirm:'بازگردانی', backup:d}});
        const rows=res.restored.reduce((a,x)=>a+x.rows,0);
        toast(`بازگردانده شد — ${fa(res.restored.length)} جدول، ${fa(rows)} ردیف.`);
        setTimeout(()=>location.reload(),1400);
      }catch(err){ toast('بازگردانده نشد: '+err.message) }
      e.target.value=''; return;
    }

    /* فایل قدیمی یا حالت آفلاین: همان رفتار قبلی، فقط در مرورگر */
    try{
      if(Array.isArray(d)){products=d}
      else{products=d.products||products;cats=d.cats||cats;menu=d.menu||menu;orders=d.orders||orders;users=d.users||users;feedback=d.feedback||feedback;settings=Object.assign(settings,d.settings||{})}
      save();saveCats();saveMenu();saveOrders();saveUsers();saveFb();saveSet();render();updateCart();paintAcctBtn();drawPanel();
      toast(ONLINE?'در مرورگر بازیابی شد (این فایل دامپ کامل نیست).':'بازیابی انجام شد.');
    }catch(err){ toast('فایل معتبر نیست.') }
  };
  r.readAsText(f);e.target.value=''};
$('passBtn').onclick=async()=>{
  const u=prompt('نام کاربری جدید:',AUTH().u);if(u===null)return;
  const p=prompt('رمز عبور جدید (حداقل ۶ کاراکتر):');if(!p)return;
  if(p.length<6){toast('رمز باید حداقل ۶ کاراکتر باشد.');return}
  const user=u.trim()||'admin';
  if(ONLINE){
    try{
      await req('/api/admin/password',{method:'POST',asAdmin:true,body:{user,pass:p}});
      store.set('sensa_auth',{u:user,p});
      toast('روی سرور ذخیره شد. از این به بعد با رمز جدید وارد شوید.');
    }catch(e){ toast('ذخیره نشد: '+e.message) }
    return;
  }
  store.set('sensa_auth',{u:user,p});toast('نام کاربری و رمز تغییر کرد.')};

document.addEventListener('keydown',e=>{if(e.key==='Escape'){closeD();loginModal.classList.remove('open');
  AM.classList.remove('open');$('acctModal').classList.remove('open');chat.classList.remove('open')}});
let rz;addEventListener('resize',()=>{clearTimeout(rz);rz=setTimeout(render,260)});
/* بخش «سؤالی داری؟» در پاورقی — ربات‌ها اول، بعد راه‌های دیگر اگر پر شده باشند */
```


<a id="publicchatjs"></a>
## `public/chat.js`

```js
/* گفت‌وگوی درون‌برنامه‌ای — سمتِ مرورگر
   =================================================================
   مثل shared.js یک فایل است و هر دو کارتابل همان را بار می‌کنند، و
   مثل آن اسکریپتِ معمولی است نه ماژول، تا به apiCall و KARTABL_SLUGِ
   خودِ صفحه برسد.

   تفاوتش با بخشِ مشترک در یک جمله: آن‌جا ردیف‌ها عوض می‌شوند، این‌جا
   پیام‌ها اضافه می‌شوند. پس هیچ چیزی «ذخیره» نمی‌شود — فرستاده
   می‌شود — و تازه‌سازی به‌جای «کلِ جدول را دوباره بده»، «بعد از این
   شماره چه آمده؟» است.

   صدایش هم عمداً با صدای خبرِ کارها فرق دارد: دو خبرِ متفاوت که یک
   صدا بدهند، یعنی آدم هر بار باید نگاه کند تا بفهمد کدام بود. */
(function () {
  "use strict";

  var ROOMS = [];
  var LOG = {};              /* id → { msgs: [], since: 0, el, seenAt } */
  var POLL_MS = 5000;
  var MUTE_KEY = "chatNoteMute";
  var news = { since: 0, ready: false, timer: null, busy: false, unread: {} };

  var esc = function (t) {
    return String(t == null ? "" : t)
      .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;").replace(/'/g, "&#39;");
  };
  var faNum = function (n) {
    return String(n).replace(/[0-9]/g, function (d) { return "۰۱۲۳۴۵۶۷۸۹"[d]; });
  };
  function me() { return window.KARTABL_SLUG || ""; }

  /* ---------- شیوه‌نامه ---------- */
  var CSS = [
    ".ch-panel{display:flex;flex-direction:column;gap:12px}",
    ".ch-head{display:flex;align-items:center;gap:10px;flex-wrap:wrap;",
    "  padding-bottom:10px;border-bottom:1px solid var(--card-border)}",
    ".ch-head .t{font-size:13px;font-weight:700;color:var(--ink)}",
    ".ch-head .who{font-size:11.5px;color:var(--ink-faint);flex:1;min-width:0;",
    "  overflow:hidden;text-overflow:ellipsis;white-space:nowrap}",
    ".ch-bell{background:transparent;border:1px solid var(--card-border);border-radius:8px;",
    "  font-size:12.5px;line-height:1;padding:5px 8px;cursor:pointer;color:var(--ink-soft);flex:none}",
    ".ch-bell:hover{border-color:var(--brass);color:var(--brass)}",
    ".ch-bell.off{opacity:.6}",

    /* دفترِ پیام‌ها. قدِ ثابت دارد و خودش می‌لغزد: اگر با صفحه بلند
       می‌شد، هر پیامِ تازه کادرِ نوشتن را از دیدِ آدم بیرون می‌برد. */
    ".ch-log{display:flex;flex-direction:column;gap:8px;",
    "  height:min(54vh,460px);overflow-y:auto;padding:4px 2px;scroll-behavior:smooth}",
    ".ch-day{align-self:center;font-size:11px;color:var(--ink-faint);",
    "  background:var(--paper-2,var(--paper,#EEF2F6));border:1px solid var(--card-border);",
    "  border-radius:999px;padding:3px 12px;margin:6px 0 2px}",
    ".ch-m{max-width:min(78%,560px);align-self:flex-start;position:relative;",
    "  background:var(--white);border:1px solid var(--card-border);border-radius:14px;",
    "  border-start-start-radius:4px;padding:8px 12px 7px}",
    /* پیامِ خودِ آدم آن طرف می‌نشیند و رنگِ هویت می‌گیرد — تا بی‌خواندنِ
       نام، معلوم باشد کدام مالِ کیست. */
    ".ch-m.me{align-self:flex-end;background:var(--brass-bg);border-color:transparent;",
    "  border-start-start-radius:14px;border-start-end-radius:4px}",
    ".ch-m .nm{font-size:11px;font-weight:700;color:var(--brass-ink,#1A4FA3);margin-bottom:3px}",
    ".ch-m .bd{font-size:13px;line-height:1.95;color:var(--ink);",
    "  white-space:pre-wrap;overflow-wrap:anywhere}",
    ".ch-m .tm{font-size:10.5px;color:var(--ink-faint);margin-top:4px;text-align:end}",
    ".ch-m .x{position:absolute;inset-block-start:4px;inset-inline-start:4px;",
    "  background:transparent;border:0;color:var(--ink-faint);font-size:11px;line-height:1;",
    "  padding:3px 5px;border-radius:6px;cursor:pointer;opacity:0;transition:opacity .15s}",
    ".ch-m:hover .x{opacity:1}",
    ".ch-m .x:hover{color:var(--red-ink,#A6222B)}",
    ".ch-empty{margin:auto;text-align:center;color:var(--ink-faint);font-size:12.5px;line-height:2}",

    ".ch-new{display:flex;gap:8px;align-items:flex-end}",
    ".ch-in{flex:1;min-width:0;font-family:var(--font-body);font-size:13px;line-height:1.9;",
    "  background:var(--white);border:1px solid var(--card-border);border-radius:12px;",
    "  color:var(--ink);padding:9px 12px;resize:none;max-height:120px;box-sizing:border-box}",
    ".ch-in:focus{outline:none;border-color:var(--brass)}",
    ".ch-send{flex:none;white-space:nowrap}",
    ".ch-dot{min-width:18px;height:18px;padding:0 5px;border-radius:9px;margin-inline-start:auto;",
    "  background:var(--red-ink,#A6222B);color:#fff;font-size:10.5px;font-weight:700;",
    "  display:inline-flex;align-items:center;justify-content:center;flex:none}",

    /* خبرِ پیامِ تازه. اگر shared.js ظرفِ خودش را ساخته باشد، همان‌جا
       می‌نشیند تا دو ستونِ خبر روی هم نیفتند. */
    ".chn-wrap{position:fixed;inset-block-end:18px;inset-inline-end:18px;z-index:80;",
    "  display:flex;flex-direction:column;gap:9px;max-width:330px;pointer-events:none}",
    ".chn{pointer-events:auto;background:var(--white);border:1px solid var(--card-border);",
    "  border-inline-start:3px solid var(--brass);border-radius:13px;padding:11px 14px;",
    "  box-shadow:0 10px 30px rgba(11,37,69,.18);cursor:pointer;",
    "  display:flex;gap:10px;align-items:flex-start;animation:chnIn .22s ease-out}",
    "@keyframes chnIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}",
    ".chn.go{opacity:0;transform:translateY(8px);transition:opacity .3s,transform .3s}",
    ".chn .ic{font-size:16px;line-height:1.4;flex:none}",
    ".chn .bd{min-width:0;flex:1}",
    ".chn .hd{font-size:11.5px;font-weight:700;color:var(--ink-soft);margin-bottom:3px}",
    ".chn .tx{font-size:12.5px;color:var(--ink);line-height:1.8;",
    "  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}",
    ".chn .mt{font-size:11px;color:var(--ink-faint);margin-top:4px}",
    ".chn .x{background:transparent;border:0;color:var(--ink-faint);font-size:12px;",
    "  cursor:pointer;padding:2px 5px;border-radius:6px;line-height:1;flex:none}",
    "@media (max-width:860px){.ch-log{height:min(46vh,380px)}.ch-m{max-width:88%}}",

    /* ---- دکمهٔ شناورِ گفت‌وگو ----
       نوارِ کنار همیشه جلوِ چشم نیست: روی گوشی تا شده، و روی صفحهٔ
       بزرگ وقتی آدم پایینِ یک جدولِ بلند است، بالای صفحه مانده. این
       دکمه از هر جای کارتابل یک کلیک تا گفت‌وگو فاصله دارد و شمارِ
       نخوانده‌ها را همان‌جا نشان می‌دهد.

       چپِ پایین. ستونِ خبرها هم همان‌جاست (inset-inline-end در صفحهٔ
       راست‌به‌چپ یعنی چپ)، پس ستونِ خبر بالاتر می‌نشیند تا روی دکمه
       نیفتد — قاعده‌اش پایینِ همین فایل است.

       left/bottom عمداً فیزیکی‌اند نه منطقی: با inset-inline-start
       در صفحهٔ راست‌به‌چپ راست می‌افتاد. */
    ".ch-fab-wrap{position:fixed;bottom:20px;left:20px;z-index:81;",
    "  display:flex;flex-direction:column;align-items:flex-start;gap:12px}",
    ".ch-fab{position:relative;width:56px;height:56px;border-radius:50%;flex:none;",
    "  display:flex;align-items:center;justify-content:center;cursor:pointer;border:0;padding:0;",
    "  background:linear-gradient(145deg,var(--brass),var(--brass-deep,var(--brass)));",
    "  color:#fff;",
    "  box-shadow:0 10px 26px rgba(11,37,69,.30), inset 0 1px 0 rgba(255,255,255,.22);",
    "  transition:transform .16s cubic-bezier(.2,.8,.3,1), box-shadow .16s}",
    ".ch-fab svg{width:25px;height:25px;display:block}",
    /* حلقهٔ نازکِ دورش در تم شب از زمینه جدایش می‌کند */
    ".ch-fab::after{content:'';position:absolute;inset:-3px;border-radius:50%;",
    "  border:1px solid color-mix(in srgb,var(--brass) 28%,transparent);pointer-events:none}",
    ".ch-fab:hover{transform:translateY(-3px) scale(1.04);",
    "  box-shadow:0 16px 34px rgba(11,37,69,.36), inset 0 1px 0 rgba(255,255,255,.25)}",
    ".ch-fab:active{transform:translateY(-1px) scale(.99)}",
    ".ch-fab:focus-visible{outline:2px solid var(--brass-ink,#1A4FA3);outline-offset:4px}",
    ".ch-fab .n{position:absolute;top:-2px;right:-2px;min-width:21px;height:21px;",
    "  padding:0 6px;border-radius:11px;background:var(--red-ink,#A6222B);color:#fff;",
    "  font-size:11px;font-weight:700;display:flex;align-items:center;justify-content:center;",
    "  box-shadow:0 0 0 2.5px var(--paper,#EEF2F6)}",
    /* نخوانده که هست، یک بار آرام نبض می‌زند — نه بی‌وقفه، که آزار شود */
    ".ch-fab .n{animation:chPulse 1.6s ease-out 2}",
    "@keyframes chPulse{0%{box-shadow:0 0 0 2.5px var(--paper,#EEF2F6),0 0 0 2.5px rgba(166,34,43,.5)}",
    "  70%{box-shadow:0 0 0 2.5px var(--paper,#EEF2F6),0 0 0 12px rgba(166,34,43,0)}",
    "  100%{box-shadow:0 0 0 2.5px var(--paper,#EEF2F6)}}",
    "@media (prefers-reduced-motion:reduce){.ch-fab .n{animation:none}",
    "  .ch-fab:hover{transform:none}}",
    ".ch-pop{width:min(290px,calc(100vw - 36px));background:var(--white);",
    "  border:1px solid var(--card-border);border-radius:16px;overflow:hidden;",
    "  box-shadow:0 18px 44px rgba(11,37,69,.24);animation:chnIn .18s ease-out}",
    ".ch-pop[hidden]{display:none}",
    ".ch-pop-h{display:flex;align-items:center;justify-content:space-between;gap:8px;",
    "  padding:11px 14px;border-bottom:1px solid var(--card-border);",
    "  font-size:12.5px;font-weight:700;color:var(--ink)}",
    ".ch-pop-h button{background:transparent;border:0;color:var(--ink-faint);font-size:12px;",
    "  cursor:pointer;padding:3px 6px;border-radius:6px;line-height:1}",
    ".ch-pop-h button:hover{background:var(--paper-2,var(--paper,#EEF2F6));color:var(--ink)}",
    ".ch-pop-list{max-height:min(46vh,340px);overflow-y:auto;padding:6px}",
    ".ch-pop-row{display:flex;align-items:center;gap:9px;width:100%;text-align:start;",
    "  font-family:var(--font-body);font-size:12.5px;color:var(--ink);cursor:pointer;",
    "  background:transparent;border:1px solid transparent;border-radius:11px;padding:8px 10px}",
    ".ch-pop-row:hover{background:var(--paper-2,var(--paper,#EEF2F6));border-color:var(--card-border)}",
    ".ch-pop-row .ic{font-size:15px;line-height:1;flex:none}",
    ".ch-pop-row .nm{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}",
    ".ch-pop-row .og{font-size:10.5px;color:var(--ink-faint);display:block;",
    "  overflow:hidden;text-overflow:ellipsis;white-space:nowrap}",
    ".ch-pop-row .n{min-width:19px;height:19px;padding:0 5px;border-radius:10px;flex:none;",
    "  background:var(--red-ink,#A6222B);color:#fff;font-size:10.5px;font-weight:700;",
    "  display:flex;align-items:center;justify-content:center}",
    "@media (max-width:760px){.ch-fab-wrap{bottom:16px;left:16px}",
    "  .ch-fab{width:50px;height:50px}.ch-fab svg{width:23px;height:23px}}",
    "@media print{.ch-fab-wrap{display:none}}",
    /* خبرها هم همین گوشه می‌نشینند: inset-inline-end در صفحهٔ
       راست‌به‌چپ یعنی چپ. پس وقتی دکمهٔ شناور هست، ستونِ خبر بالاتر
       می‌رود تا رویش نیفتد — هم خبرهای گفت‌وگو، هم خبرهای کارها. */
    "body.chat-fab .chn-wrap,body.chat-fab .shn-wrap{bottom:92px;inset-block-end:92px}",
    "@media (max-width:760px){body.chat-fab .chn-wrap,body.chat-fab .shn-wrap{",
    "  bottom:80px;inset-block-end:80px}}"
  ].join("\n");

  function addCss() {
    if (document.getElementById("chatCss")) return;
    var st = document.createElement("style");
    st.id = "chatCss"; st.textContent = CSS;
    document.head.appendChild(st);
  }

  /* ---------- صدا ----------
     عمداً با صدای خبرِ کارها فرق دارد: آن یکی دو نتِ جدا از هم است،
     این یکی یک سُرِ رو به بالا. دو خبرِ متفاوت که یک صدا بدهند یعنی
     آدم هر بار باید نگاه کند تا بفهمد کدام بود. */
  var actx = null;
  function wakeAudio() {
    if (actx) { if (actx.state === "suspended") actx.resume(); return; }
    var C = window.AudioContext || window.webkitAudioContext;
    if (!C) return;
    try { actx = new C(); } catch (e) { actx = null; }
  }
  document.addEventListener("pointerdown", wakeAudio, { once: true });
  document.addEventListener("keydown", wakeAudio, { once: true });

  function muted() {
    try { return localStorage.getItem(MUTE_KEY) === "1"; } catch (e) { return false; }
  }
  function setMuted(v) {
    try { localStorage.setItem(MUTE_KEY, v ? "1" : "0"); } catch (e) { }
  }

  function chatDing() {
    if (muted()) return;
    wakeAudio();
    if (!actx || actx.state !== "running") return;
    try {
      var t0 = actx.currentTime;
      var o = actx.createOscillator(), g = actx.createGain();
      o.type = "triangle";
      o.frequency.setValueAtTime(430, t0);
      o.frequency.exponentialRampToValueAtTime(860, t0 + 0.09);
      g.gain.setValueAtTime(0.0001, t0);
      g.gain.exponentialRampToValueAtTime(0.13, t0 + 0.015);
      g.gain.exponentialRampToValueAtTime(0.0001, t0 + 0.22);
      o.connect(g); g.connect(actx.destination);
      o.start(t0); o.stop(t0 + 0.24);
    } catch (e) { /* صدا تزئینی است */ }
  }

  /* ---------- جای دکمه در نوار ----------
     همان قاعدهٔ shared.js: پیش از دکمه‌های ابزاری. سرفصلِ گروه هم
     همان است و با همان کلید ساخته می‌شود، پس اگر بخشِ مشترکی از همان
     گروه هم باشد، هر دو زیرِ یک سرفصل می‌نشینند. */
  var TOOL_VIEWS = ["personal", "datetools", "report", "veeam", "assistant", "guide", "settings"];
  /* دکمه‌های نوار حالا داخلِ گروه‌اند («.nav-grp > .nav-gbody»)، پس
     خودِ دکمه فرزندِ مستقیمِ نوار نیست و insertBefore رویش خطا می‌دهد
     — یک بار همین شد و بخش‌های اشتراکی اصلاً در نوار نیامدند.
     این‌جا گروهِ همان دکمه برگردانده می‌شود، که فرزندِ مستقیم است.
     بخش‌های تزریقی سرفصلِ خودشان را دارند و پیش از گروهِ «ابزار»
     می‌نشینند. */
  function navAnchor(nav) {
    for (var i = 0; i < TOOL_VIEWS.length; i++) {
      var b = nav.querySelector('.navbtn[data-view="' + TOOL_VIEWS[i] + '"]');
      if (b) return (b.closest && b.closest('.nav-grp')) || b;
    }
    return null;
  }
  function inGroup(el) {
    var v = String(el.getAttribute("data-view") || "");
    return v.indexOf("vshare-") === 0 || v.indexOf("shared-") === 0 || v.indexOf("chat-") === 0;
  }

  function navOf(id) { return document.querySelector('.navbtn[data-view="chat-' + id + '"]'); }

  /* «برو سرِ پیام‌های نخوانده» — زنگولهٔ نوارِ بالا از این‌جا صدا
     می‌زند. کدام اتاق نخوانده دارد را فقط همین فایل می‌داند، پس
     انتخابش هم همین‌جاست: پرنخوانده‌ترین اتاق باز می‌شود، و اگر
     هیچ‌کدام نخوانده نداشت، فهرستِ گفت‌وگوها. */
  window.CHAT_GO = function () {
    var best = "", n = 0;
    for (var k in news.unread) {
      var v = news.unread[k] || 0;
      if (v > n) { n = v; best = k; }
    }
    var b = best ? navOf(best) : null;
    if (b) { b.scrollIntoView({ block: "nearest" }); b.click(); return true; }
    var w = fab();
    var fb = w && w.querySelector(".ch-fab");
    if (fb) { fb.click(); return true; }
    /* نه اتاقی در نوار، نه دکمهٔ شناور: دستِ‌کم اولین گفت‌وگو */
    var any = ROOMS.length ? navOf(ROOMS[0].id) : null;
    if (any) { any.click(); return true; }
    return false;
  };

  function mount(room) {
    var vid = "view-chat-" + room.id;
    if (document.getElementById(vid)) return;
    var nav = document.querySelector(".nav-list");
    var host = document.querySelector(".content");
    if (!nav || !host) return;
    addCss();

    var btn = document.createElement("button");
    btn.className = "navbtn";
    btn.setAttribute("data-view", "chat-" + room.id);
    btn.innerHTML = '<span class="ic">💬</span> ' + esc(room.title);

    var before = navAnchor(nav);
    if (room.orgPath) {
      var key = "org-" + room.org;
      var head = nav.querySelector('[data-shorg="' + key + '"]');
      if (!head) {
        head = document.createElement("div");
        head.className = "sh-org";
        head.setAttribute("data-shorg", key);
        head.textContent = room.orgPath;
        head.title = room.orgPath;
        nav.insertBefore(head, before || null);
      }
      /* بعد از سرفصلِ خودش و بعد از هر بخشی که زیرِ همان سرفصل است */
      var at = head.nextSibling;
      while (at && at.classList && at.classList.contains("navbtn") && inGroup(at)) at = at.nextSibling;
      btn.classList.add("sh-ingroup");
      nav.insertBefore(btn, at || before || null);
    } else {
      nav.insertBefore(btn, before || null);
    }

    var sec = document.createElement("section");
    sec.className = "view";
    sec.id = vid;
    sec.innerHTML =
      '<div class="section-title">💬 ' + esc(room.title) + "</div>" +
      '<div class="section-sub">گفت‌وگوی گروهی — هر کس بنویسد، بقیه همان‌جا می‌بینند. ' +
        "پیام‌ها می‌مانند و پاک نمی‌شوند؛ فقط نویسندهٔ هر پیام می‌تواند مالِ خودش را بردارد.</div>" +
      '<div class="panel ch-panel">' +
        '<div class="ch-head">' +
          '<span class="t">' + esc(room.title) + "</span>" +
          '<span class="who">' + esc(whoLine(room)) + "</span>" +
          '<button type="button" class="ch-bell" data-chbell="1"></button>' +
        "</div>" +
        '<div class="ch-log" id="ch-log-' + esc(room.id) + '"></div>' +
        '<div class="ch-new">' +
          '<textarea class="ch-in" rows="1" maxlength="1500" ' +
            'placeholder="پیامتان را بنویسید…"></textarea>' +
          '<button type="button" class="btn btn-main ch-send">فرستادن</button>' +
        "</div>" +
        '<div class="hint2">Enter می‌فرستد، Shift+Enter خطِ تازه می‌سازد.</div>' +
      "</div>";
    host.appendChild(sec);

    LOG[room.id] = { msgs: [], since: -1, el: sec };

    var inp = sec.querySelector(".ch-in");
    var send = function () { sendMsg(room, inp); };
    sec.querySelector(".ch-send").addEventListener("click", send);
    inp.addEventListener("keydown", function (e) {
      if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); send(); }
    });
    /* کادر با متن بلند می‌شود، تا سقفی که CSS گذاشته */
    inp.addEventListener("input", function () {
      inp.style.height = "auto";
      inp.style.height = Math.min(inp.scrollHeight, 120) + "px";
    });

    sec.querySelector(".ch-log").addEventListener("click", function (e) {
      var x = e.target.closest ? e.target.closest("[data-chdel]") : null;
      if (x) dropMsg(room, Number(x.getAttribute("data-chdel")));
    });

    /* عوض کردنِ نما کارِ خودِ این دکمه است: setupNavِ صفحه فقط به
       دکمه‌هایی که سرِ بارِ صفحه بوده‌اند شنونده بسته، و این یکی
       بعدتر ساخته شده. بی این، زدنِ دکمه هیچ کاری نمی‌کرد. */
    btn.addEventListener("click", function () {
      var all = document.querySelectorAll(".navbtn");
      for (var i = 0; i < all.length; i++) all[i].classList.remove("active");
      btn.classList.add("active");
      var vs = document.querySelectorAll(".view");
      for (var j = 0; j < vs.length; j++) vs[j].classList.remove("active");
      sec.classList.add("active");
      clearDot(room.id);
      pull(room, true);
      setTimeout(function () { inp.focus(); }, 60);
    });
    paintBells();
  }

  function whoLine(room) {
    var n = (room.people || []).length;
    if (!n) return "";
    var names = room.people.map(function (p) { return p.name; });
    return faNum(n) + " عضو — " + names.join("، ");
  }

  /* ---------- خواندن و نوشتن ---------- */

  async function pull(room, fresh) {
    var st = LOG[room.id];
    if (!st) return;
    try {
      /* بارِ اول کلِ آخرین صفحه، بعدش فقط «بعد از این شماره» */
      var q = (fresh && st.since < 0) ? "" : "?since=" + Math.max(0, st.since);
      var r = await apiCall("/chat/" + room.id + q);
      if (!r.ok) return;
      var list = r.data.msgs || [];
      if (st.since < 0) st.msgs = [];
      for (var i = 0; i < list.length; i++) take(st, list[i]);
      if (st.since < 0) st.since = 0;
      render(room);
    } catch (e) { /* شبکه قطع بود؛ نوبتِ بعد */ }
  }

  /* یک سطر از سرور: یا پیامِ تازه است، یا سنگِ قبرِ پیامی که رفته.
     هر دو شماره دارند و شماره جلو می‌رود، وگرنه برداشتنِ یک پیام
     هیچ‌وقت به مرورگرِ آن یکی نمی‌رسید. */
  function take(st, m) {
    st.since = Math.max(st.since, m.id);
    if (m.gone) {
      st.msgs = st.msgs.filter(function (x) { return x.id !== m.gone; });
      return;
    }
    if (!st.msgs.some(function (x) { return x.id === m.id; })) st.msgs.push(m);
  }

  async function sendMsg(room, inp) {
    var text = String(inp.value || "").trim();
    if (!text) return;
    inp.disabled = true;
    try {
      var r = await apiCall("/chat/" + room.id + "/send",
        { method: "POST", body: JSON.stringify({ body: text }) });
      if (!r.ok) { alert(r.data.error || "فرستاده نشد."); return; }
      inp.value = "";
      inp.style.height = "auto";
      var st = LOG[room.id];
      var m = r.data.msg;
      if (st && m) { take(st, m); render(room, true); }
      /* پیامِ خودمان نباید دوباره به‌عنوان خبر برگردد */
      news.since = Math.max(news.since, (m && m.id) || 0);
    } finally {
      inp.disabled = false;
      inp.focus();
    }
  }

  async function dropMsg(room, id) {
    if (!confirm("این پیام برداشته شود؟")) return;
    var r = await apiCall("/chat/" + room.id + "/del",
      { method: "POST", body: JSON.stringify({ id: id }) });
    if (!r.ok) { alert(r.data.error || "نشد."); return; }
    var st = LOG[room.id];
    if (!st) return;
    st.msgs = st.msgs.filter(function (x) { return x.id !== id; });
    render(room);
  }

  /* ---------- نمایش ---------- */

  function clock(ms) {
    try {
      return faNum(new Intl.DateTimeFormat("fa-IR", {
        hour: "2-digit", minute: "2-digit", hour12: false
      }).format(new Date(ms)));
    } catch (e) { return ""; }
  }
  function dayKey(ms) {
    try {
      return new Intl.DateTimeFormat("fa-IR", {
        year: "numeric", month: "2-digit", day: "2-digit"
      }).format(new Date(ms));
    } catch (e) { return ""; }
  }

  function nameOf(room, slug) {
    var p = (room.people || []).find(function (x) { return x.slug === slug; });
    return p ? p.name : slug;
  }

  function render(room, force) {
    var st = LOG[room.id];
    var log = st && st.el && st.el.querySelector(".ch-log");
    if (!log) return;
    /* اگر آدم بالا رفته و دارد قدیمی‌ها را می‌خواند، نباید به‌زور
       پایین کشیده شود — مگر پیامِ خودش باشد. */
    var near = force || (log.scrollHeight - log.scrollTop - log.clientHeight) < 60;

    if (!st.msgs.length) {
      log.innerHTML = '<div class="ch-empty">هنوز پیامی نیست.<br>اولین حرف را شما بزنید.</div>';
      return;
    }
    var out = [], last = "";
    for (var i = 0; i < st.msgs.length; i++) {
      var m = st.msgs[i];
      var d = dayKey(m.at);
      if (d && d !== last) { out.push('<div class="ch-day">' + faNum(d) + "</div>"); last = d; }
      var mine = m.who === me();
      out.push('<div class="ch-m' + (mine ? " me" : "") + '" data-id="' + m.id + '">' +
        (mine ? '<button type="button" class="x" data-chdel="' + m.id + '" title="برداشتن">✕</button>' : "") +
        (mine ? "" : '<div class="nm">' + esc(nameOf(room, m.who)) + "</div>") +
        '<div class="bd">' + esc(m.body) + "</div>" +
        '<div class="tm">' + clock(m.at) + "</div>" +
        "</div>");
    }
    log.innerHTML = out.join("");
    if (near) log.scrollTop = log.scrollHeight;
  }

  /* ---------- خبر ---------- */

  function noteWrap() {
    /* ظرفِ خبرِ بخش‌های مشترک، اگر ساخته شده — تا دو ستونِ خبر روی هم
       نیفتند. */
    var w = document.getElementById("shNotes") || document.getElementById("chNotes");
    if (!w) {
      w = document.createElement("div");
      w.id = "chNotes"; w.className = "chn-wrap";
      document.body.appendChild(w);
    }
    return w;
  }

  function toast(room, m) {
    var el = document.createElement("div");
    el.className = "chn";
    el.innerHTML =
      '<span class="ic">💬</span>' +
      '<span class="bd"><span class="hd">' + esc(nameOf(room, m.who)) + "</span>" +
        '<span class="tx">' + esc(m.body) + "</span>" +
        '<span class="mt">' + esc(room.title) + "</span></span>" +
      '<button type="button" class="x" title="بستن">✕</button>';
    var off = function () {
      el.classList.add("go");
      setTimeout(function () { if (el.parentNode) el.parentNode.removeChild(el); }, 320);
    };
    el.querySelector(".x").addEventListener("click", function (e) { e.stopPropagation(); off(); });
    el.addEventListener("click", function () {
      var b = navOf(room.id);
      if (b) { b.scrollIntoView({ block: "nearest" }); b.click(); }
      off();
    });
    var w = noteWrap();
    w.appendChild(el);
    while (w.children.length > 4) w.removeChild(w.firstChild);
    setTimeout(off, 9000);
  }

  /* ---------- دکمهٔ شناور ---------- */

  function fab() { return document.getElementById("chFab"); }

  function buildFab() {
    if (fab() || !ROOMS.length) return;
    var w = document.createElement("div");
    w.id = "chFab";
    w.className = "ch-fab-wrap";
    w.innerHTML =
      '<div class="ch-pop" hidden>' +
        '<div class="ch-pop-h"><span>گفت‌وگوها</span>' +
          '<button type="button" class="x" title="بستن">✕</button></div>' +
        '<div class="ch-pop-list"></div>' +
      "</div>" +
      '<button type="button" class="ch-fab" aria-expanded="false" title="گفت‌وگوها">' +
        /* کشیده می‌شود، نه تایپ: «💬» را هر سیستم‌عامل یک جور می‌کشد —
           در ویندوز آبیِ براق، در مک خاکستری — و کنارِ رنگِ هویتِ
           کارتابل وصله به نظر می‌رسید. */
        '<svg viewBox="0 0 24 24" fill="none" aria-hidden="true" focusable="false">' +
        '<path d="M20.5 11.6c0 4.2-3.8 7.6-8.5 7.6-1 0-2-.15-2.9-.43l-4.3 1.4 1.4-3.6' +
          'C4.9 15.3 3.5 13.6 3.5 11.6 3.5 7.4 7.3 4 12 4s8.5 3.4 8.5 7.6Z" ' +
          'stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"></path>' +
        '<circle cx="8.6" cy="11.6" r="1.15" fill="currentColor"></circle>' +
        '<circle cx="12" cy="11.6" r="1.15" fill="currentColor"></circle>' +
        '<circle cx="15.4" cy="11.6" r="1.15" fill="currentColor"></circle>' +
        '</svg>' +
      "</button>";
    document.body.appendChild(w);
    document.body.classList.add("chat-fab");

    var pop = w.querySelector(".ch-pop");
    var btn = w.querySelector(".ch-fab");
    var shut = function () { pop.hidden = true; btn.setAttribute("aria-expanded", "false"); };
    btn.addEventListener("click", function (e) {
      e.stopPropagation();
      var open = pop.hidden;
      if (open) paintFabList();
      pop.hidden = !open;
      btn.setAttribute("aria-expanded", open ? "true" : "false");
    });
    w.querySelector(".x").addEventListener("click", shut);
    /* زدنِ یک گفت‌وگو یعنی همان را می‌خواهم: همان دکمهٔ نوار زده
       می‌شود، تا یک جا بیشتر بخش را باز نکند و رفتارش همه‌جا یکی
       باشد. */
    w.querySelector(".ch-pop-list").addEventListener("click", function (e) {
      var r = e.target.closest ? e.target.closest("[data-chgo]") : null;
      if (!r) return;
      var b = navOf(r.getAttribute("data-chgo"));
      if (b) { b.scrollIntoView({ block: "nearest" }); b.click(); }
      shut();
    });
    document.addEventListener("click", function (e) {
      if (pop.hidden) return;
      if (e.target.closest && e.target.closest("#chFab")) return;
      shut();
    });
    document.addEventListener("keydown", function (e) { if (e.key === "Escape") shut(); });
    paintFab();
  }

  /* شمارِ روی دکمه: جمعِ نخوانده‌های همهٔ گفت‌وگوها. صفر که شد، نشان
     هم می‌رود — «۰» روی یک نشانِ قرمز، خبرِ بی‌خبری است. */
  function paintFab() {
    var w = fab();
    if (!w) return;
    var n = 0;
    for (var k in news.unread) n += news.unread[k] || 0;
    /* زنگوله‌ی نوارِ بالا هم همین عدد را می‌خواند — یک شمارش، دو جا. */
    window.CHAT_UNREAD = n;
    try { if (window.BELL) window.BELL.refresh(); } catch (e) { }
    var b = w.querySelector(".ch-fab");
    var dot = b.querySelector(".n");
    if (!n) { if (dot) dot.remove(); return; }
    if (!dot) {
      dot = document.createElement("span");
      dot.className = "n";
      b.appendChild(dot);
    }
    dot.textContent = faNum(n);
  }

  function paintFabList() {
    var w = fab();
    if (!w) return;
    w.querySelector(".ch-pop-list").innerHTML = ROOMS.map(function (r) {
      var n = news.unread[r.id] || 0;
      return '<button type="button" class="ch-pop-row" data-chgo="' + esc(r.id) + '">' +
        '<span class="ic">💬</span>' +
        '<span class="nm">' + esc(r.title) +
          (r.orgPath ? '<span class="og">' + esc(r.orgPath) + "</span>" : "") + "</span>" +
        (n ? '<span class="n">' + faNum(n) + "</span>" : "") +
        "</button>";
    }).join("");
  }

  function paintDot(id) {
    var btn = navOf(id);
    if (!btn) return;
    var dot = btn.querySelector(".ch-dot");
    var n = news.unread[id] || 0;
    if (!n) { if (dot) dot.remove(); }
    else {
      if (!dot) {
        dot = document.createElement("span");
        dot.className = "ch-dot";
        btn.appendChild(dot);
      }
      dot.textContent = faNum(n);
    }
    paintFab();
  }
  function clearDot(id) {
    if (!news.unread[id]) return;
    delete news.unread[id];
    paintDot(id);
    paintFabList();
  }

  function open(id) {
    var sec = document.getElementById("view-chat-" + id);
    return !!(sec && sec.classList.contains("active")) && !document.hidden;
  }

  async function newsPull() {
    if (news.busy || !ROOMS.length) return;
    news.busy = true;
    try {
      var r = await apiCall("/chat-news?since=" + news.since);
      if (!r.ok) return;
      var list = r.data.msgs || [];
      var first = !news.ready;
      news.ready = true;
      for (var i = 0; i < list.length; i++) {
        var m = list[i];
        news.since = Math.max(news.since, m.id);
        var room = ROOMS.find(function (x) { return x.id === m.room; });
        if (!room) continue;
        var st = LOG[room.id];
        /* پیام را همان‌جا به دفترِ اتاق هم می‌دهیم: اتاقِ باز بی‌آنکه
           چیزی بپرسد تازه می‌شود. برداشته‌شده‌ها هم از همین راه
           می‌روند. */
        if (st && st.since >= 0 && m.id > st.since) { take(st, m); render(room); }
        /* سنگِ قبر خبر نیست: چیزی اضافه نشده که کسی را صدا بزند. */
        if (m.gone) continue;
        /* اولین دور فقط جا می‌افتد: وگرنه هر بار باز کردنِ کارتابل،
           همهٔ پیام‌های قدیمی یک‌جا خبر می‌شدند. */
        if (first || m.who === me()) continue;
        if (!open(room.id)) {
          news.unread[room.id] = (news.unread[room.id] || 0) + 1;
          paintDot(room.id);
          toast(room, m);
          chatDing();
        }
      }
      if (r.data.top) news.since = Math.max(news.since, r.data.top);
    } catch (e) { /* نوبتِ بعد */ }
    finally { news.busy = false; }
  }

  function paintBells() {
    var on = !muted();
    var all = document.querySelectorAll("[data-chbell]");
    for (var i = 0; i < all.length; i++) {
      all[i].textContent = on ? "🔔" : "🔕";
      all[i].title = on ? "صدای پیام روشن است — برای خاموش کردن بزنید"
                        : "صدای پیام خاموش است — برای روشن کردن بزنید";
      all[i].classList.toggle("off", !on);
    }
  }
  document.addEventListener("click", function (e) {
    var b = e.target.closest ? e.target.closest("[data-chbell]") : null;
    if (!b) return;
    setMuted(!muted());
    paintBells();
    if (!muted()) chatDing();   /* تا بشنود چه چیزی را روشن کرده */
  });

  /* باز کردنِ اتاق یعنی دیدمش */
  document.addEventListener("click", function (e) {
    var b = e.target.closest ? e.target.closest(".navbtn") : null;
    if (!b) return;
    var v = String(b.getAttribute("data-view") || "");
    if (v.indexOf("chat-") === 0) clearDot(v.slice(5));
  });

  /* ---------- راه‌اندازی ---------- */
  async function init() {
    try {
      var r = await apiCall("/chat");
      if (!r.ok) return;
      ROOMS = r.data.rooms || [];
      if (!ROOMS.length) return;
      addCss();
      ROOMS.forEach(mount);
      buildFab();
      /* از همین حالا به بعد خبر است، نه از اولِ تاریخ. */
      news.since = Number(r.data.top) || 0;
      news.ready = false;
      if (!news.timer) {
        newsPull();
        news.timer = setInterval(function () { if (!document.hidden) newsPull(); }, POLL_MS);
        document.addEventListener("visibilitychange", function () {
          if (!document.hidden) newsPull();
        });
      }
    } catch (e) { /* بدونِ گفت‌وگو هم بقیهٔ کارتابل کار می‌کند */ }
  }

  window.initChat = init;
  if (window.KARTABL_CHAT_AUTO !== false) init();
})();
```


<a id="publicsharedjs"></a>
## `public/shared.js`

```js
/* بخش‌های مشترک — سمتِ مرورگر
   =================================================================
   یک فایل است و هر دو کارتابل (فنی و مالی) همین را بار می‌کنند. اگر
   دو نسخه می‌شد، فردا یکی‌شان عوض می‌شد و آن یکی نه.

   اسکریپتِ معمولی است، نه ماژول: پس به apiCall و KARTABL_API که در
   خودِ صفحه تعریف شده‌اند دسترسی دارد — همان کاری که /admin.js در
   فروشگاه می‌کند.

   قاعدهٔ اصلیِ این‌جا: هر ردیف جدا ذخیره می‌شود. دو نفر هم‌زمان باز
   کرده‌اند و اگر کلِ جدول فرستاده شود، آن‌که دیرتر ذخیره کرده کارِ
   اولی را پاک می‌کند. */
(function () {
  "use strict";

  var BOXES = [];          /* تعریفِ بخش‌ها، از سرور */
  var STATE = {};          /* id → { rows: {rid: {...}}, since, timer, el } */
  var POLL_MS = 6000;
  var esc = function (t) {
    return String(t == null ? "" : t)
      .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;").replace(/'/g, "&#39;");
  };
  var faNum = function (n) { return String(n).replace(/[0-9]/g, function (d) { return "۰۱۲۳۴۵۶۷۸۹"[d]; }); };
  var money = function (n) { return faNum(Number(n || 0).toLocaleString("en-US")); };
  /* ارقامِ فارسی/عربی → لاتین. هر جا عددی از متنِ کاربر خوانده می‌شود
     باید از این رد شود، وگرنه «۲۵٬۰۰۰» صفر حساب می‌شود. */
  var enNum = function (v) {
    return String(v)
      .replace(/[\u06F0-\u06F9\u0660-\u0669]/g, function (c) {
        var n = c.charCodeAt(0);
        return String(n >= 0x6F0 ? n - 0x6F0 : n - 0x660);
      })
      .replace(/\u066C/g, "").replace(/\u066B/g, ".");
  };

  function newRid() {
    var a = "abcdefghijklmnopqrstuvwxyz0123456789", out = "";
    var b = new Uint8Array(12);
    (window.crypto || window.msCrypto).getRandomValues(b);
    for (var i = 0; i < b.length; i++) out += a[b[i] % a.length];
    return out;
  }

  /* ---------- شیوه‌نامه ----------
     توکن‌های رنگ از خودِ صفحه می‌آیند، پس در تم شب هم درست درمی‌آید. */
  var CSS = [
    ".sh-bar{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:14px}",
    ".sh-addbar{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}",
    ".sh-live{font-size:11.5px;color:var(--ink-faint);display:flex;align-items:center;gap:6px}",
    ".sh-live .dot{width:7px;height:7px;border-radius:50%;background:var(--green,#2F6B4F);",
    "  box-shadow:0 0 0 0 rgba(47,107,79,.5);animation:shPulse 2.4s infinite}",
    "@keyframes shPulse{0%{box-shadow:0 0 0 0 rgba(47,107,79,.45)}70%{box-shadow:0 0 0 6px rgba(47,107,79,0)}100%{box-shadow:0 0 0 0 rgba(47,107,79,0)}}",
    ".sh-tab input,.sh-tab select,.sh-tab textarea{width:100%;box-sizing:border-box;",
    "  font-family:var(--font-body);font-size:12px;padding:6px 7px;border:1px solid transparent;",
    "  border-radius:7px;background:transparent;color:var(--ink);resize:none}",
    ".sh-tab input:hover,.sh-tab select:hover,.sh-tab textarea:hover{border-color:var(--card-border)}",
    ".sh-tab input:focus,.sh-tab select:focus,.sh-tab textarea:focus{outline:none;",
    "  border-color:var(--brass);background:var(--white);box-shadow:0 0 0 3px rgba(26,79,163,.14)}",
    ".sh-tab td{padding:3px 4px;vertical-align:top}",
    /* جدول خودش را به اندازهٔ محتوا می‌کشد و قاب اسکرولِ افقی
       می‌دهد؛ بهتر از اینکه همه‌چیز توی هم فشرده شود. */
    ".sh-tab th{white-space:nowrap;position:relative}",
    /* متنِ بلند نباید کلِ جدول را بکشد */
    ".sh-tab textarea,.sh-tab .ro{max-width:420px}",
    ".sh-tab td.who{font-size:10.5px;color:var(--ink-faint);white-space:nowrap;padding-top:10px}",
    ".sh-tab textarea{height:32px;min-height:32px;max-height:32px;line-height:1.8;",
    "  overflow:hidden;white-space:nowrap;resize:none}",
    /* هم‌شکلِ دکمهٔ حذفِ بقیهٔ جدول‌های کارتابل: تا دست رویش نرود آرام است */
    ".sh-del{display:inline-flex;align-items:center;justify-content:center;",
    "  width:28px;height:28px;padding:0;box-sizing:border-box;background:transparent;",
    "  border:1px solid transparent;border-radius:8px;color:var(--ink-faint);",
    "  font-size:13px;line-height:1;cursor:pointer;transition:background .14s,color .14s}",
    ".sh-del:hover{background:var(--red-bg,#F6E1E2);color:var(--red-ink,#A6222B)}",
    ".sh-del:active{transform:scale(.94)}",
    ".sh-row.fresh{animation:shFresh 2.2s ease}",
    "@keyframes shFresh{0%{background:var(--brass-bg)}100%{background:transparent}}",
    ".sh-empty{padding:26px 10px;text-align:center;color:var(--ink-faint);font-size:12.5px;line-height:2}",
    ".sh-note{font-size:11.5px;color:var(--ink-faint);line-height:1.9;margin-top:10px}",
    ".sh-sum{font-size:12px;color:var(--ink-soft);font-weight:600}",
    ".sh-filter{font-family:var(--font-body);font-size:12px;padding:5px 8px;border-radius:7px;",
    "  border:1px solid var(--card-border);background:var(--white);color:var(--ink);width:auto}",

    /* ---------- نمای مدیر ----------
       نمودارها این‌جا HTML‌اند نه canvas: شکل‌هایشان میلهٔ انباشتهٔ ساده
       است و با HTML هم تیزتر درمی‌آیند، هم راست‌به‌چپ درست می‌شوند، هم
       اندازه‌شان با قاب جور می‌ماند. رنگِ وضعیت‌ها از پالتِ خودِ کارتابل
       می‌آید و هر بخش برچسبِ مستقیم و فاصله دارد، چون جداییِ tritan در
       سنجه زیرِ هشت بود و رنگ به‌تنهایی کافی نیست. */
    /* ---------- خبرِ کارِ تازه ----------
       نوارِ کنار سمتِ راست است، پس خبرها سمتِ چپ می‌نشینند تا رویش
       نیفتند. */
    /* نشانِ خوانده‌نشده روی دکمهٔ نوار کنار: خبر بعد از چند ثانیه
       می‌رود، ولی آدمی که سرِ میزش نبوده باید بعداً هم بفهمد. */
    ".navbtn .shn-dot{display:inline-flex;align-items:center;justify-content:center;",
    "  min-width:18px;height:18px;padding:0 5px;border-radius:9px;margin-inline-start:auto;",
    "  background:var(--brass);color:#fff;font-size:10.5px;font-weight:700;",
    "  font-variant-numeric:tabular-nums;line-height:1;flex:none}",
    ".sh-bell{background:transparent;border:1px solid var(--card-border);border-radius:8px;",
    "  font-size:12.5px;line-height:1;padding:5px 8px;cursor:pointer;color:var(--ink-soft)}",
    ".sh-bell:hover{border-color:var(--brass);color:var(--brass)}",
    ".sh-bell.off{opacity:.6}",
    ".shn-wrap{position:fixed;inset-block-end:18px;inset-inline-end:18px;z-index:80;",
    "  display:flex;flex-direction:column;gap:9px;max-width:330px;pointer-events:none}",
    ".shn{pointer-events:auto;background:var(--white);border:1px solid var(--card-border);",
    "  border-inline-start:3px solid var(--brass);border-radius:13px;padding:11px 14px;",
    "  box-shadow:0 10px 30px rgba(11,37,69,.18);cursor:pointer;",
    "  display:flex;gap:10px;align-items:flex-start;",
    "  animation:shnIn .22s ease-out}",
    "@keyframes shnIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}",
    ".shn.go{opacity:0;transform:translateY(8px);transition:opacity .3s,transform .3s}",
    /* کاری که به خودِ آدم سپرده شده پُررنگ‌تر است از خبرِ عمومی */
    ".shn.mine{border-inline-start-color:var(--blue,#1A4FA3);background:var(--brass-bg)}",
    ".shn .ic{font-size:16px;line-height:1.4;flex:none}",
    ".shn .bd{min-width:0;flex:1}",
    ".shn .hd{font-size:11.5px;font-weight:700;color:var(--ink-soft);margin-bottom:3px}",
    ".shn .tx{font-size:12.5px;color:var(--ink);line-height:1.8;",
    "  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}",
    ".shn .mt{font-size:11px;color:var(--ink-faint);margin-top:4px}",
    ".shn .x{background:transparent;border:0;color:var(--ink-faint);font-size:12px;",
    "  cursor:pointer;padding:2px 5px;border-radius:6px;line-height:1;flex:none}",
    ".shn .x:hover{background:var(--paper-2);color:var(--ink)}",

    ".mg-wrap{display:flex;flex-direction:column;gap:14px}",
    ".mg-kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(128px,1fr));gap:10px}",
    ".mg-kpi{border:1px solid var(--card-border);border-radius:14px;padding:13px 15px;",
    "  display:flex;flex-direction:column;gap:2px;background:var(--white);position:relative;overflow:hidden}",
    ".mg-kpi::before{content:\"\";position:absolute;inset-block:0;inset-inline-start:0;width:3px;background:var(--kc,var(--ink-faint))}",
    ".mg-kpi .n{font-size:26px;font-weight:700;line-height:1.25;color:var(--ink);font-variant-numeric:tabular-nums}",
    ".mg-kpi .t{font-size:11.5px;color:var(--ink-faint);line-height:1.6}",
    ".mg-card{border:1px solid var(--card-border);border-radius:14px;padding:16px 18px;background:var(--white)}",

    /* ---- نمودارها ----
       دو ستون روی صفحهٔ بزرگ، یک ستون روی گوشی. هر بوم قابِ خودش را
       دارد و Chart.js نسبتِ ابعاد را نگه نمی‌دارد، پس قاب ارتفاعش را
       تعیین می‌کند نه برعکس. */
    ".mg-charts{display:grid;grid-template-columns:repeat(auto-fit,minmax(330px,1fr));gap:14px}",
    /* display:grid از [hidden]ِ مرورگر قوی‌تر است؛ بدونِ این خط، قابِ
       نمودار حتی وقتی کتابخانه نیامده بود سرِ جایش می‌ماند — یک ردیف
       کادرِ خالی. */
    ".mg-charts[hidden]{display:none}",
    ".mg-ch{position:relative;height:var(--mgh,280px)}",
    ".mg-ch > canvas{position:absolute;inset:0;width:100% !important;height:100% !important}",
    ".mg-card.wide{grid-column:1/-1}",
    ".mg-note{font-size:11.5px;color:var(--ink-faint);line-height:1.9;margin-top:10px}",
    "@media (max-width:640px){.mg-ch{--mgh:240px}}",
    /* وقتی نمودارها آمدند، میله‌های CSS همان حرف را دو بار می‌زنند.
       ردیفِ هر نفر می‌ماند (نام، شمار، درصد، دیرکرد) ولی میله‌اش نه. */
    ".mg-wrap.has-ch .mg-p .mg-bar{display:none}",
    ".mg-wrap.has-ch .mg-people > .mg-leg{display:none}",
    ".mg-wrap.has-ch #mgBar .mg-leg{display:none}",
    ".mg-wrap.has-ch .mg-pmid{gap:0}",
    ".mg-h{font-size:13px;font-weight:700;color:var(--ink-soft);margin-bottom:12px;",
    "  display:flex;align-items:baseline;gap:8px;flex-wrap:wrap}",
    ".mg-h .sub{font-size:11.5px;font-weight:400;color:var(--ink-faint)}",

    /* میلهٔ انباشته — دو پیکسل فاصله بین بخش‌ها، سرهای گرد */
    ".mg-bar{display:flex;height:14px;border-radius:7px;overflow:hidden;gap:2px;background:var(--paper-2)}",
    ".mg-bar i{display:block;height:100%}",
    ".mg-bar i:first-child{border-start-start-radius:7px;border-end-start-radius:7px}",
    ".mg-bar i:last-child{border-start-end-radius:7px;border-end-end-radius:7px}",
    ".mg-leg{display:flex;gap:14px;flex-wrap:wrap;margin-top:10px;font-size:11.5px;color:var(--ink-faint)}",
    ".mg-leg span{display:inline-flex;align-items:center;gap:6px}",
    ".mg-leg b{width:9px;height:9px;border-radius:3px;display:inline-block}",
    ".mg-leg em{font-style:normal;color:var(--ink-soft);font-weight:600;font-variant-numeric:tabular-nums}",

    /* یک ردیف برای هر نفر */
    ".mg-people{display:flex;flex-direction:column;gap:11px}",
    ".mg-p{display:grid;grid-template-columns:auto 1fr auto auto;gap:10px 12px;align-items:center}",
    /* رنگِ آواتار از خودِ نام درمی‌آید: «سینا» و «سیامک» هر دو با
       دو حرفِ اول «سی» می‌شوند، پس حرف به‌تنهایی از هم جدایشان
       نمی‌کند و رنگ این کار را می‌کند. */
    ".mg-av{width:34px;height:34px;border-radius:50%;background:var(--ac,var(--brass-bg));color:#fff;",
    "  display:flex;align-items:center;justify-content:center;font-weight:700;font-size:12.5px;",
    "  flex:none;letter-spacing:-.2px}",
    ".mg-pmid{min-width:0}",
    ".mg-pn{font-size:12.5px;font-weight:600;color:var(--ink);margin-bottom:5px;",
    "  white-space:nowrap;overflow:hidden;text-overflow:ellipsis}",
    ".mg-pr{font-size:11.5px;color:var(--ink-faint);white-space:nowrap;text-align:end;",
    "  font-variant-numeric:tabular-nums}",
    ".mg-pr b{color:var(--ink-soft)}",
    ".mg-pc{font-size:11.5px;font-weight:700;color:var(--ink-soft);",
    "  font-variant-numeric:tabular-nums;min-width:34px;text-align:end}",

    /* فهرستِ کارها */
    ".mg-group{margin-top:16px}",
    ".mg-group:first-child{margin-top:0}",
    ".mg-gh{display:flex;align-items:center;gap:9px;flex-wrap:wrap;padding-bottom:8px;",
    "  border-bottom:1px solid var(--card-border);margin-bottom:4px}",
    ".mg-gh .nm{font-size:13px;font-weight:700;color:var(--ink)}",
    ".mg-av.sm{width:26px;height:26px;font-size:11px}",
    ".mg-gh .ct{font-size:11.5px;color:var(--ink-faint);font-variant-numeric:tabular-nums}",
    ".mg-task{display:grid;grid-template-columns:1fr auto;gap:4px 12px;align-items:center;",
    "  padding:9px 2px;border-bottom:1px solid var(--card-border)}",
    ".mg-task:last-child{border-bottom:0}",
    ".mg-tt{font-size:12.5px;color:var(--ink);line-height:1.7}",
    ".mg-meta{display:flex;gap:8px;align-items:center;flex-wrap:wrap;justify-content:flex-end}",
    ".mg-chip{font-size:11px;padding:2px 9px;border-radius:999px;white-space:nowrap;",
    "  display:inline-flex;align-items:center;gap:5px;border:1px solid transparent}",
    ".mg-chip .dot{width:7px;height:7px;border-radius:50%;flex:0 0 auto}",
    ".mg-chip-mute{background:var(--paper-2);color:var(--ink-faint);border-color:var(--card-border)}",
    ".mg-leg{margin-top:0;margin-bottom:12px}",
    ".mg-due{font-size:11px;color:var(--ink-faint);white-space:nowrap;font-variant-numeric:tabular-nums}",
    ".mg-due.late{color:var(--red-ink,#A6222B);font-weight:600}",
    ".mg-box{font-size:11px;color:var(--ink-faint);white-space:nowrap}",
    ".mg-empty{padding:26px 10px;text-align:center;color:var(--ink-faint);font-size:12.5px;line-height:2}",
    ".mg-fil{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:2px}",
    ".mg-fil button{font-family:var(--font-body);font-size:11.5px;padding:5px 12px;border-radius:999px;",
    "  border:1px solid var(--card-border);background:var(--white);color:var(--ink-soft);cursor:pointer}",
    ".mg-fil button.on{background:var(--brass);border-color:var(--brass);color:#fff;font-weight:600}",
    /* خانه‌ای که این آدم اجازه‌اش را ندارد: خوانا می‌ماند ولی معلوم است
       که کادر نیست. خاکستریِ مرده نمی‌شود، چون محتوایش هنوز مهم است. */
    /* خانهٔ فقط‌خواندنی هم یک خط می‌ماند؛ متنِ کاملش از همان پیکان
       باز می‌شود. پیش از این با pre-wrap ردیف را کش می‌داد. */
    ".sh-tab .ro{display:block;font-size:12px;padding:6px 7px;color:var(--ink-soft);",
    "  line-height:1.8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;",
    "  min-height:20px}",
    ".sh-tab td.locked{background:var(--paper-2,rgba(0,0,0,.02))}",
    ".sh-stamp{font-size:11px;color:var(--ink-faint);white-space:nowrap;padding-top:9px}",
    ".sh-mine{font-weight:600}",
    ".sh-kept{font-size:11.5px;color:var(--red-ink,#A6222B);line-height:1.9;margin-top:8px;min-height:19px}",
    /* سرفصلِ گروه در نوار کنار. دکمه نیست، پس نه hover دارد نه کلیک —
       وگرنه آدم رویش می‌زند و انتظار دارد چیزی باز شود. */
    /* نامِ گروه، بالای بخش‌هایی که به آن وصل‌اند. با ۱۰٫۵ پیکسل و
       رنگِ کم‌رنگ، عملاً خوانده نمی‌شد: روی صفحهٔ معمولی فقط چند نقطه
       دیده می‌شد و کاربر پرسید «این نقطه بالای گروه مالی چیست؟».
       سرفصلی که خوانده نشود از نبودنش بدتر است. */
    /* خطِ جداکنندهٔ بالای هر سرفصل، فهرست را به چند تکهٔ بی‌ربط
       می‌شکست: با دو گروه، سه خطِ افقی در یک ستونِ باریک می‌نشست و
       کارتابل به‌هم‌ریخته به نظر می‌رسید. حالا جدا شدنِ گروه‌ها را
       فاصله نشان می‌دهد نه خط، و بخش‌های هر گروه با یک ریلِ نازکِ
       عمودی به سرفصلشان وصل می‌مانند. */
    ".sh-org{font-size:11px;font-weight:700;letter-spacing:.02em;color:var(--ink-faint);",
    "  padding:6px 12px 5px;margin:14px 0 2px;",
    "  display:flex;align-items:center;gap:7px;",
    "  white-space:nowrap;overflow:hidden;text-overflow:ellipsis}",
    ".sh-org::before{content:\"\";width:4px;height:4px;border-radius:50%;flex:none;",
    "  background:var(--brass,#1A4FA3);opacity:.7}",
    /* ریل از کنارِ بخش‌های گروه رد می‌شود و آن‌ها را کمی تورفته
       نگه می‌دارد، تا در یک نگاه معلوم باشد کدام زیرِ کدام است. */
    ".navbtn.sh-ingroup{width:calc(100% - 9px);margin-inline-start:9px;padding-inline-start:13px;",
    "  border-inline-start:1px solid var(--card-border,rgba(11,37,69,.10));",
    "  border-radius:0 11px 11px 0}",
    ".navbtn.sh-ingroup.active{border-inline-start-color:var(--brass,#B08D57)}",
    /* ردیفی که از روی خبر آمده‌ایم سراغش. چند ثانیه چشمک می‌زند و
       بعد یک نوارِ کناری می‌ماند تا وقتی صفحه عوض شود — وگرنه در
       فهرستی با بیست ردیف معلوم نیست کدام بود. */
    "tr.sh-row.sh-spot>td{background:var(--brass-bg,rgba(176,141,87,.16))!important;",
    "  animation:shSpot 2.6s ease}",
    "tr.sh-row.sh-spot>td:first-child{box-shadow:inset 3px 0 0 var(--brass,#B08D57)}",
    "@keyframes shSpot{0%,100%{background:transparent}18%,62%{background:var(--brass-bg,rgba(176,141,87,.3))}}",
    "@media (prefers-reduced-motion:reduce){tr.sh-row.sh-spot>td{animation:none}}",
    /* کارِ تمام‌شده: کلِ ردیف رنگ عوض می‌کند.
       پیش از این یک خطِ روی متن بود با ردیفی کم‌رنگ‌تر. دو ایراد
       داشت: خطِ روی نوشته آن را سخت‌خوان می‌کند — همان متنی که هنوز
       باید خوانده شود — و در فهرستی با بیست ردیف، «کم‌رنگ‌تر» از دو
       وجب فاصله اصلاً دیده نمی‌شود.

       حالا خودِ خانه‌ها رنگ می‌گیرند. رنگ از «جوهر»ها می‌آید که تمی
       هستند، پس در شب هم خوانا می‌ماند؛ و روی کلِ ردیف می‌نشیند، نه
       روی یک گوشه‌اش. */
    "tr.sh-row.sh-shut>td{background:var(--red-bg,#F6E1E2);color:var(--red-ink,#A6222B)}",
    "tr.sh-row.sh-shut>td:first-child{box-shadow:inset 4px 0 0 var(--red-ink,#A6222B)}",
    /* هرچه داخلِ خانه است هم‌رنگِ خانه می‌شود: متنِ فقط‌خواندنی، کادرِ
       وضعیت، و تاریخِ ثبت. وگرنه ردیف دو رنگ می‌شد و همان بهم‌ریختگیِ
       قبلی را داشت. */
    "tr.sh-row.sh-shut .ro,tr.sh-row.sh-shut .sh-stamp{color:inherit}",
    "tr.sh-row.sh-shut input,tr.sh-row.sh-shut select,tr.sh-row.sh-shut textarea{",
    "  color:inherit;background:transparent;",
    "  border-color:color-mix(in srgb,var(--red-ink,#A6222B) 35%,transparent)}",
    /* فیلترهای ستونی: کوچک‌تر از فیلترِ اصلی، و آن‌که خورده پررنگ. */
    ".sh-fcol{max-width:170px}",
    ".sh-filter{font-family:var(--font-body);font-size:11.5px;padding:6px 8px;",
    "  border:1px solid var(--card-border);border-radius:8px;background:var(--white);color:var(--ink)}",
    ".sh-fcol.on{border-color:var(--brass,#B08D57);font-weight:600}",
    ".sh-fclear{font-size:11px}",
  ].join("\n");

  function addCss() {
    if (document.getElementById("sharedCss")) return;
    var st = document.createElement("style");
    st.id = "sharedCss"; st.textContent = CSS;
    document.head.appendChild(st);
  }

  /* ---------- ساختِ نما و دکمهٔ نوار کنار ---------- */

  /* کجای نوار بنشیند. تا حالا «پیش از راهنما» بود، که یعنی زیرِ همهٔ
     دکمه‌های ابزاری (دیتای شخصی، تبدیل، گزارش‌ساز، دستیار) — ته فهرست،
     جایی که چشم آخر از همه می‌رسد. حالا بالاتر می‌نشیند: بلافاصله بعد
     از بخش‌های دادهٔ خودِ کاربر و پیش از ابزارها.
     فهرست مرتب است و اولینی که پیدا شود جوابِ درست است؛ اگر ادمین
     بعضی‌شان را بسته باشد، همان بعدی. */
  var TOOL_VIEWS = ["personal", "datetools", "report", "veeam", "assistant", "guide", "settings"];
  /* دکمه‌های نوار حالا داخلِ گروه‌اند («.nav-grp > .nav-gbody»)، پس
     خودِ دکمه فرزندِ مستقیمِ نوار نیست و insertBefore رویش خطا می‌دهد
     — یک بار همین شد و بخش‌های اشتراکی اصلاً در نوار نیامدند.
     این‌جا گروهِ همان دکمه برگردانده می‌شود، که فرزندِ مستقیم است.
     بخش‌های تزریقی سرفصلِ خودشان را دارند و پیش از گروهِ «ابزار»
     می‌نشینند. */
  function navAnchor(nav) {
    for (var i = 0; i < TOOL_VIEWS.length; i++) {
      var b = nav.querySelector('.navbtn[data-view="' + TOOL_VIEWS[i] + '"]');
      if (b) return (b.closest && b.closest('.nav-grp')) || b;
    }
    return null;
  }

  function mount(box) {
    var vid = "view-shared-" + box.id;
    if (document.getElementById(vid)) return;

    var nav = document.querySelector(".nav-list");
    var host = document.querySelector(".content");
    if (!nav || !host) return;

    var btn = document.createElement("button");
    btn.className = "navbtn";
    btn.setAttribute("data-view", "shared-" + box.id);
    btn.innerHTML = '<span class="ic">' + esc(box.icon) + "</span> " + esc(box.title);
    /* پیش از دکمه‌های عمومی (راهنما و تنظیمات) بنشیند تا قاطیِ آن‌ها نشود */
    var before = navAnchor(nav);
    /* بخش‌هایی که به یک گروه وصل‌اند زیرِ نامِ همان گروه جمع می‌شوند.
       سرفصل فقط یک بار، پیش از اولین بخشِ آن گروه. بخش‌های بی‌گروه
       دقیقاً همان‌جا که بودند می‌مانند. */
    if (box.orgPath) {
      var key = "org-" + box.org;
      if (!nav.querySelector('[data-shorg="' + key + '"]')) {
        var head = document.createElement("div");
        head.className = "sh-org";
        head.setAttribute("data-shorg", key);
        head.textContent = box.orgPath;
        head.title = box.orgPath;
        nav.insertBefore(head, before || null);
      }
      /* بعد از سرفصلِ خودش، نه ته فهرست */
      btn.classList.add("sh-ingroup");
      var cur = nav.querySelector('[data-shorg="' + key + '"]');
      while (cur.nextElementSibling &&
             cur.nextElementSibling.classList.contains("navbtn") &&
             String(cur.nextElementSibling.getAttribute("data-view") || "").indexOf("shared-") === 0)
        cur = cur.nextElementSibling;
      nav.insertBefore(btn, cur.nextSibling);
    } else {
      nav.insertBefore(btn, before || null);
    }

    var sec = document.createElement("section");
    sec.className = "view"; sec.id = vid;
    sec.innerHTML =
      '<div class="section-title">' + esc(box.title) + "</div>" +
      '<div class="section-sub">' + (box.rowlock
        ? "بخشِ مشترک — هر کس ردیفِ خودش را تغییر می‌دهد و ردیفِ بقیه را فقط می‌بیند."
        : "بخشِ مشترک — هر کسی که دسترسی دارد می‌تواند تغییر بدهد و تغییرِ بقیه را همین‌جا می‌بینید.") +
        (isMgr(box) ? " شما مدیرِ این بخش هستید." : "") + "</div>" +
      '<div class="panel">' +
        /* نوارِ بالا فقط پالایه و خلاصه است. دکمهٔ «ردیف تازه» پایینِ
           جدول نشسته، مثل بقیهٔ جدول‌های کارتابل: جای افزودن، آخرِ
           فهرست است نه اولش. */
        '<div class="sh-bar">' +
          /* فیلتر فقط برای جدول‌هایی که «مسئول» دارند معنی می‌دهد؛
             در فهرستِ سرورها «کارِ من» چیزی نیست. */
          (hasWho(box)
            ? '<select class="sh-filter" data-shfil="' + esc(box.id) + '">' +
                '<option value="all">همه</option>' +
                '<option value="mine">وظایفِ من</option>' +
                '<option value="made">نوشتهٔ من</option>' +
                '<option value="open">هنوز تمام نشده</option>' +
              '</select>'
            : '') +
          /* و یک فیلتر برای هر ستونی که ارزشِ فیلتر دارد — مسئول،
             کشویی‌ها (وضعیت، اولویت) و تاریخ‌ها. */
          filterDefs(box).map(function (c) {
            var opts = '<option value="">' + esc(c.t) + ': همه</option>';
            if (c.kind === "who")
              opts += (box.people || []).map(function (p) {
                return '<option value="' + esc(p.slug) + '">' + esc(p.name || p.slug) + "</option>";
              }).join("") + '<option value="—">— بی‌مسئول —</option>';
            else if (c.kind === "pick")
              opts += c.opts.map(function (o) {
                return '<option value="' + esc(o) + '">' + esc(o) + "</option>";
              }).join("");
            else
              opts += DATE_MODES.map(function (m) {
                return '<option value="' + m[0] + '">' + esc(m[1]) + "</option>";
              }).join("");
            /* نخستین گزینه («وضعیت: همه») نامِ کادر را می‌گوید، ولی
               صفحه‌خوان آن را به‌عنوانِ مقدار می‌خواند نه نام. پس نامش
               جداگانه می‌آید. */
            return '<select class="sh-filter sh-fcol" aria-label="' + esc('فیلترِ ' + (c.t || c.k)) +
                   '" data-shfcol="' + esc(box.id) +
                   '" data-k="' + esc(c.k) + '">' + opts + "</select>";
          }).join("") +
          '<button type="button" class="btn btn-sm sh-fclear" data-shfclear="' +
            esc(box.id) + '" hidden>پاک‌کردنِ فیلترها</button>' +
          '<span class="sh-sum" data-shsum="' + esc(box.id) + '"></span>' +
          '<span class="sh-live" style="margin-inline-start:auto"><span class="dot"></span>زنده</span>' +
          /* صدای خبر یکی است برای همهٔ بخش‌ها؛ این کلید هر جا که باشد
             همان را خاموش و روشن می‌کند. جایش این‌جاست چون همین‌جا
             آدم می‌فهمد صدا از کجا می‌آید. */
          '<button type="button" class="sh-bell" data-shbell="1"></button>' +
        "</div>" +
        '<div class="tbl-wrap"><table class="sh-tab"><thead><tr>' +
          box.cols.map(function (c) {
            /* پهنا دیگر میخ‌کوب نیست: عددِ نوعِ ستون فقط یک «کمینه»
               است و بقیه‌اش را مرورگر از روی محتوا می‌چیند. با پهنای
               ثابت، ستونِ «ردیف» همان‌قدر جا می‌گرفت که ستونِ نام، و
               ستونی که ادمین برداشته بود جایش خالی می‌ماند. */
            return "<th>" + esc(c.t) + "</th>";
          }).join("") +
          '<th style="width:104px">صاحب</th><th style="width:40px"></th>' +
        "</tr></thead><tbody data-shbody=\"" + esc(box.id) + "\"></tbody></table></div>" +
        '<div class="sh-empty" data-shempty="' + esc(box.id) + '" hidden>' +
          "هنوز ردیفی نیست.<br>با «＋ ردیف تازه» اولین ردیف را بسازید." +
        "</div>" +
        '<div class="sh-addbar">' +
          '<button class="btn btn-brass btn-sm" data-shadd="' + esc(box.id) + '">＋ ردیف تازه</button>' +
        "</div>" +
        '<div class="sh-kept" data-shkept="' + esc(box.id) + '"></div>' +
        '<div class="sh-note">تغییرها همان لحظه ذخیره می‌شوند؛ دکمهٔ ذخیره ندارد. ' +
          "هر چند ثانیه هم تغییرِ بقیه خودش می‌آید." +
          (box.rowlock ? "<br>خانه‌های خاکستری مالِ شما نیستند: هر کس ردیفی را که خودش ساخته تغییر می‌دهد." : "") +
        "</div>" +
      "</div>";
    /* پاورقیِ صفحه آخرِ .content است؛ اگر همین‌طور appendChild کنیم،
       نما زیرِ پاورقی می‌افتد و پاورقی بالای جدول دیده می‌شود. */
    var foot = host.querySelector(".appfoot");
    host.insertBefore(sec, foot || null);

    /* setupNav زودتر از این اجرا شده، پس دکمه را خودمان سیم‌کشی می‌کنیم */
    btn.addEventListener("click", function () {
      var all = document.querySelectorAll(".navbtn");
      for (var i = 0; i < all.length; i++) all[i].classList.remove("active");
      btn.classList.add("active");
      var vs = document.querySelectorAll(".view");
      for (var j = 0; j < vs.length; j++) vs[j].classList.remove("active");
      sec.classList.add("active");
      pull(box.id, true);
      startPoll(box.id);
    });

    sec.querySelector("[data-shadd]").addEventListener("click", function () { addRow(box.id); });
    var fil = sec.querySelector("[data-shfil]");
    if (fil) fil.addEventListener("change", function () {
      fstate(box.id).mode = fil.value;
      paint(box.id, null);
    });
    sec.querySelectorAll("[data-shfcol]").forEach(function (sl) {
      sl.addEventListener("change", function () {
        fstate(box.id).col[sl.getAttribute("data-k")] = sl.value;
        sl.classList.toggle("on", !!sl.value);
        paint(box.id, null);
      });
    });
    var clr = sec.querySelector("[data-shfclear]");
    if (clr) clr.addEventListener("click", function () {
      FILTER[box.id] = { mode: "all", col: {} };
      if (fil) fil.value = "all";
      sec.querySelectorAll("[data-shfcol]").forEach(function (x) {
        x.value = ""; x.classList.remove("on");
      });
      paint(box.id, null);
    });
  }

  /* ---------- قاعده‌های دسترسی ----------
     دقیقاً همان چیزی که سرور اعمال می‌کند. این‌جا فقط برای این است که
     آدم کادرِ بی‌فایده نبیند و وسطِ تایپ نفهمد نوشته‌اش نمی‌رود.
     حرفِ آخر مالِ سرور است؛ اگر این‌جا چیزی از قلم افتاد، آن‌جا
     می‌گیردش. */
  function me() { return window.KARTABL_SLUG || ""; }
  function isMgr(box) { return (box.mgrs || []).indexOf(me()) >= 0; }

  /* همان قاعدهٔ سرور: کارِ تمام‌شده بسته است و فقط مدیر می‌تواند
     وضعیتش را برگرداند. این‌جا فقط برای اینکه صفحه درست نشان دهد —
     تصمیمِ واقعی سمتِ سرور گرفته می‌شود. */
  function rowDone(box, r) {
    var c = (box.cols || []).find(function (x) { return x.k === "stat" && x.opts; });
    if (!c) return false;
    var v = r && r.v ? String(r.v[c.k] == null ? "" : r.v[c.k]) : "";
    return v.trim().indexOf("انجام شد") === 0;
  }

  function canEdit(box, col, r) {
    var rule = col.edit || (box.rowlock ? "owner" : "any");
    if (rule === "never") return false;
    if (rowDone(box, r)) return isMgr(box) && col.k === "stat";
    if (rule === "any") return true;
    if (isMgr(box)) return true;
    var owner = r && r.owner;
    if (rule === "owner") return !owner || owner === me();
    /* مدیر بالاتر رد شده، پس این‌جا mgrdoer و doer یک کار می‌کنند.
       تا وقتی مسئولی انتخاب نشده، سازندهٔ ردیف همان نقش را دارد. */
    if (rule === "doer" || rule === "mgrdoer") {
      var who = r && r.v && r.v.who;
      return who ? who === me() : (!owner || owner === me());
    }
    return false;
  }

  function canKill(box, r) {
    /* ردیفِ بسته را هم نمی‌شود پاک کرد؛ وگرنه قفل بی‌معنی بود. */
    if (rowDone(box, r)) return isMgr(box);
    if (!box.rowlock) return true;
    var owner = r && r.owner;
    return !owner || owner === me() || isMgr(box);
  }

  var FILTER = {};   /* id بخش → حالتِ فیلتر */
  function hasWho(box) {
    return (box.cols || []).some(function (c) { return c.kind === "who"; });
  }
  /* «تمام نشده» از روی ستونِ وضعیت خوانده می‌شود، و گزینه‌هایش را از
     خودِ ستون می‌گیرد نه از یک فهرستِ دستی: هر نوعِ جدولی واژهٔ خودش
     را دارد و فهرستِ دستی یک روز از آن عقب می‌افتد. */
  function doneWord(box) {
    var c = (box.cols || []).find(function (x) { return x.k === "stat" && x.opts; });
    if (!c) return null;
    return c.opts.find(function (o) { return o.indexOf("انجام شد") === 0; }) || null;
  }
  /* فیلترها از خودِ ستون‌های همان بخش ساخته می‌شوند، نه از فهرستی
     دستی. پس کارهای تیمی «مسئول» و «مهلت» و «اولویت» می‌گیرد،
     فاکتورها «وضعیت» و «سررسید»، و جدولِ سرورها همان چیزی که دارد —
     بدونِ اینکه برای هر نوع جدا کد بنویسیم. */
  function filterDefs(box) {
    var out = [];
    (box.cols || []).forEach(function (c) {
      if (!c.k) return;
      if (c.kind === "who") out.push({ k: c.k, t: c.t, kind: "who" });
      else if (c.kind === "pick" && c.opts && c.opts.length)
        out.push({ k: c.k, t: c.t, kind: "pick", opts: c.opts });
      else if (c.kind === "date") out.push({ k: c.k, t: c.t, kind: "date" });
    });
    return out;
  }

  var DATE_MODES = [
    ["late", "گذشته"], ["today", "امروز"], ["week", "تا یک هفته"],
    ["has", "مهلت‌دار"], ["none", "بی‌مهلت"]
  ];

  function fstate(id) {
    var f = FILTER[id];
    if (!f || typeof f !== "object") FILTER[id] = f = { mode: "all", col: {} };
    if (!f.col) f.col = {};
    return f;
  }

  function anyFilter(id) {
    var f = fstate(id);
    if (f.mode && f.mode !== "all") return true;
    for (var k in f.col) if (f.col[k]) return true;
    return false;
  }

  function dateHit(mode, raw) {
    var n = jNum(raw), t = todayJ();
    if (mode === "none") return !n;
    if (!n) return false;
    if (mode === "has") return true;
    if (!t) return true;                 /* تاریخِ امروز را نتوانستیم بگیریم */
    if (mode === "late") return n < t;
    if (mode === "today") return n === t;
    if (mode === "week") return n >= t && n <= addDaysJ(t, 7);
    return true;
  }

  /* هفت روز بعد، روی عددِ شمسیِ YYYYMMDD. از خودِ تقویم می‌گیریم تا
     آخرِ ماه و سالِ کبیسه درست دربیاید. */
  function addDaysJ(n, days) {
    try {
      var y = Math.floor(n / 10000), m = Math.floor(n / 100) % 100, d = n % 100;
      var g = new Date();
      /* از امروزِ میلادی جلو می‌رویم و دوباره به شمسی برمی‌گردانیم —
         امن‌تر از حساب کردنِ دستیِ طولِ ماه‌های شمسی. */
      g.setDate(g.getDate() + days);
      var o = {};
      new Intl.DateTimeFormat("en-u-ca-persian-nu-latn",
        { year: "numeric", month: "2-digit", day: "2-digit" })
        .formatToParts(g).forEach(function (x) { o[x.type] = x.value; });
      var out = Number(o.year) * 10000 + Number(o.month) * 100 + Number(o.day);
      return out || (y * 10000 + m * 100 + d + days);
    } catch (e) { return n + days; }
  }

  function passFilter(box, r) {
    var f = fstate(box.id);
    var mode = f.mode || "all";
    if (mode === "mine" && (r.v && r.v.who) !== me()) return false;
    if (mode === "made" && (r.owner || r.by) !== me()) return false;
    if (mode === "open") {
      var d = doneWord(box);
      if (d && (r.v && r.v.stat) === d) return false;
    }
    var defs = filterDefs(box);
    for (var i = 0; i < defs.length; i++) {
      var c = defs[i], want = f.col[c.k];
      if (!want) continue;
      var got = r.v ? r.v[c.k] : "";
      if (c.kind === "date") { if (!dateHit(want, got)) return false; }
      /* «— بی‌مسئول —» یعنی خانهٔ خالی، نه متنِ «—». */
      else if (want === "—") { if (String(got == null ? "" : got).trim()) return false; }
      else if (String(got == null ? "" : got) !== want) return false;
    }
    return true;
  }

  function nameOf(box, slug) {
    if (!slug) return "";
    var p = (box.people || []).find(function (x) { return x.slug === slug; });
    return p ? p.name : slug;
  }

  /* تاریخِ شمسیِ لحظه‌ای که ردیف ساخته شده. عدد از سرور می‌آید و
     این‌جا فقط خوانا می‌شود — پس کسی نمی‌تواند عقب‌وجلویش کند. */
  function shamsi(ms) {
    if (!ms) return "—";
    try {
      return new Intl.DateTimeFormat("fa-IR", {
        year: "numeric", month: "2-digit", day: "2-digit"
      }).format(new Date(ms));
    } catch (e) { return "—"; }
  }

  /* مقدارِ خام چطور داخلِ کادر نوشته می‌شود. هم موقعِ ساختِ ردیف لازم
     است هم موقعِ برگرداندنِ چیزی که سرور نپذیرفت؛ دو جا نوشتنش یعنی
     یک روز قالبِ عدد در یکی عوض می‌شود و آن یکی بی‌صدا فرق می‌کند. */
  function inputVal(col, v) {
    if (v === undefined || v === null || v === "") return "";
    /* عدد هم مثلِ بقیهٔ صفحه فارسی نوشته می‌شود. سرور در cleanRow رقمِ
       فارسی را می‌فهمد، پس همین رشته دوباره عددِ درست می‌شود. */
    return (col.kind === "money" || col.kind === "num")
      ? faNum(Number(v).toLocaleString("en-US")) : v;
  }

  /* ---------- یک خانه ---------- */
  function cellHtml(col, val) {
    var v = val === undefined || val === null ? "" : val;
    var dir = col.ltr ? ' dir="ltr"' : "";
    /* مثل بقیهٔ جدول‌های کارتابل: هیچ خانه‌ای پیشنهادِ «نام کاربری» نگیرد */
    /* نامِ ستون روی خودِ کادر هم می‌نشیند. در یک جدول، آدمی که
       می‌بیند از سرستون می‌فهمد این خانه چیست؛ صفحه‌خوان سرستون را
       نمی‌خواند و بی این صفت فقط می‌گوید «ویرایشِ متن» — یعنی کاربر
       نمی‌داند دارد کجا تایپ می‌کند. یک جا می‌نشیند و هر سه نوعِ
       کادر (input و select و textarea) را می‌گیرد. */
    var name = ' data-k="' + esc(col.k) + '" aria-label="' + esc(col.t || col.k) + '"' +
               ' autocomplete="off" spellcheck="false"' +
               ' data-lpignore="true" data-1p-ignore data-form-type="other"';
    /* «مسئول» هم یک فهرستِ بسته است، فقط مقدار و برچسبش فرق دارند —
       پس همان سازنده، نه یک کپیِ دیگر با همان صفت‌ها. */
    if (col.kind === "pick" || col.kind === "who") {
      var list = col.kind === "who"
        ? (col.people || []).map(function (p) { return { v: p.slug, t: p.name }; })
        : col.opts.map(function (o) { return { v: o, t: o }; });
      return '<select' + name + '><option value="">' +
        (col.kind === "who" ? "— کسی —" : "") + "</option>" +
        list.map(function (o) {
          return '<option value="' + esc(o.v) + '"' + (String(v) === o.v ? " selected" : "") +
                 ">" + esc(o.t) + "</option>";
        }).join("") + "</select>";
    }
    if (col.kind === "long")
      return "<textarea" + name + dir + ' rows="1">' + esc(v) + "</textarea>";
    if (col.kind === "money" || col.kind === "num")
      return '<input type="text" inputmode="numeric" dir="ltr"' + name +
             ' value="' + esc(inputVal(col, v)) + '">';
    if (col.kind === "date")
      return '<input type="text" dir="ltr" placeholder="۱۴۰۴/۰۷/۰۱"' + name + ' value="' + esc(v) + '">';
    return '<input type="text"' + name + dir + ' value="' + esc(v) + '">';
  }

  /* خانه‌ای که این آدم اجازه‌اش را ندارد کادر نمی‌شود. غیرفعال کردنِ
     input هم می‌شد، ولی آن وقت متنِ بلند بریده می‌ماند و رنگش مرده
     می‌شود؛ این‌طوری محتوا کامل و خواناست، فقط دست نمی‌خورد. */
  function roHtml(box, col, val) {
    var v = val === undefined || val === null || val === "" ? "—" : val;
    if (col.kind === "money" || col.kind === "num") v = money(val || 0);
    if (col.kind === "who") v = val ? nameOf(box, val) : "— کسی —";
    return '<span class="ro"' + (col.ltr ? ' dir="ltr"' : "") + ">" + esc(v) + "</span>";
  }

  function rowHtml(box, r) {
    var shut = rowDone(box, r);
    return '<tr class="sh-row' + (shut ? " sh-shut" : "") + '" data-rid="' + esc(r.rid) + '"' +
      (shut ? ' title="این کار تمام شده و بسته است"' : '') + '>' +
      box.cols.map(function (c) {
        /* «تاریخ ثبت» ستونِ داده نیست: همان لحظه‌ای است که سرور ردیف را
           ساخته. پس نه کادر دارد، نه ذخیره می‌شود. */
        if (c.kind === "made")
          return '<td class="locked"><span class="sh-stamp">' + esc(shamsi(r.created)) + "</span></td>";
        var col = c.kind === "who" ? Object.assign({}, c, { people: box.people || [] }) : c;
        return canEdit(box, c, r)
          ? "<td>" + cellHtml(col, r.v[c.k]) + "</td>"
          : '<td class="locked">' + roHtml(box, col, r.v[c.k]) + "</td>";
      }).join("") +
      '<td class="who">' + whoHtml(box, r) + "</td>" +
      "<td>" + (canKill(box, r)
        ? '<button class="sh-del" title="بردار">✕</button>'
        : "") + "</td>" +
      "</tr>";
  }

  /* چه کسی ردیف را ساخته، و کِی آخرین بار دست خورده. صاحبِ ردیف مهم‌تر
     از آخرین دست‌زننده است، چون قفل به او بسته است. */
  function whoHtml(box, r) {
    var owner = r.owner || r.by || "";
    var mine = owner === me();
    var t = "";
    if (r.updated) {
      try {
        t = new Intl.DateTimeFormat("fa-IR", { hour: "2-digit", minute: "2-digit", hour12: false })
          .format(new Date(r.updated));
      } catch (e) { t = ""; }
    }
    var label = mine ? "خودم" : (owner ? nameOf(box, owner) : "—");
    var tip = box.rowlock && !mine && owner
      ? ' title="این ردیف را ' + esc(nameOf(box, owner)) + ' ساخته؛ خانه‌های قفل مالِ اوست."'
      : "";
    return "<span" + tip + (mine ? ' class="sh-mine"' : "") + ">" + esc(label) + "</span>" +
           (t ? "<br>" + esc(t) : "");
  }

  /* ---------- خواندن از سرور ---------- */
  function st(id) {
    if (!STATE[id]) STATE[id] = { rows: {}, since: 0, timer: null, busy: false };
    return STATE[id];
  }

  async function pull(id, full) {
    var s = st(id);
    if (s.busy) return;
    s.busy = true;
    try {
      var since = full ? 0 : s.since;
      var r = await apiCall("/shared/" + id + "?since=" + since);
      if (!r.ok) return;
      if (full) s.rows = {};
      var list = (r.data.rows || []);
      for (var i = 0; i < list.length; i++) {
        var row = list[i];
        if (row.dead) delete s.rows[row.rid];
        else s.rows[row.rid] = row;
        s.since = Math.max(s.since, row.updated || 0);
      }
      if (r.data.now) s.since = Math.max(s.since, 0);
      paint(id, full ? null : list);
    } catch (e) { /* شبکه قطع بود؛ نوبتِ بعد */ }
    finally { s.busy = false; }
  }

  /* ردیفی که همین حالا زیرِ دستِ کاربر است بازنویسی نمی‌شود — وگرنه
     وسطِ تایپ، متن از زیرِ انگشتش عوض می‌شود. */
  function editing(tr) {
    return tr && document.activeElement && tr.contains(document.activeElement);
  }

  function paint(id, changed) {
    var box = BOXES.find(function (b) { return b.id === id; });
    if (!box) return;
    var body = document.querySelector('[data-shbody="' + id + '"]');
    if (!body) return;
    var s = st(id);
    var rids = Object.keys(s.rows).filter(function (k) {
      return passFilter(box, s.rows[k]);
    }).sort(function (a, b) {
      return (s.rows[a].updated || 0) - (s.rows[b].updated || 0);
    });

    var fresh = {};
    if (changed) for (var i = 0; i < changed.length; i++) fresh[changed[i].rid] = true;

    /* ردیف‌هایی که رفته‌اند */
    var keep = {};
    for (var q = 0; q < rids.length; q++) keep[rids[q]] = true;
    var have = body.querySelectorAll("tr[data-rid]");
    for (var j = have.length - 1; j >= 0; j--) {
      if (!keep[have[j].getAttribute("data-rid")]) have[j].remove();
    }
    /* تازه‌ها و عوض‌شده‌ها */
    for (var k = 0; k < rids.length; k++) {
      var rid = rids[k];
      var tr = body.querySelector('tr[data-rid="' + rid + '"]');
      if (!tr) {
        body.insertAdjacentHTML("beforeend", rowHtml(box, s.rows[rid]));
        tr = body.querySelector('tr[data-rid="' + rid + '"]');
        wire(box, tr);
        if (fresh[rid]) { tr.classList.add("fresh"); }
      } else if (fresh[rid] && !editing(tr)) {
        var next = document.createElement("tbody");
        next.innerHTML = rowHtml(box, s.rows[rid]);
        tr.replaceWith(next.firstElementChild);
        tr = body.querySelector('tr[data-rid="' + rid + '"]');
        wire(box, tr);
        tr.classList.add("fresh");
      }
    }
    var empty = document.querySelector('[data-shempty="' + id + '"]');
    if (empty) empty.hidden = rids.length > 0;
    summary(box);
    /* موتورِ پهنا خودش با دیدنِ تغییرِ جدول دوباره می‌چیند */
    if (window.tableSizeSweep) window.tableSizeSweep();
  }

  /* اگر جدول ستونِ مبلغ دارد، جمعش پایِ کار می‌آید — همان چیزی که
     آدم بعد از پر کردنِ جدول دنبالش می‌گردد. */
  function summary(box) {
    var el = document.querySelector('[data-shsum="' + box.id + '"]');
    /* دکمهٔ پاک‌کردن فقط وقتی هست که فیلتری خورده باشد — وگرنه یک
       دکمهٔ بی‌کار کنارِ بقیه می‌ماند. */
    var clr = document.querySelector('[data-shfclear="' + box.id + '"]');
    if (clr) clr.hidden = !anyFilter(box.id);
    if (!el) return;
    var s = st(box.id);
    var all = Object.keys(s.rows);
    var rids = all.filter(function (k) { return passFilter(box, s.rows[k]); });
    var moneyCols = box.cols.filter(function (c) { return c.kind === "money"; });
    var bits = [rids.length === all.length
      ? faNum(all.length) + " ردیف"
      : faNum(rids.length) + " از " + faNum(all.length) + " ردیف"];
    for (var i = 0; i < moneyCols.length; i++) {
      var sum = 0;
      for (var j = 0; j < rids.length; j++) sum += Number(s.rows[rids[j]].v[moneyCols[i].k] || 0);
      if (sum) bits.push(moneyCols[i].t + ": " + money(sum) + " تومان");
    }
    el.textContent = bits.join(" · ");
  }

  /* ---------- نوشتن ---------- */
  /* فقط خانه‌هایی خوانده می‌شوند که کادر دارند — یعنی همان‌هایی که این
     آدم اجازه‌شان را داشت. فرستادنِ بقیه هم بی‌خطر بود (سرور ردشان
     می‌کند) ولی بی‌جهت «نوشته نشد» می‌گرفتیم. */
  function readRow(box, tr) {
    var v = {};
    for (var i = 0; i < box.cols.length; i++) {
      var c = box.cols[i];
      if (!c.k) continue;
      var el = tr.querySelector('[data-k="' + c.k + '"]');
      if (!el) continue;
      v[c.k] = (c.kind === "money" || c.kind === "num")
        ? String(el.value || "").replace(/[,٬\s]/g, "")
        : el.value;
    }
    return v;
  }

  /* یک خط می‌ماند، هر قدر هم متنش بلند باشد.
     پیش از این خودش تا ۱۶۰ پیکسل باز می‌شد؛ یک یادداشتِ سه‌خطی ردیف
     را سه برابر می‌کرد و چشم دیگر نمی‌توانست سطرها را دنبال کند.
     متنِ کامل از پیکانِ گوشهٔ خانه باز می‌شود (cellpop). */
  function fit(el) {
    if (!el || el.tagName !== "TEXTAREA") return;
    el.style.height = "32px";
  }

  function wire(box, tr) {
    if (!tr) return;
    var rid = tr.getAttribute("data-rid");
    var save = function () { pushRow(box, tr, rid); };
    var fields = tr.querySelectorAll("[data-k]");
    for (var i = 0; i < fields.length; i++) {
      fields[i].addEventListener("change", save);
      if (fields[i].tagName === "TEXTAREA") {
        fit(fields[i]);
        fields[i].addEventListener("input", function (e) { fit(e.target); });
      }
    }
    var del = tr.querySelector(".sh-del");
    if (del) del.addEventListener("click", function () {
      if (!confirm("این ردیف برای همهٔ اعضای این بخش برداشته شود؟")) return;
      killRow(box, tr, rid);
    });
  }

  function kept(box, list) {
    var el = document.querySelector('[data-shkept="' + box.id + '"]');
    if (!el) return;
    el.textContent = (list && list.length)
      ? "نوشته نشد: " + list.join("، ") + " — این ستون‌ها دستِ شما نیست."
      : "";
    if (list && list.length) setTimeout(function () {
      if (el.textContent.indexOf("نوشته نشد") === 0) el.textContent = "";
    }, 6000);
  }

  async function pushRow(box, tr, rid) {
    var v = readRow(box, tr);
    var r = await apiCall("/shared/" + box.id + "/row", {
      method: "POST", body: JSON.stringify({ rid: rid, v: v })
    });
    var s = st(box.id);
    if (!r.ok) { flash(tr, false); kept(box, null); return; }
    var was = s.rows[rid] || {};
    var wasDone = rowDone(box, was);
    s.rows[rid] = { rid: rid, v: r.data.v || v, updated: r.data.updated,
                    by: me(), dead: false,
                    owner: r.data.owner || was.owner || me(),
                    created: r.data.created || was.created || Date.now() };
    s.since = Math.max(s.since, r.data.updated || 0);

    /* «انجام شد» که خورد، ردیف باید خط بخورد و قفل شود. تا پیش از
       این هیچ‌کدام نمی‌شد تا وقتی صفحه رفرش شود — چون این‌جا عمداً
       کلِ ردیف از نو کشیده نمی‌شود (تا تمرکز نپرد) و paint هم فقط
       ردیف‌هایی را از نو می‌سازد که از سرور «تغییرکرده» آمده باشند،
       و تغییرِ خودِ آدم از سرور برنمی‌گردد.

       پس فقط وقتی حالتِ تمام‌شدن عوض شده باشد ردیف از نو ساخته
       می‌شود — هم خط می‌خورد، هم خانه‌هایی که دیگر دستِ کسی نیست
       کادرشان برداشته می‌شود. */
    if (rowDone(box, s.rows[rid]) !== wasDone) {
      var atK = document.activeElement && tr.contains(document.activeElement)
        ? document.activeElement.getAttribute("data-k") : null;
      var holder = document.createElement("tbody");
      holder.innerHTML = rowHtml(box, s.rows[rid]);
      var next = holder.firstElementChild;
      tr.replaceWith(next);
      tr = next;
      wire(box, tr);
      /* اگر انگشتِ کاربر داخلِ همین ردیف بود، به همان ستون برش
         می‌گردانیم — مگر آن خانه حالا قفل شده باشد. */
      if (atK) {
        var back = tr.querySelector('[data-k="' + atK + '"]');
        if (back && typeof back.focus === "function") { try { back.focus(); } catch (e) {} }
      }
      kept(box, r.data.kept);
      flash(tr, !(r.data.kept && r.data.kept.length));
      summary(box);
      if (window.tableSizeSweep) window.tableSizeSweep();
      return;
    }

    /* اگر سرور چیزی را نپذیرفت، همان خانه را برمی‌گردانیم سرِ مقدارِ
       واقعی‑اش. کلِ ردیف از نو کشیده نمی‌شود چون انگشتِ کاربر همین
       حالا داخلِ یکی از خانه‌هاست و تمرکز می‌پرید. */
    var srv = r.data.v || {};
    for (var i = 0; i < box.cols.length; i++) {
      var c = box.cols[i];
      if (!c.k) continue;
      var el = tr.querySelector('[data-k="' + c.k + '"]');
      if (!el || el === document.activeElement) continue;
      var want = inputVal(c, srv[c.k]);
      if (String(el.value) !== String(want)) { el.value = want; fit(el); }
    }
    kept(box, r.data.kept);

    var who = tr.querySelector("td.who");
    if (who) who.innerHTML = whoHtml(box, s.rows[rid]);
    flash(tr, !(r.data.kept && r.data.kept.length));
    summary(box);
  }

  async function killRow(box, tr, rid) {
    var r = await apiCall("/shared/" + box.id + "/del", {
      method: "POST", body: JSON.stringify({ rid: rid })
    });
    if (!r.ok) { flash(tr, false); return; }
    var s = st(box.id);
    delete s.rows[rid];
    s.since = Math.max(s.since, r.data.updated || 0);
    tr.remove();
    var empty = document.querySelector('[data-shempty="' + box.id + '"]');
    if (empty) empty.hidden = Object.keys(s.rows).length > 0;
    summary(box);
  }

  function addRow(id) {
    var box = BOXES.find(function (b) { return b.id === id; });
    if (!box) return;
    var body = document.querySelector('[data-shbody="' + id + '"]');
    if (!body) return;
    var rid = newRid();
    var s = st(id);
    s.rows[rid] = { rid: rid, v: {}, updated: Date.now(), by: me(), dead: false,
                    owner: me(), created: Date.now() };
    body.insertAdjacentHTML("beforeend", rowHtml(box, s.rows[rid]));
    var tr = body.querySelector('tr[data-rid="' + rid + '"]');
    wire(box, tr);
    var empty = document.querySelector('[data-shempty="' + id + '"]');
    if (empty) empty.hidden = true;
    var first = tr.querySelector("[data-k]");
    if (first) first.focus();
    /* ردیفِ خالی همین حالا روی سرور ساخته می‌شود تا اگر مرورگر بسته
       شد، آن یکی هم ببیند کسی دارد چیزی اضافه می‌کند. */
    pushRow(box, tr, rid);
    summary(box);
  }

  function flash(tr, ok) {
    if (!tr) return;
    tr.style.transition = "background .25s";
    tr.style.background = ok ? "var(--green-bg,#E3EFE7)" : "var(--red-bg,#F6E1E2)";
    setTimeout(function () { tr.style.background = ""; }, ok ? 420 : 1500);
  }

  /* ---------- تازه‌سازیِ خودکار ----------
     فقط وقتی همین بخش باز است و پنجره جلوِ چشم است. وگرنه یک کارتابلِ
     بازمانده در یک تبِ فراموش‌شده تا ابد به سرور می‌زند. */
  function startPoll(id) {
    stopAll();
    var s = st(id);
    s.timer = setInterval(function () {
      var sec = document.getElementById("view-shared-" + id);
      if (!sec || !sec.classList.contains("active") || document.hidden) return;
      pull(id, false);
    }, POLL_MS);
  }

  /* ---------- همین کار، برای نمای مدیر ----------
     نمای هر بخش هر شش ثانیه تازه می‌شد، ولی نمای مدیر فقط یک بار
     موقعِ کلیک خوانده می‌شد و بعد تا رفرشِ صفحه دست نمی‌خورد. یعنی
     کسی که این نما را باز گذاشته بود، کارِ تازهٔ بقیه را نمی‌دید —
     و این‌جا دقیقاً همان جایی است که آدم می‌نشیند و نگاه می‌کند.

     نوبت‌های بعدی افزایشی‌اند نه کامل: بارِ اول باید کلِ ردیف‌ها
     بیاید، ولی تکرارِ آن هر شش ثانیه یعنی خواندنِ همهٔ جدول‌ها از
     اول. ردیف‌ها در STATE می‌مانند، پس بعدش فقط تغییرها لازم است. */
  var MGR = { timer: null };

  function stopAll() {
    for (var k in STATE) if (STATE[k].timer) { clearInterval(STATE[k].timer); STATE[k].timer = null; }
    if (MGR.timer) { clearInterval(MGR.timer); MGR.timer = null; }
  }

  function startMgrPoll() {
    stopAll();
    MGR.timer = setInterval(function () {
      var sec = document.getElementById("view-shared-mgr");
      if (!sec || !sec.classList.contains("active") || document.hidden) return;
      mgrRefresh(false);
    }, POLL_MS);
  }

  /* وقتی کاربر از این بخش بیرون می‌رود، تایمر هم خاموش می‌شود */
  document.addEventListener("click", function (e) {
    var b = e.target.closest ? e.target.closest(".navbtn") : null;
    if (b && String(b.getAttribute("data-view") || "").indexOf("shared-") !== 0) stopAll();
  });
  document.addEventListener("visibilitychange", function () {
    if (document.hidden) return;
    for (var k in STATE) {
      var sec = document.getElementById("view-shared-" + k);
      if (sec && sec.classList.contains("active")) pull(k, false);
    }
    /* برگشتن به تب هم مثلِ نوبتِ تایمر است؛ نمای مدیر هم باید جا بیفتد */
    var mg = document.getElementById("view-shared-mgr");
    if (mg && mg.classList.contains("active")) mgrRefresh(false);
  });


  /* ==================== خبرِ کارِ تازه ====================
     وقتی کسی در یک بخشِ گروهی کاری می‌گذارد، بقیه باید بفهمند — بدونِ
     اینکه لازم باشد همان بخش را باز نگه دارند.

     دو نکته که شکلِ این کد را تعیین کرد:

     یک) ردیف اول خالی ساخته می‌شود و بعد پُر. پس «ردیفِ تازه» لحظهٔ
     بدی برای خبر دادن است: عنوانش هنوز خالی است. خبر وقتی می‌رود که
     ردیف برای اولین بار عنوان‌دار می‌شود.

     دو) تازه‌سازیِ عادی فقط وقتی کار می‌کند که همان بخش باز باشد.
     این‌جا پس‌زمینه‌ای جدا هر نیم‌دقیقه یک بار می‌پرسد، و وقتی تب پنهان
     است نمی‌پرسد — یک تبِ فراموش‌شده نباید تا ابد به سرور بزند. به‌جایش
     لحظه‌ای که آدم برمی‌گردد، همان‌جا می‌پرسد. */
  var NEWS_MS = 30000;
  var news = { since: 0, seen: {}, mine: {}, unread: {}, ready: false, timer: null, busy: false };
  var MUTE_KEY = "sharedNoteMute";

  function muted() {
    try { return localStorage.getItem(MUTE_KEY) === "1"; } catch (e) { return false; }
  }
  function setMuted(v) {
    try { localStorage.setItem(MUTE_KEY, v ? "1" : "0"); } catch (e) { /* بی‌حافظه هم کار می‌کند */ }
  }

  /* صدا از خودِ مرورگر ساخته می‌شود، نه از فایل: یک درخواستِ کمتر، و
     در تمِ شب و روز و آفلاین هم فرقی نمی‌کند. مرورگرها تا اولین کلیکِ
     آدم اجازهٔ صدا نمی‌دهند، پس AudioContext همان موقع ساخته می‌شود. */
  var actx = null;
  function wakeAudio() {
    if (actx) { if (actx.state === "suspended") actx.resume(); return; }
    var C = window.AudioContext || window.webkitAudioContext;
    if (!C) return;
    try { actx = new C(); } catch (e) { actx = null; }
  }
  document.addEventListener("pointerdown", wakeAudio, { once: true });
  document.addEventListener("keydown", wakeAudio, { once: true });

  function ding(high) {
    if (muted()) return;
    wakeAudio();
    if (!actx || actx.state !== "running") return;
    try {
      /* دو نتِ کوتاه؛ کارِ سپرده‌شده به خودِ آدم یک پرده بالاتر است */
      [0, 0.13].forEach(function (t, i) {
        var o = actx.createOscillator(), g = actx.createGain();
        o.type = "sine";
        o.frequency.value = (high ? 784 : 587) * (i ? 1.25 : 1);
        var at = actx.currentTime + t;
        g.gain.setValueAtTime(0.0001, at);
        g.gain.exponentialRampToValueAtTime(0.14, at + 0.012);
        g.gain.exponentialRampToValueAtTime(0.0001, at + 0.11);
        o.connect(g); g.connect(actx.destination);
        o.start(at); o.stop(at + 0.13);
      });
    } catch (e) { /* صدا تزئینی است؛ نبودش کار را نمی‌خواباند */ }
  }

  function noteWrap() {
    var w = document.getElementById("shNotes");
    if (!w) {
      w = document.createElement("div");
      w.id = "shNotes"; w.className = "shn-wrap";
      document.body.appendChild(w);
    }
    return w;
  }

  /* عنوانِ کار: ستونِ «کار» اگر بود، وگرنه اولین خانهٔ متنیِ ردیف. یک
     جدولِ یادداشت ستونِ task ندارد ولی باز هم حرفی برای گفتن دارد. */
  function rowTitle(box, v) {
    if (!v) return "";
    if (v.task) return String(v.task);
    var cols = (box && box.cols) || [];
    for (var i = 0; i < cols.length; i++) {
      var c = cols[i];
      if (c.kind === "who" || c.kind === "made") continue;
      var t = v[c.k];
      if (t && String(t).trim()) return String(t);
    }
    return "";
  }

  /* بردنِ چشم روی یک ردیف. جدول شاید هنوز نیامده باشد — بخش تازه باز
     شده و دارد از سرور می‌گیرد — پس چند ثانیه صبر می‌کنیم، نه اینکه
     یک بار نگاه کنیم و بی‌صدا رد شویم. */
  function spotRow(boxId, rid, tries) {
    tries = tries || 0;
    var sec = document.getElementById("view-shared-" + boxId);
    var tr = sec && sec.querySelector('tr.sh-row[data-rid="' + rid + '"]');
    if (!tr) {
      if (tries < 24) setTimeout(function () { spotRow(boxId, rid, tries + 1); }, 250);
      return;
    }
    try { tr.scrollIntoView({ behavior: "smooth", block: "center" }); } catch (e) { tr.scrollIntoView(); }
    tr.classList.remove("sh-spot");
    void tr.offsetWidth;            /* تا انیمیشن دوباره از اول بیفتد */
    tr.classList.add("sh-spot");
    clearTimeout(spotRow.t);
    spotRow.t = setTimeout(function () { tr.classList.remove("sh-spot"); }, 6000);
  }

  function toast(kind, box, row, title) {
    var el = document.createElement("div");
    el.className = "shn" + (kind === "mine" ? " mine" : "");
    var who = row.owner ? nameOf(box, row.owner) : "";
    el.innerHTML =
      '<span class="ic">' + (kind === "mine" ? "🔔" : "🆕") + "</span>" +
      '<span class="bd"><span class="hd">' +
        (kind === "mine" ? "کاری به شما سپرده شد" : "کارِ تازه") + "</span>" +
        '<span class="tx">' + esc(title) + "</span>" +
        '<span class="mt">' + esc(box.title) + (who ? " · " + esc(who) : "") + "</span>" +
      "</span>" +
      '<button type="button" class="x" title="بستن">✕</button>';

    var off = function () {
      el.classList.add("go");
      setTimeout(function () { if (el.parentNode) el.parentNode.removeChild(el); }, 320);
    };
    el.querySelector(".x").addEventListener("click", function (e) { e.stopPropagation(); off(); });
    /* زدن روی خبر می‌برد سرِ همان بخش — چون کارِ بعدیِ آدم همین است */
    el.addEventListener("click", function () {
      var b = navOf(box.id);
      /* فهرستِ کنار بلندتر از صفحه است و دکمهٔ گروه معمولاً پایین‌تر از
         دیدِ آدم می‌افتد؛ بدونِ این، کلیک کار می‌کند ولی معلوم نیست
         کجا رفتیم. */
      if (b) { b.scrollIntoView({ block: "nearest" }); b.click(); }
      /* و بعد سرِ خودِ همان ردیف — رفتن به بخش کافی نبود: آدم باید
         در فهرست دنبالش می‌گشت. */
      spotRow(box.id, row.rid);
      off();
    });
    /* شمارنده فقط وقتی بالا می‌رود که همان بخش جلوِ چشم نباشد */
    var sec = document.getElementById("view-shared-" + box.id);
    if (!sec || !sec.classList.contains("active") || document.hidden) {
      news.unread[box.id] = (news.unread[box.id] || 0) + 1;
      paintDot(box.id);
    }
    noteWrap().appendChild(el);
    /* بیشتر از چهار تا روی هم تلنبار نشود */
    var w = noteWrap();
    while (w.children.length > 4) w.removeChild(w.firstChild);
    setTimeout(off, kind === "mine" ? 14000 : 9000);
  }

  async function newsPull() {
    if (news.busy || !BOXES.length) return;
    news.busy = true;
    try {
      var r = await apiCall("/shared-news?since=" + news.since);
      if (!r.ok) return;
      var list = r.data.rows || [];
      var first = !news.ready;
      news.ready = true;
      for (var i = 0; i < list.length; i++) {
        var row = list[i];
        news.since = Math.max(news.since, row.updated || 0);
        var box = BOXES.find(function (b) { return b.id === row.box; });
        if (!box) continue;
        var key = row.box + "|" + row.rid;
        var title = rowTitle(box, row.v);
        var who = row.v && row.v.who;
        var wasMine = news.mine[key];
        if (who === me()) news.mine[key] = true; else delete news.mine[key];
        /* اولین دور فقط می‌شمارد: وگرنه هر بار باز کردنِ کارتابل، همهٔ
           کارهای موجود یک‌جا خبر می‌شدند. */
        if (first || !title) { if (title) news.seen[key] = true; continue; }
        if (news.seen[key]) {
          /* ردیفی که از قبل بود: فقط وقتی خبر دارد که تازه به من سپرده شده */
          if (who === me() && !wasMine && row.by !== me()) { toast("mine", box, row, title); ding(true); }
          continue;
        }
        news.seen[key] = true;
        if (row.owner === me()) continue;        /* کارِ خودم خبر ندارد */
        var mine = who === me();
        toast(mine ? "mine" : "new", box, row, title);
        ding(mine);
      }
      if (!news.since && r.data.now) news.since = r.data.now;
    } catch (e) { /* شبکه قطع بود؛ نوبتِ بعد */ }
    finally { news.busy = false; }
  }

  function navOf(id) { return document.querySelector('.navbtn[data-view="shared-' + id + '"]'); }

  /* «برو سرِ تغییرهای نخوانده» — همان کاری که برای گفت‌وگوها می‌شود:
     بخشی که بیشترین نخواندهٔ تازه را دارد باز می‌شود. */
  window.SHARED_GO = function () {
    var best = "", n = 0;
    for (var k in news.unread) {
      var v = news.unread[k] || 0;
      if (v > n) { n = v; best = k; }
    }
    var b = best ? navOf(best) : null;
    if (!b) {
      var first = document.querySelector('.navbtn[data-view^="shared-"]');
      b = first || null;
    }
    if (!b) return false;
    b.scrollIntoView({ block: "nearest" });
    b.click();
    return true;
  };

  /* جمعِ نخوانده‌ها، برای زنگوله‌ی نوارِ بالا. همان شمارشی که نشانِ
     کنارِ نامِ بخش از آن می‌آید؛ دو جا، یک عدد. */
  function tellBell() {
    var n = 0;
    for (var k in news.unread) n += news.unread[k] || 0;
    window.SHARED_UNREAD = n;
    try { if (window.BELL) window.BELL.refresh(); } catch (e) { }
  }

  function paintDot(id) {
    tellBell();
    var btn = navOf(id);
    if (!btn) return;
    var dot = btn.querySelector(".shn-dot");
    var n = news.unread[id] || 0;
    if (!n) { if (dot) dot.remove(); return; }
    if (!dot) {
      dot = document.createElement("span");
      dot.className = "shn-dot";
      btn.appendChild(dot);
    }
    dot.textContent = faNum(n);
  }

  function clearDot(id) {
    if (!news.unread[id]) return;
    delete news.unread[id];
    paintDot(id);
    tellBell();
  }

  /* باز کردنِ بخش یعنی دیدمش */
  document.addEventListener("click", function (e) {
    var b = e.target.closest ? e.target.closest(".navbtn") : null;
    if (!b) return;
    var v = String(b.getAttribute("data-view") || "");
    if (v.indexOf("shared-") === 0) clearDot(v.slice(7));
  });

  function paintBells() {
    var on = !muted();
    var all = document.querySelectorAll("[data-shbell]");
    for (var i = 0; i < all.length; i++) {
      all[i].textContent = on ? "🔔" : "🔕";
      all[i].title = on ? "صدای خبر روشن است — برای خاموش کردن بزنید"
                        : "صدای خبر خاموش است — برای روشن کردن بزنید";
      all[i].classList.toggle("off", !on);
    }
  }

  document.addEventListener("click", function (e) {
    var b = e.target.closest ? e.target.closest("[data-shbell]") : null;
    if (!b) return;
    setMuted(!muted());
    paintBells();
    if (!muted()) ding(false);   /* تا بشنود چه چیزی را روشن کرده */
  });

  function startNews() {
    paintBells();
    if (news.timer || !BOXES.length) return;
    newsPull();
    news.timer = setInterval(function () {
      if (!document.hidden) newsPull();
    }, NEWS_MS);
    document.addEventListener("visibilitychange", function () {
      if (!document.hidden) newsPull();
    });
  }

  /* ==================== نمای مدیر ====================
     کسی که مدیرِ دست‌کم یک جدولِ تیمی است، یک بخشِ تازه در نوار کنار
     می‌گیرد: همهٔ کارهای همهٔ نفراتش، یک‌جا.

     چرا این‌جا و نه در قالبِ کارتابل؟ چون داده‌اش همین‌جاست. اگر در
     قالب می‌نشست، باید همان کشیدنِ ردیف‌ها و همان قاعده‌های دسترسی دو
     بار نوشته می‌شد — یک بار برای هر قالب.

     پالتِ نمودار از خودِ صفحه می‌آید (chartTone)، نه یک پالتِ تازه:
     رنگِ «انجام شد» باید همان رنگی باشد که کاربر جای دیگرِ کارتابل
     دیده، وگرنه دو زبانِ رنگی در یک صفحه می‌شود. */

  function mgrBoxes() {
    return BOXES.filter(function (b) { return isMgr(b) && hasWho(b); });
  }

  /* تاریخ شمسی «۱۴۰۴/۰۸/۱۵» → عدد ۱۴۰۴۰۸۱۵، برای مقایسه. رشته‌ها را
     مستقیم مقایسه نمی‌کنیم چون «۱۴۰۴/۹/۱» و «۱۴۰۴/۱۰/۱» را برعکس
     می‌چیند. */
  function jNum(t) {
    var d = String(t == null ? "" : t)
      .replace(/[۰-۹]/g, function (c) { return "۰۱۲۳۴۵۶۷۸۹".indexOf(c); })
      .match(/(\d{4})\D+(\d{1,2})\D+(\d{1,2})/);
    return d ? Number(d[1]) * 10000 + Number(d[2]) * 100 + Number(d[3]) : 0;
  }
  /* از formatToParts، نه از تکه‌تکه کردنِ رشته: خروجیِ این قالب
     «07/02/1405 AP» است — ماه اول می‌آید و «AP» هم تهش هست. هر الگویی
     که روی رشته بنویسیم یک روز با یک زبان یا یک مرورگرِ دیگر می‌شکند،
     و این یکی شکسته بود: todayJ صفر برمی‌گرداند و هیچ کاری هیچ‌وقت
     «از مهلت گذشته» شمرده نمی‌شد. */
  function todayJ() {
    try {
      var g = {};
      new Intl.DateTimeFormat("en-u-ca-persian-nu-latn",
        { year: "numeric", month: "2-digit", day: "2-digit" })
        .formatToParts(new Date()).forEach(function (x) { g[x.type] = x.value; });
      return Number(g.year) * 10000 + Number(g.month) * 100 + Number(g.day);
    } catch (e) { return 0; }
  }

  function mgrCollect() {
    var boxes = mgrBoxes();
    var today = todayJ();
    var people = {};     /* slug → شمارش‌ها */
    var rows = [];
    boxes.forEach(function (b) {
      var done = doneWord(b);
      var s = st(b.id);
      Object.keys(s.rows).forEach(function (rid) {
        var r = s.rows[rid];
        var who = (r.v && r.v.who) || "";
        var stat = (r.v && r.v.stat) || "";
        var due = jNum(r.v && r.v.due);
        var isDone = done && stat === done;
        var late = !isDone && due && today && due < today;
        var p = people[who] || (people[who] = { slug: who, all: 0, done: 0, doing: 0, todo: 0, late: 0 });
        p.all++;
        if (isDone) p.done++;
        else if (stat && stat.indexOf("در حال") === 0) p.doing++;
        else p.todo++;
        if (late) p.late++;
        /* عنوانِ کار از همان جایی می‌آید که خبرها می‌گیرندش: ستونِ
           «کار» اگر بود، وگرنه اولین خانهٔ متنیِ ردیف. جدولِ دلخواه
           ستونِ task ندارد و پیش از این ردیف‌هایش این‌جا بی‌نام
           می‌افتادند. */
        rows.push({ box: b, rid: rid, who: who, task: rowTitle(b, r.v),
                    stat: stat, due: (r.v && r.v.due) || "", late: late, done: isDone,
                    pri: (r.v && r.v.pri) || "" });
      });
    });
    return { boxes: boxes, people: people, rows: rows };
  }

  function mgrMount() {
    if (!mgrBoxes().length || document.getElementById("view-shared-mgr")) return;
    var nav = document.querySelector(".nav-list");
    var host = document.querySelector(".content");
    if (!nav || !host) return;

    var btn = document.createElement("button");
    btn.className = "navbtn";
    btn.setAttribute("data-view", "shared-mgr");
    btn.innerHTML = '<span class="ic">👥</span> نمای مدیر';
    /* گروهِ «راهنما و تنظیمات»، نه خودِ دکمه: دکمه فرزندِ مستقیمِ نوار
       نیست و insertBefore رویش خطا می‌دهد. */
    var ref = nav.querySelector('.navbtn[data-view="guide"]')
           || nav.querySelector('.navbtn[data-view="settings"]');
    var before = ref ? ((ref.closest && ref.closest('.nav-grp')) || ref) : null;
    nav.insertBefore(btn, before || null);

    var sec = document.createElement("section");
    sec.className = "view"; sec.id = "view-shared-mgr";
    sec.innerHTML =
      '<div class="section-title">نمای مدیر</div>' +
      '<div class="section-sub">کارهای همهٔ نفراتِ گروه‌هایی که مدیرشان هستید، یک‌جا.</div>' +
      '<div class="mg-wrap">' +
        '<div class="mg-kpis" id="mgKpis"></div>' +
        '<div class="mg-card">' +
          '<div class="mg-h">پیشرفتِ کل<span class="sub" id="mgPct"></span></div>' +
          '<div id="mgBar"></div>' +
        '</div>' +
        /* نمودارها اگر کتابخانه نیامد اصلاً ساخته نمی‌شوند؛ میله‌های
           بالا و فهرستِ پایین بدونشان هم کارشان را می‌کنند. */
        '<div class="mg-charts" id="mgCharts" hidden>' +
          '<div class="mg-card">' +
            '<div class="mg-h">وضعیتِ کارها<span class="sub">سهمِ هر وضعیت از کلِ کارها</span></div>' +
            '<div class="mg-ch"><canvas id="mgChStat"></canvas></div>' +
          '</div>' +
          '<div class="mg-card">' +
            '<div class="mg-h">مهلت‌ها<span class="sub">کارهای تمام‌نشده، بر اساس اینکه چقدر وقت مانده</span></div>' +
            '<div class="mg-ch"><canvas id="mgChDue"></canvas></div>' +
          '</div>' +
          '<div class="mg-card wide">' +
            '<div class="mg-h">بارِ کارِ هر نفر<span class="sub">انجام‌شده، در جریان و مانده — روی هم</span></div>' +
            '<div class="mg-ch" id="mgChPeopleBox"><canvas id="mgChPeople"></canvas></div>' +
          '</div>' +
          '<div class="mg-card wide">' +
            '<div class="mg-h">هر گروه چقدر کارِ باز دارد<span class="sub">تمام‌نشده‌ها به تفکیکِ جدول</span></div>' +
            '<div class="mg-ch" id="mgChBoxesBox"><canvas id="mgChBoxes"></canvas></div>' +
          '</div>' +
        '</div>' +
        '<div class="mg-card">' +
          '<div class="mg-h">کارِ هر نفر<span class="sub">از پرکارترین به کم‌کارترین</span></div>' +
          '<div class="mg-people" id="mgPeople"></div>' +
        '</div>' +
        '<div class="mg-card">' +
          '<div class="mg-h">کارها به تفکیکِ نفر</div>' +
          '<div class="mg-fil" id="mgFil"></div>' +
          '<div id="mgList"></div>' +
        '</div>' +
      '</div>';
    var foot = host.querySelector(".appfoot");
    host.insertBefore(sec, foot || null);

    btn.addEventListener("click", function () {
      var all = document.querySelectorAll(".navbtn");
      for (var i = 0; i < all.length; i++) all[i].classList.remove("active");
      btn.classList.add("active");
      var vs = document.querySelectorAll(".view");
      for (var j = 0; j < vs.length; j++) vs[j].classList.remove("active");
      sec.classList.add("active");
      mgrRefresh(true);
      startMgrPoll();
    });
  }

  /* ردیف‌های همهٔ جدول‌های زیرِ دستِ مدیر را می‌خواند. هر بخش یک
     درخواست.

     بارِ اول کامل (since=0)، چون این نما کلِ تصویر را می‌خواهد. ولی
     نوبت‌های تایمر افزایشی‌اند: ردیف‌ها در STATE مانده‌اند و فقط
     تغییرها لازم است. اگر این‌جا هم کامل می‌خواند، هر شش ثانیه همهٔ
     جدول‌ها از اول خوانده می‌شدند. */
  async function mgrRefresh(full) {
    if (mgrRefresh.busy) return;
    mgrRefresh.busy = true;
    try {
      var boxes = mgrBoxes();
      await Promise.all(boxes.map(function (b) { return pull(b.id, full !== false); }));
      mgrPaint();
    } finally { mgrRefresh.busy = false; }
  }

  var MG_FILTER = "all";

  function mgrTone() {
    return (window.chartTone ? window.chartTone() : null) ||
      { done: "#1E7A4A", doing: "#1A4FA3", todo: "#B5791B", bad: "#A6222B",
        none: "#CFD7E0", surface: "#FFFFFF" };
  }

  /* میلهٔ انباشته. هر بخش فاصله و برچسبِ خودش را دارد، چون رنگ
     به‌تنهایی برای همهٔ انواعِ کوررنگی کافی نیست. */
  /* «max» یعنی این میله باید نسبت به پرکارترین نفر باریک‌تر شود. بدونِ
     آن، کسی با یک کار همان‌قدر شلوغ به نظر می‌رسد که کسی با ده کار —
     یعنی نمودار دقیقاً همان چیزی را پنهان می‌کند که مدیر دنبالش است. */
  function mgBar(t, c, max) {
    var total = c.done + c.doing + c.todo;
    var w = (max && max > 0) ? Math.max(6, Math.round(total * 100 / max)) : 100;
    if (!total) return '<div class="mg-bar" style="width:6%"></div>';
    var seg = [[c.done, t.done, "انجام شده"], [c.doing, t.doing, "در حال انجام"],
               [c.todo, t.todo, "انجام نشده"]];
    return '<div class="mg-bar" style="width:' + w + '%">' + seg.map(function (x) {
      return x[0] ? '<i style="flex:' + x[0] + ';background:' + x[1] + '" title="' +
                    esc(x[2] + ": " + x[0]) + '"></i>' : "";
    }).join("") + "</div>";
  }

  /* رنگِ ثابت برای هر آدم — از خودِ نشانه‌اش درمی‌آید، پس هر بار همان
     رنگ است. روشناییِ ۴۰٪ نگه داشته شده تا متنِ سفید رویش در هر رنگی
     خوانا بماند، و در تمِ شب هم همان است. */
  function mgHue(slug) {
    if (!slug) return "var(--ink-faint)";   /* «بدونِ مسئول» آدم نیست، پس رنگِ آدم نمی‌گیرد */
    var h = 0, t = String(slug);
    for (var i = 0; i < t.length; i++) h = (h * 31 + t.charCodeAt(i)) % 360;
    return "hsl(" + h + ",38%,40%)";
  }

  /* دو حرفِ اول، یا یک حرف از هر کلمه اگر نام چند کلمه‌ای باشد */
  function mgInit(name) {
    var w = String(name || "").trim().split(/\s+/);
    return w.length > 1 ? (w[0].charAt(0) + w[1].charAt(0)) : w[0].slice(0, 2);
  }

  function mgLegend(t, c) {
    return '<div class="mg-leg">' + [
      ["انجام شده", c.done, t.done], ["در حال انجام", c.doing, t.doing],
      ["انجام نشده", c.todo, t.todo]
    ].map(function (x) {
      return '<span><b style="background:' + x[2] + '"></b>' + esc(x[0]) +
             " <em>" + faNum(x[1]) + "</em></span>";
    }).join("") + "</div>";
  }

  function mgChip(label, color) {
    return '<span class="mg-chip" style="background:' + color + '1A;color:' + color +
           ';border-color:' + color + '33"><i class="dot" style="background:' + color +
           '"></i>' + esc(label) + "</span>";
  }

  /* ==================== نمودارهای نمای مدیر ====================
     میله‌های CSS بالا سرِ جایشان می‌مانند: هم سبک‌اند، هم وقتی
     کتابخانهٔ نمودار نیاید (یا نسخهٔ آفلاینِ پشتیبان باز شود) تنها
     چیزی هستند که کار می‌کند. نمودارها رویشان اضافه می‌شوند، نه
     جایشان.

     رنگ‌ها از chartTone می‌آیند، همان رنگ‌هایی که «انجام شد» و «در
     حال انجام» جای دیگرِ کارتابل دارند. */

  var MG_CH = {};   /* id → نمودارِ ساخته‌شده، تا هر بار نابود شود */

  function mgFont() { return getComputedStyle(document.body).fontFamily; }

  function mgDestroy(id) {
    if (MG_CH[id]) { try { MG_CH[id].destroy(); } catch (e) {} MG_CH[id] = null; }
  }

  /* عددِ کل، وسطِ دونات — بزرگ‌ترین فضای خالیِ نمودار */
  var mgCenter = {
    id: "mgCenter",
    afterDraw: function (c, a, o) {
      if (!o || !o.on) return;
      var m = c.getDatasetMeta(0);
      if (!m || !m.data || !m.data.length) return;
      var el = m.data[0], g = c.ctx, f = mgFont();
      g.save();
      g.textAlign = "center"; g.textBaseline = "middle";
      g.fillStyle = o.sub; g.font = "11px " + f;
      g.fillText(o.label, el.x, el.y - 14);
      g.fillStyle = o.main; g.font = "700 22px " + f;
      g.fillText(o.total, el.x, el.y + 9);
      g.restore();
    }
  };

  /* عددِ هر میله روی خودش. بدونِ این، خواندنِ نمودار به نگه داشتنِ
     موشواره بند است — و مدیر معمولاً فقط نگاه می‌کند. */
  var mgVals = {
    id: "mgVals",
    afterDatasetsDraw: function (c, a, o) {
      if (!o || !o.on) return;
      var g = c.ctx;
      g.save();
      g.font = "600 10.5px " + mgFont();
      g.fillStyle = o.color;
      g.textAlign = o.horiz ? "left" : "center";
      g.textBaseline = o.horiz ? "middle" : "bottom";
      c.data.datasets.forEach(function (ds, di) {
        var meta = c.getDatasetMeta(di);
        if (meta.hidden) return;
        meta.data.forEach(function (el, i) {
          var v = ds.data[i];
          if (!v) return;
          g.fillText(faNum(v), el.x + (o.horiz ? 6 : 0), el.y - (o.horiz ? 0 : 5));
        });
      });
      g.restore();
    }
  };

  function mgAxis(t) {
    return {
      grid: { color: "rgba(128,128,128,.13)" },
      border: { display: false },
      ticks: { font: { size: 11, family: mgFont() },
               callback: function (v) { return faNum(v); } }
    };
  }

  function mgTooltip() {
    return {
      backgroundColor: "rgba(11,37,69,.93)", padding: 10, cornerRadius: 9,
      titleFont: { size: 12.5, family: mgFont() },
      bodyFont: { size: 12.5, family: mgFont() },
      callbacks: { label: function (c) {
        var v = c.parsed;
        var n = (v && typeof v === "object") ? (v.x != null ? v.x : v.y) : v;
        return " " + (c.dataset.label ? c.dataset.label + ": " : "") + faNum(n);
      } }
    };
  }

  /* چند روز تا مهلت. خروجی یکی از کلیدهای MG_DUE است. */
  var MG_DUE = ["گذشته", "امروز و فردا", "تا یک هفته", "دیرتر", "بی‌مهلت"];
  function mgDueBucket(due, today) {
    if (!due || !today) return 4;
    if (due < today) return 0;
    /* فاصلهٔ تقریبی بر حسب روز، از همان عددِ ۱۴۰۴۰۸۱۵ */
    var d = mgDays(due) - mgDays(today);
    return d <= 1 ? 1 : d <= 7 ? 2 : 3;
  }
  /* شمارِ روزِ تقریبی از عددِ شمسی. ماه‌های ۱ تا ۶ سی‌ویک روزه‌اند و
     بقیه سی — برای سطل‌بندی همین دقت کافی است. */
  function mgDays(n) {
    var y = Math.floor(n / 10000), m = Math.floor(n / 100) % 100, d = n % 100;
    var acc = 0;
    for (var i = 1; i < m; i++) acc += i <= 6 ? 31 : 30;
    return y * 365 + acc + d;
  }

  async function mgrCharts(d, t, tot) {
    var box = document.getElementById("mgCharts");
    if (!box) return;
    var lib = window.ensureChartLib ? await window.ensureChartLib() : (typeof Chart !== "undefined");
    if (!lib || typeof Chart === "undefined") {
      /* بی‌کتابخانه — نسخهٔ آفلاینِ پشتیبان هم همین حالت است — میله‌های
         CSS تنها چیزی هستند که کار می‌کند، پس سرِ جایشان می‌مانند. */
      box.hidden = true;
      var w0 = document.querySelector("#view-shared-mgr .mg-wrap");
      if (w0) w0.classList.remove("has-ch");
      return;
    }
    box.hidden = false;
    var wrap = document.querySelector("#view-shared-mgr .mg-wrap");
    if (wrap) wrap.classList.add("has-ch");
    var dark = t.done !== "#1E7A4A";
    var ink = dark ? "#E7EEF4" : "#0B2545";
    var dim = dark ? "#8DA0B2" : "#5B6E82";
    var valColor = dark ? "#AAB9C7" : "#43586D";

    /* ---- ۱) وضعیتِ کارها ---- */
    mgDestroy("stat");
    var sv = [tot.done, tot.doing, tot.todo];
    var sc = [t.done, t.doing, t.todo];
    var sl = ["انجام شده", "در حال انجام", "انجام نشده"];
    if (tot.all) MG_CH.stat = new Chart(document.getElementById("mgChStat").getContext("2d"), {
      type: "doughnut",
      data: { labels: sl, datasets: [{ data: sv, backgroundColor: sc,
              borderColor: t.surface, borderWidth: 2, hoverOffset: 10 }] },
      plugins: [mgCenter],
      options: {
        cutout: "60%",
        layout: { padding: 6 },
        plugins: {
          mgCenter: { on: true, total: faNum(tot.all), label: "کلِ کارها",
                      main: ink, sub: dim },
          legend: { position: "bottom",
                    labels: { boxWidth: 11, boxHeight: 11, usePointStyle: true,
                              pointStyle: "rectRounded", padding: 13,
                              font: { size: 12, family: mgFont() },
                              generateLabels: function (c) {
                                return sl.map(function (n, i) {
                                  return { text: n + " — " + faNum(sv[i]),
                                           fillStyle: sc[i], strokeStyle: sc[i],
                                           lineWidth: 0, index: i };
                                });
                              } } },
          tooltip: mgTooltip()
        }
      }
    });

    /* ---- ۲) مهلت‌ها ---- */
    mgDestroy("due");
    var today = todayJ();
    var buck = [0, 0, 0, 0, 0];
    d.rows.forEach(function (r) {
      if (r.done) return;                      /* تمام‌شده مهلت ندارد */
      buck[mgDueBucket(jNum(r.due), today)]++;
    });
    var bc = [t.bad, t.todo, t.doing, t.done, t.none];
    MG_CH.due = new Chart(document.getElementById("mgChDue").getContext("2d"), {
      type: "bar",
      data: { labels: MG_DUE, datasets: [{ label: "کارِ تمام‌نشده", data: buck,
              backgroundColor: bc, borderRadius: 7, borderWidth: 0 }] },
      plugins: [mgVals],
      options: {
        layout: { padding: { top: 16 } },
        plugins: { legend: { display: false }, tooltip: mgTooltip(),
                   mgVals: { on: true, horiz: false, color: valColor } },
        scales: { x: { grid: { display: false }, border: { display: false },
                       ticks: { font: { size: 11, family: mgFont() } } },
                  y: Object.assign(mgAxis(t), { beginAtZero: true, ticks:
                       Object.assign(mgAxis(t).ticks, { precision: 0 }) }) }
      }
    });

    /* ---- ۳) بارِ کارِ هر نفر ---- */
    mgDestroy("people");
    var slugs = Object.keys(d.people).sort(function (a, b) {
      return d.people[b].all - d.people[a].all;
    });
    var names = slugs.map(function (k) {
      return k ? nameOfAny(d.boxes, k) : "بدونِ مسئول";
    });
    /* هر نفر یک ردیف؛ قاب با تعدادِ نفرات بلند می‌شود وگرنه ده نفر
       روی هم فشرده می‌شوند. */
    var pb = document.getElementById("mgChPeopleBox");
    if (pb) pb.style.setProperty("--mgh",
      Math.max(220, Math.min(900, slugs.length * 38 + 70)) + "px");
    if (slugs.length) MG_CH.people = new Chart(
      document.getElementById("mgChPeople").getContext("2d"), {
      type: "bar",
      data: { labels: names, datasets: [
        { label: "انجام شده", data: slugs.map(function (k) { return d.people[k].done; }),
          backgroundColor: t.done, borderRadius: 5, borderWidth: 0 },
        { label: "در حال انجام", data: slugs.map(function (k) { return d.people[k].doing; }),
          backgroundColor: t.doing, borderRadius: 5, borderWidth: 0 },
        { label: "انجام نشده", data: slugs.map(function (k) { return d.people[k].todo; }),
          backgroundColor: t.todo, borderRadius: 5, borderWidth: 0 }
      ] },
      options: {
        indexAxis: "y",
        layout: { padding: { left: 6, right: 20 } },
        plugins: {
          legend: { position: "bottom",
                    labels: { boxWidth: 11, boxHeight: 11, usePointStyle: true,
                              pointStyle: "rectRounded", padding: 13,
                              font: { size: 12, family: mgFont() } } },
          tooltip: Object.assign(mgTooltip(), { mode: "index" })
        },
        scales: {
          x: Object.assign(mgAxis(t), { stacked: true, beginAtZero: true }),
          y: { stacked: true, grid: { display: false }, border: { display: false },
               ticks: { font: { size: 11.5, family: mgFont() },
                        callback: function (v) {
                          var s2 = this.getLabelForValue(v);
                          return String(s2).length > 18 ? String(s2).slice(0, 17) + "…" : s2;
                        } } }
        }
      }
    });

    /* ---- ۴) کارِ بازِ هر گروه ---- */
    mgDestroy("boxes");
    var per = {};
    d.rows.forEach(function (r) {
      if (r.done) return;
      var k = r.box.title || r.box.id;
      var o = per[k] || (per[k] = { open: 0, late: 0 });
      o.open++;
      if (r.late) o.late++;
    });
    var bk = Object.keys(per).sort(function (a, b) { return per[b].open - per[a].open; });
    var bb = document.getElementById("mgChBoxesBox");
    if (bb) bb.style.setProperty("--mgh",
      Math.max(200, Math.min(700, bk.length * 40 + 70)) + "px");
    if (bk.length) MG_CH.boxes = new Chart(
      document.getElementById("mgChBoxes").getContext("2d"), {
      type: "bar",
      data: { labels: bk, datasets: [
        { label: "از مهلت گذشته", data: bk.map(function (k) { return per[k].late; }),
          backgroundColor: t.bad, borderRadius: 5, borderWidth: 0 },
        { label: "بازِ دیگر", data: bk.map(function (k) { return per[k].open - per[k].late; }),
          backgroundColor: t.doing, borderRadius: 5, borderWidth: 0 }
      ] },
      plugins: [mgVals],
      options: {
        indexAxis: "y",
        layout: { padding: { left: 6, right: 20 } },
        plugins: {
          legend: { position: "bottom",
                    labels: { boxWidth: 11, boxHeight: 11, usePointStyle: true,
                              pointStyle: "rectRounded", padding: 13,
                              font: { size: 12, family: mgFont() } } },
          tooltip: Object.assign(mgTooltip(), { mode: "index" }),
          mgVals: { on: false }
        },
        scales: {
          x: Object.assign(mgAxis(t), { stacked: true, beginAtZero: true }),
          y: { stacked: true, grid: { display: false }, border: { display: false },
               ticks: { font: { size: 11.5, family: mgFont() },
                        callback: function (v) {
                          var s2 = this.getLabelForValue(v);
                          return String(s2).length > 22 ? String(s2).slice(0, 21) + "…" : s2;
                        } } }
        }
      }
    });
  }

  function mgrPaint() {
    var d = mgrCollect();
    var t = mgrTone();

    var tot = { all: 0, done: 0, doing: 0, todo: 0, late: 0 };
    Object.keys(d.people).forEach(function (k) {
      var p = d.people[k];
      tot.all += p.all; tot.done += p.done; tot.doing += p.doing;
      tot.todo += p.todo; tot.late += p.late;
    });

    var kpi = document.getElementById("mgKpis");
    if (kpi) kpi.innerHTML = [
      ["کل کارها", tot.all, "var(--ink-faint)"],
      ["انجام شده", tot.done, t.done],
      ["در حال انجام", tot.doing, t.doing],
      ["انجام نشده", tot.todo, t.todo],
      ["از مهلت گذشته", tot.late, tot.late ? t.bad : "var(--ink-faint)"]
    ].map(function (x) {
      return '<div class="mg-kpi" style="--kc:' + x[2] + '">' +
        '<span class="n"' + (x[1] && x[2].charAt(0) === "#" ? ' style="color:' + x[2] + '"' : "") +
        ">" + faNum(x[1]) + "</span>" +
        '<span class="t">' + esc(x[0]) + "</span></div>";
    }).join("");
    var pct = tot.all ? Math.round(tot.done * 100 / tot.all) : 0;
    var pctEl = document.getElementById("mgPct");
    if (pctEl) pctEl.textContent = faNum(pct) + "٪ تمام شده";
    var barEl = document.getElementById("mgBar");
    if (barEl) barEl.innerHTML = mgBar(t, tot) + mgLegend(t, tot);

    /* نمودارها جدا کشیده می‌شوند و منتظرِ کتابخانه می‌مانند؛ بقیهٔ
       صفحه نباید پشتِ آن معطل بماند. */
    mgrCharts(d, t, tot);

    /* ---- هر نفر یک ردیف ---- */
    var slugs = Object.keys(d.people).sort(function (a, b) {
      return d.people[b].all - d.people[a].all;
    });
    var maxAll = slugs.reduce(function (m, k) { return Math.max(m, d.people[k].all); }, 0);
    var people = document.getElementById("mgPeople");
    if (people) people.innerHTML = slugs.length ? mgLegend(t, tot) + slugs.map(function (k) {
      var p = d.people[k];
      var name = k ? nameOfAny(d.boxes, k) : "بدونِ مسئول";
      var pc = p.all ? Math.round(p.done * 100 / p.all) : 0;
      return '<div class="mg-p">' +
        '<span class="mg-av" style="--ac:' + mgHue(k) + '">' + (k ? esc(mgInit(name)) : "—") + "</span>" +
        '<span class="mg-pmid"><span class="mg-pn">' + esc(name) + "</span>" +
          mgBar(t, p, maxAll) + "</span>" +
        '<span class="mg-pr"><b>' + faNum(p.done) + "</b> از " + faNum(p.all) +
          (p.late ? '<br><span style="color:' + t.bad + '">' + faNum(p.late) + " از مهلت گذشته</span>" : "") +
        "</span>" +
        '<span class="mg-pc">' + faNum(pc) + "٪</span></div>";
    }).join("") : '<div class="mg-empty">هنوز کاری به کسی سپرده نشده.</div>';

    /* ---- فیلتر ---- */
    var fil = document.getElementById("mgFil");
    if (fil && !fil.children.length) {
      fil.innerHTML = [["all", "همه"], ["open", "تمام‌نشده"], ["late", "از مهلت گذشته"]]
        .map(function (x) {
          return '<button data-mgf="' + x[0] + '"' + (MG_FILTER === x[0] ? ' class="on"' : "") +
                 ">" + esc(x[1]) + "</button>";
        }).join("");
      fil.addEventListener("click", function (e) {
        var b = e.target.closest ? e.target.closest("[data-mgf]") : null;
        if (!b) return;
        MG_FILTER = b.getAttribute("data-mgf");
        Array.prototype.forEach.call(fil.children, function (x) {
          x.classList.toggle("on", x.getAttribute("data-mgf") === MG_FILTER);
        });
        mgrPaint();
      });
    }

    /* ---- فهرستِ کارها ---- */
    var list = document.getElementById("mgList");
    if (!list) return;
    var rows = d.rows.filter(function (r) {
      if (MG_FILTER === "late") return r.late;
      if (MG_FILTER === "open") return !r.done;
      return true;
    });
    if (!rows.length) {
      list.innerHTML = '<div class="mg-empty">' +
        (MG_FILTER === "all" ? "هنوز کاری ثبت نشده." : "چیزی با این فیلتر نیست.") + "</div>";
      return;
    }
    var statTone = { "انجام شد": t.done, "انجام شده": t.done, "در حال انجام": t.doing };
    list.innerHTML = slugs.map(function (k) {
      var mine = rows.filter(function (r) { return r.who === k; });
      if (!mine.length) return "";
      /* از مهلت گذشته‌ها بالا، چون همان‌هایند که مدیر دنبالشان است */
      mine.sort(function (x, y) { return (y.late ? 1 : 0) - (x.late ? 1 : 0); });
      var p = d.people[k];
      var gname = k ? nameOfAny(d.boxes, k) : "بدونِ مسئول";
      return '<div class="mg-group">' +
        '<div class="mg-gh">' +
          '<span class="mg-av sm" style="--ac:' + mgHue(k) + '">' + (k ? esc(mgInit(gname)) : "—") + "</span>" +
          '<span class="nm">' + esc(gname) + "</span>" +
          '<span class="ct">' + faNum(p.done) + " از " + faNum(p.all) + " انجام شده</span>" +
          (p.late ? mgChip(faNum(p.late) + " از مهلت گذشته", t.bad) : "") +
        "</div>" +
        mine.map(function (r) {
          return '<div class="mg-task">' +
            '<span class="mg-tt">' + esc(r.task || "—") + "</span>" +
            '<span class="mg-meta">' +
              /* «پایین» رنگِ وضعیت نمی‌گیرد: اهمیتش کم است و رنگِ
                 خاکستریِ روشن به‌عنوان رنگِ متن اصلاً خوانا نبود. */
              (r.pri ? (r.pri === "بالا" ? mgChip(r.pri, t.bad)
                       : r.pri === "متوسط" ? mgChip(r.pri, t.todo)
                       : '<span class="mg-chip mg-chip-mute">' + esc(r.pri) + "</span>") : "") +
              (r.stat ? mgChip(r.stat, statTone[r.stat] || t.todo) : "") +
              '<span class="mg-due' + (r.late ? " late" : "") + '">' +
                (r.due ? (r.late ? "⚠ " : "") + esc(r.due) : "بی‌مهلت") + "</span>" +
              '<span class="mg-box">' + esc(r.box.title) + "</span>" +
            "</span></div>";
        }).join("") + "</div>";
    }).join("");
  }

  /* اسمِ آدم ممکن است در هر کدام از جدول‌ها باشد؛ اولین جایی که پیدا شد */
  function nameOfAny(boxes, slug) {
    for (var i = 0; i < boxes.length; i++) {
      var p = (boxes[i].people || []).find(function (x) { return x.slug === slug; });
      if (p) return p.name;
    }
    return slug || "—";
  }

  /* ---------- راه‌اندازی ---------- */
  window.initSharedBoxes = async function () {
    try {
      var r = await apiCall("/shared");
      if (!r.ok) return;
      BOXES = r.data.boxes || [];
      if (!BOXES.length) return;
      addCss();
      /* اول بخش‌های بی‌گروه، بعد گروه‌به‌گروه. ترتیبِ سوار شدن همان
         ترتیبِ نوار کنار است، پس اگر مرتب نمی‌شد، یک بخشِ بی‌گروه
         می‌افتاد زیرِ سرفصلِ گروهِ قبلی و مالِ آن به نظر می‌رسید. */
      /* رشتهٔ خالی خودش از هر نامی کوچک‌تر است، پس همین مقایسه هم
         بی‌گروه‌ها را اول می‌گذارد و هم هر گروه را کنارِ خودش. */
      var order = BOXES.slice().sort(function (a, b) {
        var ao = a.orgPath || "", bo = b.orgPath || "";
        return ao < bo ? -1 : ao > bo ? 1 : 0;
      });
      for (var i = 0; i < order.length; i++) mount(order[i]);
      mgrMount();
      /* تمِ شب که عوض شود، رنگِ نمودارها هم باید عوض شود — درست مثل
         نمودارهای داشبورد و گزارش‌ساز. */
      try {
        new MutationObserver(function () {
          var v = document.getElementById("view-shared-mgr");
          if (v && v.classList.contains("active")) mgrPaint();
        }).observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme"] });
      } catch (e) { /* بدونِ این هم نما کار می‌کند */ }
      /* خبرها مستقل از اینکه کدام بخش باز است کار می‌کنند */
      startNews();
    } catch (e) { /* اگر نیامد، کارتابل بدون این بخش کار می‌کند */ }
  };
})();

/* ==================== نوارِ تبِ گوشی ====================
   روی صفحهٔ باریک، ستونِ کناری یک ردیفِ افقیِ لغزان می‌شود. آن‌جا تبِ
   فعال می‌تواند بیرون از دید باشد — مثلاً «تنظیمات» که ته صف است —
   و کاربر نمی‌فهمد کجاست.

   پس هر بار که تبی فعال می‌شود، خودش را به وسطِ دید می‌آورد. از
   scrollIntoView استفاده می‌شود نه حسابِ دستیِ scrollLeft: در صفحهٔ
   راست‌به‌چپ علامتِ scrollLeft بینِ مرورگرها یکی نیست و همین یک جا
   کافی است که همه‌چیز برعکس شود.

   و فقط وقتی که نوار واقعاً می‌لغزد. روی دسکتاپ ستون عمودی است و
   این کار هیچ نمی‌کند. */
(function () {
  function show(btn) {
    if (!btn) return;
    var nav = btn.closest ? btn.closest(".nav-list") : null;
    if (!nav || nav.scrollWidth <= nav.clientWidth + 2) return;
    try { btn.scrollIntoView({ behavior: "smooth", inline: "center", block: "nearest" }); }
    catch (e) { try { btn.scrollIntoView(); } catch (e2) { /* بی‌خیال */ } }
  }
  document.addEventListener("click", function (e) {
    var b = e.target && e.target.closest ? e.target.closest(".navbtn") : null;
    /* بعد از کلیک، چون کلاسِ active را کدِ دیگری می‌گذارد */
    if (b) setTimeout(function () { show(b); }, 0);
  });
  function atStart() { show(document.querySelector(".navbtn.active")); }
  /* دکمه‌های بخش‌های مشترک بعد از آمدنِ پاسخِ سرور ساخته می‌شوند، پس
     یک بار دیرتر هم نگاه می‌کنیم. */
  if (document.readyState === "loading")
    document.addEventListener("DOMContentLoaded", function () { setTimeout(atStart, 400); });
  else setTimeout(atStart, 400);
  setTimeout(atStart, 1500);
})();
```


<a id="publicswjs"></a>
## `public/sw.js`

```js
/* ==================== سرویس‌ورکرِ کارتابل ====================
   این فایل همان چیزی است که کارتابل را روی گوشی به یک «برنامه» تبدیل
   می‌کند: صفحه و قلم‌ها و نشانه‌ها یک بار گرفته می‌شوند و دفعهٔ بعد،
   حتی بی‌اینترنت، در باز می‌شود.

   سه قاعده، و هر سه عمدی‌اند:

   یک) هیچ درخواستی به /api/ ذخیره نمی‌شود. دادهٔ کارتابل از همان راه
   می‌آید و یک پاسخِ کهنه یعنی ردیف‌هایی که دیروز پاک شده‌اند دوباره
   سبز شوند. خودِ صفحه نسخهٔ محلی‌اش را دارد و وقتی اینترنت نیست با
   همان کار می‌کند — این کارِ سرویس‌ورکر نیست.

   دو) خودِ صفحه «اول شبکه» است: هر بار از سرور خواسته می‌شود و فقط
   وقتی نرسید، نسخهٔ ذخیره‌شده باز می‌شود. اگر برعکس بود، یک استقرارِ
   تازه تا پاک کردنِ دستیِ حافظه به کسی نمی‌رسید.

   سه) قلم و نشانه و اسکریپت‌های کناری «اول حافظه»اند ولی همان لحظه
   پشتِ سر تازه هم می‌شوند: پاسخ فوری می‌آید (پس بی‌اینترنت هم هست) و
   نسخهٔ تازه برای دفعهٔ بعد می‌نشیند. قلم و نشانه نامشان شماره دارد
   (Vazirmatn-Regular.2.woff2) و اصلاً کهنه نمی‌شوند؛ این تازه‌شدن
   برای chat.js و امثالِ اوست که نامِ ثابت دارند.

   خودِ سرویس‌ورکرِ تازه منتظرِ بسته شدنِ همهٔ پنجره‌ها نمی‌ماند
   (skipWaiting): بعد از هر استقرار، دفعهٔ بعد که برنامه باز شود همان
   نسخهٔ تازه کار می‌کند. */

var V = "sltech-app-2";
var SHELL = [
  "/f/Vazirmatn-Regular.2.woff2",
  "/f/Vazirmatn-Medium.2.woff2",
  "/f/Vazirmatn-SemiBold.2.woff2",
  "/f/Vazirmatn-Bold.2.woff2",
  /* نشانهٔ دیدنیِ صفحه‌ها: ۱۴۴ پیکسل، ۲۱ کیلوبایت. پیش از این همان
     ۵۱۲ِ ۱۶۰ کیلوبایتی کشیده می‌شد، در حالی که ۳۸ تا ۶۸ پیکسل دیده
     می‌شود. نسخهٔ ۵۱۲ دیگر این‌جا نیست: هیچ صفحه‌ای نمی‌کشدش و فقط
     موقعِ نصب و برای نشانِ اعلان لازم است. */
  "/icon-sl-144.1.png",
  "/app-icon-192.2.png"
];

/* app-icon-mask.2.png عمداً این‌جا نیست: آن را هیچ صفحه‌ای نمی‌کشد.
   فقط اندروید موقعِ نصب یک بار می‌خواندش تا نشانهٔ روی صفحه را بسازد.
   ذخیره‌اش یعنی ۹۵ کیلوبایتِ اضافه روی اولین باز شدنِ برنامه، بی‌آنکه
   حتی یک بار نمایش داده شود. */

self.addEventListener("install", function (e) {
  e.waitUntil(
    caches.open(V).then(function (c) {
      /* تک‌تک، نه addAll: با addAll اگر یکی از فایل‌ها نبود، کلِ نصب
         می‌افتاد و برنامه اصلاً سرویس‌ورکر پیدا نمی‌کرد. */
      return Promise.all(SHELL.map(function (u) {
        return c.add(new Request(u, { cache: "reload" })).catch(function () { });
      }));
    }).then(function () { return self.skipWaiting(); })
  );
});

self.addEventListener("activate", function (e) {
  e.waitUntil(
    caches.keys().then(function (ks) {
      return Promise.all(ks.map(function (k) {
        return k === V ? null : caches.delete(k);
      }));
    }).then(function () { return self.clients.claim(); })
  );
});

/* پیامِ صفحه: «همین حالا جایت را بده» — وقتی کاربر روی «به‌روزرسانی»
   می‌زند. بی این، نسخهٔ تازه تا بستنِ همهٔ پنجره‌ها منتظر می‌ماند.

   پیامِ دوم آدرسِ api همان کارتابل است. سرویس‌ورکر خودش نمی‌تواند
   حدسش بزند: دامنهٔ صفحه «/siamak/» است و api ممکن است «/api/kartabl»
   باشد — اسمِ یکی از دیگری درنمی‌آید. پس صفحه هر بار که باز می‌شود
   آدرس را می‌گوید و این‌جا در حافظه می‌نشیند، نه در یک متغیر: خودِ
   سرویس‌ورکر بینِ دو اعلان خوابانده می‌شود و متغیرهایش می‌پرند. */
var API_SLOT = "/__kartabl-api";

function saveApi(base) {
  return caches.open(V).then(function (c) {
    return c.put(new Request(API_SLOT), new Response(String(base || "")));
  }).catch(function () { });
}

function loadApi() {
  return caches.match(new Request(API_SLOT))
    .then(function (r) { return r ? r.text() : ""; })
    .catch(function () { return ""; });
}

self.addEventListener("message", function (e) {
  var d = e.data;
  if (d === "skip-waiting") { self.skipWaiting(); return; }
  if (d && d.t === "api" && d.base) e.waitUntil(saveApi(d.base));
});

/* ---------- اعلان، وقتی برنامه بسته است ----------
   بسته‌ای که از سرور می‌رسد خالی است: فقط «بیدار شو». متنِ یادآورها
   را خودِ این‌جا از سرور می‌گیرد. دلیلش این است که محتوای Web Push
   باید با کلیدِ مرورگر رمز شود و رمزنگاریِ دست‌ساز روی سرور بدترین
   جایی است که می‌شود نوشت؛ این راه همان نتیجه را بی آن می‌دهد.

   یک قاعدهٔ کروم: بعد از هر بسته باید *چیزی* نشان داده شود، وگرنه
   خودش «این سایت در پس‌زمینه کار کرد» را نشان می‌دهد. پس اگر صف
   خالی بود یا شبکه نرسید، یک اعلانِ کلی می‌آید. */
function genericNote() {
  return self.registration.showNotification("یادآور کارتابل", {
    body: "یک یادآور سررسیده — برای دیدنش کارتابل را باز کنید.",
    tag: "kartabl-generic", icon: "/app-icon-192.2.png", badge: "/icon-sl.4.png",
    dir: "rtl", lang: "fa"
  });
}

self.addEventListener("push", function (e) {
  e.waitUntil(
    loadApi().then(function (base) {
      if (!base) return genericNote();
      return fetch(base + "/reminders/due", {
        credentials: "include", headers: { "Accept": "application/json" }
      }).then(function (r) { return r.ok ? r.json() : null; })
        .then(function (d) {
          var due = (d && d.due) || [];
          if (!due.length) return genericNote();
          /* بیش از پنج تا، پنج اعلان نیست: صفِ پنج‌تایی روی گوشی یعنی
             کاربر همه را یک‌جا پاک می‌کند و هیچ‌کدام را نمی‌خواند. */
          if (due.length > 5) {
            return self.registration.showNotification("یادآور کارتابل", {
              body: due.length + " یادآور سررسیده است.",
              tag: "kartabl-many", icon: "/app-icon-192.2.png",
              badge: "/icon-sl.4.png", dir: "rtl", lang: "fa"
            });
          }
          return Promise.all(due.map(function (it) {
            return self.registration.showNotification(
              it.title || "یادآور کارتابل", {
                body: it.body || "", tag: it.tag || it.id,
                icon: "/app-icon-192.2.png", badge: "/icon-sl.4.png",
                dir: "rtl", lang: "fa", renotify: true
              });
          }));
        })
        .catch(function () { return genericNote(); });
    })
  );
});

/* مرورگر که اشتراک را عوض کرد، صفحه باید دوباره ثبتش کند. خودِ
   این‌جا کلید عمومی را ندارد، پس فقط به صفحه خبر می‌دهد. */
self.addEventListener("pushsubscriptionchange", function (e) {
  e.waitUntil(
    self.clients.matchAll({ type: "window", includeUncontrolled: true })
      .then(function (list) {
        list.forEach(function (c) { c.postMessage({ t: "resubscribe" }); });
      })
  );
});

/* زدنِ روی اعلان: اگر کارتابل باز است همان پنجره جلو می‌آید، وگرنه
   باز می‌شود. بی این، اعلانِ اندروید با زدن فقط بسته می‌شد — همان
   ایرادی که روی خودِ زنگوله هم گرفته شد. */
self.addEventListener("notificationclick", function (e) {
  e.notification.close();
  var home = self.registration.scope;
  e.waitUntil(
    self.clients.matchAll({ type: "window", includeUncontrolled: true }).then(function (list) {
      for (var i = 0; i < list.length; i++) {
        if (list[i].url.indexOf(home) === 0 && "focus" in list[i]) return list[i].focus();
      }
      if (self.clients.openWindow) return self.clients.openWindow(home);
    })
  );
});

function isShell(url) {
  if (url.pathname === API_SLOT) return false;
  return url.pathname.indexOf("/f/") === 0 ||
    /\.(?:png|svg|ico|woff2?|css|js)$/i.test(url.pathname);
}

function offlinePage() {
  return new Response("<!doctype html><meta charset=utf-8>" +
    "<title>آفلاین</title><body style=\"font-family:system-ui;text-align:center;" +
    "padding:40px;color:#0B2545\"><h3>به اینترنت وصل نیستید</h3>" +
    "<p>کارتابل را یک بار با اینترنت باز کنید تا بعد از آن آفلاین هم باز شود.</p>",
    { headers: { "Content-Type": "text/html; charset=utf-8" } });
}

self.addEventListener("fetch", function (e) {
  var req = e.request;
  if (req.method !== "GET") return;

  var url;
  try { url = new URL(req.url); } catch (err) { return; }
  if (url.origin !== self.location.origin) return;
  if (url.pathname.indexOf("/api/") === 0) return;

  /* ---------- خودِ صفحه ---------- */
  if (req.mode === "navigate") {
    e.respondWith(
      fetch(req).then(function (r) {
        if (r && r.ok) {
          var copy = r.clone();
          caches.open(V).then(function (c) { c.put(req, copy); }).catch(function () { });
        }
        return r;
      }).catch(function () {
        /* زنجیره عمداً تودرتوست: «hit || caches.match(...)» یک وعده بود
           که همیشه درست حساب می‌شد، پس صفحهٔ «آفلاین» هیچ‌وقت نمی‌آمد و
           اگر چیزی در حافظه نبود، respondWith چیزی جز Response می‌گرفت
           و خطای شبکه می‌داد. */
        return caches.match(req).then(function (hit) {
          if (hit) return hit;
          return caches.match(url.pathname).then(function (h2) {
            return h2 || offlinePage();
          });
        });
      })
    );
    return;
  }

  /* ---------- قلم، نشانه، لوگو، و اسکریپت‌های کناری ----------
     «اول حافظه، ولی در همان حال تازه هم می‌شود»: پاسخ فوری از حافظه
     می‌آید (پس بی‌اینترنت هم هست) و همان لحظه نسخهٔ تازه گرفته و
     جایگزین می‌شود. برای قلم و نشانه که نامشان شماره دارد فرقی
     نمی‌کند، ولی chat.js و امثالش نام ثابت دارند و بی این، یک استقرارِ
     تازه هیچ‌وقت به آن‌ها نمی‌رسید. */
  if (isShell(url)) {
    e.respondWith(
      caches.open(V).then(function (c) {
        return c.match(req).then(function (hit) {
          var net = fetch(req).then(function (r) {
            if (r && r.ok) c.put(req, r.clone());
            return r;
          }).catch(function () { return hit; });
          return hit || net;
        });
      })
    );
  }
});
```


<a id="publicviewsharejs"></a>
## `public/viewshare.js`

```js
/* بخش‌هایی که کارتابل‌های دیگر با گروهِ ما به اشتراک گذاشته‌اند
   =================================================================
   این‌جا جدولی نیست که ادمین از صفر ساخته باشد (آن کارِ /shared.js
   است). این‌ها بخشِ خودِ کارتابلِ یک نفرِ دیگرند — «سرورها و بکاپ»ِ
   سیامک، «حساب‌های بانکی»ِ سینا — که ادمین با گروهی که ما عضوش
   هستیم به اشتراک گذاشته.

   دادهٔ جداگانه‌ای ندارند: هر خواندن و نوشتن روی همان کلیدِ کارتابلِ
   مالک می‌نشیند. پس آن‌چه ما این‌جا می‌نویسیم، مالک در صفحهٔ خودش
   می‌بیند — نه یک رونوشت که از فردا با آن درمی‌رود.

   چون ردیف‌ها شناسهٔ ثابتی ندارند و با شمارهٔ جایشان شناخته می‌شوند،
   هر نوشتن `rev` همان خواندنِ آخر را با خودش می‌برد. اگر مالک وسطش
   ردیفی کم یا زیاد کرده باشد، سرور رد می‌کند و ما از نو می‌خوانیم —
   نه اینکه ردیفِ اشتباهی عوض شود.

   اسکریپتِ معمولی است نه ماژول، تا به apiCall و KARTABL_API که در
   خودِ صفحه‌اند برسد — همان قاعدهٔ /shared.js. */
(function () {
  "use strict";

  var SHARES = [];     /* تعریفِ بخش‌ها، از سرور */
  var ST = {};         /* id → { rows, rev, open, timer, busy } */
  var POLL_MS = 10000;

  /* آیکنِ بخشِ مشترک از همان سپرِ برداریِ کارتابل می‌آید. در رجیستری
     دیگر شکلک نیست، شناسهٔ نماد است — پس باید کشیده شود، نه چاپ.
     دادهٔ قدیمی (شکلک) هم نباید خام بیرون بزند، پس اگر شناسه نبود
     چیزی نشان داده نمی‌شود. */
  var shIcon = function (id) {
    var s = String(id == null ? "" : id);
    if (s.indexOf("i-") !== 0) return "";
    return '<svg class="st-ic ic-' + s.slice(2) + '" aria-hidden="true">' +
           '<use href="#' + s + '"></use></svg>';
  };

  var esc = function (t) {
    return String(t == null ? "" : t)
      .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;").replace(/'/g, "&#39;");
  };
  var fa = function (n) { return String(n).replace(/[0-9]/g, function (d) { return "۰۱۲۳۴۵۶۷۸۹"[d]; }); };
  var money = function (n) {
    if (n === "" || n == null) return "";
    var x = Number(n);
    return isFinite(x) ? fa(x.toLocaleString("en-US")) : esc(n);
  };
  /* رقمِ فارسی که کاربر تایپ می‌کند، پیش از رفتن به سرور لاتین می‌شود.
     سرور هم همین کار را می‌کند، ولی این‌جا هم لازم است تا آن‌چه بعدِ
     ذخیره نشان داده می‌شود همان باشد که ذخیره شد. */
  var enNum = function (v) {
    return String(v == null ? "" : v)
      .replace(/[۰-۹]/g, function (c) { return String(c.charCodeAt(0) - 0x06F0); })
      .replace(/[٠-٩]/g, function (c) { return String(c.charCodeAt(0) - 0x0660); });
  };

  var CSS = [
    /* نامِ صاحبِ بخش روی دکمهٔ نوار: کم‌رنگ و در خطِ دوم، تا نامِ خودِ
       بخش همان‌قدر خوانا بماند که بقیهٔ دکمه‌ها. */
    ".navbtn .vs-who{display:block;font-size:10px;font-weight:400;opacity:.55;",
    "  margin-top:1px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}",
    /* متنِ دکمه ستونی می‌شود تا نامِ بخش و نامِ صاحبش زیرِ هم بنشینند،
       نه کنارِ هم: با نامِ بلند، «سیامک» وسطِ عنوان می‌افتاد. */
    ".navbtn[data-view^=\"vshare-\"]{align-items:flex-start}",
    ".navbtn[data-view^=\"vshare-\"] .ic{margin-top:1px}",
    ".navbtn .vs-t{display:flex;flex-direction:column;min-width:0;flex:1 1 auto}",

    /* سرفصلِ گروه و ریلِ زیرش.

       این‌ها را تا دیروز /shared.js می‌ساخت، و آن فایل فقط وقتی بار
       می‌شود که بخشِ مشترکِ ادمین‌ساخته‌ای هم باشد. کسی که فقط بخشِ
       اشتراکیِ یک کارتابلِ دیگر را داشت، سرفصل را بی‌شیوه‌نامه
       می‌دید: یک متنِ درشتِ ۱۶ پیکسلی وسطِ نوار، بزرگ‌تر از خودِ
       دکمه‌ها. همان چیزی که گزارش شد «توی منو قشنگ نیست».

       تعریفشان با /shared.js یکی است، پس هر کدام که زودتر بنشیند
       فرقی نمی‌کند. */
    ".sh-org{font-size:10.5px;font-weight:700;letter-spacing:.02em;color:var(--ink-faint,#8c97a3);",
    "  padding:6px 12px 5px;margin:14px 0 2px;",
    "  display:flex;align-items:center;gap:7px;",
    "  white-space:nowrap;overflow:hidden;text-overflow:ellipsis}",
    ".sh-org::before{content:\"\";width:4px;height:4px;border-radius:50%;flex:none;",
    "  background:var(--brass,#1A4FA3);opacity:.7}",
    ".navbtn.sh-ingroup{width:calc(100% - 9px);margin-inline-start:9px;padding-inline-start:13px;",
    "  border-inline-start:1px solid var(--card-border,rgba(11,37,69,.10));",
    "  border-radius:0 11px 11px 0}",
    ".navbtn.sh-ingroup.active{border-inline-start-color:var(--brass,#B08D57)}",
    ".vs-note{font-size:11.5px;color:var(--ink-faint,#8c97a3)}",

    /* نوارِ بالای جدول: جستجو، انتخابِ ستون‌ها، و شمارِ ردیف‌ها.

       بخشی که به اشتراک می‌رسد ابزارهای خودِ کارتابل را ندارد —
       نه مرتب‌سازی، نه پالایه. و بعضی از این جدول‌ها ده ستون دارند.
       این سه چیز کمینه‌ای است که «دیدنِ» یک جدولِ بیگانه را ممکن
       می‌کند. */
    ".vs-tools{display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin:0 0 10px}",
    ".vs-find{flex:1 1 200px;min-width:0;max-width:320px;font-family:inherit;font-size:12.5px;",
    "  padding:7px 11px;border:1.5px solid var(--card-border,rgba(11,37,69,.12));",
    "  border-radius:10px;background:var(--paper,#f6f7f9);color:var(--ink,#0b2545)}",
    ".vs-find:focus-visible{outline:2px solid var(--brass,#B08D57);outline-offset:1px}",
    ".vs-colbtn.on{background:var(--brass-bg,rgba(176,141,87,.14))}",
    ".vs-count{font-size:11.5px;color:var(--ink-faint,#8c97a3);margin-inline-start:auto}",
    ".vs-cols{display:flex;flex-wrap:wrap;gap:6px;margin:0 0 10px}",
    ".vs-cols[hidden]{display:none}",
    ".vs-col{font-family:inherit;font-size:11.5px;padding:4px 11px;border-radius:999px;",
    "  border:1px solid var(--card-border,rgba(11,37,69,.12));cursor:pointer;",
    "  background:var(--white,#fff);color:var(--ink-faint,#8c97a3)}",
    ".vs-col.on{background:var(--brass,#B08D57);border-color:transparent;color:#fff;font-weight:700}",
    ".vs-note.bad{color:var(--red,#B3261E)}",
    "td.vs-c[contenteditable=\"true\"]{cursor:text}",
    "tr.vs-ok>td{animation:vsOk .9s ease}",
    "@keyframes vsOk{0%{background:rgba(47,107,79,.18)}100%{background:transparent}}",
    "tr.vs-bad>td{animation:vsBad 1.4s ease}",
    "@keyframes vsBad{0%{background:rgba(179,38,30,.2)}100%{background:transparent}}"
  ].join("\n");

  function addCss() {
    if (document.getElementById("vshareCss")) return;
    var st = document.createElement("style");
    st.id = "vshareCss"; st.textContent = CSS;
    document.head.appendChild(st);
  }


  /* کجای نوار بنشیند. تا حالا «پیش از راهنما» بود، که یعنی زیرِ همهٔ
     دکمه‌های ابزاری (دیتای شخصی، تبدیل، گزارش‌ساز، دستیار) — ته فهرست،
     جایی که چشم آخر از همه می‌رسد. حالا بالاتر می‌نشیند: بلافاصله بعد
     از بخش‌های دادهٔ خودِ کاربر و پیش از ابزارها.
     فهرست مرتب است و اولینی که پیدا شود جوابِ درست است؛ اگر ادمین
     بعضی‌شان را بسته باشد، همان بعدی. */
  var TOOL_VIEWS = ["personal", "datetools", "report", "veeam", "assistant", "guide", "settings"];
  /* دکمه‌ای که زیرِ سرفصلِ یک گروه نشسته — چه بخشِ مشترک باشد چه
     بخشِ اشتراکیِ کارتابلِ دیگری. هر دو زیرِ یک سرفصل جمع می‌شوند. */
  function inGroup(el) {
    if (!el || !el.classList || !el.classList.contains("navbtn")) return false;
    var v = String(el.getAttribute("data-view") || "");
    return v.indexOf("vshare-") === 0 || v.indexOf("shared-") === 0;
  }

  /* دکمه‌های نوار حالا داخلِ گروه‌اند («.nav-grp > .nav-gbody»)، پس
     خودِ دکمه فرزندِ مستقیمِ نوار نیست و insertBefore رویش خطا می‌دهد
     — یک بار همین شد و بخش‌های اشتراکی اصلاً در نوار نیامدند.
     این‌جا گروهِ همان دکمه برگردانده می‌شود، که فرزندِ مستقیم است.
     بخش‌های تزریقی سرفصلِ خودشان را دارند و پیش از گروهِ «ابزار»
     می‌نشینند. */
  function navAnchor(nav) {
    for (var i = 0; i < TOOL_VIEWS.length; i++) {
      var b = nav.querySelector('.navbtn[data-view="' + TOOL_VIEWS[i] + '"]');
      if (b) return (b.closest && b.closest('.nav-grp')) || b;
    }
    return null;
  }

  /* ستون‌هایی که کاربر کنار گذاشته، برای خودش می‌مانَد: یک جدولِ
     ده‌ستونی روی لپ‌تاپ خوانده نمی‌شود، و هر کسی چند ستونِ اولش را
     می‌خواهد. مالِ همین مرورگر است و به کارتابلِ صاحبِ بخش کاری
     ندارد. */
  var HKEY = function (id) { return "vs-cols-" + id; };
  function loadHide(id) {
    try {
      var raw = localStorage.getItem(HKEY(id));
      var o = raw ? JSON.parse(raw) : null;
      return (o && typeof o === "object") ? o : {};
    } catch (e) { return {}; }
  }
  function saveHide(id) {
    try { localStorage.setItem(HKEY(id), JSON.stringify(st(id).hide || {})); } catch (e) { }
  }

  function st(id) {
    if (!ST[id]) ST[id] = { rows: [], rev: -1, open: false, timer: 0, edit: false,
                            q: "", hide: loadHide(id) };
    return ST[id];
  }
  var byId = function (id) { return SHARES.find(function (s) { return s.id === id; }); };

  /* ---------- ساختِ نما و دکمهٔ نوار ----------
     سرفصلِ گروه همان سرفصلی است که /shared.js می‌سازد (data-shorg)؛
     اگر هم بخشِ مشترک و هم بخشِ اشتراکی به یک گروه وصل باشند، زیرِ
     یک نام جمع می‌شوند نه دو تا سرفصلِ هم‌نام. */
  function mount(sh) {
    var vid = "view-vshare-" + sh.id;
    if (document.getElementById(vid)) return;

    var nav = document.querySelector(".nav-list");
    var host = document.querySelector(".content");
    if (!nav || !host) return;

    var btn = document.createElement("button");
    btn.className = "navbtn";
    btn.setAttribute("data-view", "vshare-" + sh.id);
    /* نامِ بخش و نامِ صاحبش زیرِ هم، نه کنارِ هم: دکمهٔ نوار یک ردیفِ
       flex است، پس تا وقتی هر دو مستقیماً زیرِ خودش بودند، «سیامک»
       کنارِ عنوان می‌نشست و با نامِ بلند نصفه می‌شد. */
    btn.innerHTML = '<span class="ic">' + shIcon(sh.icon) + "</span>" +
                    '<span class="vs-t">' + esc(sh.label) +
                    '<span class="vs-who">' + esc(sh.ownerName) + "</span></span>";
    btn.title = sh.label + " — کارتابلِ " + sh.ownerName;

    var before = navAnchor(nav);

    var key = "org-" + sh.org;
    var head = nav.querySelector('[data-shorg="' + key + '"]');
    if (!head) {
      head = document.createElement("div");
      head.className = "sh-org";
      head.setAttribute("data-shorg", key);
      head.textContent = sh.orgPath || "گروه";
      head.title = sh.orgPath || "";
      nav.insertBefore(head, before || null);
    }
    /* تهِ همان گروه، بعد از هر چه الان زیرش هست — ولی فقط تا جایی که
       دکمه‌ها مالِ همین گروه‌اند. بی این شرط، حلقه از کلِ نوار رد
       می‌شد و بخش‌ها ته فهرست، زیرِ «تنظیمات» می‌نشستند. */
    btn.classList.add("sh-ingroup");
    var cur = head;
    while (cur.nextElementSibling && inGroup(cur.nextElementSibling))
      cur = cur.nextElementSibling;
    nav.insertBefore(btn, cur.nextSibling);

    var sec = document.createElement("section");
    sec.className = "view"; sec.id = vid;
    /* همان شکلِ بقیهٔ بخش‌های کارتابل: سرخطِ پانل با یک h3 و یک
       نشانهٔ کوچک، کلیدِ «حذف/تغییر» در آخرین ستونِ سرِ جدول (نه
       شناور بالای آن)، و دکمهٔ ردیف تازه پایین. بخشی که شکلِ خودش را
       داشته باشد، در فهرستِ بخش‌ها وصله به نظر می‌رسد. */
    var sub = 'بخشِ کارتابلِ <b>' + esc(sh.ownerName) + '</b>' +
      (sh.orgPath ? ' — از راهِ گروهِ «' + esc(sh.orgPath) + '»' : '') +
      (sh.w
        ? '. آن‌چه این‌جا بنویسید، در کارتابلِ خودِ او هم همان است؛ رونوشت نیست.'
        : '. فقط می‌توانید ببینید.');

    sec.innerHTML =
      '<div class="section-title">' + shIcon(sh.icon) + " " + esc(sh.label) + "</div>" +
      '<div class="section-sub">' + sub + "</div>" +
      '<div class="panel">' +
        '<div class="vm-head">' +
          "<h3>" + shIcon(sh.icon) + " " + esc(sh.label) + "</h3>" +
          '<span class="save-hint vs-note" data-vsnote="' + esc(sh.id) + '"></span>' +
        "</div>" +
        '<div class="vs-tools">' +
          '<input type="text" class="vs-find" data-vsfind="' + esc(sh.id) + '" ' +
            'placeholder="جستجو در این بخش…" autocomplete="off" ' +
            'data-lpignore="true" data-1p-ignore data-form-type="other">' +
          '<button type="button" class="btn btn-ghost btn-sm vs-colbtn" data-vscols="' +
            esc(sh.id) + '">ستون‌ها</button>' +
          '<span class="vs-count" data-vscount="' + esc(sh.id) + '"></span>' +
        '</div>' +
        '<div class="vs-cols" data-vscolbox="' + esc(sh.id) + '" hidden></div>' +
        '<div class="tbl-wrap"><table>' +
        '<thead data-vshead="' + esc(sh.id) + '"></thead>' +
        '<tbody data-vsbody="' + esc(sh.id) + '"></tbody></table></div>' +
        (sh.w ? '<div class="visit-add-bar" style="margin-top:10px;">' +
                '<button class="btn btn-brass btn-sm" data-vsadd="' + esc(sh.id) +
                '">＋ ردیف تازه</button></div>' : "") +
      "</div>";
    host.appendChild(sec);

    btn.addEventListener("click", function () {
      document.querySelectorAll(".navbtn").forEach(function (b) { b.classList.remove("active"); });
      btn.classList.add("active");
      document.querySelectorAll(".view").forEach(function (v) { v.classList.remove("active"); });
      sec.classList.add("active");
      SHARES.forEach(function (x) { if (x.id !== sh.id) stopPoll(x.id); });
      st(sh.id).open = true;
      pull(sh.id);
      startPoll(sh.id);
    });

    var add = sec.querySelector("[data-vsadd]");
    if (add) add.addEventListener("click", function () { addRow(sh.id); });

    var find = sec.querySelector("[data-vsfind]");
    if (find) find.addEventListener("input", function () {
      st(sh.id).q = find.value.trim();
      paint(sh.id);
    });
    var colBtn = sec.querySelector("[data-vscols]");
    var colBox = sec.querySelector("[data-vscolbox]");
    if (colBtn && colBox) colBtn.addEventListener("click", function () {
      colBox.hidden = !colBox.hidden;
      colBtn.classList.toggle("on", !colBox.hidden);
    });
    if (colBox) colBox.addEventListener("click", function (e) {
      var b = e.target.closest("[data-vscol]");
      if (!b) return;
      var k = b.getAttribute("data-vscol"), s2 = st(sh.id);
      if (s2.hide[k]) delete s2.hide[k]; else s2.hide[k] = 1;
      /* دستِ‌کم یک ستون باید بماند، وگرنه جدول می‌شود یک ستونِ شماره. */
      if (sh.cols.every(function (c) { return s2.hide[c.k]; })) delete s2.hide[k];
      saveHide(sh.id);
      paint(sh.id);
    });
  }

  function note(id, t, bad) {
    var el = document.querySelector('[data-vsnote="' + id + '"]');
    if (!el) return;
    el.textContent = t || "";
    el.classList.toggle("bad", !!bad);
    if (t) setTimeout(function () {
      if (el.textContent === t) { el.textContent = ""; el.classList.remove("bad"); }
    }, 6000);
  }

  /* ---------- خواندن ---------- */
  async function pull(id, quiet) {
    var sh = byId(id); if (!sh) return;
    var s = st(id);
    if (s.busy) return;
    s.busy = true;
    try {
      var r = await apiCall("/vshare/" + id);
      if (!r.ok) { if (!quiet) note(id, "خوانده نشد. کمی بعد دوباره.", true); return; }
      s.rows = Array.isArray(r.data.rows) ? r.data.rows : [];
      s.rev = Number(r.data.rev) || 0;
      /* اجازهٔ نوشتن را هر بار سرور می‌گوید: اگر ادمین همین حالا
         پسش گرفته باشد، دکمه‌ها همان لحظه می‌روند. */
      if (typeof r.data.w === "boolean" && r.data.w !== sh.w) {
        sh.w = r.data.w;
        if (!sh.w) s.edit = false;
      }
      paint(id);
    } catch (e) { if (!quiet) note(id, "خوانده نشد.", true); }
    finally { s.busy = false; }
  }

  function startPoll(id) {
    stopPoll(id);
    st(id).timer = setInterval(function () {
      /* وقتی کاربر دستش روی خانه‌ای است، جدول از زیرِ دستش کشیده
         نمی‌شود: نوشتهٔ نیمه‌تمامش می‌پرید. */
      var a = document.activeElement;
      if (a && a.closest && a.closest('[data-vsbody="' + id + '"]')) return;
      pull(id, true);
    }, POLL_MS);
  }
  function stopPoll(id) {
    var s = st(id);
    if (s.timer) { clearInterval(s.timer); s.timer = 0; }
    s.open = false;
  }

  /* ---------- کشیدنِ جدول ---------- */
  function cellHtml(sh, c, v, open) {
    if (c.kind === "pick") {
      var opts = ['<option value=""' + (v === "" || v == null ? " selected" : "") + ">—</option>"]
        .concat((c.opts || []).map(function (o) {
          return '<option value="' + esc(o) + '"' + (String(v) === o ? " selected" : "") + ">" + esc(o) + "</option>";
        })).join("");
      /* نامِ ستون روی خودِ کادر: صفحه‌خوان سرستونِ جدول را نمی‌خواند */
      return '<td><select class="vs-s" aria-label="' + esc(c.t || c.k) + '" data-k="' +
             esc(c.k) + '"' + (open ? "" : " disabled") + ">" + opts + "</select></td>";
    }
    var shown = c.kind === "money" ? money(v) : (c.kind === "num" ? (v === "" || v == null ? "" : fa(v)) : esc(v == null ? "" : v));
    var able = open && c.edit !== "never";
    return '<td class="editable-cell vs-c" data-k="' + esc(c.k) + '" contenteditable="' +
           (able ? "true" : "false") + '" style="opacity:' + (able ? "1" : "0.85") + ';">' +
           shown + "</td>";
  }

  /* ردیف با جستجو جور است؟ همهٔ ستون‌های دیده‌شدنی را می‌گردیم، چون
     کاربر دنبالِ چیزی است که می‌بیند. */
  function hit(sh, s, r) {
    if (!s.q) return true;
    var q = s.q.toLowerCase();
    for (var i = 0; i < sh.cols.length; i++) {
      var c = sh.cols[i];
      if (s.hide[c.k]) continue;
      var v = r[c.k];
      if (v != null && String(v).toLowerCase().indexOf(q) >= 0) return true;
    }
    return false;
  }

  function paint(id) {
    var sh = byId(id); if (!sh) return;
    var body = document.querySelector('[data-vsbody="' + id + '"]');
    if (!body) return;
    var s = st(id);
    var open = !!(sh.w && s.edit);
    var cols = sh.cols.filter(function (c) { return !s.hide[c.k]; });

    /* سرِ جدول هم این‌جا ساخته می‌شود، چون ستون‌ها عوض می‌شوند. */
    var head = document.querySelector('[data-vshead="' + id + '"]');
    if (head) head.innerHTML = "<tr>" +
      '<th style="width:26px;">#</th>' +
      cols.map(function (c) { return "<th>" + esc(c.t) + "</th>"; }).join("") +
      (sh.w
        ? '<th style="width:70px;">' +
            '<label class="edit-toggle-wrap" title="فعال/غیرفعال کردن امکان حذف و تغییر">' +
              '<span class="edit-switch"><input type="checkbox" data-vsedit="' + esc(sh.id) +
              '"' + (s.edit ? " checked" : "") + '><span class="track"></span></span> حذف/تغییر</label>' +
          "</th>"
        : "") + "</tr>";
    var tog = head && head.querySelector("[data-vsedit]");
    if (tog) tog.addEventListener("change", function () {
      st(sh.id).edit = !!tog.checked;
      paint(sh.id);
    });

    /* کدام ستون‌ها دیده شوند: یک ردیف قرص، با همان نامِ سرستون. */
    var box = document.querySelector('[data-vscolbox="' + id + '"]');
    if (box) box.innerHTML = sh.cols.map(function (c) {
      return '<button type="button" class="vs-col' + (s.hide[c.k] ? "" : " on") +
        '" data-vscol="' + esc(c.k) + '">' + esc(c.t) + "</button>";
    }).join("");

    var span = cols.length + (sh.w ? 2 : 1);
    var seen = 0;
    body.innerHTML = s.rows.map(function (r, i) {
      if (!hit(sh, s, r)) return "";
      seen++;
      return '<tr data-ix="' + i + '"><td>' + fa(i + 1) + "</td>" +
        cols.map(function (c) { return cellHtml(sh, c, r[c.k], open); }).join("") +
        (sh.w ? '<td><button class="btn-del" data-vsdel="' + i + '"' +
                (open ? "" : " disabled") + ' title="حذف">✕</button></td>' : "") +
        "</tr>";
    }).join("") ||
      '<tr><td colspan="' + span + '" style="color:var(--ink-faint);">' +
      (s.q ? "چیزی با «" + esc(s.q) + "» پیدا نشد." : "هنوز ردیفی ندارد.") + "</td></tr>";

    var cnt = document.querySelector('[data-vscount="' + id + '"]');
    if (cnt) cnt.textContent = s.rows.length
      ? (s.q ? fa(seen) + " از " + fa(s.rows.length) + " ردیف" : fa(s.rows.length) + " ردیف")
      : "";

    body.querySelectorAll("td.vs-c[contenteditable=\"true\"]").forEach(function (td) {
      td.addEventListener("blur", function () { commit(id, td); });
      /* Enter یعنی «تمام شد»، نه یک خطِ تازه داخلِ خانه */
      td.addEventListener("keydown", function (e) {
        if (e.key === "Enter") { e.preventDefault(); td.blur(); }
        if (e.key === "Escape") { td.dataset.vsCancel = "1"; td.blur(); }
      });
    });
    body.querySelectorAll("select.vs-s:not([disabled])").forEach(function (sl) {
      sl.addEventListener("change", function () { commit(id, sl); });
    });
    body.querySelectorAll("[data-vsdel]:not([disabled])").forEach(function (b) {
      b.addEventListener("click", function () {
        if (!confirm("این ردیف از کارتابلِ " + sh.ownerName + " حذف شود؟")) return;
        kill(id, Number(b.getAttribute("data-vsdel")));
      });
    });
    if (window.tableSizeSweep) try { window.tableSizeSweep(); } catch (e) { /* بی‌خیال */ }
    if (window.cellPopScan) try { window.cellPopScan(); } catch (e) { /* بی‌خیال */ }
  }

  function flash(id, ix, ok) {
    var tr = document.querySelector('[data-vsbody="' + id + '"] tr[data-ix="' + ix + '"]');
    if (!tr) return;
    tr.classList.remove("vs-ok", "vs-bad");
    void tr.offsetWidth;
    tr.classList.add(ok ? "vs-ok" : "vs-bad");
  }

  /* ---------- نوشتن ----------
     هر نوشتن `baseRev` را با خودش می‌برد. اگر سرور بگوید جا عوض شده،
     از نو می‌خوانیم و به کاربر می‌گوییم — نه اینکه بی‌صدا روی ردیفِ
     بعدی بنویسیم. */
  async function send(id, path, payload) {
    var s = st(id);
    var r = await apiCall("/vshare/" + id + path, {
      method: "POST",
      body: JSON.stringify(Object.assign({ baseRev: s.rev }, payload))
    });
    if (r.ok) {
      s.rows = Array.isArray(r.data.rows) ? r.data.rows : s.rows;
      s.rev = Number(r.data.rev) || s.rev;
      return { ok: true };
    }
    if (r.status === 409 && r.data && r.data.conflict) {
      await pull(id, true);
      note(id, "همین حالا یک نفر دیگر این جدول را عوض کرد. جدول تازه شد — دوباره امتحان کنید.", true);
      return { ok: false, stale: true };
    }
    note(id, (r.data && r.data.error) || "ذخیره نشد.", true);
    return { ok: false };
  }

  async function commit(id, el) {
    var sh = byId(id); if (!sh) return;
    var tr = el.closest("tr"); if (!tr) return;
    if (el.dataset && el.dataset.vsCancel) { delete el.dataset.vsCancel; paint(id); return; }
    var ix = Number(tr.getAttribute("data-ix"));
    var k = el.getAttribute("data-k");
    var col = sh.cols.find(function (c) { return c.k === k; });
    if (!col) return;
    var raw = el.tagName === "SELECT" ? el.value : el.textContent;
    var val = (col.kind === "num" || col.kind === "money") ? enNum(raw).replace(/[,\s]/g, "") : String(raw).trim();

    var s = st(id);
    var was = s.rows[ix] ? s.rows[ix][k] : "";
    if (String(was == null ? "" : was) === String(val)) return;

    var r = await send(id, "/cell", { ix: ix, k: k, v: val });
    if (r.stale) return;
    paint(id);
    flash(id, ix, r.ok);
    if (r.ok) note(id, "ذخیره شد.");
  }

  async function kill(id, ix) {
    var r = await send(id, "/del", { ix: ix });
    if (r.stale) return;
    paint(id);
    if (r.ok) note(id, "ردیف حذف شد.");
  }

  /* ردیفِ تازه خالی اضافه می‌شود و بعد پر می‌شود. فرمِ جدا لازم نبود:
     خانه‌های همان ردیف از قبل قابلِ نوشتن‌اند. */
  async function addRow(id) {
    var s = st(id);
    if (!s.edit) { note(id, "اول «حذف/تغییر» را روشن کنید.", true); return; }
    var r = await send(id, "/row", { v: {} });
    if (r.stale) return;
    paint(id);
    if (!r.ok) return;
    note(id, "ردیف اضافه شد — خانه‌هایش را پر کنید.");
    var tr = document.querySelector('[data-vsbody="' + id + '"] tr[data-ix="' + (s.rows.length - 1) + '"]');
    if (tr) {
      var first = tr.querySelector('td.vs-c[contenteditable="true"]');
      if (first) first.focus();
      try { tr.scrollIntoView({ block: "nearest" }); } catch (e) { /* بی‌خیال */ }
    }
  }

  /* ---------- راه‌انداز ---------- */
  window.initViewShares = async function () {
    try {
      var r = await apiCall("/vshare");
      if (!r.ok || !r.data || !Array.isArray(r.data.shares)) return;
      SHARES = r.data.shares.filter(function (s) { return s && s.id && Array.isArray(s.cols); });
      if (!SHARES.length) return;
      addCss();
      SHARES.forEach(mount);
    } catch (e) { /* اگر نیامد، کارتابل بدون این بخش‌ها کار می‌کند */ }
  };
})();
```


<a id="publicindexhtml"></a>
## `public/index.html`

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>سِنسا | ارسال محرمانه</title>
<meta name="description" content="خرید کاندوم، ژل و محصولات بهداشت جنسی با ارسال محرمانه و پرداخت امن.">
<meta name="robots" content="index,follow,max-image-preview:large,max-snippet:-1">
<link rel="canonical" href="https://sensacare.ir/">
<!-- این تکه باید بالاتر از هر <link rel=stylesheet> بماند.
     مرورگر اجرای کدِ داخل صفحه را پشت هر فایل استایلِ نیامده نگه می‌دارد،
     و فایل فونت از یک سرور بیرونی می‌آید. وقتی این تکه پایین‌تر از آن بود،
     تم و حالت خلوت تا رسیدن آن فایل روشن نمی‌شدند — اندازه‌گیری شد:
     روی اینترنت موبایل حدود ۱۳ ثانیه، و در تمام آن مدت نام کالا بالای
     مرورگر و در جعبهٔ برنامه‌های باز گوشی نوشته بود. -->
<script>
/* پیش از رسم صفحه اجرا می‌شود، وگرنه لحظه‌ای سفید می‌زند و بعد تیره می‌شود */
(function(){try{
  var t=localStorage.getItem('sensa_theme');
  if(t==='dark'||t==='light') document.documentElement.setAttribute('data-theme',t);
  else if(matchMedia('(prefers-color-scheme: dark)').matches)
    document.documentElement.setAttribute('data-theme','dark');
}catch(e){}})();
/* حالت خلوت هم باید همین‌جا روشن شود، نه ته کد سایت.
   قبلاً تا وقتی همهٔ کد دانلود و اجرا می‌شد صبر می‌کرد — روی اینترنت
   موبایل اندازه‌گیری شد: نزدیک ۱۳ ثانیه — و در تمام آن مدت نام کالا
   بالای مرورگر و در جعبهٔ برنامه‌های باز گوشی نوشته بود. یعنی دقیقاً
   همان لحظه‌ای که دکمه باید کار می‌کرد، نمی‌کرد. */
(function(){try{
  if(localStorage.getItem('sensa_quiet')==='1'){
    document.documentElement.classList.add('quiet');
    window.__realTitle=document.title;
    document.title='یادداشت‌ها';
  }
}catch(e){}})();
</script>
<script type="application/ld+json" id="baseLd">
{"@context":"https://schema.org","@graph":[
 {"@type":"OnlineStore","@id":"https://sensacare.ir/#store","name":"سِنسا",
  "alternateName":"Sensa","url":"https://sensacare.ir/","logo":"https://sensacare.ir/logo-mark.svg",
  "image":"https://sensacare.ir/og.png",
  "description":"خرید کاندوم، ژل و محصولات بهداشت جنسی با بسته‌بندی بی‌نشان و ارسال محرمانه به سراسر ایران.",
  "areaServed":{"@type":"Country","name":"ایران"},
  "currenciesAccepted":"IRT","paymentAccepted":"کارت به کارت",
  "inLanguage":"fa-IR"},
 {"@type":"WebSite","@id":"https://sensacare.ir/#site","url":"https://sensacare.ir/",
  "name":"سِنسا","inLanguage":"fa-IR","publisher":{"@id":"https://sensacare.ir/#store"}},
 {"@type":"FAQPage","@id":"https://sensacare.ir/#faq","inLanguage":"fa-IR","url":"https://sensacare.ir/","mainEntity":[{"@type":"Question","name":"روی بسته چی نوشته می‌شه؟","acceptedAnswer":{"@type":"Answer","text":"فقط اسم و آدرس خودت. نه اسمی از سِنسا روش هست، نه از محتویاتش. کارتن ساده و بی‌نشونه."}},{"@type":"Question","name":"از کجا بدونم جنس اصله؟","acceptedAnswer":{"@type":"Answer","text":"روی هر جعبه کد رهگیری وارداتی هست. کد رو توی سامانهٔ اصالت کالا وارد کن تا خودت مطمئن بشی."}},{"@type":"Question","name":"سایزم رو چطور انتخاب کنم؟","acceptedAnswer":{"@type":"Answer","text":"ملاک دوره، نه طول. زیر ۱۱ سانت کوچیک، بین ۱۱ تا ۱۳ استاندارد، بالای ۱۳ بزرگ. سایز اشتباه یعنی احتمال پارگی یا سُر خوردن، پس این یکی رو جدی بگیر."}},{"@type":"Question","name":"ژل آبی بهتره یا سیلیکونی؟","acceptedAnswer":{"@type":"Answer","text":"پایه آبی گزینهٔ مطمئن‌تره: با لاتکس مشکلی نداره و راحت شسته می‌شه. سیلیکونی بیشتر دووم میاره. فقط یادت باشه روغن و وازلین با کاندوم نه — لاتکس رو خراب می‌کنه."}},{"@type":"Question","name":"چطور پرداخت کنم؟","acceptedAnswer":{"@type":"Answer","text":"کارت به کارت. بعد از ثبت سفارش یه شمارهٔ فاکتور می‌گیری؛ اون رو در تلگرام یا بله برامون بفرست تا شماره کارت بیاد. بعد از واریز، فیش رو همون‌جا بفرست. تأیید که شد، خودش بهت خبر می‌ده."}},{"@type":"Question","name":"ارسال چقدر می‌شه؟","acceptedAnswer":{"@type":"Answer","text":"تهران و کرج ۴۰۰ هزار تومان با پیک، همون روز. بقیهٔ استان‌ها با پست پیشتاز بین ۲۵۰ تا ۴۰۰ هزار تومان بسته به فاصله، ۲ تا ۳ روز کاری. استانت رو که انتخاب کنی، دقیقش رو می‌بینی."}},{"@type":"Question","name":"اگه پشیمون شدم چی؟","acceptedAnswer":{"@type":"Answer","text":"چون کالا بهداشتیه، فقط بسته‌هایی که باز نشدن یا آسیب دیدن تا ۷ روز برگشت می‌خورن."}}]}
]}
</script>
<meta property="og:type" content="website">
<meta property="og:site_name" content="سِنسا">
<meta property="og:locale" content="fa_IR">
<meta property="og:title" content="سِنسا | ارسال محرمانه">
<meta property="og:description" content="کاندوم، ژل و محصولات بهداشت جنسی — بسته‌بندی بی‌نشان، ارسال محرمانه، پرداخت امن.">
<meta property="og:url" content="https://sensacare.ir/">
<meta property="og:image" content="https://sensacare.ir/og.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="سِنسا | ارسال محرمانه">
<meta name="twitter:description" content="کاندوم، ژل و محصولات بهداشت جنسی — بسته‌بندی بی‌نشان، ارسال محرمانه، پرداخت امن.">
<meta name="twitter:image" content="https://sensacare.ir/og.png">
<meta name="theme-color" content="#1A0713">
<meta name="theme-color" content="#1A0713">
<link rel="icon" href="data:image/svg+xml,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20240%20240%27%3E%3Ccircle%20cx%3D%27120%27%20cy%3D%27120%27%20r%3D%27120%27%20fill%3D%27%234A0A2C%27%2F%3E%3Cg%20transform%3D%27translate(41%2C17)%20scale(1.06)%27%3E%3Cpath%20d%3D%27M96.0%208.0%20L94.8%208.0%20L93.8%208.3%20L93.0%208.7%20L92.2%209.1%20L91.4%209.5%20L90.6%209.9%20L89.8%2010.4%20L89.1%2010.8%20L88.3%2011.3%20L87.6%2011.8%20L86.9%2012.3%20L86.2%2012.8%20L85.5%2013.3%20L84.8%2013.8%20L84.1%2014.4%20L83.4%2014.9%20L82.7%2015.4%20L82.0%2016.0%20L81.3%2016.5%20L80.7%2017.1%20L80.0%2017.6%20L79.3%2018.2%20L78.7%2018.8%20L78.0%2019.4%20L77.4%2019.9%20L76.7%2020.5%20L76.1%2021.1%20L75.5%2021.7%20L74.8%2022.3%20L74.2%2022.9%20L73.6%2023.5%20L73.0%2024.2%20L72.3%2024.8%20L71.7%2025.4%20L71.1%2026.0%20L70.5%2026.7%20L69.9%2027.3%20L69.3%2028.0%20L68.7%2028.6%20L68.1%2029.3%20L67.5%2029.9%20L66.9%2030.6%20L66.4%2031.3%20L65.8%2031.9%20L65.2%2032.6%20L64.6%2033.3%20L64.1%2034.0%20L63.5%2034.7%20L63.0%2035.4%20L62.4%2036.1%20L61.9%2036.8%20L61.3%2037.5%20L60.8%2038.2%20L60.3%2039.0%20L59.7%2039.7%20L59.2%2040.4%20L58.7%2041.2%20L58.2%2041.9%20L57.7%2042.7%20L57.2%2043.5%20L56.7%2044.2%20L56.2%2045.0%20L55.7%2045.8%20L55.2%2046.6%20L54.8%2047.4%20L54.3%2048.2%20L53.8%2049.0%20L53.4%2049.8%20L52.9%2050.6%20L52.5%2051.4%20L52.1%2052.3%20L51.6%2053.1%20L51.2%2053.9%20L50.8%2054.8%20L50.4%2055.7%20L50.0%2056.5%20L49.6%2057.4%20L49.3%2058.3%20L48.9%2059.2%20L48.5%2060.0%20L48.2%2060.9%20L47.9%2061.9%20L47.5%2062.8%20L47.2%2063.7%20L46.9%2064.6%20L46.6%2065.5%20L46.3%2066.5%20L46.0%2067.4%20L45.8%2068.4%20L45.5%2069.3%20L45.3%2070.3%20L45.0%2071.3%20L44.8%2072.3%20L44.6%2073.2%20L44.4%2074.2%20L44.3%2075.2%20L44.1%2076.2%20L43.9%2077.2%20L43.8%2078.3%20L43.7%2079.3%20L43.6%2080.3%20L43.5%2081.3%20L43.4%2082.4%20L43.4%2083.4%20L43.3%2084.4%20L43.3%2085.5%20L43.3%2086.5%20L43.3%2087.6%20L43.3%2088.6%20L43.4%2089.6%20L43.4%2090.7%20L43.5%2091.7%20L43.6%2092.8%20L43.7%2093.8%20L43.8%2094.9%20L44.0%2095.9%20L44.1%2097.0%20L44.3%2098.0%20L44.5%2099.1%20L44.7%20100.1%20L45.0%20101.1%20L45.2%20102.2%20L45.5%20103.2%20L45.7%20104.0%20L45.9%20104.9%20L46.3%20106.0%20L46.6%20107.1%20L47.0%20108.3%20L47.4%20109.4%20L47.9%20110.4%20L48.3%20111.5%20L48.8%20112.6%20L49.3%20113.6%20L49.8%20114.6%20L50.3%20115.6%20L50.9%20116.6%20L51.5%20117.6%20L52.0%20118.5%20L52.6%20119.4%20L53.2%20120.3%20L53.9%20121.2%20L54.5%20122.0%20L55.1%20122.9%20L55.7%20123.7%20L56.4%20124.5%20L57.0%20125.3%20L57.7%20126.1%20L58.3%20126.8%20L59.0%20127.6%20L59.6%20128.3%20L60.3%20129.0%20L60.9%20129.7%20L61.6%20130.4%20L62.3%20131.1%20L62.9%20131.7%20L63.6%20132.4%20L64.2%20133.0%20L64.9%20133.6%20L65.5%20134.2%20L66.2%20134.9%20L66.8%20135.5%20L67.4%20136.0%20L68.1%20136.6%20L68.7%20137.2%20L69.3%20137.8%20L69.9%20138.3%20L70.6%20138.9%20L71.2%20139.4%20L71.8%20140.0%20L72.4%20140.5%20L73.0%20141.0%20L73.6%20141.6%20L74.1%20142.1%20L74.7%20142.6%20L75.3%20143.1%20L75.8%20143.6%20L76.4%20144.1%20L76.9%20144.6%20L77.5%20145.1%20L78.0%20145.6%20L78.5%20146.1%20L79.0%20146.6%20L79.5%20147.1%20L80.0%20147.6%20L80.5%20148.1%20L81.0%20148.6%20L81.4%20149.1%20L81.9%20149.5%20L82.3%20150.0%20L82.8%20150.5%20L83.2%20151.0%20L83.6%20151.5%20L84.0%20151.9%20L84.4%20152.4%20L84.8%20152.9%20L85.2%20153.4%20L85.5%20153.9%20L85.9%20154.4%20L86.2%20154.8%20L86.6%20155.3%20L86.9%20155.8%20L87.2%20156.3%20L87.5%20156.8%20L87.8%20157.3%20L88.1%20157.8%20L88.3%20158.3%20L88.6%20158.8%20L88.9%20159.4%20L89.1%20159.9%20L89.4%20160.5%20L89.6%20161.0%20L89.9%20161.6%20L90.1%20162.2%20L90.3%20162.7%20L90.5%20163.3%20L90.6%20163.8%20L90.8%20164.4%20L91.0%20164.9%20L91.1%20165.5%20L91.3%20166.0%20L91.4%20166.6%20L91.5%20167.2%20L91.6%20167.7%20L91.7%20168.3%20L91.8%20168.8%20L91.8%20169.4%20L91.9%20170.0%20L91.9%20170.5%20L91.9%20171.1%20L91.9%20171.7%20L91.9%20172.3%20L91.9%20172.8%20L91.9%20173.4%20L91.8%20174.0%20L91.7%20174.6%20L91.7%20175.2%20L91.6%20175.8%20L91.4%20176.3%20L91.3%20176.9%20L91.2%20177.5%20L91.0%20178.1%20L90.8%20178.7%20L90.6%20179.3%20L90.4%20179.9%20L90.2%20180.5%20L90.0%20181.1%20L89.7%20181.7%20L89.4%20182.3%20L89.1%20182.9%20L88.8%20183.5%20L88.5%20184.1%20L88.2%20184.7%20L87.8%20185.3%20L87.5%20185.9%20L87.1%20186.5%20L86.7%20187.1%20L86.3%20187.7%20L85.8%20188.3%20L85.4%20188.9%20L85.0%20189.5%20L84.5%20190.1%20L84.0%20190.6%20L83.5%20191.2%20L83.0%20191.8%20L82.5%20192.4%20L82.0%20192.9%20L81.4%20193.5%20L80.9%20194.1%20L80.3%20194.7%20L79.8%20195.2%20L79.2%20195.8%20L78.6%20196.4%20L78.0%20197.0%20L77.4%20197.6%20L76.8%20198.2%20L76.2%20198.8%20L75.6%20199.4%20L75.0%20200.1%20L74.5%20200.8%20L74.0%20202.0%20L74.0%20202.0%20L75.1%20202.6%20L76.1%20202.7%20L77.0%20202.8%20L78.0%20202.8%20L78.9%20202.7%20L79.8%20202.7%20L80.7%20202.6%20L81.6%20202.4%20L82.5%20202.2%20L83.4%20202.0%20L84.3%20201.8%20L85.2%20201.6%20L86.1%20201.3%20L87.0%20201.0%20L87.9%20200.7%20L88.7%20200.4%20L89.6%20200.0%20L90.5%20199.6%20L91.3%20199.2%20L92.2%20198.8%20L93.0%20198.4%20L93.9%20197.9%20L94.7%20197.4%20L95.6%20196.9%20L96.4%20196.4%20L97.2%20195.8%20L98.0%20195.2%20L98.8%20194.6%20L99.6%20194.0%20L100.3%20193.3%20L101.1%20192.6%20L101.8%20191.9%20L102.6%20191.2%20L103.3%20190.5%20L104.0%20189.7%20L104.7%20188.9%20L105.3%20188.1%20L106.0%20187.2%20L106.6%20186.4%20L107.2%20185.5%20L107.8%20184.6%20L108.3%20183.7%20L108.8%20182.7%20L109.3%20181.8%20L109.8%20180.8%20L110.3%20179.8%20L110.7%20178.8%20L111.1%20177.8%20L111.5%20176.7%20L111.8%20175.7%20L112.1%20174.6%20L112.4%20173.5%20L112.7%20172.5%20L112.9%20171.4%20L113.1%20170.3%20L113.2%20169.2%20L113.4%20168.1%20L113.5%20167.0%20L113.6%20165.9%20L113.6%20164.8%20L113.6%20163.7%20L113.6%20162.6%20L113.6%20161.5%20L113.5%20160.4%20L113.5%20159.3%20L113.3%20158.2%20L113.2%20157.2%20L113.1%20156.1%20L112.9%20155.0%20L112.7%20154.0%20L112.5%20152.9%20L112.2%20151.9%20L112.0%20150.9%20L111.7%20149.8%20L111.4%20148.8%20L111.1%20147.7%20L110.7%20146.7%20L110.3%20145.7%20L109.9%20144.7%20L109.5%20143.7%20L109.1%20142.7%20L108.6%20141.7%20L108.2%20140.7%20L107.7%20139.8%20L107.2%20138.9%20L106.7%20137.9%20L106.2%20137.0%20L105.6%20136.1%20L105.1%20135.3%20L104.5%20134.4%20L104.0%20133.6%20L103.4%20132.7%20L102.8%20131.9%20L102.2%20131.1%20L101.6%20130.3%20L101.0%20129.5%20L100.4%20128.8%20L99.8%20128.0%20L99.2%20127.3%20L98.6%20126.5%20L98.0%20125.8%20L97.4%20125.1%20L96.8%20124.4%20L96.2%20123.7%20L95.6%20123.1%20L95.0%20122.4%20L94.4%20121.7%20L93.8%20121.1%20L93.2%20120.4%20L92.6%20119.8%20L92.0%20119.2%20L91.4%20118.6%20L90.8%20117.9%20L90.3%20117.3%20L89.7%20116.7%20L89.1%20116.2%20L88.6%20115.6%20L88.0%20115.0%20L87.5%20114.4%20L86.9%20113.8%20L86.4%20113.3%20L85.8%20112.7%20L85.3%20112.2%20L84.8%20111.6%20L84.3%20111.1%20L83.8%20110.5%20L83.3%20110.0%20L82.9%20109.5%20L82.4%20108.9%20L81.9%20108.4%20L81.5%20107.9%20L81.0%20107.4%20L80.6%20106.9%20L80.2%20106.4%20L79.8%20105.8%20L79.4%20105.3%20L79.1%20104.8%20L78.7%20104.4%20L78.3%20103.9%20L78.0%20103.4%20L77.7%20102.9%20L77.4%20102.4%20L77.1%20101.9%20L76.8%20101.5%20L76.5%20101.0%20L76.3%20100.6%20L76.0%20100.1%20L75.8%2099.6%20L75.6%2099.2%20L75.3%2098.7%20L75.1%2098.3%20L75.0%2097.8%20L74.8%2097.4%20L74.6%2096.9%20L74.5%2096.5%20L74.2%2095.7%20L74.0%2095.0%20L73.8%2094.4%20L73.6%2093.8%20L73.5%2093.2%20L73.3%2092.7%20L73.1%2092.1%20L73.0%2091.5%20L72.9%2090.9%20L72.7%2090.3%20L72.6%2089.7%20L72.5%2089.1%20L72.4%2088.5%20L72.3%2087.9%20L72.2%2087.3%20L72.1%2086.7%20L72.1%2086.1%20L72.0%2085.5%20L71.9%2084.8%20L71.9%2084.2%20L71.8%2083.6%20L71.8%2083.0%20L71.8%2082.3%20L71.8%2081.7%20L71.8%2081.1%20L71.7%2080.4%20L71.8%2079.8%20L71.8%2079.1%20L71.8%2078.5%20L71.8%2077.8%20L71.9%2077.2%20L71.9%2076.5%20L71.9%2075.8%20L72.0%2075.2%20L72.1%2074.5%20L72.1%2073.8%20L72.2%2073.2%20L72.3%2072.5%20L72.4%2071.8%20L72.5%2071.1%20L72.6%2070.5%20L72.7%2069.8%20L72.9%2069.1%20L73.0%2068.4%20L73.1%2067.7%20L73.3%2067.0%20L73.4%2066.3%20L73.6%2065.6%20L73.7%2064.9%20L73.9%2064.2%20L74.1%2063.5%20L74.3%2062.8%20L74.5%2062.1%20L74.7%2061.4%20L74.9%2060.7%20L75.1%2060.0%20L75.3%2059.3%20L75.5%2058.6%20L75.7%2057.9%20L75.9%2057.2%20L76.2%2056.4%20L76.4%2055.7%20L76.6%2055.0%20L76.9%2054.3%20L77.1%2053.6%20L77.4%2052.9%20L77.7%2052.1%20L77.9%2051.4%20L78.2%2050.7%20L78.5%2050.0%20L78.7%2049.3%20L79.0%2048.5%20L79.3%2047.8%20L79.6%2047.1%20L79.9%2046.4%20L80.2%2045.7%20L80.5%2044.9%20L80.8%2044.2%20L81.1%2043.5%20L81.4%2042.8%20L81.7%2042.0%20L82.0%2041.3%20L82.4%2040.6%20L82.7%2039.8%20L83.0%2039.1%20L83.3%2038.4%20L83.7%2037.7%20L84.0%2036.9%20L84.3%2036.2%20L84.7%2035.5%20L85.0%2034.7%20L85.4%2034.0%20L85.7%2033.3%20L86.1%2032.5%20L86.4%2031.8%20L86.8%2031.1%20L87.1%2030.3%20L87.5%2029.6%20L87.8%2028.9%20L88.2%2028.1%20L88.5%2027.4%20L88.9%2026.6%20L89.2%2025.9%20L89.6%2025.1%20L90.0%2024.4%20L90.3%2023.6%20L90.7%2022.9%20L91.0%2022.1%20L91.4%2021.4%20L91.8%2020.6%20L92.1%2019.9%20L92.5%2019.1%20L92.8%2018.3%20L93.2%2017.5%20L93.5%2016.8%20L93.9%2016.0%20L94.2%2015.2%20L94.5%2014.4%20L94.9%2013.6%20L95.2%2012.8%20L95.5%2011.9%20L95.7%2011.1%20L96.0%2010.2%20L96.1%209.2%20L96.0%208.0%20Z%27%20fill%3D%27%23FBE7EC%27%2F%3E%3Cpath%20d%3D%27M78.0%2044.0%20L77.6%2044.2%20L77.2%2044.5%20L76.7%2044.7%20L76.3%2045.0%20L75.9%2045.2%20L75.5%2045.5%20L75.1%2045.7%20L74.7%2046.0%20L74.3%2046.3%20L73.8%2046.5%20L73.4%2046.8%20L73.0%2047.0%20L72.6%2047.3%20L72.2%2047.6%20L71.8%2047.9%20L71.4%2048.1%20L71.0%2048.4%20L70.6%2048.7%20L70.2%2049.0%20L69.8%2049.3%20L69.4%2049.6%20L69.0%2049.9%20L68.7%2050.2%20L68.3%2050.4%20L67.9%2050.7%20L67.5%2051.1%20L67.1%2051.4%20L66.7%2051.7%20L66.3%2052.0%20L66.0%2052.3%20L65.6%2052.6%20L65.2%2052.9%20L64.8%2053.2%20L64.5%2053.6%20L64.1%2053.9%20L63.7%2054.2%20L63.4%2054.6%20L63.0%2054.9%20L62.6%2055.2%20L62.3%2055.6%20L62.1%2056.0%20L61.9%2056.4%20L61.6%2056.8%20L61.4%2057.3%20L61.2%2057.7%20L61.0%2058.1%20L60.8%2058.6%20L60.6%2059.0%20L60.4%2059.4%20L60.2%2059.9%20L60.0%2060.3%20L59.8%2060.7%20L59.6%2061.2%20L59.4%2061.6%20L59.3%2062.1%20L59.1%2062.5%20L58.9%2062.9%20L58.7%2063.4%20L58.5%2063.8%20L58.3%2064.3%20L58.2%2064.7%20L58.0%2065.2%20L57.8%2065.6%20L57.7%2066.1%20L57.5%2066.5%20L57.3%2067.0%20L57.2%2067.4%20L57.0%2067.9%20L56.9%2068.4%20L56.7%2068.8%20L56.6%2069.3%20L56.4%2069.7%20L56.3%2070.2%20L56.1%2070.7%20L56.0%2071.1%20L55.9%2071.6%20L55.7%2072.1%20L55.6%2072.5%20L55.5%2073.0%20L55.3%2073.5%20L55.2%2073.9%20L55.1%2074.4%20L55.0%2074.9%20L54.9%2075.3%20L54.8%2075.8%20L54.7%2076.3%20L54.6%2076.8%20L54.5%2077.3%20L54.4%2077.7%20L54.3%2078.2%20L54.2%2078.7%20L54.1%2079.2%20L54.0%2079.7%20L53.9%2080.1%20L53.9%2080.6%20L53.8%2081.1%20L53.7%2081.6%20L53.7%2082.1%20L53.6%2082.6%20L53.6%2083.1%20L53.5%2083.5%20L53.5%2084.0%20L53.4%2084.5%20L53.4%2085.0%20L53.3%2085.5%20L53.3%2086.0%20L53.3%2086.5%20L53.3%2087.0%20L53.2%2087.5%20L53.2%2088.0%20L53.2%2088.4%20L53.2%2088.9%20L53.2%2089.4%20L53.2%2089.9%20L53.2%2090.4%20L53.3%2090.9%20L53.3%2091.4%20L53.3%2091.9%20L53.3%2092.4%20L53.4%2092.9%20L53.4%2093.4%20L53.4%2093.9%20L53.5%2094.4%20L53.5%2094.8%20L53.6%2095.3%20L53.7%2095.8%20L53.7%2096.3%20L53.8%2096.8%20L53.9%2097.3%20L53.9%2097.8%20L54.0%2098.3%20L54.1%2098.8%20L54.2%2099.2%20L54.3%2099.7%20L54.4%20100.2%20L54.5%20100.7%20L54.6%20101.2%20L54.8%20101.6%20L54.9%20102.1%20L55.0%20102.6%20L55.2%20103.1%20L55.3%20103.5%20L55.4%20104.0%20L55.6%20104.5%20L55.7%20104.9%20L55.9%20105.4%20L56.1%20105.9%20L56.2%20106.3%20L56.4%20106.8%20L56.6%20107.2%20L56.8%20107.7%20L56.9%20108.1%20L57.1%20108.6%20L57.3%20109.0%20L57.5%20109.5%20L57.7%20109.9%20L57.9%20110.4%20L58.1%20110.8%20L58.4%20111.2%20L58.6%20111.7%20L58.8%20112.1%20L59.0%20112.5%20L59.3%20113.0%20L59.5%20113.4%20L59.7%20113.8%20L60.0%20114.2%20L60.2%20114.6%20L60.5%20115.0%20L60.7%20115.4%20L61.0%20115.9%20L61.3%20116.3%20L61.5%20116.7%20L61.8%20117.1%20L62.1%20117.4%20L62.3%20117.8%20L62.6%20118.2%20L62.9%20118.6%20L63.2%20119.0%20L63.5%20119.4%20L63.7%20119.7%20L64.0%20120.1%20L64.3%20120.5%20L64.6%20120.9%20L64.9%20121.2%20L65.2%20121.6%20L65.5%20121.9%20L65.8%20122.3%20L66.1%20122.6%20L66.4%20123.0%20L66.8%20123.3%20L67.1%20123.7%20L67.4%20124.0%20L67.7%20124.4%20L68.0%20124.7%20L68.3%20125.1%20L68.6%20125.4%20L69.0%20125.7%20L69.3%20126.1%20L69.6%20126.4%20L69.9%20126.7%20L70.2%20127.0%20L70.6%20127.4%20L70.9%20127.7%20L71.2%20128.0%20L71.5%20128.3%20L71.9%20128.6%20L72.2%20129.0%20L72.5%20129.3%20L72.8%20129.6%20L73.2%20129.9%20L73.5%20130.2%20L73.8%20130.5%20L74.2%20130.8%20L74.5%20131.1%20L74.8%20131.4%20L75.1%20131.8%20L75.5%20132.1%20L75.8%20132.4%20L76.1%20132.7%20L76.4%20133.0%20L76.8%20133.3%20L77.1%20133.6%20L77.4%20133.9%20L77.7%20134.2%20L78.0%20134.5%20L78.4%20134.8%20L78.7%20135.1%20L79.0%20135.4%20L79.3%20135.7%20L79.6%20136.1%20L79.9%20136.4%20L80.3%20136.7%20L80.6%20137.0%20L80.9%20137.3%20L81.2%20137.6%20L81.5%20137.9%20L81.8%20138.2%20L82.1%20138.6%20L82.4%20138.9%20L82.7%20139.2%20L83.0%20139.5%20L83.3%20139.9%20L83.6%20140.2%20L83.9%20140.5%20L84.1%20140.8%20L84.4%20141.2%20L84.7%20141.5%20L85.0%20141.8%20L85.3%20142.2%20L85.5%20142.5%20L85.8%20142.9%20L86.1%20143.2%20L86.3%20143.6%20L86.6%20143.9%20L86.9%20144.3%20L87.1%20144.6%20L87.4%20145.0%20L87.6%20145.3%20L87.9%20145.7%20L88.1%20146.1%20L88.3%20146.4%20L88.6%20146.8%20L88.8%20147.2%20L89.0%20147.6%20L89.2%20147.9%20L89.4%20148.3%20L89.6%20148.7%20L89.8%20149.1%20L90.0%20149.5%20L90.2%20149.9%20L90.4%20150.3%20L90.6%20150.7%20L90.8%20151.1%20L91.0%20151.5%20L91.2%20151.9%20L91.3%20152.3%20L91.5%20152.7%20L91.7%20153.2%20L91.8%20153.6%20L92.0%20154.0%20L92.0%20154.0%20L92.0%20153.5%20L91.9%20153.1%20L91.9%20152.6%20L91.8%20152.2%20L91.7%20151.8%20L91.6%20151.3%20L91.5%20150.9%20L91.4%20150.4%20L91.3%20150.0%20L91.2%20149.5%20L91.1%20149.1%20L91.0%20148.7%20L90.8%20148.2%20L90.7%20147.8%20L90.5%20147.4%20L90.4%20146.9%20L90.2%20146.5%20L90.0%20146.1%20L89.9%20145.6%20L89.7%20145.2%20L89.5%20144.8%20L89.3%20144.4%20L89.1%20144.0%20L88.9%20143.5%20L88.7%20143.1%20L88.5%20142.7%20L88.3%20142.3%20L88.1%20141.9%20L87.9%20141.5%20L87.6%20141.1%20L87.4%20140.7%20L87.2%20140.3%20L86.9%20139.9%20L86.7%20139.5%20L86.4%20139.1%20L86.2%20138.8%20L85.9%20138.4%20L85.7%20138.0%20L85.4%20137.6%20L85.2%20137.2%20L84.9%20136.9%20L84.6%20136.5%20L84.4%20136.1%20L84.1%20135.7%20L83.8%20135.4%20L83.6%20135.0%20L83.3%20134.6%20L83.0%20134.3%20L82.7%20133.9%20L82.5%20133.6%20L82.2%20133.2%20L81.9%20132.8%20L81.6%20132.5%20L81.3%20132.1%20L81.1%20131.8%20L80.8%20131.4%20L80.5%20131.1%20L80.2%20130.7%20L79.9%20130.4%20L79.6%20130.0%20L79.4%20129.7%20L79.1%20129.3%20L78.8%20129.0%20L78.5%20128.6%20L78.2%20128.3%20L77.9%20127.9%20L77.7%20127.6%20L77.4%20127.2%20L77.1%20126.9%20L76.8%20126.5%20L76.5%20126.2%20L76.3%20125.8%20L76.0%20125.5%20L75.7%20125.2%20L75.4%20124.8%20L75.1%20124.5%20L74.9%20124.1%20L74.6%20123.8%20L74.3%20123.4%20L74.1%20123.1%20L73.8%20122.7%20L73.5%20122.4%20L73.3%20122.0%20L73.0%20121.7%20L72.8%20121.3%20L72.5%20121.0%20L72.2%20120.6%20L72.0%20120.3%20L71.7%20119.9%20L71.5%20119.6%20L71.2%20119.2%20L71.0%20118.9%20L70.8%20118.5%20L70.5%20118.2%20L70.3%20117.8%20L70.1%20117.5%20L69.8%20117.1%20L69.6%20116.7%20L69.4%20116.4%20L69.2%20116.0%20L69.0%20115.6%20L68.7%20115.3%20L68.5%20114.9%20L68.3%20114.6%20L68.1%20114.2%20L67.9%20113.8%20L67.7%20113.5%20L67.5%20113.1%20L67.3%20112.7%20L67.2%20112.3%20L67.0%20112.0%20L66.8%20111.6%20L66.6%20111.2%20L66.5%20110.8%20L66.3%20110.5%20L66.1%20110.1%20L66.0%20109.7%20L65.8%20109.3%20L65.7%20108.9%20L65.5%20108.6%20L65.4%20108.2%20L65.2%20107.8%20L65.1%20107.4%20L65.0%20107.0%20L64.9%20106.6%20L64.7%20106.2%20L64.6%20105.8%20L64.5%20105.4%20L64.4%20105.1%20L64.3%20104.7%20L64.2%20104.3%20L64.1%20103.9%20L64.0%20103.5%20L63.9%20103.1%20L63.8%20102.7%20L63.7%20102.3%20L63.6%20101.9%20L63.6%20101.5%20L63.5%20101.1%20L63.4%20100.7%20L63.4%20100.3%20L63.3%2099.9%20L63.3%2099.5%20L63.2%2099.1%20L63.2%2098.7%20L63.1%2098.3%20L63.1%2097.9%20L63.0%2097.5%20L63.0%2097.1%20L63.0%2096.7%20L63.0%2096.3%20L62.9%2095.9%20L62.9%2095.5%20L62.9%2095.1%20L62.9%2094.7%20L62.9%2094.3%20L62.9%2093.9%20L62.9%2093.5%20L62.9%2093.1%20L62.9%2092.7%20L63.0%2092.3%20L63.0%2091.9%20L63.0%2091.5%20L63.0%2091.1%20L63.1%2090.7%20L63.1%2090.3%20L63.1%2089.9%20L63.2%2089.5%20L63.2%2089.1%20L63.3%2088.7%20L63.3%2088.3%20L63.4%2087.9%20L63.4%2087.5%20L63.5%2087.1%20L63.6%2086.7%20L63.6%2086.3%20L63.7%2085.9%20L63.8%2085.5%20L63.9%2085.1%20L64.0%2084.7%20L64.0%2084.3%20L64.1%2083.9%20L64.2%2083.5%20L64.3%2083.1%20L64.4%2082.7%20L64.5%2082.3%20L64.6%2081.9%20L64.7%2081.5%20L64.9%2081.1%20L65.0%2080.7%20L65.1%2080.4%20L65.2%2080.0%20L65.3%2079.6%20L65.5%2079.2%20L65.6%2078.8%20L65.7%2078.4%20L65.9%2078.0%20L66.0%2077.6%20L66.1%2077.3%20L66.3%2076.9%20L66.4%2076.5%20L66.6%2076.1%20L66.7%2075.7%20L66.9%2075.3%20L67.0%2075.0%20L67.2%2074.6%20L67.3%2074.2%20L67.5%2073.8%20L67.7%2073.4%20L67.8%2073.1%20L68.0%2072.7%20L68.2%2072.3%20L68.4%2071.9%20L68.5%2071.6%20L68.7%2071.2%20L68.9%2070.8%20L69.1%2070.5%20L69.3%2070.1%20L69.4%2069.7%20L69.6%2069.3%20L69.8%2069.0%20L70.0%2068.6%20L70.2%2068.2%20L70.4%2067.9%20L70.6%2067.5%20L70.8%2067.1%20L71.0%2066.8%20L71.2%2066.4%20L71.4%2066.1%20L71.6%2065.7%20L71.8%2065.3%20L72.1%2065.0%20L72.3%2064.6%20L72.5%2064.3%20L72.7%2063.9%20L72.9%2063.5%20L73.1%2063.2%20L73.4%2062.8%20L73.6%2062.5%20L73.8%2062.1%20L73.9%2061.7%20L74.0%2061.2%20L74.1%2060.8%20L74.1%2060.4%20L74.2%2059.9%20L74.3%2059.5%20L74.4%2059.0%20L74.5%2058.6%20L74.6%2058.2%20L74.7%2057.7%20L74.8%2057.3%20L74.9%2056.8%20L75.0%2056.4%20L75.1%2055.9%20L75.2%2055.5%20L75.3%2055.0%20L75.4%2054.6%20L75.5%2054.1%20L75.6%2053.7%20L75.7%2053.2%20L75.8%2052.8%20L75.9%2052.3%20L76.0%2051.9%20L76.1%2051.4%20L76.2%2050.9%20L76.3%2050.5%20L76.5%2050.0%20L76.6%2049.6%20L76.7%2049.1%20L76.8%2048.7%20L76.9%2048.2%20L77.0%2047.7%20L77.2%2047.3%20L77.3%2046.8%20L77.4%2046.3%20L77.5%2045.9%20L77.6%2045.4%20L77.8%2044.9%20L77.9%2044.5%20L78.0%2044.0%20Z%27%20fill%3D%27%23F0A9BC%27%20opacity%3D%27.85%27%2F%3E%3C%2Fg%3E%3C%2Fsvg%3E">
<!-- فونت از روی خودِ سایت. قبلاً از یک سرور بیرونی می‌آمد و چون فایل استایل
     جلوی رسم صفحه را می‌گیرد، هر بار آن سرور کُند بود (در ایران زیاد پیش
     می‌آید) صفحه معطل می‌ماند — همان سروری که حالت خلوت را ۱۳ ثانیه عقب
     می‌انداخت. فقط پنج وزنی که واقعاً به کار می‌رود آمده، نه هر نُه وزن. -->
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
<link rel="preload" as="font" type="font/woff2" href="/f/Vazirmatn-ExtraBold.2.woff2" crossorigin>
<style>
/* رنگ‌ها از خودِ لوگو گرفته شده‌اند: قرمز تا سرخابی، بدون نارنجی. */
:root{
  --bg:#FFFDFD; --card:#FFFFFF; --soft:#FFF5F8; --ink:#1A0713; --ink-2:#2C0F20;
  --dark:#170610;   /* زمینهٔ بخش‌هایی که در هر دو تم تیره‌اند */
  --body:#6E5560; --line:#F3E2E8;
  --red:#D40E38;   --red-2:#FFE5EB;
  --orange:#B01259;--orange-2:#FCE4EF;
  --pink:#C0145E;  --pink-2:#FBE3EE;
  --violet:#8A0A45;--violet-2:#F7E2EC;
  --gold:#E0A33B;
  --shadow:0 2px 4px rgba(26,7,19,.05), 0 14px 32px rgba(26,7,19,.09);
  --glow:0 10px 30px rgba(212,14,56,.30);
  --hd:rgba(26,7,19,.94);
  color-scheme:light;
}

/* ---- تم شب ---- */
:root[data-theme="dark"]{
  /* زمینه کمی بنفش‌تر و خنثی‌تر تا قرمزها روی آن تمیز بنشینند،
     نه اینکه همه‌چیز در یک قهوه‌ایِ گِل‌آلود گم شود. */
  --bg:#120610; --card:#1D0C18; --soft:#180913; --ink:#FFF3F6; --ink-2:#F6DEE6;
  --dark:#0C0309;
  --body:#C4A8B4; --line:#33192A;
  --red:#FF5C7E;   --red-2:#3D1020;
  --orange:#F0589F;--orange-2:#3A1128;
  --pink:#FF6BA6;  --pink-2:#3A1026;
  --violet:#D273A6;--violet-2:#301024;
  --gold:#F0C46A;
  --shadow:0 1px 2px rgba(0,0,0,.5), 0 16px 38px rgba(0,0,0,.62);
  --glow:0 10px 32px rgba(255,92,126,.26);
  --hd:rgba(10,3,9,.95);
  color-scheme:dark;
}
/* در تم شب کارت‌ها با یک خط نازک از زمینه جدا می‌شوند، وگرنه محو می‌شوند */
:root[data-theme="dark"] .card,
:root[data-theme="dark"] .art,
:root[data-theme="dark"] .box,
:root[data-theme="dark"] .trust>div,
:root[data-theme="dark"] .stat,
:root[data-theme="dark"] table{border:1px solid var(--line)}
:root[data-theme="dark"] img{filter:brightness(.94)}
*{box-sizing:border-box;margin:0;padding:0}
/* پرش به یک دسته نباید زیر هدرِ چسبان بیفتد — حالا که دسته‌بندی‌ها روی
   گوشی از نوار پایین باز می‌شوند، بیشتر از قبل به کار می‌آید. */
html{scroll-behavior:smooth;scroll-padding-top:100px}
body{font-family:Vazirmatn,system-ui,sans-serif;background:var(--bg);color:var(--ink);line-height:1.8;-webkit-font-smoothing:antialiased;overflow-x:hidden}
a{color:inherit;text-decoration:none}
button,input,select,textarea{font-family:inherit}
button{cursor:pointer;border:none;background:none;color:inherit}
:focus-visible{outline:2px solid var(--red);outline-offset:3px;border-radius:8px}
img{display:block;max-width:100%}
.wrap{max-width:1240px;margin:0 auto;padding:0 22px}

/* ===== brand ===== */
.logo{display:flex;align-items:center;gap:11px}
.logo svg{width:auto;height:50px;flex:none}
.logo b{font-weight:800;font-size:24px;letter-spacing:-1px;display:block;line-height:1.15}
.logo em{display:block;font-size:11px;font-style:normal;opacity:.72;line-height:1.3}

/* ===== header (dark) ===== */
.topline{height:4px;background:linear-gradient(90deg,var(--red) 0 40%,var(--orange) 40% 72%,var(--gold) 72% 100%)}
header{position:sticky;top:0;z-index:60;background:var(--hd);backdrop-filter:blur(16px);color:#fff;border-bottom:1px solid rgba(255,255,255,.08)}
/* لوگو راست، منو بلافاصله کنارش، دکمه‌ها چپ — نه منوی شناور در وسط */
.bar{display:grid;grid-template-columns:auto minmax(0,1fr) auto;align-items:center;gap:0;height:84px}
.bar .logo{color:#fff}
.bar .right{display:flex;justify-content:flex-start}
nav{display:flex;gap:2px;justify-content:flex-start;align-items:center;margin-inline-start:34px;overflow-x:auto;scrollbar-width:none}
nav::-webkit-scrollbar{display:none}
.nav-item{position:relative}
.nav-item>a{display:flex;align-items:center;gap:6px;padding:10px 15px;border-radius:11px;font-size:14.5px;font-weight:600;color:#E8D2DB;white-space:nowrap;transition:.15s}
.nav-item>a:hover,.nav-item.on>a{background:rgba(255,255,255,.1);color:#fff}
.nav-item .caret{font-size:10px;opacity:.7}
.sub{position:absolute;top:calc(100% + 8px);right:0;min-width:190px;background:var(--card);border-radius:16px;padding:8px;box-shadow:var(--shadow);opacity:0;visibility:hidden;transform:translateY(-6px);transition:.18s;z-index:80}
.nav-item:hover .sub,.nav-item:focus-within .sub{opacity:1;visibility:visible;transform:none}
.sub a{display:block;padding:9px 13px;border-radius:10px;font-size:14px;color:var(--ink)}
.sub a:hover{background:var(--red-2);color:var(--red)}
.head-act{display:flex;gap:9px;justify-content:flex-end;align-items:center}
.icon-btn{width:44px;height:44px;border-radius:13px;background:rgba(255,255,255,.1);display:grid;place-items:center;color:#fff}
.icon-btn:hover{background:rgba(255,255,255,.19)}
.icon-btn svg{width:20px;height:20px}
.cart-btn{display:flex;align-items:center;gap:9px;background:var(--red);color:#fff;padding:12px 19px;border-radius:13px;font-size:14px;font-weight:700;box-shadow:var(--glow)}
.cart-btn .count{background:var(--card);color:var(--red);font-weight:800;min-width:21px;height:21px;border-radius:7px;display:grid;place-items:center;font-size:12px}
.burger{display:none}

/* ===== hero (dark) ===== */
.hero{position:relative;overflow:hidden;color:#fff;padding:64px 0 78px;
  background:radial-gradient(58% 62% at 84% 12%, rgba(212,14,56,.42) 0%, transparent 62%),
             radial-gradient(52% 58% at 8% 88%, rgba(176,18,89,.30) 0%, transparent 60%), var(--dark)}
.hero-grid{display:grid;grid-template-columns:1.02fr .98fr;gap:44px;align-items:center}
.pill{display:inline-flex;align-items:center;gap:8px;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.16);border-radius:999px;padding:7px 16px;font-size:13px;font-weight:600}
.pill i{width:7px;height:7px;border-radius:99px;background:#4ADE80;box-shadow:0 0 0 4px rgba(74,222,128,.22)}
.hero h1{font-size:clamp(30px,4.7vw,55px);font-weight:800;line-height:1.34;letter-spacing:-1.2px;margin-top:20px}
.hero h1 u{text-decoration:none;color:transparent;background:linear-gradient(90deg,#FF7A9C,#FF5C8F);-webkit-background-clip:text;background-clip:text}
.hero p{margin-top:18px;font-size:16.5px;color:#E4CFD8;max-width:46ch}
.hero-actions{display:flex;gap:12px;margin-top:30px;flex-wrap:wrap}
.btn-main{background:var(--red);color:#fff;padding:15px 32px;border-radius:14px;font-weight:700;font-size:15px;box-shadow:var(--glow)}
.btn-ghost{background:rgba(255,255,255,.09);border:1px solid rgba(255,255,255,.2);color:#fff;padding:15px 28px;border-radius:14px;font-weight:600;font-size:15px}

/* ===== journey ===== */
/* نوار دسته‌بندی روی صفحهٔ اول — فقط در گوشی.
   نقطهٔ رنگی هر دسته همان رنگِ خودِ آن دسته است. */
.hchips{display:none}
.journey{position:relative;width:100%;max-width:430px;margin-inline-start:auto}
.journey>svg{width:100%;height:auto;display:block}
.jp{stroke-dasharray:1180;stroke-dashoffset:1180;animation:draw 5.5s ease-in-out infinite}
@keyframes draw{0%{stroke-dashoffset:1180}55%,100%{stroke-dashoffset:0}}
.jbox{animation:jbob 1.1s ease-in-out infinite}
@keyframes jbob{0%,100%{transform:rotate(-7deg)}50%{transform:rotate(7deg)}}

/* هر ایستگاه تا وقتی بسته نرسیده خاموش است و با رسیدنش روشن می‌شود.
   زمان‌بندی از خودِ انیمیشن مسیر گرفته می‌شود، نه با حدس. */
.jn{position:absolute;display:flex;align-items:center;gap:10px;
  opacity:.32;filter:saturate(.25);transition:opacity .45s ease, filter .45s ease}
.jn.a{transform:translate(-22px,-50%)}
.jn.b{transform:translate(calc(-100% + 22px),-50%)}
.jn.on{opacity:1;filter:none}

.jdot{width:44px;height:44px;border-radius:99px;background:var(--card);color:var(--red);flex:none;
  display:grid;place-items:center;box-shadow:0 6px 18px rgba(0,0,0,.28);position:relative;
  transform:scale(.86);transition:transform .5s cubic-bezier(.34,1.56,.64,1), box-shadow .45s ease}
.jdot svg{width:21px;height:21px;transition:transform .45s cubic-bezier(.34,1.56,.64,1)}
.jn.on .jdot{transform:scale(1);box-shadow:0 8px 26px rgba(212,14,56,.45)}
.jn.on .jdot svg{transform:scale(1.06)}

/* حلقه‌ای که در لحظهٔ رسیدن باز می‌شود */
.jdot::after{content:'';position:absolute;inset:0;border-radius:99px;
  border:2px solid var(--red);opacity:0;pointer-events:none}
.jn.on .jdot::after{animation:jring .85s ease-out}
@keyframes jring{
  0%{opacity:.85;transform:scale(1)}
  100%{opacity:0;transform:scale(1.85)}}

/* ایستگاه آخر: تحویل شد */
.jdot.done{background:var(--card);color:var(--red)}
.jn.on .jdot.done{background:#4ADE80;color:#0B3D1E;box-shadow:0 8px 28px rgba(74,222,128,.5)}
.jn.on .jdot.done::after{border-color:#4ADE80}
.jtx b{transition:color .4s ease}
.jn.on .jtx b{color:#fff}

/* هر ایستگاه واکنش خودش را دارد، متناسب با کاری که آنجا انجام می‌شود */

/* ۱ · ورود — قفل باز می‌شود */
.jn.n1.on .jdot svg{animation:jUnlock .7s cubic-bezier(.34,1.56,.64,1)}
@keyframes jUnlock{
  0%{transform:rotate(0) scale(1)}
  35%{transform:rotate(-16deg) scale(1.12)}
  70%{transform:rotate(6deg) scale(1.02)}
  100%{transform:rotate(0) scale(1.06)}}

/* ۲ · انتخاب محصول — چیزی داخل سبد می‌افتد */
.jn.n2.on .jdot svg{animation:jDrop .75s cubic-bezier(.34,1.7,.5,1)}
@keyframes jDrop{
  0%{transform:translateY(-13px) scale(.7);opacity:.3}
  55%{transform:translateY(2px) scale(1.14);opacity:1}
  75%{transform:translateY(-2px) scale(.98)}
  100%{transform:translateY(0) scale(1.06)}}

/* ۳ · پرداخت — کارت کشیده می‌شود و برقی روی آن می‌رود */
.jn.n3.on .jdot svg{animation:jSwipe .8s cubic-bezier(.5,0,.2,1)}
@keyframes jSwipe{
  0%{transform:translateX(15px);opacity:0}
  40%{transform:translateX(-4px);opacity:1}
  70%{transform:translateX(2px)}
  100%{transform:translateX(0) scale(1.06)}}
.jn.n3 .jdot{overflow:hidden}
.jn.n3.on .jdot::before{content:'';position:absolute;top:0;bottom:0;width:42%;
  background:linear-gradient(100deg,transparent,rgba(255,255,255,.85),transparent);
  animation:jShine .8s .12s ease-out}
@keyframes jShine{from{inset-inline-start:-45%}to{inset-inline-start:115%}}

/* ۴ · بسته‌بندی — جعبه پلمب می‌شود */
.jn.n4.on .jdot svg{animation:jSeal .7s cubic-bezier(.34,1.56,.64,1)}
@keyframes jSeal{
  0%{transform:scaleX(1.22) scaleY(.72)}
  45%{transform:scaleX(.9) scaleY(1.14)}
  75%{transform:scaleX(1.05) scaleY(.97)}
  100%{transform:scale(1.06)}}

/* ۵ · تحویل — تیک کشیده می‌شود و انفجار سبز */
.jn.n5 .jdot.done svg path{stroke-dasharray:24;stroke-dashoffset:24}
.jn.n5.on .jdot.done svg path{animation:jCheck .55s .12s ease-out forwards}
@keyframes jCheck{to{stroke-dashoffset:0}}
.jn.n5.on .jdot.done{animation:jPop .6s cubic-bezier(.34,1.7,.5,1)}
@keyframes jPop{0%{transform:scale(.7)}55%{transform:scale(1.16)}100%{transform:scale(1)}}

/* متن هر ایستگاه هم با رسیدن بسته کمی جلو می‌آید */
.jtx{transform:translateX(0);transition:transform .5s cubic-bezier(.34,1.56,.64,1)}
.jn.a .jtx{transform:translateX(-7px)}
.jn.b .jtx{transform:translateX(7px)}
.jn.on .jtx{transform:translateX(0)}

@media(prefers-reduced-motion:reduce){
  .jn{opacity:1;filter:none}
  .jbox{animation:none}
  .jn.on .jdot svg,.jn.on .jdot.done,.jn.on .jdot::after,.jn.on .jdot::before{animation:none}
  .jn.n5 .jdot.done svg path{stroke-dashoffset:0}
  .jtx{transform:none!important}
}
.jtx{direction:rtl;text-align:right;white-space:nowrap}
.jtx b{display:block;font-size:13px;font-weight:700;color:#fff;line-height:1.5}
.jtx span{display:block;font-size:11px;color:#DCC0CB;line-height:1.5}
@media(max-width:520px){
  .jdot{width:38px;height:38px}.jdot svg{width:18px;height:18px}
  .jtx b{font-size:11.5px}.jtx span{font-size:10px}
  .jn.a{transform:translate(-18px,-50%)}.jn.b{transform:translate(calc(-100% + 18px),-50%)}
}

/* ===== trust ===== */
.trust{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin:-40px auto 0;position:relative;z-index:10}
.trust>div{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:17px 18px;box-shadow:var(--shadow);
  display:flex;align-items:flex-start;gap:13px;text-align:right}
.trust .ic{width:42px;height:42px;border-radius:13px;display:grid;place-items:center;flex:none}
.trust .ic svg{width:21px;height:21px}
.trust .tx{display:block;min-width:0;flex:1}
.trust h4{font-size:14.5px;font-weight:700;line-height:1.55;display:block;margin-bottom:3px}
.trust p{font-size:12.5px;color:var(--body);line-height:1.7;display:block}

/* ===== sections / rails ===== */
/* padding کامل، فاصلهٔ کناریِ .wrap را هم صفر می‌کرد و سرتیتر دسته‌ها
   («کاندوم تأخیری»، «۱۰ محصول») می‌چسبید به لبهٔ صفحه و روی گوشی
   بریده می‌شد. فقط بالا و پایین را دست می‌زنیم. */
.cats{padding-block:70px 30px}
.cat{margin-bottom:50px}
/* بخش «پرفروش‌ترین‌ها» درست زیر باکس پیشنهاد ویژه می‌آید و هیچ فاصله‌ای
   نداشت — برچسبش به لبهٔ باکس بالا چسبیده بود. */
.band + .cat{margin-top:56px}
.cat-head{display:flex;align-items:flex-end;gap:16px;margin-bottom:18px;flex-wrap:wrap}
.badge{display:inline-block;font-size:12px;font-weight:700;padding:5px 13px;border-radius:9px;margin-bottom:8px}
.cat-head h2{font-size:26px;font-weight:800;letter-spacing:-.6px}
.cat-head p{font-size:13.5px;color:var(--body)}
.cat-head .timer{margin-inline-start:auto}
/* دکمهٔ رفتن به صفحهٔ کاملِ یک دسته. رنگش از خودِ دسته می‌آید، پس هر
   دستهٔ تازه‌ای که بسازید دکمه‌اش هم با رنگ خودش می‌آید. */
.cat-all{margin-inline-start:auto;display:inline-flex;align-items:center;gap:7px;
  white-space:nowrap;font-size:13px;font-weight:700;color:var(--acc);
  background:var(--tint);border-radius:12px;padding:10px 16px;
  transition:filter .15s}
.cat-all span{font-size:15px;line-height:1}
.cat-all:hover{filter:brightness(.95)}
/* دکمه‌های جابه‌جایی، دو طرف خودِ ردیف — نه گوشهٔ بالای صفحه. */
.rail-wrap{position:relative}
.rail-nav{position:absolute;top:calc(50% - 7px);transform:translateY(-50%);z-index:5;
  width:42px;height:42px;border-radius:50%;border:1px solid var(--line);background:var(--card);
  display:grid;place-items:center;font-size:19px;line-height:1;color:var(--ink);
  box-shadow:0 4px 16px rgba(26,7,19,.16);transition:background .15s,color .15s,border-color .15s,opacity .2s}
.rail-nav:hover{background:var(--acc);color:#fff;border-color:var(--acc)}
.rail-nav.prev{inset-inline-start:0}
.rail-nav.next{inset-inline-end:0}
.rail-nav[hidden]{display:none}
.rail{display:flex;gap:16px;overflow-x:auto;scroll-snap-type:x mandatory;padding:6px 2px 14px;scrollbar-width:none}
.rail::-webkit-scrollbar{display:none}
.card{flex:0 0 calc((100% - 4*16px)/5);scroll-snap-align:start;background:var(--card);border:1px solid var(--line);border-radius:20px;overflow:hidden;display:flex;flex-direction:column;transition:transform .2s,box-shadow .2s}
.card:hover{transform:translateY(-4px);box-shadow:var(--shadow)}
.thumb{position:relative;aspect-ratio:1/1;background:var(--tint);display:grid;place-items:center;overflow:hidden}
.thumb img{width:100%;height:100%;object-fit:contain}
.thumb svg{width:58%}
.tag{position:absolute;top:10px;inset-inline-end:10px;background:var(--acc);color:#fff;font-size:11px;font-weight:700;padding:4px 10px;border-radius:8px;z-index:2}
.off{position:absolute;top:10px;inset-inline-start:10px;background:var(--red);color:#fff;font-size:11px;font-weight:800;padding:4px 10px;border-radius:8px;z-index:2}
.rank{position:absolute;top:10px;inset-inline-start:10px;width:27px;height:27px;border-radius:9px;background:var(--acc);color:#fff;font-size:12.5px;font-weight:800;display:grid;place-items:center;z-index:2}
.body{padding:14px 15px 15px;display:flex;flex-direction:column;flex:1}
.brand{font-size:11.5px;font-weight:600;color:var(--acc)}
.card h3{font-size:14.5px;font-weight:700;line-height:1.6;margin-top:2px}
.desc{font-size:12px;color:var(--body);line-height:1.7;margin:7px 0 12px;flex:1}
.price{font-weight:800;font-size:16.5px;white-space:nowrap}
.old{font-size:11.5px;color:var(--body);text-decoration:line-through;font-weight:400;margin-inline-start:6px;white-space:nowrap}
.save{font-size:11.5px;font-weight:700;color:var(--red);margin-top:3px}
.add{margin-top:11px;width:100%;background:var(--tint);color:var(--acc);padding:10px;border-radius:12px;font-size:13.5px;font-weight:700;transition:.15s}
.add:hover,.add.on{background:var(--acc);color:#fff}
/* کالای تمام‌شده: هم روی عکس معلوم باشد، هم دکمه‌اش خاموش. */
.card.out .thumb{filter:grayscale(1);opacity:.55}
.card.out .off{display:none}          /* تخفیفِ چیزی که نمی‌شود خرید، تبلیغ نشود */
.card.out h3,.card.out .price{opacity:.75}
.soldout{position:absolute;top:50%;left:0;right:0;transform:translateY(-50%);z-index:3;
  background:rgba(26,7,19,.82);color:#fff;font-size:12.5px;font-weight:800;
  padding:7px 0;text-align:center;letter-spacing:.3px}
.stockline{font-size:11.5px;font-weight:700;margin-top:8px}
.add[disabled]{background:var(--line);color:var(--body);cursor:not-allowed}
/* حالت خلوت — برای وقتی که مشتری در اتوبوس یا سرِ کار سایت را باز می‌کند.
   قول سایت «کسی نفهمه» است؛ این همان قول، یک قدم عقب‌تر از درِ خانه.

   هرجا که نام یا عکس کالا دیده می‌شود اینجا آمده. اولین نسخه فقط کارت‌ها
   را می‌پوشاند و نام کالا در سبد، جست‌وجو، صفحهٔ خود محصول، راهنمای
   انتخاب و ته مقاله خوانا می‌ماند — یعنی حس امنیت می‌داد بدون اینکه
   واقعاً چیزی را پنهان کند. */
html.quiet .thumb, html.quiet .pd-img,
html.quiet #dBody .sq, html.quiet .sres img{filter:blur(14px) grayscale(.6)}
html.quiet .thumb:hover, html.quiet .pd-img:hover{filter:blur(5px) grayscale(.3)}

html.quiet .card h3, html.quiet .desc, html.quiet .brand,
html.quiet #pdBody h2, html.quiet #pdBody .spec,
html.quiet .art h3, html.quiet .art p,
html.quiet .hero p, html.quiet .trust .tx p,
html.quiet .cat-head h2, html.quiet .cat-head p, html.quiet .cat-head .badge,
html.quiet .sres a, html.quiet #dBody h4,
html.quiet #finderBody .fgo b, html.quiet #docBody [data-relp] b,
html.quiet #docTitle, html.quiet #chatBody, html.quiet #doneSum,
html.quiet .qa .qitem,
html.quiet .nav-item>a, html.quiet .sub a,
html.quiet .hchips a{filter:blur(4.5px);transition:filter .15s}

/* با بردن نشانگر روی همان مورد، خودش موقتاً پیدا می‌شود. */
html.quiet .card:hover h3, html.quiet .card:hover .desc, html.quiet .card:hover .brand,
html.quiet .art:hover h3, html.quiet .art:hover p,
html.quiet .hero p:hover, html.quiet .trust>div:hover .tx p,
html.quiet .cat-head:hover h2, html.quiet .cat-head:hover p, html.quiet .cat-head:hover .badge,
html.quiet .hchips a:hover,
html.quiet .sres a:hover, html.quiet #dBody .line:hover h4,
html.quiet #finderBody .fgo:hover b, html.quiet #docBody [data-relp]:hover b,
html.quiet #docTitle:hover, html.quiet #chatBody:hover, html.quiet #doneSum:hover,
html.quiet .qa .qitem:hover, html.quiet #pdBody h2:hover,
html.quiet #pdBody .spec:hover,
html.quiet .nav-item:hover>a, html.quiet .nav-item>a:focus,
html.quiet .sub a:hover{filter:none}
#quietBtn.on{background:var(--red);color:#fff}
/* --- صفحهٔ دسته و فیلترها --- */
.cp-head{margin-bottom:16px}
.cp-head p{font-size:13.5px;color:var(--body);margin-top:4px}
.filters{display:flex;flex-wrap:wrap;gap:8px;margin:14px 0 4px}
.fgrp{display:flex;flex-wrap:wrap;gap:6px;align-items:center}
.fgrp>b{font-size:11.5px;font-weight:700;color:var(--body);margin-inline-end:2px}
.chip{border:1px solid var(--line);background:var(--card);color:var(--ink);
  padding:7px 13px;border-radius:99px;font-size:12.5px;font-weight:600;transition:.15s;
  white-space:nowrap}
.chip:hover{border-color:var(--acc)}
.chip.on{background:var(--ink);color:var(--card);border-color:var(--ink)}
.cp-count{font-size:12.5px;color:var(--body);margin:14px 0 10px}
.cp-count b{color:var(--ink);font-weight:800}
.cp-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.cp-grid .card{flex:none}
@media(max-width:1040px){.cp-grid{grid-template-columns:repeat(3,1fr)}}
@media(max-width:760px){.cp-grid{grid-template-columns:1fr 1fr;gap:11px}}
.cp-none{padding:40px 10px;text-align:center;color:var(--body);font-size:14px}
.cp-toggle{display:none;margin-top:12px}
/* روی گوشی، فیلترها جمع‌اند تا کالاها همان اول دیده شوند — وگرنه با پنج
   گروه فیلتر، کالا می‌رفت زیر صفحه. */
@media(max-width:760px){
  .cp-toggle{display:inline-flex}
  .filters{display:none}
  .filters.open{display:flex}
  .fgrp{width:100%}
}

/* --- نظر و امتیاز --- */
.stars{display:inline-flex;gap:1px;direction:ltr;line-height:1}
.stars i{font-style:normal;font-size:inherit;color:#D8C7CE}
.stars i.on{color:#E8A33B}
.rateline{display:flex;align-items:center;gap:7px;font-size:12.5px;color:var(--body);margin-top:7px}
.rateline .stars{font-size:13px}
.card .rateline{margin-top:6px;font-size:11.5px}
.rv{border-top:1px solid var(--line);padding:13px 0}
.rv:first-of-type{border-top:0}
.rv-top{display:flex;align-items:center;gap:9px;flex-wrap:wrap}
.rv-top .stars{font-size:14px}
.rv-buyer{font-size:10.5px;font-weight:800;color:#166534;background:#DCFCE7;
  padding:2px 8px;border-radius:7px}
.rv-when{font-size:11.5px;color:var(--body);margin-inline-start:auto}
.rv p{font-size:13.5px;line-height:1.9;margin-top:6px}
.rv-pick{display:inline-flex;gap:3px;direction:ltr;font-size:27px;line-height:1;cursor:pointer}
.rv-pick i{font-style:normal;color:#D8C7CE;transition:color .12s}
.rv-pick i.on{color:#E8A33B}
/* زمان تحویل، همان‌جا که آدم تصمیم می‌گیرد — نه فقط بالای صفحهٔ اول */
.shipnote{display:flex;align-items:center;justify-content:center;gap:7px;
  font-size:12.5px;font-weight:700;color:#166534;margin:10px 0 0}
.shipnote::before{content:"";width:7px;height:7px;border-radius:50%;background:#16A34A;flex:none}
.d-foot .shipnote{margin:0 0 10px}
/* --- بخش «نوشته‌ها و دکمه‌ها» در پنل --- */
.txrow{padding:11px 0;border-top:1px solid var(--line)}
.txgrp .txrow:first-of-type{border-top:0}
.txrow>label{display:block;font-size:12.5px;font-weight:700;color:var(--body);margin-bottom:6px}
.txbox{display:flex;gap:7px;align-items:flex-start}
.txbox input,.txbox textarea{flex:1;min-width:0}
.txbox .mini{white-space:nowrap;padding:0 14px;align-self:stretch}
.txrow .hint{margin-top:5px}
.txrow .hint b{color:var(--ink);font-weight:700}
.txrow[hidden],.txgrp[hidden]{display:none}
/* صفحهٔ لمسی نشانگر ندارد، پس «ببر روی متن تا خوانا شود» آنجا کار نمی‌کند و
   محو شدن به بن‌بست تبدیل می‌شود. نگه‌داشتن انگشت همان نقش را بازی می‌کند. */
@media(hover:none){
  html.quiet :active, html.quiet :active *{filter:none!important}
}

.qa{margin-top:26px;border-top:1px solid var(--line);padding-top:20px}
.qa h4{font-size:15.5px;font-weight:800;margin-bottom:4px}
.qa .qitem{background:var(--soft);border-radius:14px;padding:13px 15px;margin-top:10px}
.qa .qitem b{display:block;font-size:13.5px;margin-bottom:6px}
.qa .qitem p{font-size:13px;color:var(--body);line-height:1.9}
.qa textarea{min-height:74px}
.quiet-note{position:fixed;bottom:16px;inset-inline-end:16px;z-index:70;background:var(--dark);color:#fff;
  padding:9px 15px;border-radius:12px;font-size:12.5px;box-shadow:var(--shadow);display:none;
  max-width:calc(100vw - 32px)}
/* روی صفحهٔ لمسی نشانگری در کار نیست؛ راهنما باید همان کاری را بگوید که
   واقعاً جواب می‌دهد. */
.qn-touch{display:none}
@media(hover:none){ .qn-mouse{display:none} .qn-touch{display:inline} }
html.quiet .quiet-note{display:block}
.add[disabled]:hover{background:var(--line);color:var(--body)}
.dots{display:flex;gap:6px;justify-content:center}
.dots i{width:7px;height:7px;border-radius:99px;background:var(--line);cursor:pointer;transition:.2s}
.dots i.on{width:22px;background:var(--acc)}
.band{border-radius:28px;padding:26px 24px 18px;margin-top:60px}
.band.deals{background:linear-gradient(135deg,var(--red-2) 0%,var(--pink-2) 100%)}
.timer{display:flex;align-items:center;gap:7px;background:var(--card);border-radius:13px;padding:9px 15px;font-weight:800;font-size:14px;color:var(--red);white-space:nowrap;box-shadow:var(--shadow)}
.timer span{font-variant-numeric:tabular-nums}
.timer small{font-size:11.5px;font-weight:600;color:var(--body)}
.empty{color:var(--body);font-size:14px;text-align:center;padding:40px 10px}

/* ===== faq ===== */
.faq{background:var(--soft);padding:68px 0;margin-top:26px}
.faq-grid{display:grid;grid-template-columns:.8fr 1.2fr;gap:40px;align-items:start}
.faq h2{font-size:30px;font-weight:800;letter-spacing:-.8px}
.faq .lead{font-size:14.5px;color:var(--body);margin-top:12px}
details{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:15px 19px;margin-bottom:10px}
summary{font-weight:700;font-size:15px;list-style:none;cursor:pointer;display:flex;justify-content:space-between;gap:12px}
summary::-webkit-details-marker{display:none}
summary::after{content:"+";color:var(--red);font-weight:700;font-size:20px}
details[open] summary::after{content:"−"}
details p{color:var(--body);font-size:14px;margin-top:10px;max-width:66ch}

/* ===== footer ===== */
footer{background:var(--dark);color:#D8C3CD;padding:54px 0 24px}
.f-grid{display:grid;grid-template-columns:1.5fr 1fr 1fr 1fr;gap:32px}
footer h5{font-size:14px;font-weight:700;color:#fff;margin-bottom:14px}
/* ارتفاع هر لینک ۲۱ پیکسل بود. فاصلهٔ داخلی به خودِ لینک داده شد،
   نه به li، تا کلِ سطح قابل زدن بزرگ شود نه فقط فاصله‌اش. */
footer li{list-style:none;font-size:13.5px;margin-bottom:2px;color:#B79EAB}
footer li a{display:inline-block;padding-block:7px;min-height:34px}
footer .logo b{color:#fff}
.f-bottom{border-top:1px solid rgba(255,255,255,.12);margin-top:36px;padding-top:18px;font-size:12.5px;color:#9C8492;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}
.f-bottom button,.f-bottom a{color:#9C8492;font-size:12.5px;text-decoration:underline}

/* ===== overlays, drawer, sheets ===== */
.overlay{position:fixed;inset:0;background:rgba(26,7,19,.5);opacity:0;visibility:hidden;transition:.25s;z-index:90}
.overlay.open{opacity:1;visibility:visible}
.drawer{position:fixed;top:0;right:0;height:100%;width:min(410px,93vw);background:var(--card);z-index:100;display:flex;flex-direction:column;transform:translateX(105%);transition:transform .3s ease;box-shadow:-10px 0 44px rgba(26,7,19,.2)}
.drawer.open{transform:translateX(0)}
.d-head{display:flex;justify-content:space-between;align-items:center;padding:19px 22px;border-bottom:1px solid var(--line)}
.d-head h3{font-size:17px;font-weight:800}
.d-body{flex:1;overflow-y:auto;padding:6px 22px}
.line{display:flex;gap:12px;align-items:center;padding:14px 0;border-bottom:1px solid var(--line)}
.line .sq{width:48px;height:48px;border-radius:12px;flex:none;object-fit:cover;background:var(--red-2)}
.line h4{font-size:13.5px;font-weight:700;line-height:1.5}
.line .p{font-size:12.5px;color:var(--body)}
.qty{display:flex;align-items:center;gap:8px;margin-inline-start:auto}
.qty button{width:27px;height:27px;border:1px solid var(--line);border-radius:9px;font-size:15px}
.d-foot{padding:18px 22px;border-top:1px solid var(--line);background:var(--soft)}
.total{display:flex;justify-content:space-between;font-weight:800;margin-bottom:12px}
.checkout{width:100%;background:var(--red);color:#fff;padding:15px;border-radius:14px;font-weight:700;box-shadow:var(--glow)}
.note{font-size:11.5px;color:var(--body);text-align:center;margin-top:9px}
/* ۱۲ در ۲۴ پیکسل بود؛ روی گوشی زدنش شانسی می‌شد. حالا ۴۰ در ۴۰ است
   ولی چون خودِ علامت همان اندازه مانده، ظاهرش عوض نشده. */
.close-x{font-size:24px;color:var(--body);line-height:1;
  width:40px;height:40px;display:inline-grid;place-items:center;
  border-radius:11px;margin:-8px;flex:none}
.close-x:hover{background:var(--soft)}

.sheet{position:fixed;inset:0;background:rgba(26,7,19,.55);z-index:110;display:none;justify-content:center;align-items:flex-start;padding:22px;overflow-y:auto}
.sheet.open{display:flex}
.sheet-in{background:var(--card);border-radius:24px;width:min(760px,100%);margin:auto;overflow:hidden}
.sheet-head{display:flex;justify-content:space-between;align-items:center;padding:20px 24px;border-bottom:1px solid var(--line);position:sticky;top:0;background:var(--card);z-index:3}
.sheet-head h3{font-size:19px;font-weight:800}
.sheet-body{padding:22px 24px 26px}
.steps{display:flex;gap:8px;margin-bottom:20px}
.steps i{flex:1;height:5px;border-radius:99px;background:var(--line)}
.steps i.on{background:var(--red)}
label{display:block;font-size:12.5px;color:var(--body);margin:12px 0 5px;font-weight:600}
input,select,textarea{width:100%;border:1px solid var(--line);background:var(--card);border-radius:12px;padding:11px 13px;font-size:14px;color:var(--ink)}
input:focus,select:focus,textarea:focus{border-color:var(--red);outline:none}
textarea{resize:vertical;min-height:74px;line-height:1.7}
.f2{display:grid;grid-template-columns:1fr 1fr;gap:0 16px}
.f2 .full{grid-column:1/-1}
.hint{font-size:11.5px;color:var(--body);margin-top:6px;line-height:1.7}
.err{color:#D1163C;font-size:12.5px;margin-top:6px;display:none}
.err.show{display:block}
#map{height:230px;border-radius:16px;margin-top:8px;border:1px solid var(--line);z-index:1}
.geo{display:flex;gap:8px;margin-top:9px;flex-wrap:wrap}
.geo button{font-size:12.5px;font-weight:600;padding:8px 14px;border-radius:11px;border:1px solid var(--line);background:var(--card)}
.pays{display:grid;gap:10px;margin:6px 0 4px}
.paid-badge{font-size:11.5px;font-weight:700;padding:4px 11px;border-radius:8px;background:#DCFCE7;color:#166534}
.unpaid-badge{font-size:11.5px;font-weight:700;padding:4px 11px;border-radius:8px;background:#FEF3C7;color:#92400E}
.ships{display:grid;gap:10px;margin-top:6px}
.ship{display:flex;align-items:center;gap:13px;border:1.5px solid var(--line);border-radius:16px;padding:13px 15px;cursor:pointer;transition:.15s}
.ship:hover{border-color:var(--red)}
.ship.on{border-color:var(--red);background:var(--red-2)}
.ship .ic2{width:40px;height:40px;border-radius:12px;background:var(--soft);display:grid;place-items:center;flex:none;font-size:19px}
.ship b{font-size:14px;display:block}
.ship small{font-size:12px;color:var(--body)}
.ship .cost{margin-inline-start:auto;font-weight:800;font-size:14px;white-space:nowrap}
.sum{background:var(--soft);border-radius:16px;padding:16px 18px;margin-top:18px}
.sum div{display:flex;justify-content:space-between;font-size:13.5px;color:var(--body);margin-bottom:7px}
.sum div.big{font-size:17px;font-weight:800;color:var(--ink);border-top:1px solid var(--line);padding-top:11px;margin-top:11px}
.ok-box{text-align:center;padding:20px 10px}
.ok-box .tick{width:74px;height:74px;border-radius:99px;background:#DCFCE7;color:#16A34A;display:grid;place-items:center;margin:0 auto 16px;font-size:34px}
.stars{display:flex;gap:6px;justify-content:center;margin:12px 0}
.stars button{font-size:27px;color:var(--line);line-height:1}
.stars button.on{color:var(--gold)}

/* ===== assistant ===== */
.fab{position:fixed;bottom:22px;inset-inline-start:22px;z-index:85;background:var(--dark);color:#fff;border-radius:999px;padding:13px 20px;font-weight:700;font-size:14px;display:flex;align-items:center;gap:9px;box-shadow:0 12px 30px rgba(26,7,19,.3)}
.fab .dot{width:8px;height:8px;border-radius:99px;background:#4ADE80}
.fab-ic{display:none}
.chat{position:fixed;bottom:22px;inset-inline-start:22px;width:min(390px,92vw);height:min(560px,80vh);background:var(--card);border-radius:22px;z-index:120;display:none;flex-direction:column;overflow:hidden;box-shadow:0 22px 60px rgba(26,7,19,.32)}
.chat.open{display:flex}
.chat-head{background:var(--dark);color:#fff;padding:15px 18px;display:flex;align-items:center;gap:11px}
.chat-head b{font-size:15px}
.chat-head small{font-size:11.5px;opacity:.7;display:block}
.chat-body{flex:1;overflow-y:auto;padding:16px;background:var(--soft);display:flex;flex-direction:column;gap:11px}
.msg{max-width:86%;padding:11px 14px;border-radius:16px;font-size:13.5px;line-height:1.8}
.msg.bot{background:var(--card);border:1px solid var(--line);align-self:flex-start;border-bottom-right-radius:5px}
.msg.me{background:var(--red);color:#fff;align-self:flex-end;border-bottom-left-radius:5px}
.chips{display:flex;flex-wrap:wrap;gap:7px}
.chips button{font-size:12.5px;font-weight:600;background:var(--card);border:1px solid var(--line);border-radius:11px;padding:7px 13px;color:var(--red)}
.chat-foot{display:flex;gap:8px;padding:12px;border-top:1px solid var(--line)}
.chat-foot input{border-radius:12px}
.chat-foot button{background:var(--red);color:#fff;border-radius:12px;padding:0 18px;font-weight:700}

/* ===== admin ===== */
.panel{position:fixed;inset:0;background:var(--soft);z-index:130;display:none;flex-direction:column}
.panel.open{display:flex}
.p-head{display:flex;align-items:center;gap:9px;padding:13px 20px;border-bottom:1px solid var(--line);background:var(--card);flex-wrap:wrap}
.p-head h3{font-size:16px;font-weight:800;margin-inline-end:auto}
.p-head button{font-size:13px;font-weight:600;padding:9px 15px;border-radius:11px;border:1px solid var(--line);background:var(--card)}
.p-head .primary{background:var(--red);color:#fff;border-color:var(--red)}
.tabs2{display:flex;gap:7px;padding:12px 20px 0;background:var(--card);border-bottom:1px solid var(--line);overflow-x:auto}
.tabs2 button{font-size:13.5px;font-weight:600;padding:11px 17px;border-radius:11px 11px 0 0;color:var(--body);white-space:nowrap}
.tabs2 button.on{background:var(--soft);color:var(--red);font-weight:700;box-shadow:inset 0 -3px 0 var(--red)}
.p-body{flex:1;overflow-y:auto;padding:22px 20px}
.p-inner{max-width:1080px;margin:0 auto}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:11px;margin-bottom:20px}
.stat{background:var(--card);border:1px solid var(--line);border-radius:15px;padding:14px 17px;font-size:12.5px;color:var(--body)}
.stat b{display:block;font-size:21px;color:var(--ink);font-weight:800}
.stat i{font-style:normal;font-size:11.5px;color:var(--red);font-weight:700}
.rep{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:19px;margin-bottom:16px}
.rep h4{font-size:15px;font-weight:800;margin-bottom:14px}
.brow{display:flex;align-items:center;gap:11px;margin-bottom:10px;font-size:13px}
.brow span:first-child{width:98px;flex:none;color:var(--body)}
.btrack{flex:1;height:9px;background:var(--soft);border-radius:99px;overflow:hidden}
.bfill{height:100%;border-radius:99px;background:var(--red)}
.brow b{width:100px;text-align:left;flex:none;font-size:12.5px}
.spark{display:flex;align-items:flex-end;gap:6px;height:120px}
.spark div{flex:1;background:linear-gradient(180deg,var(--red),#FF5C8F);border-radius:7px 7px 0 0;min-height:3px;position:relative}
.spark span{position:absolute;bottom:-22px;right:0;left:0;text-align:center;font-size:10.5px;color:var(--body)}
table{width:100%;border-collapse:collapse;background:var(--card);border:1px solid var(--line);border-radius:16px;overflow:hidden}
th,td{padding:11px 12px;text-align:right;font-size:13px;border-bottom:1px solid var(--line);vertical-align:middle}
th{background:var(--red-2);color:var(--red);font-weight:700;font-size:12.5px}
tr:last-child td{border-bottom:none}
/* زمینهٔ قاب عکس در هر دو تم سفید بماند — در تم شب قرمزِ تیره بود و هر
   عکسِ پس‌زمینه‌شفافی سیاه دیده می‌شد. */
td img,td .ph{width:42px;height:42px;border-radius:11px;object-fit:contain;background:#fff}
.mini{font-size:12px;font-weight:600;padding:6px 12px;border-radius:10px;border:1px solid var(--line);background:var(--card)}
.mini.del{color:#D1163C;border-color:#F6D3DA}
.box{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:22px;margin-bottom:18px}
.box h3{font-size:17px;font-weight:800;margin-bottom:6px}
.box .sub{font-size:13px;color:var(--body);margin-bottom:14px}
/* در حالت مدیر، همه‌چیزِ فروشگاه پنهان می‌شود جز خودِ پنل و پنجرهٔ ورود.
   قبلاً بخش‌ها یکی‌یکی اسم برده می‌شدند و هر بخش تازه‌ای که اضافه می‌شد
   از قلم می‌افتاد — مجله همین‌طور پشت پنجرهٔ ورود دیده می‌شد. */
body.admin-mode>:not(#panel):not(#loginModal):not(#toast):not(script):not(style):not(template)
  {display:none!important}
body.admin-mode{background:var(--dark)}
.admin-brand{text-align:center;margin-bottom:20px}
.admin-brand svg{width:auto;height:64px;margin:0 auto 12px;display:block}
.admin-brand b{font-size:19px;font-weight:800;display:block}
.admin-brand span{font-size:12.5px;color:var(--body)}

/* جستجو */
.search{position:relative;flex:1;max-width:230px}
.search input{background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.16);color:#fff;
  border-radius:13px;padding:11px 40px 11px 14px;font-size:13.5px}
.search input::placeholder{color:#B79EAB}
.search svg{position:absolute;top:50%;right:13px;transform:translateY(-50%);width:17px;height:17px;color:#B79EAB}
.sres{position:absolute;top:calc(100% + 8px);right:0;left:0;background:var(--card);border-radius:16px;
  box-shadow:var(--shadow);padding:7px;max-height:60vh;overflow-y:auto;display:none;z-index:90}
.sres.open{display:block}
.sres a{display:flex;gap:10px;align-items:center;padding:8px 10px;border-radius:11px;color:var(--ink)}
.sres a:hover{background:var(--soft)}
.sres img,.sres .sq2{width:38px;height:38px;border-radius:9px;object-fit:cover;background:var(--red-2);flex:none}
.sres b{font-size:13px;font-weight:700;display:block;line-height:1.5}
.sres small{font-size:11.5px;color:var(--body)}

/* صفحه محصول */
.pd{display:grid;grid-template-columns:1fr 1.15fr;gap:26px}
.pd-img{aspect-ratio:1;border-radius:20px;display:grid;place-items:center;overflow:hidden;background:var(--tint)}
.pd-img img{width:100%;height:100%;object-fit:contain}
.pd-img svg{width:62%}
.pd h2{font-size:23px;font-weight:800;line-height:1.5;margin:4px 0 6px}
/* جدول مشخصات.

   قبلاً هر سطر یک flex با justify-content:space-between بود. سه ایراد
   داشت که روی گوشی خودشان را نشان می‌دادند:

   ۱ برچسب و مقدار هیچ فاصلهٔ تضمین‌شده‌ای نداشتند، پس وقتی مقدار بلند
     بود می‌چسبیدند و «روان‌کننده» و «سیلیکونی…» یک کلمه خوانده می‌شدند.
   ۲ مقدارِ دوخطی وسطِ سطر می‌افتاد، نه هم‌تراز بقیه.
   ۳ چون هر سطر عرض خودش را داشت، برچسب‌ها در یک ستون نمی‌نشستند و چشم
     خط عمودی‌ای برای دنبال کردن نداشت.

   حالا خودِ .spec شبکه است و سطرها display:contents، پس ستون برچسب
   برای همهٔ سطرها یک عرض دارد. خط جداکننده روی هر دو خانه می‌نشیند تا
   مثل قبل تمام عرض را بگیرد. */
.spec{width:100%;margin-top:14px;border:1px solid var(--line);border-radius:14px;overflow:hidden;
  display:grid;grid-template-columns:auto minmax(0,1fr);font-size:13px}
.spec div{display:contents}
.spec span{padding:11px 0;border-bottom:1px solid var(--line);line-height:1.75}
.spec div:last-child span{border-bottom:none}
.spec span:first-child{color:var(--body);white-space:nowrap;padding-inline:14px 12px}
.spec span:last-child{font-weight:600;text-align:end;padding-inline:0 14px}
.stockbar{font-size:12.5px;font-weight:700;margin-top:10px}

/* مجله */
.blog{background:var(--soft);padding:64px 0}
.arts{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-top:22px}
.art{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:20px;cursor:pointer;transition:.2s}
.art:hover{transform:translateY(-3px);box-shadow:var(--shadow)}
.art h3{font-size:16px;font-weight:800;line-height:1.6}
.art p{font-size:13px;color:var(--body);line-height:1.8;margin-top:8px}
.art span{font-size:12px;color:var(--red);font-weight:700;display:inline-block;margin-top:12px}
.doc{font-size:14.5px;line-height:2.1;color:var(--ink)}
.doc h2{font-size:19px;font-weight:800;margin:22px 0 8px}
.doc p{margin-bottom:12px;color:#43323C}
.doc ul{margin:0 18px 14px}
.doc li{margin-bottom:7px;color:#43323C}
.doc blockquote{border-inline-start:3px solid var(--red);background:var(--soft);padding:12px 16px;
  border-radius:0 12px 12px 0;margin:14px 0;font-size:13.5px}

/* اعتماد و وضعیت */
.badges{display:flex;gap:12px;flex-wrap:wrap;justify-content:center;margin-top:26px}
.badge2{background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.14);border-radius:14px;
  padding:12px 16px;display:flex;align-items:center;gap:9px;font-size:12px;color:#CFC5DC;min-width:120px}
.badge2 b{display:block;color:#fff;font-size:12.5px}
.status{font-size:11.5px;font-weight:700;padding:4px 11px;border-radius:8px}
.st-new{background:#FEF3C7;color:#92400E}
.st-prep{background:#DBEAFE;color:#1E40AF}
.st-way{background:#EDE9FE;color:#5B21B6}
.st-done{background:#DCFCE7;color:#166534}
.st-cancel{background:#FEE2E2;color:#991B1B}
.mode{font-size:11.5px;font-weight:700;padding:5px 11px;border-radius:8px}
.mode.on2{background:#DCFCE7;color:#166534}
.mode.off2{background:#FEF3C7;color:#92400E}
.otp{display:flex;gap:9px;direction:ltr;justify-content:center;margin-top:6px}
.otp input{width:52px;height:60px;text-align:center;font-size:24px;font-weight:800;padding:0;
  border-radius:14px;border:1.5px solid var(--line);font-variant-numeric:tabular-nums}
.otp input:focus{border-color:var(--red);box-shadow:0 0 0 4px rgba(224,22,75,.12)}
.demo{background:#FFF8E5;border:1px dashed #E8B93B;border-radius:14px;padding:12px 14px;margin-top:14px;
  font-size:12.5px;line-height:1.9;color:#7A5B10}
.demo b{font-size:19px;letter-spacing:5px;color:#1A0713;display:block;margin-top:4px;direction:ltr}
.link{color:var(--red);font-weight:700;font-size:13px;background:none}
.link[disabled]{color:var(--body);font-weight:600;cursor:default}
.acct{display:flex;align-items:center;gap:11px;background:var(--soft);border-radius:16px;padding:14px 16px;margin-bottom:14px}
.acct .av{width:44px;height:44px;border-radius:14px;background:var(--red);color:#fff;display:grid;place-items:center;font-weight:800;font-size:17px;flex:none}
.acct b{display:block;font-size:14.5px}
.acct small{font-size:12.5px;color:var(--body);direction:ltr;display:block;text-align:right}
.ordcard{border:1px solid var(--line);border-radius:16px;padding:14px 16px;margin-bottom:10px}
.ordcard .top{display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px}
.ordcard .st{font-size:11.5px;font-weight:700;color:#166534;background:#DCFCE7;padding:3px 10px;border-radius:8px}
.modal{position:fixed;inset:0;background:rgba(26,7,19,.55);z-index:140;display:none;place-items:center;padding:20px;overflow-y:auto}
.modal.open{display:grid}
.modal .box{width:min(410px,100%);border-radius:22px;padding:28px;margin:auto}
.mrow{display:flex;align-items:center;gap:10px;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:11px 13px;margin-bottom:9px}
.mrow input{border:none;padding:6px 8px;background:var(--soft);border-radius:9px}
.mrow .mv{display:flex;gap:5px}
.mrow .mv button{width:30px;height:30px;border:1px solid var(--line);border-radius:9px;font-size:14px}
.subrow{margin-inline-start:26px;border-inline-start:2px solid var(--line);padding-inline-start:12px}
.preview{width:160px;aspect-ratio:1/1;border-radius:14px;object-fit:contain;background:#fff;margin-top:10px}
.toast{position:fixed;bottom:22px;inset-inline-end:22px;background:var(--dark);color:#fff;padding:13px 21px;border-radius:13px;font-size:14px;z-index:200;opacity:0;transform:translateY(10px);transition:.25s;pointer-events:none}
.toast.show{opacity:1;transform:none}

.ask-btn{display:flex;align-items:center;gap:9px;background:rgba(255,255,255,.09);
  border:1px solid rgba(255,255,255,.16);border-radius:12px;padding:11px 14px;margin-bottom:9px;
  color:#F0DDE4;font-size:14px;font-weight:600;transition:.16s;text-decoration:none}
.ask-btn:hover{background:rgba(255,255,255,.16);transform:translateX(-3px)}
.ask-btn svg{width:19px;height:19px;flex:none}
.ask-btn small{display:block;font-weight:400;font-size:11.5px;opacity:.65;margin-top:1px}
footer #fContact ul{margin-top:4px}

.typing{display:inline-flex;gap:4px;align-items:center;padding:2px 0}
.typing i{width:6px;height:6px;border-radius:50%;background:var(--red);opacity:.35;
  animation:typing 1.1s infinite ease-in-out}
.typing i:nth-child(2){animation-delay:.16s}.typing i:nth-child(3){animation-delay:.32s}
@keyframes typing{0%,60%,100%{opacity:.3;transform:translateY(0)}30%{opacity:1;transform:translateY(-3px)}}

/* ===== منوی پایین صفحه — فقط روی گوشی =====
   بیشترِ خریدها با گوشی است و سبد و حساب و دسته‌بندی همه بالای صفحه بودند،
   جایی که با یک دست به‌سختی می‌شود بهشان رسید. حالا پایین‌اند، جایی که شست
   می‌رسد — مثل اپ فروشگاه‌ها. */
.tabbar{display:none}
.catsheet{display:none}
@media(max-width:1040px){
  .tabbar{display:grid;grid-template-columns:repeat(4,1fr);
    margin:0;gap:0;overflow:visible;
    position:fixed;inset-inline:0;bottom:0;z-index:80;
    background:var(--card);border-top:1px solid var(--line);
    padding-bottom:env(safe-area-inset-bottom);
    box-shadow:0 -5px 22px rgba(26,7,19,.09)}
  .tb{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;
    padding:8px 2px 7px;min-height:56px;position:relative;
    font-size:11px;font-weight:700;color:var(--body);transition:color .15s}
  .tb svg{width:23px;height:23px}
  .tb.on{color:var(--red)}
  .tb-badge{position:absolute;top:3px;inset-inline-start:calc(50% - 25px);
    min-width:18px;height:18px;padding:0 4px;border-radius:6px;
    background:var(--red);color:#fff;font-size:10px;font-weight:800;font-style:normal;
    display:grid;place-items:center}
  .tb-badge[hidden]{display:none}
  body.admin-mode .tabbar{display:none}
  /* جا برای منوی پایین، وگرنه ته صفحه زیرش پنهان می‌ماند */
  body{padding-bottom:calc(57px + env(safe-area-inset-bottom))}
  .fab{bottom:calc(69px + env(safe-area-inset-bottom));
    inset-inline-start:auto;inset-inline-end:14px;
    width:52px;height:52px;padding:0;border-radius:50%;justify-content:center;gap:0;
    background:var(--red);box-shadow:0 8px 22px rgba(226,29,72,.36)}
  .fab .fab-tx{display:none}
  .fab-ic{display:block;width:24px;height:24px}
  .fab .dot{position:absolute;top:3px;inset-inline-end:3px;width:9px;height:9px;
    border:2px solid var(--card);box-sizing:content-box}
  .chat{inset-inline-start:auto;inset-inline-end:14px;
    bottom:calc(69px + env(safe-area-inset-bottom))}
  .toast{bottom:calc(70px + env(safe-area-inset-bottom))}
  .quiet-note{bottom:calc(131px + env(safe-area-inset-bottom));
    inset-inline:14px;max-width:none;text-align:center}

  /* دسته‌بندی‌ها از پایین بالا می‌آیند، درست کنار دکمه‌ای که بازشان می‌کند.
     منوی بالای صفحه روی گوشی کنار گذاشته شده و جایش را به این داده. */
  .catsheet{display:block;position:fixed;inset:0;z-index:79;
    visibility:hidden;transition:visibility .28s}
  .catsheet.open{visibility:visible}
  .catsheet::before{content:'';position:absolute;inset:0;
    background:rgba(26,7,19,.45);opacity:0;transition:opacity .28s}
  .catsheet.open::before{opacity:1}
  .cs-in{position:absolute;inset-inline:0;bottom:calc(57px + env(safe-area-inset-bottom));
    background:var(--card);border-radius:22px 22px 0 0;padding:8px 14px 16px;
    max-height:70vh;overflow-y:auto;transform:translateY(102%);
    transition:transform .28s ease;box-shadow:0 -16px 44px rgba(26,7,19,.26)}
  .catsheet.open .cs-in{transform:none}
  .catsheet.open ~ .fab{opacity:0;visibility:hidden;pointer-events:none}
  .fab{transition:opacity .2s,visibility .2s}
  .cs-grab{width:42px;height:4px;border-radius:99px;background:var(--line);margin:2px auto 10px}
  .cs-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:2px}
  .cs-head h3{font-size:16px;font-weight:800}
  .cs-group{border-top:1px solid var(--line)}
  .cs-group:first-child{border-top:0}
  .cs-main{display:block;padding:13px 4px 11px;font-size:15px;font-weight:700;color:var(--ink)}
  .cs-kids{display:flex;flex-wrap:wrap;gap:7px;padding:0 4px 12px}
  .cs-kids a{background:var(--soft);border:1px solid var(--line);border-radius:10px;
    padding:8px 12px;font-size:13px;font-weight:600;color:var(--body)}
  .cs-kids a:active{background:var(--red-2);color:var(--red)}
}

/* ===== responsive ===== */
@media(max-width:1120px){ .card{flex:0 0 calc((100% - 3*16px)/4)}
  nav{gap:0;margin-inline-start:20px} .nav-item>a{padding:9px 11px;font-size:14px} }
@media(max-width:1040px){
  .bar{grid-template-columns:auto 1fr;height:74px}
  /* منو، سبد و حساب رفته‌اند به نوار پایین؛ هدر فقط لوگو و جست‌وجو می‌ماند
     تا یک‌سوم صفحهٔ گوشی را نخورد. */
  nav{display:none}
  #burger,#acctBtn,#openCart{display:none}
  /* دسته‌بندی‌ها روی گوشی در برگهٔ پایین باز می‌شوند و تا وقتی خودِ کاربر
     بازشان نکند دیده نمی‌شوند، پس محو کردنشان چیزی را پنهان نمی‌کند. */
  html.quiet .cs-main, html.quiet .cs-kids a{filter:none}
  .head-act{grid-column:2;justify-self:end}
  .hero{padding:44px 0 62px}
  .hero-grid{grid-template-columns:1fr;gap:30px}
  .journey{margin:0 auto;max-width:340px}
  .card{flex:0 0 calc((100% - 2*16px)/3)}
  .trust{grid-template-columns:1fr 1fr;margin-top:24px;gap:11px}
  .trust>div{padding:15px}
  .faq-grid,.f-grid,.f2{grid-template-columns:1fr}
  .arts{grid-template-columns:1fr 1fr}
}
@media(max-width:640px){
  html{scroll-padding-top:118px}

  /* ---- صفحهٔ کالا در گوشی ----
     .pd تا امروز در هیچ نقطهٔ شکستی تک‌ستونی نمی‌شد و همان «1fr 1.15fr»
     را تا عرض ۳۲۰ هم نگه می‌داشت. یعنی روی گوشی، عکس یک مربع کوچک
     می‌شد و نام کالا و قیمت و جدول مشخصات و دکمهٔ خرید همه در ستونی
     به عرض ۱۶۹ پیکسل جمع می‌شدند: تیتر دوخطی، قیمت قبلی ریز و درهم،
     و در جدول مشخصات برچسب و مقدار به هم می‌چسبیدند
     («روان‌کنندهسیلیکونی…»). اندازه‌گیری شد، حدس نیست. */
  .pd{grid-template-columns:1fr;gap:18px}
  /* عکسِ مربعِ تمام‌عرض روی گوشی ۳۵۸ پیکسل ارتفاع می‌گرفت و قیمت و
     دکمهٔ خرید را می‌راند زیر خط دید. */
  .pd-img{aspect-ratio:auto;height:215px}
  .pd h2{font-size:21px;line-height:1.45}
  /* قاعده‌های .old و .save پایین‌تر برای کارت‌های فهرست تنظیم شده‌اند —
     آنجا جا تنگ است و قیمت قبلی باید برود سطر خودش. ولی بی‌دامنه‌اند و
     به صفحهٔ کالا هم می‌رسیدند؛ آنجا حالا تمام‌عرض است و هر سه کنار هم
     جا می‌شوند. */
  .pd .old{display:inline;font-size:13px;margin-inline-start:9px;margin-top:0}
  .pd .save{font-size:12.5px}

  /* ---- صفحهٔ اول در گوشی ----
     تنها تیتر و نمودار مسیر سفارش ۱۰۲۱ پیکسل بود و اولین کالا در ۱۶۹۶
     پیکسل می‌آمد — یعنی بازدیدکننده باید دو صفحهٔ کامل پایین می‌رفت تا
     چیزی برای خریدن ببیند. پیام همان است، فقط جمع‌وجورتر. */
  .hero{padding:20px 0 46px}
  /* min-width:0 لازم است: بدون آن، نوارِ دسته‌بندی که از عرض صفحه
     پهن‌تر است ستون را کِش می‌دهد و کلِ صفحه از لبه بیرون می‌زند. */
  .hero-grid{gap:0}
  .hero-grid>div{min-width:0}
  .hero h1{font-size:27px;line-height:1.3;letter-spacing:-.7px;margin-top:13px}
  .hero p{margin-top:10px;font-size:14.5px;line-height:1.8;
    display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}
  .pill{padding:6px 13px;font-size:12px}
  /* دو دکمه با دو عرض مختلف زیر هم می‌شکستند و ناجور بود */
  .hero-actions{margin-top:18px;gap:9px;flex-direction:column;align-items:stretch}
  .hero-actions>*{width:100%;text-align:center;padding:14px 18px;font-size:14.5px}
  /* نمودار مسیر سفارش ۴۷۰ پیکسل از صفحهٔ اول را می‌گرفت و همان چهار قولی
     را می‌داد که کارت‌های بلافاصله زیرش می‌دهند. در گوشی برداشته شد. */
  .hero-grid>div:last-child{display:none}

  /* نوار دسته‌بندی، همان‌جا زیر دکمه‌ها */
  .hchips{display:flex;gap:8px;margin-top:16px;overflow-x:auto;padding-bottom:5px;
    scrollbar-width:none;-webkit-overflow-scrolling:touch}
  .hchips::-webkit-scrollbar{display:none}
  .hchips a{flex:none;white-space:nowrap;font-size:12.5px;font-weight:700;color:#fff;
    padding:9px 15px;border-radius:999px;border:1px solid rgba(255,255,255,.18);
    background:linear-gradient(180deg,rgba(255,255,255,.14),rgba(255,255,255,.05))}
  .hchips a::before{content:'';display:inline-block;width:7px;height:7px;border-radius:50%;
    background:var(--cc,#E0164B);margin-inline-end:7px;vertical-align:middle;
    box-shadow:0 0 9px var(--cc,#E0164B)}
  /* جلوگیری از زوم خودکار iOS هنگام تایپ */
  input,select,textarea{font-size:16px}
  .modal{padding:16px;align-items:flex-start}
  .modal .box{padding:24px 20px;border-radius:20px}
  .p-head{padding:11px 14px;gap:7px}
  .p-head h3{width:100%;margin-bottom:4px}
  .p-head button{flex:1;min-width:calc(50% - 4px);padding:10px 8px;font-size:12.5px}
  .p-body{padding:16px 14px}
  /* قبلاً هر کارت ۷۸٪ عرض گوشی بود و فقط عکسش نصف صفحه را می‌گرفت — یعنی
     در هر نگاه یک کالا. حالا دو کالا در هر نگاه دیده می‌شود و سرکِ سومی هم
     پیداست تا معلوم باشد ردیف ادامه دارد. */
  .rail{gap:11px;padding:4px 2px 11px}
  .card{flex:0 0 calc(50% - 18px);border-radius:15px}
  .body{padding:10px 11px 12px}
  .brand{font-size:10.5px}
  /* نام یک‌خطی و دوخطی کنار هم، دکمه‌ها را ناهم‌تراز می‌کرد. */
  .card h3{font-size:13px;line-height:1.55;margin-top:1px;min-height:calc(2 * 1.55em);
    display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
  /* توضیح کالا روی گوشی جا نمی‌شود و بلندترین بخش کارت بود؛ متن کاملش در
     صفحهٔ خود کالاست. */
  .desc{display:none}
  .price{font-size:14.5px}
  .old,.save{font-size:10.5px}
  /* قیمت قبلی کنار قیمت جا نمی‌شد و فقط یک خط‌تیره از آن پیدا بود؛
     می‌رود سطر خودش. */
  .old{display:block;margin-inline-start:0;margin-top:2px}
  .stockline{font-size:10.5px;margin-top:6px}
  .soldout{font-size:11px;padding:5px 0}
  .add{margin-top:9px;padding:8px;font-size:12.5px;border-radius:10px}
  .tag,.off{font-size:10px;padding:3px 7px;border-radius:7px;top:7px}
  .tag{inset-inline-end:7px} .off{inset-inline-start:7px}
  .rank{width:23px;height:23px;font-size:11px;border-radius:8px;top:7px;inset-inline-start:7px}
  .cat{margin-bottom:36px}
  .cat-head h2{font-size:21px}
  /* چهار کارتِ تمام‌عرض زیر هم، ۳۳۴ پیکسل می‌گرفت و صفحه را کِش می‌داد.
     دو در دو، با نشان بالای متن، هم کوتاه‌تر است هم مرتب‌تر. */
  .trust{grid-template-columns:1fr 1fr;gap:9px;margin-top:-26px}
  .trust>div{padding:13px 12px;border-radius:16px;
    flex-direction:column;align-items:flex-start;gap:9px}
  .trust .ic{width:34px;height:34px;border-radius:11px}
  .trust .ic svg{width:17px;height:17px}
  .trust h4{font-size:13px;margin-bottom:2px}
  .trust p{font-size:11.5px;line-height:1.65}
  /* شمارنده با margin-inline-start:auto کنارِ تیتر می‌ایستاد و در گوشی
     وسطِ هوا شناور به نظر می‌رسید. می‌رود سطر خودش، زیر تیتر. */
  .cat-head{gap:9px} .rail-nav{display:none}
  /* کنار تیتر جا نمی‌شود؛ می‌رود سطر خودش و تمام عرض را می‌گیرد */
  .cat-all{margin-inline-start:0;flex:1 0 100%;justify-content:center;padding:11px}
  .cat-head .timer{margin-inline-start:0;order:9;flex:1 0 100%;
    justify-content:center;padding:8px 13px;font-size:13.5px}
  /* دکمهٔ خرید صورتیِ کم‌رنگ روی سفید بود و اصلاً به چشم نمی‌آمد؛
     روی گوشی مهم‌ترین دکمهٔ صفحه همین است. */
  .add{background:var(--acc);color:#fff;font-weight:800}
  .add.on{background:#166534;color:#fff}
  .arts{grid-template-columns:1fr;gap:12px}
  .art{padding:16px;border-radius:16px}
  .band{padding:20px 15px 14px;border-radius:22px}
  .band + .cat{margin-top:38px}
  .sheet{padding:0} .sheet-in{border-radius:0;min-height:100%}

  .chat{inset:0;width:100%;height:100%;border-radius:0}
  table{display:block;overflow-x:auto;white-space:nowrap}
  /* ---- هدر در گوشی: جا شدن بدون شکستن صفحه ---- */
  .logo svg{width:auto;height:40px} .logo b{font-size:19px} .logo em{display:none}
  .bar{height:auto;padding-block:10px;gap:8px 10px;align-items:center}
  .head-act{flex-wrap:wrap;gap:6px}
  .icon-btn{width:38px;height:38px;border-radius:11px}
  .icon-btn svg{width:18px;height:18px}
  .cart-btn{padding:9px 13px;font-size:13px;gap:7px}
  .cart-btn .count{min-width:19px;height:19px;font-size:11px}
  /* جستجو می‌رود به سطر بعد و تمام عرض را می‌گیرد */
  .search{order:9;flex:1 0 100%;max-width:none}
}
/* ---- گوشی‌های خیلی کوچک ---- */
@media(max-width:380px){
  .logo svg{width:auto;height:35px} .logo b{font-size:17px}
  .bar{gap:6px 7px}
  .head-act{gap:5px}
  .icon-btn{width:35px;height:35px;border-radius:10px}
  .cart-btn{padding:8px 11px;font-size:12.5px;gap:6px}
}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<!-- هندسهٔ نشان، یک بار برای همیشه.
     همین شکل در چهار جا می‌آید: هدر، فوتر، و دو پنجرهٔ ورود. تا امروز
     دادهٔ مسیرش (حدود ۱۹ کیلوبایت) در هر چهار جا کامل تکرار شده بود —
     ۷۸ کیلوبایت از صفحه، یعنی نزدیک یک‌چهارمش. رنگ‌ها فرق دارند، پس
     گرادیان‌ها سر جای خودشان ماندند و فقط هندسه مشترک شد. -->
<svg width="0" height="0" aria-hidden="true" focusable="false"
     style="position:absolute;overflow:hidden"><defs>
<path id="lgP1" d="M96 8h-1.2l-1 .3-.8.4-.8.4-.8.4-.8.4-.8.5-.7.4-.8.5-.7.5-.7.5-.7.5-.7.5-.7.5-.7.6-.7.5-.7.5-.7.6-.7.5-.6.6-.7.5-.7.6-.6.6-.7.6-.6.5-.7.6-.6.6-.6.6-.7.6-.6.6-.6.6-.6.7-.7.6-.6.6-.6.6-.6.7-.6.6-.6.7-.6.6-.6.7-.6.6-.6.7-.5.7-.6.6-.6.7-.6.7-.5.7-.6.7-.5.7-.6.7-.5.7-.6.7-.5.7-.5.8-.6.7-.5.7-.5.8-.5.7-.5.8-.5.8-.5.7-.5.8-.5.8-.5.8-.4.8-.5.8-.5.8-.4.8-.5.8-.4.8-.4.9-.5.8-.4.8-.4.9-.4.9-.4.8-.4.9-.3.9-.4.9-.4.8-.3.9-.3 1-.4.9-.3.9-.3.9-.3.9-.3 1-.3.9-.2 1-.3.9-.2 1-.3 1-.2 1-.2.9-.2 1-.1 1-.2 1-.2 1-.1 1.1-.1 1-.1 1-.1 1-.1 1.1v1l-.1 1v4.2l.1 1v1.1l.1 1 .1 1.1.1 1 .1 1.1.2 1 .1 1.1.2 1 .2 1.1.2 1 .3 1 .2 1.1.3 1 .2.8.2.9.4 1.1.3 1.1.4 1.2.4 1.1.5 1 .4 1.1.5 1.1.5 1 .5 1 .5 1 .6 1 .6 1 .5.9.6.9.6.9.7.9.6.8.6.9.6.8.7.8.6.8.7.8.6.7.7.8.6.7.7.7.6.7.7.7.7.7.6.6.7.7.6.6.7.6.6.6.7.7.6.6.6.5.7.6.6.6.6.6.6.5.7.6.6.5.6.6.6.5.6.5.6.6.5.5.6.5.6.5.5.5.6.5.5.5.6.5.5.5.5.5.5.5.5.5.5.5.5.5.5.5.4.5.5.4.4.5.5.5.4.5.4.5.4.4.4.5.4.5.4.5.3.5.4.5.3.4.4.5.3.5.3.5.3.5.3.5.3.5.2.5.3.5.3.6.2.5.3.6.2.5.3.6.2.6.2.5.2.6.1.5.2.6.2.5.1.6.2.5.1.6.1.6.1.5.1.6.1.5v.6l.1.6v3.4l-.1.6-.1.6v.6l-.1.6-.2.5-.1.6-.1.6-.2.6-.2.6-.2.6-.2.6-.2.6-.2.6-.3.6-.3.6-.3.6-.3.6-.3.6-.3.6-.4.6-.3.6-.4.6-.4.6-.4.6-.5.6-.4.6-.4.6-.5.6-.5.5-.5.6-.5.6-.5.6-.5.5-.6.6-.5.6-.6.6-.5.5-.6.6-.6.6-.6.6-.6.6-.6.6-.6.6-.6.6-.6.7-.5.7-.5 1.2 1.1.6 1 .1.9.1h1l.9-.1h.9l.9-.1.9-.2.9-.2.9-.2.9-.2.9-.2.9-.3.9-.3.9-.3.8-.3.9-.4.9-.4.8-.4.9-.4.8-.4.9-.5.8-.5.9-.5.8-.5.8-.6.8-.6.8-.6.8-.6.7-.7.8-.7.7-.7.8-.7.7-.7.7-.8.7-.8.6-.8.7-.9.6-.8.6-.9.6-.9.5-.9.5-1 .5-.9.5-1 .5-1 .4-1 .4-1 .4-1.1.3-1 .3-1.1.3-1.1.3-1 .2-1.1.2-1.1.1-1.1.2-1.1.1-1.1.1-1.1v-4.4l-.1-1.1v-1.1l-.2-1.1-.1-1-.1-1.1-.2-1.1-.2-1-.2-1.1-.3-1-.2-1-.3-1.1-.3-1-.3-1.1-.4-1-.4-1-.4-1-.4-1-.4-1-.5-1-.4-1-.5-.9-.5-.9-.5-1-.5-.9-.6-.9-.5-.8-.6-.9-.5-.8-.6-.9-.6-.8-.6-.8-.6-.8-.6-.8-.6-.7-.6-.8-.6-.7-.6-.8-.6-.7-.6-.7-.6-.7-.6-.7-.6-.6-.6-.7-.6-.7-.6-.6-.6-.7-.6-.6-.6-.6-.6-.6-.6-.7-.5-.6-.6-.6-.6-.5-.5-.6-.6-.6-.5-.6-.6-.6-.5-.5-.6-.6-.5-.5-.5-.6-.5-.5-.5-.6-.5-.5-.4-.5-.5-.6-.5-.5-.4-.5-.5-.5-.4-.5-.4-.5-.4-.6-.4-.5-.3-.5-.4-.4-.4-.5-.3-.5-.3-.5-.3-.5-.3-.5-.3-.4-.3-.5-.2-.4-.3-.5-.2-.5-.2-.4-.3-.5-.2-.4-.1-.5-.2-.4-.2-.5-.1-.4-.3-.8-.2-.7-.2-.6-.2-.6-.1-.6-.2-.5-.2-.6-.1-.6-.1-.6-.2-.6-.1-.6-.1-.6-.1-.6-.1-.6-.1-.6-.1-.6v-.6l-.1-.6-.1-.7v-.6l-.1-.6v-2.5l-.1-.7.1-.6v-2l.1-.6v-1.4l.1-.6.1-.7v-.7l.1-.6.1-.7.1-.7.1-.7.1-.6.1-.7.2-.7.1-.7.1-.7.2-.7.1-.7.2-.7.1-.7.2-.7.2-.7.2-.7.2-.7.2-.7.2-.7.2-.7.2-.7.2-.7.2-.7.2-.7.3-.8.2-.7.2-.7.3-.7.2-.7.3-.7.3-.8.2-.7.3-.7.3-.7.2-.7.3-.8.3-.7.3-.7.3-.7.3-.7.3-.8.3-.7.3-.7.3-.7.3-.8.3-.7.4-.7.3-.8.3-.7.3-.7.4-.7.3-.8.3-.7.4-.7.3-.8.4-.7.3-.7.4-.8.3-.7.4-.7.3-.8.4-.7.3-.7.4-.8.3-.7.4-.8.3-.7.4-.8.4-.7.3-.8.4-.7.3-.8.4-.7.4-.8.3-.7.4-.8.3-.8.4-.8.3-.7.4-.8.3-.8.3-.8.4-.8.3-.8.3-.9.2-.8.3-.9.1-1z"/>
<path id="lgP2" d="m96 8-.8.4-.6.6-.7.5-.6.6-.6.5-.6.6-.6.6-.6.6-.6.6-.6.5-.6.6-.6.6-.6.6-.6.6-.5.7-.6.6-.6.6-.5.6-.6.6-.6.6-.5.7-.6.6-.5.6-.6.7-.5.6-.6.6-.5.7-.6.6-.5.7-.5.6-.6.7-.5.6-.5.7-.5.7-.5.6-.6.7-.5.7-.5.7-.5.6-.5.7-.5.7-.5.7-.5.7-.4.7-.5.7-.5.7-.5.7-.4.7-.5.7-.5.7-.4.7-.5.7-.4.8-.5.7-.4.7-.4.7-.5.8-.4.7-.4.8-.4.7-.4.8-.4.7-.4.8-.4.7-.4.8-.4.8-.4.7-.4.8-.3.8-.4.8-.3.8-.4.8-.3.8-.3.8-.4.8-.3.8-.3.8-.3.8-.3.8-.3.8-.2.9-.3.8-.2.8-.3.9-.2.8-.3.8-.2.9-.2.8-.2.9-.2.9-.2.8-.1.9-.2.8-.1.9-.2.9-.1.9-.1.8-.1.9-.1.9-.1.9-.1.9v1.8l-.1.9v2.6l.1.9v.9l.1.9v.9l.1.9.1.9.1.9.1.9.2.9.1.9.2.8.2.9.2.9.2.9.2.8.3.9.2.8.2.8.3.9.3.9.3.9.3.9.4.8.3.9.4.8.4.9.5.8.4.8.5.8.4.8.5.8.5.7.5.8.5.7.5.8.6.7.5.7.6.7.5.7.6.7.6.6.6.7.5.6.6.7.6.6.6.7.6.6.6.6.6.6.6.6.6.6.6.6.6.6.6.6.6.6.6.6.7.5.6.6.6.6.6.5.6.6.6.6.6.6.5.5.6.6.6.6.6.5.6.6.6.6.5.5.6.6.6.6.5.5.6.6.5.6.5.6.6.6.5.6.5.6.5.5.5.7.5.6.5.6.5.6.4.6.5.6.4.7.4.6.4.6.5.7.3.6.4.7.4.6.4.7.3.7.3.7.3.6.3.7.3.7.3.7.3.8.2.7.2.7.3.7.2.8.2.7.1.7.2.8.2.7.1.8.1.7.1.8.1.7v.7l.1.8v3l-.1.7v.8l-.1.7-.1.8-.1.7-.2.8-.1.7-.2.7-.2.8-.3.7-.2.7-.2.7-.3.7-.3.7-.3.7-.4.7-.3.7-.4.7-.4.6-.4.7-.4.7-.4.6-.5.6-.4.7-.5.6-.5.6-.5.6-.5.6-.6.6-.5.5-.6.6-.5.6-.6.5-.6.5-.6.6-.6.5-.7.5-.6.5-.6.5-.7.5-.6.4-.7.5-.7.5-.7.4-.6.5-.7.4-.7.4-.7.4-.7.5-.8.4-.7.4-.7.4-.7.5-.7.5h.9l.8-.2.8-.2.9-.2.8-.3.8-.2.8-.3.8-.3.8-.3.7-.3.8-.4.8-.3.8-.4.7-.4.8-.4.7-.4.8-.5.7-.4.7-.5.8-.5.7-.5.7-.5.7-.5.6-.5.7-.6.7-.6.6-.5.7-.7.6-.6.6-.6.6-.7.6-.6.6-.7.5-.7.6-.7.5-.7.5-.8.5-.7.4-.8.5-.8.4-.8.4-.8.4-.8.4-.8.3-.9.3-.8.3-.9.3-.9.2-.8.3-.9.2-.9.1-.9.2-.9.1-.9.1-.9.1-.9v-.9l.1-1v-2.7l-.1-.9-.1-.9-.1-.9-.1-.9-.1-.9-.2-.9-.2-.9-.2-.9-.2-.8-.2-.9-.2-.9-.3-.8-.3-.9-.3-.9-.3-.8-.3-.9-.4-.8-.3-.8-.4-.9-.4-.8-.4-.8-.5-.8-.4-.8-.4-.7-.5-.8-.5-.7-.5-.8-.5-.7-.5-.8-.5-.7-.5-.7-.6-.7-.5-.7-.6-.7-.5-.7-.6-.6-.5-.7-.6-.6-.6-.7-.6-.6-.5-.7-.6-.6-.6-.6-.6-.6-.6-.6-.6-.7-.6-.6-.6-.6-.6-.6-.6-.5-.6-.6-.6-.6-.5-.6-.6-.6-.6-.6-.6-.6-.6-.5-.6-.6-.6-.6-.5-.6-.6-.6-.6-.5-.5-.6-.6-.6-.5-.6-.6-.6-.5-.6-.5-.5-.6-.6-.5-.6-.5-.6-.5-.6-.5-.6-.5-.6-.5-.6-.4-.6-.5-.7-.4-.6-.5-.6-.4-.6-.4-.7-.4-.6-.4-.6-.3-.7-.4-.6-.3-.7-.4-.6-.3-.7-.3-.7-.3-.6-.2-.7-.3-.7-.2-.7-.2-.7-.3-.8-.2-.8-.2-.7-.2-.7-.2-.8-.2-.7-.1-.7-.2-.8-.2-.7-.1-.8-.1-.7-.1-.8-.1-.8-.1-.7-.1-.8-.1-.7v-.8l-.1-.8v-5.4l.1-.7v-.8l.1-.8.1-.8v-.7l.1-.8.1-.8.1-.8.1-.7.2-.8.1-.8.2-.7.1-.8.2-.8.1-.7.2-.8.2-.8.2-.7.2-.8.2-.8.2-.7.3-.8.2-.8.2-.7.3-.8.2-.7.3-.8.3-.7.3-.8.2-.7.3-.8.3-.7.3-.8.3-.7.3-.8.3-.7.4-.7.3-.8.3-.7.4-.8.3-.7.3-.7.4-.8.4-.7.3-.7.4-.7.3-.8.4-.7.4-.7.4-.7.4-.7.4-.8.3-.7.4-.7.4-.7.4-.7.5-.7.4-.7.4-.7.4-.7.4-.7.4-.7.5-.7.4-.7.4-.7.5-.7.4-.7.4-.7.5-.7.4-.7.5-.7.4-.7.5-.7.4-.7.5-.6.5-.7.4-.7.5-.7.4-.7.5-.7.5-.7.5-.6.4-.7.5-.7.5-.7.4-.7.5-.6.5-.7.5-.7.5-.7.4-.6.5-.7.5-.7.5-.7.4-.7.5-.7.5-.7.4-.7.5-.7z"/>
<path id="lgP3" d="m78 44-.4.2-.4.3-.5.2-.4.3-.4.2-.4.3-.4.2-.4.3-.4.3-.5.2-.4.3-.4.2-.4.3-.4.3-.4.3-.4.2-.4.3-.4.3-.4.3-.4.3-.4.3-.4.3-.3.3-.4.2-.4.3-.4.4-.4.3-.4.3-.4.3-.3.3-.4.3-.4.3-.4.3-.3.4-.4.3-.4.3-.3.4-.4.3-.4.3-.3.4-.2.4-.2.4-.3.4-.2.5-.2.4-.2.4-.2.5-.2.4-.2.4-.2.5-.2.4-.2.4-.2.5-.2.4-.1.5-.2.4-.2.4-.2.5-.2.4-.2.5-.1.4-.2.5-.2.4-.1.5-.2.4-.2.5-.1.4-.2.5-.1.5-.2.4-.1.5-.2.4-.1.5-.2.5-.1.4-.1.5-.2.5-.1.4-.1.5-.2.5-.1.4-.1.5-.1.5-.1.4-.1.5-.1.5-.1.5-.1.5-.1.4-.1.5-.1.5-.1.5-.1.5-.1.4v.5l-.1.5-.1.5v.5l-.1.5v.5l-.1.4v.5l-.1.5v.5l-.1.5V87l-.1.5v2.9l.1.5v1.5l.1.5v1l.1.5v.4l.1.5.1.5v.5l.1.5.1.5v.5l.1.5.1.5.1.4.1.5.1.5.1.5.1.5.2.4.1.5.1.5.2.5.1.4.1.5.2.5.1.4.2.5.2.5.1.4.2.5.2.4.2.5.1.4.2.5.2.4.2.5.2.4.2.5.2.4.3.4.2.5.2.4.2.4.3.5.2.4.2.4.3.4.2.4.3.4.2.4.3.5.3.4.2.4.3.4.3.3.2.4.3.4.3.4.3.4.3.4.2.3.3.4.3.4.3.4.3.3.3.4.3.3.3.4.3.3.3.4.4.3.3.4.3.3.3.4.3.3.3.4.3.3.4.3.3.4.3.3.3.3.3.3.4.4.3.3.3.3.3.3.4.3.3.4.3.3.3.3.4.3.3.3.3.3.4.3.3.3.3.3.3.4.4.3.3.3.3.3.3.3.4.3.3.3.3.3.3.3.3.3.4.3.3.3.3.3.3.3.3.4.3.3.4.3.3.3.3.3.3.3.3.3.3.3.3.4.3.3.3.3.3.3.3.4.3.3.3.3.2.3.3.4.3.3.3.3.3.4.2.3.3.4.3.3.2.4.3.3.3.4.2.3.3.4.2.3.3.4.2.4.2.3.3.4.2.4.2.4.2.3.2.4.2.4.2.4.2.4.2.4.2.4.2.4.2.4.2.4.2.4.1.4.2.4.2.5.1.4.2.4v-.5l-.1-.4v-.5l-.1-.4-.1-.4-.1-.5-.1-.4-.1-.5-.1-.4-.1-.5-.1-.4-.1-.4-.2-.5-.1-.4-.2-.4-.1-.5-.2-.4-.2-.4-.1-.5-.2-.4-.2-.4-.2-.4-.2-.4-.2-.5-.2-.4-.2-.4-.2-.4-.2-.4-.2-.4-.3-.4-.2-.4-.2-.4-.3-.4-.2-.4-.3-.4-.2-.3-.3-.4-.2-.4-.3-.4-.2-.4-.3-.3-.3-.4-.2-.4-.3-.4-.3-.3-.2-.4-.3-.4-.3-.3-.3-.4-.2-.3-.3-.4-.3-.4-.3-.3-.3-.4-.2-.3-.3-.4-.3-.3-.3-.4-.3-.3-.3-.4-.2-.3-.3-.4-.3-.3-.3-.4-.3-.3-.3-.4-.2-.3-.3-.4-.3-.3-.3-.4-.3-.3-.2-.4-.3-.3-.3-.3-.3-.4-.3-.3-.2-.4-.3-.3-.3-.4-.2-.3-.3-.4-.3-.3-.2-.4-.3-.3-.2-.4-.3-.3-.3-.4-.2-.3-.3-.4-.2-.3-.3-.4-.2-.3-.2-.4-.3-.3-.2-.4-.2-.3-.3-.4-.2-.4-.2-.3-.2-.4-.2-.4-.3-.3-.2-.4-.2-.3-.2-.4-.2-.4-.2-.3-.2-.4-.2-.4-.1-.4-.2-.3-.2-.4-.2-.4-.1-.4-.2-.3-.2-.4-.1-.4-.2-.4-.1-.4-.2-.3-.1-.4-.2-.4-.1-.4-.1-.4-.1-.4-.2-.4-.1-.4-.1-.4-.1-.3-.1-.4-.1-.4-.1-.4-.1-.4-.1-.4-.1-.4-.1-.4-.1-.4v-.4l-.1-.4-.1-.4v-.4l-.1-.4v-.4l-.1-.4v-.4l-.1-.4v-.4l-.1-.4v-1.2l-.1-.4v-3.2l.1-.4v-1.2l.1-.4v-.8l.1-.4v-.4l.1-.4v-.4l.1-.4v-.4l.1-.4.1-.4v-.4l.1-.4.1-.4.1-.4.1-.4v-.4l.1-.4.1-.4.1-.4.1-.4.1-.4.1-.4.1-.4.2-.4.1-.4.1-.3.1-.4.1-.4.2-.4.1-.4.1-.4.2-.4.1-.4.1-.3.2-.4.1-.4.2-.4.1-.4.2-.4.1-.3.2-.4.1-.4.2-.4.2-.4.1-.3.2-.4.2-.4.2-.4.1-.3.2-.4.2-.4.2-.3.2-.4.1-.4.2-.4.2-.3.2-.4.2-.4.2-.3.2-.4.2-.4.2-.3.2-.4.2-.3.2-.4.2-.4.3-.3.2-.4.2-.3.2-.4.2-.4.2-.3.3-.4.2-.3.2-.4.1-.4.1-.5.1-.4v-.4l.1-.5.1-.4.1-.5.1-.4.1-.4.1-.5.1-.4.1-.5.1-.4.1-.5.1-.4.1-.5.1-.4.1-.5.1-.4.1-.5.1-.4.1-.5.1-.4.1-.5.1-.5.1-.4.2-.5.1-.4.1-.5.1-.4.1-.5.1-.5.2-.4.1-.5.1-.5.1-.4.1-.5.2-.5.1-.4z"/>
</defs></svg>


<div class="topline"></div>
<header>
  <div class="wrap bar">
    <div class="right">
      <a href="#" class="logo" aria-label="سنسا، صفحه اصلی">
        <svg viewBox='39.3 4.0 78.3 202.8' aria-hidden='true'>
          <defs>
            <linearGradient id='lgHa' x1='0' y1='0' x2='.85' y2='1'>
              <stop offset='0' stop-color='#FF6B72'/><stop offset='.16' stop-color='#E4102F'/>
              <stop offset='.38' stop-color='#B4062F'/><stop offset='.58' stop-color='#A00E52'/>
              <stop offset='.78' stop-color='#B01259'/><stop offset='1' stop-color='#D9166B'/></linearGradient>
            <linearGradient id='lgHb' x1='1' y1='0' x2='0' y2='1'>
              <stop offset='0' stop-color='#FF7A80'/><stop offset='.3' stop-color='#D40E38'/>
              <stop offset='.7' stop-color='#93165C'/><stop offset='1' stop-color='#C0145E'/></linearGradient>
          </defs>
          <use href="#lgP1" fill='url(#lgHa)'/>
          <use href="#lgP2" fill='#FF9AA6' opacity='.40' transform='translate(-3.2,-2.4)'/>
          <use href="#lgP3" fill='url(#lgHb)' opacity='.92'/>
        </svg>
        <span><b>سِنسا</b><em data-tx="logoTag">ارسال محرمانه</em></span>
      </a>
    </div>
    <nav id="nav"></nav>
    <div class="head-act">
      <button class="icon-btn" id="askBtn" aria-label="دستیار">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M21 11.5a8.4 8.4 0 0 1-9 8.4L7 21l1-3.6A8.4 8.4 0 1 1 21 11.5z"/><path d="M9.2 9.5a2.8 2.8 0 0 1 5.5.8c0 1.9-2.7 2.3-2.7 4"/><path d="M12 17.3h.01"/></svg>
      </button>
      <div class="search">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
        <input id="q" data-txph="searchPh" placeholder="دنبال چی می‌گردی؟" autocomplete="off" aria-label="جستجو">
        <div class="sres" id="sres"></div>
      </div>
      <button class="icon-btn" id="themeBtn" aria-label="تغییر تم روز و شب" title="روز / شب">
        <svg id="themeIcon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"
             stroke-linecap="round" stroke-linejoin="round"></svg>
      </button>
      <button class="icon-btn" id="quietBtn" aria-label="حالت خلوت" title="حالت خلوت — محو کردن عکس‌ها و نام‌ها">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"
             stroke-linecap="round" stroke-linejoin="round"><path d="M3 3l18 18"/>
          <path d="M10.6 10.6a2 2 0 002.8 2.8"/>
          <path d="M9.4 5.2A9.6 9.6 0 0112 5c5 0 9 4.5 9 7a11 11 0 01-2.3 3.4"/>
          <path d="M6.2 6.7C3.9 8.2 3 10.5 3 12c0 2.5 4 7 9 7a9.4 9.4 0 003.6-.7"/></svg>
      </button>
      <button class="icon-btn" id="acctBtn" aria-label="حساب کاربری">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="3.6"/><path d="M4.5 20a7.5 7.5 0 0 1 15 0"/></svg>
      </button>
      <button class="cart-btn" id="openCart"><span data-tx="btnCartTop">سبد</span> <span class="count" id="count">۰</span></button>
      <button class="icon-btn burger" id="burger" aria-label="منو">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 7h16M4 12h16M4 17h16"/></svg>
      </button>
    </div>
  </div>
</header>

<section class="hero">
  <div class="wrap hero-grid">
    <div>
      <span class="pill" id="heroPill"><i></i> تا ساعت ۴ سفارش بدی، امروز می‌رسه</span>
      <h1 id="heroTitle">می‌رسه دستت، <u>بدون اینکه کسی بفهمه</u> چی سفارش دادی.</h1>
      <p id="heroSub">کاندوم و ژل اصل، با تاریخ انقضای معتبر. توی یه کارتن ساده و بی‌نشون می‌فرستیم — نه روی جعبه چیزی نوشته می‌شه، نه روی فاکتور، نه توی پیامک.</p>
      <div class="hero-actions">
        <a class="btn-main" href="#deals" data-tx="heroBtn1">بزن بریم خرید</a>
        <button class="btn-ghost" id="askBtn2" data-tx="heroBtn2">نمی‌دونم کدوم به دردم می‌خوره</button>
      </div>
      <!-- در گوشی، همان اول معلوم باشد اینجا چه می‌فروشیم. در دسکتاپ
           منوی بالای صفحه همین کار را می‌کند، پس آنجا نشان داده نمی‌شود. -->
      <nav class="hchips" id="heroChips" aria-label="دسته‌بندی‌ها"></nav>
    </div>
    <div>
      <div class="journey" dir="ltr">
        <svg viewBox="0 0 360 470" role="img" aria-label="مسیر سفارش از ورود به سایت تا تحویل بسته" preserveAspectRatio="xMidYMid meet">
          <title>مسیر سفارش شما</title>
          <defs>
            <linearGradient id="jg" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0" stop-color="#FF7A9C"/><stop offset=".5" stop-color="#E0164B"/><stop offset="1" stop-color="#FFB56B"/>
            </linearGradient>
            <filter id="gl"><feGaussianBlur stdDeviation="5" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
          </defs>
          <path d="M282 44 C282 96 78 92 78 152 C78 212 282 208 282 268 C282 328 78 324 78 384 C78 424 140 436 186 436"
                fill="none" stroke="rgba(255,255,255,.13)" stroke-width="15" stroke-linecap="round"/>
          <path class="jp" d="M282 44 C282 96 78 92 78 152 C78 212 282 208 282 268 C282 328 78 324 78 384 C78 424 140 436 186 436"
                fill="none" stroke="url(#jg)" stroke-width="5" stroke-linecap="round"/>
          <g class="jbox" filter="url(#gl)">
            <rect x="-10" y="-10" width="20" height="20" rx="6" fill="#FFB56B"/>
            <path d="M-10 -3h20M0 -10v20" stroke="#E0164B" stroke-width="2"/>
            <animateMotion dur="5.5s" repeatCount="indefinite" keyPoints="0;1;1" keyTimes="0;.55;1" calcMode="linear"
              path="M282 44 C282 96 78 92 78 152 C78 212 282 208 282 268 C282 328 78 324 78 384 C78 424 140 436 186 436"/>
          </g>
        </svg>

        <div class="jn b n1" style="left:78.3%;top:9.4%">
          <div class="jtx"><b data-tx="step1t">۱ · ورود به سایت</b><span data-tx="step1d">بدون نیاز به ثبت‌نام</span></div>
          <span class="jdot"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 12a8 8 0 0 1 16 0"/><circle cx="12" cy="15.5" r="2.4"/><path d="M12 7.5V5"/></svg></span>
        </div>
        <div class="jn a n2" style="left:21.7%;top:32.3%">
          <span class="jdot"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 8h14l-1 12H6z"/><path d="M9 8V6a3 3 0 0 1 6 0v2"/></svg></span>
          <div class="jtx"><b data-tx="step2t">۲ · انتخاب محصول</b><span data-tx="step2d">دستیار کمکت می‌کند</span></div>
        </div>
        <div class="jn b n3" style="left:78.3%;top:57%">
          <div class="jtx"><b data-tx="step3t">۳ · پرداخت</b><span data-tx="step3d">کارت‌به‌کارت، فیش رو بفرست</span></div>
          <span class="jdot"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><rect x="3" y="6" width="18" height="12" rx="3"/><path d="M3 10.5h18M6.5 14.5h3"/></svg></span>
        </div>
        <div class="jn a n4" style="left:21.7%;top:81.7%">
          <span class="jdot"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3 4 7v10l8 4 8-4V7z"/><path d="M4 7l8 4 8-4M12 11v10"/></svg></span>
          <div class="jtx"><b data-tx="step4t">۴ · بسته‌بندی بی‌نشان</b><span data-tx="step4d">کارتن ساده و پلمب</span></div>
        </div>
        <div class="jn a n5" style="left:51.7%;top:92.8%">
          <span class="jdot done"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12.5l4.5 4.5L19 7.5"/></svg></span>
          <div class="jtx"><b data-tx="step5t">۵ · تحویل به خودت</b><span data-tx="step5d">۲۴ ساعته در تهران</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="wrap">
  <div class="trust">
    <div><div class="ic" style="background:var(--red-2);color:var(--red)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7.5 12 3l9 4.5v9L12 21l-9-4.5z"/><path d="M3 7.5 12 12l9-4.5M12 12v9"/></svg>
    </div><div class="tx"><h4 data-tx="trust1t">هیچکس نمی‌فهمه</h4><p data-tx="trust1d">کارتن ساده و بی‌نشون، بدون اسم کالا.</p></div></div>
    <div><div class="ic" style="background:var(--orange-2);color:var(--orange)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3 4 6v6c0 4.4 3.2 7.9 8 9 4.8-1.1 8-4.6 8-9V6z"/><path d="m9 12 2 2 4-4"/></svg>
    </div><div class="tx"><h4 data-tx="trust2t">جنس اصل</h4><p data-tx="trust2d">واردات رسمی، با کد رهگیری و تاریخ انقضای معتبر.</p></div></div>
    <div><div class="ic" style="background:var(--pink-2);color:var(--pink)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><path d="M2 7h11v9H2zM13 10h4l4 3.5V16h-8z"/><circle cx="6.5" cy="18" r="1.9"/><circle cx="17" cy="18" r="1.9"/></svg>
    </div><div class="tx"><h4 data-tx="trust3t">زود می‌رسه</h4><p data-tx="trust3d">تهران و کرج همون روز با پیک، بقیه با پست.</p></div></div>
    <div><div class="ic" style="background:var(--violet-2);color:var(--violet)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"><rect x="2.5" y="5.5" width="19" height="13" rx="3"/><path d="M2.5 10h19M6 14.5h3"/></svg>
    </div><div class="tx"><h4 data-tx="trust4t">پرداخت ساده</h4><p data-tx="trust4d">کارت به کارت، با هماهنگی در تلگرام یا بله.</p></div></div>
  </div>
</div>

<div class="wrap" id="promo"></div>
<main class="wrap cats" id="cats"></main>

<section class="blog" id="blog">
  <div class="wrap">
    <div class="cat-head" style="--acc:var(--red)"><div>
      <span class="badge" style="background:var(--red-2);color:var(--red)" data-tx="blogBadge">مجلهٔ سِنسا</span>
      <h2 data-tx="blogTitle">چیزایی که خوبه بدونی</h2><p data-tx="blogSub">ساده و بی‌تعارف، بدون تبلیغ</p></div></div>
    <div class="arts" id="arts"></div>
    <div style="text-align:center;margin-top:22px">
      <button class="mini" id="artsMore" hidden style="padding:12px 26px"></button>
    </div>
  </div>
</section>

<section class="faq" id="faq">
  <div class="wrap faq-grid">
    <div><h2 data-tx="faqTitle">هر چی بخوای بپرسی، جواب داریم</h2>
      <p class="lead" data-tx="faqSub">اگه جوابت اینجا نبود، از دستیار بپرس یا توی تلگرام و بله برامون بنویس — هر روز ۹ تا ۱۸ جواب می‌دیم.</p></div>
    <div>
      <details open><summary data-tx="faq1q">روی بسته چی نوشته می‌شه؟</summary><p data-tx="faq1a">فقط اسم و آدرس خودت. نه اسمی از سِنسا روش هست، نه از محتویاتش. کارتن ساده و بی‌نشونه.</p></details>
      <details><summary data-tx="faq2q">از کجا بدونم جنس اصله؟</summary><p data-tx="faq2a">روی هر جعبه کد رهگیری وارداتی هست. کد رو توی سامانهٔ اصالت کالا وارد کن تا خودت مطمئن بشی.</p></details>
      <details><summary data-tx="faq3q">سایزم رو چطور انتخاب کنم؟</summary><p data-tx="faq3a">ملاک دوره، نه طول. زیر ۱۱ سانت کوچیک، بین ۱۱ تا ۱۳ استاندارد، بالای ۱۳ بزرگ. سایز اشتباه یعنی احتمال پارگی یا سُر خوردن، پس این یکی رو جدی بگیر.</p></details>
      <details><summary data-tx="faq4q">ژل آبی بهتره یا سیلیکونی؟</summary><p data-tx="faq4a">پایه آبی گزینهٔ مطمئن‌تره: با لاتکس مشکلی نداره و راحت شسته می‌شه. سیلیکونی بیشتر دووم میاره. فقط یادت باشه روغن و وازلین با کاندوم نه — لاتکس رو خراب می‌کنه.</p></details>
      <details><summary data-tx="faq5q">چطور پرداخت کنم؟</summary><p data-tx="faq5a">کارت به کارت. بعد از ثبت سفارش یه شمارهٔ فاکتور می‌گیری؛ اون رو در تلگرام یا بله برامون بفرست تا شماره کارت بیاد. بعد از واریز، فیش رو همون‌جا بفرست. تأیید که شد، خودش بهت خبر می‌ده.</p></details>
      <details><summary data-tx="faq6q">ارسال چقدر می‌شه؟</summary><p data-tx="faq6a">تهران و کرج ۴۰۰ هزار تومان با پیک، همون روز. بقیهٔ استان‌ها با پست پیشتاز بین ۲۵۰ تا ۴۰۰ هزار تومان بسته به فاصله، ۲ تا ۳ روز کاری. استانت رو که انتخاب کنی، دقیقش رو می‌بینی.</p></details>
      <details><summary data-tx="faq7q">اگه پشیمون شدم چی؟</summary><p data-tx="faq7a">چون کالا بهداشتیه، فقط بسته‌هایی که باز نشدن یا آسیب دیدن تا ۷ روز برگشت می‌خورن.</p></details>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="f-grid">
      <div>
        <a href="#" class="logo" style="margin-bottom:14px;color:#fff">
          <svg viewBox='39.3 4.0 78.3 202.8' aria-hidden='true'>
          <defs>
            <linearGradient id='lgFa' x1='0' y1='0' x2='.85' y2='1'>
              <stop offset='0' stop-color='#FF6B72'/><stop offset='.16' stop-color='#E4102F'/>
              <stop offset='.38' stop-color='#B4062F'/><stop offset='.58' stop-color='#A00E52'/>
              <stop offset='.78' stop-color='#B01259'/><stop offset='1' stop-color='#D9166B'/></linearGradient>
            <linearGradient id='lgFb' x1='1' y1='0' x2='0' y2='1'>
              <stop offset='0' stop-color='#FF7A80'/><stop offset='.3' stop-color='#D40E38'/>
              <stop offset='.7' stop-color='#93165C'/><stop offset='1' stop-color='#C0145E'/></linearGradient>
          </defs>
          <use href="#lgP1" fill='url(#lgFa)'/>
          <use href="#lgP2" fill='#FF9AA6' opacity='.40' transform='translate(-3.2,-2.4)'/>
          <use href="#lgP3" fill='url(#lgFb)' opacity='.92'/>
        </svg>
          <span><b>سِنسا</b><em data-tx="logoTag">ارسال محرمانه</em></span>
        </a>
        <p style="font-size:13.5px;color:#B79EAB;max-width:38ch" data-tx="footTag">خرید راحت، بدون خجالت و بدون واسطه.</p>
      </div>
      <div><h5 data-tx="footCats">دسته‌ها</h5><ul id="fCats"></ul></div>
      <div><h5>راهنما</h5><ul>
        <li><a href="#blog">مجله و راهنماها</a></li>
        <li><a href="#" data-page="terms">قوانین و مقررات</a></li>
        <li><a href="#" data-page="privacy">حریم خصوصی</a></li>
        <li><a href="#" data-page="contact">راه‌های ارتباط</a></li>
        <li><a href="#" id="trackLink">سفارشم کجاست؟</a></li></ul></div>
      <div><h5 data-tx="footHelp">سؤالی داری؟</h5><div id="fContact"></div></div>
    </div>
    <div class="badges" id="badges">
      <div class="badge2"><span style="font-size:19px">🔒</span><span><b>بسته‌بندی بی‌نشان</b>روی جعبه هیچ نامی نیست</span></div>
      <div class="badge2"><span style="font-size:19px">💬</span><span><b>پشتیبانی هر روز</b>تلگرام و بله، ۹ تا ۱۸</span></div>
      <div class="badge2"><span style="font-size:19px">✅</span><span><b>ضمانت اصالت</b>کد رهگیری روی هر جعبه</span></div>
      <div class="badge2"><span style="font-size:19px">↩️</span><span><b>مرجوعی ۷ روزه</b>بستهٔ باز نشده</span></div>
    </div>
    <div class="f-bottom"><span><span data-tx="copyright">© ۱۴۰۵ سِنسا. قیمت‌ها به تومان است.</span> <b style="opacity:.7">نسخهٔ ۸</b></span></div>
  </div>
</footer>

<!-- نوار پایین صفحه: فقط روی گوشی دیده می‌شود -->
<nav class="tabbar" id="tabbar" aria-label="منوی اصلی">
  <button class="tb on" data-tab="home"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 10.4 12 4l8 6.4V19a1.5 1.5 0 0 1-1.5 1.5h-13A1.5 1.5 0 0 1 4 19z"/></svg><span data-tx="tabHome">خانه</span></button>
  <button class="tb" data-tab="cats" aria-haspopup="dialog" aria-expanded="false"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3.6" y="3.6" width="7" height="7" rx="2"/><rect x="13.4" y="3.6" width="7" height="7" rx="2"/><rect x="3.6" y="13.4" width="7" height="7" rx="2"/><rect x="13.4" y="13.4" width="7" height="7" rx="2"/></svg><span data-tx="tabCats">دسته‌بندی</span></button>
  <button class="tb" data-tab="cart"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="9.5" cy="19.5" r="1.5"/><circle cx="17.5" cy="19.5" r="1.5"/><path d="M2.6 3.6h2.3l2.4 11.3h11.2l2.1-8H6.4"/></svg><i class="tb-badge" id="tbCount" hidden>۰</i><span data-tx="tabCart">سبد خرید</span></button>
  <button class="tb" data-tab="acct"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="8" r="3.6"/><path d="M4.5 20a7.5 7.5 0 0 1 15 0"/></svg><span data-tx="tabAcct">حساب کاربری</span></button>
</nav>

<div class="catsheet" id="catSheet" role="dialog" aria-modal="true" aria-label="دسته‌بندی‌ها">
  <div class="cs-in">
    <div class="cs-grab"></div>
    <div class="cs-head"><h3 data-tx="catsTitle">دسته‌بندی‌ها</h3>
      <button class="close-x" id="csClose" aria-label="بستن">×</button></div>
    <div id="csBody"></div>
  </div>
</div>

<button class="fab" id="fab" aria-label="یه سؤال دارم"><span class="dot"></span>
  <svg class="fab-ic" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9"
       stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    <path d="M21 11.5a8.4 8.4 0 0 1-9 8.4L7 21l1-3.6A8.4 8.4 0 1 1 21 11.5z"/>
    <path d="M9.2 9.5a2.8 2.8 0 0 1 5.5.8c0 1.9-2.7 2.3-2.7 4"/><path d="M12 17.3h.01"/></svg>
  <span class="fab-tx" data-tx="btnFab">یه سؤال دارم</span></button>

<div class="modal" id="finder"><div class="box">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px">
    <b style="font-size:15px" data-tx="finderTitle">راهنمای انتخاب</b>
    <button class="close-x" id="finderClose" aria-label="بستن">×</button></div>
  <div id="finderBody"></div>
</div></div>
<div class="quiet-note">حالت خلوت روشن است ·
  <span class="qn-mouse">برای دیدن، نشانگر را روی کالا ببر</span><span
   class="qn-touch">برای دیدن، انگشتت را روی کالا نگه دار</span></div>
<div class="overlay" id="overlay"></div>
<aside class="drawer" id="drawer" aria-label="سبد خرید">
  <div class="d-head"><h3 data-tx="cartTitle">سبد خریدت</h3><button id="closeCart" class="close-x" aria-label="بستن">×</button></div>
  <div class="d-body" id="dBody"></div>
  <div class="d-foot">
    <div class="total"><span data-tx="cartSum">جمع کالاها</span><span id="total">۰ تومان</span></div>
    <div id="packHint" class="hint" style="display:none;margin:0 0 8px"></div>
    <p class="shipnote" data-tx="shipNote">تا ساعت ۴ سفارش بدی، امروز می‌رسه</p>
    <button class="checkout" id="toCheckout" data-tx="btnCheckout">بریم ثبت سفارش</button>
    <p class="note">هزینهٔ ارسال رو مرحلهٔ بعد، بعد از دیدن آدرست حساب می‌کنیم.</p>
  </div>
</aside>

<div class="sheet" id="checkoutSheet">
  <div class="sheet-in">
    <div class="sheet-head"><h3 id="coTitle" data-tx="coTitle">کجا برات بفرستیم؟</h3><button class="close-x" id="closeCo" aria-label="بستن">×</button></div>
    <div class="sheet-body">
      <div class="steps"><i class="on" id="s1"></i><i id="s2"></i><i id="s3"></i></div>

      <div id="stepInfo">
        <div class="f2">
          <div><label for="cName">اسمت</label><input id="cName" placeholder="مثلاً سارا محمدی"><p class="err" id="eName">اسمت رو بنویس.</p></div>
          <div><label for="cPhone">شمارهٔ موبایلت</label><input id="cPhone" inputmode="numeric" placeholder="۰۹۱۲۳۴۵۶۷۸۹"><p class="err" id="ePhone">یه شمارهٔ ۱۱ رقمی که با ۰۹ شروع بشه.</p></div>
          <div><label for="cCity">استانت</label><select id="cCity">
            <option value="">انتخاب کنید…</option></select>
            <p class="err" id="eCity">شهرت رو انتخاب کن.</p></div>
          <div><label for="cPost">کد پستی</label><input id="cPost" inputmode="numeric" placeholder="۱۰ رقم"><p class="err" id="ePost">کد پستی ۱۰ رقمیه.</p></div>
          <div class="full"><label for="cAddr">آدرس کامل</label><textarea id="cAddr" placeholder="خیابان، کوچه، پلاک، واحد"></textarea><p class="err" id="eAddr">آدرست رو کامل‌تر بنویس.</p></div>
          <div class="full"><label>روی نقشه نشونمون بده (اختیاری)</label>
            <div class="geo">
              <button type="button" id="geoBtn">📍 همین‌جام</button></button>
              <button type="button" id="geoClear">پاک کردن</button>
              <span class="hint" id="geoTxt" style="margin:0;align-self:center">روی نقشه بزن تا پین جابه‌جا شه.</span>
            </div>
            <div id="map"></div>
          </div>
          <div class="full"><label for="cNote">چیزی هست پیک بدونه؟</label><input id="cNote" placeholder="مثلاً زنگ واحد رو نزن، خودم میام دم در"></div>
          <div class="full">
            <label style="display:flex;align-items:flex-start;gap:10px;cursor:pointer;font-weight:600">
              <input type="checkbox" id="cWantInv" style="width:19px;height:19px;margin-top:3px;flex:none;accent-color:var(--red)">
              <span>فاکتور کاغذی داخل بسته باشد
                <span style="display:block;font-weight:400;font-size:12.5px;color:var(--body);margin-top:2px">
                  اگر برای حسابداری یا بازگشت کالا لازمش داری.</span></span>
            </label>
          </div>
        </div>
        <button class="btn-main" id="toShip" style="width:100%;margin-top:20px" data-tx="btnNext">ادامه</button>
      </div>

      <div id="stepShip" style="display:none">
        <p class="hint" id="shipCityNote" style="margin-bottom:12px"></p>
        <div class="ships" id="ships"></div>
        <label style="margin-top:18px" data-tx="payTitle">روش پرداخت</label>
        <div class="pays" id="pays"></div>
        <label style="margin-top:16px">کد تخفیف داری؟</label>
        <div style="display:flex;gap:8px">
          <input id="cCoupon" placeholder="کد را اینجا بزن" dir="ltr" style="flex:1;text-transform:uppercase">
          <button class="mini" id="applyCoupon" style="padding:0 18px;white-space:nowrap" data-tx="btnCoupon">اعمال کن</button>
        </div>
        <p class="hint" id="couponMsg"></p>
        <div class="sum" id="sum"></div>
        <div style="display:flex;gap:10px;margin-top:18px">
          <button class="btn-main" id="placeOrder" style="flex:1" data-tx="btnPlace">تمام، ثبتش کن</button>
          <button class="btn-ghost" id="backInfo" style="color:var(--ink);background:#fff;border:1px solid var(--line)">بازگشت</button>
        </div>
      </div>

      <div id="stepDone" style="display:none">
        <div class="ok-box">
          <div class="tick">✓</div>
          <h3 style="font-size:21px;font-weight:800" data-tx="doneTitle">ثبت شد!</h3>
          <p class="hint" id="doneTxt" style="font-size:14px;margin-top:8px"></p>
          <div style="background:var(--soft);border-radius:16px;padding:14px;margin-top:18px;text-align:right" id="doneSum"></div>
          <p style="margin-top:22px;font-weight:700;font-size:14px" data-tx="fbTitle">خریدت چطور بود؟</p>
          <div class="stars" id="stars"></div>
          <textarea id="fbText" placeholder="اگه چیزی می‌تونه بهتر شه، بنویس…" style="margin-top:6px"></textarea>
          <div style="display:flex;gap:10px;margin-top:14px">
            <button class="btn-main" id="sendFb" style="flex:1" data-tx="btnSendFb">بفرست</button>
            <button class="btn-ghost" id="closeDone" style="color:var(--ink);background:#fff;border:1px solid var(--line)">بستن</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="chat" id="chat">
  <div class="chat-head">
    <div class="icon-btn" style="width:38px;height:38px;border-radius:11px;background:rgba(255,255,255,.13)">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round"><path d="M21 11.5a8.4 8.4 0 0 1-9 8.4L7 21l1-3.6A8.4 8.4 0 1 1 21 11.5z"/></svg>
    </div>
    <div style="flex:1"><b data-tx="chatTitle">دستیار سِنسا</b><small data-tx="chatSub">هرچی بپرسی جواب می‌دم</small></div>
    <button class="close-x" id="closeChat" style="color:#fff" aria-label="بستن">×</button>
  </div>
  <div class="chat-body" id="chatBody"></div>
  <div class="chat-foot">
    <input id="chatIn" placeholder="بپرس…">
    <button id="chatSend">ارسال</button>
  </div>
</div>

<div class="sheet" id="catSheetPage"><div class="sheet-in">
  <div class="sheet-head"><h3 id="cpTitle">دسته</h3>
    <button class="close-x" id="cpClose" aria-label="بستن">×</button></div>
  <div class="sheet-body" id="cpBody"></div>
</div></div>

<div class="sheet" id="pdSheet"><div class="sheet-in">
  <div class="sheet-head"><h3 data-tx="pdTitle">مشخصات کامل</h3><button class="close-x" id="pdClose" aria-label="بستن">×</button></div>
  <div class="sheet-body" id="pdBody"></div>
</div></div>

<div class="sheet" id="docSheet"><div class="sheet-in">
  <div class="sheet-head"><h3 id="docTitle">—</h3><button class="close-x" id="docClose" aria-label="بستن">×</button></div>
  <div class="sheet-body doc" id="docBody"></div>
</div></div>

<div class="modal" id="rvInviteModal"><div class="box">
  <h3>نظرت دربارهٔ خریدت</h3>
  <p class="sub" id="rvInvSub">…</p>
  <div id="rvInvList"></div>
  <div style="display:flex;gap:10px;margin-top:16px">
    <button class="btn-main" id="rvInvSend" style="flex:1;padding:12px">بفرست</button>
    <button class="mini" id="rvInvClose" style="padding:12px 20px">بعداً</button></div>
  <p class="hint" id="rvInvMsg" style="margin-top:10px"></p>
</div></div>

<div class="modal" id="trackModal"><div class="box">
  <h3>سفارشم کجاست؟</h3><p class="sub">شمارهٔ فاکتورت رو بزن تا ببینی به کجا رسیده.</p>
  <input id="trackIn" placeholder="مثلاً SNS-۱۰۰۰۱" dir="ltr">
  <div id="trackOut"></div>
  <div style="display:flex;gap:10px;margin-top:16px">
    <button class="btn-main" id="trackGo" style="flex:1;padding:12px" data-tx="btnTrack">ببین کجاست</button>
    <button class="mini" id="trackClose" style="padding:12px 20px">بستن</button></div>
</div></div>

<div class="modal" id="authModal"><div class="box">
  <div class="admin-brand">
    <svg viewBox="39.3 4.0 78.3 202.8" aria-hidden="true">
      <defs>
        <linearGradient id="lgM1a" x1="0" y1="0" x2=".85" y2="1">
          <stop offset="0" stop-color="#FF4B57"/><stop offset=".16" stop-color="#E4102F"/>
          <stop offset=".38" stop-color="#B4062F"/><stop offset=".58" stop-color="#8A0A45"/>
          <stop offset=".78" stop-color="#B01259"/><stop offset="1" stop-color="#D9166B"/></linearGradient>
        <linearGradient id="lgM1b" x1="1" y1="0" x2="0" y2="1">
          <stop offset="0" stop-color="#FF7A80"/><stop offset=".3" stop-color="#D40E38"/>
          <stop offset=".7" stop-color="#7A0B4D"/><stop offset="1" stop-color="#C0145E"/></linearGradient>
      </defs>
      <use href="#lgP1" fill="url(#lgM1a)"/>
      <use href="#lgP2" fill="#FF9AA6" opacity=".40" transform="translate(-3.2,-2.4)"/>
      <use href="#lgP3" fill="url(#lgM1b)" opacity=".92"/>
    </svg>
    <b id="authTitle" data-tx="authTitle">بیا تو</b><span id="authSub">شمارهٔ موبایلت رو بزن</span>
  </div>

  <div id="authStep1">
    <div id="botLoginBox" style="display:none">
      <button class="btn-main" id="tgLogin" style="width:100%;padding:13px;display:none">ورود با تلگرام</button>
      <button class="btn-main" id="baleLogin" style="width:100%;padding:13px;margin-top:9px;display:none">ورود با بله</button>
      <p class="hint" id="botLoginHint">ربات باز می‌شود، یک دکمه می‌زنی، و برمی‌گردی. شماره‌ات خودکار تأیید می‌شود.</p>
      <div id="smsOr" style="display:none;text-align:center;margin:14px 0;opacity:.6;font-size:13px">یا</div>
    </div>
    <div id="guestBox" style="display:none;margin-top:14px;padding-top:14px;border-top:1px solid var(--line)">
      <button class="btn-ghost" id="guestGo" style="width:100%;padding:13px;color:var(--ink);background:var(--card);border:1px solid var(--line)">بدون ورود ادامه بده</button>
      <p class="hint">سفارشت با همین شماره ثبت می‌شود. ورود فقط برای این است که بعداً سفارش‌هایت را ببینی.</p>
    </div>
    <div id="smsBox">
    <label for="aPhone">شمارهٔ موبایلت</label>
    <input id="aPhone" inputmode="numeric" placeholder="۰۹۱۲۳۴۵۶۷۸۹" autocomplete="tel">
    <p class="err" id="aPhoneErr">یه شمارهٔ ۱۱ رقمی که با ۰۹ شروع بشه.</p>
    <button class="btn-main" id="aSend" style="width:100%;margin-top:18px;padding:13px">کد رو بفرست</button>
    <p class="hint">با ورود، <a href="#" data-page="terms" style="color:var(--red)">قوانین</a> رو قبول می‌کنی. شماره‌ت فقط برای پیگیری سفارشه، جای دیگه‌ای نمی‌ره.</p>
    </div>
  </div>

  <div id="authStep2" style="display:none">
    <label>کد ۶ رقمی</label>
    <div class="otp" id="otpBox">
      <input maxlength="1" inputmode="numeric"><input maxlength="1" inputmode="numeric"><input maxlength="1" inputmode="numeric">
      <input maxlength="1" inputmode="numeric"><input maxlength="1" inputmode="numeric"><input maxlength="1" inputmode="numeric">
    </div>
    <p class="err" id="aCodeErr">این کد درست نیست.</p>
    <div class="demo" id="demoBox"></div>
    <button class="btn-main" id="aVerify" style="width:100%;margin-top:16px;padding:13px">تأیید کن</button>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-top:12px">
      <button class="link" id="aResend" disabled>ارسال دوباره (<span id="aTimer">۰۲:۰۰</span>)</button>
      <button class="link" id="aBack">شماره‌م اشتباه بود</button>
    </div>
  </div>

  <div id="authStep3" style="display:none">
    <label for="aName">اسمت چیه؟</label>
    <input id="aName" placeholder="مثلاً سارا محمدی">
    <p class="err" id="aNameErr">اسمت رو بنویس.</p>
    <button class="btn-main" id="aFinish" style="width:100%;margin-top:18px;padding:13px">تمام</button>
  </div>

  <button class="link" id="aClose" style="display:block;margin:16px auto 0">بستن</button>
</div></div>

<div class="modal" id="acctModal"><div class="box">
  <div class="acct"><span class="av" id="acctAv">؟</span>
    <div style="flex:1"><b id="acctName">—</b><small id="acctPhone">—</small></div></div>
  <div id="acctRef" style="display:none"></div>
  <h3 style="font-size:15px;margin-bottom:10px">سفارش‌هات</h3>
  <div id="acctOrders" style="max-height:32vh;overflow-y:auto"></div>
  <div style="display:flex;gap:10px;margin-top:16px">
    <button class="btn-main" id="acctClose" style="flex:1;padding:12px">بستن</button>
    <button class="mini del" id="acctOut" style="padding:12px 18px">خروج</button>
  </div>
</div></div>

<div class="modal" id="loginModal"><div class="box">
  <div class="admin-brand">
    <svg viewBox="39.3 4.0 78.3 202.8" aria-hidden="true">
      <defs>
        <linearGradient id="lgM2a" x1="0" y1="0" x2=".85" y2="1">
          <stop offset="0" stop-color="#FF4B57"/><stop offset=".16" stop-color="#E4102F"/>
          <stop offset=".38" stop-color="#B4062F"/><stop offset=".58" stop-color="#8A0A45"/>
          <stop offset=".78" stop-color="#B01259"/><stop offset="1" stop-color="#D9166B"/></linearGradient>
        <linearGradient id="lgM2b" x1="1" y1="0" x2="0" y2="1">
          <stop offset="0" stop-color="#FF7A80"/><stop offset=".3" stop-color="#D40E38"/>
          <stop offset=".7" stop-color="#7A0B4D"/><stop offset="1" stop-color="#C0145E"/></linearGradient>
      </defs>
      <use href="#lgP1" fill="url(#lgM2a)"/>
      <use href="#lgP2" fill="#FF9AA6" opacity=".40" transform="translate(-3.2,-2.4)"/>
      <use href="#lgP3" fill="url(#lgM2b)" opacity=".92"/>
    </svg>
    <b>پنل مدیریت سِنسا</b><span>برای ادامه وارد شوید</span>
  </div>
  <label for="u">نام کاربری</label><input id="u" autocomplete="username">
  <label for="pw">رمز عبور</label><input id="pw" type="password" autocomplete="current-password">
  <p class="err" id="loginErr">نام کاربری یا رمز عبور درست نیست.</p>
  <div style="display:flex;gap:10px;margin-top:20px">
    <button class="btn-main" id="doLogin" style="flex:1;padding:13px">ورود</button>
    <button class="btn-ghost" id="cancelLogin" style="padding:13px 22px;color:var(--ink);background:#fff;border:1px solid var(--line)">انصراف</button></div>
</div></div>

<section class="panel" id="panel">
  <div class="p-head">
    <h3>پنل مدیریت سِنسا <span style="font-size:11.5px;color:var(--body);font-weight:600">نسخهٔ ۸</span>
      <span class="mode" id="modeTag">…</span></h3>
    <button id="xlsxBtn" class="primary" style="background:#166534;border-color:#166534">خروجی اکسل</button>
    <button id="exportBtn">پشتیبان JSON</button><button id="importBtn">بازیابی JSON</button><button id="tgBackupBtn">پشتیبان در تلگرام</button>
    <button id="passBtn">تغییر رمز</button><button id="backShop">بازگشت به فروشگاه</button><button id="logout" class="primary">خروج</button>
  </div>
  <div class="tabs2" id="ptabs">
    <button data-t="dash" class="on">داشبورد</button>
    <button data-t="prod">محصولات</button>
    <button data-t="menu">منو و دسته‌ها</button>
    <button data-t="orders">سفارش‌ها</button>
    <button data-t="users">کاربران</button>
    <button data-t="blog">مجله و صفحات</button>
    <button data-t="fb">بازخوردها</button>
    <button data-t="qa">پرسش‌ها</button>
    <button data-t="coupon">کد تخفیف</button>
    <button data-t="stats">آمار بازدید</button>
    <button data-t="rev">نظرها</button>
    <button data-t="texts">نوشته‌ها و دکمه‌ها</button>
    <button data-t="set">تنظیمات</button>
  </div>
  <div class="p-body"><div class="p-inner" id="pContent"></div></div>
</section>

<input type="file" id="jsonFile" accept="application/json" hidden>
<div class="toast" id="toast"></div>

<script>
/* نقشه و کتابخانهٔ اکسل فقط وقتی لازم می‌شوند بارگذاری می‌شوند، نه سرِ
   هر بازدید. با هم حدود یک مگابایت بودند و مشتری‌ای که فقط دارد نگاه
   می‌کند هیچ‌کدام را لازم ندارد. */
const _loaded={};
function loadOnce(kind,url){
  if(_loaded[url]) return _loaded[url];
  return _loaded[url]=new Promise((res,rej)=>{
    const el=kind==='css'?document.createElement('link'):document.createElement('script');
    if(kind==='css'){el.rel='stylesheet';el.href=url} else el.src=url;
    el.onload=()=>res(true); el.onerror=()=>rej(new Error('load failed: '+url));
    document.head.appendChild(el);
  });
}
const loadLeaflet=()=>Promise.all([
  loadOnce('css','https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css'),
  loadOnce('js','https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js')]);
const loadXLSX=()=>loadOnce('js','https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js');

/* ============ storage ============ */
const mem={};
const store={
  get(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d}catch(e){return k in mem?mem[k]:d}},
  set(k,v){try{localStorage.setItem(k,JSON.stringify(v))}catch(e){mem[k]=v}},
  del(k){try{localStorage.removeItem(k)}catch(e){delete mem[k]}}
};
const uid=()=>crypto.randomUUID?crypto.randomUUID():Math.random().toString(36).slice(2);
const fa=n=>Number(n||0).toLocaleString('fa-IR');
const money=n=>fa(Math.round(n||0))+' تومان';
const faN=s=>String(s).replace(/\d/g,d=>'۰۱۲۳۴۵۶۷۸۹'[d]);
const enN=s=>String(s==null?'':s).replace(/[۰-۹]/g,d=>'۰۱۲۳۴۵۶۷۸۹'.indexOf(d))
                                 .replace(/[٠-٩]/g,d=>'٠١٢٣٤٥٦٧٨٩'.indexOf(d));
const esc=s=>String(s??'').replace(/[&<>"]/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[m]));
const toast=m=>{const t=document.getElementById('toast');t.textContent=m;t.classList.add('show');setTimeout(()=>t.classList.remove('show'),2200)};

/* ============ categories ============ */
let cats = store.get('sensa_cats', null) || [
  {id:'delay',name:'کاندوم تأخیری',sub:'اگه می‌خوای دیرتر تموم شه',acc:'#E0164B',tint:'#FFE6EC'},
  {id:'dot',  name:'خاردار و شیاردار',sub:'بافت برجسته برای حس بیشتر',acc:'#FF6A2B',tint:'#FFEDE3'},
  {id:'thin', name:'نازک و حساس',sub:'انگار هیچی نپوشیدی',acc:'#DB2777',tint:'#FCE7F3'},
  {id:'gel',  name:'ژل و روان‌کننده',sub:'مکمل خوب هر خرید',acc:'#7C3AED',tint:'#F1E9FE'}
];
const saveCats=()=>{store.set('sensa_cats',cats);
  if(ONLINE&&tokenOf('sensa_atok'))
    req('/api/admin/categories',{method:'POST',asAdmin:true,body:{categories:cats}})
      .catch(()=>toast('دسته‌ها روی سرور ذخیره نشد.'))};
const catOf=id=>cats.find(c=>c.id===id)||{name:'—',acc:'#E0164B',tint:'#FFE6EC'};

/* ============ menu ============ */
let menu = store.get('sensa_menu', null) || [
  {id:uid(),label:'پیشنهاد ویژه',href:'#deals',hot:true,kids:[]},
  {id:uid(),label:'پرفروش‌ها',href:'#best',kids:[]},
  {id:uid(),label:'کاندوم',href:'#c-delay',kids:[
    {id:uid(),label:'تأخیری',href:'#c-delay'},
    {id:uid(),label:'خاردار و شیاردار',href:'#c-dot'},
    {id:uid(),label:'نازک و حساس',href:'#c-thin'}]},
  {id:uid(),label:'ژل و روان‌کننده',href:'#c-gel',kids:[]},
  {id:uid(),label:'راهنما',href:'#faq',kids:[]}
];
const saveMenu=()=>{store.set('sensa_menu',menu);
  if(ONLINE&&tokenOf('sensa_atok'))
    req('/api/admin/menu',{method:'POST',asAdmin:true,body:{menu}})
      .catch(()=>toast('منو روی سرور ذخیره نشد.'))};

function renderMenu(){
  document.getElementById('nav').innerHTML=menu.map(m=>`
    <div class="nav-item${m.kids&&m.kids.length?' has':''}">
      <a href="${esc(m.href)}" ${m.hot?'style="color:#FF8FA8;font-weight:700"':''} data-mid="${m.id}">
        ${esc(m.label)}${m.kids&&m.kids.length?'<span class="caret">▾</span>':''}</a>
      ${m.kids&&m.kids.length?`<div class="sub">${m.kids.map(k=>`<a href="${esc(k.href)}">${esc(k.label)}</a>`).join('')}</div>`:''}
    </div>`).join('');
  const cs=document.getElementById('csBody');
  if(cs) cs.innerHTML=menu.map(m=>`
    <div class="cs-group">
      <a class="cs-main" href="${esc(m.href)}">${esc(m.label)}</a>
      ${m.kids&&m.kids.length?`<div class="cs-kids">${m.kids.map(k=>
        `<a href="${esc(k.href)}">${esc(k.label)}</a>`).join('')}</div>`:''}
    </div>`).join('');
  document.getElementById('fCats').innerHTML=cats.map(c=>
    `<li><a href="/c/${encodeURIComponent(c.id)}">${esc(c.name)}</a></li>`).join('');
  /* نوار دسته‌بندی روی صفحهٔ اول (گوشی). رنگ نقطه از خودِ دسته می‌آید.
     کلیک را همان شنوندهٔ /c/ که پایین‌تر هست می‌گیرد. */
  const hc=document.getElementById('heroChips');
  if(hc) hc.innerHTML=cats.map(c=>
    `<a href="/c/${encodeURIComponent(c.id)}" style="--cc:${esc(c.acc||'#E0164B')}">${esc(c.name)}</a>`).join('');
}

/* ============ products ============ */
const P=(n,b,pr,old,d,c,tag)=>({id:uid(),n,b,pr,old,d,c,tag,img:'',stock:40});
const DEFAULTS=[
  P('تأخیری کلاسیک ۱۲ عددی','کدکس',145000,178000,'بی‌حس‌کنندهٔ ملایم، برای استفادهٔ هر روز.','delay','پرفروش'),
  P('تأخیری قوی ۱۲ عددی','ایکس‌دریم',168000,0,'دوز بالاتر، تأخیرش رو خوب حس می‌کنی.','delay',''),
  P('تأخیری خنک ۱۲ عددی','رید',152000,185000,'منتول و بی‌حس‌کننده با هم — خنکی خوبی داره.','delay','۱۸٪ تخفیف'),
  P('تأخیری دوبل ۱۲ عددی','ناچ',189000,0,'دو لایه پوشش، بیشترین تأخیری که داریم.','delay',''),
  P('تأخیری نرم ۱۲ عددی','شلوِن',134000,0,'اثرش ملایمه، حس رو زیاد نمی‌گیره.','delay',''),
  P('تأخیری با رایحه ۱۲ عددی','وانورا',129000,0,'بوی وانیل می‌ده، نه بوی لاتکس.','delay',''),
  P('تأخیری سایز بزرگ ۱۰ عددی','کدکس',176000,0,'عرض ۵۶ میلی‌متر برای وقتی که سایز استاندارد تنگه.','delay',''),
  P('تأخیری اسپایک ۱۲ عددی','ایکس‌دریم',163000,0,'هم تأخیری، هم بافت برجسته.','delay',''),
  P('تأخیری تک‌بسته ۳ عددی','رید',49000,0,'بستهٔ کوچیک، برای اینکه اول امتحانش کنی.','delay',''),
  P('پک تأخیری ۲۴ عددی','ناچ',298000,349000,'نسبت به تکی خیلی به‌صرفه‌تره.','delay','بسته اقتصادی'),
  P('خاردار برجسته ۱۲ عددی','ایکس‌دریم',149000,0,'خارهای درشت توی تمام طولش.','dot','پرفروش'),
  P('شیاردار حلقه‌ای ۱۲ عددی','کدکس',142000,0,'حلقه‌های عرضی برای حس بیشتر.','dot',''),
  P('خاردار و شیاردار ۱۲ عددی','رید',158000,189000,'هم خاردار، هم شیاردار — هر دو با هم.','dot','۱۶٪ تخفیف'),
  P('مهره‌ای سه‌بعدی ۱۰ عددی','ناچ',171000,0,'برجستگی‌هاش از معمولی درشت‌تره.','dot',''),
  P('خاردار خنک ۱۲ عددی','شلوِن',146000,0,'بافت برجسته به‌علاوهٔ ژل منتول.','dot',''),
  P('اسپیرال پیچشی ۱۲ عددی','وانورا',153000,0,'شیارهای مارپیچ توی بدنه.','dot',''),
  P('خاردار نرم ۱۲ عددی','کدکس',138000,0,'خارهاش ریز و ملایمه، برای شروع خوبه.','dot',''),
  P('حلقه‌ای دوبل ۱۰ عددی','ایکس‌دریم',165000,0,'دو ردیف حلقهٔ برجسته داره.','dot',''),
  P('خاردار تک‌بسته ۳ عددی','رید',46000,0,'بستهٔ کوچیک که راحت همراهت باشه.','dot',''),
  P('پک بافت‌دار ۲۴ عددی','ناچ',289000,335000,'چهار بافت مختلف توی یه جعبه.','dot','بسته اقتصادی'),
  P('فوق‌نازک ۰٫۰۳ ۱۲ عددی','کدکس',159000,0,'ضخامت ۰٫۰۳ میلی‌متر — تقریباً حسش نمی‌کنی.','thin','پرفروش'),
  P('فوق‌نازک ۰٫۰۲ ۱۰ عددی','ایکس‌دریم',198000,235000,'نازک‌ترین چیزی که داریم.','thin','۱۵٪ تخفیف'),
  P('نازک شفاف ۱۲ عددی','رید',132000,0,'لاتکس بی‌رنگ با روان‌کنندهٔ زیاد.','thin',''),
  P('نازک بدون بو ۱۲ عددی','ناچ',144000,0,'بوی لاتکس نمی‌ده، برای آدمای حساس خوبه.','thin',''),
  P('حساس با روان‌کنندهٔ زیاد ۱۲ عددی','شلوِن',137000,0,'دو برابر بقیه روان‌کننده داره.','thin',''),
  P('نازک سایز کوچک ۱۰ عددی','وانورا',126000,0,'عرض ۴۹ میلی‌متر برای وقتی که استاندارد گشاده.','thin',''),
  P('نازک سایز بزرگ ۱۰ عددی','کدکس',168000,0,'عرض ۵۶ میلی‌متر، بدون فشار.','thin',''),
  P('لاتکس‌فری ۱۰ عددی','ایکس‌دریم',214000,0,'پلی‌ایزوپرن — اگه به لاتکس حساسی، این رو بردار.','thin','بدون لاتکس'),
  P('نازک تک‌بسته ۳ عددی','رید',44000,0,'بستهٔ کوچیک که راحت همراهت باشه.','thin',''),
  P('پک نازک ۲۴ عددی','ناچ',312000,365000,'عمده بگیری ارزون‌تر درمیاد.','thin','بسته اقتصادی'),
  P('ژل پایه آبی ۱۰۰ میلی','سِنسا',98000,0,'با کاندوم می‌سازه، چسبناک هم نیست.','gel','پرفروش'),
  P('ژل پایه آبی ۲۰۰ میلی','سِنسا',149000,179000,'حجم بیشتر، قیمت هر میلی کمتر.','gel','۱۷٪ تخفیف'),
  P('ژل سیلیکونی ۵۰ میلی','لومه',187000,0,'خیلی دووم میاره، توی آب هم کار می‌کنه.','gel',''),
  P('ژل خنک‌کننده ۱۰۰ میلی','لومه',112000,0,'عصارهٔ نعنا داره، خنک می‌کنه.','gel',''),
  P('ژل گرم‌کننده ۱۰۰ میلی','وانورا',118000,0,'با تماس و اصطکاک گرم می‌شه.','gel',''),
  P('ژل آلوئه‌ورا ۱۰۰ میلی','سِنسا',105000,0,'برای پوست حساس و خشکی خوبه.','gel',''),
  P('ژل بدون عطر و طعم ۱۵۰ میلی','لومه',124000,0,'کاملاً خنثی، هیچ افزودنی نداره.','gel',''),
  P('ژل ماساژ ۲۰۰ میلی','وانورا',163000,0,'غلیظ‌تره، مخصوص ماساژ.','gel',''),
  P('دستمال مرطوب بهداشتی ۲۰ عددی','سِنسا',67000,0,'بدون الکل، pH متعادل.','gel',''),
  P('پک ژل + دستمال','سِنسا',152000,178000,'ژل ۱۰۰ میلی به‌علاوهٔ دستمال، با هم ارزون‌تر.','gel','پک ترکیبی')
];
let products = store.get('sensa_products',null) || DEFAULTS;
const save=()=>store.set('sensa_products',products);

let orders = store.get('sensa_orders',[]);
let feedback = store.get('sensa_fb',[]);
let settings = store.get('sensa_settings',{freeOver:0, aiKey:'', shopName:'سِنسا', telegram:'siamak_la',
  shipExpress:400000, shipZones:{z1:250000,z2:320000,z3:400000}});
const saveOrders=()=>store.set('sensa_orders',orders);
const saveFb=()=>store.set('sensa_fb',feedback);
const saveSet=()=>store.set('sensa_settings',settings);

/* ============ نوشته‌ها و دکمه‌ها ============
   هر چیزی که مشتری می‌خواند یک کلید دارد و از پنل عوض می‌شود، تک‌تک.
   جاهای ثابتِ صفحه با data-tx نشانه‌گذاری شده‌اند و جاهایی که کد
   می‌سازدشان از T() می‌گیرند. خالی بودن یعنی «همان حالت اولیه». */
const TX = {
  logoTag:    ['بالای صفحه', 'زیر نام سِنسا', 'ارسال محرمانه'],
  heroBtn1:   ['صفحهٔ اول', 'دکمهٔ اصلی', 'بزن بریم خرید'],
  heroBtn2:   ['صفحهٔ اول', 'دکمهٔ دوم', 'نمی‌دونم کدوم به دردم می‌خوره'],
  trust1t:    ['چهار کارت اطمینان', 'کارت ۱ — عنوان', 'هیچکس نمی‌فهمه'],
  trust1d:    ['چهار کارت اطمینان', 'کارت ۱ — توضیح', 'کارتن ساده و بی‌نشون، بدون اسم کالا.'],
  trust2t:    ['چهار کارت اطمینان', 'کارت ۲ — عنوان', 'جنس اصل'],
  trust2d:    ['چهار کارت اطمینان', 'کارت ۲ — توضیح', 'واردات رسمی، با کد رهگیری و تاریخ انقضای معتبر.'],
  trust3t:    ['چهار کارت اطمینان', 'کارت ۳ — عنوان', 'زود می‌رسه'],
  trust3d:    ['چهار کارت اطمینان', 'کارت ۳ — توضیح', 'تهران و کرج همون روز با پیک، بقیه با پست.'],
  trust4t:    ['چهار کارت اطمینان', 'کارت ۴ — عنوان', 'پرداخت ساده'],
  trust4d:    ['چهار کارت اطمینان', 'کارت ۴ — توضیح', 'کارت به کارت، با هماهنگی در تلگرام یا بله.'],
  blogBadge:  ['بخش مجله', 'برچسب', 'مجلهٔ سِنسا'],
  blogTitle:  ['بخش مجله', 'عنوان', 'چیزایی که خوبه بدونی'],
  blogSub:    ['بخش مجله', 'زیرعنوان', 'ساده و بی‌تعارف، بدون تبلیغ'],
  faqTitle:   ['بخش پرسش‌ها', 'عنوان', 'هر چی بخوای بپرسی، جواب داریم'],
  faqSub:     ['بخش پرسش‌ها', 'زیرعنوان', 'اگه جوابت اینجا نبود، از دستیار بپرس یا توی تلگرام و بله برامون بنویس — هر روز ۹ تا ۱۸ جواب می‌دیم.'],
  faq1q:     ['پرسش‌های پرتکرار', 'پرسش 1', 'روی بسته چی نوشته می‌شه؟'],
  faq1a:     ['پرسش‌های پرتکرار', 'پاسخ 1', 'فقط اسم و آدرس خودت. نه اسمی از سِنسا روش هست، نه از محتویاتش. کارتن ساده و بی‌نشونه.'],
  faq2q:     ['پرسش‌های پرتکرار', 'پرسش 2', 'از کجا بدونم جنس اصله؟'],
  faq2a:     ['پرسش‌های پرتکرار', 'پاسخ 2', 'روی هر جعبه کد رهگیری وارداتی هست. کد رو توی سامانهٔ اصالت کالا وارد کن تا خودت مطمئن بشی.'],
  faq3q:     ['پرسش‌های پرتکرار', 'پرسش 3', 'سایزم رو چطور انتخاب کنم؟'],
  faq3a:     ['پرسش‌های پرتکرار', 'پاسخ 3', 'ملاک دوره، نه طول. زیر ۱۱ سانت کوچیک، بین ۱۱ تا ۱۳ استاندارد، بالای ۱۳ بزرگ. سایز اشتباه یعنی احتمال پارگی یا سُر خوردن، پس این یکی رو جدی بگیر.'],
  faq4q:     ['پرسش‌های پرتکرار', 'پرسش 4', 'ژل آبی بهتره یا سیلیکونی؟'],
  faq4a:     ['پرسش‌های پرتکرار', 'پاسخ 4', 'پایه آبی گزینهٔ مطمئن‌تره: با لاتکس مشکلی نداره و راحت شسته می‌شه. سیلیکونی بیشتر دووم میاره. فقط یادت باشه روغن و وازلین با کاندوم نه — لاتکس رو خراب می‌کنه.'],
  faq5q:     ['پرسش‌های پرتکرار', 'پرسش 5', 'چطور پرداخت کنم؟'],
  faq5a:     ['پرسش‌های پرتکرار', 'پاسخ 5', 'کارت به کارت. بعد از ثبت سفارش یه شمارهٔ فاکتور می‌گیری؛ اون رو در تلگرام یا بله برامون بفرست تا شماره کارت بیاد. بعد از واریز، فیش رو همون‌جا بفرست. تأیید که شد، خودش بهت خبر می‌ده.'],
  faq6q:     ['پرسش‌های پرتکرار', 'پرسش 6', 'ارسال چقدر می‌شه؟'],
  faq6a:     ['پرسش‌های پرتکرار', 'پاسخ 6', 'تهران و کرج ۴۰۰ هزار تومان با پیک، همون روز. بقیهٔ استان‌ها با پست پیشتاز بین ۲۵۰ تا ۴۰۰ هزار تومان بسته به فاصله، ۲ تا ۳ روز کاری. استانت رو که انتخاب کنی، دقیقش رو می‌بینی.'],
  faq7q:     ['پرسش‌های پرتکرار', 'پرسش 7', 'اگه پشیمون شدم چی؟'],
  faq7a:     ['پرسش‌های پرتکرار', 'پاسخ 7', 'چون کالا بهداشتیه، فقط بسته‌هایی که باز نشدن یا آسیب دیدن تا ۷ روز برگشت می‌خورن.'],
  addBtn:     ['روی کارت کالا', 'دکمهٔ افزودن', 'اضافه کن'],
  outBtn:     ['روی کارت کالا', 'وقتی تمام شده', 'ناموجود'],
  cartTitle:  ['سبد خرید', 'عنوان', 'سبد خریدت'],
  cartSum:    ['سبد خرید', 'برچسب جمع', 'جمع کالاها'],
  btnCheckout:['سبد خرید', 'دکمهٔ ادامه', 'بریم ثبت سفارش'],
  btnNext:    ['ثبت سفارش', 'دکمهٔ مرحلهٔ بعد', 'ادامه'],
  btnPlace:   ['ثبت سفارش', 'دکمهٔ نهایی', 'تمام، ثبتش کن'],
  btnCoupon:  ['ثبت سفارش', 'دکمهٔ کد تخفیف', 'اعمال کن'],
  btnTrack:   ['پیگیری سفارش', 'دکمه', 'ببین کجاست'],
  btnSendFb:  ['بازخورد', 'دکمهٔ فرستادن', 'بفرست'],
  btnFab:     ['دستیار', 'دکمهٔ شناور', 'یه سؤال دارم'],
  finderTitle:['راهنمای انتخاب', 'عنوان', 'راهنمای انتخاب'],
  catsTitle:  ['نوار پایین گوشی', 'عنوان برگهٔ دسته‌بندی', 'دسته‌بندی‌ها'],
  tabHome:    ['نوار پایین گوشی', 'دکمهٔ ۱', 'خانه'],
  tabCats:    ['نوار پایین گوشی', 'دکمهٔ ۲', 'دسته‌بندی'],
  tabCart:    ['نوار پایین گوشی', 'دکمهٔ ۳', 'سبد خرید'],
  tabAcct:    ['نوار پایین گوشی', 'دکمهٔ ۴', 'حساب کاربری'],
  copyright:  ['پاورقی', 'خط پایین صفحه', '© ۱۴۰۵ سِنسا. قیمت‌ها به تومان است.'],
  shipNote:   ['کنار دکمهٔ خرید', 'زمان تحویل', 'تا ساعت ۴ سفارش بدی، امروز می‌رسه'],
  searchPh:   ['بالای صفحه', 'متن داخل کادر جست‌وجو', 'دنبال چی می‌گردی؟'],
  btnCartTop: ['بالای صفحه', 'دکمهٔ سبد', 'سبد'],
  step1t:     ['مسیر سفارش', 'مرحلهٔ ۱ — عنوان', '۱ · ورود به سایت'],
  step1d:     ['مسیر سفارش', 'مرحلهٔ ۱ — زیرنویس', 'بدون نیاز به ثبت‌نام'],
  step2t:     ['مسیر سفارش', 'مرحلهٔ ۲ — عنوان', '۲ · انتخاب محصول'],
  step2d:     ['مسیر سفارش', 'مرحلهٔ ۲ — زیرنویس', 'دستیار کمکت می‌کند'],
  step3t:     ['مسیر سفارش', 'مرحلهٔ ۳ — عنوان', '۳ · پرداخت'],
  step3d:     ['مسیر سفارش', 'مرحلهٔ ۳ — زیرنویس', 'کارت‌به‌کارت، فیش رو بفرست'],
  step4t:     ['مسیر سفارش', 'مرحلهٔ ۴ — عنوان', '۴ · بسته‌بندی بی‌نشان'],
  step4d:     ['مسیر سفارش', 'مرحلهٔ ۴ — زیرنویس', 'کارتن ساده و پلمب'],
  step5t:     ['مسیر سفارش', 'مرحلهٔ ۵ — عنوان', '۵ · تحویل به خودت'],
  step5d:     ['مسیر سفارش', 'مرحلهٔ ۵ — زیرنویس', '۲۴ ساعته در تهران'],
  pdTitle:    ['صفحهٔ کالا', 'عنوان بالای پنجره', 'مشخصات کامل'],
  coTitle:    ['ثبت سفارش', 'عنوان مرحلهٔ آدرس', 'کجا برات بفرستیم؟'],
  payTitle:   ['ثبت سفارش', 'عنوان روش پرداخت', 'روش پرداخت'],
  doneTitle:  ['ثبت سفارش', 'عنوان پس از ثبت', 'ثبت شد!'],
  fbTitle:    ['بازخورد', 'عنوان', 'خریدت چطور بود؟'],
  chatTitle:  ['دستیار', 'نام دستیار', 'دستیار سِنسا'],
  chatSub:    ['دستیار', 'زیرنویس', 'هرچی بپرسی جواب می‌دم'],
  authTitle:  ['ورود', 'عنوان پنجره', 'بیا تو'],
  footCats:   ['پاورقی', 'عنوان ستون دسته‌ها', 'دسته‌ها'],
  footHelp:   ['پاورقی', 'عنوان ستون راهنما', 'سؤالی داری؟'],
  footTag:    ['پاورقی', 'جملهٔ زیر لوگو', 'خرید راحت، بدون خجالت و بدون واسطه.']
};
let texts = store.get('sensa_texts', {});
/* آنچه در پنل می‌نویسید ممکن است با کیبورد انگلیسی تایپ شود؛ روی سایت
   همیشه با رقم فارسی نشان داده می‌شود. */
const T = k => { const v = texts[k]; return faN((v!=null && String(v).trim()!=='') ? v : ((TX[k]||[])[2] || '')) };
const saveTexts = () => store.set('sensa_texts', texts);
function applyTexts(){
  document.querySelectorAll('[data-tx]').forEach(el=>{ el.textContent = T(el.dataset.tx) });
  document.querySelectorAll('[data-txph]').forEach(el=>{ el.placeholder = T(el.dataset.txph) });
  faqLd();
}

/* پرسش‌های پرتکرار در بالای صفحه هم به زبان گوگل نوشته شده‌اند تا همان
   پرسش و پاسخ زیر نتیجهٔ جست‌وجو نشان داده شود. متنِ ثابت همان چیزی است
   که در خودِ صفحه نوشته شده؛ اگر از پنل عوضش کردند، این هم از روی همان
   چیزی که واقعاً روی صفحه است دوباره ساخته می‌شود. */
function faqLd(){
  try{
    const el = document.getElementById('baseLd'); if(!el) return;
    const rows = [...document.querySelectorAll('#faq details')].map(d=>({
      q: (d.querySelector('summary')||{}).textContent || '',
      a: (d.querySelector('p')||{}).textContent || ''
    })).filter(r=>r.q.trim() && r.a.trim());
    if(!rows.length) return;
    const data = JSON.parse(el.textContent);
    const node = {
      '@type':'FAQPage', '@id':'https://sensacare.ir/#faq',
      inLanguage:'fa-IR', url:'https://sensacare.ir/',
      mainEntity: rows.map(r=>({ '@type':'Question', name:r.q.trim(),
        acceptedAnswer:{ '@type':'Answer', text:r.a.trim() } }))
    };
    const i = data['@graph'].findIndex(n=>n['@id']==='https://sensacare.ir/#faq');
    if(i>=0) data['@graph'][i] = node; else data['@graph'].push(node);
    el.textContent = JSON.stringify(data);
  }catch(e){}
}


/* ============ محتوای پیش‌فرض برای حالت محلی ============ */
const LOCAL_ARTICLES = [
  { slug:'size-guide', title:'سایزت رو چطور پیدا کنی؟', created:Date.now()-0,
    excerpt:'مهم‌ترین چیز موقع انتخاب کاندومه و بیشتر آدما اشتباه انتخابش می‌کنن.',
    body:`بذار از یه چیز شروع کنم که خیلی‌ها نمی‌دونن: ملاک انتخاب سایز، **دور** آلته، نه طولش. تقریباً همهٔ کاندوم‌ها از نظر طول برای همه کافی‌ان. چیزی که فرق می‌کنه، عرضشونه.

## چطور اندازه بگیری
یه متر خیاطی یا حتی یه نخ بردار، دور قسمت میانی آلت در حالت نعوظ بپیچ و عددش رو یادداشت کن. همین.

- زیر ۱۱ سانت ← سایز کوچیک، عرض حدود ۴۹ میلی‌متر
- بین ۱۱ تا ۱۳ سانت ← استاندارد، عرض ۵۲ تا ۵۴
- بالای ۱۳ سانت ← بزرگ، عرض ۵۶ به بالا

## چرا اینقدر مهمه
کاندوم تنگ فشار میاره، حس رو کم می‌کنه و احتمال پارگیش بالاست. کاندوم گشاد هم وسط کار سُر می‌خوره و ممکنه در بیاد. هر دوش یعنی محافظت کمتر — پس این یکی رو جدی بگیر.

## اگه مطمئن نیستی
بستهٔ سه‌عددی توی دو سایز مختلف بگیر و امتحان کن. کاندوم درست باید بدون فشار بشینه و بدون کشیدن هم جدا نشه. همین دو تا نشونه کافیه.` },

  { slug:'delay-condoms', title:'کاندوم تأخیری واقعاً کار می‌کنه؟', created:Date.now()-86400000,
    excerpt:'چطور کار می‌کنه، ملایم بگیری یا قوی، و یه نکته که خیلی‌ها یادشون می‌ره.',
    body:`کاندوم تأخیری توی سطح داخلیش یه مقدار کم مادهٔ بی‌حس‌کننده داره. این ماده حساسیت رو یه‌کم کم می‌کنه و در نتیجه زمان بیشتر می‌شه. بله، کار می‌کنه — ولی معجزه نیست.

## ملایم بگیرم یا قوی؟
اگه تا حالا امتحان نکردی، از ملایم شروع کن. نوع قوی برای بعضیا حس رو اونقدر کم می‌کنه که کل ماجرا بی‌مزه می‌شه. همیشه می‌تونی بعداً بری سراغ قوی‌تر، ولی برعکسش سخته.

## نکته‌ای که خیلی‌ها یادشون می‌ره
بعد از اینکه بسته رو باز کردی و کاندوم رو گذاشتی، **دستت رو بشور**. مادهٔ بی‌حس‌کننده روی انگشتات می‌مونه و اگه به پوست طرف مقابل برسه، حس اون هم کم می‌شه. این یکی رو خیلی‌ها نمی‌دونن.

## کِی جواب نمی‌ده
اگه انزال زودرس مداوم و آزاردهنده داری، کاندوم تأخیری فقط یه مسکن موقتیه. توی این حالت بهتره با پزشک یا مشاور حرف بزنی — علت‌هایی داره که واقعاً درمان می‌شن. خجالت هم نداره.` },

  { slug:'lube-guide', title:'ژل آبی یا سیلیکونی؟ کدوم رو برداری', created:Date.now()-172800000,
    excerpt:'فرقشون چیه، کدوم با کاندوم می‌سازه، و یه اشتباه که کاندوم رو خراب می‌کنه.',
    body:`## ژل پایه آبی
گزینهٔ مطمئن و پیش‌فرض. با لاتکس هیچ مشکلی نداره، راحت شسته می‌شه و لک نمی‌ذاره. تنها ایرادش اینه که زودتر خشک می‌شه، ولی با یه‌کم آب دوباره راه میفته.

## ژل سیلیکونی
خیلی بیشتر دووم میاره و توی آب هم کار می‌کنه. با لاتکس می‌سازه، ولی **با اسباب‌بازی سیلیکونی نه** — سطحش رو خراب می‌کنه.

## این اشتباه رو نکن
روغن، وازلین، کرم بدن یا روغن بچه رو هیچ‌وقت با کاندوم لاتکس استفاده نکن. اینا ساختار لاتکس رو تجزیه می‌کنن و کاندوم توی چند دقیقه ضعیف و آمادهٔ پارگی می‌شه. خیلی مهمه.

## ژل فقط برای «مشکل» نیست
خشکی توی دوره‌های مختلف زندگی کاملاً طبیعیه و هیچ ربطی به میل جنسی نداره. ژل اصطکاک رو کم می‌کنه، جلوی درد و ساییدگی رو می‌گیره و حتی احتمال پارگی کاندوم رو هم میاره پایین. خیلی‌ها فقط برای اینکه حس بهتری داشته باشن ازش استفاده می‌کنن.` },

  { slug:'latex-allergy', title:'اگه بعدش خارش گرفتی، این رو بخون', created:Date.now()-259200000,
    excerpt:'علائم حساسیت به لاتکس، چطور مطمئن شی، و چه جایگزینی داری.',
    body:`## علائم چیه
خارش، قرمزی، سوزش یا تورم توی محل تماس — معمولاً بین چند دقیقه تا چند ساعت بعدش. اگه این‌ها رو تجربه کردی، ممکنه به لاتکس حساس باشی.

## اول مطمئن شو
همیشه تقصیر لاتکس نیست. گاهی علتش اسپرم‌کش یا عطریه که توی کاندوم هست. یه کاندوم لاتکسی ساده و بدون افزودنی امتحان کن — اگه مشکلی نبود، یعنی مقصر لاتکس نبوده.

## جایگزین چی داری
کاندوم پلی‌ایزوپرن حس و کشسانیش خیلی نزدیک به لاتکسه ولی اون پروتئین حساسیت‌زا رو نداره. از نظر پیشگیری هم دقیقاً به اندازهٔ لاتکس مؤثره. توی همین فروشگاه هست.

## این رو جدی بگیر
اگه علائمت شدید بود یا نفس کشیدنت سخت شد، حتماً برو پیش پزشک. این مطلب برای آشناییه، جای تشخیص پزشک رو نمی‌گیره.` },

  { slug:'storage-mistakes', title:'۵ اشتباهی که تقریباً همه می‌کنن', created:Date.now()-345600000,
    excerpt:'جیب شلوار، داشبورد ماشین، و کارایی که محافظت رو کم می‌کنن.',
    body:`## ۱. نگه داشتن توی کیف پول یا جیب شلوار
گرما و فشار مداوم به لاتکس آسیب می‌زنه. کاندومی که ماه‌ها توی کیف پولت بوده، دیگه قابل اعتماد نیست. این شایع‌ترین اشتباهه.

## ۲. داشبورد ماشین
تابستون دمای داخل ماشین وحشتناک بالا می‌ره. کاندوم رو جای خنک و دور از نور نگه دار.

## ۳. باز کردن بسته با دندون یا ناخن
احتمال یه پارگی ریز که چشمت نمی‌بینتش رو بالا می‌بره. از همون لبهٔ دندونه‌دار و با انگشت بازش کن.

## ۴. خالی نکردن هوای نوک کاندوم
نوکش باید بین دو انگشت فشرده شه تا هواش بره بیرون. هوای حبس‌شده، شایع‌ترین علت پارگیه.

## ۵. نگاه نکردن به تاریخ انقضا
لاتکس با گذشت زمان شکننده می‌شه. قبل استفاده تاریخ روی بسته رو ببین، و اگه بسته باد کرده یا چسبناک بود، بندازش دور — ارزشش رو نداره.` }
];

const LOCAL_PAGES = [
  { slug:'terms', title:'قوانین و مقررات', body:`با ثبت سفارش در این فروشگاه، شرایط زیر را می‌پذیرید.

## شرایط خرید
- فروش این محصولات صرفاً به افراد بالای ۱۸ سال انجام می‌شود.
- قیمت‌ها به تومان و شامل مالیات بر ارزش افزوده است.
- تصاویر جنبهٔ نمایشی دارند؛ ملاک، مشخصات درج‌شده در صفحهٔ هر کالاست.

## پرداخت
پرداخت به‌صورت کارت‌به‌کارت انجام می‌شود. پس از ثبت سفارش، شمارهٔ کارت و مبلغ به شما نشان داده می‌شود و تصویر رسید را در همان صفحه بارگذاری می‌کنید. سفارش پس از بررسی رسید تأیید می‌شود. پرداخت اینترنتی و پرداخت در محل ارائه نمی‌شود.

## ثبت و تأیید سفارش
پس از ثبت سفارش و تأیید پرداخت، برای هماهنگی نشانی و زمان تحویل تماس گرفته می‌شود. سفارش‌هایی که تا ۲۴ ساعت پرداخت نشوند، به‌طور خودکار لغو می‌شوند.

## ارسال
- تهران و کرج: پیک، تحویل همان روز برای سفارش‌های تا ساعت ۱۶.
- سایر شهرها: پست پیشتاز، ۲ تا ۳ روز کاری.
- بسته‌بندی در تمام روش‌ها بدون درج نام کالا انجام می‌شود.

## مرجوعی
به دلیل ماهیت بهداشتی این کالاها، بسته‌های باز شده قابل مرجوع نیستند. کالای پلمب‌نشده، آسیب‌دیده یا مغایر با سفارش تا ۷ روز قابل مرجوع است و هزینهٔ ارسال مرجوعی بر عهدهٔ فروشگاه است.

## اصالت کالا
تمام محصولات دارای کد رهگیری وارداتی و تاریخ انقضای معتبرند. در صورت مشاهدهٔ مغایرت، وجه به‌طور کامل بازگردانده می‌شود.` },

  { slug:'privacy', title:'حریم خصوصی', body:`حفظ خصوصی بودن خرید شما، اصل اول این فروشگاه است.

## چه اطلاعاتی جمع‌آوری می‌شود
نام، شمارهٔ موبایل، نشانی و کد پستی — فقط به اندازه‌ای که برای ارسال سفارش لازم است. موقعیت مکانی تنها در صورتی ثبت می‌شود که خودتان روی نقشه انتخاب کنید.

## این اطلاعات کجا می‌رود
- در اختیار هیچ شرکت تبلیغاتی یا شخص ثالثی قرار نمی‌گیرد.
- فقط نام، نشانی و شمارهٔ تماس به شرکت حمل‌ونقل داده می‌شود، بدون ذکر محتویات بسته.
- سابقهٔ خرید شما در حساب کاربری‌تان قابل مشاهده است و در تبلیغات استفاده نمی‌شود.

## بسته‌بندی و پیامک
روی کارتن، فاکتور و پیامک‌های پیگیری هیچ اشاره‌ای به نوع کالا وجود ندارد. نام فرستنده یک عنوان خنثی است.

## حذف اطلاعات
هر زمان بخواهید می‌توانید حذف کامل حساب و اطلاعاتتان را درخواست کنید. حداکثر ظرف ۴۸ ساعت انجام می‌شود.` },

  { slug:'contact', title:'راه‌های ارتباط', body:`## پشتیبانی
سؤالتان را در تلگرام یا بله برای ربات فروشگاه بفرستید: @sensacare_bot
هر پیامی که بنویسید به پشتیبانی می‌رسد و همان‌جا جوابتان را می‌دهیم.
هر روز از ساعت ۹ تا ۱۸

## پیگیری سفارش
شمارهٔ فاکتورتان را برای همان ربات بفرستید تا وضعیت سفارش را بگوید.

## ایمیل
sensacareinfo@gmail.com` }
];

/* ============ لایهٔ اتصال به سرور ============
   اگر سرور در دسترس باشد، همه‌چیز از آنجا خوانده و همان‌جا ذخیره می‌شود.
   اگر نباشد، سایت در «حالت محلی» با مرورگر کار می‌کند تا هیچ‌وقت از کار نیفتد. */
const API_BASE = (window.SENSA_API !== undefined) ? window.SENSA_API : '';
let ONLINE = false;
/* تا وقتی این وعده تمام نشده، هنوز معلوم نیست به سرور وصلیم یا نه.
   پنل مدیریت باید منتظرش بماند، وگرنه با دادهٔ قدیمیِ همین مرورگر
   کشیده می‌شود و مدیر خیال می‌کند همان است. */
let bootReady = null;
let bootDone = false;
const tokenOf = k => store.get(k, '');

async function req(path, opt = {}) {
  const headers = { 'Content-Type': 'application/json', ...(opt.headers || {}) };
  if (opt.asAdmin && tokenOf('sensa_atok')) headers.Authorization = 'Bearer ' + tokenOf('sensa_atok');
  if (opt.asUser && tokenOf('sensa_utok')) headers.Authorization = 'Bearer ' + tokenOf('sensa_utok');
  const r = await fetch(API_BASE + path, { ...opt, headers,
    body: opt.body ? JSON.stringify(opt.body) : undefined });
  const d = await r.json().catch(() => ({}));
  if (!r.ok) throw new Error(d.error || 'خطای سرور');
  return d;
}

let articles = store.get('sensa_articles', []);
let pages = store.get('sensa_pages', []);

async function boot() {
  try {
    const d = await req('/api/bootstrap');
    ONLINE = true;
    setTimeout(()=>{try{paintContact();paintHero()}catch(_){}} ,0);
    setTimeout(()=>{try{seoData()}catch(_){}} ,0);
    setTimeout(()=>{try{routeFromPath(false)}catch(_){}} ,0);
    if (d.categories?.length) cats = d.categories;
    if (d.products?.length) products = d.products;
    if (d.menu?.length) menu = d.menu;
    articles = d.articles || [];
    pages = d.pages || [];
    Object.assign(settings, d.settings || {});
    if (d.settings && d.settings.texts && typeof d.settings.texts === 'object'){
      texts = d.settings.texts; saveTexts();
    }
    store.set('sensa_articles', articles); store.set('sensa_pages', pages);

  } catch (e) {
    ONLINE = false;
    if (!articles.length) articles = LOCAL_ARTICLES;
    if (!pages.length) pages = LOCAL_PAGES.map(p => ({ slug: p.slug, title: p.title }));
  }
  bootDone = true;
  applyTexts();
  render(); renderArticles(); updateCart(); paintAcctBtn();
  /* وضعیت معرفی بعد از رسم صفحه پرسیده می‌شود تا باز شدن سایت را
     عقب نیندازد. */
  setTimeout(()=>{try{loadRefState()}catch(_){}} ,0);
}

/* ============ product art ============ */
function art(cat){
  const c=catOf(cat).acc;
  if(cat==='gel') return `<svg viewBox="0 0 100 120" aria-hidden="true">
    <rect x="34" y="3" width="32" height="15" rx="5" fill="${c}"/>
    <path d="M26 22h48a11 11 0 0 1 11 11v72a11 11 0 0 1-11 11H26a11 11 0 0 1-11-11V33a11 11 0 0 1 11-11z" fill="#fff"/>
    <rect x="26" y="50" width="48" height="34" rx="7" fill="${c}" opacity=".14"/>
    <path d="M50 58c7 9 11 14 11 19a11 11 0 0 1-22 0c0-5 4-10 11-19z" fill="${c}"/></svg>`;
  return `<svg viewBox="0 0 112 120" aria-hidden="true">
    <rect x="12" y="12" width="88" height="96" rx="10" fill="#fff"/>
    <path d="M12 22a10 10 0 0 1 10-10h68a10 10 0 0 1 10 10v6H12z" fill="${c}"/>
    <circle cx="56" cy="64" r="23" fill="${c}" opacity=".13"/>
    <path d="M45 64c0-6.5 5-11.5 11-11.5S67 57.5 67 64s-5 11-11 11" fill="none" stroke="${c}" stroke-width="5" stroke-linecap="round"/>
    <path d="M26 96h32" stroke="${c}" stroke-width="4.5" stroke-linecap="round" opacity=".4"/>
    <path d="M12 34v74M100 34v74" stroke="${c}" stroke-width="3" stroke-dasharray="6 6" opacity=".45"/></svg>`;
}
window.__art=art;

/* ============ rails ============ */
const catsEl=document.getElementById('cats'), promoEl=document.getElementById('promo');
const timers=[];
/* سه حالت موجودی، همان‌هایی که در صفحهٔ خود محصول هم نشان داده می‌شود:
   تمام‌شده، رو به اتمام، موجود. */
function stockState(p){
  const n = p.stock===undefined ? 40 : Number(p.stock)||0;
  if(n<=0) return {n, out:true,  txt:'ناموجود', color:'#B91C1C'};
  if(n<=5) return {n, out:false, txt:`فقط ${fa(n)} تا مونده`, color:'#B45309'};
  return {n, out:false, txt:'', color:''};
}
function cardHTML(p,badge){
  const st=stockState(p);
  return `<article class="card${st.out?' out':''}">
    <div class="thumb">${badge||''}${p.tag&&!badge?`<span class="tag">${esc(p.tag)}</span>`:''}
      ${st.out?`<span class="soldout">${esc(T('outBtn'))}</span>`:''}
      ${p.img?`<img src="${esc(p.img)}" alt="${esc(p.n)}" loading="lazy" onerror="this.outerHTML=window.__art('${p.c}')">`:art(p.c)}</div>
    <div class="body">
      <span class="brand">${esc(p.b)}</span><h3>${esc(p.n)}</h3>${rateLine(p.id)}
      <p class="desc">${esc(p.d)}</p>
      ${st.out?'':`<div><span class="price">${money(p.pr)}</span>${p.old?`<span class="old">${money(p.old)}</span>`:''}</div>
      ${p.old&&p.old>p.pr?`<span class="save">${money(p.old-p.pr)} کمتر</span>`:''}`}
      ${st.txt?`<div class="stockline" style="color:${st.color}">● ${st.txt}</div>`:''}
      <button class="add" data-id="${p.id}"${st.out?' disabled':''}>${st.out?T('outBtn'):T('addBtn')}</button>
    </div></article>`;
}
function section(id,acc,tint,badge,title,sub,items,extra){
  return `<section class="cat" id="${id}" style="--acc:${acc};--tint:${tint}">
    <div class="cat-head"><div>
      <span class="badge" style="background:${tint};color:${acc}">${badge}</span>
      <h2>${title}</h2><p>${sub}</p></div>${extra||''}</div>
    <div class="rail-wrap">
      <button class="rail-nav prev" data-nav="prev" data-c="${id}" aria-label="قبلی">›</button>
      <div class="rail" data-rail="${id}">${items}</div>
      <button class="rail-nav next" data-nav="next" data-c="${id}" aria-label="بعدی">‹</button>
    </div>
    <div class="dots" data-dots="${id}"></div></section>`;
}
function initRail(id){
  const rail=document.querySelector(`[data-rail="${id}"]`), dots=document.querySelector(`[data-dots="${id}"]`);
  if(!rail||!rail.children.length) return;
  const step=()=>{const c=rail.querySelector('.card');if(!c)return 200;
    const st=getComputedStyle(rail);
    return c.offsetWidth+(parseFloat(st.columnGap||st.gap)||16)};
  const pages=()=>Math.max(1,Math.ceil((rail.scrollWidth-rail.clientWidth)/step())+1);
  const pos=()=>Math.round(Math.abs(rail.scrollLeft)/step());
  const paint=()=>{const n=pages(),cur=Math.min(pos(),n-1);
    dots.innerHTML=Array.from({length:n},(_,i)=>`<i class="${i===cur?'on':''}" data-i="${i}"></i>`).join('')};
  paint();
  dots.onclick=e=>{const d=e.target.closest('i');if(!d)return;rail.scrollTo({left:-(+d.dataset.i*step()),behavior:'smooth'});restart()};
  const move=dir=>{const end=rail.scrollWidth-rail.clientWidth;
    let next=Math.abs(rail.scrollLeft)+dir*step();
    if(next>end-4)next=dir>0?0:end; if(next<0)next=end;
    rail.scrollTo({left:-next,behavior:'smooth'})};
  rail.addEventListener('scroll',()=>{clearTimeout(rail._t);rail._t=setTimeout(paint,90)},{passive:true});
  const navs=[...document.querySelectorAll(`[data-nav][data-c="${id}"]`)];
  navs.forEach(b=>b.onclick=()=>{move(b.dataset.nav==='next'?1:-1);restart()});
  /* اگر همهٔ کارت‌ها جا شده‌اند، جایی برای رفتن نیست */
  const showNav=()=>{const need=rail.scrollWidth>rail.clientWidth+4;
    navs.forEach(b=>b.hidden=!need); dots.hidden=!need};
  showNav(); addEventListener('resize',showNav);
  const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;
  let t=null;
  const start=()=>{if(reduce||rail.children.length<3)return;t=setInterval(()=>move(1),3800);timers.push(t)};
  const stop=()=>clearInterval(t);
  const restart=()=>{stop();start()};
  ['mouseenter','focusin','touchstart','pointerdown'].forEach(ev=>rail.addEventListener(ev,stop,{passive:true}));
  ['mouseleave','focusout'].forEach(ev=>rail.addEventListener(ev,restart));
  start();
}
let tickT=null;
function tick(){
  clearInterval(tickT);
  const el=document.querySelector('#timer span'); if(!el)return;
  const run=()=>{const now=new Date(),end=new Date(now);end.setHours(23,59,59,999);
    let s=Math.max(0,Math.floor((end-now)/1000));
    el.textContent=faN(`${String(Math.floor(s/3600)).padStart(2,'0')}:${String(Math.floor(s%3600/60)).padStart(2,'0')}:${String(s%60).padStart(2,'0')}`)};
  run(); tickT=setInterval(run,1000);
}
/* کالای تمام‌شده نباید وسط قفسه باشد. هرجا فهرستی از کالا نشان می‌دهیم،
   ناموجودها می‌روند ته — ترتیب خودشان و ترتیب موجودها هر دو حفظ می‌شود،
   فقط دو دسته از هم جدا می‌شوند. */
const stockLast = list => [...list].sort((a,b)=>
  (stockState(a).out?1:0) - (stockState(b).out?1:0));

function renderPromo(){
  const deals=stockLast(products.filter(p=>p.old&&p.old>p.pr).sort((a,b)=>(b.old-b.pr)/b.old-(a.old-a.pr)/a.old));
  const best=stockLast(products.filter(p=>(p.tag||'').includes('پرفروش')).concat(products.filter(p=>!(p.tag||'').includes('پرفروش')))).slice(0,8);
  let html='';
  if(deals.length) html+=`<div class="band deals">${section('deals','var(--red)','#FFE6EC',
    `${fa(deals.length)} کالای تخفیف‌دار`,'پیشنهاد ویژه','تا آخر امروز فرصت داری',
    deals.map(p=>cardHTML(p,`<span class="off">${fa(Math.round((p.old-p.pr)/p.old*100))}٪ تخفیف</span>`)).join(''),
    `<div class="timer" id="timer"><span>--:--:--</span><small>تا پایان</small></div>`)}</div>`;
  html+=section('best','#1A0713','#FFE6EC','انتخاب بقیه','پرفروش‌ترین‌ها','اینا رو بقیه بیشتر می‌خرن',
    best.map((p,i)=>cardHTML(p,`<span class="rank">${fa(i+1)}</span>`)).join(''));
  promoEl.innerHTML=html; initRail('deals'); initRail('best'); tick();
}
function render(){
  timers.forEach(clearInterval); timers.length=0;
  catsEl.innerHTML=cats.map(c=>{
    const list=stockLast(products.filter(p=>p.c===c.id));
    /* ردیف افقی فقط چند کالا نشان می‌دهد؛ این دکمه راه رفتن به صفحهٔ
       کاملِ همان دسته است، با فیلتر و ترتیب خودش. */
    const more=`<a class="cat-all" href="/c/${encodeURIComponent(c.id)}"
        style="--acc:${c.acc};--tint:${c.tint}">همهٔ ${esc(c.name)}
        <span aria-hidden="true">←</span></a>`;
    return section('c-'+c.id,c.acc,c.tint,`${fa(list.length)} محصول`,c.name,c.sub,
      list.map(p=>cardHTML(p)).join('')||'<p class="empty">فعلاً چیزی توی این دسته نداریم.</p>',
      more)}).join('');
  cats.forEach(c=>initRail('c-'+c.id));
  renderPromo(); renderMenu();
}

/* ============ cart ============ */
const cart=new Map();
const drawer=document.getElementById('drawer'),overlay=document.getElementById('overlay'),dBody=document.getElementById('dBody');
function onAdd(e){const b=e.target.closest('.add');if(!b)return;
  /* اگر بین باز بودن صفحه و کلیک، کالا تمام شده باشد */
  const pr=products.find(x=>x.id===b.dataset.id);
  if(pr&&stockState(pr).out){toast('این کالا فعلاً ناموجود است.');return}
  cart.set(b.dataset.id,(cart.get(b.dataset.id)||0)+1);
  persistCart(); ev('cart');
  b.textContent='اضافه شد ✓';b.classList.add('on');
  setTimeout(()=>{b.textContent=T('addBtn');b.classList.remove('on')},1200);
  updateCart()}
catsEl.addEventListener('click',onAdd); promoEl.addEventListener('click',onAdd);
/* ---------- قیف فروش ----------
   فقط همین که «به سبد اضافه شد» یا «ثبت سفارش شروع شد» را می‌فرستیم.
   نه نام کالا، نه شماره، نه شناسه — هیچ‌چیزی که بشود با آن فهمید چه کسی
   چه چیزی نگاه کرده. هر مرحله در هر بازدید یک‌بار، وگرنه آمار دروغ می‌شود. */
const evSent = {};
function ev(k){
  if(evSent[k]) return; evSent[k] = true;
  try{ if(sessionStorage.getItem('sensa_ev_'+k)) return;
       sessionStorage.setItem('sensa_ev_'+k,'1') }catch(_){}
  if(!ONLINE) return;
  try{ fetch('/api/ev',{method:'POST',headers:{'Content-Type':'application/json'},
       body:JSON.stringify({k}),keepalive:true}).catch(()=>{}) }catch(_){}
}

const subtotal=()=>[...cart].reduce((s,[id,q])=>{const p=products.find(x=>x.id===id);return s+(p?p.pr*q:0)},0);
const itemCount=()=>[...cart].reduce((s,[,q])=>s+q,0);
function updateCart(){
  [...cart].forEach(([id])=>{if(!products.find(x=>x.id===id))cart.delete(id)});
  document.getElementById('count').textContent=fa(itemCount());
  const tbc=document.getElementById('tbCount');
  if(tbc){tbc.textContent=fa(itemCount());tbc.hidden=itemCount()===0}
  document.getElementById('total').textContent=money(subtotal());
  try{ paintPackHint() }catch(_){}
  dBody.innerHTML=cart.size?[...cart].map(([id,q])=>{const p=products.find(x=>x.id===id);
    return `<div class="line">${p.img?`<img class="sq" src="${esc(p.img)}" alt="">`:`<span class="sq"></span>`}
      <div><h4>${esc(p.n)}</h4><span class="p">${money(p.pr)}</span></div>
      <div class="qty"><button data-d="-1" data-id="${id}" aria-label="کاهش">−</button><span>${fa(q)}</span>
      <button data-d="1" data-id="${id}" aria-label="افزایش">+</button></div></div>`}).join('')
    :'<p class="empty">فعلاً سبدت خالیه.<br>یه چیزی از بالا انتخاب کن.</p>';
}
dBody.onclick=e=>{const b=e.target.closest('button[data-d]');if(!b)return;
  const q=(cart.get(b.dataset.id)||0)+ +b.dataset.d;
  q<=0?cart.delete(b.dataset.id):cart.set(b.dataset.id,q);persistCart();updateCart()};
const openD=()=>{drawer.classList.add('open');overlay.classList.add('open')};
const closeD=()=>{drawer.classList.remove('open');overlay.classList.remove('open')};
document.getElementById('openCart').onclick=openD;
document.getElementById('closeCart').onclick=closeD;
overlay.onclick=closeD;

/* ============ shipping ============
   نرخ‌ها تقریبی و قابل ویرایش‌اند. برای اتصال واقعی به الوپیک/اسنپ‌موتور
   فقط تابع quote() را با فراخوانی API خودتان جایگزین کنید (کلید باید روی سرور بماند). */
/* ═══ استان‌ها و منطقهٔ ارسال ═══
   z1 = نزدیک، z2 = متوسط، z3 = دور  |  ex = پیک (تهران و کرج) */
const PROVINCES=[
  ['tehran','تهران','ex'],           ['karaj','البرز (کرج)','ex'],
  ['qom','قم','z1'],                 ['qazvin','قزوین','z1'],
  ['semnan','سمنان','z1'],           ['markazi','مرکزی (اراک)','z1'],
  ['zanjan','زنجان','z1'],           ['isfahan','اصفهان','z1'],
  ['hamedan','همدان','z1'],          ['gilan','گیلان (رشت)','z1'],
  ['mazandaran','مازندران (ساری)','z1'],
  ['tabriz','آذربایجان شرقی (تبریز)','z2'], ['urmia','آذربایجان غربی (ارومیه)','z2'],
  ['ardabil','اردبیل','z2'],         ['kordestan','کردستان (سنندج)','z2'],
  ['kermanshah','کرمانشاه','z2'],    ['lorestan','لرستان (خرم‌آباد)','z2'],
  ['khuzestan','خوزستان (اهواز)','z2'], ['yazd','یزد','z2'],
  ['fars','فارس (شیراز)','z2'],      ['kerman','کرمان','z2'],
  ['golestan','گلستان (گرگان)','z2'],['mashhad','خراسان رضوی (مشهد)','z2'],
  ['chaharmahal','چهارمحال (شهرکرد)','z2'],
  ['ilam','ایلام','z3'],             ['bushehr','بوشهر','z3'],
  ['kohgiluyeh','کهگیلویه و بویراحمد','z3'], ['hormozgan','هرمزگان (بندرعباس)','z3'],
  ['sistan','سیستان و بلوچستان','z3'],['khorasan_j','خراسان جنوبی (بیرجند)','z3'],
  ['khorasan_sh','خراسان شمالی (بجنورد)','z3']
];
const CITY_NAME=Object.fromEntries(PROVINCES.map(p=>[p[0],p[1]]));
const ZONE=Object.fromEntries(PROVINCES.map(p=>[p[0],p[2]]));
const EXPRESS_CITIES=PROVINCES.filter(p=>p[2]==='ex').map(p=>p[0]);

/* نرخ‌ها — از پنل مدیریت قابل تغییرند */
const SHIP_EXPRESS=400000;   /* ارسال سریع — فقط تهران و کرج */
const SHIP_POST=250000;      /* پست پیشتاز — همهٔ ایران */

const METHODS=[
  {id:'express', name:'ارسال سریع',  eta:'همین امروز می‌رسه', icon:'🛵', ex:true},
  {id:'post',    name:'پست پیشتاز',  eta:'۲ تا ۳ روز کاری',  icon:'📮', ex:false}
];
let pin=null, distanceKm=6;
function postCost(){ return settings.shipPost || (settings.shipZones||{}).z1 || SHIP_POST }
function expressCost(){ return settings.shipExpress || SHIP_EXPRESS }
function shipCost(city){ return ZONE[city] ? postCost() : null }
function quote(m,city,goods){
  const z=ZONE[city]; if(!z) return null;
  if(m.ex && z!=='ex') return null;       /* ارسال سریع فقط تهران و کرج */
  const cost = m.ex ? expressCost() : postCost();
  const free = settings.freeOver||0;
  return (free>0 && goods>=free) ? 0 : cost;
}
function availableMethods(city){return METHODS.map(m=>({m,cost:quote(m,city,subtotal())})).filter(x=>x.cost!==null)}

/* ============ checkout ============ */
const sheet=document.getElementById('checkoutSheet');
let map=null, marker=null, chosen=null;
const $=id=>document.getElementById(id);

document.getElementById('toCheckout').onclick=()=>{
  if(!cart.size){toast('سبدت خالیه!');return}
  closeD(); ev('checkout');
  sheet.classList.add('open'); goStep(1);
  const u=authUser();               /* ورود اجباری نیست — فقط اگر قبلاً وارد شده، پر می‌شود */
  if(u){ $('cName').value=u.name||''; $('cPhone').value=faN(u.phone||'');
    if(u.city)$('cCity').value=u.city;
    if(u.address)$('cAddr').value=u.address;
    if(u.postal)$('cPost').value=faN(u.postal); }
  setTimeout(initMap,220);
};
$('closeCo').onclick=()=>sheet.classList.remove('open');
sheet.onclick=e=>{if(e.target===sheet)sheet.classList.remove('open')};

function goStep(n){
  $('stepInfo').style.display=n===1?'':'none';
  $('stepShip').style.display=n===2?'':'none';
  $('stepDone').style.display=n===3?'':'none';
  $('s1').className=n>=1?'on':''; $('s2').className=n>=2?'on':''; $('s3').className=n>=3?'on':'';
  $('coTitle').textContent=['','کجا برات بفرستیم؟','چطور برسه دستت؟','ثبت شد!'][n];
  sheet.scrollTop=0;
}
async function initMap(){
  if(map)return;
  try{ await loadLeaflet() }
  catch(e){ $('map').innerHTML='<p class="empty">نقشه در دسترس نیست.</p>'; return }
  if(map||!window.L)return;
  try{
    map=L.map('map',{scrollWheelZoom:false}).setView([35.7,51.38],12);
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap'}).addTo(map);
    map.on('click',e=>setPin(e.latlng.lat,e.latlng.lng));
  }catch(e){$('map').innerHTML='<p class="empty">نقشه در دسترس نیست.</p>'}
}
function setPin(lat,lng){
  pin={lat,lng};
  if(!map)return;
  if(marker)marker.setLatLng([lat,lng]); else marker=L.marker([lat,lng]).addTo(map);
  map.setView([lat,lng],15);
  $('geoTxt').textContent='گرفتیمش ✓';
  const c=$('cCity').value, center=c==='karaj'?[35.84,50.94]:[35.7,51.38];
  distanceKm=Math.max(2,Math.min(28,Math.round(Math.hypot((lat-center[0])*111,(lng-center[1])*91))||6));
}
$('geoBtn').onclick=()=>{
  if(!navigator.geolocation){toast('مرورگرت موقعیت‌یابی نداره.');return}
  $('geoTxt').textContent='دارم پیدات می‌کنم…';
  navigator.geolocation.getCurrentPosition(
    p=>setPin(p.coords.latitude,p.coords.longitude),
    ()=>{$('geoTxt').textContent='اجازه ندادی — خودت روی نقشه بزن.'},{timeout:9000});
};
$('geoClear').onclick=()=>{pin=null;if(marker&&map){map.removeLayer(marker);marker=null}$('geoTxt').textContent='روی نقشه بزن تا پین جابه‌جا شه.'};
$('cCity').onchange=()=>{
  const c=$('cCity').value;
  const CENTER={tehran:[35.7,51.38],karaj:[35.84,50.94],mashhad:[36.3,59.6],isfahan:[32.65,51.67],
    fars:[29.6,52.53],tabriz:[38.07,46.3],qom:[34.64,50.88],gilan:[37.28,49.58],
    mazandaran:[36.56,53.06],khuzestan:[31.32,48.67],kerman:[30.29,57.06],yazd:[31.9,54.37],
    hormozgan:[27.19,56.28],sistan:[29.5,60.86]};
  if(map&&!pin){map.setView(CENTER[c]||[32.5,54],c?9:5)}
  if($('stepShip').style.display!=='none') renderShips();
};
function validInfo(){
  let ok=true;
  const set=(id,cond)=>{$(id).classList.toggle('show',!cond); if(!cond)ok=false};
  set('eName',$('cName').value.trim().length>2);
  set('ePhone',/^09\d{9}$/.test(enN($('cPhone').value).replace(/\s/g,'')));
  set('eCity',!!$('cCity').value);
  set('ePost',/^\d{10}$/.test(enN($('cPost').value).replace(/[\s-]/g,'')));
  set('eAddr',$('cAddr').value.trim().length>9);
  return ok;
}
$('toShip').onclick=()=>{ if(!validInfo()){toast('چندتا مورد مونده.');return} goStep(2); renderShips() };
$('backInfo').onclick=()=>goStep(1);

function renderShips(){
  const city=$('cCity').value, list=availableMethods(city);
  $('shipCityNote').textContent = EXPRESS_CITIES.includes(city)
    ? `برای ${CITY_NAME[city]} با پیک می‌فرستیم، همون روز. هزینه‌ش ${money(shipCost(city))} است.`
    : `برای ${CITY_NAME[city]||'این استان'} با پست پیشتاز می‌فرستیم — ${money(shipCost(city))}، ۲ تا ۳ روز کاری.`;
  if(!list.find(x=>x.m.id===chosen)) chosen=list[0].m.id;
  paintPays();
  $('ships').innerHTML=list.map(({m,cost})=>`
    <label class="ship ${chosen===m.id?'on':''}" data-m="${m.id}">
      <span class="ic2">${m.icon}</span>
      <span><b>${m.name}</b><small>${m.eta}</small></span>
      <span class="cost">${cost===0?'رایگان':money(cost)}</span>
    </label>`).join('');
  $('ships').onclick=e=>{const l=e.target.closest('.ship');if(!l)return;chosen=l.dataset.m;renderShips()};
  paintSum();
}
let payMethod = 'card';
const tgUser = () => (settings.telegram || 'siamak_la').replace('@','');
function paintPays(){
  $('pays').innerHTML=`<label class="ship on" style="cursor:default">
      <span class="ic2">📲</span>
      <span><b>کارت به کارت</b><small>بعد از ثبت سفارش، شمارهٔ فاکتورت را در پیام‌رسان می‌فرستی و شماره کارت می‌گیری</small></span>
    </label>`;
}

/* کد تخفیف. مقدارش را سرور می‌گوید، نه اینجا — این فقط نمایش است. */
/* ---------- منبع بازدید ----------
   «این خرید از کجا آمد؟» تا امروز جوابی نداشت، یعنی هر معرفی یا تبلیغی
   در تاریکی انجام می‌شد.

   اولین منبع نگه داشته می‌شود نه آخرین: کسی که از تلگرام آمده، مقاله‌ای
   خوانده و سه روز بعد مستقیم برگشته و خریده، همچنان خریدِ تلگرام است.
   بعد از ثبت اولین سفارش پاک می‌شود تا خریدِ بعدیِ همان آدم دوباره به
   حساب همان کانال نوشته نشود.

   هیچ چیزِ شخصی‌ای اینجا نیست: فقط یک کلمه، و فقط در مرورگر خودش. */
const SRC_KEY='sensa_src';
function captureSource(){
  try{
    if(localStorage.getItem(SRC_KEY)) return;          /* اولین منبع می‌ماند */
    const q=new URLSearchParams(location.search);
    let v=q.get('s')||q.get('utm_source')||'';
    if(!v && document.referrer){
      try{
        const h=new URL(document.referrer).hostname.replace(/^www\./,'');
        /* بازگشت از خود سایت منبع نیست */
        if(h && h!==location.hostname) v=h;
      }catch(e){}
    }
    localStorage.setItem(SRC_KEY, v||'direct');
  }catch(e){ /* مرورگر خصوصی؟ بی‌خیال؛ نباید چیزی بشکند */ }
}
function orderSource(){
  try{ return localStorage.getItem(SRC_KEY)||'direct' }catch(e){ return 'direct' }
}

/* کد معرف هم مثل منبع، اولین بار گرفته می‌شود و می‌ماند تا خرید.
   جدا نگه داشته شده چون عمرش فرق می‌کند: منبع بعد از خرید پاک می‌شود،
   این هم — ولی اگر سرور کد را نپذیرد (مثلاً خریدار تازه‌وارد نباشد)
   هیچ اتفاقی نمی‌افتد و کاربر هم پیام خطایی نمی‌بیند. */
const REF_KEY='sensa_ref';
function captureRef(){
  try{
    /* حتماً ref، نه r: پارامتر r از قبل مالِ لینکِ دعوت به نوشتن نظر
       است و اگر اینجا هم همان را می‌خواندیم، هر کسی که با لینک معرفی
       می‌آمد یک درخواست بی‌فایدهٔ review-invite هم می‌زد که با ۴۰۱
       برمی‌گشت. */
    const v=new URLSearchParams(location.search).get('ref');
    if(v) localStorage.setItem(REF_KEY, v.trim().toUpperCase().slice(0,12));
  }catch(e){}
}
function orderRef(){
  try{ return localStorage.getItem(REF_KEY)||'' }catch(e){ return '' }
}
captureSource(); captureRef();

let coupon={code:'',amount:0};
async function applyCoupon(){
  const code=$('cCoupon').value.trim().toUpperCase(), msg=$('couponMsg');
  if(!code){ coupon={code:'',amount:0}; msg.textContent=''; msg.style.color=''; paintSum(); return }
  msg.style.color=''; msg.textContent='یک لحظه…';
  try{
    const r=await req('/api/coupon/check',{method:'POST',body:{code,goods:subtotal()}});
    coupon={code:r.code,amount:r.amount};
    msg.style.color='#166534'; msg.textContent=`کد «${r.code}» اعمال شد — ${money(r.amount)} کمتر.`;
  }catch(e){
    coupon={code:'',amount:0};
    msg.style.color='var(--red)'; msg.textContent=e.message||'این کد معتبر نیست.';
  }
  paintSum();
}
/* تخفیف پک — همان چیزی که سرور هم حساب می‌کند، اینجا فقط برای نشان دادن. */
function packInfo(){
  const min=+(settings.packMin??3), pct=+(settings.packPct??10), q=itemCount(), g=subtotal();
  if(!min||!pct) return {on:false,left:0,amount:0,min,pct};
  return { on:q>=min, left:Math.max(0,min-q), amount:q>=min?Math.round(g*pct/100):0, min, pct };
}
function paintPackHint(){
  const el=$('packHint'); if(!el) return;
  const p=packInfo(), free=+(settings.freeOver||0), g=subtotal();
  const bits=[];
  if(p.min&&p.pct){
    bits.push(p.on
      ? `<span style="color:#166534">✓ تخفیف پک ${fa(p.pct)}٪ فعال شد — ${money(p.amount)} کمتر</span>`
      : `${fa(p.left)} قلم دیگه اضافه کن تا ${fa(p.pct)}٪ تخفیف پک بگیری`);
  }
  if(free>0&&g>0){
    bits.push(g>=free
      ? '<span style="color:#166534">✓ ارسال این سفارش رایگانه</span>'
      : `${money(free-g)} دیگه بخری، ارسال رایگان می‌شه`);
  }
  el.innerHTML=bits.join('<br>');
  el.style.display=bits.length?'':'none';
}
function paintSum(){
  const city=$('cCity').value, m=METHODS.find(x=>x.id===chosen);
  const ship=quote(m,city,subtotal())||0, goods=subtotal();
  /* اگر سبد بعد از گرفتن کد عوض شود، تخفیف نباید از خودِ خرید بیشتر شود */
  /* کد تخفیف و تخفیف پک با هم جمع نمی‌شوند — هرکدام بیشتر بود، همان.
     دقیقاً همان قاعده‌ای که سرور هم اعمال می‌کند. */
  /* تخفیف معرفی هم در همین یک جایگاه است، پس با آن دو مقایسه می‌شود.
     سرور حرف آخر را می‌زند؛ این فقط برای این است که خریدار پیش از
     پرداخت ببیند چه خبر است. */
  const refOff = refCheck.ok ? Math.min(refCheck.friend||0, goods) : 0;
  const off=Math.min(Math.max(coupon.amount||0, packInfo().amount||0, refOff), goods);
  const viaRef  = off>0 && off===refOff && off!==(coupon.amount||0) && off!==packInfo().amount;
  const viaPack = off>0 && off===packInfo().amount && off!==(coupon.amount||0) && !viaRef;
  const label = viaRef ? 'معرفی دوستت' : (viaPack ? 'پک' : esc(coupon.code));
  /* اعتبارِ خودِ کاربر روی تخفیف سوار می‌شود، دقیقاً مثل سرور */
  const cred = Math.min(myCredit||0, Math.max(0, goods-off));
  $('sum').innerHTML=`
    <div><span>کالاها (${fa(itemCount())} قلم)</span><span>${money(goods)}</span></div>
    ${off>0?`<div style="color:#166534"><span>تخفیف — ${label}</span><span>−${money(off)}</span></div>`:''}
    ${cred>0?`<div style="color:#166534"><span>اعتبار معرفی تو</span><span>−${money(cred)}</span></div>`:''}
    <div><span>ارسال — ${m.name}</span><span>${ship===0?'رایگان':money(ship)}</span></div>
    ${(settings.freeOver>0&&goods<settings.freeOver)?`<div style="color:var(--red)"><span>تا ارسال رایگان</span><span>${money(settings.freeOver-goods)}</span></div>`:''}
    <div class="big"><span>جمعاً می‌شه</span><span>${money(Math.max(0,goods-off-cred)+ship)}</span></div>`;
}

/* وضعیت کد معرف و اعتبار خودمان. یک‌بار پرسیده می‌شود و در حافظه
   می‌ماند تا هر بار باز شدن سبد یک درخواست تازه نزند. */
let refCheck={ok:false,friend:0}, myCredit=0;
async function loadRefState(){
  if(!ONLINE) return;
  const code=orderRef();
  if(code && settings.refOn!==false){
    try{ const r=await req('/api/referral/check?code='+encodeURIComponent(code));
         refCheck={ok:!!r.ok, friend:r.friend||0} }catch(e){}
  }
  if(authUser() && settings.refOn!==false){
    try{ const d=await req('/api/me/referral',{asUser:true}); myCredit=d&&d.on?(d.credit||0):0 }catch(e){}
  }
  if(refCheck.ok||myCredit>0) try{ paintSum() }catch(e){}
}
$('applyCoupon').onclick=applyCoupon;
$('cCoupon').onkeydown=e=>{ if(e.key==='Enter'){ e.preventDefault(); applyCoupon() } };
let lastOrder=null;
$('placeOrder').onclick=()=>{
  const u=authUser(), ph=enN($('cPhone').value).replace(/[\s-]/g,'');
  /* اگر با همین شماره وارد شده، مستقیم ثبت کن. وگرنه شماره را با کد تأیید کن. */
  if(u && u.phone===ph) return submitOrder();
  openAuth(()=>submitOrder(), ph, true);
};

/* عکس گوشی چند مگابایت است و آپلودش روی اینترنت موبایل طول می‌کشد.
   قبل از فرستادن، در خود مرورگر کوچک و فشرده‌اش می‌کنیم. */
function shrinkImage(file, maxSide=1600, quality=.82){
  return new Promise((res,rej)=>{
    if(!/^image\//.test(file.type)) return rej(new Error('فایل باید عکس باشد'));
    const fr=new FileReader();
    fr.onerror=()=>rej(new Error('فایل خوانده نشد'));
    fr.onload=()=>{
      const im=new Image();
      im.onerror=()=>rej(new Error('عکس باز نشد'));
      im.onload=()=>{
        let {width:w,height:h}=im;
        const sc=Math.min(1,maxSide/Math.max(w,h));
        w=Math.round(w*sc); h=Math.round(h*sc);
        const cv=document.createElement('canvas'); cv.width=w; cv.height=h;
        cv.getContext('2d').drawImage(im,0,0,w,h);
        try{ res(cv.toDataURL('image/jpeg',quality)) }
        catch(e){ rej(new Error('عکس آماده نشد')) }
      };
      im.src=fr.result;
    };
    fr.readAsDataURL(file);
  });
}

/* عکس محصول، هرچه باشد، پیش از ذخیره این مسیر را رد می‌کند:
   ۱ — روی بوم سفید می‌نشیند. عکس‌هایی که پس‌زمینهٔ شفاف دارند (بیشترِ
       عکس‌های محصول همین‌طورند) در تم شبِ پنل روی زمینهٔ #3D1020
       می‌افتادند و سیاه دیده می‌شدند.
   ۲ — کامل توی کادر جا می‌شود، نه اینکه لبه‌هایش بریده شود. قبلاً عکس
       ۳۰۲۴×۴۰۳۲ گوشی داخل کادر مربع، از بالا و پایین قیچی می‌شد.
   ۳ — مربع و حداکثر ۱۰۰۰ پیکسل و فشرده می‌شود. عکس خام گوشی چند مگابایت
       است؛ سرور بالای حدود ۴.۵ مگابایت اصلاً قبولش نمی‌کرد و پایین‌تر از
       آن هم برای اینترنت موبایلِ مشتری سنگین بود. */
const IMG_CAP = 400000;   /* نویسه — اندازه‌گیری شد که سرور بالای ۵۲۴۲۸۸ نویسه
                             رشته را می‌بُرد و عکس نیمه‌سیاه ذخیره می‌شد */
function squareImage(file, side=1000, quality=.82){
  return new Promise((res,rej)=>{
    if(!/^image\//.test(file.type)) return rej(new Error('فایل باید عکس باشد.'));
    const fr=new FileReader();
    fr.onerror=()=>rej(new Error('فایل خوانده نشد.'));
    fr.onload=()=>{
      const im=new Image();
      im.onerror=()=>rej(new Error('این فایل باز نشد. اگر از آیفون است، یک‌بار در خود گوشی ذخیره‌اش کنید تا JPG شود.'));
      im.onload=()=>{
        const cv=document.createElement('canvas'); cv.width=cv.height=side;
        const x=cv.getContext('2d');
        x.fillStyle='#fff'; x.fillRect(0,0,side,side);
        const sc=Math.min(side/im.width, side/im.height);
        const w=Math.round(im.width*sc), h=Math.round(im.height*sc);
        x.drawImage(im,Math.round((side-w)/2),Math.round((side-h)/2),w,h);
        /* تا وقتی زیر سقف نیامده، کیفیت و بعد اندازه را کم می‌کنیم.
           هیچ عکسی نباید نصفه ذخیره شود. */
        const enc=q=>{
          let u=''; try{ u=cv.toDataURL('image/webp',q) }catch(e){}
          if(!/^data:image\/webp/.test(u)) u=cv.toDataURL('image/jpeg',q);
          return u;
        };
        let url=enc(quality), q=quality;
        while(url.length>IMG_CAP && q>0.4){ q-=0.1; url=enc(q) }
        if(url.length>IMG_CAP){
          const half=document.createElement('canvas');
          half.width=half.height=Math.round(side*0.7);
          const hx=half.getContext('2d');
          hx.fillStyle='#fff'; hx.fillRect(0,0,half.width,half.height);
          hx.drawImage(cv,0,0,half.width,half.height);
          let u=''; try{ u=half.toDataURL('image/webp',0.8) }catch(e){}
          if(!/^data:image\/webp/.test(u)) u=half.toDataURL('image/jpeg',0.8);
          url=u;
        }
        if(url.length>IMG_CAP) return rej(new Error('این عکس حتی بعد از فشرده‌سازی هم بزرگ است. یک عکس ساده‌تر بگذارید.'));
        res({url, kb:Math.round(url.length*3/4/1024)});
      };
      im.src=fr.result;
    };
    fr.readAsDataURL(file);
  });
}

async function submitOrder(){
  const city=$('cCity').value, m=METHODS.find(x=>x.id===chosen);
  const ship=quote(m,city,subtotal())||0;
  const payload={
    phone:enN($('cPhone').value).replace(/[\s-]/g,''), name:$('cName').value.trim(),
    city, address:$('cAddr').value.trim(), postal:enN($('cPost').value).replace(/[\s-]/g,''),
    note:$('cNote').value.trim(), wantsInvoice: $('cWantInv').checked?1:0,
    lat:pin?pin.lat:null, lng:pin?pin.lng:null,
    method:m.id, methodName:m.name, ship, coupon:coupon.code||'',
    items:[...cart].map(([id,q])=>({id,q})),
    guest: authUser()?0:1, payMethod, src: orderSource(), ref: orderRef()
  };
  let o=null;
  if(ONLINE){
    try{
      const r=await req('/api/orders',{method:'POST',body:payload});
      o={id:r.id, invoice:r.invoice, at:Date.now(), created:Date.now(), ...payload, methodName:m.name,
         goods:r.goods, total:r.total, status:'ثبت شده',
         items:[...cart].map(([id,q])=>{const p=products.find(x=>x.id===id);return{id,n:p.n,c:p.c,pr:p.pr,q}})};
      /* سرور منبع را ثبت کرد؛ پاکش می‌کنیم تا خرید بعدیِ همین آدم
         دوباره به حساب همان کانال نوشته نشود. */
      try{ localStorage.removeItem(SRC_KEY); localStorage.removeItem(REF_KEY) }catch(e){}
    }catch(e){ toast(e.message||'ثبت نشد، دوباره امتحان کن.'); return }
  }
  if(!o){
    o={id:'S'+Date.now().toString().slice(-8), at:Date.now(), created:Date.now(), ...payload,
       methodName:m.name, goods:subtotal(), total:subtotal()+ship, status:'ثبت شده',
       items:[...cart].map(([id,q])=>{const p=products.find(x=>x.id===id);return{id,n:p.n,c:p.c,pr:p.pr,q}})};
  }
  orders.push(o); saveOrders(); lastOrder=o;
  const uu=authUser();
  if(uu){ uu.name=o.name; uu.city=o.city; uu.address=o.address; uu.postal=o.postal;
          uu.orders=(uu.orders||0)+1; uu.spent=(uu.spent||0)+o.total; saveUsers();
          if(ONLINE) req('/api/me',{method:'PATCH',asUser:true,body:{name:o.name,city:o.city,address:o.address,postal:o.postal}}).catch(()=>{}) }
  $('doneSum').innerHTML=`<div style="font-size:13.5px;line-height:2">
    <b>${esc(o.name)}</b> · ${faN(o.phone)}<br>${CITY_NAME[o.city]} — ${esc(o.address)}<br>
    روش ارسال: ${o.methodName} · مبلغ: <b>${money(o.total)}</b></div>`;
  cart.clear(); persistCart(); updateCart();

  /* کارت به کارت ← نمایش فاکتور و لینک پیام‌رسان‌ها */
  goStep(3);
  const inv = o.invoice || o.id;
  $('doneTxt').textContent = (settings.card||{}).number
    ? 'سفارشت ثبت شد. مبلغ را به کارت زیر واریز کن و عکس فیش را همین‌جا بفرست.'
    : 'سفارشت ثبت شد. برای پرداخت، شمارهٔ فاکتور را در تلگرام یا بله بفرست.';
  const msg=encodeURIComponent(`سلام، فاکتور ${faN(inv)} به مبلغ ${money(o.total)}. برای پرداخت راهنماییم کن.`);
  const card=settings.card||{}, cnum=(card.number||'').replace(/\D/g,'');
  const cardBlock = cnum ? `
      <div style="background:#fff;border:1px solid var(--line);border-radius:14px;padding:14px;margin-top:12px">
        <div style="font-size:12px;color:var(--body);margin-bottom:6px">شمارهٔ کارت${card.bank?' — '+esc(card.bank):''}</div>
        <div style="font-size:20px;font-weight:800;letter-spacing:2px;direction:ltr;text-align:center" id="cardNo">${faN(cnum.replace(/(\d{4})(?=\d)/g,'$1-'))}</div>
        ${card.holder?`<div style="font-size:13px;text-align:center;margin-top:6px">به نام <b>${esc(card.holder)}</b></div>`:''}
        <button class="mini" id="copyCard" style="padding:10px;width:100%;margin-top:10px">کپی شمارهٔ کارت</button>
      </div>` : '';

  $('doneSum').innerHTML=`<div style="font-size:13.5px;line-height:2.1">
      <div style="background:#fff;border:1px dashed var(--red);border-radius:12px;padding:12px;text-align:center">
        <div style="font-size:12px;color:var(--body)">شمارهٔ فاکتور</div>
        <div style="font-size:23px;font-weight:800;letter-spacing:1px;direction:ltr" id="invNo">${esc(faN(inv))}</div>
      </div>
      ${cardBlock}
      <div style="margin-top:12px">مبلغ قابل پرداخت: <b>${money(o.total)}</b><br>
      <span class="unpaid-badge">در انتظار پرداخت</span></div></div>

    <div style="margin-top:14px">
      <button class="btn-main" id="upRcpt" style="width:100%;padding:13px">📎 فرستادن عکس فیش</button>
      <input type="file" id="rcptFile" accept="image/*" style="display:none">
      <p class="hint" id="rcptMsg" style="text-align:center;margin-top:7px">
        بعد از واریز، عکس فیش را همین‌جا بفرست. تأیید که شد خبرت می‌کنیم.</p>
    </div>

    <div style="display:grid;gap:9px;margin-top:10px">
      <button class="mini" id="copyInv" style="padding:11px">کپی شمارهٔ فاکتور</button>
      <p class="hint" style="text-align:center;margin:2px 0">اگر سؤالی داشتی:</p>
      <a class="mini" href="https://t.me/${tgUser()}?text=${msg}" target="_blank" rel="noopener"
         style="text-align:center;padding:11px;text-decoration:none">تلگرام</a>
      <a class="mini" href="https://ble.ir/${tgUser()}" target="_blank" rel="noopener"
         style="text-align:center;padding:11px;text-decoration:none">بله</a>
    </div>`;

  setTimeout(()=>{
    const c=$('copyInv'); if(c) c.onclick=()=>{
      navigator.clipboard?.writeText(inv).then(()=>toast('کپی شد: '+inv),()=>{}) };
    const cc=$('copyCard'); if(cc) cc.onclick=()=>{
      navigator.clipboard?.writeText(cnum).then(()=>toast('شمارهٔ کارت کپی شد'),()=>{}) };
    const btn=$('upRcpt'), file=$('rcptFile'), msgEl=$('rcptMsg');
    if(btn&&file){
      btn.onclick=()=>file.click();
      file.onchange=async e=>{
        const f=e.target.files[0]; if(!f) return;
        btn.disabled=true; btn.textContent='در حال فرستادن…';
        try{
          const dataUrl=await shrinkImage(f);
          await req(`/api/orders/${encodeURIComponent(inv)}/receipt`,{method:'POST',body:{image:dataUrl,phone:o.phone}});
          btn.textContent='✅ فیش فرستاده شد';
          msgEl.textContent='رسید. بعد از بررسی، تأیید سفارشت را می‌فرستیم.';
        }catch(err){
          btn.disabled=false; btn.textContent='📎 فرستادن عکس فیش';
          msgEl.textContent='فرستاده نشد: '+err.message;
        }
        e.target.value='';
      };
    }
  },100);
  return;
}

/* ============ nav (mobile) ============ */
const navEl=document.getElementById('nav');
document.getElementById('burger').onclick=()=>navEl.classList.toggle('open');
navEl.addEventListener('click',e=>{
  const a=e.target.closest('.nav-item>a');
  if(a&&innerWidth<=900&&a.parentElement.querySelector('.sub')){
    e.preventDefault(); a.parentElement.classList.toggle('open'); return;
  }
  if(e.target.closest('a')) navEl.classList.remove('open');
});

/* ============ نوار پایین صفحه (گوشی) ============
   چهار کاری که مشتری بیشتر از همه می‌خواهد، در دسترسِ شست. */
const tabbar=$('tabbar'), catSheet=$('catSheet');
const csBtn=()=>tabbar.querySelector('[data-tab="cats"]');
function markTab(t){
  [...tabbar.children].forEach(b=>b.classList.toggle('on',b.dataset.tab===t));
}
function openCats(){
  catSheet.classList.add('open'); csBtn().setAttribute('aria-expanded','true'); markTab('cats');
}
function closeCats(){
  catSheet.classList.remove('open'); csBtn().setAttribute('aria-expanded','false');
  markTab('home');
}
tabbar.addEventListener('click',e=>{
  const b=e.target.closest('.tb'); if(!b) return;
  const t=b.dataset.tab;
  if(t!=='cats' && catSheet.classList.contains('open')) closeCats();
  if(t==='home'){ closeAllSheets(); closeD(); navEl.classList.remove('open');
    backHome(); scrollTo({top:0,behavior:'smooth'}); markTab('home'); }
  else if(t==='cats'){ catSheet.classList.contains('open')?closeCats():openCats() }
  else if(t==='cart'){ openD() }
  else if(t==='acct'){ $('acctBtn').click() }
});
catSheet.addEventListener('click',e=>{
  if(e.target===catSheet||e.target.id==='csClose'){ closeCats(); return }
  if(e.target.closest('a')) closeCats();
});
addEventListener('keydown',e=>{ if(e.key==='Escape'&&catSheet.classList.contains('open')) closeCats() });

/* ============ assistant ============ */
const chat=$('chat'), chatBody=$('chatBody');
const KB=[
  {k:['تاخیر','تأخیر','زود','سریع','دیرتر','طولانی'],a:'برای طولانی‌تر شدن زمان، کاندوم تأخیری با پوشش بی‌حس‌کننده مناسب است. اگر تا حالا استفاده نکرده‌اید از نوع ملایم شروع کنید؛ نوع قوی گاهی حس را بیش از حد کم می‌کند. نکتهٔ مهم: بعد از باز کردن، دست‌تان را بشویید تا مادهٔ بی‌حس‌کننده جای دیگری منتقل نشود.',c:'delay'},
  {k:['سایز','اندازه','تنگ','گشاد','بزرگ','کوچک','فیت'],a:'معیار انتخاب سایز، دور آلت است نه طول. زیر ۱۱ سانتی‌متر سایز کوچک، ۱۱ تا ۱۳ استاندارد، بالای ۱۳ سایز بزرگ. کاندوم تنگ احتمال پارگی و کاندوم گشاد احتمال لغزش را زیاد می‌کند، پس سایز درست از هر ویژگی دیگری مهم‌تر است.',c:'thin'},
  {k:['حساس','حس','طبیعی','نازک','احساس','نمیفهم'],a:'اگر حس طبیعی برایتان مهم است، سراغ کاندوم فوق‌نازک بروید؛ ضخامت ۰٫۰۳ یا ۰٫۰۲ میلی‌متر تفاوت محسوسی دارد. اضافه کردن یک ژل پایه آبی هم اصطکاک را کم می‌کند و حس را بهتر می‌کند.',c:'thin'},
  {k:['آلرژی','حساسیت','لاتکس','خارش','سوزش'],a:'اگر بعد از استفاده خارش یا قرمزی داشته‌اید، احتمال حساسیت به لاتکس هست. کاندوم پلی‌ایزوپرن (لاتکس‌فری) این مشکل را ندارد. اگر علائم شدید بود حتماً با پزشک مشورت کنید.',c:'thin'},
  {k:['ژل','روان','خشکی','لیز','درد'],a:'ژل پایه آبی گزینهٔ پیش‌فرض است چون با لاتکس سازگار است و راحت شسته می‌شود. سیلیکونی دوام بیشتری دارد ولی با اسباب‌بازی سیلیکونی استفاده نشود. هیچ‌وقت روغن یا وازلین با کاندوم استفاده نکنید، لاتکس را خراب می‌کند.',c:'gel'},
  {k:['خاردار','شیاردار','تحریک','بافت','برجسته'],a:'کاندوم‌های خاردار و شیاردار برای تحریک بیشتر طراحی شده‌اند. اگر اولین بار است، مدل با خارهای ریز را امتحان کنید؛ بافت‌های خیلی درشت برای بعضی افراد ناخوشایند است.',c:'dot'},
  {k:['بارداری','جلوگیری','مطمئن','ایمن','محافظت'],a:'کاندوم در استفادهٔ درست حدود ۹۸ درصد مؤثر است. سه نکته: تاریخ انقضا را چک کنید، بسته را با دندان یا ناخن پاره نکنید، و هوای نوک کاندوم را قبل از استفاده خالی کنید. برای انتخاب روش پیشگیری بلندمدت با پزشک مشورت کنید.'},
  {k:['ارسال','پست','پیک','چند روز','هزینه ارسال'],a:'در تهران و کرج سه روش پیک دارید (پیک سِنسا، الوپیک، اسنپ‌موتور) که همان روز تحویل می‌دهند، و در بقیهٔ شهرها پست پیشتاز ۲ تا ۳ روز کاری. هزینه بعد از وارد کردن نشانی خودکار حساب می‌شود.'},
  {k:['محرمانه','بسته','کارتن','کسی','بفهمد'],a:'بسته در کارتن ساده و بدون لوگو ارسال می‌شود. روی کارتن، فاکتور و پیامک پیگیری هیچ اشاره‌ای به محتویات نیست و نام فرستنده یک عنوان خنثی است.'}
];
function suggestProducts(catId){
  const l=products.filter(p=>(!catId||p.c===catId) && !stockState(p).out).slice(0,3);
  if(!l.length)return '';
  return '<div style="margin-top:9px;font-size:12.5px;line-height:2">اینا رو پیشنهاد می‌دم:<br>'+
    l.map(p=>`• ${esc(p.n)} — ${money(p.pr)}`).join('<br>')+'</div>';
}
function botSay(html){const d=document.createElement('div');d.className='msg bot';d.innerHTML=html;chatBody.appendChild(d);chatBody.scrollTop=chatBody.scrollHeight}
function meSay(t){const d=document.createElement('div');d.className='msg me';d.textContent=t;chatBody.appendChild(d);chatBody.scrollTop=chatBody.scrollHeight}
function chips(list){
  const d=document.createElement('div');d.className='chips';
  d.innerHTML=list.map(t=>`<button>${t}</button>`).join('');
  d.onclick=e=>{const b=e.target.closest('button');if(!b)return;ask(b.textContent)};
  chatBody.appendChild(d);chatBody.scrollTop=chatBody.scrollHeight;
}
function localAnswer(q){
  const hit=KB.find(k=>k.k.some(w=>q.includes(w)));
  if(hit) return hit.a+suggestProducts(hit.c);
  return 'بگو دقیقاً دنبال چی هستی تا بهتر راهنماییت کنم: می‌خوای دیرتر تموم شه؟ حس طبیعی‌تر می‌خوای؟ تحریک بیشتر؟ یا مشکل خشکی داری؟ سؤال دربارهٔ سایز و حساسیت به لاتکس رو هم بپرس.';
}
/* دستیار از سرور خودمان جواب می‌گیرد، نه مستقیم از سرویس بیرونی.
   اینطور نه کلیدی در مرورگر می‌ماند، نه مشتری به سرویس فیلترشده وصل می‌شود. */
let chatHistory=[];
async function ask(q){
  meSay(q); $('chatIn').value='';
  if(!ONLINE){ setTimeout(()=>botSay(localAnswer(q)),350); return }

  botSay('<span class="typing"><i></i><i></i><i></i></span>');
  const ph=chatBody.lastChild;
  try{
    const r=await req('/api/ask',{method:'POST',body:{q,history:chatHistory.slice(-6)}});
    const a=String(r.answer||'').trim();
    if(!a) throw new Error('empty');
    ph.innerHTML=esc(a).replace(/\n/g,'<br>');
    chatHistory.push({role:'user',content:q},{role:'assistant',content:a});
    if(chatHistory.length>12) chatHistory=chatHistory.slice(-12);
  }catch(e){
    ph.innerHTML=localAnswer(q);
  }
  chatBody.scrollTop=chatBody.scrollHeight;
}
function openChat(){
  chat.classList.add('open');
  if(!chatBody.children.length){
    botSay('سلام 👋 من دستیار سِنساام. بگو دنبال چی هستی تا کمکت کنم انتخاب کنی. راحت باش، هرچی بپرسی جواب می‌دم.');
    chips(['می‌خوام دیرتر تموم شه','سایزم چنده؟','به لاتکس حساسیت دارم','حس طبیعی‌تر می‌خوام','کدوم ژل بهتره؟']);
  }
}
$('fab').onclick=openChat; $('askBtn').onclick=openChat;
$('askBtn2').onclick=openFinder;
$('finderClose').onclick=()=>$('finder').classList.remove('open');
$('finder').onclick=e=>{ if(e.target.id==='finder') $('finder').classList.remove('open') };
$('closeChat').onclick=()=>chat.classList.remove('open');
$('chatSend').onclick=()=>{const v=$('chatIn').value.trim();if(v)ask(v)};
$('chatIn').onkeydown=e=>{if(e.key==='Enter'){const v=$('chatIn').value.trim();if(v)ask(v)}};



/* ============ سبد ماندگار ============ */
const CART_KEY='sensa_cart';
/* سبد روی همین مرورگر می‌ماند. اگر کاربر با حساب خودش وارد شده باشد،
   یک نسخهٔ کوچک (فقط شناسه و تعداد) روی سرور هم می‌ماند تا اگر سفارش را
   ناتمام گذاشت، ربات یادآوری کند — و با ثبت سفارش پاک می‌شود. */
let cartPush=null;
const persistCart=()=>{
  store.set(CART_KEY,[...cart]);
  if(!ONLINE || !authUser()) return;
  clearTimeout(cartPush);
  cartPush=setTimeout(()=>{
    req('/api/cart/keep',{method:'POST',body:{items:[...cart].map(([id,q])=>({id,q}))}})
      .catch(()=>{});
  },1500);
};
const restoreCart=()=>{ (store.get(CART_KEY,[])||[]).forEach(([id,q])=>cart.set(id,q)) };

/* ============ جستجو ============
   فارسی چند جور نوشته می‌شود و مردم هم همان‌جور که راحت‌ترند تایپ می‌کنند:
   «كاندوم» با کافِ عربی، «تاخیری» بی‌همزه، «نیم‌فاصله» با فاصلهٔ معمولی،
   ارقام عربی به‌جای فارسی. قبلاً هیچ‌کدام از این‌ها نتیجه نمی‌داد. */
const norm = t => String(t||'')
  .replace(/[\u064A\u0649]/g,'ی')          /* ي ى → ی */
  .replace(/[\u0643]/g,'ک')                /* ك → ک */
  .replace(/[\u0629\u06C0]/g,'ه')          /* ة ۀ → ه */
  .replace(/[\u0623\u0625\u0622\u0624\u0626]/g,m=>({'\u0623':'ا','\u0625':'ا','\u0622':'ا','\u0624':'و','\u0626':'ی'}[m]))
  .replace(/[\u064B-\u0652\u0670]/g,'')    /* اعراب */
  .replace(/[\u200c\u200f\u200e]/g,' ')    /* نیم‌فاصله → فاصله */
  .replace(/[\u0660-\u0669]/g,d=>String(d.charCodeAt(0)-0x0660))
  .replace(/[\u06F0-\u06F9]/g,d=>String(d.charCodeAt(0)-0x06F0))
  .replace(/\s+/g,' ').trim().toLowerCase();

/* جست‌وجوی بی‌نتیجه تا حالا بن‌بست بود: فقط می‌گفت «چیزی پیدا نکردم» و
   تمام. کسی که تا جست‌وجو پیش آمده مشتری جدی است و همان‌جا از دست می‌رفت.
   حالا دو راه جلویش می‌گذاریم: پرسیدن از دستیار، و چند تا از پرفروش‌ها. */
function noHitsHTML(){
  const top = products.filter(p=>!stockState(p).out).slice(0,3);
  return `<div style="padding:18px 12px 12px">
    <p class="empty" style="padding:0 0 12px">چیزی با این نام پیدا نکردم.</p>
    <button class="btn-main" id="sresAsk" style="width:100%;padding:12px;font-size:13.5px">
      از دستیار بپرس چی به دردت می‌خوره</button>
  </div>
  ${top.length?`<p class="hint" style="padding:0 14px 6px">یا از این‌ها ببین:</p>
  ${top.map(p=>`<a href="#" data-pid="${p.id}">
      ${p.img?`<img src="${esc(p.img)}" alt="">`:`<span class="sq2" style="background:${catOf(p.c).tint}"></span>`}
      <span style="flex:1"><b>${esc(p.n)}</b><small>${esc(p.b)} · ${money(p.pr)}</small></span>
    </a>`).join('')}`:''}`;
}

const qEl=$('q'), sres=$('sres');
function runSearch(){
  const v=norm(qEl.value);
  if(v.length<2){ sres.classList.remove('open'); return }
  const words=v.split(' ').filter(Boolean);
  const hits=products.filter(p=>{
    const hay=norm(p.n+' '+p.b+' '+(p.d||'')+' '+catOf(p.c).name+' '+(p.tag||'')+' '+
      (p.size||'')+' '+(p.thickness||'')+' '+(p.material||''));
    return words.every(w=>hay.includes(w));   /* همهٔ کلمه‌ها، به هر ترتیبی */
  }).slice(0,8);
  sres.innerHTML = hits.length ? hits.map(p=>`
    <a href="#" data-pid="${p.id}">
      ${p.img?`<img src="${esc(p.img)}" alt="">`:`<span class="sq2" style="background:${catOf(p.c).tint}"></span>`}
      <span style="flex:1"><b>${esc(p.n)}</b><small>${esc(p.b)} · ${stockState(p).out?T('outBtn'):money(p.pr)}</small></span>
    </a>`).join('') : noHitsHTML();
  sres.classList.add('open');
}
qEl.addEventListener('input',()=>{clearTimeout(qEl._t);qEl._t=setTimeout(runSearch,180)});
qEl.addEventListener('focus',runSearch);
sres.addEventListener('click',e=>{
  /* دکمهٔ «از دستیار بپرس» — همان چیزی که تایپ کرده را با خودش می‌برد */
  if(e.target.closest('#sresAsk')){
    e.preventDefault();
    const typed=qEl.value.trim();
    sres.classList.remove('open'); qEl.value='';
    openChat(); if(typed) ask(typed);
    return;
  }
  const a=e.target.closest('[data-pid]');if(!a)return;
  e.preventDefault(); sres.classList.remove('open'); qEl.value=''; openProduct(a.dataset.pid)});
document.addEventListener('click',e=>{ if(!e.target.closest('.search')) sres.classList.remove('open') });

/* ============ صفحهٔ محصول ============ */
const pdSheet=$('pdSheet');
$('pdClose').onclick=()=>{pdSheet.classList.remove('open');backHome()};
pdSheet.onclick=e=>{if(e.target===pdSheet){pdSheet.classList.remove('open');backHome()}};

function openProduct(id,push=true){
  const p=products.find(x=>x.id===id); if(!p) return;
  if(push) setPath('/p/'+encodeURIComponent(id), p.n+' | سِنسا');
  else setTitle(p.n+' | سِنسا');
  const c=catOf(p.c);
  const st=stockState(p), stock=st.n;
  const stockTxt = st.out ? ['ناموجود','#B91C1C']
    : st.txt ? [st.txt,st.color] : ['موجوده','#166534'];
  const rows=[['دسته‌بندی',c.name],['برند',p.b],['تعداد در بسته',p.count],['سایز',p.size],
    ['ضخامت',p.thickness],['جنس',p.material],['روان‌کننده',p.lube],['اعتبار',p.expiry]]
    .filter(r=>r[1]&&r[1]!=='—');
  $('pdBody').innerHTML=`<div class="pd" style="--tint:${c.tint};--acc:${c.acc}">
    <div><div class="pd-img">${p.img?`<img src="${esc(p.img)}" alt="${esc(p.n)}">`:art(p.c)}</div></div>
    <div>
      <span class="badge" style="background:${c.tint};color:${c.acc}">${esc(c.name)}</span>
      <h2>${esc(p.n)}</h2>${rateLine(p.id)}
      <p style="font-size:13.5px;color:var(--body);line-height:1.9">${esc(p.d)}</p>
      ${st.out?'':`<div style="margin-top:14px"><span class="price" style="font-size:24px">${money(p.pr)}</span>
        ${p.old&&p.old>p.pr?`<span class="old">${money(p.old)}</span>
        <span class="save" style="display:inline-block;margin-inline-start:8px">${fa(Math.round((p.old-p.pr)/p.old*100))}٪ تخفیف</span>`:''}</div>`}
      <div class="stockbar" style="color:${stockTxt[1]}">● ${stockTxt[0]}</div>
      <div class="spec">${rows.map(r=>`<div><span>${r[0]}</span><span>${esc(r[1])}</span></div>`).join('')}</div>
      <button class="btn-main add" data-id="${p.id}" style="width:100%;margin-top:16px;padding:14px;background:${c.acc};color:#fff;box-shadow:none"
        ${stock<=0?'disabled style="opacity:.5"':''}>${stock<=0?'ناموجود':'اضافه کن'}</button>
      ${st.out?'':`<p class="shipnote">${esc(T('shipNote'))}</p>`}
      <p class="hint" style="text-align:center">توی بسته‌بندی بی‌نشون می‌فرستیم · تا ۷ روز برگشت می‌خوره</p>
      ${st.out?`<button class="btn-ghost" id="notifyMe" data-p="${p.id}" style="width:100%;margin-top:10px;padding:12px;color:var(--ink);background:var(--card);border:1px solid var(--line)">🔔 خبرم کن وقتی موجود شد</button>`:''}
    </div></div>
    <div class="qa" id="rvBox" data-p="${p.id}"></div>
    <div class="qa" id="qaBox" data-p="${p.id}"></div>`;
  pdSheet.classList.add('open');
  paintReviews(p.id); paintQA(p.id);
  const nb=$('notifyMe');
  if(nb) nb.onclick=()=>askRestock(nb.dataset.p);
}

/* ۵ مقاله داشتیم که به هیچ محصولی لینک نمی‌دادند — یعنی کسی که از گوگل
   می‌آمد، می‌خواند و می‌رفت. حالا ته هر مقاله محصول‌های مرتبط می‌آید. */
function relatedHTML(kind,slug){
  if(kind!=='article'&&kind!=='a') return '';   /* مسیر داخلی 'article' می‌فرستد، آدرس /a/ می‌دهد */
  const map=(settings.articleProducts||{}), ids=(map[slug]||'').split(',').filter(Boolean);
  let list=ids.map(id=>products.find(p=>p.id===id)).filter(Boolean);
  if(!list.length){
    /* اگر مدیر چیزی انتخاب نکرده، از روی دستهٔ مقاله حدس می‌زنیم.
       شناسه‌ها باید دقیقاً همان id دسته باشند: اینجا 'lube' نوشته شده
       بود و چنین دسته‌ای وجود ندارد، پس فهرست خالی درمی‌آمد و راهنمای
       ژل — که بیشترین ارجاع را از بقیهٔ مقاله‌ها می‌گیرد — هیچ محصولی
       زیرش نشان نمی‌داد. */
    const art=articles.find(a=>a.slug===slug)||{};
    const t=(art.title||'')+' '+(art.excerpt||'');
    const cat=/سایز|اندازه/.test(t)?'thin':/تأخیر/.test(t)?'delay':
              /ژل|روان|پاره|سُر خورد/.test(t)?'gel':
              /لاتکس|حساسیت/.test(t)?'thin':/خاردار|شیاردار|بافت/.test(t)?'dot':'';
    list=products.filter(p=>(p.stock??40)>0&&(!cat||p.c===cat)).slice(0,3);
  }
  list=list.slice(0,3);
  if(!list.length) return '';
  return `<div style="margin-top:26px;border-top:1px solid var(--line);padding-top:18px">
    <h4 style="font-size:15.5px;font-weight:800;margin-bottom:10px">اینا به این مطلب می‌خوره</h4>
    <div style="display:grid;gap:9px">${list.map(p=>`
      <button data-relp="${p.id}" style="display:flex;gap:12px;align-items:center;text-align:right;
        background:var(--soft);border:1px solid var(--line);border-radius:14px;padding:11px;width:100%">
        <span style="flex:1;min-width:0"><b style="display:block;font-size:13.5px">${esc(p.n)}</b>
        <span style="font-size:12px;color:var(--body)">${esc(p.b||'')}</span></span>
        <b style="white-space:nowrap;font-size:13px">${stockState(p).out?T('outBtn'):money(p.pr)}</b></button>`).join('')}</div></div>`;
}

/* ---------- راهنمای انتخاب ----------
   دکمهٔ «نمی‌دونم کدوم به دردم می‌خوره» می‌رفت به گفتگو. چهار سؤال ساده
   بیشتر از گفتگو به انتخاب ختم می‌شود، چون مشتری نمی‌داند چه بپرسد. */
const FINDER=[
  {q:'دنبال چی می‌گردی؟',a:[
    ['دیرتر تموم شه','delay'],['حس طبیعی‌تر','thin'],
    ['حس متفاوت','dotted'],['ژل و روان‌کننده','lube']]},
  {q:'به لاتکس حساسیت داری؟',a:[['نه','no'],['آره یا مطمئن نیستم','yes']]},
  {q:'چند تا می‌خوای؟',a:[['کم، امتحان کنم','few'],['بستهٔ معمولی','normal'],['زیاد، به‌صرفه‌تر','many']]},
  {q:'بودجه‌ات چقدره؟',a:[['هرچی باشه','any'],['اقتصادی','low']]}
];
let fStep=0, fAns=[];
function openFinder(){ fStep=0; fAns=[]; paintFinder(); $('finder').classList.add('open') }
function paintFinder(){
  const box=$('finderBody');
  if(fStep<FINDER.length){
    const s=FINDER[fStep];
    box.innerHTML=`<p class="hint">پرسش ${fa(fStep+1)} از ${fa(FINDER.length)}</p>
      <h3 style="font-size:19px;font-weight:800;margin:6px 0 16px">${s.q}</h3>
      <div style="display:grid;gap:9px">${s.a.map(([lbl,v])=>
        `<button class="btn-ghost fpick" data-v="${v}" style="padding:13px;color:var(--ink);background:var(--card);border:1px solid var(--line);text-align:right">${lbl}</button>`).join('')}</div>
      ${fStep?'<button class="mini" id="fBack" style="margin-top:14px">برگرد</button>':''}`;
    box.querySelectorAll('.fpick').forEach(b=>b.onclick=()=>{ fAns[fStep]=b.dataset.v; fStep++; paintFinder() });
    const bk=$('fBack'); if(bk) bk.onclick=()=>{ fStep--; paintFinder() };
    return;
  }
  const [want,latex,howMany,budget]=fAns;
  let list=products.filter(p=>(p.stock??40)>0);
  if(latex==='yes') list=list.filter(p=>/پلی‌ایزوپرن|لاتکس‌فری|بدون لاتکس/.test((p.material||'')+(p.n||'')+(p.tag||'')));
  const byCat=list.filter(p=>p.c===want);
  if(byCat.length) list=byCat;
  if(howMany==='few') list=[...list].sort((a,b)=>(+(a.count||'').replace(/\D/g,'')||99)-(+(b.count||'').replace(/\D/g,'')||99));
  if(howMany==='many') list=[...list].sort((a,b)=>(+(b.count||'').replace(/\D/g,'')||0)-(+(a.count||'').replace(/\D/g,'')||0));
  if(budget==='low') list=[...list].sort((a,b)=>a.pr-b.pr);
  const pick=list.slice(0,3);
  box.innerHTML=`<h3 style="font-size:19px;font-weight:800;margin-bottom:4px">اینا به دردت می‌خوره</h3>
    <p class="hint">از روی همین چیزی که گفتی، بین کالاهای موجود.</p>
    ${pick.length?`<div style="display:grid;gap:10px;margin-top:14px">${pick.map(p=>`
      <button class="fgo" data-id="${p.id}" style="display:flex;gap:12px;align-items:center;text-align:right;
        background:var(--soft);border:1px solid var(--line);border-radius:14px;padding:12px;width:100%">
        <span style="flex:1;min-width:0">
          <b style="display:block;font-size:14px">${esc(p.n)}</b>
          <span style="font-size:12px;color:var(--body)">${esc(p.b||'')} ${p.count?'· '+esc(p.count):''}</span></span>
        <b style="white-space:nowrap">${money(p.pr)}</b></button>`).join('')}</div>`
    :'<p class="empty">با این شرط‌ها چیزی پیدا نشد. از دستیار بپرس.</p>'}
    <button class="mini" id="fAgain" style="margin-top:16px">از اول</button>`;
  box.querySelectorAll('.fgo').forEach(b=>b.onclick=()=>{
    $('finder').classList.remove('open'); openProduct(b.dataset.id) });
  $('fAgain').onclick=openFinder;
}

/* ---------- پرسش بی‌نام ----------
   کسی در این دسته با اسم خودش سؤال نمی‌پرسد. اینجا هیچ نام و شماره‌ای
   گرفته نمی‌شود؛ فقط متن. جواب‌ها هم بعد از تأیید مدیر دیده می‌شوند. */
/* ============ نظر و امتیاز ============
   مثل پرسش‌ها بی‌نام است: نه اسمی گرفته می‌شود نه شماره‌ای. اگر کسی با
   حساب خودش وارد شده باشد و همان کالا را خریده باشد، سرور نشانِ «خریدار»
   می‌زند — بدون اینکه شماره‌اش در نظر ذخیره شود. */
const starsHTML = (v, n=5) =>
  `<span class="stars">${Array.from({length:n},(_,i)=>
    `<i class="${i < Math.round(v) ? 'on' : ''}">★</i>`).join('')}</span>`;

function ratingOf(pid){
  const r = (settings.ratings||{})[pid];
  return (r && r.n) ? r : null;
}

function rateLine(pid){
  const r = ratingOf(pid);
  if(!r) return '';
  return `<div class="rateline">${starsHTML(r.avg)}<span>${faN(r.avg)} از ۵</span>
    <span>· ${fa(r.n)} نظر</span></div>`;
}

async function paintReviews(pid){
  const box=$('rvBox'); if(!box) return;
  let d={list:[],n:0,avg:0};
  if(ONLINE){ try{ d=await req('/api/reviews/'+encodeURIComponent(pid)) }catch(e){} }
  const when=t=>new Date(t).toLocaleDateString('fa-IR');
  box.innerHTML=`
    <h4>نظر خریدارها</h4>
    ${d.n?`<div class="rateline" style="margin-bottom:10px">${starsHTML(d.avg)}
        <b style="color:var(--ink)">${faN(d.avg)} از ۵</b><span>· ${fa(d.n)} نظر</span></div>`
        :'<p class="hint">هنوز نظری ثبت نشده. اولین نفر باش.</p>'}
    ${d.list.map(r=>`<div class="rv"><div class="rv-top">${starsHTML(r.rating)}
        ${r.buyer?'<span class="rv-buyer">خریدار</span>':''}
        <span class="rv-when">${when(r.created)}</span></div>
      ${r.body?`<p>${esc(r.body).replace(/\n/g,'<br>')}</p>`:''}</div>`).join('')}
    <div style="margin-top:14px;border-top:1px solid var(--line);padding-top:14px">
      <p class="hint" style="margin:0 0 8px">نظرت را بی‌نام بنویس — نه اسمت را می‌پرسیم نه شماره‌ات.</p>
      <span class="rv-pick" id="rvPick" role="radiogroup" aria-label="امتیاز">${
        Array.from({length:5},(_,i)=>`<i data-v="${i+1}" role="radio" aria-checked="false"
          aria-label="${i+1} ستاره" tabindex="0">★</i>`).join('')}</span>
      <textarea id="rvText" placeholder="اختیاری — اگر حرفی داری بنویس" style="margin-top:10px"></textarea>
      <button class="mini" id="rvSend" style="margin-top:8px;padding:10px 20px">ثبت نظر</button>
      <span class="hint" id="rvMsg" style="margin-inline-start:8px"></span>
    </div>`;
  let pick=0;
  const pk=$('rvPick');
  const paint=()=>pk.querySelectorAll('i').forEach((el,i)=>{
    el.classList.toggle('on', i<pick); el.setAttribute('aria-checked', i+1===pick?'true':'false') });
  const choose=v=>{ pick=v; paint() };
  pk.onclick=e=>{ const i=e.target.closest('[data-v]'); if(i) choose(+i.dataset.v) };
  pk.onkeydown=e=>{ const i=e.target.closest('[data-v]');
    if(i&&(e.key==='Enter'||e.key===' ')){ e.preventDefault(); choose(+i.dataset.v) } };
  $('rvSend').onclick=async()=>{
    const msg=$('rvMsg');
    if(!pick){ msg.style.color='var(--red)'; msg.textContent='اول ستاره بده.'; return }
    if(!ONLINE){ msg.textContent='برای فرستادن باید آنلاین باشی.'; return }
    $('rvSend').disabled=true;
    try{
      await req('/api/reviews',{method:'POST',body:{product:pid,rating:pick,body:$('rvText').value.trim()}});
      $('rvText').value=''; choose(0);
      msg.style.color='#166534'; msg.textContent='رسید. بعد از تأیید همین‌جا دیده می‌شود.';
    }catch(e){ msg.style.color='var(--red)'; msg.textContent=e.message||'فرستاده نشد' }
    $('rvSend').disabled=false;
  };
}

/* ---------- دعوت به نوشتن نظر ----------
   با لینکی که بعد از تحویل در ربات رفته. خودِ لینک ثابت می‌کند که این
   شخص همین سفارش را گرفته، پس بدون ورود هم نشانِ «خریدار» می‌گیرد.
   نام کالاها فقط اینجا — بعد از اینکه خودش لینک را باز کرده — دیده
   می‌شود، نه در پیامِ ربات. */
async function openReviewInvite(token){
  if(!ONLINE) return;
  let d;
  try{ d = await req('/api/review-invite?t='+encodeURIComponent(token)) }
  catch(e){ toast(e.message||'این لینک دیگر کار نمی‌کند.'); return }
  const todo = (d.items||[]).filter(x=>!x.done);
  if(!todo.length){ toast('برای این سفارش قبلاً نظر فرستادی. ممنون!'); return }

  $('rvInvSub').textContent =
    `فاکتور ${faN(d.invoice)} — به هرکدام که دوست داری ستاره بده. بی‌نام ثبت می‌شود.`;
  $('rvInvList').innerHTML = todo.map((it,i)=>`
    <div style="border-top:1px solid var(--line);padding-top:12px;margin-top:12px">
      <b style="font-size:14px">${esc(it.n)}</b>
      <span class="rv-pick" data-i="${i}" role="radiogroup" aria-label="امتیاز ${esc(it.n)}"
        style="display:block;margin-top:6px">${
        Array.from({length:5},(_,k)=>`<i data-v="${k+1}" role="radio" aria-checked="false"
          aria-label="${k+1} ستاره" tabindex="0">★</i>`).join('')}</span>
      <textarea data-t="${i}" placeholder="اختیاری — اگر حرفی داری بنویس"
        style="margin-top:8px"></textarea>
    </div>`).join('');

  const picks = todo.map(()=>0);
  const box = $('rvInvList');
  const paint = i => box.querySelector(`[data-i="${i}"]`).querySelectorAll('i')
    .forEach((el,k)=>{ el.classList.toggle('on', k<picks[i]);
                       el.setAttribute('aria-checked', k+1===picks[i]?'true':'false') });
  const choose = (i,v) => { picks[i]=v; paint(i) };
  box.onclick = e => { const st=e.target.closest('[data-v]'); if(!st) return;
    choose(+st.closest('[data-i]').dataset.i, +st.dataset.v) };
  box.onkeydown = e => { const st=e.target.closest('[data-v]');
    if(st&&(e.key==='Enter'||e.key===' ')){ e.preventDefault();
      choose(+st.closest('[data-i]').dataset.i, +st.dataset.v) } };

  const M=$('rvInviteModal'), msg=$('rvInvMsg');
  const close=()=>M.classList.remove('open');
  $('rvInvClose').onclick=close;
  $('rvInvSend').onclick=async()=>{
    const chosen = picks.map((v,i)=>({v,i})).filter(x=>x.v);
    if(!chosen.length){ msg.style.color='var(--red)'; msg.textContent='به یکی ستاره بده.'; return }
    $('rvInvSend').disabled=true; msg.style.color=''; msg.textContent='می‌فرستم…';
    let done=0, fail='';
    for(const {v,i} of chosen){
      try{
        await req('/api/reviews',{method:'POST',body:{ product:todo[i].id, rating:v,
          body:(box.querySelector(`[data-t="${i}"]`).value||'').trim(), t:token }});
        done++;
      }catch(e){ fail = e.message||'فرستاده نشد' }
    }
    $('rvInvSend').disabled=false;
    if(done){ msg.style.color='#166534';
      msg.textContent='رسید. بعد از تأیید روی صفحهٔ کالا دیده می‌شود. ممنون!';
      setTimeout(close, 2200);
    } else { msg.style.color='var(--red)'; msg.textContent=fail||'فرستاده نشد' }
  };
  M.classList.add('open');
}

/* اگر با لینکِ نظر آمده، نشانی را تمیز می‌کنیم تا توکن در تاریخچهٔ
   مرورگر و در لینکی که شاید بعداً کپی کند نماند. */
(function(){
  try{
    const q = new URLSearchParams(location.search);
    const t = q.get('r');
    if(!t) return;
    q.delete('r');
    const rest = q.toString();
    history.replaceState(null,'',location.pathname + (rest?'?'+rest:'') + location.hash);
    setTimeout(()=>openReviewInvite(t), 900);
  }catch(_){}
})();

async function paintQA(pid){
  const box=$('qaBox'); if(!box) return;
  let list=[];
  if(ONLINE){ try{ list=(await req('/api/questions/'+encodeURIComponent(pid))).list||[] }catch(e){} }
  box.innerHTML=`
    <h4>سؤالی داری؟</h4>
    <p class="hint">بی‌نام بپرس — نه اسمت را می‌پرسیم نه شماره‌ات. جواب همین‌جا می‌آید.</p>
    ${list.map(x=>`<div class="qitem"><b>${esc(x.q)}</b><p>${esc(x.a).replace(/\n/g,'<br>')}</p></div>`).join('')}
    <textarea id="qText" placeholder="مثلاً: این با ژل سیلیکونی سازگاره؟" style="margin-top:12px"></textarea>
    <button class="mini" id="qSend" style="margin-top:8px;padding:10px 20px">بفرست</button>
    <span class="hint" id="qMsg" style="margin-inline-start:8px"></span>`;
  $('qSend').onclick=async()=>{
    const t=$('qText').value.trim(), msg=$('qMsg');
    if(t.length<5){ msg.style.color='var(--red)'; msg.textContent='کمی کامل‌تر بنویس.'; return }
    if(!ONLINE){ msg.textContent='برای فرستادن باید آنلاین باشی.'; return }
    $('qSend').disabled=true;
    try{
      await req('/api/questions',{method:'POST',body:{product:pid,q:t}});
      $('qText').value='';
      msg.style.color='#166534'; msg.textContent='رسید. بعد از جواب، همین‌جا می‌بینی‌اش.';
    }catch(e){ msg.style.color='var(--red)'; msg.textContent=e.message||'فرستاده نشد' }
    $('qSend').disabled=false;
  };
}

/* ---------- خبرم کن ----------
   هیچ راه تماسی از سایت گرفته نمی‌شود؛ مشتری در ربات دکمه می‌زند. */
async function askRestock(pid){
  if(!ONLINE){ toast('برای این کار باید آنلاین باشی.'); return }
  try{
    const r=await req('/api/restock/link',{method:'POST',body:{product:pid}});
    const l=r.links||{};
    const go=l.telegram||l.bale;
    if(!go){ toast('فعلاً این امکان در دسترس نیست.'); return }
    toast('ربات باز می‌شود — همان‌جا یک دکمه بزن.');
    window.open(go,'_blank','noopener');
  }catch(e){ toast(e.message||'انجام نشد') }
}
$('pdBody').addEventListener('click',onAdd);
catsEl.addEventListener('click',e=>{
  if(e.target.closest('.add'))return;
  const card=e.target.closest('.card'); if(!card)return;
  const b=card.querySelector('.add'); if(b) openProduct(b.dataset.id);
});
promoEl.addEventListener('click',e=>{
  if(e.target.closest('.add'))return;
  const card=e.target.closest('.card'); if(!card)return;
  const b=card.querySelector('.add'); if(b) openProduct(b.dataset.id);
});

/* ============ مجله و صفحات ============ */
/* شش تای اول نشان داده می‌شود و بقیه پشت یک دکمه — وگرنه با زیاد شدن
   مقاله‌ها، صفحهٔ اول کشیده می‌شود. قبلاً بقیه اصلاً دیده نمی‌شدند. */
let artsAll=false;
function renderArticles(){
  const all=articles||[];
  const list=artsAll?all:all.slice(0,6);
  $('arts').innerHTML = list.length ? list.map(a=>`
    <article class="art" data-slug="${esc(a.slug)}">
      <h3>${esc(a.title)}</h3><p>${esc(a.excerpt)}</p><span>بخونش ←</span>
    </article>`).join('') : '<p class="empty">هنوز مطلبی ننوشتیم.</p>';
  const more=$('artsMore');
  if(more){
    more.hidden = all.length<=6;
    more.textContent = artsAll ? 'کمتر نشون بده' : `${fa(all.length-6)} مطلب دیگه`;
  }
}
$('arts').onclick=e=>{const a=e.target.closest('[data-slug]');if(a)openDoc('article',a.dataset.slug)};
$('artsMore').onclick=()=>{ artsAll=!artsAll; renderArticles();
  if(!artsAll) $('blog').scrollIntoView({block:'start'}) };
document.querySelectorAll('[data-page]').forEach(a=>a.onclick=e=>{e.preventDefault();openDoc('page',a.dataset.page)});

function md(t){
  /* پررنگ بعد از esc اعمال می‌شود، پس فقط خودِ ستاره‌ها تبدیل می‌شوند و
     هیچ تگی از متن مقاله بیرون نمی‌آید. قبلاً این نبود و در مقاله‌ها
     «**دور**» با ستاره‌هایش دیده می‌شد. */
  const b = h => h.replace(/\*\*([^*\n]+)\*\*/g, '<b>$1</b>');
  return String(t||'').split('\n\n').map(block=>{
    if(block.startsWith('## ')) return '<h2>'+b(esc(block.slice(3)))+'</h2>';
    if(block.startsWith('> ')) return '<blockquote>'+b(esc(block.slice(2)))+'</blockquote>';
    if(/^[-•]\s/m.test(block)) return '<ul>'+block.split('\n').map(l=>'<li>'+b(esc(l.replace(/^[-•]\s*/,'')))+'</li>').join('')+'</ul>';
    return '<p>'+b(esc(block)).replace(/\n/g,'<br>')+'</p>';
  }).join('');
}
async function openDoc(kind,slug,push=true){
  if(push) setPath((kind==='article'?'/a/':'/s/')+encodeURIComponent(slug));
  let item = kind==='article' ? articles.find(a=>a.slug===slug) : pages.find(p=>p.slug===slug);
  if(item && !item.body && ONLINE){
    try{ item = await req(`/api/${kind==='article'?'articles':'pages'}/${slug}`) }catch(e){}
  }
  if((!item||!item.body) && kind==='page') item = LOCAL_PAGES.find(p=>p.slug===slug);
  if((!item||!item.body) && kind==='article') item = LOCAL_ARTICLES.find(p=>p.slug===slug);
  if(!item){ toast('مطلب پیدا نشد.'); return }
  $('docTitle').textContent=item.title;
  $('docBody').innerHTML=md(item.body)+relatedHTML(kind,slug);
  $('docSheet').classList.add('open');
  $('docBody').querySelectorAll('[data-relp]').forEach(b=>b.onclick=()=>{
    $('docSheet').classList.remove('open'); openProduct(b.dataset.relp) });
}
$('docClose').onclick=()=>{$('docSheet').classList.remove('open');backHome()};
$('docSheet').onclick=e=>{if(e.target===$('docSheet')){$('docSheet').classList.remove('open');backHome()}};

/* ============ پیگیری سفارش ============ */
const STATUS=['در انتظار پرداخت','ثبت شده','در حال آماده‌سازی','ارسال شده','تحویل شده','لغو شده'];
const stClass=s=>({'در انتظار پرداخت':'st-cancel','ثبت شده':'st-new','در حال آماده‌سازی':'st-prep',
  'ارسال شده':'st-way','تحویل شده':'st-done','لغو شده':'st-cancel'})[s]||'st-new';
$('trackLink').onclick=e=>{e.preventDefault();$('trackModal').classList.add('open')};
$('trackClose').onclick=()=>$('trackModal').classList.remove('open');
$('trackGo').onclick=async()=>{
  const id=enN($('trackIn').value).trim().toUpperCase();
  if(!id){toast('کد پیگیری رو بزن.');return}
  let o=null;
  if(ONLINE){ try{ o=await req('/api/orders/'+id) }catch(e){} }
  if(!o) o=orders.find(x=>x.id===id||x.invoice===id);
  $('trackOut').innerHTML = o ? `<div class="ordcard" style="margin-top:14px">
      <div class="top"><b>${esc(faN(o.invoice||o.id))}</b><span class="status ${stClass(o.status)}">${esc(o.status)}</span></div>
      <div style="font-size:12.5px;color:var(--body)">${new Date(o.created||o.at).toLocaleDateString('fa-IR')} ·
        ${esc(o.method_name||o.methodName||'')}</div>
      <div style="font-weight:800;margin-top:5px">${money(o.total)}</div>
      <div style="margin-top:7px">${o.paid?'<span class="paid-badge">پرداخت شده</span>':'<span class="unpaid-badge">پرداخت نشده</span>'}</div>
      ${o.tracking?`<div style="font-size:12.5px;margin-top:6px">کد رهگیری پستی: <b dir="ltr">${esc(o.tracking)}</b></div>`:''}
    </div>` : '<p class="err show" style="margin-top:12px">با این کد چیزی پیدا نکردم.</p>';
};

/* ============ احراز هویت با کد پیامکی ============ */
let users = store.get('sensa_users',[]);
const saveUsers=()=>store.set('sensa_users',users);
const findUser=ph=>users.find(u=>u.phone===ph);
const authUser=()=>{const p=store.get('sensa_user',''); return p?findUser(p):null};

/* ---- محل اتصال سرویس پیامک ----
   وقتی پنل کاوه‌نگار / ملی‌پیامک / SMS.ir را گرفتید، فقط همین تابع را عوض کنید.
   کلید API باید روی سرور خودتان بماند، نه داخل این فایل. مثال:

   async function sendOTP(phone, code){
     const r = await fetch('https://api.yourserver.ir/send-otp', {
       method:'POST', headers:{'Content-Type':'application/json'},
       body: JSON.stringify({ phone, code })
     });
     return r.ok;
   }
------------------------------------ */
async function sendOTP(phone, code){
  console.log('[OTP] برای', phone, 'کد', code);
  return false;                 /* false یعنی هنوز سرویس پیامک وصل نیست */
}

const AM=$('authModal');
$('guestGo').onclick=()=>{
  const f=guestFallback; guestFallback=null; afterAuth=null;
  AM.classList.remove('open');
  if(f) f(null);
};
let otpCode='', otpPhone='', otpAt=0, otpTimer=null, afterAuth=null, sentBySMS=false;

/* اگر پنجرهٔ ورود سرِ راهِ ثبت سفارش باز شده باشد، باید راه «بدون ورود»
   هم باشد. وگرنه هرکس تلگرام یا بله ندارد، همان‌جا گیر می‌کند و سفارشش
   ثبت نمی‌شود. */
let guestFallback=null;
function openAuth(cb, prefill, allowGuest){
  stopBotPoll();
  afterAuth=cb||null;
  guestFallback = allowGuest ? (cb||null) : null;
  $('guestBox').style.display = allowGuest ? '' : 'none';
  const u=authUser();
  if(u && (!prefill || u.phone===prefill)){ if(afterAuth){const f=afterAuth;afterAuth=null;f(u)} return }
  authStep(1); paintLoginOptions(); AM.classList.add('open');
  /* وقتی ورود با پیامک در دسترس نیست، خودکار «کد رو بفرست» را نزن —
     دکمه‌ای که پنهان است و کاری هم نمی‌تواند بکند. */
  if(prefill){
    $('aPhone').value=faN(prefill);
    if(settings.loginSms!==false) setTimeout(()=>$('aSend').click(),120);
    return;
  }
  setTimeout(()=>{try{$('aPhone').focus()}catch(_){}} ,150);
}
/* ---- ورود با ربات تلگرام / بله ---- */
let botPoll=null;
function stopBotPoll(){ if(botPoll){clearInterval(botPoll);botPoll=null} }

function paintLoginOptions(){
  const bots=(settings.botLogin)||{}, sms=settings.loginSms!==false;
  const any=!!(bots.telegram||bots.bale);
  $('botLoginBox').style.display = any?'':'none';
  $('tgLogin').style.display   = bots.telegram?'':'none';
  $('baleLogin').style.display = bots.bale?'':'none';
  $('smsBox').style.display    = sms?'':'none';
  $('smsOr').style.display     = (any&&sms)?'':'none';
  $('authSub').textContent = any&&!sms ? 'با تلگرام یا بله وارد شو' : 'شمارهٔ موبایلت رو بزن';
}

async function startBotLogin(pf){
  const btn=$(pf==='telegram'?'tgLogin':'baleLogin'), old=btn.textContent;
  btn.disabled=true; btn.textContent='یک لحظه…';
  try{
    const r=await req('/api/auth/bot/start',{method:'POST',body:{}});
    const link=r.links&&r.links[pf];
    if(!link) throw new Error('این راه ورود فعال نیست');
    window.open(link,'_blank','noopener');
    $('botLoginHint').innerHTML='ربات را باز کن و دکمهٔ «ارسال شمارهٔ من» را بزن. همین‌جا منتظرت هستم…'
      +'<br><span style="opacity:.75">اگر ربات چیزی نپرسید، این کد را برایش بفرست:</span>'
      +'<br><b dir="ltr" style="display:inline-block;margin-top:4px;letter-spacing:1px;'
      +'background:var(--soft);padding:3px 9px;border-radius:7px">'+r.nonce+'</b>';
    stopBotPoll();
    const until=Date.now()+10*60000;
    botPoll=setInterval(async()=>{
      if(Date.now()>until){ stopBotPoll(); btn.disabled=false; btn.textContent=old;
        $('botLoginHint').textContent='وقتش گذشت. دوباره بزن.'; return }
      try{
        const c=await req('/api/auth/bot/check?nonce='+encodeURIComponent(r.nonce));
        if(c.status!=='ready') return;
        stopBotPoll();
        store.set('sensa_utok',c.token); store.set('sensa_user',c.user.phone);
        if(!users.find(u=>u.phone===c.user.phone)){
          users.push({phone:c.user.phone,name:c.user.name||'',city:'',address:'',postal:''});
          saveUsers();
        }
        AM.classList.remove('open'); btn.disabled=false; btn.textContent=old;
        paintAcctBtn(); toast('خوش آمدی!');
        if(afterAuth){ const f=afterAuth; afterAuth=null; f(c.user) }
      }catch(e){ stopBotPoll(); btn.disabled=false; btn.textContent=old;
        $('botLoginHint').textContent=e.message }
    },2000);
  }catch(e){
    btn.disabled=false; btn.textContent=old;
    $('botLoginHint').textContent=e.message;
  }
}
$('tgLogin').onclick=()=>startBotLogin('telegram');
$('baleLogin').onclick=()=>startBotLogin('bale');

function authStep(n){
  $('authStep1').style.display=n===1?'':'none';
  $('authStep2').style.display=n===2?'':'none';
  $('authStep3').style.display=n===3?'':'none';
  $('authTitle').textContent=['','بیا تو','تأیید شماره','آخرین قدم'][n];
  $('authSub').textContent=['','شمارهٔ موبایلت رو بزن',
    'کدی که به '+faN(otpPhone)+' فرستادیم رو وارد کن','فقط اسمت مونده'][n];
}
$('aClose').onclick=()=>{AM.classList.remove('open');clearInterval(otpTimer)};

$('aSend').onclick=async ()=>{
  const ph=enN($('aPhone').value).replace(/[\s-]/g,'');
  if(!/^09\d{9}$/.test(ph)){ $('aPhoneErr').classList.add('show'); return }
  $('aPhoneErr').classList.remove('show');
  otpPhone=ph;
  otpAt=Date.now();
  if(ONLINE){
    try{
      const r=await req('/api/auth/request',{method:'POST',body:{phone:otpPhone}});
      sentBySMS=!!r.sent; otpCode='';   /* کد فقط روی سرور می‌ماند */
    }catch(e){ $('aPhoneErr').textContent=e.message; $('aPhoneErr').classList.add('show'); return }
  } else {
    otpCode=String(Math.floor(100000+Math.random()*900000));
    sentBySMS = await sendOTP(otpPhone, otpCode);
  }
  $('demoBox').innerHTML = sentBySMS
    ? 'کد رو برات پیامک کردیم.'
    : (ONLINE ? 'ارسال پیامک ممکن نشد. کمی بعد دوباره تلاش کن.'
              : 'حالت آفلاین — کدت اینه:<b>'+faN(otpCode)+'</b>');
  $('demoBox').style.display='';
  [...$('otpBox').children].forEach(i=>i.value='');
  authStep(2); startTimer();
  setTimeout(()=>{try{$('otpBox').children[0].focus()}catch(_){}} ,150);
};
$('aPhone').onkeydown=e=>{if(e.key==='Enter')$('aSend').click()};

function startTimer(){
  clearInterval(otpTimer);
  $('aResend').disabled=true;
  const run=()=>{
    const left=120-Math.floor((Date.now()-otpAt)/1000);
    if(left<=0){ clearInterval(otpTimer); $('aResend').disabled=false;
      $('aResend').innerHTML='ارسال دوبارهٔ کد'; return }
    $('aResend').innerHTML='ارسال دوباره (<span>'+
      faN(String(Math.floor(left/60)).padStart(2,'0')+':'+String(left%60).padStart(2,'0'))+'</span>)';
  };
  run(); otpTimer=setInterval(run,1000);
}
$('aResend').onclick=()=>{ if(!$('aResend').disabled) $('aSend').click() };
$('aBack').onclick=()=>{clearInterval(otpTimer);authStep(1)};

/* پرکردن خودکار خانه‌های کد */
$('otpBox').addEventListener('input',e=>{
  const box=[...$('otpBox').children], i=box.indexOf(e.target);
  e.target.value=enN(e.target.value).replace(/\D/g,'').slice(0,1);
  if(e.target.value&&i<5) box[i+1].focus();
  if(box.every(b=>b.value)) $('aVerify').click();
});
$('otpBox').addEventListener('keydown',e=>{
  const box=[...$('otpBox').children], i=box.indexOf(e.target);
  if(e.key==='Backspace'&&!e.target.value&&i>0) box[i-1].focus();
});
$('otpBox').addEventListener('paste',e=>{
  const t=enN((e.clipboardData||window.clipboardData).getData('text')).replace(/\D/g,'').slice(0,6);
  if(!t)return; e.preventDefault();
  [...$('otpBox').children].forEach((b,i)=>b.value=t[i]||'');
  if(t.length===6)$('aVerify').click();
});

$('aVerify').onclick=async()=>{
  const code=[...$('otpBox').children].map(b=>b.value).join('');
  if(ONLINE){
    try{
      const r=await req('/api/auth/verify',{method:'POST',body:{phone:otpPhone,code}});
      store.set('sensa_utok', r.token);
      let u=findUser(otpPhone);
      if(!u){ u={phone:otpPhone,name:r.user.name||'',at:Date.now(),lastLogin:Date.now(),
                 city:r.user.city||'',address:r.user.address||'',postal:r.user.postal||''};
              users.push(u) }
      u.lastLogin=Date.now(); saveUsers(); store.set('sensa_user',u.phone);
      $('aCodeErr').classList.remove('show'); clearInterval(otpTimer);
      if(!u.name){ authStep(3); setTimeout(()=>{try{$('aName').focus()}catch(_){}},150) } else doneAuth(u);
    }catch(e){ $('aCodeErr').textContent=e.message; $('aCodeErr').classList.add('show') }
    return;
  }
  if(code!==otpCode || Date.now()-otpAt>300000){ $('aCodeErr').classList.add('show'); return }
  $('aCodeErr').classList.remove('show'); clearInterval(otpTimer);
  let u=findUser(otpPhone);
  if(u){ u.lastLogin=Date.now(); saveUsers(); store.set('sensa_user',u.phone); doneAuth(u) }
  else { authStep(3); setTimeout(()=>{try{$('aName').focus()}catch(_){}},150) }
};
$('aFinish').onclick=()=>{
  const n=$('aName').value.trim();
  if(n.length<3){ $('aNameErr').classList.add('show'); return }
  $('aNameErr').classList.remove('show');
  let u=findUser(otpPhone);
  if(!u){ u={phone:otpPhone,name:n,at:Date.now(),lastLogin:Date.now(),city:'',address:'',postal:''}; users.push(u) }
  u.name=n; saveUsers(); store.set('sensa_user',u.phone);
  if(ONLINE) req('/api/me',{method:'PATCH',asUser:true,body:{name:n}}).catch(()=>{});
  doneAuth(u);
};
$('aName').onkeydown=e=>{if(e.key==='Enter')$('aFinish').click()};

function doneAuth(u){
  AM.classList.remove('open'); paintAcctBtn();
  toast('خوش اومدی، '+u.name.split(' ')[0]+'!');
  if(afterAuth){const f=afterAuth;afterAuth=null;f(u)}
}
function paintAcctBtn(){
  const u=authUser(), b=$('acctBtn');
  b.style.background = u ? 'var(--red)' : '';
  b.setAttribute('aria-label', u ? 'حساب '+u.name : 'ورود یا ثبت‌نام');
}

/* ---- پنل حساب کاربری ---- */
/* ---- تم روز و شب ---- */
const SUN='<circle cx="12" cy="12" r="4.2"/><path d="M12 2.6v2.2M12 19.2v2.2M4.2 12H2M22 12h-2.2'
  +'M5.6 5.6 4 4M20 20l-1.6-1.6M18.4 5.6 20 4M4 20l1.6-1.6"/>';
const MOON='<path d="M20 13.5A8.5 8.5 0 1 1 10.5 4a6.8 6.8 0 0 0 9.5 9.5z"/>';
function curTheme(){
  return document.documentElement.getAttribute('data-theme')
      || (matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light');
}
function paintTheme(){
  const dark=curTheme()==='dark';
  $('themeIcon').innerHTML = dark?SUN:MOON;
  $('themeBtn').title = dark?'روشن کن':'تاریک کن';
  const m=document.querySelector('meta[name="theme-color"]');
  if(m) m.content = dark?'#140309':'#1A0713';
}
$('themeBtn').onclick=()=>{
  const next = curTheme()==='dark'?'light':'dark';
  document.documentElement.setAttribute('data-theme',next);
  try{ localStorage.setItem('sensa_theme',next) }catch(e){}
  paintTheme();
  toast(next==='dark'?'تم شب':'تم روز');
};
paintTheme();
/* اگر کاربر خودش انتخابی نکرده، تمِ گوشی را دنبال کن */
matchMedia('(prefers-color-scheme: dark)').addEventListener('change',e=>{
  try{ if(localStorage.getItem('sensa_theme')) return }catch(_){}
  document.documentElement.setAttribute('data-theme', e.matches?'dark':'light');
  paintTheme();
});

$('acctBtn').onclick=()=>{
  const u=authUser();
  if(!u){
    if(ONLINE && settings.loginEnabled===false){
      toast('ورود با شماره فعلاً در دسترس نیست. برای سفارش نیازی به ورود نیست.');
      return;
    }
    openAuth(); return;
  }
  $('acctAv').textContent=u.name.trim()[0]||'؟';
  $('acctName').textContent=u.name;
  $('acctPhone').textContent=faN(u.phone);
  const mine=orders.filter(o=>o.phone===u.phone).sort((a,b)=>b.at-a.at);
  $('acctOrders').innerHTML = mine.length ? mine.map(o=>`
    <div class="ordcard"><div class="top"><b>${esc(faN(o.invoice||o.id))}</b><span class="status ${stClass(o.status)}">${esc(o.status)}</span></div>
      <div style="font-size:12.5px;color:var(--body)">${new Date(o.at||o.created).toLocaleDateString('fa-IR')} ·
      ${fa(o.items.reduce((s,i)=>s+i.q,0))} قلم · ${esc(o.methodName||o.method_name||'')}</div>
      <div style="margin-top:5px">${o.paid?'<span class="paid-badge">پرداخت شده</span>':'<span class="unpaid-badge">در انتظار پرداخت</span>'}</div>
      <div style="font-weight:800;margin-top:5px">${money(o.total)}</div></div>`).join('')
    : '<p class="empty" style="padding:24px 8px">هنوز چیزی سفارش ندادی.</p>';
  paintRef();
  $('acctModal').classList.add('open');
};

/* ---------- معرفی به دوست ----------
   برای این کالا توصیهٔ خصوصی بهترین کانال است. کد و لینک را همین‌جا
   می‌گذاریم تا فرستادنش یک ضربه باشد.

   متنی که کپی می‌شود عمداً نام هیچ کالایی ندارد — همان دلیلی که
   پیش‌نمایش لینک را هم خنثی کردیم. */
async function paintRef(){
  const box=$('acctRef');
  box.style.display='none'; box.innerHTML='';
  if(!ONLINE || settings.refOn===false || !authUser()) return;
  let d;
  try{ d=await req('/api/me/referral',{asUser:true}) }catch(e){ return }
  if(!d || !d.on || !d.code) return;
  const share=`سِنسا — کاندوم و ژل اصل با ارسال محرمانه و بسته‌بندی بی‌نشان.\nبا این لینک اولین خریدت ${money(d.friend)} کمتر می‌شه:\n${d.link}`;
  box.style.display='';
  box.innerHTML=`
    <div style="background:var(--soft);border:1px solid var(--line);border-radius:14px;padding:13px;margin-bottom:14px">
      <b style="font-size:14px;display:block;margin-bottom:6px">معرفی به دوست</b>
      <p class="hint" style="margin:0 0 9px">دوستت با این لینک ${money(d.friend)} تخفیف می‌گیره،
        و وقتی سفارشش پرداخت شد ${money(d.reward)} اعتبار برای تو می‌مونه.</p>
      <div style="display:flex;gap:8px;align-items:center;margin-bottom:9px">
        <code id="refCode" style="flex:1;font-size:15px;font-weight:800;letter-spacing:2px;
          background:var(--card);border:1px solid var(--line);border-radius:10px;padding:9px;text-align:center">${esc(d.code)}</code>
        <button class="mini" id="refCopy" style="padding:10px 14px;min-height:40px">کپی لینک</button>
      </div>
      <div style="display:flex;justify-content:space-between;font-size:12.5px;color:var(--body)">
        <span>دعوت‌شده: <b>${fa(d.used)}</b></span>
        <span>پاداش گرفته: <b>${fa(d.done)}</b></span>
        <span>اعتبار تو: <b style="color:var(--red)">${money(d.credit)}</b></span>
      </div>
      ${d.credit>0?`<p class="hint" style="margin:8px 0 0">این اعتبار سر خرید بعدی‌ات خودش کم می‌شه.</p>`:''}
    </div>`;
  $('refCopy').onclick=async()=>{
    try{ await navigator.clipboard.writeText(share); toast('لینک کپی شد. برای هرکی خواستی بفرست.') }
    catch(e){
      /* مرورگرهای قدیمی‌تر و حالت ناامن کلیپ‌بورد ندارند */
      const t=document.createElement('textarea'); t.value=share;
      document.body.appendChild(t); t.select();
      try{ document.execCommand('copy'); toast('لینک کپی شد.') }catch(_){ toast('کپی نشد؛ کد رو دستی بردار.') }
      t.remove();
    }
  };
}
$('acctClose').onclick=()=>$('acctModal').classList.remove('open');
$('acctOut').onclick=()=>{ store.del('sensa_user'); $('acctModal').classList.remove('open');
  paintAcctBtn(); toast('خارج شدی. هر وقت خواستی برگرد.') };
paintAcctBtn();

/* ============ admin ============ */
const AUTH=()=>store.get('sensa_auth',{u:'admin',p:'sana1405'});
const loginModal=$('loginModal'), panel=$('panel');
$('cancelLogin').onclick=()=>{
  if(document.body.classList.contains('admin-mode')) exitAdmin();
  else loginModal.classList.remove('open')};
$('doLogin').onclick=tryLogin;
$('pw').onkeydown=e=>{if(e.key==='Enter')tryLogin()};
async function tryLogin(){
  const a=AUTH();
  if(ONLINE){
    try{
      const r=await req('/api/admin/login',{method:'POST',body:{user:$('u').value.trim(),pass:$('pw').value}});
      store.set('sensa_atok',r.token); store.set('sensa_session',1);
      loginModal.classList.remove('open'); $('loginErr').classList.remove('show'); $('pw').value='';
      await loadAdmin(); await pullAdminData(); openPanel(); return;
    }catch(e){ $('loginErr').textContent=e.message; $('loginErr').classList.add('show'); return }
  }
  if($('u').value.trim()===a.u&&$('pw').value===a.p){
    store.set('sensa_session',1); loginModal.classList.remove('open');
    $('loginErr').classList.remove('show'); $('pw').value='';
    try{ await loadAdmin(); openPanel() }
    catch(err){ $('loginErr').textContent=err.message; $('loginErr').classList.add('show') }
  } else $('loginErr').classList.add('show');
}
$('backShop').onclick=()=>{
  if(document.body.classList.contains('admin-mode')) exitAdmin();
  else panel.classList.remove('open')};
$('logout').onclick=()=>{
  store.del('sensa_session'); panel.classList.remove('open');
  if(document.body.classList.contains('admin-mode')){
    loginModal.classList.add('open'); $('u').value=''; $('pw').value='';
  } else toast('خارج شدید.')};
let ptab='dash';
/* ============ کد پنل مدیریت، جدا از بقیه ============
   این تکه ۶۹ کیلوبایت بود و همراه هر بازدیدکننده دانلود می‌شد، در حالی
   که تقریباً هیچ‌کس جز خودِ شما بازش نمی‌کند. حالا فقط وقتی وارد پنل
   می‌شوید از /admin.js می‌آید. مرورگر بین چند اسکریپت معمولی، متغیرهای
   سطح‌بالا را مشترک می‌بیند، پس کد پنل به همان چیزهای بالا دسترسی دارد. */
let adminJS = null;
function loadAdmin(){
  return adminJS || (adminJS = new Promise((res, rej) => {
    const el = document.createElement('script');
    el.src = '/admin.js';
    el.onload = res;
    el.onerror = () => { adminJS = null; rej(new Error('کد پنل بار نشد. اینترنت را بررسی کنید.')) };
    document.head.appendChild(el);
  }));
}

const TG_ICON='<svg viewBox="0 0 24 24" fill="currentColor"><path d="M21.9 4.3 18.8 19c-.2 1-.9 1.3-1.7.8l-4.8-3.5-2.3 2.2c-.3.3-.5.5-1 .5l.4-4.9 9-8.1c.4-.3-.1-.5-.6-.2L6.7 13.1 1.9 11.6c-1-.3-1-1 .2-1.5l18.5-7.1c.9-.3 1.6.2 1.3 1.3z"/></svg>';
const BALE_ICON='<svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20zm4.6 7.2-1.5 7.1c-.1.5-.4.6-.8.4l-2.3-1.7-1.1 1.1c-.1.1-.3.2-.5.2l.2-2.4 4.3-3.9c.2-.2 0-.3-.3-.1l-5.3 3.3-2.3-.7c-.5-.2-.5-.5.1-.7l8.9-3.4c.4-.2.8.1.6.8z"/></svg>';
/* ---- انیمیشن نقشهٔ سفارش ----
   بسته در ۵۵٪ از چرخهٔ ۵٫۵ ثانیه‌ای مسیر را طی می‌کند. هر ایستگاه
   دقیقاً وقتی روشن می‌شود که بسته به آن می‌رسد. زمان‌بندی از رویداد
   خودِ انیمیشنِ خط گرفته می‌شود، پس هیچ‌وقت از هم جدا نمی‌افتند. */
(function journey(){
  const wrap=document.querySelector('.journey'); if(!wrap) return;
  const line=wrap.querySelector('.jp');
  const nodes=[...wrap.querySelectorAll('.jn')];
  if(!line||!nodes.length) return;

  if(matchMedia('(prefers-reduced-motion: reduce)').matches){
    nodes.forEach(n=>n.classList.add('on')); return;
  }

  const CYCLE=5500, TRAVEL=CYCLE*0.55;
  const timers=[];
  function run(){
    timers.forEach(clearTimeout); timers.length=0;
    nodes.forEach(n=>n.classList.remove('on'));
    nodes.forEach((n,i)=>{
      /* ایستگاه اول در ابتدای مسیر است و آخری در انتهای آن */
      const at = TRAVEL * (i/(nodes.length-1));
      timers.push(setTimeout(()=>n.classList.add('on'), Math.max(80, at)));
    });
  }
  line.addEventListener('animationiteration', run);
  run();

  /* وقتی صفحه در پس‌زمینه است، چرخه را نگه دار تا از خط عقب نیفتد */
  document.addEventListener('visibilitychange',()=>{ if(!document.hidden) run() });
})();

/* ---- مسیریابی با آدرس واقعی ----
   هر محصول و مقاله آدرس خودش را دارد (/p/... و /a/...) تا گوگل
   صفحهٔ مستقل ببیند. سرور همان صفحه را با عنوان و توضیحات همان مورد
   می‌فرستد؛ اینجا فقط پنجرهٔ درست را باز می‌کنیم. */
const QUIET_TITLE='یادداشت‌ها';
const HOME_TITLE=window.__realTitle||document.title;
/* عنوان تب فقط از اینجا عوض می‌شود. قبلاً هر جایی مستقیم می‌نوشت و در
   حالت خلوت، باز کردن یک محصول عنوان را به «تأخیری کلاسیک | سِنسا»
   برمی‌گرداند — یعنی همان چیزی که قرار بود پنهان بماند، بالای مرورگر
   می‌نشست. */
let pageTitle=window.__realTitle||document.title;
function setTitle(t){
  pageTitle=t;
  document.title = document.documentElement.classList.contains('quiet') ? QUIET_TITLE : t;
}
function setPath(path,title){
  try{
    if(location.pathname!==path) history.pushState({p:path},'',path);
    if(title) setTitle(title);
  }catch(e){}
}
function backHome(){
  if(/^\/(p|a|s)\//.test(location.pathname)){
    try{ history.pushState({},'','/'); setTitle(HOME_TITLE) }catch(e){}
  }
}
function closeAllSheets(){
  ['pdSheet','docSheet','catSheetPage'].forEach(id=>{const e=$(id); if(e) e.classList.remove('open')});
}
function routeFromPath(push=false){
  const m=/^\/(p|a|s|c)\/([^/]+)\/?$/.exec(location.pathname);
  if(!m){ closeAllSheets(); return false }
  const key=decodeURIComponent(m[2]);
  if(m[1]==='p') openProduct(key,push);
  else if(m[1]==='c') goCategory(key,push);
  else openDoc(m[1]==='a'?'article':'page',key,push);
  return true;
}

addEventListener('click',e=>{
  const a=e.target.closest('a[href^="/c/"]');
  if(!a || e.metaKey || e.ctrlKey || e.shiftKey || a.target==='_blank') return;
  e.preventDefault();
  goCategory(decodeURIComponent(a.getAttribute('href').split('/')[2]));
});

/* هر دسته آدرس خودش را دارد تا گوگل بتواند رتبه‌اش بدهد؛ در مرورگر همان
   بخشِ همان دسته باز می‌شود، نه یک صفحهٔ جدا. */
let cpCat=null, cpF={}, cpOpen=false;
function goCategory(id,push=true){
  const c=cats.find(x=>x.id===id);
  if(!c){ backHome(); return }
  closeAllSheets();
  cpCat=id; cpF={}; cpOpen=false;
  if(push) setPath('/c/'+encodeURIComponent(id), `خرید ${c.name} | سِنسا`);
  else setTitle(`خرید ${c.name} | سِنسا`);
  $('cpTitle').textContent=c.name;
  paintCatPage();
  $('catSheetPage').classList.add('open');
}

/* فیلترها از روی خودِ کالاهای همان دسته ساخته می‌شوند، نه از یک فهرست
   ثابت — تا وقتی کالایی اضافه شد فیلترش هم خودش بیاید، و فیلتری که فقط
   یک جواب دارد اصلاً نشان داده نشود. */
function cpFacets(list){
  const junk=v=>!v || /^[—–\-.…]+$/.test(v) || v==='ندارد';
  const uniq=k=>[...new Set(list.map(p=>(p[k]||'').trim()).filter(v=>!junk(v)))];
  const out=[];
  const brands=uniq('b');   if(brands.length>1) out.push(['b','برند',brands.sort()]);
  const counts=uniq('count');if(counts.length>1) out.push(['count','تعداد',counts]);
  const mats=uniq('material');
  if(mats.length>1) out.push(['material','جنس',mats.sort()]);
  return out;
}

function cpPriceBands(list){
  const pr=list.map(p=>p.pr).sort((a,b)=>a-b);
  if(pr.length<4) return [];
  const a=pr[Math.floor(pr.length/3)], b=pr[Math.floor(pr.length*2/3)];
  if(a===b) return [];
  const r=n=>Math.round(n/10000)*10000;
  return [['lo',`تا ${money(r(a))}`,p=>p.pr<=r(a)],
          ['mid',`${money(r(a))} تا ${money(r(b))}`,p=>p.pr>r(a)&&p.pr<=r(b)],
          ['hi',`بالای ${money(r(b))}`,p=>p.pr>r(b)]];
}

function paintCatPage(){
  const c=cats.find(x=>x.id===cpCat); if(!c) return;
  const all=products.filter(p=>p.c===cpCat);
  const facets=cpFacets(all), bands=cpPriceBands(all);
  let list=all.slice();
  facets.forEach(([k])=>{ if(cpF[k]) list=list.filter(p=>(p[k]||'').trim()===cpF[k]) });
  if(cpF.band){ const f=bands.find(b=>b[0]===cpF.band); if(f) list=list.filter(f[2]) }
  if(cpF.inStock) list=list.filter(p=>!stockState(p).out);
  if(cpF.sort==='cheap') list.sort((a,b)=>a.pr-b.pr);
  else if(cpF.sort==='rich') list.sort((a,b)=>b.pr-a.pr);
  else if(cpF.sort==='top') list.sort((a,b)=>((ratingOf(b.id)||{}).avg||0)-((ratingOf(a.id)||{}).avg||0));
  /* بعد از هر ترتیبی، ناموجودها ته می‌روند */
  list=stockLast(list);

  const grp=(key,label,opts)=>`<div class="fgrp"><b>${esc(label)}</b>${
    opts.map(([v,lbl])=>`<button class="chip${cpF[key]===v?' on':''}" data-f="${key}" data-v="${esc(v)}">${esc(lbl)}</button>`).join('')}</div>`;

  $('cpBody').innerHTML=`
    <div class="cp-head" style="--acc:${c.acc};--tint:${c.tint}">
      <span class="badge" style="background:${c.tint};color:${c.acc}">${fa(all.length)} کالا</span>
      <h2 style="font-size:23px;font-weight:800;margin-top:8px">${esc(c.name)}</h2>
      ${c.sub?`<p>${esc(c.sub)}</p>`:''}
    </div>
    <button class="chip cp-toggle" id="cpToggle" aria-expanded="false">
      فیلتر و ترتیب${Object.keys(cpF).length?` · ${fa(Object.keys(cpF).length)} فعال`:''}</button>
    <div class="filters${cpOpen?' open':''}" style="--acc:${c.acc}">
      ${facets.map(([k,lbl,vals])=>grp(k,lbl,vals.map(v=>[v,v]))).join('')}
      ${bands.length?grp('band','قیمت',bands.map(b=>[b[0],b[1]])):''}
      <div class="fgrp"><b>ترتیب</b>
        ${[['cheap','ارزان‌تر'],['rich','گران‌تر'],['top','محبوب‌تر']].map(([v,l])=>
          `<button class="chip${cpF.sort===v?' on':''}" data-f="sort" data-v="${v}">${l}</button>`).join('')}</div>
      <div class="fgrp">
        <button class="chip${cpF.inStock?' on':''}" data-f="inStock" data-v="1">فقط موجودها</button>
        ${Object.keys(cpF).length?'<button class="chip" id="cpClear">پاک کردن فیلترها</button>':''}
      </div>
    </div>
    <p class="cp-count"><b>${fa(list.length)}</b> کالا${list.length!==all.length?` از ${fa(all.length)}`:''}</p>
    ${list.length
      ? `<div class="cp-grid" style="--acc:${c.acc};--tint:${c.tint}">${list.map(p=>cardHTML(p)).join('')}</div>`
      : '<p class="cp-none">با این فیلترها چیزی پیدا نشد.<br>یکی‌شان را بردار.</p>'}`;
}

$('cpBody').onclick=e=>{
  const clr=e.target.closest('#cpClear');
  if(clr){ cpF={}; paintCatPage(); return }
  if(e.target.closest('#cpToggle')){ cpOpen=!cpOpen; paintCatPage(); return }
  const ch=e.target.closest('[data-f]');
  if(ch){
    const k=ch.dataset.f, v=ch.dataset.v;
    if(k==='inStock') cpF.inStock=cpF.inStock?0:1;
    else cpF[k]= cpF[k]===v ? '' : v;
    if(!cpF[k]) delete cpF[k];
    paintCatPage(); return;
  }
  if(e.target.closest('.add')){ onAdd(e); return }
  const card=e.target.closest('.card');
  if(card){ const b=card.querySelector('.add'); if(b) openProduct(b.dataset.id) }
};
$('cpClose').onclick=()=>{ $('catSheetPage').classList.remove('open'); backHome() };
$('catSheetPage').onclick=e=>{ if(e.target===$('catSheetPage')){
  $('catSheetPage').classList.remove('open'); backHome() } };
addEventListener('popstate',()=>{ closeAllSheets(); routeFromPath(false) });

/* دادهٔ ساختاریافته برای گوگل — محصولات و مقالات واقعی، نه فهرست ثابت.
   بعد از رسیدن اطلاعات از سرور ساخته می‌شود. */
function seoData(){
  try{
    const base=location.origin;
    const prods=(products||[]).filter(p=>p.active!==0).slice(0,60).map((p,i)=>({
      "@type":"ListItem","position":i+1,
      "item":{"@type":"Product","name":p.n,
        "description":(p.d||'').slice(0,300)||undefined,
        "sku":p.id,"brand":{"@type":"Brand","name":p.b||"سِنسا"},
        "image":p.img?(/^https?:/.test(p.img)?p.img:base+p.img):undefined,
        "offers":{"@type":"Offer","price":String(p.pr),"priceCurrency":"IRR",
          "availability":(p.stock>0)?"https://schema.org/InStock":"https://schema.org/OutOfStock",
          "url":base+"/#/product/"+encodeURIComponent(p.id)}}
    }));
    const arts=(articles||[]).slice(0,20).map(a=>({
      "@type":"Article","headline":a.title,"description":a.excerpt||undefined,
      "datePublished":a.created?new Date(a.created).toISOString():undefined,
      "url":base+"/#/article/"+encodeURIComponent(a.slug),
      "publisher":{"@id":base+"/#store"}}));
    const graph=[];
    if(prods.length) graph.push({"@type":"ItemList","name":"محصولات سِنسا",
      "numberOfItems":prods.length,"itemListElement":prods});
    graph.push(...arts);
    if(!graph.length) return;
    let el=document.getElementById('seoLd');
    if(!el){ el=document.createElement('script'); el.type='application/ld+json';
             el.id='seoLd'; document.head.appendChild(el) }
    el.textContent=JSON.stringify({"@context":"https://schema.org","@graph":graph});
  }catch(e){}
}

/* سه متن بالای صفحه از پنل می‌آید. اگر چیزی ثبت نشده باشد، همان متنی
   که در خودِ صفحه نوشته شده سر جایش می‌ماند — پس هم گوگل می‌بیندش، هم
   اگر جاوااسکریپت اجرا نشود صفحه خالی نمی‌ماند.
   در تیتر، هرچه بین دو ستاره باشد زیرخط‌دار می‌شود. */
const HERO_DEFAULT = {
  pill: 'تا ساعت ۴ سفارش بدی، امروز می‌رسه',
  title: 'می‌رسه دستت، *بدون اینکه کسی بفهمه* چی سفارش دادی.',
  sub: 'کاندوم و ژل اصل، با تاریخ انقضای معتبر. توی یه کارتن ساده و بی‌نشون می‌فرستیم — نه روی جعبه چیزی نوشته می‌شه، نه روی فاکتور، نه توی پیامک.'
};
function paintHero(){
  const h=settings.hero||{};
  if(h.pill!=null&&h.pill!==''){
    const el=$('heroPill'); if(el) el.innerHTML='<i></i> '+faN(esc(h.pill));
  }
  if(h.title!=null&&h.title!==''){
    const el=$('heroTitle');
    if(el) el.innerHTML=faN(esc(h.title)).replace(/\*([^*]+)\*/g,'<u>$1</u>');
  }
  if(h.sub!=null&&h.sub!==''){
    const el=$('heroSub'); if(el) el.textContent=faN(h.sub);
  }
}

function paintContact(){
  const el=$('fContact'); if(!el) return;
  const bots=settings.botLogin||{}, c=settings.contact||{};
  let h='';
  if(bots.telegram) h+=`<a class="ask-btn" href="https://t.me/${esc(bots.telegram)}" target="_blank" rel="noopener">
      ${TG_ICON}<span>گفتگو در تلگرام<small>سؤالت را بنویس، همان‌جا جواب می‌گیری</small></span></a>`;
  if(bots.bale) h+=`<a class="ask-btn" href="https://ble.ir/${esc(bots.bale)}" target="_blank" rel="noopener">
      ${BALE_ICON}<span>گفتگو در بله<small>همان گفتگو، بدون فیلترشکن</small></span></a>`;
  const rows=[];
  if(c.phone) rows.push(`<li><a href="tel:${esc(enN(c.phone))}" dir="ltr" style="display:inline-block">${faN(c.phone)}</a></li>`);
  if(c.email) rows.push(`<li><a href="mailto:${esc(c.email)}" dir="ltr" style="display:inline-block">${esc(c.email)}</a></li>`);
  if(c.hours) rows.push(`<li>${faN(esc(c.hours))}</li>`);
  if(rows.length) h+='<ul>'+rows.join('')+'</ul>';
  if(!h) h='<ul><li>به‌زودی راه‌های تماس اینجا می‌آید.</li></ul>';
  el.innerHTML=h;
}

function paintBadges(){
  const t=settings.trust||{};
  if(t.enamad||t.samandehi){
    const extra=[t.enamad,t.samandehi].filter(Boolean)
      .map(code=>`<div class="badge2" style="padding:8px">${code}</div>`).join('');
    const keep=[...$('badges').children].slice(2).map(x=>x.outerHTML).join('');
    $('badges').innerHTML=extra+keep;
  }
}
$('cCity').innerHTML='<option value="">انتخاب کنید…</option>'+
  PROVINCES.map(p=>`<option value="${p[0]}">${p[1]}</option>`).join('');
/* حالت خلوت. عنوان تب هم عوض می‌شود، چون همان هم لو می‌دهد. */
function setQuiet(on){
  document.documentElement.classList.toggle('quiet',on);
  $('quietBtn').classList.toggle('on',on);
  $('quietBtn').setAttribute('aria-pressed',on?'true':'false');
  $('quietBtn').title = on ? 'حالت خلوت روشن است' : 'حالت خلوت — محو کردن عکس‌ها و نام‌ها';
  document.title = on ? QUIET_TITLE : pageTitle;
  store.set('sensa_quiet',on?1:0);
  /* سرور هم باید بداند، تا عنوان صفحهٔ کالا اصلاً با نام واقعی بیرون نیاید. */
  try{ document.cookie='sq='+(on?'1':'0')+'; path=/; max-age='+(on?31536000:0)+'; SameSite=Lax' }catch(_){}
}
$('quietBtn').onclick=()=>setQuiet(!document.documentElement.classList.contains('quiet'));
try{ if(store.get('sensa_quiet',0)) setQuiet(true) }catch(_){}

restoreCart(); applyTexts(); bootReady = boot(); paintBadges(); paintContact(); paintHero();

/* ============ صفحهٔ مدیریت ============ */
async function enterAdmin(){
  document.body.classList.add('admin-mode');
  setTitle('پنل مدیریت سِنسا');
  closeD(); chat.classList.remove('open'); sheet.classList.remove('open');
  scrollTo(0,0);
  if(store.get('sensa_session',0)){
    try{ await loadAdmin(); openPanel() }
    catch(err){ toast(err.message); document.body.classList.remove('admin-mode') }
  }
  else { loginModal.classList.add('open'); setTimeout(()=>{try{$('u').focus()}catch(_){}} ,150); }
}
function exitAdmin(){
  document.body.classList.remove('admin-mode');
  panel.classList.remove('open'); loginModal.classList.remove('open');
  setTitle('سِنسا | ارسال محرمانه');
  try{
    if(location.hash==='#admin') history.replaceState(null,'',location.pathname+location.search);
    if(/^\/admin\/?$/.test(location.pathname)) history.replaceState(null,'','/');
  }catch(_){}
  scrollTo(0,0);
}
/* ورود مدیر دیگر دکمه‌ای در صفحه ندارد. آدرسش را مستقیم می‌زنید:
   sensacare.ir/admin — برای مشتری هیچ نشانه‌ای از آن نیست.
   آدرس قدیمی #admin هم کار می‌کند تا نشانی‌های ذخیره‌شده نشکنند. */
const isAdminPath = () => /^\/admin\/?$/.test(location.pathname);
if(isAdminPath() || location.hash==='#admin') enterAdmin();
addEventListener('hashchange',()=>{ if(location.hash==='#admin') enterAdmin() });
addEventListener('popstate',()=>{ if(isAdminPath()) enterAdmin() });
</script>
</body>
</html>
```
