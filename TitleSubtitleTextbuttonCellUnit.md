# Design

A view object with title, more label, detaile label and message view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193787884-128e7623-a1d5-4f58-ac84-d792ab4697d7.svg"/>


# Declaration

```
class TitleSubtitleTextbuttonCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver, CellUnit
```

# Overview

The component belongs to the group of leading elements.

# Configure a `TitleSubtitleTextbuttonCellUnit`:
```
<com.admiral.uikit.components.cell.unit.TitleSubtitleTextbuttonCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralButtonText="Button"
    app:admiralCellUnitType="leadingText"
    app:admiralPercentText="Percent"
    app:admiralSubtitleSecondText="Subtitle 2"
    app:admiralSubtitleText="Subtitle"
    app:admiralTitleText="Title" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).