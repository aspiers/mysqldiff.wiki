# mysqldiff development wiki

*Update! - 6th October 2011*

Hi all, Adam here again.  For several years I didn't need to use MySQL, during which time I stopped maintaining mysqldiff.  However, in my spare time I am now working on a new project which does use it, therefore I've started doing a bit of maintenance again.

I'm still pretty busy but I've found time to merge two big patches, fix a number of issues, and upload a new release to CPAN.  There is a [git repository](https://github.com/aspiers/mysqldiff) available to make it easy for people to do [friendly forks](http://github.com/aspiers/mysqldiff/fork) which could eventually get merged back into my releases.  If you have a patch, please use git and make it available on github via this forking mechanism.

There's also a CPAN bug/issue tracker linked below. Please make sure your issue is submitted to that tracker.  Thanks!

## Home page

* http://adamspiers.org/computing/mysqldiff/

## Documentation

* Documentation via CPAN: http://search.cpan.org/dist/MySQL-Diff/

## Downloads

For downloads, see the CPAN page: http://search.cpan.org/dist/MySQL-Diff/

However it's recommended that you install via normal CPAN installation procedures.

## Support, bug tracker

If you encounter a problem, please check the bug tracker to see
whether it is a known issue:

* https://rt.cpan.org/Public/Dist/Display.html?Name=MySQL-Diff

If your issue is not listed and you are fairly sure it is a bug,
please follow the "Report a new bug" link.  Otherwise mail me
at mysqldiff@adamREMOVE THISspiers.org

## How to contribute

The git development repository is here: http://github.com/aspiers/mysqldiff/

Please *only* submit patches via [github pull requests](https://help.github.com/articles/using-pull-requests/).  Here are some common-sense guidelines for maximising the chance of your patch being accepted:

* *DON'T* submit a patch without first checking the bug tracker to see if someone else has already worked on the same issue.
* Each patch should be a logical set of changes, containing not only code changes but any corresponding changes to tests and documentation.
* Don't mix different issues within the same patch.
* Write a good commit message that makes it clear what the patch does.
* If you have a series of patches which are related and cumulatively inter-dependent, submit them as a separate git branch.


## CPAN Testers reports

* http://static.cpantesters.org/distro/M/MySQL-Diff.html
* http://matrix.cpantesters.org/?dist=MySQL-Diff