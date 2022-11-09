# Design 

A view that display two movable circles that slide in over the slider. There are also two textfields for inputing values by keyboard.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194554063-41bff33c-611a-4211-9003-6e3fec9c92a3.svg"/> 


# Declaration

```
class DoubleSlider @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

Component present a view with lower and upper thumb image with line of progress. You can also control the maximum and minimum values of DoubleSlider.

# Live example

<img width = "400" height = "50" src="https://user-images.githubusercontent.com/100690555/195093403-31e796d0-279c-42ef-803d-73ea9493ea50.gif"/> 

# Configure a `DoubleSlider`

```
<com.admiral.uikit.components.textfield.DoubleSlider
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralTextAdditional="@string/text_fields_example_slider_additional"
    app:admiralTextOptional="@string/text_fields_slider_optional_label" />
```

# Tracking slider value changes

```
var valueFrom: Float = 0f
var valueTo: Float = 0f

var values: List<Float>
    set(value) {
        binding.rangeSlider.values = value
    }
    get() = binding.rangeSlider.values

var onChangeListener: OnValueChangeListener? = null
    set(value) {
        field = value
        invalidateListener()
    }
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).