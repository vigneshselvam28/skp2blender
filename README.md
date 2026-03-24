# skp2blender 🔄

[![Blender](https://img.shields.io/badge/Blender-3.0%2B%20%7C%205.1-orange.svg)](https://www.blender.org/)
[![SketchUp](https://img.shields.io/badge/SketchUp%20SDK-Latest-green.svg)](https://extensions.sketchup.com/sketchup-sdk)
[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.13-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-macOS-lightgrey.svg)](https://www.apple.com/macos/)

> Python bindings for the official SketchUp API and an importer for Blender. Seamlessly transfer your SketchUp models to Blender.

## ✨ Features

- 🔗 **Native API Bindings** - Direct access to SketchUp's official API
- 🎯 **One-Click Import** - Import SketchUp files directly into Blender
- 🚀 **Optimized Performance** - Fast and efficient conversion process
- 🔄 **Material Support** - Preserves materials and textures
- 🎨 **Component Hierarchy** - Maintains model structure and organization
- 🍎 **macOS Support** - Both Intel and Apple Silicon architectures

## 📥 Download Prebuilt Add-ons

### Blender 3.x / 4.x (Python 3.11)

- [**macOS (Intel)**](https://github.com/prongbang/skp2blender/raw/master/add-ons/sketchup-importer-0.23.2-macos-intel.zip)
- [**macOS (Apple Silicon)**](https://github.com/prongbang/skp2blender/raw/master/add-ons/sketchup-importer-0.23.2-macos-arch64.zip)

### Blender 5.1+ (Python 3.13)

- [**macOS (Apple Silicon)**](https://github.com/prongbang/skp2blender/raw/master/add-ons/sketchup-importer-0.23.2-blender5.1-macos-arm64.zip)

## 🚀 Quick Installation

1. Download the appropriate version above
2. Open Blender
3. Go to `Edit → Preferences → Add-Ons → Install`
4. Select the downloaded zip file
5. Enable the "Import-Export: SketchUp Importer" add-on
6. Done! You can now import SketchUp files via `File → Import → SketchUp (.skp)`

## 🛠️ Build from Source

### Blender 3.x / 4.x (Python 3.11)

#### Prerequisites

1. **Python 3.11**
   ```shell
   brew install python@3.11
   ```

2. **Cython**
   ```shell
   pip3.11 install "Cython>=3.0"
   ```

3. **SketchUp SDK**
   - Download from [SketchUp SDK](https://extensions.sketchup.com/sketchup-sdk)

#### Build Process

1. **Prepare SDK Files**
   ```shell
   # Copy SDK frameworks to skp2blender directory
   cp -R /path/to/SDK/LayOutAPI.framework .
   cp -R /path/to/SDK/SketchUpAPI.framework .
   ```

2. **Build Python Extension**
   ```shell
   python3.11 setup.py build_ext --inplace
   ```

3. **Fix Dynamic Library Paths**
   ```shell
   install_name_tool -change @rpath/SketchUpAPI.framework/Versions/Current/SketchUpAPI \
     @loader_path/SketchUpAPI.framework/Versions/Current/SketchUpAPI \
     sketchup.cpython-311-darwin.so

   install_name_tool -change @rpath/SketchUpAPI.framework/Versions/A/SketchUpAPI \
     @loader_path/SketchUpAPI.framework/Versions/A/SketchUpAPI \
     sketchup.cpython-311-darwin.so
   ```

#### Package the Add-on

```shell
cp -R LayOutAPI.framework sketchup-importer-macos/
cp -R SketchUpAPI.framework sketchup-importer-macos/
cp sketchup.cpython-311-darwin.so sketchup-importer-macos/sketchup.so
cd sketchup-importer-macos && zip -r ../add-ons/sketchup-importer-0.23.2-macos.zip .
```

---

### Blender 5.1+ (Python 3.13)

Blender 5.1 bundles Python 3.13. The prebuilt `.so` for Python 3.11 will fail
with a missing `_PyCode_New` symbol. You must rebuild from source using
Cython 3.0+ (which no longer uses removed CPython internals).

#### Prerequisites

1. **Python 3.13**
   ```shell
   brew install python@3.13
   ```

2. **Cython 3.0+** (must be 3.x — avoids removed CPython internals)
   ```shell
   pip3.13 install "Cython>=3.0"
   ```

3. **setuptools**
   ```shell
   pip3.13 install setuptools
   ```

4. **SketchUp SDK** — download from [SketchUp SDK](https://extensions.sketchup.com/sketchup-sdk)
   and copy the frameworks:
   ```shell
   cp -R /path/to/SDK/LayOutAPI.framework .
   cp -R /path/to/SDK/SketchUpAPI.framework .
   ```

#### Build Python Extension

```shell
python3.13 setup.py build_ext --inplace
```

#### Fix Dynamic Library Paths

```shell
install_name_tool -change @rpath/SketchUpAPI.framework/Versions/Current/SketchUpAPI \
  @loader_path/SketchUpAPI.framework/Versions/Current/SketchUpAPI \
  sketchup.cpython-313-darwin.so

install_name_tool -change @rpath/SketchUpAPI.framework/Versions/A/SketchUpAPI \
  @loader_path/SketchUpAPI.framework/Versions/A/SketchUpAPI \
  sketchup.cpython-313-darwin.so
```

#### Remove macOS Quarantine (if downloaded from the internet)

```shell
xattr -dr com.apple.quarantine sketchup-importer-macos/
```

#### Package the Add-on

```shell
cp -R LayOutAPI.framework sketchup-importer-macos/
cp -R SketchUpAPI.framework sketchup-importer-macos/
cp sketchup.cpython-313-darwin.so sketchup-importer-macos/sketchup.so
cd sketchup-importer-macos && zip -r ../add-ons/sketchup-importer-0.23.2-blender5.1-macos-arm64.zip .
```

## 📚 Usage

After installation, you can import SketchUp files in Blender:

1. Go to `File → Import → SketchUp (.skp)`
2. Select your SketchUp file
3. Configure import options if needed
4. Click "Import SKP"

### Import Options

- **Scale**: Adjust the scale factor for imported models
- **Import Cameras**: Include cameras from SketchUp file
- **Import Lights**: Include lights from SketchUp file
- **Reuse Materials**: Optimize material import for multiple objects

## 🔧 Troubleshooting

### Common Issues

1. **Import Error**
   - Ensure you've downloaded the correct version for your Mac
   - Check that the add-on is properly enabled in Blender preferences

2. **Build Failures**
   - Verify Python version matches your Blender's bundled Python (3.11 for Blender 3.x/4.x, 3.13 for Blender 5.1+)
   - Ensure SketchUp SDK is properly downloaded and extracted
   - Check that all prerequisites are installed
   - For Python 3.12+, use Cython 3.0+ and `setuptools` (the `distutils` module was removed)

3. **`_PyCode_New` symbol not found (Blender 5.1+)**
   - The prebuilt `.so` was compiled against Python 3.11; it is incompatible with Blender 5.1's Python 3.13
   - Rebuild from source following the **Blender 5.1+ (Python 3.13)** instructions above

4. **Runtime Errors**
   - Make sure all framework files are in the correct location
   - Verify dynamic library paths are correctly set

## 🙏 Acknowledgments

- [SketchUp SDK](https://extensions.sketchup.com/sketchup-sdk) for providing the API
- [Blender](https://www.blender.org/) community for the amazing 3D software
- All contributors who have helped improve this project

---
