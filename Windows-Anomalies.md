Python 3.5 asyncio for Windows exhibits strange behavior when combining a sleep timer, with printing analog input values. Both Linux, and Mac do not exhibit this behavior. The behavior manifests itself it by incorrectly reporting analog input values

The "fix" is to start python with the -u option and adding the flush option to print statements.

An example of the "fix"may be found [here](https://gist.github.com/MrYsLab/c3a69625cf844cbeb9e0)