# WellMix · Ultimate Workflow

[Open the workstation](https://aaaaaneko.github.io/ultimate-workflow/) · [中文使用说明](#中文使用说明) · [Classic Plate Planner](https://aaaaaneko.github.io/plate-planner/)

Plan a plate and build a run sheet for the wells you actually use. A workflow can contain just one operation. The site runs locally in your browser without an account, a server database or external JavaScript.

## Start with a plate

1. Choose **6**, **24**, **48** or **96**. Set the project name and date under **Project details**. Edit the groups, select wells by tapping or dragging, and press **Fill selected**. Use row and column headers or **Batch fill** for repeats.
2. Open **Workflow**. Click a tool to add a step, or drag it onto the list. Click a step to edit it. Drag steps to reorder them or use the arrows on a phone. Step order controls the calculations. Start times are labels.
3. Choose **Assigned**, **By group** or **Pick wells** for each step. A group follows layout changes. A fixed set requires review after reassignment. Duplicate a step to make a new recipe, then select its destination wells. The copy starts without a destination to prevent accidental overlap.
4. Open **Run sheet**. Select **English** or **Chinese** independently of the interface. The preview, copy, HTML, CSV and print actions use that language. Names, identifiers and notes remain as entered. A legacy Chinese snapshot needs to be recreated for an English table. The original stays in the design JSON.

### Examples of different paths

| Experiment | Steps to add | How to assign wells |
| --- | --- | --- |
| Only seeding | Cell seeding | Choose one step or a suspension dose plus a separate top-up. Use a medium-only blank for cell-free wells. |
| Only encapsulation | Encapsulation | Select the sample type and matrix. This can be the first and only step. |
| Different treatments | Cell seeding, then transfection for one group and drug treatment for another | Set each treatment to its own wells. Untreated wells can stop at seeding. The sheet groups paths by well. |
| Transfer after knockdown | Transfection on a source plate, then encapsulation on a destination plate | Finish the source step, change plate format, assign the new layout and choose the earlier step under **Cell source**. Enter recovery data separately. |
| Readouts | Add just the assays needed | Each assay can cover its own subset. Secondary-only controls count toward secondary and separate DAPI volumes, never the primary mix. |

A design stores one plate per format. Each plate has an independent layout and ordered workflow. Group definitions, project details and notes are shared. Returning to a format restores its state. Use separate JSON files for multiple independent plates of the same size. A source link records sample identity and includes the relevant upstream steps in the run sheet. It does not infer recovery yield or transfer liquid volumes.

## Selection, timing and staining

- Drag from an unselected well to add a rectangle. Start on a selected well to remove a rectangle. This changes the selection only. It preserves the assigned groups. The same gesture works in **Pick wells** for assigned wells. On touchscreens use the normal plate view for dragging. Zoomed view uses touch for panning.
- **alamarBlue → Incubation time** is optional. Enter a duration in hours or minutes. Changing the unit converts the value. It appears on the run sheet and in quick calculations without changing the mix or scheduling later steps.
- **IF / Phalloidin → Staining panel** supports antibodies, Phalloidin or both. Choose both for the same sample wells and time point. Primary antibodies, secondaries, Phalloidin and DAPI each have their own preparation table. DAPI is counted once. Secondary-only controls contribute to secondary and DAPI totals only. Add separate steps for different wells or times.

## Reopening designs across versions

Save **Run sheet → Design JSON** before changing devices or updating a local copy. Use **Import** to reopen the design. Keep an original backup. Download the reagent library and personal presets separately for reuse. HTML, CSV and PDF are reports for reading.

New designs use `WellMix-Design` schema 2. This release reads the previous unversioned format. It preserves separate staining steps and leaves previously missing incubation times blank. Unsupported versions and step types stop the import before replacing the current experiment.

For contributors adding a new antibody or assay, keep existing IDs stable. Give new optional fields safe defaults. For structural changes, increment the schema and add a migration. Test old designs by importing, exporting and reopening them. Compare well assignments, recipe references and preparation totals.

## Samples and the reagent library

Choose **Sample and medium** for the current plate. Record the cell line and passage number, then select or create a medium. Plate formats keep separate sample metadata.

- **Reagent library → New recipe** stores a medium, blocking buffer, wash buffer or other buffer. Enter a descriptive name, a multiline ingredient list with concentrations and amounts, and optional final volume, lot and notes. Search by name or lot.
- A step can point to a different medium, for example after a medium change. Attach blocking and wash buffers separately in **IF antibodies** or **Phalloidin**. A recipe link records identity only and does not change any numerical inputs.
- Click a linked name to inspect its recipe. **Save as new revision** preserves old references. Select the new version explicitly in experiments that use it.
- Run sheets display only the name and revision. HTML links open the corresponding item on the published site in a browser containing that library. No formula is embedded in the link. Printed records and CSV keep the labels. For offline use, rely on the stored name and revision.
- **Export library** creates a separate private JSON with complete recipes. On another device, use **Reagent library → Import library** and import the experiment design separately. A design backup contains linked IDs and titles, without library ingredients. Importing an identical revision is safe. A conflicting revision is rejected.

## Calculation notes

- Only assigned wells count. Each step has its own extra allowance and pipette minimum. For a cell suspension, stock volume in µL equals cells per well × batch wells × 1,000 ÷ measured cells/mL. Top-up volume equals final volume minus suspension dose.
- Liquid volume follows the order of steps on each well. Medium and gel remain separate. If selected wells have different or unknown liquid volumes, split them or enter a measured starting volume for an addition. A question mark means no volume can be inferred.
- **Drug treatment** supports full replacement and addition to existing drug-free medium. For an addition, fresh volume equals final minus existing volume. The fresh solution concentration is final concentration × final volume ÷ fresh volume. Use a separate step for each recipe.
- **alamarBlue** distinguishes percentage relative to existing medium from percentage of final volume. **Dual stain** accounts for retained dye-free liquid. **IF antibodies** and **Phalloidin** keep DAPI separate. Use **Quick tools** for stand-alone calculations, including IF by final volume.
- **DharmaFECT** and **LunaGel** offer editable manufacturer examples for 6 and 96 wells only. Click **Load example** to use them. A dose, cell count, exposure setting or stiffness is never inferred from a cell type. Other plate formats use manual inputs.
- **Transfection** calculates a forward-transfection medium replacement. The two tube subtotals include their respective stocks. Both are subtracted from the final volume to determine the remaining complete medium. Set the actual reagent dose and duration yourself. The 24 h and 48 h buttons are shortcuts. The entered time is recorded without scheduling the next step.
- **Encapsulation** distinguishes a pellet with no residual liquid, a single-cell suspension and preformed spheroids. Sample liquid displaces part of the final gel. Extra wells increase premix and overlay, while the spheroid count and carryover reflect actual wells. For LunaGel, the calculator splits the remaining volume by the entered ratio and shows the resulting ECM strength. Direct suspension and carryover are volume estimates. Target stiffness is a label in kPa. Crosslinking settings are separate notes.
- **Collagen I and Matrigel** use lot-specific stock concentration, target concentration and an explicit volume for other components. The remaining diluent is the final gel volume minus sample liquid, ECM and other components. Verify material compatibility and gelation separately.
- **Pipette settings** can show optional Sartorius Tacta single-channel dial suggestions. Confirm the model on the instrument. Δ is the dial setting minus the theoretical transfer. Calculations use unrounded inputs. Suitable dilution calculators show intermediates for small transfers. Transfection and matrix mixes flag low volumes for review without inventing a new diluent or formulation.

### Reference material

Manufacturer examples were transcribed from the Dharmacon *DharmaFECT siRNA transfection protocol*, Table 1, and the Gelomics *LunaGel Bovine Bone Gelatin, High Stiffness* data sheet, SKU0009, revision 1, page 2. For instrument increments see [Sartorius Tacta manual, Table 2](https://www.sartorius.com/download/15526/man-tacta-llh6000-e-data.pdf#page=17). Review your own product instructions and validated lab settings before use.

## Save, transfer and share

- **HTML** includes a color plate map, well paths, preparation tables and warnings. Open the file offline or print it to PDF. **CSV** is a sectioned record for spreadsheets. Incomplete steps are labeled. **JSON** restores the full editable design, all plate formats and entered values via **Import**.
- **My recipes → Personal presets → Import presets** accepts a private `WellMix-Presets-1` JSON file. Review values and choose **Import into this browser**. New matching steps use those values. **Reapply presets** updates an existing step. Presets hold supported IF ratios, alamarBlue percentage, suspension dose and optional secondary locations. They do not include personal transfection or matrix protocols. To reuse an entire custom workflow, export the design JSON.
- This GitHub Pages site and repository are public. Personal settings and designs stay in browser storage. Other users of the same browser profile and scripts on the same web origin can access that storage. Private browsing or clearing site data may remove it. Back up locally and review exports before sharing. Keep private presets, designs and source PDFs out of the repository.

## 中文使用说明

1. 在「孔板布局」选 6 孔或 96 孔，编辑条件并点选或拖选孔位，点击「填入选中孔」。每种板型单独保留布局与流程，共用条件名称和项目信息。
2. 在「编排步骤」只添加本次要做的操作。可以只接种、只包埋，或为不同组分别安排转染、药物处理和检测。按组选择会跟随布局重算。点「复制步骤」后重新选组，适合设置不同的处理时长、剂量或目标刚度。电脑可以拖动排序，手机可用上下箭头。
3. 在 6 孔和 96 孔的转染或 LunaGel 步骤里，点击「载入示例」才会填入厂家参考值，之后均可编辑。时长可选 24 h、48 h 或手填。包埋按细胞沉淀、单细胞悬液、球体分别计算。目标刚度与交联记录分开填写。Collagen I 与 Matrigel 只按输入的批次浓度和体积核算。
4. 如需在 KD 后转板，先填写来源板上的转染步骤，再切换板型、布板，在接种或包埋步骤的「细胞来源」中选前面的步骤。回收后重新计数，原孔液量不会带到新板。清单会附上关联的上游步骤。
5. 「实验清单」可选中文或英文，支持复制、下载 HTML 和 CSV、打印或另存 PDF。手填内容保留原文。需要日后修改时，导出「可编辑 JSON」。同一板型的多个独立实验需分别保存。
6. 「我的配方 → 个人预设 → 导入个人预设」选择自己的 JSON，核对后点击「导入到此浏览器」。新步骤会自动使用对应预设，已建步骤可点「重填个人预设」。同一台电脑的不同浏览器和手机需要分别导入。公开仓库请勿上传个人文件。

### 孔位、孵育时长与染色组合

- 从未选中的孔开始拖动，矩形区域会加入选区。从已选孔开始拖动，矩形区域会移出选区。已填的实验条件保留。编排步骤中手选已填孔时也适用。手机在普通视图下拖选，放大视图下滑动可平移孔板。
- 在 alamarBlue 的「孵育时长」填写小时或分钟。切换单位会换算数值。该项可留空，填写后会显示在清单及快捷计算结果里，不改变配液量或后续步骤的时间。
- 在「IF / Phalloidin → 染色组合」选择 IF 抗体、Phalloidin 或两者联合。相同实验孔、同一时间点可选联合模式。一抗、二抗、Phalloidin 和 DAPI 各自配制，DAPI 只计算一次。仅二抗对照孔只计入二抗和 DAPI 的体积。孔位或时间点不同时分别添加步骤。

### 跨版本继续编辑

需要继续编辑时，保存「实验清单 → 可编辑 JSON」，之后用「导入」打开，保留一份原文件。换设备时另行导出试剂库和个人预设。HTML、CSV 和 PDF 用于查阅。

新版设计文件使用 `WellMix-Design` 格式，版本号为 2。上一版没有版本号的设计可直接导入，原有 IF 与 Phalloidin 步骤仍然分开，旧记录的孵育时长保持空白。遇到无法识别的新版本或步骤时，网站会在替换当前实验前停止导入。

### 样本信息与试剂库

在「样本与培养基」记录当前板型的细胞系、传代数和默认培养基。接种、换液或其他相关步骤可以单独选择不同培养基。进入「试剂库 → 新建配方」，可按培养基、封闭液、洗液和其他缓冲液分类记录配方、批号与备注。IF 抗体和 Phalloidin 步骤可分别选择封闭液与洗液。

清单只显示配方名称和版本号。点击名称可查看本机的详细配方。修改时使用「另存为新版」，历史记录依旧指向旧版。HTML 中的配方链接会打开本站，需要在同一浏览器中保有对应试剂库。换设备请分别导入试剂库和实验设计。试剂库 JSON 含完整配方，分享前请检查文件。

## Hosting

The self-contained `index.html` requires no build step. Open it locally or serve the directory with `python3 -m http.server 8000`. GitHub Pages serves the root of `main`. The original [Plate Planner by Aneko](https://github.com/AAAAAneko/plate-planner) remains independent.
