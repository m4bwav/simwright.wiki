simwright is an agent plugin for simulations of things that change over time: settlements, ecosystems, epidemics, queues, fish stocks. It checks whether a model's answer holds, and it starts new models that carry their own checks.

A simulation can run without an error, look plausible and still be wrong. The checks look for the common causes: a time step that is too big, a total that does not balance, a result that holds for one random seed only.

## Pages

- [Getting started](Getting-Started): install it and run your first check
- [Install Python](Install-Python): the one thing it needs
- [Your own program](Your-own-program): check a program you already have, in any language
- [Commands](Commands): `new`, `check`, `ledger`, `sweep`, `known`
- [The trust file](The-trust-file): every key of `trust.json`
- [Reading the report](Reading-the-report): what each check and verdict means
- [Troubleshooting](Troubleshooting): the error messages and what to do
- [Versions](Versions)

## What a pass means

The listed checks passed, for the one question in the file. It does not mean the model matches the world. The report always names the checks that did not run and those that could not tell.

This wiki describes version 0.4.0.
