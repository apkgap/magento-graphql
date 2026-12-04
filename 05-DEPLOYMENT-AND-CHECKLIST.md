# เฟส 5: คู่มือการ Build, Deploy และ Checklist ตรวจสอบระบบ

## 1. ขั้นตอนการ Build Assets (ทำผ่าน `_build/` ที่เดียว)

เมื่อแก้ไขโค้ดฝั่ง React Admin (`src/admin/`) หรือ Tailwind Storefront (`src/frontend/` และ `.phtml`):

```bash
cd _build
npm install
npm run build
```

ผลลัพธ์ที่ได้หลังรันคำสั่ง:
- `app/code/Bakery/Storefront/view/adminhtml/web/dist/admin-app.js`
- `app/code/Bakery/Storefront/view/adminhtml/web/dist/admin-app.css`
- `app/design/frontend/Bakery/default/web/dist/storefront.js`
- `app/design/frontend/Bakery/default/web/dist/storefront.css`

*(หมายเหตุ: บน Production Server ไม่จำเป็นต้องติดตั้ง Node.js ให้ Build ไฟล์จากเครื่อง Dev หรือ CI/CD แล้วนำไฟล์ใน `dist/` ขึ้นไป Deploy ได้เลย)*

---

## 2. คำสั่ง Magento CLI สำหรับติดตั้งและอัปเดตระบบ

```bash
# 1. เปิดใช้งานโมดูลและอัปเดต Database Schema (สร้างตาราง bakery_page_content, bakery_blog_post และ Product Attributes)
php bin/magento module:enable Bakery_Storefront
php bin/magento setup:upgrade

# 2. Compile Dependency Injection และ Interceptors
php bin/magento setup:di:compile

# 3. Deploy Static Files (ทั้งภาษาไทย th_TH และอังกฤษ en_US)
php bin/magento setup:static-content:deploy -f th_TH en_US

# 4. ล้าง Cache ทั้งระบบ
php bin/magento cache:flush
```

---

## 3. การตั้งค่าในหลังบ้าน Magento Admin หลังติดตั้งเสร็จ

1. **เปิดใช้งาน Custom Theme:**
   - ไปที่ **Content > Design > Configuration**
   - กด Edit ที่ Store View หลัก แล้วเปลี่ยน **Applied Theme** เป็น `Bakery Equipment Storefront Theme`
2. **สร้างและตรวจสอบ XML Sitemap (`sitemap.xml`):**
   - ไปที่ **Marketing > SEO & Search > Site Map**
   - กด **Add Sitemap** (ตั้งชื่อไฟล์ `sitemap.xml` และ Path `/`) แล้วกด **Save & Generate**
   - เปิดดูไฟล์ `https://domain.com/sitemap.xml` ตรวจสอบว่ามี URL ของ `/about-us`, `/contact-us`, `/blog` และ `/blog/{url_key}` ที่สถานะ Published ปรากฏร่วมกับหน้าสินค้าของ Magento ครบถ้วน
3. **ตรวจสอบเมนูจัดการเนื้อหา:**
   - ไปที่แถบเมนูซ้าย **จัดการเนื้อหาร้านขนม** ทดสอบคลิกเข้าทั้ง 4 เมนู (หน้าแรก, เกี่ยวกับเรา, ติดต่อเรา, บทความและสูตรขนม) และทดลองกดบันทึกข้อมูล + อัปโหลดรูปภาพ

---

## 4. Checklist ตรวจสอบความสมบูรณ์ก่อนขึ้น Production

- [ ] **Admin React Mount:** กดเข้าเมนูหลังบ้านทั้ง 4 หน้าแล้ว Sidebar/Header ของ Magento ยังอยู่ครบ และ React Form โหลดข้อมูลเริ่มต้นจาก `window.__BAKERY_ADMIN__` ได้โดยไม่มี Error ใน Console
- [ ] **Form POST & CSRF:** กด Save ทุกหน้าผ่าน `<form method="POST">` พร้อม `form_key` สำเร็จ และไฟล์รูปภาพถูกอัปโหลดลง `pub/media/bakery/` อย่างถูกต้อง
- [ ] **Automatic Cache Invalidation:** เมื่อกด Save ในหลังบ้านแล้ว เปิดหน้า Storefront (โหมด Production / เปิด Full Page Cache) ข้อมูลหน้าเว็บอัปเดตทันทีโดยไม่ต้องกด Flush Cache เอง
- [ ] **Tailwind Preflight Isolation:** ตรวจสอบหน้าซิงเกิลสินค้า (ตัวเลือก Swatches, ปุ่ม Add to Cart), Mini-cart, และหน้า Checkout ว่าปุ่มและช่องกรอกฟอร์มเดิมของ Magento แสดงผลและทำงานได้ปกติโดยไม่โดน Tailwind CSS Reset ทับ
- [ ] **Storefront Zero-React Check:** เปิดหน้าแรก, หน้าสินค้า, About, Contact, และ Blog ในเบราว์เซอร์ แล้วตรวจ Network Tab ต้องไม่มีไฟล์ `admin-app.js` หรือ React ถูกโหลดมาฝั่งลูกค้า
- [ ] **SEO URLs, JSON-LD & XML Sitemap:** ทดสอบเข้า `/about-us`, `/contact-us`, `/blog`, `/blog/{url_key}` ต้องแสดงผล HTTP `200 OK` มี Meta Description + JSON-LD Article Schema และเมื่อกด Generate Sitemap ในหลังบ้าน ลิงก์ทั้งหมดต้องถูกเขียนลง `sitemap.xml` อัตโนมัติ (โดยบทความที่เป็น Draft `status = 0` ต้องไม่โผล่ใน Sitemap)
- [ ] **Product Specs Filter:** หน้าหมวดหมู่เครื่องทำขนมสามารถกรองตามกำลังไฟ (`power_watt`) และความจุ (`capacity_liter`) ได้ปกติ

---

## 5. Patch เฟส 5 (จาก Audit H6/H7/M4/M5/H1)

### 5.0 Step 0: เตรียม Magento ให้รันได้ก่อน (target ปัจจุบันเป็น source checkout ล้วน)
เครื่อง dev ปัจจุบัน (`m2audit/magento2`) เป็น git checkout branch `2.4-develop`
ที่ไม่มี `vendor/`, `bin/`, `app/etc/env.php` → คำสั่งข้างล่างทั้งหมดรันไม่ได้จนกว่าจะ:
```bash
composer install                      # ต้อง PHP ~8.3 || ~8.4 || ~8.5 ตาม composer.json ของ branch
php bin/magento setup:install --base-url=http://localhost/ --db-host=127.0.0.1 \
  --db-name=magento --db-user=... --admin-user=... --admin-password=... --use-rewrites=1
```

### 5.1 Build + Deploy ลำดับที่ถูกต้อง (CI/CD pipeline)
```bash
# 1) Build assets (สอง config ตาม Patch เฟส 1) - ทำบน dev/CI เท่านั้น
cd _build && npm ci && npm run build

# 2) Deploy module/theme ที่แก้ + compile
php bin/magento module:enable Bakery_Storefront
php bin/magento setup:upgrade
php bin/magento setup:di:compile

# 3) Static content (จำเป็นบน production: view/<area>/web/** ถูก copy เข้า pub/static/
#    - ไฟล์โมดูล: pub/static/<area>/<locale>/<Vendor_Module>/..., ไฟล์ธีม: <area>/<theme>/<locale>/...
#    - ไม่มี whitelist นามสกุล - ตรวจจาก app/code/Magento/Deploy/Source/Modules.php จริง)
php bin/magento deploy:mode:set production
php bin/magento setup:static-content:deploy -f th_TH en_US
php bin/magento cache:flush
```
- **ห้าม** อ้าง URL ตรงเข้า `app/code/.../web/dist/...` - nginx docroot คือ `pub/`
  และ deny ไฟล์ `.phtml` ทั้งก้อน (ตาม `nginx.conf.sample`) - layout XML เท่านั้น
- Production ไม่มี Node: commit/artifact ไฟล์ `dist/` จากขั้น 1 แล้ว deploy ตามขั้น 2-3

### 5.2 ค่า PHP/nginx ที่ต้องตั้ง (คู่กับ payload guard)
- `post_max_size >= 16M` (default 8M - เกินแล้ว $_POST+$_FILES ว่างเงียบ ๆ)
- `upload_max_filesize >= 8M` (default 2M - รูปจากกล้องมือถือเกินแน่)
- nginx `client_max_body_size >= 16M` (default 1M!) และ `ext-intl` เปิด (Normalizer ของ Router)

### 5.3 CSP
- Default OSS: storefront/admin = **report-only**; หน้าที่ถูก enforce ไว้แล้ว:
  `checkout/index/index` (storefront), `multishipping/checkout/billing`,
  `sales/order/create` (admin) - inline script ตรง ๆ บนหน้าเหล่านี้ตายหมด
  → ทุกเทมเพลตใหม่ให้ใช้ `$secureRenderer->renderTag()` เป็นนิสัย (ตาม Patch เฟส 3 ข้อ 6.1)
- หน้า Contact มี Google Maps `<iframe>` → ถ้าเปิด restrict ต้อง whitelist:
```xml
<?xml version="1.0"?>
<csp_whitelist xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Csp:etc/csp_whitelist.xsd">
    <policies>
        <policy id="frame-src"><values>
            <value id="google_maps" type="host">https://www.google.com</value>
        </values></policy>
    </policies>
</csp_whitelist>
```
  (value type มีแค่ `host` กับ `hash`; nonce เกิด runtime อย่าเสียเวลาใส่ whitelist)
- ตั้ง mode: `php bin/magento config:set csp/mode/admin/report_only 0` (ทีละ area หลัง test ผ่าน)

### 5.4 Checklist ต่อท้าย (เพิ่มจากข้อ 4 เดิม)
- [ ] Console ฝั่ง admin ไม่มี CSP violation และ React mount ได้ผลบน browser จริง (IIFE จาก build ใหม่)
- [ ] เปลี่ยนราคา/สต็อกสินค้าใน featured grid → Home/Blog view อัปเดตเองโดยไม่ flush manual (C3)
- [ ] `/blog/{url_key}` ภาษาไทยเข้าได้ทั้งแบบ browser พิมพ์, percent-encoded, และไม่มี/มี slash ท้าย → 301/200 สม่ำเสมอ
- [ ] POST payload เกิน limit → มี error message ชัด + state ไม่หาย (sessionStorage restore ทำงาน)
- [ ] draft: เข้า URL ตรง = 404, ไม่โผล่ใน sitemap, noindex
- [ ] sitemap มี cron (`sitemap:generate`; default `sitemap/generate/enabled=0`) หรือ generate manual ตามรอบ
- [ ] Varnish (ถ้าใช้ - core มี VCL ให้ 4-7 แต่ path `varnish4`/`varnish5` ถูกทำเครื่องหมาย @deprecated (EOL) ใน code แล้ว → ใช้ 6/7 เท่านั้น): ตรวจ PURGE หลัง save ด้วย `X-Magento-Tags-Pattern` จริง
- [ ] ระบบนอกเรียก GraphQL: ผ่าน Bearer token (integration admin) เท่านั้น - ทดสอบว่า 401 เมื่อไม่มี token
