# GenerateMasters for PixInsight

GenerateMasters turns astrophotography light frames and calibration frames into calibrated, registered and integrated **linear master images** in PixInsight. Choose your image folders, review the detected inputs, and work through frame and master review before saving the results. Your original images remain unchanged.

## What it does

- **Finds your frames:** scans folders and subfolders, reading FITS headers to identify the target, filters, exposure times and camera settings.
- **Matches calibration:** selects compatible darks, flats and dark-flats. Light darks match the light exposure; flats match the filter; dark-flats match the flat exposure. Camera settings, image dimensions, binning and sensor temperature are checked.
- **Reuses or builds calibration masters:** uses matching existing master darks, or prepares calibration masters from compatible raw frames.
- **Calibrates and reviews lights:** measures frame quality and lets you inspect and accept or exclude frames before integration.
- **Aligns and stacks:** registers accepted lights to a common reference and integrates them into a master for each filter and exposure group.
- **Combines bracketed exposures:** for a single target or each mosaic panel, HDRComposition combines matching long and short masters by filter and scale. Review the linear result and masks before saving. If a short master is missing from an expected bracket, GenerateMasters flags the gap and keeps the long master. Clear **Combine multiple exposure lengths with HDRComposition** to keep separate stacks.
- **Supports optional 2× drizzle:** produces masters at twice the width and height, with normal masters retained for comparison, when supported by your PixInsight build.
- **Resumes interrupted work:** keeps processing records and verifies completed stages so a resumed run can reuse valid results.

The results include linear masters in XISF format, low and high rejection maps, and processing records. GenerateMasters pauses for final master review before saving the approved results. The masters are ready for subsequent image processing; they are not stretched or finished images.

## Requirements and compatibility

- macOS or Linux.
- PixInsight 1.9.4 or later, with support for the native processes required by the selected workflow.
- Node.js **26.13.1 or a newer Node 26 patch**, installed separately. The GenerateMasters update includes its supporting JavaScript libraries.
- Sufficient free space for working images and final masters.

**GenerateMasters 0.4.18** shows the installed version beside GenerateMasters in the main window and in the Process Console. It supports PixInsight 1.9.6 build 1730 alongside [PixInsight 1.9.6 Lockhart build 1729](https://pixinsight.net/dev/index.php?articles/pixinsight-1-9-6-build-1729-released.41/) with runtime checks for measurement, calibration, registration, local normalization, integration and optional drizzle. Earlier supported builds keep their existing paths. Native verification on 1729 and 1730 is pending. For bracketed exposures, include matching darks for each exposure length.

Install core builds separately. Run the updater from the installed PixInsight application. On 1729 or 1730, use Blink automatic stretch for wide black margins and open Markdown reports through **File → Open Location**. Panel reports show the extra accepted lights needed to match the largest stack per filter and exposure. Check any missing FILTER entries against capture logs.

After publishing a calibrated mosaic on 1729 or 1730, optionally inspect a solved copy of one channel with **MultiscaleGradientCorrection** when available. Check MARS coverage and flux calibration before comparing gradients around empty corners. Close the copy without saving. No correction runs automatically.

In **Master acceptance** on 1727, 1729 and 1730 you can inspect a detached copy with HDRMultiscaleTransform or LocalContrastTransformation when available. Choose **Open inspection copy**, then select **Linear** and **Real-Time Preview** in the native controls. Close the copy and resume GenerateMasters. The standard master and rejection maps inspection remains the default.

New publications include Markdown reports. Use **Master-review.md** for filter totals and trail coverage, **Panel-review-*.md** for integration time across panels, and **Mosaic-review.md** for grid errors after stitching. Add them as document references alongside your image references in a PixInsight Library. Existing publications remain intact.

New measurements on builds 1725, 1727, 1729 and 1730 request the native trail detector. The **Trails** column appears when counts are available. A dash indicates an unavailable count. Positive counts enter flagged review. **Accept recommendations** retains a frame with only a trail warning. If two registration candidates score equally, fewer trails wins when all candidates have counts. A pinned reference takes precedence.

In Blink, add just the prepared XISF copies without subfolders. On 1725, 1727, 1729 and 1730, select one filter, inspect suggested rejections and use Hough or Ridgelet to check for trails. Move unwanted copies into **Rejected** or copy each reviewed frame into exactly one of **Approved** and **Rejected**. Reopen GenerateMasters and apply the matching option. Selecting a suggestion alone leaves your stack unchanged.

## Install and update

1. Install Node.js 26.13.1 or a newer Node 26 patch.
2. In PixInsight, open **Resources → Updates → Manage Repositories → Add** and enter this address, including the final slash:

   ```text
   https://dan-01.github.io/pixinsight-generatemasters/updates/
   ```

3. Choose **Resources → Updates → Check for Updates** and apply GenerateMasters.
4. Exit PixInsight, confirm installation of the downloaded update, and restart.
5. Open **GenerateMasters** from the **Script** menu. Confirm that the main window and Process Console show **GenerateMasters v0.4.18**. If a supported Node.js 26 patch is not detected, select its executable under **Advanced**.

Future versions arrive through the same **Check for Updates** command. After updating, close any open GenerateMasters dialog and reopen the updater-installed copy. Previously measured stages can resume without trail counts. For trail measurements on an existing project, use a separate new output folder. Current releases are unsigned, so PixInsight may ask you to confirm the download.

The previous raw GitHub address also continues to work as a fallback:

```text
https://raw.githubusercontent.com/Dan-01/pixinsight-generatemasters/master/updates/
```

Use one GenerateMasters repository address in PixInsight to avoid duplicate update entries.

If GenerateMasters is missing from the menu, use **Script → Feature Scripts** to add `<PixInsight>/src/scripts/GenerateMasters/pixinsight/`. An earlier manually registered copy may produce a duplicate menu entry; use the copy installed by the updater for automatic updates.

## Use GenerateMasters

1. Choose the **Lights folder** for one target.
2. Choose the **Darks / flats folder** containing compatible calibration frames or existing master darks. Subfolders are searched, and calibration frames beside the lights are also found.
3. Optionally choose **Save masters to**. Leaving it blank creates a masters folder outside the input folders.
4. Select **Review inputs** to check the detected groups, matching calibration and storage requirements.
5. Select **Generate / resume masters**, review the measured frames when prompted, and inspect the resulting masters and rejection maps before accepting them.

To inspect one measured frame, select its table row and choose **Individual frames → Open selected calibrated frame**, or double-click the row. GenerateMasters saves your review and pauses the prompt so the image opens in PixInsight with normal zoom and display controls. Reopen GenerateMasters and choose **Generate / resume masters** to return to the same frame and saved notes. Opening a frame does not accept it. **Open selected master and maps** works the same way during final master review. This requires GenerateMasters 0.4.10 or later.

Mixed light exposures are handled separately. For example, 600-second luminance and 300-second colour frames use their own matching darks. When building calibration masters from raw frames, provide at least three compatible darks per required exposure, plus three flats and three matching dark-flats per filter.

GenerateMasters **0.4.11** fixes a publication error when processing in the current PixInsight instance. If an earlier run stopped while saving masters with a missing result-file error, update and choose **Generate / resume masters**. Verified stages and saved review decisions are reused.

Keep personal configuration, source frames and saved masters outside the installation folder.
