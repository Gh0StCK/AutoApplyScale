Tell me thanks. 😊
<p><a href="https://github.com/sponsors/Gh0StCK"><img src="https://raw.githubusercontent.com/Gh0StCK/SimpleTabs/2f9604617e55f92054c161cd3006f90080cd0a44/.github/sponsor-button.svg" alt="Sponsor on GitHub" width="182" height="42"></a></p>

This Blender addon automatically applies scale to objects after resizing and confirming with the left mouse button.

### Functionality:
✔ Automatically applies scale after transformation.  
✔ Works in real-time (modal operator).  
✔ Toggle option available via a checkbox in the FastTools sidebar panel.  
✔ Restores the selection even when Blender rejects the scale operation.  

### How It Works:
- The addon is enabled by default when Blender starts.  
- After scaling an object and confirming (LMB):  
  - It checks if the scale has changed.  
  - If so, it automatically applies the transformation (Apply Scale).  
- The auto-apply feature can be toggled on/off in the **FastTools** panel in the **3D View**.  

### Location:  
🔹 **View 3D > Sidebar > FastTools > Auto Apply Scale**  

This addon is especially useful for modeling workflows, eliminating the need to manually press **Ctrl + A → Scale** after each transformation. 🚀

---------------------------------------------------------

Update 11.04.2026

-Minor fixes to the logic.

## Installation from source (1.6.2)

Use Blender 4.3.2 or newer for the extension package. From the repository root, build the ZIP with `blender --command extension build`. The archive must contain `blender_manifest.toml` and `__init__.py` at its root. Choose **Install from Disk** in Blender's preferences. Disable the legacy copy before enabling the extension.

## License

[GNU GPL v3.0 or later](https://www.gnu.org/licenses/gpl-3.0.html) (`GPL-3.0-or-later`).

Check the version inside the package before installing. [Release archives](https://github.com/Gh0StCK/AutoApplyScale/releases) may contain an earlier version than this branch.
