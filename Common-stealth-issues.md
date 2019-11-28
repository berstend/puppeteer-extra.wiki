## Viewport: Inner and outer width/height inconsistency

Problem:

![](https://user-images.githubusercontent.com/58262513/69797794-9fcb6c00-11d0-11ea-90fd-3907c8778aa9.PNG)

If you you modify the viewport (e.g. `page.setViewport({ width: 1920, height: 1080 })`) you need to launch puppeteer with `defaultViewport: null`.

Example:
```js
const browser = await puppeteer.launch({ defaultViewport: null })
```

Reason:
> Puppeteer emulates viewport by default, so window resizing doesn't affect viewport.

Also:
> I've managed to solve this issue by adding the '--window-size=1920,1080' argument to puppeteer.launch.

Issue: [#3688](https://github.com/puppeteer/puppeteer/issues/3688)