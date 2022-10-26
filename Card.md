# Design

A view object with card image view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194769765-762859d6-6ac4-4fae-a033-b50f582f1413.svg"/>


# Declaration

```
class CardCellUnit @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : AppCompatImageView(context, attrs, defStyleAttr), CellUnit
```

# Overview

A view object with card image view.

# Configure a `ImageCardListView`:
```
<com.admiral.uikit.components.cell.unit.CardCellUnit
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralIcon="@drawable/test_ic_card_start" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).