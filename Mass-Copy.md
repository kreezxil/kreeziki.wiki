# Description
Copy everything from one directory to another. Great for preloading turtles!

# Instructions
1. Install program to a floppy
1. Put computer or turtle next to disk drive containing said floppy
1. label the computer or turtle
1. type: `masscopy /disk>` 
The program isn't limited to just this scenario, it will mass copy from the source to the destination directories.

## Example
`masscopy <source> <destination>`
For instance if you had a directory on your computer called pumpkin and you wanted to copy everything over to cucumber. If cucumber doesn't exist it will be created for you. This works similar to `xcopy` on Windows and `cp -r <source> <dest>` on Linux you would do

`masscopy /pumpkin /cucumber`
# Installation
1. pastebin get wXWHAUXA masscopy
1. `masscopy <source> <destination>`
# Code
```lua
--[[
Name: masscopy
Description: Allows you to copy all of the files in one directory to another
Author: Kreezxil 
Date: 9/14/2013
]]--

args = { ... }

if #args == 0 then
    print("Usage: ")
    print("  masscopy <source> <destination> [-f]")
    print("")
    print("  where <source> and <destination> are both directories.")
    print("  -f can specified and will force overwriting.")
end

if args[1] ~= nil then
    source = shell.resolve(args[1])
    if not fs.isDir(source) then
        print("Error! Invalid source directory specified. Try again.")
        return
    end
end

if args[2] ~= nil then
    dest = shell.resolve(args[2])
    if not fs.isDir(dest) then
        print("Creating destination directory " .. dest)
        fs.makeDir(dest)
    end
end

list = fs.list(source)
 
for _,file in ipairs(list) do
    exists=false
    if fs.exists("/" .. dest .. "/" .. file) then
        exists=true
        if args[3] ~= "-f" then
            print("File " .. file .. " exists at destination! Overwrite? (y/n)")
            ans = read()
        else
            ans = "y" -- because -f was used
        end
        if string.find("Yy",ans) ~= nil then
            exists=false
            fs.delete("/" .. dest .. "/" .. file)
        end
    end
    if not exists then
        fs.copy("/" .. source .. "/" .. file,"/" .. dest .. "/" .. file)
        print("Copying file " .. file .. " to " .. "/" .. dest .. "/" .. file)
    else
        print("Not Copying file " .. file .. " to " .. dest .. " per your instructions.")
    end
end

print("Done Copying!")
```