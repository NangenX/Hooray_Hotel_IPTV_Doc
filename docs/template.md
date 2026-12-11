# Template Setting

> Introduction

![Template Menu](_images/template/template_1.png ':size=80%')

In `Template`, administrators can create and manage TV interface templates. Templates define the layout and style of the terminal home page and menus, allowing the hotel to customize the TV interface without modifying the APK. A template is edited with a visual editor, and the edited content is delivered to the terminal devices.

## Template List

> Introduction

![Template List](_images/template/template_2.png ':size=50%')

In `Template List`, administrators can view, create, edit, and delete templates.

### Enable / Disable a template

Only one template is active at a time. The active template is the one delivered to the TV boxes; the other templates stay in the list but are not used.

- `Apply` - in the template's `...` menu, press `Apply` to make this template active. The previously active template is deactivated automatically.
- `Disable` - shown only on the active template. It deactivates the template without deleting it; when no template is active, the TV boxes use their built-in interface.

The active template is marked with an `Applying...` label under its name.

Press `Add` button to open the template editor and create a new template. In the editor, enter a `Name` for the template and save — the `ID`, `Type` and `Version` are generated and managed by the system, so there is no separate form for them.


### Template Editor

![Template Editor](_images/template/template_4.png)

Click the `Edit` button on a template to open the visual template editor, where administrators can:

- Arrange components (e.g. menu entries, images, text) on the interface with drag & drop.
- Configure the properties of each component (position, size, color, content).
- Copy components to reuse them.
- Undo/redo editing operations.
- Save the template and publish it to the terminal devices.

## Template Resource

> Introduction

![Template Resource](_images/template/template_5.png ':size=80%')

In `Template Resource`, administrators manage the resources (images, etc.) used by the templates. Resources are uploaded once and can be referenced by multiple templates.

Press `Add` button to upload a new template resource.

![Template Resource - Add](_images/template/template_6.png ':size=80%')

<font color="red">**Name**</font>: In `Name`, enter the name used to identify this resource.

<font color="red">**Type**</font>: In `Type`, select the type of the resource.

<font color="red">**Image**</font>: In `Image`, upload the resource file. The uploaded file will be stored on the server and referenced by templates through its path.
