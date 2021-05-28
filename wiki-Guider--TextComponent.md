# class `Guider::TextComponent` {#class_guider_1_1_text_component}

```
class Guider::TextComponent
  : public Guider::CommonComponent
```  

Simple text component.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setTextSize`](#class_guider_1_1_text_component_1a1a7dc9ff28a43231a1b1f329139dec07)`(float textSize)` | Sets text size.
`public void `[`setText`](#class_guider_1_1_text_component_1a4a4934aca53e65011ce84fd2202c47a5)`(const std::string & text)` | Sets text.
`public void `[`setTextColor`](#class_guider_1_1_text_component_1ac2396b92c72c558891eecb755870dae6)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` | Sets text color.
`public void `[`setFont`](#class_guider_1_1_text_component_1ab8abb8d890ea07186000fbd87a5c4aee)`(const std::string & name)` | Sets font.
`public void `[`setTextAlignment`](#class_guider_1_1_text_component_1a8e3584a29ba60f86c0c73026509616d3)`(`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` | Sets text alignment.
`public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getHorizontalTextAlignment`](#class_guider_1_1_text_component_1a7302863c7a0b761367051978c0f8d5f3)`() const` | Returns horizontal text alignment.
`public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getVerticalTextAlignment`](#class_guider_1_1_text_component_1af5de2f1a47b68d46a7014963e91cf77d)`() const` | Returns vertical text alignment.
`public virtual void `[`onDraw`](#class_guider_1_1_text_component_1a58c626209b1f735d20a46fe9cc270192)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual bool `[`handleEvent`](#class_guider_1_1_text_component_1a1f658e7bce1784136e35920e51ef40aa)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` | Processes event.
`public virtual std::pair< float, float > `[`getContentSize`](#class_guider_1_1_text_component_1a4393aea4a3af61f61a3bfd013dc3f20d)`(bool getWidth,bool getHeight)` | Returns size of content.
`public  `[`TextComponent`](#class_guider_1_1_text_component_1afbf0aa96225c6ab4ee2ac78e803e752c)`()` | 
`public  `[`TextComponent`](#class_guider_1_1_text_component_1a8de0e9d85ef56590b245d10175ed3e28)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` | Constructs text from xml.

## Members

#### `public void `[`setTextSize`](#class_guider_1_1_text_component_1a1a7dc9ff28a43231a1b1f329139dec07)`(float textSize)` {#class_guider_1_1_text_component_1a1a7dc9ff28a43231a1b1f329139dec07}

Sets text size.

#### Parameters
* `textSize` Text size.

#### `public void `[`setText`](#class_guider_1_1_text_component_1a4a4934aca53e65011ce84fd2202c47a5)`(const std::string & text)` {#class_guider_1_1_text_component_1a4a4934aca53e65011ce84fd2202c47a5}

Sets text.

#### Parameters
* `text` Text.

#### `public void `[`setTextColor`](#class_guider_1_1_text_component_1ac2396b92c72c558891eecb755870dae6)`(const `[`Color`](wiki-Guider--Color.md#class_guider_1_1_color)` & color)` {#class_guider_1_1_text_component_1ac2396b92c72c558891eecb755870dae6}

Sets text color.

#### Parameters
* `color` Color.

#### `public void `[`setFont`](#class_guider_1_1_text_component_1ab8abb8d890ea07186000fbd87a5c4aee)`(const std::string & name)` {#class_guider_1_1_text_component_1ab8abb8d890ea07186000fbd87a5c4aee}

Sets font.

#### Parameters
* `name` Font.

#### `public void `[`setTextAlignment`](#class_guider_1_1_text_component_1a8e3584a29ba60f86c0c73026509616d3)`(`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` {#class_guider_1_1_text_component_1a8e3584a29ba60f86c0c73026509616d3}

Sets text alignment.

#### Parameters
* `horizontal` Horizontal alignment. 

* `vertical` Vertical alignment.

#### `public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getHorizontalTextAlignment`](#class_guider_1_1_text_component_1a7302863c7a0b761367051978c0f8d5f3)`() const` {#class_guider_1_1_text_component_1a7302863c7a0b761367051978c0f8d5f3}

Returns horizontal text alignment.

#### `public `[`Gravity`](wiki-Guider.md#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getVerticalTextAlignment`](#class_guider_1_1_text_component_1af5de2f1a47b68d46a7014963e91cf77d)`() const` {#class_guider_1_1_text_component_1af5de2f1a47b68d46a7014963e91cf77d}

Returns vertical text alignment.

#### `public virtual void `[`onDraw`](#class_guider_1_1_text_component_1a58c626209b1f735d20a46fe9cc270192)`(`[`Canvas`](wiki-Guider.md#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_text_component_1a58c626209b1f735d20a46fe9cc270192}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_text_component_1a1f658e7bce1784136e35920e51ef40aa)`(const `[`Event`](wiki-Guider--Event.md#class_guider_1_1_event)` & event)` {#class_guider_1_1_text_component_1a1f658e7bce1784136e35920e51ef40aa}

Processes event.

When overriding, base [handleEvent](#class_guider_1_1_text_component_1a1f658e7bce1784136e35920e51ef40aa) should be called. 

#### Parameters
* `event` 

#### Returns
True when event should not be futher processed.

#### `public virtual std::pair< float, float > `[`getContentSize`](#class_guider_1_1_text_component_1a4393aea4a3af61f61a3bfd013dc3f20d)`(bool getWidth,bool getHeight)` {#class_guider_1_1_text_component_1a4393aea4a3af61f61a3bfd013dc3f20d}

Returns size of content.

Convenience method required for measure to be implemented. 
#### Parameters
* `getWidth` True if content width is requested. 

* `getHeight` True if content height is requested. 

#### Returns
Returns pair (width, height). Fields that are not required have undefined value.

#### `public  `[`TextComponent`](#class_guider_1_1_text_component_1afbf0aa96225c6ab4ee2ac78e803e752c)`()` {#class_guider_1_1_text_component_1afbf0aa96225c6ab4ee2ac78e803e752c}

#### `public  `[`TextComponent`](#class_guider_1_1_text_component_1a8de0e9d85ef56590b245d10175ed3e28)`(`[`Manager`](wiki-Guider--Manager.md#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_text_component_1a8de0e9d85ef56590b245d10175ed3e28}

Constructs text from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

