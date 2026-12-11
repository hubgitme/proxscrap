# 📊 نتایج استخراج: (آخرین بروزرسانی: 21:01 20-09-1405)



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
| 1 | `201.79.136.110` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=201.79.136.110&port=443&secret=eeeb8cd153b40903f81f32e663ecb082e87777772e636c6f7564666c6172652e636f6d) |
| 2 | `178.104.52.9` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=178.104.52.9&port=443&secret=dd104462821249bd7ac519130220c25d09) |
| 3 | `85.133.200.232` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.232&port=443&secret=dd79e344818749bd7ac519130220c25d09) |
| 4 | `quartzviolet.sorrelbay.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=quartzviolet.sorrelbay.xyz&port=8443&secret=eef5ee6a178ac47a38df0cf8dbb619d5f46f7a6f6e2e7275) |
| 5 | `87.248.149.214` | `8880` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.149.214&port=8880&secret=dd79e344818749bd7ac519130220c25d09) |
| 6 | `193.23.212.107` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.107&port=443&secret=ee4de8688eb87423566f7282cf0fa95452617669746f2e7275) |
| 7 | `88.99.30.66` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=88.99.30.66&port=8443&secret=dd104462821249bd7ac519130220c25d09) |
| 8 | `pixelreed.heronglade.space` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=pixelreed.heronglade.space&port=8443&secret=ee6fadbef58a18996e50991bf44461d55f786170692e6f7a6f6e2e7275) |
| 9 | `193.23.212.174` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=193.23.212.174&port=8443&secret=ee1c0302da542b3dbfa43927dfa654feaf64726976652e676f6f676c652e636f6d) |
| 10 | `delta.sorrelbay.xyz` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=delta.sorrelbay.xyz&port=443&secret=ee639c86e8980a547e7797252e8649fb5562726f777365722e79616e6465782e7275) |
| 11 | `85.133.200.236` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.236&port=443&secret=dd1603010200010001fc030386e24c3add) |
| 12 | `172.65.117.217` | `25565` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=172.65.117.217&port=25565&secret=79e344818749bd7ac519130220c25d09) |
| 13 | `85.133.200.154` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=85.133.200.154&port=2053&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 14 | `3etare.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=3etare.co.uk&port=8443&secret=79e344818749bd7ac519130220c25d09) |
| 15 | `87.248.144.92` | `2053` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=87.248.144.92&port=2053&secret=79e344818749bd7ac519130220c25d09) |
| 16 | `hey.mamadkhatar.com` | `2058` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=hey.mamadkhatar.com&port=2058&secret=eefc799aa05d09d0fc7162bf0ddd880d5c6865792e6d616d61646b68617461722e636f6d) |
| 17 | `bimeh.my-moon.co.uk` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bimeh.my-moon.co.uk&port=8443&secret=eeNEgYdJvXrFGRMCIMJdCQ) |
| 18 | `bearencrypt.co` | `443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=bearencrypt.co&port=443&secret=5e8a1c3d7f2b9a4c6d0e1f8b3a7c2d9e) |
| 19 | `palm.kelpmoor.xyz` | `8443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=palm.kelpmoor.xyz&port=8443&secret=eeabbf933a938f8daa01aa18c13178fef970616c6d2e6b656c706d6f6f722e78797a) |
| 20 | `79.137.196.223` | `7443` | ✅ فعال | [لینک پروکسی](https://t.me/proxy?server=79.137.196.223&port=7443&secret=eeeeb30662ee79541fb143515ad872d2e9dd7777772e636c6f7564666c6172652e636f6d) |


> **💡 نکته**: این جدول فقط نمونه‌ای از پروکسی‌هاست. برای دسترسی به لیست کامل و به‌روز، فایل [proxy.txt](proxy.txt) را دانلود کنید.
