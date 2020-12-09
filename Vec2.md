<span class="badge badge-secondary">constructor</span>

```gml
new Vec2(_x, _y)
```

## Description
Constructor function for 2d vectors

## Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| _x | `real` | The x component of the vector. |
| _y | `real` | The y component of the vector. |

## Properties
| Name | Description |
| ---- | ----------- |
| [x](Vec2.x.html) | The x component of the vector. |
| [y](Vec2.y.html) | The y component of the vector. |

## Methods
| Name | Description |
| ---- | ----------- |
| [add](Vec2.add.html) | Adds the specified vector to this vector. |
| [add_new](Vec2.add_new.html) | Adds the specified vector to this vector. |
| [angle_to](Vec2.angle_to.html) | Calculates the angle from *self* to another vector. |
| [cmpeq](Vec2.cmpeq.html) | Performs a vertical *==* comparison between *self* and *_vector*. |
| [cmpge](Vec2.cmpge.html) | Performs a vertical *>=* comparison between *self* and *_vector*. |
| [cmpgt](Vec2.cmpgt.html) | Performs a vertical *>* comparison between *self* and *_vector*. |
| [cmple](Vec2.cmple.html) | Performs a vertical *<=* comparison between *self* and *_vector*. |
| [cmplt](Vec2.cmplt.html) | Performs a vertical *<* comparison between *self* and *_vector*. |
| [cmpne](Vec2.cmpne.html) | Performs a vertical *!=* comparison between *self* and *_vector*. |
| [cross](Vec2.cross.html) | Returns the cross product of this vector and the specified vector. |
| [distance](Vec2.distance.html) | Calculates the distance between *self* and another vector |
| [dot](Vec2.dot.html) | Returns the dot product of this vector and the specified vector. |
| [extend](Vec2.extend.html) | Creates a new [Vec3](Vec3.html) from *self* and the given *z* value. |
| [is_normalized](Vec2.is_normalized.html) | Checks whether self is normalized. |
| [lerpy](Vec2.lerpy.html) | Linearly interpolates between two points. Interpolates between the points **self** and **_finish** by the interpolant **_amt**. The parameter **_amt** is clamped to the range [0, 1]. |
| [max_element](Vec2.max_element.html) | Calculates the horizontal maximum of *self*'s elements. |
| [max_elements](Vec2.max_elements.html) | Calculates the vertical maximum of *self*'s and *_vector*'s elements. |
| [min_element](Vec2.min_element.html) | Calculates the horizontal minimum of *self*'s elements. |
| [min_elements](Vec2.min_elements.html) | Calculates the vertical minimum of *self*'s and *_vector*'s elements. |
| [mirror](Vec2.mirror.html) | Mirrors the vector off the vector defined by a normal. |
| [negate](Vec2.negate.html) | Negates the vector. |
| [normalize](Vec2.normalize.html) | Normalizes the vector |
| [one](Vec2.one.html) | Creates a Vec2 with all elements set to 1. |
| [ortho](Vec2.ortho.html) | Returns a new orthogonal vector |
| [reflect](Vec2.reflect.html) | Reflects the vector off the vector defined by a mirror 'plane'. |
| [scalar_div](Vec2.scalar_div.html) | Divides every component of the vector by a scalar. |
| [scalar_mul](Vec2.scalar_mul.html) | Multiplies every component of the vector with a scalar. |
| [set](Vec2.set.html) | Replaces both components of the vector with new ones. |
| [sub](Vec2.sub.html) | Substracts the specified vector from this vector. |
| [sub_new](Vec2.sub_new.html) | Substracts the specified vector from this vector. |
| [to_string](Vec2.to_string.html) | Converts the components of *self* to a string. |
| [unit_x](Vec2.unit_x.html) | Creates a Vec2 with values { x: 1, y: 0 }. |
| [unit_y](Vec2.unit_y.html) | Creates a Vec2 with values { x: 0, y: 1 }. |
| [zero](Vec2.zero.html) | Creates a Vec2 with all elements set to 0. |

## Example
```gml
vec1 = new Vec2(2, 5);
```

## See also
[Example.say_hello](Example.say_hello.html)