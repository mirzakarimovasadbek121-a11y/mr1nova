# MR NOVA
1. Yuklab oling: `git clone` yoki zip oching, papkaga kiring.
2. Rasmlar: `node scripts/fetch-images.mjs` (Node 18+). Topilmaganlarini `public/images/` ga qo'lda qo'ying (fayl nomi products.json dagi `image` bilan bir xil).
3. GitHub: github.com → New repository → `git init && git add . && git commit -m "init" && git remote add origin <URL> && git push -u origin main`
4. Vercel: vercel.com → GitHub bilan kiring → Add New Project → repo tanlang → Framework: Other → Deploy.
5. Telegram bot: Telegramda @BotFather → /newbot → token oling. Botga /start yozing. Chat ID: `https://api.telegram.org/bot<TOKEN>/getUpdates` ochib `chat.id` ni oling (guruh bo'lsa botni guruhga qo'shing, ID `-100...` bo'ladi).
6. Vercel → Project → Settings → Environment Variables: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` ni kiriting → Redeploy.
7. Test: saytda buyurtma bering. Yangilash: `git push` — Vercel o'zi deploy qiladi.
Mahsulotlarni qayta yaratish: `npm run build:data`.
