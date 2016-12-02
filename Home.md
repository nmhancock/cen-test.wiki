# Welcome to THE Tiger Zone repository! This is Team L's homepage.

## Our ferocious tigers are Ashley Cahill, Joey Chen, Nick Hancock, Joey Schiavi, Anton Valdez, and Chris Easton. 

Unfortunately, we shared most of our files in Slack (our team communication application) so we do not have usernames for you to look at besides our git gurus who handled the git uploads for us. Their usernames are nick495 and valdeza.  

### Architecture and Design

***

To guide us through our journey through the jungle, we created some design documents. Go check them out in our [design folder](https://github.com/Nick495/cen-test/tree/master/design). In that folder you will find our starting use cases and UML diagrams for objects, game flow, and gameplay. [](And then requirements changed.)

In addition, features (implemented in features.{c,h}) deserve special mention. The basic algorithm for feature handling (where a feature is defined as a series of connected edges of the same type) is as follows:

> A tile is broken up into symmetry groups (called corners) in init_adjs() under tile.c . Each tile has 12 corners, and each corner has a group, thus there are 12 groups. init_adjs() builds a 12x12 matrix describing this situation, with each row corresponding to a that corner's group. A corner is either a group leader, in which case its row in the matrix will list all other corners in the group (with values incremented by 1 for a reason to be specified later) followed by zeroes. A group member will have a special canary value of 0 as the first value in its row, followed by the index of its group leader.

> Hooking a tile into the network of placed tiles is roughly as simple as checking the validity of placing the tile, generating the above mentioned group matrix, and then for each corner looking up its opposing corner (which is on another tile), seeing if that corner has been placed (is not null), and if so merging it with the current corner. The corners within a group are then merged, and the algorithm is complete.


### Compilation / Running

***

Before starting, there is a prerequisite we need to take care of: our Python code uses [the _bidict_ package](https://bidict.readthedocs.io/en/master/home.html).  
To download it, run `pip install bidict` (you may need sudoer/Administrative privileges).  
If you do not have _pip_, please follow [these steps](https://pip.pypa.io/en/stable/installing/) to install it.

All source code necessary to build the client is in the 'master' branch. You will either need to [clone the repository](https://github.com/Nick495/cen-test.git) or [download a .zip copy](https://github.com/Nick495/cen-test/archive/master.zip). 

From the command-line `cd` to where ever you downloaded our project and simply run: 

`make`

The client will be compiled for you. Fast like a tiger. Now it is time to run the client, you will need two terminal windows. In one of them run:

`python multiplexer.py` **(make sure to run this first!)**

and in the other terminal window run:

`./ai_client`

The client should now be entering the TigerZone!

### Unit Tests 

***

You can find our unit tests in [the _tests_ directory](https://github.com/Nick495/cen-test/tree/master/tests). To run our tests, run `make tests`. All unit tests will be compiled in _tests_. You can run them by `cd`ing to _tests_ and executing the appropriate *Driver program. 

### Documentation ⟶ [Doxygen](https://nick495.github.io/cen-test/)

### Known Bugs

***

Our known bugs and issues needing to be addressed are: 

* Our scoring for the game is not fully finished. The scoring is being done in `feature.c` if you would like to take a look.  This function is important for our AI as we are trying to use the Monte Carlo algorithm. The scoring is also preventing us from successfully being able to use our crocodiles, and dens. 
* When running on the server, it pauses after "Match begins in 10 seconds"
* Another thing we find important to note, is that when you run our test client and test server it may look a little funky as it is running infinitely but it is fine. It works how it is supposed to.  



