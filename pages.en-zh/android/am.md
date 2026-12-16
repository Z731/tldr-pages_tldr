# am

## English introduction

> Android activity manager.
> More information: <https://developer.android.com/studio/command-line/adb#am>.

## 中文介绍

> Android 活动管理器。
> 更多信息：<https://developer.android.com/studio/command-line/adb#am>.

## Command examples

- EN: Start a specific activity:

`am start -n {{com.android.settings/.Settings}}`

- 中文：启动一个指定的活动：

`am start -n {{com.android.settings/.Settings}}`

- EN: Start an activity and pass [d]ata to it:

`am start -a {{android.intent.action.VIEW}} -d {{tel:123}}`

- 中文：启动一个活动并将数据传递给它：

`am start -a {{android.intent.action.VIEW}} -d {{tel:123}}`

- EN: Start an activity matching a specific action and [c]ategory:

`am start -a {{android.intent.action.MAIN}} -c {{android.intent.category.HOME}}`

- 中文：启动与特定操作和类别匹配的活动：

`am start -a {{android.intent.action.MAIN}} -c {{android.intent.category.HOME}}`

- EN: Convert an intent to a URI:

`am to-uri -a {{android.intent.action.VIEW}} -d {{tel:123}}`

- 中文：将意图转换为 URI：

`am to-uri -a {{android.intent.action.VIEW}} -d {{tel:123}}`
