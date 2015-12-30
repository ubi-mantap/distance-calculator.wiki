##Welcome to the distance-calculator wiki!

Webservice ini bertugas menerima 10 buah data terakhir pada hari yang sama, misalnya saat ini tanggal 19 November 2015, hari kamis, maka  akan mengambil data pada hari kamis sebelumnya yaitu tanggal 12 November, 5 November dan seterusnya. Data yang diterima kemudian dihitung jaraknya dengan menggunakan [Haversine](https://en.wikipedia.org/wiki/Haversine_formula). Output yang digunakan nantinya berupa jarak dalam satuan km.

### computation.go

Fungsi ini berfungsi untuk melakukan segala sesuatu yang terkait dengan komputasi jarak maupun konversi degree ke jarak yang ada. Terdapat beberapa fungsi yang perlu diimplementasikan dalam file tersebut.

### handler.go

Fungsi ini berfungsi untuk melakukan segala sesuaatu yang terkait dengan routing dari webservice yang didefinisikan.

### location.go

Fungsi ini berfugsi untuk menyimpan tipe data yang didefiniskan dan akan digunakan sebelumnya.

### main.go

Merupakan fungsi utama yang akan digunakan sebagai webservice.
