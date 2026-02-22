# DEPLOY CHECKLIST (SmarterASP.NET)

## Build
- [x] `npm run build` succeeded locally (exit code 0)

## Removed (do not upload)
- [x] `node_modules/` removed
- [x] `.git/` removed
- [x] `.next/cache/` removed

## Environment files
- [x] `.env` removed
- [x] `.env.local` removed
- [x] `.env.development` removed
- [x] `.env.production` removed

## Production files present
- [x] `.next/`
- [x] `public/`
- [x] `prisma/`
- [x] `app/`, `components/`, `lib/`, `styles/`
- [x] `package.json`, `package-lock.json`
- [x] `next.config.mjs`
- [x] `tsconfig.json`
- [x] `tailwind.config.ts`

## package.json
- [x] `scripts.start` is set to `next start`

## Upload target
- [ ] Upload project (including `.next/`) to SmarterASP.NET `wwwroot`
- [ ] Ensure production environment variables are configured in hosting panel (do not upload env files)
