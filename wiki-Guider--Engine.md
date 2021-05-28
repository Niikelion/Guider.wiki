# class `Guider::Engine` {#class_guider_1_1_engine}

```
class Guider::Engine
  : public Guider::Container
```  

Gui engine.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`addChild`](#class_guider_1_1_engine_1a9a521062e6559269ab5c3a67319dc6d0)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public virtual void `[`removeChild`](#class_guider_1_1_engine_1ab1a09d7c98dbd6a7073c29948d7defc4)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public virtual void `[`clearChildren`](#class_guider_1_1_engine_1a82b368f5ebd4a2ab2311456390ab2a04)`()` | Clears all children.
`public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_engine_1acee0f3012918c41340ee24732ca4aa07)`()` | Returns iterator to first element.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_engine_1a9ef9294a321fb347c9a2f6ea5a27c88d)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public void `[`resize`](#class_guider_1_1_engine_1a91d7d0bca8efd15a4476f833f4b693c8)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & size)` | Resizes gui.
`public void `[`update`](#class_guider_1_1_engine_1ab065cf36752ca573d73c1c8b915b745f)`()` | Updates gui.
`public virtual void `[`onMaskDraw`](#class_guider_1_1_engine_1a82f873f42268ccd17988fa40844ce830)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_engine_1a0b257bb657561daaaf83388c0c6e4512)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual void `[`onRedraw`](#class_guider_1_1_engine_1ada1482c5fd85cf0f7aee12fe9c2caa75)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Secondary callback for drawing.
`public void `[`draw`](#class_guider_1_1_engine_1afc8db26ee99873715548ce9141ec68b0)`()` | Draws gui.
`public  `[`Engine`](#class_guider_1_1_engine_1aee0b4ef9b678e8d22489269839957167)`(`[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & b)` | 
`public  `[`Engine`](#class_guider_1_1_engine_1a7dafeba6d62e216ea214777b0842db20)`(`[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & b,const std::shared_ptr< `[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` > & c)` | 

## Members

#### `public virtual void `[`addChild`](#class_guider_1_1_engine_1a9a521062e6559269ab5c3a67319dc6d0)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_engine_1a9a521062e6559269ab5c3a67319dc6d0}

Adds child.

#### Parameters
* `child` <br/>

#### `public virtual void `[`removeChild`](#class_guider_1_1_engine_1ab1a09d7c98dbd6a7073c29948d7defc4)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_engine_1ab1a09d7c98dbd6a7073c29948d7defc4}

Removes child.

#### Parameters
* `child` <br/>

#### `public virtual void `[`clearChildren`](#class_guider_1_1_engine_1a82b368f5ebd4a2ab2311456390ab2a04)`()` {#class_guider_1_1_engine_1a82b368f5ebd4a2ab2311456390ab2a04}

Clears all children.

#### `public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_engine_1acee0f3012918c41340ee24732ca4aa07)`()` {#class_guider_1_1_engine_1acee0f3012918c41340ee24732ca4aa07}

Returns iterator to first element.

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_engine_1a9ef9294a321fb347c9a2f6ea5a27c88d)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` {#class_guider_1_1_engine_1a9ef9294a321fb347c9a2f6ea5a27c88d}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public void `[`resize`](#class_guider_1_1_engine_1a91d7d0bca8efd15a4476f833f4b693c8)`(const `[`Vec2`](wiki-Guider--Vec2.md#class_guider_1_1_vec2)` & size)` {#class_guider_1_1_engine_1a91d7d0bca8efd15a4476f833f4b693c8}

Resizes gui.

#### Parameters
* `size` <br/>

#### `public void `[`update`](#class_guider_1_1_engine_1ab065cf36752ca573d73c1c8b915b745f)`()` {#class_guider_1_1_engine_1ab065cf36752ca573d73c1c8b915b745f}

Updates gui.

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_engine_1a82f873f42268ccd17988fa40844ce830)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_engine_1a82f873f42268ccd17988fa40844ce830}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_engine_1a0b257bb657561daaaf83388c0c6e4512)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_engine_1a0b257bb657561daaaf83388c0c6e4512}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onRedraw`](#class_guider_1_1_engine_1ada1482c5fd85cf0f7aee12fe9c2caa75)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_engine_1ada1482c5fd85cf0f7aee12fe9c2caa75}

Secondary callback for drawing.

Enables custom drawing for components. Called every frame that component has invalidated visuals and should be entirely redrawn. Unlike onDraw, component should redraw itself completely. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public void `[`draw`](#class_guider_1_1_engine_1afc8db26ee99873715548ce9141ec68b0)`()` {#class_guider_1_1_engine_1afc8db26ee99873715548ce9141ec68b0}

Draws gui.

#### `public  `[`Engine`](#class_guider_1_1_engine_1aee0b4ef9b678e8d22489269839957167)`(`[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & b)` {#class_guider_1_1_engine_1aee0b4ef9b678e8d22489269839957167}

#### `public  `[`Engine`](#class_guider_1_1_engine_1a7dafeba6d62e216ea214777b0842db20)`(`[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & b,const std::shared_ptr< `[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` > & c)` {#class_guider_1_1_engine_1a7dafeba6d62e216ea214777b0842db20}

