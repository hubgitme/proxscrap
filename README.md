# 📊 نتایج استخراج: (آخرین بروزرسانی: 17:59 11-10-1405)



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
| 1 | `orders.cedarbakes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orders.cedarbakes.com&port=8443&secret=ee043f83af69788e6f32fbfc6b678b86de6f616b2e74617276656e6c6f6769632e636f6d) |
| 2 | `tables.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tables.tamarwood.com&port=8443&secret=ee0c935561cabb6ca6e9199d01ee182938616c646572706174682e6272656e6b746563682e636f6d) |
| 3 | `85.133.200.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.218&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `suodbo.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=suodbo.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 5 | `95.217.193.214` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=95.217.193.214&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 6 | `gar01a632511kkkkk.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gar01a632511kkkkk.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `www.hamrahe-man.ir-gq.sts.com.azeqagk-mjfaa.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.hamrahe-man.ir-gq.sts.com.azeqagk-mjfaa.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e69626973636f7474692e79656b74616e65742e636f6d) |
| 8 | `85.133.199.87` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.87&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 9 | `85.133.219.129` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.129&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `one.horizon555.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=one.horizon555.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 11 | `91.98.101.142` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.98.101.142&port=8443&secret=104462821249bd7ac519130220c8dd09) |
| 12 | `120.181.254.132` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=120.181.254.132&port=8443&secret=ee7809adb838f02953d8f53df91d2e4b357362702e6e73706b2e7275) |
| 13 | `turbo-jet.balestic.ir.ghsisncbv.info` | `88` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=turbo-jet.balestic.ir.ghsisncbv.info&port=88&secret=ee0000f00f0f775555fffffff5006e2e69626973636f7474692e79656b74616e65742e636f6d) |
| 14 | `cafe.orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cafe.orchardloaf.com&port=8443&secret=eee50265db49f1e9cb5705fd2a81fc0af16d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 15 | `85.133.199.147` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.147&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 16 | `eyiran35.suser.ir` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=eyiran35.suser.ir&port=2020&secret=00000000000000000000000000000000) |
| 17 | `5.222.31.147` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.31.147&port=8443&secret=1603010200010001fc030386e24c3add) |
| 18 | `87.248.144.81` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.81&port=2083&secret=79e344818749bd7ac519130220c25d09) |
| 19 | `62.60.184.144` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.144&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 20 | `85.133.200.70` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.70&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
