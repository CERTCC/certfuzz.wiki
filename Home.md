The CERT Basic Fuzzing Framework (BFF) is a software testing tool that finds defects in applications that run on the Linux and Mac OS X platforms. BFF performs mutational fuzzing on software that consumes file input.

Mutational fuzzing is the act of taking well-formed input data and corrupting it in various ways, looking for cases that cause crashes. BFF automatically collects test cases that cause software to crash in unique ways, as well as debugging information associated with the crashes. The goal of BFF is to minimize the effort required for software vendors and security researchers to efficiently discover and analyze security vulnerabilities found via fuzzing.

Traditionally, fuzzing has been very effective at finding security vulnerabilities, but because of its inherently stochastic nature, results can be highly dependent on the initial configuration of the fuzzing system. BFF applies machine learning and evolutionary computing techniques to minimize the amount of manual configuration required to initiate and complete an effective fuzzing campaign. BFF adjusts its configuration parameters based on what it finds (or does not find) over the course of a fuzzing campaign. By doing so it can dramatically increase both the efficacy and efficiency of the campaign. As a result, expert knowledge is not required to configure an effective fuzz campaign, and novices and experts alike can start finding and analyzing vulnerabilities very quickly.

The following are some of the specific features that are available in BFF:

* Minimal initial configuration is required to start a fuzzing campaign.
* Minimal supervision of the fuzzing campaign is required, as BFF can automatically recover from many common problems that can interrupt fuzzing campaigns.</li><li>Uniqueness determination is handled through intelligent backtrace analysis.
* Automated test-case minimization reduces the effort required to analyze results. This is achieved by distilling the test case to the minimal changes to the input data required to induce a specific crash.
* Online machine learning is applied to fuzzing parameter and input file selection to improve the efficacy of the campaign.
* Crash severity/exploitability triage is provided.

At the CERT/CC, we have used the BFF infrastructure to find a number of critical vulnerabilities in products such as Adobe Reader and Flash Player; Foxit Reader; Apple QuickTime, Preview, and Mac OS X; Xpdf; Poppler; FFmpeg; JasPer; Wireshark; VMware VMnc video codec; the Indeo video codec; and many others. See [[Public Vulnerabilities Discovered Using BFF]]

Source code for BFF and FOE can be found at https://github.com/CERTCC/certfuzz

Issues can be reported at the issues link above.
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

## Other Links

- [CERT Basic Fuzzing Framework BFF - GitHub](https://github.com/CERTCC/certfuzz)
- [Samiux's Blog: HOWTO : CERT Basic Fuzzing Framework (BFF) on Ubuntu Desktop 12.04 LTS](http://samiux.blogspot.com/2013/06/howto-cert-basic-fuzzing-framework-bff.html)
- [BFF 2.0 ImageMagick Fuzz Run Tutorial - YouTube](https://www.youtube.com/watch?v=SDsMKDcvOr0)
- [[PDF] Fuzz Testing for Dummies - ](https://fuzzinginfo.files.wordpress.com/2012/05/ag_16b_icsjwg_spring_2011_conf_manion_orlando.pdf)
- [fuzzing.info](http://fuzzing.info/)
- [New CERT Tools Help Developers Find Vulnerabilities](http://www.securityweek.com/new-cert-tools-help-developers-find-vulnerabilities)
- [Guide to setting up BFF using VirtualBox on Ubuntu 10.04](http://ubuntuforums.org/archive/index.php/t-2143582.html)

## Acknowledgements 

- The CERT Basic Fuzzing Framework (BFF) contains code by Allen D. Householder and Will Dormann
- CERT Triage Tools was written by Jonathan Foote
- Crash minimization was inspired by Dan Rosenberg's FuzzDiff http://code.google.com/p/fuzzdiff/
- Crash uniqueness is based on a technique described in "Dynamic test generation to find integer bugs in x86 binary linux programs" by David Molnar, Xue Cong Li, and David A. Wagner http://portal.acm.org/citation.cfm?id=1855773
- CERT Triage Tools 1.02 test cases were originally written by Josh Bressers of Red Hat, Inc. 
- BFF uses Sam Hocevar's zzuf for fuzzing and crash detection. http://caca.zoy.org/wiki/zzuf
- BFF was originally created by Will Dormann.