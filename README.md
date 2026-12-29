# RollRelay Free

**Which photos made it to your backup, even after you renamed them?**

Compare a Google Photos Takeout export or an originals folder with one backup folder. RollRelay checks file contents, flags name conflicts and saves the originals you choose in a new ZIP. It runs locally in desktop Chrome. No account, installation or photo uploads.

**[Download Free 1.0.0 (ZIP)](https://github.com/Jitong-LI/RollRelay/releases/download/v1.0.0/RollRelay-Free-1.0.0.zip)** · [中文说明](#中文说明) · [Studio features](#studio) · [Contact me](https://github.com/Jitong-LI/RollRelay/issues/new/choose)

## Try it with sample photos

1. Extract the ZIP and open `RollRelay-Free.html` in desktop Chrome.
2. Click **Try a sample check**. The app generates the sample files on your computer.
3. Five of seven distinct originals match. One was renamed. Inspect `Ferry.png` to see a same-name conflict and `Morning.png` to see an unmatched file. Select both to try exporting a recovery ZIP.

![RollRelay Free sample results showing five matches, a missing file and a name conflict](docs/free-sample.png)

For your own check, select all standalone ZIPs from **one** Takeout export or an originals folder. Select a different local or mounted folder as the backup. Review any warnings first. You can export the results as CSV and save selected originals without overwriting your backup.

A match requires the same file size and SHA-256 digest. Conversions or metadata edits can change both the file and the result. A match cannot verify playback, album membership or whether Google exported every photo. **Keep your originals and test a restore before deleting anything.**

## Studio

Free covers one backup folder at a time, including CSV export and recovery ZIPs. **Studio is an optional paid upgrade** for people who rotate drives or keep a second copy on a NAS.

| What you want to do | What Studio adds |
| --- | --- |
| Check several drives without connecting them all at once | Save a file index for each drive, then compare up to four saved indexes with one scan of the originals. |
| See which drive still needs a copy | Switch between targets, find files missing from every index and pack selected originals for each drive. |
| Repeat a check after copying files | Save a full report and compare its original file records with updated backups. Reselect the originals to make a recovery ZIP. |
| Avoid sending a whole NAS library over the network | Run the optional Python indexer on the NAS and transfer the index. |
| Check a recovery ZIP after copying it | Use the included Python verifier to re-read the ZIP and check files against its receipt. |

Indexes reflect the last scan. Refresh them after files change. The optional tools require Python 3.9 or later.

**[Ask me about Studio](https://github.com/Jitong-LI/RollRelay/issues/new?template=studio.yml)** · Tell me which feature you need most. I’ll reply on GitHub. Studio is offered by inquiry only. There is no automated checkout or payment when you submit a request.

## 中文说明

**[下载免费版 1.0.0](https://github.com/Jitong-LI/RollRelay/releases/download/v1.0.0/RollRelay-Free-1.0.0.zip)** · [查看中文示例](docs/free-sample-zh.png) · [联系作者](https://github.com/Jitong-LI/RollRelay/issues/new/choose)

解压后用桌面版 Chrome 打开 `RollRelay-Free.html`，点击「用示例照片试一次」。7 份不同内容里有 5 份匹配，另有 1 份同名但内容不同、1 份未找到。可以先用示例试着打包这两份原件，无需提供私人照片。

免费版可以把同一批 Google Photos Takeout 的所有独立 ZIP，或一个原片目录，与一个本地或已挂载的备份目录核对。按文件大小和 SHA-256 识别改名副本和同名冲突，可导出 CSV、将选中的原件另存为 ZIP。全程在本地处理，无需注册，不上传照片。

**Studio 付费升级功能**

| 使用场景 | Studio 增加的功能 |
| --- | --- |
| 有多块硬盘，无法同时连接 | 每块盘单独生成清单，原件只扫描一次，同时对照最多 4 份清单。 |
| 需要给不同的盘补照片 | 逐盘查看缺项，找出所有清单都未匹配的原件，按盘选择并打包。 |
| 补完后想再核对一次 | 保存完整报告，复用历史原件记录对照更新后的备份。再次打包时需重新选择原件。 |
| 图库在 NAS 上 | 在 NAS 本机运行 Python 索引工具，只把清单传回电脑。 |
| 想确认补件包复制后是否完整 | 用独立的 Python 工具重新读取 ZIP，按包内回执核验文件内容。 |

清单只反映扫描当时的情况，文件变化后需要重新生成。可选的 Python 工具需要 3.9 或更高版本。

**[有升级需求，点这里联系我](https://github.com/Jitong-LI/RollRelay/issues/new?template=studio.yml)**。选出你最需要的功能即可，我会在 GitHub 回复。目前仅接受咨询，提交不会下单或扣费。

工具只核对所选范围内可读取的文件。转码或修改元数据后，照片看起来一样也可能不匹配。结果无法证明云端已完整导出、相册关系齐全或文件可正常播放。**请保留原片并抽样恢复验证，不要只凭报告删除原件。**

## Privacy and license · 隐私及许可

[GitHub Issues](https://github.com/Jitong-LI/RollRelay/issues) are public. Please use the sample data when reporting bugs. Keep photos, screenshots of personal files, paths, reports, ZIPs, contact details and payment information private.

GitHub Issues 公开可见。请用内置示例反馈问题，勿提交私人照片、包含真实文件的截图、路径、报告、压缩包、联系方式或付款资料。

Free is for your own photo libraries under the [personal license](LICENSE.txt). Only Free is distributed here. Tested in Chrome 159 on macOS. See the included guides for limits. 免费版按个人许可提供，仅供核对自己的图库。已在 macOS Chrome 159 上测试。

[Checksums / 下载校验](SHA256SUMS.txt) · [Third-party notices / 第三方许可](THIRD-PARTY.txt) · [Release notes / 发布说明](https://github.com/Jitong-LI/RollRelay/releases/tag/v1.0.0)
