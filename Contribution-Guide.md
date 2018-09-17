## Introduction

This document aims to help those who wish to contribute to the development of the game DigAlanDig.

## Commits Policy

The commits must be written in english, always started with one tag, in brackets, containing what kind of modification was made, followed by one space and a message explaining the code changes. 

![#c5f015](https://placehold.it/12/c5f015/000000?text=+) Examples:<br/>

```"[CODE] commit's message...."```<br/>

```"[FIX] commit's message...."```<br/>

```"[UPDATE] commit's message...."```

## Branches Policy

### *master*

It's where you'll find the most stable version of the project, but it's protected, so it isn't allowed to commit or push to this branch.

### *devel*

It's our development branch, where the work of the other branches will be unified and where a stable version will be created to merge with the * master *.

#### Name of Branches

The branches of features development will be created from *devel* branch. Their name must starts with the tecnique, an hyphen and your name.

![#c5f015](https://placehold.it/12/c5f015/000000?text=+) Example:<br/>

```modulo1_diego```

## Contribution 
All contributors must create a branch and make yours changes there. Once finished will submit to devel, where a responsible one will analyze the modified code and will make the decision to make the merge or not with the master, which is protected.