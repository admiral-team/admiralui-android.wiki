# Design 

A view with dots element for secure pin code entry

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190223308-7f000a2c-d23e-4f5d-9ec9-b01a618ebbb9.svg"/> 


# Declaration

```
class PinCodeView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : LinearLayout(context, attrs, defStyleAttr)
```

# Overview

It represents a set of indicator dots. Pin code input field with the ability to enter from 2 to 8 values. It is possible to switch the state and number of values ​​of each input through variants.

# Live example 

<img width = "420" src="https://user-images.githubusercontent.com/100690555/194074927-088cc615-0fe1-4ff2-ab63-669311abd477.gif"/>


# Configure a `PinCodeKeyboard`
```
<com.admiral.uikit.components.pincode.PinCodeView
    android:id="@+id/pinCodeView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralDotCount="6" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).