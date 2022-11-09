# Design 

A horizontal control made of multiple segments with icons. 

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190435123-22a40519-1936-486d-86ac-d1b6bfe0627a.svg"/>


# Declaration

```
class IconTabs @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : CheckableGroup(context, attrs, defStyleAttr)
```

# Overview

The component is used to switch between two or three tabs. Each tab is a view with a circle button with image and text. Use IconTabs to provide closely related choices that affect an object, state, or view.

# Configure a `IconTab`

```
<com.admiral.uikit.components.tabs.IconTabs
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:checkedId="@+id/first">

    <com.admiral.uikit.components.tabs.IconTab
        android:id="@+id/first"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        app:admiralIcon="@drawable/admiral_ic_mobile_solid"
        app:admiralText="One/tabs_one" />

    <com.admiral.uikit.components.tabs.IconTab
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        app:admiralIcon="@drawable/admiral_ic_card_solid"
        app:admiralText="Two" />
</com.admiral.uikit.components.tabs.IconTabs>
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).