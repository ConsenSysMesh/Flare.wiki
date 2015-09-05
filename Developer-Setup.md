Developing for Flare requires a few more tools, let's pickup where we left off.

<h4><ol start="7">
  <li>Install Golang</li>
</ol></h4>
Developing for nodes, explicitly for the controller requires go. Go is **not** necessary to develop the ethereum handler or Node frontend.

Install the latest release of golang from [golang.org](https://golang.org/dl/).

<h4><ol start="8">
  <li>The Coulter Stack</li>
</ol></h4>
Contract development is done using the [Truffle framework](https://github.com/ConsenSys/truffle) which provides an interface for testing contracts and submitting to an RPC server. Although any RPC server will work with Flareth...

We use [TestRPC](https://github.com/ConsenSys/eth-testrpc) for it's ability to simulate transactions on the blockchain, without any gas costs, making iterative testing infinitely less expensive.

<h4><ol start="9">
  <li>Blockapps</li>
</ol></h4>
We still would like to provide the option of using Flare to those who do not have the desire or capability to store and run the entire Ethereum Virtual Machine on their computer through an RPC enabled server. If you would like to develop for the [Blockapps [Name Pending]](http://blockapps.net/) portion of Flare then you will need [bloc](https://github.com/blockapps/bloc) for easily uploading contracts to the blockchain. Blockapps also provides a gasfree testing environment.