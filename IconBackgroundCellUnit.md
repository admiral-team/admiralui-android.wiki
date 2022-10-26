# Design 

A view object with background and icon.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194769756-e1506b88-3913-4fc8-b8ef-734788dc1f6b.svg"/>


# Declaration

```
class IconBackgroundCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver, CellUnit
```

# Overview

A view object with background and an icon.

# Configure a `IconBackgroundCellUnit`:
```
<com.admiral.uikit.components.cell.unit.IconBackgroundCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralIcon="@drawable/admiral_ic_bonus_solid" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).