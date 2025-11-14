# Quandary Control - Community Themes

A collection of community-created themes for [Quandary Control](https://github.com/strykerx/QuandaryControl), the open-source escape room control system.

## Installation

### Option 1: Clone Entire Collection
Clone this repository into your Quandary Control themes directory:

```bash
cd /path/to/QuandaryControl/themes
git clone https://github.com/strykerx/quandarycontrol-themes.git community
```

Themes will be available at: `themes/community/win95x/`, `themes/community/window-man/`, etc.

### Option 2: Download Individual Themes
1. Browse to the theme folder you want
2. Download the folder contents
3. Place in your `QuandaryControl/themes/` directory

### Option 3: Direct Download
Download the entire collection as a ZIP:
```bash
wget https://github.com/strykerx/quandarycontrol-themes/archive/refs/heads/main.zip
unzip main.zip -d themes/
```

## Available Themes

### Example Theme
**Path:** `example-theme/`
**Description:** Simple demonstration theme showing basic layout and component usage. Great starting point for creating your own themes.

**Features:**
- Clean, minimalist design
- All standard components included
- Well-documented code

---

### Modern Theme
**Path:** `modern-theme/`
**Description:** Contemporary interface with smooth animations and modern UI patterns.

**Features:**
- Card-based layout
- Responsive grid system
- Smooth transitions
- Custom JavaScript enhancements

---

### Windows 95 (Win95x)
**Path:** `win95x/`
**Description:** Nostalgic Windows 95-style interface with draggable windows and classic aesthetic.

**Features:**
- Draggable, resizable windows
- Classic Windows 95 styling
- Start menu and taskbar
- Custom JavaScript window management
- Perfect for retro-themed rooms

---

### Window Man
**Path:** `window-man/`
**Description:** Themed interface featuring a mysterious figure in a window with seasonal backgrounds.

**Features:**
- Atmospheric winter scene
- Custom graphics and assets
- Thematic storytelling elements

---

### Newsreel 1930s
**Path:** `newsreel-1930s/`
**Description:** Vintage 1930s newsreel aesthetic for period-themed escape rooms.

**Features:**
- Art Deco styling
- Period-appropriate typography
- Black and white color scheme
- Perfect for historical themes

---

### Insyn
**Path:** `insyn/`
**Description:** Custom theme with unique layout and styling.

**Features:**
- Custom component arrangement
- Unique visual design

---

## Using a Theme

1. **Install the theme** using one of the methods above
2. **Create or edit a room** in the Quandary Control admin panel
3. **Select the theme** from the theme dropdown
4. **Save the room** and the theme will be applied to the player interface

## Theme Structure

Each theme contains:
- `index.html` - Main theme template with component shortcodes
- `style.css` - Theme-specific CSS styles
- `theme-config.json` - Theme metadata and configuration
- `script.js` - Optional JavaScript for enhanced functionality
- `README.md` - Theme-specific documentation
- `assets/` - Optional folder for images, fonts, etc.

## Creating Your Own Theme

Want to create a custom theme? Here's how:

1. **Copy the example-theme** as a starting point:
   ```bash
   cp -r example-theme my-custom-theme
   ```

2. **Edit the files:**
   - Modify `index.html` for layout structure
   - Customize `style.css` for your design
   - Update `theme-config.json` with metadata
   - Add `script.js` if you need custom functionality

3. **Use component shortcodes** in your HTML:
   - `[timer]` - Game timer display
   - `[chat]` - Two-way chat interface
   - `[hints]` - Hint display system
   - `[variables]` - Room variables display
   - `[media]` - Media lightbox
   - `[room-info]` - Room information
   - `[game-state]` - Game state display

4. **Test your theme** by selecting it in a room

For detailed theme development documentation, see the [Theme Developer Guide](https://github.com/strykerx/QuandaryControl/blob/main/docs/theme-developer-guide.md).

## Contributing

We welcome community theme contributions! To submit your theme:

1. **Fork this repository**
2. **Create a new folder** for your theme
3. **Include all required files:**
   - index.html
   - style.css
   - theme-config.json
   - README.md (with description and screenshots)
4. **Submit a pull request** with:
   - Theme name and description
   - Screenshots or demo video
   - Any special requirements or features

### Theme Submission Guidelines

- Ensure all components work properly
- Include proper documentation
- Follow accessibility best practices
- Test on multiple screen sizes
- Include theme preview screenshots
- Respect copyright for any assets used

## License

Each theme may have its own license. Please check individual theme folders for specific licensing information.

The Quandary Control system itself is licensed under [LICENSE TYPE] - see the [main repository](https://github.com/strykerx/QuandaryControl) for details.

## Support

- **Documentation:** [Quandary Control Docs](https://github.com/strykerx/QuandaryControl)
- **Issues:** [Report a bug](https://github.com/strykerx/quandarycontrol-themes/issues)
- **Discussions:** [Community Forum](https://github.com/strykerx/quandarycontrol-themes/discussions)

## Credits

Themes are created by the Quandary Control community. Individual theme credits:
- **Example Theme** - Quandary Control Team
- **Modern Theme** - Quandary Control Team
- **Win95x** - Quandary Control Team
- **Window Man** - Quandary Control Team
- **Newsreel 1930s** - Quandary Control Team
- **Insyn** - Quandary Control Team

---

**Note:** Quandary Control ships with a basic `boilerplate` theme in the main repository. These community themes are optional enhancements to extend your design options.
