# Design
Represents a standard bottom navigation bar for application. It is an implementation of [material design bottom navigation](https://material.google.com/components/bottom-navigation.html).

  <img width = "450" height = "150" src="https://user-images.githubusercontent.com/100690555/190435516-be1923e0-2327-4346-9f2d-b45fd8fee2da.svg"/>

# Code
```
    <com.admiral.uikit.components.navigation.BottomNavigation
        android:id="@+id/bottomNavigationView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:menu="@menu/bottom_navigation_menu" />
```

The @menu/bottom_navigation_menu resource should point to a file named bottom_navigation_menu.xml inside a menu resource directory:

```
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@+id/mainMenuHome"
        android:enabled="true"
        android:icon="@drawable/admiral_ic_star_solid"
        android:title="@string/main_menu_home"/>
    <item
        android:id="@+id/mainMenuInfo"
        android:enabled="true"
        android:icon="@drawable/admiral_ic_mobile_solid"
        android:title="@string/main_menu_info"/>
    <item
        android:id="@+id/mainMenuFeedback"
        android:enabled="true"
        android:icon="@drawable/admiral_ic_comment_solid"
        android:title="@string/main_menu_feedback"/>
    <item
        android:id="@+id/mainMenuSettings"
        android:enabled="true"
        android:icon="@drawable/admiral_ic_settings_solid"
        android:title="@string/main_menu_settings"/>
</menu>
```

Note:BottomNavigationView does not support more than 5 menu items.

In code:
```
 BottomNavigationView.OnNavigationItemSelectedListener { item ->
    when(item.itemId) {
        R.id.item1 -> {
            // Respond to navigation item 1 click
            true
        }
        R.id.item2 -> {
            // Respond to navigation item 2 click
            true
        }
        else -> false
    }
}
```

# Adding badges
Simply create Admiral Badge in your project and add it to the BottomNavigation via the function:
```
fun setBadge(position: Int, badge: Badge)
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
