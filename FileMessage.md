# Design 

A view with progress indicator, title, status and file information.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193515043-ab3b2980-200b-4f7c-b605-fc2e1fa1ae4f.svg"/>


# Declaration

```
class FileMessage @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

The component that presents a view with loader for uploading and downloading tasks.

# Live example 

<img width = "400" height = "80" src="https://user-images.githubusercontent.com/100690555/195085572-df6db3f9-c656-4bf7-b98c-c224c5cd970a.gif"/>


# Configure an FileMessage 

To configure view at first you need to create it via xml:
```
<com.admiral.uikit.components.chat.file.FileMessage
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralMessageStatus="sending"
    app:admiralTimeText="14:52" />
```

Then you need to put ChatFileView programmatically:

```
binding.fileMessageOutgoing.addChatFileView(
    ChatFileView(requireContext()).apply {
        titleText = "File 2.pfd"
        subtitleText = "65.6 MB"
    }
)
```

# Parameters
You can also set status of message (`NONE`, `LOAD`, `SENDING`, `SEND`, `READ`):

```
app:admiralMessageStatus="read"
```

You can set is the message is incoming or outgoing:
```
app:admiralIsOutgoing="false"
```


If the message is the last in the list, you can set it as a parameter:
```
app:admiralIsLast="true"
```

You can set to ChatFileView loading status:
```
var isLoading: Boolean = false
```

You have also access to it's Spinner and Icon views:
```
val loadingSpinner = SpinnerLoading(context)

val iconBackgroundCellUnit = IconBackgroundCellUnit(context)
```

You can also set loader click listener:
```
ChatFileView(requireContext()).apply {
    setLoaderClickListener {
        print("on loader clicked")
    }
}
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).