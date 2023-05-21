adalah **tipe** dasar widget di Flutter yang tidak memiliki keadaan yang berubah.

##### Demo
1. hapus semua code pada `main.dart`
2. buat function `main` dan `class MyApp`
```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Demo Flutter',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: StatelessPage(),
    );
  }
}
```

3. buat `StatelessPage`
```dart
class StatelessPage extends StatelessWidget {
  StatelessPage({super.key});

  int dataStateless = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Text("Data Stateless = $dataStateless"),
      ),
      floatingActionButton: FloatingActionButton(
        child: const Icon(Icons.add),
        onPressed: () {
          dataStateless = dataStateless + 5; // tidak merubah apapun
        },
      ),
    );
  }
}
```

**saat tombol plus ditekan**
+ `dataStateless` tidak akan berubah meskipun terdapat `dataStateless = dataStateless + 5;`

4. untuk mengubah data pada `StatelessPage` kita bisa menggunakan `parameter` atau `state management`

```dart
class StatelessPage extends StatelessWidget {
  const StatelessPage({super.key, required this.dataStateless});

  final int dataStateless;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Text("Data Stateless = $dataStateless"),
      ),
      floatingActionButton: FloatingActionButton(
        child: const Icon(Icons.add),
        onPressed: () {
          // data-data tidak dapat berubah secara langsung
          // bila menggunakan StatelessWidget
        },
      ),
    );
  }
}
```

```dart
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Belajar Flutter',
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: const StatelessPage(dataStateless: 10),
    );
  }
}
```

+ diatas adalah cara mengubah data `StatelessWidget` dengan menggunakan `parameter`
+ pada kesempatan lain, kita akan mengubah data menggunakan `state management` 

##### Why ?
1. kenapa kita masih butuh `StatelessWidget` meskipun tidak dapat merubah data?
	+ `StatelessWidget` sangat berguna untuk keadaan yang tidak membutuhkan perubahan
	+ sekedar menampilkan informasi misalnya
	+ resource akan menjadi lebih sedikit sehingga dapat meningkatkan performance
	+ refrensi [flutter]

[flutter]: https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html
