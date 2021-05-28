# class `Guider::ConstraintsContainer` {#class_guider_1_1_constraints_container}

```
class Guider::ConstraintsContainer
  : public Guider::Container
  : public std::enable_shared_from_this< ConstraintsContainer >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setBackgroundColor`](#class_guider_1_1_constraints_container_1adb7b1595de9d8f379208abd8460c1ccd)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` | Sets background color and invalidates visuals. All colors except that are not fully transparent are converted to fully opaque. Forces visual invalidation.
`public virtual void `[`poke`](#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115)`()` | Updates element.
`public virtual void `[`onResize`](#class_guider_1_1_constraints_container_1ad1ad03054297c5af081fb1869a3e18ce)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & lastBounds)` | Callback for bounds change.
`public virtual void `[`onChildStain`](#class_guider_1_1_constraints_container_1aeafc83453b8c561188ac9bba5f412354)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` | Callback for childs invalidation.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_constraints_container_1a37f2400b380f091acaa88e78406b1482)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public virtual bool `[`handleEvent`](#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` | Processes event.
`public virtual std::pair< `[`DimensionDesc](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_constraints_container_1a40428c03167f1973d682cf63164e63fb)`(const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & height)` | Measures components desired size.
`public virtual void `[`removeChild`](#class_guider_1_1_constraints_container_1ac3db9e2637284f7c666ff0c35d8e9e41)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public virtual void `[`clearChildren`](#class_guider_1_1_constraints_container_1a1e56ca951f6e0e5ed5377f6abe3c60e7)`()` | Clears all children.
`public virtual void `[`addChild`](#class_guider_1_1_constraints_container_1a834724c81cf232034a8227c1de797f8d)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_constraints_container_1a3b38a40572ccfd4bddab6d220cbfedff)`()` | Returns iterator to first element.
`public std::unique_ptr< `[`RegularConstraintBuilder`](wiki-Guider--ConstraintsContainer--RegularConstraintBuilder.md#class_guider_1_1_constraints_container_1_1_regular_constraint_builder)` > `[`addConstraint`](#class_guider_1_1_constraints_container_1a7fb36e98da84ee9cfb24336257490e1e)`(`[`Constraint::Orientation`](wiki-Guider--ConstraintsContainer--Constraint.md#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool constOffset)` | Creates regural constraint for given element.
`public std::unique_ptr< `[`ChainConstraintBuilder`](wiki-Guider--ConstraintsContainer--ChainConstraintBuilder.md#class_guider_1_1_constraints_container_1_1_chain_constraint_builder)` > `[`addChainConstraint`](#class_guider_1_1_constraints_container_1a7f28ca26767f78da9108bbc68bf586db)`(`[`Constraint::Orientation`](wiki-Guider--ConstraintsContainer--Constraint.md#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const std::vector< `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` > & targets,bool constOffset)` | Creates chain constraint for given element.
`public virtual void `[`onMaskDraw`](#class_guider_1_1_constraints_container_1ad6498c54fcdb353c99421b93ad4da712)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_constraints_container_1a370cbae7b717bd99e31f229faa3bb7d9)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual void `[`onRedraw`](#class_guider_1_1_constraints_container_1a2d1acf67076551fc9af9af9db2c5de59)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Secondary callback for drawing.
`public virtual void `[`postXmlConstruction`](#class_guider_1_1_constraints_container_1a290067515f572fc304004a45f0603820)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & m,const XML::Tag & config,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` | 
`public  `[`ConstraintsContainer`](#class_guider_1_1_constraints_container_1af98c271536aa002e155ed61bff623132)`()` | 

## Members

#### `public void `[`setBackgroundColor`](#class_guider_1_1_constraints_container_1adb7b1595de9d8f379208abd8460c1ccd)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` {#class_guider_1_1_constraints_container_1adb7b1595de9d8f379208abd8460c1ccd}

Sets background color and invalidates visuals. All colors except that are not fully transparent are converted to fully opaque. Forces visual invalidation.

#### Parameters
* `color` new background color.

#### `public virtual void `[`poke`](#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115)`()` {#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115}

Updates element.

When overriding, base [poke](#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115) should be called.

#### `public virtual void `[`onResize`](#class_guider_1_1_constraints_container_1ad1ad03054297c5af081fb1869a3e18ce)`(const `[`Rect`](wiki-Guider--Rect.md#class_guider_1_1_rect)` & lastBounds)` {#class_guider_1_1_constraints_container_1ad1ad03054297c5af081fb1869a3e18ce}

Callback for bounds change.

Preferred way of handling is to mark internal structure as invalid and recalculate it in the next poke call. 

#### Parameters
* `lastBounds` bounds from before the change.

#### `public virtual void `[`onChildStain`](#class_guider_1_1_constraints_container_1aeafc83453b8c561188ac9bba5f412354)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` {#class_guider_1_1_constraints_container_1aeafc83453b8c561188ac9bba5f412354}

Callback for childs invalidation.

#### Parameters
* `c` child

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_constraints_container_1a37f2400b380f091acaa88e78406b1482)`(`[`Component`](wiki-Guider.md#class_guider_1_1_component)` & c)` {#class_guider_1_1_constraints_container_1a37f2400b380f091acaa88e78406b1482}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` {#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0}

Processes event.

When overriding, base [handleEvent](#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0) should be called. 

#### Parameters
* `event` 

#### Returns
True when event should not be futher processed.

#### `public virtual std::pair< `[`DimensionDesc](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_constraints_container_1a40428c03167f1973d682cf63164e63fb)`(const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](wiki-Guider--Component--DimensionDesc.md#class_guider_1_1_component_1_1_dimension_desc)` & height)` {#class_guider_1_1_constraints_container_1a40428c03167f1973d682cf63164e63fb}

Measures components desired size.

#### Parameters
* `width` Width sugesstion. 

* `height` Height suggestion. 

#### Returns
Measurements desired by component.

#### `public virtual void `[`removeChild`](#class_guider_1_1_constraints_container_1ac3db9e2637284f7c666ff0c35d8e9e41)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_constraints_container_1ac3db9e2637284f7c666ff0c35d8e9e41}

Removes child.

#### Parameters
* `child` <br/>

#### `public virtual void `[`clearChildren`](#class_guider_1_1_constraints_container_1a1e56ca951f6e0e5ed5377f6abe3c60e7)`()` {#class_guider_1_1_constraints_container_1a1e56ca951f6e0e5ed5377f6abe3c60e7}

Clears all children.

#### `public virtual void `[`addChild`](#class_guider_1_1_constraints_container_1a834724c81cf232034a8227c1de797f8d)`(const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_constraints_container_1a834724c81cf232034a8227c1de797f8d}

Adds child.

#### Parameters
* `child` <br/>

#### `public virtual `[`Iterator`](wiki-Guider--Container--Iterator.md#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_constraints_container_1a3b38a40572ccfd4bddab6d220cbfedff)`()` {#class_guider_1_1_constraints_container_1a3b38a40572ccfd4bddab6d220cbfedff}

Returns iterator to first element.

#### `public std::unique_ptr< `[`RegularConstraintBuilder`](wiki-Guider--ConstraintsContainer--RegularConstraintBuilder.md#class_guider_1_1_constraints_container_1_1_regular_constraint_builder)` > `[`addConstraint`](#class_guider_1_1_constraints_container_1a7fb36e98da84ee9cfb24336257490e1e)`(`[`Constraint::Orientation`](wiki-Guider--ConstraintsContainer--Constraint.md#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool constOffset)` {#class_guider_1_1_constraints_container_1a7fb36e98da84ee9cfb24336257490e1e}

Creates regural constraint for given element.

#### Parameters
* `orientation` either Vertical or Horizontal, 

* `target` target, 

* `constOffset` if true, size of target is calculated based on offset from edges, otherwise offset is calculated based on size, 

#### Returns
Returns wrapper for created constraint.

#### `public std::unique_ptr< `[`ChainConstraintBuilder`](wiki-Guider--ConstraintsContainer--ChainConstraintBuilder.md#class_guider_1_1_constraints_container_1_1_chain_constraint_builder)` > `[`addChainConstraint`](#class_guider_1_1_constraints_container_1a7f28ca26767f78da9108bbc68bf586db)`(`[`Constraint::Orientation`](wiki-Guider--ConstraintsContainer--Constraint.md#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const std::vector< `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` > & targets,bool constOffset)` {#class_guider_1_1_constraints_container_1a7f28ca26767f78da9108bbc68bf586db}

Creates chain constraint for given element.

#### Parameters
* `orientation` either Vertical or Horizontal, 

* `targets` targets, 

* `constOffset` if true, size of target is calculated based on offset from edges, otherwise offset is calculated based on size. 

#### Returns
Returns wrapper for created constraint.

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_constraints_container_1ad6498c54fcdb353c99421b93ad4da712)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_constraints_container_1ad6498c54fcdb353c99421b93ad4da712}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_constraints_container_1a370cbae7b717bd99e31f229faa3bb7d9)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_constraints_container_1a370cbae7b717bd99e31f229faa3bb7d9}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onRedraw`](#class_guider_1_1_constraints_container_1a2d1acf67076551fc9af9af9db2c5de59)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_constraints_container_1a2d1acf67076551fc9af9af9db2c5de59}

Secondary callback for drawing.

Enables custom drawing for components. Called every frame that component has invalidated visuals and should be entirely redrawn. Unlike onDraw, component should redraw itself completely. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`postXmlConstruction`](#class_guider_1_1_constraints_container_1a290067515f572fc304004a45f0603820)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & m,const XML::Tag & config,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_constraints_container_1a290067515f572fc304004a45f0603820}

#### `public  `[`ConstraintsContainer`](#class_guider_1_1_constraints_container_1af98c271536aa002e155ed61bff623132)`()` {#class_guider_1_1_constraints_container_1af98c271536aa002e155ed61bff623132}

