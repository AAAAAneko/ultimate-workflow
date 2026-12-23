# WellMix · Ultimate Workflow

[Open the workstation](https://aaaaaneko.github.io/ultimate-workflow/) · [中文使用说明](#中文使用说明) · [Classic Plate Planner](https://aaaaaneko.github.io/plate-planner/)

Plan a plate and build a run sheet for the wells you actually use. A workflow can contain just one operation. The site runs locally in your browser without an account, a server database or external JavaScript.

## Start with a plate

1. Choose **6**, **24**, **48** or **96**. Set the project name and date under **Project details**. Select wells by tapping or dragging. Use **Set density**, **Set group**, or both in either order. Use row and column headers to select repeats.
2. Open **Workflow**. Click a tool to add a step, or drag it onto the list. Click a step to edit it. Drag steps to reorder them or use the arrows on a phone. Step order controls the calculations. Start times are labels.
3. Choose a scope for each step. **By group** follows the selected conditions. **With density** follows all wells with a numeric density, including zero. **Pick wells** can include ungrouped wells with a recorded density. Review fixed wells after reassigning groups. Duplicating a step clears its destination.
4. Open **Run sheet**. Select **English** or **Chinese** independently of the interface. The preview, copy, HTML, CSV and print actions use that language. Names, identifiers and notes remain as entered. A legacy Chinese snapshot needs to be recreated for an English table. The original stays in the design JSON.

### Examples of different paths

| Experiment | Steps to add | How to assign wells |
| --- | --- | --- |
| Only seeding | Cell seeding | Choose one step or a suspension dose plus a separate top-up. Use a medium-only blank for cell-free wells. |
| Only encapsulation | Encapsulation | Select the sample type and matrix. This can be the first and only step. |
| Different treatments | Cell seeding, then transfection for one group and drug treatment for another | Set each treatment to its own wells. Untreated wells can stop at seeding. The sheet groups paths by well. |
| Transfer after knockdown | Transfection on a source plate, then encapsulation on a destination plate | Finish the source step, add or select the destination plate, assign the new layout and choose the earlier step under **Cell source**. Enter recovery data separately. |
| Readouts | Add just the assays needed | Each assay can cover its own subset. Secondary-only controls count toward secondary and separate DAPI volumes, never the primary mix. |

## Multiple plates and seeding densities

- **Add plate** creates a separate 6-, 24-, 48- or 96-well plate in this experiment. For example, add two 96-well plates to a 6-well source plate. Name them by purpose or time point. Select a tab to switch plates and use **Manage** to rename or remove one. The empty first plate has a format selector.
- **Duplicate** copies the layout, densities and sample to a new plate of the same format. Include the workflow if needed. The copy has independent steps. Links inside it point to the copied steps. Links to other plates keep their original source. A plate in use as a source cannot be removed until unlinked.
- **Copy to another plate** keeps the source intact. Open **Batch actions** and tick steps in the workflow or use **Select all**. Drag any checked step to another plate to append the selection in source order. An unchecked step copies on its own. For several destinations, choose **Copy to another plate**. Set the insertion point together or per plate. Review possible duplicates on overlapping wells before copying. A failed validation leaves all destinations unchanged. Historical snapshots stay on their original plate.
- **Undo** in the confirmation reverses the whole copy. You can also use **Undo** at the top of the current tab before reloading. A new edit dismisses the copy shortcut.
- **Plate navigation** shows a draggable scrollbar and left/right buttons only when the tabs overflow. You can also swipe or scroll horizontally. When the scrollbar has focus, Home and End reach the first and last plate.
- Each copy has its own parameters and time label. The destination keeps its layout, recorded densities, sample and existing steps. Counts and volumes are recalculated for the assigned wells. Check volume settings when plate formats differ. Choose new fixed wells if the original positions cannot be used. Missing groups can be mapped in the dialog or assigned afterward. Cell-source links are rebuilt only within the copied set. If a source is omitted, reselect it and check the concentration. Recovered counts are left blank.
- Each plate keeps its own wells, cell line, passage, medium and ordered steps. The project, date, notes and group definitions are shared. To change a condition for just one plate, duplicate the group and assign that copy to those wells.
- **Top up by group** uses an optional final culture volume from each condition. A seeding step can override it for that plate. Clear the override to inherit the shared value. Names are never parsed for volumes. The well CSV lists condition defaults. The run sheet lists the applied targets.
- Enter a common suspension volume and check each group’s final volume. Suspension extras apply per density batch. Only sample wells receive top-ups. Check for separate medium additions in older workflows before switching modes.
- When pooling compatible seeding steps, check one list of tubes and a top-up table by group. Identical allocations share a row. Mark each plate after dispensing and topping up. The bench export shows pooled preparations once. Single-plate details retain the allocations.
- Groups and densities are independent. Select wells and choose **Set density** to record cells per well, even without a group. Zero denotes a medium-only blank. A missing value is unknown. The density view colors the same value identically across conditions. Tap a density badge to select all wells with that value.
- **Set group** changes the assignment only. Under **Clear…**, choose **Clear groups only**, **Clear densities only** or both. Removing a group preserves its recorded densities on every plate. Old assignments are kept on import. To remove an unwanted Control label from an old design, select those wells and clear groups only.
- When densities are recorded, new **Cell seeding** steps default to **With density**. Each distinct value gets one batch and its own extra allowance. Grouped wells without densities are listed as excluded. Choose **All used** to require a density for every used well when seeding from the map. Existing steps retain their selection. To switch a manual step, choose **Seeding density source → Use recorded well densities**.
- For later operations **All grouped** includes only assigned conditions. Use **With density** or **Pick wells** to include ungrouped wells. Split steps if stocks, media or per-well volumes differ.
- **Export** offers a combined HTML run sheet, a sectioned CSV of all steps and a rectangular CSV of all wells. The last file has one row per physical well, with plate ID, name, format and density. Three plates of 6, 96 and 96 wells yield 198 rows plus a header. An empty field and a zero are distinct. Per-well data reflect the layout record. Step reports retain any manual overrides.
- The full report lists each plate once. A single-plate run sheet also includes relevant upstream steps. A source link records provenance. Enter the recovered stock independently. Starting volumes and yields are not inferred across plates.

## Reusing a design and planning a schedule

- **Templates** saves an independent copy of all plates, parameters and notes in the current browser. Use a template to start a new experiment with a new date. Check the original stock values and notes. Confirming replaces the open design and clears local progress and sharing. Save your current JSON first if you need it later. A template is local and can be lost when site data is cleared.
- Open **Run sheet → Set start time** or click the project name. Enter the local date and time at 0 h. **Timeline** displays actual calendar times for elapsed steps. Each step time is the start. An optional incubation duration adds the planned end for alamarBlue and live cell staining. Leaving the clock blank preserves relative times. Free text stays unscheduled.
- In **Combine batches**, choose fixed extra wells or a percentage. The percentage uses sample wells per tube and rounds each result up to a whole well. For example, 10% of 54 gives 6 extra wells (11.11% effective). This replaces the original per-plate extras. The default remains the sum of the original extras.
- **More** contains import, quick tools and the reagent library. In Run sheet it also offers a temporary preview of another design.

## Working from a run sheet

- The first step opens the tool list automatically. On a populated plate, expand **Add steps** below the workflow or **Batch actions** above it. Extra wells stay visible. The transfer minimum and instrument controls are under **Pipetting settings**. Plate tabs summarize timing and task without changing plate names.
- **Edit** opens the original plate and step. **Back to sheet** restores the view and row. Editing the design invalidates previously confirmed shared preparation. Check it again before exporting.
- **Bench mode** shows one task at a time with a plate map and a task selector. Check off shared tubes separately before dispensing on each plate. The sheet and Bench mode show separate counts for shared tubes and plate steps. Completing a task enables local tracking. Reopen Bench mode to resume. A temporary preview keeps its own progress until you exit.
- **Design check** appears on the sheet and before export when an entry needs review. Check missing inputs, time conflicts, volume warnings and potential repeated transfers. Select a step in the live sheet to edit it. A flagged repetition may be intentional.
- **Track progress** is optional. Check completed steps in the current design. Counts follow the selected plates. Edited steps need review. Copies start unchecked. Checks stay in this browser across reloads, outside design files and reports. Starting a new design or importing one clears these checks. Use **Preview another design** for read-only review.
- **Export sheet** shows the selected plates, language, view and current preparation mode. **Bench sheet** keeps primary transfers, deviations and warnings. In Timeline, matching additions to existing medium can share a display table, with repetitions per plate. The plates remain separate. **Full report** keeps individual calculations and alternatives. **Save design** downloads an editable JSON for every plate.
- To stop autofill, select **My recipes → Personal presets → Remove local presets → Remove**. Existing steps and saved recipes stay in place. Matching quick tool values are cleared.

## Reading the plate and run sheet

- In **Volume** or **Both**, **Culture target** shows each condition’s final volume before steps exist. New seeding steps use **Top up by group** when selected wells have targets. Existing steps keep their settings. **After step** shows expected liquid volume at the selected step. Without targets, existing workflows open on the step view. A dash means unset or unknown, never zero.
- Dashed amber rings identify missing or different volumes at the end of seeding and initial top-ups. Expand the check to locate wells and review the relevant step. Intentional step overrides appear separately. Intermediate doses and subsequent assays are excluded from this comparison. **Both** shows density above the selected volume in µL.
- Bench mode and completion checkboxes check the shared tubes and previous steps that affect the same wells on the same plate. If something is unchecked, go back or confirm just this step. Previous tasks stay unchecked. Reviewing a completed task leaves it checked. Use **Undo completion** to change its status.

- The blue tab identifies the active plate. Selected wells have a violet outline and a corner marker. Assignment colours stay as entered. **Zoom** enlarges a 48- or 96-well layout. **Fit** returns to the overview.
- In **Timeline**, use the time and plate directory to jump between sections. Narrow screens have a drop-down instead. The highlight tracks your reading position. It does not mark a step complete.
- For adjacent, nonoverlapping alamarBlue additions at the same time and percentage, a compact table shows the existing volume, addition per well, pipette, repetitions and total. Select a row to locate the wells. Original steps are available under **Step details and calculations**.
- The compact table is limited to exact one-draw additions using tracked volumes, with no extra wells, incubation, special instructions or warnings. It does not combine physical batches. Full report CSV and design JSON keep the individual records. The printable report omits navigation and retains warnings.

## Previewing and sharing preparation across plates

- **Run sheet** opens on **All plates** for multi-plate designs. Choose a subset, open a thumbnail for the full plate record or use **Timeline** for steps grouped by their start time. **Single plate** shows tube numbers and allocations for shared steps. Choose **See shared batches** for the recipes. Other steps keep their own quantities. A one-plate experiment opens directly on its own sheet.
- Enter elapsed times such as `0 h`, `48 h`, `30 min` or `Day 2` in the step time field. Free text and blank times remain separate after timed steps. Step names and incubation durations do not set the schedule.
- **Combine batches** appears only for compatible steps on at least two selected plates. Candidates include matching cell seeding steps (specified cell line, passage, medium, stock and densities), live cell stains and final-volume alamarBlue premixes. Times must match. Untimed first seeding steps can be reviewed together. Direct additions stay separate.
- Confirm shared timing and stocks first. The default extra wells per batch sum the selected plates’ extras. An edited value replaces that sum once per batch. The sheet recalculates each density separately, lists each plate’s allocation and replaces the individual recipes. **Separate** restores them. The browser restores confirmed groups, selected plates and extras after reload if the design still matches. Changing the selection or editing the design resets sharing. Temporary previews and design JSON do not carry these settings.
- Export HTML, CSV, copy or print from **Run sheet** for the current view. **Save design** keeps all original plates and steps. Use **Export sheet** in this view. **More → Preview another design** opens a local design JSON without replacing or saving over the current experiment.

## Selection, timing and staining

- Drag from an unselected well to add a rectangle. Start on a selected well to remove a rectangle. This changes the selection only. It preserves the assigned groups. The same gesture works in **Pick wells** for used wells. On touchscreens use the normal plate view for dragging. Zoomed view uses touch for panning.
- **Live Cell Staining** groups the stock and final in-well concentrations under **Calcein AM** and **DRAQ5**. The calculation accounts for retained dye-free liquid.
- In the workflow and Quick tools, select a unit with a down arrow to change it. Fixed units have no arrow.
- **alamarBlue → Incubation time** is optional. Enter a duration in hours or minutes. Changing the unit converts the value. It appears on the run sheet and in quick calculations without changing the mix or scheduling later steps.
- **IF** shows three options at the top of the editor and in Quick tools. Select **Antibodies**, **Phalloidin** or **Both**. For Phalloidin alone, select LunaGel or 2D to load the corresponding dilution. DAPI is optional. Fluorescent Phalloidin labels F-actin directly without a secondary antibody. The imaging channel is recorded separately from dye identity. A warning appears if Phalloidin and an antibody use the same selected channel. Choose both for the same sample wells and time point. Primary antibodies, secondaries, Phalloidin and DAPI each have their own preparation table. DAPI is counted once. Secondary-only controls contribute to secondary and DAPI totals only. Add separate steps for different wells or times.

## Reopening designs across versions

Save **Save design** before changing devices or updating a local copy. Use **More → Import design / presets** to reopen the design. Keep an original backup. Download the reagent library and personal presets separately for reuse. HTML, CSV and PDF are reports for reading.

The site reads unversioned designs and `WellMix-Design` versions 2–5. Per-condition volumes, grouped top-ups and step overrides use v5. Earlier layouts retain their compatible version (v2–v4). Open v3–v5 on the web. Mac app 1.0.0 reads through v2. Website and Mac storage are separate. Unsupported versions and steps stop the import before replacing the current design.

For contributors adding a new antibody or assay, keep existing IDs stable. Give new optional fields safe defaults. For structural changes, increment the schema and add a migration. Test old designs by importing, exporting and reopening them. Compare well assignments, recipe references and preparation totals.

## Samples and the reagent library

Choose **Sample and medium** for the current plate. Record the cell line and passage number, then select or create a medium. Individual plates keep separate sample metadata.

- **Reagent library → New recipe** stores a medium, blocking buffer, wash buffer or other buffer. Enter a descriptive name, a multiline ingredient list with concentrations and amounts, and optional final volume, lot and notes. Search by name or lot.
- A step can point to a different medium, for example after a medium change. Attach blocking and wash buffers separately in **IF antibodies** or **Phalloidin**. A recipe link records identity only and does not change any numerical inputs.
- Click a linked name to inspect its recipe. **Save as new revision** preserves old references. Select the new version explicitly in experiments that use it.
- Run sheets display only the name and revision. HTML links open the corresponding item on the published site in a browser containing that library. No formula is embedded in the link. Printed records and CSV keep the labels. For offline use, rely on the stored name and revision.
- **Export library** creates a separate private JSON with complete recipes. On another device, use **Reagent library → Import library** and import the experiment design separately. A design backup contains linked IDs and titles, without library ingredients. Importing an identical revision is safe. A conflicting revision is rejected.

## Calculation notes

- Only wells in the selected scope count. Each step has its own extra allowance and pipette minimum. For a cell suspension, stock volume in µL equals cells per well × batch wells × 1,000 ÷ measured cells/mL. Top-up volume equals final volume minus suspension dose.
- Liquid volume follows the order of steps on each well. Medium and gel remain separate. For **alamarBlue** additions, follow earlier steps to group wells by starting volume. The table shows the amount per well, pipetting deviation and final volume. Extra wells apply to each distinct volume. If a volume is unknown, check the listed positions or use separate steps with measured volumes. Drug additions still need one starting volume per step.
- **Drug treatment** supports full replacement and addition to existing drug-free medium. For an addition, fresh volume equals final minus existing volume. The fresh solution concentration is final concentration × final volume ÷ fresh volume. Use a separate step for each recipe.
- **alamarBlue** distinguishes percentage relative to existing medium from percentage of final volume. **IF antibodies** and **Phalloidin** keep DAPI separate. Use **Quick tools** for stand-alone calculations, including IF by final volume.
- **DharmaFECT** and **LunaGel** offer editable manufacturer examples for 6 and 96 wells only. Click **Load example** to use them. A dose, cell count, exposure setting or stiffness is never inferred from a cell type. Other plate formats use manual inputs.
- **Transfection** calculates a forward-transfection medium replacement. The two tube subtotals include their respective stocks. Both are subtracted from the final volume to determine the remaining complete medium. Set the actual reagent dose and duration yourself. The 24 h and 48 h buttons are shortcuts. The entered time is recorded without scheduling the next step.
- **Encapsulation** distinguishes a pellet with no residual liquid, a single-cell suspension and preformed spheroids. Sample liquid displaces part of the final gel. Extra wells increase premix and overlay, while the spheroid count and carryover reflect actual wells. For LunaGel, the calculator splits the remaining volume by the entered ratio and shows the resulting ECM strength. Direct suspension and carryover are volume estimates. Target stiffness is a label in kPa. Crosslinking settings are separate notes.
- **Collagen I and Matrigel** use lot-specific stock concentration, target concentration and an explicit volume for other components. The remaining diluent is the final gel volume minus sample liquid, ECM and other components. Verify material compatibility and gelation separately.
- **Preparation tables** show the target and the pipette settings together. Δ shows the signed difference between their sum and the unrounded target for that component or batch. The main plan minimizes the batch discrepancy among the options compared, then component deviations and transfer count. The planner can reuse a setting for multiple draws of the same component. Repeats count as separate draws.
- Open **Fewer draws** to compare a shorter option when one is available. Use one complete plan per mix. Preparation and per-well transfers are counted separately for single-channel pipettes. Extra wells affect preparation only. Ready-to-use liquid is shown as a supply requirement alongside the per-well amount. **Calculation details** retains the original recipe. HTML exports keep the expandable comparison, and CSV and copied text label the two plans separately. Older designs remain readable and open with the same smaller-deviation plan first.
- **Estimated seeding density** uses the selected settings for intermediate dilutions, the stock fraction of the batch and the suspension volume dispensed per well. It assumes uniform mixing. The percentage compares unrounded estimated cells per well with the target. A separately dispensed medium top-up adds no cells. Estimates do not account for real transfer error or change downstream calculations.
- **Pipette settings** shows the Sartorius Tacta single-channel ranges and increments used for all plans. Verify your instruments before using these readings. More transfers can add handling error. Calculations use unrounded inputs. Suitable dilution calculators show intermediates for small transfers. Transfection and matrix mixes flag low volumes for review without inventing a new diluent or formulation.

### Reference material

Manufacturer examples were transcribed from the Dharmacon *DharmaFECT siRNA transfection protocol*, Table 1, and the Gelomics *LunaGel Bovine Bone Gelatin, High Stiffness* data sheet, SKU0009, revision 1, page 2. For instrument increments see [Sartorius Tacta manual, Table 2](https://www.sartorius.com/download/15526/man-tacta-llh6000-e-data.pdf#page=17). Review your own product instructions and validated lab settings before use.

## Save, transfer and share

- **More → Manage data → Download backup** creates a local, unencrypted `WellMix-Backup-1` JSON covering the saved design, progress, shared batches, templates, presets, reagent library, recipes, quick tool drafts and preferences. The displayed date records a download request. Check the file in Downloads and store a private copy on another device.
- **Restore backup** validates the file and asks before replacing all saved WellMix categories, including those empty in the backup. Close other WellMix tabs first. Use **Clear local data by category** for selective removal. Removing a design clears its progress and sharing. Removing a preset leaves values already copied into steps or drafts intact. Use **Save design** for an individual editable experiment.

- **HTML** includes a color plate map, well paths, preparation tables and warnings. Open the file offline or print it to PDF. **CSV** is a sectioned record for spreadsheets. Incomplete steps are labeled. **JSON** restores the full editable design, all plate formats and entered values via **Import**.
- To set defaults on this device, enter values in **Quick tools**, open **Personal presets → Save quick tool settings as presets**, review the fields and choose **Save in this browser**. Blank inputs preserve earlier defaults. Existing steps keep their values.
- **My recipes → Personal presets → Import presets** accepts a private `WellMix-Presets-1` JSON file. Review values and choose **Import into this browser**. New matching steps use those values. **Reapply presets** updates an existing step. Presets hold starting and final concentrations with units for Calcein AM and DRAQ5, IF dilutions, the optional Phalloidin imaging channel, alamarBlue percentage, suspension dose and secondary locations. Older files without dye concentrations still work. If presets are already active, use the partial update button to keep other local settings. They do not include personal transfection or matrix protocols. To reuse an entire custom workflow, export the design JSON.
- This GitHub Pages site and repository are public. Personal settings and designs stay in browser storage. Other users of the same browser profile and scripts on the same web origin can access that storage. Private browsing or clearing site data may remove it. Back up locally and review exports before sharing. Keep private presets, designs and source PDFs out of the repository.

## 中文使用说明

配液表并排显示理论量和移液操作。每项的 Δ 等于该项读数合计减去未舍入的理论量。主表优先减小整批体积偏差，然后比较各组分偏差和取液次数。相同组分可按同一刻度连续移取时用 × 标出，每次取液单独计数。配液次数和实际分装次数分开计算，预留孔不计入分装。可直接使用的液体显示备液量和每孔用量，无需单独移取整批。

可以减少取液次数时，展开「简便移液」比较备选方案。每份配方只选一套操作。展开「计算详情」可核对原始配方。HTML 保留折叠区，复制文本和 CSV 分别标明主方案和备选方案。旧实验文件仍可导入，打开时统一优先显示偏差较小的方案。

「预计接种密度」按各次移液枪读数估算，计入中间液稀释、整批悬液中的细胞原液占比和每孔悬液分装量，假设悬液混合均匀。单独补加的培养基不增加细胞数。偏差按未取整的预计每孔细胞数与目标值计算，不含实际移液误差。

读数按 Sartorius Tacta 单道移液枪的量程和步进计算。使用前请核对枪型。拆分可能增加操作误差。配方和后续步骤始终按理论值计算。

1. 在「孔板布局」选 6、24、48 或 96 孔，点击或拖选孔位。可单独填写「接种密度」或「填入条件」，也可先后记录两项。每块板单独保留布局与流程，共用条件定义和项目信息。
2. 在「编排步骤」只添加本次要做的操作。「活细胞染色」按 Calcein AM 和 DRAQ5 分组，每组分别填写起始浓度和孔内终浓度。工作流和快捷计算中，点击带向下箭头的单位即可切换。可以只接种、只包埋，或为不同组分别安排转染、药物处理和检测。按组选择会跟随布局重算。点「复制步骤」后重新选组，适合设置不同的处理时长、剂量或目标刚度。电脑可以拖动排序，手机可用上下箭头。
3. 在 6 孔和 96 孔的转染或 LunaGel 步骤里，点击「载入示例」才会填入厂家参考值，之后均可编辑。时长可选 24 h、48 h 或手填。包埋按细胞沉淀、单细胞悬液、球体分别计算。目标刚度与交联记录分开填写。Collagen I 与 Matrigel 只按输入的批次浓度和体积核算。
4. 如需在 KD 后转板，先填写来源板上的转染步骤，再添加或切换目标板、布板，在接种或包埋步骤的「细胞来源」中选前面的步骤。回收后重新计数，原孔液量不会带到新板。清单会附上关联的上游步骤。
5. 「实验清单」可选中文或英文，支持复制、下载 HTML 和 CSV、打印或另存 PDF。手填内容保留原文。需要日后修改时，导出「保存设计」。同一个实验的所有孔板共用一份设计文件。
6. 在「快捷计算」填写参数后，点「个人预设 → 将快捷计算参数存为预设」，核对后保存到此浏览器。空白项保留先前的预设值。也可从「我的配方 → 个人预设 → 导入个人预设」选择自己的 JSON，核对后点击「导入到此浏览器」。新步骤会自动使用对应预设，已建步骤可点「重填个人预设」。预设可保存 Calcein AM 和 DRAQ5 的起始浓度、孔内终浓度和单位，以及 Phalloidin 成像通道。旧文件仍可导入。已启用预设时可以只更新活细胞染色预设和文件中提供的 Phalloidin 通道，保留其余本机设置。不同浏览器和手机需要分别导入。公开仓库请勿上传个人文件。

### 一次实验使用多块板

1. 在空白布局选择第一块板的规格。点「添加孔板」再选 6、24、48 或 96 孔。比如一块 6 孔来源板，加两块 96 孔检测板。按用途或时间点命名，点击上方板名切换。「管理」可以改名或移除孔板。被其他板作为来源引用时，要先解除关联。
2. 同规格的板可直接「复制板」，带入布局、密度和样本，也可连同步骤一起复制。副本中的板内来源指向复制后的步骤，跨板来源沿用原来选择的来源板。
3. 每块板的孔位、密度、细胞系、传代数、培养基和步骤分别保存。实验日期、项目备注和条件定义共用。需要单独改变某块板的条件时，复制条件后再分配给对应孔位。
4. 选孔后点「接种密度」，不需要先选实验条件。密度为 0 表示只加培养基，未填表示未知。切换到「密度」视图，相同密度的孔使用相同颜色，点击密度标签可一次选中这些孔。切回「条件」视图可选中仅有密度的未分组孔。
5. 新增「细胞接种」步骤时，如已记录密度，默认选择「已填密度」。每种密度分别配液、分别加预留。已分组但没有密度的孔会列为未计入。按孔位计算时，改选「全部已用孔」会要求补齐所有已用孔的密度。旧步骤保留原设置，可在「接种密度来源」切换为「按孔位记录分批计算」。后续处理按「已分组孔」执行时不会纳入未分组孔，必要时可选「已填密度」或「指定孔位」。
6. 「导出」可下载全部板的图文清单、步骤 CSV 和逐孔 CSV。逐孔表保留板编号、板名、规格、孔位和布局中记录的密度，空值与 0 分开。手填覆盖值见步骤清单。6 + 96 + 96 孔板会得到 198 行数据和一行表头。整套清单的上游步骤只列一次，单板清单附上关联的来源步骤。

**按组补液与后续检测**

- 在「孔板布局」编辑实验条件，选填「培养终体积」。同一条件的默认值由各板共用。条件名称只作标签，旧设计不会根据名称推算体积。
- 在「细胞接种」选「悬液后按组补液」，填写统一的每孔悬液量。每组终体积可在当前步骤单独修改，清空后沿用条件默认值。按密度配悬液时每批另加预留，补液仅计实际实验孔。旧流程请核对原有补液步骤。逐孔 CSV 列出条件默认值，实际采用的数值见步骤清单。
- 对兼容的接种步骤启用跨板合并后，相同分装记录合并显示，补液表按各板实际孔位列出。按管完成配液，再按板核对分装和补液。实验操作版只列一次合并配液，单板详情保留本板分配量。
- alamarBlue 补加模式选「跟随前序步骤」，各孔按已知液量分行，表中列出加样量、移液偏差与终体积。预留按每种液量分别计算。已有液量未知时，核对提示中的孔位，或按实测值分步填写。

**复制到已有孔板**

在「当前流程 → 批量操作」勾选步骤或点「全选」，把任一已勾选步骤拖到目标板，就能按原顺序整批追加。拖动未勾选的步骤只复制该步。点「复制到其他板」可同时选择多块目标板，统一设置插入位置或逐板调整。相同操作覆盖同一批孔时，请核对重复提示。任一目标板未通过校验时，所有板都保留原状。旧版只读记录保留在原板。

点击复制提示中的「撤销」可以一次撤回整批复制。提示消失后，可在原标签页顶部使用「撤销」。新的编辑会关闭复制提示，刷新页面会清空撤销历史。

板名显示不全时，标签下方会出现横向滚动条和左右按钮。可以拖动滑块、点击两侧按钮，或用触控板横向滚动。聚焦滚动条后按 Home 或 End 可跳到两端。

两板的步骤参数和时间点各自独立。目标板保留原有布局、密度、样本和步骤，按目标孔位重新计算。若板型不同，请核对每孔体积和试剂用量。指定孔位不匹配时需重选。目标板缺少分组时，可在复制窗口指定对应组，或复制后再选。只有一起复制的细胞来源才会在目标板重新关联。来源未复制时，请重新选择来源并核对浓度。实测回收量留空。

调整条件不会改变密度。「清除…」可单独清除条件、单独清除密度，或同时清除两项。旧设计中的分组会保留。如果有旧版自动填入的 Control，请选中相应孔位，点击「清除… → 仅清除条件」。

### 编辑、执行与导出

- 空流程自动展开步骤菜单。已有步骤时，从列表下方的「添加步骤」打开工具。额外预留孔数直接显示，移液下限和枪型放在「移液设置」里。板名下方会自动显示时间和检测项目。
- 清单行的「编辑」打开原板和原步骤。「返回原清单」会定位到对应行。修改实验后请重新核对跨板合并设置。
- 「实验台模式」每次显示一项操作，可查看孔位或跳转。跨板合并时先逐管勾选配液，再按板勾选分装。清单和实验台分别显示已配管数与板内步骤进度。标记完成会开启本机进度记录，重新进入可继续。临时预览的进度在退出预览时清除。
- 清单和导出窗口在有问题时显示「设计检查」，汇总缺失输入、时间冲突、体积警告与疑似重复操作。点当前清单里的问题步骤可返回编辑。有意重复的操作可按原设计保留。
- 开启「记录进度」可逐步勾选。修改已完成步骤后需重新核对，复制的板和步骤不带进度。进度保存在当前浏览器，刷新后仍在，不随报告或 JSON 导出。新建或导入设计会清除勾选。仅查阅其他实验时用「预览其他设计」。
- 「导出清单」显示当前板范围、语言、视图和配液方式。实验操作版保留主方案、偏差及警告。按时间查看时，相同的培养基补液步骤可共用一张表，分装次数按每板列出。完整记录版保留各步计算与备选方案。「保存设计」单独下载全部板的可编辑 JSON。
- 关闭个人预设请点「我的配方 → 个人预设 · 导入 / 管理 → 移除本机预设 → 移除」。快捷计算中仍与预设匹配的值会清除。已有实验步骤和已存配方保留。

### 孔板和清单阅读

- 「体积」和「密度 + 体积」优先显示实验条件中的「培养目标」，布板时即可查看。已有流程没填目标时，默认显示「步骤后液量」。选择具体步骤可查看预计每孔液量。组合视图上行是密度，下行是体积（µL）。「—」表示未设置或无法计算。
- 新增接种步骤时，范围中有条件目标就默认选「悬液后按组补液」。旧步骤保留原方式。橙色虚线圈标出种板及初始补液完成后与目标不同或待核对的孔，展开提示可跳到对应步骤。本步单独设定的终体积会另列。分装中途及后续检测不参与种板体积核对。
- 在实验台模式或清单中勾选完成时，系统检查相关合并管和同一块板上涉及相同孔位的前序操作。如有遗漏，可返回核对，或仅确认当前步骤。前序步骤保持原状态。查看已完成的操作不会重复勾选，可用「撤销完成」修改记录。

- 蓝色标签标出当前板，选中孔位有紫色外圈和角标。实验分组沿用原来的颜色。48 孔和 96 孔布局可点「放大」查看大号孔位，点「还原」返回全板。
- 「按时间查看」提供时间点和板号目录，窄屏改用下拉菜单。高亮表示当前阅读位置，不表示已完成操作。
- 同一板上连续、同时间、同比例、孔位互不重叠的 alamarBlue 直接加液，可在一张表中对照。点击行可定位孔位，展开「查看原步骤与计算依据」可核对原记录。
- 紧凑表仅用于沿用前一步体积、每孔一次可准确取液、无预留、无孵育时长、无特殊说明及警告的步骤。只合并显示，不合并实际配液。完整记录版 CSV 和设计 JSON 仍保留各步。打印时隐藏导航，保留警告。

### 实验模板与时间安排

- 「实验模板」将各板、步骤、参数和备注保存至当前浏览器。套用时可填写新名称、日期和起始时刻。确认后替换当前实验，清除原进度和合并设置。需要保留当前设计时先下载 JSON。清除站点数据会丢失模板，复用前请核对原液和备注。
- 在「实验清单 → 设置起始时间」或项目名称中填写 0 h 对应的本地日期和时刻。点「按时间查看」可看各板日程。每个时间点指操作开始，alamarBlue 和活细胞染色可另填孵育时长以计算预计结束时刻。起始时刻留空则保留相对时间，自由文字不自动换算。
- 跨板合并时，默认仍按各板原预留孔数之和计算。也可以按百分比预留，以每管实验孔数为基数分别向上取整。54 孔按 10% 预留得到 6 孔，实际为 11.11%。该结果替代原预留。
- 导入、快捷计算和试剂库放在「更多」中。查看清单时还可在这里临时预览其他设计。

### 多板清单与跨板合并配液

- 多板实验打开「实验清单」默认显示「全部孔板」，可以选板、点缩略图看明细或「按时间查看」。单板实验直接显示本板清单。「单板详情」中，已合并的步骤仅列管号、孔位与分装量，点「查看合并配液」返回完整配方。其余步骤仍按单板计算。
- 在步骤的时间点栏填写 `0 h`、`48 h`、`30 min` 或 `Day 2`。自由文字和未填时间的步骤单独列在后面。步骤名称和孵育时长不参与时间排序。
- 至少两块已选板存在兼容步骤时才显示「跨板合并配液」。支持细胞系、代次、培养基、原液、密度等一致的接种，以及同条件的活细胞染色和按终体积预配的 alamarBlue。时间点须一致，未填时间的首步接种可在确认同时操作后合并。直接向孔内追加的试剂仍按板列出。
- 核对操作时间和原液，确认后才合并。每批预留默认相加，改填后以新数值为准。不同密度分别计算，合并表列出分配孔位，单板保留分装记录，避免重复配液。点「分开计算」即可恢复。刷新后，本机会核对并恢复匹配的合并设置、选板范围和预留孔数。更改选板范围或编辑实验后请重新确认。临时预览和设计 JSON 不保存合并设置。
- 清单内的 HTML、CSV、复制和打印跟随当前视图及选板范围。「保存设计」保存所有板的原始步骤。在清单中点「导出清单」。「更多 → 预览其他设计」可临时查看本机设计 JSON，返回时保留原实验。

### 孔位、孵育时长与染色组合

- 从未选中的孔开始拖动，矩形区域会加入选区。从已选孔开始拖动，矩形区域会移出选区。已填的实验条件保留。编排步骤中手选已填孔时也适用。手机在普通视图下拖选，放大视图下滑动可平移孔板。
- 在 alamarBlue 的「孵育时长」填写小时或分钟。切换单位会换算数值。该项可留空，填写后会显示在清单及快捷计算结果里，不改变配液量或后续步骤的时间。
- 在流程或快捷计算中打开「IF」，顶部可直接选择「抗体染色」「Phalloidin」或「联合染色」。荧光 Phalloidin 直接结合 F-actin，无需二抗。选 LunaGel 或 2D 后显示对应稀释比例，单染时可选另配 DAPI。成像通道与具体染料名称分开记录。若联合染色时 Phalloidin 和二抗使用同一通道，界面会提示信号重叠。相同实验孔、同一时间点可选联合模式。一抗、二抗、Phalloidin 和 DAPI 各自配制，DAPI 只计算一次。仅二抗对照孔只计入二抗和 DAPI 的体积。孔位或时间点不同时分别添加步骤。

### 本机数据管理

- 在「更多 → 数据管理」下载完整备份。明文 `WellMix-Backup-1` JSON 包含已保存的实验、完成记录、合并设置、模板、预设、试剂库、配方、快捷计算草稿和界面偏好。日期记录发起下载的时间，请核对下载文件并另存到安全位置。
- 恢复前请关闭其他 WellMix 标签页。文件通过检查后需再次确认。恢复会替换本机全部 WellMix 数据，备份中为空的类别也会清空。只需移除部分记录时，展开「按类别清除本机数据」。清除当前实验会一并清除进度和合并设置，清除预设会保留已写入步骤或草稿的值。单独保存实验仍可用「保存设计」。

### 跨版本继续编辑

需要继续编辑时，保存「保存设计」下载的 JSON，之后用「更多 → 导入设计 / 预设」打开，保留一份原文件。换设备时另行导出试剂库和个人预设。HTML、CSV 和 PDF 用于查阅。

网页可导入无版本号的旧设计和 `WellMix-Design` v2 至 v5。条件默认终体积、按组补液或步骤体积覆盖会使用 v5。未用到这些功能的设计仍按兼容版本 v2、v3 或 v4 保存。Mac App 1.0.0 最高支持 v2，v3 至 v5 请用新版网页打开。网页与 App 独立保存。遇到未知版本或步骤时，网站会在替换草稿前停止导入。

### 样本信息与试剂库

在「样本与培养基」记录当前孔板的细胞系、传代数和默认培养基。接种、换液或其他相关步骤可以单独选择不同培养基。进入「试剂库 → 新建配方」，可按培养基、封闭液、洗液和其他缓冲液分类记录配方、批号与备注。IF 抗体和 Phalloidin 步骤可分别选择封闭液与洗液。

清单只显示配方名称和版本号。点击名称可查看本机的详细配方。修改时使用「另存为新版」，历史记录依旧指向旧版。HTML 中的配方链接会打开本站，需要在同一浏览器中保有对应试剂库。换设备请分别导入试剂库和实验设计。试剂库 JSON 含完整配方，分享前请检查文件。

## Hosting

The self-contained `index.html` requires no build step. Open it locally or serve the directory with `python3 -m http.server 8000`. GitHub Pages serves the root of `main`. The original [Plate Planner by Aneko](https://github.com/AAAAAneko/plate-planner) remains independent.
