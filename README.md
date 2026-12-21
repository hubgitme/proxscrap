# 📊 نتایج استخراج: (آخرین بروزرسانی: 17:42 30-09-1405)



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
| 1 | `85.133.219.32` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.32&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 2 | `62.60.184.11` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.11&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 3 | `hapoo.nanaz.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hapoo.nanaz.co.uk&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 4 | `217.28.130.54` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=217.28.130.54&port=8443&secret=ee5d7ca45e8a114f2ab9a5322eb65027e87777772e74616f7374616e642e636f6d) |
| 5 | `5.222.83.77` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=5.222.83.77&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 6 | `parts.kemerovo.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=parts.kemerovo.online&port=443&secret=ee1111222233334444555566667777888874342e6d79726b612e6469676974616c) |
| 7 | `145.225.89.132` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=145.225.89.132&port=443&secret=ee31ab815a5bbb0544546ea62fd367b636636c6f7564666c6172652e636f6d) |
| 8 | `85.133.219.44` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.44&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 9 | `62.60.223.70` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.70&port=8080&secret=EERighJJvXrFGRMCIMJdCQ) |
| 10 | `62.60.223.70` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.70&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 11 | `80.47.31.106` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=80.47.31.106&port=443&secret=ee69e899d89ec68e220ca177557322b27f63686565736563726166742e6f6e6c696e65) |
| 12 | `media.davay.click` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=media.davay.click&port=443&secret=ee06dfdbdf271bab18c6b606484c237384796b696d612e64617661792e636c69636b) |
| 13 | `gingerfern.valencaroast.com` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=gingerfern.valencaroast.com&port=8443&secret=ee28ad95997c54e65abe7daf6b0fc9698867696e6765726665726e2e76616c656e6361726f6173742e636f6d) |
| 14 | `85.133.219.42` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.219.42&port=8443&secret=EERighJJvXrFGRMCIMJdCQ) |
| 15 | `62.60.223.60` | `8080` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.223.60&port=8080&secret=104462821249bd7ac519130220c25d09) |
| 16 | `www.gaallery.garden` | `44300` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=www.gaallery.garden&port=44300&secret=88e462779949db7ec888130660c40c77) |
| 17 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `mtproto.online` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=mtproto.online&port=443&secret=ee139e0ee36150c1ea3bf299796586b5457777772e7674622e7275) |
| 19 | `62.60.184.14` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=62.60.184.14&port=8880&secret=104462821249bd7ac519130220c25d09) |
| 20 | `164.68.107.138` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=164.68.107.138&port=8443&secret=dde9ad509a2e191a42fdfbe0374593b0d8) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
