# Icon 

A view object with image view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194769746-52d296c6-518a-4d2f-813e-882e78815e1e.svg"/>


# Declaration

```
class IconCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), CellUnit
```

# Overview

The cell with icon with a Drawable type.

# Configure a `IconCellUnit`:
```
<com.admiral.uikit.components.cell.unit.IconCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="trailing"
    app:admiralIcon="@drawable/admiral_ic_chevron_right_outline" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).