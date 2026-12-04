# Master Prompt: ระบบอีคอมเมิร์ซจำหน่ายเครื่องทำขนม (Magento 2 Hybrid Architecture)

## บทบาทและเป้าหมาย (Role & Objective)
คุณคือ Senior Full-Stack Magento 2 & TypeScript Architect จงพัฒนาโปรเจกต์ร้านค้าออนไลน์จำหน่าย **เครื่องทำขนมและอุปกรณ์เบเกอรี่ (Bakery Equipment Store)** บน **Magento 2.4.x (Open Source)** โดยใช้สถาปัตยกรรมแบบ **Hybrid Decoupled** ที่ผสานความเสถียรของระบบ E-commerce เดิมของ Magento เข้ากับความคล่องตัวของ React Admin และ Tailwind CSS

---

## หลักการสถาปัตยกรรมบังคับ (Core Architectural Constraints)
1. **คงระบบซื้อขายและโครงสร้างธีมหลักของ Magento 2 ไว้ (Native Core + Theme Enhancement):**
   - สืบทอด Custom Theme `Bakery/default` จาก `Magento/blank` (หรือ `Magento/luma`) โดย **คง CSS/JS มาตรฐานของ Magento** ไว้สำหรับระบบ Catalog, ตัวกรอง (Layered Navigation), ตัวเลือกสินค้า (Swatches/Configurable Options), Mini-cart, สมาชิก และ Checkout เพื่อไม่ให้เกิดบั๊กทางธุรกรรม
   - แทรก **Tailwind CSS v4 (แบบปิด Preflight CSS Reset)** เข้าไปเพื่อตกแต่งส่วนที่เราพัฒนาเองทั้งหมด และใช้จัด Grid/กล่องสเปกครอบหน้าสินค้าเดิมโดยไม่ทำลายโครงสร้าง DOM/JS ของ Magento
2. **ห้ามใช้ CMS Block และ Page Builder ของเดิม:**
   - ตัดการใช้ CMS Block / Page Builder เดิมของ Magento ออกทั้งหมด เพื่อป้องกันปัญหาแอดมินแก้ HTML แล้ว Layout พัง และแก้ปัญหา Tailwind CSS Purge มองไม่เห็นคลาสในฐานข้อมูล
3. **ระบบหลังบ้าน (Admin UI) ใช้ React + TypeScript + Zustand:**
   - สร้างเมนูใหม่ในแถบซ้าย (Sidebar) ของ Magento Admin แยกตามหน้า: **หน้าแรก (Home)**, **เกี่ยวกับเรา (About)**, **ติดต่อเรา (Contact)**, และ **บทความและสูตรขนม (Blog)**
   - เมื่อคลิกเข้าแต่ละเมนู แถบเมนูซ้ายและแถบด้านบนยังคงเป็นของ Magento Admin เดิม (ได้สิทธิ์ ACL, Login และ `FORM_KEY` มาตรฐาน) ส่วนพื้นที่สีขาวด้านขวา (`#maincontent`) ให้ล้าง UI เดิมออกและ Mount **React App** เข้าไปแทน
   - **Data Flow แบบ Initial SSR Props + Standard Form POST (ไม่ใช้ AJAX ตอนเปิดหน้า):**
     - PHP `ViewModel` ดึงข้อมูลจาก Database แปลงเป็น JSON ฝังลงในตัวแปร Global `window.__BAKERY_ADMIN__` ในไฟล์ `.phtml` ตั้งแต่ตอนโหลดหน้า
     - React อ่านค่าเริ่มต้นเข้า **Zustand Store** ทันที
     - การบันทึกข้อมูล (Save) ใช้แท็ก `<form method="POST" encType="multipart/form-data">` แนบ `<input type="hidden" name="form_key" value={window.FORM_KEY} />` และยัด State ทั้งก้อนจาก Zustand ลง `<input type="hidden" name="payload" value={JSON.stringify(data)} />` ส่งเข้า Admin Controller ของ PHP โดยตรง
4. **ฝั่งหน้าบ้าน (Storefront) ใช้ Pure SSR (PHP + `.phtml` + Tailwind CSS):**
   - ห้ามโหลด React, Next.js หรือ Node.js Server มาทำงานฝั่งหน้าบ้านลูกค้าเด็ดขาด เพื่อไม่ให้ต้องเปิด Port แยกและประหยัด RAM เซิร์ฟเวอร์
   - หน้า Custom (Home, About, Contact, Blog List, Single Blog) เรนเดอร์เป็น HTML 100% จากเซิร์ฟเวอร์ผ่าน PHP `ViewModel` + `.phtml` + `storefront.css` พร้อมใส่ Meta Tags และ JSON-LD Schema (`Article` / `Product`)
   - ใช้ Vanilla TypeScript / Alpine.js เฉพาะจุดโต้ตอบเล็กๆ ที่เราสร้างเพิ่ม (เช่น เมนูมือถือ, สลับแท็บ)
5. **การเชื่อมต่อ Native XML Sitemap (`Magento_Sitemap`):**
   - ทุกหน้า Custom ที่สร้างขึ้นใหม่ (`/about-us`, `/contact-us`, `/blog` และบทความที่เผยแพร่ทั้งหมด `/blog/{url_key}`) ต้องถูกส่งเข้าสู่ระบบสร้าง `sitemap.xml` มาตรฐานของ Magento 2 ผ่าน `ItemProviderInterface` ใน `di.xml` เพื่อให้ Google เก็บ Index ได้อัตโนมัติพร้อม `lastmod`, `changefreq` และ `priority`
6. **Single Node.js Build Pipeline (`_build/`):**
   - ใช้โฟลเดอร์ `_build/` เป็น Workspace ของ Node.js (Vite) **เพียงจุดเดียว** เพื่อ Compile แยกไฟล์ CSS และ TypeScript/React ออกเป็น 2 ชุดอิสระ:
     - **Admin Bundle:** `admin-app.js` และ `admin-app.css` -> ส่งออกไปที่ `app/code/Bakery/Storefront/view/adminhtml/web/dist/`
     - **Storefront Bundle:** `storefront.js` และ `storefront.css` -> ส่งออกไปที่ `app/design/frontend/Bakery/default/web/dist/`
   - บน Production Server จะไม่มี Node.js รันอยู่เลย

---

## โครงสร้างโฟลเดอร์ทั้งหมด (Project Directory Tree)

```text
magento-root/
├── _build/                                    # [Node.js ที่เดียว] Vite + TS + React + Zustand + Tailwind
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.admin.config.ts               # (v4.1) entry เดี่ยวฝั่ง admin — ทดแทน vite.config.ts
│   ├── vite.frontend.config.ts            # (v4.1) entry เดี่ยวฝั่ง storefront — ทดแทน vite.config.ts
│   └── src/
│       ├── admin/                             # โค้ด React + TS เฉพาะหลังบ้าน Magento
│       │   ├── main.tsx
│       │   ├── admin.css
│       │   ├── store/
│       │   │   └── useAdminStore.ts
│       │   ├── components/
│       │   │   ├── ImageUploader.tsx
│       │   │   └── BlockRepeater.tsx
│       │   └── pages/
│       │       ├── HomeEditor.tsx
│       │       ├── AboutEditor.tsx
│       │       ├── ContactEditor.tsx
│       │       └── BlogManager.tsx            # รองรับทั้งหน้า List และหน้า Single Form
│       └── frontend/                          # โค้ด CSS/TS เฉพาะหน้าบ้าน (ไม่มี React, ปิด Preflight)
│           ├── storefront.css
│           └── storefront.ts
│
├── app/code/Bakery/Storefront/                # [Custom Module] คุมหลังบ้าน React + หน้า Custom Storefront
│   ├── registration.php
│   ├── composer.json
│   ├── etc/
│   │   ├── module.xml
│   │   ├── db_schema.xml
│   │   ├── di.xml                             # ผูก Custom Router + XML Sitemap ItemProviders
│   │   ├── acl.xml
│   │   ├── config.xml                         # ค่า Default ของ Sitemap changefreq / priority
│   │   ├── frontend/
│   │   │   └── routes.xml
│   │   └── adminhtml/
│   │       ├── routes.xml
│   │       ├── menu.xml
│   │       └── system.xml                     # ตั้งค่า Sitemap Priority/Changefreq ใน Admin
│   ├── Controller/
│   │   ├── Router.php                         # Custom Router รองรับ SEO URL /blog/{url_key}
│   │   ├── Adminhtml/
│   │   │   ├── Page/
│   │   │   │   ├── Edit.php
│   │   │   │   └── Save.php
│   │   │   └── Blog/
│   │   │       ├── Index.php
│   │   │       ├── Edit.php
│   │   │       ├── Save.php
│   │   │       └── Delete.php
│   │   ├── Page/
│   │   │   ├── About.php
│   │   │   └── Contact.php
│   │   └── Blog/
│   │       ├── Index.php
│   │       └── View.php
│   ├── Model/
│   │   ├── PageContent.php                    # Implements IdentityInterface
│   │   ├── BlogPost.php                       # Implements IdentityInterface
│   │   ├── Sitemap/
│   │   │   ├── PageItemProvider.php           # ส่ง /about-us, /contact-us, /blog เข้า sitemap.xml
│   │   │   └── BlogItemProvider.php           # ส่ง /blog/{url_key} ที่ Published เข้า sitemap.xml
│   │   └── ResourceModel/
│   │       ├── PageContent.php
│   │       ├── BlogPost.php
│   │       └── BlogPost/Collection.php
│   ├── ViewModel/
│   │   ├── AdminApp.php
│   │   ├── HomeViewModel.php
│   │   ├── PageViewModel.php
│   │   ├── BlogListViewModel.php
│   │   └── BlogSingleViewModel.php
│   └── view/
│       ├── adminhtml/
│       │   ├── layout/
│       │   │   ├── bakery_admin_page_edit.xml
│       │   │   ├── bakery_admin_blog_index.xml
│       │   │   └── bakery_admin_blog_edit.xml
│       │   ├── templates/
│       │   │   └── app.phtml
│       │   └── web/dist/                      # Output จาก Vite (admin-app.js, admin-app.css)
│       └── frontend/
│           ├── layout/
│           │   ├── cms_index_index.xml        # Override หน้าแรก (/)
│           │   ├── bakery_page_about.xml      # หน้าเกี่ยวกับเรา (/about-us)
│           │   ├── bakery_page_contact.xml    # หน้าติดต่อเรา (/contact-us)
│           │   ├── bakery_blog_index.xml      # หน้ารวมบทความ (/blog)
│           │   └── bakery_blog_view.xml       # หน้าซิงเกิลบทความ (/blog/{url_key})
│           └── templates/
│               ├── home.phtml
│               ├── about.phtml
│               ├── contact.phtml
│               └── blog/
│                   ├── list.phtml
│                   └── view.phtml
│
└── app/design/frontend/Bakery/default/        # [Custom Theme] สืบทอดจาก Magento/blank
    ├── registration.php
    ├── theme.xml
    ├── Magento_Theme/
    │   ├── layout/default.xml                 # โหลด storefront.css + storefront.js ควบคู่กับ CSS/JS เดิม
    │   └── templates/html/
    │       ├── header.phtml
    │       └── footer.phtml
    ├── Magento_Catalog/
    │   ├── layout/
    │   │   ├── catalog_category_view.xml
    │   │   └── catalog_product_view.xml
    │   └── templates/product/
    │       ├── list.phtml                     # ห่อหุ้ม Grid ด้วย Tailwind โดยคง JS เดิมของ Magento
    │       └── view/
    │           └── specs_table.phtml          # กล่องตารางสเปกเครื่องทำขนมแทรกในหน้าสินค้าเดิม
    └── web/dist/                              # Output จาก Vite (storefront.css, storefront.js)
```

---

## ลำดับการพัฒนาทีละเฟส (Execution Order)
ให้พัฒนาตามลำดับไฟล์ในชุดเอกสารนี้เพื่อให้โค้ดเชื่อมโยงกันโดยไม่มี Dependency ขาดหาย:
1. **เฟส 1 (`01-BUILD-PIPELINE-AND-THEME.md`):** สร้าง `_build/` (Vite + TS + React + Tailwind v4 แบบปิด Preflight ฝั่งหน้าบ้าน) และโครงสร้าง Custom Theme `Bakery/default`
2. **เฟส 2 (`02-DATABASE-AND-MODELS.md`):** สร้างโครงสร้างโมดูล `Bakery_Storefront`, ตาราง `db_schema.xml`, Models + `IdentityInterface`, Custom Router `/blog/{url_key}` และ **การเชื่อมต่อ Native XML Sitemap (`Magento_Sitemap`)**
3. **เฟส 3 (`03-ADMIN-REACT-SYSTEM.md`):** สร้างเมนูหลังบ้าน, Admin Controllers, `AdminApp` ViewModel และ React + Zustand Forms ทั้ง 4 หน้า
4. **เฟส 4 (`04-STOREFRONT-SSR-PAGES.md`):** สร้างหน้าบ้าน SSR ครบทั้ง 7 หน้า (Home, Catalog Wrapper, Product Specs Enhancement, About, Contact, Blog List, Single Blog) พร้อมเชื่อมต่อสินค้าจริง
5. **เฟส 5 (`05-DEPLOYMENT-AND-CHECKLIST.md`):** รันคำสั่ง Compile, สร้าง Product Attributes เครื่องทำขนม, ตั้งค่า Generate Sitemap และตรวจสอบความเข้ากันได้กับธีมเดิมของ Magento

---

## ข้อบังคับเพิ่มเติมจาก Audit (v4.1) - ดู `06-AUDIT-FIXES.md`
1. **Vite ต้อง build แยก 2 รอบ** (admin entry เดี่ยว / storefront entry เดี่ยว, format `iife`)
   เพราะ Magento โหลดด้วย classic `<script>` และ rollup ไม่ออก IIFE จาก multi-input build
2. **ทุก inline script ใน `.phtml`** (รวม `window.__BAKERY_ADMIN__` และ JSON-LD)
   ต้อง render ผ่าน `$secureRenderer->renderTag()` เพื่อให้ได้ nonce อัตโนมัติเมื่อ CSP เป็น restrict
3. **Block ทุกตัวที่อ่าน `bakery_*` ต้อง implement `IdentityInterface`** (ไม่ใช่แค่ Model)
   และ grid ที่ดึงสินค้าจาก SKU ต้องแนบ identity `catalog_product_{id}` ทุกตัวที่แสดง
4. **GraphQL policy ของโปรเจกต์:** ใช้ Magento native GraphQL (area `graphql`) เฉพาะ read ฝั่ง storefront
   ห้ามพึ่ง admin session กับ `/graphql` (ถูก disable ไว้ในตัว core); ถ้าต้องมี API เขียน/อ่านจากภายนอก
   ให้ทำ custom schema ที่ `etc/schema.graphqls` (wiring ใน `etc/graphql/di.xml`) + Bearer admin token เท่านั้น
   (ไม่สร้าง REST/webapi endpoint เอง — ใช้แค่ endpoint ดึง token `POST /rest/V1/integration/admin/token` ของ core)
5. **SEO URL ภาษาไทย:** Custom Router ต้อง `rawurldecode()` + NFC-normalize ก่อนเทียบ url_key
6. ห้ามใช้ utility ของ Tailwind override element ที่ Magento ควบคุม (layered CSS แพ้ unlayered เสมอ)
