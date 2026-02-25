### Zip various items:
```
QMicroz qmz("zip_path", QMicroz::ModeWrite);

qmz.addToZip("source_path");
qmz.addToZip("folder_path", "entry_path");
qmz << "file_path";
qmz << "folder_path";
qmz << BufFile("file_name", file_data);
...

// Finalization of the new archive. If not explicitly specified,
// will occur automatically when the <qmz> object is destroyed.
qmz.closeArchive();
```
### Check if _path_ is a valid zip archive:
```
QMicroz::isZipFile("zip_path");
```

### Get a list of archive contents:
```
ZipContents content; // { "entry name-path" : int index }

QMicroz qmz("path_to_zip");
if (qmz) // checking whether the archive has opened
    content = qmz.contents();
qDebug() << content;
```
### Extract a single selected file:
```
// -->> the first one
qmz.extractIndex(0);

// -->> ../output_folder/fooFolder/fooFile.txt
qmz.extractFile("fooFolder/fooFile.txt");

// -->> ../custom_folder/custom_name.txt
qmz.extractFile("fooFolder/fooFile.txt", "output_path");
```
### Extract all *.docx files to a specified folder
```
QMicroz qmz("zip_file", QMicroz::ModeRead);
if (!qmz)
    return;

qmz.setOutputFolder("D:/Docs");

for (int i = 0; i < qmz.count(); ++i) {
    if (qmz.name(i).endsWith(".docx"))
        qmz.extractIndex(i);
}
```
### ... a different way to iterate
```
ZipContents zip_contents = qmz.contents();
ZipContents::const_iterator it;

for (it = zip_contents.constBegin(); it != zip_contents.constEnd(); ++it) {
    QString file_name = it.key();
    if (file_name.endsWith(".docx"))
        qmz.extractIndex(it.value());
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

// OR just
total_size = qmz.sizeUncompressed();
```

### Create a zip file based on a json byte array
```
const QByteArray data = QJsonDocument(some_content).toJson();

QMicroz::compress("file_name_inside_archive.json", data, "zip_file_path");
```

### Creating a zip archive from a list of files and/or folders
```
QStringList paths;
paths << "file1_path";
paths << "folder_path";
paths << "file2_path";

QMicroz::compress(paths, "zip_file_path");
```

### Working with buffered zip
```
QByteArray first_file_from_zip;       // will store the decompressed data of the first file
QFile file("zip_file_path");          // path to existing zip file

if (file.open(QFile::ReadOnly)) {
    QByteArray ba = file.readAll();   // reading the zip file into memory

    if (QMicros::isArchive(ba)) {     // checking whether the byte array is an archive
        QMicroz qmz(ba);              // setting the buffered zip
        
        first_file_from_zip = qmz.extractData(0);
    }
}
```
