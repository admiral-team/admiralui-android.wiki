# Design

An object that display any tabular data. It can be used for currency attachment.

<img width = "400" height = "400" src="https://user-images.githubusercontent.com/100690555/194095198-d30b8825-b448-4b55-bc47-5f33b652dfbb.svg"/> 


# Declaration

```
class CurrencyCell @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

The component is mainly used to display exchange rates, but it can also be used to display any tabular data.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194097673-5792e9d2-0e17-44fc-a082-a118ecf3b6b7.gif"/> 

# Configure a Currency View

```
<com.admiral.uikit.components.currency.CurrencyCell
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralBuyText="68,65"
    app:admiralCurrencyDrawable="@drawable/ic_flag_united_states_of_america"
    app:admiralCurrencyText="USD"
    app:admiralSellText="67,88" />
```

You can also configure a CurrencyCell with image and static icons of two types - up and down

```
<com.admiral.uikit.components.currency.CurrencyCell
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralBuyIconType="up"
    app:admiralSellIconType="down" />
```

Configure a CurrencyCell with custom image

```
<com.admiral.uikit.components.currency.CurrencyCell
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralCurrencyDrawable="@drawable/ic_flag_european_union"
    app:admiralBuyDrawable="@drawable/admiral_ic_arrow_up_one_solid"
    app:admiralSellDrawable="@drawable/admiral_ic_arrow_down_one_solid" />
```


You can also create header CurrencyCell:
```
<com.admiral.uikit.components.currency.CurrencyCell
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralBuyText="Купить"
    app:admiralCurrencyText="Валюта"
    app:admiralIsHeader="true"
    app:admiralSellText="Продать" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).