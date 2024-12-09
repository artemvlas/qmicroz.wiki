### How to get a list of archive contents?
```
ZipContentsList _content; // { int index : "filename/path inside zip" }

QMicroz _qmz("path_to_zip");
if (_qmz) // checking whether the archive has opened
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
### Working with buffered zip
```
QByteArray _first_file_from_zip; // will store the decompressed data of the first file
QFile _file("zip_file_path");
if (_file.open(QFile::ReadOnly)) {
    QByteArray _ba = _file.readAll(); // reading the zip file into memory

    if (_ba.startsWith("PK")) { // is compressed
        QMicroz _qmz(_ba);
        if (_qmz)
            _first_file_from_zip = _qmz.extract_to_ram(0).m_data; 
    }
```
