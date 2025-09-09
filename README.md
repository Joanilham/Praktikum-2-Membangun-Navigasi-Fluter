# Laporan Praktikum Navigasi dan Rute Flutter

## Nama: [Joan ilham dwi putra]
## NIM: [2077]

### 1. Pengiriman Data ke Halaman Berikutnya

Untuk mengirim data ke halaman berikutnya, saya memodifikasi pemanggilan `Navigator` untuk menyertakan `arguments`.

**Kode:**
```dart
Navigator.pushNamed(context, '/item', arguments: item);
```

### 2. Membaca Data di Halaman Item

Di `ItemPage`, saya menggunakan `ModalRoute` untuk mendapatkan data `Item` yang dikirim dari halaman sebelumnya.

**Kode:**
```dart
final itemArgs = ModalRoute.of(context)!.settings.arguments as Item;
```

### 3. Penambahan Atribut Produk

Saya memperbarui model `Item` untuk menyertakan `photo`, `stock`, dan `rating`.

**Kode Model `Item`:**
```dart
class Item {
  final String name;
  final int price;
  final String photo;
  final int stock;
  final double rating;

  Item({
    required this.name,
    required this.price,
    required this.photo,
    required this.stock,
    required this.rating,
  });
}
```

### 4. Tampilan GridView

Tampilan daftar produk diubah menjadi `GridView` untuk tata letak seperti marketplace.

**Screenshot Tampilan Utama:**
![Tampilan Utama](![alt text](assets/images/image.png))

### 5. Implementasi Hero Widget

Saya menggunakan `Hero` widget untuk animasi transisi gambar yang halus dari halaman utama ke halaman detail item.

**Screenshot Animasi Hero:**
![Animasi Hero](![alt text](assets/images/image-1.png))

### 6. Memecah Widget

Untuk meningkatkan keterbacaan dan pemeliharaan kode, saya memecah widget kartu item menjadi widget `ItemCard` yang terpisah.

### 7. Footer Aplikasi

Saya menambahkan `BottomAppBar` yang berisi nama dan NIM saya sebagai footer aplikasi.

**Screenshot Halaman Detail:**
![Halaman Detail](![alt text](assets/images/image-2.png))