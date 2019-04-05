List of manual checks for verifying a VSIX before release.

- Right-click on a VM in Solution Explorer. The RXT context menu should be included and correctly named.
- Right-click on a VM in Solution Explorer. The RXT context menu should only include "First set an active profile."
- Right-click in XAML designer. The RXT context menu should only include "First set an active profile."
- Right-click in a code-behind file. The RXT context menu should only include "First set an active profile."
- Click on "First set an active profile." Options menu should be opened and default profiles populated.
- Export a profile. Should create the file on disk.
- Import the exported profile. Should load the duplicate profile.
- Edit the exported profile so that it is not valid JSON. Try and import the corrupt file. Should get an appropriate error message.
- Edit a profile. Check that code highlighting is applied to appropriate fields.
- Set a profile as active.
- Open any ViewModel file. Highlight some properties and select "Copy to Clipboard" from the context menu. Press Ctrl+V to confirm what was added to the clipboard.
- Open the Toolbox (Ctrl+W, X). Right click on the class name of a VM and select "Send to Toolbox." Toolbox entry should be created for that class.
- Open a XAML window. Drag a VM file from the Solution Explorer onto the XAML window and appropriate elements should be added to the editor.