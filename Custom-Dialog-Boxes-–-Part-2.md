
---

**Overview**

In Part 1, we explored the basics of creating custom dialog boxes in Dynamics 365 by editing the `customizations.xml` file. In this installment, we delve deeper into advanced features, including:

- Passing parameters into dialogs  
- Adding multiple pages (tabs)  
- Implementing event handlers for dynamic behavior  

---

**Passing Parameters into Dialogs**

To pass data into your custom dialog, define parameters within the `<formparameters>` section of your form XML:

```xml
<form>
  <formparameters>
    <querystringparameter name="id_ID" type="SafeString" />
    <querystringparameter name="id_Type" type="Integer" />
  </formparameters>
  ...
</form>
```

Notes:

- Valid `type` values include: Boolean, DateTime, Double, EntityType, Integer, Long, PositiveInteger, SafeString, UniqueId, and UnsignedInt.  
- Parameter names must begin with `id_` to pass solution import validation.  

To open the dialog and pass parameters using JavaScript:

```javascript
var options = {
  dialogName: 'custom',
  position: 1
};

var data = {
  id_ID: '00000000-0000-0000-0000-000000000000',
  id_Type: 1
};

Xrm.Navigation.openDialog("CustomDialog", options, data);
```

---

**Adding Multiple Pages (Tabs)**

You can create multi-page dialogs by defining multiple `<tab>` elements within your form XML:

```xml
<tabs>
  <tab id="{GUID1}" verticallayout="true" name="Tab1">
    <tabfooter id="{GUID2}">
      ...
    </tabfooter>
    <columns>
      ...
    </columns>
  </tab>
  <tab id="{GUID3}" verticallayout="true" name="Tab2">
    <tabfooter id="{GUID4}">
      ...
    </tabfooter>
    <columns>
      ...
    </columns>
  </tab>
</tabs>
```

To navigate between tabs, implement buttons with `onclick` event handlers that switch the visible tab.

---

**Implementing Event Handlers**

Event handlers enhance interactivity within your dialog. You can define them under the `<events>` node in your form XML.

Example: OnLoad Event Handler

To utilize passed parameters upon loading the dialog:

```javascript
function onLoad(executionContext) {
  var formContext = executionContext.getFormContext();
  var id = formContext.getAttribute("id_ID").getValue();
  var type = formContext.getAttribute("id_Type").getValue();
  // Implement your logic here
}
```

Attach this function to the form's `OnLoad` event within the form XML.

Example: OnClick Event Handler

To navigate to the next tab upon button click:

```javascript
function goToNextTab(executionContext) {
  var formContext = executionContext.getFormContext();
  formContext.ui.tabs.get("Tab2").setFocus();
}
```

Bind this function to the button's `OnClick` event.

---

**Testing Your Dialog**

1. Import your solution into Dynamics 365.  
2. Publish all customizations.  
3. Open a Unified Interface app.  
4. Use the browser's developer console to execute the `Xrm.Navigation.openDialog` function as shown above.  

You should see your custom dialog open, and interactions like navigating between tabs should function as implemented.

---

**Important Considerations**

- This approach involves unsupported customizations. Use it cautiously and avoid deploying in production environments.  
- Ensure parameter names start with `id_` to pass solution import validation.  
- Thoroughly test your custom dialogs in a development environment before considering broader deployment.

---
