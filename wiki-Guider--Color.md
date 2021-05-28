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

