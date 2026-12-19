# SDM660 Kernel Builder (GitHub Actions)

Repositori ringan untuk mengompilasi kernel Snapdragon 660 (Whyred, Lavender, Clover, dll.) secara otomatis menggunakan GitHub Actions Runner (`ubuntu-latest`) tanpa perlu fork kernel besar.

## Sumber Upstream
Target kernel diambil langsung dari repositori resmi:
👉 **[sdm660-mainline/linux](https://github.com/sdm660-mainline/linux)**

## Cara Menggunakan
1. Masuk ke tab **[Actions](../../actions)**.
2. Klik workflow **Build SDM660 Kernel**.
3. Klik tombol **Run workflow**.
4. Atur input sesuai kebutuhan:
   - **target_branch**: branch yang di-build.
     - `sdm660-7.3.y` : main branch saat ini (default).
     - `setotau/sdm660-7.3-ipa2` : branch IPA/modem data di atas 7.3.
     - `setotau/qcom-sdm660-7.2.y-ipa2-wip2` : branch IPA yang terbukti jalan di lavender.
     - `qcom-sdm660-7.2.y` : branch 7.2 lama.
     - `custom` : ketik nama branch/tag lain di kolom `custom_branch`.
   - **enable_tproxy**: aktifkan `CONFIG_NFT_TPROXY`, `CONFIG_NFT_SOCKET`, `CONFIG_NFT_REDIR`, dan
     `CONFIG_NETFILTER_XT_TARGET_TPROXY` (defconfig upstream tidak mengaktifkannya;
     `NFT_REDIR` dibutuhkan mihombreng untuk redirect DNS di mode tproxy).
   - **enable_whyred_ipa**: tambahkan `&ipa`/`&ipa_bam` status `okay` ke DTS whyred.
     Tanpa ini, build branch IPA di whyred tetap tidak punya wwan.
   - **extra_config**: config tambahan pisah koma, contoh
     `CONFIG_NFT_TPROXY=y,CONFIG_WIREGUARD=m`. Nilai `y`/`m`/`n` dan nilai lain didukung.
   - **build_modules**: build dan paketkan modules (default aktif).
5. Tunggu proses build selesai (~25-30 menit) lalu unduh artifact `.tar.gz`.

Config yang diminta lewat toggle/`extra_config` diverifikasi terhadap `.config` akhir
setelah `olddefconfig`; build gagal keras kalau ada yang tidak jadi aktif.
`.config` final ikut disertakan di artifact sebagai `boot/kernel.config`.
Nama artifact memuat branch, SHA, dan label config aktif (mis. `-tproxy`).
