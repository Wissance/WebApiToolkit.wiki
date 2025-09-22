## Introduction

This page describes how to use and what limitations `Wissance.WebApiToolkit` has when we are speaking about _**the one-line controller feature**_ . Adding a controller in one line occurs without declaring a controller class, thereby we are free from declaring new types in the application and save our time on writing code.

## Limitations

This feature imply following limitations:
1. At the current version, the 1-line controller feature is working only with the `EntityFaramework` related manager class.
2. For this feature, we are using [SimplifiedEfModelManager](https://github.com/Wissance/WebApiToolkit/blob/master/Wissance.WebApiToolkit/Wissance.WebApiToolkit.Ef/Managers/SimplifiedEfModelManager.cs) therefore `DTO` and `Entity` are the same class. This simplification reduces factory parameters. However, we will add one more option to pass the factory in a separate method too [see](https://github.com/Wissance/WebApiToolkit/issues/55)
3. Temporarily we are not having authorization for one line controller until [this issue](https://github.com/Wissance/WebApiToolkit/issues/53) is resolved

## How to use

