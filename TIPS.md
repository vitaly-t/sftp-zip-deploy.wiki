Collection of useful tips and examples for [sftp-zip-deploy].

* [onProgress](#onprogress-event)
* [ZIP vs 7-ZIP](#zip-vs-7-zip)
* [Large Commands](#large-commands)
* [Summary](#summary)

## onProgress event

When deploying a very large folder (100MB+), archiving process may take noticeable time, for which you'd want to start using `onProgress` handler, which you can set via property [zipOptions].

Both `ZipArchiveOptions` and `I7zipOptions` types support the same `onProgress(percent: number)` callback, which however works differently for ZIP and 7-ZIP:

* For 7-ZIP, the progress is precise, as reported by `7z` archiver binary. It is reported gradually, with percent figure based on the actual compressed amount (correct volumetric measurement).
* For ZIP, the progress is calculated based on the number of files, which is reported frequently, and with inaccurate percent figure, as file count has little relation to the amount of data.

```ts
{
    // inside ISftpZipDeployConfig

    zipOptions: {
        onProgress(percent) {
            console.log(`compressed: ${percent}%`);
        }
    }
}
```

[zipOptions]:https://github.com/vitaly-t/sftp-zip-deploy/blob/main/src/types.ts#L47
[sftp-zip-deploy]:https://github.com/vitaly-t/sftp-zip-deploy

## ZIP vs 7-ZIP

A list of differences between ZIP and 7-ZIP in this library, to help you better decide which one you should use.

Feature/Archiver | ZIP    | 7-ZIP |
| -------- | -------- | ------- |
| Driver Type | JavaScript native: [zip-a-folder] | [Official binaries distribution](https://www.7-zip.org/download.html), pre-built for each platform |
| Compression | Good for binary files, bad for text files | Good for binary files, great for text files |
| Large files | Terrible, falls over on files over 2GB (reads complete files into memory) - [see open issue](https://github.com/maugenst/zip-a-folder/issues/84) | Perfect (balanced streaming) |
| Progress Tracking | Bad, provides invalid percent numbers (based on files count) | Perfect, based on actual volume |

To summarize, 7-ZIP is vastly superior to ZIP archiving in this library, and is highly recommended over ZIP.

The only reason ZIP is still the default in this library is because your SFTP server may need a 7-ZIP package installed, while
ZIP-s are universally supported.

[zip-a-folder]:https://github.com/maugenst/zip-a-folder

P.S. I am planning to replace the current ZIP driver, [see here](https://github.com/vitaly-t/sftp-zip-deploy/wiki#replace-zip-driver).

## Large Commands

This is for cases when after deploying and unpacking archive you need to do many other things on the server in order to start/restart the deployed product.

This library supports only a single-line `after` and `before` commands, and putting too much into them isn't great.

For complex steps, simply create a script on the server that will do everything, from unpacking the archive to all other custom steps needed. And then use `cmd.after` to just execute that script.

```ts
cmd: {
    after: 'cd /root/my-scripts && ./post-deploy.sh'
}
```

And everything that script prints out, you will also get with `onCmdOutput` event.

P.S. Make sure to give your script execution rights:

```shell
chmod +x post-deploy.sh
```

## Summary

API's main function `zipAndDeploy` resolves with [IZipDeploySummary], which contains a nice summary of everything that was done, including overal `duration` figure the entire operation consumed.

```ts
const summary = await zipAndDeploy({/* all properties */});

console.log(`Finished in ${summary.duration} seconds`);
```

[IZipDeploySummary]:https://github.com/vitaly-t/sftp-zip-deploy/blob/main/src/types.ts#L152
