# Environment Setup Guide

## 🔐 Environment Variables Yapılandırması

Bu proje güvenli environment yönetimi kullanır.

## 📁 Dosya Yapısı

```
/app/
├── .env.example          # Repo'da - boş şablon (commitlenir)
├── .env.local.template   # Repo'da - dolu örnek (commitlenir)
├── .env                  # Local'de - gerçek değerler (GİTİGNORE'DA!)
├── backend/.env          # EmergentAgent deployment (gitignore'da)
└── frontend/.env         # EmergentAgent deployment (gitignore'da)
```

## 🚀 Quick Start

### 1. Local Development için .env oluştur

```bash
# .env.example'dan kopyala
cp .env.example .env

# Veya .env.local.template'den kopyala
cp .env.local.template .env
```

### 2. Gerçek değerleri doldur

`.env` dosyasını düzenle:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
VITE_APP_NAME="Multimodal AI Chat"
VITE_APP_VERSION="1.0.0"
VITE_GOOGLE_CLIENT_ID=your-google-client-id  # Opsiyonel
```

### 3. Supabase Edge Function Secret'ı ayarla

```bash
# GEMINI_API_KEY Edge Function'da kullanılır
supabase secrets set GEMINI_API_KEY=your_gemini_api_key
```

## 🔒 Güvenlik Kuralları

### ✅ YAPILACAKLAR

- `.env.example` repo'ya commitlenir (boş değerlerle)
- `.env.local.template` repo'ya commitlenir (örnek değerlerle)
- Local development için `.env` oluştur
- Supabase secrets Edge Function'da kullan

### ❌ YAPILMAYACAKLAR

- ❌ `.env` dosyasını asla commitleme
- ❌ API key'leri kod içine hardcode etme
- ❌ Fallback API key kullanma
- ❌ Frontend'de Edge Function secret'larını kullanma

## 🌍 Environment Ayrımı

### Frontend (React + Vite)

```typescript
// ✅ DOĞRU
const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY

// ❌ YANLIŞ - Edge Function secret'ı frontend'de kullanma
const geminiKey = import.meta.env.VITE_GEMINI_API_KEY  // HAYIR!
```

### Edge Function (Deno)

```typescript
// ✅ DOĞRU - Supabase secrets'tan al
const GEMINI_API_KEY = Deno.env.get('GEMINI_API_KEY')

// ❌ YANLIŞ - Hardcode etme
const GEMINI_API_KEY = 'sk-xxx...'  // ASLA!
```

## 📦 Deployment

### Vercel / Netlify

Environment variables'ı dashboard'dan ekle:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_APP_NAME`
- `VITE_APP_VERSION`

### Supabase Edge Functions

```bash
supabase secrets set GEMINI_API_KEY=your_key
supabase functions deploy chat_stream
```

## ✅ Doğrulama

```bash
# Build test
yarn build

# Development test
yarn dev
```

## 🆘 Troubleshooting

### "Missing Supabase environment variables" hatası

`.env` dosyasını oluşturdun mu?
```bash
cp .env.example .env
# Sonra gerçek değerleri doldur
```

### Edge Function "GEMINI_API_KEY not set" hatası

```bash
supabase secrets set GEMINI_API_KEY=your_actual_key
```

### Build hatası

```bash
# Dependencies'i yeniden yükle
yarn install
yarn build
```

## 📚 Daha Fazla Bilgi

- [Vite Environment Variables](https://vitejs.dev/guide/env-and-mode.html)
- [Supabase Edge Function Secrets](https://supabase.com/docs/guides/functions/secrets)
- [Security Best Practices](https://owasp.org/www-community/vulnerabilities/)
