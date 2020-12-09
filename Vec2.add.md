# add

<span class="badge badge-secondary">function</span>

```gml
add(_vector)
```

## Description
Adds the specified vector to this vector.

## Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| _vector | `vec2` | The vector being added. |

## Returns
`vec2` *self*

## Example
```gml
vec1 = new Vec2(10, 10);
vec2 = new Vec2(8, 6);
vec1.add(vec2);
show_debug_message(vec1);  // Result: { x : 18, y : 16 }
```