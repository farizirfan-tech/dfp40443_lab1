# DFP40443 MK01 - Latihan Formatif

## Soalan 1: Peranan Model, View dan Controller
Apabila pengguna menghantar borang kemas kini profil, Controller menerima input, menyemaknya dan memanggil Model. Model mengemas kini data dalam pangkalan data mengikut peraturan yang ditetapkan. Kemudian Controller memilih View untuk memaparkan profil terkini, mesej berjaya atau mesej ralat.

## Soalan 2: Mengapa HTTPS wajib digunakan
HTTPS ialah HTTP yang disulitkan menggunakan TLS. Borang log masuk dan transaksi perbankan mengandungi data sensitif seperti kata laluan dan nombor akaun. Dengan HTTP, pihak ketiga boleh membaca atau mengubah data semasa penghantaran. HTTPS melindungi data tersebut dan membantu pelayar mengesahkan identiti pelayan.

## Soalan 3: Pendekatan tak segerak
Halaman terhenti kerana permintaan segerak memuat semula seluruh halaman. Dengan pendekatan tak segerak, contohnya fetch() dalam JavaScript, data dihantar di latar belakang. Pengguna masih boleh menggunakan halaman, dan hanya bahagian berkaitan dikemas kini.

## Soalan 4: Fungsi Composer
Composer ialah pengurus pustaka PHP yang memasang dan mengemas kini pustaka projek. Fail composer.json penting kerana ia menyenaraikan pustaka dan versi yang diperlukan, supaya ahli pasukan lain boleh menjalankan composer install. Versi tepat yang dipasang direkodkan dalam composer.lock.