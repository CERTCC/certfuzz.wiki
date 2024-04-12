You should probably start here:
https://vuls.cert.org/confluence/display/tools/CERT+BFF+-+Basic+Fuzzing+Framework

## BFF Blog Posts

- [CERT Basic Fuzzing Framework](https://insights.sei.cmu.edu/cert/2010/05/cert-basic-fuzzing-framework.html) - May 26, 2010
- [CERT Basic Fuzzing Framework Update](https://insights.sei.cmu.edu/cert/2010/09/cert-basic-fuzzing-framework-update.html) - September 22, 2010
- [Updates to CERT Fuzzing Tools (BFF 2.6 & FOE 2.0.1)](https://insights.sei.cmu.edu/cert/2012/10/updates-to-cert-fuzzing-tools-bff-26-foe-201.html) - October 25, 2012
- [A Look Inside CERT Fuzzing Tools](https://insights.sei.cmu.edu/cert/2012/11/a-look-inside-cert-fuzzing-tools.html) - November 5, 2012
- [The Risks of Microsoft Exchange Features that Use Oracle Outside In](https://insights.sei.cmu.edu/cert/2013/06/the-risks-of-microsoft-exchange-features-that-use-oracle-outside-in.html) - June 4, 2013
- [Mining Ubuntu for Interesting Fuzz Targets](https://insights.sei.cmu.edu/cert/2013/08/mining-ubuntu-for-interesting-fuzz-targets.html) - August 15, 2013
- [One Weird Trick for Finding More Crashes](https://insights.sei.cmu.edu/cert/2013/09/one-weird-trick-for-finding-more-crashes.html) - September 23, 2013
- [Attaching the Rocket to the Chainsaw - Behind the Scenes of BFF and FOE's Crash Recycler](https://insights.sei.cmu.edu/cert/2013/09/attaching-the-rocket-to-the-chainsaw---behind-the-scenes-of-bff-and-foes-crash-recycler.html) - September 30, 2013
- [BFF 2.7 on OS X Mavericks](https://insights.sei.cmu.edu/cert/2013/10/bff-27-on-os-x-mavericks.html) - October 23, 2013
- [Feeling Insecure? Blame Your Parent!](https://insights.sei.cmu.edu/cert/2014/02/feeling-insecure-blame-your-parent.html) - February 3, 2014
- [Visualizing CERT BFF String Minimization](https://insights.sei.cmu.edu/cert/2016/06/visualizing-cert-bff-string-minimization.html) - June 6, 2016
- [Announcing CERT Basic Fuzzing Framework Version 2.8](https://insights.sei.cmu.edu/blog/announcing-cert-basic-fuzzing-framework-version-28/)

## Acknowledgements 

- The CERT Basic Fuzzing Framework (BFF) contains code by Allen D. Householder and Will Dormann
- CERT Triage Tools was written by Jonathan Foote
- Crash minimization was inspired by Dan Rosenberg's FuzzDiff http://code.google.com/p/fuzzdiff/
- Crash uniqueness is based on a technique described in "Dynamic test generation to find integer bugs in x86 binary linux programs" by David Molnar, Xue Cong Li, and David A. Wagner http://portal.acm.org/citation.cfm?id=1855773
- CERT Triage Tools 1.02 test cases were originally written by Josh Bressers of Red Hat, Inc. 
- BFF uses Sam Hocevar's zzuf for fuzzing and crash detection. http://caca.zoy.org/wiki/zzuf
- BFF was originally created by Will Dormann.