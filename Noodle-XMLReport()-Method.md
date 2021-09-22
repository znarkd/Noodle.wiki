>Create an XML report file using the current data view.  The output file includes a link to the [report.xsl](https://github.com/znarkd/Noodle/blob/master/report.xsl) stylesheet.
>
>If the save parameter is true, the file is downloaded via the web browser.  Otherwise, the output is returned to the caller.

## Syntax
```javascript
XMLReport(title, fn, page1, save)
```

## Parameter Values
| Parameter | Description |
| :-------- | :---------- |
| title | Report title used in the output XML |
| fn | Output file name |
| page1 | The view page to output.  Use 0 to output all pages. |
| save | Boolean, download the output? |


## Example
```javascript
var items = [
  ["1","Vegetable","Tree","1"],
  ["2","Animal","Bird","1"],
  ["3","Mineral","Diamond","1"],
  ["4","Vegetable","Flower","1"],
  ["5","Vegetable","Grass","1"],
  ["6","Animal","Cat","1"],
  ["7","Animal","Dog","1"],
  ["8","Mineral","Ruby","1"],
  ["9","Mineral","Quartz","1"]
];
var db1 = new Noodle(items, ["Seq","Category","Item","Count"]);

// Create a new data view, Items by Category
db1.InitializeView();
db1.EnterHeader(2);
db1.EnterColumnar(3);
db1.EnterColumnar(1);
db1.GenerateView();

// Download an XML report
db1.XMLReport("Items by Category", "Output.xml", 0, 1);
```

#### Output file
```text
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="report.xsl"?>
<report date="9/22/2021">
<title>Items by Category</title>
<page number="1">
<header>
<field name="Category">Animal</field>
</header>
<detail>
<line>
<field name="Item">Bird</field>
<field name="Seq">2</field>
</line>
<line>
<field name="Item">Cat</field>
<field name="Seq">6</field>
</line>
<line>
<field name="Item">Dog</field>
<field name="Seq">7</field>
</line>
</detail>
</page>
<page number="2">
<header>
<field name="Category">Mineral</field>
</header>
<detail>
<line>
<field name="Item">Diamond</field>
<field name="Seq">3</field>
</line>
<line>
<field name="Item">Quartz</field>
<field name="Seq">9</field>
</line>
<line>
<field name="Item">Ruby</field>
<field name="Seq">8</field>
</line>
</detail>
</page>
<page number="3">
<header>
<field name="Category">Vegetable</field>
</header>
<detail>
<line>
<field name="Item">Flower</field>
<field name="Seq">4</field>
</line>
<line>
<field name="Item">Grass</field>
<field name="Seq">5</field>
</line>
<line>
<field name="Item">Tree</field>
<field name="Seq">1</field>
</line>
</detail>
</page>
</report>
```