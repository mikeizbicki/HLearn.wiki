This will probably only be true for a little while, but given it was kind of a pain to work out:

1. Make sure you're using the antipolymorphism branch of HLearn, the master branch is practically Mesozoic.
2. hmatrix will need libglpk - on Ubuntu, this is just apt-get install libglpk-dev
3. the antipolymorphism branch relies on the weird-ord branch of subhask, so

>    git clone https://github.com/mikeizbicki/subhask.git
>    cd subhask
>    git fetch -a
>    git checkout -b  weird-ord origin/weird-ord
>    cd ../HLearn
>    cabal sandbox add-source ../subhask
>    cabal install --only-dependencies
>    cabal build

should do the right thing. If you are the kind of dangerous lunatic who doesn't use sandboxes I don't have anything to say to you.