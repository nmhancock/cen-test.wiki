# Welcome to THE Tiger Zone repository! This is Team L's homepage.

## Our ferocious tiger's are Ashley Cahill, Joey Chen, Nick Hancock, Joey Schiavi, Anton Valdez, and Chris Easton. 

Unfortunately, we shared most of our files in our slack (our team communication application) so we do not have usernames for you to look at besides our git gurus who handled the git uploads for us. Their usernames are nick495 and valdeza.  

### Architecture and Design

***

To guide us through our journey through the jungle, we created some design documents. Go check them out in branch:Master in folder `Design`. In that folder you will find our Gameflow UML diagram, our ObjectUML diagram, our PlayGameUML diagram and our useCases.

In addition, features (implemented in features.{c,h}) deserve special mention. The basic algorithm for feature handling (where a feature is defined as a series of connected edges of the same type) is as follows:
A tile is broken up into symmetry groups (called corners) in init_adjs() under tile.c Each tile has 12 corners, and each corner has a group, thus there are 12 groups. init_adjs() builds a 12x12 matrix describing this situation, with each row corresponding to a that corner's group. A corner is either a group leader, in which case its row in the matrix will list all other corners in the group (with values incremented by 1 for a reason to be specified later) followed by zeroes. A group member will have a special canary value of 0 as the first value in its row, followed by the index of its group leader.

Hooking a tile into the network of placed tiles is roughly as simple as checking the validity of placing the tile, generating the above mentioned group matrix, and then for each corner looking up its opposing corner (which is on another tile), seeing if that corner has been placed (is not null), and if so merging it with the current corner. The corners within a group are then merged, and the algorithm is complete.


### Compilation 

***

All source code necessary to build the client is in branch:master. You will need to clone the repository. 

From the command-line, run(from the root directory): 

`make`

The client will be compiled for you. Fast like a tiger. To ensure our client runs correctly you will need to ensure you have the pip downloaded. Follow [these steps](https://pip.pypa.io/en/stable/installing/) if you do not have it already installed. Now it is time to run the client, you will need to two terminal windows. In on terminal window run(from root directory):

`python multiplexer.py` (**make sure you run this one first** )

In the other terminal window run(from root directory):

`ai_client.c`

The client should now be entering the tigerzone!

### Unit Tests 

***

You can find our unit tests in Branch:Master. Go check them out in folder `tests`. To run our tests, run (from the foot directory) `make tests`. All unit tests will be compiled. You can run them by running tests/[insert filename] and tests will be run. 

### Documentation ⟶ [Doxygen](https://nick495.github.io/cen-test/)

### Known Bugs

***

Our known bugs and issues needing to be addressed are: 

* Our scoring for the game is not fully finished. The scoring is being done in `feature.c` if you would like to take a look.  This function is important for our AI as we are trying to use the Monte Carlo algorithm. The scoring is also preventing us from successfully being able to use our crocodiles, and dens. 
* When running on the server, it pauses after "Match begins in 10 seconds"
* Another thing we find important to note, is that when you run our test client and test server it may look a little funky as it is running infinitely but it is fine. It works how it is supposed to.  



