# เฟส 6 (ภาคผนวก Audit): จุดบอด ความเสี่ยง และ Patch ที่ต้องเพิ่มก่อน Production

> เอกสารนี้เกิดจากการ audit สเปก `00`-`05` เทียบกับ **source จริงของ Magento 2.4-develop**
> (checkout ที่ `C:/Users/akega/Downloads/m2audit/magento2`, branch `2.4-develop`, มีระบบ CSP แบบ 2.4.7+)
> และเอกสาร devdocs ของ Magento ทุกข้อด้านล่างมีหลักฐานอ้างอิงท้ายไฟล์
> เป้าหมาย: ร้านเครื่องทำขนมขึ้น Production จริงได้ โดยไม่พังที่ CSP, FPC, Vite build, Thai URL และ GraphQL

---

## 1. ตารางสรุปจุดบอดและความเสี่ยง

| # | Sev | ปัญหาที่เจอในสเปกเดิม | ผลกระทบจริง (ยืนยันจาก code) | วิธีแก้ตามมาตรฐาน 2.4 |
|---|-----|------------------------|------------------------------|------------------------|
| C1 | **Critical** | `vite.config.ts` ใช้ 2 inputs (`admin-app` + `storefront`) โดยไม่ตั้ง `output.format` | Vite build ออกมาเป็น **ES modules** และ Magento layout `<script src>` ผูกเฉพาะ classic script (ไม่มี `type="module"`) → Chromium โยน `Unexpected token 'export'` ทั้งสอง bundle ไม่ทำงานเลย = React admin และ Alpine หน้าร้านตายทั้งระบบ | แยกเป็น **2 build/2 config** entry เดี่ยวต่อ build แล้ว `format: 'iife'` (rollup ห้าม IIFE เมื่อ code-splitting หลาย entry - reproduce แล้ว) `vite.admin.config.ts` + `vite.frontend.config.ts` และตั้ง `scripts.build` ให้รันทั้งคู่ |
| C2 | **Critical** | `app.phtml` ฝัง `<script>window.__BAKERY_ADMIN__ = ...</script>` แบบ inline ตรง ๆ และหน้า Storefront ฝัง JSON-LD inline | ปกติ admin/storefront เป็น report-only (`csp/mode/*/report_only=1`) เลยยังไม่พัง แต่เมื่อเปิด **restrict** (หรือหน้า checkout/order-create ที่ Magento บังคับ `report_only=0` + `inline=0` ไว้แล้วใน 2.4.7) inline script จะถูกบล็อกทันที | ใช้ตัวแปร template `$secureRenderer->renderTag('script', [], 'window.__BAKERY_ADMIN__ = {...};')` ซึ่ง `InlineUtil::processTag()` จะใส่ **nonce ให้อัตโนมัติ** เมื่อ inline ถูกปิด (core ใช้ pattern นี้ 36 จุดใน `Magento/Catalog/view`) และ JSON-LD ให้ render ผ่าน helper เดียวกันหรือ `<script type="application/ld+json">` ใน template ที่ผ่าน secureRenderer |
| C3 | **Critical** | สเปกให้เฉพาะ **Model** implement `IdentityInterface` (เฟส 2) ส่วนเฟส 4 เขียนไว้แค่ "Block ต้องคืน getIdentities() ตรงตาม Model" | ตัว collect identity ฝั่ง response คือ `PageCache\Model\Layout\LayoutPlugin::afterGetOutput()` ซึ่ง scan เฉพาะ **block ที่ instanceof IdentityInterface** — Model อย่างเดียวไม่เข้า `X-Magento-Tags` เลย; บล็อกที่อ่านตาราง custom แต่ไม่ declare identity จะถูก cache ใต้ tag รวม `FPC` only → save แล้วหน้าไม่ล้างของ (stale) จนกว่าจะ flush ทั้งระบบ | Block ที่ render `bakery_page_content` / `bakery_blog_post` ทุกตัว (home, about, contact, blog list, blog view, related-products grid, specs) ต้อง `implements IdentityInterface` คืน identity เดียวกับ Model; **การ์ดสินค้าแนะนำจาก SKU ต้อง add identity `catalog_product_{id}` ของสินค้าทุกตัวใน grid ด้วย** ไม่งั้นเปลี่ยนราคา/สถานะสินค้าแล้วหน้า Home/Blog ไม่ invalidate (ban ของ Varnish มีแต่ "ลบ" ไม่มี "แก้") |
| C4 | **Critical** | Custom Router เทียบ path กับ `url_key` ภาษาไทย, React ปุ่ม auto-generate slug จาก title | `Request::getPathInfo()` คืนค่า **raw percent-encoded** (`%E0%B8...`) ไม่ decode ให้ (ยืนยันจาก `lib/internal/Magento/Framework/App/Request/Http.php` + `PathInfo.php`; ตัวเดียวที่ decode คือ UrlRewrite `DbStorage`) → router เทียบกับ url_key ที่เก็บ UTF-8 ตรง ๆ จะไม่มีวัน match = 404 ทุกบทความไทย; และ slug ที่ generate จากชื่อไทยด้วย transliteration ของ core (`[^0-9a-z]` regex ใน `TranslitUrl`) จะได้ **สตริงว่าง** ชน unique constraint | Router ต้อง `rawurldecode()` path ก่อน match (ใช้ `rawurldecode` ไม่ใช่ `urldecode` เพื่อไม่ให้ `+` กลายเป็นช่องว่างใน path) + normalize **NFC** ทั้ง input และค่าที่เก็บ; auto-slug ฝั่ง React ใช้ `Intl.Segmenter`/ตารางถอดเสียงไทย→romaji (หรือเก็บ url_key เป็น ASCII ที่ admin พิมพ์เอง) พร้อมกัน slug ว่าง; URL ที่ emit ออกไปต้อง `rawurlencode` เป็นราย segment |
| H1 | High | รับ `payload` JSON ก้อนเดียวผ่าน form POST (เฟส 3) ไม่มี guard ขนาด | `payload` เป็น **1 ตัวแปร** จึงไม่ชน `max_input_vars` (=1000, นับ per superglobal) — ชัวร์แล้ว; แต่ถ้า body เกิน `post_max_size` (default **8M** ตาม php.ini-production) `$_POST` และ `$_FILES` จะ **ว่างทั้งก้อนเงียบ ๆ** → Save controller อ่านแล้วคิดว่า payload หาย, error ที่โยนกลับผู้ใช้งง | Save controller ตรวจ `REQUEST_METHOD==='POST' && empty($_POST) && CONTENT_LENGTH > 0` แล้ว message ชัดเจน; ตั้ง `post_max_size`/`upload_max_filesize` (default 2M!) ใน pool PHP ของ admin ให้ตรงกับขนาดรูปที่จะอัปโหลด และ note ไว้ในเฟส 5; nginx `client_max_body_size` ต้อง >= ด้วย (default 1M) |
| H2 | High | อัปโหลดรูปทับของเดิม + ไม่มีนโยบายลบรูปเก่า, Preview ก่อน Submit | รูปเก่าค้างใน `pub/media/bakery/` ไม่มีที่สิ้นสุด; admin เห็น preview ผิดตอน submit | ก่อนบันทึกไฟล์ใหม่ ให้เก็บ path เก่าใน payload, หลัง save สำเร็จลบด้วย `$fs->getDirectoryWrite(DirectoryList::MEDIA)->delete()` (try/catch + log); ฝั่ง React ใช้ `URL.createObjectURL(file)` ทำ preview ชั่วคราว + `revokeObjectURL` ตอน unmount; validate MIME ด้วย `addValidateCallback` + `Image` validator แบบ core (`Catalog/Controller/Adminhtml/Product/Gallery/Upload.php`) |
| H3 | High | CSRF/form_key ระบุแค่ "ตรวจ form_key" | `CsrfValidator` ผูก **อัตโนมัติทุก action** ผ่าน `FrontController` ใน adminhtml (POST ต้องมี form_key หรือเป็น XHR) → `_validateFormKey()` ใน controller เป็น optional; จุดเสี่ยงจริงคือ admin ใส่ **secret key** ใน URL (`/key/...`) ทุกเส้น ต้องเกิดจาก `urlBuilder->getUrl()` เท่านั้น (สเปกถูกแล้ว - คงไว้) และ form action ของ contact ต้องไม่หลุด | เขียน note กันผิดในเฟส 3; ตรวจว่า `saveUrl/backUrl/createUrl/deleteUrl` ทุกรายการ generate ฝั่ง PHP |
| H4 | High | ยังไม่มีคำตอบ "API" ของโปรเจกต์ (เดิมลังเลระหว่าง REST/GraphQL) | ยืนยันจาก source: `/graphql` เป็น **area แยก `graphql`** (ไม่ใช่ route ธรรมดา ไม่มี adminhtml routes), `AdminSession` ถูก plugin `DisableSession` กันไว้ และ **CSRF/form-key ไม่ทำงานใน area นี้เลย**;ทางเข้า admin คือ `Authorization: Bearer <admin token>` จาก `POST /rest/V1/integration/admin/token` (TokenUserContext map token เป็น USER_TYPE_ADMIN ได้) | ใช้ **Magento GraphQL (ไม่ใช่ REST/webapi, ไม่ใช่ WPGraphQL)** เฉพาะงาน headless/integration ฝั่ง **storefront read** (เช่น ดึง products ตาม SKU ผ่าน `products(filter:{sku:{in:[...]}})` ที่ cache ได้ด้วย `@cache` directive); **เก็บ SSR props + form POST ของ admin ไว้ตามเดิม** เพราะ GraphQL area ไม่มี design ให้ admin session และจะขัดสถาปัตยกรรม no-AJAX ของเฟส 3; ถ้าจะ expose ตาราง `bakery_*` ให้ external: สร้าง `app/code/Bakery/Storefront/etc/schema.graphqls` (ตำแหน่งที่ core ใช้อ่านจริง + wiring resolver ใน `etc/graphql/di.xml`) และ resolver ต้อง implement `Magento\Framework\GraphQl\Query\Resolver\IdentityInterface` (**คนละ interface กับ DataObject**) ถึงจะ invalidate GraphQL HTTP cache ได้; ห้ามใช้ `/graphql` สำหรับ mutation ที่ต้องใช้สิทธิ์ admin โดยไม่มี integration token |
| H5 | High | รายละเอียด SEO ฝั่ง Storefront บาง (เฟส 4 ข้อ 2.7) | - Canonical ของ `/blog/{url_key}` ต้องเป็น URL เดียว (กัน `/blog/xxx/` vs query utm) ผ่าน `<link rel="canonical">` ใน layout XML หรือ ViewModel<br>- Pagination: Google **เลิกใช้ rel prev/next** ตั้งแต่ มี.ค. 2019 → หน้า `/blog?p=N` ให้ canonical แบบ self-referencing และใช้ `rel="nofollow"` เฉพาะ link sort/filter ที่ไม่สร้างเนื้อหาใหม่<br>- OG/Twitter cards ไม่จำเป็นสำหรับ Google แต่จำเป็นสำหรับ LINE/Facebook ที่ร้านนี้ต้องแชร์ (มี `lineId` ใน contact) → เพิ่ม `og:title/description/image/url` + `twitter:card`<br>- JSON-LD `Article` ของ Article + **`Product` schema ฝั่ง catalog ของ blank theme ไม่มีใน core** → ต้องใส่เพิ่มเองผ่าน ViewModel (และผ่าน secureRenderer ตาม C2)<br>- `sitemap/generate/enabled` default = **0** → สเปก 05 ให้กด Generate manual ถูกแล้ว แต่ต้องสั่ง cron `sitemap:generate` หรือเปิดใช้ schedule ไม่งั้น sitemap ค้าง |
| H6 | High | เฟส 5 สมมติว่า Magento ติดตั้งแล้ว | เป้าหมายจริง `m2audit/magento2` เป็น sparse git checkout (มี `app/code`, `lib` ไม่มี `vendor/`, ไม่มี `app/etc/env.php`, ไม่มี `bin/`) → คำสั่ง `php bin/magento ...` ในเฟส 5 ใช้ไม่ได้ทันที | เพิ่ม step 0 ในเฟส 5: `composer install` (ต้องได้ `bin/` + `vendor/`), สร้าง DB + `setup:install`, แล้วตามด้วย sequence deploy เดิม; ยืนยัน PHP `~8.3\|\|~8.4\|\|~8.5` ตาม composer.json ของ branch |
| H7 | High | `dist/` ของ Vite อยู่ใน `view/adminhtml/web/` และ theme `web/` แล้ว production serve ยังไง | ยืนยันจาก `app/code/Magento/Deploy/Source/Modules.php` + `Files.php`: `setup:static-content:deploy` **copy ทุกไฟล์ใต้ `view/<area>/web/**` ของ module ที่ enable (และ theme)** ไปอยู่ใต้ `pub/static/` (ไฟล์โมดูล: `<area>/<locale>/<Vendor_Module>/...` - ไม่มี segment theme เพราะ `Modules.php` ส่ง `theme => null`; ไฟล์ธีม: `<area>/<theme>/<locale>/...`) ไม่มี whitelist นามสกุล → `admin-app.js/css`, `storefront.js/css` รอด; แต่ **URL ตรงเข้า `app/code/...` พังแน่** เพราะ nginx `root pub/` + deny ทั้ง `.phtml/.php` → ห้าม hardcode path จริง, ต้องอ้างผ่าน layout XML (`Bakery_Storefront::dist/...`, theme `dist/...`) เท่านั้นตามสเปก และ production ต้องรัน deploy ทุกครั้งหลัง build (dev mode มี on-demand publisher ไม่ต้อง deploy แต่ช้า) | คงสเปก + เพิ่ม note ในเฟส 5: ทุกครั้งหลัง `npm run build` บน production ให้รัน `setup:static-content:deploy -f` (หรือ publish ให้ CI ทำสองขั้นนี้เป็น step เดียว); ถ้าใช้ Varnish ให้ flush ทั้ง `page_cache` + `full_page` ตามปกติ |
| M1 | Medium | ปิด Preflight แล้วคิดว่าจบ (เฟส 1) | Tailwind v4 ใส่ utilities ใน `@layer` → ตาม CSS layer rule, **unlayered CSS ชนะ layered เสมอ** ทุกกรณี specificity/order (verify ใน Chromium) → utility ไป **ทับสไตล์ Magento ไม่เข้า** ไม่ใช่ Magento แพ้; ชื่อคลาสชนตรง ๆ กับของเดิม: `.container`, `.hidden`, `.flex`, `.grid`, `.block`, `.relative`, `.table`, `.truncate` (v4 ยังไม่มี prefix default; `.container` ยังมีอยู่) | นโยบายชัด: utility ใช้ **เฉพาะในเทมเพลต/ส่วนที่เราสร้างเอง** ไม่ใช้ override element ของ Magento; ถ้าต้อง force จริงใช้ `!` suffix (important); ทางเลือกปลอดภัยสุดคือใส่ `prefix(bk)` บน `@import` ทั้งสองบรรทัดที่ storefront ใช้ (`theme.css` และ `utilities.css` - ตัวกำหนดชื่อ utility คือบน `utilities.css`) แล้ว markup ทุกตัวใน `.phtml` เปลี่ยนตาม (ตัดสินก่อนเริ่มเฟส 1 แล้ว fix `@source` ด้วย) |
| M2 | Medium | กลัว Alpine ชน RequireJS/Knockout (คำถาม audit) | ยืนยันจาก artifact จริง: `alpinejs/dist/cdn` เป็น plain IIFE ไม่มี AMD `define` และใช้ **MutationObserver** init DOM ที่เพิ่มทีหลังอัตโนมัติ → **ไม่ต้องมี `contentUpdated` shim, ไม่ชน RequireJS**; จุดเสี่ยงจริงคือ scope: อย่าใส่ `x-data` ในโซนที่ Knockout re-render (mini-cart) และควรให้ storefront bundle โหลดแบบ `defer` ตามที่สเปกเขียน (ตรวจตอน deploy ว่า attribute ติดจริงใน HTML ที่ render ออกมา) | ปิดข้อกังวลนี้ใน checklist + ห้ามใช้ Alpine ใน checkout block ของ Magento เด็ดขาด |
| M3 | Medium | สเปกยังไม่ครบ workflow ธุรกิจเครื่องจักร: ขอใบเสนอราคา (B2B/RFQ), ดาวน์โหลด spec sheet PDF, สถานะสต็อก/Pre-order เครื่องใหญ่, แจ้งเตือนแอดมินเมื่อมี contact form | เครื่องจักรราคาสูงลูกค้าต้องการใบเสนอราคาและการรับประกันเชิงพาณิชย์เป็นหลัก; Contact form ของ Magento มี email ไป store recipient ตาม config เดิม | เพิ่ม backlog ในเฟส 4: (1) ปุ่ม "ขอใบเสนอราคา" (pre-fill `contact` form หรือ quote ของ Magento - ใช้ native quote ได้) (2) attribute `spec_sheet_pdf` (File) แสดงลิงก์ดาวน์โหลดในหน้าสินค้า (3) คง native `Magento_CatalogInventory` (backorder/pre-order ผ่าน stock status เดิม ไม่ต้อง custom) (4) ตั้ง `contact/email_recipient_*` ให้ชัดในเฟส 5 |
| M4 | Medium | ไม่ระบุ Varnish vs built-in ใน deploy flow | Varnish purge ส่งผ่าน header `X-Magento-Tags-Pattern` บatching ที่ **7680 bytes**; บล็อก ESI ถูก skip จากการรวม tags ในโหมด Varnish; VCL ตัด cache ได้เฉพาะ via ban/PURGE ตาม tag, URL ที่มี `X-Magento-Vary`...; ไม่มี `X-Magento-Cache-Identities` ใน CE 2.4 (เป็นของ Adobe Commerce/Fastly) - ถ้าเจอ audit ที่อ้าง header นี้ใน CE คือผิด | ระบุในเฟส 5: ถ้าใช้ Varnish (core มี VCL ให้ 4-7 แต่ path `varnish4`/`varnish5` ถูกทำเครื่องหมาย @deprecated (EOL) ใน code แล้ว → ใช้ 6/7) ให้ทดสอบ PURGE ผ่าน `clean_cache_by_tags` หลัง save จริงตาม checklist, อย่าพึ่ง "รอ TTL" |
| M5 | Medium | ความรู้ CSP ที่ผิดแต่เชื่อต่อ ๆ กันมา: "3 modes p1/p2/enforce/restrict", `csp_whitelist.xml` แบบ `<allow>`, type `nonce` | Core มี **2 states: report_only(1) / restrict(0)** ตั้ง per area และ **per full action name** (`csp/mode/{area}_{fullActionName}/report_only`); ใน XML ใช้ `<value id type="host|hash">` เท่านั้น (nonce เป็น runtime ไม่ใส่ใน whitelist); ค่า default ที่ enforce จริงใน OSS code: `storefront_checkout_index_index`, `storefront_multishipping_checkout_billing`, `admin_sales_order_create_index` (inline=0 ทั้งสาม) | แก้ความเข้าใจในทีม + ถ้าต้องการ whitelist เพิ่ม (เช่น Google Maps iframe ในหน้า Contact!) ใช้ `csp_whitelist.xml` `<policy id="frame-src">` host maps.google.com **จำเป็นจริง** ไม่งั้น `<iframe>` แผนที่โดนบล็อกในบาง config |
| M6 | Medium | State ของ Zustand หายเมื่อ POST แล้ว PHP redirect กลับ (error) | Standard form POST = full reload; ถ้า save ล้ม (validation, ขนาดไฟล์เกิน) ข้อมูลที่พิมพ์ไว้หายทั้งหน้า → UX แย่ + เสี่ยง admin กรอกใหม่แล้วผิดซ้ำ | เพิ่ม mechanism เดียวที่ cheap และ CSP-safe: `sessionStorage` key `bakery.admin.{pageType}.{postId}` เขียนทุก debounce 500ms, ลบตอน save สำเร็จ (หลัง redirect ตรวจ flash message จาก messageManager) + ฝั่ง PHP เก็บ raw payload ใน `AdminSession` (`_getSession()->setData('bakery_failed_payload',...)`) แล้วให้ `AdminApp` ViewModel ฝังกลับใน props เมื่อ session มี payload ที่ยังไม่ commit; error path ของ Save ต้อง redirect back พร้อม `$this->messageManager->addErrorMessage()` ชัด ๆ |
| M7 | Medium | draft (`status=0`) ที่ `/blog/{url_key}` โดยตรง | ถ้า router/view ไม่เช็ค status = บทความร่างเข้าถึงได้ทาง URL และ **index ติด Google** | Router + `Blog/View` controller: ถ้า `status != 1` → forward 404 (หรือ 301 เฉพาะกรณีเผยแพร่แล้ว) และ `BlogItemProvider` filter status=1 อยู่แล้วตามสเปก - คงไว้ |

---

## 2. Patch แยกตามไฟล์ (พร้อมวางต่อท้ายไฟล์เดิม)

แพตช์เหล่านี้เขียนต่อจาก style เดิมของสเปก (Tailwind v4 CSS-first, ปิด Preflight, `.bakery-admin-wrapper`, dual bundle ไม่ hash) ทุก snippet ผ่านการเทียบกับ source 2.4-develop แล้ว

### 2.1 ต่อท้าย `00-MASTER-PROMPT.md`

```markdown
---

## ข้อบังคับเพิ่มเติมจาก Audit (v4.1)
1. **Vite ต้อง build แยก 2 รอบ** (admin entry เดี่ยว / storefront entry เดี่ยว, format `iife`)
   เพราะ Magento โหลดด้วย classic `<script>` และ rollup ไม่ออก IIFE จาก multi-input build
2. **ทุก inline script ใน `.phtml`** (รวม `window.__BAKERY_ADMIN__` และ JSON-LD)
   ต้อง render ผ่าน `$secureRenderer->renderTag()` เพื่อให้ได้ nonce อัตโนมัติเมื่อ CSP เป็น restrict
3. **Block ทุกตัวที่อ่าน `bakery_*` ต้อง implement `IdentityInterface`** (ไม่ใช่แค่ Model)
   และ grid ที่ดึงสินค้าจาก SKU ต้องแนบ identity `catalog_product_{id}` ทุกตัวที่แสดง
4. **GraphQL policy ของโปรเจกต์:** ใช้ Magento native GraphQL (area `graphql`) เฉพาะ read ฝั่ง storefront
   ห้ามพึ่ง admin session กับ `/graphql` (ถูก disable ไว้ในตัว core); ถ้าต้องมี API เขียน/อ่านจากภายนอก
   ให้ทำ custom schema ที่ `etc/schema.graphqls` (wiring ใน `etc/graphql/di.xml`) + Bearer admin token เท่านั้น (ไม่ใช้ REST/webapi)
5. **SEO URL ภาษาไทย:** Custom Router ต้อง `rawurldecode()` + NFC-normalize ก่อนเทียบ url_key
6. ห้ามใช้ utility ของ Tailwind override element ที่ Magento ควบคุม (layered CSS แพ้ unlayered เสมอ)
```

### 2.2 ต่อท้าย `01-BUILD-PIPELINE-AND-THEME.md`

````markdown
---

## 3. Patch เฟส 1 (จาก Audit C1/M1): แยก Build เป็น 2 Config

`vite.config.ts` เดิมใช้ 2 inputs → ได้ ESM ที่ Magento โหลดไม่ได้ ให้เปลี่ยนเป็น:

### `_build/vite.admin.config.ts`
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';
import path from 'path';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  build: {
    outDir: path.resolve(__dirname, '..'),
    emptyOutDir: false,
    rollupOptions: {
      input: path.resolve(__dirname, 'src/admin/main.tsx'),
      output: {
        format: 'iife',
        name: 'BakeryAdmin',
        entryFileNames: 'app/code/Bakery/Storefront/view/adminhtml/web/dist/admin-app.js',
        assetFileNames: 'app/code/Bakery/Storefront/view/adminhtml/web/dist/admin-app.[ext]',
      },
    },
  },
});
```

### `_build/vite.frontend.config.ts`
```typescript
import { defineConfig } from 'vite';
import tailwindcss from '@tailwindcss/vite';
import path from 'path';

export default defineConfig({
  plugins: [tailwindcss()],
  build: {
    outDir: path.resolve(__dirname, '..'),
    emptyOutDir: false,
    rollupOptions: {
      input: path.resolve(__dirname, 'src/frontend/storefront.ts'),
      output: {
        format: 'iife',
        name: 'BakeryStorefront',
        entryFileNames: 'app/design/frontend/Bakery/default/web/dist/storefront.js',
        assetFileNames: 'app/design/frontend/Bakery/default/web/dist/storefront.[ext]',
      },
    },
  },
});
```

### `_build/package.json` (แก้ scripts)
```json
"scripts": {
  "dev:admin": "vite build --watch --config vite.admin.config.ts",
  "dev:frontend": "vite build --watch --config vite.frontend.config.ts",
  "build": "tsc --noEmit && vite build --config vite.admin.config.ts && vite build --config vite.frontend.config.ts"
}
```

**หมายเหตุ:** ชื่อไฟล์ output คง contract เดิม (ไม่ hash, สองโฟลเดอร์แยกกัน) → layout XML ไม่แก้
และ CSS ของ storefront ยังคง pattern `theme.css + utilities.css` (ไม่โหลด `preflight`) เหมือนส่วน `_build/src/frontend/storefront.css` เดิม
ถ้าต้องการกันชื่อคลาสชน (`.container`, `.hidden`, `.table`, ...) ให้ใส่ `prefix(bk)` บน `@import` ทั้งสองบรรทัดของ storefront
(`@import "tailwindcss/theme.css" layer(theme) prefix(bk);` และ `@import "tailwindcss/utilities.css" layer(utilities) prefix(bk);`
— ตัวกำหนดชื่อ utility คือ `prefix()` บน utilities.css) แล้ว markup ทุกไฟล์ `.phtml` ใช้ `bk:` -
ตัดสินใจก่อนเริ่มเฟส 4 เพราะมีผลทุก template
````

### 2.3 ต่อท้าย `02-DATABASE-AND-MODELS.md`

````markdown
---

## 6. Patch เฟส 2 (จาก Audit C4/M7/H4)

### 6.1 `Controller/Router.php` - รองรับ Thai URL
```php
// getPathInfo() ของ Magento 2.4 คืนค่าที่ ยัง percent-encoded (ไม่ได้ decode)
// ดู lib/internal/Magento/Framework/App/Request/Http.php + PathInfo.php
$path = (string)$request->getPathInfo();          // เช่น /blog/%E0%B8%AA%E0%B8%A7...
$path = '/' . trim($path, '/');
$decoded = rawurldecode($path);                    // rawurldecode เท่านั้น (ไม่เปลี่ยน '+' เป็น space)
$normalized = \Normalizer::normalize($decoded, \Normalizer::FORM_C); // intl บังคับเปิดใน php.ini
// เทียบ $normalized กับ url_key ใน DB (คอลัมน์ต้อง charset utf8mb4 + collation unicode)
```
- `url_key` ที่ save ต้อง normalize NFC + `rawurlencode` เป็นราย segment ก่อน emit ออก template
- บทความ `status = 0` ที่เข้า URL ตรง → Router คืน 404 (อย่า render draft ให้ Google)
- เก็บ `url_key` เป็น `varchar(255) CHARACTER SET utf8mb4` (schema เดิมใช้ varchar ปกติของ Magento ซึ่ง
  เป็น utf8mb4 อยู่แล้ว - คงได้ แต่ตรวจ collation ตอน setup)

### 6.2 Block Identity + GraphQL schema (โครงร่าง)
- Model ทั้งสองคง `IdentityInterface` ไว้ ใช้ฝั่ง invalidation (`Magento\Framework\App\Cache\Tag\Strategy\Factory` ผ่าน event `clean_cache_by_tags`)
- **ทุก Block ที่ render ต้อง implement `Magento\Framework\DataObject\IdentityInterface`** ด้วยตัวเอง
  (ดู LayoutPlugin ของ `Magento_PageCache`) โดยคืน identity ให้ตรงกับ Model
- ถ้า expose ผ่าน GraphQL: `app/code/Bakery/Storefront/etc/schema.graphqls`
  (core 2.4 ทั้งหมดวาง schema ไว้ที่ `etc/schema.graphqls` — `GraphQlReader` scan เฉพาะ `etc/` ไม่ใช่ `etc/graphql/`
  ซึ่งใช้วาง `di.xml` เฉพาะ area)
  + resolver implement `Magento\Framework\GraphQl\Query\Resolver\IdentityInterface`
  (คนละ interface กับ DataObject - ต้องมีทั้งสองถ้าอยากให้ล้างทั้ง HTML และ GraphQL cache)
````

### 2.4 ต่อท้าย `03-ADMIN-REACT-SYSTEM.md`

````markdown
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
(`secureRenderer` ถูก inject เข้าทุก template เป็น block variable ของ `TemplateEngine\Php`
ผ่านทั้ง `app/etc/di.xml` และ `Magento/Csp/etc/di.xml`; ถ้า inline script ถูก restrict,
`Magento\Csp\Helper\InlineUtil::processTag()` จะใส่ nonce ให้เอง)

### 6.2 กัน State หายเมื่อ save ล้ม
- Zustand: `useEffect` debounce 500ms เขียน snapshot ลง
  `sessionStorage['bakery.admin.' + pageType]`; ล้างเมื่อ server redirect กลับพร้อม success message
- PHP: Save controller ที่ validate fail → `$this->_getSession()->setData('bakery_failed_payload', $raw)`
  แล้ว redirect back; `AdminApp::getAppPropsJson()` ถ้ามี key นี้ให้ merge เป็น `data` + `hasError: true`
  React จะ restore + แสดง banner "กรุณาแก้ไขก่อนบันทึก"

### 6.3 Guard ขนาด payload
```php
if ($this->getRequest()->isPost() && $this->getRequest()->getPost() === []
    && (int)$this->getRequest()->getHeader('Content-Length') > 0) {
    // เกิน post_max_size -> $_POST/$_FILES ว่างทั้งก้อน
    $this->messageManager->addErrorMessage(__('File or form data exceeds the server upload limit.'));
    return $resultRedirect->setPath('*/*/edit', [...]);
}
```
เพิ่มในเฟส 5: ค่า php.ini ที่ต้องใช้จริง (`post_max_size >= 16M`, `upload_max_filesize >= 8M`,
`client_max_body_size` ฝั่ง nginx ให้อย่างน้อยเท่ากัน)

### 6.4 Image lifecycle
- React: preview ด้วย `URL.createObjectURL(file)` + revoke ตอนเปลี่ยน/Unmount
- Save controller: จำ path เก่า, upload ใหม่สำเร็จแล้วลบเก่า
  (`$media->delete('bakery/blog/' . $oldFile)` wrapped try/catch) และ validate
  ผ่าน `addValidateCallback` แบบ `Catalog/.../Gallery/Upload.php`
````

### 2.5 ต่อท้าย `04-STOREFRONT-SSR-PAGES.md`

```markdown
---

## 4. Patch เฟส 4 (จาก Audit C3/H5/M2/M3/M7)

### 4.1 Cache identity ครบวงจร
- ทุก block ที่ render เนื้อหา custom ต้อง implement `IdentityInterface` + override `getIdentities()` เอง
  (core ไม่มี attribute ชื่อ `cache_identity`; ที่ `LayoutPlugin` เก็บเข้า `X-Magento-Tags` คือ interface เท่านั้น - ดู Patch เฟส 2 ข้อ 6.3)
- **Featured Products (home) และ Related Equipment (blog view)** ที่คิวรีตาม SKU:
  ViewModel ต้องคืน `catalog_product_{entity_id}` เพิ่มใน `getIdentities()` ของ block
  (ราคา/สต็อกเปลี่ยน → หน้าล้างตัวเอง) แบบเดียวกับที่ `ListProduct::getIdentities()` ทำ
  (ของ core คือ `cat_c_p_{category_id}` + identity ของสินค้าทุกตัวใน collection)
- ถ้าใช้ Varnish: identity เดิมไป ban ผ่าน `X-Magento-Tags-Pattern` (batch ที่ 7680 bytes)
  — ไม่มี `X-Magento-Cache-Identities` ใน Community Edition อย่า config ตาม docs Enterprise/Fastly

### 4.2 SEO ครบ (เพิ่มใน `BlogSingleViewModel`/`PageViewModel`)
- Canonical tag ทุกหน้า custom (`blog/{url_key}` เดียวไม่มี slash ท้าย, ไม่มี query)
- `/blog` หน้า `p=N`: self-canonical (rel prev/next ถูก Google เลิกใช้ตั้งแต่ 2019 - ไม่ต้องใส่)
- OG tags (`og:title/og:description/og:image/og:url`, `og:type=article`) + `twitter:card=summary_large_image`
  (จำเป็นต่อ LINE/Facebook ซึ่งเป็นช่องทางหลักของร้าน)
- JSON-LD: `Article` (ตามเดิม) + **เพิ่ม `Product` schema หน้าที่อยู่ของ catalog/product เอง**
  เพราะ theme `Magento/blank` ไม่มีให้อยู่แล้ว; ทั้งหมด render ผ่าน secureRenderer (C2)
- `meta robots noindex` บน draft (M7) และหน้า filter ที่ไม่ถูก index

### 4.3 Alpine + เทมเพลตเดิม
- ไม่ต้อง shim RequireJS/`contentUpdated`: Alpine 3 ใช้ MutationObserver และ cdn/IIFE build ไม่ประกาศ AMD
  (verify จาก alpinejs 3.17 dist) - แต่ **ห้ามวาง `x-data` ในคอนเทนเนอร์ที่ Knockout re-render** (mini-cart)
- Policy Tailwind: utility เฉพาะ markup ของเรา; element ของ Magento ให้แต่งผ่าน wrapper ตามสเปกเดิม

### 4.4 ฟีเจอร์ธุรกิจที่ขาด (backlog ที่ต้อง decide)
1. ปุ่มขอใบเสนอราคา (RFQ) ที่หน้าสินค้า → pre-fill native contact form + hidden product info
2. attribute `spec_sheet_pdf` (type: File) + ลิงก์ดาวน์โหลดใน `specs_table.phtml`
3. Pre-order/Standalone เครื่องจักร: ใช้ native `cataloginventory_stock_status` (In Stock/Out/Backorder)
   + แจ้งวันรอ - ห้าม custom logic ทับ MSI/Checkout
4. หน้า Contact: ตั้ง `contact/email_recipient_name|email` (Stores > Configuration > Contact)
   + ยืนยันว่า email ออกได้จริงในเฟส 5
```

### 2.6 ต่อท้าย `05-DEPLOYMENT-AND-CHECKLIST.md`

````markdown
---

## 5. Patch เฟส 5 (จาก Audit H6/H7/M4/M5/H1)

### 5.0 Step 0 - เตรียมเครื่องให้ Magento รันได้จริงก่อน (checkout ปัจจุบันยังไม่มี vendor/bin)
```bash
cd magento2                      # source checkout ของ Magento 2.4-develop
composer install                 # ได้ vendor/ + bin/ (ต้องใช้ PHP 8.3-8.5 ตาม composer.json)
php bin/magento setup:install --base-url=... --db-host=... (หรือ import DB เดิม)
php bin/magento deploy:mode:set production   # ก่อน static-content:deploy ต้อง production mode
                                             # หรือใส่ -f ถ้ายัง dev
```

### 5.1 ลำดับ Build/Deploy ที่ถูกต้อง (CI/CD)
1. `_build`: `npm ci && npm run build` (สอง config ตาม Patch เฟส 1)
2. commit หรือ artifact ไฟล์ใน `.../view/adminhtml/web/dist/` และ `.../web/dist/`
3. `setup:upgrade` → `setup:di:compile` → `setup:static-content:deploy -f th_TH en_US` → `cache:flush`
   (ยืนยันจาก Deploy source: `view/<area>/web/**` ถูก copy ทั้งโฟลเดอร์ ไม่มี whitelist นามสกุล;
   ห้าม URL ตรงเข้า `app/code/.../web/dist` - nginx root คือ `pub/` และ deny `.phtml`; ไฟล์ต้องไป
   อยู่ใต้ `pub/static/` ผ่าน deploy เท่านั้น - โมดูล: `<area>/<locale>/<Vendor_Module>/...`, ธีม: `<area>/<theme>/<locale>/...`)

### 5.2 php.ini / nginx ที่ต้องตั้ง (คู่กับ H1)
- `post_max_size >= 16M`, `upload_max_filesize >= 8M`, ตรวจ `memory_limit`;
  nginx `client_max_body_size >= 16M` (default 1M!); `ext-intl` เปิดไว้ (Normalizer ข้อ 6.1)

### 5.3 CSP
- ถ้าจะเปิด `csp/mode/admin/report_only=0`: ทดสอบ 4 หน้า admin อีกครั้ง - inline ที่ผ่าน secureRenderer ต้องมี
  nonce ติดไปเอง; หน้า Contact (Google Maps iframe) ให้สร้าง `etc/csp_whitelist.xml`:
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
  (type ที่มีจริง: `host`, `hash` - ไม่มี `nonce` ใน whitelist เพราะ nonce เกิดตอน runtime)
- หน้าที่ถูก enforce ไว้แล้วโดย core: checkout (storefront), multishipping billing,
  admin sales/order/create - เทสต์ C2 ทั้งสามหน้าที่มี React mount ใกล้เคียง

### 5.4 Checklist เพิ่มเติม (ต่อยอดข้อ 4 เดิม)
- [ ] เปิด Console ฝั่ง admin ทุกเมนู: ไม่มี CSP violation ของ script `__BAKERY_ADMIN__`
- [ ] Save แล้วเปลี่ยนราคา/สต็อกสินค้าใน featured grid → หน้า Home/Blog อัปเดตเอง (identity C3)
- [ ] ทดสอบ url_key ภาษาไทย: เข้า `/blog/{slugไทย}` ผ่าน browser, curl (encoded), Googlebot - ได้ 200 (หรือ 301 ไป form เดียว) สม่ำเสมอ
- [ ] ทดสอบ payload เกิน post_max_size แล้วมี error message ไม่ blank
- [ ] draft ไม่ index + 404 เมื่อเข้า URL ตรง
- [ ] sitemap: ตั้ง cron `sitemap:generate` (default `sitemap/generate/enabled=0`) หรือ generate manual ตามรอบ
- [ ] Varnish (ถ้าใช้ 6/7): ยืนยัน PURGE ทำงานหลัง save ใน production จริง
- [ ] GraphQL: ถ้าเปิดให้ระบบอื่นใช้ - ทดสอบผ่าน `GET /graphql?query=...` พร้อม `Authorization: Bearer`
      ของ integration admin เท่านั้น (ห้ามใช้ cookie ของ admin)
````

---

## 3. หลักฐานอ้างอิง (ยืนยันจริงจากเครื่อง/ repo)

| ประเด็น | หลักฐาน |
|---|---|
| Vite default = ESM, `format \|\| "es"` | `node_modules/vite/dist/node/chunks/*.js` (probe จริง v5.4.21; v6 behavior เดียวกัน) + ทดสอบ classic `<script>` ใน Chromium: `Unexpected token 'export'` |
| rollup ห้าม IIFE/inlineDynamicImports ใน multi-input | run จริง: `Invalid value "iife" ... not supported for code-splitting builds` |
| Tailwind v4: ทุก utility เป็น `@layer`, unlayered ชนะเสมอ | compile จริงด้วย tailwindcss 4.3.5 + ทดสอบ Chromium (`layers.html`); `!important` พลิกผลลัพธ์ |
| `.container/.hidden/.table` ไม่มี prefix default; `prefix()` syntax | tailwindcss 4.3.5 emit `.container{width:100%...}` จริง; `@import "tailwindcss" prefix(tw)` → `.tw\:flex` |
| `@source` path ปลอม = เงียบ, purge_all utilities | probe: compile ผ่าน, CSS ผลลัพธ์ 127 bytes ไม่มี utility |
| Alpine ไม่ใช้ AMD + MutationObserver | alpinejs 3.17.6 dist: ไม่มี `define`; `startObservingMutations()` ใน `src/lifecycle.js`; คำว่า `contentUpdated` ไม่มีใน package |
| CSP modes/default/nonce | source `2.4-develop`: `Magento/Csp/etc/config.xml` (report_only=1 ทั้งสอง area), `Magento/Checkout/etc/config.xml` (restrict checkout + inline=0), `Sales/etc/config.xml` (admin order-create), `Csp/Helper/InlineUtil.php` (nonce script / sha256 style), `Csp/Model/Policy/FetchPolicy.php` (nonce ต่อเมื่อ inline ปิด) |
| CsrfValidator ทำอัตโนมัติทุก POST | `lib/internal/Magento/Framework/App/FrontController.php` + `app/etc/di.xml` (CsrfRequestValidator); `CsrfValidator.php` เช็คเฉพาะ area frontend/adminhtml |
| GraphQL เป็น area แยก + บล็อก session/CSRF | `GraphQl/etc/di.xml` (AreaList `graphql`), `etc/graphql/di.xml` (DisableSession plugin, TokenUserContext), `Framework/App/Http.php` (area by frontName); ไม่มี adminhtml graphql route ใน 45 โมดูล GraphQl (นับจาก checkout นี้) |
| FPC ใช้ `X-Magento-Tags`, block-only, built-in โถม tag `FPC` | `PageCache/Model/Layout/LayoutPlugin.php`, `PageCache/Model/Controller/Result/BuiltinPlugin.php` + `PageCache/Model/App/PageCachePlugin.php` (จุดที่โถม `FPC`), `PageCache/Model/Cache/Type.php` (`CACHE_TAG = 'FPC'`); grep `X-Magento-Cache-Identities` = 0 ใน CE |
| static deploy copy `view/<area>/web/**` ทั้งก้อน | `Deploy/Source/Modules.php` + `Framework/App/Utility/Files.php::getStaticPreProcessingFiles()`; nginx sample `root $MAGE_ROOT/pub` |
| admin upload ลง `pub/media` ผ่าน DirectoryList::MEDIA | `Catalog/Controller/Adminhtml/Product/Gallery/Upload.php`, `Framework/App/Filesystem/DirectoryList.php` |
| PHP limits | php.net: post_max_size default 8M → `$_POST`+`$_FILES` ว่าง; max_input_vars=1000 นับจำนวนตัวแปร; upload_max_filesize=2M |
| url_key ไทย + transliteration | `Catalog/Model/Product/Url.php` + `TranslitUrl` (regex `[^0-9a-z]` → ไทย = slug ว่าง); `getPathInfo()` raw-encoded (`Framework/App/Request/Http.php`) มี UrlRewrite `DbStorage` ตัวเดียวที่ decode |
| SEO pagination/prev-next, ld+json ไม่โดน CSP | unverified-in-env (อ้าง URL ทางการเท่านั้น): developers.google.com/search/blog/2019/03/pagination-evaluation, html.spec.whatwg.org (non-executable script type) |

**ข้อที่ยัง UNVERIFIED (ต้องเช็คในเครื่องจริงก่อนเชื่อ):**
- ผลตอบรับของ admin token กับ `/graphql` บน CE (โค้ด map token เป็น USER_TYPE_ADMIN ได้ แต่ไม่เคยทดสอบ end-to-end)
- `curl`/`wget` ถูกบล็อกใน env นี้ - ทุก claim หน้าเว็บ docs ทำจาก GitHub source แทน
