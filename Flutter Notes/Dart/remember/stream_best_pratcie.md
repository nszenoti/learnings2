```dart
builder: (context, snapshot) {
  // 1. Handle no stream
  if (snapshot.connectionState == ConnectionState.none) {
    return Text('No stream selected');
  }

  // 2. Handle errors (always good practice)
  if (snapshot.hasError) {
    return Text('Error: ${snapshot.error}');
  }

  // 3. Handle closed stream
  if (snapshot.connectionState == ConnectionState.done) {
    return Text('Completed: ${snapshot.data}');
  }

  // 4. Handle active stream
  if (snapshot.connectionState == ConnectionState.active) {
    return Text('Live Data: ${snapshot.data}');
  }

  // 5. Handle waiting (initial load)
  return CircularProgressIndicator();
}
```

```dart
StreamBuilder<String>(
  stream: _myStream, // Can be null or actual stream
  initialData: 'Loading...',
  builder: (context, snapshot) {
    switch (snapshot.connectionState) {
      case ConnectionState.none:
        return Text('No stream'); // stream: null
      
      case ConnectionState.waiting:
        return CircularProgressIndicator();
      
      case ConnectionState.active:
        return Text('Data: ${snapshot.data}');
      
      case ConnectionState.done:
        return Text('Stream closed - Final: ${snapshot.data}');
    }
  },
)
```