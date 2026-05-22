# Прокси auth API через Vercel

iPhone → `https://твой-домен` (Vercel, HTTPS) → `http://138.124.18.118:3001` (VPS)

Бот и PM2 остаются на VPS. Меняется только URL в `AuthConfig.h`.

## Деплой

```bash
cd vercel-proxy
npx vercel
npx vercel --prod
```

Или через сайт: Import Git repo, Root Directory = `vercel-proxy`.

## Свой домен

1. Vercel → Project → **Settings** → **Domains**
2. Добавь домен (например `api.твой-сайт.com`)
3. У регистратора DNS:
   - **CNAME** `api` → `cname.vercel-dns.com`
   - или A-записи как пишет Vercel

После проверки SSL будет автоматически.

## Проверка

```bash
curl https://ТВОЙ-ПРОЕКТ.vercel.app/health
curl https://api.твой-домен.com/health
```

Ответ как на VPS: `{"status":"ok",...}`

## iOS

В `cpp/auth/AuthConfig.h`:

```objc
#define API_URL @"https://api.твой-домен.com/api/auth"
```

или `https://твой-проект.vercel.app/api/auth`

Пересобери tweak (`make`).

## Если не работает

- VPS должен быть доступен **с интернета** (Vercel стучится на IP). Если IP закрыт файрволом для всех — открой 3001 хотя бы для внешних запросов.
- В `vercel.json` поменяй IP/порт, если сменишь сервер.
- Логи: Vercel → Deployments → Functions / Runtime Logs.
