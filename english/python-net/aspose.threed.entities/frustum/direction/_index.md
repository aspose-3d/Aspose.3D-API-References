---
title: direction property
second_title: Aspose.3D for Python via .NET API References
description: 
type: docs
weight: 100
url: /python-net/aspose.threed.entities/frustum/direction/
is_root: false
---

## direction property


Gets or sets the direction that the camera is looking at.
This vector is normalized on set, and is in the parent node's local space - the node's
global rotation is applied on top of it when the camera is rendered, so for a camera
node without rotation this is the same as the world-space view direction.
In [`RotationMode.FIXED_DIRECTION`](/3d/python-net/aspose.threed.entities/rotationmode#FIXED_DIRECTION) mode the direction is kept as-is and the
[`Frustum.look_at`](/3d/python-net/aspose.threed.entities/frustum#look_at) is recalculated from it when the camera moves.
In [`RotationMode.FIXED_TARGET`](/3d/python-net/aspose.threed.entities/rotationmode#FIXED_TARGET) mode the direction is recalculated from the
[`Frustum.look_at`](/3d/python-net/aspose.threed.entities/frustum#look_at) target instead.
Changes on this property will also affects the [`Frustum.look_at`](/3d/python-net/aspose.threed.entities/frustum#look_at) and [`Frustum.target`](/3d/python-net/aspose.threed.entities/frustum#target).
### Definition:
```python
@property
def direction(self):
    ...
@direction.setter
def direction(self, value):
    ...
```

### See Also
* module [`aspose.threed.entities`](../../)
* class [`Frustum`](/3d/python-net/aspose.threed.entities/frustum)
* class [`Vector3`](/3d/python-net/aspose.threed.utilities/vector3)
