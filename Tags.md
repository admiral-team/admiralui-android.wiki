# Design

A view that marks and catalogs information to facilitate the search process.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/190429115-5bad62fa-ed9c-4f54-a939-0c51b3159944.svg"/>


# Declaration

```
class Tag @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = com.google.android.material.R.attr.chipStyle
) : Chip(
    ContextThemeWrapper(context, R.style.AdmiralThemeOverlay_Chip),
    attrs,
    defStyleAttr
), ThemeObserver
```

# Live example 

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194041037-77c5cb24-3dac-4ca0-81c4-a655d2bba1e8.gif"/>

# Overview

The Chips and Tags component groups allow users to quickly enter information, make selections, filter content, or trigger actions. A group of such components should be displayed sequentially, and the content of each component should be short with a clear call to action, which can be supported by an additional graphic element (icon) or emoji.

# Configure a Tag

```
<HorizontalScrollView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:clipToPadding="false"
    android:scrollbars="none">

    <com.admiral.uikit.components.chip.ChipGroup
        android:id="@+id/chips"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content">

        <com.admiral.uikit.components.chip.Chip
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:admiralText="@string/tags_chips_chip"
            app:chipIcon="@drawable/admiral_ic_car_solid"
            app:closeIconEnabled="true" />

        <com.admiral.uikit.components.chip.Chip
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:admiralText="@string/tags_chips_chip"
            app:closeIconEnabled="true" />

        <com.admiral.uikit.components.chip.Chip
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:admiralText="@string/tags_chips_icons"
            app:chipIcon="@drawable/admiral_ic_car_solid" />

        <com.admiral.uikit.components.chip.Chip
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:chipIcon="@drawable/admiral_ic_car_solid" />

        <com.admiral.uikit.components.tag.Tag
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:admiralText="@string/tags_chips_emoji" />

        <com.admiral.uikit.components.tag.Tag
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:admiralText="@string/tags_chips_flag"
            app:chipIcon="@drawable/test_ic_france" />

    </com.admiral.uikit.components.chip.ChipGroup>

</HorizontalScrollView>
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).