## Design 

An object that displays an alert message.

<img src="https://user-images.githubusercontent.com/100690555/193041605-940ad0ae-202b-4eec-8dcd-976b65211644.svg"/>

***

# Declaration

```
class AlertDialog {
    class Builder(context: Context)
}
    
```

# Overview

Use this class to configure alert dialogs with the message that you want to display and the actions from which to choose.

# Configure a `AlertView`

To configure put your xml layout into the builder. 

```
val dialog =
           AlertDialog.Builder(requireContext()).setContent(R.layout.admiral_view_pop_up_dialog).apply().dialog

       val showBtn: Button = dialog.findViewById(R.id.buttonAction)
       val cancelBtn: Button = dialog.findViewById(R.id.buttonAlternative)
       showBtn.text = "main button"
       cancelBtn.text = "cancel button"
       showBtn.setOnClickListener {
           dialog.hide()
       }
       dialog.show()
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).