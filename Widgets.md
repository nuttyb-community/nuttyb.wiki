# 🛠️ Widgets

Widgets are script files that enhance BAR. Most of them are only useful in Nutty Raptor.

These need "Allow Custom Widgets" enabled in lobby settings which is the default for NuttyB.

### ⚙️ Essential Widgets

**Must-Have Widgets:**
- [**"New" Raptor Panel**](https://github.com/goldjee/BAR-Widgets/tree/main/raptor-panel) - Detailed damage and aggro info [discord](https://discord.com/channels/549281623154229250/1429215779311587380)
- [**Map Start Lines Widget**](https://github.com/timuela/BAR-auto_draw_grid) - Layout planning lines [discord](https://discord.com/channels/549281623154229250/1377685542187303002)
- [**Reclaim Selected**](https://github.com/manshanko/bar-widgets) - One-button reclaim (essential) [discord](https://discord.com/channels/549281623154229250/1134843012405534831)
- [**Holo Place**](https://github.com/timuela/BAR-widgets) - Auto-place next building [discord](https://discord.com/channels/549281623154229250/1380625454960083155)
- [**Build Orders**](https://github.com/noryon/BARWidgets/tree/main/BuildOrders) - Replace buildings efficiently
- [**Always Show Building Grid**](https://discord.com/channels/549281623154229250/1168959237641216131/1221702143761842267) - Grid always visible

**Helpful Widgets:**
- [**"Old" Raptor Stats Panel**](https://gist.github.com/tetrisface/2f99f5a5b179e3ac42e7e63825880713) - Shows your aggro levels [discord](https://discord.com/channels/549281623154229250/1203485910512173096)
- [**Layout Planner**](https://github.com/noryon/BARWidgets/tree/main/LayoutPlanner) - Perfect placement assistance [discord](https://discord.com/channels/549281623154229250/1383202304345378826)
- [**Anti Reminder**](https://discord.com/channels/549281623154229250/1206703169585811456) - Anti-nuke warnings at 66% evo
- [**Queen Ping**](https://github.com/timuela/BAR-widgets/blob/main/queen_ping.lua) - Track queen deaths
- [**Shield Ground Rings**](https://discord.com/channels/549281623154229250/1267570039197007943/1267570039197007943) - Shield rings on ground with different colors: Only works on flat maps such as Full Metal Plate

### 🚫 Widgets to Disable

**Performance Considerations:**
- **Disable Reclaim Field Highlight Widget** - Too expensive for raptor games
- **Disable LoS view** - Performance impact

### 📋 Widget Reference Table

| **Widget** | **Description** |
| --- | --- |
| [**Raptor panel with aggro**](https://discord.com/channels/549281623154229250/1203485910512173096) | A mod for raptor stat panel that can show how many raptors your base is attracting compared to other players. |
| [**Always show building grid**](https://discord.com/channels/549281623154229250/1168959237641216131/1221702143761842267) | Building grid always shows at your current cursor location, instead of only showing when placing building ghosts. |
| [**Anti reminder**](https://discord.com/channels/549281623154229250/1206703169585811456) | Shows a blinking red warning text at 66% raptor tech evolution if you don't have any anti nuke. |
| [**Shield ground rings**](https://discord.com/channels/549281623154229250/1267570039197007943/1267570039197007943) | This widget adds shield rings on the ground with different colors and animates the queued shields' rings for added visibility. ⚠️Only works on flat map such as Full Metal Plate |

### 🔧 Installation Help

It is very simple, you just need a folder named Widgets inside your game folder, as such:

[...]\Beyond-All-Reason\data\LuaUI\Widgets

(one fast way to reach the root folder is to just click with the right mouse button on your game desktop icon and go "Open folder", then you create the LuaUI and Widget folder if needed.)

To install a widget you just copy the .lua file inside the Widgets folder. In game you can enable/disable installed widgets by name on the widget menu (press [F11] inside a game).

~~If [F11] doesn't work, you can try `/widgetselector` in public chat.~~ easyiest is to go to "Settings" -> "Custom" to enable/disalbe custom widgets.

If you installed a widget while your game is open, it may not be recognized by the system, you need to close and open the game again or use the command `/luaui reload`.

---

*Essential widgets are crucial for competitive raptor gameplay.*