## TODO

Improvement ideas for later implementation.

### Replace ZIP driver.

I should dump `zip-a-folder` in favour of `archiver`, which does proper streaming + progress tracking.

It will at least add proper streaming + progress tracking, which is a big improvement.

```ts
import fs from 'node:fs';
import archiver from 'archiver';

const output = fs.createWriteStream('output.zip');
const archive = archiver('zip', { zlib: { level: 9 } });

archive.on('progress', (progress) => {
  const { processed, total } = progress.entries;
  const { processedBytes, totalBytes } = progress.fs;
  console.log(`Files: ${processed}/${total} | Bytes: ${processedBytes}/${totalBytes}`);
});

archive.on('error', (err) => {
  throw err;
});

archive.pipe(output);
archive.directory('source-folder/', false);
archive.finalize();
```

Worth noting, this only matters for large deployments, when the distribution folder is way more than 100MB, which for 99% of users won't even matter.

**UPDATE**

I have tested `archiver` library, and found to be unsatisfying also:

* It's archiving progress is useless, reporting just files sometimes, which is not a real progress.
* Despite huge adaptation, it appears to have lost all supporters. What is going on? 🙄 

At least, `zip-a-folder` is actively maintained and issues are being addressed, which is reassuring.

