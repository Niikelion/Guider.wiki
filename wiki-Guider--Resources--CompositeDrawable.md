# class `Guider::Resources::CompositeDrawable` {#class_guider_1_1_resources_1_1_composite_drawable}

```
class Guider::Resources::CompositeDrawable
  : public Guider::Resources::Drawable
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`draw`](#class_guider_1_1_resources_1_1_composite_drawable_1a79ff05a175816ada0b4303ed7c7cdb77)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas,const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & bounds)` | Draws resource on given canvas with provided size and position.
`public inline  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1a422be19b64205cb6a564ce59313da543)`(uint64_t id,const std::vector< `[`ElementData`](wiki-Guider--Resources--CompositeDrawable--ElementData.md#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data)` > & drawables)` | 
`public  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1ae2772903576bc3f142f8acb9ee8a6bc2)`(const `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable)` &) = default` | 

## Members

#### `public virtual void `[`draw`](#class_guider_1_1_resources_1_1_composite_drawable_1a79ff05a175816ada0b4303ed7c7cdb77)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas,const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & bounds)` {#class_guider_1_1_resources_1_1_composite_drawable_1a79ff05a175816ada0b4303ed7c7cdb77}

Draws resource on given canvas with provided size and position.

Drawable may not fill entire rect but it should not draw outside it. 
#### Parameters
* `canvas` Canvas. 

* `bounds` Drawing area for drawable.

#### `public inline  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1a422be19b64205cb6a564ce59313da543)`(uint64_t id,const std::vector< `[`ElementData`](wiki-Guider--Resources--CompositeDrawable--ElementData.md#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data)` > & drawables)` {#class_guider_1_1_resources_1_1_composite_drawable_1a422be19b64205cb6a564ce59313da543}

#### `public  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1ae2772903576bc3f142f8acb9ee8a6bc2)`(const `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable)` &) = default` {#class_guider_1_1_resources_1_1_composite_drawable_1ae2772903576bc3f142f8acb9ee8a6bc2}

