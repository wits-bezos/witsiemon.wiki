# Witsiemon Architecture

### Description of high level sections:


### Description of viewpoints:

#### Development view:
The component diagram below illustrates the system components from the developers perspective.
The system has 3 components. The Windows component passes information to the Game component through an interface. The Game component can interact with both the Windows and libGdx component. The Game component requests further information from the libGdx component

![Component Diagram](https://user-images.githubusercontent.com/49201643/58363015-7ab31500-7e9e-11e9-980c-b86d25ef3632.png)

#### Logical view:


#### Physical view:
The Deployment diagram below consists of two devices the Windows PC, which houses the Game Screen, and the Windows UI, which houses both the Game and the games library, libGdx.
 
![Deployment Diagram](https://user-images.githubusercontent.com/49201643/58363216-1fceed00-7ea1-11e9-9474-aa41e0d86367.png)

#### Scenarios:

Below is a use case Diagram from the game players perspective. Included are the new features which were added for each release.

![Use Case Diagram](https://user-images.githubusercontent.com/49201643/58370917-6b6ab080-7f0c-11e9-9b6a-12661474870e.png)