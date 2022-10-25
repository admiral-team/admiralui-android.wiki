# Design

A view object that allows to create cell with subtitle and title.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193790036-3ba88cb5-668b-4d65-abb0-f5431e88f50c.svg"/>


# Declaration

```
class SubtitleTitleCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver, CellUnit
```

# Overview

This component allows you to set the title and subtitle.

# Configure a `SubtitleTitleCellUnit`:
```
<com.admiral.uikit.components.cell.unit.SubtitleTitleCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="leadingText"
    app:admiralSubtitleText="subtitle text"
    app:admiralTitleText="title text" />
```

# Configure multiple lines:
```
    app:admiralTitleMaxLines="10"
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).