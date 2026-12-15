# WellMix · Ultimate Workflow

[Open WellMix](https://aaaaaneko.github.io/ultimate-workflow/) · [中文说明](#中文使用说明) · [Classic Plate Planner](https://aaaaaneko.github.io/plate-planner/)

Plan a plate, prepare seeding batches, and keep assay recipes together with their well assignments. WellMix runs in the browser on desktop and mobile. Use **English** in the header to switch languages.

## A plate from start to finish

1. **Layout** — Choose 6, 24, 48 or 96 wells. Name the experiment under **Project details**. Edit a condition, select wells by tapping, dragging a rectangle or choosing headers, then press **Fill selected**. Batch fill can repeat each group in order, skip occupied wells and exclude the outside edge.
2. **Seeding** — Apply cells per well, initial suspension and final volume to a group or a selection. Mark cell-free blanks as **Medium only**. Enter the measured cell stock concentration corrected for counting dilution. Each batch has its own extra wells. Pool only if the medium and all seeding settings match.
3. **Assays** — Select a subset, a condition or all assigned wells. Choose Calcein AM + DRAQ5, IF antibodies, Phalloidin, alamarBlue or dilution. Review volumes and stock inputs. In antibody mode designate a secondary-only control group if needed. The control is counted once for secondary and separate DAPI mixes and excluded from the primary mix. Choose **Add to experiment** and enter a time point. Repeat for further assays.
4. **Record** — Export the current plate as a full CSV or save an editable JSON design. A saved mix is a snapshot. When the relevant layout or seeding changes, review flagged records and replace outdated mixes.

Each design holds one layout per plate format. Save a JSON copy before starting a new experiment. For several plates of the same format, use one file per plate. The five standalone calculators remain available without a layout. IF also supports separate final volumes independent of well counts.

## Personal presets and storage

A new browser profile starts with blank reagent concentrations and dilution ratios.

- With a preset JSON, open **My recipes → Personal presets → Import presets**. Select the file, verify the displayed values, then choose **Import into this browser**. The main **Import** button also accepts a preset file.
- To make a preset, enter your own ratios in the calculators and choose **Personal presets → Export current ratios**. The preset covers the IF ratios, alamarBlue percentage, initial suspension dose and optional secondary storage locations. Stock counts and unconfirmed dye concentrations are excluded.
- Import separately on each device or browser. Browser profiles on a shared workstation can expose data to other users. Clearing site data or ending a private session can remove local records. Download JSON backups.
- Calculations run locally. The app has no account service, cloud sync, or analytics. The repository and the Pages site are public. Keep personal files, experiment designs and exports outside this repository. Review files before sharing them. Exported records can include reagent details and notes.

## Reading the volumes

- Batch size equals assigned experimental wells plus the extra wells entered for that batch. Extras do not occupy physical wells.
- Stock volume in µL equals target cells per well × batch size × 1,000 ÷ measured cells/mL. The top-up equals final volume minus the first suspension dose.
- Dilutions use C₁V₁ = C₂V₂ with compatible units. A 1:N ratio means one part of stock in N total parts. Use the stated intermediate aliquot and the adjusted diluent volume. Check solvent compatibility.
- For alamarBlue, adding a percentage of the existing medium increases final volume. A percentage of the final mix includes the reagent within that final volume. Check the current medium volume at the time of the assay.
- **Pipettes** optionally displays the nearest settings for four Sartorius Tacta single-channel ranges. Check the actual model and calibration before use. The minimum transfer field controls intermediate dilutions. Δ shows setting minus target. Rounding each transfer independently can change volume and concentration. The original calculation remains unrounded. See [Sartorius Tacta manual, table 2](https://www.sartorius.com/download/15526/man-tacta-llh6000-e-data.pdf#page=17).

## 中文使用说明

1. **布局**　选板型，填写项目信息，编辑实验条件。点选、拖选或点击行列标后，点「填入选中孔」。批量填充可以按行或按列排重复孔，跳过已有孔或外圈。
2. **接种与补液**　按组或选区填写每孔细胞数、首次悬液量和终体积。只有培养基的空白孔单独勾选。填写本次校正后的细胞原液浓度，检查每批预留量。只有培养基和接种参数都一致时才合并。
3. **染色与检测**　选择孔位和计算模块。确认实验时的体积、浓度及移液下限后，点「加入实验」并填写时间点。DAPI 单独配制。仅二抗对照不计入一抗。可为同一张板多次添加配方。
4. **实验清单**　CSV 用于留档，JSON 用于继续编辑或换设备。更改布局和接种设置后，请检查带提示的旧配方。旧版 Plate Planner 的设计 JSON 也可以从「导入」载入。

**个人预设**　打开「我的配方 → 个人预设 → 导入个人预设」，选择自己的 JSON，核对参数后点「导入到此浏览器」。每个浏览器配置需要分别导入。预设、实验设计和配方保存在本机。请勿把个人文件提交到公开仓库。共用电脑时注意其他人可能看到同一浏览器里的记录。

**移液枪**　先核对枪身型号。可在「移液枪」开启 Tacta 单道读数参考。步进代表最小设置间隔，实际移液准确度受仪器和校准影响。Δ 表示读数减理论值，配液计算保留原始精度。

## Running or publishing

The self-contained `index.html` needs no build step. Open it locally, or serve this directory with `python3 -m http.server 8000` and visit `http://localhost:8000/`. For GitHub Pages, publish the root of `main`. Keep private presets out of Git.

Integrated with [Plate Planner by Aneko](https://github.com/AAAAAneko/plate-planner). The original project remains independent.
