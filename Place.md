# Description
Make your turtle place an item from one of its slot in front of, above or below it.
# Instructions
1. Put stuff in turtle
1. give command `place <direction> <slot>`
# Installation
pastebin get g1ET6kDD place
# Code
```lua
--[[
======================= A KreezCo Production =============================
==  Written by: Kreezxil                                                ==
==  Orignal Code by: M_I_Z_E                                            ==
==  Many Parts of this code was barrowed from the original turtle       ==
==    programs that come with computer craft.                           ==
==    http://www.computercraft.info/                                    ==
==  YouTube channel Name: Adventures in Casual Gaming                   ==
==  URL: http://www.youtube.com/user/kreezxil                           ==
==  Original URL: http://www.youtube.com/user/MIZ3craft                 ==
==  Please link to my channel and give proper credit if using my code.  ==
==  Thanks for watching!                                                ==
==  Created 6/25/2014                                                   ==
==========================================================================
--]]

--[[ Begin Library 
     Libary by Kreezxil 7/29/2013
--]]


function place(direction, slot)
    turtle.select(slot)    
    if direction == "f" then
        turtle.place() 
    elseif direction == "u" then
        turtle.placeUp() 
    elseif direction == "d" then
        turtle.placeDown() 
    end
end

--[[ End Library --]]

local tArgs = { ... }
--[[ test how many args were passed, if none set dist to 0 and assume
forward facing. --]]
if #tArgs < 2 then
    --[[ print usage --]]
    print("Usage: place <dir> <slot>")
    print()
    return
end

if string.find("fdu",tArgs[1]) ~= nil then
    direction = tArgs[1]
else
    print("Error: Direction must be one of up, down, forward")
    return
end

slot = tArgs[2]
if slot ~= "all" then
    slot = tonumber(slot)
    if slot<1 or slot>16 then
        print("Error: Slot must be in the range 1 to 16")
        return
    end
end

place(direction,slot)
```