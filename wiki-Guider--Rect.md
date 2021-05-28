# class `Guider::Rect` {#class_guider_1_1_rect}

Basic class representing rectangle.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`left`](#class_guider_1_1_rect_1a165bad96ca95e2d5e7998c44ea73845d) | 
`public float `[`top`](#class_guider_1_1_rect_1a1829cdd528ea3428a0f94b25abca4727) | 
`public float `[`width`](#class_guider_1_1_rect_1ab16f6cc04a0d81c9ab029cd685d32430) | 
`public float `[`height`](#class_guider_1_1_rect_1aeeef9ab5ade8cfecfb65cedbecf4a0c8) | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ae33ab0a640928bf0b2a7fbfdec222f29)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ad16a507f22c18421be80cd33d0a3125b)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` | 
`public bool `[`operator==`](#class_guider_1_1_rect_1a5b8c2c0c50a323b1b299e7cecd4adf6a)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` | 
`public bool `[`operator!=`](#class_guider_1_1_rect_1a0e2e15e675693d396a1f4d481c1be424)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator+=`](#class_guider_1_1_rect_1a5a396c164072e04863173e898634b996)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator-=`](#class_guider_1_1_rect_1afc66c15f30109520dadfab165116b118)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` `[`operator+`](#class_guider_1_1_rect_1a90ed4c4b456514d9ea3f261cf05283fe)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) const noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` `[`operator-`](#class_guider_1_1_rect_1a0107dd339a5cfec07d610d52e3fec953)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) const noexcept` | 
`public bool `[`intersects`](#class_guider_1_1_rect_1a985632503b1a92036fe01effda22ad6d)`(const `[`Rect`](#class_guider_1_1_rect)` & rect) const noexcept` | Checks if 2 rects intersects.
`public bool `[`contains`](#class_guider_1_1_rect_1aba489943f3d46fb792510fd780bb4642)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & point) const noexcept` | Checks if rect cointains point.
`public `[`Rect`](#class_guider_1_1_rect)` `[`at`](#class_guider_1_1_rect_1aeb8ef43ddff4686047bb21bf817880bf)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & pos) const noexcept` | Returns copy of rect with top left corner at pos.
`public `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` `[`position`](#class_guider_1_1_rect_1a0ecded88ab40f021356f17932b16f456)`() const noexcept` | Returns top left corner as point.
`public `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` `[`size`](#class_guider_1_1_rect_1a40c77c88f425115ac1a4f040ed45b980)`() const noexcept` | Returns size of the rect as vector.
`public  `[`Rect`](#class_guider_1_1_rect_1a97a6caabb8bcfa823bab9d0d32feb384)`()` | 
`public  `[`Rect`](#class_guider_1_1_rect_1acd4aff021b2db2c7460a2c042ca1a1ba)`(float l,float t,float w,float h)` | 
`public  `[`Rect`](#class_guider_1_1_rect_1a29ebe4cc17674443287ecd193cb0d864)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` | 
`public  `[`Rect`](#class_guider_1_1_rect_1afcf947f9ba55fd26f6c436f8d328898f)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` | 

## Members

#### `public float `[`left`](#class_guider_1_1_rect_1a165bad96ca95e2d5e7998c44ea73845d) {#class_guider_1_1_rect_1a165bad96ca95e2d5e7998c44ea73845d}

#### `public float `[`top`](#class_guider_1_1_rect_1a1829cdd528ea3428a0f94b25abca4727) {#class_guider_1_1_rect_1a1829cdd528ea3428a0f94b25abca4727}

#### `public float `[`width`](#class_guider_1_1_rect_1ab16f6cc04a0d81c9ab029cd685d32430) {#class_guider_1_1_rect_1ab16f6cc04a0d81c9ab029cd685d32430}

#### `public float `[`height`](#class_guider_1_1_rect_1aeeef9ab5ade8cfecfb65cedbecf4a0c8) {#class_guider_1_1_rect_1aeeef9ab5ade8cfecfb65cedbecf4a0c8}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ae33ab0a640928bf0b2a7fbfdec222f29)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` {#class_guider_1_1_rect_1ae33ab0a640928bf0b2a7fbfdec222f29}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ad16a507f22c18421be80cd33d0a3125b)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` {#class_guider_1_1_rect_1ad16a507f22c18421be80cd33d0a3125b}

#### `public bool `[`operator==`](#class_guider_1_1_rect_1a5b8c2c0c50a323b1b299e7cecd4adf6a)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` {#class_guider_1_1_rect_1a5b8c2c0c50a323b1b299e7cecd4adf6a}

#### `public bool `[`operator!=`](#class_guider_1_1_rect_1a0e2e15e675693d396a1f4d481c1be424)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` {#class_guider_1_1_rect_1a0e2e15e675693d396a1f4d481c1be424}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator+=`](#class_guider_1_1_rect_1a5a396c164072e04863173e898634b996)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) noexcept` {#class_guider_1_1_rect_1a5a396c164072e04863173e898634b996}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator-=`](#class_guider_1_1_rect_1afc66c15f30109520dadfab165116b118)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) noexcept` {#class_guider_1_1_rect_1afc66c15f30109520dadfab165116b118}

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`operator+`](#class_guider_1_1_rect_1a90ed4c4b456514d9ea3f261cf05283fe)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) const noexcept` {#class_guider_1_1_rect_1a90ed4c4b456514d9ea3f261cf05283fe}

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`operator-`](#class_guider_1_1_rect_1a0107dd339a5cfec07d610d52e3fec953)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & offset) const noexcept` {#class_guider_1_1_rect_1a0107dd339a5cfec07d610d52e3fec953}

#### `public bool `[`intersects`](#class_guider_1_1_rect_1a985632503b1a92036fe01effda22ad6d)`(const `[`Rect`](#class_guider_1_1_rect)` & rect) const noexcept` {#class_guider_1_1_rect_1a985632503b1a92036fe01effda22ad6d}

Checks if 2 rects intersects.

#### `public bool `[`contains`](#class_guider_1_1_rect_1aba489943f3d46fb792510fd780bb4642)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & point) const noexcept` {#class_guider_1_1_rect_1aba489943f3d46fb792510fd780bb4642}

Checks if rect cointains point.

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`at`](#class_guider_1_1_rect_1aeb8ef43ddff4686047bb21bf817880bf)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & pos) const noexcept` {#class_guider_1_1_rect_1aeb8ef43ddff4686047bb21bf817880bf}

Returns copy of rect with top left corner at pos.

#### `public `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` `[`position`](#class_guider_1_1_rect_1a0ecded88ab40f021356f17932b16f456)`() const noexcept` {#class_guider_1_1_rect_1a0ecded88ab40f021356f17932b16f456}

Returns top left corner as point.

#### `public `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` `[`size`](#class_guider_1_1_rect_1a40c77c88f425115ac1a4f040ed45b980)`() const noexcept` {#class_guider_1_1_rect_1a40c77c88f425115ac1a4f040ed45b980}

Returns size of the rect as vector.

#### `public  `[`Rect`](#class_guider_1_1_rect_1a97a6caabb8bcfa823bab9d0d32feb384)`()` {#class_guider_1_1_rect_1a97a6caabb8bcfa823bab9d0d32feb384}

#### `public  `[`Rect`](#class_guider_1_1_rect_1acd4aff021b2db2c7460a2c042ca1a1ba)`(float l,float t,float w,float h)` {#class_guider_1_1_rect_1acd4aff021b2db2c7460a2c042ca1a1ba}

#### `public  `[`Rect`](#class_guider_1_1_rect_1a29ebe4cc17674443287ecd193cb0d864)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` {#class_guider_1_1_rect_1a29ebe4cc17674443287ecd193cb0d864}

#### `public  `[`Rect`](#class_guider_1_1_rect_1afcf947f9ba55fd26f6c436f8d328898f)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` {#class_guider_1_1_rect_1afcf947f9ba55fd26f6c436f8d328898f}

