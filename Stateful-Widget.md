penjelasan

# Demo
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
      home: StatefulPage(dataStateful: 10),
    );
  }
}
```

3. buat `StatefulPage`
```dart
class StatefulPage extends StatefulWidget {
  StatefulPage({super.key, required this.paramStateful});
  int paramStateful;

  @override
  State<StatefulPage> createState() => _StatefulPageState();
}

class _StatefulPageState extends State<StatefulPage> {
  int dataStateful = 10;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Text("Param Stateful = ${widget.paramStateful}, Data Stateful = $dataStateful"),
      ),
      floatingActionButton: FloatingActionButton(
        child: const Icon(Icons.add),
        onPressed: () => setState(() {
          widget.paramStateful += 1;
          dataStateful -= 1;
        }),
      ),
    );
  }
}
```

4. 
