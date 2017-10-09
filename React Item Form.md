The item form component queries the target list's default content type, in order to render the form fields based on the configuration.

### Configuration
* AttachmentField - Reference to the attachment's field component.
* FormFields - Reference to the form fields.
  _Note - This object fields can be accessed by: FormFields[internalFieldName]_
* Control Mode
  * Display - Displays the field value as a string.
  * Edit - Does not default the field value, based on the default value defined in SharePoint.
  * New - Defaults the field value, based on the default value defined in SharePoint.
* fields - An array of strings representing the internal field names to display in the form.
* name - The field's internal name.
* listName - The list name
* onRender - Optional event used to customize the form.
  _Note - The FormFields property must be set for the save method to work._
* save - Method to save the form field.
* showAttachments - Flag to display the item attachments.
* webUrl - Optional string representing the relative url of the site containing the list.

### Code Example
```
import * as React from "react";
import { ItemForm } from "gd-sprest-react";
import { PrimaryButton } from "office-ui-fabric-react";

class MyForm extends React.Component<null, null> {
    private _form:ItemForm = null;

    // Render the component
    render() {
        return (
            <div>
                <ItemForm
                    listName="Site Assets"
                    name="Title"
                    ref={form => { this._form = form; }}
                />
                <PrimaryButton
                    text="Save"
                    onClick={this.saveForm}
                />
            </div>
        )
    }

    // Method to save the form
    private saveForm = (ev: React.MouseEvent<HtmlButtonElement>) => {
        // Prevent postback
        ev.preventDefault();

        // Show a saving dialog
        SP.SOD.execute("sp.ui.dialog.js", "SP.UI.ModalDialog.showWaitScreenWithNoClose", "Saving the Item", "This dialog will close after the item is saved");

        // Save the form
        this._form.save().then(item => {
            // Close the save dialog
            SP.SOD.execute("sp.ui.dialog.js", "SP.UI.ModalDialog.commonDialogClose");
        });
    }
}
```