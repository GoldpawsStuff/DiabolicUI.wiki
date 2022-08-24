DiabolicUI2 primarily uses custom font object families defined on demand and cached up for later use. These font objects support all the regional alphabets the default game client does as well, and thus don't require you to change fonts or make any exceptions when using them for Korean, Russian or Chinese game clients.

There are multiple methods provided to retrieve fonts, iterate spawned font objects and even change the font face of an entire object and all the font strings using it. When doing the latter, please remember that these font objects support multiple alphabets, and by changing the font faces you are overriding the game's default choices and excluding compatibility with all other game clients than those using the same alphabet as your new font face.

## DiabolicUI2.API.GetFont(size[, [outline], [type]])
Retrieve a font from the cache of the requested size, style and type, or create one on the fly if it doesn't exist.
* **Created**: `FontObject_Created`: fontObject, type

```Lua
-- @param size
--     <number> the size of the font object
-- @param outline
--     <boolean,nil> if the font object should have outlined text
-- @param type
--     <string,nil> "Chat" or "Number" for the same font face variations blizzard use for these
-- @return
--     <table> the requested font object
--
-- @usage
-- Retrieve a font object you can assign to font strings, buttons and editboxes.
local fontObject = DiabolicUI2.API.GetFont(18, true, "Chat")
```

## DiabolicUI2.API.GetAllFonts()
Retrieve an iterator of all the currently spawned font objects in DiabolicUI.

```Lua
-- @return
--     <function> iterator function of the pairs(FontCache) variant
--
-- @usage
-- Retrieve a font object you can assign to font strings, buttons and editboxes.
for fontObject in DiabolicUI2.API.GetAllFonts() do
    -- Do something.
end
```

## DiabolicUI2.API.GetAllChatFonts()
Retrieve an iterator of the currently spawned chat font objects in DiabolicUI.

These are primarily used for the chat windows, and some bigger text blocks.

```Lua
-- @return
--     <function> iterator function of the pairs(FontCache) variant
--
-- @usage
-- Retrieve a font object you can assign to font strings, buttons and editboxes.
for fontObject in DiabolicUI2.API.GetAllChatFonts() do
    -- Do something.
end
```

## DiabolicUI2.API.GetAllNumberFonts()
Retrieve an iterator of the currently spawned number font objects in DiabolicUI.

These are primarily used for numbers on statusbars, gold display and similar.

```Lua
-- @return
--     <function> iterator function of the pairs(FontCache) variant
--
-- @usage
-- Retrieve a font object you can assign to font strings, buttons and editboxes.
for fontObject in DiabolicUI2.API.GetAllNumberFonts() do
    -- Do something.
end
```

## DiabolicUI2.API.GetAllNormalFonts()
Retrieve an iterator of the currently spawned standard font objects in DiabolicUI.

Everything not returned by the chat- or number font iterators will be here.

```Lua
-- @return
--     <function> iterator function of the pairs(FontCache) variant
--
-- @usage
-- Retrieve a font object you can assign to font strings, buttons and editboxes.
for fontObject in DiabolicUI2.API.GetAllNormalFonts() do
    -- Do something.
end
```

## DiabolicUI2.API.SetFontFamily(fontObject, fontFamily)
Change the font face of a previously created font object. Use this with care, as it will affect all modules and elements currently using that font object.

This only accepts DiabolicUI2 font objects, and only changes the font face, not the size or style.

```Lua
-- @param fontObject
--     <table> font object previously requested or created with API.GetFont()
-- @param fontFamily
--     <string> the path to the font file
--
-- @usage
-- Retrieve a usable font object and change its font family
DiabolicUI2.API.SetFont(DiabolicUI2.API.GetFont(18, true), (GameFontNormal:GetFont()))
```
