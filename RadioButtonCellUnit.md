# Design

A view object with radio control

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193810643-fe112954-9b39-4f84-b8c1-2ae0c11f94cf.svg"/>

# Declaration

```
class RadioButtonCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : AppCompatRadioButton(
    ContextThemeWrapper(context, R.style.Widget_AppCompat_CompoundButton_RadioButton),
    attrs,
    defStyleAttr
), ThemeObserver, CellUnit
```

# Overview

The cell with a radio button.

# Configure a `RadioButtonListView`:
```
<com.admiral.uikit.components.cell.unit.RadioButtonCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="trailing" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).