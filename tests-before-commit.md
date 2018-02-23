The Goal: Run tests before commit. 

Because right now we don't have CI - Nobody reports us about the state of our commis on github. But we can check them locally and ever automatically.

All that you need is to add the file here:

```bash
.git/hooks/pre-commit
```

with

```bash
set -e

cd functions
npm run lint -- --fix
npm run mocha
```

it should be executable

```bash
chmod +x .git/hooks/pre-commit
```

After that, once you try to commit something test will run on your side before commit.
I hope you'll like it 

Thanks!
