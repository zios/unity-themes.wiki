Welcome to the unity-themes wiki!
<h2>Description <sup><em>(What is this?)</em></sup></h2>
This addon provides the Unity Editor with adjustable, hot-swappable GUI themes across all elements using native and custom data formats.

<h2>Reason <sup><em>(Why was it made?)</em></sup></h2>
The system was initially created to provide on-the-fly adjustable styling standards for custom editor windows/inspectors/properties. It was later extended for global editor usage. It's intended to allow users to establish general-purpose aesthetics that are adaptable to needs as well as uniform to their existing development applications.

<h2>Features <sup><em>(What can it do?)</em></sup></h2>
* Supports swapping of editor themes globally or between individual custom editors.
* Supports palette (color) adjustment. Palettes are usable between different themes. Alt+F1 and Alt+F2 are hotkeys for previous and next palette.
* Supports system color usage (select Windows versions only) as well as manual adjustment.
* Supports forced interval repainting as Responsive UI option to allow for global hover/interaction effects.
* Supports theme variations and keywords within <samp>.unityTheme</samp> files.
* Supports GUIStyle and GUIContent overriding in base skin as well as static style-container instances.

<h2>Approach <sup><em>(How was it done?)</em></sup></h2>
Since the introduction of GUISkin data types (~Unity 2), it's been possible to retrieve and adjust the active GUI.skin for the sake of custom editors.  These styles are used for the majority (if not all) of Unity's default immediate-mode-GUI elements. The downside is that many of these core styles are used as independent GUIStyle <em>instances</em> sprinkled through the assembly rather than referenced to the core styles.  Below I detail the processes I use to locate, group, localize, and apply these elements as a centralized theme.

<details>
        <summary><b><u>Advanced</b></u></summary>
		<div>
			<h3>Themes.SaveGUI</h3><em>Locate and build assets for style/content data.</em>
			<ul>
				<li>Reflect the entire UnityEditor assembly for common style/content storage classes. I've found that these are generally stored in Styles, styles, s_GOStyles, s_Current, s_Styles, m_Styles, ms_Styles, constants, and Constants.  As this step needs to manually create instances in some cases (to retrieve default values), it can cause mild error warnings. You'll want to change your editor layout (top-right) after running to prevent render issues upon restart.</li>
				<li>Dump all GUIStyle fields to their own path-named <samp>.guiSkin</samp> file as customStyles.  Styles are labeled by variable name (with the base style in brackets).</li>
				<li>Dump all GUIContent and GUIContent[] to a path-named <samp>.guiContent</samp> file. Contents are labeled by variable name. Currently, this step also will dump GUIContent assets to a respective GUIContent subfolder.  This process will likely be offset to <samp>Themes.SaveAssets</samp> in the future.</li>
			</ul>
			<h3>Themes.SaveAssets</h3><em>Create assets used by GUISkin.</em>
			<ul>
				<li>Scan folder for GUISkin files.  Save background images and fonts.  A "Background" and "Font" folder are created in the path specified.</li>
			</ul>
			<h3>Themes.LocalizeAssets</h3><em>Reference created assets.</em>
			<ul>
				<li>Scan folder for GUISkin files. Override internal/existing background/font references with any name-matched local files from the <samp>Themes.SaveAssets</samp> step.</li>
			</ul>
			<h3>Themes.Apply</h3><em>Load created style/content data.</em>
			<ul>
				<li>Reflectively apply each saved guiSkin at their supplied fully qualified paths by either overriding or modifying their contents inline.</li>
				<li>Overriding with a reference to the new GUIStyle is generally the better option. This greatly aids in realtime editing of GUISkin files for interface artists; however, due to some anomalies with load/refresh order when changing skins, inline loading is set by default for general use. Reference/Inline usage for GUIStyles can be toggled via `+2.</li>
				<li>Each skin is applied by its variable name (rather than order) to give a modicum of cross-version compatibility without requiring specialized skin files for each. If a variable from a newer version is used with an older version of Unity where it does not exist, it will simply be ignored. In the event of missing variables (from newer Unity versions), the system will still load what is available, but new GUIskin/GUIStyle files will need to be built to accommodate the new style fields.</li>
				<li>Some internal visual elements rely on defined colors, initialization calls/flags, and specialized styles. These are set manually during the Apply process. Manual style overriding is done to combat extreme cases, such as <samp>PreferencesWindow.sectionHeader</samp>, where the instanced GUIStyle is modified inline with local changes in code after being initialized.</li>
			</ul>
			<h3>Themes.RebuildData</h3><em>Flush style data.</em>
			<ul>
				<li>Due to the nature of <em>instanced</em> GUIStyles from the core GUI.skin, adjustments to the core typically require rebuilding of style caches for the local values to inherit properly.</li>
			</ul>
		</div>
</details>

<h2>Creation <sup><em>(How do you create a theme?)</em></sup></h2>
Each theme is comprised of a <samp>.unityTheme</samp> configuration file, <samp>.guiSkin</samp> for adjusting builtin immediate-mode GUI styles, and <samp>.guiContent</samp> files for adjusting non-style editor graphics.  Additionally, <samp>.unityPalette</samp> files may be used by any theme for unified color applications.   Although building themes by using only instanced GUIStyles will offer the most per-element customization, using the core skin (to some degree) is recommended.  From the <samp>@Default</samp> folder, it is recommended that <samp>@Default.guiskin</samp> (rename to your theme name) and <samp>UnityEditor.EditorStyles.s_Current.guiSkin</samp> (EditorStyles) are copied to get
 started.
<details>
	<summary><b><u>Advanced</b></u></summary>
	<div>
		<h3>Themes <sup><em>(.unityTheme)</em></sup></h3>
		<p>Each item of this configuration is parsed/distinguished by newlines.  Style variants are marked by text enclosed in brackets [].  Variants marked with a + at the start of their name are applied as toggles in the preference window. The first variant is used as the base theme.  Usable keywords for variants are as follows :</p>
		<ul>
			<li>**AllowCustomization**: Toggle the user's options for any customization.</li>
			<li>**AllowColorCustomization**: Toggle the user's option for palettes and colors.</li>
			<li>**AllowSystemColor**: Toggle the user's option to use their system's color for palettes.</li>
			<li>**UseSystemColor**: Set the default state for using the system color.  When this option is on, dark and light offsets are automatically calculated at a multiplicative value of 0.8 and 1.3 intensity respectively.</li>
			<li>**UseColorAssets**: Toggle whether color textures need to be generated/maintained.</li>
			<li>**WindowBackgroundOverride** : Define a texture by name to be used for window background overlays.</li>
			<li>**Palette**: Set the default palette (by name) to be used.</li>
		</ul>
		<h3>Palettes <sup><em>(.unityPalette)</em></sup></h3>
		<p>Each item of this configuration is parsed/distinguished by newlines.  Each color is defined by a 6 digit (RGB) or 8 digit (RGBA) hex value or comma delimited decimal color (normalized if decimal points used).  This file type defines important colors used by your theme.  When UseColorAssets is enabled by a theme, a 1x1 solid texture as well as a 9x9 border texture is generated and updated per color for use in your theme's GUIStyle backgrounds.  Besides texture usage, the color definitions below alter the following :</p>
		<ul>
			<li>**Color** : Background used by windows.</li>
			<li>**LightColor** : Cursor and curve property background.</li>
			<li>**DarkColor** : Selected text and curve property foreground.</li>
		</ul>
		<h3>GUIContent <sup><em>(.guiContent)</em></sup></h3>
		<p>Each item of this configuration is parsed/distinguished by newlines.  The name of each <samp>.guiContent</samp> file should be a fully qualified namespace. This can be manually defined, but will often be generated by the <samp>Themes.SaveGUI</samp> reflection scan.  Each file contains serialized definitions of GUIContent separated by bracket-enclosed [] field names. Each field has the following keywords available :</p>
		<ul>
			<li>**text**: String value used for the element (if any).</li>
			<li>**tooltip**: Text that will display after hovering for some time.</li>
			<li>**image**: Name of texture to use. The theme's local GUIContent sub-folder will be searched for matching png files of the name chosen.</li>
		</ul>
		<h3>Skins <sup><em>(.guiSkin)</em></sup></h3>
		<p>The name of each <samp>.guiSkin</samp> file should be a fully qualified namespace. This can be manually defined, but will often be generated by the <samp>Themes.SaveGUI</samp> reflection scan.  These are normal Unity guiSkin files that can be edited natively.  The main editor skin file will use the same name as your <samp>.unityTheme</samp> file. Only the main skin file will use the basic GUIStyles (box, button, etc.).  All other skin files rely only on the GUIStyles defined in customStyles.</p>
	</div>
</details>

<h2>Future <sup><em>(What features are planned?)</em></sup></h2>
* Additional interfaces/references for developers to unify their custom editor's styles.
* Extension of color system to support user-defined names/values.
* Support Linux/MacOS for useSystemColor field.
* Support for quick overriding and adjustment of font family/sizes and text colors used by a theme.
* Option to automatically inverse text colors for elements on backdrops with similar brightness.
* Custom <samp>.guiContent</samp> editor/inspector for in-editor tweaking.
* Custom <samp>.guiSkin</samp> editor with search and group replacement functionality.
* Build foundation default skin reference files from all classes containing GUIStyle & GUIContent rather than just known style containers.
* Allow Texture2D elements (such as the build window's platform icons) to be collected and replaced

<h2>Limitations <sup><em>(What cannot be done with themes?)</em></sup></h2>
<ul>
	<li><p>One of the biggest limiting factor of themes is caused by Unity's hard-coded (constant) vertical-spacing value of 16.  Due to this, it's very difficult to create a theme that can use larger fonts or pad out with breathing room. While styles do have exposed parameters for margins/padding, these are used rarely in full degree by Unity.</p>
	<details>
		<summary><b><u>Developer Note</b></u></summary>
		<blockquote>One solution I briefly explored was using a base custom property drawer globally to inject spacing on all elements via an offset to the GetPropertyHeight method.  While this worked for most components in the inspector, it proved somewhat limited since custom editors as well as many of Unity's internal editors/inspectors did not correctly not apply its effects -- breaking uniformity benefits.</blockquote>
	</details>
	</li>
	<li><p>Unlike IDEs such as Visual Studio, the main window decorator (application titlebar) along with the system menu bar are currently not tweakable.</p>
	<details>
		<summary><b><u>Developer Note</b></u></summary>
		<blockquote>I've ran a few traces internally with ILspy with the [MenuItem] attribute as a starting point, but these mostly have just led to internal calls -- meaning configuration data concerning these two aspects is locked down at a program level until Unity exposes them.</blockquote>
	</details>
	</li>
</ul>

<h2>Compatibility <sup><em>(What environments will it function with?)</em></sup></h2>
Although the system's premise could theoretically function as far back as Unity 2/3, many of the internal extensions used limit this due to their reliance on modern usage patterns. Currently, the system has been built and tested on Unity 5.0 through 5.4b21 on Windows/Mac. Back-porting to Unity 4 (or earlier) will require adjustments to account for Unity's internal functions changing significantly between major versions.

<h2>Issues <sup><em>(What problems are known?)</em></sup></h2>
Bugs should be discussed/reported [here](https://github.com/zios/unity-themes/issues).
<details>
	<summary><b><u>Developer Note</b></u></summary>
	<blockquote>Issues with unstyled or incorrectly styled elements usually relate to the theme itself rather than the system.  Bear in mind that there are 508 main GUIStyles (as of Unity 5.4b21) with 8 states each that have to be examined and altered. It's very difficult to assign a style if you cannot preview the scenarios where it's used, but this is compounded by sluggish editor inspector performance on large GUISkin as well as many styles having locally instanced overrides to account for.</blockquote>
</details>

<h2>Download <sup><em>(Where can I obtain it?)</em></sup></h2>
You can obtain the latest release from [here](https://github.com/zios/unity-themes/releases). It includes a pre-built x64 dll for Unity 5, several palettes, and one (work-in-progress) example theme titled Simplicity.  The source code is also available for usage/extension/contribution under an MIT license.

<h2>Usage <sup><em>(How do you use it?)</em></sup></h2>
Extract the zip file to your project's Assets folder. Configure at Edit > Preferences > Themes.

<h2>Contact <sup><em>(How can I reach you?)</em></sup></h2>
If you'd like to make a direct inquiry regarding my work or if you just want a friendly conversation, you can find me idling in the [Game Dev League](https://discordapp.com/invite/0TYNJfCU4De7YIk8) Discord server under the alias Bradical. Failing that, I'm also reachable via email at bradsmithee@gmail.com or (infrequently) on the [Unity Forums](http://forum.unity3d.com/threads/zios-editor-theme-support.411818/) or [Unity Subreddit](https://www.reddit.com/r/Unity3D/comments/4ooayr/unity_editor_theme_support/).

<h2>Preview <sup><em>(What does it look like?)</em></sup></h2>
Visual Studio next to Unity Editor.
![Visual Studio and Unity](https://07906478c5d64a19a632faef819333dab85fabd1.googledrive.com/host/0BzQITCeh4tPAbllLSzM4VUJhNUk/shared/Uniformity.jpg)