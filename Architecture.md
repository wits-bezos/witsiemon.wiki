# Witsiemon Architecture

### Description of high level sections:
The below diagram is a high level description of our architecture. It involves the player's, who triggers the event, interaction with the game. 

![high level](https://user-images.githubusercontent.com/49201643/58382357-70da0080-7fc9-11e9-8baf-5987a39b38bc.png)

### Description of viewpoints:

#### Development view:
The component diagram below illustrates the system components from the developers perspective.
The system has 3 components. The Windows component passes information to the Game component through an interface. The Game component can interact with both the Windows and libGdx component. The Game component requests further information from the libGdx component

![Component Diagram](https://user-images.githubusercontent.com/49201643/58363015-7ab31500-7e9e-11e9-980c-b86d25ef3632.png)

#### Logical view:
The Class Diagram below was generated from our game. It displays all the classes for the latest release and their relationships.

![Class Diagram](https://user-images.githubusercontent.com/49201643/58606638-a0745b80-829c-11e9-99a7-8bd25ffee60d.png)


#### Physical view:
The Deployment diagram below consists of two devices the Windows PC, which houses the Game Screen, and the Windows UI, which houses both the Game and the games library, libGdx.
 
![Deployment Diagram](https://user-images.githubusercontent.com/49201643/58363216-1fceed00-7ea1-11e9-9474-aa41e0d86367.png)

#### Process view:
The activity diagram below depicts the step by step process of all the features in the latest release.

![activity Diagram](https://user-images.githubusercontent.com/49201643/58609143-d4ed1500-82a6-11e9-86fa-ab89bc89c1d7.png)


#### Scenarios:

Below is a use case Diagram from the game players perspective. Included are the new features which were added for each release.

![Use Case Diagram](https://user-images.githubusercontent.com/49201643/58370917-6b6ab080-7f0c-11e9-9b6a-12661474870e.png)