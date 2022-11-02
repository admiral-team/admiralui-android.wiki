# Design

A view for chat message with title time and status

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193514721-84935201-70a3-486f-9748-a16c92e05f95.svg"/>


# Declaration

```
class TextMessage @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

The component displays sent and received text messages.

# Configure a Chat Bubble view

```
<com.admiral.uikit.components.chat.TextMessage
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:admiralText="Hello"
    app:admiralTimeText="14:52" />
```
<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/195080885-7e79e47c-3d84-46df-979d-cc0d11bf4134.svg"/>

# Parameters
You can also set status of message (`NONE`, `LOAD`, `SENDING`, `SEND`, `READ`):

```
app:admiralMessageStatus="read"
```

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/195080384-b0fdfc07-24b6-4a45-afc5-251e38e4fc64.svg"/>

You can set is the message is incoming or outgoing:
```
app:admiralIsOutgoing="false"
```
<img width="180" alt="image" src="https://user-images.githubusercontent.com/20974161/199510668-f61ffa5a-f043-47c2-99e8-139448149a59.png">


If the message is the last in the list, you can set it as a parameter:
```
app:admiralIsLast="true"
```
<img width="185" alt="image" src="https://user-images.githubusercontent.com/20974161/199510763-e0ec600a-f43b-45d8-8d3b-4e91cdd235bb.png">


# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).