## 3. Technical Feature
### 3.1 Fitur Passive Income (Auto Collect) berupa sejumlah gold per detik
Player akan mendapatkan passive income atau dinamakan auto collect dengan sejumlah gold per detiknya. Jumlah gold sesuai dengan jumlah resources yang dimiliki, dan level setiap resources. <br />

**3.1.1	Implementation** <br />
Implementasinya yaitu menggunakan fungsi Update dari Mono Behavior pada script Game Manager yaitu bertugas sebagai manager dari gamenya. Kemudian akan memanfaatkan Time.unscaledDeltaTime sebagai waktu perdetiknya kemudian gold akan bertambah dengan persentase 0.1 dari jumlah gold per-tapnya.

### 3.2	Fitur Tap-Tap untuk mendapatkan gold
Fitur ini merupakan fitur utama memainkan game ini, yaitu tap-tap untuk menghasilkan gold. Jumlah yang dihasilkan akan bergantung pada level resource dan resource yang di-unlock.

**3.2.1	Implementation** <br />
Fitur ini menggunakan beberapa script, script yang pertama yaitu TapArea sebagai pendeteksi tap pada game field dengan memanfaatkan OnPointerDown dari class IPointerDownHandler. Kemudian pada Game Manager akan menambahkan gold sejumlah gold yang didapatkan dari setiap resources yang dimiliki, ketika tap area pada game field mendeteksi klik. Selain itu juga ditampilkan teks jumlah gold yang didapat melalui script TapText.

### 3.3	Fitur Unlock Achievement dan Resource
Fitur ini merupakan fitur untuk meng-unlock resource yang dikunci, menaikkan level resource, dan membuka achievement pada saat player mencapai suatu kondisi tertentu.

**3.3.1	Implementation** <br />
Setiap resources yang ada dalam game akan direpresentasikan dalam bentuk objek struct ResourceConfig dengan variable Name, UnlockCost, UpgradeCost, dan Output. Setiap resources yang ada di dalam game akan disimpan dalam sebuah array ResourceConfig pada Game Manager, dan pada awal game hanya resource pertama yang telah ter-unlock. Lalu terdapat class yang akan berinteraksi ke setiap resource dan ketika player meng-unlock, get data resource, mendapatkan income dan menaikkan level dari resource akan dipanggil method dari class ini. Kemudian untuk Achievement akan diatur pada AchievementController dengan data pada setiap achievement yaitu Title, Description, Achievement Type, Value, isUnlock (untuk penanda sudah dibuka atau belum). Achievement Type ini disimpan dalam bentuk enum.

### 3.4	Fitur Save/Load Local dan Cloud
Fitur ini merupakan fitur untuk menyimpan dan men-load data dari player baik secara local atau cloud agar player dapat meneruskan progressnya.

**3.4.1	Implementation** <br />
Save data akan disimpan pada class UserProgressData yang menyimpan jumlah gold, dan list yang menyimpan setiap level dari resource yang dimiliki. Kemudian class tersebut akan dijadikan object string dalam bentuk file json. Untuk local, progress player akan disimpan pada PlayerPrefs dalam bentuk json tadi, sedangkan cloud akan menggunakan firebase storage dalam bentuk Array Byte dari json yang dibuat. Sehingga pada awal permainan apabila player memilih load data from local akan menggunakan PlayerPrefs apabila Cloud akan menggunakan firebase storage. Terdapat seikit perbedaan apabila local akan selalu menyimpan setiap perubahan namun pada cloud akan diberi jeda 5 detik agar tidak spam pada servernya.