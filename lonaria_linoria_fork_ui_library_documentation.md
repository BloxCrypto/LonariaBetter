# Lonaria UI Library (Linoria Fork)

This document describes the **Lonaria UI Library**, a fork of **Linoria**, based on the provided example script. It covers setup, core concepts, and all major UI components with their options and behaviors.

---

## 1. Installation / Loading

```lua
local repo = 'https://raw.githubusercontent.com/mstudio45/LinoriaLib/main/'

local Library = loadstring(game:HttpGet(repo .. 'Library.lua'))()
local ThemeManager = loadstring(game:HttpGet(repo .. 'addons/ThemeManager.lua'))()
local SaveManager = loadstring(game:HttpGet(repo .. 'addons/SaveManager.lua'))()

local Options = Library.Options
local Toggles = Library.Toggles
```

### Global Library Settings

```lua
Library.ShowToggleFrameInKeybinds = true
Library.ShowCustomCursor = true
Library.NotifySide = "Left" -- Left / Right
```

---

## 2. Window Creation

```lua
local Window = Library:CreateWindow({
    Title = 'Example menu',
    Center = true,
    AutoShow = true,
    Resizable = true,
    ShowCustomCursor = true,
    UnlockMouseWhileOpen = true,
    NotifySide = "Left",
    TabPadding = 8,
    MenuFadeTime = 0.2
})
```

### Window Options

| Option | Type | Description |
|------|------|-------------|
| Title | string | Window title |
| Center | boolean | Center the UI |
| AutoShow | boolean | Show immediately |
| Resizable | boolean | Allow resizing |
| ShowCustomCursor | boolean | Use Linoria cursor |
| UnlockMouseWhileOpen | boolean | Free mouse when open |
| NotifySide | string | Notification side |
| TabPadding | number | Padding between tabs |
| MenuFadeTime | number | Fade animation time |

---

## 3. Tabs

```lua
local Tabs = {
    Main = Window:AddTab('Main'),
    ['UI Settings'] = Window:AddTab('UI Settings'),
}
```

Tabs are containers for Groupboxes and Tabboxes.

---

## 4. Groupboxes

```lua
local LeftGroupBox = Tabs.Main:AddLeftGroupbox('Groupbox')
```

### Available Positions
- `AddLeftGroupbox(name)`
- `AddRightGroupbox(name)`

Groupboxes hold UI elements like toggles, sliders, buttons, etc.

---

## 5. Toggles

```lua
LeftGroupBox:AddToggle('MyToggle', {
    Text = 'This is a toggle',
    Default = true,
    Disabled = false,
    Visible = true,
    Risky = false,
    Tooltip = 'Tooltip text',
    DisabledTooltip = 'Disabled tooltip',
    Callback = function(Value)
        print(Value)
    end
})
```

### Toggle Options

| Option | Description |
|------|-------------|
| Text | Display name |
| Default | true / false |
| Disabled | Disable interaction |
| Visible | Hide element |
| Risky | Red warning text |
| Tooltip | Hover text |
| DisabledTooltip | Hover text when disabled |
| Callback | Runs on change |

### Accessing Toggles

```lua
Toggles.MyToggle.Value
Toggles.MyToggle:SetValue(false)
Toggles.MyToggle:OnChanged(function() end)
```

---

## 6. Buttons

```lua
LeftGroupBox:AddButton({
    Text = 'Button',
    Func = function() end,
    DoubleClick = false,
    Tooltip = 'Tooltip',
    Disabled = false,
    Visible = true
})
```

### Button Options

| Option | Description |
|------|-------------|
| Text | Button label |
| Func | Callback |
| DoubleClick | Requires double click |
| Tooltip | Hover text |
| Disabled | Disable button |
| Visible | Hide button |

#### Sub Buttons

```lua
Button:AddButton({ Text = 'Sub Button', Func = function() end })
```

---

## 7. Labels

```lua
LeftGroupBox:AddLabel('Text', true, 'LabelId')
```

### Label Variants

```lua
LeftGroupBox:AddLabel('LabelId', {
    Text = 'Custom text',
    DoesWrap = true
})
```

### Accessing Labels

```lua
Library.Labels.LabelId:SetText('New text')
```

---

## 8. Dividers

```lua
LeftGroupBox:AddDivider()
```

Adds a horizontal separator.

---

## 9. Sliders

```lua
LeftGroupBox:AddSlider('MySlider', {
    Text = 'Slider',
    Default = 0,
    Min = 0,
    Max = 10,
    Rounding = 1,
    Suffix = 'x',
    Compact = false,
    HideMax = false,
    Callback = function(Value) end
})
```

### Accessing Sliders

```lua
Options.MySlider.Value
Options.MySlider:SetValue(5)
Options.MySlider:OnChanged(function() end)
```

### Custom Display Formatting

```lua
FormatDisplayValue = function(slider, value)
    return 'Custom'
end
```

---

## 10. Textboxes (Input)

```lua
LeftGroupBox:AddInput('MyTextbox', {
    Default = 'Text',
    Numeric = false,
    Finished = false,
    ClearTextOnFocus = true,
    Placeholder = 'Placeholder',
    Callback = function(Value) end
})
```

### Accessing Inputs

```lua
Options.MyTextbox.Value
Options.MyTextbox:OnChanged(function() end)
```

---

## 11. Dropdowns

```lua
DropdownGroupBox:AddDropdown('MyDropdown', {
    Values = { 'A', 'B', 'C' },
    Default = 1,
    Multi = false,
    Searchable = false,
    MaxVisibleDropdownItems = 8,
    DisabledValues = { 'C' },
    Callback = function(Value) end
})
```

### Dropdown Options

| Option | Description |
|------|-------------|
| Values | List of values |
| Default | Index or string |
| Multi | Multi-select |
| Searchable | Search bar |
| DisabledValues | Unclickable values |
| MaxVisibleDropdownItems | Visible items |

### Multi Dropdown Value

```lua
Options.MyMultiDropdown.Value -- table: { Value = true }
```

---

## 12. Special Dropdown Types

### Player Dropdown

```lua
SpecialType = 'Player'
ExcludeLocalPlayer = true
```

### Team Dropdown

```lua
SpecialType = 'Team'
```

---

## 13. Color Pickers

Can be attached to **Labels** or **Toggles**.

```lua
Label:AddColorPicker('ColorPicker', {
    Default = Color3.new(1,0,0),
    Transparency = 0,
    Callback = function(Value, Transparency) end
})
```

### Accessing Color Pickers

```lua
Options.ColorPicker.Value
Options.ColorPicker.Transparency
Options.ColorPicker:SetValueRGB(Color3.fromRGB(255, 0, 0))
```

---

## 14. Keybinds

```lua
Label:AddKeyPicker('KeyPicker', {
    Default = 'MB2',
    Mode = 'Toggle',
    SyncToggleState = false,
    NoUI = false,
    Callback = function(Value) end,
    ChangedCallback = function(Key, Mods) end
})
```

### Keybind Modes

- `Always`
- `Toggle`
- `Hold`
- `Press`

### Accessing Keybind State

```lua
Options.KeyPicker:GetState()
Options.KeyPicker:OnClick(function() end)
```

---

## 15. Notifications

```lua
Library:Notify('Message', duration, soundId)
```

---

## 16. Best Practices

- Create UI first, logic second
- Prefer `:OnChanged()` over inline callbacks
- Use `Options` and `Toggles` for state access
- Use `ThemeManager` and `SaveManager` for persistence

---

## 17. Notes

- `Options`, `Toggles`, and `Labels` are exposed globally via `getgenv()`
- Most elements support `Disabled` and `Visible`
- Elements can be chained when supported

---

**End of Lonaria UI Library Documentation**

