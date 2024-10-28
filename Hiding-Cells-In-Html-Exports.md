Sometimes it can be useful to hide certain cells when exporting a Notebook to Html.  When loading the ChickenScratch.Interactive extension, styles are loaded that allow cells to be hidden based on cell tags.  The following cell tags can be added to cells:

| Tag | Outcome |
| ----| ------- |
| html_export_hide_all | Hides both the code and the output |
| html_export_hide_code | Hides the code only |
| html_export_hide_output | Hides the output only |

Note that this hides the content, not removes it - examining the Html source of the document will reveal the hidden contents.

This affects only an Html export of the notebook.  It does not affect the appearance of cells when viewing the notebook itself within Visual Studio Code, or when exporting to PDF.

To add a tag to a cell, use the cell's menu:

![image](https://github.com/user-attachments/assets/66175013-e89d-472d-8867-091dfc977140)
