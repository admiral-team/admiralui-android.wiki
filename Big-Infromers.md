# Design 

A view contains title label, description label and link button.

<img src="https://user-images.githubusercontent.com/100690555/193048381-1d44d9dd-3d47-4921-bbd8-a9bb0b44f7d1.svg"/>

***

# Declaration

```
class InformerBig @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

Informer is a component that used to show some information.

# Configure a Big Informer View
For configuration a big informer view need to set title text, description text and text for link button.

```
<com.admiral.uikit.components.informer.InformerBig
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralHeadlineText="@string/informers_example_headline"
    app:admiralInfoText="@string/informers_example_info"
    app:admiralInformerStyle="attention"
    app:admiralLinkText="@string/informers_example_link"
    app:admiralPointerBias="0.9" />
```

Also you can set style background for big informer. For example, if you want show information with error we recommend to use admiral's error style.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193602796-b09448bc-82b7-44a4-94c4-37756c052c60.svg"/>

```
`app:admiralInformerStyle="error"`
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).