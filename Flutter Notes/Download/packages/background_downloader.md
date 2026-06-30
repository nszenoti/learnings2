
Yes, **both behaviors are handled by the package** — you don't write any platform-specific code yourself.

Here's what the package abstracts away for you:

**Android** — it uses Android's scoped storage rules starting from API level 30, handling the MediaStore API internally, and `moveToSharedStorage` puts the file in the real public Downloads/Images/Video/Audio folder.

**iOS** — it "fakes" shared storage by creating an appropriately named subdirectory in the application's Documents directory, since iOS apps do not have access to system-wide directories.

So from your Dart code it's just one unified call regardless of platform:

```dart
final result = await FileDownloader().download(task);

if (result.status == TaskStatus.complete) {
  final path = await FileDownloader()
      .moveToSharedStorage(task, SharedStorage.downloads);
}
```

The package figures out internally whether to use MediaStore (Android 11+), legacy file paths (Android < 10), or the Documents subdirectory trick (iOS). You never write `if (Platform.isAndroid)` or version-check code yourself — that's the whole point of the package.

Yes, exactly! Depending on what `SharedStorage` destination you move a file to, and depending on the OS version your app runs on, you may require extra permissions `WRITE_EXTERNAL_STORAGE` and/or `READ_EXTERNAL_STORAGE`.

Specifically for Android:

- **API < 29 (below Android 10)** → need `WRITE_EXTERNAL_STORAGE` permission manually requested
- **API 29 (Android 10)** → need `WRITE_EXTERNAL_STORAGE` + `requestLegacyExternalStorage=true` in manifest
- **API 30+ (Android 11+)** → no storage permission needed at all, MediaStore handles it

So your `AndroidManifest.xml` needs:

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="29" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
```

And runtime permission check before calling `moveToSharedStorage`:

```dart
// Only needed for older Android versions
if (Platform.isAndroid) {
  final status = await Permission.storage.request();
  if (!status.isGranted) return;
}

await FileDownloader().moveToSharedStorage(task, SharedStorage.downloads);
```

The `maxSdkVersion` attribute in the manifest ensures the permission declaration is automatically ignored on newer Android versions, so you don't accidentally over-request permissions on API 30+ devices. That's essentially the only manual thing left to you — the rest the package covers.