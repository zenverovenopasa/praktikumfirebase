# live_notes

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

NAMA : Zen vero veno pasa 
NIM  : 362458302072
KELAS: TRPL 2B

TUGAS PRAKTIKUM FIREBASE:

## 1. Update Feature: Fitur Edit Catatan

### Deskripsi
Fitur ini memungkinkan pengguna untuk mengedit catatan yang sudah ada. Ketika ListTile ditekan (onTap), form terbuka dengan data lama sudah terisi, dan perubahan akan diupdate ke Firebase menggunakan perintah `.update()`.

### Implementasi

#### A. TextEditingController untuk Form Input
```dart
final TextEditingController _titleController = TextEditingController();
final TextEditingController _contentController = TextEditingController();
```
Controller ini mengelola inputan judul dan isi catatan.

#### B. Fungsi `_showForm()` dengan Mode Edit
```dart
void _showForm(BuildContext context, {String? docId}) {
  // Jika mode edit, isi form dengan data lama
  if (docId != null) {
    _notes.doc(docId).get().then((doc) {
      _titleController.text = doc['title'] ?? '';
      _contentController.text = doc['content'] ?? '';
    });
  }

  showModalBottomSheet(
    context: context,
    isScrollControlled: true, // Keyboard tidak menutupi input
    builder: (_) => Padding(
      padding: EdgeInsets.only(
        bottom: MediaQuery.of(context).viewInsets.bottom + 20,
      ),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          TextField(
            controller: _titleController,
            decoration: const InputDecoration(labelText: 'Judul'),
          ),
          TextField(
            controller: _contentController,
            decoration: const InputDecoration(labelText: 'Isi Catatan'),
            maxLines: null,
          ),
          const SizedBox(height: 20),
          // ... Button untuk simpan/update
        ],
      ),
    ),
  );
}
```

**Penjelasan:**
- Jika `docId` tidak null (mode edit), ambil data dokumen dari Firestore
- Isi TextController dengan data yang sudah ada
- Buka ModalBottomSheet dengan form yang sudah terisi

#### C. Update Data ke Firebase menggunakan `.update()`
```dart
if (docId != null) {
  // MODE EDIT: Update dokumen yang ada menggunakan .update()
  await _notes.doc(docId).update({
    "title": title.isEmpty ? "Tanpa Judul" : title,
    "content": content,
    "updatedAt": FieldValue.serverTimestamp(),
  });
} else {
  // MODE TAMBAH: Tambah dokumen baru
  await _notes.add({
    "title": title.isEmpty ? "Tanpa Judul" : title,
    "content": content,
    "timestamp": FieldValue.serverTimestamp(),
  });
}
```

**Perbedaan:**
- `.update()`: Mengubah field yang ada (hanya field yang disebutkan yang diubah)
- `.add()`: Menambahkan dokumen baru dengan semua field

#### D. ListTile dengan onTap untuk Membuka Form Edit
```dart
ListTile(
  title: Text(document['title']),
  subtitle: Text(document['content']),
  onTap: () {
    // Buka form edit ketika ListTile ditekan
    _showForm(context, docId: document.id);
  },
  trailing: IconButton(
    icon: const Icon(Icons.delete, color: Colors.red),
    onPressed: () {
      _notes.doc(document.id).delete();
    },
  ),
),
```

**Fitur:**
- `onTap`: Membuka form edit dengan data terisi
- `trailing`: Tombol delete untuk menghapus catatan

### Alur Kerja
1. **Tampil Daftar Catatan** → ListTile menampilkan semua catatan dari Firestore
2. **Tekan ListTile** → `_showForm(docId)` dipanggil dengan ID dokumen
3. **Form Terisi** → Data lama otomatis terisi di input field
4. **Edit Data** → Pengguna mengubah judul/isi
5. **Klik Update Catatan** → `.update()` mengirim perubahan ke Firestore
6. **Data Terupdate** → StreamBuilder otomatis refresh tampilan

### Keuntungan Menggunakan `.update()`
 Hanya field yang disebutkan yang diubah (tidak perlu mengirim data lengkap)
 Lebih efisien dalam bandwidth dan storage
 Timestamp server selalu terbaru
 Data realtime langsung terupdate di UI

### Testing
1. Jalankan aplikasi dengan: `flutter run`
2. Tambahkan catatan baru
3. Tekan catatan untuk edit
4. Ubah judul/isi catatan
5. Klik "Update Catatan"
6. Lihat perubahan langsung di daftar catatan

2.Testing: Jalankan aplikasi di 2 device berbeda (Emulator HP Fisik atau 2 Emulator).
Buktikan bahwa data tersinkronisasi secara otomatis.

ini bukti bahwa data telah bisa tersingkronasi secara otomatis :
sebelum :![WhatsApp Image 2025-11-24 at 16 39 19_01fe63a9](https://github.com/user-attachments/assets/1bc18beb-b2df-4d7e-b944-5773797019a7)
sesudah :![WhatsApp Image 2025-11-24 at 16 59 44_7b648c72](https://github.com/user-attachments/assets/a3b4f460-cef6-4901-9d00-a0bca057728d)


