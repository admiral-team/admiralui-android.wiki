# Design

The component that shows a quantitative value, usually complements other components, for example, to show the number of alerts in the Bottom navigation or Toolbar section

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193579271-0c8fc071-f639-4525-987a-a49cc16681c0.svg"/>


# Declaration

```
class Badge @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : AppCompatTextView(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

Badge is a component that usually complements other components and shows quantitative scores. For example, a tabs component can show the number of items in a bookmark. Or show the number of notifications in the notification panel.

# Configure a `BadgeView`

For configuration badge view need set text.
```
<com.admiral.uikit.components.badge.Badge
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />
```

***

Also you can set style for background presentation and size. For example, if you want show badge with error, we recommend use style error.

```
var badge: Badge = Badge(context).apply {
    badgeSize = BadgeSize.NORMAL
    badgeType = BadgeType.ERROR
}
```

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/8963238/193580412-3ec386e7-0488-439f-bd53-e7df94d9493e.svg"/>

***


Also you can your custom colors of the view via parameters  `var borderColor: Int?`, `var badgeColorDisabled: Int?`, `var badgeColorNormal: Int?` and `var textColor: Int?`


# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).