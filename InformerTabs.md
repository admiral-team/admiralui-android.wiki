# Design 

A horizontal tab layout with polygon and InformerTabContent.

<img width="413" alt="image" src="https://user-images.githubusercontent.com/20974161/200836354-24392c00-4fb1-4db0-87c3-022cda95532f.png">



# Declaration

```
class InformerTabLayout @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : LinearLayout(context, attrs, defStyleAttr)
```

# Overview

The component is used to switch between two or three tabs with a InformerTabContent information.

# Live example

<img width = "400" height = "150" src="https://user-images.githubusercontent.com/20974161/200836470-e3e81c85-b629-4bf9-8c45-145535db452c.mov"/>

# Configure a Informer Tab

```
<com.admiral.uikit.components.tabs.InformerTabLayout
    android:id="@+id/informerTabLayout"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralIsPolygonVisible="true">

    <com.admiral.uikit.components.tabs.InformerTabs
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:checkedId="@+id/firstTab">

        <com.admiral.uikit.components.tabs.InformerTab
            android:id="@+id/firstTab"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:admiralSubtitleText="Subtitle"
            app:admiralTitleText="Title" />

        <com.admiral.uikit.components.tabs.InformerTab
            android:id="@+id/two2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:admiralSubtitleText="Subtitle"
            app:admiralTitleText="Title" />

    </com.admiral.uikit.components.tabs.InformerTabs>

    <com.admiral.uikit.components.tabs.InformerTabContent
        android:id="@+id/informer"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:admiralIconDrawable="@drawable/admiral_ic_question_solid"
        app:admiralSubtitleText="Выгодный вариант для двухкомнатной квартиры или дачного дома"
        app:admiralSummText="до 1 500 000 ₽"
        app:admiralTitleText="то получу в страховом случае" />

</com.admiral.uikit.components.tabs.InformerTabLayout>
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).