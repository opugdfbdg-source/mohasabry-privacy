# MOHASABRY GRAM — سياسة الخصوصية

**الصفحة المنشورة:** https://mohasabry-privacy.aboelkasm28.workers.dev/

## الملفات
- `public/index.html` — الصفحة كاملة (HTML + CSS في ملف واحد، عربي RTL).
- `wrangler.toml` — إعداد Cloudflare Worker (static assets من مجلد `public`).

## النشر التلقائي
كل push على فرع `main` بيشغّل GitHub Actions (`.github/workflows/deploy.yml`) اللي بينفّذ
`npx wrangler deploy` على Cloudflare. مش محتاج أي خطوة يدوية.

نشر يدوي لو احتجت: `npx wrangler deploy`

آخر تحديث: 10 ديسمبر 2026 — الإصدار 1.0
