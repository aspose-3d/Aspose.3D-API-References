---
title: look_at property
second_title: Aspose.3D for Python via .NET API References
description: 
type: docs
weight: 130
url: /python-net/aspose.threed.entities/frustum/look_at/
is_root: false
---

## look_at property


Gets or sets the the interested position that the camera is looking at, in world space.
In [`RotationMode.FIXED_TARGET`](/3d/python-net/aspose.threed.entities/rotationmode#FIXED_TARGET) mode this returns the actual look-at target, and setting it
recalculates the [`Frustum.direction`](/3d/python-net/aspose.threed.entities/frustum#direction) to look at this point.
In [`RotationMode.FIXED_DIRECTION`](/3d/python-net/aspose.threed.entities/rotationmode#FIXED_DIRECTION) mode the getter returns a point one unit ahead of
the camera along the current [`Frustum.direction`](/3d/python-net/aspose.threed.entities/frustum#direction), and setting it recalculates the [`Frustum.direction`](/3d/python-net/aspose.threed.entities/frustum#direction).
### Definition:
```python
@property
def look_at(self):
    ...
@look_at.setter
def look_at(self, value):
    ...
```

### See Also
* module [`aspose.threed.entities`](../../)
* class [`Frustum`](/3d/python-net/aspose.threed.entities/frustum)
* class [`Vector3`](/3d/python-net/aspose.threed.utilities/vector3)
