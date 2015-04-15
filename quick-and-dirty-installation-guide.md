To install:

```
git clone https://github.com/mikeizbicki/subhask.git
git clone https://github.com/mikeizbicki/HLearn.git
cd HLearn
cabal sandbox add-source ../subhask
cabal install --only-dependencies
cabal build
```

If you haven't used hmatrix before, it will need libglpk.
On Ubuntu, this is just apt-get install libglpk-dev

