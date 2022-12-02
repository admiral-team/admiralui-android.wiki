# Design

An object that displays an editable text area and slider.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190215775-70b2327e-94bf-4de1-a955-486561e9e8a8.svg"/>  

# Declaration

```
class Slider @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

An input field with a slider allows you to select a value from the indicated range by swiping or using manual input.
Any text value (rubles, dollars, days, years, etc.) can be added to the range. In this case, the value is substituted only in the input field. The Input Range element can be used independently of the input field. Change the position of the slider: In the layers, select Change kerning, then in the text options change the Letter Spacing (Kerning) parameter

# Live example

<img width = "420" height = "720" src="https://user-images.githubusercontent.com/100690555/194521277-8d0b1e9e-777f-40f2-921f-f3ecce458726.gif"/> 

# Configure a `Slider `

This example show how set text for input text, text for placeholder and text for helper text label.

```
<com.admiral.uikit.components.textfield.Slider
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralIcon="@drawable/admiral_ic_info_outline"
    app:admiralLeftText="100"
    app:admiralRightText="10 000"
    app:admiralTextAdditional="Additional text"
    app:admiralTextOptional="Optional label" />
```

Text field may be in four state.

# Default

The normal state of the field in which the user can edit textfield

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194291896-fd4e8316-1f29-4977-a5e5-8b03ce39bcba.svg"/>

```
slider.apply {
    isError = false
    isEnabled = true
}
```

# Error

The error state is useful to show the user an error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194293014-8c9151a4-f5ca-4765-baef-55212fa514a3.svg"/>

```
slider.apply {
    isError = true
    isEnabled = true
}
```

# Disabled

The disabled state disable user input and hide input text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194293242-61ef667b-788e-4732-9ae3-3b0f7857949f.svg"/>

```
slider.apply {
    isError = false
    isEnabled = false
}
```

# Configure right view

You have an option to set a click listener to the icon placed at the right edge of the view.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194291896-fd4e8316-1f29-4977-a5e5-8b03ce39bcba.svg"/>

```
fun setOnIconClickListener(onClickListener: OnClickListener) {
    binding.iconImageView.setOnClickListener(onClickListener)
}
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).