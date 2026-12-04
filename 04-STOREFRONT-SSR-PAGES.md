# เฟส 4: ฝั่งหน้าบ้าน (Storefront Pure SSR: PHP + .phtml + Tailwind CSS)

## คำสั่งสำหรับ AI Coding Agent
จงพัฒนาหน้าบ้านฝั่งลูกค้า (Storefront) ทั้ง 7 หน้า โดยหน้า Custom (Home, About, Contact, Blog) ให้เรนเดอร์เป็น HTML 100% จาก PHP (`ViewModel` + `.phtml`) + Tailwind CSS ส่วนหน้า Catalog และ Product Detail ให้ **ห่อหุ้มและต่อยอดจากโครงสร้างเดิมของ Magento** เพื่อรักษาความเสถียรของ JS ตัวเลือกสินค้า, ตะกร้า และ Checkout

---

## 1. Custom Product Attributes (สำหรับเครื่องทำขนม)
สร้าง Data Patch (`Setup/Patch/Data/AddBakeryProductAttributes.php`) เพื่อเพิ่ม Product Attributes เฉพาะอุปกรณ์ทำขนมลงใน Default Attribute Set โดยตั้งค่า `is_visible_on_front = true` และ `is_filterable = true`:
1. `power_watt` (Text/Select): กำลังไฟฟ้า (เช่น 1200W, 2500W)
2. `capacity_liter` (Text/Select): ความจุโถ / ความจุเตา (เช่น 5 ลิตร, 60 ลิตร)
3. `voltage` (Select): แรงดันไฟฟ้า (220V / 380V)
4. `material_grade` (Text): วัสดุตัวเครื่อง (เช่น สแตนเลส Food Grade 304)
5. `warranty_period` (Select): การรับประกัน (1 ปี / 2 ปี)

---

## 2. รายละเอียดการแสดงผลทั้ง 7 หน้า (Storefront Templates)

### 2.1 หน้าแรก (`cms_index_index.xml` -> `Bakery_Storefront::home.phtml`)
- **ViewModel:** `HomeViewModel.php` ดึง JSON จาก `bakery_page_content` (`page_code = 'home'`) และดึงข้อมูล `ProductInterface[]` จาก `ProductRepositoryInterface` ตามรายการ `featuredSkus`
- **UI Components (Tailwind CSS):**
  1. **Hero Section:** แสดงแบนเนอร์ขนาดใหญ่ พาดหัว คำโปรย ปุ่ม CTA และรูปภาพเครื่องทำขนมพื้นหลัง
  2. **Highlights Bar:** แถบจุดเด่น 3-4 คอลัมน์ (รับประกัน, ศูนย์ซ่อม, จัดส่งทั่วประเทศ)
  3. **Featured Categories Grid:** การ์ดหมวดหมู่เครื่องทำขนม (เช่น เครื่องตีแป้ง, เตาอบเบเกอรี่, เครื่องนวดแป้ง, พิมพ์และอุปกรณ์)
  4. **Featured Products Grid:** การ์ดสินค้าแนะนำแสดงรูปสินค้า ชื่อ รุ่น กำลังไฟ ราคา และปุ่ม **"เพิ่มลงตะกร้า"** (ส่ง Form Add to Cart มาตรฐานของ Magento)
  5. **Latest Articles Section:** ดึงบทความล่าสุด 3 รายการจาก `bakery_blog_post` มาแสดงท้ายหน้าแรก

### 2.2 หน้าแคตตาล็อกสินค้า (`Magento_Catalog/templates/product/list.phtml`) — แนวทาง Wrap & Enhance
- **ห้ามลบโครงสร้าง JS/Form เดิมของ Magento:** คง `data-role="tocart-form"`, `form_key`, `swatch-opt-*`, และ Layered Navigation เดิมไว้ทั้งหมด
- **ปรับ Layout ด้วย Tailwind CSS:** เปลี่ยน Container ครอบรายการสินค้า (`<ol class="products list items">`) ให้เป็น `grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6` และแต่งการ์ดสินค้าแต่ละใบด้วยคลาส Tailwind (`border rounded-xl p-4 bg-white hover:shadow-md transition`)
- **Spec Badges:** ดึงค่า `power_watt` และ `capacity_liter` ของสินค้าแต่ละชิ้นมาแสดงเป็นป้าย Badge เล็กๆ บนการ์ดสินค้า

### 2.3 หน้าสินค้า (`Magento_Catalog/layout/catalog_product_view.xml`) — แนวทาง Non-destructive Extension
- **คงโครงสร้างหลักของ `Magento_Catalog` ไว้ทั้งหมด:** ปล่อยให้ Fotorama Image Gallery, Swatch Renderer, Price Box และ `product_addtocart_form` ทำงานตามมาตรฐาน Magento 2 เพื่อป้องกันบั๊กการเลือก Option หรือการอัปเดตราคา
- **แทรกกล่องตารางสเปกเครื่องทำขนม (`specs_table.phtml`):** ใช้ `catalog_product_view.xml` เพิ่ม Block `bakery.product.specs` เข้าไปใน `product.info.main` (ใต้ราคา) และใน `product.info.details` เพื่อแสดงตารางสเปกทางเทคนิค (`power_watt`, `capacity_liter`, `voltage`, `material_grade`, `warranty_period`) ด้วย Tailwind CSS

### 2.4 หน้าเกี่ยวกับเรา (`bakery_page_about.xml` -> `Bakery_Storefront::about.phtml`)
- ดึง JSON จาก `bakery_page_content` (`page_code = 'about'`)
- แสดง Hero Banner, เรื่องราวและประสบการณ์ด้านอุปกรณ์เบเกอรี่, แถบตัวเลขสถิติ (Stats Grid), และรายการมาตรฐานการบริการหลังการขาย/ศูนย์ซ่อม

### 2.5 หน้าติดต่อเรา (`bakery_page_contact.xml` -> `Bakery_Storefront::contact.phtml`)
- ดึงข้อมูลร้านค้าจาก `bakery_page_content` (`page_code = 'contact'`)
- แบ่งหน้าจอเป็น 2 ฝั่ง:
  - **ฝั่งซ้าย:** ที่อยู่โชว์รูม/ศูนย์บริการ, เบอร์โทรศัพท์, LINE OA (พร้อมปุ่มแอดไลน์), เวลาทำการ, และ `<iframe>` แผนที่ Google Maps
  - **ฝั่งขวา:** แบบฟอร์มติดต่อสอบถาม/ขอใบเสนอราคาเครื่องทำขนม (ส่งเข้า Action `contact/index/post` มาตรฐานของ Magento พร้อม `form_key`)

### 2.6 หน้าบทความ (`bakery_blog_index.xml` -> `Bakery_Storefront::blog/list.phtml`)
- Query บทความจาก `bakery_blog_post` เฉพาะ `status = 1` เรียงตาม `created_at DESC` พร้อมระบบแบ่งหน้า (Pagination)
- แสดงการ์ดบทความแบบ 3 คอลัมน์: รูปปก, ป้ายหมวดหมู่ (เช่น สูตรขนม, คู่มือเลือกซื้อ), หัวข้อบทความ, คำโปรยย่อ (`excerpt`), วันที่เผยแพร่ และลิงก์ `/blog/{url_key}`

### 2.7 หน้าซิงเกิลบทความ (`bakery_blog_view.xml` -> `Bakery_Storefront::blog/view.phtml`)
- ดึงข้อมูลบทความตาม `post_id` ที่ Custom Router ส่งมา และส่ง Cache Tag `bakery_blog_{id}` เข้า Block
- ตั้งค่า `<title>`, `<meta name="description">`, OpenGraph Tags และฝัง **JSON-LD `Article` Schema** ใน `<head>` / Template เพื่อรองรับ Rich Snippets ของ Google
- วนลูปเรนเดอร์ `content_json` ตามประเภท Block (`heading`, `paragraph`, `tip_box`, `image`) ด้วย Typography ที่อ่านง่าย (`max-w-4xl mx-auto`)
- **ส่วนท้ายบทความ (Related Bakery Equipment):** หากบทความมีการระบุ `related_skus` ให้ `BlogSingleViewModel` คิวรีสินค้าจริงจาก Magento Catalog มาแสดงเป็น Grid พร้อมราคาและปุ่มดูรายละเอียด/สั่งซื้อทันที

---

## 3. กฎความปลอดภัยและคุณภาพโค้ดฝั่ง Storefront (Mandatory Rules)
1. **XSS Prevention:** ทุกตัวแปรที่พิมพ์ลง `.phtml` ต้องครอบด้วย `$block->escapeHtml()`, `$block->escapeUrl()`, หรือ `$block->escapeHtmlAttr()` เสมอ (ยกเว้น HTML ราคาจาก Magento ที่ใช้ `/* @noEscape */`)
2. **Cache Tags:** Block ทุกตัวที่ดึงข้อมูลจาก `bakery_page_content` หรือ `bakery_blog_post` ต้องคืนค่า `getIdentities()` ให้ตรงกับ Model เพื่อให้ระบบ Full Page Cache ทำงานถูกต้อง
3. **No Inline JS/CSS:** เขียน Logic หน้าบ้านผ่าน `Alpine.js` (`x-data`, `x-show`, `@click`) หรือใน `_build/src/frontend/storefront.ts` เท่านั้น

---

## 4. Patch เฟส 4 (จาก Audit C3/H5/M2/M3)

### 4.1 Cache identity ครบวงจร (ทบทวนกฎข้อ 3.2 เดิมให้ทำได้จริง)
- `Magento_PageCache\Model\Layout\LayoutPlugin` เก็บ identity **จาก block ที่
  implements `IdentityInterface` เท่านั้น** - Model อย่างเดียวไม่เข้า `X-Magento-Tags`
- บล็อกที่ต้องติด identity: home (hero/highlights/categories/articles), about, contact,
  blog list, blog view, specs_table, และทุก partial ที่อ่าน `bakery_*`
- **Featured Products (home) + Related Equipment (blog view) ที่คิวรีตาม SKU:**
  `getIdentities()` ของ block ต้องแนบ `catalog_product_{entity_id}` ของสินค้าทุกตัวที่แสดง
  - ไม่งั้น: เปลี่ยนราคา/สต็อก/รูปสินค้า → หน้า Home/Blog ไม่ถูก invalidate (Varnish ban ลบได้
    เฉพาะ entry ที่เคย tag ไว้ - สเปก CE ไม่มี `X-Magento-Cache-Identities` อย่าลอก docs Enterprise/Fastly มาใช้)

### 4.2 SEO ที่สเปกเดิมยังขาด
- **Canonical** ทุกหน้า custom: `/blog/{url_key}` form เดียว (no trailing slash, no query)
  ตั้งผ่าน ViewModel/meta block
- **Pagination `/blog?p=N`**: self-referencing canonical (Google เลิกใช้ rel prev/next ตั้งแต่ 2019)
- **OG + Twitter cards** (`og:title/description/image/url`, `og:type=article`, `twitter:card`)
  จำเป็นเพราะลูกค้าแชร์ผ่าน LINE/Facebook เป็นหลัก
- **JSON-LD `Product`** ฝั่ง catalog: theme `Magento/blank` ไม่มีให้อยู่แล้ว
  → เพิ่มใน `catalog_product_view.xml` ผ่าน ViewModel + render ด้วย `secureRenderer` (ตาม C2)
- draft (`status=0`) → `X-Robots-Tag: noindex` หรือ 404 (ดู Patch เฟส 2 ข้อ 6.2)

### 4.3 Alpine / Tailwind กับ DOM เดิมของ Magento
- **Alpine ไม่ชน RequireJS/Knockout**: dist ของ Alpine เป็น IIFE ไม่ประกาศ AMD และ init DOM
  ที่เพิ่มทีหลังเองด้วย MutationObserver (ตรวจจาก alpinejs 3.x dist จริง) - ไม่ต้องมี shim
  แต่ห้ามวาง `x-data` ในโซนที่ Knockout re-render (mini-cart, layer) เพราะอาจ init ซ้ำ
- **Tailwind policy**: utilities อยู่ใน `@layer` → แพ้ CSS unlayered ของ Magento เสมอ
  - ใช้ utility **กับ markup ที่เราเขียนเองเท่านั้น** (หลัก Wrap & Enhance เดิมของสเปก - คงไว้)
  - ถ้าต้อง override จริงใช้ `!` important suffix; อย่าแก้ stylesheet เดิมของ theme ume

### 4.4 ฟีเจอร์ธุรกิจเครื่องจักรที่ควรเพิ่ม (backlog ตัดสินใจก่อนเฟสหน้า)
1. **RFQ / ขอใบเสนอราคา**: ปุ่มที่หน้าสินค้า → pre-fill native contact form
   (ซ่อน field สินค้าเป็น `form_key` + SKU + ชื่อสินค้า)
2. **Spec sheet PDF**: เพิ่ม attribute `spec_sheet_pdf` (type File, `user_defined`)
   + ลิงก์ดาวน์โหลดท้าย `specs_table.phtml`
3. **Pre-order / สต็อกเครื่องใหญ่**: ใช้ native stock status (In Stock / Out of Stock / Backorder)
   ของ `Magento_CatalogInventory` - ห้าม custom ทับ MSI/checkout
4. **แจ้งเตือนเมื่อมี contact form**: ตั้ง `contact/email_recipient_name|email`
   ใน Stores > Configuration > Contact (native อยู่แล้ว - ระบุใน deploy ให้เช็ค SMTP)
