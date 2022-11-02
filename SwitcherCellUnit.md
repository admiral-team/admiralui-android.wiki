# Design 

A view object with SwitchCompat.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193810748-9f585618-dc9f-4bb9-9bca-3d93a2759d2c.svg"/>


# Declaration

```
class SwitcherCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : SwitchCompat(
    ContextThemeWrapper(context, R.style.Widget_AppCompat_CompoundButton_Switch),
    attrs,
    defStyleAttr
), ThemeObserver, CellUnit
```

# Overview

A cell with switch control at the right edge.

# Configure a `SwitchListView`:
```
<com.admiral.uikit.components.cell.unit.SwitcherCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="trailing" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).