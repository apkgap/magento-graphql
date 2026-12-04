# เฟส 1: Single Node.js Build Pipeline & Custom Storefront Theme

## คำสั่งสำหรับ AI Coding Agent
จงสร้างโปรเจกต์ Build Pipeline ด้วย Vite + TypeScript + React + Zustand + Tailwind CSS v4 ไว้ที่โฟลเดอร์ `_build/` เพียงที่เดียว และสร้างโครงสร้าง Custom Theme `Bakery/default` ที่สืบทอดมาจาก `Magento/blank` โดย **ปิด Tailwind Preflight (CSS Reset) ฝั่ง Storefront** เพื่อไม่ให้ทับ CSS เดิมของหน้าสินค้า ตะกร้า และ Checkout

---

## 1. ไฟล์ใน `_build/`

### `_build/package.json`
```json
{
  "name": "bakery-magento-build",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite build --watch",
    "build": "tsc --noEmit && vite build"
  },
  "dependencies": {
    "alpinejs": "^3.14.8",
    "lucide-react": "^0.475.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "zustand": "^5.0.3"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.0.9",
    "@types/node": "^22.13.5",
    "@types/react": "^19.0.10",
    "@types/react-dom": "^19.0.4",
    "tailwindcss": "^4.0.9",
    "typescript": "^5.7.3",
    "vite": "^6.2.0"
  }
}
```

### `_build/tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["DOM", "DOM.Iterable", "ES2022"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": false,
    "noUnusedParameters": false
  },
  "include": ["src"]
}
```

### `_build/vite.config.ts`
**ข้อกำหนดสำคัญ:**
- ต้องแยกไฟล์ JS และ CSS ของฝั่ง `admin` และ `frontend` ออกจากกันอย่างเด็ดขาด
- ห้ามใส่ Hash ต่อท้ายชื่อไฟล์ (`admin-app.js`, `admin-app.css`, `storefront.js`, `storefront.css`) เพื่อให้ Layout XML ของ Magento อ้างอิงชื่อไฟล์คงที่ได้ตลอด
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
    cssCodeSplit: true,
    rollupOptions: {
      input: {
        'admin-app': path.resolve(__dirname, 'src/admin/main.tsx'),
        'storefront': path.resolve(__dirname, 'src/frontend/storefront.ts'),
      },
      output: {
        entryFileNames: (chunkInfo) => {
          if (chunkInfo.name === 'admin-app') {
            return 'app/code/Bakery/Storefront/view/adminhtml/web/dist/admin-app.js';
          }
          return 'app/design/frontend/Bakery/default/web/dist/storefront.js';
        },
        chunkFileNames: 'app/code/Bakery/Storefront/view/adminhtml/web/dist/chunks/[name].js',
        assetFileNames: (assetInfo) => {
          const name = assetInfo.name || '';
          if (name.includes('admin')) {
            return 'app/code/Bakery/Storefront/view/adminhtml/web/dist/admin-app.[ext]';
          }
          return 'app/design/frontend/Bakery/default/web/dist/storefront.[ext]';
        },
      },
    },
  },
});
```

### `_build/src/admin/admin.css`
ป้องกัน Tailwind CSS ของ Admin ไปตีกับ CSS เดิมของ Magento Admin Sidebar/Header โดยใช้ `@source` ระบุเฉพาะโฟลเดอร์ `src/admin` และครอบด้วย `.bakery-admin-wrapper`
```css
@import "tailwindcss" source("./");

.bakery-admin-wrapper {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  color: #1f2937;
}
```

### `_build/src/frontend/storefront.css`
**ข้อกำหนดสำคัญมาก:** ปิด Preflight (`preflight.css`) ของ Tailwind v4 โดยโหลดเฉพาะ `theme.css` และ `utilities.css` เพื่อไม่ให้ไปล้างสไตล์ปุ่ม (`<button>`), ช่องกรอกฟอร์ม (`<input>`), และ Layout เดิมของ Magento ในหน้า Checkout / My Account / Product Options
```css
@layer theme, base, components, utilities;
@import "tailwindcss/theme.css" layer(theme);
@import "tailwindcss/utilities.css" layer(utilities);

@source "../../../app/code/Bakery/Storefront/view/frontend/templates/**/*.phtml";
@source "../../../app/design/frontend/Bakery/default/**/*.phtml";
```

### `_build/src/frontend/storefront.ts`
```typescript
import './storefront.css';
import Alpine from 'alpinejs';

declare global {
  interface Window {
    Alpine: typeof Alpine;
  }
}

window.Alpine = Alpine;
Alpine.start();
```

---

## 2. ไฟล์โครงสร้าง Custom Storefront Theme (`app/design/frontend/Bakery/default/`)

### `app/design/frontend/Bakery/default/registration.php`
```php
<?php
use Magento\Framework\Component\ComponentRegistrar;

ComponentRegistrar::register(
    ComponentRegistrar::THEME,
    'frontend/Bakery/default',
    __DIR__
);
```

### `app/design/frontend/Bakery/default/theme.xml`
```xml
<theme xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:noNamespaceSchemaLocation="urn:magento:framework:Config/etc/theme.xsd">
    <title>Bakery Equipment Storefront Theme</title>
    <parent>Magento/blank</parent>
</theme>
```

### `app/design/frontend/Bakery/default/Magento_Theme/layout/default.xml`
โหลด `dist/storefront.css` และ `dist/storefront.js` เข้าทุกหน้าของ Storefront ควบคู่กับ CSS/JS เดิมของ `Magento/blank`
```xml
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <head>
        <css src="dist/storefront.css"/>
        <script src="dist/storefront.js" defer="defer"/>
    </head>
    <body>
        <referenceBlock name="report.bugs" remove="true"/>
    </body>
</page>
```

---

## 3. Patch เฟส 1 (จาก Audit C1/M1): แยก Build เป็น 2 Config

`vite.config.ts` เดิมใช้ 2 inputs → ได้ ESM ที่ Magento โหลดไม่ได้ (classic `<script>` + ES output = `Unexpected token 'export'`)
ให้เปลี่ยนเป็น 2 config entry เดี่ยวต่อรอบ build:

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

### `_build/package.json` (แก้เฉพาะ scripts)
```json
"scripts": {
  "dev:admin": "vite build --watch --config vite.admin.config.ts",
  "dev:frontend": "vite build --watch --config vite.frontend.config.ts",
  "build": "tsc --noEmit && vite build --config vite.admin.config.ts && vite build --config vite.frontend.config.ts"
}
```

**หมายเหตุ:**
- ชื่อไฟล์ output คง contract เดิม (ไม่ hash, สองโฟลเดอร์แยกกัน) → layout XML ทุกไฟล์ไม่ต้องแก้
- CSS storefront ยังคง pattern `theme.css + utilities.css` (ไม่โหลด preflight) ตามส่วน `_build/src/frontend/storefront.css` เดิม
- ระวัง `chunkFileNames` เดิมใช้ path `chunks/` - เมื่อ format เป็น iife จะไม่มี chunk แยก ตัวนี้ลบได้
- ถ้าต้องการกันชื่อคลาสชนกับของ Magento (`.container/.hidden/.table/.flex` ชนจริงและ layer แพ้ unlayered)
  ให้พิจารณาใส่ `prefix(bk)` บน `@import` ทั้งสองบรรทัดของ storefront
  (`@import "tailwindcss/theme.css" layer(theme) prefix(bk);` และ
  `@import "tailwindcss/utilities.css" layer(utilities) prefix(bk);` -
  ตัวที่กำหนดชื่อคลาส utility คือ `prefix()` บน utilities.css; ติดแค่บรรทัดเดียวไม่ครบ)
  ทุก utility ใน `.phtml` ต้องเขียน `bk:` ตาม - ต้องตัดสินใจก่อนเริ่มเฟส 4
