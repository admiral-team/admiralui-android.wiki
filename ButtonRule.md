# Design 

Complex user interface element which contains checkbox, title label and transparent button with text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/191619479-6432c3bc-e9f7-493f-8dc1-9be1aaf2d215.svg"/>

***

# Declaration

```
class ButtonRule @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver 
```

# Overview

Info Agreement View is complex ui element. It serves for presentation rule agree.

# Configure a Info Agreement View
Configuration checkbox text and text button.

```
<com.admiral.uikit.components.button.ButtonRule
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralRuleText="Я согласен с условиями договора"
    app:admiralTextAction="Открыть список документов" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
