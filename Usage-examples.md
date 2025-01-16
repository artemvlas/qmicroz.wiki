### How to get a list of archive contents?
```
ZipContents _content; // { int index : "filename/path inside zip" }

QMicroz _qmz("path_to_zip");
if (_qmz) // checking whether the archive has opened
    _content = _qmz.contents();
qDebug() << _content;
```
### How to extract the selected file?
```
// -->> the first one
_qmz.extractIndex(0);

// -->> ../output_folder/folder/file.txt
_qmz.extractFile("folder/file.txt", true); // if true, then with the path recreated

// -->> ../output_folder/file.txt
_qmz.extractFile("folder/file.txt", false); // if false, then the file will be extracted
                                            // to the root of the output folder
```
### Extract all *.docx files to a specified folder
```
ZipContents _zip_contents;
QMicroz _qmz("zip_file");
if (_qmz) {
   _qmz.setOutputFolder("D:/Docs");
   _zip_contents = _qmz.contents();
}

ZipContents::const_iterator it;
for (it = _zip_contents.constBegin(); it != _zip_contents.constEnd(); ++it) {
    const QString _file_name = it.value();
    if (_file_name.endsWith(".docx"))
        _qmz.extractIndex(it.key());
}
```
### ... a different way to iterate
```
for (int i = 0; i < _qmz.count(); ++i) {
    if (_qmz.name(i).endsWith(".docx"))
        _qmz.extractIndex(i);
}
```
### Find out the total data size to be extracted
```
qint64 _total_size = 0;
QMicroz _qmz("zip_file");
if (_qmz) {
    for (int i = 0; i < _qmz.count(); ++i)
        _total_size += _qmz.sizeUncompressed(i);
}
```

### Create a zip file based on a json byte array
```
const QByteArray _data = QJsonDocument(some_content).toJson();

QMicroz::compress_buf(_data, "displayed_file_name.json", "zip_file_path");
```

### Creating a zip archive from a list of files and/or folders
```
QStringList _paths;
_paths << "file1_path";
_paths << "folder_path";
_paths << "file2_path";

QMicroz::compress_list(_paths, "zip_file_path");
```

### Working with buffered zip
```
QByteArray _first_file_from_zip;      // will store the decompressed data of the first file
QFile _file("zip_file_path");
if (_file.open(QFile::ReadOnly)) {
    QByteArray _ba = _file.readAll(); // reading the zip file into memory

    if (_ba.startsWith("PK")) {       // checking whether the byte array is an archive
        QMicroz _qmz(_ba);            // setting the buffered zip
        if (_qmz)
            _first_file_from_zip = _qmz.extractData(0); 
    }
}
```
