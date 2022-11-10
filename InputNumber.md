# Design 

A object that displays an editable text area with incrementing or decrementing a value.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190223640-4b8c9c87-b603-4d51-a3fe-c7f8c3dca196.svg"/>


# Declaration

```
class InputNumber @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

An input field with the ability to enter numerical values ​​by pressing with a given step.

# Live example

<img width = "420" src="https://user-images.githubusercontent.com/100690555/194042275-45e552cd-429c-4b2d-a371-3c25d6ef1d5f.gif"/>

# Configure a `InputNumber `

```
<com.admiral.uikit.components.input.InputNumber
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralTextOptional="Optional label" />
```

# Parameters
There are 3 types of the InputNumber: `Oval`, `Rectangle` and `TextField`. To configure it simply add it to xml:
```
app:admiralinputType="rectangle"
```

You can also set is the width should me calculated due to the max and min values, or the view should change it's width due to the size of the text of the value.
```
var isAutoWidth: Boolean = true
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).