# 📊 نتایج استخراج: (آخرین بروزرسانی: 15:01 24-09-1405)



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
| 1 | `iran.ir.rotinwest.com` | `8770` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=iran.ir.rotinwest.com&port=8770&secret=10400103324995b07c030386e886e7f1) |
| 2 | `jadaid.pspro9.co.uk` | `4455` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=jadaid.pspro9.co.uk&port=4455&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `orbit.brenktech.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=orbit.brenktech.com&port=8443&secret=eeadd68ea1c8f82c30e2bedad311c4271c6f726269742e6272656e6b746563682e636f6d) |
| 4 | `45.56.72.215` | `4366` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=45.56.72.215&port=4366&secret=dd344818749bd7ac519130220c25d09000) |
| 5 | `91.204.74.37` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.204.74.37&port=443&secret=eb4112b71cd360fb9c5c25e92595377a) |
| 6 | `62.60.184.70` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.70&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 7 | `server3.esantion.info` | `2020` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=server3.esantion.info&port=2020&secret=00000000000000000000000000000000) |
| 8 | `w2a.silkgalaxy.click` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=w2a.silkgalaxy.click&port=8443&secret=ee1f27bae6233ccf450d22d8689510512d7732612e73696c6b67616c6178792e636c69636b) |
| 9 | `62.60.184.17` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.17&port=8880&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 11 | `85.133.196.18` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.196.18&port=8443&secret=104462821249bd7ac519130220c25d09) |
| 12 | `mt4.leeroy.uz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mt4.leeroy.uz&port=443&secret=eede199cd5cc7674e522ef10f4359224d36d2e6265626f6f2e7275) |
| 13 | `ivoryharbor.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=ivoryharbor.ashwren.xyz&port=443&secret=ee1b23e2b8b77686e9178974a63cef7b78706574726f766963682e7275) |
| 14 | `google.com.net.rotinwest.com` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=google.com.net.rotinwest.com&port=44300&secret=10400103324995b07c030386e886e7f1) |
| 15 | `a2.callofdutyc.com` | `2083` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=a2.callofdutyc.com&port=2083&secret=df9cb1eb497ea0e49d3b1af2cb774e6d) |
| 16 | `roseivory.ashwren.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=roseivory.ashwren.xyz&port=443&secret=ee4b23f8b79c6cf5f0edd3030c5e9acca2706574726f766963682e7275) |
| 17 | `333333333333333333333333333.com` | `47381` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=333333333333333333333333333.com&port=47381&secret=e7efc030e66ba2424ef4a5ab07f15e04) |
| 18 | `91.107.160.196` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=91.107.160.196&port=443&secret=3XnnAQIAAQAH8AMDhuJMOt0) |
| 19 | `87.248.149.48` | `2096` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.48&port=2096&secret=79e344818749bd7ac519130220c25d09) |
| 20 | `silk.kelpmoor.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=silk.kelpmoor.xyz&port=443&secret=eefd7fd1e8f728bad75c6c2cbf71854a52617669746f2e7275) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
