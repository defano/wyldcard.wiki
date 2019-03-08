[Variables](#variables-as-containers) | [Parts](#parts-as-containers) | [Menus](#menus-as-containers) | [Message](#the-message-as-a-container) | [It](#the-it-container) | [Selection](#the-selection-as-a-container) | [Target](#the-target-as-a-container)

A _container_ is anything in WyldCard that you can `put` a value into (an _l-value_, in C parlance): parts, variables, properties, menus, the message box, the selection and the target are all containers. HyperTalk uses the `put` command to place a value into a container (`put 10 into x`, not `x = 10`).

#### Variables as containers

In HyperTalk, variables are implicitly declared when a value is `put` into them. For example:

```
on mouseDown
  put "Look ma! No declaration" into someVariable  -- someVariable is now a variable
  answer someVariable                              -- Displays 'Look ma! No declaration'
end mouseDown
```

Local variables in HyperTalk are lexically scoped and retain their value only within the handler in which they were created.

A variable may be made global by declaring it so with the `global` keyword. Global variables are accessible from any script of any part in the stack, and once created, a global variable retains its value until the stack is closed. Be aware that variables not explicitly declared `global` are considered local, even when a global variable of the same name exists.

```
--
-- Global and local variable example script
--

on mouseUp
  global fivr
  put 5 into fivr

  answer f()       -- Displays "fivr"
  answer y()       -- Displays "5"
end mouseUp

function f
  return fivr	     -- fivr is neither a local or global variable here; returns "fivr"
end f

function y
  global fivr
  return fivr	     -- returns "5"
end y
```

#### Parts as containers

Like variables, a part can also store value. When placing a value into a field, the text of the field is changed. However, when placing a value into a button, card, background or stack, the part's `contents` property is changed (the `contents` of a part can be seen and edited from the "Info..." dialog in the "Objects" menu). Except when dealing with text fields and `popup` styled buttons (combo boxes), the `contents` property does not affect how the part appears on screen.

In HyperCard, a value could only be placed into button or field parts. WyldCard allows values to be placed into card, background and stack objects, too.

For example:

```
put 35 + 27 into field id 12          -- Changes the text of this field to "62"
put 35 + 27 into button "My Button"   -- Changes the contents property of this button to "62"
put "This is my card" into this card  -- Changes the contents property of this card
put "Yes,No" into button myMenuButton -- Menu-styled button gets two menu items "Yes" and "No"
```

#### Menus as containers

Every menu in the menu bar, as well as buttons of the style `popup`, are special containers whose contents defines the list menu items that appear in them. The value placed into a menu container is interpreted as a list of items or lines, each of which represents an item in the menu. Any `-` value in the list is interpreted as menu separator (this was not true in HyperCard).

For example:

```
create menu "My Menu"                               -- adds a new menu to the menu bar
put "Item 1,Item 2,-,Other..." into menu "My Menu"  -- adds three items and a separator
```

The result of getting `menu "My Menu"` would produce:

```
Item 1
Item 2
-
Other...
```

#### The message as a container

The _message box_ is a floating window containing a single-line editable text field (you can show or hide this window from the "Go" menu). Text entered into the message is evaluated as a HyperTalk statement when you press enter, and the contents of this field can be read or written as a container. The contents of the message window are addressable in HyperTalk as `[the] message`, `[the] message box` or `[the] message window`.

For example:

```
put " -- Add a comment" after the message box
multiply the message by 3
```

When a container is not explicitly specified in the `put` command, the message box container is used. For example, `put "Hello"` causes the message box to be displayed and for the text "Hello" to appear inside of it.

#### The `it` container

HyperTalk provides an implicit variable named `it`. Some commands place a value into this variable so that `it` refers to the last computed value. Scripts can change the value of `it` using the `put` command, but this is not advised as values placed into `it` may be overwritten by subsequent commands.

For example:

```
on mouseUp
  get 2 * 3
  answer it   -- Responds with 6
end mouseUp
```

#### The selection as a container

The active selection of text (created by dragging and highlighting editable text in a field or the message box) can be used as a container. When a value is `put` into `the selection`, the selected text itself is changed.

Modern windowing systems typically allow multiple selections of text to exist concurrently (in different fields, for example). HyperCard did not allow concurrent selections of text, but in WyldCard multiple selections of text can exist simultaneously. In this situation, `the selection` refers to the last selection made.

For example,

```
if the selection is a number then multiply the selection by 10
put "[redacted]" into the selection
```

#### The `target` as a container

The `target` is both a HyperTalk function (when used with `the`, as in `the target`) and also a part. The built-in function `the target` returns a string expression referring to the part that the current message was originally sent to, but `target` refers to the part itself.

For example, consider the behavior of this script when added to a card field:

```
on mouseUp
  answer the target   -- displays 'card field id x'
  answer target       -- displays the text of this field
end mouseUp
```