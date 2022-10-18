# Design 

A view contains TextView Admiral' Button with a ghost style.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193419311-f28048d2-126c-449f-8fbb-2ae54402f2fb.svg"/>

***

# Declaration

```
class ErrorView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : LinearLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

Error view serves for presenting important information about error.

# Configure a Error view
We can create ErrorView via xml or programmatically. It's not necessary to set all the text to the parameters. If a text is null, the view just will be hidden.

```
<com.admiral.uikit.components.errorscreen.ErrorView
    android:id="@+id/errorView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralButtonText="@string/pop_up_example_button"
    app:admiralTitleText="@string/lorem_ipsum" />
```

For setting action to the button you need to set it programmatically:
```
binding.errorView.button.setOnClickListener {
            navigationViewModel.close()
        }
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
