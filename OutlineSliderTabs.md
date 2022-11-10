# Design 

An object that consists of multiple segments, each segment functioning as a discrete text button.

<img width = "400" height = "350" src="https://user-images.githubusercontent.com/100690555/190435347-da5f51f9-b24e-4600-bd01-ad75952faa90.svg"/>


# Declaration

```
class OutlineSliderTabs @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : CheckableGroup(context, attrs, defStyleAttr)
```

# Overview

The component is a replacement of the tab layout. The tabs of the view consists of the text inside and outline circle.

# Live example

<img width = "420" src="https://user-images.githubusercontent.com/100690555/195105346-3fbd8a03-283b-4b9a-94fd-8bf0c8ddc97c.gif"/>

# Configure a Outline Slider Tab

```
<com.admiral.uikit.components.tabs.OutlineSliderTabs
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginTop="@dimen/module_x4"
    app:checkedId="@+id/one">

    <com.admiral.uikit.components.tabs.OutlineSliderTab
        android:id="@+id/one"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="One" />

    <com.admiral.uikit.components.tabs.OutlineSliderTab
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Two" />

</com.admiral.uikit.components.tabs.OutlineSliderTabs>
```

To set a Badge to the Tab just simply add to your xml
```

<com.admiral.uikit.components.tabs.OutlineSliderTab
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Three"
    app:admiralIsBadgeEnabled="false"
    app:admiralIsBadgeVisible="true"
    app:admiralUnderlinePadding="2dp" />
```

If you want to make your tabs scrollable just wrap your OutlineSliderTabs into HorizontalScrollView.

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
