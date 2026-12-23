# Reflamed Launcher (alpha)

A Firefox OS-style homescreen for Android: a vertically scrolling grid of
app icons with a search bar, on a light wallpaper. Community project, not
affiliated with or endorsed by Mozilla.

## Get the APK (no Android Studio needed)
1. Create a free account at github.com and make a new repository.
2. Upload every file from this folder, keeping the folder structure.
   The `.github/workflows/build.yml` file must be at exactly that path
   (if the upload page skips it: "Add file" > "Create new file", type
   `.github/workflows/build.yml` as the name and paste the contents).
3. Open the repository's **Actions** tab. The "Build APK" run starts by itself.
4. When it turns green, open it and download **reflamed-launcher-debug**
   from the Artifacts section. Unzip it to get the APK.
5. Copy the APK to your phone and install it (allow "install unknown apps").
6. Press Home and choose **Reflamed** > **Always**.

## Use
- Tap an icon to open an app. Long-press for App info / Uninstall.
- Type in the search bar to filter; Enter opens the first match.
- Back on the homescreen clears the search and scrolls to the top.

## Notes
- Wallpaper: `app/src/main/res/drawable-nodpi/wallpaper.jpg`. Replace it
  with art you have the rights to before sharing the app publicly.
- Not yet compiled by the author. If the build fails, open the failed step
  in the Actions tab and send the red error lines.
