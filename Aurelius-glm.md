## Before you begin...

[Download and install Aurelius](Installation#case-5-you-want-to-use-aurelius-in-r).  This article was tested with Aurelius 0.8.1; newer versions should work with no modification.  R >= 3.0.1 is required.

Launch an R prompt and load the `aurelius` library:

    R version 3.0.1 (2013-05-16) -- "Good Sport"
    Copyright (C) 2013 The R Foundation for Statistical Computing
    Platform: x86_64-pc-linux-gnu (64-bit)

    R is free software and comes with ABSOLUTELY NO WARRANTY.
    You are welcome to redistribute it under certain conditions.
    Type 'license()' or 'licence()' for distribution details.

      Natural language support but running in an English locale

    R is a collaborative project with many contributors.
    Type 'contributors()' for more information and
    'citation()' on how to cite R or R packages in publications.

    Type 'demo()' for some demos, 'help()' for on-line help, or
    'help.start()' for an HTML browser interface to help.
    Type 'q()' to quit R.

    > library(aurelius)
    >

## Converting a glm model to PFA

The [glm](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/glm.html) library for generalized linear models is usually packaged with an R distribution. It is the basic way to do linear fits, including extensions such as logistic regression. This page assumes that you are not only familiar with the glm package, but have already created and fine-tuned your linear model, having produced a `glmObject` of class `"glm"`.






