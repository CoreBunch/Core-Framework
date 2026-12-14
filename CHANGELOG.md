# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [2.1.1]

### Fixed

- Fixed Core Framework fonts disappearing from the Bricks font picker when Google Fonts are disabled in Bricks. Since Bricks 2.0, fonts added by the builder script never reached the picker; they only appeared when Bricks listed the same family itself as a Google font, which made Bricks load a second copy from Google. Enabled Core Framework fonts are now listed as standard fonts, so with Google Fonts disabled in Bricks they stay selectable and load once, from Core Framework.

## [2.1.0] - 2026-11-03

### Changed

- Core Framework now requires WordPress 6.6 or newer. The block editor integration is built against the `react-jsx-runtime` script that WordPress first ships in 6.6. Sites on WordPress 6.0 to 6.5 should stay on Core Framework 2.0.2.

### Fixed

- Fixed Oxygen 6 returning HTTP 500 when WordPress debugging is enabled. Builder detection now reads version metadata without loading translations before WordPress is ready.
- Fixed the first dark-mode preview click doing nothing in Oxygen Classic and Oxygen 6 when the project defaults to Dark. The toolbar and canvas now stay in sync, including automatic themes and saved browser preferences.

- Restored the missing 2.0.2 release notes in the WordPress plugin readme. Future WordPress packages now require a changelog entry for their version so update notes remain available in WordPress's plugin details.
- Fixed importing a local font into WordPress failing with a Google Font download error. Custom fonts now upload the selected file directly instead of trying to find it on Google Fonts.
- Fixed Figma synchronization stopping when a RAW color referenced another variable without a dark-mode value. Light and dark colors now resolve independently, so mixed literal and referenced colors keep their correct values.
- Fixed Bricks sites hanging when removed Core Framework classes were cleaned up. The initial lookup joined post metadata five times, multiplying rows on sites with many metadata entries. It now checks all five Bricks metadata keys through one join while retaining the existing batched cleanup.
- Fixed transparent variants and shade/tint counts for RAW colors that reference another variable, such as `var(--bg-body)`. Generated variants now follow the current source color, while manually edited swatches are preserved. Older saved swatches without edit history are left unchanged on load; use Reset on a stale swatch to return it to automatic generation, then save to update the site's CSS.
- Fixed the block editor going blank with the Core Framework Gutenberg integration enabled. The editor script was loaded with an outdated, hard-coded dependency list that left out WordPress's `react-jsx-runtime`, so rendering the Core Framework class panel threw on an undefined `ReactJSXRuntime` and took the whole editor down. The script now loads the dependencies its build declares.
- Fixed saving from the Figma plugin to a connected WordPress site, which waited 15 seconds and then reported "Failed to sync css with Figma" and "Failed to update project" even though the changes had reached the site. The plugin handed WordPress's reply back under the wrong message type, so the editor never recognised it. Builder synchronization now also waits for the stylesheet and project to finish saving, so Bricks global variables, color swatches and the Style Manager show the values you just saved, including on projects that define variables but no classes. An empty class list no longer creates a blank Oxygen selector.
- Fixed saving from the Figma plugin to a connected WordPress site on projects with a class or variable prefix. The builder sync sent Bricks and Oxygen unprefixed class names and color variables, so they pointed at classes and custom properties that did not exist. They now carry the project's prefixes, as they already did when saving from WordPress.
- Fixed the Figma plugin's save button spinning forever when syncing with WordPress failed partway through, and saves ending with no message when WordPress rejected the stylesheet or project. A failed save now always stops the spinner and shows an error.
- Stopped disabled shades and tints from appearing as variables in the Oxygen and Bricks builders. The generated CSS already left out a color's shades or tints once you switched them off, but the builder variable dropdowns and Oxygen Classic's Alt-click variable panel still listed them, so picking one pointed at a custom property that did not exist.
- Fixed the block editor and Site Editor marking a clean post, template or template part as modified ("Review changes") as soon as it opened. The Core Framework class panel wrote an empty class name to every block before loading its saved classes, which counted as an edit. The panel now starts from the block's saved classes and only writes when a class actually changes.
- Fixed View Only mode in the web app at coreframework.com/app. Opening someone else's public project with View Only still showed the Save buttons and saved on Cmd/Ctrl+S, because the buttons were removed before the editor had drawn them. View Only now hides both Save buttons and ignores the shortcut.
- Fixed saves in the web app at coreframework.com/app sometimes finishing without "Saved successfully" or an error. The editor listened for exactly one message after saving, so any other message arriving first, such as one from a browser extension, used it up and the site's answer was ignored. It now waits for the site's answer itself, and reports an error if none arrives within 30 seconds.
- Restored the Core Framework dark and light preview toggle in the Bricks 2.4 toolbar. Bricks 2.4 replaced its single toolbar with several position-specific ones, so the toggle never appeared. It now sits last in the toolbar, comes back when Bricks rebuilds its toolbars, works from the keyboard, and follows an "auto" theme preference.
- Core Framework's own WordPress version check now runs. It read a plugin header the plugin never declared, so a site running Core Framework on a WordPress version older than it requires (for example after copying the plugin files in by hand, or downgrading WordPress) kept the plugin active. The plugin now deactivates itself on those sites and shows a notice naming the version it needs.
- Fixed local Figma projects disappearing when the plugin reopened. The default presets exceeded Figma's 100 kB storage-entry limit, so variables could update while project storage failed. Local projects now use smaller storage entries, preserve the previous save if a write fails, and report success only after the project and variables have been saved. Existing local projects remain readable. Variable synchronization also leaves collections other than Core Framework untouched.

## [2.0.2] - 2026-08-28

### Fixed

- Fixed saving from the Figma plugin, which did nothing and logged `SecurityError: Failed to read the 'localStorage' property from 'Window'`. The editor runs inside Figma's sandboxed `about:srcdoc` frame, where reading `localStorage` is denied, and the save's rate limiter read it on every push and threw before the save could run. Storage access now falls back to an in-memory store when the browser blocks it, so saving from the Figma Desktop app works again.
- Fixed connecting a WordPress project from the Figma plugin, which failed with "Invalid WordPress connection key" or "Failed to import project" on sites left on the default "Plain" permalink setting. The plugin only called the `/wp-json/` REST path, which WordPress does not route until pretty permalinks are enabled, so the request was redirected away before it reached the plugin. It now falls back to the permalink-independent `?rest_route=` form, and a failed connection now reports whether the site was unreachable, rejected the key, or returned an error instead of one generic message.
- Fixed the Oxygen Classic builder hanging on its loading screen when the active preset contained custom fonts. The font list was written into Oxygen's `ng-init` attribute without HTML-escaping, so the first quote closed the attribute and left AngularJS with a truncated expression that never finished loading the builder. The value is now escaped as Oxygen's own core does.
- Stopped disabled fonts from reaching the Oxygen and Bricks builders. The Oxygen font dropdown and the styles injected into both builders now cover only the fonts you have enabled, matching what the editor previews.
- Fixed local fonts whose family name contains a space (for example Source Sans 3) never applying on the front end. WordPress stores the uploaded file under a sanitized name (spaces become dashes), but the generated `@font-face` `src` kept the spaces, so it pointed at a file that returns 404 and the browser dropped the font silently. The upload, the generated CSS, and deletion now all use the same sanitized file name. Re-save an affected font once after updating to regenerate its CSS.

## [2.0.1] - 2026-08-18

### Fixed

- Restored the Auto BEM class generator in the Bricks structure panel. 2.0.0 moved the builder connector into the page footer while the generator still loaded in the head, so the generator read an undefined connector, failed its own feature check, and never started.
- Restored remote project import from a shareable link or a project ID. Preparing 2.0.0 for open source removed the importer's client-side credential, which left every request failing, and the input that no longer worked was then deleted, taking the feature and every shared link with it.
- Fixed Bricks synchronization for empty class sets.
- Batched the Bricks reference sweep and reported pushes that fail instead of passing silently.
- Fixed Figma plugin host message handling.
- Fixed the WordPress URLs used inside the Figma sandbox.
- Allowed the Figma connection key header through the REST CORS preflight, so Figma synchronization reaches the site.

### Changed

- WordPress now retrieves a shared project through the plugin's own REST route rather than from the administrator's browser, so the request leaves the server and the admin screen contacts no third-party host.

## [2.0.0] - 2026-08-12

### Changed

- Released Core Framework-owned source under the MIT License.
- Removed EDD licensing, product activation, and paid add-on gates.
- Made the WordPress, Gutenberg, Bricks, Oxygen, and Figma integrations available without a license check.
- Updated the Oxygen integration for Oxygen 6.1 and newer. Sites remaining on Oxygen 6.0 should stay on Core Framework 1.10.4.
- Replaced the Google Fonts API-key integration with a keyless bundled catalog and public Google Fonts CSS endpoints.
- Replaced Figma's shared cloud credential with scoped project synchronization tokens and WordPress site connection keys.
- Replaced commercially licensed theme-toggle artwork with MIT-licensed Heroicons.
- Replaced the legacy PostCSS 7 easing-gradient chain with an attributed PostCSS 8 implementation and upgraded the CSS processing toolchain.
- Added public contribution, security, conduct, and GitHub community documentation.

### Fixed

- Moved generated CSS to WordPress-managed uploads storage and restored it from the database backup during upgrades from 1.10.4 and earlier.
- Preserved per-site generated CSS on multisite while removing retired EDD license options.
- Registered Core Framework REST routes correctly on sites using WordPress plain permalinks.
- Prevented the Bricks Custom CSS variable picker from closing during variable hover previews.
- Transliterated German umlauts and common accented Latin characters when generating Bricks BEM class names.
- Kept WordPress's registered React runtime available on the Core Framework admin page.
- Preserved explicitly entered Core Framework color values and serialized Bricks HSL palette entries correctly.
- Synchronized Oxygen 6.1 classes, variables, collection metadata, stable selector IDs, and hover previews through its current builder store.
- Accepted valid multiline selectors and comments in custom stylesheets while continuing to reject structurally malformed CSS.

## [1.10.2] - 2026-04-20

### Fixed

- **Bricks integration**: Color sync now correctly passes typed color values (`hex`, `rgb`) to the Bricks color palette, ensuring colors appear properly in the Bricks 2.3 color picker instead of only storing the raw CSS value.
- **Bricks integration**: Color ID validation regex updated to allow dot characters (`.`) in color IDs, preventing valid color entries from being silently dropped during sync.
