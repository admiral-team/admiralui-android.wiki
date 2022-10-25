# Design 

A view object with title.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193787501-48f7c28a-2060-4d02-b7a0-9ad7d47e7b5b.svg"/>


# Declaration

```
class TextCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : TextView(context, attrs, defStyleAttr), ThemeObserver, CellUnit
```

# Overview

This component allows you to set the text from the left, right and enter edge and you can also set text style.

# Configure a `TitleCellUnit`:
```
<com.admiral.uikit.components.cell.unit.TextCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="leadingText"
    app:admiralTextStyle="body1"
    app:admiralTitleText="@string/cell_title" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).