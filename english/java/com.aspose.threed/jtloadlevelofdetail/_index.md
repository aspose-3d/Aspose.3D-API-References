---
title: JtLoadLevelOfDetail
second_title: Aspose.3D for Java API Reference
description: Controls which level-of-detail LOD meshes are loaded from a JT file.
type: docs
weight: 292
url: /java/com.aspose.threed/jtloadlevelofdetail/
---

**Inheritance:**
java.lang.Object, java.lang.Enum
```
public enum JtLoadLevelOfDetail extends Enum<JtLoadLevelOfDetail>
```

Controls which level-of-detail (LOD) meshes are loaded from a JT file.
## Fields

| Field | Description |
| --- | --- |
| [ALL](#ALL) | Load every available LOD for each shape (current/default behavior; produces one mesh per LOD). |
| [HIGH](#HIGH) | Load only the finest-detail LOD (LOD0) of each shape. |
| [LOW](#LOW) | Load only the coarsest-detail LOD of each shape. |
| [MEDIUM](#MEDIUM) | Load only the middle-detail LOD of each shape. |
## Methods

| Method | Description |
| --- | --- |
| [<T>valueOf(Class<T> arg0, String arg1)](#-T-valueOf-java.lang.Class-T--java.lang.String-) |  |
| [compareTo(E arg0)](#compareTo-E-) |  |
| [describeConstable()](#describeConstable--) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDeclaringClass()](#getDeclaringClass--) |  |
| [hashCode()](#hashCode--) |  |
| [name()](#name--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [ordinal()](#ordinal--) |  |
| [toString()](#toString--) |  |
| [valueOf(String name)](#valueOf-java.lang.String-) |  |
| [values()](#values--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ALL {#ALL}
```
public static final JtLoadLevelOfDetail ALL
```


Load every available LOD for each shape (current/default behavior; produces one mesh per LOD).

### HIGH {#HIGH}
```
public static final JtLoadLevelOfDetail HIGH
```


Load only the finest-detail LOD (LOD0) of each shape.

### LOW {#LOW}
```
public static final JtLoadLevelOfDetail LOW
```


Load only the coarsest-detail LOD of each shape.

### MEDIUM {#MEDIUM}
```
public static final JtLoadLevelOfDetail MEDIUM
```


Load only the middle-detail LOD of each shape.

### <T>valueOf(Class<T> arg0, String arg1) {#-T-valueOf-java.lang.Class-T--java.lang.String-}
```
public static T <T>valueOf(Class<T> arg0, String arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Class<T> |  |
| arg1 | java.lang.String |  |

**Returns:**
T
### compareTo(E arg0) {#compareTo-E-}
```
public final int compareTo(E arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | E |  |

**Returns:**
int
### describeConstable() {#describeConstable--}
```
public final Optional<Enum.EnumDesc<E>> describeConstable()
```




**Returns:**
java.util.Optional<java.lang.Enum.EnumDesc<E>>
### equals(Object arg0) {#equals-java.lang.Object-}
```
public final boolean equals(Object arg0)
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
### getDeclaringClass() {#getDeclaringClass--}
```
public final Class<E> getDeclaringClass()
```




**Returns:**
java.lang.Class<E>
### hashCode() {#hashCode--}
```
public final int hashCode()
```




**Returns:**
int
### name() {#name--}
```
public final String name()
```




**Returns:**
java.lang.String
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### ordinal() {#ordinal--}
```
public final int ordinal()
```




**Returns:**
int
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### valueOf(String name) {#valueOf-java.lang.String-}
```
public static JtLoadLevelOfDetail valueOf(String name)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| name | java.lang.String |  |

**Returns:**
[JtLoadLevelOfDetail](../../com.aspose.threed/jtloadlevelofdetail)
### values() {#values--}
```
public static JtLoadLevelOfDetail[] values()
```




**Returns:**
com.aspose.threed.JtLoadLevelOfDetail[]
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

