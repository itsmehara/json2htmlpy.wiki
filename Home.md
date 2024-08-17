## Welcome to the json2htmlpy wiki!

-----

### **json2htmlpy**

`json2htmlpy` is a Python tool that converts JSON data into HTML tables. It’s designed for easy visualization of JSON data in a structured HTML format.

### **Usage**

#### Command Line
To convert a JSON file to an HTML table:
```bash
python json2htmlpy/jsontohtml.py input.json output.html
```

#### Python Library
To use `json2htmlpy` within your Python code:
```python
from json2htmlpy import jsontohtml

output_html_file = "out.html"

with open('input.json') as f:
    json_data = f.read()

jsontohtml.convert_json_to_html(json_data, output_html_file)
```

### **Links**
- [GitHub Repository](https://github.com/itsmehara/json2htmlpy)
- [License](https://github.com/itsmehara/json2htmlpy/blob/main/LICENSE)

---
