# Design 

The appearance and behavior of a toggle.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/191910261-8cbfcfd7-4d00-46e6-998d-44516ab3d274.svg"/>


# Declaration

```
class CheckBox @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : MaterialCheckBox(
    ContextThemeWrapper(context, android.R.style.Widget_Material_CompoundButton_CheckBox),
    attrs, defStyleAttr
), ThemeObserver
```

# Overview

Checkboxes allow the user to select one or more options from a set. Typically, you should present each checkbox option in a vertical list.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195088998-ec926208-473e-460d-be89-d802b47a1ed1.gif"/>

# Configure a CheckBox

```
<com.admiral.uikit.components.checkbox.CheckBox
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" 
    android:text="Check box" 
    app:admiralIsError="true" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
