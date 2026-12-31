# 📊 نتایج استخراج: (آخرین بروزرسانی: 08:27 10-10-1405)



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
| 1 | `zzzzzzzzzzzzzzzz.top` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=zzzzzzzzzzzzzzzz.top&port=443&secret=ee7a7a7a7a7a7a7a7a32dee75c442b80cb7a7a7a7a7a7a7a7a7a7a7a7a7a7a7a7a2e746f70) |
| 2 | `79.137.196.223` | `14443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=14443&secret=ee9e28cf588967add684c5e759fea036d47777772e636c6f7564666c6172652e636f6d) |
| 3 | `horizon.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=horizon.sorrelbay.xyz&port=443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f462726f777365722e79616e6465782e7275) |
| 4 | `5.222.31.147` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.31.147&port=8443&secret=1603010200010001fc030386e24c3add) |
| 5 | `orchardloaf.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orchardloaf.com&port=8443&secret=ee74eefd56f4ac25e1cf08cc7c9fff2c1e6d69737472696467652e76616c656e6361726f6173742e636f6d) |
| 6 | `62.60.223.45` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.45&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 7 | `2gh356.ir.ir.ir.meli-n12.info` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=2gh356.ir.ir.ir.meli-n12.info&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `alderpath.brenktech.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=alderpath.brenktech.com&port=443&secret=ee672d90684641cc6872c26a8df8bb861c616c646572706174682e6272656e6b746563682e636f6d) |
| 9 | `62.60.184.23` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.23&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 10 | `sedge.paperteapot.com` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=sedge.paperteapot.com&port=443&secret=ee8e1c710afb4e07e6d6baed0c8c2881a1706574726f766963682e7275) |
| 11 | `api.com.mur-mur.cv` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=api.com.mur-mur.cv&port=443&secret=1603010200010001fc030386e24c3add) |
| 12 | `cedarbaKes.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=cedarbaKes.com&port=8443&secret=ee0bd570cde2e809421b4d04fd7d33972d6f616b2e74617276656e6c6f6769632e636f6d) |
| 13 | `se.torob.ir.solzairanbad.ir` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=se.torob.ir.solzairanbad.ir&port=8880&secret=79e344818749bd7ac519130220c25d09) |
| 14 | `oceansail.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=oceansail.valencaroast.com&port=8443&secret=ee930f828335e7d5b9230f423732a514826f6365616e7361696c2e76616c656e6361726f6173742e636f6d) |
| 15 | `138.199.220.230` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=138.199.220.230&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 16 | `62.60.184.177` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.177&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 17 | `tAbles.tamarwood.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=tAbles.tamarwood.com&port=8443&secret=ee3b38e3283f0d588bb963852e642fd0ac616c646572706174682e6272656e6b746563682e636f6d) |
| 18 | `85.133.219.115` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.115&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 19 | `harvest.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=harvest.sorrelbay.xyz&port=8443&secret=eefd7fd1e8f728bad75c6c2cbf71854a5262726f777365722e79616e6465782e7275) |
| 20 | `ceRAmics.harborkiln.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ceRAmics.harborkiln.com&port=8443&secret=ee22df97a1280e366d62e39f70bb900df662617972696467652e76616c656e6361726f6173742e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
