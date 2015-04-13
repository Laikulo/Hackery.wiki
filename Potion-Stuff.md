Potion effects are a sequence of prefix noted unary operators

    + - The bit provided as an argument to this will be set
    - - The bit provided as an argument to this will be cleared
    ! - The bit provided as an argument to this will be flipped
    & - If the bit that is provided as an argument to this is clear, the ENTIRE POTION EFFECT will be set to zero (this will disallow the crafting of the potion). 

|Item       |b15|b14|b13|b12|b11|b10| b9| b8| b7| b6| b5| b4| b3| b2| b1| b0|
|-----------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Nether Wart|   |   |   |   |   |   |   |   |   |   |   | + |   |   |   |   |
|Redstone   |   |   |   |   |   |   |   |   | - | + | - |   |   |   |   |   |
|Glowstone  |   |   |   |   |   |   |   |   | - | - | + |   |   |   |   |   |
|Gunpowder  |   | + |&- |   |   |   |   |   |   |   |   |   |   |   |   |   |
|Sugar      |   |   | + |   |   |   |   |   |   |   |   |&- | - | - | + | - |
|F Spd Eye  |   |   | + |   |   |   |   |   |   |   |   | - | + |   |   | - |
|Magma Cream|   |   | + |   |   |   |   |   |   |   |   |&- | - | - | + | + |
|Spider Eye |   |   | + |   |   |   |   |   |   |   |   |&- | - | + | - | - |
|Gold Melon |   |   | + |   |   |   |   |   |   |   |   |&- | - | + | - | + |
|Gold Carrot|   |   | + |   |   |   |   |   |   |   |   |&- | - | + | + | - |
Blaze Powder|   |   | + |   |   |   |   |   |   |   |   |&- | + | - | - | + |
|Pufferfish |   |   | + |   |   |   |   |   |   |   |   |&- | + | + | - | + |

    Bits 0-3	contain the potion's effect
    Bit 4       Set by netherwart, cleared by ingredients
    Bits 5-7	relate to extention or empowerment
    Bit  13		True of the potiom may be crafted into a splash potion
    Bit  14     True if the potion currently is a splash potion
    
    Bits 9-12	Unused
    Bit  15		Unused
   
   
Vanilla Effects

|Effect          | b3| b2| b1| b0|
|----------------|---|---|---|---|
|Regeneration    | 0| 0| 0| 1|
|Speed           | 0| 0| 1| 0|
|Fire Resist     | 0| 0| 1| 1|
|Poison          | 0| 1| 0| 0|
|Instant Health  | 0| 1| 0| 1|
|Night Vision    | 0| 1| 1| 0|
|UNUSED          | 0| 1| 1| 1|
|Weakness        | 1| 0| 0| 0|
|Strength        | 1| 0| 0| 1|
|Slow            | 1| 0| 1| 0|
|UNUSED          | 1| 0| 1| 1|
|Instant Damage  | 1| 1| 0| 0|
|Water Breathing | 1| 1| 0| 1|
|Invisibility    | 1| 1| 1| 0|
|UNUSED          | 1| 1| 1| 1|

This leaves three unused non-zero positions, which if used, will prevent vanilla potion effects from attaching to a potion.

Hackery's glitchfest potion has"" as it's requirements


