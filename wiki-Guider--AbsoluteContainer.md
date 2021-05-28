# class `Guider::AbsoluteContainer` {#class_guider_1_1_absolute_container}

```
class Guider::AbsoluteContainer
  : public Guider::Container
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`addChild`](#class_guider_1_1_absolute_container_1a24557d532f2134f9e7202eab7d833235)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public void `[`addChild`](#class_guider_1_1_absolute_container_1a40cf3510faa6ac8dfa38201f19c2db1a)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child,float x,float y)` | 
`public virtual void `[`removeChild`](#class_guider_1_1_absolute_container_1a668af4a6cb5949efff5b05687ff8ea42)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public virtual void `[`clearChildren`](#class_guider_1_1_absolute_container_1a323d6028a42b0fb50dadf2e6c30168b0)`()` | Clears all children.
`public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_absolute_container_1acdc3f144cf0add85a193e6c7fea185d0)`()` | Returns iterator to first element.
`public virtual void `[`poke`](#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba)`()` | Updates element.
`public virtual void `[`onResize`](#class_guider_1_1_absolute_container_1ade1ac3358507d265e4eaf3fe237ccadb)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & lastBounds)` | Callback for bounds change.
`public virtual void `[`onChildStain`](#class_guider_1_1_absolute_container_1a2a3673b4eb764a916444c1f3b91c3fa9)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` | Callback for childs invalidation.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_absolute_container_1a6eeae88e4fe6695f4d2dfd1374711a25)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public virtual void `[`onMaskDraw`](#class_guider_1_1_absolute_container_1a96659c2e24107ef5ed5a4fc5c34e4af7)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_absolute_container_1ae6a78b94a818721c6285d14e6da23c97)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.

## Members

#### `public virtual void `[`addChild`](#class_guider_1_1_absolute_container_1a24557d532f2134f9e7202eab7d833235)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_absolute_container_1a24557d532f2134f9e7202eab7d833235}

Adds child.

#### Parameters
* `child` <br/>

#### `public void `[`addChild`](#class_guider_1_1_absolute_container_1a40cf3510faa6ac8dfa38201f19c2db1a)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child,float x,float y)` {#class_guider_1_1_absolute_container_1a40cf3510faa6ac8dfa38201f19c2db1a}

#### `public virtual void `[`removeChild`](#class_guider_1_1_absolute_container_1a668af4a6cb5949efff5b05687ff8ea42)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_absolute_container_1a668af4a6cb5949efff5b05687ff8ea42}

Removes child.

#### Parameters
* `child` <br/>

#### `public virtual void `[`clearChildren`](#class_guider_1_1_absolute_container_1a323d6028a42b0fb50dadf2e6c30168b0)`()` {#class_guider_1_1_absolute_container_1a323d6028a42b0fb50dadf2e6c30168b0}

Clears all children.

#### `public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_absolute_container_1acdc3f144cf0add85a193e6c7fea185d0)`()` {#class_guider_1_1_absolute_container_1acdc3f144cf0add85a193e6c7fea185d0}

Returns iterator to first element.

#### `public virtual void `[`poke`](#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba)`()` {#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba}

Updates element.

When overriding, base [poke](#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba) should be called.

#### `public virtual void `[`onResize`](#class_guider_1_1_absolute_container_1ade1ac3358507d265e4eaf3fe237ccadb)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & lastBounds)` {#class_guider_1_1_absolute_container_1ade1ac3358507d265e4eaf3fe237ccadb}

Callback for bounds change.

Preferred way of handling is to mark internal structure as invalid and recalculate it in the next poke call. 

#### Parameters
* `lastBounds` bounds from before the change.

#### `public virtual void `[`onChildStain`](#class_guider_1_1_absolute_container_1a2a3673b4eb764a916444c1f3b91c3fa9)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` {#class_guider_1_1_absolute_container_1a2a3673b4eb764a916444c1f3b91c3fa9}

Callback for childs invalidation.

#### Parameters
* `c` child

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_absolute_container_1a6eeae88e4fe6695f4d2dfd1374711a25)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` {#class_guider_1_1_absolute_container_1a6eeae88e4fe6695f4d2dfd1374711a25}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_absolute_container_1a96659c2e24107ef5ed5a4fc5c34e4af7)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_absolute_container_1a96659c2e24107ef5ed5a4fc5c34e4af7}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_absolute_container_1ae6a78b94a818721c6285d14e6da23c97)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_absolute_container_1ae6a78b94a818721c6285d14e6da23c97}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

