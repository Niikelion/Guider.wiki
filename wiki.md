# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[`Guider`](#namespace_guider) | 
`namespace `[`Guider::Resources`](#namespace_guider_1_1_resources) | 
`namespace `[`Guider::Styles`](#namespace_guider_1_1_styles) | 
`class `[`Guider::ConstraintsContainer::ChainConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder) | 
`class `[`Guider::ConstraintsContainer::ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data) | 
`class `[`Guider::ConstraintsContainer::Cluster`](#class_guider_1_1_constraints_container_1_1_cluster) | 
`class `[`Guider::ConstraintsContainer::ClusterHash`](#class_guider_1_1_constraints_container_1_1_cluster_hash) | 
`class `[`Guider::Container::CommonIteratorTemplate`](#class_guider_1_1_container_1_1_common_iterator_template) | Wrapper for basic iterators.
`class `[`Guider::ConstraintsContainer::Constraint`](#class_guider_1_1_constraints_container_1_1_constraint) | 
`class `[`Guider::Component::DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc) | Used as hint in calculating size.
`class `[`Guider::ListContainer::Element`](#class_guider_1_1_list_container_1_1_element) | 
`class `[`Guider::Resources::CompositeDrawable::ElementData`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data) | 
`class `[`Guider::Container::Iterator`](#class_guider_1_1_container_1_1_iterator) | Iterator access class.
`class `[`Guider::Container::IteratorTemplate`](#class_guider_1_1_container_1_1_iterator_template) | Helper base for iterators.
`class `[`Guider::AbsoluteContainer::IteratorType`](#class_guider_1_1_absolute_container_1_1_iterator_type) | 
`class `[`Guider::ListContainer::IteratorType`](#class_guider_1_1_list_container_1_1_iterator_type) | 
`class `[`Guider::ConstraintsContainer::RegularConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder) | 
`class `[`Guider::ConstraintsContainer::RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data) | 
`struct `[`Guider::Event::BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event) | 
`struct `[`Guider::AbsoluteContainer::Element`](#struct_guider_1_1_absolute_container_1_1_element) | 
`struct `[`Guider::Event::MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event) | 

# namespace `Guider` {#namespace_guider}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)            | Defines float directions.
`class `[`Guider::Vec2`](#class_guider_1_1_vec2) | Basic class representing 2d point/vector.
`class `[`Guider::Rect`](#class_guider_1_1_rect) | Basic class representing rectangle.
`class `[`Guider::Color`](#class_guider_1_1_color) | Basic color class.
`class `[`Guider::Padding`](#class_guider_1_1_padding) | Padding.
`class `[`Guider::Event`](#class_guider_1_1_event) | 
`class `[`Guider::Engine`](#class_guider_1_1_engine) | Gui engine.
`class `[`Guider::EmptyComponent`](#class_guider_1_1_empty_component) | Empty component.
`class `[`Guider::RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component) | Simple solid color rectangle.
`class `[`Guider::TextComponent`](#class_guider_1_1_text_component) | Simple text component.
`class `[`Guider::BasicButtonComponent`](#class_guider_1_1_basic_button_component) | Simple button implementation.
`class `[`Guider::AbsoluteContainer`](#class_guider_1_1_absolute_container) | 
`class `[`Guider::ListContainer`](#class_guider_1_1_list_container) | 
`class `[`Guider::ConstraintsContainer`](#class_guider_1_1_constraints_container) | 
`class `[`Guider::ComponentBindings`](#class_guider_1_1_component_bindings) | Container for id mapping.
`class `[`Guider::Manager`](#class_guider_1_1_manager) | Resource manager.
`class `[`Guider::Style`](#class_guider_1_1_style) | 
`class `[`Guider::Theme`](#class_guider_1_1_theme) | 
`struct `[`Guider::StylingPack`](#struct_guider_1_1_styling_pack) | 

## Members

#### `enum `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134) {#namespace_guider_1aafcbc80127e763c19467e2678b40f134}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Start            | 
Left            | 
Top            | 
Middle            | 
Center            | 
End            | 
Right            | 
Bottom            | 

Defines float directions.

# class `Guider::Vec2` {#class_guider_1_1_vec2}

Basic class representing 2d point/vector.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`x`](#class_guider_1_1_vec2_1a8618042655cb0fd91cfca6e7aaf48a5b) | 
`public float `[`y`](#class_guider_1_1_vec2_1a82f21260015186528479bf93bf69d71a) | 
`public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator=`](#class_guider_1_1_vec2_1a0d87d1038d0a4656bd0eec03b2849e44)`(const `[`Vec2`](#class_guider_1_1_vec2)` &) = default` | 
`public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator=`](#class_guider_1_1_vec2_1a3191d728f74eb88339bd0cb5c299a543)`(`[`Vec2`](#class_guider_1_1_vec2)` &&) = default` | 
`public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator+=`](#class_guider_1_1_vec2_1a627823cc126a4345db2da26fc59696a9)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) noexcept` | 
`public `[`Vec2`](#class_guider_1_1_vec2)` `[`operator+`](#class_guider_1_1_vec2_1adcfc8f1b96251c718d755713439260b0)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) const noexcept` | 
`public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator-=`](#class_guider_1_1_vec2_1a4eaa6015f56368b5e382c4042eeda494)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) noexcept` | 
`public `[`Vec2`](#class_guider_1_1_vec2)` `[`operator-`](#class_guider_1_1_vec2_1af865f90953306ad7c2df78a8cf6b7ca2)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) const noexcept` | 
`public  `[`Vec2`](#class_guider_1_1_vec2_1ada8dd4a38844fe9fe1aeb93248b2a0c7)`()` | Default constructor, initializes x and y to 0.
`public  `[`Vec2`](#class_guider_1_1_vec2_1a8dc6c03b4b0beef043027fd4c367379d)`(float w,float h)` | Initializes x and y with provided values.
`public  `[`Vec2`](#class_guider_1_1_vec2_1ae74d27f2e00f170e2a0485df4c950547)`(const `[`Vec2`](#class_guider_1_1_vec2)` &) = default` | 
`public  `[`Vec2`](#class_guider_1_1_vec2_1ad86d4bf496ad7a4e5f4c4911445cab7d)`(`[`Vec2`](#class_guider_1_1_vec2)` &&) = default` | 

## Members

#### `public float `[`x`](#class_guider_1_1_vec2_1a8618042655cb0fd91cfca6e7aaf48a5b) {#class_guider_1_1_vec2_1a8618042655cb0fd91cfca6e7aaf48a5b}

#### `public float `[`y`](#class_guider_1_1_vec2_1a82f21260015186528479bf93bf69d71a) {#class_guider_1_1_vec2_1a82f21260015186528479bf93bf69d71a}

#### `public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator=`](#class_guider_1_1_vec2_1a0d87d1038d0a4656bd0eec03b2849e44)`(const `[`Vec2`](#class_guider_1_1_vec2)` &) = default` {#class_guider_1_1_vec2_1a0d87d1038d0a4656bd0eec03b2849e44}

#### `public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator=`](#class_guider_1_1_vec2_1a3191d728f74eb88339bd0cb5c299a543)`(`[`Vec2`](#class_guider_1_1_vec2)` &&) = default` {#class_guider_1_1_vec2_1a3191d728f74eb88339bd0cb5c299a543}

#### `public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator+=`](#class_guider_1_1_vec2_1a627823cc126a4345db2da26fc59696a9)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) noexcept` {#class_guider_1_1_vec2_1a627823cc126a4345db2da26fc59696a9}

#### `public `[`Vec2`](#class_guider_1_1_vec2)` `[`operator+`](#class_guider_1_1_vec2_1adcfc8f1b96251c718d755713439260b0)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) const noexcept` {#class_guider_1_1_vec2_1adcfc8f1b96251c718d755713439260b0}

#### `public `[`Vec2`](#class_guider_1_1_vec2)` & `[`operator-=`](#class_guider_1_1_vec2_1a4eaa6015f56368b5e382c4042eeda494)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) noexcept` {#class_guider_1_1_vec2_1a4eaa6015f56368b5e382c4042eeda494}

#### `public `[`Vec2`](#class_guider_1_1_vec2)` `[`operator-`](#class_guider_1_1_vec2_1af865f90953306ad7c2df78a8cf6b7ca2)`(const `[`Vec2`](#class_guider_1_1_vec2)` & t) const noexcept` {#class_guider_1_1_vec2_1af865f90953306ad7c2df78a8cf6b7ca2}

#### `public  `[`Vec2`](#class_guider_1_1_vec2_1ada8dd4a38844fe9fe1aeb93248b2a0c7)`()` {#class_guider_1_1_vec2_1ada8dd4a38844fe9fe1aeb93248b2a0c7}

Default constructor, initializes x and y to 0.

#### `public  `[`Vec2`](#class_guider_1_1_vec2_1a8dc6c03b4b0beef043027fd4c367379d)`(float w,float h)` {#class_guider_1_1_vec2_1a8dc6c03b4b0beef043027fd4c367379d}

Initializes x and y with provided values.

#### Parameters
* `w` x coordinate. 

* `h` y coordinate.

#### `public  `[`Vec2`](#class_guider_1_1_vec2_1ae74d27f2e00f170e2a0485df4c950547)`(const `[`Vec2`](#class_guider_1_1_vec2)` &) = default` {#class_guider_1_1_vec2_1ae74d27f2e00f170e2a0485df4c950547}

#### `public  `[`Vec2`](#class_guider_1_1_vec2_1ad86d4bf496ad7a4e5f4c4911445cab7d)`(`[`Vec2`](#class_guider_1_1_vec2)` &&) = default` {#class_guider_1_1_vec2_1ad86d4bf496ad7a4e5f4c4911445cab7d}

# class `Guider::Rect` {#class_guider_1_1_rect}

Basic class representing rectangle.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`left`](#class_guider_1_1_rect_1a165bad96ca95e2d5e7998c44ea73845d) | 
`public float `[`top`](#class_guider_1_1_rect_1a1829cdd528ea3428a0f94b25abca4727) | 
`public float `[`width`](#class_guider_1_1_rect_1ab16f6cc04a0d81c9ab029cd685d32430) | 
`public float `[`height`](#class_guider_1_1_rect_1aeeef9ab5ade8cfecfb65cedbecf4a0c8) | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ae33ab0a640928bf0b2a7fbfdec222f29)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ad16a507f22c18421be80cd33d0a3125b)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` | 
`public bool `[`operator==`](#class_guider_1_1_rect_1a5b8c2c0c50a323b1b299e7cecd4adf6a)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` | 
`public bool `[`operator!=`](#class_guider_1_1_rect_1a0e2e15e675693d396a1f4d481c1be424)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator+=`](#class_guider_1_1_rect_1a5a396c164072e04863173e898634b996)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` & `[`operator-=`](#class_guider_1_1_rect_1afc66c15f30109520dadfab165116b118)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` `[`operator+`](#class_guider_1_1_rect_1a90ed4c4b456514d9ea3f261cf05283fe)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) const noexcept` | 
`public `[`Rect`](#class_guider_1_1_rect)` `[`operator-`](#class_guider_1_1_rect_1a0107dd339a5cfec07d610d52e3fec953)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) const noexcept` | 
`public bool `[`intersects`](#class_guider_1_1_rect_1a985632503b1a92036fe01effda22ad6d)`(const `[`Rect`](#class_guider_1_1_rect)` & rect) const noexcept` | Checks if 2 rects intersects.
`public bool `[`contains`](#class_guider_1_1_rect_1aba489943f3d46fb792510fd780bb4642)`(const `[`Vec2`](#class_guider_1_1_vec2)` & point) const noexcept` | Checks if rect cointains point.
`public `[`Rect`](#class_guider_1_1_rect)` `[`at`](#class_guider_1_1_rect_1aeb8ef43ddff4686047bb21bf817880bf)`(const `[`Vec2`](#class_guider_1_1_vec2)` & pos) const noexcept` | Returns copy of rect with top left corner at pos.
`public `[`Vec2`](#class_guider_1_1_vec2)` `[`position`](#class_guider_1_1_rect_1a0ecded88ab40f021356f17932b16f456)`() const noexcept` | Returns top left corner as point.
`public `[`Vec2`](#class_guider_1_1_vec2)` `[`size`](#class_guider_1_1_rect_1a40c77c88f425115ac1a4f040ed45b980)`() const noexcept` | Returns size of the rect as vector.
`public  `[`Rect`](#class_guider_1_1_rect_1a97a6caabb8bcfa823bab9d0d32feb384)`()` | 
`public  `[`Rect`](#class_guider_1_1_rect_1acd4aff021b2db2c7460a2c042ca1a1ba)`(float l,float t,float w,float h)` | 
`public  `[`Rect`](#class_guider_1_1_rect_1a29ebe4cc17674443287ecd193cb0d864)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` | 
`public  `[`Rect`](#class_guider_1_1_rect_1afcf947f9ba55fd26f6c436f8d328898f)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` | 

## Members

#### `public float `[`left`](#class_guider_1_1_rect_1a165bad96ca95e2d5e7998c44ea73845d) {#class_guider_1_1_rect_1a165bad96ca95e2d5e7998c44ea73845d}

#### `public float `[`top`](#class_guider_1_1_rect_1a1829cdd528ea3428a0f94b25abca4727) {#class_guider_1_1_rect_1a1829cdd528ea3428a0f94b25abca4727}

#### `public float `[`width`](#class_guider_1_1_rect_1ab16f6cc04a0d81c9ab029cd685d32430) {#class_guider_1_1_rect_1ab16f6cc04a0d81c9ab029cd685d32430}

#### `public float `[`height`](#class_guider_1_1_rect_1aeeef9ab5ade8cfecfb65cedbecf4a0c8) {#class_guider_1_1_rect_1aeeef9ab5ade8cfecfb65cedbecf4a0c8}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ae33ab0a640928bf0b2a7fbfdec222f29)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` {#class_guider_1_1_rect_1ae33ab0a640928bf0b2a7fbfdec222f29}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator=`](#class_guider_1_1_rect_1ad16a507f22c18421be80cd33d0a3125b)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` {#class_guider_1_1_rect_1ad16a507f22c18421be80cd33d0a3125b}

#### `public bool `[`operator==`](#class_guider_1_1_rect_1a5b8c2c0c50a323b1b299e7cecd4adf6a)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` {#class_guider_1_1_rect_1a5b8c2c0c50a323b1b299e7cecd4adf6a}

#### `public bool `[`operator!=`](#class_guider_1_1_rect_1a0e2e15e675693d396a1f4d481c1be424)`(const `[`Rect`](#class_guider_1_1_rect)` &) const noexcept` {#class_guider_1_1_rect_1a0e2e15e675693d396a1f4d481c1be424}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator+=`](#class_guider_1_1_rect_1a5a396c164072e04863173e898634b996)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) noexcept` {#class_guider_1_1_rect_1a5a396c164072e04863173e898634b996}

#### `public `[`Rect`](#class_guider_1_1_rect)` & `[`operator-=`](#class_guider_1_1_rect_1afc66c15f30109520dadfab165116b118)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) noexcept` {#class_guider_1_1_rect_1afc66c15f30109520dadfab165116b118}

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`operator+`](#class_guider_1_1_rect_1a90ed4c4b456514d9ea3f261cf05283fe)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) const noexcept` {#class_guider_1_1_rect_1a90ed4c4b456514d9ea3f261cf05283fe}

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`operator-`](#class_guider_1_1_rect_1a0107dd339a5cfec07d610d52e3fec953)`(const `[`Vec2`](#class_guider_1_1_vec2)` & offset) const noexcept` {#class_guider_1_1_rect_1a0107dd339a5cfec07d610d52e3fec953}

#### `public bool `[`intersects`](#class_guider_1_1_rect_1a985632503b1a92036fe01effda22ad6d)`(const `[`Rect`](#class_guider_1_1_rect)` & rect) const noexcept` {#class_guider_1_1_rect_1a985632503b1a92036fe01effda22ad6d}

Checks if 2 rects intersects.

#### `public bool `[`contains`](#class_guider_1_1_rect_1aba489943f3d46fb792510fd780bb4642)`(const `[`Vec2`](#class_guider_1_1_vec2)` & point) const noexcept` {#class_guider_1_1_rect_1aba489943f3d46fb792510fd780bb4642}

Checks if rect cointains point.

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`at`](#class_guider_1_1_rect_1aeb8ef43ddff4686047bb21bf817880bf)`(const `[`Vec2`](#class_guider_1_1_vec2)` & pos) const noexcept` {#class_guider_1_1_rect_1aeb8ef43ddff4686047bb21bf817880bf}

Returns copy of rect with top left corner at pos.

#### `public `[`Vec2`](#class_guider_1_1_vec2)` `[`position`](#class_guider_1_1_rect_1a0ecded88ab40f021356f17932b16f456)`() const noexcept` {#class_guider_1_1_rect_1a0ecded88ab40f021356f17932b16f456}

Returns top left corner as point.

#### `public `[`Vec2`](#class_guider_1_1_vec2)` `[`size`](#class_guider_1_1_rect_1a40c77c88f425115ac1a4f040ed45b980)`() const noexcept` {#class_guider_1_1_rect_1a40c77c88f425115ac1a4f040ed45b980}

Returns size of the rect as vector.

#### `public  `[`Rect`](#class_guider_1_1_rect_1a97a6caabb8bcfa823bab9d0d32feb384)`()` {#class_guider_1_1_rect_1a97a6caabb8bcfa823bab9d0d32feb384}

#### `public  `[`Rect`](#class_guider_1_1_rect_1acd4aff021b2db2c7460a2c042ca1a1ba)`(float l,float t,float w,float h)` {#class_guider_1_1_rect_1acd4aff021b2db2c7460a2c042ca1a1ba}

#### `public  `[`Rect`](#class_guider_1_1_rect_1a29ebe4cc17674443287ecd193cb0d864)`(const `[`Rect`](#class_guider_1_1_rect)` &) = default` {#class_guider_1_1_rect_1a29ebe4cc17674443287ecd193cb0d864}

#### `public  `[`Rect`](#class_guider_1_1_rect_1afcf947f9ba55fd26f6c436f8d328898f)`(`[`Rect`](#class_guider_1_1_rect)` &&) = default` {#class_guider_1_1_rect_1afcf947f9ba55fd26f6c436f8d328898f}

# class `Guider::Color` {#class_guider_1_1_color}

Basic color class.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint32_t `[`value`](#class_guider_1_1_color_1ae2dfb7b7e6d8c4858f05382ba7c55459) | 
`public uint8_t `[`r`](#class_guider_1_1_color_1a14040b27174dc502d1ccd98a5cd5d991) | 
`public uint8_t `[`g`](#class_guider_1_1_color_1a52b0ede2a60758d3f9bcb1d501fedbbe) | 
`public uint8_t `[`b`](#class_guider_1_1_color_1a498d168777f9dea27cd4ce8571a8f5e7) | 
`public uint8_t `[`a`](#class_guider_1_1_color_1a442be210b87fcbc32cf39511ed1b6cce) | 
`public union Guider::Color::@0 `[`@1`](#class_guider_1_1_color_1ab006736769ce341cab5856ffce263888) | 
`public uint32_t `[`hex`](#class_guider_1_1_color_1a047506e472d33968c86addbb36df671c)`() const noexcept` | Returns color as number in standard format.
`public  `[`Color`](#class_guider_1_1_color_1a6b0f93e43f192d093d47e4ab893fcdb6)`()` | Creates solid black color.
`public  `[`Color`](#class_guider_1_1_color_1a6a0f96453e9430397a406a5843d9a5da)`(uint8_t r,uint8_t g,uint8_t b,uint8_t a)` | 
`public  `[`Color`](#class_guider_1_1_color_1ae5d5c9c120aeb46c4d9921857f612534)`(uint32_t v)` | Constructs color from hex reprezentation.
`public  `[`Color`](#class_guider_1_1_color_1a2a32afb1d2c9a0b316ad3abfee774b19)`(const `[`Color`](#class_guider_1_1_color)` & t)` | 

## Members

#### `public uint32_t `[`value`](#class_guider_1_1_color_1ae2dfb7b7e6d8c4858f05382ba7c55459) {#class_guider_1_1_color_1ae2dfb7b7e6d8c4858f05382ba7c55459}

#### `public uint8_t `[`r`](#class_guider_1_1_color_1a14040b27174dc502d1ccd98a5cd5d991) {#class_guider_1_1_color_1a14040b27174dc502d1ccd98a5cd5d991}

#### `public uint8_t `[`g`](#class_guider_1_1_color_1a52b0ede2a60758d3f9bcb1d501fedbbe) {#class_guider_1_1_color_1a52b0ede2a60758d3f9bcb1d501fedbbe}

#### `public uint8_t `[`b`](#class_guider_1_1_color_1a498d168777f9dea27cd4ce8571a8f5e7) {#class_guider_1_1_color_1a498d168777f9dea27cd4ce8571a8f5e7}

#### `public uint8_t `[`a`](#class_guider_1_1_color_1a442be210b87fcbc32cf39511ed1b6cce) {#class_guider_1_1_color_1a442be210b87fcbc32cf39511ed1b6cce}

#### `public union Guider::Color::@0 `[`@1`](#class_guider_1_1_color_1ab006736769ce341cab5856ffce263888) {#class_guider_1_1_color_1ab006736769ce341cab5856ffce263888}

#### `public uint32_t `[`hex`](#class_guider_1_1_color_1a047506e472d33968c86addbb36df671c)`() const noexcept` {#class_guider_1_1_color_1a047506e472d33968c86addbb36df671c}

Returns color as number in standard format.

Result is in 0xrrggbbaa format for easier printing and parsing.

#### `public  `[`Color`](#class_guider_1_1_color_1a6b0f93e43f192d093d47e4ab893fcdb6)`()` {#class_guider_1_1_color_1a6b0f93e43f192d093d47e4ab893fcdb6}

Creates solid black color.

#### `public  `[`Color`](#class_guider_1_1_color_1a6a0f96453e9430397a406a5843d9a5da)`(uint8_t r,uint8_t g,uint8_t b,uint8_t a)` {#class_guider_1_1_color_1a6a0f96453e9430397a406a5843d9a5da}

#### `public  `[`Color`](#class_guider_1_1_color_1ae5d5c9c120aeb46c4d9921857f612534)`(uint32_t v)` {#class_guider_1_1_color_1ae5d5c9c120aeb46c4d9921857f612534}

Constructs color from hex reprezentation.

#### `public  `[`Color`](#class_guider_1_1_color_1a2a32afb1d2c9a0b316ad3abfee774b19)`(const `[`Color`](#class_guider_1_1_color)` & t)` {#class_guider_1_1_color_1a2a32afb1d2c9a0b316ad3abfee774b19}

# class `Guider::Padding` {#class_guider_1_1_padding}

Padding.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`left`](#class_guider_1_1_padding_1add3add7fcaed5c766a73ed61d7adcd15) | 
`public float `[`right`](#class_guider_1_1_padding_1aad46195d40347573fe5358a61d915d27) | 
`public float `[`top`](#class_guider_1_1_padding_1acf74728f453d937c90645484907a18c2) | 
`public float `[`bottom`](#class_guider_1_1_padding_1a69a7606aa09ba66fca3ac34e78c86fb9) | 
`public `[`Rect`](#class_guider_1_1_rect)` `[`calcContentArea`](#class_guider_1_1_padding_1a4675d1bc582b99c8422f142b4816597e)`(const `[`Rect`](#class_guider_1_1_rect)` & bounds) const` | Returns adjusted content rect inside provided rect.
`public  `[`Padding`](#class_guider_1_1_padding_1a3efd0600c0b21541478c56608c1bc030)`()` | 
`public  `[`Padding`](#class_guider_1_1_padding_1a59ec06dbb8dcce1d2b42562b096b58a7)`(float l,float r,float t,float b)` | 
`public  `[`Padding`](#class_guider_1_1_padding_1abdcd8756a857de072b199b845e37e5e5)`(const `[`Padding`](#class_guider_1_1_padding)` &) = default` | 

## Members

#### `public float `[`left`](#class_guider_1_1_padding_1add3add7fcaed5c766a73ed61d7adcd15) {#class_guider_1_1_padding_1add3add7fcaed5c766a73ed61d7adcd15}

#### `public float `[`right`](#class_guider_1_1_padding_1aad46195d40347573fe5358a61d915d27) {#class_guider_1_1_padding_1aad46195d40347573fe5358a61d915d27}

#### `public float `[`top`](#class_guider_1_1_padding_1acf74728f453d937c90645484907a18c2) {#class_guider_1_1_padding_1acf74728f453d937c90645484907a18c2}

#### `public float `[`bottom`](#class_guider_1_1_padding_1a69a7606aa09ba66fca3ac34e78c86fb9) {#class_guider_1_1_padding_1a69a7606aa09ba66fca3ac34e78c86fb9}

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`calcContentArea`](#class_guider_1_1_padding_1a4675d1bc582b99c8422f142b4816597e)`(const `[`Rect`](#class_guider_1_1_rect)` & bounds) const` {#class_guider_1_1_padding_1a4675d1bc582b99c8422f142b4816597e}

Returns adjusted content rect inside provided rect.

#### `public  `[`Padding`](#class_guider_1_1_padding_1a3efd0600c0b21541478c56608c1bc030)`()` {#class_guider_1_1_padding_1a3efd0600c0b21541478c56608c1bc030}

#### `public  `[`Padding`](#class_guider_1_1_padding_1a59ec06dbb8dcce1d2b42562b096b58a7)`(float l,float r,float t,float b)` {#class_guider_1_1_padding_1a59ec06dbb8dcce1d2b42562b096b58a7}

#### `public  `[`Padding`](#class_guider_1_1_padding_1abdcd8756a857de072b199b845e37e5e5)`(const `[`Padding`](#class_guider_1_1_padding)` &) = default` {#class_guider_1_1_padding_1abdcd8756a857de072b199b845e37e5e5}

# class `Guider::Event` {#class_guider_1_1_event}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Type`](#class_guider_1_1_event_1ac7788b5eea632ae02a24a2ff6f4034f3)` `[`type`](#class_guider_1_1_event_1a7671a8d1a28da263ad5e4d02103ec9ec) | 
`public `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event)` `[`backendConnected`](#class_guider_1_1_event_1a79a56c58071346ca1ebe356e15bfbcea) | 
`public `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event)` `[`mouseEvent`](#class_guider_1_1_event_1a9d1dab5a33a6651cdd23ee344445aeae) | 
`public union Guider::Event::@4 `[`@5`](#class_guider_1_1_event_1a8a1fcf8e1aa7208b82975c567c3774d3) | 
`public void `[`dispose`](#class_guider_1_1_event_1a631388b311fcdaff4de276698a477a5c)`()` | 
`public  `[`Event`](#class_guider_1_1_event_1ac27789c4a8476dff1fc4c4f7d8ce272f)`(const `[`Event`](#class_guider_1_1_event)` &)` | 
`enum `[`Type`](#class_guider_1_1_event_1ac7788b5eea632ae02a24a2ff6f4034f3) | 

## Members

#### `public `[`Type`](#class_guider_1_1_event_1ac7788b5eea632ae02a24a2ff6f4034f3)` `[`type`](#class_guider_1_1_event_1a7671a8d1a28da263ad5e4d02103ec9ec) {#class_guider_1_1_event_1a7671a8d1a28da263ad5e4d02103ec9ec}

#### `public `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event)` `[`backendConnected`](#class_guider_1_1_event_1a79a56c58071346ca1ebe356e15bfbcea) {#class_guider_1_1_event_1a79a56c58071346ca1ebe356e15bfbcea}

#### `public `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event)` `[`mouseEvent`](#class_guider_1_1_event_1a9d1dab5a33a6651cdd23ee344445aeae) {#class_guider_1_1_event_1a9d1dab5a33a6651cdd23ee344445aeae}

#### `public union Guider::Event::@4 `[`@5`](#class_guider_1_1_event_1a8a1fcf8e1aa7208b82975c567c3774d3) {#class_guider_1_1_event_1a8a1fcf8e1aa7208b82975c567c3774d3}

#### `public void `[`dispose`](#class_guider_1_1_event_1a631388b311fcdaff4de276698a477a5c)`()` {#class_guider_1_1_event_1a631388b311fcdaff4de276698a477a5c}

#### `public  `[`Event`](#class_guider_1_1_event_1ac27789c4a8476dff1fc4c4f7d8ce272f)`(const `[`Event`](#class_guider_1_1_event)` &)` {#class_guider_1_1_event_1ac27789c4a8476dff1fc4c4f7d8ce272f}

#### `enum `[`Type`](#class_guider_1_1_event_1ac7788b5eea632ae02a24a2ff6f4034f3) {#class_guider_1_1_event_1ac7788b5eea632ae02a24a2ff6f4034f3}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
None            | 
Invalidated            | 
VisualsInvalidated            | 
BackendConnected            | 
MouseMoved            | 
MouseButtonDown            | 
MouseButtonUp            | 
MouseLeft            | 

# class `Guider::Engine` {#class_guider_1_1_engine}

```
class Guider::Engine
  : public Guider::Container
```  

Gui engine.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`addChild`](#class_guider_1_1_engine_1a9a521062e6559269ab5c3a67319dc6d0)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public virtual void `[`removeChild`](#class_guider_1_1_engine_1ab1a09d7c98dbd6a7073c29948d7defc4)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public virtual void `[`clearChildren`](#class_guider_1_1_engine_1a82b368f5ebd4a2ab2311456390ab2a04)`()` | Clears all children.
`public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_engine_1acee0f3012918c41340ee24732ca4aa07)`()` | Returns iterator to first element.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_engine_1a9ef9294a321fb347c9a2f6ea5a27c88d)`(`[`Component`](#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public void `[`resize`](#class_guider_1_1_engine_1a91d7d0bca8efd15a4476f833f4b693c8)`(const `[`Vec2`](#class_guider_1_1_vec2)` & size)` | Resizes gui.
`public void `[`update`](#class_guider_1_1_engine_1ab065cf36752ca573d73c1c8b915b745f)`()` | Updates gui.
`public virtual void `[`onMaskDraw`](#class_guider_1_1_engine_1a82f873f42268ccd17988fa40844ce830)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_engine_1a0b257bb657561daaaf83388c0c6e4512)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual void `[`onRedraw`](#class_guider_1_1_engine_1ada1482c5fd85cf0f7aee12fe9c2caa75)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Secondary callback for drawing.
`public void `[`draw`](#class_guider_1_1_engine_1afc8db26ee99873715548ce9141ec68b0)`()` | Draws gui.
`public  `[`Engine`](#class_guider_1_1_engine_1aee0b4ef9b678e8d22489269839957167)`(`[`Backend`](#class_guider_1_1_backend)` & b)` | 
`public  `[`Engine`](#class_guider_1_1_engine_1a7dafeba6d62e216ea214777b0842db20)`(`[`Backend`](#class_guider_1_1_backend)` & b,const std::shared_ptr< `[`Canvas`](#class_guider_1_1_canvas)` > & c)` | 

## Members

#### `public virtual void `[`addChild`](#class_guider_1_1_engine_1a9a521062e6559269ab5c3a67319dc6d0)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_engine_1a9a521062e6559269ab5c3a67319dc6d0}

Adds child.

#### Parameters
* `child`

#### `public virtual void `[`removeChild`](#class_guider_1_1_engine_1ab1a09d7c98dbd6a7073c29948d7defc4)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_engine_1ab1a09d7c98dbd6a7073c29948d7defc4}

Removes child.

#### Parameters
* `child`

#### `public virtual void `[`clearChildren`](#class_guider_1_1_engine_1a82b368f5ebd4a2ab2311456390ab2a04)`()` {#class_guider_1_1_engine_1a82b368f5ebd4a2ab2311456390ab2a04}

Clears all children.

#### `public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_engine_1acee0f3012918c41340ee24732ca4aa07)`()` {#class_guider_1_1_engine_1acee0f3012918c41340ee24732ca4aa07}

Returns iterator to first element.

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_engine_1a9ef9294a321fb347c9a2f6ea5a27c88d)`(`[`Component`](#class_guider_1_1_component)` & c)` {#class_guider_1_1_engine_1a9ef9294a321fb347c9a2f6ea5a27c88d}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public void `[`resize`](#class_guider_1_1_engine_1a91d7d0bca8efd15a4476f833f4b693c8)`(const `[`Vec2`](#class_guider_1_1_vec2)` & size)` {#class_guider_1_1_engine_1a91d7d0bca8efd15a4476f833f4b693c8}

Resizes gui.

#### Parameters
* `size`

#### `public void `[`update`](#class_guider_1_1_engine_1ab065cf36752ca573d73c1c8b915b745f)`()` {#class_guider_1_1_engine_1ab065cf36752ca573d73c1c8b915b745f}

Updates gui.

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_engine_1a82f873f42268ccd17988fa40844ce830)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_engine_1a82f873f42268ccd17988fa40844ce830}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_engine_1a0b257bb657561daaaf83388c0c6e4512)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_engine_1a0b257bb657561daaaf83388c0c6e4512}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onRedraw`](#class_guider_1_1_engine_1ada1482c5fd85cf0f7aee12fe9c2caa75)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_engine_1ada1482c5fd85cf0f7aee12fe9c2caa75}

Secondary callback for drawing.

Enables custom drawing for components. Called every frame that component has invalidated visuals and should be entirely redrawn. Unlike onDraw, component should redraw itself completely. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public void `[`draw`](#class_guider_1_1_engine_1afc8db26ee99873715548ce9141ec68b0)`()` {#class_guider_1_1_engine_1afc8db26ee99873715548ce9141ec68b0}

Draws gui.

#### `public  `[`Engine`](#class_guider_1_1_engine_1aee0b4ef9b678e8d22489269839957167)`(`[`Backend`](#class_guider_1_1_backend)` & b)` {#class_guider_1_1_engine_1aee0b4ef9b678e8d22489269839957167}

#### `public  `[`Engine`](#class_guider_1_1_engine_1a7dafeba6d62e216ea214777b0842db20)`(`[`Backend`](#class_guider_1_1_backend)` & b,const std::shared_ptr< `[`Canvas`](#class_guider_1_1_canvas)` > & c)` {#class_guider_1_1_engine_1a7dafeba6d62e216ea214777b0842db20}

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
`public inline virtual void `[`onDraw`](#class_guider_1_1_empty_component_1a1085d91afd7431203106869295155ee5)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a74bfd3a59f7b9d5e13bd4783584d8fae)`() = default` | 
`public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a64682a6fc627faabb4c49cf4eb15af48)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` | Constructs component from xml.

## Members

#### `public inline virtual void `[`onDraw`](#class_guider_1_1_empty_component_1a1085d91afd7431203106869295155ee5)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_empty_component_1a1085d91afd7431203106869295155ee5}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a74bfd3a59f7b9d5e13bd4783584d8fae)`() = default` {#class_guider_1_1_empty_component_1a74bfd3a59f7b9d5e13bd4783584d8fae}

#### `public  `[`EmptyComponent`](#class_guider_1_1_empty_component_1a64682a6fc627faabb4c49cf4eb15af48)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_empty_component_1a64682a6fc627faabb4c49cf4eb15af48}

Constructs component from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

# class `Guider::RectangleShapeComponent` {#class_guider_1_1_rectangle_shape_component}

```
class Guider::RectangleShapeComponent
  : public Guider::Component
```  

Simple solid color rectangle.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setColor`](#class_guider_1_1_rectangle_shape_component_1a90a5de52107cb89d7cdd1c9d4ab622b5)`(const `[`Color`](#class_guider_1_1_color)` & c)` | Sets color.
`public `[`Color`](#class_guider_1_1_color)` `[`getColor`](#class_guider_1_1_rectangle_shape_component_1aa565accffb47c6bfb14d304b5d8dfc86)`() const noexcept` | Returns color.
`public virtual void `[`onDraw`](#class_guider_1_1_rectangle_shape_component_1a53897f646ed08a8e1cd146c8c01e22b4)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual bool `[`handleEvent`](#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355)`(const `[`Event`](#class_guider_1_1_event)` & event)` | Processes event.
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1aa23c85cee3d17a39cbe3c5186f660431)`()` | 
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6c32b9c9cc8432439040d8ca49eb9b28)`(`[`SizingMode`](#class_guider_1_1_component_1aaead79dd661649a1dd89c545ae50a882)` mode,const `[`Color`](#class_guider_1_1_color)` & c)` | Constructs rectangle from sizing modes and color.
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6df53afefcc3eb2788b7241aa35d78f6)`(float w,float h,const `[`Color`](#class_guider_1_1_color)` & c)` | Constructs rectangle from size and color.
`public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a2049caa77ba33bda0c86f4039c60f415)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` | Constructs rectangle from xml.

## Members

#### `public void `[`setColor`](#class_guider_1_1_rectangle_shape_component_1a90a5de52107cb89d7cdd1c9d4ab622b5)`(const `[`Color`](#class_guider_1_1_color)` & c)` {#class_guider_1_1_rectangle_shape_component_1a90a5de52107cb89d7cdd1c9d4ab622b5}

Sets color.

#### Parameters
* `c` Color.

#### `public `[`Color`](#class_guider_1_1_color)` `[`getColor`](#class_guider_1_1_rectangle_shape_component_1aa565accffb47c6bfb14d304b5d8dfc86)`() const noexcept` {#class_guider_1_1_rectangle_shape_component_1aa565accffb47c6bfb14d304b5d8dfc86}

Returns color.

#### `public virtual void `[`onDraw`](#class_guider_1_1_rectangle_shape_component_1a53897f646ed08a8e1cd146c8c01e22b4)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_rectangle_shape_component_1a53897f646ed08a8e1cd146c8c01e22b4}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355)`(const `[`Event`](#class_guider_1_1_event)` & event)` {#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355}

Processes event.

When overriding, base [handleEvent](#class_guider_1_1_rectangle_shape_component_1a428cc1e9302cddbe2d5ec6c246777355) should be called. 

#### Parameters
* `event` 

#### Returns
True when event should not be futher processed.

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1aa23c85cee3d17a39cbe3c5186f660431)`()` {#class_guider_1_1_rectangle_shape_component_1aa23c85cee3d17a39cbe3c5186f660431}

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6c32b9c9cc8432439040d8ca49eb9b28)`(`[`SizingMode`](#class_guider_1_1_component_1aaead79dd661649a1dd89c545ae50a882)` mode,const `[`Color`](#class_guider_1_1_color)` & c)` {#class_guider_1_1_rectangle_shape_component_1a6c32b9c9cc8432439040d8ca49eb9b28}

Constructs rectangle from sizing modes and color.

#### Parameters
* `mode` Sizing modes. 

* `c` Fill color.

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a6df53afefcc3eb2788b7241aa35d78f6)`(float w,float h,const `[`Color`](#class_guider_1_1_color)` & c)` {#class_guider_1_1_rectangle_shape_component_1a6df53afefcc3eb2788b7241aa35d78f6}

Constructs rectangle from size and color.

#### Parameters
* `w` Width. 

* `h` Height. 

* `c` Fill color.

#### `public  `[`RectangleShapeComponent`](#class_guider_1_1_rectangle_shape_component_1a2049caa77ba33bda0c86f4039c60f415)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_rectangle_shape_component_1a2049caa77ba33bda0c86f4039c60f415}

Constructs rectangle from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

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
`public void `[`setTextColor`](#class_guider_1_1_text_component_1ac2396b92c72c558891eecb755870dae6)`(const `[`Color`](#class_guider_1_1_color)` & color)` | Sets text color.
`public void `[`setFont`](#class_guider_1_1_text_component_1ab8abb8d890ea07186000fbd87a5c4aee)`(const std::string & name)` | Sets font.
`public void `[`setTextAlignment`](#class_guider_1_1_text_component_1a8e3584a29ba60f86c0c73026509616d3)`(`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` | Sets text alignment.
`public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getHorizontalTextAlignment`](#class_guider_1_1_text_component_1a7302863c7a0b761367051978c0f8d5f3)`() const` | Returns horizontal text alignment.
`public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getVerticalTextAlignment`](#class_guider_1_1_text_component_1af5de2f1a47b68d46a7014963e91cf77d)`() const` | Returns vertical text alignment.
`public virtual void `[`onDraw`](#class_guider_1_1_text_component_1a58c626209b1f735d20a46fe9cc270192)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual bool `[`handleEvent`](#class_guider_1_1_text_component_1a1f658e7bce1784136e35920e51ef40aa)`(const `[`Event`](#class_guider_1_1_event)` & event)` | Processes event.
`public virtual std::pair< float, float > `[`getContentSize`](#class_guider_1_1_text_component_1a4393aea4a3af61f61a3bfd013dc3f20d)`(bool getWidth,bool getHeight)` | Returns size of content.
`public  `[`TextComponent`](#class_guider_1_1_text_component_1afbf0aa96225c6ab4ee2ac78e803e752c)`()` | 
`public  `[`TextComponent`](#class_guider_1_1_text_component_1a8de0e9d85ef56590b245d10175ed3e28)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` | Constructs text from xml.

## Members

#### `public void `[`setTextSize`](#class_guider_1_1_text_component_1a1a7dc9ff28a43231a1b1f329139dec07)`(float textSize)` {#class_guider_1_1_text_component_1a1a7dc9ff28a43231a1b1f329139dec07}

Sets text size.

#### Parameters
* `textSize` Text size.

#### `public void `[`setText`](#class_guider_1_1_text_component_1a4a4934aca53e65011ce84fd2202c47a5)`(const std::string & text)` {#class_guider_1_1_text_component_1a4a4934aca53e65011ce84fd2202c47a5}

Sets text.

#### Parameters
* `text` Text.

#### `public void `[`setTextColor`](#class_guider_1_1_text_component_1ac2396b92c72c558891eecb755870dae6)`(const `[`Color`](#class_guider_1_1_color)` & color)` {#class_guider_1_1_text_component_1ac2396b92c72c558891eecb755870dae6}

Sets text color.

#### Parameters
* `color` Color.

#### `public void `[`setFont`](#class_guider_1_1_text_component_1ab8abb8d890ea07186000fbd87a5c4aee)`(const std::string & name)` {#class_guider_1_1_text_component_1ab8abb8d890ea07186000fbd87a5c4aee}

Sets font.

#### Parameters
* `name` Font.

#### `public void `[`setTextAlignment`](#class_guider_1_1_text_component_1a8e3584a29ba60f86c0c73026509616d3)`(`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` {#class_guider_1_1_text_component_1a8e3584a29ba60f86c0c73026509616d3}

Sets text alignment.

#### Parameters
* `horizontal` Horizontal alignment. 

* `vertical` Vertical alignment.

#### `public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getHorizontalTextAlignment`](#class_guider_1_1_text_component_1a7302863c7a0b761367051978c0f8d5f3)`() const` {#class_guider_1_1_text_component_1a7302863c7a0b761367051978c0f8d5f3}

Returns horizontal text alignment.

#### `public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`getVerticalTextAlignment`](#class_guider_1_1_text_component_1af5de2f1a47b68d46a7014963e91cf77d)`() const` {#class_guider_1_1_text_component_1af5de2f1a47b68d46a7014963e91cf77d}

Returns vertical text alignment.

#### `public virtual void `[`onDraw`](#class_guider_1_1_text_component_1a58c626209b1f735d20a46fe9cc270192)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_text_component_1a58c626209b1f735d20a46fe9cc270192}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_text_component_1a1f658e7bce1784136e35920e51ef40aa)`(const `[`Event`](#class_guider_1_1_event)` & event)` {#class_guider_1_1_text_component_1a1f658e7bce1784136e35920e51ef40aa}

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

#### `public  `[`TextComponent`](#class_guider_1_1_text_component_1a8de0e9d85ef56590b245d10175ed3e28)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_text_component_1a8de0e9d85ef56590b245d10175ed3e28}

Constructs text from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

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
`public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getBackgroundDrawable`](#class_guider_1_1_basic_button_component_1ad22e21124d79351ca1e8b89813f9832e)`(`[`ButtonState`](#class_guider_1_1_button_base_1a58d5e566113704d93706eddabdda27cd)` state) const` | Returns drawable for given state.
`public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getCurrentBackgroundDrawable`](#class_guider_1_1_basic_button_component_1a5fa2da01eb6947ad7f21a03058ebffb2)`() const` | Returns drawable for current state.
`public virtual void `[`onDraw`](#class_guider_1_1_basic_button_component_1a149845b1a82c1c33a215479b37d6646e)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual bool `[`handleEvent`](#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c)`(const `[`Event`](#class_guider_1_1_event)` & event)` | Processes event.
`public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a347653c33d4bdcb9937e05c663590b7f)`() = default` | 
`public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a0029553eab59cf49dc730fe2ea80b51d)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` | Constructs button from xml.
`protected virtual `[`Component`](#class_guider_1_1_component)` & `[`getThisComponent`](#class_guider_1_1_basic_button_component_1aa1578e9d91b2e3f8f62bb691c41bf1ef)`()` | Returns this component.

## Members

#### `public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getBackgroundDrawable`](#class_guider_1_1_basic_button_component_1ad22e21124d79351ca1e8b89813f9832e)`(`[`ButtonState`](#class_guider_1_1_button_base_1a58d5e566113704d93706eddabdda27cd)` state) const` {#class_guider_1_1_basic_button_component_1ad22e21124d79351ca1e8b89813f9832e}

Returns drawable for given state.

#### Parameters
* `state` State.

#### `public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getCurrentBackgroundDrawable`](#class_guider_1_1_basic_button_component_1a5fa2da01eb6947ad7f21a03058ebffb2)`() const` {#class_guider_1_1_basic_button_component_1a5fa2da01eb6947ad7f21a03058ebffb2}

Returns drawable for current state.

#### `public virtual void `[`onDraw`](#class_guider_1_1_basic_button_component_1a149845b1a82c1c33a215479b37d6646e)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_basic_button_component_1a149845b1a82c1c33a215479b37d6646e}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c)`(const `[`Event`](#class_guider_1_1_event)` & event)` {#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c}

Processes event.

When overriding, base [handleEvent](#class_guider_1_1_basic_button_component_1a80b5c527afd794c5d5030232deffc14c) should be called. 

#### Parameters
* `event` 

#### Returns
True when event should not be futher processed.

#### `public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a347653c33d4bdcb9937e05c663590b7f)`() = default` {#class_guider_1_1_basic_button_component_1a347653c33d4bdcb9937e05c663590b7f}

#### `public  `[`BasicButtonComponent`](#class_guider_1_1_basic_button_component_1a0029553eab59cf49dc730fe2ea80b51d)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & tag,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_basic_button_component_1a0029553eab59cf49dc730fe2ea80b51d}

Constructs button from xml.

#### Parameters
* `manager` Resource manager. 

* `tag` Xml representation. 

* `pack` Styling information.

#### `protected virtual `[`Component`](#class_guider_1_1_component)` & `[`getThisComponent`](#class_guider_1_1_basic_button_component_1aa1578e9d91b2e3f8f62bb691c41bf1ef)`()` {#class_guider_1_1_basic_button_component_1aa1578e9d91b2e3f8f62bb691c41bf1ef}

Returns this component.

Required by handleClick. 
#### Returns
*this

# class `Guider::AbsoluteContainer` {#class_guider_1_1_absolute_container}

```
class Guider::AbsoluteContainer
  : public Guider::Container
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`addChild`](#class_guider_1_1_absolute_container_1a24557d532f2134f9e7202eab7d833235)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public void `[`addChild`](#class_guider_1_1_absolute_container_1a40cf3510faa6ac8dfa38201f19c2db1a)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child,float x,float y)` | 
`public virtual void `[`removeChild`](#class_guider_1_1_absolute_container_1a668af4a6cb5949efff5b05687ff8ea42)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public virtual void `[`clearChildren`](#class_guider_1_1_absolute_container_1a323d6028a42b0fb50dadf2e6c30168b0)`()` | Clears all children.
`public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_absolute_container_1acdc3f144cf0add85a193e6c7fea185d0)`()` | Returns iterator to first element.
`public virtual void `[`poke`](#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba)`()` | Updates element.
`public virtual void `[`onResize`](#class_guider_1_1_absolute_container_1ade1ac3358507d265e4eaf3fe237ccadb)`(const `[`Rect`](#class_guider_1_1_rect)` & lastBounds)` | Callback for bounds change.
`public virtual void `[`onChildStain`](#class_guider_1_1_absolute_container_1a2a3673b4eb764a916444c1f3b91c3fa9)`(`[`Component`](#class_guider_1_1_component)` & c)` | Callback for childs invalidation.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_absolute_container_1a6eeae88e4fe6695f4d2dfd1374711a25)`(`[`Component`](#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public virtual void `[`onMaskDraw`](#class_guider_1_1_absolute_container_1a96659c2e24107ef5ed5a4fc5c34e4af7)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_absolute_container_1ae6a78b94a818721c6285d14e6da23c97)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.

## Members

#### `public virtual void `[`addChild`](#class_guider_1_1_absolute_container_1a24557d532f2134f9e7202eab7d833235)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_absolute_container_1a24557d532f2134f9e7202eab7d833235}

Adds child.

#### Parameters
* `child`

#### `public void `[`addChild`](#class_guider_1_1_absolute_container_1a40cf3510faa6ac8dfa38201f19c2db1a)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child,float x,float y)` {#class_guider_1_1_absolute_container_1a40cf3510faa6ac8dfa38201f19c2db1a}

#### `public virtual void `[`removeChild`](#class_guider_1_1_absolute_container_1a668af4a6cb5949efff5b05687ff8ea42)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_absolute_container_1a668af4a6cb5949efff5b05687ff8ea42}

Removes child.

#### Parameters
* `child`

#### `public virtual void `[`clearChildren`](#class_guider_1_1_absolute_container_1a323d6028a42b0fb50dadf2e6c30168b0)`()` {#class_guider_1_1_absolute_container_1a323d6028a42b0fb50dadf2e6c30168b0}

Clears all children.

#### `public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_absolute_container_1acdc3f144cf0add85a193e6c7fea185d0)`()` {#class_guider_1_1_absolute_container_1acdc3f144cf0add85a193e6c7fea185d0}

Returns iterator to first element.

#### `public virtual void `[`poke`](#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba)`()` {#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba}

Updates element.

When overriding, base [poke](#class_guider_1_1_absolute_container_1af5797f717a6023d2065742be8421fdba) should be called.

#### `public virtual void `[`onResize`](#class_guider_1_1_absolute_container_1ade1ac3358507d265e4eaf3fe237ccadb)`(const `[`Rect`](#class_guider_1_1_rect)` & lastBounds)` {#class_guider_1_1_absolute_container_1ade1ac3358507d265e4eaf3fe237ccadb}

Callback for bounds change.

Preferred way of handling is to mark internal structure as invalid and recalculate it in the next poke call. 

#### Parameters
* `lastBounds` bounds from before the change.

#### `public virtual void `[`onChildStain`](#class_guider_1_1_absolute_container_1a2a3673b4eb764a916444c1f3b91c3fa9)`(`[`Component`](#class_guider_1_1_component)` & c)` {#class_guider_1_1_absolute_container_1a2a3673b4eb764a916444c1f3b91c3fa9}

Callback for childs invalidation.

#### Parameters
* `c` child

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_absolute_container_1a6eeae88e4fe6695f4d2dfd1374711a25)`(`[`Component`](#class_guider_1_1_component)` & c)` {#class_guider_1_1_absolute_container_1a6eeae88e4fe6695f4d2dfd1374711a25}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_absolute_container_1a96659c2e24107ef5ed5a4fc5c34e4af7)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_absolute_container_1a96659c2e24107ef5ed5a4fc5c34e4af7}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_absolute_container_1ae6a78b94a818721c6285d14e6da23c97)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_absolute_container_1ae6a78b94a818721c6285d14e6da23c97}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

# class `Guider::ListContainer` {#class_guider_1_1_list_container}

```
class Guider::ListContainer
  : public Guider::Container
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setOrientation`](#class_guider_1_1_list_container_1a4f4b704c7b2e2f8ab478444f49efb7bb)`(bool horizontal)` | 
`public void `[`setBackgroundColor`](#class_guider_1_1_list_container_1a64d13adc7b2feed66ec8e723b3bdf4ff)`(const `[`Color`](#class_guider_1_1_color)` & color)` | 
`public virtual void `[`addChild`](#class_guider_1_1_list_container_1a80533caa9ca777ba2fc2617213095816)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public virtual void `[`removeChild`](#class_guider_1_1_list_container_1a35d5313869528464a57cdda3f371cd60)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public void `[`removeChild`](#class_guider_1_1_list_container_1aed9bbe134b79f87e117c62117d2fe6d8)`(unsigned n)` | 
`public virtual void `[`clearChildren`](#class_guider_1_1_list_container_1a51f56a51f406c75d478fe235f45811b7)`()` | Clears all children.
`public size_t `[`getChildrenCount`](#class_guider_1_1_list_container_1a72ddbd41bc4acc8dbe5bc6ff101d0eca)`() const` | 
`public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`getChild`](#class_guider_1_1_list_container_1ad13e39b1d33574271f36a4cf2efbce6e)`(unsigned i)` | 
`public virtual void `[`onMaskDraw`](#class_guider_1_1_list_container_1a08b166edecd5b87900953b8bf2da7538)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_list_container_1ad4684d7a1313ad1f920997cb1f108791)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual void `[`onRedraw`](#class_guider_1_1_list_container_1a9142e8261f8879188abc8bdf3d3cb13d)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Secondary callback for drawing.
`public virtual void `[`poke`](#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a)`()` | Updates element.
`public virtual void `[`onResize`](#class_guider_1_1_list_container_1aaef4edfeb6a4b8a0e2af067f1fda9ea2)`(const `[`Rect`](#class_guider_1_1_rect)` & lastBounds)` | Callback for bounds change.
`public virtual void `[`onChildStain`](#class_guider_1_1_list_container_1a6872a51392bc0dc0d01fc8ff2ffa650e)`(`[`Component`](#class_guider_1_1_component)` & c)` | Callback for childs invalidation.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_list_container_1a6c5297024534ee9264ddd2132de66622)`(`[`Component`](#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_list_container_1ace5c300b53ff92068c76a196e7f84d46)`()` | Returns iterator to first element.
`public virtual std::pair< `[`DimensionDesc](#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_list_container_1a61487dd900e5ed864ebb0e6197e9b97e)`(const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & height)` | Measures components desired size.
`public  `[`ListContainer`](#class_guider_1_1_list_container_1abdc6816405c92c8c905c3e64ee23ce15)`()` | 
`public  `[`ListContainer`](#class_guider_1_1_list_container_1ac98cf73666980918f9d85b541bc6aefd)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & config,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & style)` | 

## Members

#### `public void `[`setOrientation`](#class_guider_1_1_list_container_1a4f4b704c7b2e2f8ab478444f49efb7bb)`(bool horizontal)` {#class_guider_1_1_list_container_1a4f4b704c7b2e2f8ab478444f49efb7bb}

#### `public void `[`setBackgroundColor`](#class_guider_1_1_list_container_1a64d13adc7b2feed66ec8e723b3bdf4ff)`(const `[`Color`](#class_guider_1_1_color)` & color)` {#class_guider_1_1_list_container_1a64d13adc7b2feed66ec8e723b3bdf4ff}

#### `public virtual void `[`addChild`](#class_guider_1_1_list_container_1a80533caa9ca777ba2fc2617213095816)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_list_container_1a80533caa9ca777ba2fc2617213095816}

Adds child.

#### Parameters
* `child`

#### `public virtual void `[`removeChild`](#class_guider_1_1_list_container_1a35d5313869528464a57cdda3f371cd60)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_list_container_1a35d5313869528464a57cdda3f371cd60}

Removes child.

#### Parameters
* `child`

#### `public void `[`removeChild`](#class_guider_1_1_list_container_1aed9bbe134b79f87e117c62117d2fe6d8)`(unsigned n)` {#class_guider_1_1_list_container_1aed9bbe134b79f87e117c62117d2fe6d8}

#### `public virtual void `[`clearChildren`](#class_guider_1_1_list_container_1a51f56a51f406c75d478fe235f45811b7)`()` {#class_guider_1_1_list_container_1a51f56a51f406c75d478fe235f45811b7}

Clears all children.

#### `public size_t `[`getChildrenCount`](#class_guider_1_1_list_container_1a72ddbd41bc4acc8dbe5bc6ff101d0eca)`() const` {#class_guider_1_1_list_container_1a72ddbd41bc4acc8dbe5bc6ff101d0eca}

#### `public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`getChild`](#class_guider_1_1_list_container_1ad13e39b1d33574271f36a4cf2efbce6e)`(unsigned i)` {#class_guider_1_1_list_container_1ad13e39b1d33574271f36a4cf2efbce6e}

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_list_container_1a08b166edecd5b87900953b8bf2da7538)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_list_container_1a08b166edecd5b87900953b8bf2da7538}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_list_container_1ad4684d7a1313ad1f920997cb1f108791)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_list_container_1ad4684d7a1313ad1f920997cb1f108791}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onRedraw`](#class_guider_1_1_list_container_1a9142e8261f8879188abc8bdf3d3cb13d)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_list_container_1a9142e8261f8879188abc8bdf3d3cb13d}

Secondary callback for drawing.

Enables custom drawing for components. Called every frame that component has invalidated visuals and should be entirely redrawn. Unlike onDraw, component should redraw itself completely. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`poke`](#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a)`()` {#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a}

Updates element.

When overriding, base [poke](#class_guider_1_1_list_container_1a11ed82938d30a5fe2d73a7715d27475a) should be called.

#### `public virtual void `[`onResize`](#class_guider_1_1_list_container_1aaef4edfeb6a4b8a0e2af067f1fda9ea2)`(const `[`Rect`](#class_guider_1_1_rect)` & lastBounds)` {#class_guider_1_1_list_container_1aaef4edfeb6a4b8a0e2af067f1fda9ea2}

Callback for bounds change.

Preferred way of handling is to mark internal structure as invalid and recalculate it in the next poke call. 

#### Parameters
* `lastBounds` bounds from before the change.

#### `public virtual void `[`onChildStain`](#class_guider_1_1_list_container_1a6872a51392bc0dc0d01fc8ff2ffa650e)`(`[`Component`](#class_guider_1_1_component)` & c)` {#class_guider_1_1_list_container_1a6872a51392bc0dc0d01fc8ff2ffa650e}

Callback for childs invalidation.

#### Parameters
* `c` child

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_list_container_1a6c5297024534ee9264ddd2132de66622)`(`[`Component`](#class_guider_1_1_component)` & c)` {#class_guider_1_1_list_container_1a6c5297024534ee9264ddd2132de66622}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_list_container_1ace5c300b53ff92068c76a196e7f84d46)`()` {#class_guider_1_1_list_container_1ace5c300b53ff92068c76a196e7f84d46}

Returns iterator to first element.

#### `public virtual std::pair< `[`DimensionDesc](#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_list_container_1a61487dd900e5ed864ebb0e6197e9b97e)`(const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & height)` {#class_guider_1_1_list_container_1a61487dd900e5ed864ebb0e6197e9b97e}

Measures components desired size.

#### Parameters
* `width` Width sugesstion. 

* `height` Height suggestion. 

#### Returns
Measurements desired by component.

#### `public  `[`ListContainer`](#class_guider_1_1_list_container_1abdc6816405c92c8c905c3e64ee23ce15)`()` {#class_guider_1_1_list_container_1abdc6816405c92c8c905c3e64ee23ce15}

#### `public  `[`ListContainer`](#class_guider_1_1_list_container_1ac98cf73666980918f9d85b541bc6aefd)`(`[`Manager`](#class_guider_1_1_manager)` & manager,const XML::Tag & config,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & style)` {#class_guider_1_1_list_container_1ac98cf73666980918f9d85b541bc6aefd}

# class `Guider::ConstraintsContainer` {#class_guider_1_1_constraints_container}

```
class Guider::ConstraintsContainer
  : public Guider::Container
  : public std::enable_shared_from_this< ConstraintsContainer >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setBackgroundColor`](#class_guider_1_1_constraints_container_1adb7b1595de9d8f379208abd8460c1ccd)`(const `[`Color`](#class_guider_1_1_color)` & color)` | Sets background color and invalidates visuals. All colors except that are not fully transparent are converted to fully opaque. Forces visual invalidation.
`public virtual void `[`poke`](#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115)`()` | Updates element.
`public virtual void `[`onResize`](#class_guider_1_1_constraints_container_1ad1ad03054297c5af081fb1869a3e18ce)`(const `[`Rect`](#class_guider_1_1_rect)` & lastBounds)` | Callback for bounds change.
`public virtual void `[`onChildStain`](#class_guider_1_1_constraints_container_1aeafc83453b8c561188ac9bba5f412354)`(`[`Component`](#class_guider_1_1_component)` & c)` | Callback for childs invalidation.
`public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_constraints_container_1a37f2400b380f091acaa88e78406b1482)`(`[`Component`](#class_guider_1_1_component)` & c)` | Callback for childs visual invalidation.
`public virtual bool `[`handleEvent`](#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0)`(const `[`Event`](#class_guider_1_1_event)` & event)` | Processes event.
`public virtual std::pair< `[`DimensionDesc](#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_constraints_container_1a40428c03167f1973d682cf63164e63fb)`(const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & height)` | Measures components desired size.
`public virtual void `[`removeChild`](#class_guider_1_1_constraints_container_1ac3db9e2637284f7c666ff0c35d8e9e41)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Removes child.
`public virtual void `[`clearChildren`](#class_guider_1_1_constraints_container_1a1e56ca951f6e0e5ed5377f6abe3c60e7)`()` | Clears all children.
`public virtual void `[`addChild`](#class_guider_1_1_constraints_container_1a834724c81cf232034a8227c1de797f8d)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` | Adds child.
`public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_constraints_container_1a3b38a40572ccfd4bddab6d220cbfedff)`()` | Returns iterator to first element.
`public std::unique_ptr< `[`RegularConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder)` > `[`addConstraint`](#class_guider_1_1_constraints_container_1a7fb36e98da84ee9cfb24336257490e1e)`(`[`Constraint::Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool constOffset)` | Creates regural constraint for given element.
`public std::unique_ptr< `[`ChainConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder)` > `[`addChainConstraint`](#class_guider_1_1_constraints_container_1a7f28ca26767f78da9108bbc68bf586db)`(`[`Constraint::Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const std::vector< `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` > & targets,bool constOffset)` | Creates chain constraint for given element.
`public virtual void `[`onMaskDraw`](#class_guider_1_1_constraints_container_1ad6498c54fcdb353c99421b93ad4da712)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` | Callback for drawing mask.
`public virtual void `[`onDraw`](#class_guider_1_1_constraints_container_1a370cbae7b717bd99e31f229faa3bb7d9)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Main callback for drawing component.
`public virtual void `[`onRedraw`](#class_guider_1_1_constraints_container_1a2d1acf67076551fc9af9af9db2c5de59)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` | Secondary callback for drawing.
`public virtual void `[`postXmlConstruction`](#class_guider_1_1_constraints_container_1a290067515f572fc304004a45f0603820)`(`[`Manager`](#class_guider_1_1_manager)` & m,const XML::Tag & config,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` | 
`public  `[`ConstraintsContainer`](#class_guider_1_1_constraints_container_1af98c271536aa002e155ed61bff623132)`()` | 

## Members

#### `public void `[`setBackgroundColor`](#class_guider_1_1_constraints_container_1adb7b1595de9d8f379208abd8460c1ccd)`(const `[`Color`](#class_guider_1_1_color)` & color)` {#class_guider_1_1_constraints_container_1adb7b1595de9d8f379208abd8460c1ccd}

Sets background color and invalidates visuals. All colors except that are not fully transparent are converted to fully opaque. Forces visual invalidation.

#### Parameters
* `color` new background color.

#### `public virtual void `[`poke`](#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115)`()` {#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115}

Updates element.

When overriding, base [poke](#class_guider_1_1_constraints_container_1a4d994dde5dd8f39e72436fd52723f115) should be called.

#### `public virtual void `[`onResize`](#class_guider_1_1_constraints_container_1ad1ad03054297c5af081fb1869a3e18ce)`(const `[`Rect`](#class_guider_1_1_rect)` & lastBounds)` {#class_guider_1_1_constraints_container_1ad1ad03054297c5af081fb1869a3e18ce}

Callback for bounds change.

Preferred way of handling is to mark internal structure as invalid and recalculate it in the next poke call. 

#### Parameters
* `lastBounds` bounds from before the change.

#### `public virtual void `[`onChildStain`](#class_guider_1_1_constraints_container_1aeafc83453b8c561188ac9bba5f412354)`(`[`Component`](#class_guider_1_1_component)` & c)` {#class_guider_1_1_constraints_container_1aeafc83453b8c561188ac9bba5f412354}

Callback for childs invalidation.

#### Parameters
* `c` child

#### `public virtual void `[`onChildNeedsRedraw`](#class_guider_1_1_constraints_container_1a37f2400b380f091acaa88e78406b1482)`(`[`Component`](#class_guider_1_1_component)` & c)` {#class_guider_1_1_constraints_container_1a37f2400b380f091acaa88e78406b1482}

Callback for childs visual invalidation.

Called every time direct child is invalidated. 
#### Parameters
* `c` child

#### `public virtual bool `[`handleEvent`](#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0)`(const `[`Event`](#class_guider_1_1_event)` & event)` {#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0}

Processes event.

When overriding, base [handleEvent](#class_guider_1_1_constraints_container_1a8c3f1f70b895989d794a0a8530d610a0) should be called. 

#### Parameters
* `event` 

#### Returns
True when event should not be futher processed.

#### `public virtual std::pair< `[`DimensionDesc](#class_guider_1_1_component_1_1_dimension_desc), [DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` > `[`measure`](#class_guider_1_1_constraints_container_1a40428c03167f1973d682cf63164e63fb)`(const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & width,const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` & height)` {#class_guider_1_1_constraints_container_1a40428c03167f1973d682cf63164e63fb}

Measures components desired size.

#### Parameters
* `width` Width sugesstion. 

* `height` Height suggestion. 

#### Returns
Measurements desired by component.

#### `public virtual void `[`removeChild`](#class_guider_1_1_constraints_container_1ac3db9e2637284f7c666ff0c35d8e9e41)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_constraints_container_1ac3db9e2637284f7c666ff0c35d8e9e41}

Removes child.

#### Parameters
* `child`

#### `public virtual void `[`clearChildren`](#class_guider_1_1_constraints_container_1a1e56ca951f6e0e5ed5377f6abe3c60e7)`()` {#class_guider_1_1_constraints_container_1a1e56ca951f6e0e5ed5377f6abe3c60e7}

Clears all children.

#### `public virtual void `[`addChild`](#class_guider_1_1_constraints_container_1a834724c81cf232034a8227c1de797f8d)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & child)` {#class_guider_1_1_constraints_container_1a834724c81cf232034a8227c1de797f8d}

Adds child.

#### Parameters
* `child`

#### `public virtual `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` `[`firstElement`](#class_guider_1_1_constraints_container_1a3b38a40572ccfd4bddab6d220cbfedff)`()` {#class_guider_1_1_constraints_container_1a3b38a40572ccfd4bddab6d220cbfedff}

Returns iterator to first element.

#### `public std::unique_ptr< `[`RegularConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder)` > `[`addConstraint`](#class_guider_1_1_constraints_container_1a7fb36e98da84ee9cfb24336257490e1e)`(`[`Constraint::Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool constOffset)` {#class_guider_1_1_constraints_container_1a7fb36e98da84ee9cfb24336257490e1e}

Creates regural constraint for given element.

#### Parameters
* `orientation` either Vertical or Horizontal, 

* `target` target, 

* `constOffset` if true, size of target is calculated based on offset from edges, otherwise offset is calculated based on size, 

#### Returns
Returns wrapper for created constraint.

#### `public std::unique_ptr< `[`ChainConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder)` > `[`addChainConstraint`](#class_guider_1_1_constraints_container_1a7f28ca26767f78da9108bbc68bf586db)`(`[`Constraint::Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` orientation,const std::vector< `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` > & targets,bool constOffset)` {#class_guider_1_1_constraints_container_1a7f28ca26767f78da9108bbc68bf586db}

Creates chain constraint for given element.

#### Parameters
* `orientation` either Vertical or Horizontal, 

* `targets` targets, 

* `constOffset` if true, size of target is calculated based on offset from edges, otherwise offset is calculated based on size. 

#### Returns
Returns wrapper for created constraint.

#### `public virtual void `[`onMaskDraw`](#class_guider_1_1_constraints_container_1ad6498c54fcdb353c99421b93ad4da712)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas) const` {#class_guider_1_1_constraints_container_1ad6498c54fcdb353c99421b93ad4da712}

Callback for drawing mask.

Called every time direct child needs redraw. Should not modify any internal state(for potential redrawing in the same frame). 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onDraw`](#class_guider_1_1_constraints_container_1a370cbae7b717bd99e31f229faa3bb7d9)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_constraints_container_1a370cbae7b717bd99e31f229faa3bb7d9}

Main callback for drawing component.

Enables custom drawing for components. Called every frame that component has invalided visuals. Component is allowed to not redraw itself every frame, but rather only draw updated fragments. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`onRedraw`](#class_guider_1_1_constraints_container_1a2d1acf67076551fc9af9af9db2c5de59)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas)` {#class_guider_1_1_constraints_container_1a2d1acf67076551fc9af9af9db2c5de59}

Secondary callback for drawing.

Enables custom drawing for components. Called every frame that component has invalidated visuals and should be entirely redrawn. Unlike onDraw, component should redraw itself completely. 

Should not be called directly. 

#### Parameters
* `canvas` Target surface.

#### `public virtual void `[`postXmlConstruction`](#class_guider_1_1_constraints_container_1a290067515f572fc304004a45f0603820)`(`[`Manager`](#class_guider_1_1_manager)` & m,const XML::Tag & config,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & pack)` {#class_guider_1_1_constraints_container_1a290067515f572fc304004a45f0603820}

#### `public  `[`ConstraintsContainer`](#class_guider_1_1_constraints_container_1af98c271536aa002e155ed61bff623132)`()` {#class_guider_1_1_constraints_container_1af98c271536aa002e155ed61bff623132}

# class `Guider::ComponentBindings` {#class_guider_1_1_component_bindings}

Container for id mapping.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`registerElement`](#class_guider_1_1_component_bindings_1aad5dd5cc8504306a4a50df2e44947ec4)`(const std::string name,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & component)` | 
`public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`getElementById`](#class_guider_1_1_component_bindings_1a0c0417e5c0383f701fc7a40798c760ae)`(const std::string & name)` | 

## Members

#### `public void `[`registerElement`](#class_guider_1_1_component_bindings_1aad5dd5cc8504306a4a50df2e44947ec4)`(const std::string name,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & component)` {#class_guider_1_1_component_bindings_1aad5dd5cc8504306a4a50df2e44947ec4}

#### `public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`getElementById`](#class_guider_1_1_component_bindings_1a0c0417e5c0383f701fc7a40798c760ae)`(const std::string & name)` {#class_guider_1_1_component_bindings_1a0c0417e5c0383f701fc7a40798c760ae}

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
`public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableById`](#class_guider_1_1_manager_1a466c67500f4b3b490e24cd551aea569d)`(uint64_t id)` | Returns drawable that is mapped to the specified id.
`public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByName`](#class_guider_1_1_manager_1aa52005a9078806083edf6c2973daebc5)`(const std::string & name)` | Retunrs drawable that is mapped to the specified name.
`public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByText`](#class_guider_1_1_manager_1a93054ff04a0ad0b357938c52e3a714da)`(const std::string & text)` | Returns drawable based on property string.
`public std::shared_ptr< `[`Resources::FontResource`](#class_guider_1_1_resources_1_1_font_resource)` > `[`getFontByName`](#class_guider_1_1_manager_1aad25de7ee8ce031d3b9c20efdc7bd260)`(const std::string & name)` | Returns font that is mapped to the specified name.
`public void `[`registerDrawable`](#class_guider_1_1_manager_1a998d465801b054089f60797172562687)`(const std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > & drawable,uint64_t id,const std::string & name)` | Registers drawable with given id and name.
`public void `[`loadDrawable`](#class_guider_1_1_manager_1a21731a7a493e5bb701b96f6847e70e41)`(const std::string & filename,uint64_t id,const std::string & name)` | Loads drawable from file.
`public void `[`loadDrawable`](#class_guider_1_1_manager_1a7ac267d44b79096f6c20d3c01c54ebea)`(const std::string & filename,const std::string & name)` | Loads drawable from file.
`public void `[`loadFont`](#class_guider_1_1_manager_1a3d72a36bf7f1a040b45aee8f74b07082)`(const std::string & filename,const std::string & name)` | Loads font from file.
`public `[`StylingPack`](#struct_guider_1_1_styling_pack)` `[`generateStyleInfo`](#class_guider_1_1_manager_1ae05699c9b0ec08f65246bd021c698868)`(const XML::Tag & config,const `[`Theme`](#class_guider_1_1_theme)` & parent)` | Generates styling info from xml.
`public void `[`registerTypeCreator`](#class_guider_1_1_manager_1a9bf210565f97ed0cf49bf1eaf1ce73e6)`(const std::function< `[`Component::Type](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)([Manager](#class_guider_1_1_manager) &, const XML::Tag &, [ComponentBindings](#class_guider_1_1_component_bindings) &, const [StylingPack`](#struct_guider_1_1_styling_pack) &)`> & f,const std::string & name)` | Registers creator for given type.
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
`public void `[`setDefaultStyle`](#class_guider_1_1_manager_1ab5b7c059992c1006429979c7cdad3a79)`(const std::string & component,const `[`Style`](#class_guider_1_1_style)` & style)` | Sets default style for component.
`public void `[`loadStyleFromXml`](#class_guider_1_1_manager_1a7b62c5a8173f586e09097864f0865a54)`(const XML::Tag & xml)` | Loads style from xml.
`public void `[`loadStylesFromXmlFile`](#class_guider_1_1_manager_1af54a9d00e4399ec0bd31a9b4bd9f2943)`(const std::string & filename)` | Loads styles from xml file.
`public `[`Style`](#class_guider_1_1_style)` `[`getDefaultStyleFor`](#class_guider_1_1_manager_1a985ab4245ddeacfbd96c2a948eb377d3)`(const std::string & component)` | Returns default style for component.
`public void `[`registerTheme`](#class_guider_1_1_manager_1a584dae7c26cfc58d0aa4ceea463130ce)`(const std::string & name,const `[`Theme`](#class_guider_1_1_theme)` & theme)` | Registers theme.
`public void `[`registerTheme`](#class_guider_1_1_manager_1ae0180bd317e6063919c25cedec8869a3)`(const std::string & name,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & theme)` | Registers extended theme.
`public void `[`loadThemeFromXml`](#class_guider_1_1_manager_1ab68991b8cf251680497bea1caa7c1483)`(const XML::Tag & xml)` | Loads theme from xml.
`public void `[`loadThemesFromXmlFile`](#class_guider_1_1_manager_1a6e11149ead2245732fced6a47e888a8f)`(const std::string & filename)` | Loads themes from xml file.
`public `[`StylingPack`](#struct_guider_1_1_styling_pack)` `[`getTheme`](#class_guider_1_1_manager_1a980bd56611d1583907981a0e98f6b411)`(const std::string & theme)` | Returns theme by name.
`public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a19ec0ea80250a04c3675605fb6812bf6)`(const XML::Tag & xml,`[`ComponentBindings`](#class_guider_1_1_component_bindings)` & bindings,const `[`Theme`](#class_guider_1_1_theme)` & parentTheme)` | Instatiates gui structure.
`public inline `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a53b768aa8c18e3f51f34688ce8ad563c)`(const XML::Tag & xml,const `[`Theme`](#class_guider_1_1_theme)` & parentStyle)` | Instatiates gui structure.
`public inline `[`Backend`](#class_guider_1_1_backend)` & `[`getBackend`](#class_guider_1_1_manager_1a41dc2d3ab5f5b66d5ea5ad84247859b7)`()` | Returns drawing backend.
`public inline  `[`Manager`](#class_guider_1_1_manager_1a3372e09aa08416016d329042e63b78c3)`(`[`Backend`](#class_guider_1_1_backend)` & b)` | 

## Members

#### `public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableById`](#class_guider_1_1_manager_1a466c67500f4b3b490e24cd551aea569d)`(uint64_t id)` {#class_guider_1_1_manager_1a466c67500f4b3b490e24cd551aea569d}

Returns drawable that is mapped to the specified id.

#### Parameters
* `id` Resource id.

#### `public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByName`](#class_guider_1_1_manager_1aa52005a9078806083edf6c2973daebc5)`(const std::string & name)` {#class_guider_1_1_manager_1aa52005a9078806083edf6c2973daebc5}

Retunrs drawable that is mapped to the specified name.

#### Parameters
* `name` Resource name.

#### `public std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`getDrawableByText`](#class_guider_1_1_manager_1a93054ff04a0ad0b357938c52e3a714da)`(const std::string & text)` {#class_guider_1_1_manager_1a93054ff04a0ad0b357938c52e3a714da}

Returns drawable based on property string.

May return stored resource or solid color rect based on input. 
#### Parameters
* `text` Property string.

#### `public std::shared_ptr< `[`Resources::FontResource`](#class_guider_1_1_resources_1_1_font_resource)` > `[`getFontByName`](#class_guider_1_1_manager_1aad25de7ee8ce031d3b9c20efdc7bd260)`(const std::string & name)` {#class_guider_1_1_manager_1aad25de7ee8ce031d3b9c20efdc7bd260}

Returns font that is mapped to the specified name.

#### Parameters
* `name` Font name.

#### `public void `[`registerDrawable`](#class_guider_1_1_manager_1a998d465801b054089f60797172562687)`(const std::shared_ptr< `[`Resources::Drawable`](#class_guider_1_1_resources_1_1_drawable)` > & drawable,uint64_t id,const std::string & name)` {#class_guider_1_1_manager_1a998d465801b054089f60797172562687}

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

#### `public `[`StylingPack`](#struct_guider_1_1_styling_pack)` `[`generateStyleInfo`](#class_guider_1_1_manager_1ae05699c9b0ec08f65246bd021c698868)`(const XML::Tag & config,const `[`Theme`](#class_guider_1_1_theme)` & parent)` {#class_guider_1_1_manager_1ae05699c9b0ec08f65246bd021c698868}

Generates styling info from xml.

When parsing xml styling info, registered properties for given component type are used. 
#### Parameters
* `config` xml data. 

* `parent` Parent styling info.

#### `public void `[`registerTypeCreator`](#class_guider_1_1_manager_1a9bf210565f97ed0cf49bf1eaf1ce73e6)`(const std::function< `[`Component::Type](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)([Manager](#class_guider_1_1_manager) &, const XML::Tag &, [ComponentBindings](#class_guider_1_1_component_bindings) &, const [StylingPack`](#struct_guider_1_1_styling_pack) &)`> & f,const std::string & name)` {#class_guider_1_1_manager_1a9bf210565f97ed0cf49bf1eaf1ce73e6}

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

#### `public void `[`setDefaultStyle`](#class_guider_1_1_manager_1ab5b7c059992c1006429979c7cdad3a79)`(const std::string & component,const `[`Style`](#class_guider_1_1_style)` & style)` {#class_guider_1_1_manager_1ab5b7c059992c1006429979c7cdad3a79}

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

#### `public `[`Style`](#class_guider_1_1_style)` `[`getDefaultStyleFor`](#class_guider_1_1_manager_1a985ab4245ddeacfbd96c2a948eb377d3)`(const std::string & component)` {#class_guider_1_1_manager_1a985ab4245ddeacfbd96c2a948eb377d3}

Returns default style for component.

#### Parameters
* `component` Component.

#### `public void `[`registerTheme`](#class_guider_1_1_manager_1a584dae7c26cfc58d0aa4ceea463130ce)`(const std::string & name,const `[`Theme`](#class_guider_1_1_theme)` & theme)` {#class_guider_1_1_manager_1a584dae7c26cfc58d0aa4ceea463130ce}

Registers theme.

#### Parameters
* `name` Themes name. 

* `theme` Theme.

#### `public void `[`registerTheme`](#class_guider_1_1_manager_1ae0180bd317e6063919c25cedec8869a3)`(const std::string & name,const `[`StylingPack`](#struct_guider_1_1_styling_pack)` & theme)` {#class_guider_1_1_manager_1ae0180bd317e6063919c25cedec8869a3}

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

#### `public `[`StylingPack`](#struct_guider_1_1_styling_pack)` `[`getTheme`](#class_guider_1_1_manager_1a980bd56611d1583907981a0e98f6b411)`(const std::string & theme)` {#class_guider_1_1_manager_1a980bd56611d1583907981a0e98f6b411}

Returns theme by name.

#### Parameters
* `theme` Name.

#### `public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a19ec0ea80250a04c3675605fb6812bf6)`(const XML::Tag & xml,`[`ComponentBindings`](#class_guider_1_1_component_bindings)` & bindings,const `[`Theme`](#class_guider_1_1_theme)` & parentTheme)` {#class_guider_1_1_manager_1a19ec0ea80250a04c3675605fb6812bf6}

Instatiates gui structure.

#### Parameters
* `xml` Xml source. 

* `bindings` Bindings to capture ids. 

* `parentTheme` Parent styling info. 

#### Returns
Root element of created structure.

#### `public inline `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`instantiate`](#class_guider_1_1_manager_1a53b768aa8c18e3f51f34688ce8ad563c)`(const XML::Tag & xml,const `[`Theme`](#class_guider_1_1_theme)` & parentStyle)` {#class_guider_1_1_manager_1a53b768aa8c18e3f51f34688ce8ad563c}

Instatiates gui structure.

#### Parameters
* `xml` Xml source. 

* `parentStyle` Parent styling info. 

#### Returns
Root element of created structure.

#### `public inline `[`Backend`](#class_guider_1_1_backend)` & `[`getBackend`](#class_guider_1_1_manager_1a41dc2d3ab5f5b66d5ea5ad84247859b7)`()` {#class_guider_1_1_manager_1a41dc2d3ab5f5b66d5ea5ad84247859b7}

Returns drawing backend.

#### `public inline  `[`Manager`](#class_guider_1_1_manager_1a3372e09aa08416016d329042e63b78c3)`(`[`Backend`](#class_guider_1_1_backend)` & b)` {#class_guider_1_1_manager_1a3372e09aa08416016d329042e63b78c3}

# class `Guider::Style` {#class_guider_1_1_style}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::unordered_map< std::string, std::shared_ptr< `[`Styles::Value`](#class_guider_1_1_styles_1_1_value)` > > `[`attributes`](#class_guider_1_1_style_1a1b5e1f270d4cea8f78edb05b6a586cc4) | 
`public void `[`inheritAttributes`](#class_guider_1_1_style_1a85427ef3f05af01bc3c180a56e0aee83)`(const `[`Style`](#class_guider_1_1_style)` & parentStyle)` | 
`public std::shared_ptr< `[`Styles::Value`](#class_guider_1_1_styles_1_1_value)` > `[`getAttribute`](#class_guider_1_1_style_1a4a341ee8b884d70adb6813b8ad33d2f8)`(const std::string & name) const` | 
`public void `[`setAttribute`](#class_guider_1_1_style_1a0dd7e614113239c26cf79e7935b14bce)`(const std::string & name,const std::shared_ptr< `[`Styles::Value`](#class_guider_1_1_styles_1_1_value)` > & value)` | 
`public void `[`setAttribute`](#class_guider_1_1_style_1a014fd0e394c8c7a709a27331c207778b)`(const std::string & name,const std::string & variable)` | 
`public void `[`removeAttribute`](#class_guider_1_1_style_1aa7a55961f8a237079809c35894e9d745)`(const std::string & name)` | 

## Members

#### `public std::unordered_map< std::string, std::shared_ptr< `[`Styles::Value`](#class_guider_1_1_styles_1_1_value)` > > `[`attributes`](#class_guider_1_1_style_1a1b5e1f270d4cea8f78edb05b6a586cc4) {#class_guider_1_1_style_1a1b5e1f270d4cea8f78edb05b6a586cc4}

#### `public void `[`inheritAttributes`](#class_guider_1_1_style_1a85427ef3f05af01bc3c180a56e0aee83)`(const `[`Style`](#class_guider_1_1_style)` & parentStyle)` {#class_guider_1_1_style_1a85427ef3f05af01bc3c180a56e0aee83}

#### `public std::shared_ptr< `[`Styles::Value`](#class_guider_1_1_styles_1_1_value)` > `[`getAttribute`](#class_guider_1_1_style_1a4a341ee8b884d70adb6813b8ad33d2f8)`(const std::string & name) const` {#class_guider_1_1_style_1a4a341ee8b884d70adb6813b8ad33d2f8}

#### `public void `[`setAttribute`](#class_guider_1_1_style_1a0dd7e614113239c26cf79e7935b14bce)`(const std::string & name,const std::shared_ptr< `[`Styles::Value`](#class_guider_1_1_styles_1_1_value)` > & value)` {#class_guider_1_1_style_1a0dd7e614113239c26cf79e7935b14bce}

#### `public void `[`setAttribute`](#class_guider_1_1_style_1a014fd0e394c8c7a709a27331c207778b)`(const std::string & name,const std::string & variable)` {#class_guider_1_1_style_1a014fd0e394c8c7a709a27331c207778b}

#### `public void `[`removeAttribute`](#class_guider_1_1_style_1aa7a55961f8a237079809c35894e9d745)`(const std::string & name)` {#class_guider_1_1_style_1aa7a55961f8a237079809c35894e9d745}

# class `Guider::Theme` {#class_guider_1_1_theme}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setVariable`](#class_guider_1_1_theme_1ac03e60af25e89c8695f88404e9b9dce7)`(const std::string & name,const std::shared_ptr< `[`Styles::Variable`](#class_guider_1_1_styles_1_1_variable)` > & value)` | 
`public std::shared_ptr< `[`Styles::Variable`](#class_guider_1_1_styles_1_1_variable)` > `[`getVariable`](#class_guider_1_1_theme_1ad6fb90460153018bbfcabcd2c136f3f2)`(const std::string & name) const` | 
`public std::shared_ptr< `[`Styles::Variable`](#class_guider_1_1_styles_1_1_variable)` > `[`dereferenceVariable`](#class_guider_1_1_theme_1a72db00489c11c24cca737d11c3fd65df)`(const std::string & name) const` | 
`public void `[`inheritVariables`](#class_guider_1_1_theme_1a8bf810d41f970c244082e89564f543b2)`(const `[`Theme`](#class_guider_1_1_theme)` & parentTheme)` | 

## Members

#### `public void `[`setVariable`](#class_guider_1_1_theme_1ac03e60af25e89c8695f88404e9b9dce7)`(const std::string & name,const std::shared_ptr< `[`Styles::Variable`](#class_guider_1_1_styles_1_1_variable)` > & value)` {#class_guider_1_1_theme_1ac03e60af25e89c8695f88404e9b9dce7}

#### `public std::shared_ptr< `[`Styles::Variable`](#class_guider_1_1_styles_1_1_variable)` > `[`getVariable`](#class_guider_1_1_theme_1ad6fb90460153018bbfcabcd2c136f3f2)`(const std::string & name) const` {#class_guider_1_1_theme_1ad6fb90460153018bbfcabcd2c136f3f2}

#### `public std::shared_ptr< `[`Styles::Variable`](#class_guider_1_1_styles_1_1_variable)` > `[`dereferenceVariable`](#class_guider_1_1_theme_1a72db00489c11c24cca737d11c3fd65df)`(const std::string & name) const` {#class_guider_1_1_theme_1a72db00489c11c24cca737d11c3fd65df}

#### `public void `[`inheritVariables`](#class_guider_1_1_theme_1a8bf810d41f970c244082e89564f543b2)`(const `[`Theme`](#class_guider_1_1_theme)` & parentTheme)` {#class_guider_1_1_theme_1a8bf810d41f970c244082e89564f543b2}

# struct `Guider::StylingPack` {#struct_guider_1_1_styling_pack}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Style`](#class_guider_1_1_style)` `[`style`](#struct_guider_1_1_styling_pack_1a422a7075bb9bac48b5662cc7d23687d0) | 
`public `[`Theme`](#class_guider_1_1_theme)` `[`theme`](#struct_guider_1_1_styling_pack_1a10e0be157065f1b27aceffe3b4f5f719) | 

## Members

#### `public `[`Style`](#class_guider_1_1_style)` `[`style`](#struct_guider_1_1_styling_pack_1a422a7075bb9bac48b5662cc7d23687d0) {#struct_guider_1_1_styling_pack_1a422a7075bb9bac48b5662cc7d23687d0}

#### `public `[`Theme`](#class_guider_1_1_theme)` `[`theme`](#struct_guider_1_1_styling_pack_1a10e0be157065f1b27aceffe3b4f5f719) {#struct_guider_1_1_styling_pack_1a10e0be157065f1b27aceffe3b4f5f719}

# namespace `Guider::Resources` {#namespace_guider_1_1_resources}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`Guider::Resources::ImageCanvas`](#class_guider_1_1_resources_1_1_image_canvas) | 
`class `[`Guider::Resources::RectangleShape`](#class_guider_1_1_resources_1_1_rectangle_shape) | 
`class `[`Guider::Resources::FontResource`](#class_guider_1_1_resources_1_1_font_resource) | 
`class `[`Guider::Resources::TextResource`](#class_guider_1_1_resources_1_1_text_resource) | 
`class `[`Guider::Resources::CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable) | 

# class `Guider::Resources::ImageCanvas` {#class_guider_1_1_resources_1_1_image_canvas}

```
class Guider::Resources::ImageCanvas
  : public Guider::Canvas
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`ImageResource`](#class_guider_1_1_resources_1_1_image_resource)` & `[`getImage`](#class_guider_1_1_resources_1_1_image_canvas_1a6817833d3aa68c8354c2b20fa1932df4)`()` | 

## Members

#### `public `[`ImageResource`](#class_guider_1_1_resources_1_1_image_resource)` & `[`getImage`](#class_guider_1_1_resources_1_1_image_canvas_1a6817833d3aa68c8354c2b20fa1932df4)`()` {#class_guider_1_1_resources_1_1_image_canvas_1a6817833d3aa68c8354c2b20fa1932df4}

# class `Guider::Resources::RectangleShape` {#class_guider_1_1_resources_1_1_rectangle_shape}

```
class Guider::Resources::RectangleShape
  : public Guider::Resources::Drawable
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setSize`](#class_guider_1_1_resources_1_1_rectangle_shape_1a4c8c76d7f68b84a636cb1cdc25f03e5c)`(const `[`Vec2`](#class_guider_1_1_vec2)` & size)` | 
`public void `[`setColor`](#class_guider_1_1_resources_1_1_rectangle_shape_1a21f43e61ed1c68c1f0cfbc3934ec46da)`(const `[`Color`](#class_guider_1_1_color)` & color)` | 

## Members

#### `public void `[`setSize`](#class_guider_1_1_resources_1_1_rectangle_shape_1a4c8c76d7f68b84a636cb1cdc25f03e5c)`(const `[`Vec2`](#class_guider_1_1_vec2)` & size)` {#class_guider_1_1_resources_1_1_rectangle_shape_1a4c8c76d7f68b84a636cb1cdc25f03e5c}

#### `public void `[`setColor`](#class_guider_1_1_resources_1_1_rectangle_shape_1a21f43e61ed1c68c1f0cfbc3934ec46da)`(const `[`Color`](#class_guider_1_1_color)` & color)` {#class_guider_1_1_resources_1_1_rectangle_shape_1a21f43e61ed1c68c1f0cfbc3934ec46da}

# class `Guider::Resources::FontResource` {#class_guider_1_1_resources_1_1_font_resource}

```
class Guider::Resources::FontResource
  : public Guider::Resources::Resource
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`getLineHeight`](#class_guider_1_1_resources_1_1_font_resource_1a8fa0a97ce5ae25104e561f9c46e50081)`(float textSize) const` | 
`public float `[`getLineWidth`](#class_guider_1_1_resources_1_1_font_resource_1a8342dce772d1e9f32c8d5e94343c32e1)`(float textSize,const std::string & text) const` | 

## Members

#### `public float `[`getLineHeight`](#class_guider_1_1_resources_1_1_font_resource_1a8fa0a97ce5ae25104e561f9c46e50081)`(float textSize) const` {#class_guider_1_1_resources_1_1_font_resource_1a8fa0a97ce5ae25104e561f9c46e50081}

#### `public float `[`getLineWidth`](#class_guider_1_1_resources_1_1_font_resource_1a8342dce772d1e9f32c8d5e94343c32e1)`(float textSize,const std::string & text) const` {#class_guider_1_1_resources_1_1_font_resource_1a8342dce772d1e9f32c8d5e94343c32e1}

# class `Guider::Resources::TextResource` {#class_guider_1_1_resources_1_1_text_resource}

```
class Guider::Resources::TextResource
  : public Guider::Resources::Drawable
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`verticalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a517c3bfdfddd9d8c4b9e027490673061) | 
`public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`horizontalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a73e9734f13cca2f0308fbc25b2ac13d8) | 
`public void `[`setText`](#class_guider_1_1_resources_1_1_text_resource_1aa0126f923dbc1d127725b7eba196c554)`(const std::string & text)` | 
`public void `[`setTextSize`](#class_guider_1_1_resources_1_1_text_resource_1a9ab1300d09a578f6be0c36fd5e9d10cc)`(float size)` | 
`public void `[`setFont`](#class_guider_1_1_resources_1_1_text_resource_1a8558aa66b553b113a39e2f0901f80814)`(const `[`FontResource`](#class_guider_1_1_resources_1_1_font_resource)` & font)` | 
`public void `[`setColor`](#class_guider_1_1_resources_1_1_text_resource_1a99cda26789a9a24333ac0b0728ca5aff)`(const `[`Color`](#class_guider_1_1_color)` & color)` | 
`public float `[`getLineHeight`](#class_guider_1_1_resources_1_1_text_resource_1a01a24cd5c79251e74751db516671f3fc)`() const` | 
`public float `[`getLineWidth`](#class_guider_1_1_resources_1_1_text_resource_1a680c356a7a16ea58f4b205da65834d59)`() const` | 
`public `[`Rect`](#class_guider_1_1_rect)` `[`getAdjustedRect`](#class_guider_1_1_resources_1_1_text_resource_1a1524f2a592c817f2fdb7ff459664ffd3)`(const `[`Rect`](#class_guider_1_1_rect)` & r)` | 
`public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1a6cf195b541e62ff47b78c8e67388a272)`()` | 
`public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1af3a9f6b174c82e2196219bead4c5d205)`(`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` | 

## Members

#### `public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`verticalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a517c3bfdfddd9d8c4b9e027490673061) {#class_guider_1_1_resources_1_1_text_resource_1a517c3bfdfddd9d8c4b9e027490673061}

#### `public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`horizontalAlignment`](#class_guider_1_1_resources_1_1_text_resource_1a73e9734f13cca2f0308fbc25b2ac13d8) {#class_guider_1_1_resources_1_1_text_resource_1a73e9734f13cca2f0308fbc25b2ac13d8}

#### `public void `[`setText`](#class_guider_1_1_resources_1_1_text_resource_1aa0126f923dbc1d127725b7eba196c554)`(const std::string & text)` {#class_guider_1_1_resources_1_1_text_resource_1aa0126f923dbc1d127725b7eba196c554}

#### `public void `[`setTextSize`](#class_guider_1_1_resources_1_1_text_resource_1a9ab1300d09a578f6be0c36fd5e9d10cc)`(float size)` {#class_guider_1_1_resources_1_1_text_resource_1a9ab1300d09a578f6be0c36fd5e9d10cc}

#### `public void `[`setFont`](#class_guider_1_1_resources_1_1_text_resource_1a8558aa66b553b113a39e2f0901f80814)`(const `[`FontResource`](#class_guider_1_1_resources_1_1_font_resource)` & font)` {#class_guider_1_1_resources_1_1_text_resource_1a8558aa66b553b113a39e2f0901f80814}

#### `public void `[`setColor`](#class_guider_1_1_resources_1_1_text_resource_1a99cda26789a9a24333ac0b0728ca5aff)`(const `[`Color`](#class_guider_1_1_color)` & color)` {#class_guider_1_1_resources_1_1_text_resource_1a99cda26789a9a24333ac0b0728ca5aff}

#### `public float `[`getLineHeight`](#class_guider_1_1_resources_1_1_text_resource_1a01a24cd5c79251e74751db516671f3fc)`() const` {#class_guider_1_1_resources_1_1_text_resource_1a01a24cd5c79251e74751db516671f3fc}

#### `public float `[`getLineWidth`](#class_guider_1_1_resources_1_1_text_resource_1a680c356a7a16ea58f4b205da65834d59)`() const` {#class_guider_1_1_resources_1_1_text_resource_1a680c356a7a16ea58f4b205da65834d59}

#### `public `[`Rect`](#class_guider_1_1_rect)` `[`getAdjustedRect`](#class_guider_1_1_resources_1_1_text_resource_1a1524f2a592c817f2fdb7ff459664ffd3)`(const `[`Rect`](#class_guider_1_1_rect)` & r)` {#class_guider_1_1_resources_1_1_text_resource_1a1524f2a592c817f2fdb7ff459664ffd3}

#### `public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1a6cf195b541e62ff47b78c8e67388a272)`()` {#class_guider_1_1_resources_1_1_text_resource_1a6cf195b541e62ff47b78c8e67388a272}

#### `public inline  `[`TextResource`](#class_guider_1_1_resources_1_1_text_resource_1af3a9f6b174c82e2196219bead4c5d205)`(`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` horizontal,`[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` vertical)` {#class_guider_1_1_resources_1_1_text_resource_1af3a9f6b174c82e2196219bead4c5d205}

# class `Guider::Resources::CompositeDrawable` {#class_guider_1_1_resources_1_1_composite_drawable}

```
class Guider::Resources::CompositeDrawable
  : public Guider::Resources::Drawable
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`draw`](#class_guider_1_1_resources_1_1_composite_drawable_1a79ff05a175816ada0b4303ed7c7cdb77)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas,const `[`Rect`](#class_guider_1_1_rect)` & bounds)` | Draws resource on given canvas with provided size and position.
`public inline  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1a422be19b64205cb6a564ce59313da543)`(uint64_t id,const std::vector< `[`ElementData`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data)` > & drawables)` | 
`public  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1ae2772903576bc3f142f8acb9ee8a6bc2)`(const `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable)` &) = default` | 

## Members

#### `public virtual void `[`draw`](#class_guider_1_1_resources_1_1_composite_drawable_1a79ff05a175816ada0b4303ed7c7cdb77)`(`[`Canvas`](#class_guider_1_1_canvas)` & canvas,const `[`Rect`](#class_guider_1_1_rect)` & bounds)` {#class_guider_1_1_resources_1_1_composite_drawable_1a79ff05a175816ada0b4303ed7c7cdb77}

Draws resource on given canvas with provided size and position.

Drawable may not fill entire rect but it should not draw outside it. 
#### Parameters
* `canvas` Canvas. 

* `bounds` Drawing area for drawable.

#### `public inline  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1a422be19b64205cb6a564ce59313da543)`(uint64_t id,const std::vector< `[`ElementData`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data)` > & drawables)` {#class_guider_1_1_resources_1_1_composite_drawable_1a422be19b64205cb6a564ce59313da543}

#### `public  `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable_1ae2772903576bc3f142f8acb9ee8a6bc2)`(const `[`CompositeDrawable`](#class_guider_1_1_resources_1_1_composite_drawable)` &) = default` {#class_guider_1_1_resources_1_1_composite_drawable_1ae2772903576bc3f142f8acb9ee8a6bc2}

# namespace `Guider::Styles` {#namespace_guider_1_1_styles}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public static bool `[`isDigitInBase`](#namespace_guider_1_1_styles_1a0368979cfa5b7aebd602e87ba9001254)`(char c,unsigned base)`            | 
`public static unsigned `[`digitFromChar`](#namespace_guider_1_1_styles_1a5e8a123d73b4731b4f309f8bb6cdc589)`(char c)`            | 
`public std::string `[`trim`](#namespace_guider_1_1_styles_1a01392ac7e10160585138c8d0c96213a2)`(const std::string & s)`            | 
`public std::vector< std::string > `[`splitString`](#namespace_guider_1_1_styles_1ad16bf7b8d408cc0897ba61365f3ca80f)`(const std::string & str)`            | 
`public uint64_t `[`strToInt`](#namespace_guider_1_1_styles_1a99c8d939ab8e171441c2b408c8e02b28)`(const std::string & str,bool & failed,unsigned base)`            | 
`public inline uint64_t `[`strToInt`](#namespace_guider_1_1_styles_1a82004eefe2e5909cc44cca77e7c9da06)`(const std::string & str,unsigned base)`            | 
`public float `[`strToFloat`](#namespace_guider_1_1_styles_1aedd970e80b7b1e93cfa1bf1374481c26)`(const std::string & str,bool & failed)`            | 
`public inline float `[`strToFloat`](#namespace_guider_1_1_styles_1a65abe8047605255c1a17abd180d6b6d3)`(const std::string & str)`            | 
`public bool `[`strToBool`](#namespace_guider_1_1_styles_1aec139253b583cc4b5ed52e920b11169a)`(const std::string & str,bool & failed)`            | 
`public inline bool `[`strToBool`](#namespace_guider_1_1_styles_1a24e8ab335b6dd266353b0e36baecec15)`(const std::string & str)`            | 
`public `[`Color`](#class_guider_1_1_color)` `[`strToColor`](#namespace_guider_1_1_styles_1af9454d23e02c2312637572bdc91892df)`(const std::string & str,bool & failed)`            | 
`public inline `[`Color`](#class_guider_1_1_color)` `[`strToColor`](#namespace_guider_1_1_styles_1a196afeefaf7074338b4ae425844f9ae0)`(const std::string & str)`            | 
`class `[`Guider::Styles::Value`](#class_guider_1_1_styles_1_1_value) | 
`class `[`Guider::Styles::ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition) | 
`class `[`Guider::Styles::Variable`](#class_guider_1_1_styles_1_1_variable) | 
`class `[`Guider::Styles::VariableReference`](#class_guider_1_1_styles_1_1_variable_reference) | 
`class `[`Guider::Styles::UnresolvedValue`](#class_guider_1_1_styles_1_1_unresolved_value) | 

## Members

#### `public static bool `[`isDigitInBase`](#namespace_guider_1_1_styles_1a0368979cfa5b7aebd602e87ba9001254)`(char c,unsigned base)` {#namespace_guider_1_1_styles_1a0368979cfa5b7aebd602e87ba9001254}

#### `public static unsigned `[`digitFromChar`](#namespace_guider_1_1_styles_1a5e8a123d73b4731b4f309f8bb6cdc589)`(char c)` {#namespace_guider_1_1_styles_1a5e8a123d73b4731b4f309f8bb6cdc589}

#### `public std::string `[`trim`](#namespace_guider_1_1_styles_1a01392ac7e10160585138c8d0c96213a2)`(const std::string & s)` {#namespace_guider_1_1_styles_1a01392ac7e10160585138c8d0c96213a2}

#### `public std::vector< std::string > `[`splitString`](#namespace_guider_1_1_styles_1ad16bf7b8d408cc0897ba61365f3ca80f)`(const std::string & str)` {#namespace_guider_1_1_styles_1ad16bf7b8d408cc0897ba61365f3ca80f}

#### `public uint64_t `[`strToInt`](#namespace_guider_1_1_styles_1a99c8d939ab8e171441c2b408c8e02b28)`(const std::string & str,bool & failed,unsigned base)` {#namespace_guider_1_1_styles_1a99c8d939ab8e171441c2b408c8e02b28}

#### `public inline uint64_t `[`strToInt`](#namespace_guider_1_1_styles_1a82004eefe2e5909cc44cca77e7c9da06)`(const std::string & str,unsigned base)` {#namespace_guider_1_1_styles_1a82004eefe2e5909cc44cca77e7c9da06}

#### `public float `[`strToFloat`](#namespace_guider_1_1_styles_1aedd970e80b7b1e93cfa1bf1374481c26)`(const std::string & str,bool & failed)` {#namespace_guider_1_1_styles_1aedd970e80b7b1e93cfa1bf1374481c26}

#### `public inline float `[`strToFloat`](#namespace_guider_1_1_styles_1a65abe8047605255c1a17abd180d6b6d3)`(const std::string & str)` {#namespace_guider_1_1_styles_1a65abe8047605255c1a17abd180d6b6d3}

#### `public bool `[`strToBool`](#namespace_guider_1_1_styles_1aec139253b583cc4b5ed52e920b11169a)`(const std::string & str,bool & failed)` {#namespace_guider_1_1_styles_1aec139253b583cc4b5ed52e920b11169a}

#### `public inline bool `[`strToBool`](#namespace_guider_1_1_styles_1a24e8ab335b6dd266353b0e36baecec15)`(const std::string & str)` {#namespace_guider_1_1_styles_1a24e8ab335b6dd266353b0e36baecec15}

#### `public `[`Color`](#class_guider_1_1_color)` `[`strToColor`](#namespace_guider_1_1_styles_1af9454d23e02c2312637572bdc91892df)`(const std::string & str,bool & failed)` {#namespace_guider_1_1_styles_1af9454d23e02c2312637572bdc91892df}

#### `public inline `[`Color`](#class_guider_1_1_color)` `[`strToColor`](#namespace_guider_1_1_styles_1a196afeefaf7074338b4ae425844f9ae0)`(const std::string & str)` {#namespace_guider_1_1_styles_1a196afeefaf7074338b4ae425844f9ae0}

# class `Guider::Styles::Value` {#class_guider_1_1_styles_1_1_value}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<>`  <br/>`inline bool `[`checkType`](#class_guider_1_1_styles_1_1_value_1a4dba0852b7464eb5ca98becc5fae2843)`()` | 
`public inline std::type_index `[`getType`](#class_guider_1_1_styles_1_1_value_1ae5f75046f0a14db59126ec23835e224d)`()` | 
`public template<>`  <br/>`inline T & `[`as`](#class_guider_1_1_styles_1_1_value_1aeb65b35b25e974a626bfcfaa6c326797)`()` | 
`public template<>`  <br/>`inline void `[`prepare`](#class_guider_1_1_styles_1_1_value_1a42de6145f31e10e6219ff054ffdeae7e)`(Args &&... args)` | 
`public template<>`  <br/>`inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1a4656613ee3fd2ae9918ca123e7b3f32b)`(tag< T >)` | 
`public inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1ab2ee394f63df5ce37857c6af4cf6a7c0)`(const std::type_index & t,size_t size)` | 
`public inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1a36467d8608494ddf25bb6812bd2528aa)`(const `[`Value`](#class_guider_1_1_styles_1_1_value)` & t)` | 
`public inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1adcb8b2b451461a877ac094939d201fac)`(`[`Value`](#class_guider_1_1_styles_1_1_value)` && t) noexcept` | 
`public inline  `[`~Value`](#class_guider_1_1_styles_1_1_value_1add50bad031c4af1a9699a83db822a9e3)`()` | 

## Members

#### `public template<>`  <br/>`inline bool `[`checkType`](#class_guider_1_1_styles_1_1_value_1a4dba0852b7464eb5ca98becc5fae2843)`()` {#class_guider_1_1_styles_1_1_value_1a4dba0852b7464eb5ca98becc5fae2843}

#### `public inline std::type_index `[`getType`](#class_guider_1_1_styles_1_1_value_1ae5f75046f0a14db59126ec23835e224d)`()` {#class_guider_1_1_styles_1_1_value_1ae5f75046f0a14db59126ec23835e224d}

#### `public template<>`  <br/>`inline T & `[`as`](#class_guider_1_1_styles_1_1_value_1aeb65b35b25e974a626bfcfaa6c326797)`()` {#class_guider_1_1_styles_1_1_value_1aeb65b35b25e974a626bfcfaa6c326797}

#### `public template<>`  <br/>`inline void `[`prepare`](#class_guider_1_1_styles_1_1_value_1a42de6145f31e10e6219ff054ffdeae7e)`(Args &&... args)` {#class_guider_1_1_styles_1_1_value_1a42de6145f31e10e6219ff054ffdeae7e}

#### `public template<>`  <br/>`inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1a4656613ee3fd2ae9918ca123e7b3f32b)`(tag< T >)` {#class_guider_1_1_styles_1_1_value_1a4656613ee3fd2ae9918ca123e7b3f32b}

#### `public inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1ab2ee394f63df5ce37857c6af4cf6a7c0)`(const std::type_index & t,size_t size)` {#class_guider_1_1_styles_1_1_value_1ab2ee394f63df5ce37857c6af4cf6a7c0}

#### `public inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1a36467d8608494ddf25bb6812bd2528aa)`(const `[`Value`](#class_guider_1_1_styles_1_1_value)` & t)` {#class_guider_1_1_styles_1_1_value_1a36467d8608494ddf25bb6812bd2528aa}

#### `public inline  `[`Value`](#class_guider_1_1_styles_1_1_value_1adcb8b2b451461a877ac094939d201fac)`(`[`Value`](#class_guider_1_1_styles_1_1_value)` && t) noexcept` {#class_guider_1_1_styles_1_1_value_1adcb8b2b451461a877ac094939d201fac}

#### `public inline  `[`~Value`](#class_guider_1_1_styles_1_1_value_1add50bad031c4af1a9699a83db822a9e3)`()` {#class_guider_1_1_styles_1_1_value_1add50bad031c4af1a9699a83db822a9e3}

# class `Guider::Styles::ValueDefinition` {#class_guider_1_1_styles_1_1_value_definition}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`Value`](#class_guider_1_1_styles_1_1_value)` `[`value`](#class_guider_1_1_styles_1_1_value_definition_1a3de486b865caa9267397ce455649f371)`(const std::string & str)` | 
`public inline  `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition_1aee5c1e2865b66ac2dbc935ce50125aa5)`(const std::function< `[`Value`](#class_guider_1_1_styles_1_1_value)(const std::string &)`> & f)` | 
`public  `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition_1af68a92450f1fe0d94c329fc209de9fc6)`(const `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition)` &) = default` | 
`public  `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition_1a0d6743a585b02769f3854f3b98e184e5)`(`[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition)` &&) = default` | 

## Members

#### `public inline `[`Value`](#class_guider_1_1_styles_1_1_value)` `[`value`](#class_guider_1_1_styles_1_1_value_definition_1a3de486b865caa9267397ce455649f371)`(const std::string & str)` {#class_guider_1_1_styles_1_1_value_definition_1a3de486b865caa9267397ce455649f371}

#### `public inline  `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition_1aee5c1e2865b66ac2dbc935ce50125aa5)`(const std::function< `[`Value`](#class_guider_1_1_styles_1_1_value)(const std::string &)`> & f)` {#class_guider_1_1_styles_1_1_value_definition_1aee5c1e2865b66ac2dbc935ce50125aa5}

#### `public  `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition_1af68a92450f1fe0d94c329fc209de9fc6)`(const `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition)` &) = default` {#class_guider_1_1_styles_1_1_value_definition_1af68a92450f1fe0d94c329fc209de9fc6}

#### `public  `[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition_1a0d6743a585b02769f3854f3b98e184e5)`(`[`ValueDefinition`](#class_guider_1_1_styles_1_1_value_definition)` &&) = default` {#class_guider_1_1_styles_1_1_value_definition_1a0d6743a585b02769f3854f3b98e184e5}

# class `Guider::Styles::Variable` {#class_guider_1_1_styles_1_1_variable}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`isReference`](#class_guider_1_1_styles_1_1_variable_1a09e592fec4a51d00e07a69aeac371cc5)`() const` | 
`public std::string `[`getValue`](#class_guider_1_1_styles_1_1_variable_1ae0bfee6cf549d80191b3530e7ebef9a1)`() const` | 
`public  `[`Variable`](#class_guider_1_1_styles_1_1_variable_1a9ede8c9d03134cf1ef038de4e3236f66)`(const std::string & value,bool reference)` | 

## Members

#### `public bool `[`isReference`](#class_guider_1_1_styles_1_1_variable_1a09e592fec4a51d00e07a69aeac371cc5)`() const` {#class_guider_1_1_styles_1_1_variable_1a09e592fec4a51d00e07a69aeac371cc5}

#### `public std::string `[`getValue`](#class_guider_1_1_styles_1_1_variable_1ae0bfee6cf549d80191b3530e7ebef9a1)`() const` {#class_guider_1_1_styles_1_1_variable_1ae0bfee6cf549d80191b3530e7ebef9a1}

#### `public  `[`Variable`](#class_guider_1_1_styles_1_1_variable_1a9ede8c9d03134cf1ef038de4e3236f66)`(const std::string & value,bool reference)` {#class_guider_1_1_styles_1_1_variable_1a9ede8c9d03134cf1ef038de4e3236f66}

# class `Guider::Styles::VariableReference` {#class_guider_1_1_styles_1_1_variable_reference}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`detached`](#class_guider_1_1_styles_1_1_variable_reference_1a78965bb9d514fe11c6c3de4a40cf5657)`() const noexcept` | 
`public void `[`attach`](#class_guider_1_1_styles_1_1_variable_reference_1a5a5651c86a6c404d279689be5ebc7044)`(const std::shared_ptr< `[`Value`](#class_guider_1_1_styles_1_1_value)` > & value)` | 
`public std::string `[`getName`](#class_guider_1_1_styles_1_1_variable_reference_1a2c48de255f4ed442c6094dcb19983278)`() const` | 
`public std::shared_ptr< `[`Value`](#class_guider_1_1_styles_1_1_value)` > `[`getValue`](#class_guider_1_1_styles_1_1_variable_reference_1a1c35795d044d08007e6e885c2640c534)`() const` | 
`public inline  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a8eec23322162f05e4322c2cba4286341)`()` | 
`public inline  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a13ccb0fa6fc3eec41fa787aeeb30c1f4)`(const std::string & n)` | 
`public inline  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1ad2489699f9e3c672857b7c30eb6e1dfa)`(const std::string & n,const std::shared_ptr< `[`Value`](#class_guider_1_1_styles_1_1_value)` > & c)` | 
`public  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a4d14be9e0a55194807ce8f30bc2a5277)`(const `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference)` &) = default` | 
`public  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a525afb4bfd2c61fc682c17e45197404c)`(`[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference)` &&) = default` | 

## Members

#### `public bool `[`detached`](#class_guider_1_1_styles_1_1_variable_reference_1a78965bb9d514fe11c6c3de4a40cf5657)`() const noexcept` {#class_guider_1_1_styles_1_1_variable_reference_1a78965bb9d514fe11c6c3de4a40cf5657}

#### `public void `[`attach`](#class_guider_1_1_styles_1_1_variable_reference_1a5a5651c86a6c404d279689be5ebc7044)`(const std::shared_ptr< `[`Value`](#class_guider_1_1_styles_1_1_value)` > & value)` {#class_guider_1_1_styles_1_1_variable_reference_1a5a5651c86a6c404d279689be5ebc7044}

#### `public std::string `[`getName`](#class_guider_1_1_styles_1_1_variable_reference_1a2c48de255f4ed442c6094dcb19983278)`() const` {#class_guider_1_1_styles_1_1_variable_reference_1a2c48de255f4ed442c6094dcb19983278}

#### `public std::shared_ptr< `[`Value`](#class_guider_1_1_styles_1_1_value)` > `[`getValue`](#class_guider_1_1_styles_1_1_variable_reference_1a1c35795d044d08007e6e885c2640c534)`() const` {#class_guider_1_1_styles_1_1_variable_reference_1a1c35795d044d08007e6e885c2640c534}

#### `public inline  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a8eec23322162f05e4322c2cba4286341)`()` {#class_guider_1_1_styles_1_1_variable_reference_1a8eec23322162f05e4322c2cba4286341}

#### `public inline  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a13ccb0fa6fc3eec41fa787aeeb30c1f4)`(const std::string & n)` {#class_guider_1_1_styles_1_1_variable_reference_1a13ccb0fa6fc3eec41fa787aeeb30c1f4}

#### `public inline  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1ad2489699f9e3c672857b7c30eb6e1dfa)`(const std::string & n,const std::shared_ptr< `[`Value`](#class_guider_1_1_styles_1_1_value)` > & c)` {#class_guider_1_1_styles_1_1_variable_reference_1ad2489699f9e3c672857b7c30eb6e1dfa}

#### `public  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a4d14be9e0a55194807ce8f30bc2a5277)`(const `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference)` &) = default` {#class_guider_1_1_styles_1_1_variable_reference_1a4d14be9e0a55194807ce8f30bc2a5277}

#### `public  `[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference_1a525afb4bfd2c61fc682c17e45197404c)`(`[`VariableReference`](#class_guider_1_1_styles_1_1_variable_reference)` &&) = default` {#class_guider_1_1_styles_1_1_variable_reference_1a525afb4bfd2c61fc682c17e45197404c}

# class `Guider::Styles::UnresolvedValue` {#class_guider_1_1_styles_1_1_unresolved_value}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`getValue`](#class_guider_1_1_styles_1_1_unresolved_value_1abe5ec8368bde51725d27f644591bd51c)`()` | 
`public  `[`UnresolvedValue`](#class_guider_1_1_styles_1_1_unresolved_value_1a54e0ca79b47a3d4c05198928be6e5b85)`(const std::string & value)` | 

## Members

#### `public std::string `[`getValue`](#class_guider_1_1_styles_1_1_unresolved_value_1abe5ec8368bde51725d27f644591bd51c)`()` {#class_guider_1_1_styles_1_1_unresolved_value_1abe5ec8368bde51725d27f644591bd51c}

#### `public  `[`UnresolvedValue`](#class_guider_1_1_styles_1_1_unresolved_value_1a54e0ca79b47a3d4c05198928be6e5b85)`(const std::string & value)` {#class_guider_1_1_styles_1_1_unresolved_value_1a54e0ca79b47a3d4c05198928be6e5b85}

# class `Guider::ConstraintsContainer::ChainConstraintBuilder` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`attachStartTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a037ca82f72281a44500eaa37547bd65b)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` | 
`public inline void `[`attachLeftTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a39a01bf13b11ccb40d16606f8921e77d)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` | 
`public inline void `[`attachTopTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a9f305af4f73bc07f5ef7c4e037d2f548)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` | 
`public void `[`attachEndTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1adf4829ac24b2bf1213af46e7c0063736)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` | 
`public inline void `[`attachRightTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a7e9376d22300cccf64e6d4f8a4e721c3)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` | 
`public inline void `[`attachBottomTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1abbf604284db82f45c2b878bc608fc726)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` | 
`public inline void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1aaca15068f5af9d02c343c5ac5f476905)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,float startOffset,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float endOffset)` | 
`public inline void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a02694acfc84d83b7398e4641ec7754d4)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float offset)` | 
`public inline  `[`ChainConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a27942effca5a28810e07d200f28b42c2)`(`[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` & c,std::list< `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` >::iterator cc)` | 

## Members

#### `public void `[`attachStartTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a037ca82f72281a44500eaa37547bd65b)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a037ca82f72281a44500eaa37547bd65b}

#### `public inline void `[`attachLeftTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a39a01bf13b11ccb40d16606f8921e77d)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a39a01bf13b11ccb40d16606f8921e77d}

#### `public inline void `[`attachTopTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a9f305af4f73bc07f5ef7c4e037d2f548)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a9f305af4f73bc07f5ef7c4e037d2f548}

#### `public void `[`attachEndTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1adf4829ac24b2bf1213af46e7c0063736)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1adf4829ac24b2bf1213af46e7c0063736}

#### `public inline void `[`attachRightTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a7e9376d22300cccf64e6d4f8a4e721c3)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a7e9376d22300cccf64e6d4f8a4e721c3}

#### `public inline void `[`attachBottomTo`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1abbf604284db82f45c2b878bc608fc726)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1abbf604284db82f45c2b878bc608fc726}

#### `public inline void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1aaca15068f5af9d02c343c5ac5f476905)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,float startOffset,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float endOffset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1aaca15068f5af9d02c343c5ac5f476905}

#### `public inline void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a02694acfc84d83b7398e4641ec7754d4)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float offset)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a02694acfc84d83b7398e4641ec7754d4}

#### `public inline  `[`ChainConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a27942effca5a28810e07d200f28b42c2)`(`[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` & c,std::list< `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` >::iterator cc)` {#class_guider_1_1_constraints_container_1_1_chain_constraint_builder_1a27942effca5a28810e07d200f28b42c2}

# class `Guider::ConstraintsContainer::ChainConstraintData` {#class_guider_1_1_constraints_container_1_1_chain_constraint_data}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Component`](#class_guider_1_1_component)` * `[`left`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a10ecc725a31978008697eecd78902eab) | 
`public `[`Component`](#class_guider_1_1_component)` * `[`right`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1aae886085c4d85cf3f1ceee065e1c8116) | 
`public float `[`leftOffset`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1ac69407b0af22d64965615ca8188b2f1e) | 
`public float `[`rightOffset`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1ab88220926616e0e808a448a895ebef86) | 
`public std::vector< std::pair< `[`Component`](#class_guider_1_1_component)` *, float > > `[`targets`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a583f4804c00f6fd259f7e0ad29c321ae) | 
`public float `[`spacing`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a242691885ae1374cb06e72d8c6dad68b) | 
`public inline  `[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a627558f1d2fc6b317f72643f67eec6c6)`()` | 
`public inline  `[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a67428d4d9eabdc2b0f4f448bd845ac22)`(`[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data)` && t) noexcept` | 

## Members

#### `public `[`Component`](#class_guider_1_1_component)` * `[`left`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a10ecc725a31978008697eecd78902eab) {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a10ecc725a31978008697eecd78902eab}

#### `public `[`Component`](#class_guider_1_1_component)` * `[`right`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1aae886085c4d85cf3f1ceee065e1c8116) {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1aae886085c4d85cf3f1ceee065e1c8116}

#### `public float `[`leftOffset`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1ac69407b0af22d64965615ca8188b2f1e) {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1ac69407b0af22d64965615ca8188b2f1e}

#### `public float `[`rightOffset`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1ab88220926616e0e808a448a895ebef86) {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1ab88220926616e0e808a448a895ebef86}

#### `public std::vector< std::pair< `[`Component`](#class_guider_1_1_component)` *, float > > `[`targets`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a583f4804c00f6fd259f7e0ad29c321ae) {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a583f4804c00f6fd259f7e0ad29c321ae}

#### `public float `[`spacing`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a242691885ae1374cb06e72d8c6dad68b) {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a242691885ae1374cb06e72d8c6dad68b}

#### `public inline  `[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a627558f1d2fc6b317f72643f67eec6c6)`()` {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a627558f1d2fc6b317f72643f67eec6c6}

#### `public inline  `[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a67428d4d9eabdc2b0f4f448bd845ac22)`(`[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data)` && t) noexcept` {#class_guider_1_1_constraints_container_1_1_chain_constraint_data_1a67428d4d9eabdc2b0f4f448bd845ac22}

# class `Guider::ConstraintsContainer::Cluster` {#class_guider_1_1_constraints_container_1_1_cluster}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::unordered_set< `[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` * > `[`constraints`](#class_guider_1_1_constraints_container_1_1_cluster_1ac367ee0ed4dc2b1cae2fae7e62efcb91) | 
`public std::unordered_set< `[`Component`](#class_guider_1_1_component)` * > `[`components`](#class_guider_1_1_constraints_container_1_1_cluster_1a893183564cbe40434380df737c310cb4) | 
`public std::unordered_map< `[`Component`](#class_guider_1_1_component)` *, size_t > `[`dependencies`](#class_guider_1_1_constraints_container_1_1_cluster_1ab28b390b620d33d497188689f7b63826) | 
`public  `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster_1a3ac26289d329c1ab3fe73c8b957c61d0)`() = default` | 
`public inline  `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster_1abc6af798ab4ecb6bb7991b480b884d45)`(`[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` && t) noexcept` | 

## Members

#### `public std::unordered_set< `[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` * > `[`constraints`](#class_guider_1_1_constraints_container_1_1_cluster_1ac367ee0ed4dc2b1cae2fae7e62efcb91) {#class_guider_1_1_constraints_container_1_1_cluster_1ac367ee0ed4dc2b1cae2fae7e62efcb91}

#### `public std::unordered_set< `[`Component`](#class_guider_1_1_component)` * > `[`components`](#class_guider_1_1_constraints_container_1_1_cluster_1a893183564cbe40434380df737c310cb4) {#class_guider_1_1_constraints_container_1_1_cluster_1a893183564cbe40434380df737c310cb4}

#### `public std::unordered_map< `[`Component`](#class_guider_1_1_component)` *, size_t > `[`dependencies`](#class_guider_1_1_constraints_container_1_1_cluster_1ab28b390b620d33d497188689f7b63826) {#class_guider_1_1_constraints_container_1_1_cluster_1ab28b390b620d33d497188689f7b63826}

#### `public  `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster_1a3ac26289d329c1ab3fe73c8b957c61d0)`() = default` {#class_guider_1_1_constraints_container_1_1_cluster_1a3ac26289d329c1ab3fe73c8b957c61d0}

#### `public inline  `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster_1abc6af798ab4ecb6bb7991b480b884d45)`(`[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` && t) noexcept` {#class_guider_1_1_constraints_container_1_1_cluster_1abc6af798ab4ecb6bb7991b480b884d45}

# class `Guider::ConstraintsContainer::ClusterHash` {#class_guider_1_1_constraints_container_1_1_cluster_hash}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline std::size_t `[`operator()`](#class_guider_1_1_constraints_container_1_1_cluster_hash_1a328452490984cd98a769b6b11a8a5b7e)`(const std::list< `[`Guider::ConstraintsContainer::Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` >::iterator & it) const` | 

## Members

#### `public inline std::size_t `[`operator()`](#class_guider_1_1_constraints_container_1_1_cluster_hash_1a328452490984cd98a769b6b11a8a5b7e)`(const std::list< `[`Guider::ConstraintsContainer::Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` >::iterator & it) const` {#class_guider_1_1_constraints_container_1_1_cluster_hash_1a328452490984cd98a769b6b11a8a5b7e}

# class `Guider::Container::CommonIteratorTemplate` {#class_guider_1_1_container_1_1_common_iterator_template}

```
class Guider::Container::CommonIteratorTemplate
  : public Guider::Container::IteratorBase
```  

Wrapper for basic iterators.

#### Parameters
* `IteratorT` Standard iterator.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual bool `[`end`](#class_guider_1_1_container_1_1_common_iterator_template_1a2ad8510c0b53139d542172cad80e35fc)`() const` | Checks if reached end.
`public inline virtual void `[`loadNext`](#class_guider_1_1_container_1_1_common_iterator_template_1a2d5b57677f3cf4f4a8a51f5d7a76d175)`()` | Loads next element.
`public inline virtual `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_container_1_1_common_iterator_template_1a3933425f4796967ca45af72a9c837e87)`()` | Returns currently loaded element.
`public inline virtual std::unique_ptr< `[`IteratorBase`](#class_guider_1_1_container_1_1_iterator_base)` > `[`clone`](#class_guider_1_1_container_1_1_common_iterator_template_1a5c62cf485e08cf99a9490c55af0efe4b)`() const` | Clones iterator.
`public inline  `[`CommonIteratorTemplate`](#class_guider_1_1_container_1_1_common_iterator_template_1a2f58577e372759be0f2a29b2f8bd88b6)`(const IteratorT & begin,const IteratorT & end)` | 

## Members

#### `public inline virtual bool `[`end`](#class_guider_1_1_container_1_1_common_iterator_template_1a2ad8510c0b53139d542172cad80e35fc)`() const` {#class_guider_1_1_container_1_1_common_iterator_template_1a2ad8510c0b53139d542172cad80e35fc}

Checks if reached end.

#### Returns
True if there are no more elements to load, false otherwise.

#### `public inline virtual void `[`loadNext`](#class_guider_1_1_container_1_1_common_iterator_template_1a2d5b57677f3cf4f4a8a51f5d7a76d175)`()` {#class_guider_1_1_container_1_1_common_iterator_template_1a2d5b57677f3cf4f4a8a51f5d7a76d175}

Loads next element.

#### `public inline virtual `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_container_1_1_common_iterator_template_1a3933425f4796967ca45af72a9c837e87)`()` {#class_guider_1_1_container_1_1_common_iterator_template_1a3933425f4796967ca45af72a9c837e87}

Returns currently loaded element.

Valid after creation, before reaching end. Throws exception is no valid element is selected.

#### `public inline virtual std::unique_ptr< `[`IteratorBase`](#class_guider_1_1_container_1_1_iterator_base)` > `[`clone`](#class_guider_1_1_container_1_1_common_iterator_template_1a5c62cf485e08cf99a9490c55af0efe4b)`() const` {#class_guider_1_1_container_1_1_common_iterator_template_1a5c62cf485e08cf99a9490c55af0efe4b}

Clones iterator.

#### `public inline  `[`CommonIteratorTemplate`](#class_guider_1_1_container_1_1_common_iterator_template_1a2f58577e372759be0f2a29b2f8bd88b6)`(const IteratorT & begin,const IteratorT & end)` {#class_guider_1_1_container_1_1_common_iterator_template_1a2f58577e372759be0f2a29b2f8bd88b6}

# class `Guider::ConstraintsContainer::Constraint` {#class_guider_1_1_constraints_container_1_1_constraint}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data)` `[`regular`](#class_guider_1_1_constraints_container_1_1_constraint_1a54b6016bf02255de5e614773f521d5ec) | 
`public `[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data)` `[`chain`](#class_guider_1_1_constraints_container_1_1_constraint_1a0d6ba1e3255a4a05a525215ef5981419) | 
`public union Guider::ConstraintsContainer::Constraint::@6 `[`@7`](#class_guider_1_1_constraints_container_1_1_constraint_1a7a2f78b2fcc2357f711d3d081d5c5870) | 
`public bool `[`constOffset`](#class_guider_1_1_constraints_container_1_1_constraint_1a974ec8ab700a1343e99ab57b5aa07b1c) | 
`public `[`Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` `[`getOrientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a02f0217751b81de85c5d97f383ebcfd4)`() const noexcept` | 
`public `[`Type`](#class_guider_1_1_constraints_container_1_1_constraint_1a5b66ea4e8fbb99eefc638b669c62525b)` `[`getType`](#class_guider_1_1_constraints_container_1_1_constraint_1a22da06ef72f8deb9fd7cdef7809b5428)`() const noexcept` | 
`public bool `[`isOffsetContant`](#class_guider_1_1_constraints_container_1_1_constraint_1a14b0735e34b0253bb1d4fad6570df44e)`() const noexcept` | 
`public `[`Edge`](#class_guider_1_1_constraints_container_1_1_constraint_1acdfe60cf4e14dff89f8d2225289ac0b9)` `[`getFirstEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1a94778fc42b14ea56b0860fa28c8f14ab)`() const noexcept` | 
`public `[`Edge`](#class_guider_1_1_constraints_container_1_1_constraint_1acdfe60cf4e14dff89f8d2225289ac0b9)` `[`getSecondEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1aaf5593adb06ca6fafcf21b7187873322)`() const noexcept` | 
`public void `[`setFirstEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1ae80a5a952fd682f905aca0f86d1a839c)`(bool start)` | 
`public void `[`setSecondEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1a1d9765660f98118ac4e0e67cfcbdd779)`(bool start)` | 
`public std::vector< `[`Component`](#class_guider_1_1_component)` * > `[`getDeps`](#class_guider_1_1_constraints_container_1_1_constraint_1a7fa7416be79defed17ea0edd0e7854d4)`() const` | 
`public bool `[`isFor`](#class_guider_1_1_constraints_container_1_1_constraint_1a93d088d10dc4850f89546b3c201ef3fc)`(const `[`Component`](#class_guider_1_1_component)` & c) const` | 
`public  `[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint_1a2dcff1e10ccc05c08e389f9821f31626)`(`[`Type`](#class_guider_1_1_constraints_container_1_1_constraint_1a5b66ea4e8fbb99eefc638b669c62525b)` type,`[`Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` o)` | 
`public  `[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint_1a6d38515faa41dc4448bdad0ff8c404ff)`(`[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` &&) noexcept` | 
`public  `[`~Constraint`](#class_guider_1_1_constraints_container_1_1_constraint_1aa93af4094129e566d833de3ddccb6aaf)`()` | 
`enum `[`Edge`](#class_guider_1_1_constraints_container_1_1_constraint_1acdfe60cf4e14dff89f8d2225289ac0b9) | 
`enum `[`PassType`](#class_guider_1_1_constraints_container_1_1_constraint_1a902ea0cc76a4eabd1498a202a5e75729) | 
`enum `[`Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c) | 
`enum `[`Type`](#class_guider_1_1_constraints_container_1_1_constraint_1a5b66ea4e8fbb99eefc638b669c62525b) | 

## Members

#### `public `[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data)` `[`regular`](#class_guider_1_1_constraints_container_1_1_constraint_1a54b6016bf02255de5e614773f521d5ec) {#class_guider_1_1_constraints_container_1_1_constraint_1a54b6016bf02255de5e614773f521d5ec}

#### `public `[`ChainConstraintData`](#class_guider_1_1_constraints_container_1_1_chain_constraint_data)` `[`chain`](#class_guider_1_1_constraints_container_1_1_constraint_1a0d6ba1e3255a4a05a525215ef5981419) {#class_guider_1_1_constraints_container_1_1_constraint_1a0d6ba1e3255a4a05a525215ef5981419}

#### `public union Guider::ConstraintsContainer::Constraint::@6 `[`@7`](#class_guider_1_1_constraints_container_1_1_constraint_1a7a2f78b2fcc2357f711d3d081d5c5870) {#class_guider_1_1_constraints_container_1_1_constraint_1a7a2f78b2fcc2357f711d3d081d5c5870}

#### `public bool `[`constOffset`](#class_guider_1_1_constraints_container_1_1_constraint_1a974ec8ab700a1343e99ab57b5aa07b1c) {#class_guider_1_1_constraints_container_1_1_constraint_1a974ec8ab700a1343e99ab57b5aa07b1c}

#### `public `[`Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` `[`getOrientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a02f0217751b81de85c5d97f383ebcfd4)`() const noexcept` {#class_guider_1_1_constraints_container_1_1_constraint_1a02f0217751b81de85c5d97f383ebcfd4}

#### `public `[`Type`](#class_guider_1_1_constraints_container_1_1_constraint_1a5b66ea4e8fbb99eefc638b669c62525b)` `[`getType`](#class_guider_1_1_constraints_container_1_1_constraint_1a22da06ef72f8deb9fd7cdef7809b5428)`() const noexcept` {#class_guider_1_1_constraints_container_1_1_constraint_1a22da06ef72f8deb9fd7cdef7809b5428}

#### `public bool `[`isOffsetContant`](#class_guider_1_1_constraints_container_1_1_constraint_1a14b0735e34b0253bb1d4fad6570df44e)`() const noexcept` {#class_guider_1_1_constraints_container_1_1_constraint_1a14b0735e34b0253bb1d4fad6570df44e}

#### `public `[`Edge`](#class_guider_1_1_constraints_container_1_1_constraint_1acdfe60cf4e14dff89f8d2225289ac0b9)` `[`getFirstEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1a94778fc42b14ea56b0860fa28c8f14ab)`() const noexcept` {#class_guider_1_1_constraints_container_1_1_constraint_1a94778fc42b14ea56b0860fa28c8f14ab}

#### `public `[`Edge`](#class_guider_1_1_constraints_container_1_1_constraint_1acdfe60cf4e14dff89f8d2225289ac0b9)` `[`getSecondEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1aaf5593adb06ca6fafcf21b7187873322)`() const noexcept` {#class_guider_1_1_constraints_container_1_1_constraint_1aaf5593adb06ca6fafcf21b7187873322}

#### `public void `[`setFirstEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1ae80a5a952fd682f905aca0f86d1a839c)`(bool start)` {#class_guider_1_1_constraints_container_1_1_constraint_1ae80a5a952fd682f905aca0f86d1a839c}

#### `public void `[`setSecondEdge`](#class_guider_1_1_constraints_container_1_1_constraint_1a1d9765660f98118ac4e0e67cfcbdd779)`(bool start)` {#class_guider_1_1_constraints_container_1_1_constraint_1a1d9765660f98118ac4e0e67cfcbdd779}

#### `public std::vector< `[`Component`](#class_guider_1_1_component)` * > `[`getDeps`](#class_guider_1_1_constraints_container_1_1_constraint_1a7fa7416be79defed17ea0edd0e7854d4)`() const` {#class_guider_1_1_constraints_container_1_1_constraint_1a7fa7416be79defed17ea0edd0e7854d4}

#### `public bool `[`isFor`](#class_guider_1_1_constraints_container_1_1_constraint_1a93d088d10dc4850f89546b3c201ef3fc)`(const `[`Component`](#class_guider_1_1_component)` & c) const` {#class_guider_1_1_constraints_container_1_1_constraint_1a93d088d10dc4850f89546b3c201ef3fc}

#### `public  `[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint_1a2dcff1e10ccc05c08e389f9821f31626)`(`[`Type`](#class_guider_1_1_constraints_container_1_1_constraint_1a5b66ea4e8fbb99eefc638b669c62525b)` type,`[`Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c)` o)` {#class_guider_1_1_constraints_container_1_1_constraint_1a2dcff1e10ccc05c08e389f9821f31626}

#### `public  `[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint_1a6d38515faa41dc4448bdad0ff8c404ff)`(`[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` &&) noexcept` {#class_guider_1_1_constraints_container_1_1_constraint_1a6d38515faa41dc4448bdad0ff8c404ff}

#### `public  `[`~Constraint`](#class_guider_1_1_constraints_container_1_1_constraint_1aa93af4094129e566d833de3ddccb6aaf)`()` {#class_guider_1_1_constraints_container_1_1_constraint_1aa93af4094129e566d833de3ddccb6aaf}

#### `enum `[`Edge`](#class_guider_1_1_constraints_container_1_1_constraint_1acdfe60cf4e14dff89f8d2225289ac0b9) {#class_guider_1_1_constraints_container_1_1_constraint_1acdfe60cf4e14dff89f8d2225289ac0b9}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Left            | 
Right            | 
Top            | 
Bottom            | 

#### `enum `[`PassType`](#class_guider_1_1_constraints_container_1_1_constraint_1a902ea0cc76a4eabd1498a202a5e75729) {#class_guider_1_1_constraints_container_1_1_constraint_1a902ea0cc76a4eabd1498a202a5e75729}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
First            | 
Final            | 

#### `enum `[`Orientation`](#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c) {#class_guider_1_1_constraints_container_1_1_constraint_1a75b3b48569632d9f024848d014a1e80c}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Horizontal            | 
Vertical            | 

#### `enum `[`Type`](#class_guider_1_1_constraints_container_1_1_constraint_1a5b66ea4e8fbb99eefc638b669c62525b) {#class_guider_1_1_constraints_container_1_1_constraint_1a5b66ea4e8fbb99eefc638b669c62525b}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
None            | 
Regular            | 
Chain            | 

# class `Guider::Component::DimensionDesc` {#class_guider_1_1_component_1_1_dimension_desc}

Used as hint in calculating size.

Carries data for sizing used in container <-> element communication.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`value`](#class_guider_1_1_component_1_1_dimension_desc_1af02cca32ed17210953e5ff4ac858ec71) | Size.
`public `[`Mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac16e62c9413687e5c45743a68ca1f523)` `[`mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac65b9a3dda21f10d064c7402277d1d88) | Mode.
`public  `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc_1a12532275ba2a8fe0af7479aec2c3732a)`(float value,`[`Mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac16e62c9413687e5c45743a68ca1f523)` mode)` | 
`public  `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc_1a3d0ef2d7f82c0fb9c798dc8a22cfa97a)`(const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` &) = default` | 
`enum `[`Mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac16e62c9413687e5c45743a68ca1f523) | 

## Members

#### `public float `[`value`](#class_guider_1_1_component_1_1_dimension_desc_1af02cca32ed17210953e5ff4ac858ec71) {#class_guider_1_1_component_1_1_dimension_desc_1af02cca32ed17210953e5ff4ac858ec71}

Size.

#### `public `[`Mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac16e62c9413687e5c45743a68ca1f523)` `[`mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac65b9a3dda21f10d064c7402277d1d88) {#class_guider_1_1_component_1_1_dimension_desc_1ac65b9a3dda21f10d064c7402277d1d88}

Mode.

#### `public  `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc_1a12532275ba2a8fe0af7479aec2c3732a)`(float value,`[`Mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac16e62c9413687e5c45743a68ca1f523)` mode)` {#class_guider_1_1_component_1_1_dimension_desc_1a12532275ba2a8fe0af7479aec2c3732a}

#### `public  `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc_1a3d0ef2d7f82c0fb9c798dc8a22cfa97a)`(const `[`DimensionDesc`](#class_guider_1_1_component_1_1_dimension_desc)` &) = default` {#class_guider_1_1_component_1_1_dimension_desc_1a3d0ef2d7f82c0fb9c798dc8a22cfa97a}

#### `enum `[`Mode`](#class_guider_1_1_component_1_1_dimension_desc_1ac16e62c9413687e5c45743a68ca1f523) {#class_guider_1_1_component_1_1_dimension_desc_1ac16e62c9413687e5c45743a68ca1f523}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Exact            | 
Max            | 
Min            | 

# class `Guider::ListContainer::Element` {#class_guider_1_1_list_container_1_1_element}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::shared_ptr< `[`Component`](#class_guider_1_1_component)` > `[`component`](#class_guider_1_1_list_container_1_1_element_1a7ba28d59e13a030bec0cfe7e45e42b3d) | 
`public float `[`size`](#class_guider_1_1_list_container_1_1_element_1ad5be85d03683a915600561839edc0425) | 
`public float `[`offset`](#class_guider_1_1_list_container_1_1_element_1af9b2d57a822ebcc84d3a40277d28dd58) | 
`public inline  `[`Element`](#class_guider_1_1_list_container_1_1_element_1a8c039459e61a506a744c9758f5e61367)`(const std::shared_ptr< `[`Component`](#class_guider_1_1_component)` > & c,float s,float o)` | 
`public  `[`Element`](#class_guider_1_1_list_container_1_1_element_1a7d497223e5b37f8fd3b673c34a77d909)`(Element &&) = default` | 

## Members

#### `public std::shared_ptr< `[`Component`](#class_guider_1_1_component)` > `[`component`](#class_guider_1_1_list_container_1_1_element_1a7ba28d59e13a030bec0cfe7e45e42b3d) {#class_guider_1_1_list_container_1_1_element_1a7ba28d59e13a030bec0cfe7e45e42b3d}

#### `public float `[`size`](#class_guider_1_1_list_container_1_1_element_1ad5be85d03683a915600561839edc0425) {#class_guider_1_1_list_container_1_1_element_1ad5be85d03683a915600561839edc0425}

#### `public float `[`offset`](#class_guider_1_1_list_container_1_1_element_1af9b2d57a822ebcc84d3a40277d28dd58) {#class_guider_1_1_list_container_1_1_element_1af9b2d57a822ebcc84d3a40277d28dd58}

#### `public inline  `[`Element`](#class_guider_1_1_list_container_1_1_element_1a8c039459e61a506a744c9758f5e61367)`(const std::shared_ptr< `[`Component`](#class_guider_1_1_component)` > & c,float s,float o)` {#class_guider_1_1_list_container_1_1_element_1a8c039459e61a506a744c9758f5e61367}

#### `public  `[`Element`](#class_guider_1_1_list_container_1_1_element_1a7d497223e5b37f8fd3b673c34a77d909)`(Element &&) = default` {#class_guider_1_1_list_container_1_1_element_1a7d497223e5b37f8fd3b673c34a77d909}

# class `Guider::Resources::CompositeDrawable::ElementData` {#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Padding`](#class_guider_1_1_padding)` `[`padding`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1a83c28d7ddc211333eec00f20ecc960d7) | 
`public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`horizontalGravity`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1a191864d1e07fffe4db2214ee9ba810cc) | 
`public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`verticalGravity`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1aa8c58d97f337358748ebe15924779cb7) | 
`public std::shared_ptr< `[`Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`drawable`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1ad63da3c56fe24d8a7fd7c7ef73322add) | 

## Members

#### `public `[`Padding`](#class_guider_1_1_padding)` `[`padding`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1a83c28d7ddc211333eec00f20ecc960d7) {#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1a83c28d7ddc211333eec00f20ecc960d7}

#### `public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`horizontalGravity`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1a191864d1e07fffe4db2214ee9ba810cc) {#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1a191864d1e07fffe4db2214ee9ba810cc}

#### `public `[`Gravity`](#namespace_guider_1aafcbc80127e763c19467e2678b40f134)` `[`verticalGravity`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1aa8c58d97f337358748ebe15924779cb7) {#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1aa8c58d97f337358748ebe15924779cb7}

#### `public std::shared_ptr< `[`Drawable`](#class_guider_1_1_resources_1_1_drawable)` > `[`drawable`](#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1ad63da3c56fe24d8a7fd7c7ef73322add) {#class_guider_1_1_resources_1_1_composite_drawable_1_1_element_data_1ad63da3c56fe24d8a7fd7c7ef73322add}

# class `Guider::Container::Iterator` {#class_guider_1_1_container_1_1_iterator}

Iterator access class.

Encapsulates iterator implementations and provides decent interface.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline bool `[`end`](#class_guider_1_1_container_1_1_iterator_1a38a68768cd48654cbe50313d82f20904)`()` | 
`public inline void `[`loadNext`](#class_guider_1_1_container_1_1_iterator_1af9029e53cce204f30cae1c285b90d318)`()` | 
`public inline `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_container_1_1_iterator_1ac1fdb35f210865d15d78accad7e076ee)`()` | 
`public inline `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` & `[`operator++`](#class_guider_1_1_container_1_1_iterator_1ab7f9451269fd52031e8a27c6aba24c7c)`(int)` | 
`public inline  `[`Iterator`](#class_guider_1_1_container_1_1_iterator_1a5be9f965ce7d4ba443e77052c4d6b746)`(`[`IteratorBase`](#class_guider_1_1_container_1_1_iterator_base)` * p)` | 
`public inline  `[`Iterator`](#class_guider_1_1_container_1_1_iterator_1a47bc5b7c61286b43ce2c371880036c7d)`(const `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` & t)` | 
`public  `[`Iterator`](#class_guider_1_1_container_1_1_iterator_1a846568422f2329b3247f6dbf83820859)`(`[`Iterator`](#class_guider_1_1_container_1_1_iterator)` &&) = default` | 

## Members

#### `public inline bool `[`end`](#class_guider_1_1_container_1_1_iterator_1a38a68768cd48654cbe50313d82f20904)`()` {#class_guider_1_1_container_1_1_iterator_1a38a68768cd48654cbe50313d82f20904}

#### `public inline void `[`loadNext`](#class_guider_1_1_container_1_1_iterator_1af9029e53cce204f30cae1c285b90d318)`()` {#class_guider_1_1_container_1_1_iterator_1af9029e53cce204f30cae1c285b90d318}

#### `public inline `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_container_1_1_iterator_1ac1fdb35f210865d15d78accad7e076ee)`()` {#class_guider_1_1_container_1_1_iterator_1ac1fdb35f210865d15d78accad7e076ee}

#### `public inline `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` & `[`operator++`](#class_guider_1_1_container_1_1_iterator_1ab7f9451269fd52031e8a27c6aba24c7c)`(int)` {#class_guider_1_1_container_1_1_iterator_1ab7f9451269fd52031e8a27c6aba24c7c}

#### `public inline  `[`Iterator`](#class_guider_1_1_container_1_1_iterator_1a5be9f965ce7d4ba443e77052c4d6b746)`(`[`IteratorBase`](#class_guider_1_1_container_1_1_iterator_base)` * p)` {#class_guider_1_1_container_1_1_iterator_1a5be9f965ce7d4ba443e77052c4d6b746}

#### `public inline  `[`Iterator`](#class_guider_1_1_container_1_1_iterator_1a47bc5b7c61286b43ce2c371880036c7d)`(const `[`Iterator`](#class_guider_1_1_container_1_1_iterator)` & t)` {#class_guider_1_1_container_1_1_iterator_1a47bc5b7c61286b43ce2c371880036c7d}

#### `public  `[`Iterator`](#class_guider_1_1_container_1_1_iterator_1a846568422f2329b3247f6dbf83820859)`(`[`Iterator`](#class_guider_1_1_container_1_1_iterator)` &&) = default` {#class_guider_1_1_container_1_1_iterator_1a846568422f2329b3247f6dbf83820859}

# class `Guider::Container::IteratorTemplate` {#class_guider_1_1_container_1_1_iterator_template}

```
class Guider::Container::IteratorTemplate
  : public Guider::Container::IteratorBase
```  

Helper base for iterators.

#### Parameters
* `T` Derived type.

Used for easy clone implementation.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual std::unique_ptr< `[`IteratorBase`](#class_guider_1_1_container_1_1_iterator_base)` > `[`clone`](#class_guider_1_1_container_1_1_iterator_template_1a999b209542f055acea315c5fb0e1adf1)`() const` | Clones iterator.

## Members

#### `public inline virtual std::unique_ptr< `[`IteratorBase`](#class_guider_1_1_container_1_1_iterator_base)` > `[`clone`](#class_guider_1_1_container_1_1_iterator_template_1a999b209542f055acea315c5fb0e1adf1)`() const` {#class_guider_1_1_container_1_1_iterator_template_1a999b209542f055acea315c5fb0e1adf1}

Clones iterator.

# class `Guider::AbsoluteContainer::IteratorType` {#class_guider_1_1_absolute_container_1_1_iterator_type}

```
class Guider::AbsoluteContainer::IteratorType
  : public Guider::Container::IteratorTemplate< IteratorType >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual bool `[`end`](#class_guider_1_1_absolute_container_1_1_iterator_type_1ac5f067d8d00960b76e7de4949c73601c)`() const` | 
`public inline virtual void `[`loadNext`](#class_guider_1_1_absolute_container_1_1_iterator_type_1a0e758d35c45668cb41bb9c01d553d212)`()` | 
`public inline virtual `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_absolute_container_1_1_iterator_type_1a4b3ca4a6182d1bcb5b688ae7ad2dfd1b)`()` | 
`public inline  `[`IteratorType`](#class_guider_1_1_absolute_container_1_1_iterator_type_1aa9ad68d5bc7e309ad6c124dbf7382d04)`(const iterator & begin,const iterator & end)` | 
`public  `[`IteratorType`](#class_guider_1_1_absolute_container_1_1_iterator_type_1a814e460740702f2bdfc2e9a998eab63b)`(const IteratorType &) = default` | 

## Members

#### `public inline virtual bool `[`end`](#class_guider_1_1_absolute_container_1_1_iterator_type_1ac5f067d8d00960b76e7de4949c73601c)`() const` {#class_guider_1_1_absolute_container_1_1_iterator_type_1ac5f067d8d00960b76e7de4949c73601c}

#### `public inline virtual void `[`loadNext`](#class_guider_1_1_absolute_container_1_1_iterator_type_1a0e758d35c45668cb41bb9c01d553d212)`()` {#class_guider_1_1_absolute_container_1_1_iterator_type_1a0e758d35c45668cb41bb9c01d553d212}

#### `public inline virtual `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_absolute_container_1_1_iterator_type_1a4b3ca4a6182d1bcb5b688ae7ad2dfd1b)`()` {#class_guider_1_1_absolute_container_1_1_iterator_type_1a4b3ca4a6182d1bcb5b688ae7ad2dfd1b}

#### `public inline  `[`IteratorType`](#class_guider_1_1_absolute_container_1_1_iterator_type_1aa9ad68d5bc7e309ad6c124dbf7382d04)`(const iterator & begin,const iterator & end)` {#class_guider_1_1_absolute_container_1_1_iterator_type_1aa9ad68d5bc7e309ad6c124dbf7382d04}

#### `public  `[`IteratorType`](#class_guider_1_1_absolute_container_1_1_iterator_type_1a814e460740702f2bdfc2e9a998eab63b)`(const IteratorType &) = default` {#class_guider_1_1_absolute_container_1_1_iterator_type_1a814e460740702f2bdfc2e9a998eab63b}

# class `Guider::ListContainer::IteratorType` {#class_guider_1_1_list_container_1_1_iterator_type}

```
class Guider::ListContainer::IteratorType
  : public Guider::Container::IteratorTemplate< IteratorType >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual bool `[`end`](#class_guider_1_1_list_container_1_1_iterator_type_1aee8e594fa7b54f7451d7af1097cc1f61)`() const` | 
`public inline virtual void `[`loadNext`](#class_guider_1_1_list_container_1_1_iterator_type_1a20f730e4b0ec6cb7f31be95a04465f6c)`()` | 
`public inline virtual `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_list_container_1_1_iterator_type_1ac769dd585732280c237645c013962f91)`()` | 
`public inline  `[`IteratorType`](#class_guider_1_1_list_container_1_1_iterator_type_1a6aa43710dd961c8330fbf22fc36f525c)`(const iterator & begin,const iterator & end)` | 
`public  `[`IteratorType`](#class_guider_1_1_list_container_1_1_iterator_type_1a168ac18f804f483bcc0861ad4bc87af6)`(const IteratorType &) = default` | 

## Members

#### `public inline virtual bool `[`end`](#class_guider_1_1_list_container_1_1_iterator_type_1aee8e594fa7b54f7451d7af1097cc1f61)`() const` {#class_guider_1_1_list_container_1_1_iterator_type_1aee8e594fa7b54f7451d7af1097cc1f61}

#### `public inline virtual void `[`loadNext`](#class_guider_1_1_list_container_1_1_iterator_type_1a20f730e4b0ec6cb7f31be95a04465f6c)`()` {#class_guider_1_1_list_container_1_1_iterator_type_1a20f730e4b0ec6cb7f31be95a04465f6c}

#### `public inline virtual `[`Component`](#class_guider_1_1_component)` & `[`current`](#class_guider_1_1_list_container_1_1_iterator_type_1ac769dd585732280c237645c013962f91)`()` {#class_guider_1_1_list_container_1_1_iterator_type_1ac769dd585732280c237645c013962f91}

#### `public inline  `[`IteratorType`](#class_guider_1_1_list_container_1_1_iterator_type_1a6aa43710dd961c8330fbf22fc36f525c)`(const iterator & begin,const iterator & end)` {#class_guider_1_1_list_container_1_1_iterator_type_1a6aa43710dd961c8330fbf22fc36f525c}

#### `public  `[`IteratorType`](#class_guider_1_1_list_container_1_1_iterator_type_1a168ac18f804f483bcc0861ad4bc87af6)`(const IteratorType &) = default` {#class_guider_1_1_list_container_1_1_iterator_type_1a168ac18f804f483bcc0861ad4bc87af6}

# class `Guider::ConstraintsContainer::RegularConstraintBuilder` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`setSize`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1af294afdc6715a1d51e666f3866e002b4)`(float size)` | 
`public void `[`setFlow`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a48017e718becbb2dccd5042dfce7a3c4)`(float flow)` | 
`public void `[`attachStartTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1abffcd35d4258d00e62ff5bb08bdfe06e)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` | 
`public void `[`attachEndTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a99fd2b7eab3614d278b09e9a496c3b76)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` | 
`public void `[`attachLeftTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a1592cd70c9232387e2eb4bbfb50a710e)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` | 
`public void `[`attachRightTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ae8fdae78efc53ca737938094c52fe22f)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` | 
`public void `[`attachTopTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1afc103ce049db28ac28e3528c8a290126)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` | 
`public void `[`attachBottomTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ae77eab23a93c05810c6985570dca7d1b)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` | 
`public void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ab66d6e12f04491b46f1646a23785f091)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,float startOffset,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float endOffset)` | 
`public inline void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a9aa4efbd34f13adc9af13f67f8829017)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float offset)` | 
`public inline  `[`RegularConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1af8b303d71ab0c912f9d8dd43ac3abf8c)`(`[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` & c,std::list< `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` >::iterator cc)` | 

## Members

#### `public void `[`setSize`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1af294afdc6715a1d51e666f3866e002b4)`(float size)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1af294afdc6715a1d51e666f3866e002b4}

#### `public void `[`setFlow`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a48017e718becbb2dccd5042dfce7a3c4)`(float flow)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a48017e718becbb2dccd5042dfce7a3c4}

#### `public void `[`attachStartTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1abffcd35d4258d00e62ff5bb08bdfe06e)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1abffcd35d4258d00e62ff5bb08bdfe06e}

#### `public void `[`attachEndTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a99fd2b7eab3614d278b09e9a496c3b76)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toStart,float offset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a99fd2b7eab3614d278b09e9a496c3b76}

#### `public void `[`attachLeftTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a1592cd70c9232387e2eb4bbfb50a710e)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a1592cd70c9232387e2eb4bbfb50a710e}

#### `public void `[`attachRightTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ae8fdae78efc53ca737938094c52fe22f)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toLeft,float offset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ae8fdae78efc53ca737938094c52fe22f}

#### `public void `[`attachTopTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1afc103ce049db28ac28e3528c8a290126)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1afc103ce049db28ac28e3528c8a290126}

#### `public void `[`attachBottomTo`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ae77eab23a93c05810c6985570dca7d1b)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & target,bool toTop,float offset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ae77eab23a93c05810c6985570dca7d1b}

#### `public void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ab66d6e12f04491b46f1646a23785f091)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,float startOffset,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float endOffset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1ab66d6e12f04491b46f1646a23785f091}

#### `public inline void `[`attachBetween`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a9aa4efbd34f13adc9af13f67f8829017)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & start,bool startToStart,const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & end,bool endToStart,float offset)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1a9aa4efbd34f13adc9af13f67f8829017}

#### `public inline  `[`RegularConstraintBuilder`](#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1af8b303d71ab0c912f9d8dd43ac3abf8c)`(`[`Constraint`](#class_guider_1_1_constraints_container_1_1_constraint)` & c,std::list< `[`Cluster`](#class_guider_1_1_constraints_container_1_1_cluster)` >::iterator cc)` {#class_guider_1_1_constraints_container_1_1_regular_constraint_builder_1af8b303d71ab0c912f9d8dd43ac3abf8c}

# class `Guider::ConstraintsContainer::RegularConstraintData` {#class_guider_1_1_constraints_container_1_1_regular_constraint_data}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Component`](#class_guider_1_1_component)` * `[`left`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a8564a1b1de812ec68db51df2e6e505eb) | 
`public `[`Component`](#class_guider_1_1_component)` * `[`right`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a518af2ceb4dfad40b5c27bdc862f9c16) | 
`public `[`Component`](#class_guider_1_1_component)` * `[`target`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ac3b350a1356055cd595358df6a5ec564) | 
`public float `[`leftOffset`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ad3e78f0a66c047805aed26df257593f9) | 
`public float `[`rightOffset`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a9fd6c6f70eb92bcda98c625eee3d6253) | 
`public float `[`flow`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ae2d4490612e994c9c588e904d97b7f9c) | 
`public float `[`size`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a8fdcbd5c07b0c96294c52fceee296732) | 
`public inline  `[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a491ad5162a7a5a94e2ea6416ad99d1fc)`()` | 
`public inline  `[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1aa9cf426e62213fb83f1f3ee6dd504e2a)`(`[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data)` && t) noexcept` | 

## Members

#### `public `[`Component`](#class_guider_1_1_component)` * `[`left`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a8564a1b1de812ec68db51df2e6e505eb) {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a8564a1b1de812ec68db51df2e6e505eb}

#### `public `[`Component`](#class_guider_1_1_component)` * `[`right`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a518af2ceb4dfad40b5c27bdc862f9c16) {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a518af2ceb4dfad40b5c27bdc862f9c16}

#### `public `[`Component`](#class_guider_1_1_component)` * `[`target`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ac3b350a1356055cd595358df6a5ec564) {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ac3b350a1356055cd595358df6a5ec564}

#### `public float `[`leftOffset`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ad3e78f0a66c047805aed26df257593f9) {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ad3e78f0a66c047805aed26df257593f9}

#### `public float `[`rightOffset`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a9fd6c6f70eb92bcda98c625eee3d6253) {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a9fd6c6f70eb92bcda98c625eee3d6253}

#### `public float `[`flow`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ae2d4490612e994c9c588e904d97b7f9c) {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1ae2d4490612e994c9c588e904d97b7f9c}

#### `public float `[`size`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a8fdcbd5c07b0c96294c52fceee296732) {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a8fdcbd5c07b0c96294c52fceee296732}

#### `public inline  `[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a491ad5162a7a5a94e2ea6416ad99d1fc)`()` {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1a491ad5162a7a5a94e2ea6416ad99d1fc}

#### `public inline  `[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1aa9cf426e62213fb83f1f3ee6dd504e2a)`(`[`RegularConstraintData`](#class_guider_1_1_constraints_container_1_1_regular_constraint_data)` && t) noexcept` {#class_guider_1_1_constraints_container_1_1_regular_constraint_data_1aa9cf426e62213fb83f1f3ee6dd504e2a}

# struct `Guider::Event::BackendConnectedEvent` {#struct_guider_1_1_event_1_1_backend_connected_event}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Backend`](#class_guider_1_1_backend)` & `[`backend`](#struct_guider_1_1_event_1_1_backend_connected_event_1a2cc81818fd76d0f10ebdabb0d1978c78) | 
`public inline  `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event_1a8b1ad7beb641def8f724dacdf517bf8d)`(`[`Backend`](#class_guider_1_1_backend)` & b)` | 
`public inline  `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event_1ae5bb32ce00424aa779b95492325cdd8c)`(const `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event)` & t)` | 

## Members

#### `public `[`Backend`](#class_guider_1_1_backend)` & `[`backend`](#struct_guider_1_1_event_1_1_backend_connected_event_1a2cc81818fd76d0f10ebdabb0d1978c78) {#struct_guider_1_1_event_1_1_backend_connected_event_1a2cc81818fd76d0f10ebdabb0d1978c78}

#### `public inline  `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event_1a8b1ad7beb641def8f724dacdf517bf8d)`(`[`Backend`](#class_guider_1_1_backend)` & b)` {#struct_guider_1_1_event_1_1_backend_connected_event_1a8b1ad7beb641def8f724dacdf517bf8d}

#### `public inline  `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event_1ae5bb32ce00424aa779b95492325cdd8c)`(const `[`BackendConnectedEvent`](#struct_guider_1_1_event_1_1_backend_connected_event)` & t)` {#struct_guider_1_1_event_1_1_backend_connected_event_1ae5bb32ce00424aa779b95492325cdd8c}

# struct `Guider::AbsoluteContainer::Element` {#struct_guider_1_1_absolute_container_1_1_element}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`component`](#struct_guider_1_1_absolute_container_1_1_element_1a9468f145a9d971741d24e4b7ad29253a) | 
`public float `[`x`](#struct_guider_1_1_absolute_container_1_1_element_1a384c9a305660705e3793d3691024a519) | 
`public float `[`y`](#struct_guider_1_1_absolute_container_1_1_element_1afb7b65c0a5a682767ec1aeb30d72d386) | 
`public  `[`Element`](#struct_guider_1_1_absolute_container_1_1_element_1a8a8d321c203e38a8bd01084304b0e375)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & c,float x,float y)` | 
`public  `[`Element`](#struct_guider_1_1_absolute_container_1_1_element_1a5aa6516124880704c1e23b8465a8a42c)`(const Element &) = default` | 

## Members

#### `public `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` `[`component`](#struct_guider_1_1_absolute_container_1_1_element_1a9468f145a9d971741d24e4b7ad29253a) {#struct_guider_1_1_absolute_container_1_1_element_1a9468f145a9d971741d24e4b7ad29253a}

#### `public float `[`x`](#struct_guider_1_1_absolute_container_1_1_element_1a384c9a305660705e3793d3691024a519) {#struct_guider_1_1_absolute_container_1_1_element_1a384c9a305660705e3793d3691024a519}

#### `public float `[`y`](#struct_guider_1_1_absolute_container_1_1_element_1afb7b65c0a5a682767ec1aeb30d72d386) {#struct_guider_1_1_absolute_container_1_1_element_1afb7b65c0a5a682767ec1aeb30d72d386}

#### `public  `[`Element`](#struct_guider_1_1_absolute_container_1_1_element_1a8a8d321c203e38a8bd01084304b0e375)`(const `[`Component::Type`](#class_guider_1_1_component_1a619a99223d9bb0da96ea39cc6257a2a2)` & c,float x,float y)` {#struct_guider_1_1_absolute_container_1_1_element_1a8a8d321c203e38a8bd01084304b0e375}

#### `public  `[`Element`](#struct_guider_1_1_absolute_container_1_1_element_1a5aa6516124880704c1e23b8465a8a42c)`(const Element &) = default` {#struct_guider_1_1_absolute_container_1_1_element_1a5aa6516124880704c1e23b8465a8a42c}

# struct `Guider::Event::MouseEvent` {#struct_guider_1_1_event_1_1_mouse_event}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public float `[`x`](#struct_guider_1_1_event_1_1_mouse_event_1a0fe1ab496e064cc76f02983281f0e4b9) | 
`public float `[`y`](#struct_guider_1_1_event_1_1_mouse_event_1a3f06d0e8376eb9e2c83a5b027c775ca9) | 
`public uint8_t `[`button`](#struct_guider_1_1_event_1_1_mouse_event_1a1bc1eadfc6b80d70423f368bc84830e7) | 
`public inline  `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event_1aa9752a78c01d50a5b16dfeaf21b01241)`(float xpos,float ypos,uint8_t buttonCode)` | 
`public inline  `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event_1ae3423f9023042c13fa0b8795bb63a93e)`(const `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event)` & t,const `[`Rect`](#class_guider_1_1_rect)` & bounds)` | 
`public  `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event_1a4d41cd05796f27563cb3db1c06dac68f)`(const `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event)` & t) = default` | 
`enum `[`Subtype`](#struct_guider_1_1_event_1_1_mouse_event_1aebfae4b76dbc05d04432e0186eb2793f) | 

## Members

#### `public float `[`x`](#struct_guider_1_1_event_1_1_mouse_event_1a0fe1ab496e064cc76f02983281f0e4b9) {#struct_guider_1_1_event_1_1_mouse_event_1a0fe1ab496e064cc76f02983281f0e4b9}

#### `public float `[`y`](#struct_guider_1_1_event_1_1_mouse_event_1a3f06d0e8376eb9e2c83a5b027c775ca9) {#struct_guider_1_1_event_1_1_mouse_event_1a3f06d0e8376eb9e2c83a5b027c775ca9}

#### `public uint8_t `[`button`](#struct_guider_1_1_event_1_1_mouse_event_1a1bc1eadfc6b80d70423f368bc84830e7) {#struct_guider_1_1_event_1_1_mouse_event_1a1bc1eadfc6b80d70423f368bc84830e7}

#### `public inline  `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event_1aa9752a78c01d50a5b16dfeaf21b01241)`(float xpos,float ypos,uint8_t buttonCode)` {#struct_guider_1_1_event_1_1_mouse_event_1aa9752a78c01d50a5b16dfeaf21b01241}

#### `public inline  `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event_1ae3423f9023042c13fa0b8795bb63a93e)`(const `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event)` & t,const `[`Rect`](#class_guider_1_1_rect)` & bounds)` {#struct_guider_1_1_event_1_1_mouse_event_1ae3423f9023042c13fa0b8795bb63a93e}

#### `public  `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event_1a4d41cd05796f27563cb3db1c06dac68f)`(const `[`MouseEvent`](#struct_guider_1_1_event_1_1_mouse_event)` & t) = default` {#struct_guider_1_1_event_1_1_mouse_event_1a4d41cd05796f27563cb3db1c06dac68f}

#### `enum `[`Subtype`](#struct_guider_1_1_event_1_1_mouse_event_1aebfae4b76dbc05d04432e0186eb2793f) {#struct_guider_1_1_event_1_1_mouse_event_1aebfae4b76dbc05d04432e0186eb2793f}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Moved            | 
ButtonDown            | 
ButtonUp            | 
Left            | 

Generated by [Moxygen](https://sourcey.com/moxygen)