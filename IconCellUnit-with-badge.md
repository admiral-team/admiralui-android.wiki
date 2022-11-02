# Icon 

A view object with image view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193809649-af50acec-6a46-4494-9806-031ef56200ac.svg"/>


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
    android:id="@+id/sliderTabIcon"  
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="trailing"
    app:admiralIcon="@drawable/admiral_ic_chevron_right_outline" />
```
Then you need to configure a badge in your activity or fragment:
```
binding.sliderTabIcon.badge.text = "5"
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).