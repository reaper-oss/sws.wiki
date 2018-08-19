If you want to submit a pull request (PR) please consider the following:

- It's a good idea to start working from the ['next'](https://github.com/reaper-oss/sws/tree/next) branch, rather than ['master'](https://github.com/reaper-oss/sws/tree/master) branch, since 'next' contains all the latest code changes.  
'master' contains the code for official SWS releases, 'next' is where ongoing development happens and is used for pre-releases, so it's usually ahead of 'master'. 
You can of course also create your own new branch(es) from 'next' and submit that as PR(s).

- Likewise PRs should be submitted to 'next', rather than 'master'.
You can choose which branch your pull request should be merged into when creating it on GitHub:  
![alt text](https://i.imgur.com/UkVPQyO.jpg)

- It's suggested to update the whatsnew.txt, if you add new stuff, see [Format of the whatsnew.txt](https://github.com/Jeff0S/sws/wiki/Format-of-the-whatsnew.txt)

- When exporting functions to ReaScript, add a 'signature' / author name prefix such as SWS\_\, FNG_  etc.
Also see [Function export to ReaScripts](https://github.com/reaper-oss/sws/wiki/Function-export-to-ReaScripts)
and [here](https://github.com/reaper-oss/sws/blob/44ad7237a13f8c77c9b44e893f86390f2cee99a6/ReaScript.cpp#L91).

- If you adress [Open issues](https://github.com/reaper-oss/sws/issues?q=is%3Aopen+is%3Aissue) with your PRs put a keyword (such as 'fixes #[issue number]', 'closes #[issue number]') in your commit message or PR comment, so issues will get [auto closed](https://help.github.com/articles/closing-issues-using-keywords/) when PRs are merged into 'master'.