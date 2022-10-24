# Design 

Interface presentation view controller that will be presented using the PanModal transition. 

<img width = "450" height = "300" src="https://user-images.githubusercontent.com/8963238/194644711-144b1372-9139-47a9-9a5e-70b54f9bb484.svg"/>

***

# Declaration

```
class AdmiralBottomSheetDialog {
    class Builder(context: Context, private val isFullScreen: Boolean = false) {
    }
}
```

# Overview

Interface serves for presenting content in standard material bottom sheet fragment. Bottom sheets are surfaces containing supplementary content that are anchored to the bottom of the screen. For example, you can see work bottom sheet in Google maps.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195054493-20c3afe3-de7e-46ef-8c97-3892e60e34e0.gif"/>

# Configure a Bottom Sheet

```
val admiralBottomDialog = AdmiralBottomSheetDialog
    .Builder(requireContext())
    .setContent(R.layout.fmt_bottom_sheet_dialog)
    .apply()

val title: TextView = admiralBottomDialog.dialog.findViewById(R.id.title)
val btnReady: Button = admiralBottomDialog.dialog.findViewById(R.id.btn_ready)

btnReady.setOnClickListener {
    admiralBottomDialog.hide()
}

admiralBottomDialog.show()
```
# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
