# Build-va-deploy-ni-ikki-job-ga-ajratib-artifact-bilan-bog-lang
Quyida `deploy-frontend.yml` asosida **`build`** va **`deploy`** job'lariga ajratilgan, artifact orqali bog‘langan va talablarga mos tayyor workflow fayli keltirilgan. (Men sizning shaxsiy repozitoriyangizga bevosita `push` qila olmayman va Actions tabidagi haqiqiy run ekranini ko‘rsata olmayman — faylni repozitoriyga joylab `push` qilganingizdan so‘ng **Actions** tabida `build` yakunlanib, keyin `deploy` ishga tushishini ko‘rasiz.)

```yaml
name: Deploy Frontend

on:
  push:
    branches: ["main"]
    paths:
      - "frontend/**"
      - ".github/workflows/deploy-frontend.yml"
  workflow_dispatch:

concurrency:
  group: deploy-frontend-${{ github.ref }}
  cancel-in-progress: false

env:
  FRONTEND_DIR: frontend
  BUILD_DIR: frontend/dist
  ARTIFACT_NAME: frontend-dist
  REMOTE_DIR: /var/www/frontend

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies and build frontend
        working-directory: ${{ env.FRONTEND_DIR }}
        run: |
          set -euo pipefail
          npm ci
          npm run build

      - name: Verify build output is non-empty
        run: |
          set -euo pipefail
          if [ ! -d "$BUILD_DIR" ]; then
            echo "Error: build directory '$BUILD_DIR' does not exist" >&2
            exit 1
          fi
          if [ -z "$(find "$BUILD_DIR" -mindepth 1 -print -quit)" ]; then
            echo "Error: build directory '$BUILD_DIR' is empty" >&2
            exit 1
          fi
          echo "Verified build output in '$BUILD_DIR':"
          ls -la "$BUILD_DIR"

      - name: Upload frontend build artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: ${{ env.BUILD_DIR }}/
          if-no-files-found: error

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download frontend build artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: dist-artifact

      - name: Verify downloaded artifact is non-empty
        run: |
          set -euo pipefail
          if [ ! -d "dist-artifact" ] || [ -z "$(find dist-artifact -mindepth 1 -print -quit)" ]; then
            echo "Error: downloaded artifact 'dist-artifact' is empty" >&2
            exit 1
          fi

      - name: Deploy artifact over SSH and rsync
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USER: ${{ secrets.SSH_USER }}
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          REMOTE_DIR: ${{ env.REMOTE_DIR }}
        run: |
          set -euo pipefail

          KEY_FILE="$(mktemp)"
          trap 'rm -f "$KEY_FILE"' EXIT

          chmod 600 "$KEY_FILE"
          printf "%s\n" "$SSH_PRIVATE_KEY" > "$KEY_FILE"

          mkdir -p ~/.ssh
          chmod 700 ~/.ssh
          ssh-keyscan -H "$SSH_HOST" >> ~/.ssh/known_hosts

          rsync -avz --delete \
            -e "ssh -i $KEY_FILE -o IdentitiesOnly=yes -o BatchMode=yes" \
            dist-artifact/ "$SSH_USER@$SSH_HOST:$REMOTE_DIR/"

```

### Talablarning bajarilishi va Actions tabida tekshirish

* **Bir xil artifact nomi:** `build` step'ida `actions/upload-artifact@v4` `name: ${{ env.ARTIFACT_NAME }}` (`frontend-dist`) bilan yuklaydi, `deploy` job'idagi `actions/download-artifact@v4` esa aynan shu `name: ${{ env.ARTIFACT_NAME }}` (`frontend-dist`) nomi bilan tiklaydi. Agar loyihangiz build chiqishini `frontend/build` papkasiga chiqarsa, `BUILD_DIR` qiymatini `frontend/build` ga o‘zgartiring.
* **`needs: build`:** `deploy` job'ida `needs: build` ko‘rsatilgan; shuning uchun `build` muvaffaqiyatli tugamaguncha `deploy` ishga tushmaydi (`build` xato bersa, `deploy` `Skipped` bo‘ladi).
* **Verify qadami:** `BUILD_DIR` katalogi mavjudligini va ichida kamida bitta fayl yoki papka borligini tekshiradi (`find ... -mindepth 1 -print -quit` bo‘sh qaytsa, step `exit 1` bilan to‘xtaydi).
* **Actions tabida ko‘rish:** Faylni `.github/workflows/deploy-frontend.yml` sifatida saqlab `main` branchga `push` qiling. Repozitoriyning **Actions** tabida workflow run'ini ochganingizda avval `build` job bajariladi (ichida checkout, setup-node, npm ci, npm run build, verify va upload-artifact bosqichlari ko‘rinadi), u tugagach esa ketma-ket `deploy` job ishga tushadi.
* `rsync -avz --delete` ishlatishda eng katta xavf `--delete` bayrog‘i maqsad papkadagi (`$REMOTE_DIR`) artiq fayllarni o‘chirib tashlashida va noto‘g‘ri katalog yoki huquqlar tufayli kutilmagan o‘chirish yoki `permission denied` xatosi chiqishidadir. Quyida serverdagi papka huquqlarini sozlash va deploy'ni xavfsiz sinash tartibi keltirilgan.

1. **Maqsad katalog ($REMOTE_DIR) mavjudligi va huquqlarini tekshiring:** Serverda (SSH).
Deploy foydalanuvchisi (`SSH_USER`, masalan `deploy`) `$REMOTE_DIR` ichiga yozish va fayl o‘chirish huquqiga ega bo‘lishi kerak (chunki `--delete` fayllarni o‘chiradi):

```bash
sudo mkdir -p /var/www/frontend
sudo chown -R deploy:deploy /var/www/frontend
ls -ld /var/www/frontend

```

*Verification:* `ls -ld /var/www/frontend` natijasida katalog egasi `deploy` (yoki mos guruh/ruxsat) ko‘rinadi.


2. **Serverda rsync o‘rnatilganini va --delete o‘chiradigan fayllarni tekshiring:** Serverda (SSH).
`rsync` ikkala tomonda (runner va serverda) ham o‘rnatilgan bo‘lishi shart. Birinchi marta o‘chirishdan oldin nima o‘chishini `--dry-run` (`-n`) bilan ko‘rib oling:

```bash
which rsync
rsync -avzn --delete /tmp/test-src/ /var/www/frontend/

```

Agar maqsad katalogda serverning o‘zi yaratadigan fayllar bo‘lsa (masalan, alohida `.env` yoki upload papkasi), ularni `--exclude` bilan ajrating:

```bash
rsync -avz --delete --exclude='.env' /tmp/test-src/ /var/www/frontend/

```

*Verification:* `which rsync` yo‘lni qaytaradi va `--dry-run` (`-n`) fayllarni o‘chirmasdan qaysi amallar bajarilishini ko‘rsatadi.


3. **Avval --dry-run bilan sinab ko‘rib, keyin haqiqiy --delete ga o‘ting:** GitHub Actions workflow.
Workflow step'ida test paytida vaqtincha `-n` (`--dry-run`) qo‘shib tekshiring yoki alohida test katalogga (`/var/www/frontend-staging`) yuboring:

```yaml
rsync -avzn --delete \
  -e "ssh -i $KEY_FILE -o IdentitiesOnly=yes -o BatchMode=yes" \
  dist-artifact/ "$SSH_USER@$SSH_HOST:$REMOTE_DIR/"

```

Logda faqat kerakli fayllar ko‘chirilishi va o‘chirilishi tasdiqlangach, `-n` ni olib tashlab `rsync -avz --delete` ni qoldiring.
*Verification:* GitHub Actions logida `permission denied` xatosiz yakunlanadi va serverdagi `$REMOTE_DIR` ichida yangi build fayllari paydo bo‘ladi.
`rsync -avz --delete` vaqtida serverda `permission denied` chiqsa, sababi ko‘pincha `SSH_USER` foydalanuvchisida maqsad katalogga (`$REMOTE_DIR`) yoki ichidagi fayl/ichki kataloglarga yozish/o‘chirish huquqi yo‘qligi, ota katalogda (`/` yoki `/var/www`) ruxsat yetishmasligi yoki SELinux / immutable (`chattr +i`) atributi faol bo‘lishidir.

1. **Maqsad katalog ($REMOTE_DIR) va uning ichidagi fayllar egasini tekshiring:** Serverda (SSH).
`--delete` ishlashi uchun foydalanuvchi nafaqat yangi fayl yoza olishi, balki eski fayllarni ham o‘chira olishi kerak:

```bash
ls -ld /var/www/frontend
ls -la /var/www/frontend
whoami

```

Agar fayl yoki papkalarga boshqa foydalanuvchi (masalan `root` yoki `www-data`) egalik qilsa, `deploy` foydalanuvchisiga huquq bering:

```bash
sudo chown -R deploy:deploy /var/www/frontend

```

*Verification:* `ls -ld /var/www/frontend` da egasi `deploy` ko‘rinadi va `whoami` `deploy` ni qaytaradi.


2. **Qaysi fayl yoki papkada permission denied chiqayotganini aniqlang:** Serverda (SSH).
Logda qaysi fayl yoki papka ko‘rsatilganiga qarang. Agar ayrim fayllarda `immutable` (`i`) atributi o‘rnatilgan bo‘lsa, `rm` yoki `rsync --delete` ularni o‘chira olmaydi:

```bash
lsattr -R /var/www/frontend 2>/dev/null || true

```

Agar biror faylda `----i---------e-----` kabi `i` belgisi bo‘lsa, uni olib tashlang:

```bash
sudo chattr -i /var/www/frontend/fayl_nomi

```

*Verification:* `lsattr` da o‘chirilishi kerak bo‘lgan fayllarda `i` atributi ko‘rinmaydi.


3. **SELinux holatini va audit loglarini tekshiring (AlmaLinux / CentOS / RHEL):** Serverda (SSH).
Agar server AlmaLinux yoki CentOS bo‘lsa, SELinux ham yozish/o‘chirishni bloklashi mumkin:

```bash
getenforce 2>/dev/null || true
sudo ausearch -m avc -ts recent 2>/dev/null | tail -n 20 || true

```

Agar `getenforce` `Enforcing` ko‘rsatsa va `ausearch` da `rsync` yoki `sshd` bilan bog‘liq `denied` yozuvi chiqsa, maqsad katalogga mos SELinux kontekstini (`httpd_sys_content_t` yoki `httpd_sys_rw_content_t`) o‘rnating:

```bash
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/frontend(/.*)?" 2>/dev/null || true
sudo restorecon -Rv /var/www/frontend

```

*Verification:* `ls -dZ /var/www/frontend` yangilangan kontekstni ko‘rsatadi va `rsync -avzn --delete` xatosiz bajariladi.
Frontend fayllari `deploy` foydalanuvchisi bilan `rsync` orqali ko‘chirilganda, **Nginx** worker jarayoni (odatda `nginx` yoki `www-data` foydalanuvchisi) ularni o‘qiy olishi uchun papkalarga o‘tish (`+x` / `755`) va fayllarga o‘qish (`+r` / `644`) huquqi, shuningdek yuqoridagi ota papkalarda ham o‘tish (`+x`) huquqi bo‘lishi kerak.

1. **Nginx qaysi foydalanuvchi ostida ishlashini va ota papkalar huquqini tekshiring:** Serverda (SSH).
```bash
ps aux | grep -E "nginx: worker" | head -n 5
namei -l /var/www/frontend

```

`/var/www` va `/var/www/frontend` kataloglarida boshqalar uchun (`other`) kamida `x` (`r-x` yoki `--x`) huquqi bo‘lishi kerak; aks holda Nginx ichkariga kira olmaydi.
*Verification:* `ps aux` da `nginx: worker` foydalanuvchisi ko‘rinadi va `namei -l` da ota kataloglarda o‘tish (`x`) ruxsati borligi ko‘rinadi.


2. **Fayl egasini deploy da saqlab, o‘qish/o‘tish huquqlarini (644 / 755) o‘rnating:** Serverda (SSH).
`deploy` fayllarni `rsync` bilan yozish va o‘chirish huquqini saqlab qolsin, Nginx esa o‘qiy olsin:

```bash
sudo chown -R deploy:deploy /var/www/frontend
find /var/www/frontend -type d -exec chmod 755 {} +
find /var/www/frontend -type f -exec chmod 644 {} +

```

*Verification:* `find /var/www/frontend -type d` kataloglari `drwxr-xr-x` (`755`) va fayllar `-rw-r--r--` (`644`) huquqida ko‘rinadi.


3. **rsync buyrug‘ida ruxsatlarni to‘g‘ri saqlang:** GitHub Actions workflow (rsync).
`rsync -avz --delete` ishlatganda build fayllari `644` va kataloglar `755` bo‘lishiga ishonch hosil qiling; kerak bo‘lsa `--chmod=Du=rwx,Dg=rx,Do=rx,Fu=rw,Fg=r,Fo=r` qo‘shing:

```bash
rsync -avz --delete \
  --chmod=Du=rwx,Dg=rx,Do=rx,Fu=rw,Fg=r,Fo=r \
  -e "ssh -i $KEY_FILE -o IdentitiesOnly=yes -o BatchMode=yes" \
  dist-artifact/ "$SSH_USER@$SSH_HOST:$REMOTE_DIR/"

```

*Verification:* Yangi `rsync` deploy'dan keyin ham fayllar `644` va papkalar `755` bo‘lib qoladi.


4. **Nginx'ni tekshiring va 403 Forbidden bor-yo‘qligini ko‘ring:** Serverda (SSH).
```bash
sudo nginx -t && sudo systemctl reload nginx
sudo tail -n 20 /var/log/nginx/error.log

```

*Verification:* `nginx -t` `syntax is ok` va `test is successful` qaytaradi, `error.log` da `permission denied` xatosi chiqmaydi.]
Huquqlarni `755`/`644` qilganingizdan keyin ham Nginx `error.log` da `permission denied` yoki `403 Forbidden` chiqsa, sababi ko‘pincha ota kataloglarda (masalan `/var/www`) o‘tish (`+x`) ruxsati yo‘qligi, `index.html` fayli mavjud emasligi, `autoindex off` holatida direktoriyaga to‘g‘ridan-to‘g‘ri kirish, yoki **SELinux** / **AppArmor** blokirovkasida bo‘ladi.

1. **Aniq xato qatorini va index.html mavjudligini tekshiring:** Serverda (SSH).
```bash
sudo tail -n 20 /var/log/nginx/error.log
ls -la /var/www/frontend/index.html

```

Agar `index.html` yo‘q bo‘lsa, frontend build natijasi boshqa katalogga (`build/`, `dist/`, yoki ichki `dist/dist/`) tushgan bo‘lishi mumkin.
*Verification:* `error.log` da qaysi fayl/katalogda ruxsat yetishmayotgani yoki yo‘qligi ko‘rinadi va `index.html` fayli joyida turadi.


2. **Yuqoridagi barcha ota kataloglarda o‘tish (+x) huquqini tekshiring:** Serverda (SSH).
Nginx `frontend/index.html` ga yetib borish uchun `/`, `/var`, `/var/www`, `/var/www/frontend` kataloglarining barchasida o‘tish (`x`) huquqiga muhtoj:

```bash
namei -l /var/www/frontend/index.html
sudo chmod o+x /var /var/www /var/www/frontend

```

*Verification:* `namei -l` chiqishida har bir katalogda kamida `x` (masalan `drwxr-xr-x` yoki `d--x--x--x`) huquqi ko‘rinadi.


3. **SELinux yoki AppArmor bloklayotganini tekshiring:** Serverda (SSH).
AlmaLinux/CentOS/RHEL da **SELinux** `Enforcing` rejimida bo‘lsa, `755`/`644` bo‘lsa ham `httpd_sys_content_t` kontekstisiz ruxsat bermasligi mumkin:

```bash
getenforce 2>/dev/null || true
sudo restorecon -Rv /var/www/frontend 2>/dev/null || true

```

Ubuntu/Debian da **AppArmor** holatini tekshiring:

```bash
sudo aa-status 2>/dev/null || true

```

*Verification:* `sudo restorecon -Rv /var/www/frontend` xatosiz bajariladi va `nginx -t && sudo systemctl reload nginx` keyin `error.log` da yangi `permission denied` chiqmaydi.


4. **root yo‘li va index direktivasini tekshiring:** Nginx konfiguratsiyasi.
Nginx `server` yoki `location` blokida `root` aynan `/var/www/frontend` ga (ichidagi `index.html` turgan papkaga) ishora qilayotganini tekshiring:

```bash
sudo nginx -T | grep -E "root |index |try_files" | head -n 20

```

*Verification:* `root` qiymati `/var/www/frontend` ga mos keladi va `sudo nginx -t` `syntax is ok` qaytaradi.
`restorecon` topilmasa yoki SELinux bo‘yicha boshqa xato chiqsa, avval serverda SELinux haqiqatan ham yoqilganmi (`Enforcing` / `Permissive` / `Disabled`), `policycoreutils` paketi o‘rnatilganmi va muammo qaysi buyruqda (masalan `restorecon`, `semanage`, `getenforce` yoki `nginx` blokirovkasida) chiqayotganini tekshirish kerak.

1. **SELinux holatini va restorecon qayerda joylashganini tekshiring:** Serverda (SSH).
```bash
getenforce 2>/dev/null || echo "getenforce not found"
sestatus 2>/dev/null || echo "sestatus not found"
PATH="$PATH:/usr/sbin:/sbin" command -v restorecon || echo "restorecon not found"

```

Ba’zida `restorecon` `/usr/sbin/restorecon` da bo‘ladi, lekin oddiy foydalanuvchining `PATH` muhitida `/usr/sbin` ko‘rinmasligi mumkin. Agar `sestatus` da `SELinux status: disabled` ko‘rinsa, SELinux o‘chirilgan va `403` sababi boshqa joyda.
*Verification:* `getenforce` (`Enforcing`, `Permissive` yoki `Disabled`) holati aniqlanadi va `restorecon` mavjud yoki yo‘qligi ko‘rinadi.


2. **restorecon yo‘q bo‘lsa, policycoreutils paketini o‘rnating:** Serverda (SSH).
AlmaLinux / CentOS / RHEL tizimlarida `restorecon` odatda `policycoreutils` paketi ichida keladi:

```bash
sudo dnf install -y policycoreutils
sudo /usr/sbin/restorecon -Rv /var/www/frontend

```

Agar `semanage` buyrug‘i ham topilmasa (`semanage: command not found`), uni `policycoreutils-python-utils` paketi bilan o‘rnatish mumkin:

```bash
sudo dnf install -y policycoreutils-python-utils
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/frontend(/.*)?"
sudo /usr/sbin/restorecon -Rv /var/www/frontend

```

*Verification:* `sudo /usr/sbin/restorecon -Rv /var/www/frontend` xatosiz bajariladi va `ls -dZ /var/www/frontend` da `httpd_sys_content_t` konteksti ko‘rinadi.


3. **SELinux audit logidan haqiqiy avc: denied sababini ko‘ring:** Serverda (SSH).
Agar `restorecon` ishlasa ham xato chiqsa, aynan qaysi manba va kontekst bloklanayotganini tekshiring:

```bash
sudo grep -i "avc:.*denied" /var/log/audit/audit.log 2>/dev/null | tail -n 15 || true

```

Agar `audit.log` da Nginx uchun `httpd_sys_content_t` yoki `httpd_sys_rw_content_t` so‘ralgan bo‘lsa, shu kontekstni qo‘llab `nginx -t && sudo systemctl reload nginx` bilan tekshiring.
*Verification:* `/var/log/audit/audit.log` da `/var/www/frontend` bo‘yicha yangi `denied` yozuvi chiqmaydi va sahifa ochiladi.
Serverda `semanage` buyrug‘i topilmasa yoki xato bersa, sababi ko‘pincha tegishli paket o‘rnatilmagani, `PATH` muhitida `/usr/sbin` yo‘qligi, yoki SELinux o‘chirilgan/mos kelmaydigan holatda ishlashidir. Ko‘p hollarda oddiy statik fayllar (`/var/www/frontend`) uchun `semanage` shart emas — `restorecon` yoki `chcon` ham yetarli bo‘lishi mumkin.

1. **semanage joylashuvini va paketini tekshiring:** Serverda (SSH).
```bash
PATH="$PATH:/usr/sbin:/sbin" command -v semanage || echo "semanage not found"
getenforce 2>/dev/null || true

```

Agar `semanage` faqat `/usr/sbin/semanage` da bo‘lsa, to‘liq yo‘l bilan chaqiring (`sudo /usr/sbin/semanage ...`).
*Verification:* `semanage` buyrug‘i bor yoki yo‘qligi va SELinux holati (`Enforcing` / `Permissive` / `Disabled`) aniqlanadi.


2. **semanage ni dnf orqali o‘rnating:** Serverda (SSH).
AlmaLinux / CentOS / RHEL da `semanage` odatda `policycoreutils-python-utils` (eski versiyalarda `policycoreutils-python`) paketida bo‘ladi:

```bash
sudo dnf install -y policycoreutils-python-utils
sudo /usr/sbin/semanage --help | head -n 5

```

*Verification:* `sudo dnf install` xatosiz tugaydi va `semanage --help` ma’lumot chiqaradi.


3. **Kontekst qoidasini qo‘shing va restorecon bilan qo‘llang:** Serverda (SSH).
Masalan, `/var/www/frontend` katalogi uchun doimiy qoida qo‘shish:

```bash
sudo /usr/sbin/semanage fcontext -a -t httpd_sys_content_t "/var/www/frontend(/.*)?"
sudo /usr/sbin/restorecon -Rv /var/www/frontend

```

(Agar qoida avvaldan bor bo‘lsa, `-a` o‘rniga `-m` ishlating.)
*Verification:* `sudo /usr/sbin/semanage fcontext -l | grep "/var/www/frontend"` qoidani ko‘rsatadi va `ls -dZ /var/www/frontend` `httpd_sys_content_t` qaytaradi.
