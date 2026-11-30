---
title: difference method
second_title: Aspose.3D for Python via .NET API References
description: 
type: docs
weight: 60
url: /python-net/aspose.threed.entities/mesh/difference/
is_root: false
---

## difference(, a, b) {#aspose.threed.entities.Mesh-aspose.threed.entities.Mesh}

Calculate the difference of two meshes


### Returns 


Result mesh


```python

@staticmethod
def difference(a, b):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| a | aspose.threed.entities.Mesh | First mesh |
| b | aspose.threed.entities.Mesh | Second mesh |

### Example 


The following code shows how to calculate the difference of two meshes:

```python
from aspose.threed.entities import Box

box1 = Box(10, 10, 1).to_mesh()
box2 = Box(1, 1, 10).to_mesh()
merged = box1 - box2

```



### See Also
* module [`aspose.threed.entities`](../../)
* class [`Mesh`](/3d/python-net/aspose.threed.entities/mesh)
