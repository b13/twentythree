# TwentyThree - Media provider for the TwentyThree Video Marketing Platform

Adds an online media provider for [TwentyThree](https://www.twentythree.com/) .

## Installation

Install this extension via `composer req b13/twentythree`.

You can also download the extension from the
[TYPO3 Extension Repository](https://extensions.typo3.org/extension/twentythree/)
and  activate it in the Extension Manager of your TYPO3 installation.

Note: This extension is compatible with TYPO3 v11, v12 and v13.

### Configuration

You have to specify the video domains to be used for building the URLs. This
is especially important for TYPO3 v12, because the domains need to be known
for CSP. The video domains can be configured in the extension configuration.
It's also possible to reference environment variables `%env("SOME_NAME")%`.

## Credits

TwentyThree was created by Oliver Bartsch and is maintained by
[b13 GmbH](https://b13.com/?utm_source=readme&utm_medium=referral&utm_campaign=twentythree), Stuttgart, Germany.

[Find more TYPO3 extensions we have developed](https://b13.com/typo3-extensions?utm_source=readme&utm_medium=referral&utm_campaign=twentythree)
that help us deliver value in client projects. As part of our work, we focus on
testing and best practices to ensure long-term performance, reliability, and
results in all our code.
