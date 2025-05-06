
# Dock 

<details>
<summary>

### Demo
 
</summary>

[![Demo]()](https://github.com/user-attachments/assets/e15c1bc3-f4e0-45cc-8660-e40a91052ea2)
</details>

 The **`dock`** is a place at the edges of the screen where you can attach windows. You can also pin the window to all or other virtual desktops, change its size to 50% of the screen.

### Preparing to work
1. Krohnkite version >= 0.9.9.0
2. Assigned shortcut: `Toggle Dock`

## Settings
<details>
<summary>Dock settings screenshot</summary>

![settings](https://github.com/user-attachments/assets/a4371ec7-9ae0-4d39-b5d9-ce991ee10efe)
</details>

### Order of docked windows
You can turn off each dock place or determine the order in which the empty dock places will be filled

### Default settings for a docked window

| Docks parameters      | Short Name | Default Value | Possible values       | 
| :---                  | :---:      | :---:         | :---                  | 
| Left/Right            ||||
| Height                | `hh`       | 100%          | from 1 to 100         | 
| Wide                  | `hw`       | 25%           | from 1 to 50          | 
| Horizontal Gap        | `hgh`      | 0px           | from 1 to 9999        | 
| Vertical Gap          | `hgv`      | 0px           | from 1 to 9999        | 
| Horizontal Alignment  | `he`       | Outside       | `outside` `middle` `inside` or `o` `m` `i` or `0` `1` `2`  | 
| Vertical Alignment    | `ha`       | Center        | `center` `top` `bottom` or `c` `t` `b` or `0` `1` `2`    | 
|Top/Bottom             ||||
| Height                | `vh`       | 25%           |from 1 to 50|
| Wide                  | `vw`       | 100%          |from 1 to 100|
| Horizontal Gap        | `vgh`      | 0px           | from 1 to 9999 |
| Vertical Gap          | `vgv`      | 0px           | from 1 to 9999 |
| Horizontal Alignment  | `va`       | Center        |`center` `left` `right` or `c` `l` `r` or `0` `1` `2` |
| Vertical Alignment    | `ve`       | Outside       |`outside` `middle` `inside` or `o` `m` `i` or `0` `1` `2`|
### Surfaces configuration
Overriding default parameters for every surface.

Format: **`OuputName:ActivityId:VirtualDesktopName:shortname=value,shortname=value... <Enter>`**

You can only write down parameters you want to change. You can see the short names in table above.
| Example | Description |
| :--- | :--- |
| `HDMI-A-1:::hh=80,vw=80,ha=left` | override three params on all surfaces on monitor HDMI-A-1 |
| `HDMI-A-1:99e10d31-e8f3-44aa-bbed-2a543f13fa54:Desktop 1:vgv=5,vgh=5,va=2,ve=middle` | override four params for one surface, make in left/right dock: gaps 5px, vertical alignment-bottom, horizontal alignment - middle   |
### Window class configuration
Overriding default parameters for the specified `WindowClass`.
Format: **`WindowClass:SpecialFlag,SpecialFlag...:shortname=value,shortname=value...`**
| Special Flag | Description |
| :--- | :--- |
|  `pin`     |  docked window with this flag will displace another if their positions are equal   |
|`left`,`right`,`top`,`bottom`|  use one of them to explicitly set the initial position|
|`auto`      | automatically makes a window docked. Krohnkite version >=0.9.9.1|

| Example | Description |
| :--- | :--- |
| `org.kde.elisa:pin,top:hh=10` | if Elisa switches to dock it will have higher priority, top dock position and 10% of screen height|
| `Conky:auto:`                 | Conky automatic docking |

