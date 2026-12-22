Collection of useful tips and examples for [sftp-zip-deploy].

* [onProgress](#onprogress-event)
* [ZIP vs 7-ZIP](#zip-vs-7-zip)
* [Long Commands](#long-commands)
* [Summary](#summary)

## onProgress event

When deploying a very large folder (100MB+), archiving process may take noticeable time, for which you'd want to start using `onProgress` handler, which you can set via property [zipOptions].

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

[zipOptions]:https://github.com/vitaly-t/sftp-zip-deploy/blob/main/src/types.ts#L43
[sftp-zip-deploy]:https://github.com/vitaly-t/sftp-zip-deploy

## ZIP vs 7-ZIP

7-zip compression is significantly better, especially for text files, and is highly recommended.

The only reason ZIP is the default in this library is because your SFTP server may need a 7-ZIP package installed, while
ZIP-s are universally supported.

## Long Commands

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

[IZipDeploySummary]:https://github.com/vitaly-t/sftp-zip-deploy/blob/main/src/types.ts#L148
