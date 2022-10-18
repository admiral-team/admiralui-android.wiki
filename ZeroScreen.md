# Design 

The component is used to attract the user's attention as a message. A view contains image, title text, subtitle text and button.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193419350-86446bc7-6948-4d56-b224-980d026b4373.svg"/>


# Declaration

```
class ZeroScreen @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : LinearLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

Zero screen view serves in case when there is no information. For example, user choices filter parameters. If the result of filtering is empty you can show this screen.

# Configure a `ZeroScreenView `

For configuration to zero screen view, you need set image, title, subtitle and text for the button. If you don't pass information to some view, it will be hidden.
```
    <com.admiral.uikit.components.zeroscreen.ZeroScreen
        android:id="@+id/zeroScreen"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginTop="@dimen/module_x23"
        android:layout_marginBottom="@dimen/module_x9"
        app:admiralButtonText="@string/pop_up_example_button"
        app:admiralIcon="@drawable/admiral_ic_check_solid"
        app:admiralSubtitleText="@string/lorem_ipsum"
        app:admiralTitleText="@string/pop_up_example_title"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/toolbar" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).