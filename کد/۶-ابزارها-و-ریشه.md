# کد ۶ — اسکریپت‌های ریشه، کمکی‌های سرور، رله

آنچه در پنج بخشِ قبل نگنجید: اسکریپت‌های ریشهٔ مخزن، کمکی‌های `server/`، رلهٔ ربات، ساختِ اندروید و آیکون‌ها.

> بخشی از پشتیبانِ کاملِ کد. کامیت `35f0fa4`.

18 فایل · 2٬367 خط


## فهرست

- [`backup.js`](#backupjs)
- [`bots.js`](#botsjs)
- [`deploy.js`](#deployjs)
- [`setup.js`](#setupjs)
- [`sms.js`](#smsjs)
- [`server/assets.js`](#serverassetsjs)
- [`server/botcheck.js`](#serverbotcheckjs)
- [`server/d1.js`](#serverd1js)
- [`server/files-fs.js`](#serverfiles-fsjs)
- [`server/hist.js`](#serverhistjs)
- [`server/import-d1.js`](#serverimport-d1js)
- [`server/migrate.js`](#servermigratejs)
- [`server/sethook.js`](#serversethookjs)
- [`server/split-db.js`](#serversplit-dbjs)
- [`server/tplhook.js`](#servertplhookjs)
- [`relay/src/index.js`](#relaysrcindexjs)
- [`android/build.sh`](#androidbuildsh)
- [`art/make-icons.sh`](#artmake-iconssh)

---


<a id="backupjs"></a>
## `backup.js`

```js
#!/usr/bin/env node
/* گرفتن پشتیبان کامل از دیتابیس */
import { execSync } from 'node:child_process';
const WR = process.platform === 'win32' ? 'npx.cmd wrangler' : 'npx wrangler';
const G='\x1b[32m', R='\x1b[0m', B='\x1b[1m';
const stamp = new Date().toISOString().slice(0,16).replace(/[:T]/g,'-');
const file = `backup-${stamp}.sql`;
console.log(`\n${B}در حال گرفتن پشتیبان…${R}\n`);
execSync(`${WR} d1 export sensa-db --remote --output=${file}`, { stdio: 'inherit' });
console.log(`\n${G}${B}✓ ذخیره شد: ${file}${R}`);
console.log('این فایل کل فروشگاه شماست. جای امنی نگهش دارید.\n');
```


<a id="botsjs"></a>
## `bots.js`

```js
#!/usr/bin/env node
/* راه‌اندازی ربات تلگرام و بله */
import { execSync, spawnSync } from 'node:child_process';
import readline from 'node:readline';
import crypto from 'node:crypto';
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
const ask = q => new Promise(r => rl.question(q, a => r(a.trim())));
const WR = process.platform === 'win32' ? 'npx.cmd wrangler' : 'npx wrangler';
const G='\x1b[32m', Y='\x1b[33m', C='\x1b[36m', R='\x1b[0m', B='\x1b[1m', D='\x1b[2m';
const shq = c => { try { return execSync(c,{encoding:'utf8',stdio:'pipe'}) } catch(e){ return (e.stdout||'')+(e.stderr||'') } };
const put = (k,v) => spawnSync(WR.split(' ')[0], [...WR.split(' ').slice(1),'secret','put',k],
  { input: v + '\n', encoding:'utf8' });

(async () => {
  console.log(`\n${B}راه‌اندازی ربات تلگرام و بله${R}\n`);
  console.log(`${D}اگر هنوز ربات نساخته‌اید:
  تلگرام → به @BotFather پیام بدهید، /newbot، اسم و آی‌دی بدهید، توکن بگیرید
  بله     → در اپ بله به @BotFather پیام بدهید، همین مراحل${R}\n`);

  const tg   = await ask('توکن ربات تلگرام (Enter = رد کن): ');
  const bale = await ask('توکن ربات بله (Enter = رد کن): ');
  if (!tg && !bale) { console.log('\nهیچ توکنی وارد نشد.\n'); rl.close(); return; }

  /* آدرس ورکر */
  let host = await ask('\nآدرس سایتتان (مثلاً sensacare.ir): ');
  host = host.replace(/^https?:\/\//,'').replace(/\/$/,'');
  if (!host) { console.log(`${Y}آدرس لازم است.${R}`); rl.close(); return; }

  const secret = crypto.randomBytes(12).toString('hex');
  put('BOT_SECRET', secret);
  if (tg)   put('TELEGRAM_BOT_TOKEN', tg);
  if (bale) put('BALE_BOT_TOKEN', bale);
  console.log(`${G}✓${R} توکن‌ها ذخیره شد`);

  console.log('\nدر حال اعمال روی سرور…');
  execSync(`${WR} deploy`, { stdio: 'inherit' });

  /* ثبت وب‌هوک */
  const reg = async (name, base, token) => {
    if (!token) return;
    const hook = `https://${host}/api/bot/${name}?s=${secret}`;
    const r = shq(`curl -s "${base}/bot${token}/setWebhook?url=${encodeURIComponent(hook)}"`);
    console.log(r.includes('"ok":true') ? `${G}✓${R} وب‌هوک ${name} ثبت شد`
                                        : `${Y}!${R} وب‌هوک ${name}: ${r.slice(0,140)}`);
  };
  await reg('telegram', 'https://api.telegram.org', tg);
  await reg('bale',     'https://tapi.bale.ai',     bale);

  console.log(`
${G}${B}تمام.${R}

  ${B}قدم آخر:${R} در هر دو ربات این پیام را بفرستید:
     ${C}/admin رمزِ‌پنلِ‌مدیریت${R}

  بعد از آن، فاکتور هر سفارش خودکار برایتان می‌آید،
  با دو دکمه: «پرداخت شد» و «لغو سفارش».
`);
  rl.close();
})();
```


<a id="deployjs"></a>
## `deploy.js`

```js
#!/usr/bin/env node
/* ==========================================================
   سِنسا — استقرار خودکار روی Cloudflare Workers با «توکن»
   بدون هیچ سؤال و بدون باز شدن مرورگر.

   اجرا:  npm run deploy

   متغیرهای لازم:
     CLOUDFLARE_API_TOKEN   توکن کلادفلر
     CLOUDFLARE_ACCOUNT_ID  شناسهٔ حساب کلادفلر

   متغیرهای اختیاری:
     ADMIN_PASS             رمز پنل مدیریت (اگر ندهید، خودش می‌سازد)
     ADMIN_USER             نام کاربری مدیر (پیش‌فرض admin)
     JWT_SECRET             کلید امضای توکن (اگر ندهید، خودش می‌سازد)
     SMS_PROVIDER / SMS_API_KEY / SMS_TEMPLATE
     TELEGRAM_BOT_TOKEN / BALE_BOT_TOKEN / BOT_SECRET
     D1_DATABASE_ID         اگر دیتابیس را از قبل ساخته‌اید
     RESET_DB=yes           جدول‌ها را پاک و از نو می‌سازد (خطرناک)
   ========================================================== */
import { execSync, spawnSync } from 'node:child_process';
import fs from 'node:fs';
import crypto from 'node:crypto';

const R = '\x1b[0m', B = '\x1b[1m', G = '\x1b[32m', Y = '\x1b[33m',
      C = '\x1b[36m', RED = '\x1b[31m', DIM = '\x1b[2m';
const say  = m => console.log(m);
const step = (n, t) => say(`\n${C}${B}[${n}]${R} ${B}${t}${R}`);
const ok   = m => say(`  ${G}✓${R} ${m}`);
const warn = m => say(`  ${Y}!${R} ${m}`);
const err  = m => say(`  ${RED}✗${R} ${m}`);
const info = m => say(`  ${DIM}${m}${R}`);
const die  = m => { err(m); process.exit(1); };

const WR = process.platform === 'win32' ? 'npx.cmd wrangler' : 'npx wrangler';
const WR_BIN = WR.split(' ')[0];
const WR_ARGS = WR.split(' ').slice(1);

const shq = cmd => {
  try { return execSync(cmd, { encoding: 'utf8', stdio: 'pipe' }); }
  catch (e) { return (e.stdout || '') + (e.stderr || ''); }
};
const sh = cmd => execSync(cmd, { encoding: 'utf8', stdio: 'pipe' });

/* wrangler گاهی JSON را با چند خط توضیح قاطی می‌کند */
const parseJSON = (text, open) => {
  const i = text.indexOf(open);
  if (i < 0) return null;
  try { return JSON.parse(text.slice(i)); } catch { return null; }
};

const putSecret = (name, value) => {
  const r = spawnSync(WR_BIN, [...WR_ARGS, 'secret', 'put', name],
    { input: String(value) + '\n', encoding: 'utf8' });
  return r.status === 0;
};

async function main() {
  say(`
${B}╭──────────────────────────────────────────╮
│   سِنسا — استقرار با توکن کلادفلر        │
╰──────────────────────────────────────────╯${R}`);

  /* ---------- ۰ نسخهٔ Node ---------- */
  const major = Number(process.versions.node.split('.')[0]);
  if (major < 22)
    die(`wrangler به Node نسخهٔ ۲۲ یا بالاتر نیاز دارد. شما ${process.versions.node} دارید.`);

  /* ---------- ۱ بررسی توکن ---------- */
  step(1, 'بررسی توکن');
  const RAW_TOKEN = process.env.CLOUDFLARE_API_TOKEN;
  if (!RAW_TOKEN)
    die('CLOUDFLARE_API_TOKEN تنظیم نشده است. راهنمای-توکن-کلادفلر.md را بخوانید.');

  /* فاصله و خطِ نوِ چسبیده به توکن، هنگام کپی‌کردن خیلی راحت جا می‌افتد و
     کلادفلر آن را یک توکنِ دیگر حساب می‌کند. اینجا برداشته می‌شود و چون
     wrangler هم از همین متغیر می‌خواند، تمیزشده را برمی‌گردانیم سرِ جایش. */
  const TOKEN = RAW_TOKEN.trim();
  process.env.CLOUDFLARE_API_TOKEN = TOKEN;
  if (TOKEN !== RAW_TOKEN)
    warn('دورِ توکن فاصله یا خطِ نو بود؛ برداشته شد.');

  /* گزارشِ «شکلِ» توکن — بدون اینکه هیچ تکه‌ای از خودش چاپ شود.
     وقتی توکن پذیرفته نمی‌شود، این می‌گوید مشکل از کپی‌کردن است یا از
     خودِ توکن. هیچ‌کدام از این‌ها توکن را لو نمی‌دهد. */
  const shape = () => {
    info(`طولِ توکن: ${TOKEN.length} نویسه` +
         (TOKEN.length === RAW_TOKEN.length ? '' : ` (پیش از پاک‌سازی ${RAW_TOKEN.length})`));
    info('فقط نویسه‌های مجاز (حرف، رقم، _ و -): ' +
         (/^[A-Za-z0-9_-]+$/.test(TOKEN) ? 'بله' : 'نه — چیزی غیرمجاز داخلش هست'));
    /* دو شکلِ رایج: قدیمی ۴۰ نویسهٔ بی‌پیشوند، تازه cfut_ و ۴۸ نویسه.
       طول به‌تنهایی چیزی را ثابت نمی‌کند، چون هر توکنِ تازه هم همین طول را دارد. */
    info('پیشوندِ cfut_ دارد: ' + (TOKEN.startsWith('cfut_') ? 'بله' : 'نه'));
    /* اثرانگشت: یک‌طرفه است و توکن از رویش درنمی‌آید، ولی می‌گوید رشتهٔ
       رسیده همان قبلی است یا عوض شده — تنها چیزی که طول نمی‌گوید. */
    info('اثرانگشت (۱۲ نویسهٔ اولِ SHA-256): ' +
         crypto.createHash('sha256').update(TOKEN).digest('hex').slice(0, 12));
  };

  const CF = 'https://api.cloudflare.com/client/v4';
  const cf = async path => {
    const r = await fetch(CF + path, { headers: { Authorization: 'Bearer ' + TOKEN } });
    return await r.json().catch(() => ({ success: false, errors: [{ message: 'پاسخ نامفهوم از کلادفلر' }] }));
  };
  const cfErrors = d => (d.errors || []).map(e => `${e.message} [code: ${e.code}]`).join(' / ') || 'دلیل نامشخص';

  const v = await cf('/user/tokens/verify');
  if (!v.success) {
    err('توکن پذیرفته نشد: ' + cfErrors(v));
    shape();
    info('اگر code برابر 1000 / 6003 / 6111 است: توکن ناقص یا غلط کپی شده — دوباره کپی کنید.');
    info('اگر code برابر 9109 است: توکن منقضی یا غیرفعال است — یکی جدید بسازید.');
    info('یادآوری: بعد از Roll کردنِ توکن، رشتهٔ تازه باید در');
    info('GitHub ← Settings ← Secrets and variables ← Actions ← CLOUDFLARE_API_TOKEN');
    info('هم به‌روز شود؛ وگرنه اینجا همان رشتهٔ باطل‌شده می‌رسد.');
    process.exit(1);
  }
  ok('توکن سالم است' + (v.result && v.result.status ? ` (${v.result.status})` : ''));

  /* شناسهٔ حساب — اگر ندادند، خودمان پیدا می‌کنیم */
  if (!process.env.CLOUDFLARE_ACCOUNT_ID) {
    const a = await cf('/accounts');
    const list = (a.success && a.result) || [];
    if (list.length === 1) {
      process.env.CLOUDFLARE_ACCOUNT_ID = list[0].id;
      ok(`شناسهٔ حساب خودکار پیدا شد: ${list[0].name}`);
    } else if (list.length > 1) {
      err('حساب شما بیش از یک اکانت دارد. CLOUDFLARE_ACCOUNT_ID را دستی بگذارید:');
      list.forEach(x => info(`${x.name} → ${x.id}`));
      process.exit(1);
    } else {
      warn('شناسهٔ حساب پیدا نشد. اگر خطا گرفتید، CLOUDFLARE_ACCOUNT_ID را دستی بگذارید.');
      info('دسترسی لازم برای پیدا کردن خودکار: Account Settings → Read');
    }
  }

  /* دسترسی D1 را همین‌جا چک کنیم تا وسط کار غافلگیر نشویم */
  const acct = process.env.CLOUDFLARE_ACCOUNT_ID;
  if (acct) {
    const d1 = await cf(`/accounts/${acct}/d1/database?per_page=1`);
    if (!d1.success) {
      err('توکن به D1 دسترسی ندارد: ' + cfErrors(d1));
      info('در صفحهٔ توکن، این ردیف را اضافه کنید:  Account → D1 → Edit');
      info('راهنمای-توکن-کلادفلر.md ← قدم ۴');
      process.exit(1);
    }
    ok('دسترسی D1 تأیید شد');
  }

  /* ---------- ۲ دیتابیس D1 ---------- */
  step(2, 'دیتابیس D1');
  let toml = fs.readFileSync('wrangler.toml', 'utf8');
  let id = process.env.D1_DATABASE_ID ||
           (/database_id\s*=\s*"([0-9a-f-]{30,})"/.exec(toml) || [])[1] || null;

  if (id) {
    ok(`از قبل تنظیم شده (${id.slice(0, 8)}…)`);
  } else {
    const arr = parseJSON(shq(`${WR} d1 list --json`), '[');
    const found = Array.isArray(arr) ? arr.find(d => d.name === 'sensa-db') : null;
    if (found) { id = found.uuid || found.database_id; ok('دیتابیس sensa-db از قبل وجود داشت'); }
  }
  if (!id) {
    info('در حال ساخت sensa-db …');
    const out = shq(`${WR} d1 create sensa-db`);
    const mm = out.match(/database_id\s*=\s*"([0-9a-f-]{30,})"/) ||
               out.match(/"uuid":\s*"([0-9a-f-]{30,})"/);
    if (!mm) { err('ساخت دیتابیس انجام نشد:'); say(out.slice(-900)); process.exit(1); }
    id = mm[1];
    ok('دیتابیس ساخته شد');
  }
  if (!new RegExp(`database_id\\s*=\\s*"${id}"`).test(toml)) {
    toml = toml.replace(/database_id\s*=\s*".*?"/, `database_id = "${id}"`);
    fs.writeFileSync('wrangler.toml', toml);
    ok('شناسهٔ دیتابیس در wrangler.toml نوشته شد');
  }

  /* ---------- ۳ نام کاربری مدیر ---------- */
  if (process.env.ADMIN_USER) {
    toml = fs.readFileSync('wrangler.toml', 'utf8')
      .replace(/ADMIN_USER\s*=\s*".*?"/, `ADMIN_USER = "${process.env.ADMIN_USER}"`);
    fs.writeFileSync('wrangler.toml', toml);
  }

  /* ---------- ۴ جدول‌ها ---------- */
  /* schema.sql با DROP TABLE شروع می‌شود، پس اجرایش داده‌ها را پاک می‌کند.
     فقط وقتی اجرایش می‌کنیم که *مطمئن* باشیم دیتابیس خالی است. اگر نتوانستیم
     مطمئن شویم، هیچ کاری نمی‌کنیم و با خطا می‌ایستیم — سکوت اینجا یعنی
     احتمال پاک شدن کل فروشگاه. */
  step(3, 'جدول‌های دیتابیس');
  const probe = shq(`${WR} d1 execute sensa-db --remote --json ` +
    `--command "SELECT name FROM sqlite_master WHERE type='table' AND name='products'"`);
  const res = parseJSON(probe, '[');
  if (!res || !res[0] || !Array.isArray(res[0].results)) {
    err('نتوانستم بفهمم جدول‌ها هستند یا نه. برای امنیت داده‌ها همین‌جا ایستادم.');
    info('پاسخ کلادفلر:'); say(probe.slice(-700));
    process.exit(1);
  }
  const hasTables = res[0].results.length > 0;

  if (hasTables && process.env.RESET_DB !== 'yes') {
    ok('جدول‌ها از قبل هستند — دست نخوردند');
  } else {
    if (hasTables) warn('RESET_DB=yes — همهٔ داده‌ها پاک می‌شود!');
    const out = shq(`${WR} d1 execute sensa-db --remote --json --file=./schema.sql -y`);
    const done = parseJSON(out, '[');
    if (!done) {
      err('ساخت جدول‌ها انجام نشد:'); say(out.slice(-900)); process.exit(1);
    }
    ok('جدول‌ها ساخته شدند');
  }

  /* ---------- مهاجرت‌ها ---------- */
  /* migrations.sql فقط CREATE ... IF NOT EXISTS دارد، پس اجرای دوباره‌اش
     بی‌خطر است و به داده‌های موجود دست نمی‌زند. */
  if (fs.existsSync('migrations.sql')) {
    const mout = shq(`${WR} d1 execute sensa-db --remote --json --file=./migrations.sql -y`);
    if (parseJSON(mout, '[')) ok('مهاجرت‌ها اعمال شد');
    else { err('اجرای مهاجرت‌ها انجام نشد:'); say(mout.slice(-700)); process.exit(1); }
  }

  /* ---------- ۵ استقرار ---------- */
  step(4, 'بالا آوردن سایت');
  let deployOut = '';
  try { deployOut = sh(`${WR} deploy`); }
  catch (e) { deployOut = (e.stdout || '') + (e.stderr || ''); }
  const urlM = deployOut.match(/https:\/\/[^\s]+\.workers\.dev/);
  if (!urlM) { err('استقرار انجام نشد:'); say(deployOut.slice(-1500)); process.exit(1); }
  const url = urlM[0];
  ok('سایت بالا آمد: ' + url);

  /* ---------- ۶ رمزها ---------- */
  step(5, 'رمزها و کلیدها');
  const list = shq(`${WR} secret list`);
  const has = k => new RegExp(`"${k}"`).test(list);
  let shownPass = null;

  if (process.env.JWT_SECRET) {
    putSecret('JWT_SECRET', process.env.JWT_SECRET) ? ok('JWT_SECRET ذخیره شد') : err('JWT_SECRET ذخیره نشد');
  } else if (has('JWT_SECRET')) {
    ok('JWT_SECRET از قبل هست');
  } else {
    putSecret('JWT_SECRET', crypto.randomBytes(32).toString('hex'))
      ? ok('JWT_SECRET خودکار ساخته شد') : err('JWT_SECRET ذخیره نشد');
  }

  if (process.env.ADMIN_PASS) {
    if (process.env.ADMIN_PASS.length < 8) die('ADMIN_PASS باید حداقل ۸ کاراکتر باشد.');
    putSecret('ADMIN_PASS', process.env.ADMIN_PASS) ? ok('رمز مدیر ذخیره شد') : err('رمز مدیر ذخیره نشد');
  } else if (has('ADMIN_PASS')) {
    ok('رمز مدیر از قبل هست');
  } else {
    shownPass = crypto.randomBytes(6).toString('base64url');
    putSecret('ADMIN_PASS', shownPass) ? ok('رمز مدیر خودکار ساخته شد') : err('رمز مدیر ذخیره نشد');
  }

  for (const k of ['SMS_PROVIDER', 'SMS_API_KEY', 'SMS_TEMPLATE',
                   'TELEGRAM_BOT_TOKEN', 'BALE_BOT_TOKEN', 'BOT_SECRET',
                   'TELEGRAM_CHAT_ID', 'BALE_CHAT_ID']) {
    if (process.env[k]) putSecret(k, process.env[k]) ? ok(k) : err(k + ' ذخیره نشد');
  }

  /* ---------- ربات‌ها: راز وب‌هوک و ثبت خودکار ---------- */
  const botTokens = { telegram: process.env.TELEGRAM_BOT_TOKEN, bale: process.env.BALE_BOT_TOKEN };
  if (botTokens.telegram || botTokens.bale) {
    step(6, 'ربات تلگرام و بله');
    const host = (process.env.PUBLIC_HOST || 'sensacare.ir').replace(/^https?:\/\//, '').replace(/\/$/, '');
    const secret = process.env.BOT_SECRET || crypto.randomBytes(12).toString('hex');
    putSecret('BOT_SECRET', secret) ? ok('راز وب‌هوک ذخیره شد') : err('راز وب‌هوک ذخیره نشد');

    const bases = { telegram: 'https://api.telegram.org', bale: 'https://tapi.bale.ai' };
    for (const [pf, token] of Object.entries(botTokens)) {
      if (!token) continue;
      const hook = `https://${host}/api/bot/${pf}?s=${secret}`;
      try {
        const r = await fetch(`${bases[pf]}/bot${token}/setWebhook`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ url: hook })
        });
        const d = await r.json().catch(() => ({}));
        d.ok ? ok(`وب‌هوک ${pf} ثبت شد`)
             : warn(`وب‌هوک ${pf} ثبت نشد: ${d.description || r.status}`);
      } catch (e) { warn(`وب‌هوک ${pf}: ${e.message}`); }
    }
  }

  /* ---------- ۷ دادهٔ اولیه ---------- */
  step(7, 'محصولات و مقالات اولیه');
  try {
    const r = await fetch(url + '/api/bootstrap');
    const d = await r.json();
    ok(`${d.products.length} محصول، ${d.articles.length} مقاله، ${d.categories.length} دسته`);
  } catch { warn('با اولین بازدید ساخته می‌شود.'); }

  /* ---------- ۸ آزمایش نهایی ----------
     تا حالا فقط api آزمایش می‌شد. یک‌بار پیش آمد که تنظیم فایل‌های سایت
     از پیکربندی افتاد: api سالم ماند ولی هیچ صفحه‌ای باز نمی‌شد و استقرار
     با موفقیت تمام شد. حالا خودِ صفحه هم باز می‌شود؛ اگر باز نشد، استقرار
     شکست‌خورده حساب می‌شود. */
  step(8, 'آزمایش باز شدن سایت');
  const host = (fs.readFileSync('wrangler.toml', 'utf8')
    .match(/^\s*PUBLIC_HOST\s*=\s*"([^"]+)"/m) || [])[1];
  const targets = [[url, 'آدرس ورکر']];
  if (host) targets.push(['https://' + host, 'دامنهٔ ' + host]);

  let broken = 0;
  for (const [base, label] of targets) {
    let res;
    try { res = await fetch(base + '/', { redirect: 'follow' }); }
    catch (e) { err(`${label}: باز نشد — ${e.message}`); broken++; continue; }
    const html = await res.text().catch(() => '');
    if (res.status !== 200) {
      err(`${label}: کد ${res.status}` + (/error code: 1101/.test(html)
        ? ' — ورکر خطا داد (۱۱۰۱). معمولاً یعنی تنظیم فایل‌های سایت به ورکر نرسیده.' : ''));
      broken++;
    } else if (!/<title|<html/i.test(html)) {
      err(`${label}: جواب داد ولی صفحهٔ html نبود`); broken++;
    } else ok(`${label}: باز شد`);
  }
  if (broken) {
    err('سایت بالا نیامد. استقرار ناتمام است.');
    process.exit(1);
  }

  /* ---------- پایان ---------- */
  say(`
${G}${B}╭──────────────────────────────────────────╮
│              کار تمام شد                 │
╰──────────────────────────────────────────╯${R}

  ${B}آدرس سایت:${R}   ${C}${url}${R}
  ${B}نام کاربری:${R}  ${process.env.ADMIN_USER || 'admin'}`);
  if (shownPass) say(`  ${B}رمز مدیر:${R}    ${C}${shownPass}${R}   ${Y}(یادداشتش کنید!)${R}`);
  say(`
  ${Y}توجه:${R} آدرس workers.dev از ایران باز نمی‌شود؛ برای تست فیلترشکن
  لازم است. بعد از وصل کردن دامنه، این مشکل تمام می‌شود.
`);
}

main().catch(e => { err(e.message); process.exit(1); });
```


<a id="setupjs"></a>
## `setup.js`

```js
#!/usr/bin/env node
/* ==========================================================
   سِنسا — راه‌انداز خودکار
   اجرا:  npm run setup
   ========================================================== */
import { execSync, spawnSync } from 'node:child_process';
import fs from 'node:fs';
import path from 'node:path';
import readline from 'node:readline';
import crypto from 'node:crypto';

const R = '\x1b[0m', B = '\x1b[1m', G = '\x1b[32m', Y = '\x1b[33m',
      C = '\x1b[36m', RED = '\x1b[31m', DIM = '\x1b[2m';

const say = m => console.log(m);
const step = (n, t) => say(`\n${C}${B}[${n}]${R} ${B}${t}${R}`);
const ok = m => say(`  ${G}✓${R} ${m}`);
const warn = m => say(`  ${Y}!${R} ${m}`);
const err = m => say(`  ${RED}✗${R} ${m}`);
const info = m => say(`  ${DIM}${m}${R}`);

const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
const ask = q => new Promise(res => rl.question(q, a => res(a.trim())));

const sh = (cmd, opts = {}) =>
  execSync(cmd, { encoding: 'utf8', stdio: opts.quiet ? 'pipe' : 'inherit', ...opts });
const shq = cmd => { try { return execSync(cmd, { encoding: 'utf8', stdio: 'pipe' }); }
                     catch (e) { return (e.stdout || '') + (e.stderr || ''); } };

const WR = process.platform === 'win32' ? 'npx.cmd wrangler' : 'npx wrangler';

async function main() {
  say(`
${B}╭──────────────────────────────────────────╮
│   سِنسا — راه‌انداز خودکار کلادفلر        │
╰──────────────────────────────────────────╯${R}`);
  say(`${DIM}این اسکریپت همهٔ مراحل را خودش انجام می‌دهد.
هر جا لازم باشد از شما می‌پرسد.${R}`);

  /* ---------- ۱ بررسی Node ---------- */
  step(1, 'بررسی Node.js');
  const v = process.versions.node.split('.')[0];
  if (Number(v) < 18) {
    err(`نسخهٔ Node شما ${process.versions.node} است. باید ۱۸ یا بالاتر باشد.`);
    info('از nodejs.org نسخهٔ LTS را نصب کنید و دوباره اجرا کنید.');
    process.exit(1);
  }
  ok(`Node ${process.versions.node}`);

  /* ---------- ۲ نصب وابستگی‌ها ---------- */
  step(2, 'نصب ابزارها');
  if (!fs.existsSync('node_modules')) {
    info('چند دقیقه طول می‌کشد…');
    try { sh('npm install'); ok('نصب شد'); }
    catch { err('نصب انجام نشد. اینترنت را بررسی کنید (شاید نیاز به فیلترشکن باشد).'); process.exit(1); }
  } else ok('از قبل نصب شده');

  /* ---------- ۳ ورود به کلادفلر ---------- */
  step(3, 'ورود به حساب کلادفلر');
  let who = shq(`${WR} whoami`);
  if (!/You are logged in|associated with the email/i.test(who)) {
    warn('وارد نشده‌اید. الان مرورگر باز می‌شود — دکمهٔ Allow را بزنید.');
    info('اگر مرورگر باز نشد یا صفحه بالا نیامد، فیلترشکن را روشن کنید.');
    await ask('  آماده‌اید؟ Enter بزنید… ');
    try { sh(`${WR} login`); } catch {}
    who = shq(`${WR} whoami`);
    if (!/You are logged in|associated with the email/i.test(who)) {
      err('ورود انجام نشد. دوباره امتحان کنید.'); process.exit(1);
    }
  }
  const email = (who.match(/[\w.+-]+@[\w-]+\.[\w.]+/) || ['—'])[0];
  ok(`وارد شدید: ${email}`);

  /* ---------- ۴ ساخت دیتابیس ---------- */
  step(4, 'ساخت دیتابیس D1');
  let toml = fs.readFileSync('wrangler.toml', 'utf8');
  const hasId = /database_id\s*=\s*"([0-9a-f-]{30,})"/.exec(toml);

  if (hasId) {
    ok(`دیتابیس از قبل تنظیم شده (${hasId[1].slice(0, 8)}…)`);
  } else {
    const list = shq(`${WR} d1 list --json`);
    let id = null;
    try {
      const arr = JSON.parse(list.slice(list.indexOf('[')));
      const found = arr.find(d => d.name === 'sensa-db');
      if (found) { id = found.uuid || found.database_id; ok('دیتابیس sensa-db از قبل وجود داشت'); }
    } catch {}

    if (!id) {
      info('در حال ساخت…');
      const out = shq(`${WR} d1 create sensa-db`);
      const mm = out.match(/database_id\s*=\s*"([0-9a-f-]{30,})"/) ||
                 out.match(/"uuid":\s*"([0-9a-f-]{30,})"/);
      if (!mm) { err('ساخت دیتابیس انجام نشد:'); say(out); process.exit(1); }
      id = mm[1]; ok('دیتابیس ساخته شد');
    }
    toml = toml.replace(/database_id\s*=\s*".*?"/, `database_id = "${id}"`);
    fs.writeFileSync('wrangler.toml', toml);
    ok('شناسهٔ دیتابیس در wrangler.toml ذخیره شد');
  }

  /* ---------- ۵ ساخت جدول‌ها ---------- */
  step(5, 'ساخت جدول‌های دیتابیس');
  const marker = '.setup-tables-done';
  if (fs.existsSync(marker)) {
    ok('از قبل ساخته شده');
  } else {
    const out = shq(`${WR} d1 execute sensa-db --remote --file=./schema.sql -y`);
    if (/error|Error/.test(out) && !/already exists/i.test(out)) {
      err('ساخت جدول‌ها انجام نشد:'); say(out.slice(0, 900)); process.exit(1);
    }
    fs.writeFileSync(marker, String(Date.now()));
    ok('جدول‌ها ساخته شدند');
  }

  /* ---------- ۶ رمزها ---------- */
  step(6, 'تنظیم رمزها');
  const secrets = shq(`${WR} secret list`);
  const has = k => secrets.includes(`"${k}"`) || secrets.includes(k);

  if (has('JWT_SECRET')) {
    ok('JWT_SECRET از قبل تنظیم شده');
  } else {
    const jwt = crypto.randomBytes(32).toString('hex');
    const r = spawnSync(WR.split(' ')[0], [...WR.split(' ').slice(1), 'secret', 'put', 'JWT_SECRET'],
      { input: jwt + '\n', encoding: 'utf8' });
    if (r.status === 0) ok('JWT_SECRET خودکار ساخته و ذخیره شد');
    else { err('ذخیره نشد'); say(r.stderr || ''); }
  }

  if (has('ADMIN_PASS')) {
    ok('رمز مدیر از قبل تنظیم شده');
    info('برای تغییر: npx wrangler secret put ADMIN_PASS');
  } else {
    say('');
    warn('یک رمز برای پنل مدیریت انتخاب کنید (حداقل ۸ کاراکتر).');
    let pass = '';
    while (pass.length < 8) {
      pass = await ask('  رمز مدیر: ');
      if (pass.length < 8) err('خیلی کوتاه است.');
    }
    const r = spawnSync(WR.split(' ')[0], [...WR.split(' ').slice(1), 'secret', 'put', 'ADMIN_PASS'],
      { input: pass + '\n', encoding: 'utf8' });
    if (r.status === 0) ok('رمز مدیر ذخیره شد');
    else { err('ذخیره نشد'); say(r.stderr || ''); }
  }

  const user = await ask('  نام کاربری مدیر (Enter = admin): ') || 'admin';
  toml = fs.readFileSync('wrangler.toml', 'utf8');
  toml = toml.replace(/ADMIN_USER\s*=\s*".*?"/, `ADMIN_USER = "${user}"`);
  fs.writeFileSync('wrangler.toml', toml);
  ok(`نام کاربری: ${user}`);

  /* ---------- ۷ پیامک ---------- */
  step(7, 'سرویس پیامک (اختیاری)');
  if (has('SMS_API_KEY')) {
    ok('از قبل تنظیم شده');
  } else {
    const want = (await ask('  الان تنظیمش کنیم؟ (y = بله / Enter = بعداً): ')).toLowerCase();
    if (want === 'y') {
      const prov = await ask('  سرویس (kavenegar / smsir): ');
      const key = await ask('  کلید API: ');
      const tpl = await ask('  نام یا شمارهٔ الگو: ');
      for (const [k, val] of [['SMS_PROVIDER', prov], ['SMS_API_KEY', key], ['SMS_TEMPLATE', tpl]]) {
        spawnSync(WR.split(' ')[0], [...WR.split(' ').slice(1), 'secret', 'put', k],
          { input: val + '\n', encoding: 'utf8' });
      }
      ok('تنظیم شد');
    } else {
      info('فعلاً کد تأیید داخل صفحه نشان داده می‌شود. هر وقت خواستید:');
      info('npm run sms');
    }
  }

  /* ---------- ۸ استقرار ---------- */
  step(8, 'بالا آوردن سایت');
  let deployOut = '';
  try { deployOut = sh(`${WR} deploy`, { quiet: true }); }
  catch (e) { deployOut = (e.stdout || '') + (e.stderr || ''); }
  const urlM = deployOut.match(/https:\/\/[^\s]+\.workers\.dev/);
  if (!urlM) { err('استقرار انجام نشد:'); say(deployOut.slice(-1200)); process.exit(1); }
  const url = urlM[0];
  ok('سایت بالا آمد');

  /* ---------- ۹ آماده‌سازی داده ---------- */
  step(9, 'ساخت محصولات و مقالات اولیه');
  try {
    const r = await fetch(url + '/api/bootstrap');
    const d = await r.json();
    ok(`${d.products.length} محصول، ${d.articles.length} مقاله، ${d.categories.length} دسته`);
  } catch { warn('بعداً با اولین بازدید ساخته می‌شود.'); }

  /* ---------- ۱۰ دامنه ---------- */
  step(10, 'دامنه');
  const dom = await ask('  دامنه‌تان (مثلاً sensacare.ir) یا Enter برای رد شدن: ');
  if (dom) {
    const zones = shq(`${WR} zones list 2>&1`);
    say('');
    info('اتصال دامنه از خط فرمان ممکن نیست و باید از پنل انجام شود:');
    say(`  ${B}۱.${R} dash.cloudflare.com → Workers & Pages → sensa`);
    say(`  ${B}۲.${R} Settings → Domains & Routes → Add → Custom domain`);
    say(`  ${B}۳.${R} بنویسید: ${C}${dom}${R}`);
    info('اگر نیم‌سرورها هنوز تأیید نشده‌اند، اول باید کلادفلر دامنه را فعال کند.');
  }

  /* ---------- پایان ---------- */
  say(`
${G}${B}╭──────────────────────────────────────────╮
│              کار تمام شد                 │
╰──────────────────────────────────────────╯${R}

  ${B}آدرس سایت:${R}  ${C}${url}${R}
  ${B}پنل مدیریت:${R}  پایین صفحه → «ورود مدیر»
  ${B}نام کاربری:${R}  ${user}

  ${Y}توجه:${R} آدرس workers.dev از ایران باز نمی‌شود.
  برای تست فیلترشکن روشن کنید. بعد از وصل کردن دامنه
  این مشکل حل می‌شود.

  ${DIM}دستورهای بعدی:
    npm run update   به‌روزرسانی سایت بعد از تغییر
    npm run sms      تنظیم سرویس پیامک
    npm run backup   گرفتن پشتیبان کامل${R}
`);
  rl.close();
}

main().catch(e => { err(e.message); rl.close(); process.exit(1); });
```


<a id="smsjs"></a>
## `sms.js`

```js
#!/usr/bin/env node
/* تنظیم سرویس پیامک */
import { spawnSync, execSync } from 'node:child_process';
import readline from 'node:readline';
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
const ask = q => new Promise(r => rl.question(q, a => r(a.trim())));
const WR = process.platform === 'win32' ? 'npx.cmd wrangler' : 'npx wrangler';
const C='\x1b[36m', G='\x1b[32m', R='\x1b[0m', B='\x1b[1m';

(async () => {
  console.log(`\n${B}تنظیم سرویس پیامک${R}\n`);
  console.log('در پنل پیامکی‌تان یک الگوی تأیید بسازید و کلید API را بردارید.\n');
  const prov = await ask('سرویس (kavenegar / smsir): ');
  const key  = await ask('کلید API: ');
  const tpl  = await ask('نام یا شمارهٔ الگو: ');
  for (const [k, v] of [['SMS_PROVIDER',prov],['SMS_API_KEY',key],['SMS_TEMPLATE',tpl]]) {
    spawnSync(WR.split(' ')[0], [...WR.split(' ').slice(1),'secret','put',k],
      { input: v + '\n', encoding: 'utf8' });
    console.log(`${G}✓${R} ${k}`);
  }
  console.log('\nدر حال اعمال…');
  execSync(`${WR} deploy`, { stdio: 'inherit' });
  console.log(`\n${G}${B}تمام. از این به بعد کد تأیید واقعاً پیامک می‌شود.${R}\n`);
  rl.close();
})();
```


<a id="serverassetsjs"></a>
## `server/assets.js`

```js
/* ==================== فایل‌های ثابت: جایِ ASSETS ====================
   روی کلادفلر، env.ASSETS یک بایندینگ است که فایل‌های پوشهٔ public را
   می‌دهد. کد در ۱۰ جا با env.ASSETS.fetch(request) صدایش می‌زند و یک
   Response می‌خواهد.

   این‌جا همان بایندینگ از روی دیسک ساخته می‌شود. چون خواندن از دیسک
   هزینه‌ای ندارد (برخلافِ کلادفلر که هر خواندن یک زیرْدرخواست بود)،
   سقفِ زیرْدرخواست دیگر اصلاً موضوع نیست.

   هدرهای فایلِ public/_headers هم همین‌جا خوانده و اعمال می‌شوند، تا
   همان هدرهای امنیتی که کلادفلر می‌گذاشت این‌جا هم گذاشته شوند. */

import { readFileSync, statSync } from 'node:fs';
import { join, normalize, extname } from 'node:path';

const TYPES = {
  '.html': 'text/html; charset=utf-8',
  '.js': 'text/javascript; charset=utf-8',
  '.css': 'text/css; charset=utf-8',
  '.json': 'application/json; charset=utf-8',
  '.svg': 'image/svg+xml',
  '.png': 'image/png',
  '.jpg': 'image/jpeg',
  '.jpeg': 'image/jpeg',
  '.webp': 'image/webp',
  '.gif': 'image/gif',
  '.ico': 'image/x-icon',
  '.woff2': 'font/woff2',
  '.woff': 'font/woff',
  '.txt': 'text/plain; charset=utf-8',
  '.tpl': 'text/plain; charset=utf-8',
  '.xml': 'application/xml; charset=utf-8',
  '.webmanifest': 'application/manifest+json',
  /* فایلِ نصبِ اندروید. بی این، با نوعِ ناشناس سرو می‌شد و بعضی
     مرورگرهای گوشی به‌جای نصب، بازش می‌کردند. */
  '.apk': 'application/vnd.android.package-archive',
};

/* public/_headers را می‌خواند: هر بلوک یک مسیر و چند هدر.
   قانون‌ها به ترتیبِ فایل اعمال می‌شوند، پس بلوکِ بعدی روی قبلی
   می‌نشیند — همان رفتاری که کلادفلر دارد. */
function loadHeaderRules(root) {
  let text;
  try { text = readFileSync(join(root, '_headers'), 'utf8'); }
  catch { return []; }
  const rules = [];
  let cur = null;
  for (const raw of text.split('\n')) {
    const line = raw.replace(/\s+$/, '');
    if (!line.trim() || line.trim().startsWith('#')) continue;
    if (!/^\s/.test(line)) {
      cur = { pattern: line.trim(), headers: [] };
      rules.push(cur);
      continue;
    }
    if (!cur) continue;
    const i = line.indexOf(':');
    if (i < 0) continue;
    cur.headers.push([line.slice(0, i).trim(), line.slice(i + 1).trim()]);
  }
  return rules;
}

const matches = (pattern, path) => {
  if (pattern === '/*') return true;
  if (pattern.endsWith('/*')) return path.startsWith(pattern.slice(0, -1));
  return pattern === path;
};

export function makeAssets(root, { cache = true } = {}) {
  const rules = loadHeaderRules(root);
  const mem = new Map();

  /* فایل را می‌خواند و در حافظه نگه می‌دارد؛ اگر روی دیسک عوض شده
     باشد دوباره می‌خواند. پنجاه فایلِ کوچک‌اند، پس جا نمی‌گیرد. */
  const read = file => {
    let st;
    try { st = statSync(file); } catch { return null; }
    if (!st.isFile()) return null;
    if (cache) {
      const hit = mem.get(file);
      if (hit && hit.mtime === st.mtimeMs) return hit;
    }
    const entry = { buf: readFileSync(file), mtime: st.mtimeMs, size: st.size, file };
    entry.etag = '"' + st.size.toString(16) + '-' + Math.round(st.mtimeMs).toString(16) + '"';
    if (cache) mem.set(file, entry);
    return entry;
  };

  /* آدرسِ درخواست را به فایل تبدیل می‌کند و جلوی بیرون‌رفتن از
     پوشهٔ public را می‌گیرد (../.. در مسیر). */
  const resolve = pathname => {
    let p;
    try { p = decodeURIComponent(pathname); } catch { p = pathname; }
    if (p.includes('\0')) return null;
    p = normalize(p);
    if (!p.startsWith('/')) p = '/' + p;
    if (p.includes('..')) return null;

    const base = join(root, p);
    if (!base.startsWith(root)) return null;

    if (p.endsWith('/')) return read(join(base, 'index.html'));
    return read(base)
        || (extname(p) ? null : (read(base + '.html') || read(join(base, 'index.html'))));
  };

  return {
    async fetch(request) {
      const req = request instanceof Request ? request : new Request(request);
      const url = new URL(req.url);
      const entry = resolve(url.pathname);

      const headers = new Headers();
      for (const r of rules) {
        if (!matches(r.pattern, url.pathname)) continue;
        for (const [k, v] of r.headers) headers.set(k, v);
      }

      if (!entry) {
        headers.set('Content-Type', 'text/plain; charset=utf-8');
        return new Response('Not Found', { status: 404, headers });
      }

      headers.set('Content-Type', TYPES[extname(entry.file).toLowerCase()] || 'application/octet-stream');
      headers.set('ETag', entry.etag);
      if (!headers.has('Cache-Control')) headers.set('Cache-Control', 'public, max-age=300');

      if (req.headers.get('if-none-match') === entry.etag)
        return new Response(null, { status: 304, headers });

      if (req.method === 'HEAD') {
        headers.set('Content-Length', String(entry.size));
        return new Response(null, { status: 200, headers });
      }
      return new Response(entry.buf, { status: 200, headers });
    },
  };
}
```


<a id="serverbotcheckjs"></a>
## `server/botcheck.js`

```js
/* ==================== ربات‌ها کجا گیر کرده‌اند ====================

   وقتی پیامی نمی‌رسد، چند چیز می‌تواند علتش باشد و از بیرون همه شبیه
   هم‌اند: سکوت.

     ۱. توکن نیست. botCall در این حالت {skipped:true} برمی‌گرداند و
        هیچ خطایی جایی ثبت نمی‌شود.
     ۲. توکن هست ولی راهِ خروج بسته است. api.telegram.org از ایران
        بسته است، پس بی TG_BASE هر فراخوانی در سکوت شکست می‌خورد.
     ۳. توکن و راه هر دو هست، ولی وب‌هوک جای دیگری اشاره می‌کند —
        مثلاً به ورکرِ قدیمی. پیامِ کاربر اصلاً به این سرور نمی‌رسد.

   دو سایت توکن‌هایشان را دو جور نگه می‌دارند و این تفاوت بارها گمراه
   کرده: فروشگاه از متغیرِ محیطی یا کلیدهای سادهٔ tgToken/baleToken
   می‌خواند، ولی اس‌ال‌تک هر دو را داخلِ یک تنظیمِ JSON به نامِ
   sltechSite دارد. پس این‌جا هر دو شکل خوانده می‌شود، وگرنه یکی‌شان
   بی‌دلیل «توکن ندارد» گزارش می‌شد.

     SLTECH_ENV=/etc/sensa/env  node server/botcheck.js
     SLTECH_ENV=/etc/sltech/env node server/botcheck.js

   با «--offline» به شبکه دست نمی‌زند و فقط می‌گوید توکن از کجا
   می‌آید و از کدام راه قرار است برود — وقتی راهِ خروج بسته است و
   نمی‌خواهی پایِ هر فراخوانی منتظر بمانی.

   هیچ توکنی چاپ نمی‌شود؛ فقط شناسهٔ پیش از «:» و طولش، تا بشود دو
   سرویس را مقایسه کرد بی‌آنکه رمزی در جایی بیفتد.                   */

import { DatabaseSync } from 'node:sqlite';
import { readFileSync, existsSync } from 'node:fs';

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

const OFFLINE = process.argv.includes('--offline');
const ENVF = process.env.SLTECH_ENV || '/etc/sltech/env';
const cfg  = { ...loadEnvFile(ENVF), ...process.env };
const DBF  = cfg.DB_FILE || '/var/lib/sltech/sltech.db';

const ok   = m => console.log('   ok   ' + m);
const bad  = m => console.log('   BAD  ' + m);
const note = m => console.log('        ' + m);
const say  = m => console.log('\n== ' + m);

/* توکن را نشان نمی‌دهیم، فقط شناسه‌اش: توکنِ تلگرام با «<id>:» شروع
   می‌شود و همان بخش رازی نیست — برای تشخیصِ اینکه دو سرویس یک ربات
   را صدا می‌زنند یا نه کافی است. */
const fingerprint = t => {
  const s = String(t || '');
  if (!s) return '-';
  const id = s.includes(':') ? s.split(':')[0] : '?';
  return `${id}:…  (${s.length} نویسه)`;
};

/* این‌جا یک بار لغزیدم و باید جلویش گرفته شود: توکن را با احتیاط
   نشان می‌دادم ولی دو راز دیگر را کامل چاپ می‌کردم.
     • آدرسِ وب‌هوک، که رمزش را در «s=» دارد — همان رمزی که نبودنش
       یعنی هر کسی می‌تواند پیامِ جعلی به سایت بفرستد.
     • TG_BASE، که مسیرِ مخفیِ رله در خودش دارد.
   خروجیِ این ابزار همان‌جایی می‌رود که آدم کپی‌اش می‌کند و برای
   دیگری می‌فرستد، پس باید خودش تمیز باشد. */
const hideS = u => String(u || '').replace(/([?&]s=)[^&]*/gi, '$1…');
const hidePath = u => {
  try { const x = new URL(u); return x.origin + (x.pathname === '/' ? '' : '/…'); }
  catch { return String(u || ''); }
};

let db = null;
try { db = new DatabaseSync(DBF, { readOnly: true }); }
catch (e) { bad(`دیتابیس باز نشد: ${DBF} — ${e.message}`); process.exit(1); }

const raw = k => {
  try { return db.prepare('SELECT v FROM settings WHERE k = ?').get(k)?.v ?? ''; }
  catch { return ''; }
};
/* مقدارها گاهی JSON‌اند و گاهی رشتهٔ ساده؛ هر دو را می‌پذیریم. */
const str = k => { const v = raw(k); try { const p = JSON.parse(v); return typeof p === 'string' ? p : v; } catch { return v; } };
const obj = k => { try { const p = JSON.parse(raw(k)); return p && typeof p === 'object' ? p : {}; } catch { return {}; } };

console.log(`تنظیمات: ${ENVF}`);
console.log(`دیتابیس: ${DBF}`);

const site = obj('sltechSite');

/* هر ربات: از کجا توکن بگیر، با کدام پایه بیرون برو. */
/* رمزی که خودِ سرور هنگامِ تحویل چک می‌کند. دو مسیر دو رمزِ جدا
   دارند: فروشگاه botSecret (یا BOT_SECRET) و اس‌ال‌تک slBotSecret. */
const shopSecret = str('botSecret') || cfg.BOT_SECRET || '';
const slSecret   = str('slBotSecret') || '';

const BOTS = [
  { fa: 'فروشگاه · تلگرام', kind: 'telegram', secret: shopSecret, sfrom: 'botSecret',
    token: cfg.TELEGRAM_BOT_TOKEN || str('tgToken'),
    from:  cfg.TELEGRAM_BOT_TOKEN ? 'TELEGRAM_BOT_TOKEN' : 'settings.tgToken' },
  { fa: 'فروشگاه · بله', kind: 'bale', secret: shopSecret, sfrom: 'botSecret',
    token: cfg.BALE_BOT_TOKEN || str('baleToken'),
    from:  cfg.BALE_BOT_TOKEN ? 'BALE_BOT_TOKEN' : 'settings.baleToken' },
  { fa: 'اس‌ال‌تک · تلگرام', kind: 'telegram', secret: slSecret, sfrom: 'slBotSecret',
    token: site.tgToken || '',   from: 'settings.sltechSite.tgToken' },
  { fa: 'اس‌ال‌تک · بله', kind: 'bale', secret: slSecret, sfrom: 'slBotSecret',
    token: site.baleToken || '', from: 'settings.sltechSite.baleToken' },
];

const BASE = {
  telegram: { key: 'TG_BASE',   direct: 'https://api.telegram.org', blocked: true },
  bale:     { key: 'BALE_BASE', direct: 'https://tapi.bale.ai',     blocked: false },
};

let problems = 0, found = 0;

for (const b of BOTS) {
  if (!b.token) { console.log(`\n== ${b.fa}\n        توکنی ندارد (${b.from}) — رد می‌شود`); continue; }
  found++;
  say(b.fa);
  ok(`توکن از ${b.from} — ${fingerprint(b.token)}`);

  const bs = BASE[b.kind];
  const base = cfg[bs.key] || bs.direct;
  if (base === bs.direct && bs.blocked) {
    problems++;
    bad(`${bs.key} تنظیم نشده، پس مستقیم به ${bs.direct} می‌رود.`);
    note('و آن از ایران بسته است — خروجی در سکوت شکست می‌خورد.');
  } else {
    ok(`راهِ خروج: ${hidePath(base)}`);
  }

  if (OFFLINE) continue;

  const api = `${base.replace(/\/+$/, '')}/bot${b.token}`;
  try {
    const r = await fetch(`${api}/getMe`, { signal: AbortSignal.timeout(15000) });
    const j = await r.json().catch(() => null);
    if (j && j.ok) ok(`ربات جواب داد: @${j.result.username}`);
    else { problems++; bad(`getMe: ${JSON.stringify(j || {}).slice(0, 200)}`); }
  } catch (e) { problems++; bad(`getMe نرسید: ${e.message}`); }

  try {
    const r = await fetch(`${api}/getWebhookInfo`, { signal: AbortSignal.timeout(15000) });
    const j = await r.json().catch(() => null);
    const w = j && j.ok ? j.result : null;
    if (!w) { problems++; bad('getWebhookInfo جواب نداد'); }
    else if (!w.url) {
      problems++;
      bad('وب‌هوک تنظیم نشده — پیامِ کاربرها به این سرور نمی‌رسد.');
      note('در پنل، «وصل کردن ربات‌ها به سایت» را بزن.');
    } else {
      ok(`وب‌هوک: ${hideS(w.url)}`);

      /* «وب‌هوک ثبت است» کافی نیست. کدِ تحویل این شکل است:
             if (secret && s !== secret) return 403
         یعنی اگر رمزِ سمتِ سرور خالی باشد، شرط اصلاً اجرا نمی‌شود و
         مسیر برای همه باز است — و از بیرون هیچ فرقی با حالتِ سالم
         ندارد. یک بار همین‌جا «هیچ ایرادی نیست» گفتم در حالی که مسیر
         باز بود. پس رمزِ دو سر با هم سنجیده می‌شود. */
      let sent = '';
      try { sent = new URL(w.url).searchParams.get('s') || ''; } catch (e) {}
      if (!b.secret) {
        problems++;
        bad(`${b.sfrom} خالی است — این مسیر هیچ محافظی ندارد.`);
        note('هر کسی آدرس را بداند می‌تواند پیامِ جعلی به سایت بفرستد.');
      } else if (sent !== b.secret) {
        problems++;
        bad('رمزِ داخلِ وب‌هوک با رمزِ سرور یکی نیست — تحویل‌ها ۴۰۳ می‌گیرند.');
        note('وب‌هوک را دوباره ثبت کن تا با رمزِ تازه بنشیند.');
      } else {
        ok('و رمزش با رمزِ سرور می‌خواند');
      }
      if (w.pending_update_count) note(`${w.pending_update_count} پیامِ معطل`);
      if (w.last_error_message) {
        problems++;
        bad(`آخرین خطا: ${w.last_error_message}`);
        if (w.last_error_date)
          note(`در ${new Date(w.last_error_date * 1000).toISOString()}`);
      }
    }
  } catch (e) { problems++; bad(`getWebhookInfo نرسید: ${e.message}`); }
}

say('گفتگوهای ثبت‌شده');
try {
  const rows = db.prepare('SELECT platform, COUNT(*) n FROM bot_chats GROUP BY platform').all();
  if (!rows.length) note('هیچ — کسی هنوز با ربات‌ها حرف نزده');
  for (const r of rows) console.log(`        ${r.platform}: ${r.n}`);
} catch (e) { note('جدولِ bot_chats خوانده نشد: ' + e.message); }

db.close();
console.log();
if (!found) {
  console.log('هیچ رباتی توکن ندارد. این سرویس نمی‌تواند پیامی بفرستد.');
  process.exit(1);
}
console.log(problems ? `${problems} ایراد پیدا شد.` : 'هیچ ایرادی پیدا نشد.');
process.exit(problems ? 1 : 0);
```


<a id="serverd1js"></a>
## `server/d1.js`

```js
/* ==================== دیتابیس: D1 روی SQLite ====================
   کد در ۶۹ جا با env.DB حرف می‌زند، همیشه با همین چند دستور:

     env.DB.prepare(sql).bind(...).all()    -> { results: [...] }
     env.DB.prepare(sql).bind(...).first()  -> یک ردیف یا null
     env.DB.prepare(sql).bind(...).run()    -> { meta: { changes } }
     env.DB.batch([stmt, stmt, ...])        -> همه با هم، در یک تراکنش

   این فایل همان چند دستور را روی SQLite‌ی خودِ نود پیاده می‌کند، با
   همان شکلِ ورودی و خروجی. نتیجه: هیچ‌کدام از آن ۶۹ جا عوض نمی‌شود.

   SQLite‌ی نود همگام است و D1 ناهمگام؛ برای همین همه‌چیز در تابعِ
   async پیچیده شده تا await کردنش مثلِ قبل جواب بدهد. */

import { DatabaseSync } from 'node:sqlite';

/* D1 به undefined و boolean اجازه می‌دهد، SQLite‌ی نود نه. همان‌جا
   ترجمه می‌شوند تا یک فراموشیِ کوچک در کد، به خطای زمانِ اجرا نرسد. */
const val = v => {
  if (v === undefined || v === null) return null;
  if (typeof v === 'boolean') return v ? 1 : 0;
  if (typeof v === 'bigint') return Number(v);
  if (v instanceof Date) return v.getTime();
  return v;
};

class Stmt {
  constructor(db, sql, params) { this.db = db; this.sql = sql; this.params = params || []; }

  /* D1 با bind یک statementِ تازه می‌دهد و اصلی را دست نمی‌زند. */
  bind(...args) { return new Stmt(this.db, this.sql, args.map(val)); }

  _s() { return this.db._prep(this.sql); }

  async all() {
    const rows = this._s().all(...this.params);
    return { results: rows, success: true, meta: { rows_read: rows.length } };
  }

  /* D1 وقتی ردیفی نیست null می‌دهد؛ SQLite‌ی نود undefined. */
  async first(col) {
    const row = this._s().get(...this.params);
    if (row === undefined || row === null) return null;
    return col === undefined ? row : (row[col] ?? null);
  }

  async run() {
    const r = this._s().run(...this.params);
    return { success: true, meta: {
      changes: Number(r.changes ?? 0),
      last_row_id: Number(r.lastInsertRowid ?? 0),
    } };
  }

  async raw() {
    const rows = this._s().all(...this.params);
    return rows.map(r => Object.values(r));
  }
}

class D1 {
  constructor(file) {
    this.db = new DatabaseSync(file);
    /* WAL: خواندن و نوشتن همزمان قفلِ هم نمی‌شوند و در قطعِ برق
       دیتابیس سالم می‌ماند. busy_timeout هم جلوی خطای فوریِ
       «database is locked» را می‌گیرد. */
    this.db.exec('PRAGMA journal_mode = WAL');
    this.db.exec('PRAGMA busy_timeout = 5000');
    this.db.exec('PRAGMA synchronous = NORMAL');
    this._cache = new Map();
  }

  /* هر SQL یک بار آماده می‌شود و بعد دوباره به کار می‌رود. */
  _prep(sql) {
    let s = this._cache.get(sql);
    if (!s) { s = this.db.prepare(sql); this._cache.set(sql, s); }
    return s;
  }

  prepare(sql) { return new Stmt(this, sql); }

  /* مثلِ D1: یا همه انجام می‌شوند یا هیچ‌کدام. */
  async batch(stmts) {
    this.db.exec('BEGIN');
    try {
      const out = [];
      for (const st of stmts) out.push(await st.all());
      this.db.exec('COMMIT');
      return out;
    } catch (e) {
      try { this.db.exec('ROLLBACK'); } catch {}
      throw e;
    }
  }

  async exec(sql) {
    this.db.exec(sql);
    return { count: 0, duration: 0 };
  }

  close() { try { this.db.close(); } catch {} }
}

export const openDB = file => new D1(file);
```


<a id="serverfiles-fsjs"></a>
## `server/files-fs.js`

```js
/* ==================== جای فایل‌ها روی دیسک ====================
   روی سرورِ خودمان، بایتِ پیوست‌ها داخلِ دیتابیس نمی‌نشیند: پشتیبانِ
   ساعتی هر ساعت یک نسخهٔ کاملِ دیتابیس می‌گیرد و با فایل‌ها داخلش،
   همان پشتیبان در یک هفته ده‌ها گیگ می‌شد.

   نامِ فایل همان شناسهٔ تصادفیِ ردیف است (۲۴ حرفِ hex) و از ورودیِ
   کاربر ساخته نمی‌شود، پس «..» و اسلش و چیزهای شبیهش اصلاً راه
   ندارند. باز هم پیش از ساختنِ مسیر بررسی می‌شود — یک خط است و جلوی
   ردهٔ کاملی از اشتباه را می‌گیرد. */
import { mkdirSync, readFileSync, writeFileSync, unlinkSync, existsSync } from 'node:fs';
import { join } from 'node:path';

const OK_ID = /^[0-9a-f]{8,64}$/;

export function makeFiles(dir) {
  mkdirSync(dir, { recursive: true });
  const path = id => {
    if (!OK_ID.test(String(id || ''))) throw new Error('شناسهٔ فایل درست نیست');
    return join(dir, id);
  };
  return {
    dir,
    async put(id, bytes) { writeFileSync(path(id), Buffer.from(bytes)); },
    async get(id) {
      const f = path(id);
      if (!existsSync(f)) return null;
      return new Uint8Array(readFileSync(f));
    },
    async del(id) { const f = path(id); if (existsSync(f)) unlinkSync(f); }
  };
}
```


<a id="serverhistjs"></a>
## `server/hist.js`

```js
/* ==================== نسخه‌های پیشینِ یک کارتابل ====================
   همان فهرستی که در صفحهٔ «تنظیمات» دیده می‌شود، از خطِ فرمانِ سرور —
   و برگرداندنِ هر کدام.

     node server/hist.js                 کدام کارتابل‌ها هستند
     node server/hist.js siamak          فهرستِ نسخه‌ها
     node server/hist.js siamak 1234     برگرداندنِ نسخهٔ ۱۲۳۴

   چرا از خطِ فرمان: وقتی داده‌ای گم می‌شود، اولین کاری که باید بشود
   نگاه کردن است، نه کلیک کردن. از این‌جا می‌شود فهرست را کامل دید و
   دقیقاً گفت کدام نسخه چه دارد — بی‌آنکه لازم باشد کسی وارد کارتابل
   شود و با باز شدنِ صفحه چیزی روی چیزی بنویسد. */

import { openDB } from './d1.js';
import { readFileSync, existsSync } from 'node:fs';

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
const DB  = openDB(cfg.DB_FILE || '/var/lib/sltech/sltech.db');
const env = { ...cfg, DB };

const K = await import('../src/kartabl.js');

const fa = n => String(n).replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
const when = ms => {
  try {
    return new Intl.DateTimeFormat('fa-IR',
      { dateStyle: 'short', timeStyle: 'short', timeZone: 'Asia/Tehran' }).format(new Date(ms));
  } catch { return String(ms); }
};

const slug = process.argv[2];
const id   = process.argv[3];

const panels = await K.allPanels(env);

if (!slug) {
  console.log('کارتابل‌ها:\n');
  for (const p of panels) {
    const cur = await K.loadKartabl(env, p).catch(() => null);
    const n = cur && cur.state ? (cur.state.days || []).length : 0;
    console.log(`  ${String(p.slug).padEnd(12)} ${String(p.name || '').padEnd(16)}` +
                ` rev ${String(cur ? cur.rev : '—').padEnd(6)} ${fa(n)} سطرِ برنامهٔ روزانه`);
  }
  console.log('\nفهرستِ نسخه‌ها:  node server/hist.js <slug>');
  DB.close();
  process.exit(0);
}

const panel = panels.find(p => p.slug === slug || p.id === slug || p.user === slug);
if (!panel) {
  console.error(`کارتابلی به نامِ «${slug}» نیست. بدونِ آرگومان بزن تا فهرست را ببینی.`);
  DB.close();
  process.exit(1);
}

/* ---------- برگرداندن ---------- */
if (id) {
  const r = await K.restoreKartablSnapshot(env, panel, Number(id));
  if (!r.ok) { console.error('نشد: ' + r.error); DB.close(); process.exit(1); }
  console.log(`✓ نسخهٔ ${fa(id)} برگشت (${r.which}) — rev تازه: ${fa(r.rev)}`);
  const cur = await K.loadKartabl(env, panel);
  console.log(`   برنامهٔ روزانه حالا ${fa((cur.state.days || []).length)} سطر دارد.`);
  DB.close();
  process.exit(0);
}

/* ---------- فهرست ---------- */
const cur = await K.loadKartabl(env, panel);
console.log(`کارتابلِ «${panel.name}»  —  rev ${fa(cur.rev)}  —  آخرین نوشتن ${when(cur.updated)}`);
if (cur.state) {
  const md = cur.state.monthsData || {};
  const ck = cur.state.currentMonthKey;
  console.log(`   ماهِ جاری: ${ck}   ماه‌ها: ${Object.keys(md).length}`);
  console.log(`   برنامهٔ روزانه: ${fa((cur.state.days || []).length)} سطر` +
              `   بایگانیِ همان ماه: ${fa(((md[ck] || {}).days || []).length)} سطر`);
}
console.log('');

const items = await K.listKartablHistory(env, panel);
if (!items.length) { console.log('هیچ نسخه‌ای ثبت نشده.'); DB.close(); process.exit(0); }

console.log(`${fa(items.length)} نسخه (تازه‌ترین بالا):\n`);
console.log('    شناسه   چه وقت              چه چیزی');
console.log('    ' + '-'.repeat(62));
for (const it of items) {
  const what = it.which === 'db' ? 'دیتابیس' : 'کارها و ماه‌ها';
  const sum = it.sum ? Object.keys(it.sum).map(k => k + ' ' + fa(it.sum[k])).join(' · ') : '—';
  console.log(`    ${String(it.id).padStart(5)}   ${when(it.at).padEnd(18)}  ${what} — ${sum}`);
}
console.log('\nبرگرداندن:  node server/hist.js ' + panel.slug + ' <شناسه>');
DB.close();
```


<a id="serverimport-d1js"></a>
## `server/import-d1.js`

```js
/* ==================== آوردنِ دادهٔ D1 ====================
   خروجیِ «wrangler d1 export» یک فایلِ SQL است. این ابزار آن را داخلِ
   دیتابیسِ سرور می‌ریزد.

     node server/import-d1.js dump.sql

   ترتیبِ کار عمدی است: اول همه‌چیز در یک فایلِ *تازه* ساخته می‌شود و
   فقط وقتی کامل و سالم درآمد، جایِ دیتابیسِ فعلی می‌نشیند. اگر وسطِ
   کار خطایی بیفتد، فایلِ نیمه‌کاره دور ریخته می‌شود و دیتابیسِ فعلی
   دست‌نخورده سرِ جایش می‌ماند. (اول کنار گذاشتن و بعد وارد کردن،
   یعنی یک خطا سرور را بی‌دیتابیس رها می‌کند.)

   دو نکته که ساده‌اش نمی‌گذارد:
   • دستورها را نمی‌شود سرِ «;» تکه کرد: دادهٔ کارتابل‌ها JSON است و
     داخلش هم «;» هست هم خطِ جدید. پس جداکننده باید بفهمد کِی داخلِ
     رشته است و کِی بیرون.
   • D1 چند جدولِ داخلیِ خودش را هم در خروجی می‌گذارد (_cf_…) که این‌جا
     معنایی ندارند و باید کنار گذاشته شوند. */

import { DatabaseSync } from 'node:sqlite';
import { readFileSync, existsSync, renameSync, unlinkSync, mkdirSync } from 'node:fs';
import { dirname } from 'node:path';

/* دستورها را جدا می‌کند، با حواس به رشته‌ها و توضیح‌ها. */
function statements(sql) {
  const out = [];
  let buf = '', i = 0;
  while (i < sql.length) {
    const c = sql[i];

    if (c === "'") {                       /* رشته: دو آپوستروف یعنی یکی */
      let j = i + 1;
      while (j < sql.length) {
        if (sql[j] === "'") { if (sql[j + 1] === "'") j += 2; else { j++; break; } }
        else j++;
      }
      buf += sql.slice(i, j); i = j; continue;
    }
    if (c === '"' || c === '`') {          /* نامِ جدول یا ستون */
      const q = c; let j = i + 1;
      while (j < sql.length && sql[j] !== q) j++;
      buf += sql.slice(i, j + 1); i = j + 1; continue;
    }
    if (c === '-' && sql[i + 1] === '-') { /* توضیحِ تک‌خطی */
      while (i < sql.length && sql[i] !== '\n') i++;
      continue;
    }
    if (c === '/' && sql[i + 1] === '*') {
      const e = sql.indexOf('*/', i + 2);
      i = e < 0 ? sql.length : e + 2; continue;
    }
    if (c === ';') { const s = buf.trim(); if (s) out.push(s); buf = ''; i++; continue; }

    buf += c; i++;
  }
  const s = buf.trim();
  if (s) out.push(s);
  return out;
}

/* چیزهایی که نباید وارد شوند. */
const SKIP = [
  /^PRAGMA\b/i,
  /^BEGIN\b/i, /^COMMIT\b/i, /^ROLLBACK\b/i,
  /^(CREATE|INSERT\s+INTO|DELETE\s+FROM|DROP)\s+(TABLE\s+)?(IF\s+(NOT\s+)?EXISTS\s+)?["'`]?(_cf_|sqlite_)/i,
];

const file = process.argv[2];
if (!file || !existsSync(file)) {
  console.error('کاربرد: node server/import-d1.js <فایل dump.sql>');
  process.exit(1);
}

let DB_FILE = process.env.DB_FILE;
const envFile = process.env.SLTECH_ENV || '/etc/sltech/env';
if (!DB_FILE && existsSync(envFile)) {
  const m = readFileSync(envFile, 'utf8').match(/^\s*DB_FILE\s*=\s*(.+)$/m);
  if (m) DB_FILE = m[1].trim().replace(/^["']|["']$/g, '');
}
DB_FILE = DB_FILE || '/var/lib/sltech/sltech.db';
mkdirSync(dirname(DB_FILE), { recursive: true });

const NEW = DB_FILE + '.new';
const drop = p => { try { if (existsSync(p)) unlinkSync(p); } catch {} };
const dropNew = () => { drop(NEW); drop(NEW + '-wal'); drop(NEW + '-shm'); };
dropNew();

const sql = readFileSync(file, 'utf8');
const all = statements(sql);
const use = all.filter(s => !SKIP.some(re => re.test(s)));
console.log(`دستورها: ${all.length} — واردشدنی: ${use.length} — ردشده: ${all.length - use.length}`);

/* ---------- ساختِ فایلِ تازه ---------- */
let db = new DatabaseSync(NEW);
db.exec('PRAGMA foreign_keys = OFF');
db.exec('PRAGMA journal_mode = WAL');
db.exec('BEGIN');
let done = 0;
try {
  for (const s of use) { db.exec(s); done++; }
  db.exec('COMMIT');
} catch (e) {
  try { db.exec('ROLLBACK'); } catch {}
  try { db.close(); } catch {}
  dropNew();
  console.error(`\n✗ دستورِ شمارهٔ ${done + 1} خطا داد. چیزی عوض نشد؛ دیتابیسِ فعلی سرِ جایش است.`);
  console.error((use[done] || '').slice(0, 300));
  console.error(e.message);
  process.exit(1);
}

/* ---------- شمارش، پیش از جابه‌جایی ---------- */
const tables = db.prepare(
  "SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%' ORDER BY name").all();
console.log(`\n✓ ${done} دستور اجرا شد. ${tables.length} جدول.\n`);
let total = 0;
const counts = [];
for (const t of tables) {
  const c = db.prepare(`SELECT COUNT(*) c FROM "${t.name}"`).get().c;
  total += c;
  if (c) counts.push([c, t.name]);
}
for (const [c, n] of counts) console.log(`  ${String(c).padStart(7)}  ${n}`);
console.log(`\nمجموعِ ردیف‌ها: ${total}`);

/* دیتابیسِ خالی نشانهٔ خرابیِ خروجی است، نه یک واردکردنِ موفق. */
if (!tables.length || !total) {
  db.close(); dropNew();
  console.error('\n✗ چیزی وارد نشد. دیتابیسِ فعلی دست نخورد.');
  process.exit(1);
}

/* WAL را داخلِ خودِ فایل می‌نشاند تا جابه‌جایی یک فایلِ کامل باشد. */
db.exec('PRAGMA wal_checkpoint(TRUNCATE)');
db.exec('PRAGMA journal_mode = DELETE');
db.close();

/* ---------- جابه‌جایی ---------- */
if (existsSync(DB_FILE)) {
  const bak = `${DB_FILE}.${new Date().toISOString().replace(/[:.]/g, '-')}.bak`;
  renameSync(DB_FILE, bak);
  for (const ext of ['-wal', '-shm'])
    if (existsSync(DB_FILE + ext)) renameSync(DB_FILE + ext, bak + ext);
  console.log(`\nدیتابیسِ قبلی کنار گذاشته شد: ${bak}`);
}
renameSync(NEW, DB_FILE);
drop(NEW + '-wal'); drop(NEW + '-shm');
console.log(`دیتابیسِ تازه: ${DB_FILE}`);
console.log('\nحالا: chown sltech:sltech ' + DB_FILE + ' && systemctl start sltech');
```


<a id="servermigratejs"></a>
## `server/migrate.js`

```js
/* ==================== ساخت و به‌روزرسانی دیتابیس ====================
   روی کلادفلر این کار با wrangler d1 execute انجام می‌شد. این‌جا
   همان دو فایلِ SQL روی دیتابیسِ SQLite اجرا می‌شوند.

     node server/migrate.js            فقط migrations.sql (امن، تکرارپذیر)
     node server/migrate.js --fresh    اول schema.sql، بعد migrations.sql

   --fresh جدول‌ها را می‌اندازد و از نو می‌سازد؛ فقط برای دیتابیسِ خالی. */

import { DatabaseSync } from 'node:sqlite';
import { readFileSync, mkdirSync, existsSync } from 'node:fs';
import { dirname, join, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

const HERE = dirname(fileURLToPath(import.meta.url));
const ROOT = resolve(HERE, '..');

const envFile = process.env.SLTECH_ENV || '/etc/sltech/env';
let DB_FILE = process.env.DB_FILE;
if (!DB_FILE && existsSync(envFile)) {
  const m = readFileSync(envFile, 'utf8').match(/^\s*DB_FILE\s*=\s*(.+)$/m);
  if (m) DB_FILE = m[1].trim().replace(/^["']|["']$/g, '');
}
DB_FILE = DB_FILE || '/var/lib/sltech/sltech.db';

mkdirSync(dirname(DB_FILE), { recursive: true });
const db = new DatabaseSync(DB_FILE);
db.exec('PRAGMA journal_mode = WAL');

const apply = name => {
  const file = join(ROOT, name);
  if (!existsSync(file)) { console.log(`- ${name}: نیست، رد شد`); return; }
  db.exec(readFileSync(file, 'utf8'));
  console.log(`✓ ${name}`);
};

if (process.argv.includes('--fresh')) {
  console.log('!! schema.sql جدول‌ها را از نو می‌سازد');
  apply('schema.sql');
}
apply('migrations.sql');

const n = db.prepare("SELECT COUNT(*) c FROM sqlite_master WHERE type='table'").get().c;
console.log(`دیتابیس: ${DB_FILE}`);
console.log(`تعداد جدول‌ها: ${n}`);
db.close();
```


<a id="serversethookjs"></a>
## `server/sethook.js`

```js
/* ==================== ثبتِ وب‌هوکِ ربات‌های فروشگاه ====================

   پنلِ اس‌ال‌تک دکمهٔ «وصل کردن ربات‌ها به سایت» را دارد، فروشگاه
   ندارد — وب‌هوکش یک بار روی کلادفلر ست شده بود و از آن به بعد کسی
   دستش نزده بود. تا وقتی دامنه عوض نمی‌شد اشکالی نداشت، ولی وقتی
   توکنِ تلگرام در BotFather ری‌ووک شود، تلگرام وب‌هوکِ آن توکن را هم
   پاک می‌کند و دیگر راهی برای برگرداندنش نبود.

     SLTECH_ENV=/etc/sensa/env node server/sethook.js            گزارش
     SLTECH_ENV=/etc/sensa/env node server/sethook.js --yes      ثبت

   آدرسِ هر سکّو از روی تنظیماتِ خودِ سرویس ساخته می‌شود، نه دستی:

   • تلگرام از رله می‌رود. api.telegram.org از ایران بسته است، پس
     خودِ تلگرام هم نمی‌تواند به آی‌پیِ ایران وصل شود — یعنی وب‌هوک
     باید روی میزبانِ رله بنشیند، نه روی sensacare.ir.

   • بله ایرانی است و مستقیم به خودِ سایت می‌آید.

   «رمزِ s» همان چیزی است که src/index.js موقعِ تحویل چک می‌کند
   (settings.botSecret یا BOT_SECRET). اگر جا بیفتد، هر کسی می‌تواند
   برای ربات پیامِ جعلی بفرستد؛ پس اگر نبود، کار متوقف می‌شود.       */

import { DatabaseSync } from 'node:sqlite';
import { readFileSync, existsSync } from 'node:fs';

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

const GO   = process.argv.includes('--yes');
const ENVF = process.env.SLTECH_ENV || '/etc/sltech/env';
const cfg  = { ...loadEnvFile(ENVF), ...process.env };
const DBF  = cfg.DB_FILE || '/var/lib/sltech/sltech.db';

const ok   = m => console.log('   ok   ' + m);
const bad  = m => console.log('   BAD  ' + m);
const note = m => console.log('        ' + m);
const die  = m => { console.error('\n' + m + '\n'); process.exit(1); };

let db;
try { db = new DatabaseSync(DBF, { readOnly: true }); }
catch (e) { die(`دیتابیس باز نشد: ${DBF} — ${e.message}`); }

const val = k => {
  try { const v = db.prepare('SELECT v FROM settings WHERE k = ?').get(k)?.v ?? '';
        try { const p = JSON.parse(v); return typeof p === 'string' ? p : v; } catch { return v; } }
  catch { return ''; }
};

console.log(`تنظیمات: ${ENVF}`);
console.log(`دیتابیس: ${DBF}`);

const secret = val('botSecret') || cfg.BOT_SECRET || '';
if (!secret)
  die('botSecret نیست. بی آن، وب‌هوک بی‌محافظ می‌شود و هر کسی می‌تواند\n' +
      'پیامِ جعلی به سایت بفرستد. اول آن را در تنظیمات بگذار.');
ok(`رمزِ وب‌هوک هست (${secret.length} نویسه)`);

/* میزبانِ رله، از روی TG_BASE. TG_BASE خودش مسیرِ مخفی هم دارد؛ فقط
   میزبانش را می‌خواهیم. */
let tgHost = '';
if (cfg.TG_BASE) { try { tgHost = new URL(cfg.TG_BASE).host; } catch (e) {} }

const shopHost = cfg.PUBLIC_HOST || cfg.SHOP_HOST || '';
if (!shopHost) die('نه PUBLIC_HOST و نه SHOP_HOST در تنظیمات نیست.');

const PLAN = [
  { pf: 'telegram', fa: 'تلگرام',
    token: cfg.TELEGRAM_BOT_TOKEN || val('tgToken'),
    api:   (cfg.TG_BASE || 'https://api.telegram.org').replace(/\/+$/, ''),
    host:  tgHost,
    why:   'از رله، چون تلگرام به آی‌پیِ ایران نمی‌رسد' },
  { pf: 'bale', fa: 'بله',
    token: cfg.BALE_BOT_TOKEN || val('baleToken'),
    api:   (cfg.BALE_BASE || 'https://tapi.bale.ai').replace(/\/+$/, ''),
    host:  shopHost,
    why:   'مستقیم، چون بله ایرانی است' },
];

let problems = 0;
const todo = [];

for (const b of PLAN) {
  console.log(`\n== ${b.fa}`);
  if (!b.token) { problems++; bad('توکن ندارد — اول در پنل ثبتش کن'); continue; }
  if (!b.host)  { problems++; bad(b.pf === 'telegram'
    ? 'TG_BASE تنظیم نشده، پس میزبانِ رله معلوم نیست'
    : 'میزبانِ سایت معلوم نیست'); continue; }

  const hook = `https://${b.host}/api/bot/${b.pf}?s=${encodeURIComponent(secret)}`;
  ok(`آدرس: https://${b.host}/api/bot/${b.pf}?s=…`);
  note(b.why);
  todo.push({ ...b, hook });
}

db.close();

if (!todo.length) die('کاری نمی‌شود کرد.');

if (!GO) {
  console.log('\nچیزی ثبت نشد. برای انجام دادن: --yes\n');
  process.exit(problems ? 1 : 0);
}

for (const b of todo) {
  console.log(`\n== ثبتِ ${b.fa}`);
  try {
    const r = await fetch(`${b.api}/bot${b.token}/setWebhook`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ url: b.hook }),
      signal: AbortSignal.timeout(20000),
    });
    const d = await r.json().catch(() => ({}));
    if (!d.ok) { problems++; bad('نپذیرفت: ' + (d.description || JSON.stringify(d).slice(0, 150))); continue; }
    ok('ثبت شد');
  } catch (e) { problems++; bad('نرسید: ' + e.message); continue; }

  /* و بلافاصله از خودش می‌پرسیم چه چیزی ثبت شده — «ok گرفتیم» کافی
     نیست، باید همان آدرسی باشد که خواستیم. */
  try {
    const r = await fetch(`${b.api}/bot${b.token}/getWebhookInfo`,
      { signal: AbortSignal.timeout(20000) });
    const d = await r.json().catch(() => ({}));
    const u = d?.result?.url || '';
    if (u === b.hook) ok('و خودش هم همین را می‌گوید');
    else { problems++; bad(`ولی وب‌هوکش این است: ${u || '—'}`); }
    if (d?.result?.last_error_message)
      note('آخرین خطا: ' + d.result.last_error_message);
  } catch (e) { problems++; bad('چک نشد: ' + e.message); }
}

console.log();
console.log(problems ? `${problems} ایراد ماند.` : 'هر دو وب‌هوک ثبت شد.');
process.exit(problems ? 1 : 0);
```


<a id="serversplit-dbjs"></a>
## `server/split-db.js`

```js
/* ==================== جدا کردنِ دادهٔ دو سایت ====================
   یک دیتابیس داشتیم که هر دو سایت در آن بودند. حالا هر سایت سرویسِ
   خودش را دارد و باید دیتابیسِ خودش را هم داشته باشد — وگرنه فروشگاه
   جدول‌های کارتابل را با خود می‌برد و برعکس، و هر کدام نسخه‌ای از
   دادهٔ آن یکی را نگه می‌دارد که دیگر به‌روز نمی‌شود. چنین نسخه‌ای از
   نبودنش بدتر است: یک روز کسی بازش می‌کند و باورش می‌شود.

     node server/split-db.js <فایل> shop        گزارش می‌دهد
     node server/split-db.js <فایل> shop --yes  انجام می‌دهد

   «shop» یعنی این دیتابیس مالِ sensacare.ir است، پس جدول‌های کارتابل
   خالی می‌شوند. «panel» برعکس.

   سه قاعده که عمدی‌اند:

   • روی کپی کار می‌کند. فایلِ اصلی تا لحظهٔ آخر دست‌نخورده می‌ماند و
     بعد هم با نامِ .bak کنار گذاشته می‌شود، نه پاک.

   • جدولی که در فهرستِ زیر نیست دست نمی‌خورد و در گزارش می‌آید. اگر
     فردا جدولی اضافه شود و کسی یادش برود این‌جا بنویسدش، بدترین
     اتفاق این است که در هر دو بماند — نه اینکه از هر دو برود.

   • بی «--yes» چیزی نمی‌نویسد. */

import { DatabaseSync } from 'node:sqlite';
import { copyFileSync, renameSync, existsSync, statSync, unlinkSync } from 'node:fs';

/* ---------- کدام جدول مالِ کدام سایت ---------- */

const SHOP = [
  'products', 'product_images', 'categories', 'menu', 'pages',
  'articles', 'article_products', 'reviews', 'review_done', 'questions',
  'orders', 'order_items', 'order_extras', 'order_discounts', 'order_source',
  'carts', 'coupons', 'credit_use', 'users', 'otps', 'counters',
  'referrals', 'referral_uses', 'referral_credit',
  'restock_watch', 'reorder_sent', 'pay_nudged', 'feedback', 'visits',
];

const PANEL = [
  'kartabl', 'kartabl_hist', 'planners',
  'shared_boxes', 'shared_rows',
  'orgs', 'org_members', 'org_mgrs',
  'sl_orders', 'sl_coupons',
];

/* این جدول‌ها هر دوی سایت‌ها را با هم دارند، پس خالی کردنشان غلط
   است — ولی دست‌نزده رها کردنشان هم غلط بود. */
const BOTH = [
  'settings', 'admin_log', 'job_runs', 'rate_limits',
  'bot_chats', 'bot_logins', 'support_msgs', 'support_relay',
];

/* ---------- ردیف‌های سایتِ دیگر، داخلِ جدول‌های مشترک ----------

   این‌جا اول نوشته بودم «تقسیمشان لازم نیست، هر سایت فقط پیشوندِ
   خودش را می‌خواند». آن حرف دربارهٔ خواندن درست بود و دربارهٔ چیزی
   که مهم است غلط: مسئله این نیست که هر سرویس چه می‌خواند، این است
   که هر دیتابیس چه دارد. و داشت:

     • توکنِ زندهٔ ربات‌های اس‌ال‌تک، داخلِ دیتابیسِ فروشگاه
       (کلیدِ sltechSite). یعنی سرویسِ فروشگاه می‌توانست جای رباتِ
       آن یکی سایت حرف بزند.
     • شمارهٔ تلفن و شناسهٔ گفتگوی مشتری‌های هر سایت، داخلِ دیتابیسِ
       آن یکی.

   همان وصل بودنی که قرار بود قطع شود.

   چهار جدولِ ربات ستونِ platform دارند و مقدارهایش قطعی است، نه
   حدسی: «sltg/slbale/slweb» مالِ اس‌ال‌تک و «telegram/bale» مالِ
   فروشگاه. فقط ردیفی پاک می‌شود که مقدارش در فهرستِ سایتِ دیگر
   باشد؛ مقدارِ ناشناس دست نمی‌خورد — همان قاعدهٔ جدولِ ناشناس. */
const PF_TABLES = ['bot_chats', 'bot_logins', 'support_msgs', 'support_relay'];
const PF = {
  panel: ['sltg', 'slbale', 'slweb'],
  shop:  ['telegram', 'bale'],
};

/* ---------- کلیدهای settings ----------

   این یکی حدس نیست، چون از روی نامِ کلید قضاوت نشده بلکه از روی
   اینکه کدام فایل می‌نویسدش: PassHash و PassGen و LastBackup فقط در
   admin-planer.js و kartabl.js نوشته می‌شوند، و escrow: و sid: و
   vaultEscrow و adminPlaner و sltechSite هم همین‌طور. هیچ‌کدام در
   کدِ فروشگاه نیستند.

   یک دام سرِ راه بود: «login:» در index.js هم هست، ولی آن‌جا کلیدِ
   rate_limits است نه settings. این‌جا فقط settings غربال می‌شود.

   kartablAiKey عمداً می‌ماند: فروشگاه وقتی shopAiKey نداشته باشد از
   همان می‌خواند، و پاک کردنش دستیارِ فروشگاه را بی‌صدا خاموش می‌کرد.

   کلیدی که به هیچ قاعده‌ای نخورد دست نمی‌خورد. */
const PANEL_KEY = k =>
  k !== 'kartablAiKey' && (
    k === 'sltechSite' ||
    /^vaultEscrow/.test(k) ||
    /^(escrow|sid|login):/.test(k) ||
    /^adminPlaner/.test(k) ||
    /^kartabl/.test(k) ||
    /(PassHash|PassGen|LastBackup)$/.test(k));

const SHOP_KEY = k => new Set([
  'shopName', 'shipZones', 'shipExpress', 'freeOver', 'freeOverSet',
  'refOn', 'refFriend', 'refReward', 'shopAiKey',
  'tgToken', 'baleToken', 'tgChat', 'baleChat',
]).has(k);

const fa = n => String(n).replace(/[0-9]/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);

function die(msg) { console.error('\n' + msg + '\n'); process.exit(1); }

/* ---------- ورودی ---------- */
const file = process.argv[2];
const side = process.argv[3];
const go   = process.argv.includes('--yes');

if (!file || !['shop', 'panel'].includes(side))
  die('node server/split-db.js <فایل> shop|panel [--yes]');
if (!existsSync(file)) die('این فایل نیست: ' + file);

const drop = side === 'shop' ? PANEL : SHOP;
const keep = side === 'shop' ? SHOP : PANEL;
const other = side === 'shop' ? 'کارتابل' : 'فروشگاه';

console.log(`دیتابیس : ${file}  (${fa(Math.round(statSync(file).size / 1024))} کیلوبایت)`);
console.log(`مالِ     : ${side === 'shop' ? 'فروشگاه — sensacare.ir' : 'کارتابل — sltech.ir'}`);
console.log(`خالی شود: جدول‌های ${other}\n`);

/* ---------- نگاه، پیش از هر نوشتنی ---------- */
const look = new DatabaseSync(file, { readOnly: true });
const have = new Set(look.prepare(
  "SELECT name FROM sqlite_master WHERE type='table'").all().map(r => r.name));
const count = t => {
  try { return look.prepare(`SELECT COUNT(*) AS n FROM "${t}"`).get().n; }
  catch (e) { return null; }
};

let willGo = 0, willStay = 0;
const lines = [];
for (const t of drop) {
  if (!have.has(t)) { lines.push(['—', t, 'نیست']); continue; }
  const n = count(t);
  willGo += n || 0;
  lines.push([n ? 'پاک' : '·', t, fa(n) + ' سطر']);
}
for (const t of keep) if (have.has(t)) willStay += count(t) || 0;

const known = new Set([...SHOP, ...PANEL, ...BOTH]);
const unknown = [...have].filter(t =>
  !known.has(t) && !t.startsWith('_cf_') && !t.startsWith('sqlite_'));

console.log(`جدول‌هایی که خالی می‌شوند (${fa(drop.length)}):`);
for (const [mark, t, n] of lines) console.log(`   ${mark.padEnd(4)} ${t.padEnd(18)} ${n}`);
console.log(`\n   ${fa(willGo)} سطر می‌رود، ${fa(willStay)} سطرِ خودِ این سایت می‌ماند.`);

/* ---------- و داخلِ جدول‌های مشترک ---------- */
const dropPf = PF[side === 'shop' ? 'panel' : 'shop'];
const marks = dropPf.map(() => '?').join(',');
const pfRows = [];
for (const t of PF_TABLES) {
  if (!have.has(t)) continue;
  let n = 0;
  try { n = look.prepare(
    `SELECT COUNT(*) AS n FROM "${t}" WHERE platform IN (${marks})`).get(...dropPf).n; }
  catch (e) { continue; }
  if (n) pfRows.push([t, n]);
}

/* کلیدهای سایتِ دیگر */
const isOther = side === 'shop' ? PANEL_KEY : SHOP_KEY;
let keys = [];
try { keys = look.prepare('SELECT k FROM settings').all().map(r => r.k).filter(isOther); }
catch (e) {}

const inside = pfRows.reduce((a, [, n]) => a + n, 0) + keys.length;
if (inside) {
  console.log(`\nو داخلِ جدول‌های مشترک، ردِ ${other}:`);
  for (const [t, n] of pfRows)
    console.log(`   پاک  ${t.padEnd(18)} ${fa(n)} سطر  (platform: ${dropPf.join('، ')})`);
  if (keys.length) {
    console.log(`   پاک  ${'settings'.padEnd(18)} ${fa(keys.length)} کلید:`);
    for (let i = 0; i < keys.length; i += 3)
      console.log('        ' + keys.slice(i, i + 3).map(k => k.padEnd(24)).join(''));
  }
} else {
  console.log('\nدر جدول‌های مشترک، ردی از آن یکی سایت نماند.');
}
console.log(`\n   بقیهٔ جدول‌های مشترک (admin_log، job_runs، rate_limits) دست نمی‌خورند.`);
if (unknown.length) {
  console.log(`\n   جدول‌هایی که نمی‌شناسم و دست نمی‌زنم: ${unknown.join('، ')}`);
  console.log('   (اگر مالِ یکی از دو سایت‌اند، در split-db.js فهرستشان کن)');
}
look.close();

if (!go) {
  console.log('\nچیزی نوشته نشد. برای انجام دادن: --yes\n');
  process.exit(0);
}

/* ---------- انجام، روی کپی ---------- */
const tmp = file + '.new';
const bak = file + '.' + new Date().toISOString().replace(/[:.]/g, '-') + '.bak';
for (const f of [tmp, tmp + '-wal', tmp + '-shm']) { try { unlinkSync(f); } catch (e) {} }

console.log('\nکپی گرفته می‌شود…');
copyFileSync(file, tmp);

const db = new DatabaseSync(tmp);
db.exec('PRAGMA journal_mode = DELETE');   /* تا فایل یک‌تکه بماند */
let gone = 0;
db.exec('BEGIN');
try {
  for (const t of drop) {
    if (!have.has(t)) continue;
    db.exec(`DELETE FROM "${t}"`);
    gone++;
  }
  for (const [t] of pfRows)
    db.prepare(`DELETE FROM "${t}" WHERE platform IN (${marks})`).run(...dropPf);
  for (const k of keys)
    db.prepare('DELETE FROM settings WHERE k = ?').run(k);
  db.exec('COMMIT');
} catch (e) {
  try { db.exec('ROLLBACK'); } catch (e2) {}
  db.close();
  try { unlinkSync(tmp); } catch (e3) {}
  die('وسطِ کار خطا داد و چیزی عوض نشد: ' + e.message);
}

/* جدول‌های خودمان باید دست‌نخورده باشند — وگرنه نسخهٔ تازه را
   نمی‌گذاریم جای قدیمی. */
let bad = null;
for (const t of keep) {
  if (!have.has(t)) continue;
  const n = db.prepare(`SELECT COUNT(*) AS n FROM "${t}"`).get().n;
  const was = (() => { const l = new DatabaseSync(file, { readOnly: true });
                       const v = l.prepare(`SELECT COUNT(*) AS n FROM "${t}"`).get().n;
                       l.close(); return v; })();
  if (n !== was) { bad = `${t}: ${was} -> ${n}`; break; }
}
if (bad) { db.close(); try { unlinkSync(tmp); } catch (e) {} die('دادهٔ خودِ این سایت عوض شد! ' + bad); }

const chk = db.prepare('PRAGMA integrity_check').get();
if (!chk || String(Object.values(chk)[0]) !== 'ok') {
  db.close(); try { unlinkSync(tmp); } catch (e) {}
  die('نسخهٔ تازه سالم نیست، دور ریخته شد.');
}
db.exec('VACUUM');
db.close();

renameSync(file, bak);
renameSync(tmp, file);
for (const s of ['-wal', '-shm']) { try { unlinkSync(file + s); } catch (e) {} }

console.log(`\n✓ ${fa(gone)} جدول خالی شد.`);
if (inside)
  console.log(`  و ${fa(pfRows.reduce((a, [, n]) => a + n, 0))} سطر و ${fa(keys.length)} کلیدِ ${other} از جدول‌های مشترک رفت.`);
console.log(`  قدیمی کنار گذاشته شد: ${bak}`);
console.log(`  تازه: ${file}  (${fa(Math.round(statSync(file).size / 1024))} کیلوبایت)\n`);
```


<a id="servertplhookjs"></a>
## `server/tplhook.js`

```js
/* ==================== خواندنِ .tpl در نودِ معمولی ====================
   روی کلادفلر، باندلر فایل‌های .tpl را به‌صورتِ متن داخلِ کد می‌نشاند
   (قانونِ Text در wrangler.toml). نودِ خالی چنین چیزی ندارد و سرِ
   اولین import از .tpl با ERR_UNKNOWN_FILE_EXTENSION می‌ایستد.

   این قلاب همان کار را در زمانِ اجرا می‌کند: هر .tpl را می‌خواند و
   به‌جایش یک ماژولِ کوچک می‌سازد که متنِ فایل را default صادر می‌کند.
   نتیجه: کدِ داخلِ src/ دست‌نخورده می‌ماند و همان فایل‌ها هم روی
   کلادفلر و هم روی این سرور کار می‌کنند. */

import { registerHooks } from 'node:module';
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';

registerHooks({
  load(url, context, nextLoad) {
    if (url.endsWith('.tpl')) {
      const text = readFileSync(fileURLToPath(url), 'utf8');
      return { format: 'module', shortCircuit: true,
               source: 'export default ' + JSON.stringify(text) + ';' };
    }
    return nextLoad(url, context);
  }
});
```


<a id="relaysrcindexjs"></a>
## `relay/src/index.js`

```js
/* ==================== رلهٔ تلگرام ====================
   سرورِ ایرانی به api.telegram.org راه ندارد (سنجیده شد: صفر). این
   ورکرِ کوچک روی کلادفلر می‌ماند و فقط همین یک کار را می‌کند: پیام‌ها
   را رد می‌کند. نه دیتابیسی دارد، نه چیزی نگه می‌دارد.

   دو جهت دارد، چون ارتباطِ ربات دوطرفه است:

   ۱) از سایت به تلگرام — «پشتیبان را بفرست»، «به این کاربر جواب بده»
      سایت:   TG_BASE/bot<توکن>/<متد>
      رله:    api.telegram.org/bot<توکن>/<متد>
      مسیرِ /tg/<رمز> جلویش می‌آید تا این ورکر پروکسیِ باز نشود.

   ۲) از تلگرام به سایت — کسی به ربات پیام می‌دهد
      تلگرام: <آدرسِ رله>/api/sl/bot/telegram?s=…
      رله:    <آدرسِ سایت>/api/sl/bot/telegram?s=…
      این جهت رمزِ جداگانه نمی‌خواهد: فقط همان یک مسیر را رد می‌کند و
      خودِ سایت درستیِ ?s= را می‌سنجد؛ یعنی چیزی که این‌جا رد شود، آن‌جا
      دوباره بررسی می‌شود.

   اگر تلگرام مستقیم به سرورِ ایران برسد، جهتِ دوم لازم نیست و وب‌هوک
   را می‌شود مستقیم روی خودِ سایت گذاشت. این‌جا هست تا اگر نرسید،
   راهِ دیگری لازم نشود. */

/* مقایسهٔ رمز بدونِ نشت دادنِ طولِ تطابق. */
function sameSecret(a, b) {
  if (typeof a !== 'string' || typeof b !== 'string') return false;
  if (a.length !== b.length || !a.length) return false;
  let d = 0;
  for (let i = 0; i < a.length; i++) d |= a.charCodeAt(i) ^ b.charCodeAt(i);
  return d === 0;
}

/* هدرهایی که نباید رد شوند: یا مالِ اتصالِ قبلی‌اند یا مالِ کلادفلر. */
const DROP = /^(host|connection|keep-alive|transfer-encoding|upgrade|expect|cf-|x-forwarded-|x-real-ip)/i;

function fwdHeaders(h) {
  const out = new Headers();
  for (const [k, v] of h) if (!DROP.test(k)) out.set(k, v);
  return out;
}

function pass(req, target) {
  const bodyless = req.method === 'GET' || req.method === 'HEAD';
  return fetch(target, {
    method: req.method,
    headers: fwdHeaders(req.headers),
    body: bodyless ? undefined : req.body,
  });
}

const no = (msg, code = 404) =>
  new Response(msg, { status: code, headers: { 'Content-Type': 'text/plain; charset=utf-8' } });

export default {
  async fetch(req, env) {
    const url = new URL(req.url);
    const p = url.pathname;

    /* ---------- زنده‌ای؟ ---------- */
    if (p === '/' || p === '/health')
      return new Response('relay ok', { headers: { 'Content-Type': 'text/plain; charset=utf-8' } });

    /* ---------- ۱) سایت → تلگرام ---------- */
    const out = p.match(/^\/tg\/([^/]+)\/(bot.+)$/);
    if (out) {
      if (!sameSecret(decodeURIComponent(out[1]), env.RELAY_SECRET || ''))
        return no('forbidden', 403);
      return pass(req, 'https://api.telegram.org/' + out[2] + url.search);
    }

    /* ---------- ۲) تلگرام → سایت ----------
       دو سایت پشتِ این رله‌اند و هر کدام مسیرِ وب‌هوکِ خودش را دارد:
       «/api/sl/bot/…» مالِ sltech.ir است و «/api/bot/…» مالِ
       sensacare.ir. ترتیبِ این دو شرط مهم است — «/api/bot/» پیشوندِ
       آن یکی نیست، ولی اگر روزی کسی جایشان را عوض کند، مسیرِ
       اس‌ال‌تک هم به فروشگاه می‌رفت. پس دقیق‌ترش اول.

       SHOP_ORIGIN اگر تنظیم نشده باشد به ORIGIN برمی‌گردد: تا وقتی
       فروشگاه هنوز روی کلادفلر است، این مسیر اصلاً صدا زده نمی‌شود. */
    const to = p.startsWith('/api/sl/bot/') ? env.ORIGIN
             : p.startsWith('/api/bot/')    ? (env.SHOP_ORIGIN || env.ORIGIN)
             : null;
    if (to !== null) {
      if (!to) return no('origin not set', 503);
      return pass(req, to.replace(/\/+$/, '') + p + url.search);
    }

    return no('not found');
  },
};
```


<a id="androidbuildsh"></a>
## `android/build.sh`

```bash
#!/usr/bin/env bash
# ==================== ساختنِ APK، مرحله‌به‌مرحله ====================
# دو بار این کار نیمه‌کاره ماند و هر دو بار به یک دلیل: دانلود وسطِ
# راه قطع شد و ابزارِ bubblewrap دانلودش را از سر نمی‌گیرد — از صفر
# شروع می‌کند. روی این شبکه یعنی هیچ‌وقت تمام نمی‌شود.
#
# پس این‌جا هر چیزِ سنگین با «curl -C -» می‌آید (یعنی از همان بایتی که
# قطع شده ادامه می‌دهد) و هر مرحله نشانِ «انجام شد» می‌گذارد. اگر وسطِ
# کار هرچه پیش آمد، همین اسکریپت را دوباره بزنید: مرحله‌های تمام‌شده
# رد می‌شوند و از همان‌جا ادامه می‌دهد.
#
#   bash android/build.sh --check    کجای کاریم؟
#   bash android/build.sh            ادامه بده
#
# رمزِ کلید را این اسکریپت نه می‌پرسد نه نگه می‌دارد؛ فقط خودِ
# bubblewrap سرِ امضا می‌پرسدش. پس داخلِ tmux اجرا کنید:
#
#   tmux new -s apk    (و اگر ارتباط قطع شد: tmux attach -t apk)

set -u
APP="${APP:-/opt/sltech/app}"
AND="$APP/android"
SDK="${ANDROID_HOME:-/opt/android-sdk}"
# bubblewrap با جاوا ۱۷ کار می‌کند و با نسخه‌های بالاتر نه. پس
# «JAVA_HOME»ِ سیستم کافی نیست — ممکن است ۲۱ باشد و همه‌چیز سرِ
# gradle بشکند، آن هم بعد از نیم ساعت دانلود. اول دنبالِ خودِ ۱۷
# می‌گردیم و اگر JAVA_HOME هم ۱۷ بود، همان.
pick_jdk(){
  local c
  for c in /usr/lib/jvm/java-17-openjdk-amd64 /usr/lib/jvm/java-17-openjdk \
           /usr/lib/jvm/temurin-17-jdk-amd64 "${JAVA_HOME:-}"; do
    [ -n "$c" ] && [ -x "$c/bin/java" ] || continue
    "$c/bin/java" -version 2>&1 | grep -m1 ' version ' | grep -q '"17\.' && { echo "$c"; return; }
  done
  echo ""
}
JDK="${JDK_PATH:-$(pick_jdk)}"
KEY="${KEYSTORE:-/root/android.keystore}"
ALIAS="${KEY_ALIAS:-sltech}"
STATE="$AND/.build-state"
# شمارهٔ ساختِ ابزارِ خط‌فرمان. اگر گوگل عوضش کرد، همین یک خط را
# عوض کنید؛ بقیهٔ اسکریپت دست نمی‌خورد.
CLT_VER="${CLT_VER:-11076708}"
CLT_URL="https://dl.google.com/android/repository/commandlinetools-linux-${CLT_VER}_latest.zip"
CLT_ZIP="/var/tmp/cmdline-tools-${CLT_VER}.zip"

mkdir -p "$STATE"
done_(){ [ -f "$STATE/$1" ]; }
mark(){ : > "$STATE/$1"; }
say(){ echo "$1"; }
die(){ echo "❌ $1" >&2; exit 1; }

# ---------- گزارشِ وضعیت ----------
status(){
  say "— کجای کاریم —"
  if [ -n "$JDK" ] && [ -x "$JDK/bin/java" ]; then
    say "  ✅ JDK 17: $JDK  ($("$JDK/bin/java" -version 2>&1 | grep -m1 ' version ' | tr -d '"'))"
  else
    local other=""
    [ -n "${JAVA_HOME:-}" ] && [ -x "$JAVA_HOME/bin/java" ] \
      && other=" — آنچه هست: $("$JAVA_HOME/bin/java" -version 2>&1 | grep -m1 ' version ' | tr -d '"')"
    say "  ❌ JDK 17 پیدا نشد$other"
  fi
  [ -f "$KEY" ] && say "  ✅ کلیدِ امضا: $KEY" || say "  ❌ کلیدِ امضا نیست: $KEY"
  if [ -f "$CLT_ZIP" ]; then
    say "  ◻ فایلِ ابزار: $(du -h "$CLT_ZIP" | cut -f1) دانلود شده$(done_ clt-ok && echo ' و سالم')"
  else
    say "  ❌ فایلِ ابزار هنوز دانلود نشده"
  fi
  [ -x "$SDK/cmdline-tools/latest/bin/sdkmanager" ] \
    && say "  ✅ ابزارِ خط‌فرمان نصب شده" || say "  ❌ ابزارِ خط‌فرمان نصب نشده"
  done_ sdk-pkgs && say "  ✅ بسته‌های SDK نصب شده‌اند" || say "  ❌ بسته‌های SDK نصب نشده‌اند"
  command -v bubblewrap >/dev/null && say "  ✅ bubblewrap: $(command -v bubblewrap)" \
    || say "  ❌ bubblewrap نصب نشده"
  [ -f "$AND/app-release-signed.apk" ] \
    && say "  ✅ APK ساخته شده: $(du -h "$AND/app-release-signed.apk" | cut -f1)" \
    || say "  ◻ APK هنوز ساخته نشده"
  local free
  free=$(df -P /var/tmp | awk 'NR==2{print int($4/1024)}')
  say "  جای خالیِ دیسک: ${free} مگابایت  (دستِ‌کم ۴۰۰۰ لازم است)"
}

[ "${1:-}" = "--check" ] && { status; exit 0; }

# ---------- پیش‌نیازها ----------
[ -n "$JDK" ] && [ -x "$JDK/bin/java" ] ||
  die "JDK 17 پیدا نشد. bubblewrap فقط با ۱۷ کار می‌کند:
     apt install -y openjdk-17-jdk-headless
   اگر جای دیگری نصب است:  JDK_PATH=/path/to/jdk17 bash android/build.sh"
[ -f "$KEY" ] || die "کلیدِ امضا در $KEY نیست."
[ -f "$AND/twa-manifest.json" ] || die "twa-manifest.json پیدا نشد."
free=$(df -P /var/tmp | awk 'NR==2{print int($4/1024)}')
[ "$free" -gt 4000 ] || die "جای دیسک کم است (${free} مگابایت). دستِ‌کم ۴ گیگابایت لازم است."

# ---------- نشانه‌ها روی سایتِ زنده هستند؟ ----------
# bubblewrap نشانهٔ برنامه را از همین نشانی‌ها برمی‌دارد، نه از روی
# دیسک. پس اگر سایت هنوز مستقر نشده باشد، APK با نشانهٔ قدیمی — یا
# اصلاً بی‌نشانه — ساخته می‌شود و این نیم ساعت بعد معلوم می‌شود.
# دو ثانیه این‌جا، به‌جای نیم ساعت آن‌جا.
for u in $(grep -oE 'https://[^"]+\.png' "$AND/twa-manifest.json"); do
  code=$(curl -s -o /dev/null --max-time 12 -w '%{http_code}' "$u" || echo 000)
  case "$code" in
    200) : ;;
    000) say "   ⚠️  به $u نرسیدم. اگر اینترنتِ سرور مشکل دارد ادامه بدهید؛"
         say "       وگرنه اول استقرار بدهید." ;;
    *)   die "نشانهٔ $u روی سایت نیست (کد $code).
   یعنی سایت هنوز مستقر نشده. اول این را بزنید و بعد برگردید:
     bash /opt/sltech/app/server/update.sh" ;;
  esac
done

# ---------- به گوگل می‌رسیم؟ ----------
# این سرور یک بار ۴۰۴ِ خودِ گوگل گرفت برای فایلی که از جای دیگر همان
# لحظه ۲۰۰ می‌داد — یعنی مسدودسازیِ جغرافیایی، نه نبودنِ فایل.
#
# و فقط آن زیپ نیست: gradle هم افزونهٔ اندروید را از maven2ِ همین
# دامنه می‌گیرد. اگر آن بسته باشد، رساندنِ زیپ به سرور هیچ چیزی را حل
# نمی‌کند و خرابی نیم ساعت بعد سرِ gradle پیدا می‌شود. پس هر دو را
# همین‌جا می‌سنجیم.
MAVEN_PROBE="https://dl.google.com/dl/android/maven2/com/android/tools/build/gradle/8.1.0/gradle-8.1.0.pom"
probe(){ curl -s -o /dev/null --max-time 20 -w '%{http_code}' "$1" 2>/dev/null || echo 000; }
if ! done_ clt-ok; then
  c1=$(probe "$CLT_URL"); c2=$(probe "$MAVEN_PROBE")
  say "— رسیدن به گوگل —"
  say "   ابزارِ خط‌فرمان: $c1        maven اندروید: $c2"
  if [ "$c1" != "200" ] && [ "$c2" != "200" ]; then
    die "هیچ‌کدام باز نیست. این سرور به dl.google.com دسترسی ندارد.
   رساندنِ دستیِ زیپ هم کافی نیست: gradle همان‌جا دوباره گیر می‌کند.
   یا باید مسیرِ شبکهٔ سرور عوض شود، یا APK جای دیگری ساخته شود."
  fi
  [ "$c2" = "200" ] || say "   ⚠️  maven باز نیست؛ اگر زیپ را دستی رساندید، gradle هم می‌افتد."
fi

# ---------- ۱) دانلودِ ابزارِ خط‌فرمان، با ازسرگیری ----------
# «-C -» یعنی از همان بایتی که قطع شده ادامه بده. همین یک پرچم، همان
# چیزی است که دو بارِ قبل نبود.
#
# ولی ازسرگیری یک تله دارد و یک بار توی آن افتادیم: اگر چیزی که روی
# دیسک مانده اصلاً دانلودِ ناقص نباشد — مثلاً صفحهٔ خطای یک فیلتر —
# curl از همان بایت ادامه می‌دهد، سرور چیزی اضافه نمی‌دهد، تستِ زیپ
# می‌افتد و حلقه ده بار همان را تکرار می‌کند. بی‌پایان و بی‌معنی.
#
# پس قبل از هر ازسرگیری، چهار بایتِ اولِ فایل سنجیده می‌شود. هر زیپی
# با «PK» شروع می‌شود؛ اگر نشد، آن فایل دانلودِ ناقص نیست و باید پاک
# شود، نه ادامه داده شود.
zip_head_ok(){ [ -s "$1" ] && [ "$(head -c2 "$1" 2>/dev/null)" = "PK" ]; }

if ! done_ clt-ok; then
  say "— ۱/۵ دانلودِ ابزارِ خط‌فرمانِ اندروید —"
  if [ -f "$CLT_ZIP" ] && ! zip_head_ok "$CLT_ZIP"; then
    say "   چیزی که از قبل مانده زیپ نیست ($(stat -c%s "$CLT_ZIP") بایت) — پاکش می‌کنم."
    say "   محتوایش:"
    head -c 300 "$CLT_ZIP" | tr -d '\000' | sed 's/^/     /'
    echo
    rm -f "$CLT_ZIP"
  fi
  for try in 1 2 3 4 5 6 7 8 9 10; do
    say "   تلاشِ $try …"
    if curl -L -C - --retry 5 --retry-delay 5 --retry-all-errors \
         --connect-timeout 20 --speed-time 60 --speed-limit 2048 \
         -o "$CLT_ZIP" "$CLT_URL"; then
      if unzip -tq "$CLT_ZIP" >/dev/null 2>&1; then
        mark clt-ok; say "   ✅ کامل و سالم"; break
      fi
      # زیپ نیست؟ پس ادامه دادنش بی‌فایده است.
      if ! zip_head_ok "$CLT_ZIP"; then
        say "   آن‌چه آمد زیپ نیست ($(stat -c%s "$CLT_ZIP") بایت):"
        head -c 300 "$CLT_ZIP" | tr -d '\000' | sed 's/^/     /'
        echo
        rm -f "$CLT_ZIP"
        die "نشانیِ $CLT_URL به‌جای فایل، یک صفحه برمی‌گرداند.
   یعنی این دانلود از این سرور رد نمی‌شود — تکرارش فایده ندارد.

   اگر آن صفحه «Error 404» گوگل است، لزوماً یعنی فایل نیست نیست:
   همین نشانی از بیرونِ ایران ۲۰۰ و ۱۴۶ مگابایت می‌دهد. گوگل
   دانلودهای Android SDK را از بعضی نشانی‌ها همین‌طور رد می‌کند.

   راهِ دررو: فایل را از هر جای دیگری که در دسترس است بگیرید و
   دقیقاً همین‌جا بگذارید، بعد همین اسکریپت را دوباره بزنید:
     $CLT_ZIP
   اسکریپت اگر فایلِ سالم ببیند، از مرحلهٔ ۲ ادامه می‌دهد."
      fi
      say "   فایل ناقص است؛ ادامه می‌دهم."
    fi
    sleep 5
  done
  done_ clt-ok || die "دانلود تمام نشد. همین دستور را دوباره بزنید؛ از همان‌جا ادامه می‌دهد."
fi

# ---------- ۲) باز کردنش ----------
if [ ! -x "$SDK/cmdline-tools/latest/bin/sdkmanager" ]; then
  say "— ۲/۵ نصبِ ابزارِ خط‌فرمان —"
  rm -rf "$SDK/cmdline-tools/latest.tmp"
  mkdir -p "$SDK/cmdline-tools/latest.tmp"
  unzip -q "$CLT_ZIP" -d "$SDK/cmdline-tools/latest.tmp" || die "باز کردنِ فایل نشد."
  rm -rf "$SDK/cmdline-tools/latest"
  mv "$SDK/cmdline-tools/latest.tmp/cmdline-tools" "$SDK/cmdline-tools/latest"
  rmdir "$SDK/cmdline-tools/latest.tmp" 2>/dev/null || true
  say "   ✅ نصب شد"
fi

export ANDROID_HOME="$SDK" ANDROID_SDK_ROOT="$SDK" JAVA_HOME="$JDK"
export PATH="$SDK/cmdline-tools/latest/bin:$SDK/platform-tools:$JDK/bin:$PATH"

# ---------- ۳) بسته‌های SDK ----------
if ! done_ sdk-pkgs; then
  say "— ۳/۵ بسته‌های SDK —"
  yes | sdkmanager --licenses >/dev/null 2>&1 || true
  for try in 1 2 3 4 5; do
    if sdkmanager --install "platform-tools" "build-tools;34.0.0" "platforms;android-34"; then
      mark sdk-pkgs; say "   ✅ نصب شدند"; break
    fi
    say "   تلاشِ $try نشد؛ دوباره…"; sleep 8
  done
  done_ sdk-pkgs || die "نصبِ بسته‌ها تمام نشد. دوباره بزنید."
fi

# ---------- ۴) bubblewrap ----------
if ! command -v bubblewrap >/dev/null; then
  say "— ۴/۵ نصبِ bubblewrap —"
  npm i -g @bubblewrap/cli --no-audit --no-fund || die "نصبِ bubblewrap نشد. دوباره بزنید."
fi
# پیکربندی را خودمان می‌نویسیم تا bubblewrap نه بپرسد و نه چیزی دانلود کند
mkdir -p "$HOME/.bubblewrap"
printf '{\n  "jdkPath": "%s",\n  "androidSdkPath": "%s"\n}\n' "$JDK" "$SDK" \
  > "$HOME/.bubblewrap/config.json"

# ---------- ۵) ساخت ----------
say "— ۵/۵ ساختِ APK —"
cd "$AND"
[ -f ./android.keystore ] || cp "$KEY" ./android.keystore
chmod 600 ./android.keystore
# حافظهٔ این سرور ۱٫۹ گیگابایت است؛ بی این سقف، gradle خودش را می‌کشد.
export GRADLE_OPTS="-Dorg.gradle.jvmargs=-Xmx900m -Dorg.gradle.daemon=false"
# «--skipVersionUpgrade» در همهٔ نسخه‌های bubblewrap نیست. اگر نبود،
# کلِ کار آخرِ راه می‌افتاد — بعد از نیم ساعت دانلود. پس اول با پرچم،
# و اگر نشناختش بی‌پرچم. شمارهٔ نسخه از قبل در twa-manifest.json
# درست است (۲)، پس هر دو راه یک نتیجه می‌دهند.
bubblewrap update --skipVersionUpgrade 2>/dev/null ||
  bubblewrap update ||
  die "update نشد."
say "   رمزِ کلید را bubblewrap خودش می‌پرسد — این اسکریپت نمی‌پرسد و نگهش نمی‌دارد."
bubblewrap build --skipPwaValidation || die "build نشد."

[ -f app-release-signed.apk ] || die "APK ساخته نشد."
cp app-release-signed.apk "$APP/public/sltech.apk"
say ""
say "✅ تمام. APK در $APP/public/sltech.apk"
say ""
# ---------- آخرین سنجه: اثرِ انگشت با assetlinks می‌خواند؟ ----------
# اگر نخواند، اندروید برنامه را «تأییدنشده» می‌بیند و نوارِ آدرس را
# بالای صفحه می‌گذارد — یعنی همهٔ این کار بی‌نتیجه. پس این‌جا فقط چاپ
# نمی‌کنیم، می‌سنجیم.
FP=$(keytool -list -v -keystore ./android.keystore -alias "$ALIAS" 2>/dev/null |
     grep -i 'SHA256:' | head -1 | sed 's/.*SHA256: *//' | tr -d ' \r' | tr 'a-f' 'A-F')
say "— اثرِ انگشتِ کلیدی که با آن امضا شد —"
say "   $FP"
if [ -z "$FP" ]; then
  say "   ⚠️ خوانده نشد (رمز؟). خودتان بسنجید."
elif grep -qi -- "$FP" "$APP/public/.well-known/assetlinks.json"; then
  say "   ✅ در assetlinks.json هست — بعد از استقرار، برنامه تأییدشده باز می‌شود."
else
  say "   ❌ در assetlinks.json نیست. تا اضافه نشود، اندروید نوارِ آدرس را"
  say "      بالای صفحه می‌گذارد. اضافه‌اش کنید — کنارِ قبلی‌ها، نه به‌جایشان:"
  say "      public/.well-known/assetlinks.json → sha256_cert_fingerprints"
fi
say ""
# ---------- نصب روی گوشی ----------
# این مهم‌ترین جمله‌ای است که آخرِ کار لازم می‌شود و تا امروز نوشته
# نشده بود: APKِ تازه با کلیدِ دیگری امضا شده، و اندروید اجازه نمی‌دهد
# برنامه‌ای با امضای متفاوت روی نسخهٔ نصب‌شده بنشیند — هرچه
# appVersionCode بالاتر باشد. پیامش «App not installed» است و آدم
# فکر می‌کند فایل خراب است.
say "— نصب روی گوشی —"
say "   ۱) برنامهٔ فعلیِ SLTech را از گوشی پاک کنید."
say "      کلیدِ امضا عوض شده و اندروید نصبِ روی نسخهٔ قبلی را رد می‌کند؛"
say "      پیامش «App not installed» است و ربطی به سالم بودنِ فایل ندارد."
say "   ۲) https://sltech.ir/sltech.apk را دانلود و نصب کنید."
say ""
say "   دادهٔ کارتابل با پاک کردنِ برنامه از بین نمی‌رود: برنامه فقط یک"
say "   پوسته است و همه‌چیز یا روی سرور است یا در حافظهٔ خودِ کروم برای"
say "   همین دامنه — که مالِ کروم است، نه این برنامه."
say ""
say "کلید را از این‌جا پاک کنید وقتی کارتان تمام شد:  rm -f $AND/android.keystore"
```


<a id="artmake-iconssh"></a>
## `art/make-icons.sh`

```bash
#!/usr/bin/env bash
# ساختِ همهٔ نشانه‌های برنامه از یک منبع: art/sl-glyph.png
#
# چرا اسکریپت و نه فایل‌های دستی: نشانه‌ها پنج‌تا هستند و هر کدام
# اندازه و حاشیهٔ خودش را دارد. یک بار که دستی ساخته شوند، دفعهٔ بعد
# هیچ‌کس یادش نیست کدام چند درصد بود. این‌جا نوشته است.
#
# اجرا:  bash art/make-icons.sh
set -euo pipefail
cd "$(dirname "$0")/.."

G=art/sl-glyph.png
OUT=public
M=1024                       # بوم مادر؛ همه‌چیز از این کوچک می‌شود

CENTER='#3A4A6A'             # مرکزِ پس‌زمینه
EDGE='#131B2B'               # لبهٔ پس‌زمینه

[ -f "$G" ] || { echo "منبع نیست: $G"; exit 1; }

# نسبتِ عرضِ لوگو به عرضِ بوم.
#
# «۵۰٪» برای maskable عددِ دلبخواه نیست. اندروید از یک نشانهٔ تطبیقی
# فقط مرکزِ ۷۲ از ۱۰۸ را نشان می‌دهد و منطقه‌ای که تضمین می‌کند هیچ
# ماسکی نمی‌بُرَدش دایرهٔ ۶۶ از ۱۰۸ است — یعنی ۶۱٪ بوم. قطرِ این لوگو
# ۱.۲۱ برابرِ عرضش است، پس عرضِ امنش ۶۱٪ ÷ ۱.۲۱ ≈ ۵۰٪.
#
# نشانهٔ قبلی ۶۵٪ بود و درست همین‌جا می‌شکست: روی گوشی دو سرِ لوگو
# بریده می‌شد. این‌که فایل ۵۱۲ در ۵۱۲ سالم است هیچ ربطی ندارد؛ آن‌چه
# دیده می‌شود مرکزش است.
#
# نشانهٔ گردِ معمولی ماسک نمی‌خورد، پس آن‌جا ۷۲٪ جا دارد — و در
# ۶۴ پیکسلِ favicon که ریزه‌کاری دیده نمی‌شود، ۷۴٪.

# نشانهٔ تک‌رنگ (purpose: monochrome) عمداً ساخته نمی‌شود. اندروید آن
# را تخت و یک‌رنگ می‌کند و از این لوگو یک لکه درمی‌آید: حفرهٔ S با
# آبیِ خودِ لوگو پر است، پس قالبش دیگر «SL» خوانده نمی‌شود. امتحان شد.
# نشانهٔ تک‌رنگِ درست یعنی طراحیِ یک مارکِ ساده‌شده — کارِ این اسکریپت نیست.

grad () { # $1=out  — پس‌زمینهٔ شیب‌دار به اندازهٔ بوم
  convert -size ${M}x${M} radial-gradient:"$CENTER"-"$EDGE" "$1"
}

place () { # $1=bg  $2=frac  $3=out — لوگو را وسطِ پس‌زمینه می‌نشاند
  local gw=$(awk "BEGIN{printf \"%d\", $M*$2}")
  convert "$1" \
    \( "$G" -resize ${gw}x -alpha extract -blur 0x14 -level 0%,70% \
       -background '#9EC4FF' -alpha shape -channel A -evaluate multiply 0.38 +channel \) \
    -gravity center -composite \
    \( "$G" -resize ${gw}x \) -gravity center -composite "$3"
}

round () { # $1=in $2=out — بریدن به دایره + لبهٔ نازکِ روشن
  convert "$1" \
    \( -size ${M}x${M} xc:none -fill white -draw "circle $((M/2)),$((M/2)) $((M/2)),2" \) \
    -alpha set -compose DstIn -composite \
    -fill none -stroke 'rgba(255,255,255,0.13)' -strokewidth 5 \
    -draw "circle $((M/2)),$((M/2)) $((M/2)),5" "$2"
}

say () { printf '  %-26s %s\n' "$1" "$2"; }

tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT

grad "$tmp/bg.png"

# ۱) نشانهٔ گرد — داخلِ صفحه‌ها، مانیفست (any)، و نشانهٔ ۱۹۲
place "$tmp/bg.png" 0.72 "$tmp/sq.png"
round "$tmp/sq.png" "$tmp/round.png"
convert "$tmp/round.png" -resize 512x512 -strip PNG32:$OUT/icon-sl.4.png
convert "$tmp/round.png" -resize 192x192 -strip PNG32:$OUT/app-icon-192.2.png

# ۲) favicon — در ۶۴ پیکسل ریزه‌کاری دیده نمی‌شود، پس لوگو بزرگ‌تر
place "$tmp/bg.png" 0.74 "$tmp/sqf.png"
round "$tmp/sqf.png" "$tmp/roundf.png"
convert "$tmp/roundf.png" -resize 64x64 -unsharp 0x0.6+0.7+0.02 -strip PNG32:$OUT/favicon-sl.4.png

# ۳) maskable — مربعِ توپر تا هر ماسکی پُر دربیاید، لوگو در منطقهٔ امن
place "$tmp/bg.png" 0.50 "$tmp/mask.png"
# این یکی عمداً PNG24 می‌ماند و پالت نمی‌شود. تنها فایلی است که از
# دستِ bubblewrap و خودِ اندروید رد می‌شود، و سرویس‌ورکر هم دیگر
# پیش‌دریافتش نمی‌کند — پس پنجاه کیلوبایتی که با پالت صرفه‌جویی
# می‌شد، روی یک بار دانلود در تمامِ عمرِ نصب است. نمی‌ارزد.
convert "$tmp/mask.png" -alpha remove -alpha off -resize 512x512 \
  -strip PNG24:$OUT/app-icon-mask.2.png

# ۴) آیفون — iOS خودش گوشه را گرد می‌کند و شفافیت را سیاه می‌کند.
#    این یکی شفافیت ندارد، پس پالت‌کردنش بی‌خطر است و نصفِ حجم می‌شود.
#    نشانه‌های گرد را نمی‌شود: پالت، کانالِ شفافیت را به دو پله
#    می‌رساند و لبهٔ دایره دندانه‌دار می‌شود — امتحان شد و دیده می‌شود.
place "$tmp/bg.png" 0.66 "$tmp/ap.png"
convert "$tmp/ap.png" -alpha remove -alpha off -resize 180x180 \
  -dither FloydSteinberg -colors 255 -strip PNG8:$OUT/app-icon-apple.2.png

for f in icon-sl.4 app-icon-192.2 favicon-sl.4 app-icon-mask.2 app-icon-apple.2; do
  say "$f.png" "$(identify -format '%wx%h  %B بایت' $OUT/$f.png)"
done
```
