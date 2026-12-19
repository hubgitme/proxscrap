# 📊 نتایج استخراج: (آخرین بروزرسانی: 07:20 28-09-1405)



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
| 1 | `rudmoain.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=rudmoain.co.uk&port=443&secret=eef0eeb0bd9adc4fd4a93994ee3b2a216b63646e2e79656b74616e65742e636f6d) |
| 2 | `31.77.138.188` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=31.77.138.188&port=443&secret=ee980ee0d4b2127251ac810ac0c99d808a72752d63646e2d63616368652e636f6d) |
| 3 | `sun.dornavolt.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sun.dornavolt.com&port=8443&secret=eeacef3237ee0e341cde2b41542daced3173756e2e646f726e61766f6c742e636f6d) |
| 4 | `hey.mamadkhatar.com` | `2058` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hey.mamadkhatar.com&port=2058&secret=eefc799aa05d09d0fc7162bf0ddd880d5c6865792e6d616d61646b68617461722e636f6d) |
| 5 | `51.158.202.65` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=51.158.202.65&port=443&secret=083fe0c452e2407d835537872f097c54) |
| 6 | `88.198.11.59` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.198.11.59&port=443&secret=6df09696ed9579bc8a3bb0699d28dc06) |
| 7 | `62.60.184.24` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.24&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 8 | `torobchesho.co.uk` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=torobchesho.co.uk&port=443&secret=ee5f7ce28a2c4816c6c923dfd4d5630e01746f726f6263686573686f2e636f2e756b) |
| 9 | `mist.ostrelcraft.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mist.ostrelcraft.com&port=8443&secret=eee8fbd90e305d245c751fd708c9c21c5b6d6973742e6f737472656c63726166742e636f6d) |
| 10 | `62.60.184.230` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.230&port=2096&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 11 | `79.137.196.223` | `1443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=1443&secret=eeee52288a1c9bf20ef3423488f8418c3f087777772e636c6f7564666c6172652e636f6d) |
| 12 | `bimeh.my-moon.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bimeh.my-moon.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `195.10.227.48` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=195.10.227.48&port=443&secret=5ec23bf5a3e0af6002eedf02a9577237) |
| 14 | `85.133.219.13` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.13&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `194.120.230.106` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=194.120.230.106&port=443&secret=dd79e7010200010007f0030386e24c3add) |
| 16 | `pineridge.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pineridge.paperteapot.com&port=443&secret=eee8fbd90e305d245c751fd708c9c21c5b70696e6572696467652e7061706572746561706f742e636f6d) |
| 17 | `85.133.196.75` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.75&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 18 | `79.137.196.223` | `9443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=9443&secret=eeeed3431eaef666469f9beb5286a544d96f7777772e636c6f7564666c6172652e636f6d) |
| 19 | `jadaid.pspro9.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadaid.pspro9.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 20 | `maple.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=maple.ashwren.xyz&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a526f7a6f6e2e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
