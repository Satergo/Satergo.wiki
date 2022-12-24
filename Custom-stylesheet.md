Since version 1.5.0, there is support for loading a custom stylesheet. Create a file called `custom.css` in the same directory as the `run` file.

The file will be loaded onto everything and you can override whatever you want. Any color, shape, spacing, size, etc. can be changed. If you want to change some colors, check out how the files [`dark.css`](https://github.com/Satergo/Satergo/blob/master/src/main/resources/dark.css) and [`light.css`](https://github.com/Satergo/Satergo/blob/master/src/main/resources/light.css) do it. Here's an example that changes color of text in inputs to red:

```css
.root {
	-sat-input-text-fill: rgb(255, 0, 0);
}
```

Save this file as `custom.css` and restart the wallet to see the changes. Anything you do not override is taken from the selected theme (dark/light).

To do more detailed changes, check what the files in the [`src/main/resources`](https://github.com/Satergo/Satergo/tree/master/src/main/resources) are changing.

The CSS dialect used in JavaFX is different from what is used on websites, you can find a detailed reference [here](https://openjfx.io/javadoc/19/javafx.graphics/javafx/scene/doc-files/cssref.html) and you can also learn from Satergo's CSS files.