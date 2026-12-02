Collection of useful tips for `sftp-zip-deploy`.

## onProgress event

When deploying a very large folder (100MB+), archiving process may take noticeable time, for which you'd want to start using `onProgress` handler, which you can set via property `zipOptions`.

Both `ZipArchiveOptions` and `I7zipOptions` support the same `onProgress(percent: number)` callback, which however works differently for ZIP and 7-Zip:
