# class `Guider::RectangleShapeComponent` {#class_guider_1_1_rectangle_shape_component}

```
class Guider::RectangleShapeComponent
  : public Guider::Component
```  

Simple solid color rectangle.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setColor`](#class_guider_1_1_rectangle_shape_component_1a90a5de52107cb89d7cdd1c9d4ab622b5)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & c)` | Sets color.
`public `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` `[`getColor`](#class_guider_1_1_rectangle_shape_component_1aa565accffb47c6bfb14d304b5d8dfc86)`() const noexcept` | Returns color.
`public virtual void `[`onDraw`](#class_guider_1_1_rectangle_shape_component_1a53897f646ed08a8e1cd146c8c01e22b4)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual bool `[`handleEvent`](#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` | Processes event.
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1aa23c85cee3d17a39cbe3c5186f660431)`()` | 
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6c32b9c9cc8432439040d8ca49eb9b28)`(`[`SizingMode`](wiki-Guider.md#class_guider_1_1_component_1aaead79dd661649a1dd89c545ae50a882)` mode,const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & c)` | Constructs rectangle from sizing modes and color.
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6df53afefcc3eb2788b7241aa35d78f6)`(float w,float h,const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & c)` | Constructs rectangle from size and color.
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a2049caa77ba33bda0c86f4039c60f415)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` | Constructs rectangle from xml.

## Members

#### `public void `[`setColor`](#class_guider_1_1_rectangle_shape_component_1a90a5de52107cb89d7cdd1c9d4ab622b5)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & c)` {#class_guider_1_1_rectangle_shape_component_1a90a5de52107cb89d7cdd1c9d4ab622b5}

Sets color.

#### Parameters
* `c` Color.

#### `public `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` `[`getColor`](#class_guider_1_1_rectangle_shape_component_1aa565accffb47c6bfb14d304b5d8dfc86)`() const noexcept` {#class_guider_1_1_rectangle_shape_component_1aa565accffb47c6bfb14d304b5d8dfc86}

Returns color.

#### `public virtual void `[`onDraw`](#class_guider_1_1_rectangle_shape_component_1a53897f646ed08a8e1cd146c8c01e22b4)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_rectangle_shape_component_1a53897f646ed08a8e1cd146c8c01e22b4}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` {#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355}

Processes event.

When overriding, base [handleEvent](#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355) should be called. 

#### Parameters
* `event` 

#### Returns
True when event should not be futher processed.

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1aa23c85cee3d17a39cbe3c5186f660431)`()` {#class_guider_1_1_rectangle_shape_component_1aa23c85cee3d17a39cbe3c5186f660431}

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6c32b9c9cc8432439040d8ca49eb9b28)`(`[`SizingMode`](wiki-Guider.md#class_guider_1_1_component_1aaead79dd661649a1dd89c545ae50a882)` mode,const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & c)` {#class_guider_1_1_rectangle_shape_component_1a6c32b9c9cc8432439040d8ca49eb9b28}

Constructs rectangle from sizing modes and color.

#### Parameters
* `mode` Sizing modes. 

* `c` Fill color.

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6df53afefcc3eb2788b7241aa35d78f6)`(float w,float h,const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & c)` {#class_guider_1_1_rectangle_shape_component_1a6df53afefcc3eb2788b7241aa35d78f6}

Constructs rectangle from size and color.

#### Parameters
* `w` Width. 

* `h` Height. 

* `c` Fill color.

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a2049caa77ba33bda0c86f4039c60f415)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_rectangle_shape_component_1a2049caa77ba33bda0c86f4039c60f415}

Constructs rectangle from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

