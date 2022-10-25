# Design

A view object that allows to create cell with title and subtitle.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193789715-90676aed-6c8d-4c30-a487-b332247fc29c.svg"/>


# Declaration

```
class TitleSubtitleCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver, CellUnit
```

# Overview

This component allows you to set the title and subtitle with line limit.

# Configure a `TitleSubtitleCellUnit`:
```
<com.admiral.uikit.components.cell.unit.TitleSubtitleCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="leadingText"
    app:admiralSubtitleText="subtitle text"
    app:admiralTitleText="title text" />
```

# Configure a `TitleSubtitleListView` with multiple lines:
```
    app:admiralTitleMaxLines="10"
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).