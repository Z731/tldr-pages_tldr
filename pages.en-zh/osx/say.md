# say

## English

> Converts text to speech.
> More information: <https://ss64.com/osx/say.html>.

- Say a phrase aloud:

`say "{{I like to ride my bike.}}"`

- Read a file aloud:

`say --input-file={{filename.txt}}`

- Say a phrase with a custom voice and speech rate:

`say --voice={{voice}} --rate={{words_per_minute}} "{{I'm sorry Dave, I can't let you do that.}}"`

- List the available voices (different voices speak in different languages):

`say --voice="?"`

- Say something in Polish:

`say --voice={{Zosia}} "{{Litwo, ojczyzno moja!}}"`

- Create an audio file of the spoken text:

`say --output-file={{filename.aiff}} "{{Here's to the Crazy Ones.}}"`

## 中文

> 将文本转换为语音。
> 更多信息：<https://ss64.com/osx/say.html>.

- 大声说出一个句子：

`say "{{你好，世界！}}"`

- 播放文本文件内容音频：

`say -f {{文件名.txt}}`

- 用自定义的语音和语音速率说出一个句子：

`say -v {{语音库名}} -r {{每分钟多少词}} "{{你好，我可以说中文.}}"`

- 列出可用的语音库：

`say --voice="?"`

- 创建文本的音频文件：

`say -o {{文件名.aiff}} "{{你好，请将录音内容输出到文件.}}"`
