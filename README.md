# 📊 نتایج استخراج: (آخرین بروزرسانی: 18:45 24-09-1405)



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
| 1 | `185.19.40.56` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=185.19.40.56&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 2 | `135.181.74.189` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.181.74.189&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 3 | `135.181.74.189` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=135.181.74.189&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 4 | `85.133.219.15` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.15&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 5 | `my.1py.ir` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=my.1py.ir&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 6 | `3.mci.abrdns.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3.mci.abrdns.com&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 7 | `api.esantion.info` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.esantion.info&port=443&secret=00000000000000000000000000000000) |
| 8 | `87.248.144.212` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.212&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 9 | `server83.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server83.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 10 | `stonedrift.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=stonedrift.brenktech.com&port=8443&secret=eea0ab0c4fecabe69d1f332d42db7ebcdf73746f6e6564726966742e6272656e6b746563682e636f6d) |
| 11 | `87.248.144.218` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.218&port=8880&secret=dd1603010200010001fc030386e24c3add) |
| 12 | `jUnipeR.ashwren.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jUnipeR.ashwren.xyz&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c706574726f766963682e7275) |
| 13 | `feed.telehelp.one` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=feed.telehelp.one&port=443&secret=eef22675c689a74cb5ae135bd0732ee614666565642e74656c6568656c702e6f6e65) |
| 14 | `145.225.88.43` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.88.43&port=443&secret=ee3b9a998f2ec77129e5e848ca059edaf8636c6f7564666c6172652e636f6d) |
| 15 | `web.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=web.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 16 | `146.103.43.30` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=146.103.43.30&port=8443&secret=ee3bacb290147085c626fe034e1efcd49d7777772e676f6f676c652e636f6d) |
| 17 | `bo0ji.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bo0ji.co.uk&port=443&secret=ddf0eeb0bd9adc4fd4a93994ee3b2a216b) |
| 18 | `5.222.105.208` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.105.208&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 19 | `77.105.142.223` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=77.105.142.223&port=8443&secret=73519df357c6b0cbab789196a7b535ec) |
| 20 | `dunequill.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=dunequill.ashwren.xyz&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a52617669746f2e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
