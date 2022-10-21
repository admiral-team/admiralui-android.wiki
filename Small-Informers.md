# Design 

A view contains only text in bubble view with arrow.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/190225894-fd797635-8c75-412a-9558-885d01581738.svg"/>


# Declaration

```
class InformerSmall @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

Informer is a component that used to show additional information.

# Configure a Small Informer View

```
<com.admiral.uikit.components.informer.InformerSmall
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralInfoText="@string/informers_example_text"
    app:admiralInformerStyle="success"
    app:admiralPointerBias="0.8" />
```

***

Also you can set style background for the small informer. For example, if you want show information with error we recommend you to use admiral's error style.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193605740-3137eed1-6acd-4aed-bbc8-81ae1ba6c531.svg"/>

```
app:admiralInformerStyle="error"
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).