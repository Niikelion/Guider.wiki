# class `Guider::Resources::TextResource` {#class_guider_1_1_resources_1_1_text_resource}

```
class Guider::Resources::TextResource
  : public Guider::Resources::Drawable
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`verticalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a517c3bfdfddd9d8c4b9e027490673061) | 
`public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`horizontalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a73e9734f13cca2f0308fbc25b2ac13d8) | 
`public void `[`setText`](#class_guider_1_1_resources_1_1_text_resource_1aa0126f923dbc1d127725b7eba196c554)`(const std::string & text)` | 
`public void `[`setTextSize`](#class_guider_1_1_resources_1_1_text_resource_1a9ab1300d09a578f6be0c36fd5e9d10cc)`(float size)` | 
`public void `[`setFont`](#class_guider_1_1_resources_1_1_text_resource_1a8558aa66b553b113a39e2f0901f80814)`(const `[`FontResource`](wiki-Guider--Resources--FontResource.md#class_guider_1_1_resources_1_1_font_resource)` & font)` | 
`public void `[`setColor`](#class_guider_1_1_resources_1_1_text_resource_1a99cda26789a9a24333ac0b0728ca5aff)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` | 
`public float `[`getLineHeight`](#class_guider_1_1_resources_1_1_text_resource_1a01a24cd5c79251e74751db516671f3fc)`() const` | 
`public float `[`getLineWidth`](#class_guider_1_1_resources_1_1_text_resource_1a680c356a7a16ea58f4b205da65834d59)`() const` | 
`public `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` `[`getAdjustedRect`](#class_guider_1_1_resources_1_1_text_resource_1a1524f2a592c817f2fdb7ff459664ffd3)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & r)` | 
`public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1a6cf195b541e62ff47b78c8e67388a272)`()` | 
`public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1af3a9f6b174c82e2196219bead4c5d205)`(`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` | 

## Members

#### `public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`verticalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a517c3bfdfddd9d8c4b9e027490673061) {#class_guider_1_1_resources_1_1_text_resource_1a517c3bfdfddd9d8c4b9e027490673061}

#### `public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`horizontalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a73e9734f13cca2f0308fbc25b2ac13d8) {#class_guider_1_1_resources_1_1_text_resource_1a73e9734f13cca2f0308fbc25b2ac13d8}

#### `public void `[`setText`](#class_guider_1_1_resources_1_1_text_resource_1aa0126f923dbc1d127725b7eba196c554)`(const std::string & text)` {#class_guider_1_1_resources_1_1_text_resource_1aa0126f923dbc1d127725b7eba196c554}

#### `public void `[`setTextSize`](#class_guider_1_1_resources_1_1_text_resource_1a9ab1300d09a578f6be0c36fd5e9d10cc)`(float size)` {#class_guider_1_1_resources_1_1_text_resource_1a9ab1300d09a578f6be0c36fd5e9d10cc}

#### `public void `[`setFont`](#class_guider_1_1_resources_1_1_text_resource_1a8558aa66b553b113a39e2f0901f80814)`(const `[`FontResource`](wiki-Guider--Resources--FontResource.md#class_guider_1_1_resources_1_1_font_resource)` & font)` {#class_guider_1_1_resources_1_1_text_resource_1a8558aa66b553b113a39e2f0901f80814}

#### `public void `[`setColor`](#class_guider_1_1_resources_1_1_text_resource_1a99cda26789a9a24333ac0b0728ca5aff)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` {#class_guider_1_1_resources_1_1_text_resource_1a99cda26789a9a24333ac0b0728ca5aff}

#### `public float `[`getLineHeight`](#class_guider_1_1_resources_1_1_text_resource_1a01a24cd5c79251e74751db516671f3fc)`() const` {#class_guider_1_1_resources_1_1_text_resource_1a01a24cd5c79251e74751db516671f3fc}

#### `public float `[`getLineWidth`](#class_guider_1_1_resources_1_1_text_resource_1a680c356a7a16ea58f4b205da65834d59)`() const` {#class_guider_1_1_resources_1_1_text_resource_1a680c356a7a16ea58f4b205da65834d59}

#### `public `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` `[`getAdjustedRect`](#class_guider_1_1_resources_1_1_text_resource_1a1524f2a592c817f2fdb7ff459664ffd3)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & r)` {#class_guider_1_1_resources_1_1_text_resource_1a1524f2a592c817f2fdb7ff459664ffd3}

#### `public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1a6cf195b541e62ff47b78c8e67388a272)`()` {#class_guider_1_1_resources_1_1_text_resource_1a6cf195b541e62ff47b78c8e67388a272}

#### `public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1af3a9f6b174c82e2196219bead4c5d205)`(`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` {#class_guider_1_1_resources_1_1_text_resource_1af3a9f6b174c82e2196219bead4c5d205}

