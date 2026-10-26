<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Esri Picture Function</h1>
<p>A QGIS plugin that shows pictures attached to ArcGIS Feature Service layers,
and puts them into print layouts and atlas.</p>
<p>All traffic goes through the QGIS authentication manager, so services secured
with OAuth2 on an ArcGIS Enterprise portal work without handling tokens by
hand. Attachments on the layer itself and on related tables are found
automatically.</p>
&lt;!-- Screenshot: the panel next to the map, with marked features --&gt;
<p><strong>Contents</strong></p>
<ul>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#requirements">Requirements</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#installation">Installation</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#quick-start">Quick start</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#the-picture-panel">The picture panel</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#pictures-in-a-print-layout">Pictures in a print layout</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#expression-functions">Expression functions</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#limitations">Limitations</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#reporting-issues-and-contributing">Reporting issues and contributing</a></li>
<li><a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#license">License</a></li>
</ul>
<hr>
<h2>Requirements</h2>
<ul>
<li>QGIS 3.40 or newer, including QGIS 4.</li>
<li>A layer loaded from an ArcGIS Feature Service (the <em>ArcGIS REST Server</em>
data source), with attachments enabled on the layer or on a related table.</li>
<li>No additional Python packages.</li>
</ul>
<h2>Installation</h2>
<p><strong>From the QGIS plugin repository</strong></p>
<ol>
<li><em>Plugins → Manage and Install Plugins → All</em>.</li>
<li>Search for <strong>Esri Picture Function</strong> and click <strong>Install Plugin</strong>.</li>
</ol>
<p><strong>From a zip file</strong></p>
<ol>
<li>Download the zip from the <a href="https://github.com/CHANGE-ME/esri-picture-function/releases">releases page</a>.</li>
<li><em>Plugins → Manage and Install Plugins → Install from ZIP</em>.</li>
</ol>
<p>After installation the plugin adds a toolbar with two buttons: the picture
panel and <em>Copy HTML template</em>.</p>
<h2>Quick start</h2>
<ol>
<li>Add the ArcGIS Feature Service layer to the project. For a secured
service, pick its authentication configuration when you add the layer.</li>
<li>Make the layer active in the layer tree and open the panel from the
toolbar.</li>
<li>Select one or more features on the map. Their pictures appear in the
panel, and the features are marked green on the map.</li>
<li>Click a picture to see which feature it belongs to. Double-click to open
it in your default image viewer.</li>
</ol>
<hr>
<h2>The picture panel</h2>
&lt;!-- Screenshot: the panel with the batch bar visible --&gt;
<h3>Which pictures are shown</h3>
<p>The panel shows the pictures of the selected features in the active layer.
If the attachments sit on a related table rather than on the layer itself,
the table is found automatically. When there are several, pick one in the
drop-down at the top of the panel.</p>
<p>Pictures are always listed under the object id of the feature on the map,
also when they actually hang on a related record. The tooltip of a picture
shows both.</p>
<h3>Keep</h3>
<p><strong>Keep</strong> is on by default. While it is ticked:</p>
<ul>
<li>deselecting features does not empty the panel,</li>
<li>new selections are added to what is already shown,</li>
<li>the panel stays with its layer, even if you click another layer in the
layer tree.</li>
</ul>
<p>Untick <strong>Keep</strong> to make the panel follow the current selection only. <strong>Clear
panel</strong> removes every picture and starts over.</p>
<h3>Large selections</h3>
<p>Pictures are fetched in batches of 25 features. The first batch starts by
itself. When more features are waiting, a bar shows how far the fetch has
come, for example <em>50 of 140 feature(s) fetched, 90 waiting</em>:</p>

Button | Does
-- | --
Next 25 | Fetches the next batch
All | Fetches every waiting feature, one batch after the other. Asks first when more than 100 features are waiting
Stop | Stops the fetch. Features not yet fetched stay waiting


<p>Paths use forward slashes and can go straight into a <code>file:///</code> link.</p>
<p>Example, a list of pictures in an HTML item:</p>
<pre><code>[% array_to_string(
     array_foreach(
       esri_pictures(attribute(@atlas_feature, 'OBJECTID')),
       '&lt;img src="file:///' || @element || '"&gt;'
     ), '') %]
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>The layout shows no pictures.</strong>
Save the project after the export — the folder is stored in the project
file. Check that the folder path has no spaces or non-ASCII characters, and
that the object id field name in the expression matches the layer.</p>
<p><strong>A picture is cut in half at the page break.</strong>
Raise <strong>Maximum distance</strong> under <em>Use smart page breaks</em> to at least the
height of the tallest picture. See <a href="https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#option-b--html-item-with-every-picture">Option B</a>.</p>
<p><strong>Pictures on narrower pages are clipped.</strong>
The HTML item renders at the width of its widest frame. Make all frames the
same width.</p>
<p><strong>Only some features were fetched.</strong>
Large selections are fetched 25 at a time. Use <strong>Next 25</strong> or <strong>All</strong> in the
bar above the pictures.</p>
<p><strong>Error: 498 / 499, or "Invalid token".</strong>
The login has expired. Log in again through the layer's authentication
configuration and click <strong>Try again</strong>.</p>
<p><strong>A thumbnail is upside down or sideways.</strong>
Thumbnails are not EXIF-rotated. Right-click → <em>Rotate thumbnail</em>. The
picture is exported the right way round.</p>
<p><strong>The panel says the layer is not an ArcGIS Feature Service layer.</strong>
The plugin works only with layers loaded through the ArcGIS REST Server data
source, not with WMS, WFS or local copies.</p>
<p><strong>The HTML item is blank in QGIS 4.</strong>
The HTML item relies on a web engine that differs between QGIS 3 and QGIS 4.
Use Option A, or report the issue with your QGIS version.</p>
<p>More details are in the QGIS message log, under the <strong>Esri Pictures</strong> tab
(<em>View → Panels → Log Messages</em>).</p>
<hr>
<h2>Limitations</h2>
<ul>
<li>Attachments are found one relationship step from the layer. Deeper
structures are not discovered.</li>
<li>Exported file names are <code>&lt;OBJECTID&gt;_&lt;n&gt;.&lt;ext&gt;</code> and carry only the
feature's object id, not the attributes of a related record such as date
or surveyor.</li>
<li>The export takes at most three pictures per feature.</li>
</ul>
<h2>Reporting issues and contributing</h2>
<p>Report bugs and suggestions in the
<a href="https://github.com/CHANGE-ME/esri-picture-function/issues">issue tracker</a>.
Please include:</p>
<ul>
<li>your QGIS version and operating system,</li>
<li>whether the attachments are on the layer or on a related table,</li>
<li>the messages from the <strong>Esri Pictures</strong> tab in the log panel.</li>
</ul>
<p>Do not paste service URLs, tokens or authentication ids from internal
services into public issues.</p>
<p>Pull requests are welcome. The code is plain PyQGIS and must run on both
QGIS 3.40 and QGIS 4 — use fully qualified enums such as
<code>Qt.ItemDataRole.UserRole</code>.</p>
<h2>License</h2>
<p>Copyright © 2026 Naturstyrelsen (Danish Nature Agency).
Released under the GNU General Public License, version 2 or later. See
<a href="https://github.com/CHANGE-ME/esri-picture-function/blob/main/LICENSE">LICENSE</a>.</p></body></html><!--EndFragment-->
</body>
</html># Esri Picture Function

A QGIS plugin that shows pictures attached to ArcGIS Feature Service layers,
and puts them into print layouts and atlas.

All traffic goes through the QGIS authentication manager, so services secured
with OAuth2 on an ArcGIS Enterprise portal work without handling tokens by
hand. Attachments on the layer itself and on related tables are found
automatically.

<!-- Screenshot: the panel next to the map, with marked features -->

**Contents**

- [[Requirements](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#requirements)](#requirements)
- [[Installation](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#installation)](#installation)
- [[Quick start](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#quick-start)](#quick-start)
- [[The picture panel](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#the-picture-panel)](#the-picture-panel)
- [[Pictures in a print layout](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#pictures-in-a-print-layout)](#pictures-in-a-print-layout)
- [[Expression functions](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#expression-functions)](#expression-functions)
- [[Troubleshooting](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#troubleshooting)](#troubleshooting)
- [[Limitations](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#limitations)](#limitations)
- [[Reporting issues and contributing](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#reporting-issues-and-contributing)](#reporting-issues-and-contributing)
- [[License](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#license)](#license)

---

## Requirements

- QGIS 3.40 or newer, including QGIS 4.
- A layer loaded from an ArcGIS Feature Service (the *ArcGIS REST Server*
  data source), with attachments enabled on the layer or on a related table.
- No additional Python packages.

## Installation

**From the QGIS plugin repository**

1. *Plugins → Manage and Install Plugins → All*.
2. Search for **Esri Picture Function** and click **Install Plugin**.

**From a zip file**

1. Download the zip from the [[releases page](https://github.com/KlausAgerskov/esri-picture-function/releases)](https://github.com/CHANGE-ME/esri-picture-function/releases).
2. *Plugins → Manage and Install Plugins → Install from ZIP*.

After installation the plugin adds a toolbar with two buttons: the picture
panel and *Copy HTML template*.

## Quick start

1. Add the ArcGIS Feature Service layer to the project. For a secured
   service, pick its authentication configuration when you add the layer.
2. Make the layer active in the layer tree and open the panel from the
   toolbar.
3. Select one or more features on the map. Their pictures appear in the
   panel, and the features are marked green on the map.
4. Click a picture to see which feature it belongs to. Double-click to open
   it in your default image viewer.

---

## The picture panel

<!-- Screenshot: the panel with the batch bar visible -->

### Which pictures are shown

The panel shows the pictures of the selected features in the active layer.
If the attachments sit on a related table rather than on the layer itself,
the table is found automatically. When there are several, pick one in the
drop-down at the top of the panel.

Pictures are always listed under the object id of the feature on the map,
also when they actually hang on a related record. The tooltip of a picture
shows both.

### Keep

**Keep** is on by default. While it is ticked:

- deselecting features does not empty the panel,
- new selections are added to what is already shown,
- the panel stays with its layer, even if you click another layer in the
  layer tree.

Untick **Keep** to make the panel follow the current selection only. **Clear
panel** removes every picture and starts over.

### Large selections

Pictures are fetched in batches of 25 features. The first batch starts by
itself. When more features are waiting, a bar shows how far the fetch has
come, for example *50 of 140 feature(s) fetched, 90 waiting*:

| Button | Does |
| --- | --- |
| **Next 25** | Fetches the next batch |
| **All** | Fetches every waiting feature, one batch after the other. Asks first when more than 100 features are waiting |
| **Stop** | Stops the fetch. Features not yet fetched stay waiting |

### Marks on the map

With **Mark on map** ticked:

| Colour | Means |
| --- | --- |
| Green | The feature's pictures are in the panel |
| Grey | The feature was fetched but has no pictures |
| Yellow | The feature of the picture you clicked |

The marks disappear while the panel is hidden.

### From picture to feature

Clicking a picture flashes its feature on the map. Right-click a picture for:

| Menu item | Does |
| --- | --- |
| Open picture | Opens it in your default image viewer |
| Zoom to feature | Zooms to the feature (pans, for point layers) |
| Select feature | Selects the feature without changing the panel |
| Show attribute form | Opens the feature's form |
| Save as… | Saves the original file |
| Rotate thumbnail | Turns the thumbnail 90° in the panel |

Thumbnails are not rotated by their EXIF tag, because that would slow down
loading considerably. Pictures exported for a layout *are* rotated.

### Cache

Pictures are cached on disk in `esri_attachments` under the system's temp
folder. At start-up, files older than 14 days are removed, then the oldest
files until the cache is below 500 MB. **Clear cache** empties it at once and
shows how much space it uses.

### When the service cannot be read

If inspecting the service fails, for example because a login has expired, a
**Try again** button appears. If the service itself has changed while the
project is open (attachments or a relationship added), reopen the project.

---

## Pictures in a print layout

Neither the picture item nor the HTML item in a layout can fetch pictures
from a secured service. The pictures are therefore exported to a folder
first, with predictable file names, and the layout reads them from there.

### 1. Export the pictures

1. Get the features you need into the panel.
2. Click **Export for layout** in the panel. Every feature in the panel is
   exported, also those still waiting to be fetched.
3. Choose a folder. Use a path **without spaces or non-ASCII characters**
   (æ, ø, å) — `file:///` links in the HTML item are fussy about both.

The export rotates every picture by its EXIF tag and caps it at 1600 pixels
on the long edge. The layout renderer ignores EXIF rotation, and full-size
originals make the exported PDF very large for no visible gain.

### 2. Save the project

**The export folder is stored in the project file.** Save the project after
exporting, or the layout finds no pictures the next time it is opened.

### 3. Set up the layout

Create a layout, enable **Atlas**, and choose the layer as coverage layer.
Then pick one of the two options below.

#### Option A — picture items

Simple, and works in every QGIS version, but with a fixed number of pictures.

1. Add a picture item.
2. Data-define **Image source** with:

   ```
   esri_picture("OBJECTID", 1)
   ```

3. Set **Resize mode** to **Zoom**.
4. Copy the item and change `1` to `2`, `3` … for more pictures.

Features with fewer pictures leave empty frames.

#### Option B — HTML item with every picture

Shows all pictures of the atlas feature in one column, as wide as the frame,
and continues on new pages when needed.

1. Add an HTML item.
2. Click **Copy HTML template** in the toolbar, and paste it into the item's
   **Source**.
3. Set the item properties:

| Setting | Value |
| --- | --- |
| Evaluate QGIS expressions in HTML source | Ticked |
| Frames → Resize mode | Extend to next page |
| Use smart page breaks | Ticked |
| Maximum distance | At least the height of the tallest picture plus the gap — 180 mm with the template's defaults |

If your layer's object id field is not called `OBJECTID`, change it in the
template.

**Picture size.** The pictures follow the frame width automatically.
Portrait pictures are capped by `max-height` in the template (170 mm by
default). Keep `max-height` below the frame height.

**Why Maximum distance matters.** A smart page break looks upwards from the
bottom of the frame for an empty row of pixels, but no further than Maximum
distance. With the default 10 mm it rarely reaches the gap above a picture,
and the picture is cut in half across the page break.

**Several frames.** With *Extend to next page* the item renders at the width
of its widest frame. Keep the frames the same width.

---

## Expression functions

Both functions are in the **Esri Pictures** group in the expression builder.

| Function | Returns |
| --- | --- |
| `esri_picture(oid, n)` | Path to the n'th exported picture of the feature, or an empty string |
| `esri_pictures(oid)` | Array of paths to every exported picture of the feature |

Paths use forward slashes and can go straight into a `file:///` link.

Example, a list of pictures in an HTML item:

```
[% array_to_string(
     array_foreach(
       esri_pictures(attribute(@atlas_feature, 'OBJECTID')),
       '<img src="file:///' || @element || '">'
     ), '') %]
```

---

## Troubleshooting

**The layout shows no pictures.**
Save the project after the export — the folder is stored in the project
file. Check that the folder path has no spaces or non-ASCII characters, and
that the object id field name in the expression matches the layer.

**A picture is cut in half at the page break.**
Raise **Maximum distance** under *Use smart page breaks* to at least the
height of the tallest picture. See [[Option B](https://claude.ai/chat/a55c2a9b-ffd5-4d07-a1b1-9d41ff612f27#option-b--html-item-with-every-picture)](#option-b--html-item-with-every-picture).

**Pictures on narrower pages are clipped.**
The HTML item renders at the width of its widest frame. Make all frames the
same width.

**Only some features were fetched.**
Large selections are fetched 25 at a time. Use **Next 25** or **All** in the
bar above the pictures.

**Error: 498 / 499, or "Invalid token".**
The login has expired. Log in again through the layer's authentication
configuration and click **Try again**.

**A thumbnail is upside down or sideways.**
Thumbnails are not EXIF-rotated. Right-click → *Rotate thumbnail*. The
picture is exported the right way round.

**The panel says the layer is not an ArcGIS Feature Service layer.**
The plugin works only with layers loaded through the ArcGIS REST Server data
source, not with WMS, WFS or local copies.

**The HTML item is blank in QGIS 4.**
The HTML item relies on a web engine that differs between QGIS 3 and QGIS 4.
Use Option A, or report the issue with your QGIS version.

More details are in the QGIS message log, under the **Esri Pictures** tab
(*View → Panels → Log Messages*).

---

## Limitations

- Attachments are found one relationship step from the layer. Deeper
  structures are not discovered.
- Exported file names are `<OBJECTID>_<n>.<ext>` and carry only the
  feature's object id, not the attributes of a related record such as date
  or surveyor.
- The export takes at most three pictures per feature.

## Reporting issues and contributing

Report bugs and suggestions in the
[[issue tracker](https://github.com/KlausAgerskov/esri-picture-function/issues)](https://github.com/KlausAgerskov/esri-picture-function/issues).
Please include:

- your QGIS version and operating system,
- whether the attachments are on the layer or on a related table,
- the messages from the **Esri Pictures** tab in the log panel.

Do not paste service URLs, tokens or authentication ids from internal
services into public issues.

Pull requests are welcome. The code is plain PyQGIS and must run on both
QGIS 3.40 and QGIS 4 — use fully qualified enums such as
`Qt.ItemDataRole.UserRole`.

## License

Copyright © 2026 Naturstyrelsen (Danish Nature Agency).
Released under the GNU General Public License, version 3. See
[[LICENSE](https://github.com/KlausAgerskov/esri-picture-function/blob/main/LICENSE)](https://github.com/KlausAgerskov/esri-picture-function/blob/main/LICENSE).
