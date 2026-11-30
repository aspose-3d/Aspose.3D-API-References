---
title: MeshoptCompression
second_title: Aspose.3D for Java API Reference
description: Meshopt compression settings for the glTF 2.0 exporter mesh buffer views are compressed  with the EXT_meshopt_compression or KHR_meshopt_compression extension.
type: docs
weight: 107
url: /java/com.aspose.threed/meshoptcompression/
---

**Inheritance:**
java.lang.Object, [com.aspose.threed.GltfCompression](../../com.aspose.threed/gltfcompression)
```
public class MeshoptCompression extends GltfCompression
```

Meshopt compression settings for the glTF 2.0 exporter, mesh buffer views are compressed with the EXT\_meshopt\_compression (or KHR\_meshopt\_compression) extension. The compression is lossless, the decoded geometry is identical to the input geometry.
## Constructors

| Constructor | Description |
| --- | --- |
| [MeshoptCompression()](#MeshoptCompression--) |  |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFallback()](#getFallback--) | Keep the uncompressed data as fallback so the file stays loadable by glTF loaders without meshopt support, at the cost of a larger file (the uncompressed and compressed copies are both stored). |
| [getLevel()](#getLevel--) | Effort level of the vertex encoder, 0 is fastest and 9 gives the best compression ratio, default value is 2. |
| [getUseKhrExtension()](#getUseKhrExtension--) | Declare KHR\_meshopt\_compression (the ratified version of the extension) instead of EXT\_meshopt\_compression, default value is false for maximum compatibility with existing tools and loaders. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFallback(boolean value)](#setFallback-boolean-) | Keep the uncompressed data as fallback so the file stays loadable by glTF loaders without meshopt support, at the cost of a larger file (the uncompressed and compressed copies are both stored). |
| [setLevel(int value)](#setLevel-int-) | Effort level of the vertex encoder, 0 is fastest and 9 gives the best compression ratio, default value is 2. |
| [setUseKhrExtension(boolean value)](#setUseKhrExtension-boolean-) | Declare KHR\_meshopt\_compression (the ratified version of the extension) instead of EXT\_meshopt\_compression, default value is false for maximum compatibility with existing tools and loaders. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MeshoptCompression() {#MeshoptCompression--}
```
public MeshoptCompression()
```


### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFallback() {#getFallback--}
```
public boolean getFallback()
```


Keep the uncompressed data as fallback so the file stays loadable by glTF loaders without meshopt support, at the cost of a larger file (the uncompressed and compressed copies are both stored). When false (default) the uncompressed data is dropped for the smallest possible file size and the extension is declared in both extensionsUsed and extensionsRequired.

**Returns:**
boolean - Keep the uncompressed data as fallback so the file stays loadable by glTF loaders without meshopt support, at the cost of a larger file (the uncompressed and compressed copies are both stored). When false (default) the uncompressed data is dropped for the smallest possible file size and the extension is declared in both extensionsUsed and extensionsRequired. **Remarks:** For ASCII (.gltf) exports the uncompressed data is always kept: a URI-less fallback buffer is not representable in an ASCII glTF file.
### getLevel() {#getLevel--}
```
public int getLevel()
```


Effort level of the vertex encoder, 0 is fastest and 9 gives the best compression ratio, default value is 2.

**Returns:**
int - Effort level of the vertex encoder, 0 is fastest and 9 gives the best compression ratio, default value is 2.
### getUseKhrExtension() {#getUseKhrExtension--}
```
public boolean getUseKhrExtension()
```


Declare KHR\_meshopt\_compression (the ratified version of the extension) instead of EXT\_meshopt\_compression, default value is false for maximum compatibility with existing tools and loaders.

**Returns:**
boolean - Declare KHR\_meshopt\_compression (the ratified version of the extension) instead of EXT\_meshopt\_compression, default value is false for maximum compatibility with existing tools and loaders.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setFallback(boolean value) {#setFallback-boolean-}
```
public void setFallback(boolean value)
```


Keep the uncompressed data as fallback so the file stays loadable by glTF loaders without meshopt support, at the cost of a larger file (the uncompressed and compressed copies are both stored). When false (default) the uncompressed data is dropped for the smallest possible file size and the extension is declared in both extensionsUsed and extensionsRequired.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | New value **Remarks:** For ASCII (.gltf) exports the uncompressed data is always kept: a URI-less fallback buffer is not representable in an ASCII glTF file. |

### setLevel(int value) {#setLevel-int-}
```
public void setLevel(int value)
```


Effort level of the vertex encoder, 0 is fastest and 9 gives the best compression ratio, default value is 2.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int | New value |

### setUseKhrExtension(boolean value) {#setUseKhrExtension-boolean-}
```
public void setUseKhrExtension(boolean value)
```


Declare KHR\_meshopt\_compression (the ratified version of the extension) instead of EXT\_meshopt\_compression, default value is false for maximum compatibility with existing tools and loaders.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | New value |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

