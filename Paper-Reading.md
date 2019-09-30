Paper Reading: Column-Stores For Wide and Sparse Data

Column Row Format as follow:

<img width="1058" alt="WX20190930-144707@2x" src="https://user-images.githubusercontent.com/4300522/65855813-7d64d000-e392-11e9-89e4-6ac112b489a7.png">

Depending on the sparsity of the column, these positions can be represented in one of
three ways: for sparse columns these positions are just a list (see Figure 1a); for columns with intermediate sparsity
these positions are represented using a bit-string with ‘1’s located at the non-NULL positions (see Figure 1b); and for
low sparsity columns non-NULL positions are represented using position ranges .


