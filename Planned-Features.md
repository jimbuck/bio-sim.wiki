### Original Notes from June 2011

#### Planned Feautures:
- Landscape Generation
  - Pseudo-random generation of landscape using 2D Perlin noise
  - Ability to auto-fix certain water and land features (islands, lakes, etc.)
  - Hand editing for maximum customization and perfection
  - Save/Open functionality (.geo files)
  - Export image of landscape (.png or .gif)
- Organism Editor
  - Simple creation of organism through GUI
    - Enabled characteristics will be quantitatively evaluated
    - Maximum 100 points, spread over _ number of characteristics
  - Advanced creation of organisms through custom java class (See BioSim API)
    - Inherits Organism
    - Custom methods allow for complete customization
  - Save/Open features (.dna files)
  - Import/Export for “built-in” creatures
- Simulation Lab
  - Creates simulations and displays them in an interactive interface
  - Incorporates one landscape and multiple organisms to study evolution and natural
selection
  - Ability to control playback speed and place organisms and blocks at any time
  - Weather/Climate effects
- Whipstaff Online
  - Long Term Simulation
    - Creates a simulation that is constantly running on a server
    - Very large map size, upwards of 150 organisms
    - Accessible through a client side simulation renderer
    - Constant logging automatically posted online to RSS Feed
  - Weekly Competition
    - Submission of approved organisms to determine which is superior
    - Organisms must fit certain criteria, dependent upon week.
    - Winners each week will move on, also high-score/hall of champions