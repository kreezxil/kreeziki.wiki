# Description
I made this program in response to the LUA CODE GOLF challenge at http://www.computercraft.info/forums2/index.php?/topic/14783-lua-code-golf/. The purpose of the program is to allow a turtle to go to a Cartesian coordinate such as x,y,z for instance. If it doesn’t haven enough fuel it’ll request…

# Instructions
1. Place turtle facing north
1. Place fuel in any or all of the 16 slots
1. enter `goto <x> <y> <z> [r]`
`[]` is optional and you either tell it "r" no quotes or nothing, the r indicates if the coordinates you gave it were relative to it's current position. Relative movement will ignore movement derived from gps coordination.

Example: I place a turtle and I want it to go 5 x, 7 z and 3 y from its current position, that would be relative so I would give the command: `goto 5 3 7 r`

However, maybe I want the turtle to goto coords -456x +897y 43z as that would be absolute I would tell it: `goto -456 897 43`

Keep in mind that if you are telling your turtle to travel through several chunks you will have to ensure that chunks remain loaded somehow.

# Installation
1. pastebin get nkrrGPCL goto
1. Place turtle facing north
1. Place fuel in any or all of the 16 slots
1. enter `goto <x> <y> <z> [r]`
# Code
```lua
h = vector.new(gps.locate(5)) or vector.new(0,0,0)
a = {...}
k=tonumber
d = vector.new(k(a[1]),k(a[2]),k(a[3]))

if a[4]=="r" then
    t = d
else
    t=d-h
end

m=math.abs
f=m(t.x)+m(t.y)+m(t.z)

b=turtle
e=b.forward
n=b.turnRight
o=b.turnLeft
p=b.dig
q=b.attack
r=b.up
s=b.down
u=b.detect

if b.getFuelLevel() < f then
  for i=1,16 do
      b.select(i)
      b.refuel()
  end
end

function w(l,h,d)
    for i=l,h do
        if u() then
            if not q() then
                p()
            end
        end
        d()
    end
end

function v()
    n()
    n()
end

if d.x>h.x then
    w(h.x,d.x,e)
else
    v()
    w(d.x,h.x,e)
    v()
end

if d.y>h.y then
    n()
    w(h.y,d.y,e)
    o()
else
    o()
    w(d.y,h.y,e)
    n()
end

if d.z>h.z then
    w(h.z,d.z,r)
else
    w(d.z,h.z,s)
end
```