# Skills・プロンプト・スクリプト

- Presentations（配布PPTXの構造とスライドの確認）
- PDF（PDFのラスタライズと表示の確認）

## Codexへの制作指示

Asaの依頼に沿って、配布済みの論文発表スライドを使い、提出形式が分かる例を作る。12枚のページ順・文字列・図表・配置を保ち、濃紺と落ち着いた青緑を基調に既存の6色を差し替える。編集可能なPPTXとPDFを別の作業フォルダで生成し、全ページの表示を確認する。代表ページとして表紙と主結果のスクリーンショットを保存する。

## 実行したスクリプト

```python
#!/usr/bin/env python3
"""Apply the example palette and export the edited PDF."""
from pathlib import Path
import re
import subprocess
import sys
import tempfile
from zipfile import ZipFile

COLORS = {
    b"113C53": b"172D3A",
    b"14768C": b"306963",
    b"F5FAFC": b"F7F9F8",
    b"E9F4F7": b"E8F2EE",
    b"D4DFE8": b"D9E1E0",
    b"47586A": b"445560",
}
SLIDE = re.compile(r"ppt/slides/slide[0-9]+\.xml")
COLOR = re.compile(rb'(<a:srgbClr val=")([A-F0-9]{6})(")')


def recolor(match):
    prefix, rgb, suffix = match.groups()
    return prefix + COLORS.get(rgb, rgb) + suffix


def main(source, output):
    output.mkdir(parents=True, exist_ok=True)
    deck = output / "Ronbun_slide.pptx"
    with ZipFile(source) as original, ZipFile(deck, "w") as edited:
        for entry in original.infolist():
            data = original.read(entry)
            if SLIDE.fullmatch(entry.filename):
                data = COLOR.sub(recolor, data)
            edited.writestr(entry, data)

    with tempfile.TemporaryDirectory() as profile:
        subprocess.run(
            [
                "soffice", f"-env:UserInstallation={Path(profile).as_uri()}",
                "--headless", "--convert-to", "pdf:impress_pdf_Export",
                "--outdir", str(output), str(deck),
            ],
            check=True,
        )
    if not (output / "Ronbun_slide.pdf").is_file():
        raise RuntimeError("LibreOffice did not write the PDF")


if __name__ == "__main__":
    source, output = (Path(argument).resolve() for argument in sys.argv[1:])
    main(source, output)

```

フォント設定は同梱の `Ronbun_fonts.conf`、実行コマンドは `Ronbun_reproduce.md` を参照。
