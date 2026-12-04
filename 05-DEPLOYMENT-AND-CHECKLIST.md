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
