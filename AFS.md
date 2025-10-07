# Infos

AFS (Advanced Filesystem) is a library, that makes it easier to interact with the CC filesystem.

Use it in your project with ``local afs = require("afs")``.

# Functions

## scan(path)
Lists every single file and folder, recursively, from the path.

Returns: Table

## quickRead(path)
Quickly reads a file without needing to open and close it.

Returns: String or Nil, String

Example usage:
```lua
print("Content of file.txt is:" .. afs.quickRead("/file.txt"))
```

## quickWrite(path, data)
Quickly writes to a file, without needing to open and close it.

Returns: Boolean, [String]

Example usage:
```lua
write("What do you wanna write to file.txt? ")
local input = read()

afs.quickWrite("/file.txt", input)
```

## quickAdd(path, data)
Quickly adds a string to a file, like quickWrite(), but it doesn't delete the content there was before.

Returns: Boolean, [String]

Example usage:
```lua
if diddyIsClose then
    afs.quickAdd("/file.txt", "\nA new line!")
end
```

## touch(path)
Creates a file, nothing more.

Returns: Boolean, [String]

Example usage:
```lua
write("Create file.txt? [Y/Y]: ")
local input = read():lower()

if not input == "y" then
    print("No valid answer, autochoosing yes.")
    input = "y"
end

if input == "y" then
    afs.touch("/file.txt")
end
```

## toOBJ(path)
Converts a FS folder to a Lua object.

Returns: Table

Example usage:
```lua
print("Heres a fs dump of /")
print(textutils.serializeJSON(afs.toOBJ("/")))
```

## fromOBJ(path, obj)
Takes the object created with ``afs.toOBJ()`` and converts it back to FS.

Returns: Boolean, [String]

Example usage:
```lua
print("Restoring a dump to the folder /dump")
fs.makeDir("/dump")

afs.fromOBJ("/dump", textutils.unserializeJSON(afs.quickRead("/mydump.json")))
```