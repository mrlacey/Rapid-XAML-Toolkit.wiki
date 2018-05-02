# Automated Testing

The VSIX solution includes a test project that includes a number of automated tests. These tests are run on the server after a successful build. They should also be run (and ensure they pass) before committing any code.


# Manual Testing

Due to the level of integration with Visual Studio, the automated testing of some functionality is not practical. The following tests must be performed manually.

## General

- With no active profile, context menus should only show the link to the options page.

## Create View

- File is actually created.
- If file already exists, original is unchanged if choose not to overwrite.
- If file already exists, original is replaced if choose to overwrite.

## Copy to Clipboard

- Check copying a **class** actually adds to the clipboard.
- Check copying a **property** actually adds to the clipboard.
- Check copying a **selection** actually adds to the clipboard. 
- Check that failing to copy anything does not add anything to the clipboard.

## Send to Toolbox

- Check sending a **class** actually adds to the Toolbox.
- Check sending a **property** actually adds to the Toolbox.
- Check sending a **selection** actually adds to the Toolbox. 
- Check that failing to select anything valid does not add anything to the Toolbox.

## Set Datacontext

- XAML file: context menu entry not shown if nothing configured to add in the profile.
- XAML file: context menu entry not shown if datacontext is set.
- XAML file: context menu entry is shown if datacontext is not set.
- CodeBehind file: context menu entry not shown if nothing configured to add in the profile.
- CodeBehind file: context menu entry not shown if datacontext is set.
- CodeBehind file: context menu entry is shown if datacontext is not set in constructor.
- CodeBehind file: context menu entry is shown if datacontext is not set outside constructor.
- CodeBehind file: context menu entry is shown if datacontext is not set in and outside constructor.
- CodeBehind file: Can add just inside constructor.
- CodeBehind file: Can add just inside constructor and add the constructor if not there already.
- CodeBehind file: Can add just outside the constructor if file contains a constructor.
- CodeBehind file: Can add just outside the constructor if file doesn't contain a constructor.
- CodeBehind file: Can add inside and outside the constructor if file contains a constructor.
- CodeBehind file: Can add inside and outside the constructor if file doesn't contain a constructor.
