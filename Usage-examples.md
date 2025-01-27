### How to get a list of archive contents?
```
ZipContents content; // { int index : "filename/path inside zip" }

QMicroz qmz("path_to_zip");
if (qmz) // checking whether the archive has opened
    content = qmz.contents();
qDebug() << content;
```
### How to extract the selected file?
```
// -->> the first one
qmz.extractIndex(0);

// -->> ../output_folder/folder/file.txt
qmz.extractFile("folder/file.txt", true);   // if true, then with the path recreated

// -->> ../output_folder/file.txt
qmz.extractFile("folder/file.txt", false);  // if false, then the file will be extracted
                                            // to the root of the output folder
```
### Extract all *.docx files to a specified folder
```
ZipContents zip_contents;
QMicroz qmz("zip_file");
if (qmz) {
   qmz.setOutputFolder("D:/Docs");
   zip_contents = qmz.contents();
}

ZipContents::const_iterator it;
for (it = zip_contents.constBegin(); it != zip_contents.constEnd(); ++it) {
    const QString file_name = it.value();
    if (file_name.endsWith(".docx"))
        qmz.extractIndex(it.key());
}
```
### ... a different way to iterate
```
for (int i = 0; i < qmz.count(); ++i) {
    if (qmz.name(i).endsWith(".docx"))
        qmz.extractIndex(i);
}
```
### Find out the total data size to be extracted
```
qint64 total_size = 0;
QMicroz qmz("zip_file");
if (qmz) {
    for (int i = 0; i < qmz.count(); ++i)
        total_size += qmz.sizeUncompressed(i);
}
```

### Create a zip file based on a json byte array
```
const QByteArray data = QJsonDocument(some_content).toJson();

QMicroz::compress_buf(data, "displayed_file_name.json", "zip_file_path");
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
QByteArray first_file_from_zip;       // will store the decompressed data of the first file
QFile file("zip_file_path");
if (file.open(QFile::ReadOnly)) {
    QByteArray ba = file.readAll();   // reading the zip file into memory

    if (ba.startsWith("PK")) {        // checking whether the byte array is an archive
        QMicroz qmz(ba);              // setting the buffered zip
        if (qmz)
            first_file_from_zip = qmz.extractData(0); 
    }
}
```
