
 To prevent `build_runner` from running in the `example/` folder when you execute it from the parent directory, you have a few options:

## Option 1: Use `--build-filter` (Recommended)

Specify exactly which directories to build:

```bash
# Build only lib/ and test/ directories, exclude example/
dart run build_runner build --build-filter="lib/**" --build-filter="test/**"
```

Or if your main code is in `lib/` only:
```bash
dart run build_runner build --build-filter="lib/**"
```

## Option 2: Create `build.yaml` in root

Create a `build.yaml` file in your **project root** to exclude the example directory:

```yaml
targets:
  $default:
    sources:
      include:
        - lib/**
        - test/**
        - web/**
      exclude:
        - example/**
```

## Option 3: Delete/Ignore `build.yaml` in example

If the `example/` folder has its own `build.yaml` that shouldn't run, you can temporarily rename it:

```bash
mv example/build.yaml example/build.yaml.bak
dart run build_runner build
mv example/build.yaml.bak example/build.yaml
```

## Option 4: Run from specific directory

Use the `--directory` flag (if supported by your build_runner version):

```bash
dart run build_runner build --directory=.
```

This ensures it only picks up the root `build.yaml`.

---

**Most reliable solution**: Use **Option 2** (root `build.yaml` with explicit `sources` configuration). This is clean, permanent, and version-controllable.