# Design 

A view that holds displays leading, trailing and center CellUnit views.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193783754-f4f8fd40-6bd4-4ffc-806f-e963fd4868d1.svg"/>

# Declaration

```
class BaseCell @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr)
```

# Overview

`BaseCell ` allows you to dynamically build cells by leading, center and trailing rules. 


# Live example

<img width = "420" height = "450" src="https://user-images.githubusercontent.com/100690555/193827718-d481ae24-134b-4075-88d5-63fecf74f8d8.png"/>


# Configure a `BaseCell` with center element:
```
<com.admiral.uikit.components.cell.BaseCell
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <com.admiral.uikit.components.cell.unit.TitleCellUnit
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:admiralCellUnitType="leadingText"
        app:admiralTitleText="@string/cell_title" />

</com.admiral.uikit.components.cell.BaseCell>
```

## Configure a `ListCell` with center and trailing elements:
```
<com.admiral.uikit.components.cell.BaseCell
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <com.admiral.uikit.components.cell.unit.TitleCellUnit
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:admiralCellUnitType="leadingText"
        app:admiralTitleText="@string/cell_title" />

    <com.admiral.uikit.components.cell.unit.IconCellUnit
        android:id="@+id/iconTrailing"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:admiralCellUnitType="trailing"
        app:admiralIcon="@drawable/admiral_ic_chevron_right_outline" />

</com.admiral.uikit.components.cell.BaseCell>
```

## Configure a `BaseCell` with leading, center and trailing elements:
```
<com.admiral.uikit.components.cell.BaseCell
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <com.admiral.uikit.components.cell.unit.TitleCellUnit
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:admiralCellUnitType="leadingText"
        app:admiralTitleText="@string/cell_title" />

    <com.admiral.uikit.components.cell.unit.IconCellUnit
        android:id="@+id/iconTrailing"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="@dimen/module_x2"
        app:admiralCellUnitType="trailing"
        app:admiralIcon="@drawable/admiral_ic_chevron_right_outline" />

    <com.admiral.uikit.components.cell.unit.SwitcherCellUnit
        android:id="@+id/swicherCellUnit"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:admiralCellUnitType="trailing" />

</com.admiral.uikit.components.cell.BaseCell>
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).