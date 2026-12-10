# MOHASABRY GRAM — سياسة الخصوصية

**الصفحة المنشورة:** https://mohasabry-gram-privacy.pages.dev/

## الملفات
- `public/index.html` — الصفحة كاملة (HTML + CSS في ملف واحد، عربي RTL).

## النشر التلقائي
كل push على فرع `main` بيشغّل GitHub Actions (`.github/workflows/deploy.yml`) اللي بينشر
المجلد `public` على Cloudflare Pages باسم المشروع `mohasabry-gram-privacy`. مش محتاج أي خطوة يدوية.

نشر يدوي لو احتجت: `npx wrangler pages deploy public --project-name=mohasabry-gram-privacy`

آخر تحديث: 10 ديسمبر 2026 — الإصدار 1.1
