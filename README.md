# İlim Şehri — OAuth / Google doğrulama sitesi

Google OAuth consent screen için genel erişilebilir ana sayfa ve gizlilik politikası.

## Yayın URL’leri (GitHub Pages)

Repo: `yesilkaya/ilim-sehri-oauth` (veya sizin kullanıcı adınız)

- Ana sayfa: `https://yesilkaya.github.io/ilim-sehri-oauth/`
- Gizlilik: `https://yesilkaya.github.io/ilim-sehri-oauth/privacy.html`

## Kurulum

```bash
cd oauth-site
# logo.png ekleyin (İlim Şehri uygulaması ikonu, kare PNG önerilir)

# Yeni public repo + Pages
gh auth login   # gerekirse
gh repo create yesilkaya/ilim-sehri-oauth --public --source=. --remote=origin --push
# GitHub → Settings → Pages → Branch: main / root → Save
```

Alternatif (gh olmadan): github.com’da boş **public** repo oluşturup bu klasörü push edin, Pages’i `main` kökünden açın.

## Google Cloud Console

OAuth consent screen:

- App name: `İlim Şehri`
- Application home page: `https://yesilkaya.github.io/ilim-sehri-oauth/`
- Privacy policy: `https://yesilkaya.github.io/ilim-sehri-oauth/privacy.html`
- Logo: aynı `logo.png`

Search Console’da `yesilkaya.github.io` için URL öneki veya domain doğrulaması yapın (Pages yayını sonrası). Ardından 24 saat bekleyip verification’ı yeniden gönderin.
