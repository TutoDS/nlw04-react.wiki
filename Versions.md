<div align="center" style="margin-bottom: 20px">
	<a href="#"><img src="images/logo-full.svg" width="150px" alt="Move.it" /></a>
	<h1 style="font-weight: 300;margin: 0">
		React <strong>NLW-04</strong>
	</h1>
</div>

<h2 style="font-weight: 300">
	📑 Versions
</h2>

You can see all the versions in releases with all changes I do on each version.

<br />

<h3 style="margin-bottom: 2px; ">Version 2.0</h3>
<h4 style="margin-top: 0;margin-bottom: 2px">Version follow the NLW classes</h4>
<h5 style="margin-top: 0;">In Progress</h5>

-   Create auto dark/light mode, using the operating system color themeM

    -   Example how to set dark colors and light colors:

    ```scss
    :root {
    	// set your light colors where
    }

    @media (prefers-color-scheme: dark) {
    	:root {
    		// set your dark colors where
    	}
    }
    ```

<div style="margin-top: 5px" ></div>

-   Add package (`react-use`) to close **Level Up Modal** when press `ESC` key;

<br /><br />

<h3 style="margin-bottom: 2px; margin-top: 50px;">Version 1.0</h3>
<h4 style="margin-top: 0; margin-bottom: 2px">Version follow the NLW classes</h4>
<h5 style="margin-top: 0">✅ - Released</h5>

**My custom changes:**

-   Use **SASS** instead **CSS** <small>(classe 1 - 22/02/21)</small>;

<div style="margin-top: 5px" />

-   Add **Husky Hook** to format code in pre-commit <small>(classe 1 - 22/02/21)</small>;

<div style="margin-top: 5px" />

-   Add green color (#4cd62b) when time is zero <small>(classe 2 - 23/02/21)</small>;

<div style="margin-top: 5px" />

-   Create folder to storage interfaces (`src/interfaces`), like `IChallengesContextData` and `IChallenge` <small>( classe 3 - 24/02/21)</small>;
    > **Note:** I use `I` in file name to represent interface.

<div style="margin-top: 5px" />

-   Use mixins in **SASS** to reuse code <small>(classe 3 - 24/02/21)</small>;

<div style="margin-top: 5px" />

-   Remove **SASS** partials and combine in one file <small>(classe 4 - 25/02/21)</small>;

<div style="margin-top: 5px" />

-   Change components to arrow function <small>(classe 5 - 26/02/21)</small>;

<div style="margin-top: 5px" />

-   Use different color in modal overlay <small>(classe 5 - 26/02/21)</small>;

<div style="margin-top: 5px" />

-   Use close icon (in `LevelUpModal` button) as `::before` content <small>(classe 5 - 26/02/21)</small>;

<div style="margin-top: 5px" />

-   Pass `closeLevelUpModal` function as prop of `LevelUpModal` componente <small>(classe 5 - 26/02/21)</small>;

<div style="margin-top: 5px" />

-   Change all components to arrow function (`() => {}`) <small>(classe 5 - 26/02/21)<small>.
