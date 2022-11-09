# Design 

The component that let users select a date, or a range of dates

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190436479-c5e0f4d8-0e49-497d-b51e-c42b40752b08.svg"/>


# Declaration

```
class VerticalCalendar @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : FrameLayout(context, attrs, defStyleAttr)
```

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194031722-2fb61b95-410b-403f-ae9a-9c97306d873e.gif"/>

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195098027-30366ed5-9692-4bcb-b433-5b8ca8db8ff5.gif"/>


# Overview

Use a calendar view to show users specific dates that have additional information (for example, scheduled events) using decorations that you customize. You can also use a calendar view for users to select one specific date, multiple dates, or no date. Calendar can be two types: vertical and horizontal. Vertical calendar contains month views and it scrollable vertical. Horizontal calendar is complex element, which contains header, week view and month view. Header contains arrows buttons for switching months and button with year for changing year.

# Configure a vertical calendar view

For configuration vertical calendar view need set type vertical in constructor, also set _CalendarDataSource_ and _CalendarDelegate_ delegates and after call method reload data.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194425604-8ec3ea63-2574-4e58-bbcc-cf20779c9e64.svg"/>

```
<com.admiral.uikit.components.calendar.vertical.VerticalCalendar
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

After you need to set CalendarState to it:

```
verticalCalendar.calendarState = MockCalendarState

val MockCalendarState = CalendarState(
    initialYearMonth = YearMonth.of(2021, 1),
    markedDays = listOf(
        LocalDate.of(2020, 1, 5),
        LocalDate.of(2020, 1, 6),
        LocalDate.of(2020, 1, 7)
    ),
    disabledDaysInfo = DisabledDaysInfo(
        disabledDays = listOf(
            LocalDate.of(2020, 1, 15),
            LocalDate.of(2020, 1, 16),
            LocalDate.of(2020, 1, 17)
        )
    ),
    selectionMode = SelectionMode.IntervalSelection
)
```

If you want set point by bottom in number of month, you need use property `markedDays`.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194426195-f26bc89d-0e0b-4083-9ebd-e944dd9d9e5f.svg"/>

```
val MockCalendarState = CalendarState(
    markedDays = listOf(
        LocalDate.of(2020, 1, 5),
        LocalDate.of(2020, 1, 6),
        LocalDate.of(2020, 1, 7)
    )
)
```

If you want to set from what date to make inactive dates, then use property `DisabledDaysInfo`. For example, you want that user can't select date in future.

```
val MockCalendarState = CalendarState(
    disabledDaysInfo = DisabledDaysInfo(
        isEnabledAfterCurrentDay = false
    )
)
```

# Handle date selection

```
val MockCalendarState = CalendarState(
     selection = Selection.IntervalSelection(
        LocalDate.of(2020, 1, 5),
        LocalDate.of(2020, 1, 7)
    )
)
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).