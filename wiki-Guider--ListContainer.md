# class `Guider::ListContainer` {#class_guider_1_1_list_container}

```
class Guider::ListContainer
  : public Guider::Container
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setOrientation`](#class_guider_1_1_list_container_1a4f4b704c7b2e2f8ab478444f49efb7bb)`(bool horizontal)` | 
`public void `[`setBackgroundColor`](#class_guider_1_1_list_container_1a64d13adc7b2feed66ec8e723b3bdf4ff)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` | 
`public virtual void `[`addChild`](#class_guider_1_1_list_container_1a80533caa9ca777ba2fc2617213095816)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public virtual void `[`removeChild`](#class_guider_1_1_list_container_1a35d5313869528464a57cdda3f371cd60)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public void `[`removeChild`](#class_guider_1_1_list_container_1aed9bbe134b79f87e117c62117d2fe6d8)`(unsigned n)` | 
`public virtual void `[`clearChildren`](#class_guider_1_1_list_container_1a51f56a51f406c75d478fe235f45811b7)`()` | Clears all children.
`public size_t `[`getChildrenCount`](#class_guider_1_1_list_container_1a72ddbd41bc4acc8dbe5bc6ff101d0eca)`() const` | 
`public `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`getChild`](#class_guider_1_1_list_container_1ad13e39b1d33574271f36a4cf2efbce6e)`(unsigned i)` | 
`public virtual void `[`onMaskDraw`](#class_guider_1_1_list_container_1a08b166edecd5b87900953b8bf2da7538)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_list_container_1ad4684d7a1313ad1f920997cb1f108791)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual void `[`onRedraw`](#class_guider_1_1_list_container_1a9142e8261f8879188abc8bdf3d3cb13d)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Secondary callback for drawing.
`public virtual void `[`poke`](#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a)`()` | Updates element.
`public virtual void `[`onResize`](#class_guider_1_1_list_container_1aaef4edfeb6a4b8a0e2af067f1fda9ea2)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & lastBounds)` | Callback for bounds change.
`public virtual void `[`onChildStain`](#class_guider_1_1_list_container_1a6872a51392bc0dc0d01fc8ff2ffa650e)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` | Callback for childs invalidation.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_list_container_1a6c5297024534ee9264ddd2132de66622)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_list_container_1ace5c300b53ff92068c76a196e7f84d46)`()` | Returns iterator to first element.
`public virtual std::pair< `[`DimensionDesc](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_list_container_1a61487dd900e5ed864ebb0e6197e9b97e)`(const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & height)` | Measures components desired size.
`public  `[`ListContainer`](#class_guider_1_1_list_container_1abdc6816405c92c8c905c3e64ee23ce15)`()` | 
`public  `[`ListContainer`](#class_guider_1_1_list_container_1ac98cf73666980918f9d85b541bc6aefd)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & config,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & style)` | 

## Members

#### `public void `[`setOrientation`](#class_guider_1_1_list_container_1a4f4b704c7b2e2f8ab478444f49efb7bb)`(bool horizontal)` {#class_guider_1_1_list_container_1a4f4b704c7b2e2f8ab478444f49efb7bb}

#### `public void `[`setBackgroundColor`](#class_guider_1_1_list_container_1a64d13adc7b2feed66ec8e723b3bdf4ff)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` {#class_guider_1_1_list_container_1a64d13adc7b2feed66ec8e723b3bdf4ff}

#### `public virtual void `[`addChild`](#class_guider_1_1_list_container_1a80533caa9ca777ba2fc2617213095816)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_list_container_1a80533caa9ca777ba2fc2617213095816}

Adds child.

#### Parameters
* `child` <br/>

#### `public virtual void `[`removeChild`](#class_guider_1_1_list_container_1a35d5313869528464a57cdda3f371cd60)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_list_container_1a35d5313869528464a57cdda3f371cd60}

Removes child.

#### Parameters
* `child` <br/>

#### `public void `[`removeChild`](#class_guider_1_1_list_container_1aed9bbe134b79f87e117c62117d2fe6d8)`(unsigned n)` {#class_guider_1_1_list_container_1aed9bbe134b79f87e117c62117d2fe6d8}

#### `public virtual void `[`clearChildren`](#class_guider_1_1_list_container_1a51f56a51f406c75d478fe235f45811b7)`()` {#class_guider_1_1_list_container_1a51f56a51f406c75d478fe235f45811b7}

Clears all children.

#### `public size_t `[`getChildrenCount`](#class_guider_1_1_list_container_1a72ddbd41bc4acc8dbe5bc6ff101d0eca)`() const` {#class_guider_1_1_list_container_1a72ddbd41bc4acc8dbe5bc6ff101d0eca}

#### `public `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`getChild`](#class_guider_1_1_list_container_1ad13e39b1d33574271f36a4cf2efbce6e)`(unsigned i)` {#class_guider_1_1_list_container_1ad13e39b1d33574271f36a4cf2efbce6e}

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_list_container_1a08b166edecd5b87900953b8bf2da7538)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_list_container_1a08b166edecd5b87900953b8bf2da7538}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_list_container_1ad4684d7a1313ad1f920997cb1f108791)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_list_container_1ad4684d7a1313ad1f920997cb1f108791}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onRedraw`](#class_guider_1_1_list_container_1a9142e8261f8879188abc8bdf3d3cb13d)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_list_container_1a9142e8261f8879188abc8bdf3d3cb13d}

Secondary callback for drawing.

Enables custom drawing for components. Called every frame that component has invalidated visuals and should be entirely redrawn. Unlike onDraw, component should redraw itself completely. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`poke`](#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a)`()` {#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a}

Updates element.

When overriding, base [poke](#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a) should be called.

#### `public virtual void `[`onResize`](#class_guider_1_1_list_container_1aaef4edfeb6a4b8a0e2af067f1fda9ea2)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & lastBounds)` {#class_guider_1_1_list_container_1aaef4edfeb6a4b8a0e2af067f1fda9ea2}

Callback for bounds change.

Preferred way of handling is to mark internal structure as invalid and recalculate it in the next poke call. 

#### Parameters
* `lastBounds` bounds from before the change.

#### `public virtual void `[`onChildStain`](#class_guider_1_1_list_container_1a6872a51392bc0dc0d01fc8ff2ffa650e)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` {#class_guider_1_1_list_container_1a6872a51392bc0dc0d01fc8ff2ffa650e}

Callback for childs invalidation.

#### Parameters
* `c` child

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_list_container_1a6c5297024534ee9264ddd2132de66622)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` {#class_guider_1_1_list_container_1a6c5297024534ee9264ddd2132de66622}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_list_container_1ace5c300b53ff92068c76a196e7f84d46)`()` {#class_guider_1_1_list_container_1ace5c300b53ff92068c76a196e7f84d46}

Returns iterator to first element.

#### `public virtual std::pair< `[`DimensionDesc](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_list_container_1a61487dd900e5ed864ebb0e6197e9b97e)`(const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & height)` {#class_guider_1_1_list_container_1a61487dd900e5ed864ebb0e6197e9b97e}

Measures components desired size.

#### Parameters
* `width` Width sugesstion. 

* `height` Height suggestion. 

#### Returns
Measurements desired by component.

#### `public  `[`ListContainer`](#class_guider_1_1_list_container_1abdc6816405c92c8c905c3e64ee23ce15)`()` {#class_guider_1_1_list_container_1abdc6816405c92c8c905c3e64ee23ce15}

#### `public  `[`ListContainer`](#class_guider_1_1_list_container_1ac98cf73666980918f9d85b541bc6aefd)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & config,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & style)` {#class_guider_1_1_list_container_1ac98cf73666980918f9d85b541bc6aefd}

