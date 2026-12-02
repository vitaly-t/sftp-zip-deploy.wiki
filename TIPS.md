Collection of useful tips for `sftp-zip-deploy`.

## onProgress event

When deploying a very large folder (100MB+), archiving process may take noticeable time, for which you'd want to start using `onProgress` handler, which you can set via property `zipOptions`.

Both `ZipArchiveOptions` and `I7zipOptions` support the same `onProgress(percent: number)` callback, which however works differently for ZIP and 7-Zip:

* For 7-ZIP, the progress is precisely as reported by `7z` archiver binary. It is reported gradually, with percent based on the actual compressed amount (correct volumetric measurement).
* For ZIP, the progress is calculated based on the number of files, which is reported frequently, and with inaccurate percent figure.

i.e. 7-ZIP progress is a gradual and accurate volumetric figure, while ZIP progress is a frequent inaccurate file-number figure.

