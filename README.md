# Ajanda APK

## 1) Eşitleme sunucusu (Supabase, ücretsiz)
1. supabase.com'da bir proje aç.
2. Authentication → Providers → Email: "Confirm email" seçeneğini kapat (kolay kayıt için).
3. SQL Editor'da çalıştır:

    create table state(user_id uuid primary key default auth.uid(), data jsonb not null, updated_at timestamptz default now());
    alter table state enable row level security;
    create policy "own" on state for all using (auth.uid()=user_id) with check (auth.uid()=user_id);
    grant all on table state to authenticated;

4. Project Settings → API: "Project URL" ve "anon public" anahtarını not al.

Not: `state` tablosuna authenticated rolüne yetki vermezsen REST 403 döner, o yüzden 4. satırdaki grant şart.

## 2) APK'yı derle
1. Bu klasörü yeni bir GitHub deposuna yükle. Dosya adlarına dikkat:
   - `.gitignore` (başında nokta var)
   - `.github/workflows/apk.yml`
   Ekli dosyalarda `file.gitignore` / `file.github/...` yazıyorsa başındaki `file.` önekini kaldır, yoksa Actions işi görünmez.
2. Depoda Actions → "APK derle" → Run workflow. ~5 dk sonra çıkan "ajanda-apk" dosyasını indir, zip'ten app-debug.apk'yı çıkar.
3. Telefona at, aç, "bilinmeyen kaynaklardan kuruluma" izin ver, kur.

## 3) Telefonda
Ayarlar sekmesine URL, anahtar, e-posta, şifre gir → "Hesap aç". Diğer cihazda aynı hesapla "Giriş yap". Bildirim iznini ve "Alarm izinlerini aç" ile tam zamanlı alarmı ver.
Not: Telefon yeniden başlatılınca bir kez uygulamayı aç (yerel alarmlar yeniden kurulur).
