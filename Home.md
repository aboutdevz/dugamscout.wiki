# Welcome to the dugamscout wiki!

ini adalah dokumentasi bagaimana mengetahui alur aplikasi

## alur program

alur dari sebuah program mirip yang di ajarkan sandika galih karena saya mengikuti tutorial phpmvc dan mengubah beberapa kode tapi dasarnya tetap sama. alurnya seperti berikut.

url : http://localhost/dugamscout/public/controller/method/parameter

arti dari url di atas adalah:
*controller => class
*method => metode yang di dalam kelas

di dalam folder public akan mencari controller dengan nama tersebut. akan mencari method dengan nama tersebut di dalam controller. dan jika ada parameter yang di berikan maka di tambahkan setelah method.

## contoh 

### jika kita ingin mengakses controller = Admin dan methodnya Ubah(), maka,

```
http://localhost/dugamscout/public/Admin/Ubah
```
### jika kita ingin memberi parameter id=1 kedalam method Ubah(), maka,

```
http://localhost/dugamscout/public/Admin/Ubah/1
```

### selanjutnya kita akan melihat bagaimana membuat Model
[Model](https://github.com/aboutdevz/dugamscout/wiki/Membuat-Model)
