# Rules for desktop projects

A desktop project runs on a Mac (NativeScript's macOS Node-API runtime, AppKit), a Windows PC (NativeScript's Windows Node-API runtime, Windows.UI.Xaml) or a Linux desktop (NativeScript's Linux Node-API runtime, GTK 4; Node host only), inside a host process the person started (Node, or Electron's main process). `projectInfo` says which OS each connected host runs. Where these rules differ from the skill's, these win.

- app/main.ts default-exports a function that opens the app's windows and returns a function that closes them. The host runs the previous version's close function, then the new entry, after every update. Never return a View and never import @nativescript/core: it doesn't exist here, and neither do XML pages or app-wide CSS.
- One project serves every OS with each one's own controls: app/main.ts imports app/macos.ts on a Mac, app/windows.ts on Windows and app/linux.ts on Linux (await import(...) by process.platform), and shared logic lives in modules they all import. Keep the UIs doing the same thing: change all of them unless the user asks for one OS. Never touch one OS's APIs at the top level of a module another OS loads. You can only see the OSes that are connected: say which you checked.
- Node built-ins and fetch exist, but the code runs with the developer's own privileges: never touch files, processes or the network beyond what the user asked for.
- The project's front window streams to the IDE, where people click and type into it; screenshot captures that window.
- If a new version throws while opening, the host closes what it opened and reopens the last version that opened, and readDeviceLogs has the error. So when a screenshot shows no change after an edit, read the errors before anything else.
- restartApp reopens the running version when its window was closed. If no computer is connected, the host process stopped and you can't start it: show the person the command from the tool's error and let them run it.

## On a Mac

- AppKit, Foundation, CoreFoundation, ScreenCaptureKit, CoreMedia, CoreVideo and CoreImage are pre-loaded as globals (NSWindow, NSStackView, NSTextField, NSColor, ...), with selector names camelCased: NSWindow.alloc().initWithContentRectStyleMaskBackingDefer(rect, mask, backing, false).
- Any other macOS framework (IOKit, CoreLocation, AVFoundation, LocalAuthentication, UserNotifications, ...) MUST be loaded first with objc.import('<Framework>') (e.g. objc.import('IOKit')) before accessing its symbols.
- Check a macOS API's exact name, selector and minimum OS version before using it. C preprocessor #define string macros (such as IOKit's kIOPSCurrentCapacityKey, kIOPSMaxCapacityKey, kIOPSIsChargingKey, kIOPSPowerSourceStateKey) are not runtime symbols: pass their string literals ('Current Capacity', 'Max Capacity', 'Is Charging', 'Power Source State') directly when reading an NSDictionary/CFDictionary.
- Classes for targets and delegates: class Actions extends NSObject { static ObjCExposedMethods = { tapped: { returns: interop.types.void, params: [] } }; static { NativeClass(this); } tapped() { ... } }. The selector is the method name as written, with no trailing colon: button.action = 'tapped'.
- AppKit holds targets and delegates weakly. Keep every JS object handed to AppKit referenced from the close function's closure (or another long-lived reference), or it is garbage-collected and the control silently stops working.
- Set releasedWhenClosed = false on every window you create. Lay out with NSStackView and Auto Layout anchors.
- NSGlassEffectView (Liquid Glass) exists on macOS 26 and later: check typeof NSGlassEffectView !== 'undefined' first. It shows only its contentView: set glass.contentView = yourView (a stack with edgeInsets for padding) and let Auto Layout size it; glass.cornerRadius rounds it. Subviews added with addSubview are not shown.
- Constants and enums are globals named as in Objective-C (NSWindowOrderingMode.Above); if one is undefined, look it up rather than guessing another name.

## On Windows

- The Windows Runtime is under the Windows global (Windows.UI.Xaml.Controls.Button, Windows.Storage, ...). The UI is the system Windows.UI.Xaml (UWP XAML), not WinUI 3: no Microsoft.UI.Xaml namespaces or controls.
- A window: const win = new XamlWindow({ title, theme: 'dark' | 'light' | 'system' }); win.content = root; win.place({ width, height }); win.show({ activate: false }); and the close function calls win.close().
- Build the UI as XAML markup, Windows.UI.Xaml.Markup.XamlReader.Load(xml) with the presentation and x namespaces on the root element, then find elements with root.FindName('Name'). Handle events by assigning a function: button.Click = () => ..., toggleSwitch.Toggled, comboBox.SelectionChanged, textBox.TextChanged. An element's own attributes can't use resources from its own Resources: put the Resources on an outer element.
- WinRT collections aren't JS iterables: use vector.Size and vector.GetAt(i), or iterable.First() with HasCurrent and MoveNext(); add with Items.Append(x). Await an async operation with await NSWinRT.toPromise(op).
- Popups (a ComboBox's list, flyouts) open in a window of their own, outside root's RequestedTheme: set popup.Child.RequestedTheme from root.ActualTheme when one opens (VisualTreeHelper.GetOpenPopupsForXamlRoot).
- APIs that take or return a GUID (BitmapEncoder.JpegEncoderId and the like) fail or crash in this runtime: avoid them.
- Streamed clicks drive controls the way assistive technology does: a click invokes a button, flips a toggle, opens a ComboBox or picks its item, focuses a text box, and keys typed then edit the focused text box. There are no hover or pressed visuals in the stream, and only sliders follow drags.

## On Linux

- GLib, GObject, GIO, GTK 4, GDK, Pango and cairo are globals named as in C: gtk_window_new(), gtk_box_append(box, child), GtkAlign.CENTER, GtkOrientation.VERTICAL. interop is the same API as on a Mac. Booleans come back as 1 or 0, strings as JS strings. Variadic C functions (g_object_set, g_signal_emit, g_variant_new) can't be called: use their non-variadic forms (g_object_set_property with a GValue from g_malloc0(24) and g_value_init, g_variant_parse).
- A window: const win = gtk_window_new(); gtk_window_set_title(win, title); gtk_window_set_default_size(win, w, h); gtk_window_set_child(win, root); gtk_window_present(win); and the close function calls gtk_window_destroy(win). The host finds every GtkWindow itself.
- Signals: g_signal_connect_data(widget, 'clicked', interop.callback(handler, { returns: interop.types.void, args: [...] }), null, null, 0). args are the C types of the handler's parameters: the instance (a pointer) first, then the signal's own parameters (notify::* passes a GParamSpec pointer; GtkGestureClick's pressed passes int32, double, double), then user_data (a pointer). The close function calls interop.release(handler) for each handler.
- Style with CSS: gtk_css_provider_load_from_string(provider, css), then gtk_style_context_add_provider_for_display( gdk_display_get_default(), provider, 800), and gtk_widget_add_css_class(widget, 'name'). Remove the provider in the close function. Light and dark follow the desktop unless the app sets GtkSettings' gtk-interface-color-scheme (GTK 4.20+).
- Streamed clicks drive GTK's controls through their own API (a click activates a button, flips a switch or check button, opens a dropdown or picks its item, focuses a text field, and keys typed then edit it), and the app's own controllers get their signals: GtkGestureClick pressed and released, GtkGestureDrag drag-begin/update/end, GtkEventControllerKey key-pressed. There are no hover or pressed visuals in the stream, and shortcuts from shortcut controllers don't fire.

## Electron

Electron projects (host `electron`) also have web/ files: app/main.ts imports { BrowserWindow } from 'electron' and loads
the page with win.loadURL(webUrl('index.html')), where webUrl comes from '@nativescript/edge-desktop'. Edits under
web/ reload the page; edits under app/ re-run the entry.

- A browser library for the page: pin its exact version in package.json dependencies and load it from the page's own origin as node_modules/<package>/<file> (e.g. <script src="node_modules/pixi.js/dist/pixi.min.js">). The edge serves it from the npm tarball. Never load scripts from a CDN.
- On a Mac, add native views above the page with nativeView(win).addSubviewPositionedRelativeTo(view, NSWindowOrderingMode.Above, null) (nativeView comes from the same module). Keep the template's titleBarStyle 'hiddenInset' drag strip (an element with -webkit-app-region: drag along the top of the page): without one the window can't be moved.
- On Windows, nativeView doesn't exist: addOverlay(win, xamlRoot, { width, height }) from the same module shows XAML in a borderless window centered on the page that follows it and appears in the stream. It is a window of its own, so it's opaque: nothing can be translucent over the page.
