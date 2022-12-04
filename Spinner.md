# Design 

A view that shows that a task is in progress.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/192468460-c1c4f63a-ac51-4a01-9871-b0f06bd84599.svg"/>


# Declaration

```
class Spinner @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ProgressBar(
    ContextThemeWrapper(context, R.style.Widget_AppCompat_ProgressBar),
    attrs,
    defStyleAttr
), ThemeObserver
```

# Overview

Circular progress indicator, which spins to indicate that the application is busy.

# Live example

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194039588-261cdbd7-39b0-4f9d-b5d7-f8c269b80d27.gif"/>

# Configure a `Spider`

```
<com.admiral.uikit.components.spinner.Spinner
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
