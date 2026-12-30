# 📊 نتایج استخراج: (آخرین بروزرسانی: 08:24 09-10-1405)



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
| 1 | `167.233.188.82` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=167.233.188.82&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `amber.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=amber.dornavolt.com&port=8443&secret=ee4b0c7ce22fbf78a95e1beee3435aed6a616d6265722e646f726e61766f6c742e636f6d) |
| 3 | `5.75.200.199` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.75.200.199&port=8443&secret=eea2c8021b23509aa5acc0c4c0a836d6be646c2e676f6f676c652e636f6d) |
| 4 | `im.dumaniltd.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=im.dumaniltd.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 5 | `79.137.196.223` | `19443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=19443&secret=ee34faea79631cc8b7b884a3d513857e7b7777772e636c6f7564666c6172652e636f6d) |
| 6 | `176.117.107.112` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=176.117.107.112&port=8443&secret=ee26cad3e138530210447e85df4be217cf7777772e636c6f7564666c6172652e636f6d) |
| 7 | `85.133.219.141` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.141&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 8 | `birchbrook.dornavolt.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=birchbrook.dornavolt.com&port=443&secret=eea4e91b0e8b6fd4dda0196cfbd4224f7d626972636862726f6f6b2e646f726e61766f6c742e636f6d) |
| 9 | `top.fastprx.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=top.fastprx.top&port=443&secret=ee2eaa3efe26957df17447871a78aa19b0786170692e6f7a6f6e2e7275) |
| 10 | `201.8.71.221` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=201.8.71.221&port=443&secret=dd045adfaa278192dc39f8782b9fa17dd5) |
| 11 | `quincebarn.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quincebarn.com&port=8443&secret=eea8dd1270a12b0e5c8e35d5869c4e276a72697665722e6b657374726f627974652e636f6d) |
| 12 | `server2.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server2.esantion.info&port=2020&secret=AAAAAAAAAAAAAAAAAAAAAA==) |
| 13 | `62.60.184.107` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.107&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 14 | `5.222.130.240` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.130.240&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 15 | `clover.silkgalaxy.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=clover.silkgalaxy.click&port=443&secret=ee3c8522eb08f052da4a79f17354743409636c6f7665722e73696c6b67616c6178792e636c69636b) |
| 16 | `85.133.199.93` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.93&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 17 | `prismjasmine.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=prismjasmine.sorrelbay.xyz&port=443&secret=ee786a515d6869b7b08befd1e6e78fe60c6f7a6f6e2e7275) |
| 18 | `85.133.199.19` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.199.19&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 19 | `62.60.223.40` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.40&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 20 | `win.golgoli1.co.uk` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=win.golgoli1.co.uk&port=2053&secret=ee1603010200010001fc030386e24c3add7777772e7961686f6f2e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
