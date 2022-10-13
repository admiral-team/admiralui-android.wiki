## class 

A view object for present action bar.

<img src="https://user-images.githubusercontent.com/100690555/192498611-60f8336b-38ac-4825-85bd-d0f495f9a0d4.svg"/>

***

# Declaration

```
lass ActionBar @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : LinearLayout(context, attrs, defStyleAttr), ThemeObserver 
```

# Overview

Swipe action can be displayed when an row on a table view swiped. The action can be displayed right and can be displayed with a custom tint color and a system image. You create a `ActionBarView` by providing an `actions` and `style`

There is two available styles for ActionBarView:

**Action Bar - Default:**


<img src="https://user-images.githubusercontent.com/100690555/192498611-60f8336b-38ac-4825-85bd-d0f495f9a0d4.svg"/>

**Action Bar - Secondary**

<img src="https://user-images.githubusercontent.com/100690555/192498920-4f05ab43-2f4c-481b-889a-6c5900de7a2f.svg"/>

# Configure a `ActionBarView` - Default

For configuration ActionBar Default you must create ActionItemBarAction for presenting in Action bar. After you can configure Action bar with passed actions and `.default` style.

```
 <com.admiral.uikit.components.actionbar.ActionBar
                android:id="@+id/actionBar"
                android:layout_width="wrap_content"
                android:layout_height="match_parent" />
```

And in the code you need to initialize items:
```
with(binding.actionBar) {
           initDefaultViews()
           // setting click listener to the first item.
           dots.setOnClickListener {
               showToast(getString(R.string.actionbar_more_clicked))
           }
       }
```

You can also put your custom items to the view:
```
    fun addItem(@DrawableRes icon: Int, onClickListener: OnClickListener? = null): ImageView {
        val view = ImageView(context).apply {
            background = drawable(R.drawable.admiral_bg_round_clickable)
                ?.colored(ThemeManager.theme.palette.backgroundBasic)

            setImageDrawable(drawable(icon))

            val padding = pixels(R.dimen.module_x1)
            setPadding(padding, padding, padding, padding)

            isClickable = true
            isFocusable = true

            setOnClickListener(onClickListener)
        }

        addView(view)
        return view
    }
```
# Configure a `ActionBarView` - Secondary

For configuration ActionBar Secondary you must create ActionItemBarAction for presenting in Action bar. After you can configure Action bar with passed actions and `.secondary` style.

```
let actions = [
   ActionItemBarAction(
     image: Image(uiImage: Asset.ActionBar.union.image),
     imageStyle: .success,
     style: .secondary,
     text: "Text",
     handler: {}
   ),
   ActionItemBarAction(
     image: Image(uiImage: Asset.ActionBar.shape.image),
     imageStyle: .attention,
     style: .secondary,
     text: "Text",
     handler: {}
   )
]
ActionBarView(actions: actions, style: .secondary)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).