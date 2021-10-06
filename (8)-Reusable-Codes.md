## 6 Reusable Codes
### 6.1 Load and Save Progress module

**6.1.1 Description**

Modul ini mengimplementasikan konsep save/load data progress. Seperti halnya suatu game memiliki suatu data untuk disimpan contohnya level, gold, atau score, modul ini mengatur hal-hal tersebut termasuk save dan load serta membuat data baru apabila belum ada sebelumnya. Untuk load sendiri memiliki dua metode yaitu dari local berarti save data pada device player atau cloud berarti membutuhkan internet. Cloud akan di-save secara otomatis apabila tersambung pada internet.

Modul ini terdiri dari UserProgressData.cs berisi data-data yang akan disimpan dan UserDataManager.cs merupakan yang mengatur load dan save data tersebut.

**6.1.2 How To Use**

Hal pertama yang dilakukan adalah menentukan apa saja yang akan disimpan yaitu pada UserProgressData.cs sebagai atributnya. Kemudian untuk melakukan load akan menggunakan fungsi LoadFromLocal() untuk local dan LoadFromCloud() untuk cloud. Pada fungsi LoadFromLocal() akan menyimpan progress dalam bentuk json, sedangkan LoadFromCloud() akan meng-konversi json tersebut ke dalam Array Byte, perlu diperhatikan bahwa penyimpanan menggunakan Firebase Storage. Kemudian untuk menyimpan yaitu masukkan semua data yang ingin disimpan dalam bentuk UserProgressData dengan memanggil fungsi Save() untuk menyimpan secara local saja dan Save(true) untuk local dan cloud.