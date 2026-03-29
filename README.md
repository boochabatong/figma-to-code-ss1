# Design System - Orange Brand Tokens

Design tokens ที่สร้างจาก Tailwind CSS scale พร้อมสี Brand เป็นสีส้ม

## ไฟล์ทั้งหมด

| ไฟล์ | คำอธิบาย |
|------|---------|
| `tokens.json` | Tokens Studio format — import เข้า Figma ได้โดยตรง |
| `tokens.css` | CSS Custom Properties สำหรับใช้ใน web |
| `tailwind.config.js` | Tailwind CSS config ที่ sync กับ tokens |

## วิธี Import เข้า Figma Variables

### วิธีที่ 1: ใช้ Tokens Studio Plugin (แนะนำ)

1. เปิด Figma แล้วไปที่ **Plugins → Tokens Studio for Figma**
2. เลือก **Load from file** หรือ **JSON**
3. import ไฟล์ `tokens.json`
4. กด **Create Variables** เพื่อสร้าง Figma Variables จาก tokens
5. เลือก collections ที่ต้องการ sync

### วิธีที่ 2: ใช้ Variables Import Plugin

1. เปิด Figma → **Plugins → Variables Import**
2. วาง JSON จากไฟล์ `tokens.json`
3. Map token types กับ Figma variable types

## โครงสร้าง Tokens

### Brand Colors (สีส้ม)

```
brand/color/primary/50  → #fff7ed (lightest)
brand/color/primary/500 → #f97316 (default)
brand/color/primary/950 → #431407 (darkest)
```

### Semantic Colors

- **bg/** — สีพื้นหลัง (default, subtle, muted, brand, etc.)
- **text/** — สีตัวอักษร (default, subtle, muted, brand, etc.)
- **border/** — สีเส้นขอบ (default, subtle, strong, brand, etc.)
- **interactive/** — สำหรับ interactive states (default, hover, active, focus, disabled)

### อื่นๆ

- **spacing** — 0 ถึง 96 (Tailwind scale: 4px base)
- **fontSize** — xs ถึง 9xl
- **fontWeight** — thin ถึง black
- **lineHeight** — none ถึง loose
- **borderRadius** — none ถึง full
- **boxShadow** — sm ถึง 2xl
- **opacity** — 0 ถึง 100

## ใช้งานใน Code

### CSS Variables

```css
@import './tokens.css';

.button-primary {
  background-color: var(--color-brand-500);
  color: var(--color-text-on-brand);
  border-radius: var(--radius-md);
  padding: var(--spacing-2) var(--spacing-4);
}

.button-primary:hover {
  background-color: var(--color-interactive-hover);
}
```

### Tailwind CSS

```html
<button class="bg-brand-500 text-white rounded-md px-4 py-2 hover:bg-brand-600">
  Click me
</button>
```
