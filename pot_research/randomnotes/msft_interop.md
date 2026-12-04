```bash
# docx to md
pandoc document.docx -t gfm -o document.md
code document.md
```

```python
# !pip install python-docx
from docx import Document

doc = Document("document.docx")

# inspect document
doc.paragraphs
doc.tables
doc.sections
doc.styles

# extract text
text = "\n\n".join(
    paragraph.text
    for paragraph in doc.paragraphs
)
```

```python
# !pip install python-pptx
from pptx import Presentation

prs = Presentation("presentation.pptx")


for slide in prs.slides:
    for shape in slide.shapes:
        if shape.has_text_frame:
            print(shape.text)
```
check win idle time
```python
import ctypes
from ctypes import wintypes


class LASTINPUTINFO(ctypes.Structure):
    _fields_ = [
        ("cbSize", wintypes.UINT),
        ("dwTime", wintypes.DWORD),
    ]


user32 = ctypes.windll.user32
kernel32 = ctypes.windll.kernel32

info = LASTINPUTINFO()
info.cbSize = ctypes.sizeof(info)

if not user32.GetLastInputInfo(ctypes.byref(info)):
    raise ctypes.WinError()

idle_ms = (kernel32.GetTickCount() - info.dwTime) & 0xFFFFFFFF

print(f"Idle time: {idle_ms / 1000:.2f} seconds")
```