# 📊 نتایج استخراج: (آخرین بروزرسانی: 03:01 27-09-1405)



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
| 1 | `5.222.132.112` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.132.112&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `45.94.31.240` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.94.31.240&port=443&secret=104462821249bd7ac519130220c25d09) |
| 3 | `62.60.184.120` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.120&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 4 | `media.davay.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=media.davay.click&port=443&secret=ee06dfdbdf271bab18c6b606484c237384796b696d612e64617661792e636c69636b) |
| 5 | `85.133.196.50` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.50&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 6 | `s47n.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=s47n.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `crest.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=crest.ashwren.xyz&port=8443&secret=ee786a515d6869b7b08befd1e6e78fe60c786170692e6f7a6f6e2e7275) |
| 8 | `server2.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 9 | `proxy-daemi-s1.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=proxy-daemi-s1.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 10 | `dpi.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dpi.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 11 | `62.60.184.13` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.13&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 12 | `e3fand.fesgheli.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=e3fand.fesgheli.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 13 | `new.fastprx.co.uk` | `2095` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=new.fastprx.co.uk&port=2095&secret=f4c12a6a36e05151d85a118376e5eb45) |
| 14 | `85.133.200.210` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.210&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 15 | `cherry.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cherry.paperteapot.com&port=443&secret=eee13a3b48b7128c8f851c975cf595afd56368657272792e7061706572746561706f742e636f6d) |
| 16 | `5.222.25.221` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.25.221&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 17 | `85.133.204.11` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.204.11&port=8443&secret=3480844ce30411360e50000000000000) |
| 18 | `62.60.223.25` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.25&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 19 | `79.137.196.223` | `18443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=18443&secret=eefd7ec32323aa5b4fc5cdd6b7dd28836a7777772e636c6f7564666c6172652e636f6d) |
| 20 | `209.94.62.224` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=209.94.62.224&port=443&secret=ee37d89185cc2c0d277a5506e5f18325b1636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
