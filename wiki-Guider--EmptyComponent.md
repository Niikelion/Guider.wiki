# class `Guider::EmptyComponent` {#class_guider_1_1_empty_component}

```
class Guider::EmptyComponent
  : public Guider::Component
```  

Empty component.

EmptyComponent will try to maintain size equal to zero.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual void `[`onDraw`](#class_guider_1_1_empty_component_1a1085d91afd7431203106869295155ee5)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a74bfd3a59f7b9d5e13bd4783584d8fae)`() = default` | 
`public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a64682a6fc627faabb4c49cf4eb15af48)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` | Constructs component from xml.

## Members

#### `public inline virtual void `[`onDraw`](#class_guider_1_1_empty_component_1a1085d91afd7431203106869295155ee5)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_empty_component_1a1085d91afd7431203106869295155ee5}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a74bfd3a59f7b9d5e13bd4783584d8fae)`() = default` {#class_guider_1_1_empty_component_1a74bfd3a59f7b9d5e13bd4783584d8fae}

#### `public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a64682a6fc627faabb4c49cf4eb15af48)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_empty_component_1a64682a6fc627faabb4c49cf4eb15af48}

Constructs component from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

