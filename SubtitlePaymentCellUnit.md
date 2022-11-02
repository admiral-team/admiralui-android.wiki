# Design 

A view object with subtitle text and image view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193810893-21a24b2b-a756-4198-81f0-e7b72b017e7d.svg"/>


# Declaration

```
class SubtitlePaymentCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver, CellUnit
```

# Overview

A cell with subtitle text and image view.

# Configure a `SubtitlePaymentCellUnit`:
```
<com.admiral.uikit.components.cell.unit.SubtitlePaymentCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralCellUnitType="trailing"
    app:admiralIcon="@drawable/test_ic_mir"
    app:admiralSubtitleText="Subtitle" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).