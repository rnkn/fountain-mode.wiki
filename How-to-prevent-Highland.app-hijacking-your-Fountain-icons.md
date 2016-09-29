[Highland](http://www.quoteunquoteapps.com/highland/) is a macOS app for working
with Fountain files. Or it was originally; the new version has branched out into
Markdown and a new quasi-Fountain format (Highland-Fountain?).

If you only use Highland for your Fountain screenwriting, you probably welcome
that the app sets a custom Finder icon to any `*.fountain` file. This occurs
even if you change the default app for opening `*.fountain` files to something
else. If you use Fountain across different apps (TextEdit works just fine) this
feels a little rude.

To prevent Highland from hijacking your Fountain file icons, open the file (in
Emacs):
~~~
/Applications/Highland.app/Contents/Info.plist
~~~
comment out the following:
~~~
<dict>
	<key>CFBundleTypeExtensions</key>
	<array>
		<string>fountain</string>
	</array>
	<key>CFBundleTypeIconFile</key>
	<string>Fountain-Doc-Icon</string>
	<key>CFBundleTypeName</key>
	<string>Fountain</string>
	<key>CFBundleTypeOSTypes</key>
	<array>
		<string>????</string>
	</array>
	<key>CFBundleTypeRole</key>
	<string>Editor</string>
	<key>NSDocumentClass</key>
	<string>Highland.Document</string>
</dict>
~~~
and save.

Then in Terminal.app, enter the following commands (from
[Clearing the Icon Services cache](http://furbo.org/2015/01/19/clearing-the-icon-services-cache-in-yosemite/)):
~~~
$ sudo find /private/var/folders/ -name com.apple.dock.iconcache -exec rm {} \;
$ sudo find /private/var/folders/ -name com.apple.iconservices -exec rm -rf {} \;
$ sudo rm -rf /Library/Caches/com.apple.iconservices.store
~~~

You don't need to restart your Mac after this; relaunching Finder
(control-opt-click on the Dock icon and select Relaunch) will do just fine.
