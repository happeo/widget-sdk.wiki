The Happeo UI Kit can be accessed through the `sdk.uikit` object. The reason why we exposed components through this object, is so that we can give you the possibility to use some non-public-uikit components.

### Currenlty we support the following

`<sdk.uikit.ProviderWrapper />` = Wrapper for language and redux provider

This component is used in parallell with the `<sdk.uikit.RichTextEditor />`. It provides translations and storage for the child components.

`<sdk.uikit.RichTextEditor />` = Rich text editor

**Requires `<sdk.uikit.ProviderWrapper />` as a parent component**

Note that the editor is a very complex component that requires some knowledge on how it works. But here are the most important things to know:

- When adding callback functions, the editor will provide `this`, but you need to use a named function. So no `const dada = () => {}`, but `function onContentChanged() {}`.
- The callback function may, in some cases, create a re-rendering of the component. So be mindful of this when developing. Re-rendering will cause annoying caret jumping and clear the undo history.
- When you want the content of the editor, call `this.el.getContent();`.
- If you want to clear the editor, call `this.el.clearContent();`.
- If you need to access the editor before you get it through a callback. Attach a ref to the parent node and find it via `editorParent.current.querySelector(".fr-element")`.
- Focusing on editor can be done with `editor.setFocus()`. Note that the init takes a couple of milliseconds.
- Full list of methods can be found at [Froala editor's website](https://froala.com/wysiwyg-editor/docs/methods/).

**Props:**

| Props                       | Type     | Description                                                                                                                                                   |
| --------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| content                     | string   | Content of the widget.                                                                                                                                        |
| type                        | string   | Editor type, creates different user experience for the editor. Supported values are "inline", "comment", "post", "article", "bare", "banner", "full", "hero". |
| showMentionPicker           | bool     | Shows mention picker                                                                                                                                          |
| showEmojiPicker             | bool     | Shows emoji picker                                                                                                                                            |
| showHashtagPicker           | bool     | Shows hashtag picker                                                                                                                                          |
| channelId                   | string   | If given, the mention picker will be targeted to this channel's members                                                                                       |
| maxNumberOfHashtags         | number   | Maximum allowed number of hashtags                                                                                                                            |
| opts                        | object   | Froala editor configurations. See Froala WYSIWYG editor v3 configurations.                                                                                    |
| hashtagAddedCallback        | function | Callback on hashtag added                                                                                                                                     |
| onFocused                   | function | Callback on focus event                                                                                                                                       |
| onBlurred                   | function | Callback on blur event                                                                                                                                        |
| onContentChanged            | function | Callback on content change event                                                                                                                              |
| onVideoInserted             | function | Callback on video inserted event                                                                                                                              |
| onImageUploaded             | function | Callback on image uploaded event                                                                                                                              |
| onImageInserted             | function | Callback on image inserted event                                                                                                                              |
| onImageRemoved              | function | Callback on image removed event                                                                                                                               |
| onCmdEnterShortcutTriggered | function | Callback on pressing cmd/ctrl+enter                                                                                                                           |
