If you are familiar with bitcoin you are probably familiar with the idea of transaction fees which are paid whenever a transaction is included within a mined block. This is the incentive for the inclusion of transactions by miners, along with the defense mechanism against attackers who might wish to push unlimited transactions to the network. Ethereum's more complex design requires that we recognise that not all transactions are equal, and that the costs of processing one transaction is not going to be the same as another.

Code execution, and the changes in the blockchain state that it produces exacts a real world cost on the peers hosting the network. As the Blockchain grows in size all full peers will need to store more and more data on their local machine. In order that peers are compensated for these incurred costs ethereum has a sliding scale of charges that are levied on users sending transactions which cause code to execute or a contracts state to change. 

Gas

Gas is a unit of measurement defined as the our estimate of the relative cost of a particular activity on the network compared to another. For example: as of POC8, a single execution costs 1 'gas' while the storing of a 32 byte key value pair on the blockchain costs 300 'gas'. This estimate of the relative costs of executing code on the blockchain is the basis for both the charges to be applied for using the network and the limits of the amount of code that is allowed to be executed ('gaslimit').

The gas required to execute certain functions is important to consider when you are writing contracts - ensuring that you code functions which execute 'cheaply' will be vital if you wish to have users for your dapps.

Gas essentially solves the halting problem by putting a cost on individual computational steps, thus attributing an infinite cost to any infinite loops within the system.