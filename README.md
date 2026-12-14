# 📊 نتایج استخراج: (آخرین بروزرسانی: 09:01 23-09-1405)



این پروژه یک اسکریپت پایتون برای جمع‌آوری خودکار پروکسی‌های MTProto تلگرام از منابع متنی و کانال‌های تلگرام است. پروکسی‌ها در فایل `proxy.txt` ذخیره می‌شوند و هر 3 ساعت به‌صورت خودکار به‌روزرسانی می‌شوند.

## ✨ درباره پروژه

این اسکریپت با استفاده از `requests` برای منابع متنی و کانال‌های تلگرام، پروکسی‌های MTProto را جمع‌آوری می‌کند. پروکسی‌های تکراری حذف شده و نتایج در فایل `proxy.txt` ذخیره می‌شوند. این فرآیند به‌صورت خودکار با **GitHub Actions** هر 3 ساعت اجرا می‌شود.

## 🚀 ویژگی‌ها
- 🌐 جمع‌آوری پروکسی از منابع متنی و کانال‌های تلگرام
- 🔄 به‌روزرسانی خودکار هر 3 ساعت
- 🗑 حذف پروکسی‌های تکراری
- 🔑 بدون نیاز به API تلگرام
- 📱 مناسب برای کاربران در جستجوی پروکسی‌های فعال MTProto

## 📋 پیش‌نیازها
- 🐍 پایتون 3.11
- 📦 کتابخانه‌های مورد نیاز: `requests`, `beautifulsoup4`, `pytz`, `jdatetime`
- نصب وابستگی‌ها با: `pip install -r requirements.txt`

## 🛠 نحوه استفاده
1. فایل `proxy.txt` را از [اینجا](proxy.txt) دانلود کنید.
2. لینک‌های پروکسی (با فرمت `tg://proxy?...` یا `https://t.me/proxy?...`) را در کلاینت تلگرام وارد کنید.
3. در جدول زیر، روی لینک‌های ستون **لینک پروکسی** کلیک کنید تا به تلگرام هدایت شوید یا لینک را کپی کنید.
4. برای به‌روزرسانی دستی، به تب **Actions** در مخزن بروید و روی **Run workflow** کلیک کنید.

## 🌍 منابع پروکسی
- **منابع متنی**:
  - [MhdiTaheri/ProxyCollector](https://raw.githubusercontent.com/MhdiTaheri/ProxyCollector/main/proxy.txt)
  - [SoliSpirit/mtproto](https://raw.githubusercontent.com/SoliSpirit/mtproto/master/all_proxies.txt)
  - [itsyebekhe.github.io/MTProtoNexus/extracted_proxies.json](https://itsyebekhe.github.io/MTProtoNexus/extracted_proxies.json)
  - [darkvibez456/mtproto-proxy-auto](https://raw.githubusercontent.com/darkvibez456/mtproto-proxy-auto/refs/heads/main/proxies.txt)
- **کانال‌های تلگرام**:
  - webproxy, iporoto, HiProxy, iproxy, iRoProxy, proxyforopeta, IRN_Proxy, MProxy_ir, ProxyHagh, PyroProxy, ProxyMTProto, MTPro_XYZ, vpns, mtmvpn, asr_proxy, proxyskyy, MFDL000

## 📈 نمونه پروکسی‌ها
جدول زیر نمونه‌ای از 20 پروکسی فعال از فایل `proxy.txt` را نمایش می‌دهد. برای استفاده، روی لینک پروکسی کلیک کنید یا آن را کپی کنید:

| # | سرور (Server) | پورت (Port) | وضعیت | لینک پروکسی |
|---|---------------|-------------|-------|-------------|
| 1 | `pr.sincevidaokthen.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pr.sincevidaokthen.co.uk&port=443&secret=ede6397df0e9f9e084513bc792cc4250) |
| 2 | `fofo.rafkado-co.cyou` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=fofo.rafkado-co.cyou&port=443&secret=00000000000000000000000000000000) |
| 3 | `91.204.74.37` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.204.74.37&port=443&secret=eb4112b71cd360fb9c5c25e92595377a) |
| 4 | `85.133.219.34` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.34&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 5 | `85.133.219.20` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.20&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 6 | `petal.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=petal.heronglade.space&port=8443&secret=ee251f38427f89013b28f9114a754ee704786170692e6f7a6f6e2e7275) |
| 7 | `done.fastprx.co.uk` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=done.fastprx.co.uk&port=2083&secret=d823b87220ced5d8d18ac8cf16bc9610) |
| 8 | `diuresis.gents.undereducated.teleseryegroup.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=diuresis.gents.undereducated.teleseryegroup.com&port=443&secret=eebf59d99c1d5dae0a80d25eaa6f0af5c2647a656e2e7275) |
| 9 | `87.248.144.217` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.217&port=8880&secret=3RYDAQIAAQAB_AMDhuJMOt0) |
| 10 | `jaderain.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jaderain.kelpmoor.xyz&port=443&secret=ee4de8688eb87423566f7282cf0fa95452617669746f2e7275) |
| 11 | `ultraproxy.shop` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ultraproxy.shop&port=443&secret=eeec15a78c3842e866c302c8526175a68c7975672d6c696e6b2e7275) |
| 12 | `62.60.184.21` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.21&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 13 | `tg.danvork.su` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tg.danvork.su&port=443&secret=ee91c2a0aabb2de7154e28b743607b92b074672e64616e766f726b2e7375) |
| 14 | `67.159.52.118` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=67.159.52.118&port=443&secret=eea4fe5aa1555a2a037da9a96bb22f1e847777772e676f6f676c652e636f6d) |
| 15 | `azure.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=azure.ashwren.xyz&port=8443&secret=eee6d68a383edc6ed857763e33de47557562726f777365722e79616e6465782e7275) |
| 16 | `176.117.107.173` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.173&port=443&secret=ee069ee6b0062433878e00a9b356a549ed6769746875622e636f6d) |
| 17 | `5.35.32.37` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.35.32.37&port=443&secret=eec96a3effde6ac8166c99f2cbbfb59e5973747265616d352e626f7877617463682e7275) |
| 18 | `172.239.233.230` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.239.233.230&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `ccc.horizon555.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ccc.horizon555.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `145.225.88.43` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.88.43&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
