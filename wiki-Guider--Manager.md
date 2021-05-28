# class `Guider::Manager` {#class_guider_1_1_manager}

```
class Guider::Manager
  : public Guider::ComponentBindings
```  

Resource manager.

It is responsible for handling styles and resources, creating layouts from xml and finding elements in layouts.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableById`](#class_guider_1_1_manager_1a466c67500f4b3b490e24cd551aea569d)`(uint64_t id)` | Returns drawable that is mapped to the specified id.
`public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByName`](#class_guider_1_1_manager_1aa52005a9078806083edf6c2973daebc5)`(const std::string & name)` | Retunrs drawable that is mapped to the specified name.
`public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByText`](#class_guider_1_1_manager_1a93054ff04a0ad0b357938c52e3a714da)`(const std::string & text)` | Returns drawable based on property string.
`public std::shared_ptr< `[`Resources::FontResource`](wiki-Guider--Resources--FontResource.md#class_guider_1_1_resources_1_1_font_resource)` > `[`getFontByName`](#class_guider_1_1_manager_1aad25de7ee8ce031d3b9c20efdc7bd260)`(const std::string & name)` | Returns font that is mapped to the specified name.
`public void `[`registerDrawable`](#class_guider_1_1_manager_1a998d465801b054089f60797172562687)`(const std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > & drawable,uint64_t id,const std::string & name)` | Registers drawable with given id and name.
`public void `[`loadDrawable`](#class_guider_1_1_manager_1a21731a7a493e5bb701b96f6847e70e41)`(const std::string & filename,uint64_t id,const std::string & name)` | Loads drawable from file.
`public void `[`loadDrawable`](#class_guider_1_1_manager_1a7ac267d44b79096f6c20d3c01c54ebea)`(const std::string & filename,const std::string & name)` | Loads drawable from file.
`public void `[`loadFont`](#class_guider_1_1_manager_1a3d72a36bf7f1a040b45aee8f74b07082)`(const std::string & filename,const std::string & name)` | Loads font from file.
`public `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` `[`generateStyleInfo`](#class_guider_1_1_manager_1ae05699c9b0ec08f65246bd021c698868)`(const XML::Tag & config,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & parent)` | Generates styling info from xml.
`public void `[`registerTypeCreator`](#class_guider_1_1_manager_1a9bf210565f97ed0cf49bf1eaf1ce73e6)`(const std::function< `[`Component::Type](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)([Manager](#class_guider_1_1_manager) &, const XML::Tag &, [ComponentBindings](wiki-Guider--ComponentBindings.md#class_guider_1_1_component_bindings) &, const [StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack) &)`> & f,const std::string & name)` | Registers creator for given type.
`public template<>`  <br/>`inline void `[`registerTypeProperties`](#class_guider_1_1_manager_1aba3e1b5eccedb741968fd40b864ff446)`(const std::string & name)` | Registers properties for type.
`public template<>`  <br/>`inline void `[`registerType`](#class_guider_1_1_manager_1a328f70efcc3463b10d8c34fc985653be)`(const std::string & name)` | Registers type.
`public template<>`  <br/>`inline void `[`registerProperty`](#class_guider_1_1_manager_1aaa7aef329cd33a4bccbd0cc26c73bf2a)`(const std::string & name)` | Registers global property.
`public void `[`registerStringProperty`](#class_guider_1_1_manager_1a22b968939f6059bd054a8bdd81847a02)`(const std::string & name)` | Registers global text property.
`public void `[`registerStringProperty`](#class_guider_1_1_manager_1a7551ab5fe7e556fc6185d7c1bdea18f4)`(const std::string & component,const std::string & name)` | Registers text property for component.
`public void `[`registerNumericProperty`](#class_guider_1_1_manager_1a6f1faf16b58c40c0deac71f89a9ff83d)`(const std::string & name)` | Registers global numeric property.
`public void `[`registerNumericProperty`](#class_guider_1_1_manager_1af7973c6b471634e3ab68240fb88eb6ce)`(const std::string & component,const std::string & name)` | Registers numeric property for component.
`public void `[`registerDrawableProperty`](#class_guider_1_1_manager_1ab129377e4c1e56d8f4894adc68b76ff9)`(const std::string & name)` | Registers global drawable property.
`public void `[`registerDrawableProperty`](#class_guider_1_1_manager_1a4e9e1569a5d19d695f4a76384de46e37)`(const std::string & component,const std::string & name)` | Registers drawable property for component.
`public void `[`registerColorProperty`](#class_guider_1_1_manager_1a7ef94c44b90a43b8f4ba52861dde90f7)`(const std::string & name)` | Registers global color property.
`public void `[`registerColorProperty`](#class_guider_1_1_manager_1aa0c97f74a6b8e94d2d4a458e85813be8)`(const std::string & component,const std::string & name)` | Registers color property for component.
`public template<>`  <br/>`inline void `[`registerProperty`](#class_guider_1_1_manager_1a15295de2acab1a3cbe41b220d1a55285)`(const std::string & name,const std::function< T(const std::string &)> & f)` | Registers creator for global property.
`public template<>`  <br/>`inline void `[`registerPropertyForComponent`](#class_guider_1_1_manager_1afea60a4eeb733cd66d2ed8d16efe7cab)`(const std::string & component,const std::string & name,const std::function< T(const std::string &)> & f)` | Registers creator for property for component.
`public void `[`setDefaultStyle`](#class_guider_1_1_manager_1ab5b7c059992c1006429979c7cdad3a79)`(const std::string & component,const `[`Style`](wiki-Guider--Style.md#class_guider_1_1_style)` & style)` | Sets default style for component.
`public void `[`loadStyleFromXml`](#class_guider_1_1_manager_1a7b62c5a8173f586e09097864f0865a54)`(const XML::Tag & xml)` | Loads style from xml.
`public void `[`loadStylesFromXmlFile`](#class_guider_1_1_manager_1af54a9d00e4399ec0bd31a9b4bd9f2943)`(const std::string & filename)` | Loads styles from xml file.
`public `[`Style`](wiki-Guider--Style.md#class_guider_1_1_style)` `[`getDefaultStyleFor`](#class_guider_1_1_manager_1a985ab4245ddeacfbd96c2a948eb377d3)`(const std::string & component)` | Returns default style for component.
`public void `[`registerTheme`](#class_guider_1_1_manager_1a584dae7c26cfc58d0aa4ceea463130ce)`(const std::string & name,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & theme)` | Registers theme.
`public void `[`registerTheme`](#class_guider_1_1_manager_1ae0180bd317e6063919c25cedec8869a3)`(const std::string & name,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & theme)` | Registers extended theme.
`public void `[`loadThemeFromXml`](#class_guider_1_1_manager_1ab68991b8cf251680497bea1caa7c1483)`(const XML::Tag & xml)` | Loads theme from xml.
`public void `[`loadThemesFromXmlFile`](#class_guider_1_1_manager_1a6e11149ead2245732fced6a47e888a8f)`(const std::string & filename)` | Loads themes from xml file.
`public `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` `[`getTheme`](#class_guider_1_1_manager_1a980bd56611d1583907981a0e98f6b411)`(const std::string & theme)` | Returns theme by name.
`public `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a19ec0ea80250a04c3675605fb6812bf6)`(const XML::Tag & xml,`[`ComponentBindings`](wiki-Guider--ComponentBindings.md#class_guider_1_1_component_bindings)` & bindings,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & parentTheme)` | Instatiates gui structure.
`public inline `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a53b768aa8c18e3f51f34688ce8ad563c)`(const XML::Tag & xml,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & parentStyle)` | Instatiates gui structure.
`public inline `[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & `[`getBackend`](#class_guider_1_1_manager_1a41dc2d3ab5f5b66d5ea5ad84247859b7)`()` | Returns drawing backend.
`public inline  `[`Manager`](#class_guider_1_1_manager_1a3372e09aa08416016d329042e63b78c3)`(`[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & b)` | 

## Members

#### `public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableById`](#class_guider_1_1_manager_1a466c67500f4b3b490e24cd551aea569d)`(uint64_t id)` {#class_guider_1_1_manager_1a466c67500f4b3b490e24cd551aea569d}

Returns drawable that is mapped to the specified id.

#### Parameters
* `id` Resource id.

#### `public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByName`](#class_guider_1_1_manager_1aa52005a9078806083edf6c2973daebc5)`(const std::string & name)` {#class_guider_1_1_manager_1aa52005a9078806083edf6c2973daebc5}

Retunrs drawable that is mapped to the specified name.

#### Parameters
* `name` Resource name.

#### `public std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByText`](#class_guider_1_1_manager_1a93054ff04a0ad0b357938c52e3a714da)`(const std::string & text)` {#class_guider_1_1_manager_1a93054ff04a0ad0b357938c52e3a714da}

Returns drawable based on property string.

May return stored resource or solid color rect based on input. 
#### Parameters
* `text` Property string.

#### `public std::shared_ptr< `[`Resources::FontResource`](wiki-Guider--Resources--FontResource.md#class_guider_1_1_resources_1_1_font_resource)` > `[`getFontByName`](#class_guider_1_1_manager_1aad25de7ee8ce031d3b9c20efdc7bd260)`(const std::string & name)` {#class_guider_1_1_manager_1aad25de7ee8ce031d3b9c20efdc7bd260}

Returns font that is mapped to the specified name.

#### Parameters
* `name` Font name.

#### `public void `[`registerDrawable`](#class_guider_1_1_manager_1a998d465801b054089f60797172562687)`(const std::shared_ptr< `[`Resources::Drawable`](wiki-Guider--Resources.md#class_guider_1_1_resources_1_1_drawable)` > & drawable,uint64_t id,const std::string & name)` {#class_guider_1_1_manager_1a998d465801b054089f60797172562687}

Registers drawable with given id and name.

#### Parameters
* `drawable` Resource. 

* `id` Resource id. 

* `name` Resource name(not required).

#### `public void `[`loadDrawable`](#class_guider_1_1_manager_1a21731a7a493e5bb701b96f6847e70e41)`(const std::string & filename,uint64_t id,const std::string & name)` {#class_guider_1_1_manager_1a21731a7a493e5bb701b96f6847e70e41}

Loads drawable from file.

#### Parameters
* `filename` File name. 

* `id` Resource id. 

* `name` Resource name(optional).

#### `public void `[`loadDrawable`](#class_guider_1_1_manager_1a7ac267d44b79096f6c20d3c01c54ebea)`(const std::string & filename,const std::string & name)` {#class_guider_1_1_manager_1a7ac267d44b79096f6c20d3c01c54ebea}

Loads drawable from file.

#### Parameters
* `filename` File name. 

* `name` Resoure name.

#### `public void `[`loadFont`](#class_guider_1_1_manager_1a3d72a36bf7f1a040b45aee8f74b07082)`(const std::string & filename,const std::string & name)` {#class_guider_1_1_manager_1a3d72a36bf7f1a040b45aee8f74b07082}

Loads font from file.

#### Parameters
* `filename` File name. 

* `name` Resource name.

#### `public `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` `[`generateStyleInfo`](#class_guider_1_1_manager_1ae05699c9b0ec08f65246bd021c698868)`(const XML::Tag & config,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & parent)` {#class_guider_1_1_manager_1ae05699c9b0ec08f65246bd021c698868}

Generates styling info from xml.

When parsing xml styling info, registered properties for given component type are used. 
#### Parameters
* `config` xml data. 

* `parent` Parent styling info.

#### `public void `[`registerTypeCreator`](#class_guider_1_1_manager_1a9bf210565f97ed0cf49bf1eaf1ce73e6)`(const std::function< `[`Component::Type](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)([Manager](#class_guider_1_1_manager) &, const XML::Tag &, [ComponentBindings](wiki-Guider--ComponentBindings.md#class_guider_1_1_component_bindings) &, const [StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack) &)`> & f,const std::string & name)` {#class_guider_1_1_manager_1a9bf210565f97ed0cf49bf1eaf1ce73e6}

Registers creator for given type.

#### Parameters
* `f` Factory function. 

* `name` Alias for type.

#### `public template<>`  <br/>`inline void `[`registerTypeProperties`](#class_guider_1_1_manager_1aba3e1b5eccedb741968fd40b864ff446)`(const std::string & name)` {#class_guider_1_1_manager_1aba3e1b5eccedb741968fd40b864ff446}

Registers properties for type.

Uses registerProperties(manager, name) static method from T. 
#### Parameters
* `T` Components type. 

#### Parameters
* `name` Alias for type.

#### `public template<>`  <br/>`inline void `[`registerType`](#class_guider_1_1_manager_1a328f70efcc3463b10d8c34fc985653be)`(const std::string & name)` {#class_guider_1_1_manager_1a328f70efcc3463b10d8c34fc985653be}

Registers type.

Uses registerProperties(manager, name) static method from T and T(manager, xml, styling info) constructor. 
#### Parameters
* `T` Components type. 

#### Parameters
* `name` Alias for type.

#### `public template<>`  <br/>`inline void `[`registerProperty`](#class_guider_1_1_manager_1aaa7aef329cd33a4bccbd0cc26c73bf2a)`(const std::string & name)` {#class_guider_1_1_manager_1aaa7aef329cd33a4bccbd0cc26c73bf2a}

Registers global property.

#### Parameters
* `T` Property type. 

#### Parameters
* `name` Property name.

#### `public void `[`registerStringProperty`](#class_guider_1_1_manager_1a22b968939f6059bd054a8bdd81847a02)`(const std::string & name)` {#class_guider_1_1_manager_1a22b968939f6059bd054a8bdd81847a02}

Registers global text property.

#### Parameters
* `name` Property name.

#### `public void `[`registerStringProperty`](#class_guider_1_1_manager_1a7551ab5fe7e556fc6185d7c1bdea18f4)`(const std::string & component,const std::string & name)` {#class_guider_1_1_manager_1a7551ab5fe7e556fc6185d7c1bdea18f4}

Registers text property for component.

#### Parameters
* `component` Component. 

* `name` Property name.

#### `public void `[`registerNumericProperty`](#class_guider_1_1_manager_1a6f1faf16b58c40c0deac71f89a9ff83d)`(const std::string & name)` {#class_guider_1_1_manager_1a6f1faf16b58c40c0deac71f89a9ff83d}

Registers global numeric property.

#### Parameters
* `name` Property name.

#### `public void `[`registerNumericProperty`](#class_guider_1_1_manager_1af7973c6b471634e3ab68240fb88eb6ce)`(const std::string & component,const std::string & name)` {#class_guider_1_1_manager_1af7973c6b471634e3ab68240fb88eb6ce}

Registers numeric property for component.

#### Parameters
* `component` Component. 

* `name` Property name.

#### `public void `[`registerDrawableProperty`](#class_guider_1_1_manager_1ab129377e4c1e56d8f4894adc68b76ff9)`(const std::string & name)` {#class_guider_1_1_manager_1ab129377e4c1e56d8f4894adc68b76ff9}

Registers global drawable property.

#### Parameters
* `name` Property name.

#### `public void `[`registerDrawableProperty`](#class_guider_1_1_manager_1a4e9e1569a5d19d695f4a76384de46e37)`(const std::string & component,const std::string & name)` {#class_guider_1_1_manager_1a4e9e1569a5d19d695f4a76384de46e37}

Registers drawable property for component.

#### Parameters
* `component` Component. 

* `name` Property name.

#### `public void `[`registerColorProperty`](#class_guider_1_1_manager_1a7ef94c44b90a43b8f4ba52861dde90f7)`(const std::string & name)` {#class_guider_1_1_manager_1a7ef94c44b90a43b8f4ba52861dde90f7}

Registers global color property.

#### Parameters
* `name` Property name.

#### `public void `[`registerColorProperty`](#class_guider_1_1_manager_1aa0c97f74a6b8e94d2d4a458e85813be8)`(const std::string & component,const std::string & name)` {#class_guider_1_1_manager_1aa0c97f74a6b8e94d2d4a458e85813be8}

Registers color property for component.

#### Parameters
* `component` Component. 

* `name` Property name.

#### `public template<>`  <br/>`inline void `[`registerProperty`](#class_guider_1_1_manager_1a15295de2acab1a3cbe41b220d1a55285)`(const std::string & name,const std::function< T(const std::string &)> & f)` {#class_guider_1_1_manager_1a15295de2acab1a3cbe41b220d1a55285}

Registers creator for global property.

#### Parameters
* `T` Property type. 

#### Parameters
* `name` Property name. 

* `f` Factory function.

#### `public template<>`  <br/>`inline void `[`registerPropertyForComponent`](#class_guider_1_1_manager_1afea60a4eeb733cd66d2ed8d16efe7cab)`(const std::string & component,const std::string & name,const std::function< T(const std::string &)> & f)` {#class_guider_1_1_manager_1afea60a4eeb733cd66d2ed8d16efe7cab}

Registers creator for property for component.

#### Parameters
* `T` Property type. 

#### Parameters
* `component` Component. 

* `name` Property name. 

* `f` Factory function.

#### `public void `[`setDefaultStyle`](#class_guider_1_1_manager_1ab5b7c059992c1006429979c7cdad3a79)`(const std::string & component,const `[`Style`](wiki-Guider--Style.md#class_guider_1_1_style)` & style)` {#class_guider_1_1_manager_1ab5b7c059992c1006429979c7cdad3a79}

Sets default style for component.

#### Parameters
* `component` Component. 

* `style` Style.

#### `public void `[`loadStyleFromXml`](#class_guider_1_1_manager_1a7b62c5a8173f586e09097864f0865a54)`(const XML::Tag & xml)` {#class_guider_1_1_manager_1a7b62c5a8173f586e09097864f0865a54}

Loads style from xml.

#### Parameters
* `xml` Xml.

#### `public void `[`loadStylesFromXmlFile`](#class_guider_1_1_manager_1af54a9d00e4399ec0bd31a9b4bd9f2943)`(const std::string & filename)` {#class_guider_1_1_manager_1af54a9d00e4399ec0bd31a9b4bd9f2943}

Loads styles from xml file.

#### Parameters
* `filename` File name.

#### `public `[`Style`](wiki-Guider--Style.md#class_guider_1_1_style)` `[`getDefaultStyleFor`](#class_guider_1_1_manager_1a985ab4245ddeacfbd96c2a948eb377d3)`(const std::string & component)` {#class_guider_1_1_manager_1a985ab4245ddeacfbd96c2a948eb377d3}

Returns default style for component.

#### Parameters
* `component` Component.

#### `public void `[`registerTheme`](#class_guider_1_1_manager_1a584dae7c26cfc58d0aa4ceea463130ce)`(const std::string & name,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & theme)` {#class_guider_1_1_manager_1a584dae7c26cfc58d0aa4ceea463130ce}

Registers theme.

#### Parameters
* `name` Themes name. 

* `theme` Theme.

#### `public void `[`registerTheme`](#class_guider_1_1_manager_1ae0180bd317e6063919c25cedec8869a3)`(const std::string & name,const `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` & theme)` {#class_guider_1_1_manager_1ae0180bd317e6063919c25cedec8869a3}

Registers extended theme.

#### Parameters
* `name` Themes name. 

* `theme` Theme.

#### `public void `[`loadThemeFromXml`](#class_guider_1_1_manager_1ab68991b8cf251680497bea1caa7c1483)`(const XML::Tag & xml)` {#class_guider_1_1_manager_1ab68991b8cf251680497bea1caa7c1483}

Loads theme from xml.

#### Parameters
* `xml` Xml.

#### `public void `[`loadThemesFromXmlFile`](#class_guider_1_1_manager_1a6e11149ead2245732fced6a47e888a8f)`(const std::string & filename)` {#class_guider_1_1_manager_1a6e11149ead2245732fced6a47e888a8f}

Loads themes from xml file.

#### Parameters
* `filename` File name.

#### `public `[`StylingPack`](wiki-Guider--StylingPack.md#struct_guider_1_1_styling_pack)` `[`getTheme`](#class_guider_1_1_manager_1a980bd56611d1583907981a0e98f6b411)`(const std::string & theme)` {#class_guider_1_1_manager_1a980bd56611d1583907981a0e98f6b411}

Returns theme by name.

#### Parameters
* `theme` Name.

#### `public `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a19ec0ea80250a04c3675605fb6812bf6)`(const XML::Tag & xml,`[`ComponentBindings`](wiki-Guider--ComponentBindings.md#class_guider_1_1_component_bindings)` & bindings,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & parentTheme)` {#class_guider_1_1_manager_1a19ec0ea80250a04c3675605fb6812bf6}

Instatiates gui structure.

#### Parameters
* `xml` Xml source. 

* `bindings` Bindings to capture ids. 

* `parentTheme` Parent styling info. 

#### Returns
Root element of created structure.

#### `public inline `[`Component::Type`](wiki-Guider.md#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a53b768aa8c18e3f51f34688ce8ad563c)`(const XML::Tag & xml,const `[`Theme`](wiki-Guider--Theme.md#class_guider_1_1_theme)` & parentStyle)` {#class_guider_1_1_manager_1a53b768aa8c18e3f51f34688ce8ad563c}

Instatiates gui structure.

#### Parameters
* `xml` Xml source. 

* `parentStyle` Parent styling info. 

#### Returns
Root element of created structure.

#### `public inline `[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & `[`getBackend`](#class_guider_1_1_manager_1a41dc2d3ab5f5b66d5ea5ad84247859b7)`()` {#class_guider_1_1_manager_1a41dc2d3ab5f5b66d5ea5ad84247859b7}

Returns drawing backend.

#### `public inline  `[`Manager`](#class_guider_1_1_manager_1a3372e09aa08416016d329042e63b78c3)`(`[`Backend`](wiki-Guider.md#class_guider_1_1_backend)` & b)` {#class_guider_1_1_manager_1a3372e09aa08416016d329042e63b78c3}

