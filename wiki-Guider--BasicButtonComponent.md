# class `Guider::BasicButtonComponent` {#class_guider_1_1_basic_button_component}

```
class Guider::BasicButtonComponent
  : public Guider::TextComponent
  : public Guider::ButtonBase
```  

Simple button implementation.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getBackgroundDrawable`](#class_guider_1_1_basic_button_component_1ad22e21124d79351ca1e8b89813f9832e)`(`[`ButtonState`](wiki-Guider.md#class_guider_1_1_button_base_1a58d5e566113704d93706eddabdda27cd)` state) const` | Returns drawable for given state.
`public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getCurrentBackgroundDrawable`](#class_guider_1_1_basic_button_component_1a5fa2da01eb6947ad7f21a03058ebffb2)`() const` | Returns drawable for current state.
`public virtual void `[`onDraw`](#class_guider_1_1_basic_button_component_1a149845b1a82c1c33a215479b37d6646e)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual bool `[`handleEvent`](#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` | Processes event.
`public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a347653c33d4bdcb9937e05c663590b7f)`() = default` | 
`public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a0029553eab59cf49dc730fe2ea80b51d)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` | Constructs button from xml.
`protected virtual `[`Component`](wiki-Guider.md#class_guider_1_1_component)` & `[`getThisComponent`](#class_guider_1_1_basic_button_component_1aa1578e9d91b2e3f8f62bb691c41bf1ef)`()` | Returns this component.

## Members

#### `public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getBackgroundDrawable`](#class_guider_1_1_basic_button_component_1ad22e21124d79351ca1e8b89813f9832e)`(`[`ButtonState`](wiki-Guider.md#class_guider_1_1_button_base_1a58d5e566113704d93706eddabdda27cd)` state) const` {#class_guider_1_1_basic_button_component_1ad22e21124d79351ca1e8b89813f9832e}

Returns drawable for given state.

#### Parameters
* `state` State.

#### `public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getCurrentBackgroundDrawable`](#class_guider_1_1_basic_button_component_1a5fa2da01eb6947ad7f21a03058ebffb2)`() const` {#class_guider_1_1_basic_button_component_1a5fa2da01eb6947ad7f21a03058ebffb2}

Returns drawable for current state.

#### `public virtual void `[`onDraw`](#class_guider_1_1_basic_button_component_1a149845b1a82c1c33a215479b37d6646e)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_basic_button_component_1a149845b1a82c1c33a215479b37d6646e}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` {#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c}

Processes event.

When overriding, base [handleEvent](#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c) should be called. 

#### Parameters
* `event` 

#### Returns
True when event should not be futher processed.

#### `public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a347653c33d4bdcb9937e05c663590b7f)`() = default` {#class_guider_1_1_basic_button_component_1a347653c33d4bdcb9937e05c663590b7f}

#### `public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a0029553eab59cf49dc730fe2ea80b51d)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_basic_button_component_1a0029553eab59cf49dc730fe2ea80b51d}

Constructs button from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

#### `protected virtual `[`Component`](wiki-Guider.md#class_guider_1_1_component)` & `[`getThisComponent`](#class_guider_1_1_basic_button_component_1aa1578e9d91b2e3f8f62bb691c41bf1ef)`()` {#class_guider_1_1_basic_button_component_1aa1578e9d91b2e3f8f62bb691c41bf1ef}

Returns this component.

Required by handleClick. 
#### Returns
*this

