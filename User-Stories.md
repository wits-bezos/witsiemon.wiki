### Sprint 1

1. As a player when I download the Tuxemon game I can play it on my android mobile device.
      Acceptance Test:
      Given I am the player, when I click on the Tuxemon game app, Then the game screen should be triggered.

      Tasks:
      * [Download Tuxemon Game](https://www.tuxemon.org/)
      * Compile the android apk

2. As a player I can play the navigate a map in the game.
      Acceptance Test:
      Given I am a player, when a push the direction arrows, my avatar should move round

      Tasks:
      * Download Tuxemon source code
      * Design custom map
      * Edit code and import custom map

3. As a player, I change my location on the game map by moving around in real life.
      Acceptance Test:
      Given I'm a player, when I move around in real life, my avatar's location in the game is also updated

      Tasks:
      * Setup Google Maps API
      * Get current location of player from device GPS sensor
      * Calculate the player's displacement in real life by looking at change in location.
      * Update avatar location accordingly