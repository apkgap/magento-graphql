# เฟส 2: โครงสร้างโมดูล Bakery_Storefront, Database Schema, Models & XML Sitemap

## คำสั่งสำหรับ AI Coding Agent
จงสร้างโมดูล `Bakery_Storefront` ใน `app/code/Bakery/Storefront/` พร้อมตารางฐานข้อมูล 2 ตาราง (`bakery_page_content` และ `bakery_blog_post`), Models ที่ Implement `IdentityInterface` สำหรับล้าง Full Page Cache อัตโนมัติ, Custom Router สำหรับ URL `/blog/{url_key}`, และ **เชื่อมต่อกับ Native XML Sitemap (`Magento_Sitemap`)**

---

## 1. ไฟล์ลงทะเบียนโมดูล (`registration.php` & `etc/module.xml`)

### `app/code/Bakery/Storefront/registration.php`
```php
<?php
use Magento\Framework\Component\ComponentRegistrar;

ComponentRegistrar::register(
    ComponentRegistrar::MODULE,
    'Bakery_Storefront',
    __DIR__
);
```

### `app/code/Bakery/Storefront/etc/module.xml`
ต้องระบุ `<module name="Magento_Sitemap"/>` ใน `<sequence>` เพื่อให้ `di.xml` สามารถ Inject ItemProvider เข้าไปใน `Magento\Sitemap\Model\ItemProvider\Composite` ได้อย่างถูกต้อง
```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
    <module name="Bakery_Storefront">
        <sequence>
            <module name="Magento_Backend"/>
            <module name="Magento_Catalog"/>
            <module name="Magento_Cms"/>
            <module name="Magento_Sitemap"/>
        </sequence>
    </module>
</config>
```

---

## 2. Database Schema (`etc/db_schema.xml`)

- **`bakery_page_content`:** เก็บข้อมูลหน้าคงที่ (`home`, `about`, `contact`) เป็น JSON Payload
- **`bakery_blog_post`:** เก็บบทความและสูตรทำขนม แยกคอลัมน์หลักสำหรับ Query/SEO และเก็บเนื้อหา Blocks เป็น JSON

```xml
<?xml version="1.0"?>
<schema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Setup/Declaration/Schema/etc/schema.xsd">

    <table name="bakery_page_content" resource="default" engine="innodb" comment="Bakery Custom Pages Content">
        <column xsi:type="int" name="entity_id" unsigned="true" nullable="false" identity="true" comment="Entity ID"/>
        <column xsi:type="varchar" name="page_code" nullable="false" length="50" comment="Page Identifier (home, about, contact)"/>
        <column xsi:type="mediumtext" name="content_json" nullable="true" comment="JSON Payload from React Admin"/>
        <column xsi:type="timestamp" name="updated_at" on_update="true" nullable="false" default="CURRENT_TIMESTAMP" comment="Updated At"/>
        <constraint xsi:type="primary" referenceId="PRIMARY">
            <column name="entity_id"/>
        </constraint>
        <constraint xsi:type="unique" referenceId="BAKERY_PAGE_CONTENT_PAGE_CODE">
            <column name="page_code"/>
        </constraint>
    </table>

    <table name="bakery_blog_post" resource="default" engine="innodb" comment="Bakery Blog and Recipes">
        <column xsi:type="int" name="post_id" unsigned="true" nullable="false" identity="true" comment="Post ID"/>
        <column xsi:type="varchar" name="title" nullable="false" length="255" comment="Post Title"/>
        <column xsi:type="varchar" name="url_key" nullable="false" length="255" comment="SEO URL Slug"/>
        <column xsi:type="varchar" name="category_label" nullable="true" length="100" comment="Category Label e.g. สูตรขนม, คู่มือเลือกซื้อ"/>
        <column xsi:type="varchar" name="featured_image" nullable="true" length="255" comment="Featured Image Path"/>
        <column xsi:type="text" name="excerpt" nullable="true" comment="Short Excerpt"/>
        <column xsi:type="mediumtext" name="content_json" nullable="true" comment="Structured Blocks JSON"/>
        <column xsi:type="varchar" name="related_skus" nullable="true" length="255" comment="Comma-separated SKUs"/>
        <column xsi:type="smallint" name="status" nullable="false" default="1" comment="1=Published, 0=Draft"/>
        <column xsi:type="timestamp" name="created_at" on_update="false" nullable="false" default="CURRENT_TIMESTAMP" comment="Created At"/>
        <column xsi:type="timestamp" name="updated_at" on_update="true" nullable="false" default="CURRENT_TIMESTAMP" comment="Updated At"/>
        <constraint xsi:type="primary" referenceId="PRIMARY">
            <column name="post_id"/>
        </constraint>
        <constraint xsi:type="unique" referenceId="BAKERY_BLOG_POST_URL_KEY">
            <column name="url_key"/>
        </constraint>
    </table>
</schema>
```

---

## 3. Models & Cache Invalidation (`IdentityInterface`)

**ข้อกำหนดสำคัญ:** ทั้ง `PageContent` และ `BlogPost` Model ต้อง Implement `Magento\Framework\DataObject\IdentityInterface` เพื่อให้เวลาแอดมินกด Save ใน React แล้ว Magento สั่งล้าง Full Page Cache (FPC) เฉพาะหน้านั้นอัตโนมัติ

- `Model/PageContent.php`: `CACHE_TAG = 'bakery_page'`, `getIdentities()` คืนค่า `[self::CACHE_TAG . '_' . $this->getData('page_code')]`
- `Model/BlogPost.php`: `CACHE_TAG = 'bakery_blog'`, `getIdentities()` คืนค่า `[self::CACHE_TAG . '_' . $this->getId(), self::CACHE_TAG . '_list']`

---

## 4. Routing & Custom SEO URL Router

### `etc/frontend/routes.xml`
กำหนด FrontName `bakery` และสร้าง Custom Router (`Controller/Router.php`) เพื่อ Map SEO URL ดังนี้:
- `/about-us` -> `bakery/page/about`
- `/contact-us` -> `bakery/page/contact`
- `/blog` -> `bakery/blog/index`
- `/blog/{url_key}` -> `bakery/blog/view` (ส่งพารามิเตอร์ `post_id` เข้า Request)

---

## 5. การเชื่อมต่อ Magento XML Sitemap (`Magento_Sitemap`)

ใช้กลไกมาตรฐานของ Magento 2.4 (`Magento\Sitemap\Model\ItemProvider\ItemProviderInterface`) เพื่อส่ง URL ของหน้า Custom ทั้งหมดเข้าไฟล์ `sitemap.xml` อัตโนมัติ

### `etc/di.xml`
ลงทะเบียนทั้ง Custom Router และ Sitemap ItemProviders 2 ตัว:
```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">

    <!-- 1. Custom Router สำหรับ /about-us, /contact-us, /blog, /blog/{url_key} -->
    <type name="Magento\Framework\App\RouterList">
        <arguments>
            <argument name="routerList" xsi:type="array">
                <item name="bakery_storefront" xsi:type="array">
                    <item name="class" xsi:type="string">Bakery\Storefront\Controller\Router</item>
                    <item name="disable" xsi:type="boolean">false</item>
                    <item name="sortOrder" xsi:type="string">60</item>
                </item>
            </argument>
        </arguments>
    </type>

    <!-- 2. เชื่อมข้อมูลหน้า Custom และบทความเข้า Native XML Sitemap ของ Magento -->
    <type name="Magento\Sitemap\Model\ItemProvider\Composite">
        <arguments>
            <argument name="itemProviders" xsi:type="array">
                <item name="bakeryPagesProvider" xsi:type="object">Bakery\Storefront\Model\Sitemap\PageItemProvider</item>
                <item name="bakeryBlogProvider" xsi:type="object">Bakery\Storefront\Model\Sitemap\BlogItemProvider</item>
            </argument>
        </arguments>
    </type>
</config>
```

### `Model/Sitemap/PageItemProvider.php`
Implement `Magento\Sitemap\Model\ItemProvider\ItemProviderInterface` เพื่อคืนค่า Array ของ `SitemapItemInterface` สำหรับหน้า:
- `about-us` (ดึง `updated_at` จากตาราง `bakery_page_content` ที่ `page_code = 'about'`, `priority = 0.7`, `changeFrequency = 'monthly'`)
- `contact-us` (ดึง `updated_at` จากตาราง `bakery_page_content` ที่ `page_code = 'contact'`, `priority = 0.7`, `changeFrequency = 'monthly'`)
- `blog` (หน้ารวมบทความ, `priority = 0.8`, `changeFrequency = 'daily'`)

### `Model/Sitemap/BlogItemProvider.php`
Implement `Magento\Sitemap\Model\ItemProvider\ItemProviderInterface` เพื่อ Query บทความจาก `BlogPost\Collection` เฉพาะรายการที่ **`status = 1` (Published)** และสร้าง `SitemapItemInterface` ผ่าน `SitemapItemInterfaceFactory`:
```php
<?php
declare(strict_types=1);

namespace Bakery\Storefront\Model\Sitemap;

use Magento\Framework\App\Config\ScopeConfigInterface;
use Magento\Sitemap\Model\ItemProvider\ItemProviderInterface;
use Magento\Sitemap\Model\SitemapItemInterfaceFactory;
use Magento\Store\Model\ScopeInterface;
use Bakery\Storefront\Model\ResourceModel\BlogPost\CollectionFactory;

class BlogItemProvider implements ItemProviderInterface
{
    public function __construct(
        private readonly CollectionFactory $collectionFactory,
        private readonly SitemapItemInterfaceFactory $itemFactory,
        private readonly ScopeConfigInterface $scopeConfig
    ) {}

    public function getItems($storeId): array
    {
        $collection = $this->collectionFactory->create();
        $collection->addFieldToFilter('status', 1);

        $changefreq = (string)($this->scopeConfig->getValue(
            'sitemap/bakery_blog/changefreq',
            ScopeInterface::SCOPE_STORE,
            $storeId
        ) ?: 'weekly');

        $priority = (string)($this->scopeConfig->getValue(
            'sitemap/bakery_blog/priority',
            ScopeInterface::SCOPE_STORE,
            $storeId
        ) ?: '0.8');

        $items = [];
        foreach ($collection as $post) {
            $items[] = $this->itemFactory->create([
                'url' => 'blog/' . ltrim((string)$post->getData('url_key'), '/'),
                'updatedAt' => $post->getData('updated_at'),
                'images' => $this->getPostImages($post),
                'priority' => $priority,
                'changeFrequency' => $changefreq,
            ]);
        }

        return $items;
    }

    private function getPostImages($post): ?\Magento\Framework\DataObject
    {
        $image = $post->getData('featured_image');
        if (!$image) {
            return null;
        }
        return new \Magento\Framework\DataObject([
            'collection' => [
                new \Magento\Framework\DataObject([
                    'url' => 'media/' . ltrim((string)$image, '/'),
                    'caption' => (string)$post->getData('title'),
                ])
            ],
            'title' => (string)$post->getData('title'),
        ]);
    }
}
```

### `etc/adminhtml/system.xml` และ `etc/config.xml` (ตั้งค่า Sitemap Priority/Frequency ในหลังบ้าน)
เพิ่ม Section ตั้งค่าใน `Stores > Configuration > Catalog > XML Sitemap` สำหรับกลุ่ม **Bakery Pages & Blog Options** เพื่อให้แอดมินปรับค่า `Frequency` และ `Priority` ของหน้า Custom และบทความในหน้าตั้งค่า Sitemap เดิมของ Magento ได้ทันที

---

## 6. Patch เฟส 2 (จาก Audit C4/M7/H4)

### 6.1 `Controller/Router.php` - รองรับ URL ภาษาไทย
`getPathInfo()` ของ Magento 2.4 คืนค่าที่ยัง **percent-encoded** (ยืนยันจาก
`lib/internal/Magento/Framework/App/Request/Http.php` + `PathInfo.php`; ตัวเดียวใน core
ที่ decode คือ `UrlRewrite` `DbStorage`) ดังนั้น:
```php
$path = trim((string)$request->getPathInfo(), '/');   // e.g. blog/%E0%B8%AA%E0%B8%A7...
$decoded = rawurldecode($path);   // ใช้ rawurldecode เท่านั้น ('+' ต้องไม่กลายเป็น space ใน path)
$path = \Normalizer::normalize($decoded, \Normalizer::FORM_C);  // ต้องมี ext-intl
// เทียบกับ url_key ที่ normalize แบบเดียวกันก่อนเก็บลง DB
```
- ทุก URL ที่ emit ออก template: `implode('/', array_map('rawurlencode', explode('/', $urlKey)))`
- ตรวจ `str_starts_with` ก่อน decode กันชน path อื่น และต้องไม่กลืน `/blog` หน้า list
- ถ้า url_key ไม่ match ใน DB: fall-through ให้ router ถัดไป (อย่าคืน 404 เอง นอกจาก prefix เป็น `blog/` แน่)

### 6.2 Draft ต้อง 404
- Router/`Blog/View` controller: ถ้า `status != 1` ให้ `forward` 404 (อย่า render draft ให้ Google เก็บ)
- `BlogItemProvider` filter `status = 1` ตามสเปกเดิม - คงไว้

### 6.3 Identity ครบสองชั้น (ดู Patch เฟส 4 ข้อ 4.1 ประกอบ)
- Model คง `IdentityInterface` (ใช้กับ `clean_cache_by_tags` ผ่าน
  `Magento\Framework\App\Cache\Tag\Strategy\Factory`)
- **ทุก Block ที่ render ข้อมูลสองตารางนี้ต้อง implement `Magento\Framework\DataObject\IdentityInterface` เองด้วย**
  เพราะ `Magento_PageCache` layout plugin scan ที่ block ไม่ใช่ model - ถ้า block ไม่มี identity,
  หน้าจะถูก cache ใต้ tag รวม `FPC` อย่างเดียว ล้างรายหน้าไม่ได้
- ถ้าจะ expose ข้อมูลให้ระบบนอกผ่าน API: ใช้ **Magento native GraphQL** (area `graphql`) ด้วย
  `etc/schema.graphqls` (ตำแหน่งที่ core ใช้อ่านจริง — `etc/graphql/` ใช้เฉพาะ `di.xml` per-area)
  + resolver ที่ implement
  `Magento\Framework\GraphQl\Query\Resolver\IdentityInterface` (คนละตัวกับ DataObject interface)
  - ห้ามใช้ REST/webapi และอย่าใช้ admin session กับ /graphql (core ปิด session/CSRF ใน area นี้;
    auth ทำผ่าน Bearer token จาก `POST /rest/V1/integration/admin/token` เท่านั้น)
