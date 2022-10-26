# Design 

A view object with background view and text view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194769776-4b278143-fddb-4927-af4e-8cbcf94d6e66.svg"/>


# Declaration

```
class LabelCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), CellUnit
```

# Overview

A view object with a background view and a text.

# Configure an `TextLabelCellUnit`:
```
<com.admiral.uikit.components.cell.unit.TextLabelCellUnit
    android:layout_width="44dp"
    android:layout_height="44dp"
    app:admiralText="IN" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).