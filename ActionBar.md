## class 

A view object for presenting an action bar.

<img src="https://user-images.githubusercontent.com/100690555/192498611-60f8336b-38ac-4825-85bd-d0f495f9a0d4.svg"/>

***

# Declaration

```
class ActionBar @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : LinearLayout(context, attrs, defStyleAttr), ThemeObserver 
```

# Overview

For swiping effect it must be placed under the view with will be animated. Swipe action can be set by the `ActionBarOnSwipeTouchListener`:
```
binding.titleCell.setOnTouchListener(
           object : ActionBarOnSwipeTouchListener(binding.titleCell, binding.actionBar) {}
       )
```

There are two available styles for the ActionBarView:

**Action Bar - Default:**


<img src="https://user-images.githubusercontent.com/100690555/192498611-60f8336b-38ac-4825-85bd-d0f495f9a0d4.svg"/>

**Action Bar - Secondary**

<img src="https://user-images.githubusercontent.com/100690555/192498920-4f05ab43-2f4c-481b-889a-6c5900de7a2f.svg"/>

# Configure an `ActionBar` - Default

For configuration ActionBar Default you must create ActionBar via xml or programmatically.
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
fun addItem(@DrawableRes icon: Int, onClickListener: OnClickListener? = null): ImageView 
```
# Configure a `ActionBar` - Secondary

For configuration ActionBar Default you must create com.admiral.uikit.components.actionbar.ActionBarSecondary via xml or programmatically.

```
    <com.admiral.uikit.components.actionbar.ActionBarSecondary
                android:id="@+id/actionBar2"
                android:layout_width="wrap_content"
                android:layout_height="match_parent"
                android:layout_gravity="end|center_vertical"
                android:gravity="center_vertical" />
```
And in the code you need to initialize items:
```
addAction(
               icon = R.drawable.admiral_ic_email_outline,
               description = getString(R.string.actionbar_email),
               backgroundColorNormalEnabledPalette = ColorPaletteEnum.ELEMENT_ACCENT,
               backgroundColorPressedPalette = ColorPaletteEnum.ELEMENT_ACCENT_PRESSED,
               descriptionColorNormalEnabledPalette = ColorPaletteEnum.TEXT_STATIC_WHITE,
               descriptionColorPressedPalette = ColorPaletteEnum.TEXT_STATIC_WHITE
           ) {
               showToast(getString(R.string.actionbar_email_clicked))
           }
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).