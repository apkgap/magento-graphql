# เฟส 3: ระบบหลังบ้าน Magento Admin + React + TypeScript + Zustand

## คำสั่งสำหรับ AI Coding Agent
จงพัฒนาระบบหลังบ้านที่กดเข้าจากแถบเมนูซ้ายของ Magento Admin แยกแต่ละหน้า โดยยังคงแถบเมนูซ้ายและแถบด้านบนของ Magento ไว้ครบถ้วน ส่วนพื้นที่สีขาวด้านขวาให้เรนเดอร์ React App ที่รับ Initial Props จาก PHP และบันทึกข้อมูลผ่าน Standard HTML Form POST (`form_key` + `payload` JSON)

---

## 1. เมนูและสิทธิ์หลังบ้าน (`etc/adminhtml/menu.xml`, `acl.xml`, `routes.xml`)

### `etc/adminhtml/routes.xml`
- `id="bakery_admin"`, `frontName="bakery_admin"`

### `etc/adminhtml/menu.xml`
สร้างเมนูหลัก `จัดการเนื้อหาร้านขนม` (`Bakery_Storefront::main`) และแตก 4 เมนูย่อย:
1. **หน้าแรก (Home):** `action="bakery_admin/page/edit/code/home"`
2. **เกี่ยวกับเรา (About):** `action="bakery_admin/page/edit/code/about"`
3. **ติดต่อเรา (Contact):** `action="bakery_admin/page/edit/code/contact"`
4. **บทความและสูตรขนม:** `action="bakery_admin/blog/index"`

---

## 2. Admin Layout & Template (`view/adminhtml/`)

### `view/adminhtml/layout/bakery_admin_page_edit.xml` (และใช้โครงเดียวกันกับ `blog_index`, `blog_edit`)
```xml
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <head>
        <css src="Bakery_Storefront::dist/admin-app.css"/>
        <script src="Bakery_Storefront::dist/admin-app.js" defer="defer"/>
    </head>
    <body>
        <referenceContainer name="content">
            <block class="Magento\Backend\Block\Template" name="bakery.admin.react.app"
                   template="Bakery_Storefront::app.phtml">
                <arguments>
                    <argument name="view_model" xsi:type="object">Bakery\Storefront\ViewModel\AdminApp</argument>
                </arguments>
            </block>
        </referenceContainer>
    </body>
</page>
```

### `view/adminhtml/templates/app.phtml`
```php
<?php
/** @var \Magento\Backend\Block\Template $block */
/** @var \Bakery\Storefront\ViewModel\AdminApp $viewModel */
$viewModel = $block->getData('view_model');
?>
<div class="bakery-admin-wrapper">
    <script>
        window.__BAKERY_ADMIN__ = <?= /* @noEscape */ $viewModel->getAppPropsJson() ?>;
    </script>
    <div id="bakery-admin-root"></div>
</div>
```

---

## 3. โครงสร้าง JSON Initial Props (`ViewModel/AdminApp.php`)

PHP `AdminApp` ViewModel จะตรวจสอบ Request ปัจจุบัน (หน้า Page Edit, หน้า Blog List, หรือหน้า Blog Form) แล้วสร้าง JSON ส่งเข้า `window.__BAKERY_ADMIN__` ดังนี้:

```json
{
  "pageType": "home | about | contact | blog_list | blog_form",
  "saveUrl": "https://domain.com/admin/bakery_admin/page/save/key/...",
  "backUrl": "https://domain.com/admin/bakery_admin/blog/index/key/...",
  "createUrl": "https://domain.com/admin/bakery_admin/blog/edit/key/...",
  "mediaBaseUrl": "https://domain.com/media/",
  "data": { ... }
}
```
*หมายเหตุ:* URL ทุกตัวต้องสร้างผ่าน `$this->urlBuilder->getUrl(...)` เพื่อให้มี Admin Secret Key ติดไปด้วยเสมอ

---

## 4. รายละเอียดฟิลด์ในแต่ละหน้าของ React (`_build/src/admin/`)

### 4.1 `store/useAdminStore.ts` (Zustand)
- อ่านค่าเริ่มต้นจาก `window.__BAKERY_ADMIN__`
- มี Action พื้นฐาน: `setField`, `updateNestedField`, `addRepeaterItem`, `removeRepeaterItem`, `moveRepeaterItem`, `updateRepeaterItem`
- ทุกหน้าจะมี Component `<form action={saveUrl} method="POST" encType="multipart/form-data">` ครอบไว้ พร้อม `<input type="hidden" name="form_key" value={window.FORM_KEY} />` และ `<input type="hidden" name="payload" value={JSON.stringify(data)} />`

### 4.2 `pages/HomeEditor.tsx` (จัดการหน้าแรก)
ฟิลด์ Input ที่ต้องมี:
1. **Hero Banner:**
   - `hero.badgeText` (ข้อความป้ายกำกับ เช่น "อุปกรณ์เบเกอรี่มาตรฐานมืออาชีพ")
   - `hero.headline` (พาดหัวหลัก)
   - `hero.subheadline` (คำโปรยรอง)
   - `hero.ctaText` & `hero.ctaUrl` (ข้อความปุ่มและลิงก์)
   - `hero_banner_file` (`<input type="file">`) + แสดง Preview รูปปัจจุบัน
2. **จุดเด่นของร้าน (Highlights Repeater - 3-4 รายการ):**
   - Array ของ `{ icon: string, title: string, description: string }` (เช่น รับประกันมอเตอร์ 2 ปี, อะไหล่แท้พร้อมส่ง, ศูนย์ซ่อมครบวงจร)
3. **หมวดหมู่แนะนำ (Featured Categories Repeater):**
   - Array ของ `{ title: string, subtitle: string, url: string, image: string }` + File input สำหรับแต่ละการ์ด
4. **สินค้าแนะนำหน้าแรก (Featured Product SKUs):**
   - กรอกรหัส SKU สินค้าคั่นด้วยจุลภาค (เช่น `MIXER-5L, OVEN-60L, WHISK-PRO`) เพื่อให้ฝั่ง Storefront ดึงสินค้าจริงจาก Magento Catalog มาแสดง

### 4.3 `pages/AboutEditor.tsx` (จัดการหน้าเกี่ยวกับเรา)
ฟิลด์ Input ที่ต้องมี:
1. **Hero & Story:** `title`, `subtitle`, `storyParagraphs` (Textarea), `about_image_file` (`<input type="file">`)
2. **ตัวเลขความน่าเชื่อถือ (Stats Repeater):** Array ของ `{ number: string, label: string }` (เช่น "10+ ปี ประสบการณ์", "5,000+ ร้านเบเกอรี่ไว้วางใจ")
3. **มาตรฐานสินค้าและบริการหลังการขาย (Values Repeater):** Array ของ `{ title: string, detail: string }`

### 4.4 `pages/ContactEditor.tsx` (จัดการหน้าติดต่อเรา)
ฟิลด์ Input ที่ต้องมี:
1. **ข้อมูลติดต่อหลัก:** `companyName`, `address`, `phone`, `email`, `lineId`, `lineUrl`, `facebookUrl`
2. **เวลาทำการ (Business Hours Repeater):** Array ของ `{ days: string, hours: string }`
3. **แผนที่ Google Maps:** `googleMapEmbedUrl` (URL สำหรับใส่ใน `<iframe>`)

### 4.5 `pages/BlogManager.tsx` (จัดการบทความและสูตรขนม - ทั้ง List และ Single Form)
- **เมื่อ `pageType === 'blog_list'`:**
  - แสดงตารางรายการบทความทั้งหมดจาก `data.posts` (รูปปก, หัวข้อ, หมวดหมู่, สถานะ Published/Draft, วันที่อัปเดต)
  - มีช่องค้นหา/กรองในหน้า (Filter State ใน Zustand)
  - ปุ่ม **"+ เขียนบทความใหม่"** (ลิงก์ไป `createUrl`)
  - ปุ่ม **"แก้ไข"** (ลิงก์ไป `post.editUrl`) และปุ่ม **"ลบ"** (ส่ง Form POST ไปที่ `post.deleteUrl` พร้อม `form_key` และ Confirmation Dialog)
- **เมื่อ `pageType === 'blog_form'`:**
  - ฟิลด์หลัก: `title`, `url_key` (มีปุ่ม Auto-generate slug จาก title), `category_label`, `status` (1=เผยแพร่, 0=ฉบับร่าง), `excerpt`, `featured_image_file` (`<input type="file">`)
  - **Content Block Builder (Repeater):** ให้แอดมินกดเพิ่มบล็อกเนื้อหาเรียงลำดับขึ้น-ลงได้ 4 ประเภท:
    1. `heading`: หัวข้อย่อย (`text`)
    2. `paragraph`: ย่อหน้าเนื้อหา (`text`)
    3. `tip_box`: กล่องเคล็ดลับจากช่างเบเกอรี่ / สูตรส่วนผสม (`title`, `text`)
    4. `image`: รูปประกอบในบทความ (`caption`, `imageUrl` + อัปโหลดไฟล์)
  - **สินค้าเครื่องทำขนมที่เกี่ยวข้อง (`related_skus`):** ช่องกรอก SKU สินค้าคั่นด้วยจุลภาค เพื่อนำไปโชว์การ์ดสั่งซื้อท้ายบทความ

---

## 5. Admin Save Controllers (`Controller/Adminhtml/`)
- `Page/Save.php`: รับ `page_code`, อัปโหลดไฟล์รูปภาพลง `pub/media/bakery/pages/` ด้วย `UploaderFactory`, ผสาน Path รูปเข้ากับ `payload` JSON, บันทึกลง `bakery_page_content`, แสดง Success Message และ Redirect กลับหน้า Edit เดิม
- `Blog/Save.php`: รับ `post_id` (ถ้ามี), `title`, `url_key`, `category_label`, `excerpt`, `related_skus`, `status`, `payload` (Blocks JSON), อัปโหลดรูปลง `pub/media/bakery/blog/`, บันทึกลง `bakery_blog_post` และ Redirect กลับหน้า Blog List
- `Blog/Delete.php`: ตรวจสอบ `form_key` และลบ Record ออกจาก `bakery_blog_post`

---

## 6. Patch เฟส 3 (จาก Audit C2/M6/H1)

### 6.1 `app.phtml` แบบ CSP-safe (ใช้แทน inline script ตรง)
```php
<?php /** @var \Magento\Framework\View\Helper\SecureHtmlRenderer $secureRenderer */ ?>
<div class="bakery-admin-wrapper">
    <?= /* @noEscape */ $secureRenderer->renderTag('script', [],
        'window.__BAKERY_ADMIN__ = ' . $viewModel->getAppPropsJson() . ';', false) ?>
    <div id="bakery-admin-root"></div>
</div>
```
- `secureRenderer` ถูก inject เข้าทุก template ผ่าน `app/etc/di.xml` และ `Magento/Csp/etc/di.xml`
  (เป็น `blockVariables` ของ `Magento\Framework\View\TemplateEngine\Php` - ไม่ต้อง setup เอง)
- ปกติ admin เป็น report-only จึงพอรอด แต่เมื่อเปิด restrict (หรือบน Magento ที่ enforce หน้า admin
  `sales/order/create` อยู่แล้วเป็นต้นแบบ) inline ตรง ๆ จะตายทันที - ใช้ pattern นี้ให้จบตั้งแต่แรก
- JSON ต้อง escape ให้ปลอดภัยใน script context: ใช้ `json_encode` + ตัด `/` และ `</script>`
  (วางใน `getAppPropsJson()` ของ ViewModel)

### 6.2 กัน Zustand state หายเมื่อ save ล้ม
- React: debounce 500ms เขียน snapshot `state.data` ลง
  `sessionStorage['bakery.admin.' + pageType]` (blog form ต่อ post: `. + postId`),
  ลบ key เมื่อ server redirect กลับมาพร้อม success message
- PHP: Save controller ที่ validate fail → `$this->_getSession()->setData('bakery_failed_payload', $rawPayload)`
  แล้ว redirect back; `AdminApp` ViewModel: ถ้า session มี key นี้ให้ merge เป็น `data` + flag
  `hasError: true` (แล้ว unset) → React restore ให้เอง
- Error ทุกทางต้อง `messageManager->addErrorMessage()` + redirect กลับหน้าเดิม (ห้าม render error เปล่า)

### 6.3 Guard ขนาด payload (POST ใหญ่เกิน post_max_size = $_POST ว่างทั้งก้อนเงียบ ๆ)
```php
if ($request->isPost() && $request->getPost() === []
    && (int)$request->getHeader('Content-Length') > 0) {
    $this->messageManager->addErrorMessage(
        __('ข้อมูลที่ส่งเกิน limit ของเซิร์ฟเวอร์ - ลดขนาดรูปหรือลบรายการที่ไม่จำเป็น')
    );
    return $redirect->setPath('*/*/edit', [...]);
}
```
- `payload` ก้อนเดียวไม่นับเกิน `max_input_vars` (=1000 ต่อ superglobal) - มั่นใจได้
- ค่า php.ini ที่ต้องตั้งจริง (เขียนต่อในเฟส 5): `post_max_size >= 16M`, `upload_max_filesize >= 8M`
  (default คือ 8M/2M และ nginx `client_max_body_size` default 1M ต้องยกตาม)

### 6.4 Image lifecycle
- Preview ก่อน submit: `URL.createObjectURL(file)` + `revokeObjectURL` เมื่อเปลี่ยน/Unmount
- Save controller: เก็บ path เก่าจาก record เดิม, upload ใหม่สำเร็จแล้ว **ลบไฟล์เก่า**
  (`$mediaFs->getDirectoryWrite(DirectoryList::MEDIA)->delete($oldRelativePath)` wrapped try/catch)
- Validate แบบ core: `setAllowedExtensions(['jpg','jpeg','png','webp'])` +
  `addValidateCallback()` ครอบ `Magento\Framework\Image` (ดู `Catalog/Controller/Adminhtml/Product/Gallery/Upload.php`)

### 6.5 หมายเหตุ CSRF (กันเข้าใจผิดในทีม)
- `form_key` ถูก validate **อัตโนมัติทุก POST ฝั่ง adminhtml** โดย `CsrfValidator` ที่ผูกใน `FrontController`
  - ไม่ต้องพึ่ง `_validateFormKey()` เอง (ใส่เพิ่มได้เพื่อ error message ที่ nicer)
- URL ทุกรายการต้อง generate ฝั่ง PHP ผ่าน `urlBuilder` เท่านั้น (admin secret key) - ตามสเปกเดิมคงไว้
