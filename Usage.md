### How to get a list of archive contents?
```
ZipContentsList _content; // { int index : "filename/path inside zip" }

QMicroz _qmz("path_to_zip");
if (_qmz)
    _content = _qmz.contents();
qDebug() << _content;
```
### How to extract the selected file?
```
// -->> the first one
_qmz.extractFile(0);

// -->> ../output_folder/folder/file.txt
_qmz.extractFile("folder/file.txt", true);

// -->> ../output_folder/file.txt
_qmz.extractFile("folder/file.txt", false);
```