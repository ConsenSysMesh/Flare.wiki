Running Flare requires the installation of a few technologies. Starting with this repository. This guide assumes you don't have any of the tools required already. If you already do, skip to the next step, the location of folders is configurable.
<h4><ol start="0">
  <li>Make Directory</li>
</ol></h4>

make a new directory for Flare related files referred to here as `<path>`.

`cd <path>`

<h4><ol start="1">
  <li>Install Flare</li>
</ol></h4>
Flare itself doesn't actually require installation so just clone the repository.
`git clone https://github.com/ConsenSys/Flare`

<h4><ol start="2">
  <li>Install Spark</li>
</ol></h4>
Spark also doesn't need to be installed, the necessary executables are inside the download. Follow the instructions on the [donwloads page](http://spark.apache.org/downloads.html) to get the bundle.
or use this code to get it from one of the mirrors.
`wget http://apache.arvixe.com//spark/spark-1.4.1/spark-1.4.1.tgz`

unpack it
`tar xvf spark-1.4.1.tgz`

<h4><ol start="3">
  <li>Install Cassandra</li>
</ol></h4>
Isn't this wonderful, Cassandra is another that just needs to be downloaded. Use [this link](http://cassandra.apache.org/download/) or follow the code below.
`wget http://apache.arvixe.com//cassandra/2.2.1/apache-cassandra-2.2.1-bin.tar.gz`
`tar xvf apache-cassandra-2.2.1-bin.tar.gz`

>Cassandra requires the Java JRE to function. Most likely you already have this, but otherwise DuckDuckGo instructions for installation on your system.

<h4><ol start="4">
  <li>Install IPFS</li>
</ol></h4>
This step actually requires an installation. IPFS [has binaries](http://ipfs.io/docs/install/) for all major distributions.

<h4><ol start="5">
  <li>Install Meteor</li>
</ol></h4>
Meteor has instructions on their [website](https://www.meteor.com/install)

`curl https://install.meteor.com/ | sh`

<h4><ol start="6">
  <li>FLARECONF</li>
</ol></h4>

The last step is setting the FLARECONF environment variable to the location of your configuration file. On linux you can set this variable in you .bashrc or .zshrc file.

`export FLARECONF=<path>/flareConfig.json`

_One day this setup process will be bundled into a docker for easy execution._