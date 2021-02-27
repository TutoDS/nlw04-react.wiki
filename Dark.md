<div align="center" style="margin-bottom: 20px">
	<a href="#"><img src="images/logo-full.svg" width="150px" alt="Move.it" /></a>
	<h1 style="font-weight: 300;margin: 0">
		React <strong>NLW-04</strong>
	</h1>
</div>

<h2 style="font-weight: 300">
	🎚 Dark & Light Mode
</h2>

In **version 2** of this project I added the function to detect if you using in your operating system the dark our light mode. And I use this to change the color mode of this application.

In topics below you can find all information related with this topic.

<h3 style="font-weight: 300">
	<strong>SASS</strong> changes
</h3>

I have some files I use in all application:

-   **`src/styles/global.sass`:** imported in `_app.tsx` to apply style in all application;
-   **`src/styles/theme.sass`:** importer in server components and in `global.sass` file and in this file I import partials with colors and mixins;
-   **`src/styles/partials/color-mode.scss`:** this file is imported in `global.sass` and here's where the magic happens.

I have other **sass** files, but is partials, like `styles/partials/_colors.sass` and `styles/partials/_mixins.sass`.

<h4 style="font-weight: 300">
	How to made auto dark or light theme
</h4>

For create this "themes" you only need color according to your color schema. For that I use the code below:

> **File:** `src/styles/partials/color-mode.scss`

```scss
:root {
	--app-bg-color: #f2f3f5;
	--app-title-color: #2e384d;
	--box-bg-color: #fff;
	--app-text-color: #666;
}

@media (prefers-color-scheme: dark) {
	:root {
		--app-bg-color: #121212;
		--app-title-color: #fff;
		--box-bg-color: #434343;
		--app-text-color: #f7f7f7;
	}
}

$appBackgroundColor: var(--app-bg-color);
$appTitleColor: var(--app-title-color);
```

The first variables in `:root` is for light theme, and in **media query** I set all colors for the dark theme, and after that I can get that variables and transform in **SASS/SCSS** variables (starts with `$`).

To use normal **CSS** variables in **SASS** variables you only need use `var(--var-name)`, for example:

```scss
:root {
	--bg-color: #fff;
}

$appBgColor: var(--bg-color);
```

> **Note:** I use `.scss` extension in this file to set variables in `:root`.
> **Remember:** this file is imported in `global.sass`, but if you prefer you can paste that code in `global.sass` file.

<h4 style="font-weight: 300">
	How to use <strong>SASS</strong>?
</h4>

For use **SASS** in your **NextJS** project you need add to dependencies, for that run `yarn add sass` or `npm install sass`. After run this command is possible use `.sass` files.

But what is the **SASS**?

**SASS** is a **CSS** preprocessor, in short, **CSS** preprocessor is a program that lets you generate in short from the own unique syntax. You have two variants of **SASS**:
- **`.sass`:** don't need `;` and `{}`, only need a correct indentation;
- **`.scss`:** need `;` and `{}`;

I prefer the variant without needs `;` and `{}`.

But the **SASS** have unique functionalities, like:
- Is possible use nested syntax, for example:
	```scss
	.my-class
		font-weight: 300
		color: black

		a		// <a> element inside element with class="my-class"
			text-decoration: none
	```

<div style="margin-top: 5px" />

- You can build functions and mixins to reuse code, for example:
	```scss
	=flex-settings($direct: row)
		display: flex
		flex-direction: $direct


	.my-class
		+flex-settings()
	```
	> In example above, I reuse the code inside `flex-settings` mixin, that's mixin can receive one parameter to change the flex direction, but by default I set the direction value is row


<h4 style="font-weight: 300">
	Result
</h4>


<h5>Dark Mode</h5>

<a href="https://moveit-tutods.vercel.app">
<img src="./images/dark.png" alt="Dark Mode" />
</a>

<h5>Light Mode</h5>
<a href="https://moveit-tutods.vercel.app">
<img src="./images/light.png" alt="Light Mode" />
</a>